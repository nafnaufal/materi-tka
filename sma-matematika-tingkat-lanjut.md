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

#### Persamaan kuadrat

Persamaan kuadrat adalah persamaan berbentuk $ax^2 + bx + c = 0$ dengan $a \neq 0$. Akar-akarnya adalah nilai $x$ yang memenuhi persamaan tersebut.

#### Fungsi komposisi dan invers

Fungsi komposisi $(f \circ g)(x) = f(g(x))$ adalah fungsi yang diperoleh dengan menerapkan $g$ terlebih dahulu, kemudian $f$ pada hasilnya. Fungsi $f$ memiliki invers sebagai fungsi apabila $f$ satu-satu pada domainnya (dengan kodomain invers berupa hasil $f$). Invers $f^{-1}$ memenuhi $f^{-1}(f(x))=x$ dan $f(f^{-1}(y))=y$ pada domain masing-masing.

### Rumus dan Konsep

Sifat-sifat yang paling sering diuji, dan paling sering menjadi jebakan, adalah sebagai berikut:

- Logaritma: untuk basis $q>0,\ q\ne1$ dan $a,b>0$, $\log_q(ab)=\log_q a+\log_q b$. Jika $\log_q a=u$ dan $\log_q b=v$, maka $a=q^u$, $b=q^v$, sehingga $ab=q^{u+v}$ dan $\log_q(ab)=u+v$. Aturan ini tidak berlaku untuk penjumlahan: secara umum $\log_q(a+b)\ne\log_q a+\log_q b$.
- Eksponen: $a^m \cdot a^n = a^{m+n}$, sedangkan $(a^m)^n = a^{mn}$. Kedua aturan ini tidak boleh tertukar. Aturan ini berlaku untuk $a \ne 0$ bila $m$ atau $n$ negatif, karena $a^{-n} = \frac{1}{a^n}$ tidak terdefinisi untuk $a = 0$.
- Pertidaksamaan: jika kedua ruas dikalikan atau dibagi dengan bilangan negatif, tanda pertidaksamaan harus dibalik.
- Barisan aritmetika: $a_n = a_1 + (n-1)d$ dengan beda $d$ tetap.
- Deret geometri: $S_n = a \frac{r^n - 1}{r - 1}$ untuk $r \neq 1$, dengan $a$ suku pertama dan $r$ rasio. Jika $r = 1$, semua suku sama dengan $a$ sehingga $S_n = na$.

### Contoh

**Contoh 1: Persamaan kuadrat.** Selesaikan $x^2 - 5x + 6 = 0$. Faktorkan menjadi $(x - 2)(x - 3) = 0$, sehingga $x = 2$ atau $x = 3$.

**Contoh 2: Soal cerita (L2).** Luas persegi panjang $24 \text{ cm}^2$ dan panjangnya $2 \text{ cm}$ lebih dari lebarnya. Tentukan dimensinya. Modelkan dengan lebar $x$: $x(x + 2) = 24$, sehingga $x^2 + 2x - 24 = 0$. Faktor: $(x + 6)(x - 4) = 0$. Ambil $x = 4$ karena lebar harus positif. Jadi lebarnya $4 \text{ cm}$ dan panjangnya $6 \text{ cm}$.


### Pertidaksamaan: Menyelesaikan dan Menafsirkan

Pertidaksamaan linear diselesaikan seperti persamaan, dengan satu aturan tambahan: bila kedua ruas dikalikan atau dibagi bilangan negatif, tanda pertidaksamaan dibalik. Contoh: $-2x > 6$ dibagi $-2$ menjadi $x < -3$ (bukan $x > -3$). Periksa dengan $x = -4$: $-2(-4) = 8 > 6$, benar; sedangkan $x = 0$ memberi $0 > 6$, salah.

Pertidaksamaan kuadrat diselesaikan dengan memfaktorkan lalu menguji tanda tiap selang. Contoh: selesaikan $x^2 - 5x + 6 < 0$. Faktorkan menjadi $(x - 2)(x - 3) < 0$. Pembuat nolnya $x = 2$ dan $x = 3$, yang membagi garis bilangan menjadi tiga selang. Uji satu titik tiap selang: $x = 0$ memberi $6 < 0$ (salah); $x = 2{,}5$ memberi $6{,}25 - 12{,}5 + 6 = -0{,}25 < 0$ (benar); $x = 4$ memberi $16 - 20 + 6 = 2 < 0$ (salah). Jadi himpunan penyelesaiannya adalah $2 < x < 3$. Jebakan umum: menjawab $x < 2$ atau $x > 3$, yaitu selang ketika hasil kalinya positif, padahal yang diminta adalah negatif.

### Sistem Persamaan

Sistem persamaan linear dua variabel (SPLDV) berbentuk $ax + by = p$ dan $cx + dy = q$. Penyelesaiannya adalah pasangan $(x, y)$ yang memenuhi kedua persamaan sekaligus. Cara yang paling dapat diandalkan adalah eliminasi atau substitusi, lalu periksa kembali dengan memasukkan jawaban ke kedua persamaan.

**Contoh.** Selesaikan $x + y = 10$ dan $2x - y = 5$. Jumlahkan kedua persamaan: $3x = 15$, sehingga $x = 5$ dan $y = 5$. Periksa: $5 + 5 = 10$ dan $2(5) - 5 = 5$. Sistem tiga variabel (SPLTV) diselesaikan dengan cara yang sama, yaitu mengeliminasi satu variabel demi satu variabel sampai tersisa satu persamaan satu variabel.

**Contoh SPLTV.** Selesaikan $x + y + z = 6$, $x - y + z = 2$, dan $2x + y - z = 1$. Kurangkan persamaan kedua dari persamaan pertama: $(x + y + z) - (x - y + z) = 6 - 2$, sehingga $2y = 4$ dan $y = 2$. Persamaan pertama menjadi $x + z = 4$, persamaan ketiga menjadi $2x - z = -1$. Jumlahkan keduanya: $3x = 3$, sehingga $x = 1$ dan $z = 3$. Periksa: $1 + 2 + 3 = 6$; $1 - 2 + 3 = 2$; $2 + 2 - 3 = 1$. Ketiganya cocok.

### Barisan dan Deret Aritmetika

Barisan aritmetika memiliki beda tetap $d$: $a_n = a_1 + (n-1)d$. Jumlah $n$ suku pertamanya adalah $S_n = \frac{n}{2}(a_1 + a_n) = \frac{n}{2}(2a_1 + (n-1)d)$. Rumus ini berasal dari memasangkan suku pertama dengan suku terakhir, suku kedua dengan suku kedua terakhir, dan seterusnya: tiap pasangan berjumlah $a_1 + a_n$, dan ada $n/2$ pasangan (bila $n$ genap; bila $n$ ganjil, ada $(n-1)/2$ pasangan ditambah satu suku tengah $(a_1+a_n)/2$).

**Contoh.** Jumlah $3 + 7 + 11 + \cdots + 39$: $a_1 = 3$, $d = 4$, $a_n = 39$ memberi $39 = 3 + (n-1)4$, sehingga $n = 10$. Maka $S_{10} = \frac{10}{2}(3 + 39) = 210$.

### Barisan dan Deret Geometri

Barisan geometri memiliki rasio tetap $r$: tiap suku diperoleh dengan mengalikan suku sebelumnya dengan $r$, sehingga $a_n = a r^{n-1}$ dengan $a$ suku pertama. Jumlah $n$ suku pertamanya diturunkan dengan mengalikan $S_n$ dengan $r$ lalu mengurangkannya dari $S_n$: $S_n - rS_n = a - ar^n$, sehingga $S_n = a\frac{1 - r^n}{1 - r} = a\frac{r^n - 1}{r - 1}$ untuk $r \neq 1$. Jika $r = 1$, semua suku sama dengan $a$ sehingga $S_n = na$.

**Contoh.** Barisan $2, 6, 18, \dots$ memiliki $a = 2$ dan $r = 3$. Suku keenam adalah $a_6 = 2 \cdot 3^5 = 2 \cdot 243 = 486$. Jumlah enam suku pertama: $S_6 = 2\frac{3^6 - 1}{3 - 1} = 2 \cdot \frac{728}{2} = 728$. Periksa dengan menjumlah langsung: $2 + 6 + 18 + 54 + 162 + 486 = 728$. Jebakan umum: memakai rumus deret aritmetika pada barisan geometri, atau tertukar antara $r^n$ dan $r^{n-1}$ pada suku ke-$n$.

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

#### Kesebangunan

Dua bangun dikatakan sebangun apabila sudut-sudut yang bersesuaian sama besar dan sisi-sisi yang bersesuaian sebanding, yaitu $\frac{a}{a'} = \frac{b}{b'}$.

#### Aturan sinus dan aturan kosinus

Pada segitiga dengan sisi $a$, $b$, $c$ dan sudut di hadapannya $A$, $B$, $C$, berlaku aturan sinus $\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}$ dan aturan kosinus $c^2 = a^2 + b^2 - 2ab\cos C$.

### Rumus dan Konsep

- Aturan sinus dipakai bila diketahui pasangan sudut dan sisi yang berhadapan.
- Aturan kosinus dipakai bila diketahui dua sisi dan sudut apitannya.
- Persamaan garis $y = mx + c$: gradien $m$ adalah perubahan $y$ per perubahan $x$. Dua garis sejajar nonvertikal memiliki gradien sama. Dua garis tegak lurus nonvertikal memiliki hasil kali gradien $-1$; garis vertikal tegak lurus garis horizontal.
- Volume tabung: $V = \pi r^2 t$.
- Nilai-nilai trigonometri sudut istimewa diturunkan dari dua segitiga, bukan dihafal. Segitiga sama sisi bersisi 2, dibelah menjadi dua segitiga siku-siku dengan sisi miring 2, alas 1, dan tinggi $\sqrt{3}$: dari segitiga ini $\sin 30^\circ = \frac{1}{2}$, $\cos 30^\circ = \frac{\sqrt{3}}{2}$, $\sin 60^\circ = \frac{\sqrt{3}}{2}$, dan $\cos 60^\circ = \frac{1}{2}$. Segitiga siku-siku sama kaki dengan kaki 1 memiliki sisi miring $\sqrt{2}$, sehingga $\sin 45^\circ = \cos 45^\circ = \frac{\sqrt{2}}{2}$ dan $\tan 45^\circ = 1$. Yang utama adalah memahami kapan tiap aturan dipakai.

### Contoh

**Contoh 1: Aturan sinus.** Pada segitiga $ABC$, diketahui sudut $A = 30^\circ$, sudut $B = 45^\circ$, dan sisi $a = 10 \text{ cm}$ (sisi di hadapan sudut $A$). Cari sisi $b$ (sisi di hadapan sudut $B$).

Aturan sinus berasal dari tinggi segitiga: tarik garis tinggi dari titik $C$ ke sisi $c$; tingginya sama dengan $b\sin A$ dan juga sama dengan $a\sin B$, sehingga $b\sin A = a\sin B$, atau $\frac{a}{\sin A} = \frac{b}{\sin B}$. Karena diketahui pasangan sisi $a$ dan sudut $A$ yang berhadapan, aturan sinus dapat dipakai:

$$\frac{b}{\sin B} = \frac{a}{\sin A} = \frac{10}{\sin 30^\circ} = \frac{10}{\frac{1}{2}} = 20$$

Dengan $\sin 45^\circ = \frac{\sqrt{2}}{2}$, diperoleh $b = 20 \times \frac{\sqrt{2}}{2} = 10\sqrt{2} \approx 14{,}14 \text{ cm}$.

**Contoh 2: Aturan kosinus.** Segitiga dengan sisi $a = 8$, $b = 5$, dan sudut apitan $C = 60^\circ$. Cari sisi $c$:

$$c^2 = a^2 + b^2 - 2ab\cos C = 64 + 25 - 2(8)(5)\left(\frac{1}{2}\right) = 89 - 40 = 49$$

sehingga $c = 7$.

**Contoh 3: Volume.** Tabung berjari-jari $7 \text{ cm}$ dan tinggi $10 \text{ cm}$ memiliki volume $V = \pi r^2 t = \frac{22}{7} \times 49 \times 10 = 1.540 \text{ cm}^3$.


### Jarak dan Kedudukan

Jarak dua titik $(x_1, y_1)$ dan $(x_2, y_2)$ adalah $\sqrt{(x_2-x_1)^2 + (y_2-y_1)^2}$, yang tidak lain adalah penerapan teorema Pythagoras pada selisih koordinatnya. Jarak titik $(x_0, y_0)$ ke garis $ax + by + c = 0$ adalah $\dfrac{|ax_0 + by_0 + c|}{\sqrt{a^2 + b^2}}$.

**Contoh.** Jarak titik $(1, 2)$ ke garis $3x + 4y - 10 = 0$ adalah $\frac{|3 + 8 - 10|}{\sqrt{9 + 16}} = \frac{1}{5}$.

Titik, garis, dan bidang saling berkedudukan: dua garis dapat sejajar, berpotongan, atau bersilangan (tidak sebidang dan tidak berpotongan). Garis tegak lurus bidang bila tegak lurus pada dua garis berpotongan di bidang itu.

Jarak dua garis bersilangan adalah panjang ruas garis yang tegak lurus kedua garis itu sekaligus. Contoh: pada kubus ABCD.EFGH dengan rusuk 4 cm, garis AB dan garis FG bersilangan; ruas BF tegak lurus AB dan tegak lurus FG, sehingga jarak kedua garis itu sama dengan panjang BF, yaitu 4 cm. Jarak dua bidang sejajar adalah jarak tegak lurus antara keduanya: bidang ABCD dan bidang EFGH pada kubus yang sama berjarak 4 cm, sama dengan panjang rusuk tegaknya. Jarak titik ke bidang juga diukur tegak lurus: pada kubus yang sama, jarak titik E ke bidang ABCD sama dengan panjang EA, yaitu 4 cm. Jarak dua garis sejajar dihitung dengan cara yang sama: ambil sebarang titik pada garis pertama, lalu hitung jarak titik itu ke garis kedua dengan rumus jarak titik ke garis di atas.

### Luas dan Volume Tambahan

Luas segitiga dengan dua sisi $a$, $b$ dan sudut apit $C$ adalah $\frac{1}{2}ab\sin C$. Rumus ini berasal dari luas $\frac{1}{2} \times \text{alas} \times \text{tinggi}$, dengan tinggi $= b\sin C$ bila alasnya $a$.

Volume kerucut $V = \frac{1}{3}\pi r^2 t$ dan volume bola $V = \frac{4}{3}\pi r^3$. Faktor $\frac{1}{3}$ pada kerucut dapat dipahami karena tiga kerucut yang sama mengisi satu tabung dengan alas dan tinggi yang sama.

### Trigonometri pada Segitiga Siku-Siku

Pada segitiga siku-siku dengan sudut lancip $\theta$, sisi di hadapan sudut siku-siku adalah sisi miring. Perbandingan trigonometrinya didefinisikan dari sisi-sisi itu: $\sin\theta = \frac{\text{sisi depan}}{\text{sisi miring}}$, $\cos\theta = \frac{\text{sisi samping}}{\text{sisi miring}}$, dan $\tan\theta = \frac{\text{sisi depan}}{\text{sisi samping}} = \frac{\sin\theta}{\cos\theta}$. Karena sisi miring adalah sisi terpanjang, nilai sinus dan kosinus sudut lancip selalu di antara $0$ dan $1$.

**Contoh.** Segitiga siku-siku memiliki sisi miring $10 \text{ cm}$ dan salah satu sudut lancipnya $30^\circ$. Sisi di hadapan sudut $30^\circ$ adalah $10 \sin 30^\circ = 10 \cdot \frac{1}{2} = 5 \text{ cm}$, dan sisi lainnya $10 \cos 30^\circ = 10 \cdot \frac{\sqrt{3}}{2} = 5\sqrt{3} \text{ cm}$. Periksa dengan Pythagoras: $5^2 + (5\sqrt{3})^2 = 25 + 75 = 100 = 10^2$. Jebakan umum: tertukar antara sisi depan dan sisi samping, atau memakai sudut siku-siku sebagai $\theta$.

### Kesebangunan dalam Penerapan

Kesebangunan paling sering dipakai untuk mengukur sesuatu yang tidak dapat diukur langsung: benda dan bayangannya membentuk segitiga-segitiga sebangun bila sinar datang sejajar.

**Contoh.** Sebuah tongkat setinggi $1{,}5 \text{ m}$ berdiri tegak dan bayangannya $2 \text{ m}$. Pada saat yang sama, bayangan sebuah pohon adalah $6 \text{ m}$. Karena segitiganya sebangun, perbandingan tinggi dan bayangan sama: $\frac{h}{6} = \frac{1{,}5}{2}$, sehingga $h = 6 \cdot \frac{1{,}5}{2} = 4{,}5 \text{ m}$. Syaratnya: kedua benda tegak pada bidang yang sama dan bayangan diukur pada saat yang sama, agar sudut datang sinarnya sama.

### Luas Bangun Datar

Luas persegi panjang adalah panjang kali lebar. Luas segitiga adalah setengah luas jajar genjang dengan alas dan tinggi yang sama: $L = \frac{1}{2} \times \text{alas} \times \text{tinggi}$, karena dua segitiga yang sama dapat disusun menjadi satu jajar genjang. Luas jajar genjang adalah alas kali tinggi (tinggi tegak lurus alas, bukan sisi miringnya). Luas lingkaran berjari-jari $r$ adalah $L = \pi r^2$, dan kelilingnya $K = 2\pi r$. Jebakan umum: memakai sisi miring jajar genjang sebagai tinggi, atau mencampur satuan (misalnya alas dalam cm dan tinggi dalam m).

### Strategi Menjawab

Pada soal L3, geometri sering menggabungkan beberapa bangun, misalnya kerucut di dalam bola. Selalu buat sketsa dan tulis semua ukuran yang diketahui maupun yang dapat diturunkan. Kenali segitiga sebangun: sudut yang sama menghasilkan sisi yang sebanding, dan ini sering menjadi jalan pintas tanpa rumus panjang. Perhatikan satuan: jebakan klasik soal pengukuran adalah campuran satuan (cm dan m, derajat dan radian).

## Bab 3: Kalkulus — Limit

### Pengantar

Kalkulus dalam kisi-kisi TKA ini **dibatasi pada limit**; turunan dan integral tidak termasuk. Yang diuji adalah limit fungsi aljabar, termasuk limit di tak hingga, serta penalaran tentang perilaku fungsi saat $x$ mendekati suatu titik.

### Definisi

#### Limit fungsi

Limit $\lim_{x \to a} f(x) = L$ berarti nilai $f(x)$ makin dekat ke $L$ saat $x$ makin dekat ke $a$. Nilai limit tidak bergantung pada nilai $f(a)$ itu sendiri, $f(a)$ bahkan boleh tidak terdefinisi, tetapi limitnya tetap ada.

### Rumus dan Konsep

Teknik dasar untuk limit bentuk aljabar:

- **Substitusi langsung**: coba masukkan $x = a$. Jika hasilnya bentuk tentu (bukan $\frac{0}{0}$), itu jawabannya. Contoh: $\lim_{x \to 2} (3x + 1) = 7$.
- **Bentuk $\frac{0}{0}$**: faktorkan atau kalikan dengan sekawan. Contoh: $\lim_{x \to 3} \frac{x^2 - 9}{x - 3}$. Substitusi memberi $\frac{0}{0}$. Faktorkan: $\frac{(x-3)(x+3)}{x-3} = x + 3$ (untuk $x \neq 3$), sehingga limitnya $3 + 3 = 6$. Untuk bentuk akar, misalnya $\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4}$: kalikan sekawan sehingga menjadi $\frac{1}{\sqrt{x} + 2}$, dan limitnya $= \frac{1}{4}$.
- **Limit di tak hingga** untuk fungsi rasional: bandingkan pangkat tertinggi pembilang ($n$) dan penyebut ($m$). Jika $n < m$, limit $= 0$. Jika $n = m$, limit $=$ perbandingan koefisien utama. Jika $n>m$, besar nilai fungsi menuju tak hingga, tetapi tandanya bergantung pada koefisien utama dan arah limit ($x\to+\infty$ atau $x\to-\infty$); limit dapat $+\infty$ atau $-\infty$, sehingga tidak memiliki limit hingga. Contoh: $\lim_{x \to \infty} \frac{2x^2 + 3}{5x^2 - x + 7} = \frac{2}{5}$.

### Contoh

**Contoh: Limit kiri dan kanan (L3).** Diketahui $f(x) = \frac{x - 2}{x - 2}$ untuk $x \neq 2$. Dari kiri maupun kanan, nilai $f(x)$ mendekati $1$, jadi limitnya $1$, meski $f(2)$ tidak terdefinisi. Sebaliknya, fungsi bertangga $f(x) = 0$ untuk $x < 0$ dan $f(x) = 1$ untuk $x > 0$ memiliki limit kiri $0$ dan limit kanan $1$ saat $x \to 0$, sehingga limitnya tidak ada. Fungsi $f(x) = |x|$ di $x = 0$, meskipun memiliki titik sudut, memiliki limit kiri dan kanan yang sama, yaitu $0$.


### Limit Fungsi Mutlak dan Fungsi Bertangga

Nilai mutlak membuat fungsi berubah rumus di kedua sisi titik sudutnya, jadi limit kiri dan kanan harus dihitung terpisah. Untuk $f(x) = |x|$ di $x = 0$: dari kiri, $x < 0$ sehingga $|x| = -x$ dan limitnya $0$; dari kanan, $x > 0$ sehingga $|x| = x$ dan limitnya $0$. Karena keduanya sama, $\lim_{x \to 0} |x| = 0$, meskipun grafiknya membentuk sudut tajam di titik itu. Titik sudut menunjukkan turunan tidak ada, bukan limit tidak ada.

Untuk fungsi bertangga $f(x) = 0$ bila $x < 0$ dan $f(x) = 1$ bila $x > 0$: limit kiri di $x = 0$ adalah $0$, limit kanan adalah $1$. Karena berbeda, limit di titik itu tidak ada. Pelajarannya: limit ada bila dan hanya bila limit kiri sama dengan limit kanan.

### Tanda Limit di Tak Hingga

Untuk fungsi rasional dengan pangkat pembilang lebih tinggi, tentukan tandanya dari koefisien utama dan arah limit. Contoh: $\lim_{x \to +\infty} \frac{-2x^3 + x}{x^2 + 1}$: pangkat tertinggi pembilang $3$ melebihi penyebut $2$, dan koefisien utama negatif, sehingga limitnya $-\infty$. Sedangkan $\lim_{x \to -\infty} \frac{2x^3}{x^2 + 1}$: $x^3$ negatif untuk $x$ negatif besar, dibagi $x^2$ positif, sehingga hasilnya menuju $-\infty$ juga. Selalu periksa tanda, jangan hanya menulis "tak hingga".

### Strategi Menjawab

Selalu substitusi dulu: cara ini cepat dan menyaring mayoritas soal L1–L2. Jika muncul $\frac{0}{0}$, barulah identifikasi strukturnya: selisih kuadrat? Akar? Pecahan bertingkat? Jika $x$ menuju tak hingga, bagi pembilang dan penyebut dengan pangkat tertinggi $x$, lalu ingat bahwa $\frac{1}{x} \to 0$ saat $x \to \infty$. Jangan menganggap $\frac{0}{0}$ berarti "tidak ada limit". Itu jebakan paling umum; $\frac{0}{0}$ berarti bentuknya perlu diolah dulu.

## Latihan

1. (L2) $\lim_{x \to \infty} \frac{3x^3 - 2x + 1}{6x^3 + 5x^2} = \dots$
   - A. $\frac{1}{6}$
   - B. $\frac{1}{2}$
   - C. $2$
   - D. $\infty$

2. (L2) Sebuah segitiga memiliki sisi $7 \text{ cm}$ dan $10 \text{ cm}$ dengan sudut apitan $60^\circ$. Panjang sisi ketiga adalah $\dots$
   - A. $\sqrt{69} \text{ cm}$
   - B. $\sqrt{79} \text{ cm}$
   - C. $\sqrt{149} \text{ cm}$
   - D. $9 \text{ cm}$

3. (L2) $\lim_{x \to 5} \frac{x^2 - 25}{x - 5} = \dots$
   - A. $0$
   - B. $5$
   - C. $10$
   - D. Tidak ada, karena $f(5)$ tidak terdefinisi

4. (L2, MCMA) Pernyataan berikut yang benar adalah $\dots$ (pilih lebih dari satu)
   - A. $\log_2 8 = 3$ karena $2^3 = 8$.
   - B. $\log(a + b) = \log a + \log b$ untuk semua $a, b > 0$.
   - C. Fungsi $f(x) = |x|$ pada domain semua bilangan real memiliki invers sebagai fungsi.
   - D. $\lim_{x \to 0} |x| = 0$.

5. (L2, kategori Benar/Salah) Tentukan Benar atau Salah untuk tiap pernyataan.
   - a. Dua garis tegak lurus nonvertikal memiliki hasil kali gradien $-1$.
   - b. Jika pangkat pembilang lebih tinggi dari penyebut, limit fungsi rasional di tak hingga selalu $+\infty$.
   - c. Jumlah $n$ suku pertama deret aritmetika dengan suku pertama $a_1$ dan suku terakhir $a_n$ adalah $S_n = \frac{n}{2}(a_1 + a_n)$.

6. (L2) $\lim_{x \to +\infty} \frac{3x^3 - x}{x^2 + 2} = \dots$
   - A. $+\infty$
   - B. $-\infty$
   - C. $3$
   - D. $0$

7. (L2) Himpunan penyelesaian pertidaksamaan $x^2 - 8x + 15 > 0$ adalah …
   - A. $3 < x < 5$
   - B. $x < 3$ atau $x > 5$
   - C. $x < 3$
   - D. $x > 5$

8. (L2) Suku ketujuh barisan geometri $3, 6, 12, \dots$ adalah …
   - A. $96$
   - B. $192$
   - C. $384$
   - D. $48$

9. (L2) Diketahui $x + y + z = 12$, $x - y + z = 4$, dan $x + y - z = 2$. Nilai $x$ adalah …
   - A. $2$
   - B. $3$
   - C. $4$
   - D. $5$

10. (L2) Segitiga siku-siku memiliki sisi miring $12 \text{ cm}$ dan salah satu sudut lancipnya $60^\circ$. Panjang sisi di hadapan sudut $60^\circ$ adalah …
    A. $6 \text{ cm}$
    B. $6\sqrt{3} \text{ cm}$
    C. $12 \text{ cm}$
    D. $12\sqrt{3} \text{ cm}$

11. (L2, MCMA) Pernyataan berikut yang benar tentang deret geometri adalah … (pilih lebih dari satu)
    A. Untuk $r \neq 1$, $S_n = a\frac{r^n - 1}{r - 1}$.
    B. Jumlah $3 + 6 + 12 + 24 + 48$ sama dengan $93$.
    C. Suku ke-$n$ barisan geometri adalah $a_n = ar^n$.
    D. Jika $r = 1$, jumlah $n$ suku pertama adalah $S_n = na$.

12. (L3, kategori Benar/Salah) Tentukan Benar atau Salah untuk tiap pernyataan.
    a. Tongkat setinggi $80 \text{ cm}$ menghasilkan bayangan $120 \text{ cm}$; pada saat yang sama, bayangan sebuah menara adalah $18 \text{ m}$, sehingga tinggi menara itu $12 \text{ m}$.
    b. $\sin 30^\circ = \cos 60^\circ$.
    c. Pertidaksamaan $-3x > 9$ memiliki penyelesaian $x > -3$.

13. (L2) Diketahui $f(x) = 2x + 1$ dan $g(x) = x^2$. Nilai $(f \circ g)(2)$ adalah …
    A. $9$
    B. $5$
    C. $17$
    D. $25$

14. (L2) Nilai $x$ yang memenuhi $3^{2x} = 81$ adalah …
    A. $1$
    B. $3$
    C. $2$
    D. $4$

15. (L2) Pada segitiga $ABC$, sudut $A = 30^\circ$, sudut $B = 60^\circ$, dan sisi $a = 8 \text{ cm}$ (sisi di hadapan sudut $A$). Panjang sisi $b$ (sisi di hadapan sudut $B$) adalah …
    A. $4\sqrt{3} \text{ cm}$
    B. $8 \text{ cm}$
    C. $8\sqrt{3} \text{ cm}$
    D. $16 \text{ cm}$

Kunci: 1. B; 2. B; 3. C; 4. A dan D; 5. a Benar, b Salah, c Benar; 6. A; 7. B; 8. B; 9. B; 10. B; 11. A, B, dan D; 12. a Benar, b Benar, c Salah; 13. A; 14. C; 15. C.

### Pembahasan

**Soal 1.** Pembilang dan penyebut sama-sama berpangkat tertinggi $3$, sehingga limit sama dengan perbandingan koefisien utama: $\frac{3}{6} = \frac{1}{2}$. Secara aljabar, bagi pembilang dan penyebut dengan $x^3$: $\frac{3 - 2/x^2 + 1/x^3}{6 + 5/x} \to \frac{3}{6}$, karena suku dengan $\frac{1}{x}$ menuju $0$. Jawaban: **$\frac{1}{2}$**.

**Soal 2.** Gunakan aturan kosinus karena diketahui dua sisi dan sudut apitannya: $c^2 = 7^2 + 10^2 - 2(7)(10)\cos 60^\circ = 49 + 100 - 140 \times \frac{1}{2} = 149 - 70 = 79$. Jadi $c = \sqrt{79} \approx 8{,}9 \text{ cm}$. Soal ini level L2: mengenali aturan yang tepat adalah keterampilan utamanya.

**Soal 3.** Substitusi $x = 5$ menghasilkan $\frac{0}{0}$, jadi faktorkan: $\frac{(x - 5)(x + 5)}{x - 5}$. Untuk semua $x \neq 5$, bentuk ini sama dengan $x + 5$. Saat $x$ menuju $5$, nilainya menuju $10$, sehingga limitnya **$10$**. Nilai $f(5)$ tidak relevan karena limit mendefinisikan nilai yang *didekati* fungsi di sekitar titik, bukan nilai fungsi *di* titik itu, bahkan jika fungsi tidak terdefinisi di $x = 5$, limit tetap ada selama perilaku kiri dan kanannya menuju nilai yang sama. Ini menguji pemahaman konsep, bukan sekadar teknik.

**Soal 4.** A benar dari definisi logaritma ($2^3 = 8$). B salah: logaritma tidak mendistribusikan atas penjumlahan. C salah: $f(x) = |x|$ bukan satu-satu pada semua bilangan real, karena $f(2) = f(-2) = 2$, jadi tidak memiliki invers sebagai fungsi. D benar: limit kiri dan kanan $|x|$ di $0$ sama-sama $0$.

**Soal 5.** a benar menurut sifat gradien garis tegak lurus nonvertikal. b salah: tanda limit bergantung pada koefisien utama dan arah limit, dapat $+\infty$ atau $-\infty$. c benar: rumus jumlah $n$ suku pertama deret aritmetika adalah $S_n = \frac{n}{2}(a_1 + a_n)$.

**Soal 6.** Pangkat pembilang ($3$) lebih tinggi dari penyebut ($2$), jadi besar nilai menuju tak hingga. Untuk $x \to +\infty$, $3x^3$ positif sedangkan $x^2$ positif, sehingga hasilnya menuju $+\infty$.

**Soal 7.** Faktorkan: $(x - 3)(x - 5) > 0$. Hasil kali dua faktor positif bila keduanya positif atau keduanya negatif, yaitu saat $x$ berada di luar kedua pembuat nol: $x < 3$ atau $x > 5$. Periksa $x = 0$: $15 > 0$, benar; $x = 4$: $16 - 32 + 15 = -1 > 0$, salah.

**Soal 8.** Rasio $r = 2$, suku pertama $a = 3$. Suku ketujuh: $a_7 = 3 \cdot 2^{6} = 3 \cdot 64 = 192$.

**Soal 9.** Kurangkan persamaan kedua dari persamaan pertama: $2y = 8$, jadi $y = 4$. Kemudian $x + z = 8$ dan $x - z = -2$; jumlahkan: $2x = 6$, jadi $x = 3$ (dan $z = 5$). Periksa: $3 + 4 + 5 = 12$; $3 - 4 + 5 = 4$; $3 + 4 - 5 = 2$.

**Soal 10.** Sisi di hadapan sudut $60^\circ$ adalah sisi miring kali $\sin 60^\circ$: $12 \cdot \frac{\sqrt{3}}{2} = 6\sqrt{3} \text{ cm}$.

**Soal 11.** A benar menurut penurunan rumus deret geometri. B benar: jumlah langsung $3 + 6 + 12 + 24 + 48 = 93$. C salah: suku ke-$n$ adalah $ar^{n-1}$, bukan $ar^n$ (untuk $n = 1$ harus memberi $a$). D benar: bila $r = 1$, tiap suku sama dengan $a$.

**Soal 12.** a benar: $\frac{h}{18} = \frac{80}{120}$ memberi $h = 18 \cdot \frac{2}{3} = 12 \text{ m}$. b benar: $\sin 30^\circ = \frac{1}{2} = \cos 60^\circ$. c salah: membagi dengan bilangan negatif membalik tanda, sehingga $-3x > 9$ menjadi $x < -3$.

**Soal 13.** Terapkan $g$ dulu: $g(2) = 2^2 = 4$, lalu $f(4) = 2 \cdot 4 + 1 = 9$ (jawaban A). Urutan komposisi dibaca dari dalam ke luar; $(g \circ f)(2)$ memberi hasil lain.

**Soal 14.** Karena $81 = 3^4$, persamaan menjadi $3^{2x} = 3^4$, sehingga $2x = 4$ dan $x = 2$ (jawaban C).

**Soal 15.** Aturan sinus: $\frac{b}{\sin 60^\circ} = \frac{a}{\sin 30^\circ} = \frac{8}{\frac{1}{2}} = 16$, sehingga $b = 16 \cdot \frac{\sqrt{3}}{2} = 8\sqrt{3} \text{ cm}$ (jawaban C).


---

[← Sebelumnya](sma-bahasa-inggris.md) | [Daftar Isi](index.md) | [Berikutnya →](sma-bahasa-indonesia-tingkat-lanjut.md)

Sumber: Pusmendik; Permendikdasmen 9/2025; Kepmen 56/2026; Perkaban 045/H/AN/2025.
