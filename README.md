# SehatKu 🌱 — Asisten Olahraga & Sehat di Rumah

Aplikasi web (PWA) untuk membantu siapa saja berolahraga & makan sehat di rumah — tanpa alat mahal, tanpa ke gym. Bisa dibuka di HP/laptop, tersimpan otomatis di perangkat, dan bisa "diinstall" seperti aplikasi biasa.

👉 **Demo online:** `https://<username>.github.io/sehatku/` (ganti `<username>` dengan nama pengguna GitHub Anda setelah mengaktifkan Pages)

## ✨ Fitur
- **Monitoring berat badan** + grafik perkembangan
- **BMI** (kategori Kemenkes RI) plus BMR, TDEE, target kalori & air
- **Program latihan 60 hari** (tanpa alat / alat rumahan), menyesuaikan level pengguna, **15–20 menit/hari**
- **Foto peragaan gerakan sungguhan** (posisi awal ↔ akhir), dengan ilustrasi cadangan saat offline
- **Menu sehat 60 hari** dengan panduan "Isi Piringku" & proporsi gizi
- **Ekstra**: ceklis harian, pelacak air, streak, lencana, kalkulator kalori & air, motivasi

## 🚀 Cara pakai
Cukup buka alamat demo di atas. Untuk memasang di HP: buka di Chrome → menu (⋮) → **Tambahkan ke Layar Utama**.

## 📁 Isi repositori
| Berkas | Fungsi |
|---|---|
| `index.html` | Seluruh aplikasi (HTML+CSS+JS jadi satu) |
| `manifest.json` | Metadata PWA (nama, ikon, warna) |
| `sw.js` | Service worker (agar bisa offline) |
| `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` | Ikon aplikasi |

## 🙏 Kredit
- Foto peragaan gerakan: [free-exercise-db](https://github.com/yuhonas/free-exercise-db) (domain publik / Unlicense)
- Rumus: Mifflin-St Jeor (BMR/TDEE), kategori IMT Kemenkes RI, pedoman aktivitas WHO 2020

## ⚠️ Catatan
Aplikasi ini bersifat edukatif dan bukan pengganti nasihat medis profesional. Untuk kondisi khusus (hamil, cedera, penyakit kronis), konsultasikan dulu dengan dokter.
