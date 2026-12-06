# EV Battery Vibration & Safety DAQ System (ESP32 + Android)

![Platform](https://img.shields.io/badge/MCU-ESP32-blue)
![Mobile](https://img.shields.io/badge/App-Android%20Studio-green)
![Protocol](https://img.shields.io/badge/Bus-SPI%20%7C%20I2C%20%7C%20WebSocket-orange)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

Sistem **Data Acquisition (DAQ)** dan pemantauan keamanan *real-time* untuk pengujian getaran (*vibration testing*) pada baterai kendaraan listrik (*Electric Vehicle*). Proyek ini merupakan *Capstone Project* kolaborasi lintas disiplin:
- **Tim Teknik Mesin:** Merancang dan membangun mesin pengguncang (*mechanical shaker*).
- **Tim Teknik Elektro (Repositori Ini):** Merancang rangkaian sensor, pemrosesan akuisisi data berbasis **ESP32**, serta aplikasi pemantauan dan pencatatan data berbasis **Android Studio**.

---

## Daftar Isi
1. [Gambaran Umum Proyek](#1-gambaran-umum-proyek)
2. [Komponen dan Bahan yang Digunakan](#2-komponen-dan-bahan-yang-digunakan)
3. [Cara Kerja Sistem](#3-cara-kerja-sistem)
4. [Wiring Diagram & Skema Koneksi](#4-wiring-diagram--skema-koneksi)
5. [Struktur Repositori](#5-struktur-repositori)
6. [Roadmap Kemajuan Proyek](#6-roadmap-kemajuan-proyek)

---

## 1. Gambaran Umum Proyek

Baterai kendaraan listrik rentan mengalami degradasi mekanis, pelonggaran sambungan sel, hingga *thermal runaway* akibat getaran jalanan yang terus-menerus. Untuk mengevaluasi ketahanan baterai selama pengujian di atas mesin *shaker*, sistem ini mengakuisisi tiga kelompok parameter secara simultan:

1. **Respon Getaran (3 Titik):** Menggunakan **3× akselerometer ADXL345** (3-axis) yang ditempatkan pada meja *shaker* (referensi input) serta dua titik pada bodi/kemasan baterai (respons output).
2. **Performa Elektrikal (2 Kanal):** Menggunakan **2× sensor arus & tegangan DC INA226** yang dipasangkan dengan **2× resistor shunt eksternal 50A / 75mV** untuk memantau kestabilan arus dan tegangan baterai selama diguncang.
3. **Deteksi Dini Kebocoran & Kebakaran (*Safety Monitoring*):** Menggunakan **1× sensor gas MQ Series** (deteksi kebocoran uap elektrolit/gas mudah terbakar) dan **1× detektor *Heat & Smoke* plafon** (deteksi asap dan panas berlebih).

Seluruh data dikumpulkan oleh ESP32 menggunakan pembagian tugas *dual-core* (FreeRTOS) dan dikirim secara *real-time* melalui jaringan **Wi-Fi Access Point lokal + WebSocket** ke aplikasi Android untuk visualisasi grafik, peringatan alarm, dan ekspor data ke format CSV.

### Arsitektur Sistem Tingkat Tinggi

```mermaid
flowchart LR
    subgraph SENSORS [Layer Sensor & Proteksi]
        A1[3x ADXL345<br/>Getaran X,Y,Z]
        I1[2x INA226 + Shunt 50A/75mV<br/>Arus & Tegangan DC]
        M1[1x Sensor Gas MQ<br/>+ Voltage Divider]
        S1[1x Heat & Smoke Detector<br/>Dry Contact 12V]
    end

    subgraph MCU [ESP32 Dual-Core]
        C1[Core 1: Akuisisi Sensor<br/>SPI + I2C + ADC + GPIO]
        Q[(FreeRTOS Queue<br/>Ring Buffer)]
        C0[Core 0: Wi-Fi AP<br/>WebSocket Server :81]
        C1 --> Q --> C0
    end

    subgraph APP [Aplikasi Android Studio]
        WS[OkHttp WebSocket Client]
        UI[Dashboard Grafik Real-Time<br/>& Safety Alert]
        CSV[Export Data .CSV]
        WS --> UI
        WS --> CSV
    end

    A1 -- SPI 4-Wire --> C1
    I1 -- I2C 400kHz --> C1
    M1 -- ADC1 0-3.0V --> C1
    S1 -- Digital Pull-Up --> C1
    C0 <-- JSON Stream & Command --> WS
```

---

## 2. Komponen dan Bahan yang Digunakan

### A. Komponen Elektronika Utama
| No | Komponen | Spesifikasi | Jumlah | Fungsi Utama |
| :-: | :--- | :--- | :-: | :--- |
| 1 | **ESP32 DevKit** | Dual-Core 240 MHz, Wi-Fi, 30/38-pin | 1 pcs | Mikrokontroler utama, akuisisi data & WebSocket server |
| 2 | **Akselerometer ADXL345** | Modul 8-pin (GY-291), 3-Axis, ±16g, SPI/I2C | 3 pcs | Mengukur percepatan getaran 3 sumbu di 3 titik uji |
| 3 | **Sensor Arus INA226** | Modul I2C, 16-bit ADC, *Bi-directional*, 0–36V | 2 pcs | Membaca tegangan jatuh shunt (*shunt voltage*) & tegangan bus |
| 4 | **Resistor Shunt Eksternal** | Tipe FL-2, 50A / 75mV ($R = 1.5\text{ m}\Omega$, kelas 0.5) | 2 pcs | Elemen pengindera arus DC besar hingga 50A |
| 5 | **Sensor Gas MQ Series** | Modul 4-pin (`VCC`, `GND`, `DO`, `AO`), 5V | 1 pcs | Mendeteksi kebocoran gas/uap elektrolit baterai |
| 6 | ***Heat & Smoke Detector*** | Tipe konvensional plafon 4-pin (12V DC, *dry contact*) | 1 pcs | Deteksi dini panas berlebih & asap kebakaran |

### B. Sistem Catu Daya & Pengkondisian Sinyal
| No | Bahan / Komponen | Spesifikasi | Jumlah | Fungsi Utama |
| :-: | :--- | :--- | :-: | :--- |
| 1 | **Adaptor / Power Supply 12V** | 12V DC, min. 2A–3A | 1 pcs | Sumber daya utama sistem & suplai *Heat & Smoke Detector* |
| 2 | **Modul Step-Down (Buck Converter)** | Input 12V → Output teregulasi 5.0V (min. 2A–3A, misal LM2596 / MP1584) | 1 pcs | Menurunkan 12V ke 5V stabil untuk ESP32 dan *heater* sensor MQ |
| 3 | **Resistor Pembagi Tegangan (MQ)** | 10 kΩ dan 15 kΩ (1/4W, toleransi 1%) | 1–2 pasang | Menurunkan sinyal 5V dari pin `AO` (dan `DO`) MQ menjadi maks. 3.0V untuk ESP32 |
| 4 | **Resistor Pull-Up I2C** *(opsional)* | 2.2 kΩ atau 4.7 kΩ | 2 pcs | Menjaga kestabilan sinyal `SDA`/`SCL` (jika belum cukup kuat dari modul INA226) |
| 5 | **Sekring (*Fuse*) & *Holder* DC** | Sesuai arus beban uji baterai | 2 set | Pengaman arus lebih pada jalur daya baterai |

### C. Bahan Mekanis & Pengkabelan (Tahan Getaran)
| No | Bahan | Spesifikasi / Catatan | Fungsi |
| :-: | :--- | :--- | :--- |
| 1 | **Kabel Arus Utama** | Kabel serabut tebal 6–10 mm² + skun *ring terminal* + *spring washer* | Jalur arus besar baterai ke baut luar resistor shunt agar tidak kendor saat bergetar |
| 2 | **Kabel Sinyal (*Twisted Pair*)** | Kabel AWG 22–24 dipilin rapat (atau kabel berpelindung / *shielded*) | Jalur SPI ADXL345 dan jalur *sensing* shunt ke INA226 untuk meredam *noise* motor *shaker* |
| 3 | **Konektor Berpengunci** | JST-XH / Terminal Block PCB / *Soldered Perfboard* | Menggantikan *jumper* pin header biasa yang mudah terlepas akibat getaran |
| 4 | **Enclosure / Box Panel** | Kotak proyek ABS + *mounting bracket* | Melindungi ESP32, buck converter, dan rangkaian pembagi tegangan di luar area getar utama |

### D. Perangkat Lunak (*Software Stack*)
- **Firmware ESP32:** Arduino IDE / PlatformIO (C++), FreeRTOS, `SPI.h`, `Wire.h`, *library* `Adafruit_ADXL345` / driver SPI ADXL345, `INA226` (Rob Tillaart), dan `WebSocketsServer`.
- **Aplikasi Mobile:** Android Studio (Kotlin), OkHttp (WebSocket Client), Kotlin Coroutines + StateFlow, *library* grafik *real-time* (MPAndroidChart / Vico), dan modul penyimpanan CSV.

---

## 3. Cara Kerja Sistem

### 3.1. Akuisisi Getaran (3× ADXL345 via SPI 4-Wire)
- **Alasan Memilih Mode SPI:** Pada mode I2C, ADXL345 hanya menyediakan 2 alamat (`0x53` dan `0x1D`), sehingga 3 sensor akan mengalami konflik alamat tanpa *multiplexer* tambahan. Dengan mode **SPI 4-Wire** (kecepatan hingga 5 MHz), ketiga sensor berbagi jalur `SCK`, `MOSI`, dan `MISO` yang sama, sementara pemilihan sensor dilakukan secara instan melalui 3 pin `CS` (*Chip Select*) terpisah (`GPIO 25`, `GPIO 26`, `GPIO 27`).
- **Pengaturan Parameter:** Rentang pengukuran diatur pada **$\pm 16g$** (resolusi penuh 13-bit, 4 mg/LSB) agar puncak percepatan *shaker* tidak terpotong (*clipping*). Laju pencuplikan (*sampling rate*) minimal $5\text{--}10\times$ frekuensi getar maksimum *shaker* untuk menghindari *aliasing*.
- **Analisis Data:** Selain merekam sumbu $a_x, a_y, a_z$ per titik, sistem dapat menghitung magnitudo getaran total:
  $$a_{\text{total}} = \sqrt{a_x^2 + a_y^2 + a_z^2}$$

### 3.2. Akuisisi Arus & Tegangan (2× INA226 + 2× Shunt 50A/75mV)
- **Pengalamatan I2C Tanpa Konflik:** Kedua INA226 berbagi jalur I2C ESP32 (`GPIO 21` SDA, `GPIO 22` SCL, 400 kHz) dengan konfigurasi alamat berbeda pada pad solder `A0` dan `A1`:
  - **INA226 #1:** `A0 = GND`, `A1 = GND` → Alamat **`0x40`**
  - **INA226 #2:** `A0 = VCC (3.3V)`, `A1 = GND` → Alamat **`0x41`**
- **Modifikasi Wajib Modul INA226:** Resistor shunt SMD bawaan papan bertuliskan **`R100` (0,1 Ω) wajib dilepas (*desolder*)** pada kedua modul sebelum dihubungkan ke shunt eksternal agar tidak menimbulkan error paralel dan mencegah jalur PCB terbakar bila kabel shunt utama kendor.
- **Perhitungan Kalibrasi Shunt:**
  - Resistansi shunt: $R_{\text{shunt}} = \frac{75\text{ mV}}{50\text{ A}} = 0.0015\,\Omega$ ($1.5\text{ m}\Omega$).
  - Batas tegangan diferensial input INA226 adalah $\pm 81.92\text{ mV}$, sehingga arus maksimum sebelum saturasi ADC mencapai:
    $$I_{\max} = \frac{81.92\text{ mV}}{0.0015\,\Omega} \approx 54.61\text{ A}$$
  - Fitur ***hardware averaging*** internal INA226 (misal 16 sampel) diaktifkan untuk meredam fluktuasi *noise* akibat getaran dan motor *shaker*.
- **Aturan Batas Tegangan 36V:** Pin `IN+`, `IN-`, dan `VBUS` pada INA226 hanya mampu menahan tegangan *common-mode* **0–36V** terhadap `GND`:
  - Jika tegangan baterai uji **≤ 36V:** pasang shunt pada sisi positif (***High-Side***) sehingga INA226 membaca arus sekaligus tegangan bus secara langsung.
  - Jika tegangan baterai uji **> 36V** (misal 48V/60V/72V): pasang shunt pada sisi negatif (***Low-Side***), hubungkan pin `VBUS` ke `GND`, dan ukur tegangan baterai secara terpisah melalui pembagi tegangan resistor ke pin ADC1 ESP32 (`GPIO 33`).

### 3.3. Deteksi Gas, Panas, dan Asap (*Safety Layer*)
- **Sensor Gas MQ:** Elemen pemanas (*heater*) disuplai 5V dari *buck converter* (membutuhkan waktu *preheat* beberapa menit agar *baseline* stabil). Tegangan analog `AO` (rentang 0–5V) diturunkan terlebih dahulu lewat pembagi tegangan resistor menjadi **0–3.0V** sebelum masuk ke **`GPIO 34` (ADC1)**. Grup **ADC1** wajib dipilih karena modul **ADC2 pada ESP32 tidak dapat digunakan saat Wi-Fi aktif**.
- ***Heat & Smoke Detector* Plafon:** Disuplai langsung dari jalur **12V DC**. Kedua pin output relay (`COM` dan `NO`) wajib diverifikasi dengan multimeter terlebih dahulu agar dipastikan berupa ***dry contact*** (0V, tanpa tegangan 12V bocor). Pin `COM` disambung ke `GND` ESP32 dan `NO` ke **`GPIO 32`** dengan mode `INPUT_PULLUP` (logika `HIGH` = aman, `LOW` = alarm aktif).

### 3.4. Penjadwalan FreeRTOS Dual-Core (ESP32)
Agar pembacaan getaran tidak tersendat oleh pengiriman data Wi-Fi:
- **Core 1 (*Acquisition Task*):** Membaca 3× ADXL345 secara periodik pada interval tetap (misal 50–100 Hz), serta membaca 2× INA226, ADC MQ, dan status *Smoke Detector* setiap 200 ms. Data diberi *timestamp* (`millis()`) dan didorong ke *FreeRTOS Queue*.
- **Core 0 (*Communication Task*):** Mengemas 5–10 sampel akselerometer beserta pembacaan arus/gas terbaru ke dalam satu paket **batch JSON** dan mengirimkannya melalui WebSocket setiap 100 ms, sekaligus menerima perintah kontrol dari Android.

### 3.5. Komunikasi ESP32 ↔ Aplikasi Android
- **Topologi:** ESP32 beroperasi sebagai **Wi-Fi Access Point (AP)** mandiri (contoh SSID: `EV_Battery_DAQ`, IP default: `192.168.4.1`, WebSocket Port: `81`). Smartphone terhubung langsung ke ESP32 tanpa bergantung pada jaringan internet atau Wi-Fi kampus.
- **Format Paket Data (ESP32 → Android):**
```json
{
  "ts_ms": 15420,
  "elec": {
    "ch1_v": 24.15,
    "ch1_i": 12.45,
    "ch2_v": 24.12,
    "ch2_i": 12.40
  },
  "safety": {
    "mq_raw": 412,
    "mq_volt": 0.35,
    "smoke_alarm": false
  },
  "accel_batch": [
    { "dt": 0,  "a1": [0.02, -0.01, 1.01], "a2": [0.03, 0.00, 0.99], "a3": [0.01, 0.02, 1.00] },
    { "dt": 20, "a1": [0.18, -0.14, 1.25], "a2": [0.16, -0.11, 1.19], "a3": [0.14, -0.09, 1.15] }
  ]
}
```
- **Perintah Kontrol (Android → ESP32):**
```json
{ "cmd": "START_LOG" }
{ "cmd": "STOP_LOG" }
{ "cmd": "TARE_ACCEL" }
```

---

## 4. Wiring Diagram & Skema Koneksi

### 4.1. Diagram Distribusi Catu Daya (*Power Distribution*)

```mermaid
flowchart LR
    PSU[Adaptor 12V DC<br/>Min. 2A - 3A]
    BUCK[Buck Converter<br/>Step-Down 12V → 5.0V]
    SMK[Heat & Smoke Detector<br/>Terminal +12V / GND]
    MQ[Sensor Gas MQ<br/>VCC 5V / GND]
    ESP[ESP32 DevKit<br/>Pin VIN 5V / GND]
    REG[Output Regulator 3.3V<br/>Pin 3V3 ESP32]
    ADXL[3x ADXL345<br/>VCC 3.3V]
    INA[2x INA226<br/>VCC 3.3V]

    PSU -- 12V DC --> SMK
    PSU -- 12V DC --> BUCK
    BUCK -- 5.0V Stabil --> MQ
    BUCK -- 5.0V Stabil --> ESP
    ESP -- Internal LDO --> REG
    REG -- 3.3V (< 5 mA total) --> ADXL
    REG -- 3.3V (< 5 mA total) --> INA
```

> **Catatan Grounding:** Gabungkan `GND` dari Buck Converter 5V, ESP32, MQ, 3× ADXL345, 2× INA226, dan terminal negatif baterai uji dalam satu titik referensi (*star ground*). Jalur suplai 12V milik *Heat & Smoke Detector* dapat tetap terisolasi dari `GND` ESP32 selama output relay-nya murni *dry contact*.

---

### 4.2. Diagram Blok Pengkabelan Keseluruhan

```mermaid
flowchart TD
    ESP[ESP32 DevKit]

    subgraph SPI_BUS [Bus SPI 4-Wire — Sensor Getaran]
        A1[ADXL345 #1<br/>Meja Shaker]
        A2[ADXL345 #2<br/>Baterai Titik A]
        A3[ADXL345 #3<br/>Baterai Titik B]
    end

    subgraph I2C_BUS [Bus I2C 400kHz — Sensor Arus & Tegangan]
        I1[INA226 #1<br/>Addr: 0x40<br/>R100 Dilepas]
        I2[INA226 #2<br/>Addr: 0x41<br/>R100 Dilepas]
        SH1[Shunt #1<br/>50A / 75mV]
        SH2[Shunt #2<br/>50A / 75mV]
        SH1 -- Twisted Pair<br/>Kelvin IN+/IN- --> I1
        SH2 -- Twisted Pair<br/>Kelvin IN+/IN- --> I2
    end

    subgraph SAFETY_BUS [Sensor Keamanan]
        MQ[Sensor Gas MQ<br/>5V Supply]
        VD[Voltage Divider<br/>R1=10kΩ, R2=15kΩ<br/>5V → 3.0V]
        SMK[Heat & Smoke Detector<br/>Relay Dry Contact]
        MQ -- AO 0-5V --> VD
    end

    ESP -- GPIO 23 MOSI / 19 MISO / 18 SCK --> SPI_BUS
    ESP -- GPIO 25 CS1 --> A1
    ESP -- GPIO 26 CS2 --> A2
    ESP -- GPIO 27 CS3 --> A3

    ESP -- GPIO 21 SDA / 22 SCL --> I1
    ESP -- GPIO 21 SDA / 22 SCL --> I2

    VD -- GPIO 34 ADC1 --> ESP
    SMK -- NO ke GPIO 32 PULLUP<br/>COM ke GND --> ESP
```

---

### 4.3. Tabel Pemetaan Pin ESP32 Lengkap

#### A. Jalur SPI — 3× Akselerometer ADXL345 (Mode 4-Wire SPI)
*(Seluruh pin `VCC` ADXL345 dihubungkan ke `3V3` ESP32 dan `GND` ke `GND` ESP32).*

| Pin Modul ADXL345 | Fungsi SPI | Pin ESP32 | Keterangan |
| :--- | :--- | :--- | :--- |
| `SCL` | `SCK` (Clock) | `GPIO 18` | Diparalel ke ketiga ADXL345 |
| `SDA` | `MOSI` (Master Out) | `GPIO 23` | Diparalel ke ketiga ADXL345 |
| `SDO` | `MISO` (Master In) | `GPIO 19` | Diparalel ke ketiga ADXL345 |
| `CS` (ADXL345 #1) | Chip Select 1 | `GPIO 25` | Khusus sensor #1 (Meja *Shaker*) |
| `CS` (ADXL345 #2) | Chip Select 2 | `GPIO 26` | Khusus sensor #2 (Baterai Titik A) |
| `CS` (ADXL345 #3) | Chip Select 3 | `GPIO 27` | Khusus sensor #3 (Baterai Titik B) |
| `INT1`, `INT2` | Interrupt | *(Tidak digunakan)* | Biarkan terbuka (*floating*) |

> **Kenapa `GPIO 25, 26, 27`?** Ketiganya bukan *strapping pin* saat proses *boot* ESP32 sehingga tidak menimbulkan gangguan *flashing* kode, sekaligus menyisakan `GPIO 5` jika kelak ingin menambahkan modul MicroSD pada bus VSPI.

#### B. Jalur I2C — 2× Sensor Arus & Tegangan INA226
*(Seluruh pin `VCC` INA226 dihubungkan ke `3V3` ESP32 agar level logika I2C aman di 3.3V).*

| Perangkat | Pin Modul | Pin ESP32 / Sambungan | Konfigurasi Alamat I2C |
| :--- | :--- | :--- | :--- |
| **INA226 #1** | `SDA`, `SCL` | `GPIO 21` (SDA), `GPIO 22` (SCL) | `A0 → GND`, `A1 → GND` (**`0x40`**) |
| **INA226 #2** | `SDA`, `SCL` | `GPIO 21` (SDA), `GPIO 22` (SCL) | `A0 → VCC (3.3V)`, `A1 → GND` (**`0x41`**) |
| **INA226 #1 & #2** | `IN+`, `IN-` | Sekrup kecil Shunt #1 & #2 | Kabel *twisted pair*, resistor `R100` wajib dilepas |
| **INA226 #1 & #2** | `VBUS` | Sisi Positif Baterai *(jika ≤ 36V)* / `GND` *(jika > 36V)* | Jangan sambung ke > 36V! |

#### C. Jalur Analog & Digital — Sensor Gas MQ & *Heat/Smoke Detector*

| Perangkat | Pin Modul | Rangkaian Antara | Pin ESP32 | Mode Pin |
| :--- | :--- | :--- | :--- | :--- |
| **Sensor MQ** | `VCC`, `GND` | Dari Buck Converter 5V | `GND` (Common) | Power 5V |
| **Sensor MQ** | `AO` (0–5V) | Pembagi Tegangan ($R_1 = 10\text{ k}\Omega$, $R_2 = 15\text{ k}\Omega$) | `GPIO 34` | `INPUT` (ADC1_CH6) |
| **Sensor MQ** *(opsional)* | `DO` (0/5V) | Pembagi Tegangan ($R_1 = 10\text{ k}\Omega$, $R_2 = 15\text{ k}\Omega$) | `GPIO 35` | `INPUT` |
| ***Heat & Smoke*** | `+`, `-` | Dari Adaptor 12V DC | *(Terpisah)* | Power 12V |
| ***Heat & Smoke*** | `NO`, `COM` | Langsung (*pastikan dry contact 0V!*) | `NO` → `GPIO 32`, `COM` → `GND` | `INPUT_PULLUP` |
| **Tegangan Baterai** *(jika > 36V)* | Positif Baterai | Pembagi Tegangan khusus sesuai $V_{\max}$ baterai | `GPIO 33` | `INPUT` (ADC1_CH5) |

---

### 4.4. Skema Pembagi Tegangan (*Voltage Divider*) Sensor MQ

Pin ADC ESP32 hanya aman hingga 3.3V dan memiliki linearitas terbaik di bawah **3.1V**. Dengan memilih $R_1 = 10\text{ k}\Omega$ dan $R_2 = 15\text{ k}\Omega$:

$$V_{\text{out,max}} = V_{\text{in,max}} \times \frac{R_2}{R_1 + R_2} = 5.0\text{ V} \times \frac{15\text{ k}\Omega}{10\text{ k}\Omega + 15\text{ k}\Omega} = 3.0\text{ V}$$

**Urutan Koneksi Fisik:**
1. Pin `AO` Sensor MQ ──▶ salah satu kaki **$R_1$ (10 kΩ)**.
2. Kaki satunya dari **$R_1$ (10 kΩ)** dihubungkan ke:
   - **`GPIO 34` ESP32**, dan
   - salah satu kaki **$R_2$ (15 kΩ)**.
3. Kaki satunya dari **$R_2$ (15 kΩ)** ──▶ **`GND` ESP32**.

*(Untuk mengembalikan pembacaan tegangan asli MQ di kode ESP32: $V_{\text{MQ}} = V_{\text{ADC}} \times \frac{25}{15} = V_{\text{ADC}} \times 1.667$).*

---

### 4.5. Skema Koneksi *Kelvin* (4-Kawat) Shunt 50A/75mV ke INA226

Resistor shunt 50A/75mV memiliki **2 baut besar** (arus utama) dan **2 sekrup kecil** (sinyal *sensing*). Jangan pernah mengambil jalur sensor dari baut besar untuk menghindari error resistansi kontak.

```mermaid
flowchart LR
    BAT[Sisi Baterai<br/>+ jika High-Side ≤36V<br/>- jika Low-Side >36V]
    B1((Baut Besar 1))
    S1((Sekrup Kecil 1))
    SHUNT[Batang Kalibrasi Shunt<br/>50A / 75mV — 1.5 mΩ]
    S2((Sekrup Kecil 2))
    B2((Baut Besar 2))
    LOAD[Sisi Beban / Load]
    INA[Modul INA226<br/>R100 Sudah Dilepas]

    BAT == Kabel Tebal 6-10mm² ==> B1 --- S1 --- SHUNT --- S2 --- B2 == Kabel Tebal 6-10mm² ==> LOAD
    S1 -. Kabel Tipis Dipilin / IN+ .-> INA
    S2 -. Kabel Tipis Dipilin / IN- .-> INA
```

---

## 5. Struktur Repositori

```text
ev-battery-vibration-daq/
├── README.md                  # Dokumentasi utama proyek
├── hardware/
│   ├── schematics/            # File skema rangkaian (KiCad / Fritzing / PDF)
│   └── calibration/           # Log kalibrasi shunt INA226 & ADXL345
├── firmware-esp32/
│   ├── src/                   # Kode utama FreeRTOS, driver SPI/I2C, WebSocket
│   └── platformio.ini         # Konfigurasi board & dependensi library
├── android-app/
│   └── ...                    # Proyek Android Studio (Kotlin + OkHttp + Chart)
└── docs/
    ├── test-logs/             # Contoh hasil ekspor data CSV pengujian
    └── images/                # Foto dokumentasi perakitan & pengujian shaker
```

---

## 6. Roadmap Kemajuan Proyek

- [x] Perancangan arsitektur sistem, pemilihan komponen, dan pemetaan pin ESP32
- [ ] Verifikasi *dry contact* pada *Heat & Smoke Detector* 12V dan uji *buck converter* 12V → 5V
- [ ] Pelepasan resistor `R100` pada kedua modul INA226 & uji kalibrasi terhadap *clamp meter* DC dengan shunt 50A/75mV
- [ ] Uji pembacaan simultan 3× ADXL345 (mode SPI 4-Wire) dan 2× INA226 (`0x40` & `0x41`)
- [ ] Implementasi *firmware* ESP32 Dual-Core FreeRTOS + WebSocket Server (Access Point lokal)
- [ ] Pengembangan aplikasi Android Studio (koneksi WebSocket, grafik *real-time*, *safety alert*, ekspor CSV)
- [ ] Integrasi fisik perangkat pada mesin *shaker* (kolaborasi Tim Teknik Mesin) & pengujian awal tanpa beban
- [ ] Pengujian akhir baterai EV, validasi data CSV, dan penyusunan laporan *Capstone*

---

## Tim Pengembang

- Andre Ali Java (G1D023060)
- Athaya
- **Institusi:** Teknik Elektro — Universitas Bengkulu
