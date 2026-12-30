<p align="center">
  <img src="./assets/ebgeorank/logo.gif" width="460" alt="EBGeoRank PRO">
</p>

# EBGeoRank PRO

![Sürüm](https://img.shields.io/badge/Sürüm-10.0.0-145BE8)
![WordPress](https://img.shields.io/badge/WordPress-5.8%2B-21759B)
![PHP](https://img.shields.io/badge/PHP-7.4%2B-55539A)
![Lisans](https://img.shields.io/badge/Lisans-Ticari-EF7023)

**WordPress’te hizmet alanınızı planlayın, fotoğraflarınızı hazırlayın ve yerel sıralamalarınızı karşılaştırın.**

[**7 gün ücretsiz dene →**](https://www.ebportfolyo.com/georank-indir/#georank-trial) · [Ürünü incele](https://www.ebportfolyo.com/?eb_sayfa=georank-pro) · [Lisans satın al](https://www.ebportfolyo.com/?eb_sayfa=georank-pro#gr-prices) · [English](#english)

[GeoGrid Harita](#geogrid) · [Harita Yöneticisi](#harita-yöneticisi) · [Geotag Studio](#geotag-studio) · [SEO araçları](#seo-araclari) · [Fiyatlar](#lisans-paketleri) · [Sürümler](#surumler) · [Yol haritası](#yol-haritasi)

<a id="geogrid"></a>
## v10.0.0 ile GeoGrid Harita

**Hangi mahallelerde ilk 5’tesiniz?** WordPress panelinde bir işletme ve arama kelimesi seçin. Farklı konumlarda gözlemlediğiniz sıralamaları haritaya işleyin. Aynı ayarlarla ikinci ölçümü kaydettiğinizde iki haritayı yan yana inceleyebilirsiniz.

| Adım | Yapabilecekleriniz |
| --- | --- |
| Haritayı hazırlayın | 3×3, 5×5, 7×7, 9×9, 15×15 veya 21×21 ızgara seçin. Nokta aralığını 0,1–10 km arasında ayarlayın. |
| Sonuçları girin | En fazla 441 noktaya tek tek veya toplu sıra girin. Mahalleleri ve ilk üçteki rakipleri elle ekleyin. |
| Değişimi izleyin | Aynı işletme, kelime, merkez, ızgara ve aralıkla kaydedilen ölçümlerde yükselen ve gerileyen noktaları görün. İlk 5 oranı yalnızca ölçülen noktalar üzerinden hesaplanır. |
| Raporu paylaşın | Müşteri logosu ekleyip tarayıcıdan PDF kaydedin. İsterseniz kayıt sırasında onay vererek e-postayla metin özeti gönderin. |

GeoGrid ücretli sıralama API’si gerektirmez. Google sıralamalarını otomatik sorgulamaz. Örnek görünüm temsili veriler içerir ve ölçüm olarak kaydedilemez. Harita zemini OpenStreetMap üzerinden yüklenir.

## Hangi iş için hangi araç?

| İhtiyacınız | Kullanacağınız bölüm | Sonuç |
| --- | --- | --- |
| İlçelere göre hizmet alanı planlamak | Pin Oluşturucu ve Harita Yöneticisi | Renkli katmanlar, KML dosyası veya sitenize ekleyebileceğiniz harita |
| Ürün fotoğraflarını yayına hazırlamak | Geotag Studio | Yazar, telif ve konum bilgilerini kontrol ettiğiniz JPEG kopyaları |
| Farklı mahallelerdeki sonuçları karşılaştırmak | GeoGrid ve Sıralama Takibi | Elle girdiğiniz ölçümlerin renkli görünümü |
| İşletme profilini değerlendirmek | SEO Araçları | Profil kontrolü, yorum QR kodu ve iyileştirme önerileri |

> **İlk kez kullanıyorsanız** tek bir işletme ve küçük bir bölgeyle başlayın. Analiz noktaları fiziksel şubeleri göstermez. Google sıralamaları otomatik alınmaz.

<a id="geotag-studio"></a>
## Geotag Studio

**8.0.4 ile gelen yenilikler**

| İşlem | 8.0.3 | 8.0.4 |
| --- | --- | --- |
| Anahtar kelimeler | En fazla 6 | Görsel başına en fazla 30 |
| Yazar ve telif | İşletme bilgilerinden oluşturulur | Elle girilebilir veya kaynaktan korunabilir |
| Başlık ve açıklama | Fotoğraf bazında düzenleme | Toplu düzenleme ve fotoğraf bazında değişiklik |
| JPEG metinleri | Çıktı için yeniden oluşturulur | Desteklenen kaynak metinlerini koruma seçeneği |

![Geotag Studio ekranında fotoğraf seçimi ve işletme konumu](./assets/ebgeorank/geotag-studio.webp)

*Fotoğraf seçimi ve konum ekranı v8.0.3’ten alınmıştır. Yeni metin ve telif ayarları 8.0.4 sürümünün 4. ve 6. adımlarındadır.*

**Örnek kullanım** — Bir ürün çekiminde tüm fotoğraflara aynı telif bilgisini girin. Bir kareye özel başlık yazarsanız o karede karttaki başlık kullanılır. Her fotoğrafın kendi yazarını korumak için **Kaynak EXIF metinlerini koru** seçeneğini açın, yazar ve telif seçimini açık tutup ortak alanları boş bırakın.

<details>
<summary>Fotoğraf hazırlamanın 6 adımı, dosya biçimleri ve gizlilik</summary>

1. **Fotoğrafları seçin.** Bilgisayardan sürükleyip bırakın veya aynı alan adındaki WordPress medya kütüphanesinden alın. JPG, PNG, WebP ve tarayıcının açabildiği HEIC dosyalarını kullanabilirsiniz.
2. **İşletmeyi bulun.** Kayıtlı projeyi seçin, adres arayın veya haritadan bir nokta belirleyin. OpenStreetMap varsayılan seçenektir. İsteğe bağlı Google Maps araması için Maps JavaScript API ve Places API (New) etkin bir tarayıcı anahtarı gerekir. Sağlayıcı ücretleri uygulanabilir.
3. **Konumları doğrulayın.** Mevcut GPS’i koruyun, işletme noktasını seçin veya her karta ayrı koordinat girin. Hizmet alanı dağıtımı geometrik noktalar önerir. Bunları gerçek çekim yerleriyle karşılaştırın ve gerekiyorsa kartlarda düzeltin.
4. **Metinleri düzenleyin.** Sektör ve bölgeye dayalı önerilerden dosya adı, başlık, açıklama ve alt metin hazırlayın. Kartlarda dış mekân, iç mekân, ürün, hizmet, ekip, kapak ve logo türlerini seçebilirsiniz.
5. **Tarihi kontrol edin.** Orijinal tarihi koruyabilir, çekimleri birer dakika arayla sıralayabilir, saati topluca kaydırabilir veya dosya tarihini kullanabilirsiniz. Tarihi bilinmeyen görselleri boş bırakabilirsiniz.
6. **Çıktıyı seçin.** Orijinal JPEG, 5 MB sınırına yönelik işletme profili ayarı, 1600 piksel web ayarı veya özel boyut ve kalite seçeneklerini kullanın. Filigran ve elle seçilen alanlara mozaik ekleyebilirsiniz.

| Çıktı | Kullanım |
| --- | --- |
| JPEG | GPS ve tarih için EXIF, açıklama ve hak bilgileri için EXIF, XMP ve IPTC |
| WebP | Web için isteğe bağlı konumsuz kopya |
| ZIP, CSV, KML | Toplu indirme, fotoğraf raporu ve Google My Maps aktarımı |
| HTML ve XML | Alt metinli görsel etiketleri ve görsel site haritası |

**EXIF görüntüle** sekmesinde indirdiğiniz JPG’yi açarak desteklenen alanları kontrol edin. **EXIF temizle** paylaşım için temiz bir kopya üretir. Fotoğraflar tarayıcıda işlenir. Arama metni ve harita istekleri seçilen harita sağlayıcısına gider. Özel adreslerin GPS, CSV ve KML çıktılarında yer almadığını paylaşmadan önce kontrol edin.

</details>

## Harita Yöneticisi

**Afyonkarahisar’da 2.000 noktalı hizmet alanı örneği**

![EB Portfolyo için Afyonkarahisar merkezinde tek katmana aktarılan 2.000 analiz noktası](./assets/ebgeorank/harita-yoneticisi.webp)

EB Portfolyo projesinde 5 km yarıçaplı çalışma alanı için hazırlanan 2.000 noktanın tamamı tek katmanda görünüyor. Bu noktalar planlama amaçlıdır. Fiziksel şubeleri veya ölçülmüş Google sıralamalarını göstermez.

- Her müşteri için ayrı proje kaydedin. İlçeleri farklı renklerde katmanlara ayırarak hizmet bölgelerini karşılaştırın.
- KML, KMZ veya CSV dosyalarından noktaları içe aktarın. Bir projede en fazla 100 katman ve toplam 10.000 nokta yönetebilirsiniz.
- Leaflet ve OpenStreetMap üzerinde noktaları arayın, düzenleyin veya silin. Katmandaki başlıkları topluca numaralandırın ve açıklamaları güncelleyin.
- Katmanları gösterip gizleyin ve yalnızca görünür katmanları KML olarak indirin.
- Projeyi WordPress’te kaydedin. Haritayı bir sayfada göstermek için panelin verdiği kısa kodu kullanın. Örneğin proje kimliği 123 ise `[ebgr_map id="123"]` yazın.

**Yayımlamadan önce** görünür katmanların açıklamalarını ve iletişim bilgilerini kontrol edin. Ziyaretçiler bu bilgileri de görebilir.

<details>
<summary>Pin oluşturma, çoklu bölge ve katman seçenekleri</summary>

## 🗺️ Çoklu Bölge ve Harita Yöneticisi

**Çoklu Bölge** ile aynı projede 100’e kadar bölge için toplam 10.000 analiz noktası oluşturabilirsiniz. Her il veya ilçe için pin sayısını, yarıçapı (0,1–250 km), rengi, şekli ve boyutu ayrı seçebilirsiniz. Başlık, açıklama ve anahtar kelimeler de bölgeye göre değişebilir.

Örneğin Çay için 2.000, Bolvadin için 3.000 ve Sultandağı için 1.000 nokta girin. **Tümünü oluştur** düğmesiyle 6.000 noktayı hazırlayın. **Tek KML indir** ile üç bölgeyi birlikte alın veya her satırdaki KML düğmesiyle ayrı dosyalar indirin.

> İl ve ilçe merkezleri yaklaşık konumlardır. Dairesel dağılım idari sınırlarda kesilmez. Bölge ayarları sayfaya özeldir. Noktaları saklamak için **Harita Yöneticisi’ne aktar** seçeneğini kullanıp projeyi kaydedin.

## 📍 Pin Oluşturucu

1. **İşletme** — Projeyi müşteri grubuna ekleyin. İşletme bilgilerini ve sektörü girip anahtar kelime önerileri alın ve başlıklar oluşturun.
2. **Konum ve dağılım** — Haritada bölgeyi seçin. Önizlemede merkez koordinatlarını, yarıçapı ve diğer projelerle olası çakışmaları kontrol edin.
3. **Pin ve görünüm** — Pin görünümünü ayarlayın. Dışa aktarmadan önce toplam alanı (km²), analiz noktası sayısını ve kaç dosya oluşacağını kontrol edin.

Aynı işletme için başka bir bölge planlarken **Yeni katman için kopyala** seçeneğini kullanın. Müşteri grupları projeleri düzenler ve erişim yetkilerini değiştirmez.

### Çok merkezli dağılım ve katman kontrolü

- **Bölge seçimi** — İl veya ilçe arayın ya da 81 il listesinden hızlı seçim yapın. Merkezler yaklaşık olduğu için konumu haritada kontrol edin. Haritaya tıklayarak merkezi değiştirebilirsiniz.
- **Nokta paylaşımı** — Ana merkez dahil en fazla 20 merkez seçebilirsiniz. Toplam nokta sayısı merkezler arasında eşit paylaştırılır. Örneğin 2.000 noktalı bir projede dört merkezin her birine 500 nokta düşer.
- **Çakışma kontrolü** — Minimum mesafeyi ve kontrol edilecek katmanları seçin. Önizlemede çakışma görünürse **Çakışmaları gider** düğmesini kullanıp sonucu yeniden kontrol edin.
- **Veri aktarımı** — Projenin JSON yedeğini alın. Eski CSV dosyalarını Google My Maps için WKT biçimine dönüştürebilir, dosyadaki başlık ve bilgileri koruyabilirsiniz.

</details>

<a id="seo-araclari"></a>
## SEO Araçları

**15 araç ve 6 kısayol** aynı ekranda. WordPress panelinde **EBGeoRank PRO → SEO Araçları** yolunu izleyin. Kayıtlı işletmenizi seçin veya bilgileri elle girin. Araçları adlarıyla arayabilir ya da kategoriye göre filtreleyebilirsiniz. Bu ekranda yaptığınız geçici değişiklikler kayıtlı projeyi değiştirmez.

<details>
<summary>15 aracın kullanım örneklerini ve 6 kısayolu göster</summary>

| Araç | Nasıl kullanılır? |
| --- | --- |
| Google puan hesaplama | Mevcut puanı, yorum sayısını ve hedefi girin. Araç, tamamı beş yıldız olan yeni değerlendirmeler varsayımıyla tahmini sayıyı hesaplar. |
| Yorum bildirme kontrolü | Kişisel bilgi, tehdit, reklam ve ilgisiz içerik için gözlemlerinizi işaretleyin. |
| Sahte yorum kontrolü | Benzer metinleri, zamanlamayı ve hizmet uyuşmazlıklarını değerlendirin. Bulgular tek başına sahtecilik kanıtı oluşturmaz. |
| Yorum cevap oluşturucu | Olumlu yorum, eleştiri veya öneri için kişiselleştirilebilir Türkçe yanıt hazırlayın. |
| Yorum isteme mesajı | İşletme adı ve yorum bağlantısıyla WhatsApp veya SMS metni oluşturun. |
| Askıya alma tanısı | İsim, adres, mükerrer kayıt ve doğrulama bildirimlerini bir kontrol listesiyle inceleyin. |
| Sahte işletme bildirme | Şüpheli kayıtlar için doğrulanması gereken bilgileri belirleyin. |
| Açıklama oluşturucu | İşletme adı, hizmetler ve bölgeden karakter sayısıyla birlikte bir tanıtım taslağı alın. |
| NAP tutarlılık kontrolü | İki kaydın işletme adını, adresini ve telefonunu karşılaştırın. |
| Görünürlük kontrolü | Ölçtüğünüz sıraları girin. İlk 3, 10 ve 20 içindeki oranları ve bulunamayan konumları görün. |
| Yerel SEO denetimi | Yapıştırdığınız HTML’de başlık, açıklama, H1, kanonik adres, görsel alt niteliği, telefon ve JSON-LD öğelerini inceleyin. |
| AI bot erişim kontrolü | Yapıştırdığınız robots.txt metnindeki bot kurallarını listeleyin. Canlı erişim ayrıca doğrulanmalıdır. |
| Platform kontrolü | Google Maps, Instagram, Facebook, LinkedIn, Yandex Maps ve Apple Maps aramalarından doğruladığınız kayıtları işaretleyin. |
| Yerel işletme Schema | İşletme bilgilerinden LocalBusiness JSON-LD kodu üretin. Koordinat eklemek isteğe bağlıdır. |
| İşletme profili sözlüğü | NAP, GeoGrid, KML, EXIF ve diğer terimleri arayın. |

**Kısayollar** profil sağlık testi, yorum bağlantısı ve QR kodu, rakip analizi, hizmet bölgesi planlama, harita pinleme ve Geotag Studio ekranlarını açar.

Örneğin görünürlük kontrolüne `1, 7, 3, 0` girildiğinde dört konumdan ikisi ilk üçtedir (%50). Sıfır, işletmenin bulunamadığı konumu belirtir. Sıralamaları kullanıcı girer. Kontrol listeleri otomatik bildirim göndermez.

</details>

## 🎁 7 Gün Ücretsiz Deneyin

EBGeoRank PRO'yu satın almadan önce kendi WordPress sitenizde deneyimlemek için ücretsiz deneme lisansı talep edebilirsiniz.

- Kredi kartı gerekmez.
- Satın alma zorunluluğu yoktur.
- Alan adına özel deneme lisansı.
- Otomatik ücretlendirme yoktur.

[Ücretsiz deneme talep et](https://www.ebportfolyo.com/georank-indir/#georank-trial)

<a id="lisans-paketleri"></a>
## 💳 Lisans Paketleri

> **En düşük aylık maliyet · 5 ay**
>
> Aylık **1.100 TL**’ye denk gelir. Beş kez tek aylık lisans almaya göre toplam **2.000 TL** tasarruf edersiniz.

| Lisans süresi | Paket fiyatı | Aylık ortalama | Toplam tasarruf |
| :--- | ---: | ---: | ---: |
| 1 ay | 1.500 TL | 1.500 TL | — |
| 2 ay | 2.750 TL | 1.375 TL | 250 TL |
| 3 ay | 3.750 TL | 1.250 TL | 750 TL |
| 4 ay | 4.750 TL | 1.187,50 TL | 1.250 TL |
| **5 ay** | **5.500 TL** | **1.100 TL** | **2.000 TL** |

Aylık ortalama, paket fiyatının kullanım süresine bölünmesiyle hesaplanır. Tasarruf hesabında tek aylık lisansın **1.500 TL** olan fiyatı esas alınır.

[**Süre seç ve satın al →**](https://www.ebportfolyo.com/?eb_sayfa=georank-pro#gr-prices) · [Lisanslı ürünü indir](https://www.ebportfolyo.com/georank-indir/)

## ⚙️ Kurulum

1. Lisansınızı oluşturun.
2. Resmî indirme merkezinden ZIP dosyasını indirin.
3. WordPress yönetim panelinden eklentiyi yükleyin.
4. Eklentiyi etkinleştirin.
5. Alan adınıza özel lisans anahtarınızı girin.
6. EBGeoRank PRO → İşletmelerim bölümünden bir proje seçin veya yeni bir işletme oluşturun.

<a id="surumler"></a>
## 📦 Sürüm Geçmişi / Changelog

### v10.0.0 — GeoGrid Harita ve raporlama

- Tam ekran GeoGrid, gece ve gündüz görünümü, daraltılabilir menü ve ölçüm ilerleme çubuğu eklendi.
- Manuel sıralama kayıtlarına mahalle ve rakip alanları, ilk 5 grafiği, yan yana karşılaştırma ve bölgesel öneriler eklendi.
- Logolu PDF çıktısı ve isteğe bağlı e-posta özeti eklendi.
- 9.x sürümündeki ücretli sorgular ve haftalık otomatik taramalar kaldırıldı. Güncelleme sırasında bekleyen işler silinir. Tamamlanmış taramalar arşivde korunur.

### v8.0.4 — Geotag Studio

- Yazar, telif, ortak başlık ve açıklama alanları eklendi. Fotoğraf kartındaki özel metinler önceliklidir.
- İşletme adının yazım biçimi korunur. Etiket sınırı 6’dan 30’a çıkarıldı.
- Kaynak JPEG başlığı, açıklaması, etiketleri, yazarı ve telif bilgileri isteğe bağlı korunabilir. GPS ve tarih ayrı ayarlanır.

<details>
<summary>Önceki sürümleri göster</summary>

### v8.0.3 — WordPress yönetim menüsü

- Sol menü için 20 × 20 piksel hareketli simge eklendi. Boyut kuralı tüm yönetim ekranlarında uygulanarak menü taşması giderildi.

### v8.0.2 — Eklenti ve güncelleme ekranları

- Kare GIF, eklenti listesi ve güncelleme satırına eklendi. Görsel adresleri sürüm numarasıyla yenilendi.

### v8.0.1 — EBGeoRank PRO

- GeoRank PRO adı EBGeoRank PRO olarak güncellendi. Yatay hareketli logo, kare simge ve sabit logo eklendi.

### v8.0.0 — SEO Araçları

- Kayıtlı işletme seçimi, kategori filtreleri, arama, 15 yeni araç ve 6 kısayol eklendi.
- ZIP içindeki dosyaların tarihi dışa aktarma zamanını gösterecek şekilde düzeltildi.

### v7.1.1 — İşletme araması ve fotoğraf türleri

- İşletme adı aramasında kayıtlı eşleşmelere öncelik verildi. Fotoğraf türü listesi ve seçim düğmeleri düzeltildi.

### v7.1.0 — Hizmet alanı ve fotoğraf verileri

- Yarıçapa göre konum önerileri, nokta önizlemesi, sektör önerileri ve isteğe bağlı Google Maps araması eklendi.
- XMP ve IPTC yazımı, saat dilimi, GPS zamanı, özel sıkıştırma, karanlık ve netlik uyarıları eklendi.

### v7.0.1 — Fotoğraf iş akışı

- Altı adımlı ekran, fotoğraf kartları, kategori sayaçları ve indirme özeti düzenlendi.

### v7.0.0 — Geotag Studio

- Toplu fotoğraf hazırlama, EXIF görüntüleme ve temizleme, QR kodu ve profil öz değerlendirmesi eklendi.
- JPEG, WebP, ZIP, CSV, KML, HTML ve XML çıktıları kullanıma sunuldu.

### v6.5.1 — Çoklu Bölge ve Harita Yöneticisi

- İl ve ilçe bazında bağımsız pin ayarları ve hazır Afyon–Konya örneği.
- Bölge başına ayrı KML veya tüm bölgeler için tek KML indirme.
- KML, KMZ ve CSV içe aktarma, katman yönetimi ve nokta düzenleme.
- Harita projelerini WordPress’te kaydetme ve kısa kodla yayımlama.

### v6.4.1 — Özellik özeti

- İl ve ilçe araması, haritadan merkez seçimi ve çok merkezli nokta dağılımı.
- Minimum mesafe ayarı, katmanlar arası çakışma kontrolü ve düzeltme aracı.
- JSON yedekleme ve eski CSV dosyalarındaki koordinatları WKT’ye dönüştürme.
- Ayarlar bölümünde tarayıcıya kaydedilen **Sıkı tablo düzeni** seçeneği.

### v6.3.0 — Pin Oluşturucu
- Üç adımlı proje kurulumu ve yeni katman için proje kopyalama.
- Müşteriye göre gruplama, anahtar kelime önerileri ve başlık oluşturma.
- Dağılım önizlemesinde merkez, kontrol edilen proje ve çakışma sayıları.

### v6.0.1 — 26 Aralık 2026
- WordPress güncelleme ekranına EBGeoRank PRO marka logosu eklendi.
- Güncelleme bilgileri iyileştirildi.

### v6.0.0
- Birleşik yönetim merkezi.
- 500 km yarıçap ve 20.000 pin kapasitesi.
- Kare, üçgen ve yıldız dağılımları.
- Özel alan çizimi ve güzergâh planlama.
- Pin simgesi ve boyutu, toplu hariç tutma.
- Logolu PDF raporları ve WhatsApp taslakları.
- Güncelleme düğmesi.

### v5.4.0
- Yeni yönetim paneli ve işletme yönetimi.
- Otomatik güncelleme ve lisans doğrulama.
- GeoGrid, rakip ve anahtar kelime takibi.
- Mobil iyileştirmeler ve ZIP bütünlük kontrolü.

### v5.2.0 — Advanced Mapping
- Dairesel grid, katmanlı yarıçap ve önizleme.
- KML/CSV dışa aktarma, proje kayıtları ve HTML raporları.

### v5.1.1
- Önceki yayımlanan sürüm; ayrıntılı değişiklik notları mevcut değil.

</details>

<a id="yol-haritasi"></a>
## Yol haritası

### Harita Yöneticisi için geliştirme önerileri

Aşağıdaki maddeler gelecek sürümler için değerlendiriliyor.

- Harita Yöneticisi’nde içe aktarılan pinlerin boyutunu ve saydamlığını ayarlama
- Yakınlaştırma düzeyine göre otomatik pin gruplandırma
- Nokta yoğunluğu için ısı haritası
- Koordinatlardan mahalle adını otomatik belirleme

<a id="english"></a>
## 🌐 English Overview

EBGeoRank PRO is a commercial WordPress plugin developed by EB Portfolyo for local SEO management, service area planning, manual ranking records, competitor tracking and client reporting.

[Start a 7-day trial](https://www.ebportfolyo.com/georank-indir/#georank-trial) · [Compare license terms](https://www.ebportfolyo.com/?eb_sayfa=georank-pro#gr-prices)

**New in 10.0.0** — Enter rankings manually at up to 441 locations, individually or in bulk. Compare matching grids side by side, track the share of measured locations in the top five and record neighborhoods and competitors. Add a client logo, print to PDF or send an optional email summary. The dashboard includes a collapsible menu, dark mode and a full-screen grid. No paid ranking API is required. The plugin does not fetch Google rankings automatically. Demo values cannot be saved as measurements.

**Geotag Studio in 8.0.4** — Set a custom author and copyright notice, apply shared titles and descriptions, or override them per photo. Keep supported JPEG text fields and use up to 30 keywords per image. GPS and date settings remain separate.

<details>
<summary>Explore the features and export options</summary>

### Key Features

- Version 8.0.3 introduced the EBGeoRank PRO branding and a dedicated animated WordPress menu icon.
- The SEO hub includes 15 tools and 6 shortcuts for reviews, listing checks, manual visibility metrics, HTML and robots.txt analysis, and LocalBusiness JSON-LD.
- Geotag Studio prepares JPEG metadata, optional WebP copies, map exports and image sitemaps in the browser. Confirm suggested locations before export.

- Multi-region planning for up to 100 regions and 10,000 points in total, with separate radius, point count and marker settings per region
- Separate or combined KML exports
- Map Manager with KML, KMZ and CSV import, point editing and visible-layer export
- Saved WordPress maps with shortcode publishing (visible layers include descriptions and contact details)
- Service area mapping
- Google My Maps export
- Manual local ranking records
- Competitor and keyword tracking
- Performance comparison
- Three-step pin generator with keyword suggestions and title generation
- Client grouping and project duplication for new layers
- Distribution preview with overlap checks, total area, point and file counts
- Province and district search, with up to 20 centers sharing the point total evenly
- Minimum point spacing and cross-layer overlap correction
- JSON project backups and CSV-to-WKT conversion for Google My Maps
- Compact table layout saved in the browser
- Project management
- Client reporting
- Domain-based licensing

A 7-day free trial is available upon request.

</details>

## ⚠️ Important Information

Haritalandırma noktaları şematik analiz noktalarıdır. Gerçek işletme adresleri değildir. Sıralama kayıtları manuel ölçüm verileriyle çalışır. Google sıralama artışı garanti edilmez.

## 🔗 Resmî Bağlantılar
- [EBGeoRank PRO ürün sayfası](https://www.ebportfolyo.com/?eb_sayfa=georank-pro)
- [EB Portfolyo Web Sitesi](https://www.ebportfolyo.com/)
- [EBGeoRank PRO İndirme Merkezi](https://www.ebportfolyo.com/georank-indir/)
- [WhatsApp İletişim](https://wa.me/905432525677)

## 👨‍💻 Geliştirici

**Erkan Bülbül**

**EB PORTFOLYO / SOFTWARE**

Tasarım · Markalaşma · Dijital

📍 Afyonkarahisar, Türkiye

📞 +90 543 252 56 77

📧 ebportfolyo@ebportfolyo.com

---

Bu GitHub deposu ürün tanıtımı ve dokümantasyon amacıyla oluşturulmuştur. Ticari eklentinin kaynak kodları ve kurulum dosyaları bu depoda yayımlanmaz.

© 2026 EB Portfolyo.

**EBGeoRank PRO — Local SEO Intelligence**

<details>
<summary>Logo ve simge dosyaları</summary>

| Eklenti simgesi | Yönetim menüsü | Yatay logo |
| :---: | :---: | :---: |
| <img src="./assets/ebgeorank/icon.gif" width="72" alt="Kare EBGeoRank işareti"> | <img src="./assets/ebgeorank/menu.gif" width="20" alt="Menü simgesi"> | <img src="./assets/ebgeorank/logo.png" width="225" alt="EBGeoRank PRO sabit logo"> |
| [256 × 256 GIF](assets/ebgeorank/icon.gif) | [20 × 20 GIF](assets/ebgeorank/menu.gif) | [Hareketli GIF](assets/ebgeorank/logo.gif) · [Sabit PNG](assets/ebgeorank/logo.png) |

</details>
