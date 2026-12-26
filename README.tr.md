# Ashlyra

[English](README.md) | **Türkçe**

Windows ve Android için modern, kişisel ve çevrimdışı öncelikli çapraz platform müzik uygulaması.

> Bu repo yalnızca **resmi kurulum ve dağıtım dosyalarını (Releases)** barındırır. Uygulamanın kaynak kodu gizlidir (**All Rights Reserved / Tüm Hakları Saklıdır**).

---

## Öne Çıkan Özellikler

- **Windows Yüzen Ada (Floating Island — 60fps):** Ekran üstünde odak çalmadan süzülen, çoklu monitörde serbest taşınabilir, dış şeffaf alanı tıklamayı arkaya geçiren, `Klip > Sistem > Özel` renk senkronlu, canlı ses `%` göstergeli ve isteğe bağlı şarkı sözü baloncuğu.
- **YouTube Music Tarzı Açılır-Kapanır Sol Menü:** Geniş ekranda tam kenar çubuğu, tek tıkla kompakt ikon şeridi ve daraltılmış pencerede otomatik kompakt görünüm.
- **Masaüstü Sağ Panelde Sanatçı Profili:** Geniş ekranda sol menü ve alt çalar sabit kalırken sanatçı profili sağ alanda açılır; oynatıcılardan, şarkı satırlarından ve dinleme özetinden tıklayarak gidilebilir.
- **Discord Rich Presence (Windows):** Açık Discord masaüstü uygulamasında çalan şarkıyı, albüm kapağını ve canlı ilerleme çubuğunu gösterir (Ayarlar'dan açılıp kapatılabilir).
- **Çevrimdışı İndirme ve Kütüphane:** Hızlı parçalı indirme, çoklu seçim (`Seç` / `Tümünü Seç`), yerel kapak ve şarkı sözü önbelleği, sıralanabilir çalma listeleri.
- **Hesap Girişsiz Spotify & YouTube Music İçe Aktarma:** Herkese açık Spotify liste/albüm linki, Exportify/Takeout CSV/ZIP, F12 kodu veya düz `Sanatçı - Şarkı` metniyle listeleri ve favorileri aktarma.
- **Senkronize ve Çevirili Şarkı Sözleri:** Zaman damgalı satırlara dokunarak sarma, çevrimdışı önbellekli iki satırlı çeviri.
- **Yerel Wi-Fi Eşleştirme & Otomatik Eşitleme:** 256-bit anahtarlı canlı kumanda (Ashlyra Connect), çift yönlü QR aktarım ve **Eşleştirilmiş Cihazlar (Auto-Sync)** (ağ taraması yapmadan tek seferlik eşleştirme).
- **Uygulama İçi Otomatik Güncelleme:** GitHub Releases üzerinden yeni sürümleri kontrol eder; Windows ve Android'de tek tıkla günceller.
- **Tasarım Stüdyosu & TR/EN Desteği:** Koyu/Açık tema, `Klip > Sistem > Özel` katı renk önceliği, özel HSV/HEX renk seçici ve günlük/haftalık/aylık dinleme özeti.

---

## İndir

En güncel sürüm için:  
**[GitHub Releases — Latest](https://github.com/ahsencakir/ashlyra/releases/latest)**

| Platform | Dosya | Açıklama |
| --- | --- | --- |
| Windows (x64) | `Ashlyra-Setup.exe` | Önerilen modern kurulum sihirbazı (yönetici izni gerekmez, `%LOCALAPPDATA%\Programs\Ashlyra`) |
| Windows (x64) | `Ashlyra-Portable-Windows-x64.zip` | Kurulumsuz taşınabilir sürüm |
| Android | `Ashlyra-Android.apk` | İmzalı release APK (`com.xashruu.ashlyra`) |

---

## Kurulum Notları

### Windows SmartScreen
Uygulama bireysel geliştirici tarafından kod imzalama sertifikası olmadan paketlendiği için Windows Defender SmartScreen ilk açılışta *"Windows bilgisayarınızı korudu"* uyarısı gösterebilir:

1. Uyarı penceresinde **Ek bilgi** (*More info*) bağlantısına tıklayın.
2. **Yine de çalıştır** (*Run anyway*) butonuna basın.

### Android APK
1. İndirdiğiniz `Ashlyra-Android.apk` dosyasına dokunun.
2. İstenirse tarayıcı/dosya yöneticiniz için **Bu kaynaktan uygulamalara izin ver** seçeneğini açıp kurulumu tamamlayın.

---

## Gizlilik Politikası & Diğer Uygulamalar

- [Tüm Xashruu Uygulamaları (Xashruu Apps)](https://ahsencakir.github.io/xashruu-apps/)
- [Gizlilik Politikası](https://ahsencakir.github.io/xashruu-policies/ashlyra/)

---

## Lisans ve Telif Hakkı

[All Rights Reserved](LICENSE) — **© 2026 Xashruu. Tüm Hakları Saklıdır.**  
Bu yazılımın kaynak kodu açık değildir. İzinsiz kopyalanması, değiştirilmesi, tersine mühendisliğe tabi tutulması veya ticari amaçla yeniden dağıtılması yasaktır.

Paketlenen açık kaynak bileşenler (`Flutter`, `libmpv`, `SQLite`, `media_kit`, `drift`, `Material Icons` vb.) kendi lisansları altındadır: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
