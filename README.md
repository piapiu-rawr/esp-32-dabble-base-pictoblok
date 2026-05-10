Berikut adalah draf file `README.md` yang dirancang khusus agar mudah dipahami oleh siswa SD dan SMP. File ini menjelaskan proyek robot kamu dengan bahasa yang sederhana namun tetap teknis.

---

# 🤖 Proyek Robot Pintar: "BERANGKATT GO GO GO"

Halo teman-teman! Ini adalah proyek robot cerdas berbasis **ESP32** yang bisa kita kendalikan lewat HP menggunakan aplikasi **Dabble**. Robot ini bisa berjalan maju, mundur, belok, dan punya "lengan" atau "kepala" yang digerakkan oleh motor servo.

---

## 🌟 Apa Fungsi Coding Ini?

Coding ini dibuat agar robot kita punya "otak". Fungsinya adalah:

1. **Mendengarkan Perintah:** Menerima sinyal dari Bluetooth HP kamu.
2. **Menggerakkan Kaki:** Mengontrol 2 atau 4 roda untuk bergerak ke segala arah.
3. **Menggerakkan Sendi:** Mengontrol motor servo untuk menengok ke kanan atau kiri (sudut 45° sampai 135°).
4. **Keamanan:** Robot akan otomatis berhenti jika kita tidak menekan tombol apapun di HP.

---

## 🛠️ Komponen yang Digunakan

Agar coding ini bekerja, kita butuh:

* **ESP32** (Sebagai otak utama).
* **Motor Driver (L298N/Shield)** (Untuk memberi tenaga pada roda).
* **2 Motor DC & Roda** (Sebagai kaki robot).
* **1 Motor Servo** (Sebagai penggerak tambahan).
* **Baterai** (Sumber energi).
* **Smartphone** (Untuk remot kontrol).

---

## 🧠 Cara Kerja Robot (Penjelasan Sistematis)

Bayangkan robot ini seperti manusia:

1. **Telinga (Bluetooth):** Robot selalu mendengarkan apakah ada tombol yang ditekan di aplikasi Dabble.
2. **Otak (ESP32):** Jika tombol "Atas" ditekan, otak memerintahkan kaki untuk "Maju". Jika tombol "7" ditekan, otak memerintahkan motor servo berputar ke kanan.
3. **Otot (Motor):** Menerima perintah dari otak dan mengubahnya menjadi gerakan fisik.

### Daftar Tombol:

* **Tombol 0:** Maju
* **Tombol 1:** Mundur
* **Tombol 3:** Belok Kanan
* **Tombol 2:** Belok Kiri
* **Tombol 8 & 7:** Menggerakkan Servo (Lengan/Kepala)
* **Tanpa Tombol:** Berhenti (Stop)

---

## 🚀 Langkah Membuat dari Nol di PictoBlox

Kalau kamu mau membuat ulang coding ini dari awal menggunakan blok di PictoBlox, ikuti langkah ini:

### 1. Persiapan Awal

* Buka aplikasi **PictoBlox** di laptop.
* Pilih papan (Board) **ESP32**.
* Klik tombol **Extension** (pojok kiri bawah) dan tambahkan:
* **Dabble** (Untuk koneksi ke HP).
* **Actuators** (Untuk menggerakkan Servo).



### 2. Membuat Gerakan (Fungsi)

Buatlah blok khusus (Make a Block) untuk gerakan agar coding rapi:

* **Maju:** Nyalakan Pin 12 dan 26 (High), matikan Pin 13 dan 27 (Low).
* **Mundur:** Kebalikan dari maju.
* **Stop:** Matikan semua Pin (12, 13, 26, 27).

### 3. Mengatur Servo

* Buat variabel baru bernama `sudut_servo` dan beri nilai awal **90**.
* Gunakan blok "If-Then" untuk mengecek tombol Gamepad 7 dan 8.
* Setiap ditekan, tambah atau kurangi angka pada variabel `sudut_servo`.

### 4. Menghubungkan ke HP

* Gunakan blok `Dabble.begin` dan beri nama Bluetooth robotmu (contoh: "BERANGKATT GO GO GO").
* Pasang aplikasi **Dabble** di Playstore/Appstore.
* Pilih menu **Gamepad** di aplikasi Dabble untuk mulai mengontrol.

### 5. Upload!

Hubungkan ESP32 ke laptop dengan kabel USB, lalu klik tombol **Upload** di PictoBlox. Tunggu sampai muncul tulisan "Upload Successful".

---

## 📌 Catatan Pin (Jalur Kabel)

| Komponen | Pin di ESP32 |
| --- | --- |
| Motor Kiri | Pin 12 & 13 |
| Motor Kanan | Pin 26 & 27 |
| Motor Servo | Pin 33 |

**Selamat mencoba, para engineer muda! 🚀**

---

### Cara Menggunakan File Ini:

1. Copy teks di atas.
2. Buat file baru di folder proyekmu dengan nama `README.md`.
3. Paste teks tersebut dan simpan.

Jika kamu menggunakan GitHub, file ini akan otomatis tampil sebagai halaman depan penjelasan proyekmu!
