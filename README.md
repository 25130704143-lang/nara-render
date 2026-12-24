# Nara Render

[**▶ Buka notebook di Google Colab**](https://colab.research.google.com/github/25130704143-lang/nara-render/blob/main/Nara.ipynb)

Uji gerak satu gambar menjadi video vertikal 5 detik dengan LTX-Video. Target keluaran MP4 tanpa suara, 288 × 512 piksel, 16 fps. Prompt awal mengatur gerakan kecil sambil bergandengan tangan di peron.

## Mulai dari HP

1. Buka tautan di atas dan masuk ke Google. Jika menu tersembunyi, aktifkan **Situs desktop** di Chrome.
2. Pilih **Runtime → Change runtime type → T4 GPU** jika tersedia gratis. Jika kuota habis, coba lagi nanti.
3. Tekan ▶ di bagian 1. Tunggu sampai muncul pesan siap.
4. Jalankan bagian 2 dan pilih satu gambar JPG atau PNG vertikal 9:16 dari HP. Periksa pratinjau potongan gambar.
5. Jalankan bagian 3. Kamu bisa mengganti prompt dan seed. Biarkan tab terbuka selama Colab mengunduh model dan merender video.
6. Jalankan bagian 4 untuk menyimpan **Nara_01.mp4** sebelum sesi berakhir atau sebelum mengulang render.

GitHub menyimpan kode. Render berjalan di sesi Colab dan tidak terhubung ke Muse. Gambar serta hasil render tidak dikirim ke repo ini. Hapus output jika membagikan salinan notebook.

[Kuota Colab](https://research.google.com/colaboratory/faq.html) · [Model dan lisensi LTX-Video](https://huggingface.co/Lightricks/LTX-Video)
