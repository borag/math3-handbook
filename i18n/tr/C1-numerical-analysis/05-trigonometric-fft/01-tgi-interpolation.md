---
title: Periyodik verilerin interpolasyonu
source: content/C1-numerical-analysis/05-trigonometric-fft/01-tgi-interpolation.md
source_hash: "17b20b8d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir hava istasyonu sıcaklığı her 3 saatte bir kaydediyor, yani günde $N = 8$ değeri var. Veriler bir günden ötekine az çok tekrar eder. Saat 10:00'daki sıcaklığı ya da günlük maksimumun zamanını kestirmek için 8 değerden geçen pürüzsüz, periyodik bir fonksiyon istiyoruz. Günü $[0, 2\pi)$ aralığına ölçekleyin ve şunu yazın:
$$ x_j = \frac{2\pi j}{N}, \qquad f_j = f(x_j), \qquad j = 0, \dots, N - 1 . $$ {#eq:tgi-points}
İnterpolasyon polinomunu $e^{ikx} = \cos kx + i \sin kx$ dalgalarının birleşimleri arasında ararız.

## Hangi dalgalar

A2'deki gibi $\omega = \omega_N = e^{2\pi i/N}$ olsun. Noktalarda $e^{ikx_j} = \omega^{jk}$ olur. $\omega^{N} = 1$ olduğundan $e^{ikx}$ ve $e^{i(k + N)x}$ dalgaları $N$ noktanın hepsinde aynı değerleri alır. Yani noktalar yalnızca $N$ farklı dalga görür ve $N$ katsayı doğru sayıdır. En düşük frekanslı $N$ dalgayı, yani $\lvert k \rvert \le N/2$ olanları alırız. Tek $N$ için bunlar tam olarak $N$ dalgadır. Çift $N$ için bir dalga fazladır: $e^{iNx/2}$ ve $e^{-iNx/2}$ noktalarda aynı değeri alır, çünkü orada ikisi de $(-1)^{j}$ değerine eşittir. Bunların ortalamasını, yani $\cos(Nx/2)$ dalgasını tutarız.

Katsayılar örneklerden gelir. Kesin Fourier katsayısı @eq:cip-fourier-coefficient ile verilir: $c_k = \frac{1}{2\pi} \int_0^{2\pi} f(x) e^{-ikx} \, dx$. $N$ noktalı yamuk kuralı, periyodik bir fonksiyon için her noktaya aynı $2\pi/N$ ağırlığını verir ve bu integrali şu toplamla değiştirir:
$$ \tilde{c}_k = \frac{1}{N} \sum_{j = 0}^{N - 1} f_j \, \omega^{-jk} = \frac{F_k}{N}, \qquad F_k = \sum_{j = 0}^{N - 1} f_j \, \omega^{-jk} . $$ {#eq:tgi-coefficients}
$(F_0, \dots, F_{N - 1})$ vektörü, @def:cip-dft içindeki $1/\sqrt{N}$ çarpanı olmadan, $f$'nin [[discrete-fourier-transform|ayrık Fourier dönüşümü]]dür: $F_k = \sqrt{N} X_k$. Go paketimiz de dahil, çoğu program bu ölçeklenmemiş biçimi kullanır. $\tilde{c}_k$ sayılarına ayrık Fourier katsayıları deriz. Bunlar $k$'ye göre periyodiktir, $\tilde{c}_{k + N} = \tilde{c}_k$, dolayısıyla $\tilde{c}_{-k} = \tilde{c}_{N - k}$.

::: proposition prop:tgi-inverse (Ters dönüşüm)
Her $f \in \mathbb{C}^{N}$ vektörü için
$$ f_j = \sum_{k = 0}^{N - 1} \tilde{c}_k \, \omega^{jk} = \frac{1}{N} \sum_{k = 0}^{N - 1} F_k \, \omega^{jk}, \qquad j = 0, \dots, N - 1 . $$ {#eq:tgi-inverse}
Ters dönüşüm de bir ileri dönüşümdür: $f = \frac{1}{N} \overline{G}$, burada $G$, $\overline{F}$ vektörünün dönüşümüdür.
:::

::: proof
@prop:cip-dft-unitary gereğince elemanları $\omega^{jk}/\sqrt{N}$ olan $U$ matrisi üniterdir ve $F = \sqrt{N} \, U^{*} f$ olur. Buradan $f = U U^{*} f = \frac{1}{\sqrt{N}} U F$ bulunur ve bu, @eq:tgi-inverse eşitliğidir. İkinci iddia için $G_j = \sum_k \overline{F_k} \, \omega^{-jk}$ olduğundan $\overline{G_j} = \sum_k F_k \, \omega^{jk} = N f_j$ olur.
:::

::: lean prop:tgi-inverse
:::

Yani ileri dönüşüm için yazılmış bir program, iki eşlenik alma ve $N$'ye bölme ile ters dönüşümü de hesaplar.

## İnterpolasyon polinomu

::: definition def:tgi-interpolant (Trigonometrik interpolasyon polinomu)
$f_0, \dots, f_{N - 1}$, @eq:tgi-points noktalarındaki örnekler olsun. Tek sayı olan $N = 2n + 1$ için **trigonometrik interpolasyon polinomu** (trigonometric interpolant) şudur:
$$ p(x) = \sum_{k = -n}^{n} \tilde{c}_k \, e^{ikx} . $$
Çift $N = 2n$ için şudur:
$$ p(x) = \sum_{k = -n + 1}^{n - 1} \tilde{c}_k \, e^{ikx} + \tilde{c}_n \cos nx . $$ {#eq:tgi-interpolant}
Her iki durumda da $\tilde{c}_k$, @eq:tgi-coefficients ile verilir.
:::

::: lean def:tgi-interpolant
:::

Tanımdaki dalgaların gerdiği uzaya $\mathcal{T}_N$ deriz: tek $N$ için $\lvert k \rvert \le n$ olan $e^{ikx}$ dalgaları, çift $N$ için $\lvert k \rvert < n$ olan $e^{ikx}$ dalgaları ve $\cos nx$. Her iki durumda boyutu $N$'dir.

::: theorem thm:tgi-interpolant (Trigonometrik interpolasyon)
$p$ trigonometrik interpolasyon polinomu $j = 0, \dots, N - 1$ için $p(x_j) = f_j$ koşulunu sağlar ve $\mathcal{T}_N$ içinde bu değerleri alan tek fonksiyondur. Bütün $f_j$ gerçekse her gerçek $x$ için $p(x)$ gerçektir.
:::

::: proof
$x_j$ noktasında $e^{ikx_j} = \omega^{jk}$ olur ve çift $N$ için ayrıca $\cos nx_j = (-1)^{j} = \omega^{jn}$ olur. Tanımdaki toplamda her $k$ indisi, mod $N$ olarak $\{0, \dots, N - 1\}$ içindeki tek bir indisle denktir ve hem $\omega^{jk}$ hem de $\tilde{c}_k$ yalnızca $k$ mod $N$'ye bağlıdır. Böylece @prop:tgi-inverse gereğince $p(x_j) = \sum_{k = 0}^{N - 1} \tilde{c}_k \, \omega^{jk} = f_j$ olur.

$\mathcal{T}_N$ içindeki bir fonksiyonu noktalardaki $N$ değerine götüren dönüşüm, boyutu $N$ olan bir uzaydan $\mathbb{C}^{N}$'ye doğrusaldır. Bu dönüşümün örten olduğunu gösterdik, dolayısıyla birebirdir de ve $\mathcal{T}_N$ içindeki interpolasyon polinomu tektir.

Gerçek $f_j$ için $\overline{\tilde{c}_k} = \frac{1}{N} \sum_j f_j \, \omega^{jk} = \tilde{c}_{-k}$ olur. Bu yüzden $k$ ve $-k$ terimleri eşleniktir ve toplamları gerçektir, $k = 0$ terimi gerçektir ve çift $N$ için $\tilde{c}_n = \frac{1}{N} \sum_j (-1)^{j} f_j$ katsayısı gerçektir.
:::

::: lean thm:tgi-interpolant
:::

Gerçek veriler için $k$ ve $-k$ terim çifti, $a_k = 2 \operatorname{Re} \tilde{c}_k$ ve $b_k = -2 \operatorname{Im} \tilde{c}_k$ olmak üzere $2 \operatorname{Re}(\tilde{c}_k e^{ikx}) = a_k \cos kx + b_k \sin kx$ olur. Böylece $p$ kosinüs ve sinüslerin bir toplamıdır. En yüksek kosinüsün katsayısı $2\tilde{c}_n$ değil $\tilde{c}_n$ olduğu için o kosinüs yarılanmış sayılır.

::: example ex:tgi-four (Dört örnek)
$N = 4$ ve $f = (1, 2, 3, 4)$ alın. Burada $\omega = i$ olur ve @eq:tgi-coefficients ile $F = (10, -2 + 2i, -2, -2 - 2i)$ bulunur. Dolayısıyla $\tilde{c}_0 = \frac{5}{2}$, $\tilde{c}_1 = -\frac{1}{2} + \frac{1}{2} i$, $\tilde{c}_2 = -\frac{1}{2}$ ve $\tilde{c}_{-1} = \tilde{c}_3 = -\frac{1}{2} - \frac{1}{2} i$ olur. O zaman
$$ p(x) = \frac{5}{2} - \cos x - \sin x - \frac{1}{2} \cos 2x . $$
$x = 0, \frac{\pi}{2}, \pi, \frac{3\pi}{2}$ noktalarında $1, 2, 3, 4$ değerlerini alır.
:::

Go'daki `DFT` fonksiyonu, $N$ tane $\omega^{-m}$ kuvvetinin bir tablosuyla @eq:tgi-coefficients ifadesini doğrudan toplamla hesaplar:

```go file=examples/C1/fourier/fourier.go region=dft
n := len(f)
w := make([]complex128, n) // w[m] = exp(-2 pi i m/N)
for m := range w {
    w[m] = cmplx.Rect(1, -2*math.Pi*float64(m)/float64(n))
}
F := make([]complex128, n)
for k := 0; k < n; k++ {
    var s complex128
    for j := 0; j < n; j++ {
        s += f[j] * w[j*k%n]
    }
    F[k] = s
}
return F
```

@fig:tgi-opening içinde $e^{\sin 2x}$ fonksiyonunun örnekleri bu yolla dönüştürülür ve sonra $p$'nin değerleri ince bir ızgara üzerinde hesaplanır. İnterpolasyon polinomu, Bölüm 3'teki aynı noktalardaki polinom interpolasyonundan farklıdır: periyodiktir ve hatası $N$ büyüdükçe hızla azalır. @sec:tgi-aliasing bunun nedenini açıklar.

Bir karşı örnek, en üstteki terimin neden kosinüs olması gerektiğini gösterir. Çift $N = 2n$ için $\cos nx$ yerine $\sin nx$ koyun. Noktalarda $\sin nx_j = \sin \pi j = 0$ olur, dolayısıyla yeni uzayda bütün noktalarda sıfır olan bir fonksiyon vardır ve interpolasyon artık tek değildir. $\cos nx$ yerine $e^{inx}$ koyarsak interpolasyon yine tek olur ama gerçek verilerin interpolasyon polinomu gerçek olmaz: $f = (1, -1, 1, -1)$ için bu fonksiyon $\cos 2x$ değil $e^{2ix}$ olur.

::: pitfall pit:tgi-index-order
Bir FFT programı $F_0, \dots, F_{N - 1}$ değerlerini döndürür ve $k > N/2$ indisli eleman $k - N$ frekansına aittir. $\sum_{k = 0}^{N - 1} \tilde{c}_k e^{ikx}$ toplamını indisleri saklandığı gibi alarak yaparsanız sonuç noktalarda yine $f_j$ değerlerini alır, ama noktaların arasında $N - 1$'e kadar frekanslarla çılgınca salınır. $k > N/2$ için $k$ indisini $k - N$'ye çevirin ve $k = N/2$ noktasındaki kosinüsü yarılayın.
:::

::: check chk:tgi-interpolation
1. $N = 3$ için $(3, 0, 0)$ örneklerinin interpolasyon polinomunu bulun.
2. Çift $N$ için $\tilde{c}_{N/2}$ sayısının $\frac{1}{N} \sum_j (-1)^{j} f_j$ alterne ortalaması olduğunu gösterin.
3. $\mathcal{T}_6$ uzayının boyutu kaçtır ve hangi dalgalar onu gerer?
:::
