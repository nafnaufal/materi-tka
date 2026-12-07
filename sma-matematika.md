# Matematika — TKA SMA

> Info format: TKA SMA, Bahasa Indonesia 30 soal, Bahasa Inggris 30 soal, Matematika 25 soal, masing-masing 75 menit; skala skor 200–800 (IRT 2PL). TKA bersifat sukarela, gratis, dan bukan penentu kelulusan.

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
Aturan $a^m\cdot a^n=a^{m+n}$ berasal dari penggabungan faktor yang sama: misalnya, $a^2\cdot a^3=(a\cdot a)(a\cdot a\cdot a)=a^5$. Aturan pembagian menghapus faktor yang sama pada pembilang dan penyebut, sehingga mensyaratkan $a\ne0$. Gunakan penjelasan ini untuk memahami aturan, bukan sekadar menghafalnya.

Untuk pangkat bulat, berlaku $\frac{a^m}{a^n}=a^{m-n}$ dan $a^{-n}=\frac1{a^n}$ dengan $a\ne0$. Untuk akar real, $\sqrt[n]{x}$ terdefinisi jika $x\ge0$ saat $n$ genap; jika $n$ ganjil, $x$ boleh negatif. Rumus $\sqrt a\sqrt b=\sqrt{ab}$ berlaku untuk $a,b\ge0$, sedangkan $\frac{\sqrt a}{\sqrt b}=\sqrt{\frac ab}$ berlaku untuk $a\ge0,b>0$. Rasionalisasi pertama berlaku untuk $b>0$; yang kedua berlaku untuk $b,c\ge0$ dan $b\ne c$. Sifat logaritma berlaku untuk basis $a>0,\ a\ne1$ dan argumen yang positif.

$$a^m \cdot a^n = a^{m+n}, \quad (a^m)^n = a^{mn}$$

$$\sqrt[n]{a^m} = a^{m/n}$$

Rasionalisasi penyebut: $\dfrac{a}{\sqrt{b}} = \dfrac{a\sqrt{b}}{b}$ dan $\dfrac{a}{\sqrt{b}+\sqrt{c}} = \dfrac{a(\sqrt{b}-\sqrt{c})}{b-c}$.

### Pecahan

Pecahan $\frac{a}{b}$ dengan $b \ne 0$ menyatakan $a$ bagian dari $b$ bagian yang sama besar. Penjumlahan dan pengurangan pecahan menuntut penyebut yang sama: $\frac{2}{3} + \frac{1}{4} = \frac{8}{12} + \frac{3}{12} = \frac{11}{12}$. Perkalian pecahan mengalikan pembilang dengan pembilang dan penyebut dengan penyebut: $\frac{2}{3} \times \frac{3}{5} = \frac{6}{15} = \frac{2}{5}$. Pembagian pecahan adalah perkalian dengan kebalikan pembagi: $\frac{2}{3} : \frac{4}{5} = \frac{2}{3} \times \frac{5}{4} = \frac{10}{12} = \frac{5}{6}$.

Pecahan dapat diubah ke desimal dengan membagi pembilang oleh penyebut, dan ke persen dengan mengalikan desimalnya dengan 100%. Contoh: $\frac{3}{8} = 0{,}375 = 37{,}5\%$. Sebaliknya, $0{,}6 = \frac{6}{10} = \frac{3}{5}$. Dalam soal cerita, perhatikan apakah yang ditanyakan bagian dari keseluruhan atau selisihnya: jika $\frac{2}{5}$ dari 250 siswa menyukai olahraga, banyaknya $= \frac{2}{5} \times 250 = 100$ siswa.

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
Definisi: Persamaan linear satu variabel berbentuk $ax+b=c$. Jika $a\ne0$, penyelesaiannya tunggal, yaitu $x=\frac{c-b}{a}$. Jika koefisien variabel nol, persamaan dapat memiliki semua bilangan real sebagai solusi atau tidak memiliki solusi. Pertidaksamaan linear adalah pernyataan yang himpunan penyelesaiannya dapat berupa satu daerah nilai.

#### Rumus/Konsep
Penyelesaian $ax + b = c$ dengan $a \ne 0$ adalah $x = \frac{c-b}{a}$. Pada pertidaksamaan, jika kedua ruas dikalikan atau dibagi bilangan negatif, tanda pertidaksamaan dibalik.

#### Menentukan Himpunan Penyelesaian Pertidaksamaan

Himpunan penyelesaian pertidaksamaan adalah semua nilai variabel yang membuat pernyataan itu benar. Contoh: selesaikan $2x - 3 \ge 7$. Tambahkan 3 ke kedua ruas: $2x \ge 10$, lalu bagi dengan 2: $x \ge 5$. Himpunan penyelesaiannya $\{x \mid x \ge 5\}$, digambarkan pada garis bilangan sebagai arsiran mulai dari 5 ke kanan, dengan titik 5 terisi penuh karena 5 termasuk penyelesaian.

Contoh dengan pembalikan tanda: selesaikan $-3x + 2 < 11$. Kurangkan 2: $-3x < 9$. Bagi dengan $-3$ dan balik tandanya: $x > -3$. Himpunan penyelesaiannya $\{x \mid x > -3\}$; titik $-3$ digambarkan sebagai lingkaran kosong karena $-3$ tidak termasuk penyelesaian. Periksa dengan satu nilai uji, misalnya $x = 0$: $-3 \cdot 0 + 2 = 2 < 11$, benar.

### Fungsi, Fungsi Kuadrat, dan Komposisi

#### Definisi
Definisi: Fungsi $f: A \to B$ adalah aturan yang memasangkan setiap anggota himpunan $A$ dengan tepat satu anggota himpunan $B$. Fungsi kuadrat memiliki bentuk $f(x) = ax^2 + bx + c$ dengan $a \neq 0$. Komposisi $(f \circ g)(x) = f(g(x))$.

#### Rumus/Konsep
Akar-akar persamaan kuadrat: $x_{1,2} = \dfrac{-b \pm \sqrt{b^2 - 4ac}}{2a}$, dengan diskriminan $D = b^2 - 4ac$ menentukan jenis akar. Titik puncak fungsi kuadrat berada pada $x=-\frac{b}{2a}$. Pada domain bilangan real, fungsi memiliki nilai minimum di titik itu jika $a>0$, dan nilai maksimum jika $a<0$.

#### Contoh
Suatu fungsi $f(x) = 2x + 3$ dan $g(x) = x^2 - 1$. Tentukan $(f \circ g)(2)$.
Langkah: hitung $g(2) = 4 - 1 = 3$, lalu $f(3) = 9$. Jawaban: 9. Perhatikan bahwa $(g \circ f)(2) = (7)^2 - 1 = 48$, sehingga urutan komposisi menentukan hasil.

#### Contoh: Fungsi Kuadrat dan Komposisi

Diketahui $f(x) = x^2 - 4x + 3$. Titik puncaknya berada pada $x = -\frac{-4}{2 \cdot 1} = 2$, dan nilai fungsinya $f(2) = 4 - 8 + 3 = -1$. Karena $a = 1 > 0$, parabola membuka ke atas, sehingga $-1$ adalah nilai minimum fungsi. Akar-akarnya diperoleh dari $x^2 - 4x + 3 = 0$, yaitu $(x-1)(x-3) = 0$, sehingga $x = 1$ atau $x = 3$. Diskriminan $D = 16 - 12 = 4 > 0$ memastikan ada dua akar real berbeda, sesuai dengan hasil pemfaktoran.

Komposisi fungsi dibaca dari dalam ke luar. Diketahui $f(x) = 2x + 1$ dan $g(x) = x^2$. Maka $(f \circ g)(x) = f(x^2) = 2x^2 + 1$, sedangkan $(g \circ f)(x) = g(2x+1) = (2x+1)^2 = 4x^2 + 4x + 1$. Kedua hasil berbeda, sehingga urutan komposisi tidak dapat ditukar.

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

#### Jarak Titik ke Garis

Jarak titik ke garis adalah panjang ruas garis tegak lurus dari titik itu ke garis. Pada bidang koordinat, jarak titik $(x_0, y_0)$ ke garis $ax + by + c = 0$ adalah $d = \frac{|ax_0 + by_0 + c|}{\sqrt{a^2 + b^2}}$.

Contoh: jarak titik $(3, 4)$ ke garis $3x + 4y - 10 = 0$ adalah $d = \frac{|3 \cdot 3 + 4 \cdot 4 - 10|}{\sqrt{9 + 16}} = \frac{|15|}{5} = 3$. Pada bangun ruang, jarak titik ke garis dicari dengan membentuk segitiga siku-siku yang memuat titik dan garis itu, lalu memakai Teorema Pythagoras; cara ini sama dengan yang dipakai pada contoh diagonal ruang berikut.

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
Data: 7, 8, 8, 9, 10. Mean $= \frac{42}{5} = 8{,}4$; median $= 8$ (suku ketiga); modus $= 8$. Nilai ekstrem biasanya lebih memengaruhi mean daripada median, tetapi pengaruhnya terhadap median bergantung pada banyak dan susunan data. Pemahaman ini sering diuji pada soal L2 berkonteks.

### Penyajian Data

Data dapat disajikan dalam tabel frekuensi, diagram batang, diagram garis, dan diagram lingkaran. Diagram batang cocok untuk membandingkan banyak kategori; diagram garis cocok untuk melihat perubahan sepanjang waktu; diagram lingkaran cocok untuk menunjukkan bagian terhadap keseluruhan.

Contoh: tabel frekuensi nilai ulangan 20 siswa: nilai 6 muncul 4 kali, 7 muncul 6 kali, 8 muncul 7 kali, 9 muncul 3 kali. Mean $= \frac{6 \cdot 4 + 7 \cdot 6 + 8 \cdot 7 + 9 \cdot 3}{20} = \frac{149}{20} = 7{,}45$. Dalam diagram lingkaran, juring nilai 8 mencakup $\frac{7}{20} \times 100\% = 35\%$ dari keseluruhan. Saat membaca diagram, periksa selalu skala sumbu dan total datanya sebelum menarik simpulan; diagram dengan sumbu yang tidak dimulai dari nol dapat membesar-besarkan perbedaan.

### Peluang, Permutasi, dan Kombinasi

#### Definisi
Definisi: Peluang kejadian $A$ adalah $P(A) = \frac{n(A)}{n(S)}$, dengan $n(A)$ banyak hasil yang menguntungkan dan $n(S)$ banyak seluruh hasil yang mungkin pada ruang sampel $S$.

#### Rumus/Konsep
Permutasi (urutan diperhatikan): $P(n, r) = \frac{n!}{(n-r)!}$.
Kombinasi (urutan tidak diperhatikan): $C(n, r) = \frac{n!}{r!(n-r)!}$.

Kapan memakai kombinasi vs permutasi: gunakan permutasi jika susunan berbeda dihitung sebagai hasil berbeda (misalnya susunan jabatan ketua–wakil); gunakan kombinasi jika hanya keanggotaan yang diperhatikan (misalnya memilih tim tanpa jabatan).

#### Contoh
Dari 5 siswa laki-laki dan 4 siswa perempuan, dipilih 3 siswa untuk tim lomba. Banyak cara memilih yang terdiri atas 2 laki-laki dan 1 perempuan: $C(5,2) \times C(4,1) = 10 \times 4 = 40$ cara.

#### Peluang Gabungan

Untuk dua kejadian $A$ dan $B$, peluang gabungan $P(A \cup B) = P(A) + P(B) - P(A \cap B)$. Pengurangan suku terakhir diperlukan karena hasil yang termasuk kedua kejadian dihitung dua kali.

Contoh: sebuah dadu dilempar sekali. Peluang muncul mata genap atau mata lebih dari 4 adalah $P(\text{genap}) + P(>4) - P(\text{genap dan } >4) = \frac{3}{6} + \frac{2}{6} - \frac{1}{6} = \frac{4}{6} = \frac{2}{3}$. Hasil yang dihitung dua kali adalah mata 6, satu-satunya mata yang genap sekaligus lebih dari 4.

Jika $A$ dan $B$ saling lepas, $P(A \cap B) = 0$ sehingga $P(A \cup B) = P(A) + P(B)$. Jika $A$ dan $B$ saling bebas, $P(A \cap B) = P(A) \times P(B)$; contohnya peluang muncul angka 6 pada dadu dan gambar pada koin adalah $\frac{1}{6} \times \frac{1}{2} = \frac{1}{12}$.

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
3. Untuk soal L2 dan L3, buat model matematika dahulu sebelum menghitung, kesalahan terbesar biasanya terjadi pada tahap pemodelan, bukan perhitungan.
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

**Soal 1 (Aljabar: barisan geometri):** Sebuah budidaya bakteri setiap 20 menit membelah menjadi dua. Jika mula-mula terdapat 100 bakteri, banyak bakteri setelah 2 jam adalah...
A. 3.200
B. 6.400
C. 12.800
D. 25.600

**Soal 2 (Trigonometri: aplikasi):** Dari titik di tanah, sudut elevasi ke puncak sebuah gedung adalah $45^\circ$. Jarak titik tersebut ke gedung 40 m. Tinggi gedung tersebut adalah...
A. $20\sqrt{2}$ m
B. $40$ m
C. $40\sqrt{2}$ m
D. $80$ m

**Soal 3 (Data dan Peluang: kombinasi):** Dari 6 calon, akan dipilih 4 orang sebagai anggota panitia tanpa jabatan tertentu. Banyak cara pemilihan yang mungkin adalah...
A. 10
B. 15
C. 30
D. 360

### Pembahasan

**Pembahasan 1 (jawaban B):** Setiap 20 menit rasio $r = 2$; dalam 2 jam terdapat $n = \frac{120}{20} = 6$ periode. Banyak bakteri $= 100 \times 2^6 = 100 \times 64 = 6.400$.

**Pembahasan 2 (jawaban B):** $\tan 45^\circ = \frac{t}{40}$ sehingga $t = 40 \times 1 = 40$ m.

**Pembahasan 3 (jawaban B):** Urutan tidak diperhatikan, gunakan kombinasi: $C(6,4) = \frac{6!}{4! \cdot 2!} = \frac{6 \times 5}{2} = 15$ cara.

**Soal 4 (MCMA: Bilangan dan Aljabar):** Manakah pernyataan berikut yang benar? (Pilih semua jawaban yang benar.)
A. $\frac{3}{4} + \frac{1}{2} = \frac{5}{4}$
B. $2^{-3} = \frac{1}{8}$
C. Himpunan penyelesaian $3x - 5 < 7$ adalah $x < 4$.
D. $\log 1000 = 2$

**Soal 5 (Benar/Salah: Geometri, Data, dan Trigonometri):** Nilai kebenaran pernyataan berikut.
1. Jarak titik $(0, 0)$ ke garis $3x + 4y - 10 = 0$ adalah 2.
2. Jika $\sin \alpha = \frac{3}{5}$ dengan $\alpha$ sudut lancip, maka $\cos \alpha = \frac{4}{5}$.
3. Median data 4, 6, 9, 10, 21 adalah 9, dan mean data itu lebih besar daripada mediannya.
4. $C(5, 2) = P(5, 2)$ karena keduanya menghitung cara memilih 2 dari 5.

### Pembahasan

**Pembahasan 4 (jawaban A, B, dan C):** A benar karena $\frac{3}{4} + \frac{2}{4} = \frac{5}{4}$. B benar karena $2^{-3} = \frac{1}{2^3} = \frac{1}{8}$. C benar karena $3x < 12$ sehingga $x < 4$. D salah karena $\log 1000 = \log 10^3 = 3$.

**Pembahasan 5 (jawaban: 1 Benar, 2 Benar, 3 Benar, 4 Salah):** 1 benar karena $d = \frac{|-10|}{\sqrt{9+16}} = \frac{10}{5} = 2$. 2 benar karena $\cos^2 \alpha = 1 - \frac{9}{25} = \frac{16}{25}$ dan $\cos \alpha$ positif untuk sudut lancip. 3 benar karena median adalah suku tengah 9, sedangkan mean $= \frac{50}{5} = 10 > 9$. 4 salah karena kombinasi tidak memperhatikan urutan sedangkan permutasi memperhatikan: $C(5,2) = 10$, $P(5,2) = 20$.

---
[← Sebelumnya](sma-bahasa-indonesia.md) | [Daftar Isi](index.md) | [Berikutnya →](sma-bahasa-inggris.md)
Sumber: Pusmendik; Permendikdasmen 9/2025; Kepmen 56/2026; Perkaban 045/H/AN/2025.