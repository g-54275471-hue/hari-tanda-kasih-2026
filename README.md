# Hari Tanda Kasih SKJ 2026

## 1. Sambungkan Google Drive
1. Buka https://script.google.com dan log masuk menggunakan akaun yang mempunyai akses menulis ke folder Drive anda.
2. Klik New project (Projek baharu). Padam kod asal dalam Code.gs.
3. Buka fail AppsScript.gs dalam Notepad, salin semua kod dan tampal ke Code.gs. ID folder sudah diisi.
4. Klik Save, kemudian Deploy > New deployment. Pilih Web app.
5. Execute as: Me. Who has access: Anyone (bukan Anyone with Google account). Klik Deploy dan benarkan akses Google Drive. Jika pilihan Anyone tiada, pentadbir akaun sekolah mungkin menyekatnya.
6. Salin URL Web app yang berakhir dengan /exec. Buka config.js dalam Notepad. Tampal URL di antara tanda petik kosong. Contoh: const UPLOAD_URL = 'https://script.google.com/macros/s/ID_ANDA/exec'; Simpan.

## 2. Terbitkan di GitHub Pages
1. Ekstrak ZIP. Buka https://github.com dan daftar/log masuk.
2. Klik + > New repository. Nama: photobooth-skj-2026. Pilih Public, kemudian Create repository.
3. Pilih uploading an existing file (atau Add file > Upload files). Seret semua fail dan folder dari dalam folder photobooth, bukan ZIP atau folder induk. Pastikan index.html berada di aras utama dan folder frames mengandungi 8 PNG. Klik Commit changes.
4. Buka Settings > Pages. Source: Deploy from a branch. Branch: main, folder: /(root). Klik Save.
5. Tunggu sehingga Pages memaparkan pautan sebenar. Biasanya https://NAMA-AKAUN.github.io/photobooth-skj-2026/ . Kongsi pautan itu kepada tetamu.
6. Jika mengubah config.js kemudian, muat naik semula fail tersebut dan tukar nama CACHE dalam sw.js (contohnya jerantz-v2) supaya cache lama dikemas kini.

## 3. Guna aplikasi
Pilih warna dan bingkai, tekan Buka kamera, benarkan kamera. Zum bermula pada isi bingkai; tarik ke kiri untuk gambar penuh. Galeri boleh digunakan tanpa kamera. Tekan Ambil gambar, tunggu tiga saat. Muat Turun atau Simpan ke Foto. Pada iPhone gunakan Safari dan pilih Simpan Imej dalam menu Kongsi jika tersedia.

Android/Windows: tekan Pasang aplikasi jika pelayar menawarkan pemasangan; jika tidak, buka menu Chrome/Edge dan cari Pasang aplikasi. iPhone: Safari > Kongsi > Tambah ke Skrin Utama.

## 4. Ujian sebelum majlis (wajib)
- Buka pautan HTTPS pada iPhone sebenar, Android dan Windows. Cuba kedua-dua kamera, Galeri, zum kiri/kanan, semua bingkai, muat turun dan menu Kongsi iPhone.
- Pastikan fail JPEG benar-benar muncul di folder Drive dan status bertukar kepada Disimpan ke Google Drive. Jika status menunggu walaupun fail muncul, semak respons rentas domain (CORS) Apps Script; jangan anggap muat naik disahkan. Semak deployment Anyone dan URL /exec.
- Selepas lawatan pertama selesai dan semua aset dicache, hidupkan mod kapal terbang, buka semula aplikasi, ambil gambar. Hidupkan internet dan biarkan aplikasi terbuka sehingga status disimpan. Barisan IndexedDB boleh hilang jika data laman dipadam atau pelayar mengosongkan storan. Simpan salinan sendiri.
- Aplikasi tidak menjamin muat naik ketika ditutup; buka semula untuk menyambung. Nisbah 4:3 ialah permintaan ideal, perkakasan menentukan nisbah sebenar.
- Folder Drive tidak perlu dikongsi kepada umum. Skrip awam boleh disalah guna untuk menghantar JPEG; had saiz dan semakan penanda JPEG bukan pengesahan penuh kandungan atau perlindungan spam. Nyahaktifkan deployment selepas majlis. Dapatkan persetujuan tetamu/penjaga dan tetapkan akses serta tempoh simpanan gambar murid.

## Status ujian pembangunan
Semakan sintaks JavaScript lulus. Ujian Chromium automatik dicuba tetapi navigasi disekat oleh persekitaran (ERR_BLOCKED_BY_ADMINISTRATOR), termasuk localhost dan hos ujian. Tiada tangkapan skrin pelayar sebenar atau ujian kamera berjaya. Sampel JPEG berasingan ialah simulasi komposisi, bukan hasil kamera. Google Drive dan GitHub Pages belum diterbitkan atau diuji. Bingkai menggunakan PNG yang telah diluluskan, termasuk bentuk bukaan asal yang melengkung.
