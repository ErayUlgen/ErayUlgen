[Eray Ülgen](README.md)  ·  **Türkçe** · [English](testler.en.md)

# Proje testleri

**18 Aralık 2026** · Geliştirme ortamı ve örnek veriler

Sonuçlar aşağıda adı geçen senaryoları kapsıyor. Veritabanı gerektiren kontroller için her projeye ayrı bir PostgreSQL test veritabanı ayırdım.

## [Masora](projeler/masora.md)

**Playwright · Chromium’da 7/7, WebKit’te 7/7.** Aynı yedi kullanıcı senaryosunu iki tarayıcı motorunda çalıştırdım.

İlk Chromium turunda altı senaryo geçti. Katılımcı testi, ad düzenleme alanını açmadan yazı yazmaya çalıştığı için zaman aşımına uğradı. Testin ayrı bir kopyasında sipariş istasyonlarını hazırladım, “Takma adını değiştir” düğmesini açtım ve kayıt bildirimini açık pencerede kontrol ettim. Uygulama kodunu değiştirmeden bu senaryoyu Chromium’da yeniden çalıştırdım. WebKit turunda da bu güncel test kopyasını kullandım.

- Bir müşteri QR kodla masaya katıldı, sipariş mutfakta hazırlanıp masaya servis edildi ve hesap kasada kapandı.
- İki tarayıcı aynı sepeti gördü. Her müşteri kendi eklediği ürünleri değiştirebildi.
- Sepet sorumluluğunun devri, geç katılım onayı, taslakların görünürlüğü, katılımcı yönetimi ve ürün seçenekleri ayrı ayrı kontrol edildi.

**Önceki çalışma** · 10 Kasım 2026’da GitHub Actions üzerinde çalışan 15 Playwright testi Chromium ve WebKit’te geçti. Aralık ayındaki seçili senaryoların kapsamı farklı. İki çalışmadaki sayıları toplamadım.

## [ShiftSync](projeler/shiftsync.md)

**Jest · 28/28 mesai testi geçti.** Vardiya başlama saatinden 11 dakika önce yapılan giriş reddedildi, 10 dakika önceki giriş kabul edildi. Aynı vardiyaya ikinci giriş, süresi dolmuş kodlar, başka şubenin QR kodu ve erken çıkış da kontrol edildi. Bu testler mesai servisinde veritabanı yanıtlarını taklit eder.

## [Ramazan İnanç Hair Art Studio](projeler/ramazan-inanc.md)

**8/8 takvim testi** · Hizmet süresi, öğle arası, kapalı saatler ve iki randevu arasındaki boşluklar kontrol edildi. Örneğin 10.45 ile 11.00 arasına bir saatlik işlem önerilmedi.

**5/5 PostgreSQL testi** · Aynı uzman ve saat için eşzamanlı iki çevrim içi istek tek kayıt üretti. Elle girilen randevu istisnası, bekleme listesi teklifleri, tek seferlik yönetici kararları ve iptal edilen saatin iki kez işlenmemesi de kontrol edildi.

## [SATIR BACKS](projeler/satir-backs.md)

**İki doğrulama betiği de geçti.** Menü kontrolü, içerik modelini ve yönetim yetkilerini kapsadı. Rezervasyon kontrolünde aynı form ikinci kez gönderildiğinde aynı referans döndü ve yalnızca bir kayıt oluştu. Aynı kimlikle değiştirilmiş içerik reddedildi. Rezervasyonlar önizleme modunda denendi.

## [Yapay Zeka Destekli Yaşam Koçu](projeler/yasam-kocu.md)

**24/24 birim testi** · Node.js ile misafir oturumu, dil seçenekleri, içerik kaydetme ve paylaşma gibi işlevler kontrol edildi.

**18/18 arayüz testi** · Vitest ile analiz, sonuç, giriş ve profil ekranları dâhil sekiz test dosyası çalıştırıldı. Bu sonuçlar web uygulamasına ait. Mobil uygulama ve duygu tahminlerinin doğruluğu bu çalışmanın dışında.

[← Profil ve projeler](README.md)
