<p align="center"><img src="images/banner.png" alt="Poor or Wealthy" width="100%"></p>

# Poor or Wealthy: İş Simülasyonu

iOS ve Android için gerçek zamanlı (idle) bir iş ve hayat simülasyonu. Her iki mağazada da 11 dilde yayında.

**[Google Play](https://play.google.com/store/apps/details?id=com.porwe.game)** · **[App Store](https://apps.apple.com/app/id6844397346)** · [English](README.md)

> Bu bir **vitrin deposudur**. Oyun ticari bir ürün olduğu için kaynak kodu gizlidir. Bu sayfa oyunun mimarisini, mühendislik
> kararlarını ve ölçülmüş sonuçları anlatır. İnceleyenlerle istek üzerine seçili kod paylaşılabilir.

<p align="center">
  <img src="images/playstore_en_1_empire.png" width="19%">
  <img src="images/playstore_en_2_career.png" width="19%">
  <img src="images/playstore_en_3_market.png" width="19%">
  <img src="images/playstore_en_4_invest.png" width="19%">
  <img src="images/playstore_en_5_life.png" width="19%">
</p>

## Tek paragrafta oyun

Herkes işsiz başlar ve kiralık evde oturur.
- Oyuncu hizmet sektöründe işe girer, para biriktirir; işletme, ev, araba ve hisse alır. Ekonomi saniye saniye akar.
- Dört zorluk modu başlangıç parasını, taban kazancı, vergileri ve reklam etkisini değiştirir.
- Oyun kapalıyken de kazanç birikir. Ne kadar birikeceğine oyuncunun bulunduğu aşamaya göre bir üst sınır konur.
- Gelir yalnızca **oyuncunun kendi istediği ödüllü reklamlardan** ve uygulama içi satın almalardan gelir. Oyun kendiliğinden reklam göstermez; bu bilinçli bir tasarım ilkesi.

## Bilgiler

| | |
|---|---|
| Platformlar | iOS, Android (tek kod tabanı) |
| Teknoloji | TypeScript (strict), React Native, Expo / EAS Build |
| Sunucu | Supabase: giriş, sıralama, satın alma bildirimleri, hesap silme, ölçüm. Veritabanı değişiklikleri sürüm sürüm SQL dosyalarında |
| Servisler | AdMob (ödüllü reklam), RevenueCat (satın alma), Sentry (çökme raporu), Google ve Apple ile giriş |
| Boyut | Testler hariç ~17.800 satır TypeScript |
| Testler | 40 dosyada **356 otomatik test** (Vitest), hepsi geçiyor |
| Kayıt biçimi | Sürüm numaralı kayıt şeması (şu an 21. sürüm). Her sürüm için eski kaydı yeni biçime çeviren ayrı bir fonksiyon ve testi var |
| Diller | 11 dil: tr, en, es, pt, id, th, ar (sağdan sola), de, ja, it, hi |
| Yayın | Google Play'de 178 ülke (Aralık 2026), App Store (Aralık 2026) |

## Mimari

```mermaid
flowchart LR
  subgraph App["React Native uygulaması (Expo)"]
    UI["Ekranlar<br/>(oyun kuralı içermez)"] --> Store["Durum deposu"]
    Store -->|"ilerlet(durum, saniye, açık_mı)"| Engine
    Engine["Oyun motoru<br/>saf fonksiyonlar"] --> Config["Ayarlar<br/>(tasarım belgesindeki her sayı)"]
    Engine --> RNG["Tohumlu rastgele üreteç"]
    Store --> Save["Kayıt<br/>sürüm numaralı şema + dönüştürme fonksiyonları"]
  end
  Store --> Ads["Ödüllü reklam<br/>(önceden yükleme, yeniden deneme, hazır durumu)"]
  Store --> IAP["Satın alma"]
  Store --> Server["Supabase<br/>giriş · sıralama · ölçüm"]
  Server --> SQL["SQL analizleri<br/>oyuncu tutma · reklam sağlığı · kötüye kullanım"]
```

**Kodun uyduğu kurallar**

1. **Motorun tek giriş noktası var.** `ilerlet(durum, saniye, açık_mı)` bir durum alır ve yeni bir durum döndürür. Saati kendisi okumaz,
   zaman dışarıdan verilir. Aynı girdi her zaman aynı sonucu verir.
2. **Oyun kapalıyken geçen süre tahmin edilmez, adım adım hesaplanır.** Oyuncu dönünce geçen süre en fazla 60 saniyelik adımlara bölünür.
   Olay, döngü ve gün değişimlerinde ayrıca bölünür. Üst sınır en sonda uygulanır.
3. **Kodun içine sayı yazılmaz.** Tasarım belgesindeki her sayı ve liste `config/` klasöründe durur. Diğer kurallar otomatik testlerle denetlenir:
   motor `Date.now` çağırmaz, React kullanmaz; `Math.random` hiçbir yerde yok.
4. **Rastgelelik tohumludur.** Bütün rastgele sonuçlar tohumlu bir üreteçten gelir. Bu sayede her kural test edilebilir.
5. **Tek doğru kaynak tasarım belgesi.** Kod ile belge çelişirse belge geçerlidir. Belgenin her sürümü hangi ayarları, kodu ve testleri
   etkilediğini yazar.

## Mühendislik sonuçları (ölçülmüş)

### 1. Ekonomi dengesi bir referans modelle doğrulanıyor
Tasarım belgesiyle birlikte ekonominin bağımsız bir **Python referans modeli** geliyor. Sanal bir oyuncu (bot) gerçek oyun motorunu
çalıştırıyor ve her aşamaya referans modelin süresinin **±%15**'i içinde ulaşmak zorunda. Bu otomatik bir test: denge bozulursa
derleme kırılıyor.

### 2. Yüklenemeyen ödüllü reklam: günde 41'den 0'a
Canlı oyunda bazı oyuncular reklam düğmesine bastığında hiçbir şey olmuyordu. Sunucu her başarısız denemeyi hata koduyla kaydetti.
Çözüm şunlardı:
- reklamı önceden yüklemek,
- başarısız olursa giderek uzayan aralıklarla yeniden denemek,
- bayatlayan reklamı yenilemek,
- reklam hazır değilken düğmede "hazırlanıyor" yazmak.

| Sürüm | İzlenen reklam (24 sa) | Yüklenemeyen (24 sa) |
|---|---|---|
| 1.1.0 (önce) | 219 | **41** |
| 1.3.0 (sonra) | 102 | **0** |

*Canlı oyuncularda ölçüldü, Aralık 2026.*

### 3. Kendi verimizden kötüye kullanım tespiti
Her gün çalışan bir SQL sorgusu hesapları iki şeye göre sıralıyor: günün reklamlarından aldıkları pay ve iki reklam arasındaki süre.
- Bir hesap günün reklamlarının **yaklaşık %20'sini** tek başına izliyordu. Çoğu 1 dakikadan kısa arayla izlenmişti.
- Reklam ağları bunu geçersiz trafik sayabilir ve bu bütün hesabı riske atar.
- 1.3.0 sürümüne düğme başına bekleme süresi eklendi.
- Bu bulgu stüdyo genelinde bir kurala dönüştü: her oyun **ilk sürümden itibaren zorunlu güncelleme** sistemiyle çıkar. Yayına çıkmış eski sürümler sonradan düzeltilemiyor.

### 4. Ücretli oyuncu kazanma deneyi
Endonezya ve Brezilya'da iki küçük yükleme kampanyası açıldı, toplam ~740 yükleme. Soru şuydu: ücretli gelen oyuncu reklam geliriyle harcanan parayı geri getirir mi?
- **Ucuz yükleme daha iyi değildi.** Ucuz pazarda oyunu açan oyuncu daha azdı ve reklamlar daha ucuza satılıyordu. Harcanan her lira için pahalı pazarın yarısından azını geri getirdi.
- Oyuncuların yaklaşık %30'u ertesi gün, %12'si üçüncü gün geri döndü. Örnek küçük, birkaç yüz oyuncu.
- Sonuç: oyuncu kazanmaya para harcamadan önce oyuncu başına geliri artırmak gerekiyor.

## Nasıl yapıldı

Oyunu tek bir geliştirici, bir **yapay zekâ kodlama aracıyla (Claude Code)** birlikte yaptı. İş bölümü şöyle:

- **Geliştirici:**
  - oyun tasarım belgesini ve kabul ölçütlerini yazdı,
  - bütün ürün ve denge kararlarını verdi,
  - gerçek cihazlarda test etti,
  - mağaza yayınlarını yaptı ve canlı verileri inceledi.
- **Yapay zekâ:**
  - kodu yazılı kurallar altında yazdı: strict TypeScript, saf motor, koda sayı yazmamak, her kurala test, dönüştürme fonksiyonlu sürüm numaralı kayıt.
  - Her seferinde tek bir yapım aşaması üzerinde çalıştı; her aşama geliştiricinin onayından geçti.

Asıl ilginç olan bu süreç. Ayrıntılı bir şartname, otomatik kabul testleri ve canlı ölçüm sayesinde ticari bir oyun bu şekilde
yayınlanıp sürdürülebildi.

## İletişim

FlyWorks Games · [flyworksgames.pages.dev](https://flyworksgames.pages.dev)
