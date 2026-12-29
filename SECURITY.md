# Kebijakan Keamanan & Privasi (Security Policy)

## Versi yang Didukung

| Versi / Branch | Status Dukungan |
|---|---|
| `main` | Didukung (repositori portofolio aktif) |

## Privasi Kamera & Pemrosesan Data

- **Pemrosesan Video 100% Lokal:** Seluruh frame webcam yang dibaca oleh `OpenCV` dan diproses oleh `MediaPipe` (Hands & FaceMesh) dijalankan secara **lokal di perangkat pengguna**. Tidak ada rekaman gambar atau video yang disimpan maupun dikirim ke server eksternal.
- **File Audio Sementara:** Pada modul `src/gesture_voice.py`, layanan `gTTS` membutuhkan koneksi internet untuk mensintesis teks menjadi audio sementara (`.mp3`), yang otomatis dihapus segera setelah selesai diputar.
- **Tidak Ada Kredensial Hardcoded:** Repositori ini tidak menyimpan API key, token, maupun informasi pribadi sensitif.

## Melaporkan Kerentanan

Jika Anda menemukan celah keamanan atau bug terkait privasi pada proyek ini, silakan laporkan melalui:

- **GitHub Security Advisories:** Tab **Security → Report a vulnerability** pada repositori ini, atau
- **GitHub Issues** untuk perbaikan bug umum.
