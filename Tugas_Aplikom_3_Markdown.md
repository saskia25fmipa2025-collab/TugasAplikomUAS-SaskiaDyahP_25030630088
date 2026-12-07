# Pendahuluan

Laporan ini disusun berdasarkan notebook EMT yang diberikan. Perintah
EMT dan hasil perhitungan dipertahankan sesuai sumber, sedangkan uraian
materi disajikan dalam bahasa Indonesia. Kode EMT tidak diterjemahkan
karena merupakan sintaks yang harus tetap ditulis sesuai aturan program.

# Panduan Singkat Penggunaan EMT dalam Bahasa Indonesia

## Baris perintah

Baris perintah Euler dapat berisi satu atau beberapa perintah. Tanda
titik koma (;) digunakan untuk menjalankan perintah tanpa menampilkan
hasilnya, sedangkan koma (,) menampilkan hasil. Jika beberapa perintah
ditulis dalam satu baris, pisahkan dengan koma atau titik koma. Perintah
dijalankan sesuai urutan ketika tombol Enter ditekan.

Dua atau lebih baris dapat disambungkan dengan tiga titik (...),
sehingga baris-baris tersebut dijalankan sebagai satu rangkaian. Tombol
Ctrl+Return dapat digunakan untuk memecah baris, sedangkan Ctrl+Back
untuk menggabungkannya. Ctrl+L digunakan untuk melipat atau
menyembunyikan bagian perintah yang panjang. Baris yang diawali

EMT mendukung perulangan dan struktur kondisi. Kursor dapat dipindahkan
dengan tombol panah untuk memilih perintah sebelumnya atau berikutnya.
Tombol F1 membuka bantuan. Pengguna juga dapat mengeklik dua kali nama
perintah untuk melihat penjelasannya.

## Sintaks dasar

EMT menyediakan operasi matematika umum seperti penjumlahan (+),
pengurangan (-), perkalian (\*), pembagian (/), dan perpangkatan (^).
Fungsi trigonometri menggunakan radian secara bawaan. Simbol derajat
dapat ditambahkan untuk menyatakan sudut dalam derajat. Fungsi akar
kuadrat ditulis `sqrt()`, sedangkan konstanta pi ditulis `pi` dan
konstanta Euler ditulis `E`.

Variabel dapat diberi nilai menggunakan tanda `=` atau `:=`. Beberapa
perintah dapat ditulis pada satu baris. Tanda kurung perlu digunakan
untuk memastikan urutan operasi, khususnya pada ekspresi yang memuat
beberapa operasi sekaligus.

## Bilangan, teks, dan nilai logika

Bilangan real merupakan tipe data utama dalam EMT dan disimpan mengikuti
standar IEEE dengan ketelitian sekitar 16 digit desimal. Teks (string)
ditulis di antara tanda kutip ganda. Beberapa string dapat digabungkan
menggunakan operator `|` atau `+`. Nilai logika direpresentasikan dengan
1 untuk benar dan 0 untuk salah. Operator logika DAN ditulis `&&`,
sedangkan ATAU ditulis `||`.

## Format keluaran dan perhitungan simbolik

Format keluaran EMT dapat diatur, misalnya untuk menampilkan angka
dengan jumlah digit tertentu atau menampilkan pecahan. Perhitungan
numerik menghasilkan nilai pendekatan, sedangkan perhitungan simbolik
mempertahankan bentuk eksak seperti pecahan dan akar. Perintah seperti
`expand()`, `factor()`, `ratsimp()`, dan `solve()` digunakan untuk
menjabarkan, memfaktorkan, menyederhanakan, dan menyelesaikan bentuk
aljabar.

# Contoh Awal dari Notebook

## Menyederhanakan bentuk aljabar

Bentuk yang disederhanakan adalah:
$$6x^{-3}y^5\times(-7x^2y^{-9})=-\frac{42}{xy^4}.$$ Perintah EMT
mengalikan koefisien dan menjumlahkan pangkat untuk variabel yang sama.

<div class="EMTCode">

$&6*x^(-3)*y^5*-7*x^2*y^(-9)
\end{EMTCode}
\subsection{Menjabarkan bentuk aljabar}
\[
(6x^{-3}+y^5)(-7x^2-y^{-9})
\]
Perintah \texttt{expand()} digunakan untuk menjabarkan perkalian tersebut.
\begin{EMTCode}$&showev(’expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))

</div>

# Penyelesaian Soal-Soal Aljabar dengan EMT

Bagian berikut memuat materi dan latihan yang tercantum pada bagian
tugas dalam notebook. Perintah EMT dan keluaran teks yang tersedia
dipertahankan. Nama : Saskia Dyah Pramesti

Penyelesaian soal-soal aljabar dengan Euler Math Toolbox (EMT) untuk
mata kuliah Aplikasi Komputer. Bagian ini melengkapi notebook
EMT4aljabar.en: konsep dan sintaks dijelaskan ulang secara singkat dalam
bahasa Indonesia, kemudian soal latihan aljabar dari dosen (Latihan R.2,
R.3, R.4, R.5, R.6, 2.3, 3.1, 3.2, 3.5, 9.2, dan 9.6) dikerjakan satu
per satu. Setiap soal memuat pernyataan soal, perintah EMT, hasil, dan
interpretasi singkat.

Petunjuk: jalankan baris perintah dari atas ke bawah (tekan Enter pada
baris perintah). Perintah simbolik memakai awalan & sehingga hasilnya
tampil sebagai teks; jika LaTeX terpasang dan ingin tampilan LaTeX,
ganti & dengan \$& pada perintah tersebut. Hasil numerik memakai titik
desimal. Grafik muncul di notebook setelah insimg dijalankan.

## DAFTAR MATERI

A. Pendahuluan, aturan, dan operasi antarmuka EMT. B. Eksponen dan
notasi ilmiah (Latihan R.2; 10 soal). C. Operasi polinom dan faktorisasi
(Latihan R.3 dan R.4; 10 soal). D. Persamaan, pecahan aljabar, dan
domain (Latihan R.5 dan R.6; 10 soal). E. Fungsi, komposisi fungsi, dan
grafik (Latihan 2.3; 5 soal). F. Bilangan kompleks (Latihan 3.1; 5
soal). G. Persamaan kuadrat (Latihan 3.2; 5 soal). H. Pertidaksamaan
nilai mutlak (Latihan 3.5; 5 soal). I. Sistem persamaan, vektor, dan
matriks (Latihan 9.2 dan 9.6; 10 soal). J. Aplikasi aljabar dalam
kehidupan (Latihan R.2; 10 soal). K. Teknik tambahan EMT dan pengecekan
hasil.

<div class="EMTCode">

defformat; // kembali ke format tampilan standar

</div>

# A. KONSEP DASAR DAN OPERASI EMT

Aljabar mempelajari bilangan, variabel, operasi, dan hubungan yang
dinyatakan melalui persamaan maupun pertidaksamaan. EMT memadukan
perhitungan numerik (bilangan desimal) dengan perhitungan simbolik
(rumus eksak) lewat Maxima. Operator yang dipakai: +, -, \*, /, ^ dan
tanda kurung. Operator . (titik) adalah perkalian matriks, sedangkan \*
pada matriks mengalikan elemen demi elemen. Simbol := menyimpan nilai ke
variabel, dan tanda % menunjuk hasil terakhir dalam baris perintah yang
sama. Sudut pada sin/cos/tan dihitung dalam radian kecuali diberi simbol
derajat.

Hukum eksponen yang dipakai di seluruh bab ini:

\frac{1}{a^n}\\ (a\neq 0)

<div class="EMTCode">

r:=2; h:=4; pi\*r^2\*h/3

</div>

Untuk r=2 dan h=4, volume kerucut pi\*r^2\*h/3 adalah 16.7551608191.

<div class="EMTCode">

1/3+1/7, fraction

</div>

Hasil desimal 0.47619047619 dapat diubah ke pecahan 10/21 dengan
fraction.

<div class="EMTCode">

ln(E^2), arctan(tan(0.5)), sin(30°) &expand((x+3)^2), &factor(x^2-9)

</div>

expand menjabarkan, factor memfaktorkan, dan ratsimp menyederhanakan
pecahan. Hasil simbolik tetap eksak sehingga tidak ada pembulatan.

<div class="EMTCode">

&6\*x^(-3)\*y^5\*(-7)\*x^2\*y^(-9)

</div>

Pangkat x menjadi -1 dan pangkat y menjadi -4, sehingga hasilnya
-42/(x\*y^4) dengan x dan y tidak nol.

# B. EKSPONEN DAN NOTASI ILMIAH

Pangkat negatif dibalik menjadi pangkat positif: a^(-n) = 1/a^n. Pada
notasi ilmiah, bilangan taknol ditulis sebagai k x 10^n dengan 1 \<= k
\< 10. Soal pangkat negatif berasal dari Latihan R.2 nomor 1, 3, 4, 5,
dan 6; lima soal notasi ilmiah adalah nomor 51 sampai 55.

## Soal 1 - R.2: eksponen negatif

Diketahui/ditanyakan:

$$3^{-7}$$ Perintah EMT:

<div class="EMTCode">

&ratsimp(3^(-7))

</div>

Hasil dan interpretasi: Pangkat negatif dibalik: 3^(-7) = 1/3^7 =
1/2187.

## Soal 3 - R.2: eksponen negatif

Diketahui/ditanyakan:

$$\frac{x^{-5}}{y^{-4}}$$ Perintah EMT:

<div class="EMTCode">

&ratsimp(x^(-5)/y^(-4))

</div>

Hasil dan interpretasi: Bentuk pangkat positif: y^4/x^5, dengan syarat x
dan y tidak nol.

## Soal 4 - R.2: eksponen negatif

Diketahui/ditanyakan:

$$\frac{a^{-2}}{b^{-8}}$$ Perintah EMT:

<div class="EMTCode">

&ratsimp(a^(-2)/b^(-8))

</div>

Hasil dan interpretasi: Bentuk pangkat positif: b^8/a^2, dengan syarat a
dan b tidak nol.

## Soal 5 - R.2: eksponen negatif

Diketahui/ditanyakan:

$$\frac{m^{-1}n^{-12}}{t^{-6}}$$ Perintah EMT:

<div class="EMTCode">

&ratsimp(m^(-1)\*n^(-12)/t^(-6))

</div>

Hasil dan interpretasi: Bentuk pangkat positif: t^6/(m\*n^12). Syarat m,
n, dan t tidak nol.

## Soal 6 - R.2: eksponen negatif

Diketahui/ditanyakan:

$$\frac{x^{-9}y^{-17}}{z^{-11}}$$ Perintah EMT:

<div class="EMTCode">

&ratsimp(x^(-9)\*y^(-17)/z^(-11))

</div>

Hasil dan interpretasi: Bentuk pangkat positif: z^11/(x^9\*y^17). Syarat
x, y, dan z tidak nol.

## B.2 Konversi ke notasi ilmiah

Cara memeriksa: bagi bilangan dengan 10 pangkat n. Hasil bagi harus sama
dengan koefisien k.

## Soal 51 - R.2: notasi ilmiah

Diketahui/ditanyakan:

$$16\,500\,000 = 1.65 \times 10^{7}$$ Perintah EMT:

<div class="EMTCode">

16500000/(10^7)

</div>

Hasil dan interpretasi: Koefisien 1,65 dan pangkat 7. Menggeser koma
desimal hanya mengubah pangkat sepuluh, bukan nilai bilangan.

## Soal 52 - R.2: notasi ilmiah

Diketahui/ditanyakan:

$$359\,000 = 3.59 \times 10^{5}$$ Perintah EMT:

<div class="EMTCode">

359000/(10^5)

</div>

Hasil dan interpretasi: Koefisien 3,59 dan pangkat 5. Menggeser koma
desimal hanya mengubah pangkat sepuluh, bukan nilai bilangan.

## Soal 53 - R.2: notasi ilmiah

Diketahui/ditanyakan:

$$0.000000437 = 4.37 \times 10^{-7}$$ Perintah EMT:

<div class="EMTCode">

0.000000437/(10^(-7))

</div>

Hasil dan interpretasi: Koefisien 4,37 dan pangkat -7. Menggeser koma
desimal hanya mengubah pangkat sepuluh, bukan nilai bilangan.

## Soal 54 - R.2: notasi ilmiah

Diketahui/ditanyakan:

$$0.0056 = 5.6 \times 10^{-3}$$ Perintah EMT:

<div class="EMTCode">

0.0056/(10^(-3))

</div>

Hasil dan interpretasi: Koefisien 5,6 dan pangkat -3. Menggeser koma
desimal hanya mengubah pangkat sepuluh, bukan nilai bilangan.

## Soal 55 - R.2: notasi ilmiah

Diketahui/ditanyakan:

$$234\,600\,000\,000 = 2.346 \times 10^{11}$$ Perintah EMT:

<div class="EMTCode">

234600000000/(10^11)

</div>

Hasil dan interpretasi: Koefisien 2,346 dan pangkat 11. Menggeser koma
desimal hanya mengubah pangkat sepuluh, bukan nilai bilangan.

# C. OPERASI POLINOM DAN FAKTORISASI

Perkalian polinom memakai hukum distributif; faktorisasi adalah proses
kebalikannya. Identitas dasar:

## Soal 20 - R.3: perkalian polinom

Diketahui/ditanyakan:

$$(z+4)(z-2)$$ Perintah EMT:

<div class="EMTCode">

&expand((z+4)\*(z-2))

</div>

Hasil dan interpretasi: Hasil penjabaran: z^2+2z-8. Setiap suku di
faktor pertama dikalikan dengan setiap suku di faktor kedua.

## Soal 21 - R.3: perkalian polinom

Diketahui/ditanyakan:

$$(z+6)(z+3)$$ Perintah EMT:

<div class="EMTCode">

&expand((z+6)\*(z+3))

</div>

Hasil dan interpretasi: Hasil penjabaran: z^2+9z+18. Suku tengah berasal
dari 6z+3z.

## Soal 22 - R.3: perkalian polinom

Diketahui/ditanyakan:

$$(a-8)(a-1)$$ Perintah EMT:

<div class="EMTCode">

&expand((a-8)\*(a-1))

</div>

Hasil dan interpretasi: Hasil penjabaran: a^2-9a+8. Dua bilangan negatif
menghasilkan konstanta positif 8.

## Soal 27 - R.3: perkalian polinom

Diketahui/ditanyakan:

$$(x+3)^2$$ Perintah EMT:

<div class="EMTCode">

&expand((x+3)^2)

</div>

Hasil dan interpretasi: Hasil penjabaran: x^2+6x+9. Memakai rumus
kuadrat binomial.

## Soal 37 - R.3: perkalian polinom

Diketahui/ditanyakan:

$$(n+6)(n-6)$$ Perintah EMT:

<div class="EMTCode">

&expand((n+6)\*(n-6))

</div>

Hasil dan interpretasi: Hasil penjabaran: n^2-36. Ini selisih dua
kuadrat, suku tengahnya saling meniadakan.

## C.2 Pemfaktoran bentuk kuadrat

Lima soal berikut berasal dari Latihan R.4 nomor 19 sampai 23. Kunci
pemfaktoran x^2+bx+c: cari dua bilangan yang hasil kalinya c dan
jumlahnya b.

## Soal 19 - R.4: faktorisasi

Diketahui/ditanyakan:

$$w^2-7w+10$$ Perintah EMT:

<div class="EMTCode">

&factor(w^2-7\*w+10)

</div>

Hasil dan interpretasi: Faktor: (w-5)(w-2). Bilangan -5 dan -2 berjumlah
-7 dan berhasil kali 10.

## Soal 20 - R.4: faktorisasi

Diketahui/ditanyakan:

$$p^2+6p+8$$ Perintah EMT:

<div class="EMTCode">

&factor(p^2+6\*p+8)

</div>

Hasil dan interpretasi: Faktor: (p+2)(p+4). Bilangan 2 dan 4 berjumlah 6
dan berhasil kali 8.

## Soal 21 - R.4: faktorisasi

Diketahui/ditanyakan:

$$x^2+6x+5$$ Perintah EMT:

<div class="EMTCode">

&factor(x^2+6\*x+5)

</div>

Hasil dan interpretasi: Faktor: (x+1)(x+5). Bilangan 1 dan 5 berjumlah 6
dan berhasil kali 5.

## Soal 22 - R.4: faktorisasi

Diketahui/ditanyakan:

$$x^2-8x+12$$ Perintah EMT:

<div class="EMTCode">

&factor(x^2-8\*x+12)

</div>

Hasil dan interpretasi: Faktor: (x-6)(x-2). Bilangan -6 dan -2 berjumlah
-8 dan berhasil kali 12.

## Soal 23 - R.4: faktorisasi

Diketahui/ditanyakan:

$$t^2+8t+15$$ Perintah EMT:

<div class="EMTCode">

&factor(t^2+8\*t+15)

</div>

Hasil dan interpretasi: Faktor: (t+3)(t+5). Bilangan 3 dan 5 berjumlah 8
dan berhasil kali 15.

# D. PERSAMAAN DAN PECAHAN RASIONAL

Persamaan menyatakan kesamaan dua ekspresi. Operasi yang sama pada kedua
sisi mempertahankan kesamaan. EMT memakai solve simbolik dari Maxima
untuk mencari solusi eksak, dan solve("fungsi",tebakan_awal) untuk
solusi numerik.

<div class="EMTCode">

&solve(x^2-2=0,x) solve("x^2-2",1)

</div>

Solusi eksak +/- sqrt(2); solusi numerik dimulai dari tebakan awal 1
sehingga mendapat akar positif.

## Soal 1 - R.5: penyelesaian persamaan

Diketahui/ditanyakan:

$$x-5=7$$ Perintah EMT:

<div class="EMTCode">

&solve(x-5=7,x)

</div>

Hasil dan interpretasi: Solusi x=12. Substitusi: 12-5=7.

## Soal 3 - R.5: penyelesaian persamaan

Diketahui/ditanyakan:

$$3x+4=-8$$ Perintah EMT:

<div class="EMTCode">

&solve(3\*x+4=-8,x)

</div>

Hasil dan interpretasi: Solusi x=-4. Substitusi: 3(-4)+4=-8.

## Soal 5 - R.5: penyelesaian persamaan

Diketahui/ditanyakan:

$$5y-12=3$$ Perintah EMT:

<div class="EMTCode">

&solve(5\*y-12=3,y)

</div>

Hasil dan interpretasi: Solusi y=3. Substitusi: 5(3)-12=3.

## Soal 13 - R.5: penyelesaian persamaan

Diketahui/ditanyakan:

$$8x+48=3x-12$$ Perintah EMT:

<div class="EMTCode">

&solve(8\*x+48=3\*x-12,x)

</div>

Hasil dan interpretasi: Solusi x=-12. Kedua ruas sama-sama bernilai -48.

## Soal 35 - R.5: penyelesaian persamaan

Diketahui/ditanyakan:

$$x^2+3x-28=0$$ Perintah EMT:

<div class="EMTCode">

&solve(x^2+3\*x-28=0,x)

</div>

Hasil dan interpretasi: Solusi x=-7 dan x=4. Faktornya (x+7)(x-4)=0.

## D.2 Penyederhanaan pecahan rasional

Pecahan P(x)/Q(x) terdefinisi hanya jika Q(x) tidak nol. Faktor yang
dicoret tetap membatasi domain asal. Lima soal berikut berasal dari
Latihan R.6 nomor 9 sampai 13.

## Soal 9 - R.6: pecahan aljabar

Diketahui/ditanyakan:

$$\frac{x^2-4}{x^2-4x+4}$$ Perintah EMT:

<div class="EMTCode">

&ratsimp((x^2-4)/(x^2-4\*x+4))

</div>

Hasil dan interpretasi: Bentuk sederhana: (x+2)/(x-2). Domain penyebut
sebelum disederhanakan: x tidak sama dengan 2.

## Soal 10 - R.6: pecahan aljabar

Diketahui/ditanyakan:

$$\frac{x^2+2x-3}{x^2-9}$$ Perintah EMT:

<div class="EMTCode">

&ratsimp((x^2+2\*x-3)/(x^2-9))

</div>

Hasil dan interpretasi: Bentuk sederhana: (x-1)/(x-3). Domain asal: x
tidak sama dengan 3 dan -3.

## Soal 11 - R.6: pecahan aljabar

Diketahui/ditanyakan:

$$\frac{x^3-6x^2+9x}{x^3-3x^2}$$ Perintah EMT:

<div class="EMTCode">

&ratsimp((x^3-6\*x^2+9\*x)/(x^3-3\*x^2))

</div>

Hasil dan interpretasi: Bentuk sederhana: (x-3)/x. Domain asal: x tidak
sama dengan 0 dan 3.

## Soal 12 - R.6: pecahan aljabar

Diketahui/ditanyakan:

$$\frac{y^5-5y^4+4y^3}{y^3-6y^2+8y}$$ Perintah EMT:

<div class="EMTCode">

&ratsimp((y^5-5\*y^4+4\*y^3)/(y^3-6\*y^2+8\*y))

</div>

Hasil dan interpretasi: Bentuk sederhana: y^2(y-1)/(y-2). Domain asal: y
tidak sama dengan 0, 2, dan 4.

## Soal 13 - R.6: pecahan aljabar

Diketahui/ditanyakan:

$$\frac{6y^2+12y-48}{3y^2-9y+6}$$ Perintah EMT:

<div class="EMTCode">

&ratsimp((6\*y^2+12\*y-48)/(3\*y^2-9\*y+6))

</div>

Hasil dan interpretasi: Bentuk sederhana: 2(y+4)/(y-1). Domain asal: y
tidak sama dengan 1 dan 2.

# E. FUNGSI, KOMPOSISI, DAN GRAFIK

Fungsi memetakan setiap masukan ke tepat satu keluaran. Komposisi (f o
g)(x) = f(g(x)) pada umumnya tidak komutatif: urutan g lalu f harus
diperhatikan. Fungsi satu baris di EMT ditulis dengan function nama(x)
:= rumus.

$$(f\circ g)(x)=f(g(x)),\qquad (g\circ f)(x)=g(f(x))$$ Diberikan
f(x)=3x+1, g(x)=x^2-2x-6, dan h(x)=x^3 sebagai petunjuk Latihan 2.3.

<div class="EMTCode">

function ff23(x) := 3\*x+1 function gg23(x) := x^2-2\*x-6 function
hh23(x) := x^3

</div>

## Soal 1 - 2.3: komposisi fungsi

Diketahui/ditanyakan:

$$(f\circ g)(-1)$$ Perintah EMT:

<div class="EMTCode">

ff23(gg23(-1))

</div>

Hasil dan interpretasi: Nilainya -8. g(-1)=-3, kemudian f(-3)=-8.

## Soal 2 - 2.3: komposisi fungsi

Diketahui/ditanyakan:

$$(g\circ f)(-2)$$ Perintah EMT:

<div class="EMTCode">

gg23(ff23(-2))

</div>

Hasil dan interpretasi: Nilainya 29. f(-2)=-5, kemudian g(-5)=29.

## Soal 3 - 2.3: komposisi fungsi

Diketahui/ditanyakan:

$$(h\circ f)(1)$$ Perintah EMT:

<div class="EMTCode">

hh23(ff23(1))

</div>

Hasil dan interpretasi: Nilainya 64. f(1)=4, kemudian h(4)=64.

## Soal 4 - 2.3: komposisi fungsi

Diketahui/ditanyakan:

$$(g\circ h)\left(\frac{1}{2}\right)$$ Perintah EMT:

<div class="EMTCode">

gg23(hh23(1/2))

</div>

Hasil dan interpretasi: Nilainya -399/64. h(1/2)=1/8, kemudian
g(1/8)=-399/64.

## Soal 5 - 2.3: komposisi fungsi

Diketahui/ditanyakan:

$$(g\circ f)(5)$$ Perintah EMT:

<div class="EMTCode">

gg23(ff23(5))

</div>

Hasil dan interpretasi: Nilainya 218. f(5)=16, kemudian g(16)=218.

## E.2 Fungsi dengan parameter dan visualisasi

Garis y=2x-1 memiliki gradien 2 dan memotong sumbu-y di -1. Parabola
y=x^2-4x+3 memotong sumbu-x di x=1 dan x=3, titik puncaknya (2,-1), dan
memotong sumbu-y di (0,3).

<div class="EMTCode">

function garis(x) := 2\*x-1 plot2d("garis",-3,4,grid=6,title="Garis
y=2x-1",xl="x",yl="y"); insimg;
plot2d("x^2-4\*x+3",-1,5,c=-2,d=9,grid=6,title="Parabola x^2-4x+3");
insimg; &factor(x^2-4\*x+3)

</div>

Kedua akar 1 dan 3 sesuai dengan faktor (x-1)(x-3). Fungsi rasional
y=(x+2)/(x-2) tidak terdefinisi di x=2: ada asimtot tegak x=2 dan
asimtot datar y=1, sehingga grafik digambar pada dua interval terpisah.

<div class="EMTCode">

plot2d("(x+2)/(x-2)",-5,1.9,c=-12,d=12,grid=6,title="Rasional - sisi
kiri"); insimg;
plot2d("(x+2)/(x-2)",2.1,7,c=-12,d=12,grid=6,title="Rasional - sisi
kanan"); insimg;

</div>

# F. BILANGAN KOMPLEKS

Bilangan kompleks ditulis z=a+bi dengan i^2=-1. Penjumlahan dan
pengurangan dilakukan pada bagian real dan imajiner secara terpisah. Di
EMT satuan imajiner ditulis I, dan rectform mengembalikan bentuk
kartesius a+bi. Lima soal berikut berasal dari Latihan 3.1 nomor 11
sampai 15.

$$i^2=-1,\qquad (a+bi)+(c+di)=(a+c)+(b+d)i$$

## Soal 11 - 3.1: operasi kompleks

Diketahui/ditanyakan:

$$(-5+3i)+(7+8i)$$ Perintah EMT:

<div class="EMTCode">

&rectform((-5+3\*I)+(7+8\*I))

</div>

Hasil dan interpretasi: Bentuk a+bi: 2+11i. Bagian real dan imajiner
dijumlahkan terpisah.

## Soal 12 - 3.1: operasi kompleks

Diketahui/ditanyakan:

$$(-6-5i)+(9+2i)$$ Perintah EMT:

<div class="EMTCode">

&rectform((-6-5\*I)+(9+2\*I))

</div>

Hasil dan interpretasi: Bentuk a+bi: 3-3i.

## Soal 13 - 3.1: operasi kompleks

Diketahui/ditanyakan:

$$(4-9i)+(1-3i)$$ Perintah EMT:

<div class="EMTCode">

&rectform((4-9\*I)+(1-3\*I))

</div>

Hasil dan interpretasi: Bentuk a+bi: 5-12i.

## Soal 14 - 3.1: operasi kompleks

Diketahui/ditanyakan:

$$(7-2i)+(4-5i)$$ Perintah EMT:

<div class="EMTCode">

&rectform((7-2\*I)+(4-5\*I))

</div>

Hasil dan interpretasi: Bentuk a+bi: 11-7i.

## Soal 15 - 3.1: operasi kompleks

Diketahui/ditanyakan:

$$(12+3i)+(-8+5i)$$ Perintah EMT:

<div class="EMTCode">

&rectform((12+3\*I)+(-8+5\*I))

</div>

Hasil dan interpretasi: Bentuk a+bi: 4+8i.

## F.2 Contoh konjugat, perkalian, dan pembagian

$$(3+4i)(3-4i)=25,\qquad \frac{2-5i}{1-6i}=\frac{32}{37}+\frac{7}{37}i$$

<div class="EMTCode">

&rectform((3+4\*I)\*(3-4\*I)), &rectform((2-5\*I)/(1-6\*I))

</div>

Pasangan konjugat menghasilkan bilangan real positif a^2+b^2. Pada
pembagian, penyebut dikalikan dengan konjugatnya (1+6i) sehingga
penyebut menjadi 37.

# G. PERSAMAAN KUADRAT DAN GRAFIK

Persamaan ax^2+bx+c=0 memiliki diskriminan D=b^2-4ac. Jika D positif ada
dua akar real berlainan; jika nol ada satu akar ganda; jika negatif ada
dua akar kompleks konjugat. Lima soal berikut berasal dari Latihan 3.2
nomor 63 sampai 67.

$$x=\frac{-b\pm\sqrt{b^2-4ac}}{2a},\qquad D=b^2-4ac$$

## Soal 63 - 3.2: nol fungsi kuadrat

Diketahui/ditanyakan:

$$f(x)=x^2+6x+5\quad (f(x)=0)$$ Perintah EMT:

<div class="EMTCode">

&solve(x^2+6\*x+5=0,x)

</div>

Hasil dan interpretasi: Akar eksak: x=-5 dan x=-1. Akar real adalah
titik potong grafik dengan sumbu-x.

## Soal 64 - 3.2: nol fungsi kuadrat

Diketahui/ditanyakan:

$$f(x)=x^2-x-2\quad (f(x)=0)$$ Perintah EMT:

<div class="EMTCode">

&solve(x^2-x-2=0,x)

</div>

Hasil dan interpretasi: Akar eksak: x=2 dan x=-1. Akar real adalah titik
potong grafik dengan sumbu-x.

## Soal 65 - 3.2: nol fungsi kuadrat

Diketahui/ditanyakan:

$$f(x)=x^2-3x-3\quad (f(x)=0)$$ Perintah EMT:

<div class="EMTCode">

&solve(x^2-3\*x-3=0,x)

</div>

Hasil dan interpretasi: Akar eksak: x=(3+-sqrt(21))/2. Akar real adalah
titik potong grafik dengan sumbu-x.

## Soal 66 - 3.2: nol fungsi kuadrat

Diketahui/ditanyakan:

$$f(x)=3x^2+8x+2\quad (f(x)=0)$$ Perintah EMT:

<div class="EMTCode">

&solve(3\*x^2+8\*x+2=0,x)

</div>

Hasil dan interpretasi: Akar eksak: x=(-4+-sqrt(10))/3. Akar real adalah
titik potong grafik dengan sumbu-x.

## Soal 67 - 3.2: nol fungsi kuadrat

Diketahui/ditanyakan:

$$f(x)=x^2-5x+1\quad (f(x)=0)$$ Perintah EMT:

<div class="EMTCode">

&solve(x^2-5\*x+1=0,x)

</div>

Hasil dan interpretasi: Akar eksak: x=(5+-sqrt(21))/2. Akar real adalah
titik potong grafik dengan sumbu-x.

## G.2 Perhitungan desimal dan pengamatan kurva

Pendekatan desimal untuk nomor 65 sampai 67 dihitung dengan float.

<div class="EMTCode">

&float(solve(x^2-3\*x-3=0,x)) &float(solve(3\*x^2+8\*x+2=0,x))
&float(solve(x^2-5\*x+1=0,x))

</div>

Nomor 65: x = -0,791 dan 3,791. Nomor 66: x = -2,387 dan -0,279. Nomor
67: x = 0,209 dan 4,791.

<div class="EMTCode">

plot2d("x^2+6\*x+5",-7,1,c=-5,d=10,grid=6,title="Latihan 3.2 nomor 63");
insimg;

</div>

Parabola nomor 63 membuka ke atas dan memotong sumbu-x di -5 serta -1.

<div class="EMTCode">

plot2d("x^2-3\*x-3",-2,5,c=-6,d=12,grid=6,title="Latihan 3.2 nomor 65");
insimg;

</div>

Grafik nomor 65 memotong sumbu-x sekitar -0,791 dan 3,791; sumbu
simetrinya x=1,5.

# H. PERSAMAAN DAN NILAI MUTLAK

Nilai mutlak \|x\| adalah jarak x terhadap nol. Untuk k\>0: \|x\|\<k
setara dengan -k\<x\<k, dan \|x\|\>=k setara dengan x\<=-k atau x\>=k.
Maxima menyediakan fourier_elim untuk pertidaksamaan linear; pustakanya
dimuat dengan load(fourier_elim). Lima soal berikut berasal dari Latihan
3.5 nomor 33 sampai 37.

$$|x|<k \Leftrightarrow -k<x<k,\qquad |x|\geq k \Leftrightarrow (x\leq$$
-k)\vee(x\geq k)

<div class="EMTCode">

&load(fourier_elim);

</div>

## Soal 33 - 3.5: pertidaksamaan nilai mutlak

Diketahui/ditanyakan:

$$|x|<7$$ Perintah EMT:

<div class="EMTCode">

&fourier_elim(\[-7\<x,x\<7\],\[x\])

</div>

Hasil dan interpretasi: Himpunan solusi: (-7,7). Kedua ujung tidak
termasuk.

## Soal 34 - 3.5: pertidaksamaan nilai mutlak

Diketahui/ditanyakan:

$$|x|\leq \frac{9}{2}$$ Perintah EMT:

<div class="EMTCode">

&fourier_elim(\[-9/2\<=x,x\<=9/2\],\[x\])

</div>

Hasil dan interpretasi: Himpunan solusi: \[-9/2, 9/2\]. Kedua ujung
termasuk.

## Soal 35 - 3.5: pertidaksamaan nilai mutlak

Diketahui/ditanyakan:

$$|x|\leq 2$$ Perintah EMT:

<div class="EMTCode">

&fourier_elim(\[-2\<=x,x\<=2\],\[x\])

</div>

Hasil dan interpretasi: Himpunan solusi: \[-2, 2\]. Kedua ujung
termasuk.

## Soal 36 - 3.5: pertidaksamaan nilai mutlak

Diketahui/ditanyakan:

$$|x|<3$$ Perintah EMT:

<div class="EMTCode">

&fourier_elim(\[-3\<x,x\<3\],\[x\])

</div>

Hasil dan interpretasi: Himpunan solusi: (-3, 3). Kedua ujung tidak
termasuk.

## Soal 37 - 3.5: pertidaksamaan nilai mutlak

Diketahui/ditanyakan:

$$|x|\geq \frac{9}{2}$$ Perintah EMT:

<div class="EMTCode">

&fourier_elim(\[x\<=-9/2\],\[x\])

</div>

Hasil dan interpretasi: Himpunan solusi: (-tak hingga, -9/2\] gabungan
\[9/2, tak hingga). Perintah berikutnya melengkapi sisi kanan.

<div class="EMTCode">

&fourier_elim(\[x\>=9/2\],\[x\])

</div>

Hasil ini melengkapi daerah solusi sebelah kanan untuk soal nomor 37.

## H.3 Grafik nilai mutlak

<div class="EMTCode">

plot2d(\["abs(x)","7"\],-8,8,c=0,d=9,grid=6,title="Grafik \|x\| dan
garis y=7"); insimg;

</div>

Grafik \|x\| berbentuk V dengan puncak di (0,0). Di bawah garis y=7
terdapat -7\<x\<7, sesuai soal nomor 33.

# I. SISTEM PERSAMAAN, VEKTOR, DAN MATRIKS

Matriks adalah susunan bilangan dalam baris dan kolom; vektor kolom
ditulis sebagai matriks n kali 1. Sistem linear AX=b diselesaikan dengan
operasi matriks: jika A persegi dan invertibel, X=A^(-1) b. Dalam EMT,
A\b lebih disarankan untuk menyelesaikan sistem daripada menghitung
invers secara eksplisit. Titik A.b menyatakan perkalian matriks,
sedangkan A\*B mengalikan elemen seletak.

$$Ax=b,\qquad \det(A)\neq 0 \Rightarrow x=A^{-1}b$$

<div class="EMTCode">

M0:=\[1,2;3,4\]; v0:=\[5;6\]; M0.v0, M00̌, det(M0), inv(M0)

</div>

M0.v0 adalah perkalian matriks-vektor, M0\v0 menyelesaikan sistem
M0\*x=v0, det(M0)=-2 bukan nol sehingga M0 memiliki invers.

## I.2 Lima soal sistem linear tiga variabel dari Latihan 9.2

Soal nomor 1 sampai 5 dikerjakan dengan dua cara: A\b (numerik) dan
solve (simbolik).

## Soal 9.2 nomor 1

Selesaikan sistem berikut:

$$\begin{cases} x+y+z=2 \\ 6x-4y+5z=31 \\ 5x+2y+2z=13 \end{cases}$$

<div class="EMTCode">

A921:=\[1,1,1;6,-4,5;5,2,2\]; b921:=\[2;31;13\]; A9219̱21
&solve(\[x+y+z=2,6\*x-4\*y+5\*z=31,5\*x+2\*y+2\*z=13\],\[x,y,z\])

</div>

Hasil: x=3, y=-2, z=1. Karena det(A)=27 bukan nol, solusinya tunggal dan
dapat diverifikasi dengan substitusi.

## Soal 9.2 nomor 2

Selesaikan sistem berikut:

$$\begin{cases} x+6y+3z=4 \\ 2x+y+2z=3 \\ 3x-2y+z=0 \end{cases}$$

<div class="EMTCode">

A922:=\[1,6,3;2,1,2;3,-2,1\]; b922:=\[4;3;0\]; A9229̱22
&solve(\[x+6\*y+3\*z=4,2\*x+y+2\*z=3,3\*x-2\*y+z=0\],\[x,y,z\])

</div>

Hasil: x=-2, y=-1, z=4. Karena det(A)=8 bukan nol, solusinya tunggal dan
dapat diverifikasi dengan substitusi.

## Soal 9.2 nomor 3

Selesaikan sistem berikut:

$$\begin{cases} x-y+2z=-3 \\ x+2y+3z=4 \\ 2x+y+z=-3 \end{cases}$$

<div class="EMTCode">

A923:=\[1,-1,2;1,2,3;2,1,1\]; b923:=\[-3;4;-3\]; A9239̱23
&solve(\[x-y+2\*z=-3,x+2\*y+3\*z=4,2\*x+y+z=-3\],\[x,y,z\])

</div>

Hasil: x=-3, y=2, z=1. Karena det(A)=-12 bukan nol, solusinya tunggal
dan dapat diverifikasi dengan substitusi.

## Soal 9.2 nomor 4

Selesaikan sistem berikut:

$$\begin{cases} x+y+z=6 \\ 2x-y-z=-3 \\ x-2y+3z=6 \end{cases}$$

<div class="EMTCode">

A924:=\[1,1,1;2,-1,-1;1,-2,3\]; b924:=\[6;-3;6\]; A9249̱24
&solve(\[x+y+z=6,2\*x-y-z=-3,x-2\*y+3\*z=6\],\[x,y,z\])

</div>

Hasil: x=1, y=2, z=3. Karena det(A)=-15 bukan nol, solusinya tunggal dan
dapat diverifikasi dengan substitusi.

## Soal 9.2 nomor 5

Selesaikan sistem berikut:

$$\begin{cases} x+2y-z=5 \\ 2x-4y+z=0 \\ 3x+2y+2z=3 \end{cases}$$

<div class="EMTCode">

A925:=\[1,2,-1;2,-4,1;3,2,2\]; b925:=\[5;0;3\]; A9259̱25
&solve(\[x+2\*y-z=5,2\*x-4\*y+z=0,3\*x+2\*y+2\*z=3\],\[x,y,z\])

</div>

Hasil: x=2, y=0.5, z=-2. Karena det(A)=-28 bukan nol, solusinya tunggal
dan dapat diverifikasi dengan substitusi.

## I.3 Lima soal determinan dari Latihan 9.6

Untuk matriks orde dua, det(\[a,b;c,d\]) = ad-bc. Nilai nol menandakan
matriks singular (tidak punya invers). Soal nomor 1 sampai 5:

## Soal 9.6 nomor 1

Hitung determinan matriks berikut.

$$\det\begin{pmatrix} 5 & 3 \\ -2 & -4 \end{pmatrix}$$

<div class="EMTCode">

D961:=\[5,3;-2,-4\]; det(D961)

</div>

Hasil determinan = -14. Karena tidak nol, matriks mempunyai invers.

## Soal 9.6 nomor 2

Hitung determinan matriks berikut.

$$\det\begin{pmatrix} -8 & 6 \\ -1 & 2 \end{pmatrix}$$

<div class="EMTCode">

D962:=\[-8,6;-1,2\]; det(D962)

</div>

Hasil determinan = -10. Karena tidak nol, matriks mempunyai invers.

## Soal 9.6 nomor 3

Hitung determinan matriks berikut.

$$\det\begin{pmatrix} 4 & -7 \\ -2 & 3 \end{pmatrix}$$

<div class="EMTCode">

D963:=\[4,-7;-2,3\]; det(D963)

</div>

Hasil determinan = -2. Karena tidak nol, matriks mempunyai invers.

## Soal 9.6 nomor 4

Hitung determinan matriks berikut.

$$\det\begin{pmatrix} -9 & -6 \\ 5 & 4 \end{pmatrix}$$

<div class="EMTCode">

D964:=\[-9,-6;5,4\]; det(D964)

</div>

Hasil determinan = -6. Karena tidak nol, matriks mempunyai invers.

## Soal 9.6 nomor 5

Hitung determinan matriks berikut.

$$\det\begin{pmatrix} -2 & -25 \\ -25 & 3 \end{pmatrix}$$

<div class="EMTCode">

D965:=\[-2,-25;-25,3\]; det(D965)

</div>

Hasil determinan = -631. Karena tidak nol, matriks mempunyai invers.

## I.4 Matriks simbolik, transpose, dan sifat dasar

<div class="EMTCode">

S:=\[2,1;1,2\]; S’, det(S), inv(S), S.inv(S)

</div>

S simetris (transposenya sama dengan S), determinannya 3, dan S.inv(S)
adalah matriks identitas.

<div class="EMTCode">

Ssym &= \[a,1;1,a\]; &det(Ssym), &factor(det(Ssym))

</div>

Secara simbolik det(Ssym)=a^2-1 sehingga matriks singular bila a=1 atau
a=-1.

# J. APLIKASI ALJABAR DALAM KEHIDUPAN

Eksponen, pembagian, dan persamaan berguna untuk menghitung kepadatan,
biaya per satuan, panjang, pertumbuhan modal, dan rencana tabungan. Data
pada soal adalah data latihan dari buku sumber, bukan statistik terkini.

## J.1 Lima soal aplikasi satuan dan notasi ilmiah dari R.2

## Soal 79 - R.2: soal cerita

Diketahui/ditanyakan:

$$\frac{51.2\times 10^{9}\ \mathrm{sampah}}{76\times 10^{6}\ \mathrm{mil}}$$

Perintah EMT:

<div class="EMTCode">

51.2\*10^9/(76\*10^6)

</div>

Hasil dan interpretasi: Nilainya sekitar 673,684 potong sampah per mil
jalan. Data latihan: 51,2 miliar potong sampah sepanjang 76 juta mil.

## Soal 80 - R.2: soal cerita

Diketahui/ditanyakan:

$$360\ \mathrm{nm}\times 10^{-9}\ \frac{\mathrm{m}}{\mathrm{nm}}$$
Perintah EMT:

<div class="EMTCode">

360\*10^(-9)

</div>

Hasil dan interpretasi: Nilainya 3,6 x 10^(-7) meter, karena 1 nanometer
sama dengan 10^(-9) meter.

## Soal 81 - R.2: soal cerita

Diketahui/ditanyakan:

$$\frac{38\,000\ \mathrm{orang}}{0.75\ \mathrm{mil}^2}$$ Perintah EMT:

<div class="EMTCode">

38000/0.75

</div>

Hasil dan interpretasi: Nilainya sekitar 50666,67 orang per mil persegi,
yaitu kepadatan penduduk menurut data latihan.

## Soal 82 - R.2: soal cerita

Diketahui/ditanyakan:

$$\frac{210\,000\,000\ \mathrm{dolar}}{17.6\ \mathrm{mil}}$$ Perintah
EMT:

<div class="EMTCode">

210\*10^6/17.6

</div>

Hasil dan interpretasi: Nilainya sekitar 11.931.818,18 dolar per mil,
yaitu biaya rata-rata per satuan panjang.

## Soal 83 - R.2: soal cerita

Diketahui/ditanyakan:

$$4.22\ \mathrm{tahun\ cahaya}\times 5.88\times 10^{12}\ \frac{\mathrm{mil}}{\mathrm{tahun\ cahaya}}$$
\frac{{\mathrm{tahun\\ cahaya}}

Perintah EMT:

<div class="EMTCode">

4.22\*5.88\*10^12

</div>

Hasil dan interpretasi: Nilainya sekitar 2,48136 x 10^13 mil.

## J.2 Bunga majemuk dan program menabung

Bunga majemuk menghitung bunga atas saldo pokok dan bunga yang sudah
terakumulasi. Untuk pokok P, suku bunga tahunan r, dan penggandaan n
kali per tahun selama t tahun, saldo akhir A adalah:

$$A=P\left(1+\frac{r}{n}\right)^{nt}$$

## Soal 93 - R.2: bunga majemuk

Modal awal \$3225, bunga 3.1% per tahun digandakan 2 kali setahun selama
4 tahun. Tentukan saldo akhirnya.

$$A=3225\left(1+\frac{0.031}{2}\right)^{2\cdot 4}$$

<div class="EMTCode">

3225\*(1+0.031/2)^(2\*4)

</div>

Saldo akhir sekitar \$3,647.28 (dibulatkan ke sen terdekat). Nilai akhir
lebih besar daripada modal awal karena bunga majemuk.

## Soal 94 - R.2: bunga majemuk

Modal awal \$7550, bunga 2.8000000000000003% per tahun digandakan 2 kali
setahun selama 5 tahun. Tentukan saldo akhirnya.

$$A=7550\left(1+\frac{0.028}{2}\right)^{2\cdot 5}$$

<div class="EMTCode">

7550\*(1+0.028/2)^(2\*5)

</div>

Saldo akhir sekitar \$8,676.14 (dibulatkan ke sen terdekat). Nilai akhir
lebih besar daripada modal awal karena bunga majemuk.

## Soal 95 - R.2: bunga majemuk

Modal awal \$4100, bunga 2.3% per tahun digandakan 4 kali setahun selama
6 tahun. Tentukan saldo akhirnya.

$$A=4100\left(1+\frac{0.023}{4}\right)^{4\cdot 6}$$

<div class="EMTCode">

4100\*(1+0.023/4)^(4\*6)

</div>

Saldo akhir sekitar \$4,704.84 (dibulatkan ke sen terdekat). Nilai akhir
lebih besar daripada modal awal karena bunga majemuk.

## Soal 96 - R.2: bunga majemuk

Modal awal \$4875, bunga 1.7999999999999998% per tahun digandakan 4 kali
setahun selama 9 tahun. Tentukan saldo akhirnya.

$$A=4875\left(1+\frac{0.018}{4}\right)^{4\cdot 9}$$

<div class="EMTCode">

4875\*(1+0.018/4)^(4\*9)

</div>

Saldo akhir sekitar \$5,730.24 (dibulatkan ke sen terdekat). Nilai akhir
lebih besar daripada modal awal karena bunga majemuk.

## J.3 Soal rencana tabungan bulanan, R.2 nomor 97

Seseorang menabung \$250 setiap akhir bulan selama 27 tahun dengan bunga
tahunan nominal 5% yang digandakan bulanan. Tentukan nilai akhir
tabungan (setoran dilakukan pada akhir tiap periode).

$$S=250\,\frac{\left(1+\frac{0.05}{12}\right)^{12\cdot 27}-1}{0.05/12}$$

<div class="EMTCode">

250\*((1+0.05/12)^(12\*27)-1)/(0.05/12)

</div>

Jumlah akhir sekitar \$170,797.30. Total setoran tanpa bunga = 250 x 324
= \$81.000; selisihnya merupakan bunga dan efek kapitalisasi. Nilai ini
adalah model matematika dari soal latihan.

## J.4 Grafik pertumbuhan saldo

<div class="EMTCode">

plot2d("3225\*(1+0.031/2)^(2\*x)",0,4,c=3200,d=3700,grid=6,title="Saldo
bunga majemuk R.2 nomor 93"); insimg;

</div>

Kurva naik dan sedikit melengkung ke atas karena bunga berbunga. Pada
t=0 saldo \$3.225 dan pada t=4 saldo \$3.647,28 sesuai hasil numerik
soal nomor 93.

# K. TEKNIK TAMBAHAN EMT DAN PENGECEKAN HASIL

Bagian ini memperkuat gagasan utama notebook EMT4aljabar.en: ekspresi
simbolik versus numerik, fungsi buatan, vektorisasi, dan logika Boolean.

## K.1 Ekspresi simbolik vs numerik

<div class="EMTCode">

&sqrt(2), &float(sqrt(2))

</div>

Bentuk eksak menyimpan akar dan pecahan; bentuk numerik mengubahnya
menjadi angka pendekatan.

<div class="EMTCode">

&diff(x^3-3\*x-1,x), &integrate(2\*x+1,x), &ratsimp((x^2-1)/(x-1))

</div>

Penyederhanaan terakhir x+1 hanya berlaku pada domain asal, yaitu x
tidak sama dengan 1.

## K.2 Fungsi buatan dan parameter baku

<div class="EMTCode">

function luas_lingkaran(r) := pi\*r^2 luas_lingkaran(3) function
fungsi_kuadrat(x,a=1,b=0,c=0) := a\*x^2+b\*x+c fungsi_kuadrat(4),
fungsi_kuadrat(4,2,-3,1)

</div>

Parameter baku a=1, b=0, c=0 menghasilkan x^2. Jika parameter diberi
nilai baru, fungsi yang sama menghasilkan model berbeda tanpa menulis
ulang rumus.

## K.3 Vektorisasi dan pengurutan

<div class="EMTCode">

tvec:=-2:0.5:2; nilai:=tvec^2-1; tvec, nilai

</div>

Perhitungan tvec^2-1 dilakukan pada setiap elemen sekaligus. Indeks EMT
dimulai dari 1.

<div class="EMTCode">

sort(\[5,1,9,2,8\]), (1:10)\>5, nonzeros((1:10)\>5)

</div>

Pengurutan menghasilkan \[1,2,5,8,9\]. Perbandingan (1:10)\>5
menghasilkan vektor Boolean 0/1, dan nonzeros mengambil posisi yang
bernilai 1.

## Kesimpulan

Aljabar dasar (eksponen, polinom, pecahan rasional, persamaan, fungsi,
bilangan kompleks, persamaan kuadrat, nilai mutlak, sistem linear, dan
matriks) dapat diselesaikan secara eksak dengan Maxima di EMT dan
diperiksa secara numerik. Hasil simbolik dipakai untuk bentuk jawaban,
sedangkan hasil numerik dan grafik dipakai untuk memeriksa kewajaran.
Semua perintah pada bab ini dapat dijalankan ulang di EMT untuk
memperoleh keluaran yang sama.

<div class="EMTCode">

</div>

# Visualisasi Grafik dari Perintah EMT

Grafik berikut dibuat ulang sebagai ilustrasi berdasarkan fungsi dan
rentang yang tertulis pada perintah `plot2d()` di notebook. Gambar ini
bukan tangkapan layar antarmuka EMT, tetapi visualisasi fungsi matematis
yang sama.

<figure>
<img src="Images_Aplikom_3/parabola.png" />
<figcaption>Grafik parabola <span
class="math inline"><em>y</em> = <em>x</em><sup>2</sup> − 4<em>x</em> + 3</span>,
sesuai contoh plot pada notebook.</figcaption>
</figure>

<figure>
<img src="Images_Aplikom_3/rasional.png" />
<figcaption>Grafik fungsi rasional <span
class="math inline"><em>y</em> = (<em>x</em> + 2)/(<em>x</em> − 2)</span>
dengan asimtot tegak <span
class="math inline"><em>x</em> = 2</span>.</figcaption>
</figure>

<figure>
<img src="Images_Aplikom_3/nilai_mutlak.png" />
<figcaption>Grafik <span
class="math inline"><em>y</em> = |<em>x</em>|</span> dan garis <span
class="math inline"><em>y</em> = 7</span>, sesuai pembahasan
pertidaksamaan nilai mutlak.</figcaption>
</figure>

<figure>
<img src="Images_Aplikom_3/bunga_majemuk.png" />
<figcaption>Grafik pertumbuhan saldo bunga majemuk untuk contoh nomor
93.</figcaption>
</figure>

<figure>
<img src="Images_Aplikom_3/kompleks.png" />
<figcaption>Ilustrasi bidang kompleks untuk membantu membaca bagian real
dan imajiner.</figcaption>
</figure>

# Kesimpulan

EMT dapat digunakan untuk menyelesaikan berbagai persoalan aljabar,
mulai dari operasi eksponen dan polinom, persamaan, fungsi, bilangan
kompleks, nilai mutlak, sistem persamaan linear, hingga matriks.
Perintah simbolik membantu memperoleh bentuk eksak, sedangkan
perhitungan numerik dan grafik membantu memeriksa hasil. Kode EMT
dipertahankan agar dapat dijalankan kembali pada aplikasi Euler Math
Toolbox.
