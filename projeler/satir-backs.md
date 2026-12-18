[Eray Ülgen](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.md) / Kodpit Teknoloji · Yazılım stajı  ·  **Türkçe** · [English](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/satir-backs.en.md)

# SATIR BACKS

**Restoran web sitesi, dijital menü ve rezervasyon yönetimi**

Ziyaretçiler menüyü inceleyip rezervasyon talebi bırakabiliyor. Restoran ekibi de aynı sistemden ürünleri, kampanyaları ve talepleri yönetebiliyor. Kodpit’teki stajımda sitenin ziyaretçi sayfalarını Next.js ile geliştirdim ve içerik yönetimini Payload CMS ile kurdum.

![SATIR BACKS ana sayfasında restoranın öne çıkan yemekleri ve menü bağlantısı](../gorseller/satir-backs/anasayfa.png)

## Menüye yeni bir ürün eklemek

İşletme çalışanı yönetim panelinde ürünün adını, fotoğrafını ve kategorisini güncelliyor. Böylece menüde bir değişiklik yapmak için geliştiricinin site koduna müdahale etmesi gerekmiyor.

![Menüde fotoğraflarıyla birlikte şırdan, ekmek arası et kavurma ve mercimek çorbası](../gorseller/satir-backs/menu.png)

*Menü · Öne çıkan ürünlerin her biri ziyaretçiyi ilgili menü bölümüne götürüyor.*

## Rezervasyon talebi ile onay arasındaki fark

Ziyaretçi kişi sayısını, tarihi ve saati seçip iletişim bilgilerini bırakıyor. Restoran ekibi gelen talebi panelde inceleyip uygunluğa göre yanıtlıyor.

![Rezervasyon sayfasında gün, saat, kişi sayısı ve iletişim bilgilerini isteyen boş form](../gorseller/satir-backs/rezervasyon.png)

### Gönder düğmesine iki kez basılırsa

Bağlantı yavaşken aynı talep sunucuya iki kez ulaşabilir. Gönderim daha önce kaydedildiyse önceki sonucu kullanarak ikinci bir kayıt açılmasını önledim. Bağlantı sorunu yaşandığında form alanlarını korudum. Ziyaretçi bilgilerini yeniden yazmadan tekrar deneyebiliyor.

## Test sonuçları

**Menü ve rezervasyon kontrolleri geçti.** Yetkisi olmayan hesapların içerik değiştiremediğini kontrol ettim. Aynı rezervasyon talebini iki kez gönderdiğimde iki yanıtta da aynı referans döndü ve PostgreSQL’de tek kayıt oluştu.

**Teknolojiler** · Next.js, React, TypeScript, Payload CMS, PostgreSQL

[← Tüm projeler](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.md) · [Test kapsamı](https://github.com/ErayUlgen/ErayUlgen/blob/main/testler.md) · [Ramazan İnanç Hair Art Studio →](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/ramazan-inanc.md)
