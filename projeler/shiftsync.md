[Eray Ülgen](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.md) / Üniversite projesi  ·  **Türkçe** · [English](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/shiftsync.en.md)

# ShiftSync

**Vardiya planlama, çalışanlar arası takas ve mesai takibi**

Yönetici haftalık planı bilgisayarında hazırlıyor. Çalışan telefonundan vardiyasına bakıyor, gerekirse bir arkadaşıyla takas talebi açıyor. Yönetim panelini React, çalışan uygulamasını React Native ve Expo ile geliştirdim.

![Vardiya planında çalışanların görevleri, saatleri ve haftanın günleri](../gorseller/shiftsync/takvim.png)

*Haftalık plandan bir kesit · Görüntüler uygulamanın yerel sürümünden alındı. Altı çalışan ve 36 vardiyadan oluşan örnek veriler kullanıldı.*

## Haftalık planı yayımlamak

Yönetici şubeyi ve haftayı seçiyor. Önceki haftayı kopyalayabiliyor veya kayıtlı bir şablonla başlayabiliyor. Plan ekranı yayımlanan vardiyaları, bekleyen onayları ve uygunluk sorunlarını ayrı ayrı gösteriyor.

![Yönetim panelinde şube seçimi, yayın durumu, şablonlar ve vardiya planlama araçları](../gorseller/shiftsync/yayin.png)

<details>
<summary>Altı çalışanın haftalık planını tam boy incele</summary>

![ShiftSync yönetim ekranında örnek şubenin haftalık vardiya dağılımı](../gorseller/shiftsync/plan.png)

</details>

## Takasın yarıda kalmasını nasıl önledim?

Bir çalışan salı sabahı yerine cuma akşamı çalışmak istiyor. Arkadaşı kabul ettiğinde iki vardiya için de son kararı yönetici veriyor.

1. Aynı vardiya için ikinci bir açık talep oluşmasını engelledim.
2. Yönetici onay verirken çalışanların uygunluğunu ve talebin hâlâ geçerli olduğunu kontrol ettim.
3. İki atamayı ve onay kaydını Prisma ile tek bir PostgreSQL işleminde topladım. Bir adım başarısız olursa iki çalışanın da eski planı korunuyor.

## Bağlantı ve mesai kontrolleri

Telefon bağlantıyı kaybettiğinde çalışan, son indirilen takvimi sınırlı bir süre görmeye devam edebiliyor. Takas talebi ancak sunucudan yanıt geldikten sonra tamamlanmış görünüyor.

## Test sonuçları

**28/28 mesai testi geçti.** Vardiya 09.00’da başlıyorsa 08.49’daki giriş reddediliyor, 08.50’deki giriş kabul ediliyor. Jest ile bu sınırın iki tarafını, aynı vardiyaya ikinci kez girişi, süresi dolmuş QR kodu ve başka şubenin kodunu kontrol ettim.

**Teknolojiler** · TypeScript, React, React Native, Expo, NestJS, PostgreSQL, Prisma, Jest

[← Tüm projeler](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.md) · [Test kapsamı](https://github.com/ErayUlgen/ErayUlgen/blob/main/testler.md) · [SATIR BACKS →](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/satir-backs.md)
