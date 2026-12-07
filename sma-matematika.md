# Matematika — TKA SMA

> Info format: TKA SMA wajib — Bahasa Indonesia 30 soal, Bahasa Inggris 30 soal, Matematika 25 soal, masing-masing 75 menit; skala skor 200-800 (IRT 2PL). TKA bersifat sukarela, gratis, dan bukan penentu kelulusan.

## Daftar Isi

1. Bab 1: Bilangan
2. Bab 2: Aljabar
3. Bab 3: Geometri dan Pengukuran
4. Bab 4: Data dan Peluang
5. Bab 5: Trigonometri
6. Bab 6: Strategi Menjawab
7. Latihan

Materi TKA SMA Matematika mengacu pada irisan Kurikulum 2013 dan Kurikulum Merdeka sesuai kisi-kisi resmi Perkaban BSKAP 045/H/AN/2025. Soal menekankan penalaran pada level L1 (pengetahuan dan pemahaman), L2 (aplikasi), dan L3 (penalaran), serta mengukur kompetensi pengetahuan matematika, representasi matematis, penalaran, koneksi matematis, dan pemecahan masalah — bukan sekadar hafalan rumus. Dengan 25 soal dalam 75 menit, tersedia sekitar 3 menit per soal.

## Bab 1: Bilangan

### Bilangan Berpangkat dan Bentuk Akar

#### Definisi
Definisi: Untuk bilangan real $a$ dan bilangan bulat positif $n$, $a^n = a \times a \times \cdots \times a$ (faktor $a$ sebanyak $n$ kali), dan $a^{1/n} = \sqrt[n]{a}$ disebut bentuk akar ke-$n$ dari $a$.

#### Rumus/Konsep
Sifat-sifat utama yang perlu dikuasai:

$$a^m \cdot a^n = a^{m+n}, \quad \frac{a^m}{a^n} = a^{m-n}, \quad (a^m)^n = a^{mn}, \quad a^{-n} = \frac{1}{a^n}$$

$$\sqrt[n]{a^m} = a^{m/n}, \quad \sqrt{a} \cdot \sqrt{b} = \sqrt{ab}, \quad \frac{\sqrt{a}}{\sqrt{b}} = \sqrt{\frac{a}{b}}$$

Rasionalisasi penyebut: $\dfrac{a}{\sqrt{b}} = \dfrac{a\sqrt{b}}{b}$ dan $\dfrac{a}{\sqrt{b}+\sqrt{c}} = \dfrac{a(\sqrt{b}-\sqrt{c})}{b-c}$.

### Logaritma

#### Definisi
Definisi: Jika $a > 0$, $a \neq 1$, dan $b > 0$, maka $\log_a b = c$ jika dan hanya jika $a^c = b$.

#### Rumus/Konsep
Sifat-sifat logaritma:

$$\log_a (MN) = \log_a M + \log_a N, \quad \log_a \frac{M}{N} = \log_a M - \log_a N$$

$$\log_a M^n = n \log_a M, \quad \log_a b = \frac{\log_c b}{\log_c a}$$

#### Contoh
Sederhanakan $\log 4 + \log 25 - \log 2$.
Langkah: gabungkan dengan sifat perkalian dan pembagian: $\log \frac{4 \times 25}{2} = \log 50 = \log \frac{100}{2} = 2 - \log 2$. Jika soal meminta nilai dengan $\log 2 = 0{,}301$, hasilnya $2 - 0{,}301 = 1{,}699$.

#### Strategi menjawab
Soal L2 sering menyamarkan sifat pangkat dan logaritma dalam satu ekspresi. Ubah semua basis ke basis prima atau basis yang sama sebelum menggabungkan. Untuk pecahan campuran, konversi ke pecahan biasa terlebih dahulu agar operasi konsisten.

## Bab 2: Aljabar

### Persamaan dan Pertidaksamaan Linear

#### Definisi
Definisi: Persamaan linear adalah kalimat matematika yang memuat variabel berpangkat satu dan bernilai benar hanya untuk nilai variabel tertentu; pertidaksamaan linear bernilai benar untuk suatu daerah nilai.

#### Rumus/Konsep
Penyelesaian $ax + b = c$ adalah $x = \frac{c-b}{a}$. Pada pertidaksamaan, jika kedua ruas dikalikan atau dibagi bilangan negatif, tanda pertidaksamaan dibalik.

### Fungsi, Fungsi Kuadrat, dan Komposisi

#### Definisi
Definisi: Fungsi $f: A \to B$ adalah aturan yang memasangkan setiap anggota himpunan $A$ dengan tepat satu anggota himpunan $B$. Fungsi kuadrat memiliki bentuk $f(x) = ax^2 + bx + c$ dengan $a \neq 0$. Komposisi $(f \circ g)(x) = f(g(x))$.

#### Rumus/Konsep
Akar-akar persamaan kuadrat: $x_{1,2} = \dfrac{-b \pm \sqrt{b^2 - 4ac}}{2a}$, dengan diskriminan $D = b^2 - 4ac$ menentukan jenis akar. Nilai maksimum/minimum fungsi kuadrat tercapai di $x = -\frac{b}{2a}$.

#### Contoh
Suatu fungsi $f(x) = 2x + 3$ dan $g(x) = x^2 - 1$. Tentukan $(f \circ g)(2)$.
Langkah: hitung $g(2) = 4 - 1 = 3$, lalu $f(3) = 9$. Jawaban: 9. Perhatikan bahwa $(g \circ f)(2) = (7)^2 - 1 = 48$, sehingga urutan komposisi menentukan hasil.

### Barisan dan Deret

#### Definisi
Definisi: Barisan aritmetika memiliki beda tetap $b$ antar suku; barisan geometri memiliki rasio tetap $r$ antar suku.

#### Rumus/Konsep
Aritmetika: $U_n = a + (n-1)b$, jumlah $n$ suku pertama $S_n = \frac{n}{2}(2a + (n-1)b)$.

Geometri: $U_n = ar^{n-1}$, $S_n = \frac{a(r^n - 1)}{r - 1}$ untuk $r \neq 1$, dan deret tak hingga $S_\infty = \frac{a}{1-r}$ untuk $|r| < 1$.

#### Memodelkan Soal Cerita
Langkah sistematis: (1) identifikasi besaran yang diketahui, (2) tentukan apakah perubahan bersifat tetap (aritmetika) atau berlipat (geometri), (3) tetapkan suku pertama dan banyak suku, (4) susun kalimat matematika, (5) hitung dan periksa kewajaran jawaban.

## Bab 3: Geometri dan Pengukuran

### Bangun Datar dan Bangun Ruang

#### Definisi
Definisi: Bangun datar adalah bangun berdimensi dua yang memiliki luas dan keliling; bangun ruang adalah bangun berdimensi tiga yang memiliki volume dan luas permukaan.

#### Rumus/Konsep
Contoh rumus inti: luas segitiga $L = \frac{1}{2} \cdot a \cdot t$, luas lingkaran $L = \pi r^2$, volume tabung $V = \pi r^2 t$, volume kerucut $V = \frac{1}{3}\pi r^2 t$, volume bola $V = \frac{4}{3}\pi r^3$.

Teorema Pythagoras untuk segitiga siku-siku: $a^2 + b^2 = c^2$, dengan $c$ sisi miring.

### Jarak Antarobjek Geometri

#### Definisi
Definisi: Jarak antara dua titik adalah panjang ruas garis terpendek yang menghubungkan keduanya; jarak titik ke bidang diukur sepanjang garis tegak lurus dari titik tersebut ke bidang.

#### Rumus/Konsep
Jarak dua titik pada bidang koordinat: $d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$.

#### Contoh
Sebuah balok berukuran $6 \times 8 \times 12$. Tentukan panjang diagonal ruangnya.
Langkah: gunakan perluasan Pythagoras: $d = \sqrt{6^2 + 8^2 + 12^2} = \sqrt{36 + 64 + 144} = \sqrt{244} = 2\sqrt{61}$.

#### Strategi menjawab
Selalu gambar sketsa sebelum menghitung. Pada soal jarak dalam bangun ruang, tunjukkan titik-titik yang dilibatkan dan cari segitiga siku-siku yang memuat jarak yang dicari. Soal L3 sering menggabungkan dua konsep, misalnya Pythagoras dua tahap atau potongan bangun ruang.

## Bab 4: Data dan Peluang

### Penyajian Data dan Ukuran Pemusatan

#### Definisi
Definisi: Ukuran pemusatan adalah nilai yang mewakili pusat sebaran data, meliputi mean (rata-rata), median (nilai tengah setelah data diurutkan), dan modus (nilai yang paling sering muncul).

#### Rumus/Konsep
Mean data tunggal: $\bar{x} = \frac{\sum x_i}{n}$. Mean data berkelompok: $\bar{x} = \frac{\sum f_i x_i}{\sum f_i}$, dengan $f_i$ frekuensi dan $x_i$ titik tengah kelas.

#### Contoh
Data: 7, 8, 8, 9, 10. Mean $= \frac{42}{5} = 8{,}4$; median $= 8$ (suku ketiga); modus $= 8$. Perhatikan bahwa satu nilai ekstrem dapat menggeser mean tetapi tidak menggeser median — pemahaman ini sering diuji pada soal L2 berkonteks.

### Peluang, Permutasi, dan Kombinasi

#### Definisi
Definisi: Peluang kejadian $A$ adalah $P(A) = \frac{n(A)}{n(S)}$, dengan $n(A)$ banyak hasil yang menguntungkan dan $n(S)$ banyak seluruh hasil yang mungkin pada ruang sampel $S$.

#### Rumus/Konsep
Permutasi (urutan diperhatikan): $P(n, r) = \frac{n!}{(n-r)!}$.
Kombinasi (urutan tidak diperhatikan): $C(n, r) = \frac{n!}{r!(n-r)!}$.

Kapan memakai kombinasi vs permutasi: gunakan permutasi jika susunan berbeda dihitung sebagai hasil berbeda (misalnya susunan jabatan ketua–wakil); gunakan kombinasi jika hanya keanggotaan yang diperhatikan (misalnya memilih tim tanpa jabatan).

#### Contoh
Dari 5 siswa laki-laki dan 4 siswa perempuan, dipilih 3 siswa untuk tim lomba. Banyak cara memilih yang terdiri atas 2 laki-laki dan 1 perempuan: $C(5,2) \times C(4,1) = 10 \times 4 = 40$ cara.

#### Strategi menjawab
Tanyakan pada diri sendiri: apakah urutan penting? Jika ya, gunakan permutasi; jika tidak, gunakan kombinasi. Untuk peluang gabungan, perjelas apakah kejadian saling lepas atau tidak.

## Bab 5: Trigonometri

### Perbandingan Trigonometri pada Segitiga Siku-Siku

#### Definisi
Definisi: Pada segitiga siku-siku dengan sudut lancip $\alpha$, berlaku $\sin \alpha = \frac{\text{sisi depan}}{\text{sisi miring}}$, $\cos \alpha = \frac{\text{sisi samping}}{\text{sisi miring}}$, dan $\tan \alpha = \frac{\text{sisi depan}}{\text{sisi samping}}$.

#### Rumus/Konsep
Hubungan dasar: $\tan \alpha = \frac{\sin \alpha}{\cos \alpha}$ dan $\sin^2 \alpha + \cos^2 \alpha = 1$.

#### Contoh
Sebuah tangga bersandar pada dinding membentuk sudut $60^\circ$ terhadap tanah. Jika panjang tangga $6$ m, tinggi ujung tangga pada dinding adalah $6 \sin 60^\circ = 6 \times \frac{\sqrt{3}}{2} = 3\sqrt{3} \approx 5{,}2$ m.

Contoh lain: dari puncak menara setinggi $30$ m, sudut depresi ke sebuah perahu adalah $30^\circ$. Jarak perahu dari kaki menara: $\tan 30^\circ = \frac{30}{d}$ sehingga $d = 30\sqrt{3} \approx 51{,}96$ m.

#### Strategi menjawab
Gambar segitiga siku-sikunya, tandai sisi yang diketahui dan ditanya, lalu pilih perbandingan yang memuat keduanya. Ubah sudut elevasi dan depresi menjadi sudut dalam segitiga sebelum menghitung.

## Bab 6: Strategi Menjawab

Dengan alokasi sekitar 3 menit per soal, strategi berikut membantu menjaga efisiensi:

1. Baca soal hingga selesai sekali, tandai besaran yang diketahui dan yang ditanya.
2. Untuk soal L1, hitung langsung dengan rumus yang tepat; jangan menghabiskan waktu mencari jalan pintas.
3. Untuk soal L2 dan L3, buat model matematika dahulu sebelum menghitung — kesalahan terbesar biasanya terjadi pada tahap pemodelan, bukan perhitungan.
4. Untuk soal cerita barisan, geometri, atau trigonometri, buat sketsa kecil; sketsa sering memperlihatkan hubungan yang tidak terlihat dalam teks.
5. Periksa kewajaran hasil: peluang harus antara $0$ dan $1$, panjang sisi harus positif, satuan harus sesuai pertanyaan.
6. Jika macet lebih dari 3 menit, tandai soal dan lanjutkan; kembalilah setelah soal lain selesai.

Alur pemecahan soal cerita dapat dirangkum sebagai berikut:

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#ffffff","primaryBorderColor":"#151515","primaryTextColor":"#151515","lineColor":"#151515","secondaryColor":"#E81C2E"}}}%%
flowchart TD
    A[Baca soal cerita] --> B[Identifikasi diketahui dan ditanya]
    B --> C{Jenis masalah}
    C -->|Perubahan tetap / berlipat| D[Barisan aritmetika / geometri]
    C -->|Hubungan variabel| E[Persamaan atau fungsi]
    C -->|Bentuk dan ukuran| F[Geometri: buat sketsa]
    C -->|Ketidakpastian| G[Peluang: tentukan ruang sampel]
    D --> H[Susun kalimat matematika]
    E --> H
    F --> H
    G --> H
    H --> I[Hitung dan periksa kewajaran]
```

## Latihan

**Soal 1 (Aljabar — barisan geometri):** Sebuah budidaya bakteri setiap 20 menit membelah menjadi dua. Jika mula-mula terdapat 100 bakteri, banyak bakteri setelah 2 jam adalah...
A. 3.200
B. 6.400
C. 12.800
D. 25.600

**Soal 2 (Trigonometri — aplikasi):** Dari titik di tanah, sudut elevasi ke puncak sebuah gedung adalah $45^\circ$. Jarak titik tersebut ke gedung 40 m. Tinggi gedung tersebut adalah...
A. $20\sqrt{2}$ m
B. $40$ m
C. $40\sqrt{2}$ m
D. $80$ m

**Soal 3 (Data dan Peluang — kombinasi):** Dari 6 calon, akan dipilih 4 orang sebagai anggota panitia tanpa jabatan tertentu. Banyak cara pemilihan yang mungkin adalah...
A. 10
B. 15
C. 30
D. 360

### Pembahasan

**Pembahasan 1 (jawaban B):** Setiap 20 menit rasio $r = 2$; dalam 2 jam terdapat $n = \frac{120}{20} = 6$ periode. Banyak bakteri $= 100 \times 2^6 = 100 \times 64 = 6.400$.

**Pembahasan 2 (jawaban B):** $\tan 45^\circ = \frac{t}{40}$ sehingga $t = 40 \times 1 = 40$ m.

**Pembahasan 3 (jawaban B):** Urutan tidak diperhatikan, gunakan kombinasi: $C(6,4) = \frac{6!}{4! \cdot 2!} = \frac{6 \times 5}{2} = 15$ cara.

---
[← Sebelumnya](sma-bahasa-indonesia.md) | [Daftar Isi](index.md) | [Berikutnya →](sma-bahasa-inggris.md)
Sumber: Pusmendik; Permendikdasmen 9/2025; Kepmen 56/2026; Perkaban 045/H/AN/2025.