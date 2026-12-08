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
Untuk bilangan real $a$ dan bilangan bulat positif $n$, $a^n = a \times a \times \cdots \times a$ (faktor $a$ sebanyak $n$ kali), dan $a^{1/n} = \sqrt[n]{a}$ disebut bentuk akar ke-$n$ dari $a$.

#### Rumus/Konsep
Aturan $a^m\cdot a^n=a^{m+n}$ berasal dari penggabungan faktor yang sama: misalnya, $a^2\cdot a^3=(a\cdot a)(a\cdot a\cdot a)=a^5$. Aturan pembagian menghapus faktor yang sama pada pembilang dan penyebut, sehingga mensyaratkan $a\ne0$. Gunakan penjelasan ini untuk memahami aturan, bukan sekadar menghafalnya.

Untuk pangkat bulat, berlaku $\frac{a^m}{a^n}=a^{m-n}$ dan $a^{-n}=\frac1{a^n}$ dengan $a\ne0$. Untuk akar real, $\sqrt[n]{x}$ terdefinisi jika $x\ge0$ saat $n$ genap; jika $n$ ganjil, $x$ boleh negatif. Rumus $\sqrt a\sqrt b=\sqrt{ab}$ berlaku untuk $a,b\ge0$, sedangkan $\frac{\sqrt a}{\sqrt b}=\sqrt{\frac ab}$ berlaku untuk $a\ge0,b>0$. Rasionalisasi pertama berlaku untuk $b>0$; yang kedua berlaku untuk $b,c\ge0$ dan $b\ne c$. Sifat logaritma berlaku untuk basis $a>0,\ a\ne1$ dan argumen yang positif.

$$a^m \cdot a^n = a^{m+n}, \quad (a^m)^n = a^{mn}$$

$$\sqrt[n]{a^m} = a^{m/n}$$

Rasionalisasi penyebut: $\dfrac{a}{\sqrt{b}} = \dfrac{a\sqrt{b}}{b}$ dan $\dfrac{a}{\sqrt{b}+\sqrt{c}} = \dfrac{a(\sqrt{b}-\sqrt{c})}{b-c}$.

### Pecahan

Pecahan $\frac{a}{b}$ dengan $b \ne 0$ menyatakan $a$ bagian dari $b$ bagian yang sama besar. Penjumlahan dan pengurangan pecahan menuntut penyebut yang sama: $\frac{2}{3} + \frac{1}{4} = \frac{8}{12} + \frac{3}{12} = \frac{11}{12}$. Perkalian pecahan mengalikan pembilang dengan pembilang dan penyebut dengan penyebut: $\frac{2}{3} \times \frac{3}{5} = \frac{6}{15} = \frac{2}{5}$. Pembagian pecahan adalah perkalian dengan kebalikan pembagi: $\frac{2}{3} : \frac{4}{5} = \frac{2}{3} \times \frac{5}{4} = \frac{10}{12} = \frac{5}{6}$.

Pecahan dapat diubah ke desimal dengan membagi pembilang oleh penyebut, dan ke persen dengan mengalikan desimalnya dengan 100%. Contoh: $\frac{3}{8} = 0{,}375 = 37{,}5$%. Sebaliknya, $0{,}6 = \frac{6}{10} = \frac{3}{5}$. Dalam soal cerita, perhatikan apakah yang ditanyakan bagian dari keseluruhan atau selisihnya: jika $\frac{2}{5}$ dari 250 siswa menyukai olahraga, banyaknya $= \frac{2}{5} \times 250 = 100$ siswa.

Contoh L2 (pecahan dari sisa): sebuah toko menerima 240 kg beras. Pada hari pertama terjual $\frac{3}{8}$ dari seluruh beras, lalu pada hari kedua terjual $\frac{2}{5}$ dari sisanya. Berapa kg beras yang tersisa?

**Penyelesaian:**
1. Hari pertama: $\frac{3}{8} \times 240 = 90$ kg terjual, sehingga sisanya $240 - 90 = 150$ kg.
2. Hari kedua: $\frac{2}{5} \times 150 = 60$ kg terjual.
3. Sisa akhir: $150 - 60 = 90$ kg.

Periksa kewajaran: total terjual $90 + 60 = 150$ kg, kurang dari 240 kg, dan sisa 90 kg masuk akal karena hari kedua hanya mengambil $\frac{2}{5}$ dari sisa, bukan dari keseluruhan.

### Logaritma

#### Definisi
Jika $a > 0$, $a \neq 1$, dan $b > 0$, maka $\log_a b = c$ jika dan hanya jika $a^c = b$.

#### Rumus/Konsep
Sifat-sifat logaritma:

$$\log_a (MN) = \log_a M + \log_a N, \quad \log_a \frac{M}{N} = \log_a M - \log_a N$$

$$\log_a M^n = n \log_a M, \quad \log_a b = \frac{\log_c b}{\log_c a}$$

#### Contoh
Sederhanakan $\log 4 + \log 25 - \log 2$.
Langkah: gabungkan dengan sifat perkalian dan pembagian: $\log \frac{4 \times 25}{2} = \log 50 = 2 - \log 2$ karena $50 = 100/2$. Jika soal meminta nilai dengan $\log 2 = 0{,}301$, hasilnya $2 - 0{,}301 = 1{,}699$.

#### Strategi menjawab
Soal L2 sering menyamarkan sifat pangkat dan logaritma dalam satu ekspresi. Ubah semua basis ke basis prima atau basis yang sama sebelum menggabungkan. Untuk pecahan campuran, konversi ke pecahan biasa terlebih dahulu agar operasi konsisten.

### Penurunan Sifat Logaritma dan Bilangan Rasional

#### 1. Menurunkan Sifat Logaritma Perkalian

Sifat logaritma bukan sekadar aturan hafalan. Sifat tersebut dapat diturunkan langsung dari definisi logaritma dan sifat pangkat. Perhatikan penurunan berikut.

Misalkan $\log_a M = p$ dan $\log_a N = q$, dengan $a > 0$, $a \ne 1$, serta $M, N > 0$. Langkah penurunannya:

1. Dari definisi logaritma, $M = a^p$ dan $N = a^q$.
2. Kalikan kedua persamaan: $MN = a^p \cdot a^q = a^{p+q}$.
3. Karena $MN = a^{p+q}$, menurut definisi logaritma diperoleh $\log_a(MN) = p + q$.
4. Substitusikan kembali $p = \log_a M$ dan $q = \log_a N$:

$$\log_a(MN) = \log_a M + \log_a N$$

Jadi, sifat logaritma perkalian sebenarnya berasal dari sifat pangkat $a^p \cdot a^q = a^{p+q}$. Dengan cara serupa, sifat pembagian dan perpangkatan logaritma juga dapat diturunkan.

#### 2. Contoh: Menghitung Logaritma dengan Rumus Ganti Basis

Hitunglah $\log_3 5$ dengan menggunakan rumus ganti basis, diketahui $\log 3 = 0{,}477$ dan $\log 5 = 0{,}699$.

**Penyelesaian:**

1. Gunakan rumus ganti basis: $\log_3 5 = \dfrac{\log 5}{\log 3}$.
2. Dengan $\log 5 = 0{,}699$ dan $\log 3 = 0{,}477$, diperoleh $\dfrac{0{,}699}{0{,}477} \approx 1{,}465$.
3. Periksa: $3^{1{,}465} \approx 5$, karena $1{,}465 \times \log 3 \approx 1{,}465 \times 0{,}477 = 0{,}699 = \log 5$.

Jadi, $\log_3 5 \approx 1{,}465$.

#### 3. Bilangan Rasional dan Irasional

#### Definisi

Bilangan rasional adalah bilangan yang dapat ditulis sebagai pecahan dua bilangan bulat, yaitu $\frac{p}{q}$ dengan $p, q$ bilangan bulat dan $q \ne 0$. Bilangan irasional adalah bilangan yang tidak dapat ditulis demikian.

Contoh bilangan rasional:

- $0{,}75 = \frac{3}{4}$
- $0{,}\overline{3} = \frac{1}{3}$

Contoh bilangan irasional:

- $\sqrt{2}$
- $\pi$

Mengapa $\sqrt{2}$ irasional? Hal itu dapat dibuktikan dengan kontradiksi: andaikan $\sqrt{2} = \frac{p}{q}$ dengan $p, q$ bilangan bulat positif yang relatif prima, maka $p^2 = 2q^2$, sehingga $p^2$ genap dan $p$ genap. Tulis $p = 2k$; maka $4k^2 = 2q^2$, sehingga $q^2 = 2k^2$ dan $q$ genap pula. Padahal $p$ dan $q$ relatif prima, jadi keduanya tidak mungkin sama-sama genap — kontradiksi. Karena itu $\sqrt{2}$ tidak dapat ditulis sebagai pecahan dua bilangan bulat. Akibatnya, desimal $\sqrt{2}$ tidak berakhir dan tidak berulang. Sebaliknya, setiap bilangan yang desimalnya berakhir atau berulang selalu dapat dinyatakan sebagai pecahan, sehingga termasuk bilangan rasional.

## Bab 2: Aljabar

### Persamaan dan Pertidaksamaan Linear

#### Definisi
Persamaan linear satu variabel berbentuk $ax+b=c$. Jika $a\ne0$, penyelesaiannya tunggal, yaitu $x=\frac{c-b}{a}$. Jika koefisien variabel nol, persamaan dapat memiliki semua bilangan real sebagai solusi atau tidak memiliki solusi. Pertidaksamaan linear adalah kalimat terbuka yang memuat tanda $<$, $\le$, $>$, atau $\ge$; himpunan penyelesaiannya berupa satu daerah nilai.

#### Rumus/Konsep
Penyelesaian $ax + b = c$ dengan $a \ne 0$ adalah $x = \frac{c-b}{a}$. Pada pertidaksamaan, jika kedua ruas dikalikan atau dibagi bilangan negatif, tanda pertidaksamaan dibalik.

#### Menentukan Himpunan Penyelesaian Pertidaksamaan

Himpunan penyelesaian pertidaksamaan adalah semua nilai variabel yang membuat pernyataan itu benar. Contoh: selesaikan $2x - 3 \ge 7$. Tambahkan 3 ke kedua ruas: $2x \ge 10$, lalu bagi dengan 2: $x \ge 5$. Himpunan penyelesaiannya $\{x \mid x \ge 5\}$, digambarkan pada garis bilangan sebagai arsiran mulai dari 5 ke kanan, dengan titik 5 terisi penuh karena 5 termasuk penyelesaian.

Contoh dengan pembalikan tanda: selesaikan $-3x + 2 < 11$. Kurangkan 2: $-3x < 9$. Bagi dengan $-3$ dan balik tandanya: $x > -3$. Himpunan penyelesaiannya $\{x \mid x > -3\}$; titik $-3$ digambarkan sebagai lingkaran kosong karena $-3$ tidak termasuk penyelesaian. Periksa dengan satu nilai uji, misalnya $x = 0$: $-3 \cdot 0 + 2 = 2 < 11$, benar.

### Fungsi, Fungsi Kuadrat, dan Komposisi

#### Definisi
Fungsi $f: A \to B$ adalah aturan yang memasangkan setiap anggota himpunan $A$ dengan tepat satu anggota himpunan $B$. Fungsi kuadrat memiliki bentuk $f(x) = ax^2 + bx + c$ dengan $a \neq 0$. Komposisi $(f \circ g)(x) = f(g(x))$.

#### Rumus/Konsep
Akar-akar persamaan kuadrat: $x_{1,2} = \dfrac{-b \pm \sqrt{b^2 - 4ac}}{2a}$, dengan diskriminan $D = b^2 - 4ac$ menentukan jenis akar. Titik puncak fungsi kuadrat berada pada $x=-\frac{b}{2a}$. Pada domain bilangan real, fungsi memiliki nilai minimum di titik itu jika $a>0$, dan nilai maksimum jika $a<0$.

#### Contoh
Suatu fungsi $f(x) = 2x + 3$ dan $g(x) = x^2 - 1$. Tentukan $(f \circ g)(2)$.
Langkah: hitung $g(2) = 4 - 1 = 3$, lalu $f(3) = 2 \times 3 + 3 = 9$. Jawaban: 9. Perhatikan bahwa $(g \circ f)(2) = (7)^2 - 1 = 48$, sehingga urutan komposisi menentukan hasil.

#### Contoh: Fungsi Kuadrat dan Komposisi

Diketahui $f(x) = x^2 - 4x + 3$. Titik puncaknya berada pada $x = -\frac{-4}{2 \cdot 1} = 2$, dan nilai fungsinya $f(2) = 4 - 8 + 3 = -1$. Karena $a = 1 > 0$, parabola membuka ke atas, sehingga $-1$ adalah nilai minimum fungsi. Akar-akarnya diperoleh dari $x^2 - 4x + 3 = 0$, yaitu $(x-1)(x-3) = 0$, sehingga $x = 1$ atau $x = 3$. Diskriminan $D = 16 - 12 = 4 > 0$ memastikan ada dua akar real berbeda, sesuai dengan hasil pemfaktoran.

Komposisi fungsi dibaca dari dalam ke luar. Diketahui $f(x) = 2x + 1$ dan $g(x) = x^2$. Maka $(f \circ g)(x) = f(x^2) = 2x^2 + 1$, sedangkan $(g \circ f)(x) = g(2x+1) = (2x+1)^2 = 4x^2 + 4x + 1$. Kedua hasil berbeda, sehingga urutan komposisi tidak dapat ditukar.

### Barisan dan Deret

#### Definisi
Barisan aritmetika memiliki beda tetap $b$ antar suku; barisan geometri memiliki rasio tetap $r$ antar suku.

#### Rumus/Konsep
Aritmetika: $U_n = a + (n-1)b$, jumlah $n$ suku pertama $S_n = \frac{n}{2}(2a + (n-1)b)$.

Geometri: $U_n = ar^{n-1}$, $S_n = \frac{a(r^n - 1)}{r - 1}$ untuk $r \neq 1$, dan deret tak hingga $S_\infty = \frac{a}{1-r}$ untuk $|r| < 1$.

Intuisi rumus jumlah deret: pada deret aritmetika, pasangan suku pertama dan suku terakhir, suku kedua dan suku kedua terakhir, dan seterusnya selalu berjumlah sama, yaitu $a + U_n$. Ada $\frac{n}{2}$ pasangan seperti itu, sehingga $S_n = \frac{n}{2}(a + U_n) = \frac{n}{2}(2a + (n-1)b)$. Pada deret geometri, kalikan $S_n = a + ar + \dots + ar^{n-1}$ dengan $r$, lalu kurangkan dari $S_n$ semula: semua suku tengah saling menghapus dan tersisa $S_n - rS_n = a - ar^n$, sehingga $S_n = \frac{a(r^n - 1)}{r - 1}$.

#### Memodelkan Soal Cerita
Langkah sistematis: (1) identifikasi besaran yang diketahui, (2) tentukan apakah perubahan bersifat tetap (aritmetika) atau berlipat (geometri), (3) tetapkan suku pertama dan banyak suku, (4) susun kalimat matematika, (5) hitung dan periksa kewajaran jawaban.

#### Contoh: Memodelkan Tabungan Berlipat

Seorang siswa menabung Rp100.000,00 pada bulan pertama, lalu setiap bulan berikutnya menabung dua kali lipat dari bulan sebelumnya. Berapa total tabungannya setelah 5 bulan?

**Penyelesaian mengikuti kelima langkah:**
1. Diketahui: tabungan bulan pertama Rp100.000,00; tiap bulan berikutnya dua kali lipat bulan sebelumnya; ditanyakan total setelah 5 bulan.
2. Perubahan bersifat berlipat, jadi barisan geometri.
3. Suku pertama $a = 100.000$, rasio $r = 2$, banyak suku $n = 5$.
4. Kalimat matematika: $S_5 = \frac{a(r^5 - 1)}{r - 1}$.
5. Hitung: $S_5 = \frac{100.000 \times (2^5 - 1)}{2 - 1} = 100.000 \times 31 = 3.100.000$. Periksa kewajaran: $100.000 + 200.000 + 400.000 + 800.000 + 1.600.000 = 3.100.000$, cocok.

Jadi, total tabungan setelah 5 bulan adalah Rp3.100.000,00.

### Menghitung Jumlah Deret

#### Contoh 1: Deret Aritmetika

Hitunglah jumlah $2 + 5 + 8 + \dots + 29$.

**Penyelesaian:**

1. Suku pertama $a = 2$ dan beda $b = 3$.
2. Tentukan banyak suku: $29 = 2 + (n-1) \times 3$, sehingga $(n-1) \times 3 = 27$ dan $n = 10$.
3. Jumlah sepuluh suku pertama:

$$S_{10} = \frac{10}{2} \times (2 + 29) = 5 \times 31 = 155$$

Jadi, jumlah deret tersebut adalah $155$.

#### Contoh 2: Deret Geometri

Hitunglah jumlah $3 + 6 + 12 + 24 + 48$.

**Penyelesaian:**

1. Suku pertama $a = 3$, rasio $r = 2$, banyak suku $n = 5$.
2. Gunakan rumus jumlah deret geometri:

$$S_5 = \frac{3 \times (2^5 - 1)}{2 - 1} = 3 \times 31 = 93$$

3. Periksa dengan menjumlahkan langsung: $3 + 6 + 12 + 24 + 48 = 93$, benar.

Jadi, jumlah deret tersebut adalah $93$.

#### Contoh 3: Deret Geometri Tak Hingga

Hitunglah jumlah $16 + 8 + 4 + \dots$

**Penyelesaian:**

1. Suku pertama $a = 16$ dan rasio $r = \frac{1}{2}$.
2. Karena $|r| = \frac{1}{2} < 1$, jumlah tak hingga dapat dihitung:

$$S_\infty = \frac{16}{1 - \frac{1}{2}} = \frac{16}{\frac{1}{2}} = 32$$

Jadi, jumlah tak hingganya adalah $32$.

**Catatan penting:** rumus jumlah tak hingga hanya berlaku bila $|r| < 1$. Bila $|r| \ge 1$, deret tidak memiliki jumlah hingga karena suku-sukunya tidak mengecil menuju nol.

## Bab 3: Geometri dan Pengukuran

### Bangun Datar dan Bangun Ruang

#### Definisi
Bangun datar adalah bangun berdimensi dua yang memiliki luas dan keliling; bangun ruang adalah bangun berdimensi tiga yang memiliki volume dan luas permukaan.

#### Rumus/Konsep
Contoh rumus inti: luas segitiga $L = \frac{1}{2} \cdot a \cdot t$, luas lingkaran $L = \pi r^2$, volume tabung $V = \pi r^2 t$, volume kerucut $V = \frac{1}{3}\pi r^2 t$, volume bola $V = \frac{4}{3}\pi r^3$.

Teorema Pythagoras untuk segitiga siku-siku: $a^2 + b^2 = c^2$, dengan $c$ sisi miring.

Penurunan lewat luas persegi: buatlah persegi bersisi $a+b$ dan letakkan empat segitiga siku-siku bersisi tegak $a$ dan $b$ di keempat sudutnya, sehingga di tengah terbentuk persegi bersisi $c$. Luas persegi besar adalah $(a+b)^2 = a^2 + 2ab + b^2$. Luas yang sama juga dapat dihitung sebagai luas persegi tengah ditambah luas keempat segitiga, yaitu $c^2 + 4 \times \frac{1}{2}ab = c^2 + 2ab$. Menyamakan keduanya dan mengurangkan $2ab$ dari kedua ruas diperoleh $a^2 + b^2 = c^2$.

### Jarak Antarobjek Geometri

#### Definisi
Jarak antara dua titik adalah panjang ruas garis terpendek yang menghubungkan keduanya; jarak titik ke bidang diukur sepanjang garis tegak lurus dari titik tersebut ke bidang.

#### Rumus/Konsep
Jarak dua titik pada bidang koordinat: $d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$.

#### Jarak Titik ke Garis

Jarak titik ke garis adalah panjang ruas garis tegak lurus dari titik itu ke garis. Pada bidang koordinat, jarak titik $(x_0, y_0)$ ke garis $ax + by + c = 0$ adalah $d = \frac{|ax_0 + by_0 + c|}{\sqrt{a^2 + b^2}}$.

Contoh: jarak titik $(3, 4)$ ke garis $3x + 4y - 10 = 0$ adalah $d = \frac{|3 \cdot 3 + 4 \cdot 4 - 10|}{\sqrt{9 + 16}} = \frac{|15|}{5} = 3$.

Intuisi rumusnya: jarak titik ke garis adalah panjang ruas garis tegak lurus dari titik itu ke garis. Rumus di atas dapat diturunkan dengan membentuk segitiga siku-siku antara titik, garis, dan proyeksi tegak lurus titik pada garis, lalu memakai Teorema Pythagoras; penyebut $\sqrt{a^2 + b^2}$ adalah panjang vektor normal garis $ax + by + c = 0$, sedangkan pembilang $|ax_0 + by_0 + c|$ mengukur seberapa jauh titik itu dari garis sepanjang arah normal tersebut. Pada bangun ruang, jarak titik ke garis dicari dengan membentuk segitiga siku-siku yang memuat titik dan garis itu, lalu memakai Teorema Pythagoras; cara ini sama dengan yang dipakai pada contoh diagonal ruang berikut.

#### Contoh
Sebuah balok berukuran $6 \times 8 \times 12$. Tentukan panjang diagonal ruangnya.
Langkah: gunakan perluasan Pythagoras: $d = \sqrt{6^2 + 8^2 + 12^2} = \sqrt{36 + 64 + 144} = \sqrt{244} = 2\sqrt{61}$.

#### Strategi menjawab
Selalu gambar sketsa sebelum menghitung. Pada soal jarak dalam bangun ruang, tunjukkan titik-titik yang dilibatkan dan cari segitiga siku-siku yang memuat jarak yang dicari. Soal L3 sering menggabungkan dua konsep, misalnya Pythagoras dua tahap atau potongan bangun ruang.

### Luas Bangun Datar Gabungan dan Luas Permukaan Bangun Ruang

#### Contoh 1: Luas Bangun Datar Gabungan

Sebuah bangun gabungan terdiri atas persegi panjang berukuran 12 cm x 8 cm dan setengah lingkaran berjari-jari 4 cm yang menempel pada sisi lebarnya. Gunakan $\pi = 3{,}14$.

**Penyelesaian:**

1. Luas persegi panjang: $12 \times 8 = 96$ cm$^2$.
2. Luas setengah lingkaran: $\frac{1}{2} \times 3{,}14 \times 4^2 = \frac{1}{2} \times 3{,}14 \times 16 = 25{,}12$ cm$^2$.
3. Luas gabungan: $96 + 25{,}12 = 121{,}12$ cm$^2$.

#### Contoh 2: Luas Permukaan Kubus

Kubus memiliki rusuk 5 cm. Luas permukaannya adalah $6 \times 5^2 = 6 \times 25 = 150$ cm$^2$.

#### Contoh 3: Luas Permukaan Tabung

Tabung memiliki jari-jari 7 cm dan tinggi 10 cm. Gunakan $\pi = \frac{22}{7}$.

**Penyelesaian:**

1. Luas permukaan tabung terdiri atas dua lingkaran alas dan selimut berbentuk persegi panjang, sehingga $L = 2\pi r(r + t)$.
2. Substitusikan nilai:

$$L = 2 \times \frac{22}{7} \times 7 \times (7 + 10) = 2 \times 22 \times 17 = 748 \text{ cm}^2$$

### Jarak Titik ke Bidang

#### Definisi

Jarak titik ke bidang adalah panjang ruas garis tegak lurus dari titik itu ke bidang. Pada limas, jarak titik puncak ke bidang alas sama dengan tinggi limas.

#### Contoh Kerja

Limas segiempat beraturan T.ABCD memiliki alas persegi berukuran 6 cm x 6 cm dan panjang setiap rusuk tegak 5 cm. Tentukan jarak titik T ke bidang alas ABCD.

**Penyelesaian:**

1. Panjang diagonal alas: $6\sqrt{2}$ cm.
2. Jarak titik A ke titik tengah diagonal: $\frac{1}{2} \times 6\sqrt{2} = 3\sqrt{2}$ cm.
3. Segitiga siku-siku yang memuat titik T, titik tengah diagonal, dan titik A memberikan tinggi:

$$h = \sqrt{5^2 - (3\sqrt{2})^2} = \sqrt{25 - 18} = \sqrt{7} \text{ cm}$$

Jadi, jarak titik T ke bidang alas ABCD adalah $\sqrt{7}$ cm (sekitar 2,65 cm).

### Jarak Garis ke Garis dan Bidang ke Bidang

#### Jarak Dua Garis Bersilangan

Dua garis bersilangan adalah dua garis yang tidak berpotongan dan tidak terletak pada satu bidang. Jaraknya adalah panjang ruas garis tegak lurus yang menghubungkan keduanya. Cara yang sering dipakai: jarak dua garis bersilangan sama dengan jarak sembarang titik pada salah satu garis ke bidang yang memuat garis lainnya dan sejajar dengan garis pertama.

#### Contoh: Jarak Dua Garis Bersilangan

Pada kubus ABCD.EFGH dengan rusuk 6 cm, tentukan jarak garis AB ke garis FG.

**Penyelesaian:**
1. Garis AB dan FG bersilangan: keduanya tidak berpotongan dan tidak terletak pada satu bidang.
2. Bidang alas ABCD memuat garis AB dan sejajar dengan garis FG, karena FG sejajar dengan sisi AD yang terletak pada bidang ABCD.
3. Jadi, jarak AB ke FG sama dengan jarak sembarang titik pada FG, misalnya titik F, ke bidang ABCD, yaitu sama dengan tinggi kubus, 6 cm.

Jadi, jarak garis AB ke garis FG adalah 6 cm.

#### Jarak Dua Bidang Sejajar

Jarak dua bidang sejajar adalah panjang ruas garis tegak lurus yang menghubungkan keduanya, diukur dari sembarang titik pada salah satu bidang ke bidang lainnya.

#### Contoh: Jarak Dua Bidang Sejajar

Pada balok ABCD.EFGH dengan AB = 6 cm, BC = 8 cm, dan AE = 12 cm, tentukan jarak bidang ABFE ke bidang DCGH.

**Penyelesaian:**
1. Bidang ABFE dan bidang DCGH sejajar karena keduanya memuat rusuk-rusuk tegak yang sejajar dan sisi-sisinya yang berhadapan sejajar.
2. Jarak kedua bidang diukur sepanjang garis yang tegak lurus keduanya, misalnya ruas BC yang menghubungkan titik B pada bidang ABFE ke titik C pada bidang DCGH.
3. Panjang BC = 8 cm.

Jadi, jarak bidang ABFE ke bidang DCGH adalah 8 cm.

## Bab 4: Data dan Peluang

### Penyajian Data dan Ukuran Pemusatan

#### Definisi
Ukuran pemusatan adalah nilai yang mewakili pusat sebaran data, meliputi mean (rata-rata), median (nilai tengah setelah data diurutkan), dan modus (nilai yang paling sering muncul).

#### Rumus/Konsep
Mean data tunggal: $\bar{x} = \frac{\sum x_i}{n}$. Mean data berkelompok: $\bar{x} = \frac{\sum f_i x_i}{\sum f_i}$, dengan $f_i$ frekuensi dan $x_i$ titik tengah kelas.

#### Contoh
Data: 7, 8, 8, 9, 10. Mean $= \frac{42}{5} = 8{,}4$; median $= 8$ (suku ketiga); modus $= 8$. Nilai ekstrem biasanya lebih memengaruhi mean daripada median, tetapi pengaruhnya terhadap median bergantung pada banyak dan susunan data. Pemahaman ini sering diuji pada soal L2 berkonteks.

Contoh data berkelompok: nilai ulangan 20 siswa disajikan dalam kelas interval: 60–64 muncul 4 kali, 65–69 muncul 6 kali, 70–74 muncul 10 kali. Titik tengah tiap kelas adalah 62, 67, dan 72. Mean $= \frac{62 \cdot 4 + 67 \cdot 6 + 72 \cdot 10}{20} = \frac{248 + 402 + 720}{20} = \frac{1370}{20} = 68{,}5$.

### Penyajian Data

Data dapat disajikan dalam tabel frekuensi, diagram batang, diagram garis, dan diagram lingkaran. Diagram batang cocok untuk membandingkan banyak kategori; diagram garis cocok untuk melihat perubahan sepanjang waktu; diagram lingkaran cocok untuk menunjukkan bagian terhadap keseluruhan.

Contoh: tabel frekuensi nilai ulangan 20 siswa: nilai 6 muncul 4 kali, 7 muncul 6 kali, 8 muncul 7 kali, 9 muncul 3 kali. Mean $= \frac{6 \cdot 4 + 7 \cdot 6 + 8 \cdot 7 + 9 \cdot 3}{20} = \frac{149}{20} = 7{,}45$. Dalam diagram lingkaran, juring nilai 8 mencakup $\frac{7}{20} \times 100 = 35$% dari keseluruhan. Saat membaca diagram, periksa selalu skala sumbu dan total datanya sebelum menarik simpulan; diagram dengan sumbu yang tidak dimulai dari nol dapat membesar-besarkan perbedaan.

Contoh membaca diagram batang: diagram batang berikut menyajikan banyak pengunjung perpustakaan selama lima hari: Senin 120, Selasa 150, Rabu 90, Kamis 180, Jumat 140. Dari tinggi batangnya terbaca: pengunjung terbanyak pada Kamis (180 orang) dan paling sedikit pada Rabu (90 orang); selisihnya $180 - 90 = 90$ orang. Trennya naik-turun: naik dari Senin ke Selasa, turun tajam ke Rabu, lalu naik ke Kamis dan turun lagi ke Jumat.

Soal interpretasi: berdasarkan diagram tersebut, pernyataan yang benar adalah ....
- A. Pengunjung selalu naik setiap hari.
- B. Pengunjung Jumat lebih banyak daripada Selasa.
- C. Selisih pengunjung Kamis dan Rabu adalah 90 orang.
- D. Pengunjung Senin paling sedikit.

**Kunci: C.** A salah karena pengunjung turun dari Selasa ke Rabu dan dari Kamis ke Jumat. B salah karena Jumat 140 orang, lebih sedikit daripada Selasa 150 orang. D salah karena pengunjung paling sedikit adalah Rabu (90 orang), bukan Senin (120 orang).

### Peluang, Permutasi, dan Kombinasi

#### Definisi
Jika semua hasil dalam ruang sampel sama mungkin, peluang kejadian $A$ adalah $P(A)=\frac{n(A)}{n(S)}$, dengan $n(A)$ banyak hasil yang mendukung $A$ dan $n(S)$ banyak seluruh hasil yang mungkin pada ruang sampel $S$; jika hasil-hasilnya tidak sama mungkin, peluang $A$ dihitung dengan menjumlahkan peluang hasil-hasil yang mendukung $A$.

Contoh: sebuah dadu tidak setimbang dengan peluang muncul mata 6 sebesar 0,3 dan peluang tiap mata lain 0,14. Peluang muncul mata genap adalah peluang mata 2 ditambah peluang mata 4 ditambah peluang mata 6, yaitu $0{,}14 + 0{,}14 + 0{,}3 = 0{,}58$, bukan $\frac{3}{6}$. Rumus $\frac{n(A)}{n(S)}$ tidak berlaku di sini karena keenam hasil tidak sama mungkin.

Peluang komplemen kejadian $A$, yaitu kejadian tidak $A$, adalah $P(\text{tidak } A) = 1 - P(A)$. Contohnya, peluang muncul mata 6 pada sebuah dadu adalah $\frac{1}{6}$, sehingga peluang tidak muncul mata 6 adalah $1 - \frac{1}{6} = \frac{5}{6}$.

#### Rumus/Konsep
Permutasi (urutan diperhatikan): $P(n, r) = \frac{n!}{(n-r)!}$.
Kombinasi (urutan tidak diperhatikan): $C(n, r) = \frac{n!}{r!(n-r)!}$.

Kapan memakai kombinasi vs permutasi: gunakan permutasi jika susunan berbeda dihitung sebagai hasil berbeda (misalnya susunan jabatan ketua–wakil); gunakan kombinasi jika hanya keanggotaan yang diperhatikan (misalnya memilih tim tanpa jabatan).

Intuisi rumusnya: $P(n, r)$ dihitung dengan memilih berurutan, ada $n$ pilihan untuk posisi pertama, $n-1$ untuk posisi kedua, dan seterusnya sampai $n-r+1$ untuk posisi ke-$r$, sehingga $P(n, r) = n \times (n-1) \times \dots \times (n-r+1) = \frac{n!}{(n-r)!}$. Pada kombinasi, urutan tidak diperhatikan: tiap kelompok $r$ anggota yang sama dapat disusun dalam $r!$ urutan berbeda, sehingga banyak kelompoknya adalah $C(n, r) = \frac{P(n, r)}{r!} = \frac{n!}{r!(n-r)!}$.

#### Contoh
Dari 5 siswa laki-laki dan 4 siswa perempuan, dipilih 3 siswa untuk tim lomba. Banyak cara memilih yang terdiri atas 2 laki-laki dan 1 perempuan: $C(5,2) \times C(4,1) = 10 \times 4 = 40$ cara.

#### Peluang Gabungan

Untuk dua kejadian $A$ dan $B$, peluang gabungan $P(A \cup B) = P(A) + P(B) - P(A \cap B)$. Pengurangan suku terakhir diperlukan karena hasil yang termasuk kedua kejadian dihitung dua kali.

Contoh: sebuah dadu dilempar sekali. Peluang muncul mata genap atau mata lebih dari 4 adalah $P(\text{genap}) + P(>4) - P(\text{genap dan } >4) = \frac{3}{6} + \frac{2}{6} - \frac{1}{6} = \frac{4}{6} = \frac{2}{3}$. Hasil yang dihitung dua kali adalah mata 6, satu-satunya mata yang genap sekaligus lebih dari 4.

Jika $A$ dan $B$ saling lepas, $P(A \cap B) = 0$ sehingga $P(A \cup B) = P(A) + P(B)$. Jika $A$ dan $B$ saling bebas, $P(A \cap B) = P(A) \times P(B)$; contohnya peluang muncul angka 6 pada dadu dan gambar pada koin adalah $\frac{1}{6} \times \frac{1}{2} = \frac{1}{12}$.

#### Peluang Bersyarat

Peluang bersyarat $P(A|B)$ adalah peluang kejadian $A$ terjadi bila diketahui kejadian $B$ sudah terjadi: $P(A|B) = \frac{P(A \cap B)}{P(B)}$, dengan $P(B) > 0$. Kata "diketahui" berarti ruang sampel menyempit menjadi $B$ saja.

Contoh: dari 40 siswa, 24 siswa suka matematika (M), 18 siswa suka olahraga (O), dan 10 siswa suka keduanya. Diketahui seorang siswa suka matematika, berapa peluang ia juga suka olahraga?

**Penyelesaian:** ruang sampel menyempit menjadi 24 siswa yang suka matematika, dan 10 di antaranya suka olahraga juga, sehingga $P(O|M) = \frac{10}{24} = \frac{5}{12}$. Dengan rumus: $P(O|M) = \frac{P(O \cap M)}{P(M)} = \frac{10/40}{24/40} = \frac{10}{24} = \frac{5}{12}$.

#### Strategi menjawab
Tanyakan pada diri sendiri: apakah urutan penting? Jika ya, gunakan permutasi; jika tidak, gunakan kombinasi. Untuk peluang gabungan, perjelas apakah kejadian saling lepas atau tidak.

## Bab 5: Trigonometri

### Perbandingan Trigonometri pada Segitiga Siku-Siku

#### Definisi
Pada segitiga siku-siku dengan sudut lancip $\alpha$, berlaku $\sin \alpha = \frac{\text{sisi depan}}{\text{sisi miring}}$, $\cos \alpha = \frac{\text{sisi samping}}{\text{sisi miring}}$, dan $\tan \alpha = \frac{\text{sisi depan}}{\text{sisi samping}}$.

#### Rumus/Konsep
Hubungan dasar: $\tan \alpha = \frac{\sin \alpha}{\cos \alpha}$ dan $\sin^2 \alpha + \cos^2 \alpha = 1$.

#### Contoh
Sebuah tangga bersandar pada dinding membentuk sudut $60^\circ$ terhadap tanah. Jika panjang tangga $6$ m, tinggi ujung tangga pada dinding adalah $6 \sin 60^\circ = 6 \times \frac{\sqrt{3}}{2} = 3\sqrt{3} \approx 5{,}2$ m.

Contoh lain: dari puncak menara setinggi $30$ m, sudut depresi ke sebuah perahu adalah $30^\circ$. Jarak perahu dari kaki menara: $\tan 30^\circ = \frac{30}{d}$ sehingga $d = 30\sqrt{3} \approx 51{,}96$ m.

#### Strategi menjawab
Gambar segitiga siku-sikunya, tandai sisi yang diketahui dan ditanya, lalu pilih perbandingan yang memuat keduanya. Ubah sudut elevasi dan depresi menjadi sudut dalam segitiga sebelum menghitung.

### Sudut Istimewa

Nilai perbandingan trigonometri untuk sudut istimewa perlu dikuasai. Perhatikan tabel berikut.

| Sudut | $\sin$ | $\cos$ | $\tan$ |
|-------|--------|--------|--------|
| $0^\circ$ | $0$ | $1$ | $0$ |
| $30^\circ$ | $\frac{1}{2}$ | $\frac{\sqrt{3}}{2}$ | $\frac{\sqrt{3}}{3}$ |
| $45^\circ$ | $\frac{\sqrt{2}}{2}$ | $\frac{\sqrt{2}}{2}$ | $1$ |
| $60^\circ$ | $\frac{\sqrt{3}}{2}$ | $\frac{1}{2}$ | $\sqrt{3}$ |
| $90^\circ$ | $1$ | $0$ | tidak terdefinisi |

Nilai-nilai ini bukan sekadar hafalan. Nilai untuk $30^\circ$ dan $60^\circ$ berasal dari setengah segitiga sama sisi, sedangkan nilai untuk $45^\circ$ berasal dari segitiga siku-siku sama kaki. Nilai $\tan 90^\circ$ tidak terdefinisi karena $\tan 90^\circ = \frac{\sin 90^\circ}{\cos 90^\circ}$ dan $\cos 90^\circ = 0$, sedangkan pembagian dengan nol tidak berlaku.

#### Contoh Kerja

Pada sebuah segitiga siku-siku, panjang sisi miring 10 cm dan salah satu sudut lancipnya $30^\circ$. Tentukan panjang sisi yang berada di depan sudut $30^\circ$.

**Penyelesaian:**

1. Gunakan perbandingan sinus: $\sin 30^\circ = \frac{\text{sisi depan}}{\text{sisi miring}}$.
2. Sisi depan $= 10 \times \sin 30^\circ = 10 \times \frac{1}{2} = 5$ cm.

Jadi, panjang sisi di depan sudut $30^\circ$ adalah 5 cm.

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
- A. 3.200
- B. 6.400
- C. 12.800
- D. 25.600

**Soal 2 (Trigonometri: aplikasi):** Dari titik di tanah, sudut elevasi ke puncak sebuah gedung adalah $45^\circ$. Jarak titik tersebut ke gedung 40 m. Tinggi gedung tersebut adalah...
- A. $20\sqrt{2}$ m
- B. $40$ m
- C. $40\sqrt{2}$ m
- D. $80$ m

**Soal 3 (Data dan Peluang: kombinasi):** Dari 6 calon, akan dipilih 4 orang sebagai anggota panitia tanpa jabatan tertentu. Banyak cara pemilihan yang mungkin adalah...
- A. 10
- B. 15
- C. 30
- D. 360

### Pembahasan

**Pembahasan 1 (jawaban B):** Setiap 20 menit rasio $r = 2$; dalam 2 jam terdapat $n = \frac{120}{20} = 6$ periode. Banyak bakteri $= 100 \times 2^6 = 100 \times 64 = 6.400$.

**Pembahasan 2 (jawaban B):** $\tan 45^\circ = \frac{t}{40}$ sehingga $t = 40 \times 1 = 40$ m.

**Pembahasan 3 (jawaban B):** Urutan tidak diperhatikan, gunakan kombinasi: $C(6,4) = \frac{6!}{4! \cdot 2!} = \frac{6 \times 5}{2} = 15$ cara.

**Soal 4 (MCMA: Bilangan dan Aljabar):** Manakah pernyataan berikut yang benar? (Pilih semua jawaban yang benar.)
- A. $\frac{3}{4} + \frac{1}{2} = \frac{5}{4}$
- B. $2^{-3} = \frac{1}{8}$
- C. Himpunan penyelesaian $3x - 5 < 7$ adalah $x < 4$.
- D. $\log 1000 = 2$

**Soal 5 (Benar/Salah: Geometri, Data, dan Trigonometri):** Tentukan Benar/Salah untuk tiap pernyataan.
1. Jarak titik $(0, 0)$ ke garis $3x + 4y - 10 = 0$ adalah 2.
2. Jika $\sin \alpha = \frac{3}{5}$ dengan $\alpha$ sudut lancip, maka $\cos \alpha = \frac{4}{5}$.
3. Median data 4, 6, 9, 10, 21 adalah 9, dan mean data itu lebih besar daripada mediannya.
4. $C(5, 2) = P(5, 2)$ karena keduanya menghitung cara memilih 2 dari 5.

### Pembahasan

**Pembahasan 4 (jawaban A, B, dan C):** A benar karena $\frac{3}{4} + \frac{2}{4} = \frac{5}{4}$. B benar karena $2^{-3} = \frac{1}{2^3} = \frac{1}{8}$. C benar karena $3x < 12$ sehingga $x < 4$. D salah karena $\log 1000 = \log 10^3 = 3$.

**Pembahasan 5 (jawaban: 1 Benar, 2 Benar, 3 Benar, 4 Salah):** 1 benar karena $d = \frac{|-10|}{\sqrt{9+16}} = \frac{10}{5} = 2$. 2 benar karena $\cos^2 \alpha = 1 - \frac{9}{25} = \frac{16}{25}$ dan $\cos \alpha$ positif untuk sudut lancip. 3 benar karena median adalah suku tengah 9, sedangkan mean $= \frac{50}{5} = 10 > 9$. 4 salah karena kombinasi tidak memperhatikan urutan sedangkan permutasi memperhatikan: $C(5,2) = 10$, $P(5,2) = 20$.

**Soal 6 (Bilangan):** Nilai dari $\log 100 + \log 1.000$ adalah ....
- A. 3
- B. 4
- C. 5
- D. 6

**Soal 7 (Aljabar):** Jumlah 10 suku pertama deret aritmetika 3, 7, 11, ... adalah ....
- A. 190
- B. 200
- C. 210
- D. 220

**Soal 8 (Geometri):** Sebuah bangun gabungan terdiri atas persegi berukuran 8 cm x 8 cm dan segitiga dengan alas 8 cm dan tinggi 6 cm yang menempel pada salah satu sisi persegi. Luas gabungan itu adalah ....
- A. 80 cm$^2$
- B. 88 cm$^2$
- C. 96 cm$^2$
- D. 112 cm$^2$

**Soal 9 (Geometri):** Kubus ABCD.EFGH memiliki rusuk 6 cm. Jarak titik A ke garis BH adalah ....
- A. $\sqrt{6}$ cm
- B. $2\sqrt{6}$ cm
- C. $3\sqrt{6}$ cm
- D. $6$ cm

**Soal 10 (Trigonometri, pilih semua jawaban yang benar):** Pernyataan berikut yang benar adalah ....
- A. $\sin 30^\circ = \frac{1}{2}$
- B. $\cos 60^\circ = \frac{1}{2}$
- C. $\tan 45^\circ = 1$
- D. $\sin 90^\circ = 0$

**Soal 11 (Data dan Peluang, Benar/Salah):** Tentukan nilai kebenaran pernyataan berikut.
1. $C(6, 3) = 20$
2. $P(5, 3) = 60$
3. Peluang muncul mata dadu kurang dari 3 adalah $\frac{1}{3}$
4. *Mean* data 4, 6, 8 adalah 7

### Pembahasan

**Pembahasan 6 (jawaban C):** $\log 100 = 2$ dan $\log 1.000 = 3$, sehingga jumlahnya $2 + 3 = 5$.

**Pembahasan 7 (jawaban C):** beda $b = 4$, suku ke-10 $= 3 + 9 \times 4 = 39$, sehingga $S_{10} = \frac{10}{2} \times (3 + 39) = 5 \times 42 = 210$.

**Pembahasan 8 (jawaban B):** $8 \times 8 + \frac{1}{2} \times 8 \times 6 = 64 + 24 = 88$ cm$^2$.

**Pembahasan 9 (jawaban B):** Segitiga ABH siku-siku di A karena AB tegak lurus bidang ADHE sehingga tegak lurus AH. Panjang $AH = \sqrt{6^2 + 6^2} = 6\sqrt{2}$ cm dan $BH = \sqrt{6^2 + 6^2 + 6^2} = 6\sqrt{3}$ cm. Jarak titik A ke garis BH adalah tinggi segitiga ABH dari A, yaitu $\frac{6 \times 6\sqrt{2}}{6\sqrt{3}} = \frac{6\sqrt{2}}{\sqrt{3}} = 2\sqrt{6}$ cm.

**Pembahasan 10 (jawaban A, B, dan C):** nilai pada pilihan A, B, dan C sesuai tabel sudut istimewa. Pilihan D salah karena $\sin 90^\circ = 1$.

**Pembahasan 11 (jawaban: 1 Benar, 2 Benar, 3 Benar, 4 Salah):** 1. Benar. $C(6, 3) = \frac{6!}{3! \times 3!} = 20$.
2. Benar. $P(5, 3) = 5 \times 4 \times 3 = 60$.
3. Benar. Mata dadu kurang dari 3 ada dua, yaitu 1 dan 2, dari enam kemungkinan, sehingga peluangnya $\frac{2}{6} = \frac{1}{3}$.
4. Salah. *Mean* data 4, 6, 8 adalah $\frac{4 + 6 + 8}{3} = 6$, bukan 7.

**Soal 12 (Data dan Peluang, Ya/Tidak):** Tentukan apakah pernyataan berikut Ya atau Tidak.
1. $C(6, 2) = 15$.
2. Peluang muncul mata dadu lebih dari 6 adalah 0.
3. $P(4, 2) = 8$.
4. Jika peluang hujan besok 0,3, maka peluang tidak hujan besok adalah 0,6.

### Pembahasan

**Pembahasan 12 (jawaban: 1 Ya, 2 Ya, 3 Tidak, 4 Tidak):** 1. Ya. $C(6, 2) = \frac{6 \times 5}{2} = 15$.
2. Ya. Mata dadu terbesar adalah 6, sehingga tidak ada hasil yang mendukung kejadian muncul mata lebih dari 6 dan peluangnya 0.
3. Tidak. $P(4, 2) = 4 \times 3 = 12$, bukan 8.
4. Tidak. Peluang tidak hujan $= 1 - 0{,}3 = 0{,}7$, bukan 0,6.

---
[← Sebelumnya](sma-bahasa-indonesia.md) | [Daftar Isi](index.md) | [Berikutnya →](sma-bahasa-inggris.md)
Sumber: Pusmendik; Permendikdasmen 9/2025; Kepmen 56/2026; Perkaban 045/H/AN/2025.