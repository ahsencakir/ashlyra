# Ashlyra

<details>
<summary><strong>🇹🇷 Türkçe (Göstermek için tıklayın)</strong></summary>

Windows ve Android için modern, kişisel ve çevrimdışı öncelikli çapraz platform müzik uygulaması.

> Bu repo yalnızca **resmi kurulum ve dağıtım dosyalarını (Releases)** barındırır. Uygulamanın kaynak kodu gizlidir (**All Rights Reserved / Tüm Hakları Saklıdır**).

### Öne Çıkan Özellikler

- **Windows Yüzen Ada (Floating Island — 60fps):** Ekran üstünde odak çalmadan süzülen, çoklu monitörde serbest taşınabilir, dış şeffaf alanı tıklamayı arkaya geçiren, `Klip > Sistem > Özel` renk senkronlu, canlı ses `%` göstergeli ve isteğe bağlı şarkı sözü baloncuğu.
- **YouTube Music Tarzı Açılır-Kapanır Sol Menü:** Geniş ekranda tam kenar çubuğu, tek tıkla kompakt ikon şeridi ve daraltılmış pencerede otomatik kompakt görünüm.
- **Masaüstü Sağ Panelde Sanatçı Profili:** Geniş ekranda sol menü ve alt çalar sabit kalırken sanatçı profili sağ alanda açılır; oynatıcılardan, şarkı satırlarından ve dinleme özetinden tıklayarak gidilebilir.
- **Discord Rich Presence (Windows):** Açık Discord masaüstü uygulamasında çalan şarkıyı, albüm kapağını ve canlı ilerleme çubuğunu gösterir (Ayarlar'dan açılıp kapatılabilir).
- **Çevrimdışı İndirme ve Kütüphane:** Hızlı parçalı indirme, çoklu seçim (`Seç` / `Tümünü Seç`), yerel kapak ve şarkı sözü önbelleği, sıralanabilir çalma listeleri.
- **Hesap Girişsiz Spotify & YouTube Music İçe Aktarma:** Herkese açık Spotify liste/albüm linki, Exportify/Takeout CSV/ZIP, F12 kodu veya düz `Sanatçı - Şarkı` metniyle listeleri ve favorileri aktarma.
- **Senkronize ve Çevirili Şarkı Sözleri:** Zaman damgalı satırlara dokunarak sarma, çevrimdışı önbellekli iki satırlı çeviri.
- **Yerel Wi-Fi Eşleştirme & Otomatik Eşitleme:** 256-bit anahtarlı canlı kumanda (Ashlyra Connect), çift yönlü QR aktarım ve **Eşleştirilmiş Cihazlar (Auto-Sync)** (ağ taraması yapmadan tek seferlik eşleştirme).
- **Şarkı Tanıma (Dinlet & Bul / Çevrimdışı Sözden Bul):** AudD ile ses tanıma (~10 ücretsiz test/gün veya kendi anahtarın); Android mikrofon ve Windows'ta çevrimdışı `whisper.cpp` (Sistem Sesi / Mikrofon) ile ücretsiz ve sınırsız sözden bul.
- **Uygulama İçi Hızlı Güncelleme:** GitHub Releases üzerinden yeni sürümleri kontrol eder; 4 paralel bağlantı ve hafif `arm64-v8a` APK seçimiyle Windows ve Android'de hızlıca günceller.
- **Tasarım Stüdyosu & TR/EN Desteği:** Koyu/Açık tema, `Klip > Sistem > Özel` katı renk önceliği, özel HSV/HEX renk seçici ve günlük/haftalık/aylık dinleme özeti.

### İndir

En güncel sürüm için:  
**[GitHub Releases — Latest](https://github.com/ahsencakir/ashlyra/releases/latest)**

| Platform | Dosya | Açıklama |
| --- | --- | --- |
| Windows (x64) | `Ashlyra-Setup.exe` | Önerilen modern kurulum sihirbazı (yönetici izni gerekmez, `%LOCALAPPDATA%\Programs\Ashlyra`) |
| Windows (x64) | `Ashlyra-Portable-Windows-x64.zip` | Kurulumsuz taşınabilir sürüm |
| Android (64-bit) | `Ashlyra-arm64-v8a.apk` | Önerilen hafif imzalı APK (~39 MB, güncel telefonlar için) |
| Android (Universal) | `Ashlyra-Android.apk` | Evrensel imzalı release APK (`com.xashruu.ashlyra`) |

### Kurulum Notları

- **Windows SmartScreen:** İlk açılışta *"Windows bilgisayarınızı korudu"* uyarısı çıkarsa **Ek bilgi → Yine de çalıştır** seçeneğini kullanın.
- **Android APK:** İndirdiğiniz `Ashlyra-Android.apk` dosyasına dokunun; istenirse **Bu kaynaktan uygulamalara izin ver** seçeneğini açıp kurulumu tamamlayın.

### Gizlilik Politikası & Diğer Uygulamalar

- [Tüm Xashruu Uygulamaları (Xashruu Apps)](https://ahsencakir.github.io/xashruu-apps/)
- [Gizlilik Politikası](https://ahsencakir.github.io/xashruu-policies/ashlyra/)

### Lisans ve Telif Hakkı

[All Rights Reserved](LICENSE) — **© 2026 Xashruu. Tüm Hakları Saklıdır.**  
Bu yazılımın kaynak kodu açık değildir. İzinsiz kopyalanması, değiştirilmesi, tersine mühendisliğe tabi tutulması veya ticari amaçla yeniden dağıtılması yasaktır.

Paketlenen açık kaynak bileşenler (`Flutter`, `libmpv`, `SQLite`, `media_kit`, `drift`, `Material Icons` vb.) kendi lisansları altındadır: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

</details>

---

A modern, personal, offline-first cross-platform music player for Windows and Android.

> This repository hosts **official release binaries only**. Ashlyra's source code is closed (**All Rights Reserved**).

---

## Highlights

- **Windows Floating Island (60fps):** Focus-free, draggable desktop companion with multi-monitor support, click-through transparent margins, live `Cover > System > Custom` color sync, volume `%` readout, and optional synced lyrics.
- **Collapsible YouTube Music-Style Sidebar:** Full sidebar on wide screens, one-click compact icon rail, and automatic collapse on medium window widths.
- **Inline Desktop Artist Profiles:** Artist profiles open directly inside the right pane while keeping the sidebar and bottom player visible; clickable artist links across players, rows, and stats.
- **Discord Rich Presence (Windows):** Displays the current track, album artwork, and live progress bar on Discord desktop (can be toggled in Settings).
- **Offline Downloads & Library:** Fast chunked downloads, multi-select (`Select` / `Select All`), local cover and lyrics cache, and sortable playlists.
- **Account-Free Spotify & YouTube Music Import:** Import playlists and favorites via public Spotify playlist/album links, Exportify/Takeout CSV/ZIP, F12 console script, or plain `Artist - Track` text.
- **Synced & Translated Lyrics:** Tap any timestamped line to seek, with offline-cached two-line translation.
- **Local Wi-Fi Connect & Auto-Sync:** 256-bit key local live control (Ashlyra Connect), two-way QR transfer, and **Paired Devices Auto-Sync** (one-time pairing with zero local network scanning).
- **Song Recognition (Listen & Find / Offline Find by Lyrics):** Identify songs via AudD (~10 free tests/day or your own key), or use 100% free & unlimited lyrics search with Android mic and offline local `whisper.cpp` on Windows (System Audio / Mic).
- **Fast In-App Updater:** Checks GitHub Releases and updates quickly on Windows and Android with 4-stream parallel downloads and automatic lightweight `arm64-v8a` APK selection.
- **Design Studio & TR/EN Support:** Light/Dark themes, strict `Cover > System > Custom` accent priority, HSV/HEX color picker, and daily/weekly/monthly listening summaries.

---

## Download

Get the latest release here:  
**[GitHub Releases — Latest](https://github.com/ahsencakir/ashlyra/releases/latest)**

| Platform | File | Description |
| --- | --- | --- |
| Windows (x64) | `Ashlyra-Setup.exe` | Recommended installer (no admin required, `%LOCALAPPDATA%\Programs\Ashlyra`) |
| Windows (x64) | `Ashlyra-Portable-Windows-x64.zip` | Portable build (no installation required) |
| Android (64-bit) | `Ashlyra-arm64-v8a.apk` | Recommended lightweight signed APK (~39 MB, modern phones) |
| Android (Universal) | `Ashlyra-Android.apk` | Universal signed release APK (`com.xashruu.ashlyra`) |

---

## Installation Notes

### Windows SmartScreen
Because builds are packaged by an independent developer without a paid code-signing certificate, Windows Defender SmartScreen may display *"Windows protected your PC"* on first launch:

1. Click **More info**.
2. Click **Run anyway**.

### Android APK
1. Tap the downloaded `Ashlyra-Android.apk` file.
2. If prompted, enable **Allow from this source** for your browser or file manager and complete installation.

---

## Privacy Policy & More Apps

- [All Xashruu Apps](https://ahsencakir.github.io/xashruu-apps/)
- [Privacy Policy](https://ahsencakir.github.io/xashruu-policies/ashlyra/)

---

## License

[All Rights Reserved](LICENSE) — **© 2026 Xashruu. All Rights Reserved.**  
Unauthorized copying, modification, reverse engineering, or commercial redistribution is prohibited.

Bundled open-source components (`Flutter`, `libmpv`, `SQLite`, `media_kit`, `drift`, `Material Icons`, etc.) remain under their respective licenses: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
