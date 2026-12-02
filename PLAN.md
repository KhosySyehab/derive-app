# DÉRIVE — Rencana Pengembangan

> **DÉRIVE: Aplikasi Perencana Micro-Itinerary Adaptif Berbasis LLM dengan Optimasi Urutan Waypoint, Integrasi GPS, OpenStreetMap, Kamera, dan Akselerometer**
>
> Final Project Pemrograman Mobile — Kelas B, Kelompok 15 (Khosyi, Ahmad Rafi, Ahsan)

| | |
|---|---|
| Mulai | Rabu, 2 Desember 2026 |
| Feature freeze | Senin, 7 Desember 2026 |
| **Demo** | **Rabu, 9 Desember 2026** |
| Luaran | Kode aplikasi (repo ini), laporan akhir, APK siap pakai |
| Platform | Android, **Java** + XML layout (View system), Android Studio (Gradle pakai Kotlin DSL) |

---

## Daftar isi

1. [Ringkasan](#1-ringkasan)
2. [Dokumen yang perlu disiapkan](#2-dokumen-yang-perlu-disiapkan)
3. [Lingkup MVP](#3-lingkup-mvp)
4. [Alur pengguna](#4-alur-pengguna)
5. [Arsitektur dan tech stack](#5-arsitektur-dan-tech-stack)
6. [Desain tiga sensor](#6-desain-tiga-sensor)
7. [Algoritma optimasi urutan waypoint](#7-algoritma-optimasi-urutan-waypoint)
8. [Struktur project](#8-struktur-project)
9. [Timeline 7 hari](#9-timeline-7-hari)
10. [Pembagian tugas](#10-pembagian-tugas)
11. [Pengujian](#11-pengujian)
12. [Rilis APK](#12-rilis-apk)
13. [Kerangka laporan akhir](#13-kerangka-laporan-akhir)
14. [Skenario demo](#14-skenario-demo)
15. [Risiko dan mitigasi](#15-risiko-dan-mitigasi)
16. [Checklist siap demo](#16-checklist-siap-demo)

---

## 1. Ringkasan

Pengguna mengisi **waktu luang, budget, mood, moda transport, dan titik awal**. Aplikasi lalu:

1. mengambil tempat di sekitar dari **OpenStreetMap**,
2. meminta **LLM (Gemini) memilih** kandidat yang cocok,
3. memakai **algoritma kita sendiri untuk mengurutkan dan menjadwalkan** (jam datang dan pergi per spot),
4. **menyusun ulang jadwal secara otomatis** selama perjalanan, berdasarkan GPS dan akselerometer.

Ada tiga hal yang membedakan DÉRIVE dari kelompok lain (ARAHIN, LokaRasa, Pitstop Recommender): **jadwal ber-jam**, **urutan hasil optimasi algoritma**, dan **replan otomatis**. Ketiganya wajib jadi.

> ⚠️ Waktunya cuma 7 hari, jadi lingkupnya sengaja dipangkas ke **P0**. P1 hanya dikerjakan kalau P0 selesai sebelum hari Minggu.

---

## 2. Dokumen yang perlu disiapkan

PRD dan SRS **tidak dibuat sebagai dokumen terpisah**. Isinya dimasukkan langsung ke laporan akhir (Bab 2 dan 3) supaya tidak dikerjakan dua kali.

| Dokumen | Perlu? | Isi minimal | Tenggat |
|---|---|---|---|
| `PLAN.md` (file ini) | Ya | Rencana, lingkup, timeline | Rab 2 Des |
| Spesifikasi ringkas (Bab 2–3 laporan) | Ya | Masalah, persona, user stories, kebutuhan fungsional FR-xx dan non-fungsional, peran sensor | Kam 3 Des (draf) |
| Wireframe | Ya (sederhana) | Sketsa 5 layar: Input, Preview, Perjalanan, Kamera, Recap. Cukup Figma atau foto kertas | Kam 3 Des |
| Diagram arsitektur + ERD | Ya | Lihat bagian 5 dan 8. Mermaid di repo sudah cukup | Kam 3 Des |
| `README.md` | Ya | Deskripsi, fitur, screenshot, cara build, cara isi API key, link APK | Sel 8 Des |
| Laporan akhir | Ya (luaran) | Lihat bagian 13 | Sel 8 Des |
| APK release | Ya (luaran) | Ter-sign, dilampirkan di GitHub Releases | Sel 8 Des |
| Video demo cadangan | Disarankan | 2–3 menit rekaman uji lapangan | Sen 7 Des |

**Tidak perlu:** SRS formal IEEE 830, PRD panjang, business model canvas.

---

## 3. Lingkup MVP

| # | Fitur | Prioritas | Sensor | Catatan |
|---|---|---|---|---|
| F1 | Form input: durasi, budget, mood, transport, titik awal | P0 | GPS | Default titik awal = lokasi sekarang |
| F2 | Ambil tempat sekitar dari Overpass (OSM) | P0 | – | Radius disesuaikan dengan moda transport |
| F3 | LLM memilih 4–6 kandidat + alasan + perkiraan lama singgah | P0 | – | LLM **hanya boleh memilih dari daftar ID OSM** yang dikirim |
| F4 | Matriks waktu tempuh (OpenRouteService) | P0 | – | Fallback: jarak haversine ÷ kecepatan rata-rata |
| F5 | Optimizer urutan + jadwal jam | P0 | – | Algoritma sendiri + unit test |
| F6 | Preview: peta osmdroid + marker + polyline + daftar timeline | P0 | – | |
| F7 | Mode perjalanan: foreground service + auto check-in | P0 | GPS, akselerometer | |
| F8 | Deteksi aktivitas + hitung langkah | P0 | Akselerometer | Dari data mentah |
| F9 | Replan otomatis (telat / spot terlewati / spot ditambah) | P0 | GPS, akselerometer | Pembeda utama |
| F10 | Kamera "Scan": foto poster/tempat → AI menawarkan sisipan ke jadwal | P0 | Kamera | Ini syarat sensor ketiga, jadi wajib |
| F11 | Recap: rute aktual, langkah, durasi, foto | P1 | GPS, kamera | |
| F12 | Riwayat itinerary (Room) | P1 | – | Kalau mepet, cukup simpan itinerary terakhir |
| F13 | Login, sinkron cloud, berbagi | ❌ | – | Di luar lingkup |

**Di luar lingkup:** reservasi atau tiket, ulasan, iOS, navigasi belokan per belokan (tombol "Buka di Google Maps" lewat intent saja).

---

## 4. Alur pengguna

1. Buka aplikasi, beri izin lokasi dan kamera (ada penjelasan sebelum dialog izin muncul).
2. Isi form, misalnya *3 jam · Rp100.000 · chill · jalan kaki · dari sini*.
3. Aplikasi mengambil tempat dari OSM, LLM memilih kandidat, lalu optimizer menyusun urutan dan jam.
4. Layar **Preview** menampilkan peta, rute, dan timeline. Pengguna bisa menghapus spot lalu menekan *Susun ulang*.
5. Tekan **Mulai**: tracking aktif, dan tiap spot otomatis ter-check-in.
6. Kalau telat lebih dari 15 menit atau ada spot yang terlewati, muncul notifikasi *"Jadwal disesuaikan"* beserta jadwal baru.
7. Kapan saja, pengguna bisa memotret poster atau tempat lewat **Scan**. AI menawarkan *"Sisipkan ke jadwal?"*.
8. Setelah selesai, muncul **Recap**.

```mermaid
flowchart LR
    A[Form input] --> B[Overpass: tempat sekitar]
    B --> C[Gemini: pilih kandidat]
    C --> D[ORS: matriks waktu]
    D --> E[Optimizer]
    E --> F[Preview peta + timeline]
    F -->|Mulai| G[Mode perjalanan]
    G -->|telat / terlewati| E
    H[Kamera Scan] -->|spot baru| E
    G -->|selesai| I[Recap]
```

---

## 5. Arsitektur dan tech stack

Stack: **Java** + XML layout (View system) + `SensorManager`. File Gradle (`build.gradle.kts`) tetap memakai Kotlin DSL bawaan Android Studio; itu hanya konfigurasi build, tidak memengaruhi kode aplikasi.

```mermaid
flowchart TB
    subgraph HP["Aplikasi Android"]
        UI["Activity/Fragment + XML layout<br/>(ViewBinding)"]
        VM["ViewModel + Repository<br/>(ExecutorService, LiveData)"]
        OPT["Optimizer<br/>(urutan + jam)"]
        TRIP["TripService<br/>(foreground service)"]
        DB["Room"]
        GPS["GPS<br/>FusedLocation"]
        ACC["Akselerometer<br/>SensorManager"]
        CAM["Kamera<br/>CameraX"]
        UI --> VM
        VM --> OPT
        VM --> DB
        VM --> TRIP
        GPS --> TRIP
        ACC --> TRIP
        TRIP -->|replan| OPT
        CAM --> VM
    end
    VM -->|Firebase AI Logic| GEM["Gemini API"]
    VM --> OVP["Overpass + Nominatim"]
    VM --> ORS["OpenRouteService"]
    UI --> TILE["Tile OSM (osmdroid)"]
```

| Kebutuhan | Library / layanan |
|---|---|
| UI | XML layout + ViewBinding, Material Components, RecyclerView |
| Arsitektur | MVVM: `ViewModel` + `LiveData`, Repository. Kerja di background pakai `ExecutorService`; hasil dikirim ke UI dengan `LiveData.postValue()` |
| Peta | `org.osmdroid:osmdroid-android` |
| Lokasi | `com.google.android.gms:play-services-location` (FusedLocationProviderClient) |
| Akselerometer | `SensorManager` + `Sensor.TYPE_ACCELEROMETER` |
| Kamera | CameraX (`camera-camera2`, `camera-lifecycle`, `camera-view`) |
| Database lokal | Room (`room-runtime` + `annotationProcessor` `room-compiler`). Query Room tidak boleh di main thread, jalankan lewat `ExecutorService` |
| HTTP | Retrofit + OkHttp + `converter-gson`. Panggil dengan `call.enqueue(callback)` supaya otomatis di background |
| LLM | **Firebase AI Logic** (Gemini Developer API), jadi tidak perlu backend dan API key tidak ditanam di APK. Dari Java pakai `GenerativeModelFutures.from(model)` yang mengembalikan `ListenableFuture`, lalu tangani hasilnya dengan `Futures.addCallback(...)`. Kalau tidak sempat setup Firebase: Gemini REST API dengan key di `local.properties` → `BuildConfig` (key wajib dibatasi ke package + SHA-1 aplikasi) |
| Data tempat | Overpass API (tag `amenity`, `tourism`, `leisure`, `shop`) dan Nominatim untuk mencari alamat |
| Waktu tempuh | OpenRouteService Matrix + Directions (free API key). Profil: `foot-walking`, `driving-car` |

> Pakai versi library terbaru yang kompatibel dengan versi Android Studio kalian. Jangan lupa set `Configuration.getInstance().userAgentValue = BuildConfig.APPLICATION_ID` sebelum memakai osmdroid, karena server tile OSM menolak request tanpa user agent.

**Kontrak output LLM (pemilihan kandidat):**

```json
{
  "kandidat": [
    {
      "osm_id": "node/123456",
      "alasan": "Kafe tenang dengan colokan, cocok buat mood chill",
      "lama_singgah_menit": 45,
      "perkiraan_biaya": 30000,
      "skor_relevansi": 0.9
    }
  ]
}
```

Output kamera (Scan):

```json
{
  "jenis": "poster_acara | menu | tempat | lainnya",
  "nama": "Pameran Seni Rupa",
  "petunjuk_lokasi": "Galeri Dewan Kesenian Surabaya",
  "waktu_acara": "2026-12-06T19:00",
  "ringkasan": "Pameran gratis, buka sampai jam 21.00"
}
```

Semua respons divalidasi. ID yang tidak ada di daftar OSM dibuang. Kalau JSON rusak, aplikasi retry sekali, lalu fallback ke pemilihan berbasis aturan (kategori yang cocok dengan mood, diurutkan berdasarkan jarak).

---

## 6. Desain tiga sensor

Setiap sensor harus **mengubah perilaku aplikasi**, bukan cuma menampilkan angka.

### GPS
- Titik awal itinerary diambil dari lokasi sekarang.
- `TripService` (foreground service, tipe `location`) membaca lokasi tiap 5–10 detik.
- **Auto check-in:** jarak ke spot berikutnya dihitung sendiri (`Location.distanceBetween`) dengan radius 60 m. Cara ini dipilih karena Geofencing API butuh izin lokasi latar belakang.
- **Deteksi telat:** kalau `sekarang > rencana_datang + 15 menit`, atau spot ke-(i+1) sudah dicapai sebelum spot ke-i, replan dipicu.
- Jejak lokasi disimpan untuk menggambar rute aktual di Recap.

### Akselerometer
- Daftarkan listener `TYPE_ACCELEROMETER` dengan `SENSOR_DELAY_GAME` (±50 Hz).
- Hitung magnitudo `√(x²+y²+z²)`, kurangi gravitasi dengan low-pass filter, lalu olah per **jendela 3 detik**.
- Klasifikasi berbasis aturan (ambang di-tuning dari data rekaman sendiri):
  - simpangan baku rendah → **DIAM**
  - puncak berirama ±1,5–2,5 Hz → **JALAN** (setiap puncak dihitung satu langkah)
  - getaran tidak berirama + kecepatan GPS > 15 km/jam → **KENDARAAN**
- Dipakai untuk:
  1. **Konfirmasi check-in**: spot dianggap dikunjungi hanya kalau pengguna DIAM/JALAN pelan di dalam radius, bukan sekadar lewat dengan kendaraan.
  2. **Kalibrasi kecepatan jalan pribadi**: jarak GPS dibagi waktu berstatus JALAN. Hasilnya dipakai untuk mengoreksi matriks waktu saat replan.
  3. **Langkah** untuk ditampilkan di Recap.
- Langkah dihitung sendiri dari data mentah, bukan dari `TYPE_STEP_COUNTER`, supaya pemakaian akselerometernya jelas.

### Kamera
- Pakai CameraX `ImageCapture`. Foto dikecilkan ke sisi terpanjang ±1024 px.
- **Scan:** foto + prompt dikirim ke Gemini, lalu keluar JSON (lihat bagian 5). `petunjuk_lokasi` dicocokkan lewat Nominatim/Overpass, lalu muncul dialog *"Sisipkan ke jadwal?"*. Kalau setuju, spot baru dikunci dan optimizer dijalankan ulang.
- **Foto per spot** (P1): disimpan dengan koordinat dan ditampilkan di Recap.

### Izin (`AndroidManifest.xml`)
```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.CAMERA"/>
<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
<uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION"/>
```
Akselerometer tidak butuh izin.

---

## 7. Algoritma optimasi urutan waypoint

Ini inti klaim judul, jadi **ditulis sendiri** dan **wajib diberi unit test**.

**Input:** titik awal `s`, jam mulai `t0`, durasi total `D`, kandidat `n ≤ 7` (masing-masing punya lama singgah `d_i`, jam buka `[open_i, close_i]`, skor relevansi `r_i`), dan matriks waktu tempuh `T` berukuran `(n+1) × (n+1)`.

**Langkah:**
1. Hitung semua permutasi kandidat (7! = 5.040, sangat ringan).
2. Untuk tiap urutan, simulasikan waktu: `tiba = pergi_sebelumnya + T[a][b]`. Kalau tiba sebelum jam buka, tunggu sampai buka.
3. Biaya = total waktu tempuh + total waktu tunggu + penalti besar kalau melewati jam tutup atau melewati `t0 + D`.
4. Ambil urutan dengan biaya terkecil yang valid.
5. Kalau tidak ada urutan yang valid, buang kandidat dengan `r_i` terendah, lalu ulangi dari langkah 1.
6. **Replan** memanggil fungsi yang sama dengan `s` = posisi sekarang, `t0` = sekarang, `D` = sisa waktu. Spot yang sudah dikunjungi dibuang, spot terkunci wajib masuk.

```java
// domain/optimizer/Stop.java
public final class Stop {
    public final String id;
    public final int dwellMin;   // lama singgah (menit)
    public final int openMin;    // jam buka, menit sejak 00.00
    public final int closeMin;   // jam tutup, menit sejak 00.00
    public final double score;   // skor relevansi dari LLM
    public boolean locked;       // wajib masuk jadwal

    public Stop(String id, int dwellMin, int openMin, int closeMin, double score) {
        this.id = id; this.dwellMin = dwellMin;
        this.openMin = openMin; this.closeMin = closeMin; this.score = score;
    }
}

// domain/optimizer/ScheduledStop.java
public final class ScheduledStop {
    public final Stop stop;
    public final int arriveMin;
    public final int leaveMin;

    public ScheduledStop(Stop stop, int arriveMin, int leaveMin) {
        this.stop = stop; this.arriveMin = arriveMin; this.leaveMin = leaveMin;
    }
}

// domain/optimizer/Optimizer.java
public final class Optimizer {
    /**
     * @param stops     kandidat (n <= 7)
     * @param travel    matriks waktu tempuh (menit); index 0 = titik awal, i+1 = stops.get(i)
     * @param startMin  jam mulai, menit sejak 00.00
     * @param budgetMin durasi total yang tersedia (menit)
     * @return urutan terbaik beserta jam datang/pergi
     */
    public static List<ScheduledStop> optimize(List<Stop> stops, int[][] travel,
                                               int startMin, int budgetMin) {
        // 1. permutasi rekursif atas indeks 0..n-1
        // 2. simulasikan waktu tiap urutan, hitung biaya + penalti
        // 3. tidak ada yang valid -> buang skor terendah (kecuali locked), ulangi
    }
}
```

Optimizer sengaja ditulis sebagai **Java murni tanpa dependensi Android**, jadi bisa diuji dengan JUnit biasa di `src/test` tanpa emulator.

**Unit test minimal:**
- Tiga titik segaris: urutannya harus A→B→C, bukan A→C→B.
- Durasi tidak cukup: spot dengan skor terendah dibuang.
- Spot yang baru buka jam 10.00 tidak boleh dijadwalkan sebelum jam 10.00.
- Replan dari posisi tengah jalan: spot yang sudah dikunjungi tidak muncul lagi.

---

## 8. Struktur project

```
app/src/main/java/com/pemmob/derive/
├── data/
│   ├── local/          # Room: AppDatabase, ItineraryDao, entity
│   ├── remote/         # OverpassApi, OrsApi, NominatimApi, GeminiClient
│   └── repository/     # ItineraryRepository, PlaceRepository
├── domain/
│   ├── optimizer/      # Optimizer.java, Stop.java, ScheduledStop.java (+ OptimizerTest.java di src/test)
│   └── activity/       # ActivityClassifier.java, StepDetector.java
├── service/
│   └── TripService.java  # foreground service: GPS + akselerometer + replan
├── ui/
│   ├── input/          # InputActivity / Fragment
│   ├── preview/        # PreviewActivity (peta + timeline)
│   ├── trip/           # TripActivity (mode perjalanan)
│   ├── scan/           # ScanActivity (CameraX)
│   └── recap/          # RecapActivity
└── util/               # PermissionHelper, GeoUtils, TimeUtils
```

**Skema data (Room):**

```mermaid
erDiagram
    ITINERARY ||--o{ STOP : berisi
    ITINERARY ||--o{ TRIP_POINT : merekam
    ITINERARY {
        long id
        string judul
        long dibuat
        int durasi_menit
        int budget
        string mood
        string transport
        string status
    }
    STOP {
        long id
        long itinerary_id
        string osm_id
        string nama
        double lat
        double lon
        int urutan
        long rencana_datang
        long rencana_pergi
        long aktual_datang
        long aktual_pergi
        string foto_uri
        boolean dikunci
    }
    TRIP_POINT {
        long id
        long itinerary_id
        long waktu
        double lat
        double lon
        string aktivitas
        int langkah
    }
```

**Rahasia & konfigurasi:** `local.properties` (berisi `ORS_API_KEY`, `GEMINI_API_KEY` kalau tidak pakai Firebase), `google-services.json`, dan file keystore **tidak boleh di-commit**. Masukkan ke `.gitignore` dan buat `local.properties.example`.

**Alur Git:** `main` selalu bisa di-build. Kerjakan tiap fitur di branch `feat/<nama>`, lalu buka PR dan minta satu orang lain me-review sebelum merge.

**Setup kolaborasi (sekali di awal):**
1. Satu orang membuat project di Android Studio, lalu **VCS → Enable Version Control Integration → Git**, dan **Git → GitHub → Share Project on GitHub**.
2. Di GitHub, buka **Settings → Collaborators** lalu undang dua anggota lain.
3. Anggota lain memakai **File → New → Project from Version Control** dan menempelkan URL repo.
4. Kalau login GitHub di Android Studio gagal: buat Personal Access Token (scope `repo`) lalu pilih **Settings → Version Control → GitHub → Log In with Token**. Bisa juga pakai GitHub Desktop atau `git` di terminal.

**Rutinitas harian:**
- Sebelum mulai kerja: `git pull` (**Git → Pull**), lalu buat atau pindah ke branch fitur.
- Commit kecil-kecil, push ke branch sendiri, lalu buka Pull Request ke `main`.
- Jangan dua orang mengedit file layout XML yang sama di waktu bersamaan, karena konflik XML paling ribet. Pembagian peran di bagian 10 sudah memisahkan file per orang.
- `.gitignore` bawaan Android Studio sudah benar (`/build`, `.gradle`, `local.properties`, sebagian `.idea`). Gradle wrapper (`gradlew`, `gradle/wrapper/`) **tetap di-commit**.

---

## 9. Timeline 7 hari

```mermaid
gantt
    title DÉRIVE — 2 s.d. 9 Desember 2026
    dateFormat YYYY-MM-DD
    axisFormat %a %d
    section Persiapan
    Setup repo, API key, spesifikasi       :a1, 2026-12-02, 1d
    section Inti
    Peta, lokasi, Overpass, Gemini, optimizer :a2, 2026-12-03, 1d
    Pipeline end-to-end                     :a3, 2026-12-04, 1d
    Itinerary end-to-end jalan              :milestone, m1, 2026-12-04, 0d
    section Sensor
    TripService, check-in, akselerometer    :a4, 2026-12-05, 1d
    Replan + kamera Scan                    :a5, 2026-12-06, 1d
    section Rilis
    Feature freeze + uji lapangan           :milestone, m2, 2026-12-07, 0d
    Uji lapangan, bugfix, draf laporan      :a6, 2026-12-07, 1d
    APK release, laporan final, README      :a7, 2026-12-08, 1d
    Demo                                    :milestone, m3, 2026-12-09, 0d
```

| Hari | Tanggal | Target | Selesai kalau |
|---|---|---|---|
| H0 | Rab 2 Des | Repo GitHub + project Android (`com.pemmob.derive`), dependency, ambil API key ORS + setup Firebase AI Logic, bagi peran, draf spesifikasi | Project bisa di-build semua orang; key sudah jalan |
| H1 | Kam 3 Des | **A:** peta osmdroid + lokasi sekarang + marker Overpass. **B:** `Optimizer` + unit test, client Gemini + ORS. **C:** layout XML Input + Preview, wireframe | Peta menampilkan tempat sekitar; unit test optimizer hijau |
| H2 | Jum 4 Des | Sambungkan semuanya: Form → Overpass → Gemini → ORS → Optimizer → Preview | ✅ **Milestone: itinerary end-to-end jalan di HP** |
| H3 | Sab 5 Des | **A:** `TripService` + auto check-in + notifikasi. **C:** `ActivityClassifier` + `StepDetector`, rekam data sensor. **B:** logika replan | Uji jalan pendek: check-in otomatis jalan |
| H4 | Min 6 Des | Replan tersambung ke TripService; **Kamera Scan** + sisipkan spot; Recap sederhana; simpan ke Room | Replan muncul saat sengaja telat; Scan bisa menambah spot |
| H5 | Sen 7 Des | 🔒 **Feature freeze.** Uji lapangan 2–3 skenario di sekitar ITS, perbaiki bug, rekam video cadangan, draf laporan Bab 1–4 | Tidak ada crash di skenario utama |
| H6 | Sel 8 Des | Error/empty state, onboarding izin, APK release ter-sign, uji ke 2–3 teman, laporan final, README + screenshot, slide demo | APK terpasang di HP orang lain dan bisa dipakai tanpa dipandu |
| H7 | Rab 9 Des | 🎤 **Demo** | |

**Aturan potong lingkup kalau telat:**
- Jum 4 Des malam pipeline belum jalan → ganti ORS dengan estimasi haversine, Room diganti satu file JSON.
- Min 6 Des malam replan belum jalan → replan dipicu manual lewat tombol *"Saya telat"*, deteksi otomatis menyusul.
- Recap dan riwayat (P1) dipotong lebih dulu, **jangan** kamera atau akselerometer karena keduanya syarat sensor.

---

## 10. Pembagian tugas

| Peran | Tanggung jawab | Sensor | Orang |
|---|---|---|---|
| **A — Peta & Perjalanan** | osmdroid, lokasi, `TripService`, auto check-in, notifikasi, rute aktual, layar Trip & Recap | GPS | _diisi_ |
| **B — AI & Optimasi** | Overpass, ORS, Gemini (prompt + parsing + fallback), `Optimizer` + unit test, logika replan, Room | – | _diisi_ |
| **C — UI, Kamera & Aktivitas** | Layout XML semua layar, onboarding izin, CameraX Scan, `ActivityClassifier` + `StepDetector` | Kamera, akselerometer | _diisi_ |

**Bersama:** uji lapangan (H5), laporan akhir (tiap orang menulis bab sesuai bagiannya), dan video/slide demo.

Peran B menyiapkan **data dummy** (`FakeRepository`) di H1, supaya A dan C bisa langsung kerja tanpa menunggu API selesai.

---

## 11. Pengujian

| Jenis | Isi | Kapan |
|---|---|---|
| Unit test | `Optimizer` (4 kasus di bagian 7), `ActivityClassifier` dengan data rekaman | H1–H3 |
| Uji parser LLM | 10–20 respons, termasuk JSON rusak dan ID yang tidak ada di daftar. Aplikasi tidak boleh crash | H2 |
| Uji sensor | Rekam data diam / jalan / naik motor. Bandingkan 100 langkah hitungan manual dengan hitungan aplikasi | H3 |
| Uji lapangan | (1) jalan kaki 1–2 jam sekitar ITS, (2) motor ke area Keputih/Mulyosari, (3) sengaja telat 20 menit untuk memicu replan | H5 |
| Uji pengguna | 2–3 teman di luar kelompok, tanpa dipandu. Catat kendalanya | H6 |
| Uji kondisi buruk | Internet mati, GPS mati, izin ditolak, kuota API habis | H6 |

Hasil uji (tabel + screenshot) masuk ke **Bab 5 laporan**.

---

## 12. Rilis APK

"Siap pakai" berarti orang di luar tim bisa memasang APK dan memakainya tanpa dipandu.

- [ ] Onboarding singkat dan penjelasan sebelum meminta izin
- [ ] Loading, empty, dan error state di setiap layar yang memanggil jaringan
- [ ] Tracking berhenti otomatis saat trip selesai (hemat baterai)
- [ ] Ikon aplikasi dan nama "DÉRIVE"
- [ ] `versionCode` / `versionName` diisi (mis. `1.0.0`)
- [ ] **Build → Generate Signed App Bundle / APK → APK → release**, pakai keystore tim (simpan di Drive kelompok, **jangan** di-commit)
- [ ] Upload ke **GitHub Releases** (`v1.0.0`), lalu tautkan di README
- [ ] Uji pasang di minimal 2 HP berbeda merek

---

## 13. Kerangka laporan akhir

1. **Pendahuluan:** latar belakang, rumusan masalah, tujuan, batasan, manfaat
2. **Analisis kebutuhan** *(pengganti PRD)*: persona, user stories, perbandingan dengan aplikasi sejenis (Google Maps, ARAHIN, LokaRasa) beserta pembedanya
3. **Spesifikasi sistem** *(pengganti SRS)*: kebutuhan fungsional FR-01 dst., non-fungsional, use case, peran tiap sensor
4. **Perancangan:** arsitektur, ERD, algoritma optimizer (pseudocode + kompleksitas), desain prompt LLM, desain UI
5. **Implementasi:** potongan kode penting (Optimizer, TripService, ActivityClassifier, Scan), screenshot tiap layar
6. **Pengujian:** hasil unit test, akurasi deteksi aktivitas dan langkah, hasil uji lapangan, hasil uji pengguna
7. **Penutup:** kesimpulan, keterbatasan, saran pengembangan

**Lampiran:** link repo, link APK, pembagian tugas anggota.

---

## 14. Skenario demo

Durasi ±7–10 menit:

1. **Masalah** (30 detik): "Lagi gabut 3 jam, mau ke mana?"
2. **Live:** isi form, generate, lalu tunjukkan peta + timeline + alasan AI.
3. **Tunjukkan optimizer:** hapus satu spot → *Susun ulang* → urutan dan jam berubah.
4. **Kamera Scan live:** foto poster/brosur yang disiapkan → *Sisipkan ke jadwal*.
5. **Video uji lapangan:** auto check-in, deteksi jalan/diam, replan saat telat. GPS di dalam kelas tidak bisa diandalkan, jadi bagian ini pakai video.
6. **Recap** dan penutup.

Siapkan juga **mode simulasi**: replay jejak GPS hasil rekaman, untuk berjaga-jaga kalau dosen minta demo replan secara live.

---

## 15. Risiko dan mitigasi

| Risiko | Mitigasi |
|---|---|
| Waktu cuma 7 hari | Lingkup P0 saja; patuhi aturan potong lingkup di bagian 9; milestone end-to-end di H2 |
| Data OSM Surabaya kurang lengkap (`opening_hours` kosong) | Jam buka default per kategori; tempat dari kamera Scan bisa ditambahkan |
| LLM mengarang tempat / JSON rusak | Hanya memilih dari ID yang dikirim; validasi; retry 1×; fallback berbasis aturan |
| Kuota API gratis habis saat demo | Cache respons terakhir; siapkan API key cadangan; mode simulasi |
| GPS tidak akurat di dalam ruangan | Video uji lapangan + replay jejak rekaman |
| Foreground service dimatikan HP (Xiaomi, Oppo, dll.) | Notifikasi persisten; panduan menonaktifkan battery optimization di onboarding |
| Konflik merge menjelang deadline | Branch per fitur, PR kecil, merge setiap hari |

---

## 16. Checklist siap demo

- [ ] Itinerary end-to-end jalan (form → preview)
- [ ] Unit test optimizer hijau
- [ ] Auto check-in teruji di lapangan
- [ ] Deteksi aktivitas dan langkah berjalan
- [ ] Replan otomatis teruji (sengaja telat)
- [ ] Kamera Scan bisa menyisipkan spot
- [ ] Tidak crash saat internet atau GPS mati
- [ ] APK release ter-sign di GitHub Releases
- [ ] README lengkap dengan screenshot
- [ ] Laporan akhir selesai
- [ ] Video demo cadangan + slide siap
