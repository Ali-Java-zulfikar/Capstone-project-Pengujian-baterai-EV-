# 03 — Spesifikasi & Kebutuhan Aplikasi Android (Android Studio)

Dokumen ini menjadi spesifikasi teknis pengembangan aplikasi Android menggunakan **Android Studio** dan **Antigravity IDE** untuk memantau, memberi peringatan, dan merekam data pengujian baterai EV dari ESP32.

---

## 1. Tech Stack & Arsitektur Rekomendasi
- **Bahasa:** Kotlin
- **UI Framework:** Jetpack Compose (Material 3)
- **Arsitektur:** MVVM (*Model-View-ViewModel*) + *Unidirectional Data Flow* (`StateFlow`)
- **Concurrency:** Kotlin Coroutines (`Dispatchers.IO` untuk jaringan & tulis file, `Dispatchers.Default` untuk parsing & hitung RMS)
- **WebSocket Client:** OkHttp3 (`okhttp3.WebSocket`)
- **JSON Serialization:** `kotlinx.serialization` (lebih cepat dan aman terhadap null) atau Gson
- **Grafik *Real-Time*:** MPAndroidChart (via `AndroidView`) atau Vico / Canvas Compose kustom (Canvas kustom sangat ringan untuk *oscilloscope-style waveform* 50–100 Hz)
- **Target SDK:** Min SDK 26 (Android 8.0), Target SDK 35

---

## 2. Kebutuhan Fungsional (*Functional Requirements*)

### FR-01: Manajemen Koneksi WebSocket & Wi-Fi AP Lokal
- Input konfigurasi alamat WebSocket (default: `ws://192.168.4.1:81/`) dengan tombol `Connect` / `Disconnect`.
- Indikator status koneksi (`DISCONNECTED`, `CONNECTING`, `CONNECTED`) beserta indikator *packet rate* / *dropped packets* dari field `seq`.
- Fitur ***Auto-Reconnect*** dengan *exponential backoff* (1s, 2s, 4s) bila sinyal sempat terputus akibat getaran/interferensi.
- **Penting (Android 10+ Wi-Fi Tanpa Internet):** Implementasikan binding proses ke jaringan Wi-Fi menggunakan `ConnectivityManager.bindProcessToNetwork()` agar Android tidak memaksa trafik `192.168.4.1` lewat paket data seluler ketika terhubung ke AP ESP32 yang tidak memiliki akses internet.

### FR-02: Dashboard Monitoring Getaran (3× ADXL345)
- Menampilkan grafik *real-time* (jendela gulir 5–10 detik terakhir) untuk 3 sensor (`ADXL #1 - Shaker`, `ADXL #2 - Battery A`, `ADXL #3 - Battery B`).
- Pilihan mode tampilan grafik: **Magnitudo Total ($a_{\text{mag}}$)** atau **Sumbu $X / Y / Z$** per sensor.
- Menampilkan kartu nilai numerik: **Peak ($g$)** dan **RMS ($g$)** per sensor.
- Indikator kesehatan sensor (`health.a1/a2/a3`) agar langsung terlihat jika ada kabel SPI terlepas saat diguncang.

### FR-03: Dashboard Monitoring Elektrikal (2× INA226)
- Kartu & grafik *real-time* untuk **Channel 1** dan **Channel 2**:
  - Tegangan Bus (`V`), Arus DC (`A`), dan Daya (`W`).
- Indikator kesehatan I2C (`health.i1/i2`).

### FR-04: Panel Keamanan (*Safety Alert System*)
- Banner status mencolok di bagian atas layar:
  - **Hijau (`SAFE`)**: Kondisi normal.
  - **Kuning (`WARNING`)**: Tegangan MQ melewati ambang peringatan (`mq_v`).
  - **Merah Berkedip (`DANGER`)**: `smoke == true` ATAU MQ melewati ambang bahaya.
- Saat status `DANGER`: otomatis memutar **suara alarm (`ToneGenerator` / `MediaPlayer`)** dan **getaran HP**, disertai tombol `Mute Alarm` (tanpa menghilangkan indikator visual merah).
- Menu pengaturan ambang batas `warn_v` dan `danger_v` yang bisa dikirim ke ESP32 via perintah `SET_MQ_THRESH`.

### FR-05: Kontrol Kalibrasi & Perekaman Data (CSV Export)
- Tombol **`Tare Accelerometer`**: mengirim `{ "cmd": "TARE_ACCEL" }` dan menampilkan *toast*/*snackbar* saat menerima `ack`.
- Tombol **`Start Recording` / `Stop Recording`** dengan penghitung durasi dan jumlah baris data terekam.
- **Format File CSV Output:**
  - Nama file otomatis: `EV_DAQ_YYYYMMDD_HHmmss.csv`
  - Simpan ke folder `Documents/EV_Battery_DAQ/` menggunakan **MediaStore API** (tidak butuh izin storage lama di Android 10+) + tombol **Share CSV** (WhatsApp/Drive/Email).
  - **Header Kolom CSV (wajib presisi untuk analisis MATLAB/Python/Excel):**
    ```csv
    timestamp_ms,a1_x,a1_y,a1_z,a1_mag,a2_x,a2_y,a2_z,a2_mag,a3_x,a3_y,a3_z,a3_mag,ch1_v,ch1_i,ch1_p,ch2_v,ch2_i,ch2_p,mq_raw,mq_v,smoke_alarm,safety_level
    ```
  - Setiap sampel dalam `accel_batch` ditulis sebagai **1 baris CSV** dengan `timestamp_ms = ts_ms + dt`, dipasangkan dengan pembacaan `elec` dan `safety` pada paket yang sama.

---

## 3. Kebutuhan Non-Fungsional & Guardrails Performa
1. **Jangan Memblokir *Main Thread*:** Seluruh *parsing* JSON, kalkulasi RMS, dan penulisan *buffered stream* ke file CSV wajib berjalan di `Dispatchers.IO` / `Dispatchers.Default`.
2. **Batasi Buffer Grafik (*Ring Buffer*):** Simpan maksimal **300–500 titik terakhir** di memori UI untuk keperluan render grafik agar RAM tidak bocor saat pengujian berlangsung berjam-jam. Data lengkap tetap ditulis langsung (*streaming write*) ke file CSV di disk menggunakan `BufferedWriter`.
3. **Throttling UI:** Batasi pembaruan state grafik di Compose sekitar **10–20 FPS** (selaras dengan interval batch 100 ms dari ESP32).
4. **Keep Screen On:** Aktifkan `FLAG_KEEP_SCREEN_ON` selama aplikasi dalam mode `CONNECTED` atau `LOGGING` agar layar HP tidak mati di tengah pengujian *shaker*.

---

## 4. Struktur Paket Proyek Android Studio (Rekomendasi)
```text
com.unib.evbatterydaq/
├── data/
│   ├── model/
│   │   ├── TelemetryPacket.kt       # Data class sesuai kontrak JSON di 02_architecture
│   │   └── CommandPacket.kt         # Data class perintah ke ESP32
│   ├── network/
│   │   ├── WifiNetworkBinder.kt     # Binding Wi-Fi AP tanpa internet (Android 10+)
│   │   └── DaqWebSocketClient.kt    # OkHttp WebSocket + auto-reconnect
│   └── storage/
│       └── CsvSessionRecorder.kt    # Streaming BufferedWriter ke MediaStore CSV
├── domain/
│   └── SignalMetrics.kt             # Kalkulasi magnitude, peak, RMS window
├── ui/
│   ├── DaqViewModel.kt              # StateFlow utama, ring buffer, kontrol logging
│   ├── components/
│   │   ├── SafetyBanner.kt          # Banner SAFE/WARNING/DANGER + alarm audio
│   │   ├── WaveformChart.kt         # Grafik real-time ringan berbasis Compose Canvas
│   │   └── ElectricalCard.kt        # Kartu V, I, P untuk INA226 Ch1 & Ch2
│   └── DashboardScreen.kt           # Layout utama terintegrasi
└── MainActivity.kt
```

---

## 5. Instruksi Khusus untuk Coding Agent (Antigravity / Android Studio)
- Selalu mengacu pada skema JSON di `docs/02_architecture_logic_algorithms.md` untuk seluruh properti `TelemetryPacket` dan `CommandPacket`.
- Tambahkan **Mode Simulasi (*Mock Data Generator*)** berupa tombol toggle di layar pengaturan agar aplikasi Android tetap bisa diuji grafik, alarm, dan ekspor CSV-nya tanpa harus terhubung ke ESP32 fisik.