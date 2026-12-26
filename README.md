# Ashlyra

Windows ve Android için modern, kişisel ve çevrimdışı öncelikli çapraz platform müzik uygulaması.  
A modern, personal, offline-first cross-platform music player for Windows and Android.

> Bu repo yalnızca **resmi kurulum ve dağıtım dosyalarını (Releases)** barındırır. Uygulamanın kaynak kodu gizlidir (**All Rights Reserved / Tüm Hakları Saklıdır — kaynak kodu açık değildir**).

---

## Öne Çıkan Özellikler / Highlights

- **Windows Masaüstü & Yüzen Ada (Floating Island):** Ekran üstünde odak çalmadan süzülen, çoklu monitörde serbest taşınabilir, tema ve albüm kapağı rengine canlı uyum sağlayan kontrol ve şarkı sözü baloncuğu.
- **YouTube Music Tarzı Sol Menü:** Geniş ekranda tam kenar çubuğu veya tek tıkla kompakt ikon şeridi; daraltılmış pencerede otomatik kompakt şerit.
- **Discord Rich Presence (Windows):** Açık Discord masaüstü uygulamasında çalan şarkıyı, albüm kapağını ve canlı ilerleme çubuğunu gösterir (Ayarlar'dan açılıp kapatılabilir).
- **Çevrimdışı İndirme ve Kütüphane:** Hızlı parçalı indirme, çoklu seçim (`Seç` / `Tümünü Seç`), yerel kapak ve şarkı sözü önbelleği, sürükle-bırak ve hızlı sıralamalı çalma listeleri.
- **Spotify & YouTube Music İçe Aktarma:** Hesap girişi gerektirmeden herkese açık Spotify liste/albüm linki, Exportify/Takeout CSV/ZIP, F12 kodu veya düz `Sanatçı - Şarkı` metniyle listeleri ve favorileri aktarma.
- **Senkronize ve Çevirili Şarkı Sözleri:** Zaman damgalı satırlara dokunarak sarma, çevrimdışı önbellekli iki satırlı çeviri.
- **Yerel Wi-Fi Eşleştirme (Ashlyra Connect):** Telefon ve bilgisayar arasında bulutsuz, 256-bit anahtarlı canlı kumanda ve PC kitaplığına erişim.
- **Cihazlar Arası QR Aktarım:** PC ↔ Telefon veya Telefon ↔ Telefon çift yönlü çalma listesi, favori ve ayar aktarımı.
- **Tasarım Stüdyosu & TR/EN Desteği:** Koyu/Açık tema, dinamik albüm kapağı rengi, özel HSV/HEX renk seçici ve günlük/haftalık/aylık dinleme özeti.

---

## İndir / Download

Tüm güncel sürümler için:  
**[GitHub Releases — Latest](https://github.com/ahsencakir/ashlyra/releases/latest)**

| Platform | Dosya | Açıklama |
| --- | --- | --- |
| Windows (x64) | `Ashlyra-Setup.exe` | Önerilen modern kurulum sihirbazı (yönetici izni gerekmez, `%LOCALAPPDATA%\Programs\Ashlyra`) |
| Windows (x64) | `Ashlyra-Portable-Windows-x64.zip` | Kurulumsuz taşınabilir sürüm |
| Android | `Ashlyra-Android.apk` | İmzalı release APK (`com.xashruu.ashlyra`) |

---

## Kurulum Notları / Installation Notes

### Windows SmartScreen
Uygulama bireysel geliştirici tarafından kod imzalama sertifikası olmadan paketlendiği için Windows Defender SmartScreen ilk açılışta *"Windows bilgisayarınızı korudu"* uyarısı gösterebilir:

1. Uyarı penceresinde **Ek bilgi** (*More info*) bağlantısına tıklayın.
2. **Yine de çalıştır** (*Run anyway*) butonuna basın.

### Android APK
1. İndirdiğiniz `Ashlyra-Android.apk` dosyasına dokunun.
2. İstenirse tarayıcı/dosya yöneticiniz için **Bu kaynaktan uygulamalara izin ver** seçeneğini açıp kurulumu tamamlayın.

---

## Gizlilik Politikası & Diğer Uygulamalar

- [Tüm xashruu Uygulamaları (xashruu Apps)](https://ahsencakir.github.io/xashruu-apps/)
- [Gizlilik Politikası / Privacy Policy](https://ahsencakir.github.io/xashruu-policies/ashlyra/)

---

## Lisans ve Telif Hakkı / License

[All Rights Reserved](LICENSE) — **© 2026 xashruu. Tüm Hakları Saklıdır.**  
Bu yazılımın kaynak kodu açık değildir. İzinsiz kopyalanması, değiştirilmesi, tersine mühendisliğe tabi tutulması veya ticari amaçla yeniden dağıtılması yasaktır.

Paketlenen açık kaynak bileşenler (`Flutter`, `libmpv`, `SQLite`, `media_kit`, `drift`, `Material Icons` vb.) kendi lisansları altındadır: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
