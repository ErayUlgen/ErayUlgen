[Eray Ülgen](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.md) / Lisans tezi  ·  **Türkçe** · [English](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/yasam-kocu.en.md)

# Yapay Zeka Destekli Yaşam Koçu

**Pamukkale Üniversitesi · Bilgisayar Mühendisliği lisans tezi**

Kullanıcı gününü birkaç cümleyle anlatıyor veya bir fotoğraf seçiyor. Uygulama, o anki ruh hâline uygun müzik, film ve kitaplar öneriyor. Kullanıcı önerileri değerlendirebiliyor ve geçmiş sonuçlarına dönebiliyor.

![Analiz ekranında örnek bir günlük notu ve fotoğraf seçimi](../gorseller/yasam-kocu/analiz.png)

*Kullanıcı isterse yazdığı nota bir fotoğraf ekleyebiliyor.*

## Bir nottan dinleme listesine

Analiz servisi metni ve varsa fotoğraftaki yüz ifadesini değerlendiriyor. Web uygulaması ve servis aynı 12 duygu kategorisini kullanıyor. Kullanıcı Spotify, TMDB ve Google Books üzerinden bulunan önerileri müzik, film ve kitap sekmelerinde görüyor.

![Örnek analizde Mutlu kategorisi, müzik önerileri ve diğer içerik sekmeleri](../gorseller/yasam-kocu/oneriler.png)

*Örnek verilerle çalışan sonuç ekranı. Ruh hâli tahmini yalnızca içerik önerilerini kişiselleştirmek için kullanılıyor.*

## İki kişilik ekipte iş bölümü

**Sekiz web ekranını React ile, mobil uygulamayı Flutter ile geliştirdim.** Analiz, sonuç, geçmiş ve profil ekranlarını her iki uygulamada da aynı servislerle çalışacak şekilde bağladım.

Ekip arkadaşım sunucu uygulaması, kimlik doğrulama, analiz geçmişi ve öneri servislerini geliştirdi. İki uygulamayı .NET API’sine birlikte bağladık. Misafir olarak analiz yapan bir kullanıcının hesap açtıktan sonra aynı oturumdaki sonuçlarına erişebildiğini kontrol ettik.

## Test sonuçları

**Web uygulamasında 42/42 test geçti.** 24 birim testinde misafir oturumu, içerik kaydetme ve dil seçenekleri gibi işlevleri kontrol ettim. 18 arayüz testinde analiz, sonuç ve hesap ekranları da yer aldı. Flutter uygulaması bu sayıya dâhil değil.

**Teknolojiler** · React, Vite, Flutter, Dart, Riverpod, .NET API, Vitest

[← Tüm projeler](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.md) · [Test kapsamı](https://github.com/ErayUlgen/ErayUlgen/blob/main/testler.md) · [Masora →](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/masora.md)
