## ✅ **Corsight Fortify: Platform Facial Recognition AI Israel**

**Corsight Fortify** adalah produk utama dari Corsight AI (perusahaan Israel), sebuah platform facial recognition berbasis AI yang dirancang khusus untuk lingkungan sulit dan keamanan tinggi. Ini adalah salah satu sistem pengenalan wajah paling canggih yang digunakan oleh militer dan kepolisian Israel.

### Kemampuan Utama Corsight Fortify
- Akurasi tinggi meski wajah hanya terlihat **20–30%** (masker, kacamata, topi, syal)
- Bekerja di **kondisi cahaya sangat rendah / gelap total**
- Mendeteksi wajah di video **buram**, sudut ekstrem, atau jarak jauh
- Kecepatan: memproses **ribuan wajah per detik**
- Integrasi dengan CCTV, kamera drone, kamera bodycam, dan checkpoint
- Cocok untuk **real-time matching** dengan database besar

### Penggunaan Militer Israel
Corsight Fortify digunakan secara aktif oleh **IDF** (terutama Unit 8200 dan Divisi Intelijen) sejak 2023–2025 untuk:
- **Checkpoint di Tepi Barat** (Hebron, Qalandiya, Bethlehem, Jenin)
- **Operasi di Gaza** — identifikasi dari rekaman drone dan CCTV
- **Integrasi dengan Red Wolf** — scan otomatis di pos pemeriksaan
- **Surveillance massal** — mencocokkan wajah dengan database **Wolf Pack** (2 juta+ wajah Palestina)

### Hubungan dengan Palestina
- Digunakan untuk **pengawasan massal tanpa consent** terhadap seluruh penduduk Palestina di Tepi Barat dan Gaza
- Memungkinkan **predictive arrest** — menangkap orang sebelum melakukan apa-apa
- Di checkpoint, setiap warga Palestina (termasuk anak-anak dan perempuan) discan wajahnya secara otomatis
- Contoh kasus terkenal: Penyair Palestina **Mosab Abu Toha** ditahan karena terdeteksi oleh Corsight Fortify di checkpoint

### Kritik Tajam
- Amnesty International: "Digital apartheid" — setiap warga Palestina diperlakukan sebagai tersangka potensial
- HRW: Tingkat false positive tinggi → penahanan salah sipil
- Tidak ada hak untuk membantah identifikasi yang salah
- Melanggar hak privasi, non-diskriminasi, dan hak atas kebebasan bergerak
- Digunakan untuk memperkuat kontrol pendudukan dan pencaplokan pemukiman Israel

 
### ✅ **Cara Kerja Teknis Corsight Fortify (Secara Detail)**

Corsight Fortify adalah sistem facial recognition berbasis AI yang sangat canggih karena dirancang untuk bekerja di kondisi ekstrem (video buram, cahaya rendah, wajah tertutup, sudut aneh, jarak jauh).

### Komponen Utama
1. **Input Video / Gambar**
   - Menerima feed dari CCTV, kamera drone, bodycam, atau kamera checkpoint
   - Mendukung resolusi rendah dan frame rate rendah

2. **Pre-processing**
   - Deteksi wajah (face detection) menggunakan model deep learning (CNN-based)
   - Alignment wajah (membetulkan sudut kepala, rotasi, skala)
   - Normalisasi cahaya dan kontras

3. **Feature Extraction (Inti Teknologi)**
   - Menggunakan **Deep Neural Network** (biasanya arsitektur ResNet atau EfficientNet yang dimodifikasi)
   - Menghasilkan "face embedding" — vektor matematis 512–1024 dimensi yang mewakili karakteristik unik wajah seseorang
   - Model ini dilatih dengan jutaan gambar wajah dari berbagai etnis, usia, dan kondisi

4. **Matching & Identification**
   - Membandingkan embedding wajah yang baru dengan database (Wolf Pack IDF)
   - Menggunakan **cosine similarity** atau **Euclidean distance** untuk menghitung kemiripan
   - Threshold biasanya 0.6–0.8 (jika di atas threshold → match)

5. **Post-processing**
   - Verifikasi tambahan (misalnya: usia, jenis kelamin, ciri khas)
   - Hitung confidence score (seberapa yakin sistem)
   - Output: Nama, ID, status wanted, skor kemiripan

### Keunggulan Teknis Corsight
- Bisa mengenali wajah yang hanya terlihat **20–30%** (masker, topi, syal)
- Bekerja di **kegelapan total** berkat infrared enhancement
- Toleransi terhadap **blur motion** dan resolusi rendah
- Kecepatan: **ribuan wajah per detik** pada hardware server kelas menengah

### Integrasi dengan Sistem IDF
Corsight Fortify terhubung langsung dengan:
- Wolf Pack (database biometrik 2 juta+ wajah Palestina)
- Red Wolf (sistem scan otomatis di checkpoint)
- Z-Tube (platform review video drone IDF)
- Lavender (AI targeting manusia)

Hasil: Wajah yang discan otomatis dicocokkan dengan database wanted list dalam waktu kurang dari 1 detik.

 