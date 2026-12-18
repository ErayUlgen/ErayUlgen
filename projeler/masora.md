# Masora

**QR menü ve restoran sipariş yönetimi**  
[Eray Ülgen](https://github.com/ErayUlgen) · Argede Bilişim Teknolojileri’nde yazılım stajı

Bir masada üç kişi menüyü kendi telefonundan açıyor. Biri yemeğine not yazarken diğeri içecek ekliyor. İkisi de aynı sepeti görüyor. Masora, her kişinin kendi satırını düzenlemesine ve siparişin tek bir kişi tarafından gönderilmesine izin veriyor.

## Masadan mutfağa

| Adım | Kullanıcı ne görüyor? |
| --- | --- |
| Katılım | QR kodunu okutan müşteri masanın menüsüne ve ortak sepete ulaşıyor. |
| Sipariş | Masadakiler ürünlerini ekliyor. Sipariş sorumlusu son kontrolü yapıyor ve siparişi gönderiyor. |
| Hazırlık | Mutfak ve bar kendi fişlerini takip ediyor. Servis ekibi hazır olan ürünleri ilgili masaya götürüyor. |
| Kapanış | Personel hesap talebini alıyor. Ödeme restoranın kendi POS cihazında tamamlanıyor. |

## Staj sırasında çözdüğüm üç sorun

### Yazarken silinen sipariş notu

Bir müşteri ürün eklediğinde sepetin tamamı güncelleniyordu. Başka bir müşterinin henüz kaydetmediği not bu sırada kaybolabiliyordu. Ekrandaki satırı sepetin genel sürümü yerine ürün satırının sabit kimliğiyle eşleştirdim. Böylece ilgisiz bir güncelleme yazı alanını sıfırlamıyor.

### Siparişi kimin göndereceği

Masadaki kişi, sipariş sorumluluğunu başka bir müşteriye teklif edebiliyor. Alıcı kabul edene kadar yetki önceki kişide kalıyor. İki ayrı tarayıcı oturumunda, kabulden sonra her iki tarafın da güncel yetkiyi gördüğünü kontrol ettim.

### Bağlantı kesildiğinde ikinci sipariş riski

Bir yanıtın telefona ulaşmaması siparişin mutfağa iletilmediği anlamına gelmiyor. Gönderim ekranında önce mevcut işlemin sonucu sorgulanıyor. Tekrar denemek gerekirse aynı işlem anahtarı kullanılıyor.

## Doğrulama

Ortak sepette düzenleme yetkilerini, eşzamanlı not değişikliklerini ve taslakları yedi Playwright testiyle kontrol ettim. Ayrı bir uçtan uca senaryoda müşterinin QR ile katılmasından mutfak hazırlığına, teslimata ve hesabın kapanmasına kadar tüm akışı doğruladım.

**Teknolojiler** · TypeScript, React, NestJS, PostgreSQL, Prisma, Socket.IO, Playwright

[Diğer çalışmalarım](https://github.com/ErayUlgen)
