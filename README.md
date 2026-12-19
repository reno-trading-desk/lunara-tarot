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

Situs utama di Netlify memakai salinan statis `index.html`. Setelah mengubah berkas di GitHub, unggah versi baru ke Netlify untuk memperbarui situs. Publikasi otomatis belum terhubung.

### GitHub Pages (opsional)

Di **Settings → Pages**, pilih **Deploy from a branch**, lalu pilih **main** dan **/ (root)**. Tekan **Save**. Perubahan pada `index.html` di cabang tersebut akan ikut diterbitkan.

## Privasi dan cara kerja

Lunara mengacak kartu di peramban. Kata kunci pada cerita membantu menyarankan fokus. Tafsir tertulis dipilih berdasarkan kartu, posisi, topik, dan fokus. Bacaan dirancang untuk refleksi pribadi.

Aplikasi tidak mengirim nama, cerita, atau catatan sesi ke server. Data sesi hilang saat sesi baru dimulai atau halaman dimuat ulang. PDF yang disimpan pengguna dapat memuat data pribadi.

## Kredit

Ilustrasi Rider–Waite–Smith oleh Pamela Colman Smith (1909), melalui [metabismuth/tarot-json](https://github.com/metabismuth/tarot-json). Font Cinzel, Cormorant Garamond, dan DM Sans berasal dari Google Fonts. Pemberitahuan lisensi font dan arsip kartu tercantum di bagian akhir `index.html`.
