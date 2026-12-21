# Lunara Tarot

**[Buka Lunara Tarot di HP atau desktop](https://lunara-tarot-id.netlify.app/)**

[Bahasa Indonesia](https://lunara-tarot-id.netlify.app/?lang=id) · [English](https://lunara-tarot-id.netlify.app/?lang=en)

A five-card tarot reading in English and Indonesian. Choose any five numbers from a shuffled 78-card deck. Tap a selection again to change it before revealing the cards. Switch between ID and EN during a session to keep your cards, question and notes. Your own text stays in the language you wrote it in.

Bacaan tarot dalam bahasa Indonesia dan Inggris untuk ponsel dan desktop. Pilih sesi pribadi atau berdua, tentukan topik, lalu pilih lima nomor dari 1–78. Ketuk kembali kartu terpilih untuk menggantinya sebelum dibuka. Nomor menandai posisi setelah kartu dikocok. Setiap sesi menyertakan pertanyaan refleksi, catatan pribadi, dan rangkuman yang bisa dicetak.

## Bahasa

Gunakan tombol ID atau EN di bagian atas halaman. Tautan dengan parameter `?lang=id` atau `?lang=en` langsung memilih bahasa yang diminta. Tanpa parameter, Lunara mengikuti pilihan terakhir di perangkat atau bahasa peramban saat pertama dibuka. Hanya preferensi bahasa yang disimpan di penyimpanan lokal. Nama kartu bisa dicari dalam kedua bahasa.

## Menjalankan situs

Buka `index.html` di peramban modern. Ilustrasi 78 kartu, latar, font, dan kode audio tersedia dalam berkas tersebut. Musik menggunakan Web Audio API dan mulai setelah pengunjung menekan tombol putar atau memilih suasana.

## Publikasi

Untuk publikasi di Netlify, letakkan `index.html`, `robots.txt`, dan `sitemap.xml` di direktori publik yang sama. Untuk penggunaan pribadi secara luring, cukup buka `index.html`. Setelah mengubah berkas di GitHub, unggah versi baru ke Netlify untuk memperbarui situs. Publikasi otomatis belum terhubung.

### Pencarian Google

Alamat utama yang dicantumkan di metadata dan peta situs adalah https://lunara-tarot-id.netlify.app/. Kedua pilihan bahasa menggunakan halaman yang sama. Jika domain berganti, sesuaikan alamat di ketiga berkas publik. Pemilik situs bisa memantau pengindeksan melalui Google Search Console dengan properti awalan URL yang sama.

### GitHub Pages (opsional)

Di **Settings → Pages**, pilih **Deploy from a branch**, lalu pilih **main** dan **/ (root)**. Tekan **Save**. Perubahan pada `index.html` di cabang tersebut akan ikut diterbitkan.

## Privasi dan cara kerja

Saat dikocok di peramban, masing-masing dari 78 kartu punya peluang 50% muncul terbalik. Matikan **Sertakan kartu terbalik** sebelum mengocok jika ingin semua kartu tegak. Setiap kartu punya dua tafsir yang bisa dibandingkan di perpustakaan kartu. Posisi kartu yang dipilih tetap sama saat berganti bahasa.

Kamu bisa menulis pertanyaan sendiri atau memakai saran. Lunara mengenali kata kunci dalam pertanyaan dan cerita di perangkat. Periksa fokus dan **Maksud pertanyaan** sebelum mengocok. Kamu bisa mengoreksi keduanya. Rangkuman memadukan panduan tertulis dengan kartu, arah kartu, posisi dalam bacaan, dan maksud pertanyaan. Pencocokan otomatis bisa melewatkan nuansa. Gunakan bacaan untuk refleksi pribadi.

Reversals are enabled by default with an independent 50% chance per card. To draw only upright cards, turn off **Include reversed cards** before shuffling. Both custom and suggested questions use local rules and written interpretations. Review the focus and **Question intent** before you draw.

Aplikasi tidak mengirim nama, cerita, atau catatan sesi ke server. Data sesi hilang saat sesi baru dimulai atau halaman dimuat ulang. PDF yang disimpan pengguna dapat memuat data pribadi.

## Kredit

Ilustrasi Rider–Waite–Smith oleh Pamela Colman Smith (1909), melalui [metabismuth/tarot-json](https://github.com/metabismuth/tarot-json). Font Cinzel, Cormorant Garamond, dan DM Sans berasal dari Google Fonts. Pemberitahuan lisensi font dan arsip kartu tercantum di bagian akhir `index.html`.
