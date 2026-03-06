# 📋 Form Registrasi Mahasiswa — Bootstrap

> Proyek tugas mata kuliah **Pemrograman Web** — implementasi form interaktif menggunakan **Bootstrap 5**

---

## 🖥️ Tampilan Aplikasi

Form ini menampilkan halaman registrasi mahasiswa yang responsif, lengkap dengan validasi input dan progress bar kelengkapan form.

---

## 📌 Deskripsi Proyek

**Form Registrasi Mahasiswa** adalah aplikasi web berbasis HTML, CSS, dan JavaScript yang memanfaatkan framework **Bootstrap 5** untuk membangun antarmuka formulir yang modern, responsif, dan interaktif. Form ini dirancang untuk memudahkan pendataan mahasiswa baru dengan tampilan yang rapi dan pengalaman pengguna yang baik.

---

## ✨ Fitur Utama

| Fitur | Keterangan |
|-------|-----------|
| 📊 Progress Bar | Menampilkan persentase kelengkapan form secara real-time |
| ✅ Validasi Form | Validasi bawaan Bootstrap dengan pesan error informatif |
| 📱 Responsif | Tampilan menyesuaikan layar mobile, tablet, dan desktop |
| 🎨 Desain Modern | Gradasi warna, ikon Bootstrap Icons, dan layout yang bersih |
| 🔔 Alert Sukses | Notifikasi konfirmasi setelah form berhasil dikirim |
| ♻️ Tombol Reset | Menghapus seluruh isian form sekaligus |

---

## 🧩 Komponen Bootstrap yang Digunakan

### 1. Form Controls
```html
<input type="text" class="form-control" />
<input type="email" class="form-control" />
<input type="date" class="form-control" />
<input type="tel" class="form-control" />
<textarea class="form-control"></textarea>
<input type="file" class="form-control" />
```

### 2. Form Select (Dropdown)
```html
<select class="form-select">
  <option>Teknik Informatika</option>
  ...
</select>
```

### 3. Radio Button
```html
<div class="form-check">
  <input class="form-check-input" type="radio" name="jenisKelamin" />
  <label class="form-check-label">Laki-laki</label>
</div>
```

### 4. Checkbox
```html
<div class="form-check">
  <input class="form-check-input" type="checkbox" />
  <label class="form-check-label">Web Development</label>
</div>
```

### 5. Range Slider
```html
<input type="range" class="form-range" min="1" max="14" />
```

### 6. Input Group (dengan ikon)
```html
<div class="input-group">
  <span class="input-group-text"><i class="bi bi-person"></i></span>
  <input type="text" class="form-control" />
</div>
```

### 7. Grid Layout (Row & Col)
```html
<div class="row g-3">
  <div class="col-md-6"> ... </div>
  <div class="col-md-6"> ... </div>
</div>
```

### 8. Validasi Bootstrap
```html
<form class="was-validated">
  <input required />
  <div class="invalid-feedback">Pesan error...</div>
</form>
```

### 9. Progress Bar
```html
<div class="progress">
  <div class="progress-bar" style="width: 75%"></div>
</div>
```

---

## 🗂️ Struktur File

```
form-bootstrap/
│
├── index.html          # File utama (HTML, CSS, JS dalam satu file)
└── README.md           # Dokumentasi proyek ini
```

---

## 🚀 Cara Menjalankan

### Metode 1 — Buka Langsung di Browser
1. Download atau clone repositori ini
2. Buka file `index.html` dengan browser (Chrome, Firefox, Edge, dll.)
3. Form siap digunakan

### Metode 2 — Via GitHub Pages
1. Fork atau upload repositori ini ke GitHub
2. Buka **Settings** → **Pages**
3. Pilih branch `main`, folder `/ (root)`
4. Klik **Save** — link GitHub Pages akan aktif dalam beberapa menit

---

## 📝 Elemen Form & Fungsinya

| No | Elemen | Tipe Input | Keterangan |
|----|--------|-----------|-----------|
| 1 | Nama Depan | `text` | Wajib diisi |
| 2 | Nama Belakang | `text` | Wajib diisi |
| 3 | NIM | `text` | Wajib, 10 digit angka |
| 4 | Tanggal Lahir | `date` | Wajib diisi |
| 5 | Jenis Kelamin | `radio` | Pilih salah satu |
| 6 | Email | `email` | Wajib, format valid |
| 7 | No. HP | `tel` | Wajib, format 08xx |
| 8 | Alamat | `textarea` | Opsional |
| 9 | Program Studi | `select` | Wajib dipilih |
| 10 | Tahun Angkatan | `select` | Wajib dipilih |
| 11 | Semester | `range` | Slider 1–14 |
| 12 | Minat & Keahlian | `checkbox` | Pilih bebas |
| 13 | Foto | `file` | Opsional, JPG/PNG |
| 14 | Persetujuan | `checkbox` | Wajib dicentang |

---

## 🛠️ Teknologi yang Digunakan

- **HTML5** — Struktur halaman
- **CSS3** — Styling kustom (variabel CSS, gradient, animasi)
- **JavaScript (Vanilla)** — Logika validasi & progress bar
- **Bootstrap 5.3** — Framework CSS utama
- **Bootstrap Icons 1.10** — Library ikon
- **Google Fonts (Plus Jakarta Sans)** — Tipografi

---

## 👨‍💻 Informasi Pengembang

| | |
|---|---|
| **Nama** | *(Nama Mahasiswa)* |
| **NIM** | *(NIM Mahasiswa)* |
| **Mata Kuliah** | Pemrograman Web |
| **Program Studi** | *(Nama Prodi)* |
| **Dosen** | *(Nama Dosen)* |

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan tugas akademik. Bebas digunakan dan dimodifikasi untuk pembelajaran.
