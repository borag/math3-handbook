---
title: "N log N mertebesinde her uzunluk"
source: content/C6-signal-processing/03-discrete-fourier-transform/04-fftp-bluestein.md
source_hash: "9f47db59"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Asal bir uzunluk için @thm:fftp-cooley-tukey teoreminin ayıracak bir şeyi yoktur. Ama bazen uzunluk verilidir: 1009 örnek, bir makinenin tam sayıda turunu içerebilir ve daha uzun bir kayıt sızıntı yapardı. Bluestein 1970'te tek bir satır cebirle bir yol buldu:
$$ 2kn = k^2 + n^2 - (k - n)^2 . $$ {#eq:fftp-square}
Bu, üsteki $kn$ çarpımını bir $k - n$ farkına çevirir ve farklar üzerinden bir toplam, bir evrişimdir.

::: theorem thm:fftp-bluestein (Bluestein) {lean="none: the chirp identity with a circular convolution of length L needs a reindexing of sums modulo L that has no short proof from Mathlib"}
$N \ge 1$ ve $n \in \mathbb{Z}$ için $c[n] = e^{-\pi i n^2/N}$ olsun. $L \ge 2N - 1$ olsun ve $a$ ile $b$, değerleri
$$ a[n] = x[n]\, c[n] \ (0 \le n < N) , \qquad b[n] = \overline{c[n]} \ (0 \le n < N) , \qquad b[L - n] = \overline{c[n]} \ (0 < n < N) $$
ve öbür yerlerde $0$ olan, $L$ uzunluğunda sinyaller olsun. O zaman şu geçerlidir:
$$ X[k] = c[k]\, (a \circledast b)[k] , \qquad 0 \le k < N , $$ {#eq:fftp-bluestein}
burada $\circledast$, $L$ uzunluğundaki [[circular-convolution|dairesel evrişim]]dir. Demek ki herhangi bir $N$ uzunluğundaki bir dönüşüm $N \log N$ mertebesinde işleme mal olur.
:::

::: proof
@eq:fftp-square gereğince $e^{-2\pi i kn/N} = c[k]\, c[n]\, \overline{c[k - n]}$'dir. Dolayısıyla şu geçerlidir:
$$ X[k] = c[k] \sum_{n=0}^{N-1} a[n]\, \overline{c[k - n]} . $$
Burada $k - n$, $-(N-1)$ ile $N - 1$ arasındadır. $L - (N - 1) \ge N$ olduğundan $b$'nin iki parçası örtüşmez. $c[-m] = c[m]$ olduğundan, $\lvert m \rvert \le N - 1$ olan her $m$ için $b$'nin, $m$'nin $L$ modülündeki kalanında aldığı değer $\overline{c[m]}$'dir. Demek ki toplam $(a \circledast b)[k]$'dir.

Maliyet için $L$ olarak 2'nin $L \ge 2N - 1$ olan en küçük kuvvetini alın. O zaman $L < 4N$'dir. @thm:tgi-convolution gereğince evrişim $L$ uzunluğunda üç dönüşüm ve $L$ çarpma gerektirir; $a$ ile $c[k]$ çarpanları $2N$ çarpma daha gerektirir.
:::

$c$ sinyali bir [cıvıltı]{.idx}dır: frekansı zamanla büyür. $N$ uzunluğunda bir evrişim yetecek biçimde, $N$ adımdan sonra yinelenir mi? Şu geçerlidir:
$$ c[n + N] = e^{-\pi i (n^2 + 2nN + N^2)/N} = (-1)^N c[n] . $$
$N$ çift sayıysa cıvıltının periyodu $N$'dir ve @eq:fftp-bluestein, $L = N$ ve $b = \overline{c}$ ile de geçerlidir. $N$ tek sayıysa periyodu yalnızca $2N$'dir. $N$ uzunluğunda bir evrişim, dönüşümden daha kolay değildir. Yöntemin özü, $L \ge 2N - 1$ koşulunun 2'nin bir kuvvetini seçmemize izin vermesidir.

::: algorithm alg:fftp-bluestein (Bluestein algoritması)
Girdi: herhangi bir $N \ge 1$ ile $x[0], \dots, x[N-1]$.

1. $L \leftarrow$ 2'nin $L \ge 2N - 1$ olan en küçük kuvveti
2. $n = 0, \dots, N - 1$ için: $c[n] \leftarrow e^{-2\pi i s/(2N)}$; burada $s$, $n^2$'nin $2N$ modülündeki kalanıdır
3. $L$ uzunluğundaki $a$ ve $b$'yi @thm:fftp-bluestein teoremindeki gibi doldurun
4. $A, B \leftarrow$ $a$ ve $b$'nin 2 tabanıyla dönüşümleri
5. $y \leftarrow$ $A[k] B[k]$'nin ters dönüşümü
6. $k = 0, \dots, N - 1$ için $X[k] = c[k]\, y[k]$'yi döndürün
:::

```go file=examples/C6/fft/fft.go region=bluestein
N := len(x)
L := PowerOfTwo(2*N - 1)
c := make([]complex128, N)
a, b := make([]complex128, L), make([]complex128, L)
for n := range c {
    c[n] = root(n*n, 2*N)
    a[n] = x[n] * c[n]
    b[n] = cmplx.Conj(c[n])
    b[(L-n)%L] = b[n]
}
X := CircularConvolve(a, b)[:N]
for k := range X {
    X[k] *= c[k]
}
return X
```

Buna **Bluestein algoritması** (Bluestein's algorithm) denir. $N = 1009$ için $L = 2048$ ile çalışır. $B$ dönüşümü saklanırsa her biri $\frac L2 \log_2 L = 11\,264$ çarpma yapan iki dönüşüm, sonra $AB$ için $2048$ ve cıvıltı için $2018$ çarpma vardır. Toplam, tanımın $1\,018\,081$'ine karşı $26\,594$'tür. Burada, 2 uzunluğundaki bir dönüşümde $\pm 1$ ile çarpma sayılmaz. @eq:fftp-cost sayımının kuralıyla toplam $135\,138$'dir.

::: figure fig:fftp-costs {fig=c6-fftp-costs width=1}
Düşey ekseni logaritmik olmak üzere, $N = 2, \dots, 200$ uzunlukları için karmaşık çarpmalar. Noktalar: karışık tabanlı dönüşüm, @eq:fftp-cost. Kesikli eğri: tanım, $N^2$; noktalar ona asal uzunluklarda ve 6 ile 8'de ulaşır, 4'te onu aşar. Düz çizgi: $B$ saklanarak ve her dönüşüm için $\frac L2 \log_2 L$ çarpmayla Bluestein algoritması. $L$'nin iki katına çıktığı yerlerde sıçrar. 199 asalı için 39 601 yerine 5518 çarpma gerektirir.
:::

::: example ex:fftp-length-five (5 uzunluğu)
$x = (0, 1, 2, 3, 4)$ olsun. $0, 1, 4, 9, 16$ karelerinin 10 modülündeki kalanları $0, 1, 4, 9, 6$'dır, dolayısıyla cıvıltı şudur:
$$ c = \big( 1,\ e^{-\pi i/5},\ e^{-4\pi i/5},\ e^{-9\pi i/5},\ e^{-6\pi i/5} \big) . $$
$L = 16 \ge 9$ alıyoruz. $b$ sinyalinde $0, \dots, 4$ yerlerinde $\overline{c[0]}, \dots, \overline{c[4]}$, sonra yedi sıfır, $12, \dots, 15$ yerlerinde de $\overline{c[4]}, \dots, \overline{c[1]}$ vardır. $k = 1$ için evrişim şudur:
$$ (a \circledast b)[1] = a[0]\, \overline{c[1]} + a[1]\, \overline{c[0]} + a[2]\, \overline{c[1]} + a[3]\, \overline{c[2]} + a[4]\, \overline{c[3]} , $$
burada birinci terim $b[1]$'i, üçüncüsü $b[15]$'i kullanır. $c[1]$ ile çarpılınca bu $X[1] = -2.5 + 3.4410\, i$ olur. Tanım aynı sayıyı, $-\frac52 + \frac52 \cot(\frac\pi5)\, i$'yi verir. 5 uzunluğunda hiçbir dönüşüm gerekmedi.
:::

::: pitfall pit:fftp-chirp-angle (Cıvıltının açısı)
$N = 10^6$ için $\frac{\pi n^2}{N}$ sayısı yaklaşık $3 \cdot 10^6$'ya kadar büyür. O zaman yuvarlama hatası $3 \cdot 10^6\, u$ büyüklüğündedir ve hepsi açıya geçer. Bu yüzden, 2. adımdaki gibi, önce $n^2$'yi tam sayılarla $2N$ modülünde indirgeyin. $N$ modülünde indirgemeyin: bu, $\lfloor n^2/N \rfloor$ tek sayı olduğunda $c[n]$'nin işaretini değiştirir.
:::

Asal uzunluklar için, Rader'in iki yıl önce bulduğu ikinci bir yol vardır. Kutuları bir ilkel kökün, yani kuvvetleri $N$ modülünde $0$ dışındaki bütün sınıfları veren bir sayının kuvvetlerine göre sıralar. O da bir evrişimle biter (@exr:fftp-rader).

::: check chk:fftp-bluestein
1. Algoritma $N = 500$ için hangi $L$'yi, $N = 520$ için hangisini alır?
2. $N = 3$ için cıvıltıyı yazın. $c[3] = c[0]$ mıdır?
3. Bunu yapmakta serbest olduğunuzda, bir kaydı neden yine de $2^t$ uzunluğuna doldurursunuz?
:::
