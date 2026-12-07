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
Definisi: Atom adalah satuan terkecil suatu unsur yang masih mempertahankan identitas kimia unsur tersebut, tersusun dari proton dan neutron di inti serta elektron di kulit.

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
Definisi: Ikatan kimia adalah gaya tarik yang mengikat atom-atom dalam senyawa; stoikiometri adalah hubungan kuantitatif massa dan mol pereaksi-pereaksi dalam reaksi kimia.

#### Rumus/Konsep
$$n = \frac{m}{M_r}, \qquad n = \frac{V_{\text{gas}}}{V_m}\ \left(V_m = 22{,}4\ \text{L/mol pada STP}\right)$$
- Ikatan ion: transfer elektron (logam + nonlogam); ikatan kovalen: pemakaian bersama pasangan elektron.
- Geometri molekul ditentukan oleh domain elektron (teori VSEPR), misalnya $CH_4$ *tetrahedral*, $NH_3$ piramida trigonal, $BF_3$ *trigonal planar*.

#### Contoh
Berapa massa $CO_2$ dari pembakaran sempurna 24 g karbon? ($A_r\ C = 12$, $O = 16$)
1. Reaksi: $C + O_2 \rightarrow CO_2$.
2. Mol $C = 24/12 = 2$ mol, sehingga mol $CO_2 = 2$ mol.
3. Massa $CO_2 = 2 \times 44 = 88$ g.

### Strategi Menjawab
Untuk L1, hafalkan pola kecenderungan periodik beserta alasannya. Untuk L2, selalu mulai dari mengubah satuan ke mol. Untuk L3, soal stoikiometri sering menyembunyikan pereaksi pembatas: bandingkan rasio mol tersedia dengan rasio stoikiometri sebelum berhitung.

## Bab 2: Kimia Analitik

### Larutan dan Kesetimbangan

#### Definisi
Definisi: Konsentrasi molaritas adalah jumlah mol zat terlarut per liter larutan; kesetimbangan kimia adalah keadaan reaksi bolak-balik ketika laju maju sama dengan laju mundur sehingga konsentrasi zat tetap.

#### Rumus/Konsep
$$M = \frac{n_{\text{zat}}}{V_{\text{larutan (L)}}}, \qquad K_c = \frac{[C]^c[D]^d}{[A]^a[B]^b}\ \text{untuk}\ aA + bB \rightleftharpoons cC + dD$$
- Asas Le Chatelier: sistem bergeser melawan perubahan (konsentrasi, tekanan/volume, suhu).
- Zat padat dan pelarut murni tidak masuk dalam ungkapan $K$.

#### Contoh
Pada $N_2 + 3H_2 \rightleftharpoons 2NH_3$, $\Delta H < 0$. Apa pengaruh kenaikan suhu?
1. Reaksi eksoterm; kenaikan suhu dianggap "penambahan panas".
2. Sistem bergeser ke arah yang menyerap panas, yaitu ke kiri.
3. Kesimpulan: $[NH_3]$ berkurang, nilai $K_c$ mengecil.

### Asam-Basa, pH, dan Koloid

#### Definisi
Definisi: pH adalah logaritma negatif konsentrasi ion hidrogen dalam larutan; koloid adalah dispersi partikel berukuran antara 1 nm dan 100 nm dalam medium lain.

#### Rumus/Konsep
$$pH = -\log[H^+], \qquad pOH = -\log[OH^-], \qquad pH + pOH = 14\ (25^\circ C)$$
- Asam kuat: terionisasi sempurna; asam lemah: gunakan $K_a$, dengan $[H^+] = \sqrt{K_a \cdot C}$ untuk asam lemah.
- Larutan penyangga: asam lemah + basa konjugasinya (atau sebaliknya).
- Sifat koloid: efek Tyndall, gerak Brown, adsorpsi, muatan koloid (misalnya koloid $Fe(OH)_3$ bermuatan positif).

#### Contoh
pH larutan $CH_3COOH$ 0,1 M ($K_a = 10^{-5}$):
1. $[H^+] = \sqrt{10^{-5} \times 10^{-1}} = \sqrt{10^{-6}} = 10^{-3}$ M.
2. $pH = -\log(10^{-3}) = 3$.

### Strategi Menjawab
Soal L3 kesetimbangan biasanya menguji "geser, lalu apa akibatnya": uraikan pergeseran dengan Le Chatelier, baru tarik kesimpulan pada $K$, konsentrasi, atau hasil. Untuk pH, identifikasi dulu: kuat atau lemah, berapa valensi asamnya, lalu pilih rumus. Waspadai pengenceran: $M_1V_1 = M_2V_2$.

## Bab 3: Kimia Fisik

### Energetika Reaksi (Termodinamika)

#### Definisi
Definisi: Perubahan entalpi ($\Delta H$) adalah jumlah kalor yang diserap atau dilepas sistem pada tekanan tetap; reaksi eksoterm melepas kalor ($\Delta H < 0$), reaksi endoterm menyerap kalor ($\Delta H > 0$).

#### Rumus/Konsep
$$\Delta H_{\text{reaksi}} = \sum \Delta H_f^\circ(\text{produk}) - \sum \Delta H_f^\circ(\text{pereaksi})$$
- Alternatif: $\Delta H$ dari energi ikatan dan hukum Hess (penjumlahan beberapa persamaan reaksi).
- $q = m \cdot c \cdot \Delta T$ untuk kalor penukar panas.

#### Contoh
Diketahui: $C + O_2 \rightarrow CO_2$, $\Delta H_1 = -394$ kJ; $2CO + O_2 \rightarrow 2CO_2$, $\Delta H_2 = -566$ kJ. Tentukan $\Delta H$ reaksi $C + \tfrac{1}{2}O_2 \rightarrow CO$.
1. Tulis reaksi target; balik reaksi kedua lalu bagi dua: $CO_2 \rightarrow CO + \tfrac{1}{2}O_2$, $\Delta H = +283$ kJ.
2. Jumlahkan dengan reaksi pertama: $-394 + 283 = -111$ kJ.

### Dinamika Reaksi (Laju Reaksi)

#### Definisi
Definisi: Laju reaksi adalah perubahan konsentrasi pereaksi (berkurang) atau produk (bertambah) per satuan waktu.

#### Rumus/Konsep
$$v = \frac{-\Delta[\text{pereaksi}]}{\Delta t} = \frac{+\Delta[\text{produk}]}{\Delta t}$$
- Faktor yang mempercepat: konsentrasi, luas permukaan, suhu, katalis.
- Katalis menurunkan energi aktivasi tanpa mengubah $\Delta H$.
- Persamaan Arrhenius: $k = A\,e^{-E_a/RT}$, semakin kecil $E_a$ atau semakin tinggi $T$, semakin besar konstanta laju.

#### Contoh
Reaksi $A \rightarrow B$: konsentrasi $A$ turun dari 0,8 M menjadi 0,2 M dalam 20 sekon.
1. $\Delta[A] = -0{,}6$ M selama 20 s.
2. Laju $= -(-0{,}6)/20 = 0{,}03$ M/s.

### Strategi Menjawab
Untuk soal grafik (L3), jangan hanya melihat bentuk kurva: analisis kemiringan (laju) dan titik setimbang (datar). Untuk hukum Hess, tuliskan reaksi target lebih dulu, atur persamaan bantu, lalu jumlahkan. Ingat: mengubah koefisien berarti mengalikan $\Delta H$; membalik reaksi berarti mengubah tanda $\Delta H$.

## Bab 4: Kimia Organik

### Struktur dan Isomeri

#### Definisi
Definisi: Senyawa organik adalah senyawa karbon (kecuali karbida, karbonat, dan oksida karbon); isomeri adalah gejala dua senyawa memiliki rumus molekul sama tetapi struktur atau sifat berbeda.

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
Definisi: Gugus fungsi adalah atom atau gugus atom dalam molekul yang menentukan sifat kimia khas senyawa tersebut.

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

### Strategi Menjawab
Identifikasi gugus fungsi lebih dulu karena gugus menentukan reaktivitas (L1–L2). Untuk isomeri (L3), hitung jumlah isomer secara sistematis: mulai dari rantai lurus, lalu potong rantai menjadi cabang. Untuk soal reaksi, tanyakan: jenuh atau tak jenuh? Adisi atau substitusi?

## Bab 5: Proses Ilmiah, Interpretasi Data, dan Konteks

### Metode Ilmiah dan Interpretasi Data

#### Definisi
Definisi: Metode ilmiah adalah kerja sistematik melalui pengamatan, perumusan hipotesis, eksperimen terkontrol, analisis data, dan penarikan kesimpulan; variabel bebas diubah sengaja, variabel terikat diukur, dan variabel kontrol dijaga tetap.

#### Rumus/Konsep
- Persentase kesalahan: $\%\,\text{kesalahan} = \dfrac{|x_{\text{eksperimen}} - x_{\text{teori}}|}{x_{\text{teori}}} \times 100\%$.
- Rerata: $\bar{x} = \dfrac{\sum x_i}{n}$.
- Grafik: sumbu-x = variabel bebas, sumbu-y = variabel terikat.

#### Contoh
Seorang siswa menguji pengaruh suhu terhadap laju pelarutan gula dengan volume air, massa gula, dan pengadukan yang sama.
1. Variabel bebas: suhu; terikat: waktu larut; kontrol: volume, massa gula, pengadukan.
2. Kesimpulan yang sah hanya boleh menghubungkan suhu dan waktu pelarutan.

### Kimia dalam Konteks Kehidupan

#### Definisi
Definisi: Kimia kontekstual adalah penerapan prinsip kimia untuk menjelaskan dan memecahkan persoalan rumah tangga, kesehatan, lingkungan, polusi, energi alternatif, dan industri.

#### Rumus/Konsep
- Polutan utama: $CO$ (beracun, mengikat Hb), $SO_2$ dan $NO_x$ (hujan asam: $SO_2 + H_2O \rightarrow H_2SO_3$), CFC (perusak lapisan ozon).
- Air pasir/larutan: kesadahan akibat ion $Ca^{2+}$ dan $Mg^{2+}$; dinetralkan atau diendapkan.
- Energi alternatif: biogas ($CH_4$), biodiesel (transesterifikasi minyak), sel bahan bakar (konversi kimia ke listrik).
- Kesehatan: obat berupa asam/basa lemah, *buffer* dalam darah ($H_2CO_3/HCO_3^-$ menjaga pH sekitar 7,4).

#### Contoh
Mengapa hujan asam merusak bangunan dari kapur (kalsium karbonat)?
1. $SO_2$ teroksidasi menjadi $SO_3$ lalu membentuk $H_2SO_4$ di awan.
2. $CaCO_3 + H_2SO_4 \rightarrow CaSO_4 + H_2O + CO_2$.
3. $CaCO_3$ terlarut, bangunan terkikis.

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
    C --> G[Tulis persamaan reaksi setara]
    D --> G
    E --> G
    F --> G
    G --> H[Hitung dengan stoikiometri]
    H --> I[Periksa satuan dan konteks]
```

## Latihan

1. (L2) Sebanyak 5,6 L gas $O_2$ (STP) direaksikan dengan 12 g magnesium: $2Mg + O_2 \rightarrow 2MgO$. Tentukan massa $MgO$ yang terbentuk. ($A_r\ Mg = 24$)
2. (L2) Larutan amonia 0,01 M memiliki $K_b = 10^{-5}$. Hitung pH larutan tersebut.
3. (L3) Reaksi $PCl_5 \rightleftharpoons PCl_3 + Cl_2$ mencapai kesetimbangan dalam wadah tertutup. Jika volume wadah diperbesar, ke arah mana kesetimbangan bergeser dan bagaimana efeknya terhadap derajat disosiasi $PCl_5$?

### Pembahasan

1. Mol $O_2 = 5{,}6/22{,}4 = 0{,}25$ mol; mol $Mg = 12/24 = 0{,}5$ mol. Rasio stoikiometri $Mg:O_2 = 2:1$, pas adanya, tidak ada pembatas. Mol $MgO = 0{,}5$ mol, sehingga massa $MgO = 0{,}5 \times 40 = 20$ g.

2. $[OH^-] = \sqrt{K_b \cdot C} = \sqrt{10^{-5} \times 10^{-2}} = 10^{-3{,}5}$ M. $pOH = 3{,}5$, sehingga $pH = 14 - 3{,}5 = 10{,}5$. Larutan bersifat basa, sesuai harapan untuk basa lemah.

3. Memperbesar volume berarti menurunkan tekanan/konsentrasi total. Menurut Le Chatelier, sistem bergeser ke arah dengan jumlah mol gas lebih besar, yaitu ke kanan (1 mol $\rightarrow$ 2 mol). Akibatnya, derajat disosiasi $PCl_5$ bertambah. Penalaran kunci L3: hubungkan perubahan kondisi, arah pergeseran, dan akibat kuantitatifnya secara berurutan.

---

[← Sebelumnya](sma-fisika.md) | [Daftar Isi](index.md) | [Berikutnya →](sma-biologi.md)

Sumber: Pusmendik; Permendikdasmen 9/2025; Kepmen 56/2026; Perkaban 045/H/AN/2025.
