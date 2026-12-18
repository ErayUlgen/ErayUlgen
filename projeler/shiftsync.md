# ShiftSync

**Vardiya planlama ve mesai takibi**  
[Eray Ülgen](https://github.com/ErayUlgen) · Üniversite projesi

Bir çalışan vardiyasını değiştirmek istiyor. Telefonda talep açıyor, bir ekip arkadaşı değişimi kabul ediyor ve yönetici son kararı veriyor. Bu akış için React ile yönetim ekranlarını, React Native ve Expo ile çalışan uygulamasını geliştirdim.

## Bir vardiya takası nasıl tamamlanıyor?

| Aşama | Beklenen davranış |
| --- | --- |
| Talep | Aynı vardiya için ikinci bir aktif talep açılmıyor. |
| Değerlendirme | Yeni çalışanın uygunluğu ve talebin güncel durumu kontrol ediliyor. |
| Onay | İki çalışanın vardiyası ve talebin durumu birlikte kaydediliyor. |

### Üç kayıt, tek işlem

Bir takasın yarıda kalması bir çalışanı iki vardiyaya atarken diğerini açıkta bırakabilir. NestJS servisinde iki atamayı ve yönetici onayını Prisma üzerinden tek bir PostgreSQL işlemine bağladım. Adımlardan biri başarısız olursa değişikliklerin tamamı geri alınıyor.

### Bağlantı zayıfsa

Mobil uygulama kullanıcının son başarılı okuma sonuçlarını sınırlı süre saklıyor. Bağlantı koptuğunda çalışan en son indirilen takvimi görebiliyor. Değişiklik talebi ise sunucudan onay gelmeden tamamlandı sayılmıyor.

### Mesai kontrolleri

Mesai servisi için 28 otomatik test senaryosu yazdım. Başka şubeye ait QR kodla giriş, süresi dolan kod, aynı vardiyaya ikinci kez giriş ve erken çıkış bunların arasında.

**Teknolojiler** · TypeScript, React, React Native, Expo, NestJS, PostgreSQL, Prisma, Jest

[Diğer çalışmalarım](https://github.com/ErayUlgen)
