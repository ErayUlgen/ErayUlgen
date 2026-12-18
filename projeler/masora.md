[Eray Ülgen](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.md) / Argede Bilişim Teknolojileri · Yazılım stajı  ·  **Türkçe** · [English](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/masora.en.md)

# Masora

**QR menü, ortak sepet ve restoran sipariş yönetimi**

Aynı masadaki üç kişi garson beklemeden QR kodu okutup telefonlarından ortak sepete ürün ekliyor. Mutfağa tek bir sipariş gidiyor. Argede’deki stajımda bu akışın müşteri, servis ve mutfak ekranları arasında tutarlı çalışması için sepet düzenleme, yetki devri ve sipariş takibi üzerinde çalıştım.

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

## Test sonuçları

**Yedi senaryo hem Chromium’da hem WebKit’te geçti.** Ortak sepet, siparişi kimin gönderebildiği ve QR kodla katılımdan hesabın kapanmasına kadar sipariş akışı bu kontroller arasında. İlk turda zaman aşımına uğrayan katılımcı testini güncel ekran akışına uyarlayıp tekrar çalıştırdım.

**Teknolojiler** · TypeScript, React, NestJS, PostgreSQL, Prisma, Socket.IO, Playwright

[← Tüm projeler](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.md) · [Test kapsamı](https://github.com/ErayUlgen/ErayUlgen/blob/main/testler.md) · [ShiftSync →](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/shiftsync.md)
