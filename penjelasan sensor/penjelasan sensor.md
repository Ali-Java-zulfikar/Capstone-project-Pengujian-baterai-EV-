# 05 — Eksplorasi Mendalam Sensor: Fungsi, Prinsip Kerja Fisika, & Kontribusi pada Sistem DAQ Uji Getar Baterai EV

Sebuah baterai kendaraan listrik (*Electric Vehicle*) pada hakikatnya adalah **reaktor elektrokimia padat energi** yang diletakkan di dalam lingkungan mekanis paling keras: getaran jalanan yang kontinu, guncangan mendadak, dan fluktuasi beban arus tinggi. Ketika baterai diuji di atas mesin *shaker*, kegagalan hampir tidak pernah muncul secara tiba-tiba dalam satu detik; ia selalu berkembang melalui **rantai kausalitas lintas-domain fisika**:

> **Stres Mekanik (Getaran)** $\longrightarrow$ **Degradasi Elektrikal (Koneksi & Resistansi)** $\longrightarrow$ **Anomali Termal (Panas Joule)** $\longrightarrow$ **Kebocoran Kimia (*Off-Gassing*)** $\longrightarrow$ **Kegagalan Kritis (*Thermal Runaway* & Api)**

Untuk menangkap seluruh spektrum fenomena tersebut secara utuh, sistem *Data Acquisition* (DAQ) berbasis ESP32 ini dirancang menyerupai **sistem saraf multi-indera** yang menggabungkan **5 jenis sensor (total 9 unit sensor aktif + 2 resistor shunt presisi)**. Dokumen ini membedah secara mendalam bagaimana setiap sensor bekerja dari tingkat fisika paling dasar hingga peran strategisnya dalam keberhasilan proyek *capstone*.

---

## Peta Besar Konfigurasi Sensor Proyek

| No | Sensor | Jumlah | Domain Fisika | Antarmuka & Pin ESP32 | Peran Analogi dalam Sistem |
| :-: | :--- | :-: | :--- | :--- | :--- |
| 1 | **ADXL345** (8-Pin MEMS) | **4 unit** | Mekanik (Percepatan 3-Sumbu) | SPI 4-Wire (`GPIO 18/19/23`, `CS`: `25/26/27/14`) | Indera keseimbangan & peraba getaran |
| 2 | **INA226 + Shunt 50A/75mV** | **2 unit** *(+2 shunt)* | Elektrikal (Arus, Tegangan, Daya) | I2C 400 kHz (`GPIO 21/22`, Addr `0x40` & `0x41`) | Monitor detak jantung & aliran daya |
| 3 | **DS18B20** (Digital Probe) | **1 unit** *(ekspansibel)* | Termal (Temperatur Permukaan) | 1-Wire (`GPIO 16` + *pull-up* 4,7 kΩ ke `3V3`) | Termometer presisi gejala demam sel |
| 4 | **MQ Series** (4-Pin Gas) | **1 unit** | Kimia (Gas Mudah Terbakar / VOC) | ADC1 (`GPIO 34` via *divider* 10 kΩ + 15 kΩ) | Indera penciuman kebocoran elektrolit |
| 5 | ***Heat & Smoke Detector*** | **1 unit** | Optik & Termal (Asap & Panas) | Digital *Dry Contact* (`GPIO 32`, `INPUT_PULLUP`) | Garda alarm terakhir anti-kebakaran |

---

## 1. Sensor Akselerometer ADXL345 (4 Unit) — Penjaga Domain Mekanik

### 1.1. Identitas & Konfigurasi
ADXL345 (umumnya dalam modul 8-pin **GY-291**) adalah akselerometer digital 3-sumbu (*tri-axial*) berbasis teknologi **MEMS** (*Micro-Electro-Mechanical Systems*) dengan rentang ukur hingga **$\pm 16g$** dan resolusi penuh **13-bit**. Dalam proyek ini, **4 unit ADXL345** dioperasikan serentak pada jalur **SPI 4-Wire (SPI Mode 3)** menggunakan bus bersama (`SCK`, `MOSI`, `MISO`) dan 4 pin *Chip Select* terpisah (`GPIO 25, 26, 27, 14`).

### 1.2. Fungsi dalam Sistem
1. **Mengukur percepatan getaran dinamis** pada tiga sumbu ortogonal sekaligus ($a_x, a_y, a_z$) di **4 titik fisik berbeda** pada sistem *shaker* dan kemasan baterai.
2. **Menangkap profil getaran input sekaligus respons struktur baterai** secara sinkron dalam domain waktu (*time-domain*), yang nantinya dapat diolah menjadi magnitudo getaran total, nilai *Root Mean Square* (RMS), maupun spektrum frekuensi (FFT) di MATLAB/Python.
3. **Menjadi referensi sinkronisasi waktu (*master sampling clock*)** bagi sistem DAQ, karena getaran merupakan sinyal dengan dinamika tercepat dibanding suhu, arus, maupun gas.

### 1.3. Prinsip Kerja Mendalam (*First-Principles*)

Bagaimana sebuah chip silikon seukuran beberapa milimeter bisa "merasakan" guncangan mesin *shaker* tanpa jarum atau bandul raksasa? Jawabannya terletak pada gabungan **mekanika klasik Newton-Hooke** dan **elektrostatika kapasitor mikro**:

#### A. Struktur Mekanik Mikro (Massa Uji & Pegas Silikon)
Di dalam kemasan chip ADXL345, diukir struktur mikroskopik dari silikon polikristalin berupa sebuah massa melayang bernama ***proof mass*** ($m$) yang digantung oleh pegas-pegas mikro fleksibel dengan konstanta pegas $k$.
Ketika meja *shaker* menghentak kemasan baterai dengan percepatan $a$, sifat inersia membuat *proof mass* tertinggal sejenak sehingga terjadi simpangan relatif sejauh $x$. Pada kondisi kesetimbangan sesaat, gaya inersia sebanding dengan gaya pemulih pegas (Hukum II Newton & Hukum Hooke):

$$F_{\text{inersia}} = F_{\text{pegas}} \implies m \cdot a = k \cdot x \implies x = \left(\frac{m}{k}\right) a$$

Artinya, **pengukuran percepatan getaran direduksi menjadi pengukuran perpindahan mikroskopik $x$** yang besarnya hanya dalam orde nanometer hingga pikometer.

#### B. Transduksi Kapasitif Diferensial (*Differential Capacitive Sensing*)
Dari sisi *proof mass* menjulur puluhan "jari-jari" silikon konduktif (*moving plates*) yang terselip di antara jari-jari pelat tetap (*fixed plates*) yang menempel pada substrat chip. Susunan ini membentuk dua kapasitor sejajar $C_1$ dan $C_2$ dengan jarak awal $d_0$:

$$C_1 = \frac{\varepsilon A}{d_0 - x}, \qquad C_2 = \frac{\varepsilon A}{d_0 + x}$$

- **Saat diam ($x = 0$):** Jarak kedua sisi identik, sehingga $C_1 = C_2$ dan selisih kapasitansi $\Delta C = C_1 - C_2 = 0$.
- **Saat diguncang ($x \neq 0$):** Salah satu celah menyempit ($C_1$ naik) sementara celah lawannya melebar ($C_2$ turun). Selisih kapasitansi diferensial $\Delta C$ berbanding lurus dengan simpangan $x$, dan otomatis saling menghilangkan gangguan suhu atau *noise* eksternal yang mengenai kedua pelat secara bersamaan.

#### C. Demodulasi, ADC 13-Bit, & Mengapa Wajib SPI 4-Wire
Perubahan kapasitansi mikro tersebut berada di orde **attofarad ($10^{-18}\text{ F}$)**—terlalu kecil untuk dibaca langsung. Sirkuit internal ADXL345 mengumpankan sinyal gelombang kotak berfrekuensi tinggi dengan fasa berlawanan ($180^\circ$) ke pelat tetap. Ketidakseimbangan kapasitansi menghasilkan sinyal AC kecil yang amplitudonya proporsional terhadap percepatan, kemudian diekstrak oleh **demodulator sinkron** (sehingga arah getaran $+$ atau $-$ diketahui), disaring *low-pass filter*, dan dikonversi oleh **ADC internal**.

Pada mode ***Full-Resolution* 13-bit ($\pm 16g$)**, sensitivitas ADXL345 dijaga konstan pada **$3.9\text{ mg/LSB}$** (sering dibulatkan $4\text{ mg/LSB}$). Data tiga sumbu disimpan dalam 6 byte berurutan (register `0x32` sampai `0x37`). Dengan menggunakan **SPI 4-Wire** pada kecepatan 2 MHz (bukan I2C):
- Keempat sensor bebas konflik alamat tanpa memerlukan modul *multiplexer* tambahan (I2C ADXL345 hanya punya 2 alamat: `0x53` dan `0x1D`).
- Pembacaan 6 byte secara *burst read* per sensor hanya memakan waktu puluhan mikrodetik, sehingga *sampling rate* 50–200 Hz untuk 4 sensor sekaligus dapat dijaga ketat agar mematuhi **Teorema Sampling Nyquist-Shannon** ($f_s > 2 f_{\max}$, dan secara praktis di instrumentasi $f_s \ge 5\text{--}10 \times f_{\text{shaker}}$) tanpa mengalami distorsi *aliasing*.

### 1.4. Kontribusi Kritis pada Proyek Capstone
Memiliki **4 akselerometer** mengubah proyek ini dari sekadar "pengukur guncangan biasa" menjadi **alat analisis dinamika struktur baterai** yang sangat kuat saat sidang:

1. **Perhitungan Transmisibilitas Getaran ($T$):** Dengan meletakkan **ADXL345 #1 di meja *shaker*** (input $a_{\text{in}}$) dan **ADXL345 #2, #3, #4 di tiga titik berbeda pada *casing* baterai** (output $a_{\text{out}}$), kamu dapat menghitung rasio transmisibilitas:
   $$T = \frac{a_{\text{RMS, baterai}}}{a_{\text{RMS, shaker}}}$$
   - Jika $T < 1$: dudukan/*mounting* baterai meredam getaran dengan baik.
   - Jika $T > 1$: terjadi **amplifikasi/resonansi mekanis**—artinya frekuensi *shaker* mendekati frekuensi alami (*natural frequency*) kemasan baterai, kondisi paling berbahaya yang mempercepat keretakan las titik (*spot-weld*) antar sel!
2. **Deteksi Mode Gerak Asimetris (*Rocking / Torsional Mode*):** Dengan 3 titik di baterai (misal sudut kiri, tengah, dan sudut kanan/atas), jika salah satu baut pengikat baterai ke meja *shaker* mulai kendor di tengah pengujian, salah satu sensor akan langsung menunjukkan lonjakan amplitudo dan beda fasa dibanding dua sensor lainnya.
3. **Kalibrasi Nol (*Tare*) & Magnitudo Total:** Melalui eliminasi gravitasi statis $1g$ dan kalkulasi vektor $a_{\text{mag}} = \sqrt{a_x^2 + a_y^2 + a_z^2}$, hasil pengujian tetap valid meskipun orientasi pemasangan *shaker* memiliki sedikit kemiringan.

---

## 2. Sensor Arus & Tegangan INA226 + Resistor Shunt 50A/75mV (2 Unit) — Penjaga Domain Elektrikal

### 2.1. Identitas & Konfigurasi
**INA226** adalah IC pemantau daya, arus *bi-directional*, dan tegangan bus berbasis **ADC Delta-Sigma 16-bit** dengan antarmuka **I2C**. Proyek ini menggunakan **2 unit INA226** (alamat `0x40` dan `0x41` pada `GPIO 21/22`) yang masing-masing resistor bawaannya (`R100` / $0.1\,\Omega$) telah dilepas dan dihubungkan ke **2 unit resistor shunt eksternal FL-2 50A / 75mV** ($R_{\text{shunt}} = 1.5\text{ m}\Omega$).

### 2.2. Fungsi dalam Sistem
1. **Mengukur arus DC besar hingga 50A** pada dua jalur/kanal baterai secara presisi dan dua arah (mampu membedakan arus keluar/*discharging* bernilai positif dan arus masuk/*charging* bernilai negatif).
2. **Mengukur tegangan bus ($V_{\text{bus}}$)** (untuk sistem $\le 36\text{V}$) dan menghitung **daya sesaat ($P = V \times I$)** secara internal di dalam chip.
3. **Merekam kestabilan kelistrikan baterai secara sinkron dengan getaran**, guna melihat apakah guncangan mekanis memengaruhi kontinuitas aliran listrik baterai.

### 2.3. Prinsip Kerja Mendalam (*First-Principles*)

#### A. Konversi Arus ke Tegangan Mikro via Shunt Manganin
Mikrokontroler dan ADC tidak pernah bisa "menghitung elektron" secara langsung—mereka hanya bisa mengukur **tegangan**. Di sinilah resistor shunt 50A/75mV bekerja berdasarkan **Hukum Ohm**:

$$V_{\text{shunt}} = I \cdot R_{\text{shunt}}, \qquad R_{\text{shunt}} = \frac{75\text{ mV}}{50\text{ A}} = 0.0015\,\Omega = 1.5\text{ m}\Omega$$

Mengapa resistor shunt FL-2 dibuat dari paduan logam khusus seperti **Manganin** (tembaga-mangan-nikel) dan bukan kawat tembaga biasa? Karena tembaga memiliki koefisien suhu resistansi (*Temperature Coefficient of Resistance* / TCR) yang besar ($\approx 3900\text{ ppm/}^\circ\text{C}$): saat panas oleh arus 50A, resistansinya naik dan pembacaan arus meleset. Sebaliknya, Manganin memiliki TCR mendekati nol ($\approx 10\text{--}15\text{ ppm/}^\circ\text{C}$), sehingga nilai $1.5\text{ m}\Omega$ tetap stabil meskipun arus 50A melepaskan daya panas $P = I^2 R = 3.75\text{ W}$ pada batang shunt.

#### B. Mengapa Wajib *Kelvin 4-Wire Connection*?
Pada arus 50A, resistansi kontak kecil sebesar **$1\text{ m}\Omega$ saja** pada baut kabel utama sudah menghasilkan tegangan parasit sebesar $50\text{ mV}$—hampir setara dengan tegangan sinyal shunt itu sendiri (error $>60\%$)!
Dengan **koneksi Kelvin 4-kawat**, jalur arus besar (*force*) dipasang di **2 baut besar luar**, sedangkan kabel *sensing* `IN+` dan `IN-` yang dipilin rapat (*twisted pair*) disambungkan ke **2 sekrup kecil di sisi dalam**. Karena impedansi input INA226 sangat tinggi (arus yang masuk ke pin `IN+`/`IN-` hanya dalam orde mikroampere), tidak ada jatuh tegangan pada kabel tipis *sensing*, sehingga INA226 mengukur **tegangan murni di antara dua titik kalibrasi batang shunt**.

#### C. Arsitektur Internal INA226: ADC Delta-Sigma 16-Bit & *Zero-Drift*
Tegangan pada shunt 50A/75mV sangat halus: pada arus $1\text{ A}$, tegangannya hanya $1.5\text{ mV}$, dan pada $10\text{ mA}$, hanya $15\,\mu\text{V}$. Sensor Hall murah (seperti ACS712) akan tenggelam oleh *noise* elektromagnetik motor *shaker* pada skala sekecil ini. INA226 unggul telak karena:
- **Rentang Diferensial $\pm 81.92\text{ mV}$ & Resolusi $2.5\,\mu\text{V/LSB}$:** Pasangan shunt 50A/75mV memanfaatkan **91,5%** rentang penuh ADC tanpa saturasi, dengan arus maksimum sebelum *clipping*:
  $$I_{\max} = \frac{81.92\text{ mV}}{1.5\text{ m}\Omega} \approx 54.61\text{ A}$$
  serta resolusi arus teoretis luar biasa halus:
  $$\Delta I = \frac{2.5\,\mu\text{V}}{1.5\text{ m}\Omega} \approx 1.67\text{ mA/step}$$
- **CMRR Sangat Tinggi ($\ge 126\text{ dB}$) & *Hardware Averaging*:** ADC tipe **Delta-Sigma ($\Delta\Sigma$)** secara alami melakukan integrasi sinyal selama *conversion time* ($1.1\text{ ms}$) dan dapat dirata-ratakan secara perangkat keras (*16-sample averaging*), meredam *noise* induksi frekuensi tinggi dari motor *shaker* langsung di dalam IC sebelum data dikirim lewat I2C.
- **Perhitungan Register Kalibrasi (`CAL`):** Chip INA226 memiliki unit aritmetika internal yang mengalikan nilai ADC shunt dengan konstanta register kalibrasi ($\text{CAL} = \lfloor \frac{0.00512}{I_{\text{LSB}} \cdot R_{\text{shunt}}} \rfloor = 1706$) sehingga ESP32 cukup membaca hasil Ampere dan Watt langsung dari register tanpa membebani CPU.
- **Batasan Fisika *Common-Mode* 36V:** Transistor *front-end* input INA226 dirancang menahan tegangan maksimal **36V terhadap GND**. Oleh karena itu, pemasangan di sisi positif (*High-Side*) hanya diizinkan untuk baterai $\le 36\text{V}$; di atas itu wajib pindah ke sisi negatif (*Low-Side*) di mana potensi pin `IN+`/`IN-` selalu berada di dekat $0\text{--}75\text{ mV}$ terhadap GND.

### 2.4. Kontribusi Kritis pada Proyek Capstone
1. **Mendeteksi Anomali Elektro-Mekanis (*Micro-Disconnect* & *Voltage Sag*):** Saat baterai diguncang hebat, *busbar*, konektor, atau hasil las titik antar sel bisa mengalami retak mikro (*micro-cracking*). Gejala awalnya bukan baterai langsung mati, melainkan munculnya **kedipan arus (*current glitches*)**, lonjakan resistansi internal ($R_{\text{int}} = \frac{\Delta V}{\Delta I}$), atau penurunan tegangan sesaat (*voltage sag*) tepat pada frekuensi getaran tertentu.
2. **Keunggulan Dual-Channel (2× INA226):** Dua kanal arus membuka skenario pengujian komparatif yang kaya data—misalnya memantau **dua modul/string baterai paralel sekaligus** untuk mendeteksi ketidakseimbangan pembagian arus (*current imbalance*) saat salah satu string melemah oleh getaran, atau membandingkan jalur input baterai terhadap jalur beban utama.
3. **Konteks untuk Analisis Termal:** Data arus dari INA226 adalah kunci untuk menafsirkan data suhu dari DS18B20. Kenaikan suhu ketika arus beban $30\text{ A}$ adalah hal wajar (pemanasan Joule normal), tetapi kenaikan suhu ketika INA226 membaca arus $0\text{ A}$ atau stabil rendah adalah **indikasi kuat terjadinya hubung singkat internal (*internal micro-short*)** di dalam sel baterai!

---

## 3. Sensor Suhu Digital DS18B20 — Penjaga Domain Termal

### 3.1. Identitas & Konfigurasi
**DS18B20** adalah sensor suhu digital presisi berbasis protokol **1-Wire** (tersedia dalam bentuk probe *stainless steel waterproof* maupun paket TO-92) dengan rentang pengukuran **$-55^\circ\text{C}$ hingga $+125^\circ\text{C}$** dan akurasi **$\pm 0.5^\circ\text{C}$** (pada $-10^\circ\text{C}$ s.d. $+85^\circ\text{C}$). Dihubungkan ke **`GPIO 16`** ESP32 dengan resistor *pull-up* **$4.7\text{ k}\Omega$ ke `3V3`** dan dibaca secara *non-blocking*.

### 3.2. Fungsi dalam Sistem
1. **Memantau temperatur permukaan casing/sel baterai secara kontinu** selama pengujian getaran dan pembebanan berlangsung.
2. **Menghitung laju kenaikan suhu terhadap waktu ($\frac{dT}{dt}$)** sebagai indikator paling dini sebelum baterai memasuki zona tidak aman (*onset of thermal runaway*, umumnya di atas $60^\circ\text{C}$ untuk sel Li-ion).
3. **Menyediakan jalur ekspansi multi-titik (*multi-drop*)**: meskipun dimulai dari 1 probe, kapan pun tim ingin menambah menjadi 2–4 probe di sisi baterai berbeda, semuanya cukup diparalel ke `GPIO 16` yang sama tanpa menambah satu pun pin ESP32.

### 3.3. Prinsip Kerja Mendalam (*First-Principles*)

Berbeda dengan termistor NTC yang mengandalkan perubahan resistansi analog (rentan *noise* kabel panjang dan non-linearitas ADC ESP32), DS18B20 menyelesaikan seluruh proses pengukuran hingga digitalisasi **di dalam ujung probe itu sendiri**:

#### A. Prinsip Fisika *Dual-Oscillator* Semikonduktor
Di dalam IC silikon DS18B20 terdapat dua osilator elektronik yang bekerja berpasangan:
1. **Osilator Koefisien Suhu Rendah (*Low-Temperature-Coefficient Oscillator*):** Frekuensinya hampir konstan meski suhu berubah. Osilator ini bertugas membuka "gerbang waktu" (*time gate*) dengan durasi tetap.
2. **Osilator Koefisien Suhu Tinggi (*High-Temperature-Coefficient Oscillator*):** Frekuensinya sangat sensitif dan berubah secara presisi mengikuti temperatur kristal silikon.

Ketika ESP32 mengirim perintah konversi suhu (`0x44`), sebuah pencacah (*counter*) internal mulai menghitung jumlah pulsa dari osilator sensitif suhu selama gerbang waktu dibuka. Pada suhu lebih tinggi, jumlah pulsa yang terhitung berubah secara deterministik, kemudian dikoreksi oleh rangkaian **akumulator kemiringan (*slope accumulator*)** untuk mengompensasi non-linearitas kurva silikon hingga menghasilkan nilai digital **12-bit** dengan resolusi **$0.0625^\circ\text{C/LSB}$**.

#### B. Protokol 1-Wire & Integritas Data di Lingkungan *Shaker*
- **Pengalamatan Unik 64-Bit:** Setiap keping DS18B20 memiliki nomor seri unik 64-bit yang diukir laser di pabrik (8-bit kode famili `0x28`, 48-bit nomor seri, dan 8-bit **CRC**).
- **Kebal Terhadap Penurunan Tegangan Kabel (*Voltage Drop*):** Karena data dikirim sebagai pulsa digital biner berstandar waktu (*time-slot* mikrodetik) yang dilindungi verifikasi **CRC-8**, kabel sepanjang 1–2 meter dari meja *shaker* ke kotak panel ESP32 tidak akan menggeser pembacaan suhu sama sekali—jika ada gangguan *noise*, cek CRC langsung menolaknya alih-alih menampilkan angka suhu acak yang menyesatkan.
- **Konversi *Non-Blocking* di FreeRTOS:** Konversi 12-bit DS18B20 membutuhkan waktu hingga **750 ms**. Jika dibaca dengan cara biasa (*blocking*), seluruh *loop* ESP32 akan membeku selama 0,75 detik dan menghancurkan data getaran ADXL345! Oleh karena itu, *firmware* menerapkan pola **asinkron**: kirim perintah mulai konversi $\rightarrow$ lanjutkan pembacaan 4 akselerometer tiap 20 ms $\rightarrow$ setelah $\ge 800\text{ ms}$ berlalu, barulah baca hasil register *scratchpad* (hanya memakan beberapa milidetik).

### 3.4. Kontribusi Kritis pada Proyek Capstone
1. **Indikator Pertama *Internal Short Circuit*:** Getaran mekanis ekstrem dapat mengikis *separator* tipis di antara anoda dan katoda di dalam sel baterai lithium-ion. Ketika terjadi kontak mikro (*internal micro-short*), energi kimia langsung berubah menjadi panas lokal di dalam sel. DS18B20 menangkap gejala demam baterai ini **menit demi menit lebih awal** dibanding sensor asap maupun gas.
2. **Validasi Batas Operasi Aman Baterai:** Dalam standar pengujian baterai EV (seperti UN 38.3 dan SAE J2464), tidak adanya kenaikan suhu abnormal selama dan setelah uji getar adalah salah satu kriteria lulus (*pass/fail criteria*) utama. Data grafik suhu dari DS18B20 menjadi bukti kuantitatif wajib di laporan pengujianmu.

---

## 4. Sensor Gas MQ Series (1 Unit) — Penjaga Domain Kimia (*Early Off-Gassing*)

### 4.1. Identitas & Konfigurasi
Modul sensor gas **MQ Series** 4-pin (`VCC`, `GND`, `DO`, `AO`, seperti MQ-2 untuk gas mudah terbakar/asap/$\text{H}_2$ atau MQ-7/MQ-135) adalah sensor gas semikonduktor oksida logam. Sensor ini disuplai **5.0V stabil** dari *buck converter*, sementara keluaran analognya (`AO`, 0–5V) diturunkan melalui **rangkaian pembagi tegangan $R_1 = 10\text{ k}\Omega$ dan $R_2 = 15\text{ k}\Omega$** (skala 0–3,0V) menuju **`GPIO 34` (ADC1)** ESP32.

### 4.2. Fungsi dalam Sistem
1. **Mendeteksi kebocoran uap elektrolit dan gas mudah terbakar (*off-gassing / venting*)** di sekitar ruang baterai selama uji getaran.
2. **Memberikan nilai tren analog kontinu** (bukan sekadar nyala/mati), sehingga aplikasi Android bisa membedakan kondisi **`SAFE`**, **`WARNING`** (konsentrasi gas mulai merangkak naik), hingga **`DANGER`**.

### 4.3. Prinsip Kerja Mendalam (*First-Principles*)

Sensor MQ bekerja menggunakan prinsip **kemoresistif (*chemoresistive*) pada semikonduktor tipe-n Timah Dioksida ($\text{SnO}_2$)**—sebuah reaksi kimia permukaan yang sangat elegan:

#### A. Struktur Fisik & Peran Elemen Pemanas (*Heater*)
Di balik jaring kawat anti-ledak (*stainless steel mesh*) pada kepala sensor MQ, terdapat tabung keramik kecil berbahan Aluminium Oksida ($\text{Al}_2\text{O}_3$) yang dilapisi bahan sensitif **$\text{SnO}_2$**. Di dalam tabung tersebut melilit kumparan pemanas kawat Nikel-Kromium (*heater coil*) yang menarik arus ~150–180 mA pada 5V untuk memanaskan lapisan $\text{SnO}_2$ hingga suhu kerja **$200\text{--}400^\circ\text{C}$**. Tanpa suhu setinggi ini, reaksi kimia permukaan tidak akan aktif—itulah sebabnya sensor MQ **wajib disuplai 5V terpisah** dan diberi waktu pemanasan awal (*preheat*) beberapa menit agar *baseline* stabil.

#### B. Mekanisme Adsorpsi Oksigen & *Depletion Layer*
1. **Kondisi Udara Bersih (Resistansi Tinggi):**
   Pada suhu tinggi di udara normal, molekul oksigen ($\text{O}_2$) menempel (*adsorbed*) di permukaan butiran kristal $\text{SnO}_2$ dan **menarik elektron bebas** dari pita konduksi $\text{SnO}_2$ untuk membentuk ion oksigen negatif ($\text{O}_2^-, \text{O}^-$):
   $$\text{O}_2\text{ (gas)} + 2e^- \longrightarrow 2\text{O}^-\text{ (teradsorpsi)}$$
   Hilangnya elektron di permukaan menciptakan penghalang potensial tebal bernama ***depletion layer*** (lapisan pengosongan). Elektron sulit melompat antar butiran $\text{SnO}_2$, sehingga resistansi sensor ($R_s$) menjadi **sangat tinggi** (puluhan kilo-ohm).
2. **Kondisi Kebocoran Gas Baterai (Resistansi Turun Drastis):**
   Ketika sel baterai lithium-ion mengalami kerusakan mekanis atau panas berlebih, pelarut elektrolit organik (seperti *ethylene carbonate* / *dimethyl carbonate*) menguap dan melepaskan gas pereduksi (*reducing gases*) seperti $\text{H}_2$, $\text{CO}$, $\text{CH}_4$, dan hidrokarbon volatil. Gas-gas ini langsung bereaksi dengan ion oksigen teradsorpsi di permukaan $\text{SnO}_2$, melepaskan elektron yang tadinya terperangkap **kembali ke pita konduksi $\text{SnO}_2$**:
   $$\text{Gas Pereduksi} + \text{O}^- \longrightarrow \text{Produk Oksidasi} + e^-$$
   Penghalang *depletion layer* pun menipis seketika, arus mengalir jauh lebih mudah, dan nilai $R_s$ **anjlok drastis**.

#### C. Rangkaian Pembacaan, *Voltage Divider*, & Filter EMA
Di papan modul MQ, $R_s$ dirangkai seri dengan resistor beban $R_L$ membentuk pembagi tegangan:

$$V_{\text{AO}} = V_C \cdot \frac{R_L}{R_s + R_L}$$

Saat konsentrasi gas naik, $R_s$ mengecil $\Rightarrow$ tegangan $V_{\text{AO}}$ naik mendekati 5V. Karena pin ESP32 maksimal hanya tahan 3.3V, rangkaian **pembagi tegangan $10\text{ k}\Omega$ + $15\text{ k}\Omega$** menurunkan rentang 0–5V menjadi **0–3.0V** tepat di daerah paling linear ADC1 ESP32 (`GPIO 34`). Di sisi *firmware*, tegangan asli direkonstruksi ($V_{\text{MQ}} = V_{\text{ADC}} \times 1.6667$) lalu dihaluskan menggunakan *Exponential Moving Average* ($\alpha = 0.2$) untuk mencegah *spike* pembacaan sesaat.

### 4.4. Kontribusi Kritis pada Proyek Capstone
1. **Menangkap Fase *Venting* Sebelum Kebakaran:** Pada baterai EV, sebelum api atau asap hitam muncul, tekanan gas internal akan memaksa katup pengaman sel (*safety vent*) terbuka dan menyemburkan uap elektrolit yang tak selalu terlihat mata telanjang. Sensor MQ adalah satu-satunya sensor di sistemmu yang mampu **mencium kebocoran kimia tak kasat mata** ini.
2. **Peringatan Bertingkat (*Early Warning*):** Sifat analog MQ memungkinkan aplikasi Android menampilkan grafik tren kenaikan gas serta memicu level `WARNING` kuning sebelum mencapai batas kritis, memberi waktu berharga bagi operator untuk mematikan mesin *shaker* dan mengevakuasi area pengujian.

---

## 5. *Heat & Smoke Detector* Plafon 4-Pin (1 Unit) — Garda Keselamatan Terakhir

### 5.1. Identitas & Konfigurasi
Detektor *heat & smoke* konvensional 4-pin yang biasa terpasang di plafon gedung komersial merupakan perangkat proteksi kebakaran gabungan (*compound detector*) berstandar industri. Dua pin power disuplai langsung dari **adaptor 12V DC**, sementara dua pin output relay *dry contact* (`COM` dan `NO`) dihubungkan ke **`GND` dan `GPIO 32` (`INPUT_PULLUP`)** ESP32.

### 5.2. Fungsi dalam Sistem
1. **Mendeteksi partikel asap nyata** yang terlepas dari sel baterai yang terbakar atau kabel yang meleleh.
2. **Mendeteksi lonjakan suhu panas lingkungan** di ruang uji baterai secara independen dari sensor DS18B20.
3. **Menjadi pemicu alarm darurat keras (*hard safety trigger*)** berkeandalan tinggi yang langsung mengaktifkan status **`DANGER`** (banner merah berkedip + bunyi alarm + getar HP) di aplikasi Android.

### 5.3. Prinsip Kerja Mendalam (*First-Principles*)

Mengapa memakai detektor plafon gedung padahal sudah ada sensor MQ dan DS18B20? Karena di dalamnya bekerja **dua prinsip fisika deteksi kebakaran berstandar keselamatan bangunan** sekaligus:

#### A. Deteksi Asap Fotoelektrik (Efek Tyndall / *Optical Light Scattering*)
Di dalam kepala detektor terdapat sebuah ruang gelap berbentuk labirin (*optical labyrinth chamber*) yang dirancang agar cahaya luar tidak bisa masuk, tetapi udara dan asap bisa mengalir bebas. Di dalam ruang tersebut ditempatkan:
- Sebuah **LED Inframerah (IR)** yang memancarkan pulsa cahaya secara periodik.
- Sebuah **Fotodioda penerima** yang dipasang pada sudut tumpul (umumnya $120^\circ\text{--}135^\circ$) di luar garis lurus pancaran LED.

Proses fisika yang terjadi:
- **Saat udara bersih:** Berkas cahaya LED IR melaju lurus dan diserap habis oleh dinding hitam labirin. Fotodioda berada dalam gelap total (arus foto $\approx 0$).
- **Saat partikel asap masuk:** Partikel asap berukuran mikrometer yang melayang di dalam ruang labirin menghamburkan cahaya IR ke segala arah (**Efek Tyndall / hamburan Mie**). Sebagian cahaya terhambur tersebut memantul tepat mengenai permukaan fotodioda, menghasilkan lonjakan arus listrik yang memicu rangkaian komparator alarm internal.

#### B. Deteksi Panas (*Fixed-Temperature / Rate-of-Rise Thermistor*)
Di sisi luar/bawah bodi detektor terpasang elemen **termistor** sensitif suhu udara. Jika terjadi kebakaran baterai yang menghasilkan lidah api cepat dan panas hebat namun asapnya belum sempat menumpuk pekat, elemen termistor akan memicu alarm begitu suhu udara mencapai ambang tetap (umumnya $54\text{--}60^\circ\text{C}$) atau melonjak dengan laju abnormal.

#### C. Isolasi Galvanik via Relay *Dry Contact*
Saat salah satu subsistem (fotoelektrik atau panas) terpicu, rangkaian kontrol 12V di dalam detektor mengalirkan arus ke koil **relay mekanis mini** untuk menutup saklar antara terminal `COM` dan `NO`.
- Karena saklar `COM`–`NO` berupa ***dry contact*** (kontak kering tanpa tegangan), jalur daya 12V detektor terisolasi secara elektrik dari ESP32 3.3V—menghilangkan risiko lonjakan tegangan 12V merusak mikrokontroler.
- Di sisi ESP32, pin `GPIO 32` ditarik ke 3.3V melalui resistor *pull-up* internal (`HIGH` = Aman). Begitu relay menutup, pin terhubung ke `GND` (`LOW` = Alarm). *Firmware* menerapkan ***software debounce* 300 ms** agar lonjakan induksi elektromagnetik sesaat dari motor *shaker* tidak memicu alarm palsu.

### 5.4. Kontribusi Kritis pada Proyek Capstone
1. **Prinsip Rekayasa Keselamatan *Defense-in-Depth* (Pertahanan Berlapis):** Dalam standar teknik elektro dan keselamatan industri, sistem keamanan baterai berenergi tinggi tidak boleh bergantung pada satu sensor tunggal. Sensor MQ bisa mengalami *drift* oleh kelembapan atau bau pelarut pembersih, dan kabel DS18B20 bisa saja lepas dari bodi baterai saat terguncang. Detektor *heat & smoke* plafon dipasang statis di atas kotak uji sehingga **kebal terhadap getaran mekanis *shaker*** dan memiliki tingkat *false alarm* sangat rendah.
2. **Validasi Kondisi Kritis Mutlak:** Saat detektor ini aktif bersamaan dengan lonjakan MQ atau DS18B20, operator memiliki konfirmasi 100% bahwa kejadian bahaya benar-benar nyata (bukan error sensor), sehingga prosedur penghentian darurat dan pemutusan arus baterai dapat segera dieksekusi.

---

## 6. Sinergi Multi-Sensor: Membaca "Cerita Utuh" Kegagalan Baterai EV

Kekuatan terbesar dari arsitektur *capstone* ini bukanlah masing-masing sensor yang berdiri sendiri, melainkan **korelasi data lintas-sensor (*multi-sensor fusion*)** pada satu garis waktu (*timestamp*) yang sama di dalam file CSV hasil ekspor aplikasi Android.

```mermaid
timeline
    title Kronologi Deteksi Multi-Sensor Saat Terjadi Kegagalan Baterai di Mesin Shaker
    Tahap 1 — Stres Mekanik : 4x ADXL345 mendeteksi lonjakan amplitudo & rasio transmisibilitas T > 1 (resonansi) atau ketidakseimbangan antar sudut baterai
    Tahap 2 — Degradasi Elektrikal : 2x INA226 + Shunt 50A/75mV menangkap micro-disconnect, kedipan arus, atau voltage sag akibat sambungan sel/busbar melemah
    Tahap 3 — Anomali Termal : DS18B20 menangkap kenaikan suhu baterai dan gradien dT/dt abnormal meski arus beban tidak meningkat
    Tahap 4 — Kebocoran Kimia : Sensor Gas MQ mencium uap elektrolit / gas pereduksi dari fase venting sel (Status WARNING pada Android)
    Tahap 5 — Eskalasi Kritis : Heat & Smoke Detector menangkap hamburan asap (Efek Tyndall) & panas ekstrem (Status DANGER + Alarm Penuh)
```

### Matriks Korelasi Diagnosis untuk Analisis Data (MATLAB / Python)

| Pola Sinyal yang Muncul Bersamaan di CSV | Interpretasi Rekayasa (*Root Cause Diagnosis*) |
| :--- | :--- |
| **ADXL #2–#4 tinggi**, INA226 stabil, DS18B20 stabil | Resonansi mekanis pada *casing*/dudukan baterai, namun struktur elektrikal sel masih utuh. Perlu perbaikan *mounting* mekanis oleh Tim Teknik Mesin. |
| **ADXL tinggi** $\rightarrow$ **INA226 berfluktuasi/*voltage sag*** | Sambungan mekanis-elektrikal (*terminal*, *busbar*, atau *spot-weld*) mengalami kelonggaran saat diguncang. |
| **INA226 arus rendah/stabil**, namun **DS18B20 naik tajam** | Indikasi kuat **hubung singkat internal (*internal micro-short*)** akibat kerusakan *separator* sel oleh getaran. Hentikan pengujian segera! |
| **DS18B20 naik** + **MQ melonjak**, *Smoke Detector* belum aktif | Baterai memasuki fase ***early venting*** (katup pengaman terbuka melepas gas elektrolit sebelum muncul api/asap). |
| **MQ tinggi** + ***Heat & Smoke Detector* = `TRUE`** | Kegagalan termal kritis (*thermal runaway* aktif). Jalankan pemutusan arus darurat dan prosedur pemadaman aman. |

---

## Ringkasan Teknis Komparatif

| Parameter | 4× ADXL345 | 2× INA226 + Shunt | DS18B20 | MQ Series | *Heat & Smoke* |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Besaran Ukur** | Percepatan 3D ($g$) | Arus ($A$), Tegangan ($V$), Daya ($W$) | Suhu ($^\circ\text{C}$) | Konsentrasi gas relatif ($V_{\text{MQ}}$) | Asap optik & panas (Biner) |
| **Prinsip Fisika Utama** | MEMS kapasitif diferensial ($F=ma=kx$) | Hukum Ohm + Shunt Manganin + ADC $\Delta\Sigma$ 16-bit | *Dual-oscillator* silikon digital | Kemoresistif $\text{SnO}_2$ & *depletion layer* | Hamburan cahaya Tyndall + Termistor + Relay |
| **Laju Baca (*Sampling*)** | Tinggi (50–100 Hz) | Sedang (5 Hz / 200 ms, *avg* 16×) | Lambat (1 Hz, *non-blocking* 750 ms) | Sedang (5 Hz + filter EMA) | Sedang (5 Hz + *debounce* 300 ms) |
| **Tantangan Utama di *Shaker*** | Konflik alamat, *aliasing*, kabel lepas | *Noise* induksi, batas 36V, error kontak baut | Waktu konversi 750 ms (*blocking*) | Butuh 5V & *preheat*, output 5V merusak ESP32 | Tegangan 12V & potensi *false trigger* |
| **Mitigasi di Rancangan Ini** | SPI 4-Wire + 4 CS + konektor JST-XH | Koneksi *Kelvin* + lepas `R100` + *twisted pair* | `setWaitForConversion(false)` + 1-Wire CRC | Buck 5V + *divider* 10k/15k ke ADC1 | Verifikasi *dry contact* + `INPUT_PULLUP` + *debounce* |
