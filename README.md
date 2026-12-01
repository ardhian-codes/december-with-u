# 💌 December, With You
*A little world made by Ian, for Aza.*

**December, With You** adalah aplikasi web interaktif bertema *vintage scrapbook* yang dirancang khusus sebagai ruang privat digital bagi **Ian** dan **Aza** untuk saling bertukar surat cinta (*Love Letters*) secara *real-time*.

---

## ✨ Fitur Utama

- **🔐 Autentikasi Privat (Ian & Aza):** Halaman masuk berbentuk amplop hati berenda (*lace heart*) yang hanya dapat diakses oleh akun terdaftar (`ian` dan `aza`).
- **✉️ Amplop Surat Interaktif (*Un-opened State*):** Setiap surat ditampilkan dalam bentuk amplop tersegel lengkap dengan prangko dan segel hati. Saat diklik, animasi 3D akan membuka penutup amplop dan mengeluarkan kertas surat secara perlahan. Setelah ditutup, amplop kembali ke kondisi tersegel rapi.
- **🔥 Sinkronisasi Real-Time dengan Firebase:** Mengirim dan menerima surat cinta secara instan menggunakan **Firebase Realtime Database**, lengkap dengan penyimpanan lokal (`localStorage`) sebagai *fallback* saat koneksi terputus.
- **🗂️ Filter Kotak Masuk & Terkirim:** Memudahkan navigasi untuk melihat **Semua Surat**, surat yang ditujukan **Untukku**, maupun surat yang sudah **Terkirim**.
- **📱 Desain Mobile-First & Estetik:** Menggunakan palet warna hangat (*Midnight Blue*, *Denim Blue*, *Powder Blue*, dan *Vintage Cream*) dengan tipografi klasik (*Playfair Display*, *Great Vibes*, *Caveat*, dan *Plus Jakarta Sans*).

---

## 🛠️ Teknologi yang Digunakan

- **Frontend:** HTML5, CSS3 (Custom Properties, Keyframe Animations, Flexbox/Grid), Vanilla JavaScript (ES6+)
- **Backend / Database:** Firebase Realtime Database (`firebase-app-compat` & `firebase-database-compat` v10.8.0)
- **Ikon & Font:** Font Awesome 6.4.0 & Google Fonts

---

## 🚀 Cara Menjalankan Proyek

Karena aplikasi ini dibangun dalam satu file mandiri (*single-file HTML*), kamu tidak memerlukan proses *build* atau instalasi dependensi yang rumit:

1. **Unduh atau salin** file `index.html` ke perangkatmu.
2. **Buka langsung** file `index.html` menggunakan browser modern (Chrome, Safari, Firefox, Edge), atau gunakan ekstensi seperti **Live Server** di VS Code.
3. **Host secara online (Opsional):** Unggah file ke layanan *static hosting* gratis seperti **GitHub Pages**, **Vercel**, atau **Netlify** agar bisa diakses langsung lewat ponsel kapan saja.

---

## 🔑 Panduan Penggunaan

1. **Masuk ke Aplikasi:**
   - Masukkan `debugK.id` atau `GembrotL.id` pada kolom **username**.
   - Masukkan kata sandi pada kolom **password**, lalu tekan **Our December**.
2. **Membuka Surat:**
   - Masuk ke menu **Love Letters** melalui beranda atau bilah navigasi bawah.
   - Sentuh salah satu amplop untuk melihat animasi pembukaan surat dan membaca isinya.
   - Tekan **Kembali & Tutup Amplop** untuk menyegel kembali amplop.
3. **Menulis & Mengirim Surat Baru:**
   - Tekan tombol **Tulis Surat**.
   - Pilih penerima (**Aza** atau **Ian**), isi **Judul Amplop**, dan tulis **Isi Surat**.
   - Tekan **Segel & Kirim Surat**—surat akan langsung tersimpan di Firebase dan muncul di layar pasanganmu.

---

## ⚙️ Konfigurasi Firebase

Aplikasi ini terhubung ke Firebase Realtime Database pada *node* `love_letters` dengan struktur data berikut:

```json
{
  "love_letters": {
    "-UniquePushID": {
      "from": "Ian",
      "to": "Aza",
      "title": "Judul Amplop",
      "body": "Isi pesan surat cinta...",
      "timestamp": 1733115600000
    }
  }
}
```

Jika ingin menggunakan proyek Firebase milikmu sendiri, cukup ganti nilai `databaseURL` di dalam skrip inisialisasi:

```javascript
firebase.initializeApp({
  databaseURL: "https://december-with-you-default-rtdb.firebaseio.com/"
});
```

---

*Dibuat dengan sepenuh hati untuk menyimpan setiap cerita di bulan Desember dan seterusnya.* 💙
