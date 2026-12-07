# Tugas 5 - Plot 3D dengan EMT: Talang Bergelombang yang Melengkung

**Nama:** Saskia Dyah Pramesti  
**NIM:** 25030630088




## Soal

Modifikasi gambar "talang bergelombang" $z = x^2 + x\sin y$ agar tidak lurus, melainkan melengkung atau melingkar, baik melingkar secara mendatar maupun melingkar turun atau naik (seperti papan peluncur pada kolam renang). Temukan rumusnya.


## Gambar Awal (Talang Lurus)

Pada $z = x^2 + x\sin y$, sumbu $y$ adalah arah memanjang talang dan $x$ adalah arah melintang. Penampang melintang berbentuk parabola $x^2$ (talang terbuka ke atas), dan suku $x\sin y$ membuat dasar talang bergelombang sepanjang $y$.

"`
>aspect(1.5); plot3d("x^2+x*sin(y)",-5,5,0,6*pi):
"`
![Talang lurus awal.](gambar/01_talang_lurus.png)


## Ide Penyelesaian

Talang lurus adalah permukaan $(x,y,z)$ dengan $z=h(x,y)=x^2+x\sin y$. Agar melengkung, dipertahankan dua hal: $y$ sebagai panjang busur (jarak sepanjang garis tengah) dan $x$ sebagai jarak melintang dari garis tengah. Garis tengah yang semula lurus dilengkungkan, dan profil tinggi $h(x,y)$ dipasang tegak lurus terhadap garis tengah. Hasilnya permukaan parametrik $(X(x,y),Y(x,y),Z(x,y))$ yang digambar dengan `plot3d(X,Y,Z)`, dengan $x$ sebagai vektor baris dan $y$ sebagai vektor kolom sehingga $X,Y,Z$ berupa matriks.


## Kasus 1: Melingkar Mendatar

Garis tengah dibengkokkan menjadi busur lingkaran berjari-jari $R$ pada bidang $xy$. Karena $y$ adalah panjang busur, sudut putarnya $t=y/R$. Titik yang berjarak $x$ ke arah melintang berada pada jari-jari $R+x$ dari pusat putaran, sehingga

$$
X=(R+x)\cos\frac{y}{R},\qquad Y=(R+x)\sin\frac{y}{R},\qquad Z=x^2+x\sin y .
$$

Syarat: $|x|<R$ agar $R+x>0$.

"`
>function talangMendatar (R,k,L,w) ...
$  x=linspace(-w,w,41); y=linspace(0,L,300)';
$  X=(R+x)*cos(y/R); Y=(R+x)*sin(y/R); Z=x^2+x*sin(y)+k*y;
$  return {X,Y,Z};
$endfunction
>{X,Y,Z}=talangMendatar(8,0,6*pi,3);
>plot3d(X,Y,Z,>hue,<frame,height=40°,angle=-30°,zoom=3.5):
"`
Parameter $k$ mengatur kemiringan (dipakai pada kasus 2 dan 3); untuk tikungan datar $k=0$. Di sini $R=8$, panjang $6\pi$, dan lebar $x\in[-3,3]$.
![Talang melingkar mendatar.](gambar/02_melingkar_mendatar.png)


## Kasus 2: Melingkar Turun (Spiral Menurun)

Ditambahkan penurunan tinggi sebanding dengan panjang lintasan, yaitu suku $ky$ dengan $k<0$. Garis tengahnya menjadi heliks yang menurun:

$$
X=(R+x)\cos\frac{y}{R},\quad Y=(R+x)\sin\frac{y}{R},\quad Z=x^2+x\sin y+ky,\quad k<0 .
$$

Satu putaran penuh memerlukan panjang $2\pi R$ dan turun sebesar $2\pi R|k|$. Dengan $R=3$, $k=-0,4$, dan panjang $9\pi$, talang berputar 1,5 kali dan turun sekitar 11,3 satuan. Penurunan tiap putaran (sekitar 7,5) lebih besar dari tinggi dinding talang, sehingga putaran tidak saling menembus.
"`
>{X,Y,Z}=talangMendatar(3,-0.4,9*pi,2);
>plot3d(X,Y,Z,>hue,<frame,height=30°,angle=-30°,zoom=3.5):
"`
![Spiral turun ($R=3$, $k=-0,4$).](gambar/03_spiral_turun.png)


## Kasus 3: Melingkar Naik (Spiral Menanjak)

Cukup ubah tanda $k$ menjadi positif ($k>0$).
"`
>{X,Y,Z}=talangMendatar(3,0.4,9*pi,2);
>plot3d(X,Y,Z,>hue,<frame,height=30°,angle=-30°,zoom=3.5):
"`
![Spiral naik ($R=3$, $k=0,4$).](gambar/04_spiral_naik.png)


## Kasus 4: Melengkung pada Bidang Tegak

Garis tengah dibengkokkan pada bidang tegak ($yz$), seperti papan luncur yang melengkung turun atau naik, sedangkan arah melintang $x$ tetap lurus. Misalkan jari-jari kelengkungan $R$, sudut $p=y/R$, dan $s=+1$ untuk lengkung naik atau $s=-1$ untuk lengkung turun. Garis tengahnya

$$
(0,\; R\sin p,\; sR(1-\cos p)),
$$

dengan vektor singgung $(0,\cos p,s\sin p)$, sehingga vektor normal "atas" adalah $\mathbf{n}=(0,-s\sin p,\cos p)$. Profil tinggi $h=x^2+x\sin y$ dipasang searah $\mathbf{n}$:

$$
\begin{aligned}
X &= x,\\
Y &= R\sin p - s\,h\sin p,\\
Z &= sR(1-\cos p)+h\cos p,\qquad h=x^2+x\sin y,\; p=y/R .
\end{aligned}
$$

Bila $s=0$ diperoleh talang lurus semula (batas untuk $R$ besar). Syarat agar permukaan tidak terlipat pada lengkung naik: $h<R$.

"`
>function talangVertikal (R,s,L,w) ...
$  x=linspace(-w,w,41); y=linspace(0,L,300)'; p=y/R; h=x^2+x*sin(y);
$  X=x+0*y; Y=R*sin(p)-s*h*sin(p); Z=s*R*(1-cos(p))+h*cos(p);
$  return {X,Y,Z};
$endfunction
>{X,Y,Z}=talangVertikal(15,-1,6*pi,2);
>plot3d(X,Y,Z,>hue,<frame,height=20°,angle=-60°,zoom=3.5):
>{X,Y,Z}=talangVertikal(15,1,6*pi,2);
>plot3d(X,Y,Z,>hue,<frame,height=20°,angle=-60°,zoom=3.5):
"`
![Lengkung turun ($R=15$, $s=-1$).](gambar/05_lengkung_turun.png)
![Lengkung naik ($R=15$, $s=1$).](gambar/06_lengkung_naik.png)


## Pengecekan Rumus


1. Pada kasus 1 dan 4, panjang garis tengah sama dengan $y$ ($y$ adalah panjang busur), sehingga panjang dan gelombang talang sama dengan talang lurus awal; hanya bentuknya yang melengkung.
1. Untuk $R\to\infty$, kasus 1 kembali menjadi talang lurus: $(R+x)\cos(y/R)\to R+x$ dan $R\sin(y/R)\to y$, yaitu garis lurus dengan penampang yang sama.
1. Pengecekan numerik: pada kasus 1, jarak titik garis tengah ($x=0$) ke pusat putaran harus selalu $R$.

"`
>{X,Y,Z}=talangMendatar(8,0,6*pi,3);
>j=sqrt(X[,21]^2+Y[,21]^2); min(j), max(j)
"`
Hasil: `min` dan `max` keduanya 8 (kolom ke-21 adalah $x=0$).

