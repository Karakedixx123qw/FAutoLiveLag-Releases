# F. Auto'Live + Lag

**F. Auto'Live + Lag**, Windows için makro oynatma, makro düzenleme ve yalnızca yerel test amaçlı ağ gecikmesi simülasyonu sunan bir masaüstü uygulamasıdır. Bu depo yalnızca **resmi dağıtım dosyalarını ve imzalı güncelleme manifestlerini** barındırır; uygulamanın kaynak kodu bu depoda yer almaz.

## İndirme

En son kararlı sürüm (**`v2.0.3`**) ve tüm sürümler **[Releases](https://github.com/Karakedixx123qw/FAutoLiveLag-Releases/releases)** sayfasında yayınlanır:

- **[En Son Sürümü İndir (`v2.0.3`)](https://github.com/Karakedixx123qw/FAutoLiveLag-Releases/releases/latest)**

| Dosya | Açıklama |
|---|---|
| `FAutoLiveLag-2.0.3-win-x64.exe` | Tek dosyalık, kurulum gerektirmeyen uygulama |
| `SHA256.txt` | Tüm dosyaların SHA-256 özetleri |
| `update.json` / `update.sig` | İmzalı güncelleme manifesti ve ECDSA P-256 imzası |
| `RELEASE-NOTES.md` | Sürüm notları |
| `THIRD-PARTY-NOTICES.md`, `DOTNET-*.txt` | Üçüncü taraf lisans bildirimleri |

## Sistem gereksinimleri

- Windows 10 veya Windows 11, **64 bit (x64)**. Manuel kabul testleri Windows 11 64 bit üzerinde yapılmıştır.
- `v2.0.3` itibarıyla açılışta standart Windows **UAC yönetici onayı** gerekir (UAC onayı reddedilirse uygulama başlatılmaz).
- İşlevsel motorların çalışabilmesi için aktif **internet bağlantısı** gereklidir (telemetri veya kullanıcı verisi gönderilmez).
- .NET kurulumu gerekmez; çalışma zamanı EXE dosyasının içindedir.
- Yaklaşık 140 MB boş disk alanı.

## Kurulum

1. [En son yayın](https://github.com/Karakedixx123qw/FAutoLiveLag-Releases/releases/latest) sayfasından `FAutoLiveLag-2.0.3-win-x64.exe` dosyasını indirin.
2. İsteğe bağlı olarak dosyanın bütünlüğünü doğrulayın (aşağıya bakın).
3. Dosyayı istediğiniz bir klasöre koyup çalıştırın ve standart Windows UAC onayını verin. Kurulum adımı yoktur.

EXE henüz Authenticode ile imzalı olmadığı için Windows SmartScreen uyarı gösterebilir. Dosyanın SHA-256 değerini doğruladıktan sonra **Ek bilgi → Yine de çalıştır** seçeneğini kullanabilirsiniz.

Ayarlar, profiller ve makro kayıtları `%LOCALAPPDATA%\FAutoLiveLag2` klasöründe tutulur. Kaldırmak için EXE dosyasını silmeniz yeterlidir; ayarları da silmek isterseniz bu klasörü kaldırabilirsiniz.

## Kullanım

- **Makro ekleme:** Ana Ekran'daki **Makro Ekle** menüsünden yeni makro oluşturabilir, `.mcr` dosyası veya `.zip` arşivi içe aktarabilirsiniz.
- **Kısayol atama:** Makro satırındaki tek katmanlı kısayol kutusuna tıklayıp kullanmak istediğiniz tuş kombinasyonuna basın.
- **Çalıştırma:** Makro Motoru anahtarını açın ve atadığınız kısayolu kullanın. Uygulama açıldığında motorlar her zaman kapalı başlar.
- **Acil durdurma:** Varsayılan kısayol `Ctrl + Alt + X` tüm makroları anında durdurur ve basılı tuşları bırakır (çevrimdışı durumda da çalışır).
- **Profil renkleri:** `Yeni Profil` ve `Profili Düzenle` pencerelerinden her profile özel renk veya hazır palet rengi atayabilirsiniz.
- **Mini Mod ve sistem tepsisi:** Küçük, üstte sabitlenebilir, ayarlanabilir otomatik saydamlıklı kontrol penceresi ve tepside arka planda çalışma.
- **Makro Stüdyosu:** Makro komutlarını düzenleme, geri alma/yineleme, özel makro renkleri, güvenli yeniden tetikleme ve kullanıcı onaylı makro kaydı.
- **Ağ Simülasyonu:** Yalnızca yerel loopback test hedefleriyle (`127.0.0.1`, `localhost`, `[::1]`) gecikme, değişkenlik ve paket kaybı denemesi yapar.

## Dosya bütünlüğünü doğrulama

PowerShell ile indirdiğiniz EXE'nin özetini hesaplayıp `SHA256.txt` içindeki değerle karşılaştırın:

```powershell
Get-FileHash .\FAutoLiveLag-2.0.3-win-x64.exe -Algorithm SHA256
```

Resmi `v2.0.3` beklenen SHA-256 değeri:

```text
7B6CA3A167DF38CBAB65D90C8601EEEE7A554E40C51CB053E16F5D6CB585D48A
```

## Uygulama içi güncellemeler

- Uygulama, yeni sürümleri güvenli biçimde kontrol eden **kullanıcı onaylı uygulama içi güncelleme sistemini** içerir (başlık çubuğu bildirim alanı ve `Ayarlar → Güncellemeler`).
- Yeni ve imzası doğrulanmış sürüm bulunduğunda başlık çubuğunda `Yeni güncelleme mevcut` ve `Programı Güncelle` düğmesi belirir; başarılı kontrolde yeni sürüm yoksa yeşil onay ikonlu `Programınız güncel` yazısı gösterilir.
- Her sürümle birlikte imzalı bir güncelleme manifesti (`update.json`) ve imzası (`update.sig`) yayınlanır. İmza **ECDSA P-256 / SHA-256** ile oluşturulur ve uygulama içine sabit gömülü açık anahtarla doğrulanır.
- İmzasız, değiştirilmiş, daha eski bir sürüme düşüren veya bu depo dışındaki bir indirme adresini gösteren manifestler reddedilir.

Güncelleme imzası açık anahtarı: [`keys/update-signing-public-key.pem`](keys/update-signing-public-key.pem)

```text
SHA-256 parmak izi (SubjectPublicKeyInfo):
A3D89C2BA4ED40F3F6E64BDC4AF632039A284287767102943E96094BEB7D7BF7
```

## Sürüm geçmişi

| Sürüm | Kanal | Durum |
|---|---|---|
| [`2.0.3`](https://github.com/Karakedixx123qw/FAutoLiveLag-Releases/releases/tag/v2.0.3) | Kararlı | En son resmi sürüm |
| [`2.0.2`](https://github.com/Karakedixx123qw/FAutoLiveLag-Releases/releases/tag/v2.0.2) | Kararlı | Önceki resmi sürüm |
| `2.0.1` | — | Yerel final sürüm; bu depoda yayınlanmadı |
| `2.0.0` | — | Yerel final sürüm; bu depoda yayınlanmadı |

## Gizlilik

Uygulama telemetri, cihaz kimliği veya kullanım verisi toplamaz, uzaktan komut çalıştırmaz. Güncelleme kontrolü yalnızca bu resmi GitHub dağıtım deposunun herkese açık yayın uç noktalarına HTTPS üzerinden bağlanır; bağlantı doğrulaması yalnızca sıfır-telemetri HTTPS başlık kontrolü yapar; ağ simülasyonu özelliği ise yalnızca yerel loopback adresleriyle çalışır.

## Bilinen sınırlamalar

- EXE Authenticode ile imzalı değildir; SmartScreen uyarısı görülebilir.
- Yalnızca Windows x64 desteklenir.
- Ağ simülasyonu yalnızca yerel test hedefleriyle çalışır; gerçek ağ trafiğine müdahale etmez ve sürücü kurmaz.
- `.rar` arşivleri desteklenmez; yalnızca `.mcr` ve `.zip` içe aktarılır.
- Sayısal CPU, bellek ve GPU performans ölçümleri sonraki bakım sürümüne ertelenmiştir.
