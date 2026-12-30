# F. Auto'Live + Lag

**F. Auto'Live + Lag**, Windows için makro oynatma, makro düzenleme ve yalnızca yerel test amaçlı ağ gecikmesi simülasyonu sunan bir masaüstü uygulamasıdır. Bu depo yalnızca **resmi dağıtım dosyalarını ve güncelleme manifestlerini** barındırır; uygulamanın kaynak kodu bu depoda yer almaz.

## İndirme

Tüm sürümler **[Releases](https://github.com/Karakedixx123qw/FAutoLiveLag-Releases/releases)** sayfasında yayınlanır.

| Dosya | Açıklama |
|---|---|
| `FAutoLiveLag-<sürüm>-win-x64.exe` | Tek dosyalık, kurulum gerektirmeyen uygulama |
| `SHA256.txt` | Tüm dosyaların SHA-256 özetleri |
| `update.json` / `update.sig` | İmzalı güncelleme manifesti ve ECDSA P-256 imzası |
| `RELEASE-NOTES.md` | Sürüm notları |
| `THIRD-PARTY-NOTICES.md`, `DOTNET-*.txt` | Üçüncü taraf lisans bildirimleri |

> [!NOTE]
> Şu anda herkese açık kararlı bir sürüm yoktur. İlk önizleme sürümü (`2.0.2-rc.5`) kullanıcı manuel kabul testini beklemektedir.

## Sistem gereksinimleri

- Windows 10 veya Windows 11, **64 bit (x64)**. Manuel testler Windows 11 Pro 64 bit üzerinde yapılmıştır.
- Yönetici yetkisi gerekmez; uygulama standart kullanıcı yetkisiyle (`asInvoker`) çalışır.
- .NET kurulumu gerekmez; çalışma zamanı EXE dosyasının içindedir.
- Yaklaşık 140 MB boş disk alanı.

## Kurulum

1. Releases sayfasından `FAutoLiveLag-<sürüm>-win-x64.exe` dosyasını indirin.
2. İsteğe bağlı olarak dosyanın bütünlüğünü doğrulayın (aşağıya bakın).
3. Dosyayı istediğiniz bir klasöre koyup çalıştırın. Kurulum adımı yoktur.

EXE henüz Authenticode ile imzalı olmadığı için Windows SmartScreen uyarı gösterebilir. Dosyanın SHA-256 değerini doğruladıktan sonra **Ek bilgi → Yine de çalıştır** seçeneğini kullanabilirsiniz.

Ayarlar, profiller ve makro kayıtları `%LOCALAPPDATA%\FAutoLiveLag2` klasöründe tutulur. Kaldırmak için EXE dosyasını silmeniz yeterlidir; ayarları da silmek isterseniz bu klasörü kaldırabilirsiniz.

## Kullanım

- **Makro ekleme:** Ana Ekran'daki **Makro Ekle** menüsünden yeni makro oluşturabilir, `.mcr` dosyası veya `.zip` arşivi içe aktarabilirsiniz.
- **Kısayol atama:** Makro satırındaki kısayol rozetine tıklayıp kullanmak istediğiniz tuş kombinasyonuna basın.
- **Çalıştırma:** Makro Motoru anahtarını açın ve atadığınız kısayolu kullanın. Uygulama açıldığında motorlar her zaman kapalı başlar.
- **Acil durdurma:** Varsayılan kısayol `Ctrl + Alt + X` tüm makroları anında durdurur ve basılı tuşları bırakır.
- **Mini Mod ve sistem tepsisi:** Küçük, üstte sabitlenebilir kontrol penceresi ve tepside arka planda çalışma.
- **Makro Stüdyosu:** Makro komutlarını düzenleme, geri alma/yineleme ve kullanıcı onaylı makro kaydı.
- **Ağ Simülasyonu:** Yalnızca yerel loopback test hedefleriyle (`127.0.0.1`, `localhost`, `[::1]`) gecikme, değişkenlik ve paket kaybı denemesi yapar.

## Dosya bütünlüğünü doğrulama

PowerShell ile indirdiğiniz EXE'nin özetini hesaplayıp `SHA256.txt` içindeki değerle karşılaştırın:

```powershell
Get-FileHash .\FAutoLiveLag-2.0.2-rc.5-win-x64.exe -Algorithm SHA256
```

## Güncellemeler

- Uygulamada şu anda **otomatik güncelleme yoktur.** Yeni sürüme geçmek için uygulamayı kapatın, yeni EXE'yi indirin ve eskisinin yerine kullanın. Ayarlarınız korunur.
- Her sürümle birlikte imzalı bir güncelleme manifesti (`update.json`) ve imzası (`update.sig`) yayınlanır. İmza **ECDSA P-256 / SHA-256** ile oluşturulur ve ileride eklenecek güncelleme özelliği yalnızca bu açık anahtarla doğrulanan manifestleri kabul edecektir.
- İmzasız, değiştirilmiş, daha eski bir sürüme düşüren veya bu depo dışındaki bir indirme adresini gösteren manifestler reddedilir.

Güncelleme imzası açık anahtarı: [`keys/update-signing-public-key.pem`](keys/update-signing-public-key.pem)

```text
SHA-256 parmak izi (SubjectPublicKeyInfo):
A3D89C2BA4ED40F3F6E64BDC4AF632039A284287767102943E96094BEB7D7BF7
```

## Sürüm geçmişi

| Sürüm | Kanal | Durum |
|---|---|---|
| `2.0.2-rc.5` | Önizleme | Draft; kullanıcı manuel kabulü bekleniyor |
| `2.0.1` | — | Yerel final sürüm; bu depoda yayınlanmadı |
| `2.0.0` | — | Yerel final sürüm; bu depoda yayınlanmadı |

## Gizlilik

Uygulama telemetri veya kullanım verisi toplamaz, uzaktan komut çalıştırmaz. Ağ simülasyonu özelliği dışında ağ soketi açmaz; bu özellik de yalnızca yerel loopback adresleriyle çalışır.

## Bilinen sınırlamalar

- EXE Authenticode ile imzalı değildir; SmartScreen uyarısı görülebilir.
- Uygulama içi otomatik güncelleme henüz yoktur.
- Yalnızca Windows x64 desteklenir.
- Yönetici olarak çalışan pencerelere, Windows güvenlik sınırları (UIPI) nedeniyle girdi gönderilemez.
- Ağ simülasyonu yalnızca yerel test hedefleriyle çalışır; gerçek ağ trafiğine müdahale etmez ve sürücü kurmaz.
- `.rar` arşivleri desteklenmez; yalnızca `.mcr` ve `.zip` içe aktarılır.
- Sayısal CPU, bellek ve GPU ölçümleri henüz yapılmamıştır.
