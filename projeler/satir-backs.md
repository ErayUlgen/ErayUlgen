# SATIR BACKS

**Restoran web sitesi ve içerik yönetimi**  
[Eray Ülgen](https://github.com/ErayUlgen) · Kodpit Teknoloji’de yazılım stajı

Bir ziyaretçi menüyü inceleyip rezervasyon isterken restoran çalışanı aynı gün ürünleri güncelleyebilmeli ve gelen talebi görebilmeli. Next.js ile ziyaretçi sayfalarını, Payload CMS ile işletmenin kullanacağı yönetim ekranlarını hazırladım.

## Aynı sitenin iki kullanıcısı

| Ziyaretçi | İşletme |
| --- | --- |
| Menüde ürün ve kategorilere göz atar. | Ürünleri, kategorileri ve görselleri düzenler. |
| Kişi sayısı, gün ve saat seçerek rezervasyon talebi bırakır. | Talepleri panelde inceleyip uygunluğa göre yanıtlar. |
| Mekân bilgilerine ve sipariş seçeneklerine ulaşır. | Kampanya ve içerik bilgilerini günceller. |

## Bir talep iki kez gönderilirse

Telefonda yanıt gecikince ziyaretçi gönder düğmesine tekrar basabilir. Rezervasyon akışında aynı gönderimin daha önce kaydedilip kaydedilmediği kontrol ediliyor. Talep ikinci kez gelirse sistem mükerrer kayıt oluşturmadan önceki sonucu kullanabiliyor.

Form alanlarında hata varsa ziyaretçi eksik bilgileri düzeltebiliyor. Bağlantı sorunu yaşanırsa doldurulan alanlar korunuyor. Formun iletilmesi ile işletmenin rezervasyonu onaylaması ayrı aşamalar.

## İçerik yönetimi

Menü, kategori, kampanya ve rezervasyon kayıtlarını aynı yönetim panelinde topladım. Böylece ekip ürün bilgilerini güncellerken uygulamanın kaynak kodunu değiştirmeye ihtiyaç duymuyor.

**Teknolojiler** · Next.js, React, TypeScript, Payload CMS, PostgreSQL

[Diğer çalışmalarım](https://github.com/ErayUlgen)
