# Laporan Praktikum Euler Math Toolbox (EMT) — Tugas Aplikom 2

**Nama:** Saskia Dyah Pramesti  
**NIM:** 25030630088

> Dokumen ini merupakan pendamping notebook EMT. Perintah EMT dipertahankan sesuai berkas asli; visualisasi grafik disertakan pada folder `Images`.

# TUGAS PRAKTIKUM EULER MATH TOOLBOX (EMT)

Nama : Saskia Dyah Pramesti
NIM : 25030630088

Notebook latihan berdasarkan Panduan Singkat/Pengantar EMT. Materi asli
dipertahankan; jawaban latihan disisipkan pada bagian yang sesuai, kemudian
ditambah penyelesaian soal dari buku OpenStax Calculus Volume 1 dan eksplorasi
grafik. Hasil perintah baru muncul setelah baris perintah dijalankan di EMT,
dan grafik 2D/3D tersimpan sebagai gambar setelah perintah insimg dijalankan.

Petunjuk: buka notebook ini di EMT, jalankan baris perintah satu per satu dari
atas ke bawah (tekan Enter pada baris perintah), periksa hasilnya, lalu simpan
notebook sebelum diekspor ke HTML atau PDF.
---
# Pendahuluan dan Pengenalan Cara Kerja EMT

Selamat datang! Ini adalah pengantar pertama ke Euler Math Toolbox (disingkat EMT
atau Euler). EMT adalah sistem terintegrasi yang merupakan perpaduan kernel
numerik Euler dan program komputer aljabar Maxima.

- Bagian numerik, GUI, dan komunikasi dengan Maxima telah dikembangkan oleh R.
Grothmann, seorang profesor matematika di Universitas Eichstätt, Jerman. Banyak
algoritma numerik dan pustaka software open source yang digunakan di dalamnya.

- Maxima adalah program open source yang matang dan sangat kaya untuk perhitungan
simbolik dan aritmatika tak terbatas. Software ini dikelola oleh sekelompok
pengembang di internet.

- Beberapa program lain (LaTeX, Povray, Tiny C Compiler, Python) dapat digunakan
di Euler untuk memungkinkan perhitungan yang lebih cepat maupun tampilan atau
grafik yang lebih baik.

Yang sedang Anda baca (jika dibaca di EMT) ini adalah berkas notebook di EMT.
Notebook aslinya bawaan EMT (dalam bahasa Inggris) dapat dibuka melalui menu
File, kemudian pilih "Open Tutorias and Example", lalu pilih file "00 First
Steps.en". Perhatikan, file notebook EMT memiliki ekstensi ".en". Melalui
notebook ini Anda akan belajar menggunakan software Euler untuk menyelesaikan
berbagai masalah matematika.
```text
//
```

Panduan ini ditulis dengan Euler dalam bentuk notebook Euler, yang berisi teks
(deskriptif), baris-baris perintah, tampilan hasil perintah (numerik, ekspresi
matematika, atau gambar/plot), dan gambar yang disisipkan dari file gambar.

Untuk menambah jendela EMT, Anda dapat menekan [F11]. EMT akan menampilkan
jendela grafik di layar desktop Anda. Tekan [F11] lagi untuk kembali ke tata
letak favorit Anda. Tata letak disimpan untuk sesi berikutnya.

Anda juga dapat menggunakan [Ctrl]+[G] untuk menyembunyikan jendela grafik.
Selanjutnya Anda dapat beralih antara grafik dan teks dengan tombol [TAB].

Seperti yang Anda baca, notebook ini berisi tulisan (teks) berwarna hijau, yang
dapat Anda edit dengan mengklik kanan teks atau tekan menu Edit -> Edit Comment
atau tekan [F5], dan juga baris perintah EMT yang ditandai dengan ">" dan
berwarna merah. Anda dapat menyisipkan baris perintah baru dengan cara menekan
tiga tombol bersamaan: [Shift]+[Ctrl]+[Enter].

## Komentar (Teks Uraian)

Komentar atau teks penjelasan dapat berisi beberapa "markup" dengan sintaks
sebagai berikut.

- * Judul
- ** Sub-Judul
- latex: F (x) = \int_a^x f (t) \, dt
- mathjax: \frac{x^2-1}{x-1} = x + 1
- maxima: 'integrate(x^3,x) = integrate(x^3,x) + C
- http://www.euler-math-toolbox.de
- See: http://www.google.de | Google
- image: hati.png
- ---

Hasil sintaks-sintaks di atas (tanpa diawali tanda strip) adalah sebagai berikut.

# Judul

## Sub-Judul

latex: F(x) = \int_a^x f(t) \, dt
mathjax: \frac{x^2-1}{x-1} = x + 1
maxima: 'integrate(x^3,x) = integrate(x^3,x) + C
http://www.euler-math-toolbox.de
See: http://www.google.de | Google
// image: hati.png (contoh, memerlukan file gambar pendamping)
---

Gambar diambil dari folder images di tempat file notebook berada dan tidak dapat
dibaca dari Web. Untuk "See:", tautan (URL)web lokal dapat digunakan.

Paragraf terdiri atas satu baris panjang di editor. Pergantian baris akan memulai
baris baru. Paragraf harus dipisahkan dengan baris kosong.
```text
// baris perintah diawali dengan >, komentar (keterangan) diawali dengan //
```

# Baris Perintah

Mari kita tunjukkan cara menggunakan EMT sebagai kalkulator yang sangat
canggih.

EMT berorientasi pada baris perintah. Anda dapat menuliskan satu atau lebih
perintah dalam satu baris perintah. Setiap perintah harus diakhiri dengan koma
atau titik koma.

- Titik koma menyembunyikan output (hasil) dari perintah.
- Sebuah koma mencetak hasilnya.
- Setelah perintah terakhir, koma diasumsikan secara otomatis (boleh tidak
ditulis).

Dalam contoh berikut, kita mendefinisikan variabel r yang diberi nilai 1,25.
Output dari definisi ini adalah nilai variabel. Tetapi karena tanda titik koma,
nilai ini tidak ditampilkan. Pada kedua perintah di belakangnya, hasil kedua
perhitungan tersebut ditampilkan.
```text
r=1.25; pi*r^2, 2*pi*r
```

`4.90873852123`
`7.85398163397`
## Latihan untuk Anda

- Sisipkan beberapa baris perintah baru
- Tulis perintah-perintah baru untuk melakukan suatu perhitungan yang Anda
inginkan, boleh menggunakan variabel, boleh tanpa variabel.
Jawaban Latihan 1 - Perhitungan dengan dan tanpa variabel. Hasil yang
diharapkan dicantumkan agar mudah diperiksa.

A. Tanpa variabel: operasi hitung dan perpangkatan. Hasil yang diharapkan:
660; 256 dan 73.
```text
(180+45)*3-60/4 // Penjumlahan, perkalian, pengurangan, dan pembagian
2^8, 4^3+3^2 // Perpangkatan
```

B. Dengan variabel: kerucut berjari-jari 5 dan tinggi 12. Garis pelukis
s=sqrt(r^2+t^2)=13, volume=pi*r^2*t/3=100*pi, dan luas
permukaan=pi*r*(r+s)=90*pi. Hasil yang diharapkan: 13; 314.159265359;
282.743338823.
```text
jr=5; tk=12; // Menyimpan nilai ke variabel
s=sqrt(jr^2+tk^2) // Garis pelukis
V=pi*jr^2*tk/3 // Volume kerucut
Lp=pi*jr*(jr+s) // Luas permukaan kerucut
```

C. Bunga majemuk: modal Rp5.000.000, bunga 6% per tahun selama 5 tahun, dengan
rumus M*(1+b)^n. Hasil yang diharapkan: 6691127.888.
```text
modal=5000000; bunga=0.06; tahun=5;
modal*(1+bunga)^tahun
```

Variabel latihan dihapus agar tidak bercampur dengan contoh listvar di bagian
berikutnya.
```text
remvalue jr,tk,s,V,Lp,modal,bunga,tahun
```

---
Beberapa catatan yang harus Anda perhatikan tentang penulisan sintaks perintah
EMT.

- Pastikan untuk menggunakan titik desimal, bukan koma desimal untuk bilangan!
- Gunakan * untuk perkalian dan ^ untuk eksponen (pangkat).
- Seperti biasa, * dan / bersifat lebih kuat daripada + atau -.
- ^ mengikat lebih kuat dari *, sehingga pi * r ^ 2 merupakan rumus luas
lingkaran.
- Jika perlu, Anda harus menambahkan tanda kurung, seperti pada 2 ^ (2 ^ 3).

Perintah r = 1.25 adalah menyimpan nilai ke variabel di EMT. Anda juga dapat
menulis r: = 1.25 jika mau. Anda dapat menggunakan spasi sesuka Anda.

Anda juga dapat mengakhiri baris perintah dengan komentar yang diawali dengan dua
garis miring (//).
```text
r := 1.25 // Komentar: Menggunakan  := sebagai ganti =
```

`1.25`
Argumen atau input untuk fungsi ditulis di dalam tanda kurung.
```text
sin(45°), cos(pi), log(sqrt(E))
```

`0.707106781187`
`-1`
`0.5`
Seperti yang Anda lihat, fungsi trigonometri bekerja dengan radian, dan derajat
dapat diubah dengan °. Jika keyboard Anda tidak memiliki karakter derajat tekan
[F7], atau gunakan fungsi deg() untuk mengonversi.

EMT menyediakan banyak sekali fungsi dan operator matematika.Hampir semua fungsi
matematika sudah tersedia di EMT. Anda dapat melihat daftar lengkap fungsi-fungsi
matematika di EMT pada berkas Referensi (klik menu Help -> Reference)

Untuk membuat rangkaian komputasi lebih mudah, Anda dapat merujuk ke hasil
sebelumnya dengan "%". Cara ini sebaiknya hanya digunakan untuk merujuk hasil
perhitungan dalam baris perintah yang sama.
```text
(sqrt(5)+1)/2, %^2-%+1 // Memeriksa solusi x^2-x+1=0
```

`1.61803398875`
`2`
## Latihan untuk Anda

- Buka berkas Reference dan baca fungsi-fungsi matematika yang tersedia di EMT.
- Sisipkan beberapa baris perintah baru.
- Lakukan contoh-contoh perhitungan menggunakan fungsi-fungsi matematika di EMT.
Jawaban Latihan 2 - Fungsi matematika di EMT (daftar lengkapnya ada di Help ->
Reference).

A. Trigonometri dengan derajat dan radian. Hasil yang diharapkan:
0.866025403784; 0.866025403784; 1; kemudian 1; 0.5.
```text
sin(60°), cos(30°), tan(45°)
sin(pi/2), cos(pi/3)
```

B. Logaritma. log adalah ln dan log10 berbasis 10; untuk basis 3 gunakan
log(x)/log(3). Hasil yang diharapkan: 2; 4; 4.
```text
log(E^2), log10(10000), log(81)/log(3)
```

C. Eksponensial, akar, dan nilai mutlak. Hasil yang diharapkan: 2.71828182846;
15; 17.4.
```text
exp(1), sqrt(225), abs(-17.4)
```

D. Pembulatan. Hasil yang diharapkan: 6, 6, 3.
```text
round(6.48), floor(6.99), ceil(2.01)
```

E. Fungsi pada vektor. Hasil yang diharapkan: 55 dan 5.
```text
sum(1:10), mean([2,4,6,8])
```

F. Merujuk hasil sebelumnya dengan %, hanya pada baris perintah yang sama.
Hasil yang diharapkan: 2, kemudian 6.
```text
(sqrt(49)+3)/5, %^2+%
```

---

# Satuan

EMT dapat mengubah unit satuan menjadi sistem standar internasional (SI).
Tambahkan satuan di belakang angka untuk konversi sederhana.
```text
1miles  // 1 mil = 1609,344 m
```

`1609.344`
Beberapa satuan yang sudah dikenal di dalam EMT adalah sebagai
berikut. Semua unit diakhiri dengan tanda dolar ($), namun boleh tidak
perlu ditulis dengan mengaktifkan easyunits.

kilometer$:=1000;
km$:=kilometer$;
cm$:=0.01;
mm$:=0.001;
minute$:=60;
min$:=minute$;
minutes$:=minute$;
hour$:=60*minute$;
h$:=hour$;
hours$:=hour$;
day$:=24*hour$;
days$:=day$;
d$:=day$;
year$:=365.2425*day$;
years$:=year$;
y$:=year$;
inch$:=0.0254;
in$:=inch$;
feet$:=12*inch$;
foot$:=feet$;
ft$:=feet$;
yard$:=3*feet$;
yards$:=yard$;
yd$:=yard$;
mile$:=1760*yard$;
miles$:=mile$;
kg$:=1;
sec$:=1;
ha$:=10000;
Ar$:=100;
Tagwerk$:=3408;
Acre$:=4046.8564224;
pt$:=0.376mm;

Untuk konversi ke dan antar unit, EMT menggunakan operator khusus,
yakni ->.
```text
4km -> miles, 4inch -> " mm"
```

`2.48548476895`
`101.6 mm`
# Format Tampilan Nilai

Akurasi internal untuk nilai bilangan di EMT adalah standar IEEE,
sekitar 16 digit desimal. Aslinya, EMT tidak mencetak semua digit
suatu bilangan. Ini untuk menghemat tempat dan agar terlihat lebih
baik. Untuk mengatrtamilan satu bilangan, operator berikut dapat
digunakan.

```text
pi
```

`3.14159265359`
```text
longest pi
```

`3.141592653589793`
```text
long pi
```

`3.14159265359`
```text
short pi
```

`3.1416`
```text
shortest pi
```

`3.1`
```text
fraction pi
```

`312689/99532`
```text
short 1200*1.03^10, long E, longest pi
```

`1612.7`
`2.71828182846`
`3.141592653589793`
Format aslinya untuk menampilkan nilai menggunakan sekitar 10 digit.
Format tampilan nilai dapat diatur secara global atau hanya untuk satu
nilai.

Anda dapat mengganti format tampilan bilangan untuk semua perintah
selanjutnya. Untuk mengembalikan ke format aslinya dapat digunakan
perintah "defformat" atau "reset".
```text
longestformat; pi, defformat; pi
```

`3.141592653589793`
`3.14159265359`
Kernel numerik EMT bekerja dengan bilangan titik mengambang (floating point)
dalam presisi ganda IEEE (berbeda dengan bagian simbolik EMT). Hasil numerik
dapat ditampilkan dalam bentuk pecahan.
```text
1/7+1/4, fraction %
```

`0.392857142857`
`11/28`
# Perintah Multibaris

Perintah multi-baris membentang di beberapa baris yang terhubung
dengan "..." di setiap akhir baris, kecuali baris terakhir. Untuk
menghasilkan tanda pindah baris tersebut, gunakan tombol
[Ctrl]+[Enter]. Ini akan menyambung perintah ke baris berikutnya dan
menambahkan "..." di akhir baris sebelumnya. Untuk menggabungkan suatu
baris ke baris sebelumnya, gunakan [Ctrl]+[Backspace].

Contoh perintah multi-baris berikut dapat dijalankan setiap kali
kursor berada di salah satu barisnya. Ini juga menunjukkan bahwa ...
harus berada di akhir suatu baris meskipun baris tersebut memuat
komentar.
```text
a=4; b=15; c=2; // menyelesaikan a*x^2+b*x+c=0 secara manual ...
D=sqrt(b^2/(a^2*4)-c/a); ...
-b/(2*a) + D, ...
-b/(2*a) - D
```

`-0.138444501319`
`-3.61155549868`
# Menampilkan Daftar Variabe

Untuk menampilkan semua variabel yang sudah pernah Anda definisikan
sebelumnya (dan dapat dilihat kembali nilainya), gunakan perintah
"listvar".
```text
listvar
```

`r                   1.25`
`a                   4`
`b                   15`
`c                   2`
`D                   1.73655549868123`
Perintah listvar hanya menampilkan variabel buatan pengguna.
Dimungkinkan untuk menampilkan variabel lain, dengan menambahkan
string  termuat di dalam nama variabel yang diinginkan.

Perlu Anda perhatikan, bahwa EMT membedakan huruf besar dan huruf
kecil. Jadi variabel "d" berbeda dengan variabel "D".

Contoh berikut ini menampilkan semua unit yang diakhiri dengan "m"
dengan mencari semua variabel yang berisi "m$".
```text
listvar m$
```

`km$                 1000`
`cm$                 0.01`
`mm$                 0.001`
`nm$                 1853.24496`
`gram$               0.001`
`m$                  1`
`hquantum$           6.62606957e-34`
`atm$                101325`
Untuk menghapus variabel tanpa harus memulai ulang EMT gunakan
perintah "remvalue".
```text
remvalue a,b,c,D
D
```

`Variable D not found!`
`Error in:`
`D ...`
`^`
# Menampilkan Panduan

Untuk mendapatkan panduan tentang penggunaan perintah atau fungsi di EMT, buka
jendela panduan dengan menekan [F1] dan cari fungsinya. Anda juga dapat
mengklik dua kali pada fungsi yang tertulis di baris perintah atau di teks
untuk membuka jendela panduan.

Coba klik dua kali pada perintah "intrandom" berikut ini!
```text
intrandom(10,6)
```

`[4,  2,  6,  2,  4,  2,  3,  2,  2,  6]`
Di jendela panduan, Anda dapat mengklik kata apa saja untuk menemukan
referensi atau fungsi.

Misalnya, coba klik kata "random" di jendela panduan. Kata tersebut
boleh ada dalam teks atau di bagian "See:" pada panduan. Anda akan
menemukan penjelasan fungsi "random", untuk menghasilkan bilangan acak
berdistribusi uniform antara 0,0 dan 1,0. Dari panduan untuk "random"
Anda dapat menampilkan panduan untuk fungsi "normal", dll.
```text
random(10)
```

`[0.270906,  0.704419,  0.217693,  0.445363,  0.308411,  0.914541,  0.193585,`
`0.463387,  0.095153,  0.595017]`
```text
normal(10)
```

`[-0.495418,  1.6463,  -0.390056,  -1.98151,  3.44132,  0.308178,  -0.733427,`
`-0.526167,  1.10018,  0.108453]`
# Matriks dan Vektor

EMT merupakan suatu aplikasi matematika yang mengerti "bahasa matriks". Artinya,
EMT menggunakan vektor dan matriks untuk perhitungan-perhitungan tingkat lanjut.
Suatu vektor atau matriks dapat didefinisikan dengan tanda kurung siku.
Elemen-elemennya dituliskan di dalam tanda kurung siku, antar elemen dalam satu
baris dipisahkan oleh koma(,), antar baris dipisahkan oleh titik koma (;).

Vektor dan matriks dapat diberi nama seperti variabel biasa.
```text
v=[4,5,6,3,2,1]
```

`[4,  5,  6,  3,  2,  1]`
```text
A=[1,2,3;4,5,6;7,8,9]
```

`1             2             3`
`4             5             6`
`7             8             9`
Karena EMT mengerti bahasa matriks, EMT memiliki kemampuan yang sangat canggih
untuk melakukan perhitungan matematis untuk masalah-masalah aljabar linier,
statistika, dan optimisasi.

Vektor juga dapat didefinisikan dengan menggunakan rentang nilai dengan interval
tertentu menggunakan tanda titik dua (:),seperti contoh berikut ini.
```text
c=1:5
```

`[1,  2,  3,  4,  5]`
```text
w=0:0.1:1
```

`[0,  0.1,  0.2,  0.3,  0.4,  0.5,  0.6,  0.7,  0.8,  0.9,  1]`
```text
mean(w^2)
```

`0.35`
# Bilangan Kompleks

EMT juga dapat menggunakan bilangan kompleks. Tersedia banyak fungsi untuk
bilangan kompleks di EMT. Bilangan imaginer

latex: i = \sqrt{-1}

dituliskan dengan huruf I (huruf besar I), namun akan ditampilkan dengan huruf i
(i kecil).

re(x) : bagian riil pada bilangan kompleks x.
im(x) : bagian imaginer pada bilangan kompleks x.
complex(x) : mengubah bilangan riil x menjadi bilangan kompleks.
conj(x) : Konjugat untuk bilangan bilangan komplkes x.
arg(x) : argumen (sudut dalam radian) bilangan kompleks x.
real(x) : mengubah x menjadi bilangan riil.

Apabila bagian imaginer x terlalu besar, hasilnya akan menampilkan pesan
kesalahan.

>sqrt(-1) // Error!
>sqrt(complex(-1))
```text
z=2+3*I, re(z), im(z), conj(z), arg(z), deg(arg(z)), deg(arctan(3/2))
```

`2+3i`
`2`
`3`
`2-3i`
`0.982793723247`
`56.309932474`
`56.309932474`
```text
deg(arg(I)) // 90°
```

`90`
```text
sqrt(-1)
```

`Floating point error!`
`Error in sqrt`
`Error in:`
`sqrt(-1) ...`
`^`
```text
sqrt(complex(-1))
```

`0+1i`
EMT selalu menganggap semua hasil perhitungan berupa bilangan riil dan tidak
akan secara otomatis mengubah ke bilangan kompleks.

Jadi akar kuadrat -1 akan menghasilkan kesalahan, tetapi akar kuadrat kompleks
didefinisikan untuk bidang koordinat dengan cara seperti biasa. Untuk mengubah
bilangan riil menjadi kompleks, Anda dapat menambahkan 0i atau menggunakan
fungsi "complex".
```text
complex(-1), sqrt(%)
```

`-1+0i`
`0+1i`
# Matematika Simbolik

EMT dapat melakukan perhitungan matematika simbolis (eksak) dengan bantuan
software Maxima. Software Maxima otomatis sudah terpasang di komputer Anda ketika
Anda memasang EMT. Meskipun demikian, Anda dapat juga memasang software Maxima
tersendiri (yang terpisah dengan instalasi Maxima di EMT).

Pengguna Maxima yang sudah mahir harus memperhatikan bahwa terdapat sedikit
perbedaan dalam sintaks antara sintaks asli Maxima dan sintaks ekspresi simbolik
di EMT.

Untuk melakukan perhitungan matematika simbolis di EMT, awali perintah Maxima
dengan tanda "&". Setiap ekspresi yang dimulai dengan "&" adalah ekspresi
simbolis dan dikerjakan oleh Maxima.
```text
&(a+b)^2
```

`2`
`(b + a)`
```text
&expand((a+b)^2), &factor(x^2+5*x+6)
```

`2            2`
`b  + 2 a b + a`
`(x + 2) (x + 3)`
```text
&solve(a*x^2+b*x+c,x) // rumus abc
```

`2                          2`
`(- sqrt(b  - 4 a c)) - b      sqrt(b  - 4 a c) - b`
`[x = ------------------------, x = --------------------]`
`2 a                         2 a`
```text
&(a^2-b^2)/(a+b), &ratsimp(%) // ratsimp menyederhanakan bentuk pecahan
```

`2    2`
`a  - b`
`-------`
`b + a`
`a - b`
```text
10! // nilai faktorial (modus EMT)
```

`3628800`
```text
&10! //nilai faktorial (simbolik dengan Maxima)
```

`3628800`
Untuk menggunakan perintah Maxima secara langsung (seperti perintah pada layar
Maxima) awali perintahnya dengan tanda "::" pada baris perintah EMT. Sintaks
Maxima disesuaikan dengan sintaks EMT (disebut "modus kompatibilitas").
```text
factor(1000) // mencari semua faktor 1000 (EMT)
```

`[2,  2,  2,  5,  5,  5]`
```text
:: factor(1000) // faktorisasi prima 1000 (dengan Maxima)
```

`3  3`
`2  5`
```text
:: factor(20!)
```

`18  8  4  2`
`2   3  5  7  11 13 17 19`

Jika Anda sudah mahir menggunakan Maxima, Anda dapat menggunakan sintaks asli
perintah Maxima dengan menggunakan tanda ":::" untuk mengawali setiap perintah
Maxima di EMT. Perhatikan, harus ada spasi antara ":::" dan perintahnya.
```text
::: binomial(5,2); // nilai C(5,2)
```

`10`
```text
::: binomial(m,4); // C(m,4)=m!/(4!(m-4)!)
```

`(m - 3) (m - 2) (m - 1) m`
`-------------------------`
`24`
```text
::: trigexpand(cos(x+y)); // rumus cos(x+y)=cos(x) cos(y)-sin(x)sin(y)
```

`cos(x) cos(y) - sin(x) sin(y)`
```text
::: trigexpand(sin(x+y));
```

`cos(x) sin(y) + sin(x) cos(y)`
```text
::: trigsimp(((1-sin(x)^2)*cos(x))/cos(x)^2+tan(x)*sec(x)^2) //menyederhanakan fungsi trigonometri
```

`4`
`sin(x) + cos (x)`
`----------------`
`3`
`cos (x)`
Untuk menyimpan ekspresi simbolik ke dalam suatu variabel digunakan tanda "&=".
```text
p1 &= (x^3+1)/(x+1)
```

`3`
`x  + 1`
`------`
`x + 1`
```text
&ratsimp(p1)
```

`2`
`x  - x + 1`
Untuk mensubstitusikan suatu nilai ke dalam variabel dapat digunakan perintah
"with".
```text
&p1 with x=3 // (3^3+1)/(3+1)
```

`7`
```text
&p1 with x=a+b, &ratsimp(%) //substitusi dengan variabel baru
```

`3`
`(b + a)  + 1`
`------------`
`b + a + 1`
`2                  2`
`b  + (2 a - 1) b + a  - a + 1`
```text
&diff(p1,x) //turunan p1 terhadap x
```

`2      3`
`3 x      x  + 1`
`----- - --------`
`x + 1          2`
`(x + 1)`
```text
&integrate(p1,x) // integral p1 terhadap x
```

`3      2`
`2 x  - 3 x  + 6 x`
`-----------------`
`6`
# Tampilan Matematika Simbolik dengan LaTeX

Anda dapat menampilkan hasil perhitunagn simbolik secara lebih bagus
menggunakan LaTeX. Untuk melakukan hal ini, tambahkan tanda dolar ($) di depan
tanda & pada setiap perintah Maxima.
Perhatikan, hal ini hanya dapat menghasilkan tampilan yang diinginkan apabila
komputer Anda sudah terpasang software LaTeX.
```text
&(a+b)^2
```

`2`
`(b + a)`
```text
&expand((a+b)^2), &factor(x^2+5*x+6)
```

`2            2`
`b  + 2 a b + a`
`(x + 2) (x + 3)`
```text
&solve(a*x^2+b*x+c,x) // rumus abc
```

`2                          2`
`(- sqrt(b  - 4 a c)) - b      sqrt(b  - 4 a c) - b`
`[x = ------------------------, x = --------------------]`
`2 a                         2 a`
```text
&(a^2-b^2)/(a+b), &ratsimp(%)

```

# Selamat Belajar dan Berlatih!

Baik, itulah sekilas pengantar penggunaan software EMT. Masih banyak kemampuan
EMT yang akan Anda pelajari dan praktikkan.

Sebagai latihan untuk memperlancar penggunaan perintah-perintah EMT yang sudah
dijelaskan di atas, silakan Anda lakukan hal-hal sebagai berikut.

- Carilah soal-soal matematika dari buku-buku Matematika.
- Tambahkan beberapa baris perintah EMT pada notebook ini.
- Selesaikan soal-soal matematika tersebut dengan menggunakan EMT.
Pilih soal-soal yang sesuai dengan perintah-perintah yang sudah dijelaskan dan
dicontohkan di atas.
# Penyelesaian Latihan Akhir dan Eksplorasi

Bagian ini memuat penyelesaian soal-soal yang dipilih dari buku terbuka
OpenStax serta soal tambahan untuk melatih perintah EMT yang sudah dipelajari.
Setiap soal disertai hasil yang diharapkan sebagai bahan pemeriksaan.
## Soal 1 - Konversi Satuan

Tentukan: (a) 12 km dalam mil; (b) 3.5 hari dalam jam; (c) 250 inci dalam
sentimeter. Hasil yang diharapkan: 7.45645430685 mil; 84 jam; 635 cm.
```text
12km -> miles, 3.5days -> hours, 250inch -> " cm"
```

## Soal 2 - Operasi Matriks

Diketahui M1=[2,1;4,3] dan M2=[1,3;2,0]. Hitung M1+M2, M1.M2 (perkalian
matriks), M1*M2 (perkalian elemen demi elemen), determinan M1, dan invers M1.
Hasil yang diharapkan: [3,4;6,3]; [4,6;10,12]; [2,3;8,0]; 2; [1.5,-0.5;-2,1].
```text
M1=[2,1;4,3]; M2=[1,3;2,0];
M1+M2
M1.M2 // perkalian matriks
M1*M2 // perkalian elemen demi elemen
det(M1)
inv(M1)
```

Verifikasi: hasil kali M1 dengan inversnya adalah matriks identitas.
```text
M1.inv(M1)
```

## Soal 3 - Bilangan Kompleks

Diketahui z1=1+2i dan z2=3-4i. Hitung z1+z2, z1*z2, z1/z2, bagian real, bagian
imajiner, konjugat, modulus, dan sudut z1. Hasil yang diharapkan: 4-2i; 11+2i;
-0.2+0.4i; 1; 2; 1-2i; 2.2360679775; 63.4349488229 derajat.
```text
z1=1+2*I; z2=3-4*I;
z1+z2, z1*z2, z1/z2
re(z1), im(z1), conj(z1), abs(z1), deg(arg(z1))
```

## Soal 4 - Aljabar Simbolik dengan Maxima

(a) Jabarkan (x+2)^4. (b) Faktorkan x^3-7*x+6. (c) Selesaikan x^2+3*x-10=0.
(d) Sederhanakan (x^2-9)/(x-3). Hasil yang diharapkan:
x^4+8*x^3+24*x^2+32*x+16; (x-2)*(x-1)*(x+3); x=-5 dan x=2; x+3.
```text
&expand((x+2)^4)
&factor(x^3-7*x+6)
&solve(x^2+3*x-10=0,x)
&ratsimp((x^2-9)/(x-3))
```

## Soal 5 - Kalkulus Simbolik

Diketahui g(x)=x^4-3*x^3+2*x-7. Tentukan g(2), turunan pertama, integral tak
tentu, dan integral tentu dari 0 hingga 2. Hasil yang diharapkan: g(2)=-11;
g'(x)=4*x^3-9*x^2+2; integral tak tentu=x^5/5-3*x^4/4+x^2-7*x+C; integral
tentu=-78/5=-15.6.
```text
g &= x^4-3*x^3+2*x-7
&g with x=2
&diff(g,x)
&integrate(g,x)
&integrate(g,x,0,2)
```

## Soal 6 - Dari Buku OpenStax Calculus Volume 1, Bagian 3.3 (Differentiation
Rules)

Sumber:
https://openstax.org/books/calculus-volume-1/pages/3-3-differentiation-rules,
latihan nomor 4 pada daftar 3.3E di LibreTexts. Tentukan f'(x) untuk
f(x)=8*x^4+9*x^2-1. Hasil yang diharapkan: 32*x^3+18*x.
```text
&diff(8*x^4+9*x^2-1,x)
```

## Soal 7 - Dari Buku OpenStax Calculus Volume 1, Bagian 3.3 (Differentiation
Rules)

Latihan nomor 7 pada daftar yang sama. Tentukan f'(x) untuk
f(x)=(x+2)*(2*x^2-3). Hasil diff berbentuk belum dijabarkan, sehingga
dijabarkan dengan expand. Hasil yang diharapkan: 6*x^2+8*x-3.
```text
&diff((x+2)*(2*x^2-3),x), &expand(%)
```

## Soal 8 - Dari Buku OpenStax Calculus Volume 1, Bagian 3.3 (Garis Singgung)

Latihan garis singgung pada bagian yang sama: tentukan persamaan garis
singgung kurva f(x)=2*x^3+4*x^2-5*x-3 di x=1. Hasil yang diharapkan: f(1)=-2;
f'(1)=9; garis singgung y=9*x-11.
```text
h &= 2*x^3+4*x^2-5*x-3
&h with x=1 // nilai fungsi di x=1
&diff(h,x) with x=1 // gradien garis singgung
&expand(9*(x-1)-2) // y-f(1)=m*(x-1)
```

# EKSPLORASI MENU HELP, REFERENSI, DAN GRAFIK

Fungsi yang ditelusuri: plot2d, plot3d, det, inv, diff, integrate. Di EMT:
Help -> Reference untuk daftar fungsi; File -> Open Tutorials and Examples
untuk membuka notebook contoh. Perintah insimg menyisipkan grafik ke notebook;
saat notebook disimpan, EMT membuat berkas PNG pendamping. 2D: y=x^3-3*x
memotong sumbu x di x=0 dan x=-sqrt(3), x=sqrt(3), dengan titik maksimum lokal
(-1,2) dan titik minimum lokal (1,-2).
```text
plot2d("x^3-3*x",-2.5,2.5); insimg;
```

3D: permukaan pelana z=x^2-y^2 untuk x dan y dari -2 sampai 2. Rentang 3D
dinyatakan sebagai parameter a,b,c,d.
```text
plot3d("x^2-y^2",a=-2,b=2,c=-2,d=2); insimg;
```

Visualisasi Soal 8: kurva f(x)=2*x^3+4*x^2-5*x-3 beserta garis singgung
y=9*x-11 yang menyinggung di titik (1,-2).
```text
plot2d(["2*x^3+4*x^2-5*x-3","9*x-11"],0,2); insimg;
```

## Kesimpulan

Perhitungan dasar, variabel, fungsi matematika, satuan, matriks, bilangan
kompleks, aljabar simbolik, dan kalkulus simbolik (Maxima) telah dipraktikkan
dalam satu notebook. Hasil yang diharapkan pada setiap soal dapat dipakai
untuk memeriksa keluaran EMT. Grafik 2D dan 3D dihasilkan dengan perintah
plot2d dan plot3d yang disisipkan memakai insimg.
```text

```


## Visualisasi Grafik

### 1. Fungsi kubik $y=x^3-3x$

![Grafik fungsi kubik](Images/grafik_fungsi_kubik.png)

### 2. Permukaan 3D $z=x^2-y^2$

![Grafik permukaan 3D](Images/grafik_permukaan_3d.png)

### 3. Kurva dan garis singgung

![Grafik garis singgung](Images/grafik_garis_singgung.png)

## Catatan

Gambar pada folder `Images` dibuat ulang berdasarkan ekspresi fungsi dan rentang yang tertulis pada notebook EMT. Gambar tersebut bukan tangkapan layar langsung dari aplikasi EMT. Untuk memperoleh gambar asli EMT, jalankan perintah `plot2d` atau `plot3d` pada notebook lalu gunakan `insimg` dan simpan gambar pendampingnya.
