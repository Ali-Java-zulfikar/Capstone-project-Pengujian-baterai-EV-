# 04 — Spesifikasi & Blueprint Program ESP32 (Firmware)

Dokumen ini menjadi spesifikasi teknis penulisan kode *firmware* ESP32 untuk **Antigravity IDE** / **PlatformIO** / **Arduino IDE**.

---

## 1. Lingkungan Pengembangan & Dependensi Library
- **Platform:** PlatformIO (`framework = arduino`, `board = esp32dev`) atau Arduino IDE (ESP32 Core v2.x / v3.x).
- **Library Wajib:**
  1. `SPI.h` & `Wire.h` (bawaan ESP32 Core)
  2. `INA226` oleh **Rob Tillaart** (mendukung nilai shunt `0.0015` Ohm secara native tanpa modifikasi *header*)
  3. `WebSockets` oleh **Markus Sattler (Links2004)** (`WebSocketsServer`)
  4. `ArduinoJson` (**v7.x**)
  5. **Driver ADXL345:** Disarankan menulis **driver SPI 4-Wire ringan kustom** langsung via `SPI.beginTransaction(SPISettings(2000000, MSBFIRST, SPI_MODE3))` menggunakan multi-byte burst read (mulai register `0x32` dengan bit `READ (0x80) | MULTI (0x40)` = `0xF2`, baca 6 byte sekaligus) agar super cepat, deterministik, dan bebas konflik CS untuk 3 sensor.

---

## 2. Arsitektur FreeRTOS Dual-Core

Pembagian tugas wajib dipisahkan berdasarkan inti prosesor agar *jitter* Wi-Fi tidak merusak ketepatan waktu pencuplikan (*sampling period*) getaran:

```text
┌─────────────────────────────────────────────┐       ┌──────────────────────────────────────────────┐
│           CORE 1 — Akuisisi Sensor          │       │          CORE 0 — Jaringan & WebSocket       │
│  Task: TaskSensorAcq (Priority: 3)          │       │  Task: TaskCommWS (Priority: 2)              │
│  Timer: vTaskDelayUntil (20ms = 50Hz)       │       │  Wi-Fi SoftAP + WebSocketsServer (:81)       │
│                                             │       │                                              │
│  1. Tiap 20ms:                              │       │  1. webSocket.loop()                         │
│     - Burst-read 3x ADXL345 (SPI CS 25/26/27│  IPC  │  2. Proses perintah masuk (TARE, SET_RATE,   │
│     - Kurangi offset Tare                   │ ────► │     SET_MQ_THRESH, PING)                     │
│  2. Tiap 10 siklus (200ms = 5Hz):           │ Queue │  3. Kumpulkan 5 sampel dari Queue (100ms)    │
│     - Baca INA226 #1 (0x40) & #2 (0x41)     │       │  4. Serialisasi 1 paket JSON Batch           │
│     - Baca MQ ADC1 GPIO 34 + EMA filter     │       │  5. Broadcast ke klien Android terhubung     │
│     - Baca Smoke GPIO 32 + debounce 300ms   │       │                                              │
│  3. Kirim struct SampleFrame ke Queue       │       │                                              │
└─────────────────────────────────────────────┘       └──────────────────────────────────────────────┘
```

---

## 3. Struktur Data Internal (Zero-Heap Allocation di Loop Akuisisi)

```cpp
struct AccelVec {
  float x, y, z; // dalam satuan g
};

struct SampleFrame {
  uint32_t ts_ms;
  AccelVec a1, a2, a3;
  // Snapshot pembacaan lambat (di-update tiap 200ms)
  float ch1_v, ch1_i, ch1_p;
  float ch2_v, ch2_i, ch2_p;
  uint16_t mq_raw;
  float mq_v;
  bool smoke_alarm;
  bool health_a1, health_a2, health_a3, health_i1, health_i2;
};
```
- Ukuran `QueueHandle_t`: **32 elemen `SampleFrame`** (cukup menampung ~640 ms data jika Wi-Fi sempat tersendat). Jika antrean penuh, buang elemen tertua atau *drop* sampel baru agar task akuisisi tidak pernah *blocking*.

---

## 4. Urutan Inisialisasi & Self-Test (`setup()`)

1. **Konfigurasi Pin & Bus:**
   - Set pin `CS` (`25, 26, 27`) sebagai `OUTPUT` dan tarik ke `HIGH` terlebih dahulu sebelum `SPI.begin(18, 19, 23)` agar tidak ada tabrakan jalur MISO.
   - Set `Wire.begin(21, 22)` dan `Wire.setClock(400000)`.
   - Set `pinMode(32, INPUT_PULLUP)` untuk *smoke detector* dan `analogReadResolution(12)` untuk `GPIO 34`.
2. **Inisialisasi 3× ADXL345 (SPI Mode 3):**
   - Baca register `0x00` (`DEVID`) tiap sensor; pastikan nilainya **`0xE5`**. Simpan hasil ke `health_a1..a3`.
   - Tulis `BW_RATE (0x2C)` = `0x0A` (100 Hz ODR) atau `0x0B` (200 Hz ODR).
   - Tulis `DATA_FORMAT (0x31)` = `0x0B` (4-wire SPI, Full-Res 13-bit, ±16g).
   - Tulis `POWER_CTL (0x2D)` = `0x08` (Measure Mode).
3. **Inisialisasi 2× INA226 (`0x40` & `0x41`):**
   - Panggil `begin()` pada masing-masing objek. Simpan status ke `health_i1`, `health_i2`.
   - Panggil `setMaxCurrentShunt(50.0, 0.0015)`.
   - Set `setAverage(INA226_16_SAMPLES)`, `setShuntVoltageConversionTime(INA226_1100_us)`, dan `setBusVoltageConversionTime(INA226_1100_us)`.
4. **Inisialisasi Wi-Fi SoftAP & WebSocket:**
   - Jalankan `WiFi.softAP("EV_Battery_DAQ", "capstone1234")` (IP default `192.168.4.1`).
   - Mulai `WebSocketsServer` pada port `81` dan daftarkan callback event.
5. **Jalankan FreeRTOS Tasks:**
   - `xTaskCreatePinnedToCore(TaskSensorAcq, "SensorAcq", 4096, NULL, 3, NULL, 1);`
   - `xTaskCreatePinnedToCore(TaskCommWS, "CommWS", 8192, NULL, 2, NULL, 0);`

---

## 5. Batasan Ketat untuk Coding Agent (*Hard Constraints*)

1. **DILARANG menggunakan `delay()`** di dalam task FreeRTOS — gunakan `vTaskDelayUntil()` pada `TaskSensorAcq` agar interval pencuplikan presisi, dan `vTaskDelay()` pada `TaskCommWS`.
2. **DILARANG menggunakan pin ADC2** (`GPIO 0, 2, 4, 12, 13, 14, 15, 25, 26, 27`) untuk pembacaan analog karena Wi-Fi aktif. Pembacaan analog hanya boleh pada `GPIO 34` (dan cadangan `GPIO 33`).
3. **DILARANG melakukan `while(1)` macet (*halt*) jika 1 sensor gagal deteksi** saat *boot* atau terlepas di tengah getaran *shaker* — tandai saja di flag `health` dan lanjutkan pembacaan sensor lain (*graceful degradation*).
4. **DILARANG menggunakan konkatenasi `String` Arduino berulang** di dalam loop frekuensi tinggi (risiko *heap fragmentation* / *crash* ESP32). Gunakan `JsonDocument` (ArduinoJson v7) dan buffer `char[]` tetap saat serialisasi payload WebSocket.
5. **Sinkronisasi `TARE_ACCEL`:** Saat perintah `TARE_ACCEL` diterima di Core 0, set `volatile bool requestTare = true`. Core 1 yang mengeksekusi pengambilan rata-rata 100 sampel tanpa menghentikan task komunikasi, lalu mengirim flag selesai agar Core 0 membalas `{ "type": "ack", "cmd": "TARE_ACCEL", "ok": true }`.
6. **Validasi I2C Timeout:** Set `Wire.setTimeOut(50)` agar jika kabel I2C INA226 terlepas saat mesin *shaker* bergetar, `TaskSensorAcq` tidak macet permanen dan memicu *Watchdog Timer Reset* (WDT).

---

## 6. Struktur Folder Firmware (PlatformIO)
```text
firmware-esp32/
├── platformio.ini
├── include/
│   ├── config.h             # Definisi pin, SSID, shunt 0.0015, threshold default
│   └── types.h              # Struct SampleFrame, AccelVec, SystemConfig
└── src/
    ├── main.cpp             # Setup, pembuatan Queue, dan launch Task Core 0 & 1
    ├── adxl345_spi.cpp      # Driver SPI 4-wire Mode 3 + burst read + tare
    ├── ina226_mgr.cpp       # Inisialisasi & pembacaan dual INA226 (0x40 & 0x41)
    ├── safety_sensors.cpp   # Pembacaan MQ (ADC1 + EMA) & Smoke (debounce)
    └── ws_comm.cpp          # SoftAP, WebSocket server, JSON batch serializer & command parser
```