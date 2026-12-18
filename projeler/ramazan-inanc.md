[Eray Ülgen](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.md) / Kodpit Teknoloji · Yazılım stajı  ·  **Türkçe** · [English](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/ramazan-inanc.en.md)

# Ramazan İnanç Hair Art Studio

**Çevrim içi randevu ve salon yönetimi · Denizli**

Kodpit’teki stajımda Ramazan İnanç Hair Art Studio için bir randevu sistemi geliştirdim. Müşteri üye olmadan hizmet, uzman ve saat seçebiliyor. Salon ekibi gelen talepleri, günlük takvimi ve bekleme listesini aynı panelden yönetiyor.

![Ramazan İnanç Hair Art Studio randevu sayfasında hizmet, uzman, zaman ve onay adımları](../gorseller/ramazan-inanc/randevu.jpg)

## Seçilen hizmet takvimi nasıl değiştiriyor?

Saç kesimi 60 dakika, saç ve sakal tasarımı 75 dakika sürüyor. Bir uzmanın takviminde 14.00 ile 15.00 arası boşsa bu aralığa yalnızca ilk hizmet sığıyor. Uygun saatleri hesaplarken hizmetin süresini ve uzmanın takvimini birlikte değerlendirdim.

![Hizmet seçiminde saç kesimi, saç ve sakal tasarımı ile sakal tasarımının süreleri](../gorseller/ramazan-inanc/hizmet.jpg)

*Hizmet seçimi · Müşteri işlem süresini ve ücreti seçim yapmadan önce görebiliyor. Görüntüler geliştirme dönemine ait.*

Müşteri belirli bir uzmanı seçebiliyor ya da **İlk müsait uzman** seçeneğiyle ilerleyebiliyor. Uygun bir saat bulamadığında en yakın boş tarihi arayabiliyor.

![Takvimde seçili günün uygun saatleri ve 60 dakikalık saç kesiminin özeti](../gorseller/ramazan-inanc/takvim.jpg)

## İki müşteri aynı saati seçerse

İki kişi aynı uzmanın 14.00 randevusunu aynı anda açabilir. Çevrim içi talepler kaydedilirken aynı zaman aralığı için yalnızca bir kaydın oluşmasını sağladım. Salon çalışanı ise gerektiğinde takvime elle çakışan randevu ekleyebiliyor.

## İptal edilen randevunun yerini doldurmak

Bir randevu iptal edildiğinde salon ekibi açılan saate uygun bekleme listesini görüyor. Hizmet süresi, uzman tercihi ve müşterinin uygun olduğu zaman aralığı eşleşen adaylar listeleniyor.

Yönetici bir müşteriye teklif gönderdiğinde sistem o saati **15 dakika** ayırıyor. Müşteri bağlantı üzerinden kabul ederse randevu kesinleşiyor. Süre dolarsa saat yeniden açılıyor ve müşteri başka saatler için listede kalıyor.

## Test sonuçları

**13/13 test geçti.** Sekiz takvim testi hizmet sürelerini, molaları ve uygun başlangıç saatlerini kapsıyor. Beş PostgreSQL testi aynı anda gelen talepleri kontrol ediyor. Aynı uzman ve saat için iki çevrim içi istek gönderildiğinde tek randevu kaydedildi.

**Teknolojiler** · TypeScript, React, Vite, NestJS, Prisma, PostgreSQL, Jest, Playwright

[← Tüm projeler](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.md) · [Test kapsamı](https://github.com/ErayUlgen/ErayUlgen/blob/main/testler.md) · [Yapay Zeka Destekli Yaşam Koçu →](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/yasam-kocu.md)
