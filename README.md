# LandGuard — GeoInt & Evakuasi Longsor

Aplikasi web prototipe berbasis **Geospatial Intelligence (GeoInt)** dan **Location-Based Service (LBS)** untuk pemantauan zona rawan longsor, peringatan dini berbasis geofencing, perhitungan jalur evakuasi, serta pelaporan kejadian warga secara *real-time*.

## Fitur Utama

* **Dashboard Pemetaan Spasial:** Menampilkan titik kejadian longsor, radius buffer kerawanan (Tinggi, Sedang, Ringan), lokasi posko evakuasi, laporan warga, dan posisi pengguna dengan filter 38 provinsi di Indonesia.
* **Sistem Peringatan Dini (Geofencing & LBS):** Mendeteksi posisi GPS pengguna (atau mode *Custom Lokasi GPS* untuk simulasi) dan memunculkan notifikasi visual serta alarm suara otomatis saat pengguna mendekati (`+500 m`) atau berada di dalam radius zona rawan.
* **Analisis GeoInt:** Menghitung skor kerawanan ilustratif berdasarkan parameter kemiringan lereng ($^\circ$) dan curah hujan ($\text{mm/hari}$).
* **Kalkulasi Jalur Evakuasi:** Mengurutkan posko terdekat menggunakan rumus *Haversine*, menghitung rute jalan melalui **OSRM**, memvisualisasikan segmen jalur yang bersinggungan dengan zona rawan, serta memberikan rekomendasi moda transportasi (jalan kaki, motor, atau mobil).
* **Laporan Warga (Real-Time):** Formulir pelaporan lapangan dengan pemilih koordinat peta/GPS yang tersimpan langsung ke database **Supabase** dan dapat diekspor ke format JSON.
* **Integrasi Data Eksternal:** Mendukung pengambilan payload JSON dari endpoint API eksternal (BPBD/BNPB) dengan fallback dataset simulasi lokal.

## Teknologi & Layanan

* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Pemetaan:** [Leaflet.js](https://leafletjs.com/) + Tile [OpenStreetMap](https://www.openstreetmap.org/)
* **Routing:** [OSRM (Open Source Routing Machine)](http://project-osrm.org/)
* **Database:** [Supabase](https://supabase.com/) (PostgreSQL) — tabel `landslide_zones`, `evacuation_shelters`, dan `laporan_warga`
* **Audio Alert:** Web Audio API

## Cara Menjalankan

1. **Struktur Proyek**

   ```text
   LandGuard/
   ├── css/
   │   └── style.css        # Stylesheet antarmuka aplikasi
   ├── index.html           # Halaman utama & logika aplikasi
   └── README.md            # Dokumentasi proyek
   ```

2. **Jalankan Melalui Server Lokal / HTTPS**

   * Jalankan LandGuard melalui (`https://landguard-pink.vercel.app/`)
   * Buka `index.html` menggunakan **VS Code Live Server**, Python (`python -m http.server 8080`), atau hosting HTTPS.
   * *Catatan:* Fitur **Geolocation (GPS)** dan **Web Audio API** memerlukan konteks aman (`localhost` atau `HTTPS`) serta izin akses lokasi dari browser.

3. **Pengujian Simulasi**

   * Gunakan tombol **⌖ Custom Lokasi GPS** pada header lalu klik area di dekat/dalam lingkaran zona rawan pada peta untuk menguji notifikasi dan alarm peringatan dini tanpa harus berpindah lokasi fisik.

## Identitas Kelompok

* **Mata Kuliah:** Global Positioning System (Kelas IF-B)
* **Anggota:**
  1. Grahito Ardianto Purnomo (`123240001`)
  2. Fahri Hidayatullah (`123240002`)
  3. Krocasadigandra Arzaq Kubro Muhammad (`123240015`)

> **Catatan Prototipe:** Aplikasi ini dikembangkan untuk keperluan akademik dan demonstrasi. Parameter skoring GeoInt dan rute OSRM bukan pengganti arahan resmi dari BPBD/BNPB di lapangan.
