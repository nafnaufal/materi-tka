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

Definisi: Fungsi komposisi $(f \circ g)(x) = f(g(x))$ adalah fungsi yang diperoleh dengan menerapkan $g$ terlebih dahulu, kemudian $f$ pada hasilnya. Fungsi invers $f^{-1}$ adalah fungsi yang membalikkan pemetaan $f$, sehingga $f^{-1}(f(x)) = x$.

### Rumus dan Konsep

Sifat-sifat yang paling sering diuji — dan paling sering menjadi jebakan — adalah sebagai berikut:

- Logaritma: $\log(ab) = \log a + \log b$. Perlu diingat bahwa $\log(a + b)$ **tidak** sama dengan $\log a + \log b$.
- Eksponen: $a^m \cdot a^n = a^{m+n}$, sedangkan $(a^m)^n = a^{mn}$. Kedua aturan ini tidak boleh tertukar.
- Pertidaksamaan: jika kedua ruas dikalikan atau dibagi dengan bilangan negatif, tanda pertidaksamaan harus dibalik.
- Barisan aritmetika: $a_n = a_1 + (n-1)d$ dengan beda $d$ tetap.
- Deret geometri: $S_n = a \frac{r^n - 1}{r - 1}$ untuk $r \neq 1$.

### Contoh

**Contoh 1 — Persamaan kuadrat.** Selesaikan $x^2 - 5x + 6 = 0$. Faktorkan menjadi $(x - 2)(x - 3) = 0$, sehingga $x = 2$ atau $x = 3$.

**Contoh 2 — Soal cerita (L2).** Luas persegi panjang $24 \text{ cm}^2$ dan panjangnya $2 \text{ cm}$ lebih dari lebarnya. Tentukan dimensinya. Modelkan dengan lebar $x$: $x(x + 2) = 24$, sehingga $x^2 + 2x - 24 = 0$. Faktor: $(x + 6)(x - 4) = 0$. Ambil $x = 4$ karena panjang harus positif. Jadi lebarnya $4 \text{ cm}$ dan panjangnya $6 \text{ cm}$.

### Strategi Menjawab

Terjemahkan kalimat ke model aljabar dulu sebelum menghitung. Kata "lebih dari", "kali", dan "setengah dari" adalah petunjuk operasi. Pada soal L3, biasanya dua konsep digabung — misalnya logaritma yang diselesaikan lewat persamaan kuadrat. Pecah menjadi langkah-langkah kecil dan periksa syaratnya (misalnya nilai di dalam logaritma harus positif).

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
- Persamaan garis $y = mx + c$: gradien $m$ adalah perubahan $y$ per perubahan $x$. Dua garis sejajar bergradien sama; dua garis tegak lurus hasil kali gradiennya $-1$.
- Volume tabung: $V = \pi r^2 t$.
- Nilai-nilai trigonometri sudut istimewa perlu dihafal ($\sin 30^\circ = \frac{1}{2}$, $\cos 60^\circ = \frac{1}{2}$, dan sebagainya), tetapi yang utama adalah memahami kapan tiap aturan dipakai.

### Contoh

**Contoh 1 — Aturan kosinus.** Segitiga dengan sisi $a = 8$, $b = 5$, dan sudut apitan $C = 60^\circ$. Cari sisi $c$:

$$c^2 = a^2 + b^2 - 2ab\cos C = 64 + 25 - 2(8)(5)\left(\frac{1}{2}\right) = 89 - 40 = 49$$

sehingga $c = 7$.

**Contoh 2 — Volume.** Tabung berjari-jari $7 \text{ cm}$ dan tinggi $10 \text{ cm}$ memiliki volume $V = \pi r^2 t = \frac{22}{7} \times 49 \times 10 = 1540 \text{ cm}^3$.

### Strategi Menjawab

Pada soal L3, geometri sering menggabungkan beberapa bangun, misalnya kerucut di dalam bola. Selalu buat sketsa dan tulis semua ukuran yang diketahui maupun yang dapat diturunkan. Kenali segitiga sebangun: sudut yang sama menghasilkan sisi yang sebanding, dan ini sering menjadi jalan pintas tanpa rumus panjang. Perhatikan satuan — jebakan klasik soal pengukuran adalah campuran satuan (cm dan m, derajat dan radian).

## Bab 3: Kalkulus — Limit

### Pengantar

Kalkulus dalam kisi-kisi TKA ini **dibatasi pada Limit**; turunan dan integral tidak termasuk. Yang diuji adalah limit fungsi aljabar, termasuk limit di tak hingga, serta penalaran tentang perilaku fungsi saat $x$ mendekati suatu titik.

### Definisi

#### Definisi: Limit fungsi

Definisi: Limit $\lim_{x \to a} f(x) = L$ berarti nilai $f(x)$ makin dekat ke $L$ saat $x$ makin dekat ke $a$. Nilai limit tidak bergantung pada nilai $f(a)$ itu sendiri — $f(a)$ bahkan boleh tidak terdefinisi, tetapi limitnya tetap ada.

### Rumus dan Konsep

Teknik dasar untuk limit bentuk aljabar:

- **Substitusi langsung**: coba masukkan $x = a$. Jika hasilnya bentuk tentu (bukan $\frac{0}{0}$), itu jawabannya. Contoh: $\lim_{x \to 2} (3x + 1) = 7$.
- **Bentuk $\frac{0}{0}$**: faktorkan atau kalikan dengan sekawan. Contoh: $\lim_{x \to 3} \frac{x^2 - 9}{x - 3}$. Substitusi memberi $\frac{0}{0}$. Faktorkan: $\frac{(x-3)(x+3)}{x-3} = x + 3$ (untuk $x \neq 3$), sehingga limitnya $3 + 3 = 6$. Untuk bentuk akar, misalnya $\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4}$: kalikan sekawan sehingga menjadi $\frac{1}{\sqrt{x} + 2}$, dan limitnya $= \frac{1}{4}$.
- **Limit di tak hingga** untuk fungsi rasional: bandingkan pangkat tertinggi pembilang ($n$) dan penyebut ($m$). Jika $n < m$, limit $= 0$. Jika $n = m$, limit $=$ perbandingan koefisien utama. Jika $n > m$, limitnya tak hingga. Contoh: $\lim_{x \to \infty} \frac{2x^2 + 3}{5x^2 - x + 7} = \frac{2}{5}$.

### Contoh

**Contoh — Limit kiri dan kanan (L3).** Diketahui $f(x) = \frac{x - 2}{x - 2}$ untuk $x \neq 2$. Dari kiri maupun kanan, nilai $f(x)$ mendekati $1$, jadi limitnya $1$ — meski $f(2)$ tidak terdefinisi. Sebaliknya, fungsi yang berubah arah tajam (misalnya fungsi nilai mutlak di titik beloknya) dapat memiliki limit kiri dan kanan yang berbeda; bila berbeda, limit di titik itu tidak ada.

### Strategi Menjawab

Selalu substitusi dulu: cara ini cepat dan menyaring mayoritas soal L1–L2. Jika muncul $\frac{0}{0}$, barulah identifikasi strukturnya — selisih kuadrat? Akar? Pecahan bertingkat? Jika $x$ menuju tak hingga, bagi pembilang dan penyebut dengan pangkat tertinggi $x$, lalu ingat bahwa $\frac{1}{x} \to 0$ saat $x \to \infty$. Jangan menganggap $\frac{0}{0}$ berarti "tidak ada limit" — itu jebakan paling umum; $\frac{0}{0}$ berarti bentuknya perlu diolah dulu.

## Latihan

1. Tentukan $\lim_{x \to \infty} \frac{3x^3 - 2x + 1}{6x^3 + 5x^2}$.
2. Sebuah segitiga memiliki sisi $7 \text{ cm}$ dan $10 \text{ cm}$ dengan sudut apitan $60^\circ$. Hitung panjang sisi ketiga.
3. Tentukan $\lim_{x \to 5} \frac{x^2 - 25}{x - 5}$ dan jelaskan mengapa nilai $f(5)$ tidak memengaruhi jawaban.

### Pembahasan

**Soal 1.** Substitusi langsung tidak dapat dipakai karena $x$ menuju tak hingga. Bandingkan pangkat: pembilang dan penyebut sama-sama berpangkat tertinggi $3$, sehingga limit sama dengan perbandingan koefisien utama: $\frac{3}{6} = \frac{1}{2}$. Secara aljabar, bagi pembilang dan penyebut dengan $x^3$: $\frac{3 - 2/x^2 + 1/x^3}{6 + 5/x} \to \frac{3}{6}$, karena suku dengan $\frac{1}{x}$ menuju $0$. Jawaban: **$\frac{1}{2}$**.

**Soal 2.** Gunakan aturan kosinus karena diketahui dua sisi dan sudut apitannya: $c^2 = 7^2 + 10^2 - 2(7)(10)\cos 60^\circ = 49 + 100 - 140 \times \frac{1}{2} = 149 - 70 = 79$. Jadi $c = \sqrt{79} \approx 8{,}9 \text{ cm}$. Soal ini level L2: mengenali aturan yang tepat adalah keterampilan utamanya.

**Soal 3.** Substitusi $x = 5$ menghasilkan $\frac{0}{0}$, jadi faktorkan: $\frac{(x - 5)(x + 5)}{x - 5}$. Untuk semua $x \neq 5$, bentuk ini sama dengan $x + 5$. Saat $x$ menuju $5$, nilainya menuju $10$, sehingga limitnya **$10$**. Nilai $f(5)$ tidak relevan karena limit mendefinisikan nilai yang *didekati* fungsi di sekitar titik, bukan nilai fungsi *di* titik itu — bahkan jika fungsi tidak terdefinisi di $x = 5$, limit tetap ada selama perilaku kiri dan kanannya menuju nilai yang sama. Ini contoh penalaran level L3: memahami konsep, bukan sekadar teknik.

---

[← Sebelumnya](sma-bahasa-inggris.md) | [Daftar Isi](index.md) | [Berikutnya →](sma-bahasa-indonesia-tingkat-lanjut.md)

Sumber: Pusmendik; Permendikdasmen 9/2025; Kepmen 56/2026; Perkaban 045/H/AN/2025.
