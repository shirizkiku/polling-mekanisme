# Kamu Pilih Mekanisme Apa? — Layar Hasil Polling

Halaman 1920×1080 dengan grafik batang vertikal. Datanya dibaca dari Google Sheet dan diperbarui otomatis tiap 20 detik. Ada tombol **Download PNG** untuk operator.

Semua file sejajar (tanpa subfolder):

```
index.html                         ← halaman utama
montserrat-latin-600/700/800.woff2 ← font
template-sheet.xlsx                ← template Sheet
bg.jpg                             ← (opsional) gambar latar 1920×1080
```

## Google Sheet

**Tab `Pilihan`**

| kolom | isi |
|---|---|
| nama  | nama pilihan (mis. Voting) |
| suara | jumlah suara atau persen; halaman menghitung persennya (total selalu 100%) |
| ikon  | `voting` atau `musyawarah` (ikon bawaan), atau nama file gambar di repo (mis. `ikon.png`) |
| warna | warna batang & ikon (hex) |

Urutan baris = urutan batang dari kiri ke kanan. Bisa lebih dari 2 pilihan.

**Tab `Info`**

| kunci | nilai |
|---|---|
| keterangan | teks kiri bawah. Kosongkan = otomatis "Data per [tanggal] pukul [jam] WIB" |
| label, judul1, judul2, judul3 | teks judul (judul2 = yang berlatar hijau) |

Sheet harus dibagikan **Anyone with the link → Viewer**.

## Online-kan (GitHub Pages)

1. Buat repo baru (Public), mis. `polling-mekanisme`.
2. *Add file → Upload files* → seret semua file → *Commit changes*.
3. *Settings → Pages* → Deploy from a branch → `main` / `(root)` → Save.
4. Link operator: `https://USERNAME.github.io/polling-mekanisme/?sheet=ID_SHEET`

## Parameter URL

| parameter | fungsi |
|---|---|
| `?sheet=ID` | pakai Sheet tertentu |
| `&clean` | sembunyikan tombol Download PNG (untuk OBS) |
| `&status` | tampilkan jam update & pesan error (untuk cek, jangan saat siaran) |

Kalau Sheet gagal dibaca, layar tetap menampilkan data terakhir.
