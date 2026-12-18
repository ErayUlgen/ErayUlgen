[Eray Ülgen](https://github.com/ErayUlgen) / Üniversite projesi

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

Mesai takibi için **28 otomatik test senaryosu** yazdım. Başka şubeye ait QR kodla giriş, süresi geçmiş kod, aynı vardiyaya ikinci kez giriş ve erken çıkış bu senaryolar arasında.

**Teknolojiler** · TypeScript, React, React Native, Expo, NestJS, PostgreSQL, Prisma, Jest

[← Tüm projeler](https://github.com/ErayUlgen) · [SATIR BACKS →](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/satir-backs.md)
