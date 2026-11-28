ETİ BAKIR GÖREVLENDİRME FORMU – MOBİL SÜRÜM
==========================================

Bu klasör, eski Windows Forms uygulamasının mobil uyumlu web/PWA sürümüdür.
Aynı arayüz iPhone, Android, tablet ve bilgisayarda kullanılabilir.

ÖZELLİKLER
----------
- Telefon ekranlarına uyumlu arayüz.
- Personel adı eklendiğinde cihaz hafızasına otomatik kaydetme.
- Araç plakası eklendiğinde cihaz hafızasına otomatik kaydetme.
- Görev yeri, işlem türü, görev tarihi/saati, açıklama.
- Birden fazla personel ve araç seçimi.
- Malzeme listesi, Kime/CC ve otomatik konu/gövde önizlemesi.
- Telefonun varsayılan e-posta uygulamasında taslak açma (mailto).
- Şablon kaydetme/yükleme, geçmiş kaydı ve eski kaydı forma alma.
- Personel/plaka/görev yeri/işlem türü yönetimi.
- JSON yedek alma ve yedekten geri yükleme.
- İnternet bağlantısı kesilse de daha önce açılmış PWA olarak çalışma (service worker).
- Kaynak paketteki Eti Bakır logosu kullanılmıştır.

ÇALIŞTIRMA
----------
1) Klasör içeriğini bir web sunucusuna (HTTPS) yükleyin. Örnek: kurum içi web sunucusu veya HTTPS destekleyen statik web barındırma.
2) Telefonda yayınlanan HTTPS adresini açın.
3) iPhone: Safari > Paylaş > Ana Ekrana Ekle.
4) Android: Chrome > menü (⋮) > Uygulamayı yükle / Ana ekrana ekle.
5) İlk açılışta uygulama dosyalarının yüklenmesi için internet bağlantısı gerekir. Sonrasında PWA önbellekten açılabilir.

ÖNEMLİ VERİ SAKLAMA NOTU
------------------------
Personel, plaka, ayar, şablon ve geçmiş bilgileri localStorage ile o cihazın o tarayıcısında saklanır.
- Aynı uygulamayı iPhone ve Android'de açmak verileri otomatik ortaklaştırmaz.
- Tarayıcı verileri temizlenirse kayıtlar silinebilir.
- Düzenli olarak Ayarlar / Yedek > Veriyi Dışa Aktar ile JSON yedeği alın.
- Diğer telefona geçerken JSON yedeğini aktarın ve içe alın.
- Ortak/çok kullanıcılı veri tabanı senkronizasyonu bu pakette bulunmamaktadır; bunun için sunucu ve kullanıcı yetkilendirmesi gerekir.

E-POSTA GÖNDERİMİ
-----------------
Uygulama e-postayı doğrudan sunucudan göndermez. Cihazın e-posta uygulamasında yeni taslak açar.
Uzun e-posta metinlerinde mobil işletim sistemi veya e-posta uygulaması mailto bağlantı uzunluğunu sınırlayabilir. Bu durumda “Metni Kopyala” kullanılarak metin e-posta gövdesine yapıştırılabilir.

GELİŞTİRME / TEST
-----------------
- index.html: arayüz
- app.js: iş kuralları ve yerel veri saklama
- manifest.webmanifest: PWA tanımı
- sw.js: çevrimdışı önbellek
- logo.png, icon-192.png, icon-512.png: logo ve uygulama simgeleri

Bu bir web/PWA uygulamasıdır; App Store veya Google Play'den dağıtılan imzalı yerel IPA/APK değildir.
