# Trend Tiktok — Computer Vision & Gesture Recognition (Python)

Aplikasi **Computer Vision *real-time*** berbasis **Python**, **OpenCV**, dan **MediaPipe** untuk mendeteksi pose wajah-tangan sebagai pemicu pemutaran video (*video trigger*) serta pengenalan kombinasi gestur 5 jari menjadi keluaran suara berbahasa Indonesia (*text-to-speech*).

---

## 📑 Daftar Isi

1. [Tentang Proyek & Fitur Utama](#tentang-proyek--fitur-utama)
2. [Tech Stack](#tech-stack)
3. [Ringkasan Modul & Gestur](#ringkasan-modul--gestur)
4. [Cuplikan Demo (`docs/screenshots/`)](#cuplikan-demo)
5. [Prasyarat & Instalasi](#prasyarat--instalasi)
6. [Cara Menjalankan](#cara-menjalankan)
7. [Catatan Privasi & Keamanan](#catatan-privasi--keamanan)
8. [Struktur Repositori](#struktur-repositori)

---

## Tentang Proyek & Fitur Utama

Proyek ini terdiri dari dua modul utama yang memanfaatkan webcam secara *real-time*:

1. **Pose Wajah–Tangan → Video Trigger (`src/kicaw_detector.py`)**
   - Menggunakan **MediaPipe FaceMesh** (landmark ujung hidung) dan **MediaPipe Hands** (hingga 2 tangan sekaligus).
   - Memicu pemutaran video [`assets/nicaw.mp4`](assets/nicaw.mp4) secara otomatis dengan *thread* terpisah sesuai FPS asli ketika terdeteksi kombinasi pose: satu tangan berada dekat hidung (`< 120 px`) **dan** satu tangan lainnya terbuka menghadap depan.
   - Dilengkapi *cooldown* 7 detik agar pemutaran video tidak bertumpuk.

2. **Pengenalan Gestur 5 Jari → Output Suara (`src/gesture_voice.py`)**
   - Mengonversi posisi landmark tangan menjadi representasi biner 5 jari `[Jempol, Telunjuk, Tengah, Manis, Kelingking]`.
   - Menampilkan label gestur berwarna pada layar webcam dan membacakannya menggunakan **gTTS** (Bahasa Indonesia) serta **Pygame**.
   - Dilengkapi jeda deteksi 2,5 detik per gestur berbeda untuk mencegah pemutaran audio berulang.

---

## Tech Stack

| Komponen | Teknologi |
|---|---|
| Bahasa Pemrograman | Python `3.10` (direkomendasikan `3.10.10` / `3.10.11`) |
| Computer Vision | `opencv-python` |
| Deteksi Landmark | `mediapipe` (Hands & FaceMesh) |
| Sintesis Suara (TTS) | `gTTS` (Google Text-to-Speech, `lang='id'`) |
| Pemutar Audio | `pygame` (`mixer`) |

---

## Ringkasan Modul & Gestur

Tabel pemetaan pola jari pada modul **`src/gesture_voice.py`** (`1` = terbuka, `0` = ditekuk):

| Pola `[Jempol, Telunjuk, Tengah, Manis, Kelingking]` | Output Teks & Suara |
|---|---|
| `[1, 1, 1, 1, 1]` | `"Halo"` |
| `[0, 1, 0, 0, 0]` | `"nama saya"` |
| `[0, 0, 0, 0, 0]` | `"Ilham"` |
| `[0, 1, 1, 0, 0]` | `"dan teman saya"` |
| `[0, 1, 1, 1, 0]` | `"Annisuy"` |
| `[0, 1, 1, 1, 1]` | `"Tanintut"` |
| `[0, 1, 0, 0, 1]` | `"Terimakasih"` |
| `[0, 0, 1, 1, 1]` / `[1, 1, 0, 0, 0]` / `[1, 0, 0, 0, 1]` | Placeholder (`"...."`) |

*(Anda dapat menyesuaikan teks pada fungsi `detect_gesture` dan `gesture_colors` di `src/gesture_voice.py`.)*

---

## Cuplikan Demo

Folder [`docs/screenshots/`](docs/screenshots/) disediakan sebagai tempat menyimpan screenshot atau GIF hasil pengujian:

| Modul | Lokasi File (Placeholder) |
|---|---|
| Pose Wajah-Tangan (`kicaw_detector.py`) | `docs/screenshots/01-kicaw-detector.png` |
| Pengenalan Gestur Suara (`gesture_voice.py`) | `docs/screenshots/02-gesture-voice.png` |

---

## Prasyarat & Instalasi

### Prasyarat
- **Python 3.10** (direkomendasikan untuk kompatibilitas optimal dengan `mediapipe`).
  - Pastikan opsi **Add Python to PATH** dicentang saat instalasi.
- Webcam aktif (internal atau USB).
- Koneksi internet (khusus modul `src/gesture_voice.py` saat memanggil `gTTS`).

### Langkah Instalasi

1. Clone repositori ini:
   ```bash
   git clone https://github.com/ilhammiftaas/kicaw-mania.git
   cd kicaw-mania
   ```
2. Buat dan aktifkan *virtual environment*:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
3. Pasang seluruh dependensi:
   ```bash
   pip install -r requirements.txt
   ```

---

## Cara Menjalankan

1. **Deteksi Pose Wajah–Tangan (Video Trigger):**
   ```bash
   python src/kicaw_detector.py
   ```
   - Tekan **`Q`** pada jendela *Output Video* untuk menutup video.
   - Tekan **`Esc`** pada jendela kamera untuk keluar dari program.

2. **Pengenalan Gestur 5 Jari → Suara:**
   ```bash
   python src/gesture_voice.py
   ```
   - Tekan **`Esc`** pada jendela kamera untuk keluar dari program.

> **Catatan:** Jalankan perintah dari root folder repositori agar path video `assets/nicaw.mp4` terdeteksi otomatis.

---

## Catatan Privasi & Keamanan

- Pemrosesan video webcam berjalan **100% lokal** di perangkat Anda melalui OpenCV dan MediaPipe; tidak ada rekaman wajah/tangan yang diunggah ke server mana pun.
- File audio sementara (`.mp3`) yang dibuat `gTTS` otomatis dihapus setelah pemutaran selesai dan diabaikan oleh `.gitignore`.
- Lihat detail kebijakan lengkap di [SECURITY.md](SECURITY.md).

---

## Struktur Repositori

```text
kicaw-mania/
├── assets/
│   └── nicaw.mp4               # Media video pemicu untuk kicaw_detector.py
├── docs/
│   └── screenshots/            # Placeholder screenshot / GIF demo
├── src/
│   ├── kicaw_detector.py       # Deteksi pose wajah-tangan -> Video Trigger
│   └── gesture_voice.py        # Deteksi gestur 5 jari -> Output suara gTTS
├── .gitignore                  # Abaikan cache Python, venv, & file audio sementara
├── LICENSE                     # Lisensi MIT
├── README.md                   # Dokumentasi proyek ini
├── requirements.txt            # Daftar dependensi Python
└── SECURITY.md                 # Kebijakan privasi kamera & keamanan
```

---

*Proyek portofolio **Kicaw Mania** — Diluncurkan di bawah [Lisensi MIT](LICENSE).*
