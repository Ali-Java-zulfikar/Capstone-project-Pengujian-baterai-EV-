# 06 — Panduan Lengkap Wiring Diagram, Peta Pinout ESP32, & Perakitan Fisik

![ESP32](https://img.shields.io/badge/MCU-ESP32%20DevKit%2030%2F38--Pin-1f6feb?style=for-the-badge)
![Sensors](https://img.shields.io/badge/Sensors-4x%20ADXL345%20%7C%202x%20INA226%20%7C%20DS18B20%20%7C%20MQ%20%7C%20Smoke-2da44e?style=for-the-badge)
![Power](https://img.shields.io/badge/Power%20Rail-12V%20%E2%86%92%205V%20%E2%86%92%203.3V-d97706?style=for-the-badge)
![Safety](https://img.shields.io/badge/Logic%20Level-3.3V%20Strict%20ESP32-dc2626?style=for-the-badge)

Dokumen ini merupakan panduan perakitan perangkat keras (*hardware assembly & wiring reference*) untuk proyek **EV Battery Vibration & Safety DAQ System**. Seluruh diagram disusun dari level sistem menyeluruh hingga koneksi per pin agar proses penyolderan, pengecekan multimeter, dan *troubleshooting* di laboratorium berjalan cepat tanpa kesalahan jalur.

---

## Daftar Isi Interaktif
1. [Standar Kode Warna Kabel & Aturan Emas Keselamatan](#1-standar-kode-warna-kabel--aturan-emas-keselamatan)
2. [Peta Fisik Pinout ESP32 DevKit (Kiri vs Kanan)](#2-peta-fisik-pinout-esp32-devkit-kiri-vs-kanan)
3. [Master Wiring Diagram Keseluruhan (Bagan Terpadu)](#3-master-wiring-diagram-keseluruhan-bagan-terpadu)
4. [Distribusi Daya 12V → 5V → 3.3V & Grafik Anggaran Arus](#4-distribusi-daya-12v--5v--33v--grafik-anggaran-arus)
5. [Bedah Detail Wiring Per Subsistem (5 Subsistem Utama + Ekspansi)](#5-bedah-detail-wiring-per-subsistem)
   - [5.1. 4× ADXL345 — Bus SPI 4-Wire](#51-subsistem-getaran--4-adxl345-bus-spi-4-wire)
   - [5.2. 2× INA226 + 2× Shunt 50A/75mV — Bus I2C & Koneksi Kelvin](#52-subsistem-arus--tegangan--2-ina226--2-shunt-50a75mv)
   - [5.3. 1× DS18B20 — Bus 1-Wire & Resistor Pull-Up 4,7 kΩ](#53-subsistem-suhu--ds18b20-1-wire-digital)
   - [5.4. 1× Sensor Gas MQ — Pembagi Tegangan 5V → 3,0V & Grafik Linearitas](#54-subsistem-gas--mq-series--pembagi-tegangan-5v--30v)
   - [5.5. 1× Heat & Smoke Detector Plafon — Isolasi Dry Contact 12V](#55-subsistem-kebakaran--heat--smoke-detector-plafon-12v)
   - [5.6. Ekspansi Opsional — Pemutus Arus Darurat & MicroSD](#56-jalur-ekspansi-opsional-sudah-diamankan)
6. [Master Netlist Table (Daftar Sambungan Kabel Satu per Satu)](#6-master-netlist-table-daftar-kabel-pin-ke-pin)
7. [Tata Letak Fisik: Zona Bergetar (*Shaker*) vs Zona Statis (*Control Box*)](#7-tata-letak-fisik-zona-bergetar-vs-zona-statis)
8. [Checklist Perakitan & Uji Multimeter Interaktif](#8-checklist-perakitan--uji-multimeter-interaktif)

---

## 1. Standar Kode Warna Kabel & Aturan Emas Keselamatan

Menggunakan warna kabel yang konsisten sejak awal akan menghemat berjam-jam waktu *debugging* ketika 9 sensor sudah terpasang di kotak panel.

| Kode Warna | Jalur / Sinyal | Tegangan Nominal | Keterangan |
| :--- | :--- | :---: | :--- |
| ![Merah Tua](https://img.shields.io/badge/MERAH%20TUA-Power%2012V-b91c1c) | Rail Daya Utama 12V | `12.0 V DC` | Dari Adaptor 12V ke *Smoke Detector* & Input Buck |
| ![Oranye](https://img.shields.io/badge/ORANYE-Power%205V-ea580c) | Rail Daya 5V Teregulasi | `5.0 V DC` | Dari Output Buck ke `VIN` ESP32 & `VCC` Sensor MQ |
| ![Kuning](https://img.shields.io/badge/KUNING-Power%203.3V-ca8a04) | Rail Logika 3.3V | `3.3 V DC` | Dari `3V3` ESP32 ke 4× ADXL345, 2× INA226, DS18B20 |
| ![Hitam](https://img.shields.io/badge/HITAM-Ground%20(GND)-111827) | Referensi *Star Ground* | `0.0 V` | Seluruh `GND` sensor, Buck, ESP32, & Negatif Baterai |
| ![Biru](https://img.shields.io/badge/BIRU-SPI%20SCK%20%2F%20I2C%20SCL-2563eb) | Jalur Clock (`SCK` / `SCL`) | `3.3 V Logic` | `GPIO 18` (SPI) & `GPIO 22` (I2C) |
| ![Hijau](https://img.shields.io/badge/HIJAU-SPI%20MOSI%20%2F%20I2C%20SDA-16a34a) | Jalur Data (`MOSI` / `SDA`) | `3.3 V Logic` | `GPIO 23` (SPI) & `GPIO 21` (I2C) |
| ![Ungu](https://img.shields.io/badge/UNGU-SPI%20MISO-7c3aed) | Jalur Data Balik (`MISO`) | `3.3 V Logic` | `GPIO 19` (SPI dari 4× ADXL345) |
| ![Putih](https://img.shields.io/badge/PUTIH%20%2F%20ABU-Chip%20Select%20%2F%201--Wire%20%2F%20Safety-6b7280) | Sinyal Kontrol & Sensor | `0–3.3 V` | `CS1–CS4`, `DS18B20 DATA`, `MQ AO` (setelah divider), `Smoke NO` |

### 5 Aturan Emas Sebelum Menghidupkan Daya (*Power-On Rules*)
1. **ESP32 TIDAK Toleran 5V:** Tidak boleh ada satu pun pin GPIO ESP32 menerima sinyal langsung 5V atau 12V. Pin `AO` Sensor MQ **wajib** melewati pembagi tegangan `10 kΩ + 15 kΩ` (maksimal `3,0 V`).
2. **Lepas Resistor `R100` pada Kedua INA226:** Sebelum dihubungkan ke shunt eksternal `50A/75mV`, resistor SMD bawaan bertuliskan `R100` (`0,1 Ω`) pada kedua papan INA226 **harus dilepas (*desolder*)**.
3. **Verifikasi *Dry Contact* Detektor Asap:** Sebelum kabel `NO` disambung ke `GPIO 32`, nyalakan detektor dengan 12V lalu ukur terminal `NO`–`COM` memakai multimeter (mode DCV) saat kondisi normal dan saat tombol *TEST* ditekan. Pembacaan **harus `0,00 V`**.
4. **Cek Tegangan Baterai EV terhadap Batas 36V INA226:** Jika pack baterai uji **≤ 36V**, pasang shunt di jalur positif (*High-Side*). Jika **> 36V** (48V/60V/72V), **wajib** pindah ke jalur negatif (*Low-Side*) dan sambung `VBUS` ke `GND`.
5. **Haram Memakai *Breadboard* & *Jumper* Longgar di Meja *Shaker*:** Seluruh sambungan sensor di area getar wajib disolder ke PCB berlubang (*perfboard*) atau memakai konektor berpengunci (**JST-XH / Terminal Block**).

---

## 2. Peta Fisik Pinout ESP32 DevKit (Kiri vs Kanan)

Saat papan ESP32 DevKit (varian 30-pin maupun 38-pin) diletakkan dengan **port USB menghadap ke bawah**, susunan pin yang digunakan pada proyek ini terbagi rapi di sisi kiri dan kanan sebagai berikut:

```text
                        ┌─────────────────────────────┐
                        │     ANTENA Wi-Fi ESP32      │
                        ├─────────────────────────────┤
             [3.3V Out] │ 3V3   (1)       (30)   GND  │ [Star Ground]
                        │ EN    (2)       (29) GPIO23 │ ──► SPI MOSI (4x ADXL345 SDA)
             (Kosong)   │ VP/36 (3)       (28) GPIO22 │ ──► I2C SCL  (2x INA226 SCL)
             (Kosong)   │ VN/39 (4)       (27)  TX0   │ (USB Serial - JANGAN PAKAI)
  MQ Gas AO (0-3.0V) ◄──│ GPIO34(5)       (26)  RX0   │ (USB Serial - JANGAN PAKAI)
  MQ Gas DO (Ops.)   ◄──│ GPIO35(6)       (25) GPIO21 │ ──► I2C SDA  (2x INA226 SDA)
  Smoke NO (PULLUP)  ◄──│ GPIO32(7)       (24) GPIO19 │ ──► SPI MISO (4x ADXL345 SDO)
  Vbat >36V (Cad.)   ◄──│ GPIO33(8)       (23) GPIO18 │ ──► SPI SCK  (4x ADXL345 SCL)
  ADXL345 #1 CS      ◄──│ GPIO25(9)       (22) GPIO5  │ ──► MicroSD CS (Cadangan)
  ADXL345 #2 CS      ◄──│ GPIO26(10)      (21) GPIO17 │ ──► Cutoff SSR/Relay (Cadangan)
  ADXL345 #3 CS      ◄──│ GPIO27(11)      (20) GPIO16 │ ──► DS18B20 1-Wire DATA (+4.7kΩ)
  ADXL345 #4 CS      ◄──│ GPIO14(12)      (19) GPIO4  │ (ADC2 - Hindari utk Analog)
  (Strapping - Hindari) │ GPIO12(13)      (18) GPIO2  │ (LED Internal / Strapping)
        [Star Ground]   │ GND   (14)      (17) GPIO15 │ (Strapping - Hindari)
  (Input 5V dari Buck)  │ VIN   (15)      (16) GPIO0  │ (Tombol BOOT - JANGAN PAKAI)
                        └─────────[ PORT USB ]────────┘
```

### Mengapa Pemilihan Pin Ini Dirancang Secara Khusus (*Engineering Rationale*)?
* **Mengapa MQ `AO` di `GPIO 34` (dan bukan `GPIO 4` / `GPIO 13` / `GPIO 25`)?**
  Pada ESP32, grup **ADC2** berbagi perangkat keras internal dengan radio **Wi-Fi**. Begitu Wi-Fi Access Point dinyalakan untuk WebSocket Android, seluruh pin ADC2 gagal membaca tegangan analog. Oleh karena itu, semua pembacaan analog dikunci ketat di grup **ADC1** (`GPIO 34` untuk MQ, cadangan `GPIO 33` untuk tegangan baterai >36V).
* **Mengapa *Smoke Detector* di `GPIO 32` dan BUKAN di `GPIO 34` atau `GPIO 35`?**
  Pin `GPIO 34, 35, 36, 39` pada arsitektur silikon ESP32 adalah pin *Input-Only* yang **tidak memiliki resistor *internal pull-up* (`INPUT_PULLUP`)**. Jika detektor asap *dry contact* dipasang di sana, pin akan mengambang (*floating*) dan memicu alarm palsu terus-menerus. Pin `GPIO 32` memiliki *internal pull-up* aktif sehingga cukup disambung langsung ke `NO` dan `COM` ke `GND`.
* **Mengapa `CS` 4× ADXL345 diletakkan di `GPIO 25, 26, 27, 14`?**
  Keempat pin ini sejajar berurutan secara fisik di sisi kiri papan ESP32 sehingga kabel *ribbon* / konektor 4-pin rapi, bukan merupakan *strapping pin* krusial seperti `GPIO 0, 2, 12, 15` (yang bisa menggagalkan proses *flashing* kode atau mengubah tegangan flash internal jika ditarik `HIGH/LOW` saat *boot*), dan tetap menyisakan `GPIO 5` untuk MicroSD.

---

## 3. Master Wiring Diagram Keseluruhan (Bagan Terpadu)

Bagan berikut memperlihatkan keseluruhan konektivitas antara sumber daya, ESP32, 9 unit sensor aktif, 2 shunt eksternal, dan jalur ekspansi.

```mermaid
flowchart TB
    %% ==================== LAYER POWER ====================
    subgraph PWR ["⚡ 1. SISTEM CATU DAYA (POWER DISTRIBUTION)"]
        direction LR
        PSU["Adaptor 12V DC<br/>(2A – 3A)"]
        BUCK["Buck Converter<br/>12V → 5.0V (min. 2A)"]
        PSU -- "+12V (Merah Tua)" --> BUCK
    end

    %% ==================== LAYER MCU ====================
    subgraph MCU ["🧠 2. MIKROKONTROLER UTAMA — ESP32 DEVKIT"]
        ESP["ESP32 Dual-Core<br/>Wi-Fi AP + WebSocket :81<br/>Logika 3.3V Strict"]
    end

    %% ==================== LAYER SPI ====================
    subgraph SPI ["📈 3. SUBSISTEM GETARAN — SPI 4-WIRE (Mode 3, 2 MHz)"]
        direction LR
        A1["ADXL345 #1<br/>Meja Shaker (Ref)<br/>CS: GPIO 25"]
        A2["ADXL345 #2<br/>Baterai Titik A<br/>CS: GPIO 26"]
        A3["ADXL345 #3<br/>Baterai Titik B<br/>CS: GPIO 27"]
        A4["ADXL345 #4<br/>Baterai Titik C<br/>CS: GPIO 14"]
    end

    %% ==================== LAYER I2C ====================
    subgraph I2C ["🔋 4. SUBSISTEM ARUS & TEGANGAN — I2C (400 kHz)"]
        direction LR
        INA1["INA226 #1<br/>Addr: 0x40 (A0=GND)<br/>R100 Dilepas"]
        SH1["Shunt #1<br/>FL-2 50A / 75mV<br/>(1.5 mΩ)"]
        INA2["INA226 #2<br/>Addr: 0x41 (A0=3V3)<br/>R100 Dilepas"]
        SH2["Shunt #2<br/>FL-2 50A / 75mV<br/>(1.5 mΩ)"]
        SH1 -. "Twisted Pair Kelvin<br/>IN+ / IN-" .-> INA1
        SH2 -. "Twisted Pair Kelvin<br/>IN+ / IN-" .-> INA2
    end

    %% ==================== LAYER THERMAL & SAFETY ====================
    subgraph SAFE ["🛡️ 5. SUBSISTEM SUHU, GAS, & KEBAKARAN"]
        direction LR
        DS["DS18B20 Probe<br/>1-Wire Digital<br/>Pull-Up 4.7 kΩ ke 3V3"]
        MQ["Sensor Gas MQ<br/>Heater 5V"]
        VD["Voltage Divider<br/>R1=10kΩ | R2=15kΩ<br/>5V → 3.0V Max"]
        SMK["Heat & Smoke Detector<br/>Plafon 12V<br/>Relay Dry Contact"]
        MQ -- "AO (0–5V)" --> VD
    end

    %% ==================== KONEKSI UTAMA ====================
    BUCK -- "5.0V ke VIN & GND" --> ESP
    BUCK -- "5.0V ke VCC & GND" --> MQ
    PSU -- "12V ke Terminal +/-" --> SMK

    ESP -- "3V3 + SCK(18) + MISO(19) + MOSI(23)<br/>+ CS(25, 26, 27, 14)" --> SPI
    ESP -- "3V3 + SDA(21) + SCL(22)" --> I2C
    DS -- "DATA → GPIO 16 (3V3)" --> ESP
    VD -- "Vout (0–3.0V) → GPIO 34 (ADC1)" --> ESP
    SMK -- "NO → GPIO 32 (INPUT_PULLUP)<br/>COM → GND" --> ESP
```

---

## 4. Distribusi Daya 12V → 5V → 3.3V & Grafik Anggaran Arus

### 4.1. Pohon Distribusi Daya & Topologi *Star Ground*

```mermaid
flowchart LR
    AC["PLN 220V AC"] --> AD["Adaptor 12V DC<br/>(2A–3A / 24W–36W)"]

    AD -->|"12V (~50 mA alarm)"| SMK["Heat & Smoke Detector<br/>(Rail 12V Terpisah)"]
    AD -->|"12V (~300 mA in)"| BUCK["Buck Converter<br/>12V → 5.0V (min. 2A)"]

    BUCK -->|"5.0V (~180 mA)"| MQ["Sensor Gas MQ<br/>(Elemen Pemanas)"]
    BUCK -->|"5.0V (~250 mA avg<br/>~350 mA peak Wi-Fi)"| ESP["ESP32 DevKit<br/>(Pin VIN → LDO 3.3V)"]

    ESP -->|"3.3V (~0.6 mA)"| ADX["4× ADXL345"]
    ESP -->|"3.3V (~0.7 mA)"| INA["2× INA226"]
    ESP -->|"3.3V (~1.5 mA)"| DS["1× DS18B20 + Pull-Up"]

    STAR(("⭐ STAR GROUND<br/>Titik GND Pusat"))
    BUCK --- STAR
    MQ --- STAR
    ESP --- STAR
    ADX --- STAR
    INA --- STAR
    DS --- STAR
    BATN["Negatif (-) Baterai EV"] --- STAR
```

### 4.2. Grafik Perbandingan Konsumsi Arus Tiap Beban (mA)

Grafik batang berikut menunjukkan estimasi konsumsi arus puncak (*worst-case*) setiap perangkat terhadap kapasitas aman *Buck Converter* (`2000 mA`) dan regulator internal `3V3` ESP32 (`500 mA`):

```mermaid
xychart-beta
    title "Estimasi Konsumsi Arus Maksimum per Komponen (mA)"
    x-axis ["ESP32 Wi-Fi Peak", "Sensor MQ Heater", "Smoke Alarm 12V", "DS18B20 (1x)", "2x INA226", "4x ADXL345"]
    y-axis "Arus Konsumsi (mA)" 0 --> 400
    bar [350, 180, 50, 2, 1, 1]
```

**Analisis Margin Daya:**
- **Beban Total Rail `3V3` ESP32:** `~4 mA` (hanya **< 1%** dari kapasitas LDO internal 3.3V ESP32) $\rightarrow$ sangat dingin, stabil, dan *low-noise* untuk pembacaan sensor presisi.
- **Beban Total Rail `5V` Buck Converter:** `350 mA (ESP32 peak) + 180 mA (MQ heater) = 530 mA` $\rightarrow$ Buck Converter 2A–3A bekerja di bawah **27% beban**, sehingga tegangan 5.0V tidak akan pernah *drop* (mencegah *Brownout Reset* pada ESP32 saat Wi-Fi memancarkan paket WebSocket).
- **Aturan *Star Grounding*:** Jangan merangkai kabel `GND` secara berantai (*daisy-chain*) dari MQ ke INA226 lalu ke ESP32, karena arus *heater* MQ (180 mA) dapat menimbulkan *offset* tegangan kecil di jalur `GND` yang menggeser referensi analog. Tarik seluruh `GND` ke satu blok terminal pusat (*Star Ground*).

---

## 5. Bedah Detail Wiring Per Subsistem

### 5.1. Subsistem Getaran — 4× ADXL345 (Bus SPI 4-Wire)

Semua modul GY-291 ADXL345 memiliki 8 pin (`GND`, `VCC`, `CS`, `INT1`, `INT2`, `SDO`, `SDA`, `SCL`). Saat pin `CS` ditarik `LOW` oleh ESP32, IC ADXL345 otomatis beralih dari mode I2C ke **mode SPI 4-Wire**.

```mermaid
flowchart LR
    subgraph ESP_SPI ["ESP32 VSPI Pins"]
        P3V["3V3"]
        PGND["GND"]
        PSCK["GPIO 18 (SCK)"]
        PMISO["GPIO 19 (MISO)"]
        PMOSI["GPIO 23 (MOSI)"]
        PCS1["GPIO 25 (CS #1)"]
        PCS2["GPIO 26 (CS #2)"]
        PCS3["GPIO 27 (CS #3)"]
        PCS4["GPIO 14 (CS #4)"]
    end

    subgraph BUS ["Bus Paralel 5 Jalur (Dibagi ke 4 Sensor)"]
        B_PWR["VCC (3.3V) & GND"]
        B_CLK["SCK → Pin SCL"]
        B_MISO["MISO → Pin SDO"]
        B_MOSI["MOSI → Pin SDA"]
    end

    P3V & PGND --> B_PWR
    PSCK --> B_CLK
    PMISO --> B_MISO
    PMOSI --> B_MOSI

    A1["ADXL345 #1<br/>Meja Shaker (Input)"]
    A2["ADXL345 #2<br/>Baterai Titik A"]
    A3["ADXL345 #3<br/>Baterai Titik B"]
    A4["ADXL345 #4<br/>Baterai Titik C"]

    BUS --> A1 & A2 & A3 & A4
    PCS1 -- "CS Khusus #1" --> A1
    PCS2 -- "CS Khusus #2" --> A2
    PCS3 -- "CS Khusus #3" --> A3
    PCS4 -- "CS Khusus #4" --> A4
```

**Tabel Pencocokan Label Pin Modul ADXL345 vs Fungsi SPI (Wajib Teliti!):**
> Pada papan modul GY-291, nama pin dicetak memakai label I2C (`SCL`, `SDA`, `SDO`). Jangan sampai tertukar saat menyambung ke SPI ESP32:

| Label Tercetak di Modul ADXL345 | Fungsi Sebenarnya di Mode SPI 4-Wire | Sambung ke Pin ESP32 | Sifat Jalur |
| :--- | :--- | :--- | :--- |
| `VCC` | Catu Daya 3.3V | `3V3` | Paralel ke 4 sensor |
| `GND` | Ground | `GND` | Paralel ke 4 sensor |
| **`SCL`** | **`SCK` (SPI Clock)** | **`GPIO 18`** | Paralel ke 4 sensor |
| **`SDA`** | **`MOSI` (Data ESP32 → Sensor)** | **`GPIO 23`** | Paralel ke 4 sensor |
| **`SDO`** | **`MISO` (Data Sensor → ESP32)** | **`GPIO 19`** | Paralel ke 4 sensor |
| **`CS`** | **Chip Select (Active LOW)** | **#1:`GPIO 25`, #2:`GPIO 26`, #3:`GPIO 27`, #4:`GPIO 14`** | **Independen (1 kabel per sensor)** |
| `INT1`, `INT2` | Interrupt | *(Biarkan kosong)* | Tidak dipakai |

---

### 5.2. Subsistem Arus & Tegangan — 2× INA226 + 2× Shunt 50A/75mV

#### A. Diagram Koneksi I2C & Koneksi *Kelvin* 4-Kawat

```mermaid
flowchart LR
    subgraph ESP_I2C ["ESP32 I2C Bus (400 kHz)"]
        I_3V["3V3"]
        I_GND["GND"]
        I_SDA["GPIO 21 (SDA)"]
        I_SCL["GPIO 22 (SCL)"]
    end

    subgraph M1 ["Kanal 1 — Alamat 0x40"]
        INA1["INA226 #1<br/>A0=GND, A1=GND<br/>❌ R100 Dilepas"]
        SH1["Shunt #1 (50A/75mV)<br/>Baut Besar: Arus Utama<br/>Sekrup Kecil: Sensing"]
    end

    subgraph M2 ["Kanal 2 — Alamat 0x41"]
        INA2["INA226 #2<br/>A0=3V3, A1=GND<br/>❌ R100 Dilepas"]
        SH2["Shunt #2 (50A/75mV)<br/>Baut Besar: Arus Utama<br/>Sekrup Kecil: Sensing"]
    end

    I_3V & I_GND & I_SDA & I_SCL --> INA1 & INA2
    SH1 -. "Twisted Pair<br/>Sekrup Kecil 1 → IN+<br/>Sekrup Kecil 2 → IN-" .-> INA1
    SH2 -. "Twisted Pair<br/>Sekrup Kecil 1 → IN+<br/>Sekrup Kecil 2 → IN-" .-> INA2
```

#### B. Konfigurasi Alamat I2C (Solder Pad `A0` & `A1` di Belakang PCB INA226)
| Modul | Pad `A0` | Pad `A1` | Alamat I2C (Hex) | Perintah Kode `INA226` |
| :--- | :---: | :---: | :---: | :--- |
| **INA226 #1** | Hubung ke `GND` *(default)* | Hubung ke `GND` *(default)* | **`0x40`** | `INA226 ina1(0x40);` |
| **INA226 #2** | **Solder jumper ke `VS`/`VCC` (3.3V)** | Hubung ke `GND` | **`0x41`** | `INA226 ina2(0x41);` |

#### C. Skema Fisik *Kelvin 4-Wire* & Pemilihan *High-Side* (≤ 36V) vs *Low-Side* (> 36V)

```text
═══════════════════════════════════════════════════════════════════════════
OPSI A — BATERAI ≤ 36V (Misal 12V / 24V) ──► HIGH-SIDE SENSING (DISARANKAN)
═══════════════════════════════════════════════════════════════════════════
                    Sekring 60A        Baut Besar 1             Baut Besar 2
 [Baterai (+)] ═══════[ FUSE ]═══════════(O)──[o]==[ Shunt ]==[o]──(O)═══════► [Beban (+)]
                                               │    1.5 mΩ     │
                                       Twisted │  Sekrup Kecil │ Twisted
                                               ▼               ▼
                                             [IN+]           [IN-] ◄── (Jumper ke VBUS)
                                              └──[ INA226 ]──┘
 [Baterai (-)] ══════════════════════════════════════╤═══════════════════════► [Beban (-)]
                                                     └──► GND ESP32 & GND INA226

═══════════════════════════════════════════════════════════════════════════
OPSI B — BATERAI > 36V (Misal 48V / 60V / 72V) ──► WAJIB LOW-SIDE SENSING!
═══════════════════════════════════════════════════════════════════════════
                    Sekring 60A
 [Baterai (+)] ═══════[ FUSE ]═══════════════════════════════════════════════► [Beban (+)]
     (JANGAN sambung ke VBUS INA226! Baca Vbat lewat Voltage Divider → GPIO 33)

                    Baut Besar 1             Baut Besar 2
 [Baterai (-)] ═════════(O)──[o]==[ Shunt ]==[o]──(O)════════════════════════► [Beban (-)]
          │                   │    1.5 mΩ     │
          │           Twisted │  Sekrup Kecil │ Twisted
          │                   ▼               ▼
          │                 [IN-]           [IN+]   (VBUS disambung ke GND!)
          │                  └──[ INA226 ]──┘
          └──────────────────────► GND ESP32 & GND INA226
```

---

### 5.3. Subsistem Suhu — DS18B20 (1-Wire Digital)

Sensor suhu DS18B20 membutuhkan **1 buah resistor *pull-up* eksternal `4,7 kΩ`** antara jalur `DATA` dan `3V3`. Jangan memakai suplai `5V` agar sinyal *pull-up* tetap aman di `3,3V` bagi `GPIO 16`.

```mermaid
flowchart LR
    ESP_3V["ESP32 3V3"]
    ESP_16["ESP32 GPIO 16<br/>(1-Wire DATA)"]
    ESP_GND["ESP32 GND"]
    RPU["Resistor Pull-Up<br/>4.7 kΩ (1/4W)"]
    DS1["DS18B20 Probe #1<br/>(Casing Baterai)"]
    DS2["DS18B20 Probe #2<br/>(Opsional Paralel<br/>di Pin yang Sama)"]

    ESP_3V --> RPU
    RPU --> NODE((Titik DATA))
    ESP_16 --- NODE
    NODE --> DS1
    NODE -. "Multi-Drop" .-> DS2
    ESP_3V --> DS1
    ESP_GND --> DS1
```

**Kode Warna Kabel Probe DS18B20 *Waterproof* (Cek Spesifikasi Penjual!):**
- **Merah (`VCC`)** $\rightarrow$ `3V3` ESP32
- **Hitam (`GND`)** *(beberapa batch memakai Kuning untuk GND)* $\rightarrow$ `GND` ESP32
- **Kuning atau Hijau (`DATA / DQ`)** $\rightarrow$ `GPIO 16` ESP32 + terhubung ke `3V3` lewat **Resistor `4,7 kΩ`**

---

### 5.4. Subsistem Gas — MQ Series + Pembagi Tegangan (5V → 3,0V)

#### A. Skema Fisik Pembagi Tegangan (*Voltage Divider*)

```text
  [Buck Converter 5.0V] ──► Pin VCC Modul MQ (Heater ~160–180 mA)
  [Star Ground (GND)]   ──► Pin GND Modul MQ

                              R1 = 10 kΩ (1%)
  Pin AO Modul MQ (0–5.0V) ────[═════════]────┬────► ESP32 GPIO 34 (ADC1, 0–3.0V)
                                              │
                                         [═════════]  R2 = 15 kΩ (1%)
                                              │
                                             GND (Star Ground)
```

> **Rumus Rekonstruksi di Firmware ESP32:**
> $$V_{\text{ADC}} = V_{\text{MQ}} \times \frac{15}{10 + 15} = 0.6 \times V_{\text{MQ}} \quad \Longleftrightarrow \quad V_{\text{MQ}} = V_{\text{ADC}} \times 1.6667$$

#### B. Grafik Transfer Pembagi Tegangan (0–5V Input MQ vs 0–3,0V Output ke GPIO 34)

```mermaid
xychart-beta
    title "Kurva Penurunan Tegangan Aman MQ AO (R1=10kΩ, R2=15kΩ)"
    x-axis "Tegangan Asli Output MQ AO (Volt)" [0.0, 1.0, 2.0, 3.0, 4.0, 5.0]
    y-axis "Tegangan Masuk GPIO 34 ESP32 (Volt)" 0 --> 3.5
    line [0.0, 0.6, 1.2, 1.8, 2.4, 3.0]
```
*(Batas aman absolut pin ESP32 adalah `3,3 V`; pada output MQ tertinggi `5,0 V`, tegangan di `GPIO 34` berhenti aman di **`3,0 V`** — tepat di zona paling linear ADC1 ESP32).*

---

### 5.5. Subsistem Kebakaran — *Heat & Smoke Detector* Plafon 12V

Detektor plafon konvensional 4-pin memiliki **2 terminal power (`+12V`, `-GND`)** dan **2 terminal relay pasif (`COM`, `NO`)**.

```mermaid
flowchart LR
    subgraph RAIL12 ["Sisi Daya 12V (Terisolasi)"]
        P12["Adaptor +12V"]
        G12["Adaptor GND 12V"]
        DET_PWR["Terminal Power (+ / -)<br/>Heat & Smoke Detector"]
        P12 & G12 --> DET_PWR
    end

    subgraph RELAY ["Isolasi Galvanik (Saklar Relay Internal)"]
        SW["Kontak Kering / Dry Contact<br/>Normal: Terbuka (Open)<br/>Alarm: Tertutup (Closed)"]
    end

    subgraph RAIL33 ["Sisi Logika ESP32 3.3V"]
        G32["ESP32 GPIO 32<br/>Mode: INPUT_PULLUP"]
        GESP["ESP32 GND"]
    end

    DET_PWR -. "Medan Magnet Koil<br/>(Tanpa Sambungan Listrik 12V)" .-> SW
    SW -- "Pin NO" --> G32
    SW -- "Pin COM" --> GESP
```

**Tabel Logika Pembacaan `GPIO 32` (`INPUT_PULLUP`):**
| Kondisi Fisik Ruang Uji | Status Relay `COM–NO` | Tegangan di `GPIO 32` | `digitalRead(32)` | Status Sistem |
| :--- | :---: | :---: | :---: | :--- |
| Normal (Aman) | Terbuka (*Open*) | `3,3 V` (ditarik *pull-up* internal) | `HIGH (1)` | `SAFE` |
| Asap / Panas Terdeteksi | Tertutup (*Closed*) | `0,0 V` (terhubung ke `GND`) | `LOW (0)` *(≥ 300 ms)* | **`DANGER` (Alarm Penuh)** |

---

### 5.6. Jalur Ekspansi Opsional (Sudah Diamankan)

Pin-pin berikut sengaja disisakan agar jika tim ingin menambahkan fitur keamanan aktif atau pencatatan lokal, tidak perlu membongkar *wiring* utama:

| Fitur Ekspansi | Pin ESP32 | Cara Sambung Ringkas |
| :--- | :---: | :--- |
| **Pemutus Arus Darurat** (SSR-100DD / Modul Relay Driver Koil 12V Kontaktor DC) | **`GPIO 17`** | `GPIO 17` → Input trigger SSR-100DD (`3–32V DC`) atau modul driver MOSFET/relay 12V. **Wajib seri dengan tombol fisik Emergency Stop (NC)!** |
| **Sensor Tegangan Baterai > 36V** (jika pack 48V/60V/72V) | **`GPIO 33`** (ADC1) | Pembagi tegangan rasio tinggi (misal $R_1 = 100\text{ k}\Omega$, $R_2 = 3,3\text{ k}\Omega$ untuk hingga 90V) + Dioda Zener `3,3V` paralel ke `GND`. |
| **Modul MicroSD Backup CSV** | **`GPIO 5`** (`CS`) | Berbagi `GPIO 18 (SCK)`, `GPIO 19 (MISO)`, `GPIO 23 (MOSI)` di bus VSPI. |

---

## 6. Master Netlist Table (Daftar Kabel Pin-ke-Pin)

Gunakan tabel *netlist* ini sebagai panduan langsung saat menyolder atau memasang konektor. Setiap baris merepresentasikan satu koneksi listrik yang harus terpasang.

| Wire ID | Dari (Sumber) | Ke (Tujuan) | Level Tegangan | Warna Kabel | Jenis Kabel / Catatan |
| :---: | :--- | :--- | :---: | :--- | :--- |
| `W01` | Adaptor 12V (`+`) | Input Buck (`IN+`) & Smoke (`+`) | `12V DC` | Merah Tua | AWG 18–20 |
| `W02` | Adaptor 12V (`-`) | Input Buck (`IN-`) & Smoke (`-`) | `0V (12V)` | Hitam | AWG 18–20 |
| `W03` | Output Buck (`5V+`) | ESP32 `VIN` & MQ `VCC` | `5.0V DC` | Oranye | AWG 20 (cek 5,00V dulu dengan multimeter!) |
| `W04` | Output Buck (`GND`) | **Star Ground Bus** (ESP32, MQ, semua sensor, Negatif Baterai) | `0V (GND)` | Hitam | AWG 20 ke terminal blok GND pusat |
| `W05` | ESP32 `3V3` | `VCC` 4× ADXL345, `VCC` 2× INA226, `VCC` DS18B20, ujung `R_pullup` 4,7kΩ | `3.3V DC` | Kuning | AWG 22–24 |
| `W06` | ESP32 `GPIO 18` | `SCL` pada ADXL345 #1, #2, #3, #4 | `3.3V SPI` | Biru | *Twisted* / *Shielded* AWG 24 (SPI SCK) |
| `W07` | ESP32 `GPIO 19` | `SDO` pada ADXL345 #1, #2, #3, #4 | `3.3V SPI` | Ungu | *Twisted* / *Shielded* AWG 24 (SPI MISO) |
| `W08` | ESP32 `GPIO 23` | `SDA` pada ADXL345 #1, #2, #3, #4 | `3.3V SPI` | Hijau | *Twisted* / *Shielded* AWG 24 (SPI MOSI) |
| `W09` | ESP32 `GPIO 25` | `CS` pada ADXL345 #1 (Meja *Shaker*) | `3.3V Logic` | Putih | Kabel independen #1 |
| `W10` | ESP32 `GPIO 26` | `CS` pada ADXL345 #2 (Baterai Titik A) | `3.3V Logic` | Abu-abu | Kabel independen #2 |
| `W11` | ESP32 `GPIO 27` | `CS` pada ADXL345 #3 (Baterai Titik B) | `3.3V Logic` | Cokelat | Kabel independen #3 |
| `W12` | ESP32 `GPIO 14` | `CS` pada ADXL345 #4 (Baterai Titik C) | `3.3V Logic` | Merah Muda | Kabel independen #4 |
| `W13` | ESP32 `GPIO 21` | `SDA` pada INA226 #1 (`0x40`) & #2 (`0x41`) | `3.3V I2C` | Hijau | Kabel pendek di dalam *Control Box* |
| `W14` | ESP32 `GPIO 22` | `SCL` pada INA226 #1 (`0x40`) & #2 (`0x41`) | `3.3V I2C` | Biru | Kabel pendek di dalam *Control Box* |
| `W15` | Sekrup Kecil Shunt #1 | `IN+` & `IN-` pada INA226 #1 (`R100` lepas) | `0–75 mV diff` | *Twisted Pair* | Dipilin rapat, jangan dari baut besar! |
| `W16` | Sekrup Kecil Shunt #2 | `IN+` & `IN-` pada INA226 #2 (`R100` lepas) | `0–75 mV diff` | *Twisted Pair* | Dipilin rapat, jangan dari baut besar! |
| `W17` | ESP32 `GPIO 16` | `DATA` DS18B20 + ujung bawah `R_pullup` 4,7kΩ | `3.3V 1-Wire` | Kuning/Putih | Probe *stainless* diikat ke casing baterai |
| `W18` | MQ `AO` → `R1(10kΩ)` | ESP32 `GPIO 34` + `R2(15kΩ)` → `GND` | `0–3.0V ADC` | Putih | **Wajib lewat Voltage Divider!** |
| `W19` | MQ `DO` → `R1(10kΩ)` *(ops.)* | ESP32 `GPIO 35` + `R2(15kΩ)` → `GND` | `0/3.0V` | Abu-abu | Opsional (lewat divider terpisah) |
| `W20` | *Heat & Smoke* `NO` | ESP32 `GPIO 32` (`INPUT_PULLUP`) | `3.3V / 0V` | Putih | **Pastikan *dry contact* 0V dulu!** |
| `W21` | *Heat & Smoke* `COM` | ESP32 `GND` (*Star Ground*) | `0V` | Hitam | Pasangan *dry contact* |

---

## 7. Tata Letak Fisik: Zona Bergetar vs Zona Statis

Kesalahan paling umum pada proyek *vibration testing* adalah meletakkan ESP32 atau modul catu daya di atas meja *shaker*. Pisahkan rangkaian menjadi **3 Zona Fisik**:

```mermaid
flowchart LR
    subgraph Z1 ["🫨 ZONA 1: MEJA SHAKER (BERGETAR)"]
        B["Baterai EV Uji"]
        Z1A["ADXL345 #1 (Meja Shaker)<br/>ADXL345 #2, #3, #4 (Casing Baterai)"]
        Z1T["Probe DS18B20<br/>(Thermal Pad + Lakban Kapton)"]
    end

    subgraph Z2 ["🌫️ ZONA 2: KERANGKA ATAS STATIS (DI ATAS BATERAI)"]
        Z2M["Sensor Gas MQ<br/>(Posisi dekat lubang ventilasi baterai)"]
        Z2S["Heat & Smoke Detector Plafon<br/>(Tepat di atas area uji, bebas getar)"]
    end

    subgraph Z3 ["📦 ZONA 3: CONTROL BOX STATIS (DI LUAR SHAKER)"]
        Z3E["ESP32 + PCB Perfboard + Voltage Divider"]
        Z3I["2× INA226 + 2× Shunt 50A/75mV + Sekring 60A"]
        Z3P["Adaptor 12V + Buck Converter 5V"]
    end

    Z1 -- "Kabel Fleksibel + Loop Strain Relief<br/>(JST-XH / Kabel Shielded)" --> Z3
    Z2 -- "Kabel Statis Rapi" --> Z3
```

**Tips Mekanis Agar Kabel Tidak Putus Saat Pengujian:**
1. **Beri *Service Loop* (Lengkungan Kabel):** Kabel dari 4× ADXL345 dan DS18B20 menuju *Control Box* jangan ditarik tegang; beri lengkungan longgar berbentuk huruf `U` atau `S` agar getaran terserap secara lentur tanpa mematahkan sambungan solder.
2. **Ikat dengan *Cable Tie* (*Strain Relief*):** Ikat kabel beberapa sentimeter sebelum masuk ke PCB ADXL345 menggunakan *zip-tie* pada bodi baterai, sehingga guncangan kabel tidak langsung menarik pin solder.
3. **Orientasi Sumbu Seragam:** Pastikan tanda panah sumbu `+X` dan `+Y` yang tercetak di keempat papan GY-291 ADXL345 **menghadap arah yang sama persis** agar perbandingan grafik $a_x, a_y, a_z$ antar titik valid.

---

## 8. Checklist Perakitan & Uji Multimeter Interaktif

Klik setiap tahap di bawah ini di GitHub untuk membuka panduan pengujian bertahap (*step-by-step bring-up*) sebelum menyalakan seluruh sistem bersamaan:

<details>
<summary><b>Tahap 1 — Uji Catu Daya & Proteksi (ESP32 BELUM Dipasang!)</b></summary>

- [ ] Putar trimpot Buck Converter 12V → 5V menggunakan multimeter hingga output tepat **`5,00 V ± 0,05 V`** sebelum dihubungkan ke ESP32 dan MQ.
- [ ] Sambungkan Adaptor 12V ke *Heat & Smoke Detector*, lalu ukur terminal `NO` dan `COM` dengan multimeter (mode **DCV**): pastikan terbaca **`0,00 V`** baik saat normal maupun saat tombol *TEST* ditekan.
- [ ] Ukur terminal `NO` dan `COM` dengan multimeter (mode **Continuity / Buzzer**): saat normal tidak berbunyi (*OL*), saat tombol *TEST* ditekan berbunyi (*short* mendekati `0 Ω`).
- [ ] Uji rangkaian pembagi tegangan MQ dengan memberi input `5,00 V` ke `R1 (10 kΩ)` dan ukur titik tengahnya ke `GND`: pastikan terbaca **`3,00 V ± 0,1 V`**.
- [ ] Pastikan resistor SMD **`R100`** pada **kedua modul INA226** sudah dilepas bersih (ukur resistansi antara `IN+` dan `IN-` pada papan INA226 tanpa shunt: harus bernilai besar / bukan `0,1 Ω`).

</details>

<details>
<summary><b>Tahap 2 — Uji ESP32 + 4× ADXL345 (Bus SPI 4-Wire)</b></summary>

- [ ] Pasang hanya ESP32 dan **ADXL345 #1 (`GPIO 25`)** terlebih dahulu. Jalankan kode cek register `DEVID (0x00)` — pastikan kembali nilai **`0xE5`**.
- [ ] Tambahkan ADXL345 #2 (`GPIO 26`), #3 (`GPIO 27`), dan #4 (`GPIO 14`) satu per satu. Verifikasi keempatnya mengembalikan `0xE5`.
- [ ] Letakkan keempat sensor datar di atas meja diam: pastikan sumbu `Z` membaca mendekati **`+1.00 g`** (atau `-1.00 g` jika terbalik) dan sumbu `X, Y` mendekati `0.00 g`.
- [ ] Ketuk salah satu sensor saja (misal #2) dan pastikan hanya grafik sensor #2 yang melonjak (verifikasi tidak ada pin `CS` tertukar).

</details>

<details>
<summary><b>Tahap 3 — Uji 2× INA226 + 2× Shunt 50A/75mV (Bus I2C)</b></summary>

- [ ] Jalankan *I2C Scanner* pada `GPIO 21 (SDA)` dan `GPIO 22 (SCL)` — pastikan muncul tepat 2 alamat: **`0x40`** dan **`0x41`**.
- [ ] Hubungkan kedua shunt lewat kabel *twisted pair* dari sekrup kecil. Uji kondisi tanpa beban (`0 A`): catat nilai *zero-offset* jika ada.
- [ ] Uji dengan beban arus terkendali (misal lampu halogen / beban DC 2–5 A) dan bandingkan dengan *clamp meter* DC: pastikan tanda arus (`+`/`-`) benar dan error di bawah `2%`.

</details>

<details>
<summary><b>Tahap 4 — Uji DS18B20, MQ Gas, & Heat/Smoke Detector</b></summary>

- [ ] Baca suhu ruang pada DS18B20 (`GPIO 16`): pastikan terbaca realistis (`~26–32°C`), bukan `-127°C` (tanda kabel/pull-up 4,7 kΩ putus) atau `85°C` terus-menerus (tanda waktu konversi kurang). Pegang ujung probe dengan jari dan pastikan suhu naik perlahan.
- [ ] Nyalakan sensor MQ selama 3–5 menit (*preheat*), catat tegangan `mq_v` di udara bersih, lalu dekatkan sumber uap alkohol/korek gas (tanpa api) dan pastikan nilai `mq_v` melonjak naik lalu turun kembali.
- [ ] Tekan tombol *TEST* pada *Heat & Smoke Detector*: pastikan `GPIO 32` berubah dari `HIGH` ke `LOW` dan status aplikasi Android langsung berubah menjadi **`DANGER`**.

</details>
