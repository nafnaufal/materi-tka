# Matematika Tingkat Lanjut — TKA SMA (Mata Uji Pilihan)

> Mata uji pilihan SMA. Format: 25 soal, 60 menit, skala skor 200–800.

## Daftar Isi

1. Bab 1: Aljabar
2. Bab 2: Geometri dan Pengukuran
3. Bab 3: Kalkulus — Limit
4. Latihan

## Bab 1: Aljabar

### Pengantar

Elemen Aljabar menguji kemampuan bernalar secara matematis melalui operasi bentuk aljabar, persamaan dan pertidaksamaan, sistem persamaan, barisan dan deret, fungsi (termasuk fungsi komposisi dan invers), serta eksponen dan logaritma. Soal tidak menuntut hafalan panjang, tetapi menuntut pemahaman atas sifat-sifat operasi dan kapan suatu sifat boleh dipakai.

### Definisi

#### Definisi: Persamaan kuadrat

Definisi: Persamaan kuadrat adalah persamaan berbentuk $ax^2 + bx + c = 0$ dengan $a \neq 0$. Akar-akarnya adalah nilai $x$ yang memenuhi persamaan tersebut.

#### Definisi: Fungsi komposisi dan invers

Definisi: Fungsi komposisi $(f \circ g)(x) = f(g(x))$ adalah fungsi yang diperoleh dengan menerapkan $g$ terlebih dahulu, kemudian $f$ pada hasilnya. Fungsi \(f\) memiliki invers sebagai fungsi apabila \(f\) satu-satu pada domainnya (dengan kodomain invers berupa hasil \(f\)). Invers \(f^{-1}\) memenuhi \(f^{-1}(f(x))=x\) dan \(f(f^{-1}(y))=y\) pada domain masing-masing.

### Rumus dan Konsep

Sifat-sifat yang paling sering diuji, dan paling sering menjadi jebakan, adalah sebagai berikut:

- Logaritma: untuk basis \(q>0,\ q\ne1\) dan \(a,b>0\), \(\log_q(ab)=\log_q a+\log_q b\). Jika \(\log_q a=u\) dan \(\log_q b=v\), maka \(a=q^u\), \(b=q^v\), sehingga \(ab=q^{u+v}\) dan \(\log_q(ab)=u+v\). Aturan ini tidak berlaku untuk penjumlahan: secara umum \(\log_q(a+b)\ne\log_q a+\log_q b\).
- Eksponen: $a^m \cdot a^n = a^{m+n}$, sedangkan $(a^m)^n = a^{mn}$. Kedua aturan ini tidak boleh tertukar.
- Pertidaksamaan: jika kedua ruas dikalikan atau dibagi dengan bilangan negatif, tanda pertidaksamaan harus dibalik.
- Barisan aritmetika: $a_n = a_1 + (n-1)d$ dengan beda $d$ tetap.
- Deret geometri: $S_n = a \frac{r^n - 1}{r - 1}$ untuk $r \neq 1$, dengan $a$ suku pertama dan $r$ rasio. Jika $r = 1$, semua suku sama dengan $a$ sehingga $S_n = na$.

### Contoh

**Contoh 1: Persamaan kuadrat.** Selesaikan $x^2 - 5x + 6 = 0$. Faktorkan menjadi $(x - 2)(x - 3) = 0$, sehingga $x = 2$ atau $x = 3$.

**Contoh 2: Soal cerita (L2).** Luas persegi panjang $24 \text{ cm}^2$ dan panjangnya $2 \text{ cm}$ lebih dari lebarnya. Tentukan dimensinya. Modelkan dengan lebar $x$: $x(x + 2) = 24$, sehingga $x^2 + 2x - 24 = 0$. Faktor: $(x + 6)(x - 4) = 0$. Ambil $x = 4$ karena lebar harus positif. Jadi lebarnya $4 \text{ cm}$ dan panjangnya $6 \text{ cm}$.


### Sistem Persamaan

Sistem persamaan linear dua variabel (SPLDV) berbentuk $ax + by = p$ dan $cx + dy = q$. Penyelesaiannya adalah pasangan $(x, y)$ yang memenuhi kedua persamaan sekaligus. Cara yang paling dapat diandalkan adalah eliminasi atau substitusi, lalu periksa kembali dengan memasukkan jawaban ke kedua persamaan.

**Contoh.** Selesaikan $x + y = 10$ dan $2x - y = 5$. Jumlahkan kedua persamaan: $3x = 15$, sehingga $x = 5$ dan $y = 5$. Periksa: $5 + 5 = 10$ dan $2(5) - 5 = 5$. Sistem tiga variabel (SPLTV) diselesaikan dengan cara yang sama, yaitu mengeliminasi satu variabel demi satu variabel sampai tersisa satu persamaan satu variabel.

### Barisan dan Deret Aritmetika

Barisan aritmetika memiliki beda tetap $d$: $a_n = a_1 + (n-1)d$. Jumlah $n$ suku pertamanya adalah $S_n = \frac{n}{2}(a_1 + a_n) = \frac{n}{2}(2a_1 + (n-1)d)$. Rumus ini berasal dari memasangkan suku pertama dengan suku terakhir, suku kedua dengan suku kedua terakhir, dan seterusnya: tiap pasangan berjumlah $a_1 + a_n$, dan ada $n/2$ pasangan.

**Contoh.** Jumlah $3 + 7 + 11 + \cdots + 39$: $a_1 = 3$, $d = 4$, $a_n = 39$ memberi $39 = 3 + (n-1)4$, sehingga $n = 10$. Maka $S_{10} = \frac{10}{2}(3 + 39) = 210$.

### Fungsi: Komposisi dan Invers

Fungsi $f$ dikatakan satu-satu jika nilai $f$ yang berbeda selalu berasal dari $x$ yang berbeda: $f(x_1) = f(x_2)$ hanya bila $x_1 = x_2$. Hanya fungsi satu-satu yang memiliki invers sebagai fungsi, karena invers harus memetakan tiap hasil kembali ke tepat satu $x$ asal.

**Contoh.** $f(x) = 2x + 3$ adalah satu-satu. Inversnya diperoleh dari $y = 2x + 3$, sehingga $x = \frac{y-3}{2}$, jadi $f^{-1}(x) = \frac{x-3}{2}$. Periksa: $f^{-1}(f(x)) = \frac{(2x+3)-3}{2} = x$ dan $f(f^{-1}(x)) = 2\cdot\frac{x-3}{2} + 3 = x$. Sebaliknya $g(x) = x^2$ pada domain semua bilangan real bukan satu-satu, karena $g(2) = g(-2) = 4$; inversnya baru ada bila domain dibatasi, misalnya $x \ge 0$, dengan $g^{-1}(x) = \sqrt{x}$.

Komposisi $(f \circ g)(x) = f(g(x))$ umumnya tidak sama dengan $(g \circ f)(x)$; urutan penerapan menentukan hasil dan harus dibaca dari dalam ke luar.

### Eksponen dan Logaritma

Logaritma adalah kebalikan eksponen: $\log_q a = u$ tepat bila $q^u = a$, dengan syarat $q > 0$, $q \ne 1$, dan $a > 0$. Dari definisi ini semua sifat logaritma dapat diturunkan. Misalnya $\log_q(a^b) = b\log_q a$: jika $\log_q a = u$ maka $a = q^u$, sehingga $a^b = q^{ub}$ dan $\log_q(a^b) = ub = b\log_q a$. Sifat pembagian mengikuti cara yang sama: $\log_q(a/b) = \log_q a - \log_q b$.

**Contoh.** Selesaikan $2^{x+1} = 32$. Karena $32 = 2^5$, persamaan menjadi $2^{x+1} = 2^5$, sehingga $x + 1 = 5$ dan $x = 4$. Dengan logaritma: $x + 1 = \log_2 32 = 5$.

### Strategi Menjawab

Terjemahkan kalimat ke model aljabar dulu sebelum menghitung. Kata "lebih dari", "kali", dan "setengah dari" adalah petunjuk operasi. Pada soal L3, biasanya dua konsep digabung, misalnya logaritma yang diselesaikan lewat persamaan kuadrat. Pecah menjadi langkah-langkah kecil dan periksa syaratnya (misalnya nilai di dalam logaritma harus positif).

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#ffffff","primaryBorderColor":"#151515","primaryTextColor":"#151515","lineColor":"#151515","secondaryColor":"#E81C2E"}}}%%
flowchart TD
    A[Baca soal] --> B{Kenali jenis soal}
    B --> C[Persamaan / pertidaksamaan]
    B --> D[Barisan / deret]
    B --> E[Fungsi / logaritma / eksponen]
    C --> F[Terjemahkan ke model aljabar]
    D --> F
    E --> F
    F --> G[Selesaikan langkah demi langkah]
    G --> H[Periksa syarat: domain, tanda, satuan]
    H --> I[Jawaban akhir]
```

## Bab 2: Geometri dan Pengukuran

### Pengantar

Elemen ini mencakup hubungan antar titik, garis, dan bidang; bangun datar dan ruang (luas dan volume); perbandingan pada segitiga (termasuk kesebangunan); trigonometri (perbandingan pada segitiga siku-siku, aturan sinus dan kosinus); serta koordinat Kartesius (jarak, gradien, persamaan garis). Kunci berpikirnya adalah membayangkan bangun, mengenali sifat yang relevan, lalu memilih aturan yang tepat.

### Definisi

#### Definisi: Kesebangunan

Definisi: Dua bangun dikatakan sebangun apabila sudut-sudut yang bersesuaian sama besar dan sisi-sisi yang bersesuaian sebanding, yaitu $\frac{a}{a'} = \frac{b}{b'}$.

#### Definisi: Aturan sinus dan aturan kosinus

Definisi: Pada segitiga dengan sisi $a$, $b$, $c$ dan sudut di hadapannya $A$, $B$, $C$, berlaku aturan sinus $\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}$ dan aturan kosinus $c^2 = a^2 + b^2 - 2ab\cos C$.

### Rumus dan Konsep

- Aturan sinus dipakai bila diketahui pasangan sudut dan sisi yang berhadapan.
- Aturan kosinus dipakai bila diketahui dua sisi dan sudut apitannya.
- Persamaan garis $y = mx + c$: gradien $m$ adalah perubahan $y$ per perubahan $x$. Dua garis sejajar nonvertikal memiliki gradien sama. Dua garis tegak lurus nonvertikal memiliki hasil kali gradien \(-1\); garis vertikal tegak lurus garis horizontal.
- Volume tabung: $V = \pi r^2 t$.
- Nilai-nilai trigonometri sudut istimewa perlu dihafal ($\sin 30^\circ = \frac{1}{2}$, $\cos 60^\circ = \frac{1}{2}$, dan sebagainya), tetapi yang utama adalah memahami kapan tiap aturan dipakai.

### Contoh

**Contoh 1: Aturan kosinus.** Segitiga dengan sisi $a = 8$, $b = 5$, dan sudut apitan $C = 60^\circ$. Cari sisi $c$:

$$c^2 = a^2 + b^2 - 2ab\cos C = 64 + 25 - 2(8)(5)\left(\frac{1}{2}\right) = 89 - 40 = 49$$

sehingga $c = 7$.

**Contoh 2: Volume.** Tabung berjari-jari $7 \text{ cm}$ dan tinggi $10 \text{ cm}$ memiliki volume $V = \pi r^2 t = \frac{22}{7} \times 49 \times 10 = 1.540 \text{ cm}^3$.


### Jarak dan Kedudukan

Jarak dua titik $(x_1, y_1)$ dan $(x_2, y_2)$ adalah $\sqrt{(x_2-x_1)^2 + (y_2-y_1)^2}$, yang tidak lain adalah penerapan teorema Pythagoras pada selisih koordinatnya. Jarak titik $(x_0, y_0)$ ke garis $ax + by + c = 0$ adalah $\dfrac{|ax_0 + by_0 + c|}{\sqrt{a^2 + b^2}}$.

**Contoh.** Jarak titik $(1, 2)$ ke garis $3x + 4y - 10 = 0$ adalah $\frac{|3 + 8 - 10|}{\sqrt{9 + 16}} = \frac{1}{5}$.

Titik, garis, dan bidang saling berkedudukan: dua garis dapat sejajar, berpotongan, atau bersilangan (tidak sebidang dan tidak berpotongan). Garis tegak lurus bidang bila tegak lurus pada dua garis berpotongan di bidang itu.

### Luas dan Volume Tambahan

Luas segitiga dengan dua sisi $a$, $b$ dan sudut apit $C$ adalah $\frac{1}{2}ab\sin C$. Rumus ini berasal dari luas $\frac{1}{2} \times \text{alas} \times \text{tinggi}$, dengan tinggi $= b\sin C$ bila alasnya $a$.

Volume kerucut $V = \frac{1}{3}\pi r^2 t$ dan volume bola $V = \frac{4}{3}\pi r^3$. Faktor $\frac{1}{3}$ pada kerucut dapat dipahami karena tiga kerucut yang sama mengisi satu tabung dengan alas dan tinggi yang sama.

### Strategi Menjawab

Pada soal L3, geometri sering menggabungkan beberapa bangun, misalnya kerucut di dalam bola. Selalu buat sketsa dan tulis semua ukuran yang diketahui maupun yang dapat diturunkan. Kenali segitiga sebangun: sudut yang sama menghasilkan sisi yang sebanding, dan ini sering menjadi jalan pintas tanpa rumus panjang. Perhatikan satuan: jebakan klasik soal pengukuran adalah campuran satuan (cm dan m, derajat dan radian).

## Bab 3: Kalkulus — Limit

### Pengantar

Kalkulus dalam kisi-kisi TKA ini **dibatasi pada limit**; turunan dan integral tidak termasuk. Yang diuji adalah limit fungsi aljabar, termasuk limit di tak hingga, serta penalaran tentang perilaku fungsi saat $x$ mendekati suatu titik.

### Definisi

#### Definisi: Limit fungsi

Definisi: Limit $\lim_{x \to a} f(x) = L$ berarti nilai $f(x)$ makin dekat ke $L$ saat $x$ makin dekat ke $a$. Nilai limit tidak bergantung pada nilai $f(a)$ itu sendiri, $f(a)$ bahkan boleh tidak terdefinisi, tetapi limitnya tetap ada.

### Rumus dan Konsep

Teknik dasar untuk limit bentuk aljabar:

- **Substitusi langsung**: coba masukkan $x = a$. Jika hasilnya bentuk tentu (bukan $\frac{0}{0}$), itu jawabannya. Contoh: $\lim_{x \to 2} (3x + 1) = 7$.
- **Bentuk $\frac{0}{0}$**: faktorkan atau kalikan dengan sekawan. Contoh: $\lim_{x \to 3} \frac{x^2 - 9}{x - 3}$. Substitusi memberi $\frac{0}{0}$. Faktorkan: $\frac{(x-3)(x+3)}{x-3} = x + 3$ (untuk $x \neq 3$), sehingga limitnya $3 + 3 = 6$. Untuk bentuk akar, misalnya $\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4}$: kalikan sekawan sehingga menjadi $\frac{1}{\sqrt{x} + 2}$, dan limitnya $= \frac{1}{4}$.
- **Limit di tak hingga** untuk fungsi rasional: bandingkan pangkat tertinggi pembilang ($n$) dan penyebut ($m$). Jika $n < m$, limit $= 0$. Jika $n = m$, limit $=$ perbandingan koefisien utama. Jika \(n>m\), besar nilai fungsi menuju tak hingga, tetapi tandanya bergantung pada koefisien utama dan arah limit (\(x\to+\infty\) atau \(x\to-\infty\)); limit dapat \(+\infty\) atau \(-\infty\), sehingga tidak memiliki limit hingga. Contoh: $\lim_{x \to \infty} \frac{2x^2 + 3}{5x^2 - x + 7} = \frac{2}{5}$.

### Contoh

**Contoh: Limit kiri dan kanan (L3).** Diketahui $f(x) = \frac{x - 2}{x - 2}$ untuk $x \neq 2$. Dari kiri maupun kanan, nilai $f(x)$ mendekati $1$, jadi limitnya $1$, meski $f(2)$ tidak terdefinisi. Sebaliknya, fungsi bertangga \(f(x)=\begin{cases}0,&x<0\\1,&x>0\end{cases}\) memiliki limit kiri \(0\) dan limit kanan \(1\) saat \(x\to0\), sehingga limitnya tidak ada. Fungsi \(f(x)=|x|\) di \(x=0\), meskipun memiliki titik sudut, memiliki limit kiri dan kanan yang sama, yaitu \(0\).


### Limit Fungsi Mutlak dan Fungsi Bertangga

Nilai mutlak membuat fungsi berubah rumus di kedua sisi titik sudutnya, jadi limit kiri dan kanan harus dihitung terpisah. Untuk $f(x) = |x|$ di $x = 0$: dari kiri, $x < 0$ sehingga $|x| = -x$ dan limitnya $0$; dari kanan, $x > 0$ sehingga $|x| = x$ dan limitnya $0$. Karena keduanya sama, $\lim_{x \to 0} |x| = 0$, meskipun grafiknya membentuk sudut tajam di titik itu. Titik sudut menunjukkan turunan tidak ada, bukan limit tidak ada.

Untuk fungsi bertangga $f(x) = 0$ bila $x < 0$ dan $f(x) = 1$ bila $x > 0$: limit kiri di $x = 0$ adalah $0$, limit kanan adalah $1$. Karena berbeda, limit di titik itu tidak ada. Pelajarannya: limit ada bila dan hanya bila limit kiri sama dengan limit kanan.

### Tanda Limit di Tak Hingga

Untuk fungsi rasional dengan pangkat pembilang lebih tinggi, tentukan tandanya dari koefisien utama dan arah limit. Contoh: $\lim_{x \to +\infty} \frac{-2x^3 + x}{x^2 + 1}$: pangkat tertinggi pembilang $3$ melebihi penyebut $2$, dan koefisien utama negatif, sehingga limitnya $-\infty$. Sedangkan $\lim_{x \to -\infty} \frac{2x^3}{x^2 + 1}$: $x^3$ negatif untuk $x$ negatif besar, dibagi $x^2$ positif, sehingga hasilnya menuju $-\infty$ juga. Selalu periksa tanda, jangan hanya menulis "tak hingga".

### Strategi Menjawab

Selalu substitusi dulu: cara ini cepat dan menyaring mayoritas soal L1–L2. Jika muncul $\frac{0}{0}$, barulah identifikasi strukturnya: selisih kuadrat? Akar? Pecahan bertingkat? Jika $x$ menuju tak hingga, bagi pembilang dan penyebut dengan pangkat tertinggi $x$, lalu ingat bahwa $\frac{1}{x} \to 0$ saat $x \to \infty$. Jangan menganggap $\frac{0}{0}$ berarti "tidak ada limit". Itu jebakan paling umum; $\frac{0}{0}$ berarti bentuknya perlu diolah dulu.

## Latihan

1. (L2) $\lim_{x \to \infty} \frac{3x^3 - 2x + 1}{6x^3 + 5x^2} = \dots$
   A. $\frac{1}{6}$
   B. $\frac{1}{2}$
   C. $2$
   D. $\infty$

2. (L2) Sebuah segitiga memiliki sisi $7 \text{ cm}$ dan $10 \text{ cm}$ dengan sudut apitan $60^\circ$. Panjang sisi ketiga adalah $\dots$
   A. $\sqrt{69} \text{ cm}$
   B. $\sqrt{79} \text{ cm}$
   C. $\sqrt{149} \text{ cm}$
   D. $9 \text{ cm}$

3. (L3) $\lim_{x \to 5} \frac{x^2 - 25}{x - 5} = \dots$
   A. $0$
   B. $5$
   C. $10$
   D. Tidak ada, karena $f(5)$ tidak terdefinisi

4. (L2, MCMA) Pernyataan berikut yang benar adalah $\dots$ (pilih lebih dari satu)
   A. $\log_2 8 = 3$ karena $2^3 = 8$.
   B. $\log(a + b) = \log a + \log b$ untuk semua $a, b > 0$.
   C. Fungsi $f(x) = x^2$ pada domain semua bilangan real memiliki invers sebagai fungsi.
   D. $\lim_{x \to 0} |x| = 0$ karena limit kiri dan limit kanannya sama-sama $0$.

5. (L3, kategori Benar/Salah) Tentukan Benar atau Salah untuk tiap pernyataan.
   a. Dua garis tegak lurus nonvertikal memiliki hasil kali gradien $-1$. (Benar)
   b. Jika pangkat pembilang lebih tinggi dari penyebut, limit fungsi rasional di tak hingga selalu $+\infty$. (Salah)
   c. Deret geometri dengan rasio $r = 1$ dan suku pertama $a$ memiliki jumlah $n$ suku pertama $S_n = na$. (Benar)

6. (L2) $\lim_{x \to -\infty} \frac{2x^3 - x}{x^2 + 1} = \dots$
   A. $+\infty$
   B. $-\infty$
   C. $2$
   D. $0$

Kunci: 1. B; 2. B; 3. C; 4. A dan D; 5. a Benar, b Salah, c Benar; 6. B.

### Pembahasan

**Soal 1.** Pembilang dan penyebut sama-sama berpangkat tertinggi $3$, sehingga limit sama dengan perbandingan koefisien utama: $\frac{3}{6} = \frac{1}{2}$. Secara aljabar, bagi pembilang dan penyebut dengan $x^3$: $\frac{3 - 2/x^2 + 1/x^3}{6 + 5/x} \to \frac{3}{6}$, karena suku dengan $\frac{1}{x}$ menuju $0$. Jawaban: **$\frac{1}{2}$**.

**Soal 2.** Gunakan aturan kosinus karena diketahui dua sisi dan sudut apitannya: $c^2 = 7^2 + 10^2 - 2(7)(10)\cos 60^\circ = 49 + 100 - 140 \times \frac{1}{2} = 149 - 70 = 79$. Jadi $c = \sqrt{79} \approx 8{,}9 \text{ cm}$. Soal ini level L2: mengenali aturan yang tepat adalah keterampilan utamanya.

**Soal 3.** Substitusi $x = 5$ menghasilkan $\frac{0}{0}$, jadi faktorkan: $\frac{(x - 5)(x + 5)}{x - 5}$. Untuk semua $x \neq 5$, bentuk ini sama dengan $x + 5$. Saat $x$ menuju $5$, nilainya menuju $10$, sehingga limitnya **$10$**. Nilai $f(5)$ tidak relevan karena limit mendefinisikan nilai yang *didekati* fungsi di sekitar titik, bukan nilai fungsi *di* titik itu, bahkan jika fungsi tidak terdefinisi di $x = 5$, limit tetap ada selama perilaku kiri dan kanannya menuju nilai yang sama. Ini contoh penalaran level L3: memahami konsep, bukan sekadar teknik.

**Soal 4.** A benar dari definisi logaritma ($2^3 = 8$). B salah: logaritma tidak mendistribusikan atas penjumlahan. C salah: $f(x) = x^2$ bukan satu-satu pada semua bilangan real, jadi tidak memiliki invers sebagai fungsi. D benar: limit kiri dan kanan $|x|$ di $0$ sama-sama $0$.

**Soal 5.** a benar menurut sifat gradien garis tegak lurus nonvertikal. b salah: tanda limit bergantung pada koefisien utama dan arah limit, dapat $+\infty$ atau $-\infty$. c benar: bila $r = 1$, tiap suku sama dengan $a$, sehingga jumlah $n$ suku adalah $na$.

**Soal 6.** Pangkat pembilang ($3$) lebih tinggi dari penyebut ($2$), jadi besar nilai menuju tak hingga. Untuk $x \to -\infty$, $x^3$ negatif sedangkan $x^2$ positif, sehingga hasilnya menuju $-\infty$.


---

[← Sebelumnya](sma-bahasa-inggris.md) | [Daftar Isi](index.md) | [Berikutnya →](sma-bahasa-indonesia-tingkat-lanjut.md)

Sumber: Pusmendik; Permendikdasmen 9/2025; Kepmen 56/2026; Perkaban 045/H/AN/2025.
