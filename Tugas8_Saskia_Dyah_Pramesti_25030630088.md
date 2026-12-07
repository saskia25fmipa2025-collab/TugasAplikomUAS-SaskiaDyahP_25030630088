# Tugas - Latihan EMT untuk Statistika: Analisis Data sample.csv

**Nama:** Saskia Dyah Pramesti  
**NIM:** 25030630088

Soal: berdasarkan notebook "EMT untuk Statistika" (EMT4Statistika), kerjakan latihan berikut dengan data pada berkas sample.csv (sampel 200 siswa; peubah female, read, write, math, hon, femalexmath):

1. statistika deskriptif dan boxplot skor read, write, dan math;

2. tabel distribusi frekuensi, histogram, dan kurva normal untuk skor math;

3. peluang pada distribusi normal dibandingkan dengan proporsi data;

4. korelasi dan regresi linear (math terhadap read);

5. uji hipotesis (uji t satu sampel, dua sampel, dan berpasangan);

6. uji chi-kuadrat untuk kebebasan jenis kelamin dan status honors;

7. selang kepercayaan Clopper-Pearson untuk proporsi honors.

## Data

Berkas sample.csv harus berada satu folder dengan notebook ini. Baris pertama berisi nama kolom. Arti kolom: female (1 = perempuan, 0 = laki-laki), read, write, math (skor tes), hon (1 = masuk kategori honors, 0 = tidak), dan femalexmath (hasil kali female dan math).

```
>printfile("sample.csv",4);
```

Data dibaca dengan readtable(). Opsi >clabs berarti baris pertama adalah label kolom.

```
>{M,hd}=readtable("sample.csv",>clabs); size(M), hd,
```

Hasil: ukuran matriks [200, 6], yaitu 200 siswa dan 6 peubah. Fungsi mean() pada matriks menghitung rerata setiap baris, bukan setiap kolom. Karena itu setiap kolom diambil lalu ditranspos menjadi vektor baris agar fungsi statistik bekerja pada seluruh data.

```
>fem=M[,1]'; Sbaca=M[,2]'; Stulis=M[,3]'; Smat=M[,4]'; hon=M[,5]'; n=cols(Smat)
```

Hasil: n = 200. Banyak perempuan dan laki-laki:

```
>sum(fem), n-sum(fem)
```

Hasil: 109 perempuan dan 91 laki-laki.

## Ide Penyelesaian

Setiap latihan memakai fungsi yang sudah dicontohkan pada notebook EMT untuk Statistika. Hasil perhitungan EMT dicatat pada baris komentar "Hasil" supaya mudah dibandingkan dengan keluaran saat notebook dijalankan, lalu diberi kesimpulan pada taraf signifikansi 5%. Pada Pengecekan, hasil fungsi bawaan EMT dibandingkan dengan perhitungan manual.

## Latihan 1: Statistika Deskriptif dan Boxplot

Fungsi ringkas() mengembalikan rerata, median, simpangan baku (dev), minimum, dan maksimum sebagai vektor kolom. Tiga vektor kolom digabung dengan "|" menjadi satu tabel.

```
>function ringkas (x) := [mean(x),median(x),dev(x),min(x),max(x)]'
>T=ringkas(Sbaca)|ringkas(Stulis)|ringkas(Smat); ...
>writetable(T,labr=["Rerata","Median","SimpBaku","Min","Maks"],labc=["read","write","math"],wc=10,dc=3)
```

Hasil:

```
           read     write      math
Rerata   52.230    52.775    52.645
Median   50.000    54.000    52.000
SimpBaku 10.253     9.479     9.368
Min      28.000    31.000    33.000
Maks     76.000    67.000    75.000
```

Kemencengan (skewness) dihitung dengan fungsi buatan sendiri seperti pada notebook: sk(x) = sqrt(n) * jumlah((x-m)^3) / (jumlah((x-m)^2))^(3/2), dengan m rerata x.

```
>function kemencengan (x:vector) ...
$m=mean(x);
$return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
$endfunction
>kemencengan(Sbaca), kemencengan(Stulis), kemencengan(Smat)
```

Hasil: 0.19484 (read), -0.47842 (write), 0.28441 (math). Skor read dan math sedikit menjulur ke kanan, sedangkan skor write menjulur ke kiri (rerata 52.775 lebih kecil dari median 54). Boxplot ketiga skor:

```
>aspect(1.75); boxplot(Sbaca _ Stulis _ Smat,["read","write","math"]):
```

<!-- GAMBAR BELUM ADA: boxplot read, write, math (butuh sample.csv) -->

## Latihan 2: Tabel Distribusi Frekuensi, Histogram, dan Kurva Normal (math)

Skor math berkisar dari 33 sampai 75, sehingga dipakai kelas selebar 5 dari 30 sampai 80. Fungsi frekuensi() menghitung banyak data pada setiap kelas [BB, BA).

```
>function frekuensi (x, b) ...
$k=length(b)-1; f=zeros(k);
$loop 1 to k; f[#]=sum((x>=b[#])*(x<b[#+1])); end;
$return f;
$endfunction
>r=30:5:80; v=frekuensi(Smat,r);
>T:=r[1:10]' | r[2:11]' | v' | (v/n*100)'; writetable(T,labc=["BB","BA","Frek","Persen"])
```

Hasil: frekuensi kelas berurutan adalah 1, 10, 35, 34, 38, 33, 26, 12, 9, 2 (jumlah 200), atau 0.5%, 5%, 17.5%, 17%, 19%, 16.5%, 13%, 6%, 4.5%, 1%. Kelas modus adalah 50-55. Rerata dan simpangan baku data berkelompok memakai titik tengah kelas, seperti pada contoh tinggi badan di notebook.

```
>titik=fold(r,[0.5,0.5]); {mk,dk}=meandev(titik,v); mk, dk,
```

Hasil: 53.225 dan 9.4762 (data mentah: 52.645 dan 9.3684, selisihnya kecil). Histogram skor math (tinggi batang sudah berupa kepadatan) beserta kurva normal dengan rerata dan simpangan baku yang sama:

```
>m=mean(Smat); d=dev(Smat);
>plot2d(Smat,distribution=10,style="\/");
>plot2d("qnormal(x,m,d)",add=1,color=red,thickness=3):
```

Bentuk histogram mendekati kurva normal, hanya ekor kanannya sedikit lebih panjang.

![Histogram skor math (kelas lebar 5, dari frekuensi pada tabel) dan kurva normal dengan rerata 52,645 dan simpangan baku 9,3684.](gambar/L2_histogram_math.png)

## Latihan 3: Peluang pada Distribusi Normal

Dengan anggapan skor math berdistribusi normal, peluang skor lebih dari 60 adalah 1 - normaldis(60,m,d). Hasilnya dibandingkan dengan proporsi siswa yang benar-benar mendapat skor lebih dari 60.

```
>print((1-normaldis(60,mean(Smat),dev(Smat)))*100,2,unit=" %")
>print(sum(Smat>60)/n*100,2,unit=" %")
```

Hasil: 21.62 % (model normal) dan 22.00 % (data: 44 dari 200 siswa). Kedua nilai sangat dekat, sehingga pendekatan normal untuk skor math cukup baik.

![Daerah peluang skor math > 60 pada model normal (21,62 %).](gambar/L3_peluang_normal.png)

## Latihan 4: Korelasi dan Regresi Linear

Diagram pencar berpasangan untuk read, write, dan math (kolom 2 sampai 4):

```
>scatterplots(tablecol(M,2:4),hd[2:4]):
>correl(Sbaca,Smat), correl(Stulis,Smat), correl(Sbaca,Stulis)
```

Hasil: 0.66228 (read-math), 0.61745 (write-math), 0.59678 (read-write). Ketiganya korelasi positif yang cukup kuat. Korelasi peringkat read-math juga sekitar 0.66:

```
>rankcorrel(Sbaca,Smat)
```

Regresi linear math = a + b read dengan polyfit(x,y,1), yang mengembalikan [a, b].

```
>p=polyfit(Sbaca,Smat,1)
```

Hasil: [21.0382, 0.605147], yaitu math = 21.0382 + 0.605147 read. Setiap kenaikan 1 poin read menaikkan rata-rata math sekitar 0.605 poin. Koefisien determinasi dan prediksi untuk read = 60:

```
>correl(Sbaca,Smat)^2, evalpoly(60,p)
```

Hasil: R^2 = 0.43861 (sekitar 43.9% keragaman math dijelaskan read) dan prediksi math = 57.347.

```
>plot2d(Sbaca,Smat,>points);
>plot2d("evalpoly(x,p)",color=red,thickness=3,>add):
```

<!-- GAMBAR BELUM ADA: diagram pencar dan garis regresi (butuh sample.csv) -->

## Latihan 5: Uji Hipotesis

(a) Uji t satu sampel. H0: rerata math = 50 melawan H1: rerata math tidak sama dengan 50. Fungsi ttest(rerata, simpangan baku, n, nilai uji) mengembalikan peluang galat jika H0 ditolak.

```
>ttest(mean(Smat),dev(Smat),n,50)
```

Hasil: p = 9.18e-05 (statistik t = 3.9928). Karena p < 0.05, H0 ditolak: rerata skor math (52.645) berbeda nyata dari 50.

(b) Uji t dua sampel: perempuan melawan laki-laki. H0: kedua rerata sama. Indeks siswa dipisah dengan nonzeros(), lalu skor diambil dengan indeks tersebut.

```
>iP=nonzeros(fem==1); iL=nonzeros(fem==0);
>bP=Sbaca[iP]; bL=Sbaca[iL]; wP=Stulis[iP]; wL=Stulis[iL]; mP=Smat[iP]; mL=Smat[iL];
>T=[mean(bP),mean(wP),mean(mP)] _ [mean(bL),mean(wL),mean(mL)]; ...
>writetable(T,labr=["Perempuan","Laki-laki"],labc=["read","write","math"],dc=3)
```

Hasil:

```
            read     write      math
Perempuan 51.734    54.991    52.394
Laki-laki 52.824    50.121    52.945
```

```
>tcomparedata(bP,bL), tcomparedata(wP,wL), tcomparedata(mP,mL)
```

Hasil (p dua sisi): read sekitar 0.46, write sekitar 0.0002-0.0003, math sekitar 0.68. Nilai pasti bergantung pada varian uji t (ragam gabungan: 0.455, 0.000246, 0.680; Welch: 0.457, 0.000341, 0.682), tetapi kesimpulannya sama. Pada taraf 5%, skor read dan math tidak berbeda nyata antara perempuan dan laki-laki, sedangkan skor write perempuan lebih tinggi secara nyata (rerata 54.99 melawan 50.12).

(c) Uji t berpasangan read dan write pada siswa yang sama. Dihitung selisih per siswa, lalu diuji terhadap nilai 0. H0: rerata selisih = 0.

```
>dsel=Sbaca-Stulis; mean(dsel), dev(dsel), ttest(mean(dsel),dev(dsel),n,0)
```

Hasil: rerata selisih -0.545, simpangan baku 8.8867, p = 0.387 (statistik t = -0.8673). H0 tidak ditolak: tidak ada perbedaan nyata antara skor read dan write secara umum.

![Rerata skor read, write, dan math menurut jenis kelamin.](gambar/L5_rerata_jenis_kelamin.png)

## Latihan 6: Uji Chi-Kuadrat Kebebasan Jenis Kelamin dan Honors

Tabel kontingensi dibuat dengan getstatistics() seperti pada notebook (baris = jenis kelamin, kolom = status honors). H0: status honors tidak bergantung pada jenis kelamin.

```
>{u1,u2,Tab}=getstatistics(fem,hon); ...
>writetable(Tab,labr=["Laki-laki","Perempuan"],labc=["NonHon","Honors"])
```

Hasil:

```
          NonHon    Honors
Laki-laki     74        17
Perempuan     77        32
```

```
>tabletest(Tab)
```

Hasil: p = 0.0804. Karena p > 0.05, H0 tidak ditolak: pada taraf 5% belum cukup bukti bahwa status honors bergantung pada jenis kelamin. Tabel frekuensi harapan (semua nilainya lebih dari 5, sehingga uji chi-kuadrat layak dipakai) dan koefisien kontingensi terkoreksi:

```
>writetable(expectedtable(Tab),wc=10,dc=2,labr=["Laki-laki","Perempuan"],labc=["NonHon","Honors"])
>contingency(Tab)
```

Hasil: frekuensi harapan sekitar 68.7, 22.3 (laki-laki) dan 82.3, 26.7 (perempuan); koefisien kontingensi = 0.1735, yaitu keterkaitan yang lemah. Proporsi honors menurut jenis kelamin:

```
>mean(hon[iP]), mean(hon[iL])
```

Hasil: 0.2936 (perempuan) dan 0.1868 (laki-laki). Selisih ini belum nyata secara statistik.

![Banyak siswa menurut jenis kelamin dan status honors.](gambar/L6_kontingensi.png)

## Latihan 7: Selang Kepercayaan Clopper-Pearson untuk Proporsi Honors

Dari 200 siswa ada sum(hon) siswa honors. Selang kepercayaan 95% untuk proporsi honors dihitung dengan clopperpearson(x,n).

```
>sum(hon), sum(hon)/n, clopperpearson(sum(hon),n)
```

Hasil: 49 siswa honors, proporsi 0.245, selang kepercayaan 95% = [0.18708, 0.31064]. Jadi proporsi honors pada populasi diperkirakan antara sekitar 18.7% dan 31.1%.

## Pengecekan Hasil

1. Jumlah frekuensi kelas harus sama dengan n, dan kolom femalexmath harus sama dengan female dikali math.

```
>sum(v), max(abs(M[,6]'-fem*Smat))
```

Hasil: 200 dan 0.

2. Jumlah kolom femalexmath dibagi banyak perempuan harus sama dengan rerata math perempuan.

```
>sum(M[,6]')/sum(fem), mean(mP)
```

Hasil: keduanya 52.3945.

3. Pada regresi, kemiringan sama dengan r * (simpangan baku math) / (simpangan baku read), dan jumlah sisaan (residual) harus nol.

```
>correl(Sbaca,Smat)*dev(Smat)/dev(Sbaca), sum(Smat-evalpoly(Sbaca,p))
```

Hasil: 0.605147 (sama dengan koefisien b) dan hampir 0 (galat pembulatan sekitar 1e-12).

4. Statistik t dua sampel dihitung manual dengan ragam gabungan, lalu dibandingkan dengan hasil tcomparedata().

```
>function thitung (a,b) ...
$n1=cols(a); n2=cols(b);
$sp2=((n1-1)*dev(a)^2+(n2-1)*dev(b)^2)/(n1+n2-2);
$return (mean(a)-mean(b))/sqrt(sp2*(1/n1+1/n2));
$endfunction
>thitung(bP,bL), thitung(wP,wL), thitung(mP,mL)
```

Hasil: -0.74801 (read), 3.73407 (write), -0.41300 (math). Tanda dan besarnya sesuai dengan selisih rerata pada tabel Latihan 5(b), dan nilai p-nya sesuai dengan hasil tcomparedata().

5. Statistik chi-kuadrat dihitung manual: jumlah (O-H)^2/H, lalu p dari sisi atas distribusi chi-kuadrat dengan derajat bebas 1. Hasilnya harus sama dengan tabletest().

```
>Eh=expectedtable(Tab); X2=sum(flatten((Tab-Eh)^2/Eh)); X2, chicdis(X2,1)
```

Hasil: X2 = 3.05619 dan p = 0.0804, sama dengan hasil tabletest(Tab).
