# Nara Render

[**▶ Buka di Google Colab**](https://colab.research.google.com/github/25130704143-lang/nara-render/blob/main/Nara.ipynb)

Uji animasi dari satu gambar menggunakan LTX-Video. Video MP4 vertikal berdurasi 5 detik, 288 × 512 piksel, 16 fps, tanpa suara.

## Dari HP

1. Buka tautan tadi di tab baru. Versi ini berjudul **Nara · Render dari HP** dan hanya punya satu bagian kode.
2. Pilih GPU gratis di Runtime → Ubah jenis runtime jika tersedia. Jika kuota habis, coba lagi nanti.
3. Centang **siap_render** dan tekan **Jalankan semua**. Jika belum dicentang, notebook hanya menampilkan petunjuk.
4. Pilih satu gambar JPG, PNG atau WebP vertikal 9:16 untuk memulai. Model baru diunduh setelah gambar diterima.
5. Tunggu sampai unduhan MP4 muncul. Jika diblokir, buka panel File di Colab dan simpan berkas Nara_….mp4 sebelum sesi berakhir.

## Jika salah tekan

Saat memilih gambar, tekan **Cancel upload**. Saat render, pilih **Runtime → Hentikan eksekusi**. Setelah menyimpan hasil, putuskan runtime agar tidak memakai GPU saat menganggur. Setiap percobaan menggunakan gambar yang baru dipilih dan nama keluaran yang berbeda.

GitHub menyimpan kode. Render berjalan di Google Colab secara terpisah dari Muse. Gambar dan hasil tidak dipublikasikan ke repo. Hapus output pribadi sebelum berbagi salinan notebook.

[Kuota Colab](https://research.google.com/colaboratory/faq.html) · [Model dan lisensi LTX-Video](https://huggingface.co/Lightricks/LTX-Video)
