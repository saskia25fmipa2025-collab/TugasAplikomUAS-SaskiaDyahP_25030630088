# Latihan Menggambar Grafik 2D dengan EMT

**Nama:** Saskia Dyah Pramesti  
**NIM:** 25030630088

Catatan latihan plot2d() di EMT. Isinya soal-soal dari materi menggambar grafik 2D, lengkap dengan jawaban perintahnya. Jalankan baris per baris (Enter) supaya grafiknya muncul di notebook. Kalau grafik tidak kelihatan, tekan TAB.

## Soal 1: Grafik fungsi dasar

Gambar y = x^2 dan y = x^3 - x. Untuk yang kedua, coba ganti rentang x dan beri rasio 1.5. Kalau tidak ditentukan, EMT memakai x dari -2 sampai 2 dan mengatur sumbu y sendiri.

```
>reset;
>plot2d("x^2"):
>aspect(1.5); plot2d("x^3-x",-1,2):
>aspect(); reset;
```

![Grafik y = x^2.](gambar/s01a.png)

![Grafik y = x^3 - x pada [-1,2] dengan rasio 1,5.](gambar/s01b.png)

## Soal 2: Dua kurva dalam satu bidang

Gambar sin(x) dan cos(x) pada [0, 2pi]. Kurva kedua ditambahkan dengan >add, jadi memakai skala yang sudah ada dari kurva pertama.

```
>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",>add):
>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green]):
>aspect();
```

![sin(x) dan cos(x) dengan >add.](gambar/s02a.png)

![sin(x) dan cos(x) dengan satu perintah.](gambar/s02b.png)

## Soal 3: Titik potong cos(x) dan x

Cari titik potong y = cos(x) dengan y = x, lalu tandai di grafik dan beri label. Titik potongnya dicari dengan solve() dari tebakan awal 1.

```
>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5,color=[black,blue],style=["-","."],grid=1);
>x0=solve("cos(x)-x",1);
>plot2d(x0,x0,>points,>add,title="Titik potong cos(x)=x"); label("cos(x) = x",x0,x0,pos="cl",offset=20):
>x0
```

Hasil: x0 = 0,739085133215.

![Titik potong cos(x) = x.](gambar/s03.png)

## Soal 4: Judul, label sumbu, dan titik khusus

Gambar y = log(x)/x pada [0.5, 5]. Beri judul, label sumbu, tandai titik (1,0) dan titik maksimum di x = e.

```
>expr := "log(x)/x";
>plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):
```

![Grafik y = log(x)/x dengan titik (1,0) dan maksimum di x = e.](gambar/s04.png)

## Soal 5: Fungsi dengan parameter

Misal f(x,a) = x^2/a + a*x^2 - x. Gambar untuk a = 0.3 dan a = 0.4, lalu gambar keluarga kurva g(x,a) = exp(-x^2/a)/a untuk a = 1 sampai 10.

```
>function f(x,a) := x^2/a+a*x^2-x;
>plot2d("f",0,1;0.3):
>plot2d("f",0,1;0.4):
>function g(x,a) := 1/a*exp(-x^2/a);
>plot2d({{"g",1}},-10,10); for a=2:10; plot2d({{"g",a}},>add); end:
```

![f(x,a) untuk a = 0,3.](gambar/s05a.png)

![f(x,a) untuk a = 0,4.](gambar/s05b.png)

![Keluarga kurva g(x,a), a = 1 sampai 10.](gambar/s05c.png)

## Soal 6: Beberapa grafik dalam satu jendela

Gambar x^1 sampai x^4 dalam jendela 2x2 memakai figure().

```
>reset; figure(2,2);
>for n=1 to 4; figure(n); plot2d("x^"+n); end;
>figure(0):
```

![x^1 sampai x^4 dalam jendela 2x2.](gambar/s06.png)

## Soal 7: Gaya grid

Bandingkan beberapa nilai grid untuk fungsi yang sama (grid=0 tanpa apa-apa, 1 hanya sumbu, 2 grid biasa, 6 tick di bingkai).

```
>aspect(); figure(2,2);
>figure(1); plot2d("x^3-x",grid=0);
>figure(2); plot2d("x^3-x",grid=1);
>figure(3); plot2d("x^3-x",grid=2);
>figure(4); plot2d("x^3-x",grid=6);
>figure(0):
```

![Perbandingan grid = 0, 1, 2, dan 6.](gambar/s07.png)

## Soal 8: Turunan dan deret Taylor (lewat Maxima)

Gambar f(x) = x^2 exp(-x^2) bersama turunannya. Setelah itu gambar sinc(x) dan polinom Taylor derajat 8 dan 16-nya, dengan kotak keterangan.

```
>function f(x) &= x^2*exp(-x^2);
>plot2d(&f(x),a=-3,b=3,c=-1,d=1); plot2d(&diff(f(x),x),>add,color=blue,style="--"); labelbox(["fungsi","turunan"],styles=["-","--"],colors=[black,blue],w=0.4):
>plot2d("sinc(x)",0,4pi,color=green,thickness=2); plot2d(&taylor(sin(x)/x,x,0,8),>add,color=blue,style="--"); plot2d(&taylor(sin(x)/x,x,0,16),>add,color=red,style="-.-"); labelbox(["sinc","T8","T16"],styles=["-","--","-.-"],colors=[black,blue,red]):
```

![f(x) = x^2 exp(-x^2) dan turunannya.](gambar/s08a.png)

![sinc(x) dengan polinom Taylor derajat 8 dan 16.](gambar/s08b.png)

## Soal 9: Polinom Bernstein

Gambar B_i(x) = C(10,i) x^i (1-x)^(10-i) untuk i = 0..10. Cara matriks: x berupa vektor baris, k vektor kolom, jadi hasilnya matriks dan tiap barisnya satu kurva.

```
>x=linspace(0,1,500); n=10; k=(0:n)';
>y=bin(n,k)*x^k*(1-x)^(n-k);
>plot2d(x,y):
```

![Polinom Bernstein B_i(x), i = 0..10.](gambar/s09.png)

## Soal 10: Data titik dan garis regresi

Data: x = 1, 1.5, 2.5, 3, 4 dan y = 3, 3.1, 2.8, 2.9, 2.7. Gambar titiknya, lalu tambahkan garis regresi linear dari polyfit().

```
>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7];
>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); plot2d(xdata,ydata,>points,>add,style="o");
>p=polyfit(xdata,ydata,1);
>plot2d("polyval(p,x)",>add,color=red):
>p
```

Hasil: p = [3,17368421, -0,11403509], yaitu garis regresi y = 3,1737 - 0,1140 x.

![Data titik dan garis regresi linear.](gambar/s10.png)

## Soal 11: Daerah yang dibatasi kurva

Arsir daerah di dalam kurva x = cos(t), y = sin(t)^3, lalu gambar segienam dan segitujuh dari titik-titik pada lingkaran satuan.

```
>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,>filled,style="/"):
>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),>filled,style="/",fillcolor=red,r=1.2):
>t=linspace(0,2pi,7); plot2d(cos(t),sin(t),r=1,>filled,style="/",fillcolor=red):
```

![Daerah di dalam kurva x = cos t, y = sin^3 t.](gambar/s11a.png)

![linspace(0,2pi,6): 6 titik, titik terakhir sama dengan titik pertama sehingga terbentuk segilima.](gambar/s11b.png)

![linspace(0,2pi,7): 7 titik dengan titik terakhir = titik pertama sehingga terbentuk segienam.](gambar/s11c.png)

## Soal 12: Daerah a <= f(x,y) <= b

Arsir daerah 0 <= 2x^2 + xy + 3y^4 + y <= 1 dan daerah x^4 + y^4 <= 1. Batas bawah dan atas ditulis sebagai matriks level 2 baris.

```
>expr := "2*x^2+x*y+3*y^4+y";
>plot2d(expr,level=[0;1],style="-",color=blue):
>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):
```

![Daerah 0 <= 2x^2+xy+3y^4+y <= 1.](gambar/s12a.png)

![Daerah x^4+y^4 <= 1.](gambar/s12b.png)

## Soal 13: Kurva parametrik

Gambar spiral g(t) = t (cos 2pi t, sin 2pi t), spiral mengecil r = exp(-t), dan kurva r(t) = 1 + sin(3t)/2 yang diarsir.

```
>t=linspace(0,1,1000); plot2d(t*cos(2*pi*t),t*sin(2*pi*t),r=1):
>r=exp(-t); plot2d(r*cos(2pi*t),r*sin(2pi*t),r=1):
>t=linspace(0,2pi,1000); r=1+sin(3*t)/2; plot2d(r*cos(t),r*sin(t),>filled,fillcolor=red,style="/",r=1.5):
```

![Spiral t(cos 2 pi t, sin 2 pi t).](gambar/s13a.png)

![Spiral mengecil r = exp(-t).](gambar/s13b.png)

![Kurva r = 1 + sin(3t)/2 yang diarsir.](gambar/s13c.png)

## Soal 14: Bilangan kompleks

Gambar bayangan cakram satuan di bawah fungsi eksponensial, dan kurva exp(it)+exp(4it).

```
>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r*exp(I*a);
>plot2d(exp(z),cgrid=[40,10]):
>aspect(); t=linspace(0,2pi,1000); plot2d(exp(I*t)+exp(4*I*t),r=2):
```

![Bayangan cakram satuan di bawah fungsi eksponensial.](gambar/s14a.png)

![Kurva exp(it) + exp(4it).](gambar/s14b.png)

## Soal 15: Plot statistik

Buat jalan acak 1 dimensi, diagram batang suhu per bulan, dan histogram distribusi normal dengan kurva normal baku di atasnya.

```
>reset; plot2d(cumsum(randnormal(1,1000))):
>bulan=["Jan","Feb","Mar","Apr","Mei","Jun","Jul","Agu","Sep","Okt","Nov","Des"];
>suhu=[10,12,12,18,22,28,30,26,22,18,12,8];
>columnsplot(suhu,lab=bulan,color=red,style="-"); title("Suhu"):
>plot2d(normal(1,1000),>distribution); plot2d("qnormal(x)",color=red,thickness=2,>add):
```

![Jalan acak 1 dimensi.](gambar/s15a.png)

![Diagram batang suhu per bulan.](gambar/s15b.png)

![Histogram distribusi normal dan kurva normal baku.](gambar/s15c.png)

## Soal 16: Kurva implisit dan garis kontur

Gambar himpunan penyelesaian x^2 + y^2 - xy - x = 0, lalu garis kontur x^2 + 2y^2 - xy dengan warna latar (>hue).

```
>aspect(1.5); plot2d("x^2+y^2-x*y-x",r=1.5,level=0,contourcolor=red):
>plot2d("x^2+2*y^2-x*y",level=0:0.1:10,n=100,contourcolor=white,>hue):
```

![Himpunan penyelesaian x^2+y^2-xy-x = 0.](gambar/s16a.png)

![Garis kontur x^2+2y^2-xy dengan >hue.](gambar/s16b.png)

## Soal 17: Skala logaritmik

Gambar exp(x^3-x)*x^2 pada [1,5] dengan sumbu y logaritmik, dan data y = x^2 - x untuk x = 10^1 sampai 10^20 dengan kedua sumbu logaritmik.

```
>plot2d("exp(x^3-x)*x^2",1,5,logplot=1):
>x=10^(1:20); y=x^2-x;
>plot2d(x,y,logplot=2):
```

![Sumbu y logaritmik.](gambar/s17a.png)

![Kedua sumbu logaritmik.](gambar/s17b.png)

## Soal 18: Interaktif (dicoba langsung di EMT)

Plot dengan >user bisa di-zoom pakai + / - dan digeser pakai tombol panah. Tekan Enter untuk keluar.

```
>plot2d("exp(x)*sin(x)",user=true,title="+/- atau panah (Enter untuk keluar)"):
```

![Tampilan statis exp(x) sin(x) (zoom dan geser hanya bisa di EMT).](gambar/s18.png)
