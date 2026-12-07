# Tugas Aplikom 4 – Visualisasi Kurva dan Grafik 2D dengan EMT

**Nama:** Saskia Dyah Pramesti  
**NIM:** 25030630088

## Pendahuluan
Notebook ini membahas visualisasi kurva dan grafik dua dimensi menggunakan Euler Math Toolbox (EMT), terutama fungsi `plot2d()`. Materi mencakup ekspresi langsung, fungsi numerik dan simbolik, beberapa kurva, grafik parametrik dan implisit, bilangan kompleks, daerah arsiran, serta segi banyak.

## Konsep dasar
Perintah umum: `plot2d("ekspresi", xmin, xmax, ymin, ymax)`. Tanda `:` menampilkan grafik di notebook. Perintah `reset` mengembalikan pengaturan grafik.

## Materi dan contoh
### 1. Grafik fungsi satu variabel: Fungsi langsung
**Persamaan/konsep:** `f(x)=x^2-6x+5=(x-3)^2-4`

**Kode EMT:**
```text
plot2d("x^2-6*x+5",0,6,-5,6,grid=2,xl="x",yl="y",title="Parabola dengan puncak (3,-4)"):
```

**Interpretasi:** Parabola memiliki puncak (3,−4), sumbu simetri x=3, akar x=1 dan x=5, serta titik potong sumbu-y (0,5).

![Fungsi langsung](Images/01_parabola_akar.png)

### 1. Grafik fungsi satu variabel: Trigonometri
**Persamaan/konsep:** `g(x)=2\cos(x/2),\quad 0\leq x\leq4\pi`

**Kode EMT:**
```text
plot2d("2*cos(x/2)",0,4pi,-2.5,2.5,xl="x",yl="g(x)",color=blue):
```

**Interpretasi:** Amplitudo 2 dan periode 4π. Pada interval [0,4π] terdapat satu siklus penuh; minimum −2 terjadi saat x=2$\pi$.

![Trigonometri](Images/02_trigonometri.png)

### 2. Rumus dalam variabel ekspresi: Rumus kubik tersimpan
**Persamaan/konsep:** `p(x)=x^3-3x`

**Kode EMT:**
```text
rumus21 := "x^3-3*x";
plot2d(rumus21,-2.5,2.5,-4,4,color=red,title="Ekspresi disimpan dalam variabel"):
```

**Interpretasi:** Akar fungsi adalah −√3, 0, dan √3. Ekstrem lokal berada di (−1,2) dan (1,−2). Rumus dapat digunakan kembali melalui variabel.

![Rumus kubik tersimpan](Images/03_kubik_variabel.png)

### 2. Rumus dalam variabel ekspresi: Eksponensial nilai mutlak
**Persamaan/konsep:** `q(x)=e^{-|x|}`

**Kode EMT:**
```text
rumus22 := "exp(-abs(x))";
plot2d(rumus22,-4,4,0,1.1,thickness=2,color=blue):
```

**Interpretasi:** Fungsi genap, simetris terhadap sumbu-y, bernilai maksimum 1 di x=0, dan mendekati 0 saat |x| membesar.

![Eksponensial nilai mutlak](Images/04_eksponensial_abs.png)

### 3. Grafik fungsi numerik: Fungsi kuadrat numerik
**Persamaan/konsep:** `h(x)=4-x^2`

**Kode EMT:**
```text
function f31(x) := 4-x^2
plot2d("f31",-3,3,-6,5,grid=2,title="Fungsi numerik f31(x)=4-x^2"):
```

**Interpretasi:** Puncak grafik berada di (0,4), sedangkan akar-akarnya adalah x=−2 dan x=2. Fungsi didefinisikan lebih dahulu lalu dipanggil berdasarkan nama.

![Fungsi kuadrat numerik](Images/05_fungsi_numerik.png)

### 3. Grafik fungsi numerik: Fungsi numerik berparameter
**Persamaan/konsep:** `w(x)=a\sin(x)e^{-x/6},\quad a=2`

**Kode EMT:**
```text
function f32(x,a) := a*sin(x)*exp(-x/6)
plot2d("f32",0,12;2,c=-2,d=2,title="Osilasi teredam, a=2"):
```

**Interpretasi:** Amplitudo awal 2 menyusut mengikuti faktor $e^{-x/6}$. Grafik memotong sumbu-x pada kelipatan π.

![Fungsi numerik berparameter](Images/06_osilasi_teredam.png)

### 4. Grafik fungsi simbolik: Fungsi kubik dan turunannya
**Persamaan/konsep:** `f(x)=x^3-6x^2+9x,\quad f'(x)=3x^2-12x+9`

**Kode EMT:**
```text
function f41(x) &= x^3-6*x^2+9*x;
plot2d(&f41(x),a=-1,b=5,c=-2,d=6,grid=2,xl="x",yl="y"); ...
plot2d(&diff(f41(x),x),>add,color=red,style="--"):
```

**Interpretasi:** Turunan bernilai nol di x=1 dan x=3. Titik tersebut menunjukkan maksimum lokal (1,4) dan minimum lokal (3,0).

![Fungsi kubik dan turunannya](Images/07_fungsi_dan_turunan.png)

### 4. Grafik fungsi simbolik: Eksponensial simbolik
**Persamaan/konsep:** `u(x)=e^{-x}\cos(2x)`

**Kode EMT:**
```text
expr42 &= exp(-x)*cos(2*x);
plot2d(expr42,0,3pi,-0.6,1.1,thickness=2,title="Osilasi dengan peluruhan eksponensial"):
```

**Interpretasi:** Fungsi kosinus berosilasi dengan periode π, sementara faktor $e^{-x}$ membuat amplitudonya semakin kecil.

![Eksponensial simbolik](Images/08_eksponensial_kosinus.png)

### 5. Beberapa kurva di jendela berbeda: Empat gelombang sinus
**Persamaan/konsep:** `y_n=\sin(nx),\quad n=1,2,3,4`

**Kode EMT:**
```text
figure(2,2); ...
for n=1 to 4; figure(n); plot2d("sin("+n+"*x)",0,2pi); end; ...
figure(0):
```

**Interpretasi:** Empat panel memperlihatkan n siklus pada interval 0 sampai 2$\pi$. Periode masing-masing adalah 2$\pi$/n.

![Empat gelombang sinus](Images/09_panel_gelombang.png)

### 6. Beberapa kurva dalam satu bidang: Perbandingan x² dan x³
**Persamaan/konsep:** `y=x^2\quad\mathrm{dan}\quad y=x^3`

**Kode EMT:**
```text
plot2d(["x^2","x^3"],-1.2,1.5,-1.5,2.5, ...
  color=[black,red],style=["-","--"],title="x^2 dan x^3"):
```

**Interpretasi:** Kedua kurva berpotongan di x=0 dan x=1. Pada 0<x<1, x² lebih besar daripada x³.

![Perbandingan x² dan x³](Images/10_dua_kurva.png)

### 6. Beberapa kurva dalam satu bidang: Garis singgung logaritma
**Persamaan/konsep:** `f(x)=\ln x,\quad y=x-1`

**Kode EMT:**
```text
plot2d(["log(x)","x-1"],0.2,3,-1.8,1.5, ...
  color=[blue,red],style=["-","--"],title="ln(x) dan garis singgung di x=1"):
```

**Interpretasi:** Turunan ln(x) di x=1 adalah 1, sehingga garis y=x−1 menyinggung kurva di (1,0).

![Garis singgung logaritma](Images/11_garis_singgung.png)

### 7. Label dan legenda: Label titik maksimum
**Persamaan/konsep:** `y=xe^{-x},\quad 0\leq x\leq6`

**Kode EMT:**
```text
expr71 := "x*exp(-x)"; ...
plot2d(expr71,0,6,title="y="+expr71,xl="x",yl="y"); ...
label("Maks",1,expr71(1),pos="lc"):
```

**Interpretasi:** Turunan y′=(1-x)$e^{-x}$ bernilai nol di x=1. Nilai maksimum adalah 1/e sekitar 0,368; perintah label menandai titik tersebut.

![Label titik maksimum](Images/12_gaya_kurva.png)

### 8. Ukuran, gaya, dan warna kurva: Pengaturan tampilan
**Persamaan/konsep:** `y=\frac{1}{1+x^2}`

**Kode EMT:**
```text
plot2d("1/(1+x^2)",a=-3,b=3,c=0,d=1.1,color=green,thickness=3,style="-.-",title="Kurva lonceng Cauchy"):
```

**Interpretasi:** Opsi warna, ketebalan, dan jenis garis mengubah tampilan tanpa mengubah fungsi matematikanya.

![Pengaturan tampilan](Images/12_gaya_kurva.png)

### 9. Sekumpulan kurva dengan satu plot2d: Tiga gelombang sinus
**Persamaan/konsep:** `y=\sin x,\quad y=\sin 2x,\quad y=\sin 3x`

**Kode EMT:**
```text
plot2d(["sin(x)","sin(2*x)","sin(3*x)"],0,2pi,color=[red,green,blue], ...):
```

**Interpretasi:** Satu pemanggilan plot2d dapat menampilkan beberapa fungsi sehingga perbandingan bentuk dan frekuensinya mudah dilakukan.

![Tiga gelombang sinus](Images/13_sekumpulan_kurva.png)

### 10. Grafik interaktif: Parabola dengan parameter
**Persamaan/konsep:** `y=ax^2-x`

**Kode EMT:**
```text
plot2d({{"a*x^2-x",a=1}},>user,title="Tekan tombol + atau -!"):
```

**Interpretasi:** Parameter a dapat diubah saat interaksi. Untuk a=1, akar grafik adalah 0 dan 1, dengan puncak (1/2,−1/4).

![Parabola dengan parameter](Images/03_kubik_variabel.png)

### 11. Grafik fungsi parametrik: Elips
**Persamaan/konsep:** `x(t)=4\cos t,\quad y(t)=2\sin t`

**Kode EMT:**
```text
t=linspace(0,2pi,600);
plot2d(4*cos(t),2*sin(t),r=5,title="Elips semisumbu 4 dan 2"):
```

**Interpretasi:** Eliminasi parameter menghasilkan x²/16+y²/4=1. Elips memiliki semisumbu mendatar 4 dan tegak 2.

![Elips](Images/14_elips_parametrik.png)

### 12. Grafik fungsi implisit: Lingkaran
**Persamaan/konsep:** `(x-1)^2+y^2=4`

**Kode EMT:**
```text
plot2d("(x-1)^2+y^2-4",r=4,level=0,contourcolor=blue,title="Lingkaran pusat (1,0), r=2"):
```

**Interpretasi:** Lingkaran berpusat di (1,0) dengan jari-jari 2. level=0 meminta EMT menggambar himpunan titik yang memenuhi persamaan implisit.

![Lingkaran](Images/15_lingkaran_implisit.png)

### 13. Grafik fungsi kompleks: Lingkaran pada bidang kompleks
**Persamaan/konsep:** `z(t)=2e^{it},\quad 0\leq t\leq2\pi`

**Kode EMT:**
```text
t=linspace(0,2pi,500);
plot2d(2*exp(I*t),r=3,title="Lingkaran radius 2 di bidang kompleks"):
```

**Interpretasi:** Bagian real adalah 2cos(t) dan bagian imajiner 2sin(t). Karena |z|=2, lintasannya lingkaran berjari-jari 2.

![Lingkaran pada bidang kompleks](Images/16_bidang_kompleks.png)

### 14. Daerah yang dibatasi kurva: Daerah antara garis dan parabola
**Persamaan/konsep:** `0\leq x\leq1,\quad A=\int_0^1(x-x^2)\,dx=\frac16`

**Kode EMT:**
```text
t=linspace(0,1,201); r=1-t;
x=t|r; y=t|r^2;
plot2d(x,y,>filled,style="#",fillcolor=lightgray, ...):
```

**Interpretasi:** Garis y=x berada di atas parabola y=x² pada interval terbuka (0,1). Luas daerah adalah 1/6 satuan luas.

![Daerah antara garis dan parabola](Images/17_daerah_antara_kurva.png)

### 15. Menggambar segi banyak: Segi delapan beraturan
**Persamaan/konsep:** `(x_k,y_k)=(\cos(2\pi k/8),\sin(2\pi k/8))`

**Kode EMT:**
```text
t=linspace(0,2pi,9);
plot2d(cos(t),sin(t),r=1.2,>filled,style="/",fillcolor=red,title="Segi delapan beraturan"):
```

**Interpretasi:** Titik awal diulang untuk menutup poligon. Delapan titik berbeda membentuk delapan sisi; luasnya 2√2 untuk jari-jari lingkaran luar 1.

![Segi delapan beraturan](Images/18_segi_delapan.png)

## Latihan tambahan

1. **Transformasi sinus:** `f(x)=-2*sin(2*x)+1`, amplitudo 2, periode π, garis tengah y=1, jangkauan [-1,3].
2. **Parabola parametrik:** `x(t)=t^2-2`, `y(t)=t+1`, sehingga `x=(y-1)^2-2` dan puncaknya (-2,1).
3. **Luas daerah:** antara `y=4-x^2` dan `y=x+2` pada [-2,1], luasnya 9/2 = 4,5.

## Kesimpulan
EMT dapat memvisualisasikan banyak bentuk kurva 2D. Pemilihan rentang, gaya garis, label, dan legenda membantu pembacaan grafik. Interpretasi harus disesuaikan dengan sifat matematis fungsi.

> Catatan: gambar dalam folder Images dibuat ulang berdasarkan persamaan pada notebook, bukan screenshot langsung EMT. Kode EMT asli disertakan dalam file `.en`.