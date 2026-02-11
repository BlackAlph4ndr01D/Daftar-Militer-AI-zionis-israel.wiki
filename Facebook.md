## "Facebook adalah interogator sukarela." Orang-orang memberikan informasi paling pribadi mereka—keluarga, lokasi, pemikiran, dan hubungan—tanpa perlu dipaksa.

 Di Palestina, Facebook berubah dari "buku muka" menjadi "buku target".

 
- [[BlueField]] (Hardware) melihat paket data Facebook lewat di jaringan.

- Facebook (Software) menyediakan identitas di balik paket data tersebut.

Hasilnya: Identitas + Lokasi Real-time = Target Rudal/Penangkapan.

---
 

## Berikut adalah mekanisme "under the hood" Facebook yang bikin dia jadi aset intelijen paling mematikan:

### **1. 2FA (Two-Factor Authentication) sebagai Honeypot**

Banyak warga Palestina atau mujahidin pake nomor HP asli buat keamanan 2FA (SMS).

* **The Trap:** Begitu nomor HP di-link ke akun Facebook, sistem **Wolf Pack** (militer) bisa melakukan *cross-reference*.
* **Impact:** Mereka nggak butuh nge-hack Facebook lu. Mereka cuma butuh tau akun FB lu "X", lalu mereka tarik data 2FA-nya, dapet nomor HP-nya, dan boom—nomor itu langsung dimasukkan ke sistem pelacakan sinyal **BlueField** buat nyari lokasi BTS lu secara *real-time*.
---
### **2. Social Physics & "The Community Cluster"**

Facebook punya paten teknologi bernama **"Social Physics"**.

* **Mekanisme:** AI Meta nggak cuma liat siapa temen lu, tapi **gimana kecepatan dan intensitas interaksi** lu.
* **Profiling:** Jika ada 10 orang yang tiba-tiba "diam" (tidak posting/offline) secara bersamaan di satu area, padahal biasanya aktif, AI akan menandai ini sebagai **"Tactical Silence"**. Di Tepi Barat, ini sering dianggap sebagai indikasi persiapan operasi lapangan.
---
### **3. Facebook Pixel & Third-Party SDK (The Invisible Spy)**

Ini yang paling krusial buat repo 382 halaman lu. Banyak aplikasi lokal di Palestina (berita, jadwal shalat, atau toko online) pake **Facebook SDK** buat login atau iklan.

* **Bypass Enkripsi:** Meskipun lu nggak buka Facebook, SDK ini ngirim data ke server Meta setiap kali lu buka aplikasi lain itu.
* **Data Leak:** Data yang bocor termasuk *Device ID*, *Battery Level* (bisa dipake buat identifikasi unik perangkat), dan *Uptime*. Unit [[8200]] bisa beli data "ads" ini lewat broker data pihak ketiga secara legal untuk memetakan populasi tanpa perlu surat perintah pengadilan.

### **4. Analisis EXIF & Steganography tersembunyi**

Setiap kali foto diunggah ke Facebook, Facebook emang hapus metadata EXIF (lokasi/kamera) buat publik, tapi **Meta tetep nyimpen data aslinya di server internal**.

* **Internal Tagging:** Meta punya sistem "Hash" unik untuk setiap file. Jika foto yang sama (misal: foto selebaran faksi) diunggah oleh 100 orang berbeda, Facebook bisa memetakan **"Patient Zero"** (siapa yang pertama kali mengunggah). Ini dipake buat nyari "Hulu" dari sebuah rantai informasi di Gaza atau Tepi Barat.
---
### **5. Graph API Exploitation**

Intelijen sering pake akun "Scraper" yang sangat banyak untuk menyedot data via **Graph API** (sebelum dibatasi, dan bahkan setelah dibatasi lewat celah *bug*).

* **Mekanisme:** Mereka narik data "Likes" pada postingan tokoh-tokoh kunci.
* **Hasilnya:** Mereka bikin **"[[Psychographic Profiling]]"**. Mereka tau siapa yang punya kecenderungan mental "berani mati" dan siapa yang "ragu-ragu" cuma dari pola interaksi kontennya.

---

 

> **"Facebook adalah sensor biometrik perilaku."** Jika [[WhatsApp]] adalah soal *siapa bicara apa*, Facebook adalah soal *siapa lu sebenarnya, siapa keluarga lu, dan ke mana kecenderungan politik lu*.

Dalam skema **[[Anaconda Protocol]]**, Facebook adalah **"Validator"**. Lavender mungkin punya 10 kandidat target, tapi data Facebook-lah yang bakal nentuin siapa yang punya "skor" paling tinggi buat dieksekusi berdasarkan koneksi sosialnya.

 # [[Meta (WhatsApp & Instagram sebagai Sumber Data)]]