# Kimia — TKA SMA (Mata Uji Pilihan)
> Mata uji pilihan SMA. Format: 25 soal, 60 menit, skala skor 200-800.

## Daftar Isi
1. Bab 1: Kimia Dasar
2. Bab 2: Kimia Analitik
3. Bab 3: Kimia Fisik
4. Bab 4: Kimia Organik
5. Bab 5: Proses Ilmiah, Interpretasi Data, dan Konteks

Materi disusun untuk melatih tiga level kognitif: **L1** (mengetahui dan memahami konsep), **L2** (menerapkan rumus dan konsep pada situasi baru), dan **L3** (menalar hubungan antarkonsep, menganalisis data, dan menyimpulkan). Penalaran, bukan hafalan, menjadi kunci.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#ffffff","primaryBorderColor":"#151515","primaryTextColor":"#151515","lineColor":"#151515","secondaryColor":"#E81C2E"}}}%%
flowchart TD
    A[KIMIA TKA SMA] --> B[Bab 1: Kimia Dasar]
    A --> C[Bab 2: Kimia Analitik]
    A --> D[Bab 3: Kimia Fisik]
    A --> E[Bab 4: Kimia Organik]
    A --> F[Bab 5: Proses Ilmiah dan Konteks]
    B --> G[Struktur Atom - Periodik - Ikatan - Stoikiometri]
    C --> H[Larutan - Kesetimbangan - Asam-Basa - Koloid]
    D --> I[Energetika - Laju Reaksi]
    E --> J[Struktur - Gugus Fungsi - Kereaktifan]
    F --> K[Data - Konteks Kesehatan, Lingkungan, Industri]
    G -. prasyarat .-> H
    G -. prasyarat .-> I
    G -. prasyarat .-> J
```

## Bab 1: Kimia Dasar

### Struktur Atom dan Sistem Periodik

#### Definisi
Atom adalah satuan terkecil suatu unsur yang masih mempertahankan identitas kimianya. Atom memiliki inti yang mengandung proton dan, pada sebagian besar atom, neutron; elektron berada di sekitar inti. Inti atom hidrogen-1 hanya mengandung satu proton.

#### Rumus/Konsep
- Konfigurasi elektron mengikuti aturan Aufbau, Pauli, dan Hund.
- Jumlah maksimum elektron pada kulit ke-$n$: $2n^2$.
- Periode = jumlah kulit terisi; golongan = jumlah elektron valensi (golongan A).
- Kecenderungan periodik: dari kiri ke kanan, jari-jari atom mengecil dan keelektronegatifan meningkat; dari atas ke bawah, jari-jari atom membesar dan energi ionisasi menurun.

#### Contoh
Unsur dengan $Z = 15$: konfigurasi $1s^2\,2s^2\,2p^6\,3s^2\,3p^3$ (atau $[Ne]\,3s^2\,3p^3$).
1. Elektron valensi = 5, sehingga golongan VA (15).
2. Kulit terisi sampai $n=3$, sehingga periode 3.

### Ikatan Kimia dan Stoikiometri

#### Definisi
Ikatan kimia adalah gaya tarik yang mengikat atom-atom dalam senyawa; stoikiometri adalah hubungan kuantitatif massa dan mol pereaksi-pereaksi dalam reaksi kimia.

#### Rumus/Konsep
$$n = \frac{m}{M_r}, \qquad n = \frac{V_{\text{gas}}}{V_m}\ \left(V_m = 22{,}4\ \text{L/mol pada STP}\right)$$
- Ikatan ion: transfer elektron (logam + nonlogam); ikatan kovalen: pemakaian bersama pasangan elektron.
- Geometri molekul ditentukan oleh domain elektron (teori VSEPR), misalnya $CH_4$ *tetrahedral*, $NH_3$ piramida trigonal, $BF_3$ *trigonal planar*.

#### Contoh
Berapa massa $CO_2$ dari pembakaran sempurna 24 g karbon? ($A_r\ C = 12$, $O = 16$)
1. Reaksi: $C + O_2 \rightarrow CO_2$.
2. Mol $C = 24/12 = 2$ mol, sehingga mol $CO_2 = 2$ mol.
3. Massa $CO_2 = 2 \times 44 = 88$ g.

### Pereaksi Pembatas

Bila kedua pereaksi tersedia dalam jumlah yang tidak sesuai rasio stoikiometri, pereaksi yang habis lebih dulu (pereaksi pembatas) menentukan jumlah produk. Caranya: hitung mol tiap pereaksi, bagi dengan koefisiennya, dan bandingkan; yang hasil baginya lebih kecil adalah pembatas.

**Contoh.** Sebanyak $4{,}8$ g Mg direaksikan dengan $5{,}6$ L gas $O_2$ pada STP menurut $2Mg + O_2 \rightarrow 2MgO$ ($A_r$ Mg = 24). Mol Mg $= 4{,}8/24 = 0{,}2$ mol; mol $O_2 = 5{,}6/22{,}4 = 0{,}25$ mol. Bagi dengan koefisien: Mg $0{,}2/2 = 0{,}1$; $O_2$ $0{,}25/1 = 0{,}25$. Mg adalah pembatas karena $0{,}1 < 0{,}25$. Mol MgO yang terbentuk $= 0{,}2$ mol (rasio Mg:MgO = 2:2), massanya $0{,}2 \times 40 = 8$ g. $O_2$ yang terpakai hanya $0{,}1$ mol, sisanya $0{,}15$ mol tidak bereaksi. Jebakan umum: memakai pereaksi yang jumlah molnya lebih besar sebagai penentu produk.

### Kepolaran Molekul dan Gaya Antarmolekul

Ikatan kovalen bersifat polar bila kedua atomnya berbeda keelektronegatifan: pasangan elektron tertarik ke atom yang lebih elektronegatif. Namun molekul baru bersifat polar bila momen dipol ikatannya tidak saling meniadakan, yang bergantung pada bentuk molekul. $HCl$ polar karena Cl jauh lebih elektronegatif daripada H. $CO_2$ nonpolar meskipun ikatan $C=O$ polar, karena molekulnya linear dan kedua momen dipolnya berlawanan arah sehingga saling meniadakan. $H_2O$ polar karena bentuknya bengkok, sehingga momen dipol ikatan $O-H$ tidak saling meniadakan.

Gaya antarmolekul menentukan sifat fisis seperti titik didih. Gaya London (dispersi) ada pada semua molekul; gaya dipol-dipol hanya pada molekul polar; ikatan hidrogen adalah gaya dipol-dipol yang sangat kuat dan hanya terjadi bila H terikat langsung pada N, O, atau F, lalu berinteraksi dengan pasangan elektron bebas N, O, atau F pada molekul lain. Titik didih air yang tinggi untuk ukuran molekulnya dijelaskan oleh ikatan hidrogen antarmolekul air.

### Strategi Menjawab
Jari-jari atom umumnya mengecil dari kiri ke kanan dalam satu periode karena muatan inti efektif meningkat sehingga elektron tertarik lebih kuat. Dalam satu golongan, jari-jari umumnya membesar ke bawah karena penambahan kulit elektron. Energi ionisasi dan keelektronegatifan dipengaruhi oleh tarikan inti terhadap elektron, sehingga kecenderungannya berkaitan dengan perubahan muatan inti efektif dan jarak elektron dari inti. Untuk L2, selalu mulai dari mengubah satuan ke mol. Untuk L3, soal stoikiometri sering menyembunyikan pereaksi pembatas: bandingkan rasio mol tersedia dengan rasio stoikiometri sebelum berhitung.

## Bab 2: Kimia Analitik

### Larutan dan Kesetimbangan

#### Definisi
Konsentrasi molaritas adalah jumlah mol zat terlarut per liter larutan; kesetimbangan kimia adalah keadaan reaksi bolak-balik ketika laju maju sama dengan laju mundur sehingga konsentrasi zat tetap.

#### Rumus/Konsep
$$M = \frac{n_{\text{zat}}}{V_{\text{larutan (L)}}}, \qquad K_c = \frac{[C]^c[D]^d}{[A]^a[B]^b}\ \text{untuk}\ aA + bB \rightleftharpoons cC + dD$$
- Asas Le Chatelier: sistem bergeser melawan perubahan (konsentrasi, tekanan/volume, suhu).
- Zat padat dan pelarut murni tidak masuk dalam ungkapan $K$.

### Konsentrasi Larutan dan Sifat Koligatif

Molaritas bukan satu-satunya cara menyatakan konsentrasi. Persen massa adalah massa zat terlarut dibagi massa larutan, dikali 100. Konsentrasi ppm adalah massa zat terlarut dalam miligram per kilogram larutan. Molalitas $m$ adalah mol zat terlarut per kilogram pelarut, $m = \frac{n}{\text{kg pelarut}}$, dan berbeda dari molaritas karena penyebutnya massa pelarut, bukan volume larutan. Fraksi mol $X$ adalah mol satu komponen dibagi mol total larutan, $X_i = \frac{n_i}{n_{\text{total}}}$.

**Contoh.** Sebanyak 10 g NaCl dilarutkan dalam 90 g air ($M_r$ NaCl = 58,5). Persen massanya $\frac{10}{100} \times 100 = 10$. Mol NaCl $= \frac{10}{58{,}5} \approx 0{,}171$ mol, sehingga molalitasnya $\frac{0{,}171}{0{,}09} \approx 1{,}9$ mol/kg.

Sifat koligatif larutan bergantung pada jumlah partikel zat terlarut, bukan pada jenisnya: penurunan tekanan uap, kenaikan titik didih $\Delta T_b = K_b \cdot m$, penurunan titik beku $\Delta T_f = K_f \cdot m$, dan tekanan osmosis $\pi = MRT$. Karena itu, satu mol zat yang terurai menjadi dua partikel memberi efek koligatif kira-kira dua kali lipat dibanding satu mol zat yang tidak terurai.

#### Contoh
Pada $N_2 + 3H_2 \rightleftharpoons 2NH_3$, $\Delta H < 0$. Apa pengaruh kenaikan suhu?
1. Reaksi eksoterm; kenaikan suhu dianggap "penambahan panas".
2. Sistem bergeser ke arah yang menyerap panas, yaitu ke kiri.
3. Kesimpulan: $[NH_3]$ berkurang, nilai $K_c$ mengecil.

### Menghitung Tetapan Kesetimbangan

$K_c$ dihitung dari konsentrasi saat setimbang, dengan tiap konsentrasi dipangkatkan koefisiennya. Zat padat murni dan pelarut murni tidak masuk ungkapan $K$.

**Contoh.** Pada kesetimbangan $N_2 + 3H_2 \rightleftharpoons 2NH_3$ terukur $[N_2] = 0{,}1$ M, $[H_2] = 0{,}3$ M, dan $[NH_3] = 0{,}2$ M. Maka $K_c = \frac{[NH_3]^2}{[N_2][H_2]^3} = \frac{(0{,}2)^2}{(0{,}1)(0{,}3)^3} = \frac{0{,}04}{0{,}1 \times 0{,}027} = \frac{0{,}04}{0{,}0027} \approx 14{,}8$. Nilai $K_c$ yang lebih besar dari 1 menunjukkan kesetimbangan lebih condong ke produk pada kondisi itu. Jebakan umum: lupa memangkatkan konsentrasi dengan koefisien, atau memasukkan zat padat ke dalam ungkapan $K$.

### Asam-Basa, pH, dan Koloid

#### Definisi
pH adalah logaritma negatif konsentrasi ion hidrogen dalam larutan; koloid adalah dispersi partikel berukuran antara 1 nm dan 100 nm dalam medium lain.

#### Rumus/Konsep
$$pH = -\log[H^+], \qquad pOH = -\log[OH^-], \qquad pH + pOH = 14\ (25^\circ C)$$
- Asam kuat: terionisasi sempurna. Untuk asam lemah monoprotik $HA$ berkonsentrasi awal $C$, jika ionisasi kecil dibandingkan $C$, pendekatan $[H^+]\approx\sqrt{K_aC}$ dapat digunakan. Jika pendekatan ini tidak terpenuhi, gunakan persamaan kesetimbangan $K_a=\frac{[H^+][A^-]}{[HA]}$. Turunan pendekatannya: misalkan $[H^+] = [A^-] = x$ dan $[HA] \approx C$ bila $x \ll C$, maka $K_a \approx \frac{x^2}{C}$, sehingga $x = [H^+] \approx \sqrt{K_aC}$.
- Larutan penyangga: asam lemah + basa konjugasinya (atau sebaliknya).
- Sifat koloid: efek Tyndall, gerak Brown, adsorpsi, muatan koloid (misalnya koloid $Fe(OH)_3$ bermuatan positif).

#### Contoh
pH larutan $CH_3COOH$ 0,1 M ($K_a = 10^{-5}$):
1. $[H^+] = \sqrt{10^{-5} \times 10^{-1}} = \sqrt{10^{-6}} = 10^{-3}$ M.
2. $pH = -\log(10^{-3}) = 3$.

### Larutan Penyangga: Cara Kerja

Larutan penyangga mempertahankan pH hampir tetap saat sedikit asam atau basa ditambahkan. Penyangga asam terdiri dari asam lemah dan basa konjugasinya, misalnya $CH_3COOH/CH_3COO^-$. Bila sedikit asam ($H^+$) ditambahkan, basa konjugasi menangkapnya: $CH_3COO^- + H^+ \rightarrow CH_3COOH$. Bila sedikit basa ($OH^-$) ditambahkan, asam lemah menetralkannya: $CH_3COOH + OH^- \rightarrow CH_3COO^- + H_2O$. Karena kedua komponen tersedia dalam jumlah besar dibanding zat yang ditambahkan, perubahan pH menjadi kecil.

pH penyangga asam dihitung dengan persamaan Henderson-Hasselbalch: $pH = pK_a + \log\frac{[\text{basa konjugasi}]}{[\text{asam}]}$. Turunannya: dari $K_a = \frac{[H^+][A^-]}{[HA]}$ diperoleh $[H^+] = K_a\frac{[HA]}{[A^-]}$, lalu $-\log$ kedua ruas memberi $pH = pK_a + \log\frac{[A^-]}{[HA]}$. Jika konsentrasi keduanya sama, $pH = pK_a$. Penyangga bekerja paling baik bila pH larutan dekat dengan $pK_a$ pasangannya. Contoh dalam tubuh: penyangga $H_2CO_3/HCO_3^-$ menjaga pH darah sekitar 7,4.

### Hidrolisis Garam dan Hasil Kali Kelarutan

Garam yang berasal dari asam lemah atau basa lemah dapat terhidrolisis, yaitu ionnya bereaksi dengan air dan mengubah pH larutan. Aturannya: garam dari asam kuat dan basa kuat tidak terhidrolisis, larutannya netral dengan pH 7; garam dari asam lemah dan basa kuat terhidrolisis sebagian menjadi basa, larutannya basa dengan pH lebih dari 7; garam dari asam kuat dan basa lemah terhidrolisis sebagian menjadi asam, larutannya asam dengan pH kurang dari 7; garam dari asam lemah dan basa lemah terhidrolisis kedua ionnya, dan pH-nya bergantung pada perbandingan $K_a$ asam dan $K_b$ basa pembentuknya.

**Contoh.** Natrium asetat, $CH_3COONa$, berasal dari asam lemah $CH_3COOH$ dan basa kuat NaOH. Ion asetat terhidrolisis: $CH_3COO^- + H_2O \rightleftharpoons CH_3COOH + OH^-$, sehingga larutannya basa dengan pH lebih dari 7. Sebaliknya, $NH_4Cl$ berasal dari basa lemah $NH_3$ dan asam kuat HCl, sehingga ion $NH_4^+$ terhidrolisis menghasilkan $H^+$ dan larutannya asam.

Hasil kali kelarutan $K_{sp}$ adalah tetapan kesetimbangan kelarutan garam yang sukar larut. Untuk $A_mB_n(s) \rightleftharpoons mA^{n+} + nB^{m-}$, $K_{sp} = [A^{n+}]^m[B^{m-}]^n$, dengan zat padat tidak masuk ungkapan. Jika kelarutan molarnya $s$, untuk garam 1:1 seperti AgCl berlaku $K_{sp} = s^2$. **Contoh.** $K_{sp}$ AgCl $= 1{,}8 \times 10^{-10}$, sehingga $s = \sqrt{1{,}8 \times 10^{-10}} \approx 1{,}34 \times 10^{-5}$ M. Garam mengendap bila hasil kali konsentrasi ionnya melebihi $K_{sp}$.

### Sifat Koloid: Mekanisme

Sifat koloid muncul karena ukuran partikelnya (1-100 nm): cukup besar untuk menghamburkan cahaya, cukup kecil untuk tidak mengendap.

- **Efek Tyndall**: berkas cahaya tampak jalurnya saat melewati koloid karena partikel koloid menghamburkan cahaya. Larutan sejati tidak menunjukkan efek ini karena partikelnya terlalu kecil untuk menghamburkan cahaya tampak.
- **Gerak Brown**: partikel koloid bergerak zig-zag tanpa henti karena ditumbuk terus-menerus oleh molekul medium dari segala arah. Gerak ini membantu koloid tetap tersebar dan tidak cepat mengendap.
- **Adsorpsi**: partikel koloid menyerap ion atau molekul pada permukaannya, sehingga permukaannya bermuatan. Muatan sejenis pada tiap partikel membuat partikel saling tolak dan koloid stabil; menambahkan elektrolit dapat menetralkan muatan itu dan menyebabkan koagulasi (penggumpalan).

### Strategi Menjawab
Soal L3 kesetimbangan biasanya menguji "geser, lalu apa akibatnya": uraikan pergeseran dengan Le Chatelier, baru tarik kesimpulan pada $K$, konsentrasi, atau hasil. Untuk pH, identifikasi dulu: kuat atau lemah, berapa valensi asamnya, lalu pilih rumus. Waspadai pengenceran: $M_1V_1 = M_2V_2$.

## Bab 3: Kimia Fisik

### Energetika Reaksi (Termodinamika)

#### Definisi
Perubahan entalpi ($\Delta H$) adalah jumlah kalor yang diserap atau dilepas sistem pada tekanan tetap; reaksi eksoterm melepas kalor ($\Delta H < 0$), reaksi endoterm menyerap kalor ($\Delta H > 0$).

#### Rumus/Konsep
$$\Delta H^\circ_{\text{reaksi}}=\sum_{\text{produk}} \nu_i\Delta H^\circ_{f,i}-\sum_{\text{pereaksi}} \nu_i\Delta H^\circ_{f,i}$$ dengan $\nu_i$ adalah koefisien stoikiometri zat dalam persamaan reaksi setara.
- Alternatif: $\Delta H$ dari energi ikatan dan hukum Hess (penjumlahan beberapa persamaan reaksi).
- $q = m \cdot c \cdot \Delta T$ untuk kalor penukar panas.

#### Contoh
Diketahui: $C + O_2 \rightarrow CO_2$, $\Delta H_1 = -394$ kJ; $2CO + O_2 \rightarrow 2CO_2$, $\Delta H_2 = -566$ kJ. Tentukan $\Delta H$ reaksi $C + \tfrac{1}{2}O_2 \rightarrow CO$.
1. Tulis reaksi target; balik reaksi kedua lalu bagi dua: $CO_2 \rightarrow CO + \tfrac{1}{2}O_2$, $\Delta H = +283$ kJ.
2. Jumlahkan dengan reaksi pertama: $-394 + 283 = -111$ kJ.

### Dinamika Reaksi (Laju Reaksi)

#### Definisi
Laju reaksi adalah perubahan konsentrasi pereaksi (berkurang) atau produk (bertambah) per satuan waktu.

#### Rumus/Konsep
Untuk reaksi umum $aA+bB\rightarrow cC+dD$, laju reaksi didefinisikan sebagai $v=-\frac{1}{a}\frac{\Delta[A]}{\Delta t}=-\frac{1}{b}\frac{\Delta[B]}{\Delta t}=\frac{1}{c}\frac{\Delta[C]}{\Delta t}=\frac{1}{d}\frac{\Delta[D]}{\Delta t}$. Koefisien diperlukan agar laju yang dihitung dari setiap zat bernilai sama.
- Faktor yang mempercepat: konsentrasi, luas permukaan, suhu, katalis.
- Katalis menurunkan energi aktivasi tanpa mengubah $\Delta H$.
- Persamaan Arrhenius: $k = A\,e^{-E_a/RT}$, semakin kecil $E_a$ atau semakin tinggi $T$, semakin besar konstanta laju.

#### Contoh
Reaksi $A \rightarrow B$: konsentrasi $A$ turun dari 0,8 M menjadi 0,2 M dalam 20 sekon.
1. $\Delta[A] = -0{,}6$ M selama 20 s.
2. Laju $= -(-0{,}6)/20 = 0{,}03$ M/s.

### Hukum Laju dan Orde Reaksi

Laju reaksi umumnya bergantung pada konsentrasi pereaksi menurut hukum laju $v = k[A]^m[B]^n$, dengan $m$ dan $n$ orde reaksi terhadap $A$ dan $B$. Orde tidak ditentukan dari koefisien persamaan reaksi, melainkan dari data eksperimen: bandingkan dua percobaan yang hanya satu konsentrasinya berubah.

**Contoh.** Reaksi $A + B \rightarrow$ produk diukur pada tiga percobaan:

| Percobaan | $[A]$ (M) | $[B]$ (M) | Laju awal (M/s) |
|---|---|---|---|
| 1 | 0,1 | 0,1 | $2 \times 10^{-3}$ |
| 2 | 0,2 | 0,1 | $8 \times 10^{-3}$ |
| 3 | 0,1 | 0,2 | $4 \times 10^{-3}$ |

Dari percobaan 1 ke 2, $[A]$ digandakan dan laju menjadi 4 kali: $2^m = 4$, sehingga $m = 2$. Dari percobaan 1 ke 3, $[B]$ digandakan dan laju menjadi 2 kali: $2^n = 2$, sehingga $n = 1$. Hukum lajunya $v = k[A]^2[B]$, orde total 3. Konstanta laju $k$ diperoleh dari satu percobaan: $k = \frac{2 \times 10^{-3}}{(0{,}1)^2(0{,}1)} = 2\ \text{M}^{-2}\text{s}^{-1}$.

### Strategi Menjawab
Untuk soal grafik (L3), jangan hanya melihat bentuk kurva: analisis kemiringan (laju) dan titik setimbang (datar). Untuk hukum Hess, tuliskan reaksi target lebih dulu, atur persamaan bantu, lalu jumlahkan. Ingat: mengubah koefisien berarti mengalikan $\Delta H$; membalik reaksi berarti mengubah tanda $\Delta H$.

## Bab 4: Kimia Organik

### Struktur dan Isomeri

#### Definisi
Senyawa organik adalah senyawa karbon (kecuali karbida, karbonat, dan oksida karbon); isomeri adalah gejala dua senyawa memiliki rumus molekul sama tetapi struktur atau sifat berbeda.

#### Rumus/Konsep
- Alkana $C_nH_{2n+2}$, alkena $C_nH_{2n}$, alkuna $C_nH_{2n-2}$.
- Isomeri struktur: rantai, posisi, dan gugus fungsi.
- Hibridisasi: $sp^3$ (ikatan tunggal), $sp^2$ (rangkap dua), $sp$ (rangkap tiga).

#### Contoh
Tuliskan isomer rantai $C_5H_{12}$:
1. Rantai lurus: $n$-pentana ($CH_3CH_2CH_2CH_2CH_3$).
2. Rantai cabang: 2-metilbutana dan 2,2-dimetilpropana.
3. Total tiga isomer; semua memiliki rumus molekul sama $C_5H_{12}$.

### Gugus Fungsi dan Kereaktifan

#### Definisi
Gugus fungsi adalah atom atau gugus atom dalam molekul yang menentukan sifat kimia khas senyawa tersebut.

#### Rumus/Konsep
| Gugus | Rumus | Contoh senyawa |
|---|---|---|
| Hidroksil | $-OH$ | Alkohol, fenol |
| Karboksil | $-COOH$ | Asam karboksilat |
| Karbonil | $C=O$ (aldehida/keton) | Aldehida, keton |
| Amino | $-NH_2$ | Amina |
| Ester | $-COO-$ | Ester |

- Reaksi substitusi (terutama alkana), adisi (alkena/alkuna), eliminasi, dan esterifikasi (asam + alkohol $\rightleftharpoons$ ester + air).
- Tautomeri dan resonansi menjelaskan kestabilan senyawa tertentu.

#### Contoh
Reaksi etena dengan $Br_2$:
1. Ikatan rangkap $C=C$ bersifat tak jenuh.
2. $Br_2$ menambahkan (adisi) ke ikatan rangkap: $CH_2{=}CH_2 + Br_2 \rightarrow CH_2Br{-}CH_2Br$.
3. Warna merah $Br_2$ pudar: uji keterjenuhan.

### Jenis-Jenis Reaksi Senyawa Karbon

Lima jenis reaksi yang paling sering diuji, beserta ciri pemicunya:

- **Pembakaran**: senyawa karbon + $O_2$ menghasilkan $CO_2 + H_2O$ bila pembakaran sempurna. Contoh: $CH_4 + 2O_2 \rightarrow CO_2 + 2H_2O$. Periksa penyetaraan: C 1 = 1, H 4 = 4, O 4 = 4.
- **Substitusi**: satu atom atau gugus diganti oleh yang lain; khas alkana. Contoh: $CH_4 + Cl_2 \rightarrow CH_3Cl + HCl$ dengan bantuan cahaya.
- **Adisi**: dua zat bergabung dan ikatan rangkap berkurang; khas alkena dan alkuna. Contoh pada subbab sebelumnya: etena + $Br_2$ menjadi 1,2-dibromoetana.
- **Eliminasi**: satu molekul kecil (misalnya $H_2O$) dilepas dan terbentuk ikatan rangkap. Contoh: etanol dengan asam sulfat pekat dan pemanasan menghasilkan etena + air: $CH_3CH_2OH \rightarrow CH_2{=}CH_2 + H_2O$.
- **Esterifikasi**: asam karboksilat + alkohol menghasilkan ester + air, dan reaksinya bolak-balik. Contoh: asam asetat + etanol $\rightleftharpoons$ etil asetat + air.

Untuk menentukan jenis reaksi, tanyakan dulu: apakah ikatan rangkap berkurang (adisi), bertambah (eliminasi), atau jumlah ikatannya tetap tetapi satu gugus bertukar (substitusi)?

### Mengapa Gugus Fungsi Menentukan Reaktivitas

Gugus fungsi menentukan reaktivitas karena mengatur distribusi elektron dalam molekul. Tiga pengaruh utama:

- **Kepolaran**: atom yang lebih elektronegatif, seperti O dan N, menarik elektron ikatan ke arahnya. Ikatan $C=O$ pada aldehida dan keton bersifat polar, sehingga atom C menjadi parsial positif dan mudah diserang oleh nukleofil (spesi kaya elektron).
- **Ikatan pi**: ikatan rangkap $C=C$ memiliki ikatan pi yang elektronnya lebih mudah diakses daripada ikatan sigma. Karena itu alkena mudah mengalami adisi, sedangkan alkana yang hanya berikatan tunggal cenderung mengalami substitusi.
- **Kestabilan produk antara**: gugus yang dapat menstabilkan muatan atau radikal melalui resonansi membuat reaksi tertentu lebih mudah terjadi. Misalnya, ikatan $O-H$ pada fenol lebih mudah melepas $H^+$ daripada pada alkohol karena anion fenoksida distabilkan oleh resonansi cincin benzena.

Prinsipnya: kenali gugus fungsi, tentukan bagian molekul yang kaya atau miskin elektron, lalu prediksi jenis serangan yang mungkin.

### Strategi Menjawab
Identifikasi gugus fungsi lebih dulu karena gugus menentukan reaktivitas (L1–L2). Untuk isomeri (L3), hitung jumlah isomer secara sistematis: mulai dari rantai lurus, lalu potong rantai menjadi cabang. Untuk soal reaksi, tanyakan: jenuh atau tak jenuh? Adisi atau substitusi?

## Bab 5: Proses Ilmiah, Interpretasi Data, dan Konteks

### Metode Ilmiah dan Interpretasi Data

#### Definisi
Metode ilmiah adalah kerja sistematik melalui pengamatan, perumusan hipotesis, eksperimen terkontrol, analisis data, dan penarikan kesimpulan; variabel bebas diubah sengaja, variabel terikat diukur, dan variabel kontrol dijaga tetap.

#### Rumus/Konsep
- Persentase kesalahan: $\text{kesalahan} = \dfrac{|x_{\text{eksperimen}} - x_{\text{teori}}|}{x_{\text{teori}}} \times 100$.
- Rerata: $\bar{x} = \dfrac{\sum x_i}{n}$.
- Grafik: sumbu-x = variabel bebas, sumbu-y = variabel terikat.

#### Contoh
Seorang siswa menguji pengaruh suhu terhadap laju pelarutan gula dengan volume air, massa gula, dan pengadukan yang sama.
1. Variabel bebas: suhu; terikat: waktu larut; kontrol: volume, massa gula, pengadukan.
2. Kesimpulan yang sah hanya boleh menghubungkan suhu dan waktu pelarutan.

### Kimia dalam Konteks Kehidupan

#### Definisi
Kimia kontekstual adalah penerapan prinsip kimia untuk menjelaskan dan memecahkan persoalan rumah tangga, kesehatan, lingkungan, polusi, energi alternatif, dan industri.

#### Rumus/Konsep
- Polutan utama: $CO$ (beracun, mengikat Hb), $SO_2$ dan $NO_x$ (hujan asam: $SO_2 + H_2O \rightarrow H_2SO_3$), CFC (perusak lapisan ozon).
- Kesadahan air terutama disebabkan oleh ion $Ca^{2+}$ dan $Mg^{2+}$. Kesadahan dapat dikurangi, misalnya, dengan pengendapan ion tersebut atau menggunakan penukar ion; penetralan saja tidak menghilangkan ion penyebab kesadahan.
- Energi alternatif: biogas ($CH_4$), biodiesel (transesterifikasi minyak), sel bahan bakar (konversi kimia ke listrik).
- Kesehatan: obat berupa asam/basa lemah, *buffer* dalam darah ($H_2CO_3/HCO_3^-$ menjaga pH sekitar 7,4).

#### Contoh
Mengapa hujan asam merusak bangunan dari kapur (kalsium karbonat)?
1. $SO_2$ teroksidasi menjadi $SO_3$ lalu membentuk $H_2SO_4$ di awan.
2. $CaCO_3 + H_2SO_4 \rightarrow CaSO_4 + H_2O + CO_2$.
3. $CaCO_3$ terlarut, bangunan terkikis.

### Membaca Data dan Grafik: Contoh

Seorang siswa mengukur waktu yang dibutuhkan 5 g gula untuk larut dalam 100 mL air pada berbagai suhu:

| Suhu (°C) | 20 | 30 | 40 | 50 |
|---|---|---|---|---|
| Waktu larut (s) | 120 | 80 | 55 | 38 |

Pola data: waktu larut menurun saat suhu naik, jadi laju pelarutan meningkat dengan suhu. Kesimpulan yang sah: pada rentang suhu yang diuji, kenaikan suhu mempercepat pelarutan gula. Kesimpulan yang tidak sah: gula selalu larut lebih cepat pada suhu berapa pun (data tidak mencakup suhu di luar 20-50 °C), atau suhu adalah satu-satunya faktor (massa gula, volume air, dan pengadukan dijaga tetap, tetapi faktor lain seperti ukuran kristal gula tidak dicatat). Soal L3 sering meminta membedakan kesimpulan yang didukung data dari kesimpulan yang melampaui data.

### Strategi Menjawab
Soal kontekstual TKA hampir selalu L2–L3: kenali fenomena, tentukan konsep kimia yang mendasarinya, lalu terapkan rumus atau prinsip bab-bab sebelumnya. Untuk soal data, periksa satuan, kecenderungan (naik/turun), dan hubungan sebab-akibat sebelum menyimpulkan. Hindari kesimpulan yang melampaui data eksperimen.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#ffffff","primaryBorderColor":"#151515","primaryTextColor":"#151515","lineColor":"#151515","secondaryColor":"#E81C2E"}}}%%
flowchart TD
    A[Soal Kimia] --> B{Jenis masalah}
    B --> C[Struktur dan reaksi]
    B --> D[Larutan dan kesetimbangan]
    B --> E[Energi dan laju reaksi]
    B --> F[Senyawa karbon]
    C --> G[Pilih konsep struktur atau stoikiometri yang relevan]
    D --> H[Analisis konsentrasi dan kesetimbangan]
    E --> I[Analisis kalor atau laju reaksi]
    F --> J[Analisis struktur atau reaksi senyawa karbon]
    G --> K[Periksa satuan dan konteks]
    H --> K
    I --> K
    J --> K
```

## Latihan

1. (L2) Sebanyak 13 g Zn direaksikan dengan 100 mL larutan HCl 2 M menurut reaksi $Zn + 2HCl \rightarrow ZnCl_2 + H_2$. Jika $A_r$ Zn = 65, volume gas $H_2$ yang terbentuk pada STP adalah … A. 1,12 L B. 2,24 L C. 4,48 L D. 8,96 L Kunci: B.
2. (L2) Larutan amonia 0,01 M memiliki $K_b = 10^{-5}$. pH larutan tersebut adalah … A. 3,5 B. 8,5 C. 10,5 D. 11,5
3. (L3) Reaksi $PCl_5 \rightleftharpoons PCl_3 + Cl_2$ mencapai kesetimbangan dalam wadah tertutup. Jika volume wadah diperbesar, kesetimbangan bergeser … A. ke kiri dan derajat disosiasi $PCl_5$ berkurang B. ke kanan dan derajat disosiasi $PCl_5$ bertambah C. ke kanan dan derajat disosiasi $PCl_5$ berkurang D. tidak bergeser

4. (L2, MCMA) Pernyataan berikut yang benar tentang koloid dan larutan penyangga adalah … (pilih lebih dari satu)
   - A. Efek Tyndall terjadi karena partikel koloid menghamburkan cahaya.
   - B. Penyangga asam $CH_3COOH/CH_3COO^-$ menetralkan sedikit asam tambahan melalui basa konjugasinya.
   - C. Gerak Brown disebabkan oleh tumbukan molekul medium terhadap partikel koloid.
   - D. Larutan sejati menunjukkan efek Tyndall seperti koloid.
5. (L3, kategori Benar/Salah) Tentukan Benar atau Salah untuk tiap pernyataan.
   - a. Orde reaksi ditentukan dari koefisien persamaan reaksi setara.
   - b. Katalis menurunkan energi aktivasi tanpa mengubah $\Delta H$ reaksi.
   - c. Pada reaksi $aA + bB \rightarrow cC + dD$, laju yang dihitung dari $A$ dan dari $C$ selalu sama tanpa pembagian koefisien.

6. (L2) Diketahui: $C + O_2 \rightarrow CO_2$, $\Delta H = -394$ kJ; $H_2 + \tfrac{1}{2}O_2 \rightarrow H_2O$, $\Delta H = -286$ kJ; $CH_4 + 2O_2 \rightarrow CO_2 + 2H_2O$, $\Delta H = -890$ kJ. Nilai $\Delta H$ pembentukan $CH_4$ dari unsur-unsurnya ($C + 2H_2 \rightarrow CH_4$) adalah …
   - A. $-966$ kJ/mol
   - B. $-76$ kJ/mol
   - C. $+76$ kJ/mol
   - D. $-890$ kJ/mol

7. (L2) Pada kesetimbangan $2SO_2 + O_2 \rightleftharpoons 2SO_3$ terukur $[SO_2] = 0{,}2$ M, $[O_2] = 0{,}1$ M, dan $[SO_3] = 0{,}4$ M. Nilai $K_c$ kira-kira …
   - A. $4$
   - B. $10$
   - C. $40$
   - D. $400$

8. (L1) Molekul berikut yang bersifat polar adalah …
   - A. $CO_2$
   - B. $HCl$
   - C. $CH_4$
   - D. $N_2$

9. (L2, MCMA) Pernyataan berikut yang benar tentang ikatan hidrogen adalah … (pilih lebih dari satu)
   - A. Ikatan hidrogen terjadi bila H terikat langsung pada N, O, atau F.
   - B. Ikatan hidrogen antarmolekul air menjelaskan titik didih air yang tinggi untuk ukuran molekulnya.
   - C. Ikatan hidrogen terjadi pada semua molekul, termasuk $CH_4$ dan $N_2$.
   - D. Ikatan hidrogen lebih kuat daripada ikatan kovalen dalam molekul.

10. (L2) Pada reaksi $A \rightarrow$ produk, konsentrasi awal $A$ diperbesar 3 kali dan laju awal menjadi 9 kali lipat, sedangkan faktor lain tetap. Orde reaksi terhadap $A$ adalah …
    A. $0$
    B. $1$
    C. $2$
    D. $3$

11. (L3, kategori Benar/Salah) Tentukan Benar atau Salah untuk tiap pernyataan.
    a. $CO_2$ nonpolar karena molekulnya linear sehingga momen dipol kedua ikatan $C=O$ saling meniadakan.
    b. Katalis mengubah $\Delta H$ reaksi.
    c. Penyangga $H_2CO_3/HCO_3^-$ menjaga pH darah sekitar $7{,}4$.

12. (L1) Pasangan zat berikut yang membentuk larutan penyangga asam adalah …
    A. $CH_3COOH$ dan $CH_3COONa$
    B. $HCl$ dan $NaCl$
    C. $NaOH$ dan $NaCl$
    D. $CH_3COOH$ dan $HCl$

13. (L2) $K_{sp}$ $CaF_2 = 4{,}0 \times 10^{-11}$. Kelarutan $CaF_2$ dalam air murni kira-kira …
    A. $1{,}0 \times 10^{-4}$ M
    B. $2{,}2 \times 10^{-4}$ M
    C. $4{,}0 \times 10^{-11}$ M
    D. $6{,}3 \times 10^{-6}$ M

14. (L2) Jumlah isomer struktur senyawa dengan rumus molekul $C_4H_{10}$ adalah …
    A. 1
    B. 2
    C. 3
    D. 4

Kunci: 1. B; 2. C; 3. B; 4. A, B, dan C; 5. a Salah, b Benar, c Salah; 6. B; 7. C; 8. B; 9. A dan B; 10. C; 11. a Benar, b Salah, c Benar; 12. A; 13. B; 14. B.

### Pembahasan

1. Mol $Zn = 13/65 = 0{,}2$ mol; mol $HCl = 0{,}1 \times 2 = 0{,}2$ mol. Bagi dengan koefisien: Zn $0{,}2/1 = 0{,}2$; HCl $0{,}2/2 = 0{,}1$. HCl adalah pembatas karena $0{,}1 < 0{,}2$. Mol $H_2 = 0{,}1$ mol (rasio HCl:$H_2$ = 2:1), volumenya pada STP $0{,}1 \times 22{,}4 = 2{,}24$ L (jawaban B). Zn yang terpakai hanya $0{,}1$ mol (6,5 g), sisanya $6{,}5$ g tidak bereaksi.

2. $[OH^-] = \sqrt{K_b \cdot C} = \sqrt{10^{-5} \times 10^{-2}} = 10^{-3{,}5}$ M. $pOH = 3{,}5$, sehingga $pH = 14 - 3{,}5 = 10{,}5$ (jawaban C). Larutan bersifat basa, sesuai harapan untuk basa lemah. Perhatikan bahwa rumus akar ini adalah pendekatan yang sah bila ionisasi kecil dibandingkan konsentrasi awal.

3. Memperbesar volume berarti menurunkan tekanan/konsentrasi total. Menurut Le Chatelier, sistem bergeser ke arah dengan jumlah mol gas lebih besar, yaitu ke kanan (1 mol $\rightarrow$ 2 mol). Akibatnya, derajat disosiasi $PCl_5$ bertambah (jawaban B). Penalaran kunci L3: hubungkan perubahan kondisi, arah pergeseran, dan akibat kuantitatifnya secara berurutan.

4. A benar: hamburan cahaya oleh partikel koloid menimbulkan efek Tyndall. B benar: $CH_3COO^-$ menangkap $H^+$ tambahan. C benar: gerak Brown berasal dari tumbukan molekul medium. D salah: larutan sejati tidak menunjukkan efek Tyndall.

5. a salah: orde reaksi ditentukan dari data eksperimen, bukan dari koefisien. b benar: katalis hanya menurunkan energi aktivasi. c salah: laju reaksi harus dibagi koefisien stoikiometri masing-masing zat agar nilainya sama.

6. Susun reaksi target dari reaksi yang diketahui: $C + O_2 \rightarrow CO_2$ ($\Delta H = -394$ kJ) ditambah dua kali $H_2 + \tfrac{1}{2}O_2 \rightarrow H_2O$ ($2 \times -286 = -572$ kJ), dikurangi reaksi pembakaran $CH_4$ ($\Delta H = -890$ kJ, tandanya berbalik saat dikurangkan): $\Delta H = -394 - 572 - (-890) = -76$ kJ/mol (jawaban B).

7. $K_c = \frac{[SO_3]^2}{[SO_2]^2[O_2]} = \frac{(0{,}4)^2}{(0{,}2)^2(0{,}1)} = \frac{0{,}16}{0{,}04 \times 0{,}1} = \frac{0{,}16}{0{,}004} = 40$ (jawaban C).

8. $HCl$ polar karena Cl jauh lebih elektronegatif daripada H dan molekulnya tidak simetris. $CO_2$ linear sehingga momen dipolnya saling meniadakan; $CH_4$ simetris tetrahedral; $N_2$ berikatan dengan atom sejenis (jawaban B).

9. A benar: itu syarat terjadinya ikatan hidrogen. B benar: ikatan hidrogen membuat molekul air sulit terlepas, sehingga titik didihnya tinggi. C salah: $CH_4$ dan $N_2$ tidak memiliki H yang terikat pada N, O, atau F. D salah: ikatan hidrogen adalah gaya antarmolekul dan jauh lebih lemah daripada ikatan kovalen.

10. Laju sebanding dengan $[A]^m$; bila $[A]$ menjadi 3 kali, laju menjadi $3^m$ kali. $3^m = 9$ memberi $m = 2$ (jawaban C).

11. a benar: simetri linear membuat momen dipol saling meniadakan. b salah: katalis menurunkan energi aktivasi tanpa mengubah $\Delta H$. c benar: penyangga karbonat menjaga pH darah sekitar $7{,}4$.

12. Penyangga asam terdiri dari asam lemah dan basa konjugasinya: $CH_3COOH$ dengan $CH_3COO^-$ dari $CH_3COONa$ (jawaban A). Campuran asam kuat dengan garamnya, basa kuat dengan garamnya, atau dua asam tidak membentuk penyangga.

13. $CaF_2$ terurai menurut $CaF_2(s) \rightleftharpoons Ca^{2+} + 2F^-$. Jika kelarutannya $s$, maka $[Ca^{2+}] = s$ dan $[F^-] = 2s$, sehingga $K_{sp} = s(2s)^2 = 4s^3$. Maka $s = \sqrt[3]{K_{sp}/4} = \sqrt[3]{1{,}0 \times 10^{-11}} \approx 2{,}2 \times 10^{-4}$ M (jawaban B). Pilihan D adalah hasil bila $CaF_2$ keliru dianggap garam 1:1 ($s = \sqrt{K_{sp}}$), dan pilihan C adalah nilai $K_{sp}$ itu sendiri, bukan kelarutan.

14. Dua isomer struktur $C_4H_{10}$ adalah rantai lurus $n$-butana ($CH_3CH_2CH_2CH_3$) dan rantai cabang 2-metilpropana ($CH_3CH(CH_3)CH_3$); keduanya memiliki rumus molekul sama tetapi struktur berbeda (jawaban B).

---

[← Sebelumnya](sma-fisika.md) | [Daftar Isi](index.md) | [Berikutnya →](sma-biologi.md)

Sumber: Pusmendik; Permendikdasmen 9/2025; Kepmen 56/2026; Perkaban 045/H/AN/2025.
