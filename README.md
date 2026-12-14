<div align="center">

# 🦷 DentaCare Klinik Yönetimi – İndirme

**Diş klinikleri için şifreli, internetsiz çalışan Windows masaüstü uygulaması**

[**⬇️ En son sürümü indir (DentaCare-Kurulum.exe)**](https://github.com/efeevgalli/dentacare-surumler/releases/latest)

![Gösterge paneli](img/gosterge-paneli.png)

</div>

> Bu depo yalnızca **kurulum dosyalarını** ve kullanım rehberini içerir. Uygulama **lisans kodu ile** çalışır; lisans için satıcınızla iletişime geçin.
>
> ⚠️ Uygulama kişisel sağlık verisi işler. Gerçek klinik kullanımından önce **KVKK ve sağlık verileri mevzuatı açısından uzman incelemesi gereklidir.** Görüntülerdeki tüm hasta bilgileri uydurma test verileridir.

---

## 📸 Ekran görüntüleri

| İnteraktif FDI diş şeması | Tedavi planı, teklif ve onam formu |
|---|---|
| ![Diş şeması](img/dis-semasi.png) | ![Tedavi planı](img/tedavi-plani.png) |
| **Randevu takvimi** | **Hasta cari hesabı** |
| ![Randevu](img/randevu-takvimi.png) | ![Cari hesap](img/cari-hesap.png) |
| **Röntgen / DICOM görüntüleyici** | **Randevu hatırlatma (WhatsApp)** |
| ![DICOM](img/rontgen-dicom.png) | ![Hatırlatma](img/randevu-hatirlatma.png) |
| **Lisans etkinleştirme** | **Ağdaki ana bilgisayara bağlanma** |
| ![Lisans](img/lisans-etkinlestirme.png) | ![Ağ](img/ag-istemci-baglan.png) |
| **Koyu tema** | |
| ![Koyu tema](img/koyu-tema.png) | |

## ✨ Öne çıkanlar

- Hasta kartı, FDI diş şeması (yüzey bazlı), tedavi planı, röntgen/DICOM arşivi
- Randevu takvimi (sürükle-bırak), hatırlatma listesi
- Cari hesap, tahsilat, makbuz, fiyat teklifi ve onam formu (PDF)
- Raporlar, Excel/PDF dışa aktarma, rol ve yetki yönetimi
- **AES-256 şifreli veritabanı**, şifreli röntgen kasası, değiştirilemez denetim kaydı
- Otomatik ve doğrulanmış yedek, ikinci yedek konumu
- **Yerel ağda birden fazla bilgisayar** (ana bilgisayar + istemciler), ekranlar kendiliğinden yenilenir
- İnternet gerekmez

## 💻 Gereksinimler

Windows 10 / 11 (64 bit) · en az 4 GB bellek (8 GB önerilir) · 1 GB disk + röntgen arşivi

## 📥 Kurulum

1. [Sürümler](https://github.com/efeevgalli/dentacare-surumler/releases/latest) sayfasından **`DentaCare-Kurulum-x.y.z.exe`** dosyasını indirin.
2. Çift tıklayın. **SmartScreen uyarısı** çıkarsa (*“Windows bilgisayarınızı korudu”*): **Ek bilgi → Yine de çalıştır.** Kurulum dosyası henüz kod imzalama sertifikasıyla imzalanmamıştır.
3. İsterseniz dosyanın değiştirilmediğini doğrulayın (PowerShell):
   ```powershell
   Get-FileHash .\DentaCare-Kurulum-1.1.0.exe
   ```
   Çıkan değer, sürüm notlarındaki **SHA-256** ile aynı olmalıdır.
4. Kurulum klasörünü seçip **Kur** deyin. Masaüstüne **DentaCare** kısayolu eklenir.

## 🔑 Lisans etkinleştirme

1. Satıcınız size `DENT-XXXX-XXXX-XXXX-XXXX` biçiminde kısa bir **lisans kodu** verir.
2. Uygulamayı açın; **Lisans etkinleştirme** ekranında kodu yazıp **Etkinleştir** deyin.
3. İnternet **yalnızca bu adımda** gerekir; sonra uygulama internetsiz çalışır. Sunucuya yalnızca lisans kodu, bilgisayar adı ve makine kodu gönderilir; **hasta verisi gönderilmez.**

**İnternet yok mu?** Lisans ekranındaki *“İnternetsiz etkinleştirme”* bölümünde görünen **makine kodunu** satıcınıza iletin; gönderilen `DCL1.` ile başlayan kodu yapıştırıp etkinleştirin.

Bir lisans kodu bir bilgisayarda etkinleşir; bilgisayar değiştirirseniz satıcınızdan eski bilgisayarın kaydını kaldırmasını isteyin. Ağ modundaki istemci bilgisayarlar ayrı lisans istemez (lisanstaki bilgisayar sayısı kadar). Süreli lisansın süresi dolarsa **verileriniz silinmez**; satıcınız süreyi uzattığında *Ayarlar → Hakkında → Lisansı çevrim içi yenile* deyin.

## 🔓 Parolamı unuttum

Giriş ekranında **“Parolamı veya kullanıcı adımı unuttum”** → kurulumda verilen **kurtarma kodunu** girin → kullanıcıyı seçip yeni parola belirleyin. Diğer kullanıcıların parolasını yönetici, *Kullanıcılar ve yetkiler* ekranından da sıfırlayabilir. Yönetici parolası ve kurtarma kodu birlikte kaybolursa parola sıfırlanamaz; bu, verilerinizin güvenliği içindir.

## 🗄️ İlk kurulum ve veritabanı

1. Lisanstan sonra açılan **kurulum rehberinde** “Yeni klinik kur” deyin.
2. Klinik adı, yönetici bilgileri ve güçlü bir parola (en az 10 karakter; büyük harf, küçük harf, rakam) girin.
3. Şifreli veritabanı otomatik oluşturulur; ayrı bir veritabanı sunucusu kurmanız gerekmez.
4. Ekranda gösterilen **kurtarma kodunu kâğıda yazıp güvenli yerde saklayın.** Windows yeniden kurulursa veya bilgisayar değişirse verileri yalnızca bu kodla açabilirsiniz.
5. **Ayarlar → Yedekleme** bölümünden harici disk / ağ klasörü seçin ve ikinci yedek konumunu ayarlayın.

## 🖧 Birden fazla bilgisayar

- **Ana bilgisayar:** Ayarlar → Ağ ve çoklu bilgisayar → **Sunucu modunu başlat** → **Eşleştirme kodu üret.** Güvenlik duvarında yalnızca *Özel ağlar*a izin verin; ana bilgisayara sabit IP verilmesi önerilir.
- **Diğer bilgisayarlar:** Kurulumdan sonra **“Ağdaki ana bilgisayara bağlan”** → adres + eşleştirme kodu.
- Bağlantı TLS ile şifrelidir, yalnızca yerel ağda çalışır.

## 🔁 Başka bilgisayara taşıma

Eski bilgisayarda yedek alın → yeni bilgisayara kurun ve yeni makine kodu için lisans alın → kurulum rehberinde **“Yedekten geri yükle”** → kurtarma kodunu girin.

## 🔄 Güncelleme

Ayarlar → Hakkında → **Güncellemeleri denetle.** Yeni sürüm indirilir, SHA-256 ile doğrulanır ve kurulumdan önce otomatik yedek alınır. Verileriniz ve lisansınız korunur.

## ❓ Sorunlar

| Sorun | Çözüm |
|---|---|
| Lisans kodu kabul edilmiyor | Kodun tamamını kopyalayın; kod bu bilgisayarın makine koduyla üretilmiş olmalı |
| Açılışta kurtarma ekranı | Kurtarma kodunu girin |
| İstemci bağlanamıyor | Aynı ağ mı? Ağ profili “Özel” mi? Güvenlik duvarı izni var mı? IP değişti mi? |

## 🚧 Bilinen kısıtlar

İmzasız kurulum dosyası (SmartScreen uyarısı) · otomatik SMS yok (WhatsApp ile hazır mesaj) · e-Fatura / Medula entegrasyonu yok · ana bilgisayar için UPS önerilir.

---

<div align="center">© DentaCare · Tüm hakları saklıdır.</div>
