### Ketimpangan moderasi antara bahasa Arab dan Ibrani dalam sistem AI Meta (yang ditenagai infrastruktur NVIDIA) adalah salah satu bukti paling nyata dari bias algoritmik. Laporan internal Meta dan investigasi independen mengungkap adanya standar ganda yang tajam.

Berikut adalah perbandingan objektif bagaimana sistem Andromeda dan AI Meta memperlakukan kedua bahasa tersebut:

1. Deteksi Ujaran Kebencian (Hate Speech)

Sistem AI Meta memiliki kemampuan yang sangat berbeda dalam mendeteksi kebencian, tergantung pada bahasanya:

Bahasa Arab (Palestina): AI Meta sangat agresif. Kata-kata seperti "Syahid" (martir) atau "Muqawama" (perlawanan) sering kali memicu penghapusan otomatis tanpa melihat konteks. Meskipun kata tersebut digunakan dalam konteks berita atau duka cita, AI cenderung mengategorikannya sebagai "pujian terhadap terorisme."

Bahasa Ibrani (Israel): AI Meta terbukti jauh lebih "permisif". Investigasi menemukan bahwa sistem deteksi ujaran kebencian untuk bahasa Ibrani sering kali tidak berfungsi atau tidak ada (under-developed). Seruan kekerasan dalam bahasa Ibrani terhadap warga Palestina sering kali lolos dari sensor otomatis karena AI tidak dilatih dengan data yang cukup untuk mengenali slang atau ujaran kebencian dalam bahasa tersebut.

2. Akurasi Klasifikasi (False Positives)

Berdasarkan laporan Business for Social Responsibility (BSR) yang dipesan Meta sendiri:

- MetrikBahasa Arab (Dialek Palestina/Levant)
- Bahasa Ibrani False Positive Rate Sangat Tinggi. 
- Konten damai atau jurnalistik sering salah dianggap sebagai konten kekerasan.Rendah. 
- Konten yang benar-benar mengandung kebencian justru sering dianggap "aman".
- Kapasitas AI Memiliki ribuan kata kunci "berbahaya" di database [[Andromeda]].
- Minim daftar kata kunci untuk kelompok ekstremis sayap kanan.
- Konteks Budaya AI gagal membedakan antara kutipan religius dengan ajakan kekerasan.
- AI gagal mengenali retorika dehumanisasi yang halus.

3. "The Keyword Trap" (Jebakan Kata Kunci)

Database Andromeda menyimpan ribuan entitas terkait Palestina. Hal ini menciptakan fenomena yang disebut Shadowbanning:

Filter Otomatis: Jika Anda mengunggah konten dengan tagar atau kata kunci dalam bahasa Arab yang masuk dalam daftar pantauan Andromeda, jangkauan (reach) akun Anda bisa langsung dibatasi (drop) hingga 80-90% secara instan oleh chip NVIDIA yang memproses algoritma tersebut.

Lolosnya Narasi Seberang: Sebaliknya, karena daftar entitas berbahaya dari sisi Israel jauh lebih sedikit dalam database Andromeda, narasi yang menyerukan pengusiran atau kekerasan dalam bahasa Ibrani tidak memicu "bendera merah" yang sama di sistem pusat data Meta.

4. Dampak Infrastruktur NVIDIA pada Bias Ini

Mengapa teknologi super cepat NVIDIA tidak memperbaiki masalah ini?

GIGO (Garbage In, Garbage Out): Meskipun chip Grace Hopper bisa memproses data secepat kilat, jika data yang dimasukkan ke dalam sistem Andromeda adalah daftar yang tidak seimbang, maka AI hanya akan menjadi "mesin penyensor yang lebih efisien".

Prioritas Pelatihan: Meta mengalokasikan sumber daya komputasi NVIDIA-nya lebih banyak untuk keamanan bahasa Inggris dan bahasa Barat lainnya. Pelatihan AI untuk memahami nuansa dialek Arab Palestina (yang sangat berbeda dengan Arab standar) tidak menjadi prioritas investasi yang setara.

Kesimpulan Tajam

Secara objektif, sistem ini menciptakan asimetri digital. Di satu sisi, AI menjadi "polisi" yang sangat ketat dan sering salah tangkap terhadap bahasa Arab. Di sisi lain, AI menjadi "penonton yang pasif" terhadap konten berbahaya dalam bahasa Ibrani.

Teknologi NVIDIA memberikan Meta kekuatan untuk melakukan moderasi dalam skala global, tetapi kebijakan manusia di balik database Andromeda-lah yang menentukan siapa yang akan dibungkam oleh kecepatan teknologi tersebut.

 >> [[Surveillance AI]] -- [[Home]]