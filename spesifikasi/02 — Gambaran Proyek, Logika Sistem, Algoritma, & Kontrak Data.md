# 02 — Gambaran Proyek, Logika Sistem, Algoritma, & Kontrak Data

Dokumen ini mendefinisikan alur logika sistem, algoritma pemrosesan sinyal, dan kontrak protokol komunikasi JSON antara **ESP32** dan **Aplikasi Android**.

---

## 1. Gambaran Umum & Batas Ruang Lingkup
- **Tujuan:** Mengukur respons getaran mekanis (3 titik), kestabilan arus & tegangan listrik (2 kanal), serta mendeteksi dini bahaya gas, panas, dan asap pada baterai EV selama pengujian di mesin *shaker*.
- **Batas Tanggung Jawab:**
  - **Tim Teknik Mesin:** Mekanisme penggerak dan konstruksi *shaker*.
  - **Tim Teknik Elektro:** Rangkaian akuisisi sensor (ESP32) + aplikasi pemantauan & perekaman data CSV (Android Studio).

---

## 2. State Machine & Alur Kerja Sistem

```mermaid
stateDiagram-v2
    [*] --> BOOT_SELF_TEST
    BOOT_SELF_TEST --> IDLE_AP_READY : Sensor OK & Wi-Fi AP Aktif
    BOOT_SELF_TEST --> DEGRADED_MODE : Sebagian Sensor Gagal Init (Flag Error)
    DEGRADED_MODE --> IDLE_AP_READY : Tetap Broadcast Status Kesehatan
    IDLE_AP_READY --> STREAMING : Klien Android Terhubung via WebSocket
    STREAMING --> LOGGING : Perintah START_LOG
    LOGGING --> STREAMING : Perintah STOP_LOG
    STREAMING --> SAFETY_ALARM : MQ >= Ambang Bahaya ATAU Smoke == LOW
    LOGGING --> SAFETY_ALARM : MQ >= Ambang Bahaya ATAU Smoke == LOW
    SAFETY_ALARM --> STREAMING : Kondisi Aman Kembali (Non-Latching / Reset)
    STREAMING --> IDLE_AP_READY : Klien Terputus
```

---

## 3. Algoritma & Formula Pengolahan Data

### A. Pengolahan Getaran (3× ADXL345)
1. **Konversi Raw ke Satuan $g$:**
   - Konfigurasi: Rentang **±16g**, mode *Full Resolution* (13-bit, `DATA_FORMAT` = `0x0B`), skala sensitivitas $k \approx 0.0039\text{ g/LSB}$ (atau $3.9\text{ mg/LSB}$ sesuai *datasheet* ADXL345).
   - Data raw 16-bit *two's complement* $(r_x, r_y, r_z)$ dikonversi:
     $$a_x = (r_x \cdot k) - \text{offset}_x, \quad a_y = (r_y \cdot k) - \text{offset}_y, \quad a_z = (r_z \cdot k) - \text{offset}_z$$
2. **Algoritma Kalibrasi Nol (`TARE_ACCEL`):**
   - Dilakukan saat *shaker* dalam keadaan diam (0 Hz).
   - Ambil $N = 100$ sampel berturut-turut per sensor, hitung rata-rata per sumbu $(\bar{a}_x, \bar{a}_y, \bar{a}_z)$, simpan sebagai vektor offset.
   - Setelah *tare*, pembacaan getaran murni berpusat di $(0, 0, 0)\,g$ (komponen gravitasi statis $1g$ tereliminasi).
3. **Magnitudo Getaran & RMS (dihitung di Android atau ESP32):**
   - Magnitudo sesaat per sensor:
     $$a_{\text{mag}}[n] = \sqrt{a_x[n]^2 + a_y[n]^2 + a_z[n]^2}$$
   - Getaran RMS (*Root Mean Square*) pada jendela $W$ sampel (misal 1 detik):
     $$a_{\text{RMS}} = \sqrt{\frac{1}{W}\sum_{n=1}^{W} a_{\text{mag}}[n]^2}$$
4. **Aturan *Sampling Rate*:**
   - Default target *sampling rate*: **$f_s = 50\text{ Hz}$** (interval 20 ms) hingga **$100\text{ Hz}$** (interval 10 ms).
   - Wajib memenuhi syarat $f_s \ge 5\text{--}10 \times f_{\text{shaker,max}}$ untuk menangkap bentuk gelombang tanpa *aliasing*.

### B. Pengolahan Arus & Tegangan (2× INA226 + Shunt 50A/75mV)
1. **Parameter Kalibrasi:**
   - $R_{\text{shunt}} = \frac{0.075\text{ V}}{50\text{ A}} = 0.0015\,\Omega$
   - Rentang arus target: $I_{\max} = 50.0\text{ A}$ (batas saturasi ADC: $54.61\text{ A}$).
   - *Current LSB* $\approx \frac{50}{2^{15}} \approx 0.001526\text{ A}$ (dibulatkan ke $0.002\text{ A/bit}$).
   - Register kalibrasi:
     $$\text{CAL} = \left\lfloor \frac{0.00512}{I_{\text{LSB}} \times R_{\text{shunt}}} \right\rfloor = 1706$$
2. **Redaman *Noise* (*Hardware Averaging*):**
   - Set INA226 ke `16 samples averaging` dengan `conversion time = 1.1 ms` (total waktu konversi ~35 ms), dibaca setiap 200 ms (5 Hz).
3. **Daya Sesaat:**
   $$P_k = V_{\text{bus},k} \times I_k \quad (\text{Watt}, \; k \in \{1, 2\})$$

### C. Pengolahan Sensor Gas MQ & Detektor *Heat/Smoke*
1. **Rekonstruksi Tegangan Asli MQ (dari Pembagi Tegangan 10kΩ + 15kΩ):**
   - Baca tegangan terkalibrasi ADC ESP32 (`analogReadMilliVolts(34)`) dalam mV, lalu kembalikan ke skala 5V:
     $$V_{\text{MQ}} = \frac{V_{\text{ADC,mV}}}{1000.0} \times \frac{10 + 15}{15} = V_{\text{ADC}} \times 1.6667$$
   - Terapkan filter *Exponential Moving Average* (EMA) agar stabil:
     $$V_{\text{filt}}[n] = \alpha \cdot V_{\text{MQ}}[n] + (1 - \alpha) \cdot V_{\text{filt}}[n-1], \quad \alpha = 0.2$$
2. **Pembacaan *Heat & Smoke Detector* (*Debounce*):**
   - Pin `GPIO 32` (`INPUT_PULLUP`): `HIGH` = Normal, `LOW` = Alarm Terpicu.
   - Alarm dinyatakan valid (`smoke_alarm = true`) jika terbaca `LOW` secara konsisten minimal **300 ms** untuk mencegah *false trigger* akibat lonjakan induksi motor *shaker*.
3. **Logika Level Bahaya (*Safety Status*):**
   - `SAFE`: `smoke_alarm == false` DAN `mq_volt < mq_warn_threshold`
   - `WARNING`: `smoke_alarm == false` DAN `mq_warn_threshold <= mq_volt < mq_danger_threshold`
   - `DANGER`: `smoke_alarm == true` ATAU `mq_volt >= mq_danger_threshold`

---

## 4. Kontrak Komunikasi Data (Single Source of Truth)

### A. Parameter Jaringan
- **Mode Wi-Fi:** ESP32 SoftAP (Access Point Mandiri, tanpa internet)
- **SSID Default:** `EV_Battery_DAQ`
- **Password Default:** `capstone1234`
- **IP Server ESP32:** `192.168.4.1`
- **Endpoint WebSocket:** `ws://192.168.4.1:81/`
- **Interval Pengiriman Batch:** Setiap **100 ms** (10 paket/detik), berisi 5 sampel akselerometer (pada 50 Hz) atau 10 sampel (pada 100 Hz).

### B. Paket Telemetri: ESP32 → Android (JSON)
```json
{
  "type": "telemetry",
  "seq": 1024,
  "ts_ms": 15420,
  "health": {
    "a1": true,
    "a2": true,
    "a3": true,
    "i1": true,
    "i2": true
  },
  "elec": {
    "ch1_v": 24.15,
    "ch1_i": 12.45,
    "ch1_p": 300.67,
    "ch2_v": 24.12,
    "ch2_i": 12.40,
    "ch2_p": 299.09
  },
  "safety": {
    "mq_raw": 412,
    "mq_v": 0.85,
    "smoke": false,
    "level": "SAFE"
  },
  "accel_batch": [
    { "dt": 0,  "a1": [0.02, -0.01, 0.01], "a2": [0.03, 0.00, -0.01], "a3": [0.01, 0.02, 0.00] },
    { "dt": 20, "a1": [0.18, -0.14, 0.25], "a2": [0.16, -0.11, 0.19], "a3": [0.14, -0.09, 0.15] }
  ]
}
```
- `seq`: Nomor urut paket (*packet counter*) untuk mendeteksi paket hilang (*dropped packet*) di sisi Android.
- `ts_ms`: *Timestamp* `millis()` ESP32 saat sampel pertama di *batch* diambil.
- `dt`: Selisih milidetik relatif terhadap `ts_ms`.
- `a1, a2, a3`: Array `[ax, ay, az]` dalam satuan **$g$** (dibulatkan 3 desimal agar payload ringkas).

### C. Paket Perintah: Android → ESP32 (JSON)
```json
{ "cmd": "TARE_ACCEL" }
{ "cmd": "SET_RATE", "hz": 50 }
{ "cmd": "SET_MQ_THRESH", "warn_v": 1.8, "danger_v": 2.8 }
{ "cmd": "PING" }
```

### D. Paket Balasan Perintah: ESP32 → Android (JSON)
```json
{ "type": "ack", "cmd": "TARE_ACCEL", "ok": true, "msg": "Calibration complete" }
```