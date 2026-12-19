# Lunara Tarot

**[Buka Lunara Tarot di HP atau desktop](https://lunara-tarot-id.netlify.app/)**

Bacaan tarot dalam bahasa Indonesia untuk ponsel dan desktop. Pilih sesi pribadi atau berdua, tentukan topik, lalu tarik lima kartu. Setiap sesi menyertakan pertanyaan refleksi, catatan pribadi, dan rangkuman yang bisa dicetak.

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
