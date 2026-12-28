<p align="center">
  <img src="docs/images/logo.png" alt="NamiSub Logo" width="140" />
</p>

<h1 align="center">NamiSub</h1>

<p align="center">
  <strong>Ücretsiz · Reklamsız · Çevrimdışı Canlı Altyazı ve Anlık Çeviri (Android)</strong><br/>
  <em>Free · Ad-Free · Offline Real-Time Live Subtitle & Translator for Android</em>
</p>

<p align="center">
  <a href="https://github.com/bollattime/NamiSub/releases/latest">
    <img src="https://img.shields.io/badge/Download-NamiSub%20v1.0.0%20APK-5865F2?style=for-the-badge&logo=android&logoColor=white" alt="Download APK" />
  </a>
</p>

---

## İndir / Download

En güncel Android kurulum dosyasını (`.apk`) doğrudan Releases sayfasından indirebilirsin:

- **[NamiSub v1.0.0 APK İndir](https://github.com/bollattime/NamiSub/releases/download/v1.0.0/NamiSub-1.0.0.apk)** *(Android 10 / API 29 ve üzeri)*

---

## Ekran Görüntüleri / Screenshots

<p align="center">
  <img src="docs/images/phone-live.png" alt="NamiSub Samsung Galaxy A55 Canlı Ekran Görüntüsü" width="300" />
  &nbsp;&nbsp;
  <img src="docs/images/ui-preview.png" alt="NamiSub Arayüz ve Yüzen Altyazı Önizlemesi" width="520" />
</p>

---

## Özellikler / Features

- **Telefon Sesi + Mikrofon Yakalama:** Android 10+ `AudioPlaybackCapture` ile anime, video, tarayıcı ve uygulamalardaki sesi doğrudan içeriden yakalar; DRM korumalı uygulamalarda Mikrofon moduyla çalışır.
- **Sürüklenebilir Yüzen Altyazı:** Videoyu durdurmadan diğer uygulamaların üstünde çift dil (*Orijinal + Çeviri*) veya *Sadece Çeviri* olarak görünür. Yazı boyutu ve pencere opaklığı canlı ayarlanabilir.
- **Çevrimdışı Kullanılır (Sıfır Sunucu Maliyeti):** Ses tanıma ve çeviri doğrudan cihaz içinde çalışır; internet bağlantısı olmadan da kullanılabilir.
- **TR / ENG Arayüz:** Uygulama içi tek dokunuşla Türkçe ve İngilizce arayüz geçişi.
- **Tamamen Ücretsiz ve Reklamsız:** Reklam SDK'sı, abonelik veya dakika sınırı içermez.

---

## Teknoloji ve Google Destekli Altyapı / Tech Stack

Bu proje **Google Antigravity** (Google DeepMind'ın yapay zekâ destekli geliştirme platformu) ile tasarlanıp geliştirilmiş ve gerçek Android cihaz üzerinde test edilmiştir.

| Katman | Teknoloji |
|---|---|
| **Geliştirme Platformu** | **Google Antigravity** (AI destekli tasarım, görsel üretim, kodlama ve canlı cihaz hata ayıklama) |
| **Arayüz** | **Jetpack Compose** & **Material 3** (Android / Kotlin) |
| **Çeviri Altyapısı (Google Destekli)** | **Google ML Kit On-Device Translation** (~50–120 ms anlık çevrimdışı çeviri) + internet varken arka planda **Google Translate** cilalama |
| **İnsan Sesi Algılama (AI VAD)** | **Silero VAD** (`silero_vad.onnx`) — anime arka plan müziği ve ses efektlerini eleyip yalnızca insan konuşmasını geçirir |
| **Çevrimdışı Ses Tanıma (STT)** | **Sherpa-ONNX (SenseVoice-small int8)** — Japonca, İngilizce, Korece, Çince çok dilli cihaz içi tanıma |

---

## Kurulum / Installation

1. **[NamiSub-1.0.0.apk](https://github.com/bollattime/NamiSub/releases/download/v1.0.0/NamiSub-1.0.0.apk)** dosyasını indirip Android telefonuna kur.
2. Uygulamayı aç ve **SenseVoice Ses Modeli → İndir** (~228 MB) butonuna bas (bir kez indirilir, sonrasında çevrimdışı çalışır).
3. **Üstte Göster** ve **Ses İzni** onaylarını ver.
4. **Canlı Altyazıyı Başlat** butonuna bas ve herhangi bir video/anime aç.

> **Not (DRM):** Netflix, ABEMA mobil uygulaması gibi DRM (`allowAudioPlaybackCapture="false"`) korumalı uygulamalarda Android işletim sistemi iç ses yakalamayı engeller; bu uygulamalarda **Mikrofon** modunu veya tarayıcı sürümünü kullanabilirsin.
