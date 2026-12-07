# Fisika — TKA SMA (Mata Uji Pilihan)
> Mata uji pilihan SMA. Format: 25 soal, 60 menit, skala skor 200-800.

> Catatan: cakupan Fisika belum pasti: ringkasan Perkaban 045 menyebut hanya Kinematika, Dinamika, Fluida, Gelombang; ringkasan 2025 lain menyebut 6 elemen termasuk Kalor/Termodinamika dan Kelistrikan. Periksa dokumen asli Perkaban 045/H/AN/2025.

## Daftar Isi

1. Bab 1: Kinematika
2. Bab 2: Dinamika
3. Bab 3: Fluida
4. Bab 4: Gelombang

---

## Bab 1: Kinematika

### 1.1 Besaran Gerak

#### Definisi
Definisi: Kinematika adalah cabang fisika yang mendeskripsikan gerak benda tanpa memperhatikan penyebab gerak tersebut.

Besaran pokok kinematika adalah posisi, perpindahan, kecepatan, dan percepatan. Perpindahan adalah perubahan posisi (besaran vektor), sedangkan jarak lintasan adalah panjang jalur yang ditempuh (besaran skalar).

### Rumus/Konsep

Kecepatan rata-rata dan kelajuan rata-rata:

$$\bar{v} = \frac{\Delta x}{\Delta t}, \qquad \text{kelajuan rata-rata} = \frac{\text{jarak tempuh}}{\Delta t}$$

Percepatan rata-rata:

$$\bar{a} = \frac{\Delta v}{\Delta t}$$

Gerak lurus berubah beraturan (GLBB): pada GLBB, percepatan konstan sehingga \(a=(v-v_0)/t\), atau \(v=v_0+at\). Karena kecepatan berubah secara linear, kecepatan rata-rata selama selang waktu itu adalah \((v_0+v)/2\); maka perpindahan \(\Delta x=\frac{v_0+v}{2}t=v_0t+\frac12at^2\). Dengan mengeliminasi \(t\), diperoleh \(v^2=v_0^2+2a\Delta x\). Persamaan-persamaan ini berlaku untuk percepatan konstan dan besaran bertanda sesuai sumbu yang dipilih. Dalam bentuk posisi, \(x=x_0+v_0t+\tfrac12at^2\) dan \(v^2=v_0^2+2a(x-x_0)\); jika posisi awal dipilih \(x_0=0\), persamaan posisi menjadi \(x=v_0t+\tfrac12at^2\).

Gerak jatuh bebas merupakan GLBB dengan $v_0 = 0$ dan $a = g$ (arah ke pusat bumi). Gerak vertikal ke atas memiliki $a = -g$ hingga $v = 0$ di titik tertinggi.

Pada gerak parabola, gerak diuraikan menjadi dua komponen: horizontal (GLB, $v_x = v_0\cos\theta$) dan vertikal (GLBB, $v_y = v_0\sin\theta - gt$). Untuk benda yang diluncurkan dan jatuh pada ketinggian yang sama, tanpa hambatan udara, jarak horizontalnya adalah \(R(\theta)=\frac{v_0^2\sin 2\theta}{g}\). Jarak horizontal maksimum terjadi saat \(\theta=45^\circ\), sehingga \(R_{\text{maks}}=\frac{v_0^2}{g}\). Ketinggian maksimum adalah \(h_{\text{maks}}=\frac{v_0^2\sin^2\theta}{2g}\).

### Contoh

Sebuah benda dilempar dari tanah dengan kecepatan $20\ \text{m/s}$, sudut elevasi $30^\circ$ ($g = 10\ \text{m/s}^2$). Tentukan ketinggian maksimum dan waktu untuk mencapainya.

Langkah penyelesaian:
1. Uraikan kecepatan awal: $v_{0y} = 20\sin 30^\circ = 10\ \text{m/s}$.
2. Ketinggian maksimum: $h = \dfrac{v_{0y}^2}{2g} = \dfrac{100}{20} = 5\ \text{m}$.
3. Waktu menuju titik tertinggi: $t = \dfrac{v_{0y}}{g} = 1\ \text{s}$.

### Membaca Grafik Gerak

Grafik adalah cara cepat membaca gerak tanpa rumus panjang. Pada grafik posisi terhadap waktu ($x$-$t$), gradien garis singgung di suatu titik adalah kecepatan sesaat di titik itu; garis lurus berarti kecepatan tetap (GLB), garis melengkung berarti kecepatan berubah. Pada grafik kecepatan terhadap waktu ($v$-$t$), gradiennya adalah percepatan, dan luas daerah di bawah kurva adalah perpindahan selama selang waktu itu. Pada grafik percepatan terhadap waktu ($a$-$t$), luas di bawah kurva adalah perubahan kecepatan.

**Contoh.** Grafik $v$-$t$ sebuah benda berupa garis lurus dari $v = 0$ pada $t = 0$ ke $v = 10\ \text{m/s}$ pada $t = 5\ \text{s}$. Gradiennya $a = 10/5 = 2\ \text{m/s}^2$, dan perpindahannya adalah luas segitiga di bawah grafik: $\frac{1}{2} \times 5 \times 10 = 25\ \text{m}$. Hasil yang sama diperoleh dari $x = v_0t + \frac{1}{2}at^2 = 0 + \frac{1}{2}(2)(25) = 25\ \text{m}$.

### Contoh: Jarak Horizontal Gerak Parabola

Sebuah bola dilempar dengan kecepatan $20\ \text{m/s}$ pada sudut $45^\circ$ ($g = 10\ \text{m/s}^2$), jatuh pada ketinggian yang sama dengan titik luncur, tanpa hambatan udara. Jarak horizontalnya adalah jarak maksimum untuk kecepatan itu: $R_{\text{maks}} = v_0^2/g = 400/10 = 40\ \text{m}$. Pada sudut $30^\circ$, jaraknya lebih pendek: $R = \frac{400 \sin 60^\circ}{10} = 40 \times \frac{\sqrt{3}}{2} \approx 34{,}6\ \text{m}$. Pasangan sudut yang jumlahnya $90^\circ$, misalnya $30^\circ$ dan $60^\circ$, menghasilkan jarak yang sama karena $\sin 2\theta = \sin(180^\circ - 2\theta)$.

### Strategi Menjawab

- L1: pahami perbedaan jarak dan perpindahan, kecepatan dan kelajuan; keduanya sering menjadi pengecoh pilihan ganda.
- L2: tentukan tanda percepatan relatif terhadap arah gerak. Percepatan searah gerak mempercepat, berlawanan arah memperlambat.
- L3: untuk soal grafik, ingat gradien grafik $x$-$t$ adalah $v$ dan gradien grafik $v$-$t$ adalah $a$; luas di bawah grafik $v$-$t$ adalah perpindahan.

---

## Bab 2: Dinamika

### 2.1 Hukum Newton dan Gaya

#### Definisi
Definisi: Dinamika adalah cabang fisika yang mempelajari hubungan antara gaya (penyebab) dan perubahan gerak benda (akibat).

Hukum I Newton: benda tetap diam atau bergerak lurus beraturan jika resultan gaya nol. Hukum II Newton: percepatan benda sebanding dengan resultan gaya dan berbanding terbalik dengan massa. Hukum III Newton: gaya aksi dan reaksi sama besar, berlawanan arah, bekerja pada benda berbeda.

### Rumus/Konsep

Hukum II Newton:

$$\sum \vec{F} = m\vec{a}$$

Gaya berat, gaya normal, dan gaya gesek:

$$w = mg, \qquad f_s \leq \mu_s N, \qquad f_k = \mu_k N$$

Pada bidang miring dengan sudut $\theta$ (tanpa gesek):

$$a = g\sin\theta, \qquad N = mg\cos\theta$$

### Contoh

Blok bermassa $4\ \text{kg}$ berada pada bidang miring licin, sudut $30^\circ$ ($g = 10\ \text{m/s}^2$). Tentukan percepatan dan gaya normal.

Langkah penyelesaian:
1. Uraikan berat pada arah sejajar dan tegak lurus bidang.
2. Percepatan: $a = g\sin 30^\circ = 10 \times 0{,}5 = 5\ \text{m/s}^2$.
3. Gaya normal: $N = mg\cos 30^\circ = 4 \times 10 \times \tfrac{\sqrt{3}}{2} = 20\sqrt{3}\ \text{N}$.

### Strategi Menjawab

- L1: kuasai pengertian tiap gaya dan sifat pasangan aksi-reaksi (tidak pernah saling meniadakan karena bekerja pada benda berbeda).
- L2: selalu mulai dengan diagram bebas, tetapkan arah positif, lalu tulis $\sum F = ma$ per sumbu.
- L3: untuk sistem beberapa benda (katrol, balok bertumpuk), analisis benda per benda; percepatan benda yang terhubung pada satu tali tegang sama besar.

---

## Bab 3: Fluida

### 3.1 Fluida Statis

#### Definisi
Definisi: Fluida adalah zat yang dapat mengalir (zat cair dan gas). Fluida statis adalah fluida yang tidak mengalami perpindahan antar-lapisan.

Tekanan hidrostatis bergantung pada kedalaman, massa jenis, dan percepatan gravitasi. Hukum Archimedes menyatakan gaya apung sama dengan berat fluida yang dipindahkan.

### Rumus/Konsep

Tekanan adalah \(P=F/A\). Pada fluida diam, tekanan hidrostatis relatif terhadap permukaan adalah \(P_h=\rho gh\). Jika tekanan di permukaan \(P_0\), tekanan total pada kedalaman \(h\) adalah \(P=P_0+\rho gh\).

Hukum Pascal dan gaya apung:

$$\frac{F_1}{A_1} = \frac{F_2}{A_2}, \qquad F_A = \rho_{\text{fluida}} \cdot g \cdot V_{\text{tercelup}}$$

Kondisi terapung: $\rho_{\text{benda}} < \rho_{\text{fluida}}$; melayang: $\rho_{\text{benda}} = \rho_{\text{fluida}}$; tenggelam: $\rho_{\text{benda}} > \rho_{\text{fluida}}$.

### 3.2 Fluida Dinamis

#### Definisi
Definisi: Fluida dinamis adalah fluida yang mengalir. Fluida ideal adalah fluida tak termampatkan, tak viskos, dan mengalir tunak (laju volume tetap di setiap penampang).

### Rumus/Konsep

Asas kontinuitas dan asas Bernoulli:

$$A_1 v_1 = A_2 v_2$$

$$P_1 + \tfrac{1}{2}\rho v_1^2 + \rho g h_1 = P_2 + \tfrac{1}{2}\rho v_2^2 + \rho g h_2$$

### Contoh

Balok kayu bervolume $500\ \text{cm}^3$ dan massa jenis $0{,}6\ \text{g/cm}^3$ mengapung di air ($1\ \text{g/cm}^3$). Tentukan volume bagian tercelup.

Langkah penyelesaian:
1. Keseimbangan: $F_A = w$, sehingga $\rho_{\text{air}}\, g\, V_{\text{tercelup}} = \rho_{\text{kayu}}\, g\, V$.
2. $V_{\text{tercelup}} = \dfrac{\rho_{\text{kayu}}}{\rho_{\text{air}}} \times V = 0{,}6 \times 500 = 300\ \text{cm}^3$.

### Strategi Menjawab

- L1: bedakan tekanan total (tekanan atmosfer + hidrostatis) dengan tekanan *gauge*.
- L2: pada soal pipa menyempit, gunakan kontinuitas lebih dahulu untuk mencari $v$, baru Bernoulli.
- L3: kaitkan keseimbangan gaya dengan Archimedes untuk menentukan fraksi volume tercelup tanpa perlu nilai $g$.

---

## Bab 4: Gelombang

### 4.1 Konsep Dasar Gelombang

#### Definisi
Gelombang adalah gangguan atau getaran yang merambat dan membawa energi. Pada gelombang mekanik, partikel medium dapat berosilasi, tetapi tidak berpindah secara netto bersama gelombang.

Berdasarkan arah getarannya, gelombang dibedakan menjadi transversal (getaran tegak lurus arah rambat, contoh: cahaya, gelombang tali) dan longitudinal (getaran sejajar arah rambat, contoh: bunyi).

### Rumus/Konsep

Besaran-besaran gelombang:

$$v = \lambda f, \qquad T = \frac{1}{f}, \qquad n\lambda = \text{jarak yang ditempuh dalam } nT$$

Cepat rambat gelombang pada tali dan bunyi di gas:

$$v = \sqrt{\frac{F_T}{\mu}}, \qquad v = \sqrt{\frac{\gamma P}{\rho}}$$

### 4.2 Sifat-Sifat Gelombang

#### Definisi
Definisi: Efek Doppler adalah perubahan frekuensi yang diterima pengamat akibat gerak relatif antara sumber dan pengamat.

### Rumus/Konsep

Efek Doppler:

$$f' = f\,\frac{v \pm v_{\text{pengamat}}}{v \mp v_{\text{sumber}}}$$

Aturan tanda: pembilang bertambah jika pengamat mendekat; penyebut berkurang jika sumber mendekat. Sumber dan pengamat saling mendekat selalu menghasilkan $f' > f$.

### Contoh

Kereta bersiul ($f = 500\ \text{Hz}$) mendekati pengamat diam dengan kecepatan $30\ \text{m/s}$. Jika $v_{\text{bunyi}} = 340\ \text{m/s}$, tentukan frekuensi yang terdengar.

Langkah penyelesaian:
1. Sumber mendekat: penyebut berkurang, pembilang tetap.
2. $f' = 500 \times \dfrac{340}{340 - 30} = 500 \times \dfrac{340}{310} \approx 548\ \text{Hz}$.
3. Hasil lebih besar dari $500\ \text{Hz}$, sesuai harapan (nada terdengar lebih tinggi).

### Empat Sifat Gelombang

Selain merambat, gelombang menunjukkan empat perilaku khas yang membedakannya dari partikel.

- **Pemantulan (refleksi)**: gelombang memantul saat mengenai penghalang; sudut datang sama dengan sudut pantul. Contoh: gema bunyi di dinding tebing.
- **Pembiasan (refraksi)**: gelombang membelok saat berpindah medium karena cepat rambatnya berubah. Contoh: pensil tampak patah di dalam air; bunyi merambat berbeda di udara panas dan dingin.
- **Difraksi**: gelombang membelok melewati celah atau tepi penghalang; difraksi kuat bila ukuran celah sebanding dengan panjang gelombang. Contoh: bunyi terdengar dari balik sudut ruangan, sedangkan cahaya hampir tidak berdifraksi pada celah sehari-hari karena panjang gelombangnya sangat pendek.
- **Interferensi**: dua gelombang yang bertemu saling memperkuat (konstruktif, bila sefase) atau saling melemahkan (destruktif, bila berlawanan fase). Contoh: pola terang-gelap pada percobaan celah ganda, dan titik mati pada gelombang tali.

Keempat sifat ini berlaku untuk gelombang mekanik maupun elektromagnetik, dan soal L3 sering meminta membedakan gejala mana yang menunjukkan sifat yang mana.

### Strategi Menjawab

- L1: hafalkan pola tanda Doppler lewat konsep, bukan rumus: mendekat menghasilkan frekuensi terukur lebih tinggi.
- L2: pada soal tali, hubungkan $v = \lambda f$ dengan $v = \sqrt{F_T/\mu}$ untuk mencari frekuensi.
- L3: gunakan analisis dimensi dan perilaku limit (misalnya $v_s \to 0$ harus mengembalikan $f' = f$) untuk memeriksa jawaban.

---

## Peta Konsep dan Alur Penyelesaian

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#ffffff","primaryBorderColor":"#151515","primaryTextColor":"#151515","lineColor":"#151515","secondaryColor":"#E81C2E"}}}%%
flowchart TD
    A[Soal Fisika TKA] --> B{Ada gaya atau penyebab gerak dibahas?}
    B -- Tidak --> C[Kinematika]
    B -- Ya --> D{Melibatkan fluida?}
    D -- Tidak --> E[Dinamika: diagram bebas, ΣF = ma]
    D -- Ya --> F{Fluida diam atau mengalir?}
    F -- Diam --> G[Tekanan hidrostatis, Archimedes]
    F -- Mengalir --> H[Kontinuitas, Bernoulli]
    A --> I{Melibatkan rambatan getaran?}
    I -- Ya --> J[Gelombang: v = λf, Doppler]
    C --> K[Tulis diketahui, pilih sumbu, terapkan GLB/GLBB]
    E --> K
    G --> K
    H --> K
    J --> K
    K --> L[Hitung, periksa satuan dan kewajaran hasil]
    style L fill:#E81C2E,color:#ffffff,stroke:#151515
```

---

## Latihan

1. Sebuah mobil mengalami perlambatan dari \(25\ \text{m/s}\) hingga berhenti dalam jarak \(50\ \text{m}\). Besar perlambatannya adalah … (A) \(2{,}5\) (B) \(5\) (C) \(6{,}25\) (D) \(12{,}5\ \text{m/s}^2\).
2. Dua balok bermassa \(2\ \text{kg}\) dan \(3\ \text{kg}\) dihubungkan tali ringan di permukaan licin. Gaya horizontal \(10\ \text{N}\) menarik balok \(3\ \text{kg}\). Tegangan tali adalah … (A) \(2\) (B) \(4\) (C) \(6\) (D) \(10\ \text{N}\).
3. Pipa menyempit dari luas penampang \(20\ \text{cm}^2\) menjadi \(5\ \text{cm}^2\). Jika kelajuan di penampang lebar \(2\ \text{m/s}\), kelajuan di penampang sempit adalah … (A) \(2\) (B) \(4\) (C) \(6\) (D) \(8\ \text{m/s}\).

4. (L2) Tekanan total di kedalaman $5\ \text{m}$ dalam air ($\rho = 1000\ \text{kg/m}^3$, $g = 10\ \text{m/s}^2$) bila tekanan di permukaan $10^5\ \text{Pa}$ adalah …
   A. $5 \times 10^4\ \text{Pa}$
   B. $10^5\ \text{Pa}$
   C. $1{,}5 \times 10^5\ \text{Pa}$
   D. $2 \times 10^5\ \text{Pa}$
5. (L2, MCMA) Pernyataan berikut yang benar tentang gelombang adalah … (pilih lebih dari satu)
   A. Pada gelombang mekanik, partikel medium berosilasi tetapi tidak berpindah secara netto bersama gelombang.
   B. Difraksi bunyi lebih mudah diamati daripada difraksi cahaya pada celah sehari-hari karena panjang gelombang bunyi jauh lebih besar.
   C. Interferensi destruktif terjadi bila dua gelombang bertemu dalam fase yang sama.
   D. Cepat rambat gelombang memenuhi $v = \lambda f$.
6. (L3, kategori Benar/Salah) Tentukan Benar atau Salah untuk tiap pernyataan.
   a. Pada gerak parabola tanpa hambatan udara, sudut luncur $30^\circ$ dan $60^\circ$ menghasilkan jarak horizontal yang sama untuk kecepatan awal yang sama. (Benar)
   b. Tekanan hidrostatis $\rho g h$ sudah mencakup tekanan atmosfer di permukaan. (Salah)
   c. Luas di bawah grafik $v$-$t$ menyatakan perpindahan benda. (Benar)

Kunci: 1. C; 2. B; 3. D; 4. C; 5. A, B, dan D; 6. a Benar, b Salah, c Benar.

### Pembahasan

1. Gunakan $v^2 = v_0^2 + 2ax$: $0 = 625 + 2a(50)$, sehingga $a = -6{,}25\ \text{m/s}^2$. Perlambatan sebesar $6{,}25\ \text{m/s}^2$.

2. Percepatan sistem: $a = \dfrac{10}{2+3} = 2\ \text{m/s}^2$. Tegangan tali bekerja pada $m_1$: $T = m_1 a = 2 \times 2 = 4\ \text{N}$.

3. Asas kontinuitas: $A_1 v_1 = A_2 v_2$, sehingga $v_2 = \dfrac{20 \times 2}{5} = 8\ \text{m/s}$. Kelajuan meningkat ketika penampang menyempit, sesuai konsep fluida ideal.

4. Tekanan hidrostatis relatif terhadap permukaan adalah $P_h = \rho g h = 1000 \times 10 \times 5 = 5 \times 10^4\ \text{Pa}$. Tekanan total menambah tekanan permukaan: $P = P_0 + P_h = 10^5 + 5 \times 10^4 = 1{,}5 \times 10^5\ \text{Pa}$.

5. A benar menurut definisi gelombang mekanik. B benar: difraksi kuat bila celah sebanding dengan panjang gelombang, dan panjang gelombang bunyi jauh lebih besar daripada cahaya. C salah: interferensi destruktif terjadi bila gelombang berlawanan fase; sefase justru memperkuat. D benar: $v = \lambda f$ berlaku untuk semua gelombang.

6. a benar: $\sin 2(30^\circ) = \sin 60^\circ = \sin 2(60^\circ)$, sehingga $R$ sama. b salah: $\rho g h$ adalah tekanan relatif terhadap permukaan; tekanan total adalah $P_0 + \rho g h$. c benar: luas di bawah grafik $v$-$t$ adalah perpindahan.

---

[← Sebelumnya](sma-bahasa-inggris-tingkat-lanjut.md) | [Daftar Isi](index.md) | [Berikutnya →](sma-kimia.md)

Sumber: Pusmendik; Permendikdasmen 9/2025; Kepmen 56/2026; Perkaban 045/H/AN/2025.
