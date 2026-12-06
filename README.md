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
| 2 | **Modul
