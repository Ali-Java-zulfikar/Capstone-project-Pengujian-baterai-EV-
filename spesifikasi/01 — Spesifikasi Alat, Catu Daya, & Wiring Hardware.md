# 01 — Spesifikasi Alat, Catu Daya, & Wiring Hardware

Dokumen ini menjadi referensi tunggal (*single source of truth*) terkait seluruh spesifikasi perangkat keras, pembagian daya, pengkondisian sinyal, dan pemetaan pin ESP32 untuk proyek **EV Battery Vibration & Safety DAQ System**.

---

## 1. Daftar Komponen & Spesifikasi Teknis

### A. Mikrokontroler & Sensor Utama
| Komponen | Model / Tipe | Jumlah | Antarmuka | Tegangan Kerja | Catatan Spesifikasi Kritis |
| :--- | :--- | :-: | :--- | :--- | :--- |
| **Mikrokontroler** | ESP32 DevKit (30/38-pin) | 1 | SPI, I2C, ADC1, GPIO, Wi-Fi | Input `VIN` 5V; Logika 3.3V | **Pin GPIO tidak toleran 5V**; ADC2 nonaktif saat Wi-Fi menyala |
| **Akselerometer** | ADXL345 (Modul GY-291, 8-pin) | 3 | **SPI 4-Wire** (SPI Mode 3) | 3.3V (dari pin `3V3` ESP32) | 3-Axis, rentang ±16g, full-res 13-bit (~4 mg/LSB), Register `DEVID` = `0xE5` |
| **Sensor Arus & Tegangan** | INA226 (Modul Bi-directional) | 2 | **I2C** (`0x40` & `0x41`) | `VCC` 3.3V; Bus 0–36V max | 16-bit ADC; rentang diferensial shunt ±81.92 mV; **resistor `R100` bawaan WAJIB dilepas** |
| **Resistor Shunt Eksternal** | FL-2 DC Shunt 50A / 75mV | 2 | 4-Wire *Kelvin Connection* | Drop 75 mV @ 50 A | $R_{\text{shunt}} = 0.0015\,\Omega$ ($1.5\text{ m}\Omega$), kelas akurasi 0.5, $I_{\max}$ pada INA226 ≈ 54.61 A |
| **Sensor Gas** | MQ Series (Modul 4-pin) | 1 | Analog (`AO`) + Digital (`DO`) | **5.0V** (*heater* ~150–180 mA) | Output `AO` 0–5V **WAJIB lewat *voltage divider*** sebelum masuk ESP32 |
| **Detektor Panas & Asap** | *Heat & Smoke Detector* Plafon (4-pin) | 1 | Relay *Dry Contact* (`COM`, `NO`) | **12V DC** | Verifikasi 0V pada terminal output dengan multimeter sebelum sambung ke ESP32 |

### B. Komponen Catu Daya, Pengkondisian Sinyal, & Mekanis
| Komponen | Spesifikasi | Jumlah | Fungsi |
| :--- | :--- | :-: | :--- |
| **Power Supply Utama** | Adaptor 12V DC (min. 2A–3A) | 1 | Menyuplai *Heat & Smoke Detector* dan input *Buck Converter* |
| **Step-Down Buck Converter** | Input 12V → Output teregulasi 5.0V (min. 2A–3A) | 1 | Menyuplai `VIN` ESP32 dan `VCC` sensor gas MQ secara stabil |
| **Resistor Pembagi Tegangan (MQ)** | $R_1 = 10\text{ k}\Omega$, $R_2 = 15\text{ k}\Omega$ (1/4W, 1%) | 1–2 pasang | Menurunkan sinyal 0–5V dari MQ menjadi 0–3.0V untuk ADC ESP32 |
| **Sekring (*Fuse*) & *Holder* DC** | Sesuai arus maksimum pengujian baterai | 2 set | Proteksi arus hubung singkat pada jalur daya baterai |
| **Kabel Arus Utama** | Serabut tebal 6–10 mm² + skun *ring* + *spring washer* | Secukupnya | Jalur arus baterai ke baut besar shunt (anti-kendor saat diguncang) |
| **Kabel Sinyal** | *Twisted pair* AWG 22–24 / kabel berpelindung (*shielded*) | Secukupnya | Jalur SPI ADXL345 & jalur *sensing* shunt `IN+`/`IN-` (anti-*noise* motor *shaker*) |
| **Konektor** | JST-XH / Terminal Block / PCB tersolder | Secukupnya | **Dilarang pakai kabel *jumper* longgar** pada area yang bergetar |

---

## 2. Arsitektur Catu Daya (*Power Distribution*)

```text
[Adaptor 12V DC (2A-3A)]
   ├──► (+12V / GND) ──► Heat & Smoke Detector Plafon (Power Rail Terpisah)
   └──► (+12V / GND) ──► Buck Converter 12V ke 5.0V (min. 2A)
                            ├──► (5V / GND) ──► Sensor Gas MQ (VCC / GND)
                            └──► (5V / GND) ──► ESP32 DevKit (Pin VIN / GND)
                                                   └──► Pin 3V3 ESP32 (<10 mA total)
                                                           ├──► 3x ADXL345 (VCC)
                                                           └──► 2x INA226 (VCC)
```

**Aturan Grounding:**
- Gabungkan `GND` dari Buck Converter 5V, ESP32, MQ, 3× ADXL345, 2× INA226, dan terminal negatif (`-`) baterai uji pada satu titik (*star ground*).
- Jalur power `GND` 12V milik *Heat & Smoke Detector* dibiarkan terpisah jika output relay-nya murni *dry contact*.

---

## 3. Tabel Pemetaan Pin ESP32 (*Fixed Pinout*)

> **Catatan untuk Agent:** Jangan mengubah pemetaan pin di bawah ini pada kode firmware tanpa instruksi eksplisit dari pengguna.

| Subsistem | Komponen | Pin Modul | Pin ESP32 | Mode / Konfigurasi |
| :--- | :--- | :--- | :--- | :--- |
| **Bus SPI (VSPI)** | 3× ADXL345 (paralel) | `SCL` (SCK) | `GPIO 18` | SPI Clock (1–2 MHz, Mode 3) |
| **Bus SPI (VSPI)** | 3× ADXL345 (paralel) | `SDO` (MISO) | `GPIO 19` | SPI MISO |
| **Bus SPI (VSPI)** | 3× ADXL345 (paralel) | `SDA` (MOSI) | `GPIO 23` | SPI MOSI |
| **SPI Chip Select** | ADXL345 #1 (Meja *Shaker*) | `CS` | `GPIO 25` | `OUTPUT`, Active LOW |
| **SPI Chip Select** | ADXL345 #2 (Baterai Titik A) | `CS` | `GPIO 26` | `OUTPUT`, Active LOW |
| **SPI Chip Select** | ADXL345 #3 (Baterai Titik B) | `CS` | `GPIO 27` | `OUTPUT`, Active LOW |
| **Bus I2C** | 2× INA226 (paralel) | `SDA` | `GPIO 21` | I2C SDA (400 kHz) |
| **Bus I2C** | 2× INA226 (paralel) | `SCL` | `GPIO 22` | I2C SCL (400 kHz) |
| **Analog Safety** | Sensor Gas MQ | `AO` (via *divider*) | `GPIO 34` | `INPUT` (ADC1_CH6, Input-Only) |
| **Digital Safety** | Sensor Gas MQ *(opsional)* | `DO` (via *divider*) | `GPIO 35` | `INPUT` (Input-Only) |
| **Digital Safety** | *Heat & Smoke Detector* | `NO` (`COM` → `GND`) | `GPIO 32` | `INPUT_PULLUP` (Active LOW) |
| **Cadangan** | Tegangan Baterai *(jika >36V)* | *Voltage Divider* | `GPIO 33` | `INPUT` (ADC1_CH5) |
| **Cadangan** | MicroSD Card *(opsional)* | `CS` (VSPI) | `GPIO 5` | `OUTPUT`, Active LOW |

---

## 4. Aturan Pengkabelan Kritis & Proteksi

### A. Pengalamatan I2C untuk 2× INA226
- **INA226 #1:** Pad `A0 → GND`, `A1 → GND` ➔ Alamat **`0x40`**
- **INA226 #2:** Pad `A0 → VCC (3.3V)`, `A1 → GND` ➔ Alamat **`0x41`**

### B. Modifikasi & Koneksi *Kelvin* Shunt 50A/75mV
1. **Lepas (*desolder*) resistor `R100` (0.1 Ω)** pada kedua papan INA226 sebelum digunakan.
2. **Baut Besar Shunt:** Khusus kabel arus utama baterai (6–10 mm²).
3. **Sekrup Kecil Shunt:** Khusus kabel *sensing* tipis yang dipilin rapat (*twisted pair*) menuju `IN+` dan `IN-` INA226.
4. **Batas Tegangan Common-Mode INA226 (0–36V):**
   - Jika tegangan baterai **≤ 36V**: pasang shunt di sisi **Positif (*High-Side*)**, sambungkan `VBUS` ke sisi positif baterai.
   - Jika tegangan baterai **> 36V** (48V/60V/72V): pasang shunt di sisi **Negatif (*Low-Side*)**, sambungkan `VBUS` ke `GND` (jangan ke positif baterai!), dan baca tegangan baterai lewat *voltage divider* ke `GPIO 33`.

### C. Rangkaian Pembagi Tegangan Sensor MQ
$$V_{\text{out}} = V_{\text{MQ}} \times \frac{R_2}{R_1 + R_2} = 5.0\text{ V} \times \frac{15\text{ k}\Omega}{10\text{ k}\Omega + 15\text{ k}\Omega} = 3.0\text{ V}$$
- `MQ AO` ──▶ `R1 (10 kΩ)` ──▶ titik cabang ke **`GPIO 34`** dan `R2 (15 kΩ)` ──▶ `GND`.


