---
title: "Hesaplama"
source: content/N13-harmonic-analysis/05-littlewood-paley/09-hlp-computing.md
source_hash: "e1d78e51"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Örneklenmiş bir fonksiyonun parçaları

Bir program, periyodu $1$ olan bir fonksiyonun $f(\frac in)$, $0 \le i < n = 2^m$, değerlerini bilsin. @eq:hlp-circle-pieces içindeki sembolleri kullanırız.

::: algorithm alg:hlp-pieces (Hızlı Fourier dönüşümüyle parçalar)
Girdi: $0 \le i < n = 2^m$ için $f(\frac in)$ değerleri.

1. Değerlerin, $n$'ye bölünmüş $c_k$ ayrık Fourier dönüşümünü hesaplayın. Ortalama $c_0$'dır.
2. $0 \le j < m$ için $|k| \le \frac n2$ olan $c_k$'leri $\hat\psi(2^{-j} k)$ ile çarpın; burada $c_{-k} = c_{n-k}$'dir.
3. Ters dönüşüm $\Delta_j f(\frac in)$'yi verir.
:::

```go file=examples/N13/pieces/pieces.go region=pieces
FFT(c, false)
mean = real(c[0])
for scale := 1; scale < n; scale *= 2 { // scale = 2^j
    d := make([]complex128, n)
    for k := 1; k < 2*scale && k <= n/2; k++ {
        s := complex(Symbol(float64(k)/float64(scale)), 0)
        d[k], d[n-k] = s*c[k], s*c[n-k]
    }
    FFT(d, true)
    p = append(p, realParts(d))
}
```

@eq:hlp-telescope gereğince $m$ sembolün toplamı $\hat\Phi(2^{1-m} k) - \hat\Phi(2k)$'dir. $1 \le |k| \le \frac n2 = 2^{m-1}$ için bu $1$'dir. Demek ki ortalama ile parçaların toplamı, yuvarlama dışında, tam olarak örneklerdir. Test $n = 2^{14}$ için en çok $10^{-12}$ hata bulur. $m + 1$ dönüşümün maliyeti $O(n \log^2 n)$'dir.

$f$'nin Fourier katsayıları mutlak toplanabilirse $c_k$, asıl katsayıların $k, k \pm n, k \pm 2n, \dots$'deki değerlerinin toplamıdır. $|x|^\gamma$ gibi bir tekil noktası olan bir fonksiyonun katsayılarının büyüklüğü $|k|^{-1-\gamma}$'dır. Demek ki her $c_k$'nin yaklaşık $n^{-1-\gamma}$, $\Delta_j f$'nin de en çok yaklaşık $2^j n^{-1-\gamma}$ hatası vardır. Parçanın büyüklüğüne oranla bu şudur:
$$ \frac{2^j \, n^{-1-\gamma}}{2^{-j\gamma}} = \Big( \frac{2^j}{n} \Big)^{1+\gamma} . $$ {#eq:hlp-aliasing}
Hata son birkaç oktavda büyük, ötekilerde küçüktür.

## Eğimden üs

@thm:hlp-holder gereğince, $0 < \gamma < 1$ için sınırlı bir fonksiyon, $(j, \log_2 \lVert \Delta_j f \rVert_\infty)$ noktaları eğimi $-\gamma$ olan bir doğrunun altında kalırsa $C^{0,\gamma}$'dadır. Bu yüzden bir doğru uydururuz.

::: algorithm alg:hlp-exponent (Hölder üssü)
Girdi: $y_j = \max_i |\Delta_j f(\frac in)|$ sayıları ve bir $a \le j \le b$ aralığı.

1. $(j, \log_2 y_j)$, $a \le j \le b$, noktalarına en küçük karelerle bir doğru uydurun.
2. Üs, eğimin negatifidir. $e_j$ artıkları ve $N$ tane $j$ sayısının $\bar j$ ortalamasıyla standart hatası $\sum e_j^2 \big/ \big( (N - 2) \sum (j - \bar j)^2 \big)$'nin köküdür.
:::

Aralık, periyodun tümünü gören ilk parçaları ve son parçaları (@eq:hlp-aliasing) dışarıda bırakır.

::: example ex:hlp-exponents (Dört üs)
$n = 2^{16}$ nokta ve $3 \le j \le 10$ aralığı ile program şunları bulur:

| Fonksiyon | Üs | Standart hata | Kesin değer |
|---|---|---|---|
| $\lvert \sin \pi x \rvert^{1/2}$ | $0.4984$ | $0.0006$ | $\frac12$ |
| $\lvert \sin \pi x \rvert$ | $1.0005$ | $0.0003$ | $1$ |
| $\operatorname{sgn} \sin 2\pi x$ | $-0.0001$ | $0.0002$ | $0$ |
| $\sum_{j=1}^{15} 2^{-j/2} \cos(2\pi 2^j x)$ | $0.5000$ | $0.0000$ | $\frac12$ |

Son satırda her parça toplamın tek bir terimidir ve uydurma kesindir. Birinci ve sonuncu fonksiyonun üssü aynıdır. Ama birincisi tam sayılar dışında pürüzsüzdür ve sonuncusu için parçalar her noktanın yakınında eşit büyüklüktedir.
:::

Standart hata yalnızca noktaların bir doğruya ne kadar yakın olduğunu ölçer: ilk satırda asıl hata iki standart hatadan büyüktür. $j \le 14$ için aynı uydurma orada $0.4537$ verir, çünkü @eq:hlp-aliasing son parçalar için küçük değildir. Sonlu sayıda örnek, bir fonksiyonun $C^{0,\gamma}$'da olduğunu hiçbir zaman ispatlamaz.

::: check chk:hlp-computing
1. $f$ sabitse örneklerin hangi parçaları $0$'dan farklıdır? $f(\frac in) = (-1)^i$ ise hangileri $0$'dan farklıdır?
2. $\gamma = \frac12$, $n = 2^{16}$ ve $j = 10$ için @eq:hlp-aliasing ne kadar büyüktür?
3. $\lvert \sin \pi x \rvert^{3/2}$ için program $\frac32$'ye yakın bir üs bulur. Fonksiyon $C^{0,3/2}$'de midir?
:::
