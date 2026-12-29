# EV Battery Vibration, Electrical, Thermal & Safety DAQ System (V2.0 — Spesifikasi Master Terbaru)

![Version](https://img.shields.io/badge/Spec%20Version-2.0%20(Updated)-1f6feb?style=for-the-badge)
![MCU](https://img.shields.io/badge/MCU-ESP32%20Dual--Core%20FreeRTOS-0ea5e9?style=for-the-badge)
![App](https://img.shields.io/badge/Android-Kotlin%20%7C%20Compose%20%7C%20WebSocket-2da44e?style=for-the-badge)
![Sensors](https://img.shields.io/badge/Sensors-4x%20ADXL345%20%7C%202x%20INA226%20%7C%20DS18B20%20%7C%20MQ%20%7C%20Smoke-d97706?style=for-the-badge)

Dokumen ini merupakan **Spesifikasi Master Terpadu (Versi 2.0)** untuk proyek *Capstone* Teknik Elektro: **Sistem Akuisisi Data (*Data Acquisition* / DAQ) dan Pemantauan Keselamatan Baterai Kendaraan Listrik (*Electric Vehicle*) pada Pengujian Getaran (*Vibration Testing*)**.

---

## Daftar Isi
1. [Gambaran Umum & Batas Ruang Lingkup Proyek](#1-gambaran-umum--batas-ruang-lingkup-proyek)
2. [Pembaruan Sensor yang Digunakan (5 Jenis / 9 Unit Aktif + 2 Shunt)](#2-pembaruan-sensor-yang-digunakan-5-jenis--9-unit-aktif--2-shunt)
3. [Arsitektur Hardware, Catu Daya, Pinout ESP32, & Sistem Pemutus Arus](#3-arsitektur-hardware-catu-daya-pinout-esp32--sistem-pemutus-arus)
4. [Logika Sistem, State Machine, & Algoritma Pemrosesan Sinyal](#4-logika-sistem-state-machine--algoritma-pemrosesan-sinyal)
5. [Arsitektur Software: Firmware ESP32 (FreeRTOS Dual-Core)](#5-arsitektur-software-firmware-esp32-freertos-dual-core)
6. [Arsitektur Software: Aplikasi Android Studio (Kotlin + Jetpack Compose)](#6-arsitektur-software-aplikasi-android-studio-kotlin--jetpack-compose)
7. [Kontrak Komunikasi Data (JSON WebSocket & Format Ekspor CSV)](#7-kontrak-komunikasi-data-json-websocket--format-ekspor-csv)
8. [Daftar Master Parameter Teknis, Kalibrasi, & Ambang Batas](#8-daftar-master-parameter-teknis-kalibrasi--ambang-batas)

---

## 1. Gambaran Umum & Batas Ruang Lingkup Proyek

### 1.1. Latar Belakang Rekayasa
Baterai kendaraan listrik bekerja dalam lingkungan mekanis yang ekstrem (getaran jalanan kontinu, resonansi struktur, dan guncangan impuls). Kegagalan baterai akibat getaran berkembang melalui **rantai kausalitas multi-fisika**:

$$\text{Getaran Mekanis (4× ADXL345)} \longrightarrow \text{Degradasi Sambungan Listrik (2× INA226)} \longrightarrow \text{Pemanasan Abnormal (DS18B20)} \longrightarrow \text{Kebocoran Gas (MQ)} \longrightarrow \text{Asap \& Api (Heat/Smoke)}$$

Sistem DAQ ini memantau kelima mata rantai tersebut secara **simultan dan tersinkronisasi pada satu garis waktu (*timestamp*)** agar setiap anomali dapat dideteksi sejak fase paling awal sekaligus menghasilkan data kuantitatif (`.csv`) yang sahih untuk analisis rekayasa.

### 1.2. Pembagian Tugas Lintas Disiplin
| Tim | Ruang Lingkup & Tanggung Jawab |
| :--- | :--- |
| **Tim Teknik Mesin** | Merancang, memfabrikasi, dan mengoperasikan mesin pengguncang (*mechanical shaker*) beserta dudukan (*fixture*) baterai. |
| **Tim Teknik Elektro (Proyek Ini)** | Merancang instrumentasi sensor, pengkondisian sinyal, proteksi/pemutus arus DC, *firmware* akuisisi data **ESP32**, serta aplikasi pemantauan & perekaman data **Android Studio**. |

### 1.3. Ringkasan Pembaruan dari Versi 1.0 ke Versi 2.0
1. **Penambahan Akselerometer (3 → 4 unit ADXL345):** Memungkinkan pemetaan penuh 1 titik referensi input (meja *shaker*) dan 3 titik respons output pada bodi baterai (mengukur transmisibilitas getaran sekaligus mode goyang/torsi asimetris).
2. **Kepastian Dual-Channel Arus Besar (2× INA226 + 2× Shunt FL-2 50A/75mV):** Pemantauan arus dua arah hingga ±50A (batas saturasi ADC 54,61A) dengan koneksi *Kelvin 4-wire* dan pelepasan wajib resistor `R100`.
3. **Penambahan Sensor Suhu Digital (DS18B20 di `GPIO 16`):** Menutup celah pemantauan domain termal secara presisi dan *non-blocking*, serta siap diekspansi ke multi-probe di satu pin 1-Wire yang sama.
4. **Rancangan Sistem Pemutus Arus DC Berlapis:** Penambahan Sekring ANL 60A, MCB khusus DC 2P 63A, serta opsi pemutus otomatis berbasis ESP32 (`GPIO 17` → SSR-100DD atau Kontaktor DC 100A koil 12V) yang diseri dengan tombol fisik *Emergency Stop* (NC).

---

## 2. Pembaruan Sensor yang Digunakan (5 Jenis / 9 Unit Aktif + 2 Shunt)

| No | Jenis Sensor | Model & Jumlah | Domain Fisika | Antarmuka & Alamat/Pin | Fungsi Utama & Nilai Kontribusi |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **1** | **Akselerometer 3-Axis** | **ADXL345 (GY-291 8-pin)** — **4 unit** | Mekanik (Percepatan $X,Y,Z$) | **SPI 4-Wire** (`GPIO 18/19/23`, `CS`: `25, 26, 27, 14`) | **#1** di meja *shaker* (referensi input); **#2, #3, #4** di tiga titik *casing* baterai untuk menghitung magnitudo, RMS, dan rasio transmisibilitas ($T$). |
| **2** | **Sensor Arus & Tegangan DC** | **INA226** (**2 unit**) + **Shunt FL-2 50A/75mV** (**2 unit**) | Elektrikal ($I, V, P$) | **I2C 400 kHz** (`GPIO 21/22`, Addr **`0x40`** & **`0x41`**) | Mengukur arus DC *bi-directional* hingga 50A, tegangan bus ($\le 36\text{V}$), dan daya pada 2 kanal guna mendeteksi *micro-disconnect*, *voltage sag*, dan ketidakseimbangan arus. |
| **3** | **Sensor Suhu Digital** | **DS18B20 Probe** — **1 unit** *(ekspansibel multi-titik)* | Termal ($T$, $\frac{dT}{dt}$) | **1-Wire** (`GPIO 16` + *pull-up* **4,7 kΩ** ke `3V3`) | Memantau suhu permukaan sel/casing baterai ($-55^\circ\text{C}$ s.d. $+125^\circ\text{C}$, akurasi $\pm 0,5^\circ\text{C}$) untuk mendeteksi gejala dini *internal micro-short*. |
| **4** | **Sensor Gas Semikonduktor** | **MQ Series (4-pin)** — **1 unit** | Kimia (Gas Mudah Terbakar / VOC) | **ADC1** (`GPIO 34` via *divider* `10kΩ + 15kΩ`) | Mendeteksi kebocoran uap elektrolit / gas pereduksi pada fase *venting* sebelum muncul asap atau api. Output analog kontinu memicu level `WARNING` dan `DANGER`. |
| **5** | **Detektor Panas & Asap** | ***Heat & Smoke Detector* Plafon 4-Pin (12V)** — **1 unit** | Optik (Asap) & Termal Lingkungan | **Digital Dry Contact** (`NO` → `GPIO 32` `INPUT_PULLUP`, `COM` → `GND`) | Garda keselamatan terakhir berstandar gedung (Efek Tyndall + termistor panas). Dipasang statis di atas ruang uji (kebal getar) sebagai pemicu alarm keras `DANGER`. |

### Prinsip Kerja Ringkas Kelima Sensor
1. **ADXL345 (MEMS Kapasitif Diferensial):** Percepatan menggeser *proof mass* mikro ($x = \frac{m}{k}a$), mengubah selisih kapasitansi antara pelat gerak dan pelat tetap ($\Delta C = C_1 - C_2$), didemodulasi sinkron, dan didigitalisasi pada resolusi penuh 13-bit ($\pm 16g$, $3.9\text{ mg/LSB}$). Mode SPI 4-Wire menghilangkan konflik alamat I2C sekaligus menjamin kecepatan *sampling* tinggi bebas *aliasing*.
2. **INA226 + Shunt 50A/75mV (Hukum Ohm + ADC $\Delta\Sigma$ 16-Bit):** Batang paduan Manganin (TCR sangat rendah) menghasilkan jatuh tegangan presisi $1,5\text{ mV/A}$ ($R_{\text{shunt}} = 1,5\text{ m}\Omega$). INA226 membaca beda potensial mikro tersebut melalui koneksi *Kelvin 4-kawat* pada resolusi $2,5\,\mu\text{V/LSB}$ ($\approx 1,67\text{ mA/step}$) dengan *hardware averaging* internal untuk meredam *noise* motor *shaker*.
3. **DS18B20 (*Dual-Oscillator* Digital 1-Wire):** Membandingkan jumlah pulsa osilator sensitif suhu terhadap gerbang waktu osilator stabil suhu di dalam ujung probe, menghasilkan suhu digital 12-bit ($0,0625^\circ\text{C/LSB}$) yang dilindungi *checksum* CRC-8 sehingga kebal terhadap penurunan tegangan kabel panjang.
4. **MQ Series (Kemoresistif $\text{SnO}_2$):** Elemen pemanas 5V menjaga lapisan $\text{SnO}_2$ pada $200\text{--}400^\circ\text{C}$. Di udara bersih, oksigen teradsorpsi menjebak elektron (resistansi $R_s$ tinggi); saat gas pereduksi dari baterai hadir, elektron dilepas kembali sehingga $R_s$ anjlok dan tegangan `AO` naik proporsional.
5. ***Heat & Smoke Detector* (Efek Tyndall + Isolasi Relay):** Partikel asap di ruang labirin optik menghamburkan sinar LED IR ke fotodioda sudut tumpul (atau termistor mendeteksi panas $\ge 54\text{--}60^\circ\text{C}$), lalu mengaktifkan relay *dry contact* yang terisolasi galvanis dari suplai 12V.

---

## 3. Arsitektur Hardware, Catu Daya, Pinout ESP32, & Sistem Pemutus Arus

### 3.1. Diagram Arsitektur Hardware Terpadu

```mermaid
flowchart TB
    subgraph PWR ["⚡ 1. CATU DAYA BERTINGKAT & STAR GROUND"]
        direction LR
        PSU["Adaptor 12V DC (2A–3A)"]
        BUCK["Buck Converter 12V → 5.0V (min. 2A)"]
        PSU -- "12V DC" --> BUCK
    end

    subgraph PROTECT ["🔌 2. JALUR DAYA BATERAI EV & PEMUTUS ARUS (ZONA STATIS)"]
        direction LR
        BAT["Baterai EV Uji"]
        FUSE["Sekring ANL 60A"]
        MCB["MCB DC 2P 63A"]
        CUT["Pemutus Otomatis:<br/>SSR-100DD (+Heatsink)<br/>ATAU Kontaktor DC 100A 12V<br/>+ E-Stop Fisik (NC)"]
        SH["2× Shunt FL-2<br/>50A / 75mV (1.5 mΩ)"]
        LOAD["Beban Uji DC"]
        BAT ==> FUSE ==> MCB ==> CUT ==> SH ==> LOAD
    end

    subgraph MCU ["🧠 3. ESP32 DEVKIT (LOGIKA 3.3V KETAT)"]
        ESP["ESP32 Dual-Core<br/>Core 1: Akuisisi Sensor<br/>Core 0: Wi-Fi AP + WS :81"]
    end

    subgraph SENS ["📡 4. KELIMA JENIS SENSOR"]
        direction LR
        S_SPI["4× ADXL345 (SPI 4-Wire)<br/>CS: GPIO 25, 26, 27, 14"]
        S_I2C["2× INA226 (I2C 0x40 & 0x41)<br/>R100 Dilepas"]
        S_TMP["1× DS18B20 (1-Wire)<br/>GPIO 16 + Pull-Up 4.7kΩ"]
        S_MQ["1× MQ Gas (5V)<br/>+ Divider 10k/15k → GPIO 34"]
        S_SMK["1× Heat & Smoke (12V)<br/>Dry Contact → GPIO 32"]
    end

    PSU -- "12V Power" --> S_SMK
    BUCK -- "5.0V Stabil" --> ESP
    BUCK -- "5.0V Heater" --> S_MQ
    ESP -- "3V3 + VSPI (18,19,23)" --> S_SPI
    ESP -- "3V3 + I2C (21,22)" --> S_I2C
    SH -. "Kelvin Twisted Pair<br/>IN+ / IN-" .-> S_I2C
    S_TMP -- "1-Wire DATA" --> ESP
    S_MQ -- "ADC1 0–3.0V" --> ESP
    S_SMK -- "NO/COM Pull-Up" --> ESP
    ESP -. "Opsional Trigger Cutoff<br/>GPIO 17" .-> CUT
```

### 3.2. Daftar Material Hardware Lengkap (*Bill of Materials* / BOM)

#### A. Komponen Elektronika & Akuisisi
- **1× ESP32 DevKit** (30 atau 38-pin, Dual-Core 240 MHz)
- **4× Modul Akselerometer ADXL345** (GY-291, 8-pin)
- **2× Modul Sensor Arus & Tegangan INA226** (I2C, 16-bit, **resistor `R100` wajib dilepas**)
- **2× Resistor Shunt Eksternal FL-2 50A / 75mV** ($R = 1,5\text{ m}\Omega$, akurasi kelas 0.5)
- **1× Sensor Suhu DS18B20** (probe *waterproof stainless* kabel 1–2 m) + **1× Resistor 4,7 kΩ** (*pull-up* ke `3V3`)
- **1× Modul Sensor Gas MQ Series** (4-pin, misal MQ-2)
- **1× *Heat & Smoke Detector* Plafon 4-Pin** (konvensional 12V DC, output relay *dry contact*)
- **1–2 pasang Resistor Pembagi Tegangan Presisi (1%, 1/4W):** $R_1 = 10\text{ k}\Omega$ dan $R_2 = 15\text{ k}\Omega$ (menurunkan 0–5V MQ menjadi 0–3,0V)

#### B. Catu Daya & Pengkondisian Sinyal
- **1× Adaptor Power Supply 12V DC** (kapasitas minimal **2A–3A**)
- **1× Step-Down Buck Converter (12V → 5,0V, min. 2A–3A)** — wajib diset tepat `5,00 V` memakai multimeter sebelum dihubungkan ke ESP32 & MQ
- **Blok Terminal *Star Ground*** — menyatukan seluruh referensi `GND` di satu titik pusat agar arus *heater* MQ (~180 mA) tidak menimbulkan *ground loop* pada sensor analog/I2C

#### C. Proteksi & Pemutus Arus Baterai EV (Khusus DC 50A)
- **2× Sekring DC ANL 60A + *Fuse Holder*** (pengaman hubung singkat paling dekat ke kutub positif baterai)
- **1× MCB Khusus DC 2 Pole (2P) 63A (500V DC)** — **dilarang memakai MCB AC** karena arus DC menghasilkan busur api kontinu tanpa titik nol (*zero-crossing*)
- **Pemutus Otomatis/Darurat (Pilih sesuai skenario beban):**
  - *Opsi Ekonomis & Tahan Getar (Arus 1 Arah / Discharge):* **SSR-100DD** (DC-to-DC, *trigger* 3–32V DC, **wajib *heatsink* aluminium**)
  - *Opsi Standar Industri EV (Isolasi Penuh & Arus 2 Arah Charge/Discharge):* **Kontaktor DC 100A koil 12V** + modul *driver* MOSFET/relay kecil + dioda *flyback* 1N4007
- **1× Tombol Fisik *Emergency Stop* (Tipe NC / *Normally Closed*)** — dipasang seri di jalur koil/*trigger* pemutus agar bisa memutus daya secara fisik meskipun ESP32 *hang*

#### D. Bahan Mekanis Tahan Getaran (*Shaker-Grade*)
- **Kabel Arus Besar 6–10 mm²** + skun *ring terminal* + *spring washer* (untuk baut luar shunt)
- **Kabel *Twisted Pair* / *Shielded* AWG 22–24** (untuk SPI ADXL345 dan jalur *sensing* Kelvin shunt `IN+`/`IN-`)
- **Konektor Berpengunci (JST-XH / Terminal Block PCB) & PCB Perfboard Tersolder** — **dilarang memakai *breadboard* atau kabel *jumper* longgar**
- **Thermal Pad / Pasta Termal + Lakban Kapton / *Zip-Tie*** (untuk mengikat probe DS18B20 dan *strain relief* kabel di meja *shaker*)
- **Box Panel ABS (*Control Box*)** — diletakkan di **Zona Statis** di luar meja *shaker*

### 3.3. Master Pinout ESP32 (*Fixed Hardware Contract*)

> **Aturan Mutlak untuk Developer & Coding Agent:** Seluruh pin berikut telah diseleksi agar bebas konflik Wi-Fi (ADC1 vs ADC2), bebas *strapping pin* saat *boot*, dan mendukung *internal pull-up* di pin yang tepat.

| Subsistem | Komponen | Pin Sensor | Pin ESP32 | Mode & Catatan Teknis |
| :--- | :--- | :--- | :---: | :--- |
| **Daya** | Buck Converter 5V | `VOUT+ (5.0V)` | `VIN` | Catu utama ESP32 (juga menyuplai `VCC` MQ) |
| **Daya** | Rail Logika 3.3V | `VCC` (4×ADXL, 2×INA, DS18B20) | `3V3` | Total beban < 5 mA (aman & *low-noise*) |
| **Daya** | *Star Ground* | Semua `GND` + `(-)` Baterai | `GND` | Terpusat di satu terminal blok |
| **SPI (VSPI)** | 4× ADXL345 (Paralel) | `SCL` (SPI Clock) | **`GPIO 18`** | SPI Mode 3, 2 MHz |
| **SPI (VSPI)** | 4× ADXL345 (Paralel) | `SDO` (SPI MISO) | **`GPIO 19`** | Data Sensor → ESP32 |
| **SPI (VSPI)** | 4× ADXL345 (Paralel) | `SDA` (SPI MOSI) | **`GPIO 23`** | Data ESP32 → Sensor |
| **SPI CS #1** | ADXL345 #1 (Meja *Shaker*) | `CS` | **`GPIO 25`** | `OUTPUT`, Active LOW |
| **SPI CS #2** | ADXL345 #2 (Baterai Titik A) | `CS` | **`GPIO 26`** | `OUTPUT`, Active LOW |
| **SPI CS #3** | ADXL345 #3 (Baterai Titik B) | `CS` | **`GPIO 27`** | `OUTPUT`, Active LOW |
| **SPI CS #4** | ADXL345 #4 (Baterai Titik C) | `CS` | **`GPIO 14`** | `OUTPUT`, Active LOW |
| **I2C Bus** | 2× INA226 (`0x40` & `0x41`) | `SDA` | **`GPIO 21`** | Fast I2C 400 kHz, `Wire.setTimeOut(50)` |
| **I2C Bus** | 2× INA226 (`0x40` & `0x41`) | `SCL` | **`GPIO 22`** | INA #1: `A0=GND`; INA #2: `A0=3V3` |
| **1-Wire** | DS18B20 Probe Suhu | `DATA (DQ)` | **`GPIO 16`** | Wajib *pull-up* eksternal **4,7 kΩ ke `3V3`** |
| **Analog ADC1** | Sensor Gas MQ | `AO` (lewat *divider* 10k/15k) | **`GPIO 34`** | `INPUT` (ADC1_CH6, maks. 3,0V, aman Wi-Fi) |
| **Digital Ops.** | Sensor Gas MQ | `DO` (lewat *divider* 10k/15k) | **`GPIO 35`** | `INPUT` (opsional, *Input-Only*) |
| **Safety Dig.** | *Heat & Smoke* Plafon | `NO` (`COM` → `GND`) | **`GPIO 32`** | `INPUT_PULLUP` (Active LOW, *dry contact* 0V) |
| **Ekspansi 1** | Pemutus Arus (SSR/Kontaktor) | Input Trigger Driver | **`GPIO 17`** | `OUTPUT` (cadangan *auto-cutoff*, seri E-Stop NC) |
| **Ekspansi 2** | Pembagi Tegangan Baterai >36V | *Voltage Divider* + Zener 3.3V | **`GPIO 33`** | `INPUT` (ADC1_CH5, jika pack 48V/60V/72V) |
| **Ekspansi 3** | MicroSD Card Module | `CS` (berbagi VSPI) | **`GPIO 5`** | `OUTPUT` (cadangan *backup logger* lokal) |

### 3.4. Aturan Pemasangan INA226 Berdasarkan Tegangan Baterai EV
- **Jika $V_{\text{baterai}} \le 36\text{V}$ (misal 12V / 24V):** Pasang kedua shunt di jalur **Positif (*High-Side*)**, sambung `VBUS` ke sisi positif baterai, dan gabungkan negatif baterai ke `GND` ESP32. INA226 membaca arus + tegangan bus + daya secara langsung.
- **Jika $V_{\text{baterai}} > 36\text{V}$ (misal 48V / 60V / 72V):** **Wajib pindah ke jalur Negatif (*Low-Side*)** agar tegangan *common-mode* pin `IN+`/`IN-` tetap berada di kisaran $0\text{--}75\text{ mV}$ terhadap `GND`. Hubungkan pin `VBUS` ke `GND`, dan ukur tegangan baterai secara terpisah melalui pembagi tegangan rasio tinggi + Dioda Zener `3,3V` pada `GPIO 33`.

---

## 4. Logika Sistem, State Machine, & Algoritma Pemrosesan Sinyal

### 4.1. Finite State Machine (FSM) Operasional

```mermaid
stateDiagram-v2
    [*] --> BOOT_SELF_TEST : Power ON (12V → 5V → 3.3V)
    BOOT_SELF_TEST --> IDLE_AP_READY : Semua Sensor OK & Wi-Fi AP Aktif
    BOOT_SELF_TEST --> DEGRADED_MODE : ≥1 Sensor Gagal Init (Catat Health Flag)
    DEGRADED_MODE --> IDLE_AP_READY : Tetap Lanjut (Graceful Degradation)

    IDLE_AP_READY --> STREAMING : Klien Android Terhubung ke ws://192.168.4.1:81
    STREAMING --> CALIBRATING_TARE : Terima Cmd TARE_ACCEL (Shaker Diam)
    CALIBRATING_TARE --> STREAMING : Offset 4 Sensor Disimpan + Kirim ACK

    STREAMING --> WARNING_STATE : MQ ≥ Warn ATAU Temp ≥ 45°C ATAU dT/dt Tinggi
    WARNING_STATE --> STREAMING : Nilai Kembali di Bawah Ambang (Histeresis)

    STREAMING --> DANGER_ALARM : Smoke == TRUE ATAU MQ ≥ Danger ATAU Temp ≥ 60°C
    WARNING_STATE --> DANGER_ALARM : Eskalasi Bahaya
    DANGER_ALARM --> CUTOFF_ACTIVE : Auto-Cutoff Aktif (Jika Fitur GPIO 17 Diaktifkan)
    CUTOFF_ACTIVE --> STREAMING : Reset Manual Operator setelah Kondisi Aman
    DANGER_ALARM --> STREAMING : Kondisi Aman Kembali (Non-Latching / Reset)

    STREAMING --> IDLE_AP_READY : Klien Android Terputus
```

### 4.2. Algoritma Pengolahan Data Per Domain

#### A. Algoritma Getaran (4× ADXL345)
1. **Akuisisi *Burst Read* SPI:** Setiap periode tetap ($T_s = 20\text{ ms}$ untuk $50\text{ Hz}$ atau $10\text{ ms}$ untuk $100\text{ Hz}$), baca 6 byte serentak dari register `0x32` (`0x32 | 0x80 | 0x40 = 0xF2`) untuk tiap sensor $i \in \{1,2,3,4\}$.
2. **Konversi ke Satuan $g$ & Koreksi *Tare*:**
   $$a_{i,x} = (r_{i,x} \cdot 0.0039) - \text{off}_{i,x}, \quad a_{i,y} = (r_{i,y} \cdot 0.0039) - \text{off}_{i,y}, \quad a_{i,z} = (r_{i,z} \cdot 0.0039) - \text{off}_{i,z}$$
   Nilai offset $\text{off}_{i}$ diperoleh saat perintah `TARE_ACCEL` dieksekusi (rata-rata $N = 100$ sampel dalam kondisi diam sehingga komponen gravitasi statis $1g$ tereliminasi).
3. **Magnitudo Sesaat, RMS, & Transmisibilitas (dihitung *real-time* di Android & pasca-uji):**
   - Magnitudo vektor 3D per sensor:
     $$a_{\text{mag},i}[n] = \sqrt{a_{i,x}[n]^2 + a_{i,y}[n]^2 + a_{i,z}[n]^2}$$
   - Getaran RMS pada jendela geser $W$ sampel (misal 1 detik = 50 sampel):
     $$a_{\text{RMS},i} = \sqrt{\frac{1}{W} \sum_{n=1}^{W} a_{\text{mag},i}[n]^2}$$
   - **Rasio Transmisibilitas Struktur Baterai** (Titik baterai $k \in \{2,3,4\}$ terhadap referensi meja *shaker* $i = 1$):
     $$T_k = \frac{a_{\text{RMS},k}}{a_{\text{RMS},1}}$$
     *(Jika $T_k > 1$, terdeteksi amplifikasi resonansi mekanis pada titik baterai ke-$k$).*

#### B. Algoritma Arus, Tegangan, & Daya (2× INA226 + Shunt 50A/75mV)
1. **Kalibrasi Register Internal:**
   - $R_{\text{shunt}} = \frac{75\text{ mV}}{50\text{ A}} = 0.0015\,\Omega$
   - Arus saturasi ADC ($\pm 81.92\text{ mV}$): $I_{\max} = \frac{81.92\text{ mV}}{1.5\text{ m}\Omega} = 54.61\text{ A}$
   - *Current LSB*: $I_{\text{LSB}} = 0.002\text{ A/bit}$ $\implies$ $\text{CAL} = \left\lfloor \frac{0.00512}{0.002 \times 0.0015} \right\rfloor = 1706$
2. **Peredaman *Noise*:** Aktifkan *hardware averaging* 16 sampel dengan waktu konversi $1,1\text{ ms}$ (total ~35 ms/pembaruan) dan lakukan pembacaan I2C setiap $200\text{ ms}$ ($5\text{ Hz}$).
3. **Deteksi Anomali Elektrikal:** Hitung daya $P_k = V_{\text{bus},k} \times I_k$ ($k \in \{1,2\}$) dan pantau penurunan tegangan mendadak (*voltage sag*) maupun selisih arus antar kanal $\Delta I = \vert{}I_1 - I_2\vert{}$ (untuk konfigurasi 2 string paralel).

#### C. Algoritma Suhu Non-Blocking & Laju Kenaikan Termal (DS18B20)
1. **Siklus Asinkron (*Zero-Blocking*):**
   - Pada $t = 0\text{ ms}$: panggil `sensors.requestTemperatures()` (hanya ~1–2 ms karena `setWaitForConversion(false)`).
   - Selama $t < 800\text{ ms}$: Core 1 bebas membaca 4× ADXL345 setiap 20 ms tanpa gangguan.
   - Pada $t \ge 800\text{ ms}$: baca hasil `getTempCByIndex(0)`, validasi bukan nilai error (`-127.0°C` = putus, `85.0°C` saat *boot* = belum selesai konversi), lalu mulai siklus konversi berikutnya (laju efektif $\approx 1\text{ Hz}$).
2. **Perhitungan Laju Kenaikan Suhu ($\frac{dT}{dt}$):**
   Hitung gradien suhu pada jendela waktu $\Delta t = 10\text{ detik}$ lalu konversi ke satuan $^\circ\text{C/menit}$:
   $$\frac{dT}{dt} = \frac{T(t) - T(t - 10\text{s})}{10\text{ s}} \times 60\text{ s/menit}$$
   *(Lonjakan $> 2^\circ\text{C/menit}$ saat arus rendah adalah indikator dini hubung singkat internal sel).*

#### D. Algoritma Gas MQ & *Debounce* Detektor Asap
1. **Rekonstruksi Tegangan MQ & Filter EMA:**
   $$V_{\text{MQ}}[n] = \left(\frac{\text{analogReadMilliVolts}(34)}{1000.0}\right) \times \frac{10 + 15}{15} = V_{\text{ADC}}[n] \times 1.6667$$
   $$V_{\text{MQ,filt}}[n] = 0.2 \cdot V_{\text{MQ}}[n] + 0.8 \cdot V_{\text{MQ,filt}}[n-1]$$
2. **Debounce *Heat & Smoke Detector*:**
   Pin `GPIO 32` harus terbaca `LOW` berturut-turut minimal **300 ms** (atau 2 siklus baca 200 ms / 15 siklus 20 ms) agar `smoke_alarm = true`, menghindari *false alarm* akibat percikan EMI motor *shaker*.

#### E. Logika Fusi Keselamatan (*Multi-Sensor Safety Fusion*)
| Level Status | Kondisi Pemicu (Logika OR) | Aksi Sistem |
| :---: | :--- | :--- |
| **`SAFE`** | Semua parameter berada di bawah ambang peringatan (`smoke == false`, `mq_v < 1.8V`, `temp < 45°C`) | Indikator hijau di Android; *logging* berjalan normal |
| **`WARNING`** | `mq_v >= 1.8V` **ATAU** `temp >= 45.0°C` **ATAU** `dT/dt >= 2.0 °C/min` | Banner kuning di Android + notifikasi peringatan; operator bersiap hentikan *shaker* |
| **`DANGER`** | `smoke == true` **ATAU** `mq_v >= 2.8V` **ATAU** `temp >= 60.0°C` | Banner merah berkedip + alarm audio/getar Android; jika *auto-cutoff* aktif, ESP32 menonaktifkan `GPIO 17` untuk memutus jalur daya baterai |

---

## 5. Arsitektur Software: Firmware ESP32 (FreeRTOS Dual-Core)

### 5.1. Pembagian Tugas Dual-Core & Aliran Data Internal

```mermaid
flowchart LR
    subgraph CORE1 ["Core 1 — TaskSensorAcq (Priority 3, vTaskDelayUntil 20ms)"]
        T1["Tiap 20 ms (50 Hz):<br/>Burst-Read 4× ADXL345 (SPI)<br/>+ Kurangi Offset Tare"]
        T2["Tiap 200 ms (5 Hz):<br/>Baca 2× INA226 (I2C)<br/>Baca MQ ADC1 + EMA<br/>Baca Smoke + Debounce"]
        T3["Tiap 1000 ms (1 Hz):<br/>DS18B20 Non-Blocking<br/>(Request ↔ Read + dT/dt)"]
        T4["Evaluasi Safety Fusion<br/>& Kontrol GPIO 17 Cutoff"]
        T1 --> T2 --> T3 --> T4
    end

    Q[("FreeRTOS Queue<br/>32 × SampleFrame<br/>(Zero-Heap Loop)")]

    subgraph CORE0 ["Core 0 — TaskCommWS (Priority 2)"]
        C1["Wi-Fi SoftAP (192.168.4.1)<br/>WebSocketsServer (:81)"]
        C2["Kumpulkan 5 Sampel (100 ms)<br/>Serialisasi 1 Paket JSON Batch"]
        C3["Broadcast ke Android &<br/>Parse Perintah Masuk (TARE, dll)"]
        C1 --> C2 --> C3
    end

    T4 -- "xQueueSend (Non-Blocking)" --> Q
    Q -- "xQueueReceive" --> C2
    C3 -. "Volatile Flag: requestTare,<br/>setRate, setThresholds" .-> T1
```

### 5.2. Tech Stack & Library Firmware (PlatformIO / Arduino IDE)
- **Platform:** PlatformIO (`platform = espressif32`, `board = esp32dev`, `framework = arduino`)
- **Dependensi Library:**
  1. `SPI.h` & `Wire.h` (bawaan ESP32 Core)
  2. **Driver SPI 4-Wire ADXL345 Kustom** (`SPISettings(2000000, MSBFIRST, SPI_MODE3)`, *multi-byte burst read* mulai `0xF2`)
  3. `robtillaart/INA226` (mendukung shunt `0.0015 Ω` secara native)
  4. `paulstoffregen/OneWire` + `milesburton/DallasTemperature` (mode `setWaitForConversion(false)`)
  5. `links2004/WebSockets` (`WebSocketsServer`)
  6. `bblanchon/ArduinoJson` (**v7.x**)

### 5.3. Struktur Data Memori Statis (`include/types.h`)
```cpp
struct AccelVec {
  float x, y, z; // satuan g
};

struct SampleFrame {
  uint32_t ts_ms;
  AccelVec a1, a2, a3, a4;                 // 4x ADXL345 (50-100 Hz)
  float ch1_v, ch1_i, ch1_p;               // INA226 #1 (0x40)
  float ch2_v, ch2_i, ch2_p;               // INA226 #2 (0x41)
  float temp_c, temp_rate_cpm;             // DS18B20 (°C & °C/menit)
  uint16_t mq_raw;                         // Raw ADC1 GPIO 34
  float mq_v;                              // Tegangan MQ terfilter (0-5V)
  bool smoke_alarm;                        // Status debounce GPIO 32
  uint8_t safety_level;                    // 0=SAFE, 1=WARNING, 2=DANGER
  bool cutoff_active;                      // Status proteksi GPIO 17
  uint8_t health_mask;                     // Bitmask: b0..b3=A1..A4, b4=I1, b5=I2, b6=DS18B20
};
```

### 5.4. Aturan Ketat (*Hard Constraints*) Penulisan Kode ESP32
1. **Dilarang memakai `delay()`** di dalam task FreeRTOS — wajib `vTaskDelayUntil()` pada Core 1 agar *sampling jitter* minimal.
2. **Dilarang membekukan sistem (`while(1)`)** bila ada sensor gagal deteksi saat *boot* atau terlepas saat diguncang — laporkan melalui bit `health_mask` dan lanjutkan operasi sensor lainnya (*graceful degradation*).
3. **Wajib `Wire.setTimeOut(50)`** pada I2C agar kabel INA226 yang kendor tidak memicu *Watchdog Timer Reset* (WDT).
4. **Inisialisasi CS sebelum `SPI.begin()`:** Tarik semua `GPIO 25, 26, 27, 14` ke `HIGH` terlebih dahulu agar keempat pin `SDO` (MISO) tidak saling tabrakan saat *boot*.
5. **Hindari `String` Arduino di loop frekuensi tinggi:** Gunakan `JsonDocument` dan buffer `char[]` statis untuk mencegah fragmentasi *heap*.

### 5.5. Struktur Direktori Firmware
```text
firmware-esp32/
├── platformio.ini
├── include/
│   ├── config.h             # Semua pinout tetap, SSID/Pass, shunt 0.0015, threshold default
│   └── types.h              # Struct SampleFrame, AccelVec, SystemConfig
└── src/
    ├── main.cpp             # Setup, self-test, Queue, launch Core 0 & Core 1
    ├── adxl345_spi.cpp      # Driver SPI Mode 3 untuk 4 sensor + rutin Tare 100 sampel
    ├── ina226_mgr.cpp       # Dual INA226 (0x40 & 0x41) + kalibrasi shunt 50A/75mV
    ├── thermal_ds18b20.cpp  # State machine non-blocking DS18B20 + kalkulasi dT/dt
    ├── safety_mgr.cpp       # MQ (ADC1 + EMA), Smoke (debounce 300ms), Safety Fusion & Cutoff
    └── ws_comm.cpp          # SoftAP, WebSocket Server :81, JSON batch serializer & command parser
```

---

## 6. Arsitektur Software: Aplikasi Android Studio (Kotlin + Jetpack Compose)

### 6.1. Tech Stack & Pola Arsitektur
- **Bahasa & UI:** Kotlin + Jetpack Compose (Material 3)
- **Arsitektur:** MVVM + *Unidirectional Data Flow* (`StateFlow`)
- **Threading:** Kotlin Coroutines (`Dispatchers.IO` untuk WebSocket & penulisan file CSV, `Dispatchers.Default` untuk *parsing* JSON & perhitungan RMS/Transmisibilitas)
- **Jaringan:** OkHttp3 WebSocket Client + **`WifiNetworkBinder`** (`ConnectivityManager.bindProcessToNetwork()` agar Android 10+ tetap merutekan `192.168.4.1` lewat Wi-Fi AP ESP32 meskipun tanpa akses internet)
- **Serialisasi:** `kotlinx.serialization`
- **Grafik *Real-Time*:** Compose Canvas kustom (*oscilloscope-style*, ringan di 10–20 FPS dengan *ring buffer* 300–500 titik terakhir) atau MPAndroidChart
- **Penyimpanan:** Streaming `BufferedWriter` ke `Documents/EV_Battery_DAQ/` menggunakan **MediaStore API** + fitur *Share Intent*

### 6.2. Modul & Fitur Utama Antarmuka (UI)
1. **Top Safety Banner (Selalu Terlihat):** Menampilkan status `SAFE` (hijau), `WARNING` (kuning), atau `DANGER` (merah berkedip + suara alarm + getar HP + tombol `Mute Audio`), lengkap dengan indikator status *auto-cutoff* baterai.
2. **Bar Koneksi & Kesehatan Sensor:** Tombol `Connect/Disconnect` ke `ws://192.168.4.1:81/`, penghitung *packet rate* / *dropped packets* (`seq`), serta 7 lampu indikator *health* (`A1, A2, A3, A4, I1, I2, T1`) agar kabel putus di meja *shaker* langsung ketahuan seketika.
3. **Tab / Panel Getaran (4× ADXL345):**
   - Grafik *waveform* 4 kanal (mode **Magnitudo $a_{\text{mag}}$** atau **Sumbu $X/Y/Z$**).
   - Kartu metrik **Peak ($g$)**, **RMS ($g$)**, dan **Rasio Transmisibilitas ($T_2, T_3, T_4$)** terhadap meja *shaker* (`A1`).
4. **Tab / Panel Elektrikal & Termal:**
   - Kartu & grafik *real-time* **INA226 Ch1 & Ch2** ($V, I, P$) plus selisih arus $\Delta I$.
   - Kartu & grafik suhu **DS18B20 ($^\circ\text{C}$)** beserta indikator laju perubahan **$\frac{dT}{dt}$ ($^\circ\text{C/min}$)** dan tren tegangan **MQ ($V$)**.
5. **Panel Kontrol & Perekaman Data:**
   - Tombol **`Tare 4× ADXL`**, tombol **`Start / Stop Recording CSV`** (dengan penghitung durasi & jumlah baris), menu pengaturan *threshold* (`SET_THRESH`), dan **Toggle Mode Simulasi (*Mock Generator*)** untuk pengujian UI/CSV tanpa perangkat keras ESP32.
   - Aktifkan `FLAG_KEEP_SCREEN_ON` selama sesi *streaming*/*recording*.

### 6.3. Struktur Paket Proyek Android Studio
```text
com.unib.evbatterydaq/
├── data/
│   ├── model/
│   │   ├── TelemetryPacket.kt       # Data class sesuai kontrak JSON V2.0
│   │   └── CommandPacket.kt         # Perintah kontrol ke ESP32
│   ├── network/
│   │   ├── WifiNetworkBinder.kt     # Bind trafik ke Wi-Fi AP lokal tanpa internet
│   │   ├── DaqWebSocketClient.kt    # OkHttp WebSocket + auto-reconnect backoff
│   │   └── MockTelemetrySource.kt   # Generator data simulasi untuk uji aplikasi offline
│   └── storage/
│       └── CsvSessionRecorder.kt    # BufferedWriter MediaStore ke Documents/EV_Battery_DAQ/
├── domain/
│   └── SignalMetrics.kt             # Kalkulasi magnitude, Peak, RMS window, & Transmisibilitas T
├── ui/
│   ├── DaqViewModel.kt              # StateFlow utama, ring buffer grafik, kontrol alarm & CSV
│   ├── components/
│   │   ├── SafetyBanner.kt          # Banner SAFE/WARNING/DANGER + audio alarm
│   │   ├── HealthChipRow.kt         # Status online/offline A1..A4, I1..I2, DS18B20
│   │   ├── WaveformChart.kt         # Grafik 4-kanal real-time ringan
│   │   └── MetricCards.kt           # Kartu INA226 Ch1/Ch2, Suhu DS18B20, & Gas MQ
│   └── DashboardScreen.kt
└── MainActivity.kt
```

---

## 7. Kontrak Komunikasi Data (JSON WebSocket & Format Ekspor CSV)

### 7.1. Paket Telemetri: ESP32 → Android (Dikirim tiap 100 ms / 10 Hz)
```json
{
  "type": "telemetry",
  "seq": 1024,
  "ts_ms": 15420,
  "health": {
    "a1": true,
    "a2": true,
    "a3": true,
    "a4": true,
    "i1": true,
    "i2": true,
    "t1": true
  },
  "elec": {
    "ch1_v": 24.15,
    "ch1_i": 12.45,
    "ch1_p": 300.67,
    "ch2_v": 24.12,
    "ch2_i": 12.40,
    "ch2_p": 299.09
  },
  "thermal": {
    "t_bat_c": 34.62,
    "dt_dt_cpm": 0.45
  },
  "safety": {
    "mq_raw": 412,
    "mq_v": 0.85,
    "smoke": false,
    "level": "SAFE",
    "cutoff_active": false
  },
  "accel_batch": [
    {
      "dt": 0,
      "a1": [0.02, -0.01, 0.01],
      "a2": [0.03, 0.00, -0.01],
      "a3": [0.01, 0.02, 0.00],
      "a4": [0.02, 0.01, -0.02]
    },
    {
      "dt": 20,
      "a1": [0.18, -0.14, 0.25],
      "a2": [0.16, -0.11, 0.19],
      "a3": [0.14, -0.09, 0.15],
      "a4": [0.17, -0.12, 0.21]
    }
  ]
}
```

### 7.2. Paket Perintah & Balasan (Android ↔ ESP32)
```json
// Android → ESP32
{ "cmd": "TARE_ACCEL" }
{ "cmd": "SET_RATE", "hz": 50 }
{ "cmd": "SET_THRESH", "mq_warn_v": 1.8, "mq_danger_v": 2.8, "temp_warn_c": 45.0, "temp_danger_c": 60.0 }
{ "cmd": "SET_CUTOFF", "enable_auto": true, "manual_trip": false }
{ "cmd": "PING" }

// ESP32 → Android (ACK)
{ "type": "ack", "cmd": "TARE_ACCEL", "ok": true, "msg": "4x ADXL345 zeroed (100 samples)" }
```

### 7.3. Format File Ekspor CSV (Siap Olah di MATLAB / Python / Excel)
- **Penamaan File:** `EV_DAQ_YYYYMMDD_HHmmss.csv`
- **Aturan Baris:** Setiap sampel dalam `accel_batch` ditulis menjadi **1 baris CSV** dengan `timestamp_ms = ts_ms + dt`, dipasangkan dengan *snapshot* elektrikal, termal, dan keamanan pada paket yang sama.
- **Header Resmi (29 Kolom):**
```csv
timestamp_ms,a1_x,a1_y,a1_z,a1_mag,a2_x,a2_y,a2_z,a2_mag,a3_x,a3_y,a3_z,a3_mag,a4_x,a4_y,a4_z,a4_mag,ch1_v,ch1_i,ch1_p,ch2_v,ch2_i,ch2_p,temp_c,temp_rate_cpm,mq_raw,mq_v,smoke_alarm,safety_level
```

---

## 8. Daftar Master Parameter Teknis, Kalibrasi, & Ambang Batas

Tabel berikut mengonsolidasikan seluruh konstanta dan parameter yang dipakai di *hardware*, *firmware* ESP32, dan aplikasi Android agar tidak terjadi ketidaksesuaian angka di mana pun.

### 8.1. Parameter Daya & Pengkondisian Sinyal
| Parameter | Nilai Spesifikasi | Keterangan |
| :--- | :--- | :--- |
| Tegangan Input Utama | `12.0 V DC` (2A–3A) | Menyuplai *Heat & Smoke Detector* & Buck Converter |
| Tegangan Output Buck | `5.00 V ± 0.05 V` (min. 2A) | Menyuplai ESP32 `VIN` (~350 mA peak) & MQ (~180 mA) |
| Tegangan Logika & Sensor | `3.30 V DC` (dari LDO ESP32) | Menyuplai 4× ADXL345, 2× INA226, DS18B20 (< 5 mA total) |
| Pembagi Tegangan MQ | $R_1 = 10\text{ k}\Omega$, $R_2 = 15\text{ k}\Omega$ (1%) | Rasio $0.6\times$ (`5.0V` → `3.0V`); faktor balik firmware = `1.6667` |
| Resistor Pull-Up DS18B20 | `4.7 kΩ` (ke `3V3`) | Wajib untuk stabilitas bus 1-Wire |
| Kapasitas Proteksi DC | Fuse ANL `60A`, MCB DC 2P `63A`, Cutoff `100A` | Margin aman di atas arus nominal 50A |

### 8.2. Parameter Akuisisi & Kalibrasi Sensor
| Sensor | Parameter | Nilai / Rumus |
| :--- | :--- | :--- |
| **4× ADXL345** | Mode & Kecepatan SPI | SPI 4-Wire, `SPI_MODE3`, Clock `2 MHz`, `MSBFIRST` |
| **4× ADXL345** | Register Konfigurasi | `DEVID(0x00)=0xE5`, `BW_RATE(0x2C)=0x0A` (100Hz ODR), `DATA_FORMAT(0x31)=0x0B` (±16g, 13-bit), `POWER_CTL(0x2D)=0x08` |
| **4× ADXL345** | Sensitivitas & *Sampling Rate* | $k = 0.0039\text{ g/LSB}$; Target $f_s = 50\text{ Hz}$ (`20 ms`) s.d. $100\text{ Hz}$ (`10 ms`) |
| **4× ADXL345** | Jumlah Sampel Kalibrasi *Tare* | `100 sampel` saat kondisi diam |
| **2× INA226** | Bus I2C & Alamat | `400 kHz`, timeout `50 ms`; Ch1 = `0x40`, Ch2 = `0x41` |
| **2× INA226** | Kalibrasi Shunt 50A/75mV | $R_{\text{shunt}} = 0.0015\,\Omega$, $I_{\max} = 50.0\text{ A}$ (saturasi `54.61 A`), $\text{CAL} = 1706$, $\Delta I \approx 1.67\text{ mA}$ |
| **2× INA226** | Filter & Laju Baca | `16 samples averaging`, `1.1 ms` conversion time; dibaca tiap `200 ms` (`5 Hz`) |
| **2× INA226** | Batas Tegangan Common-Mode | Maksimum `36.0 V` (`High-Side` jika $\le 36\text{V}$, wajib `Low-Side` jika $> 36\text{V}$) |
| **DS18B20** | Resolusi & Siklus Baca | `12-bit` (`0.0625°C/LSB`), waktu konversi `750 ms` (*non-blocking* tunggu `≥ 800 ms`, laju `1 Hz`) |
| **MQ Series** | *Preheat*, Filter, & Laju Baca | *Preheat* awal `3–5 menit`; EMA $\alpha = 0.2$; dibaca tiap `200 ms` (`5 Hz`) |
| ***Heat & Smoke*** | Logika & *Debounce* | `INPUT_PULLUP` (`HIGH` = Aman, `LOW` = Alarm); *debounce* minimal `300 ms` |

### 8.3. Parameter Komunikasi, Buffer, & Ambang Batas Keselamatan
| Kategori | Parameter | Nilai Default |
| :--- | :--- | :--- |
| **Jaringan Wi-Fi AP** | SSID / Password / IP / Port | `EV_Battery_DAQ` / `capstone1234` / `192.168.4.1` / Port `81` |
| **Streaming Batch** | Interval Kirim & Ukuran Batch | Setiap `100 ms` (`10 paket/detik`), berisi `5 sampel` akselerometer (@50Hz) |
| **Memori Buffer** | ESP32 Queue / Android Chart Ring Buffer | `32 SampleFrame` (ESP32) / `300–500 titik` (UI Android) |
| **Ambang Gas MQ** | `mq_warn_v` / `mq_danger_v` | `1.8 V` (`WARNING`) / `2.8 V` (`DANGER`) *(dapat diubah dari Android)* |
| **Ambang Suhu Baterai** | `temp_warn_c` / `temp_danger_c` / `dT/dt` | `45.0 °C` (`WARNING`) / `60.0 °C` (`DANGER`) / `≥ 2.0 °C/min` (`WARNING`) |
