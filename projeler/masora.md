[Eray Ülgen](https://github.com/ErayUlgen) / Argede Bilişim Teknolojileri · Yazılım stajı

# Masora

**QR menü, ortak sepet ve restoran sipariş yönetimi**

Aynı masadaki üç kişi kendi telefonundan sipariş veriyor. Mutfak tek bir sipariş alıyor. Argede’deki stajımda bu akışın müşteri, servis ve mutfak ekranları arasında tutarlı çalışması için sepet düzenleme, yetki devri ve sipariş takibi üzerinde çalıştım.

![Masora servis ekranında salon, teras ve bahçe masalarının anlık durumu](../gorseller/masora/salon.png)

*Servis ekranı · B3’te içecekler hazır. T4’te müşteri hesap istemiş. Servis ekibi iki durumu aynı planda görebiliyor.*

## Masadaki müşterinin gördüğü adımlar

<p align="center">
  <img src="../gorseller/masora/masa.png" width="31%" alt="Masaya katılma isteği ve sipariş sorumluluğunu devretme seçeneği">
  <img src="../gorseller/masora/kontrol.png" width="31%" alt="Siparişi göndermeden önce ürünlerin, notların ve tutarın kontrolü">
  <img src="../gorseller/masora/gecmis.png" width="31%" alt="Sipariş geçmişinde indirim, ikram ve masanın toplam tutarı">
</p>

*Soldan sağa masaya katılım, son kontrol ve sipariş geçmişi. Tutarlar farklı örnek siparişlere ait.*

## Birlikte sipariş verirken çözdüğüm üç sorun

**Başka biri sepete ürün eklerse yazdığım not silinir mi?**

Bir müşteri “soğansız” yazarken başka biri içecek eklediğinde sepet yenileniyordu. Not alanını ürün satırının sabit kimliğiyle eşleştirdim. Böylece kullanıcı henüz kaydetmediği metni kaybetmeden yazmaya devam edebiliyor.

**Siparişi kim gönderebilir?**

Masadaki sorumlu başka birine devir teklif edebiliyor. Karşı taraf kabul edene kadar yetki ilk kişide kalıyor. Kabulden sonra iki telefonun da yeni sorumluyu gösterdiğini ayrı tarayıcı oturumlarında doğruladım.

**Gönderim sırasında bağlantı kesilirse ne olur?**

Telefon yanıtı alamasa da mutfak siparişi almış olabilir. Ekran önce mevcut işlemin sonucunu sorguluyor. Yeniden göndermek gerekirse aynı işlem kimliğini kullanarak ikinci sipariş oluşmasını önlüyor.

## Nasıl doğruladım?

Yedi Playwright testiyle ortak sepetteki düzenleme yetkilerini, eşzamanlı değişiklikleri ve taslakların korunmasını kontrol ettim. Ayrı bir testte müşterinin QR kodla masaya katılmasından mutfağın siparişi hazırlamasına, servise ve hesabın kapanmasına kadar tüm süreci çalıştırdım.

**Teknolojiler** · TypeScript, React, NestJS, PostgreSQL, Prisma, Socket.IO, Playwright

[← Tüm projeler](https://github.com/ErayUlgen) · [ShiftSync →](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/shiftsync.md)
