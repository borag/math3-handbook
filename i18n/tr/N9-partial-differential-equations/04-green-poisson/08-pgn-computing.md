---
title: "Çekirdeklerle hesap"
source: content/N9-partial-differential-equations/04-green-poisson/08-pgn-computing.md
source_hash: "bfaa5a99"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Küre üzerinde Poisson integrali

$\mathbb{R}^3$'te, Bölüm 3'ün ortalamalarındaki gibi, $t$ yüksekliğini ve eksen çevresindeki $\phi$ açısını kullanıyoruz. Yükseklikler, derecesi en çok $2m - 1$ olan polinomlar için kesin olan bir Gauss-Legendre kuralının düğümleridir. Açılar eşit aralıklıdır. Açılıştakiler gibi, $0$ yüksekliğinde sıçrayan veriler için $[0, 1]$ üzerinde böyle bir kural, $[-1, 0]$ üzerinde de böyle bir kural kullanırız.

::: algorithm alg:pgn-poisson-sphere ($\mathbb{R}^3$'ün birim yuvarında Poisson integrali)
Girdi: birim küre üzerinde bir $g$ fonksiyonu, $|x| < 1$ olan bir $x$ noktası ve bir $m$ sayısı. Çıktı: çözümün $x$'teki yaklaşık bir değeri.

1. $[0, 1]$ üzerindeki Gauss-Legendre kuralının $m$ tane $h_i$ düğümünü ve $w_i$ ağırlıklarını bulun. Ağırlıkların toplamı $1$'dir.
2. Her düğüm için, iki $t = \pm h_i$ yüksekliği için ve $0 \le j < 2m$ olan $\phi_j = \frac{\pi (j + 1/2)}{m}$ açıları için $y$, $(\sqrt{1 - t^2} \cos\phi_j, \sqrt{1 - t^2} \sin\phi_j, t)$ noktası olsun. Toplama $w_i \, g(y) \, \frac{1 - |x|^2}{|x - y|^3}$ ekleyin.
3. Toplamı $4m$'ye bölün.
:::

```go file=examples/N9/green/green.go region=poisson

// Poisson returns Poisson's integral of g over the unit sphere at the point
// x with |x| < 1. It uses m heights in each half of the sphere and 2m angles.
func Poisson(g func(Point) float64, x Point, m int) float64 {
    heights, weights := gauss(m)
    top := 1 - dist2(x, Point{})
    sum := 0.0
    for i, h := range heights {
        for _, t := range []float64{h, -h} {
            s := math.Sqrt(1 - t*t)
            for j := range 2 * m {
                a := math.Pi * (float64(j) + 0.5) / float64(m)
                y := Point{s * math.Cos(a), s * math.Sin(a), t}
                d := dist2(x, y)
                sum += weights[i] * g(y) * top / (d * math.Sqrt(d))
            }
        }
    }
    return sum / float64(4*m)
}

```

@eq:pgn-hemisphere bir testtir. $\frac12$ yüksekliğinde kesin değer $0.8291796$'dır. $0.95$ yüksekliğinde $0.9891$'dir. Program şunları bulur:

| $m$ | Yükseklik $0.5$ | Hata | Yükseklik $0.95$ | Hata |
| --- | --- | --- | --- | --- |
| $4$ | $0.8275043$ | $1.7 \cdot 10^{-3}$ | $0.2185$ | $7.7 \cdot 10^{-1}$ |
| $8$ | $0.8291785$ | $1.1 \cdot 10^{-6}$ | $0.4216$ | $5.7 \cdot 10^{-1}$ |
| $16$ | $0.8291796$ | $3.2 \cdot 10^{-13}$ | $0.7194$ | $2.7 \cdot 10^{-1}$ |
| $32$ | $0.8291796$ | $< 10^{-14}$ | $0.9463$ | $4.3 \cdot 10^{-2}$ |

::: pitfall pit:pgn-near-boundary (Küreye yakınken)
$x$ küreye yakın olduğunda çekirdek, genişliği yaklaşık $1 - |x|$ olan dar bir tepedir. Noktaları birbirinden bundan daha uzak olan bir kural tepeyi görmez. $g = 1$ ile yapılan bir test kusuru gösterir, çünkü sonuç $1$ olmalıdır. Küreye yakın bir nokta için $u(x) = g(x_0) + \int K(x, y) (g(y) - g(x_0)) \, dS(y)$'yi, $x_0$ kürenin en yakın noktası olmak üzere hesaplayın. O zaman tepe, @thm:pgn-poisson-ball teoreminin ispatının 4. adımındaki gibi, küçük bir sayıyla çarpılır.
:::

## Bölgenin dışındaki yükler

Başka bölgeler için elimizde bir çekirdek yoktur, ama görüntüler yöntemini taklit edebiliriz. Dışarıya çok sayıda yük yerleştirir ve büyüklüklerini, potansiyel sınırdaki verilere uyacak biçimde seçeriz. Bu, temel çözümler yöntemidir [@fairweather1998].

::: algorithm alg:pgn-charges (Bölgenin dışındaki yükler)
Girdi: sınırlı bir $U \subset \mathbb{R}^3$ bölgesi, $\partial U$ üzerinde bir $g$ fonksiyonu ve $k < p$ sayıları. Çıktı: $U$ üzerinde harmonik olan ve $\partial U$ üzerinde $g$'ye yakın olan bir fonksiyon.

1. $\bar U$'yu çevreleyen bir yüzey üzerinde $k$ tane $s_1, \dots, s_k$ noktası, $\partial U$ üzerinde $p$ tane $x_1, \dots, x_p$ noktası seçin.
2. $\sum_{j} q_j \Phi(x_i - s_j) - g(x_i)$ hatalarının karelerinin $i = 1, \dots, p$ üzerinden toplamını en küçük yapan $q_1, \dots, q_k$ yüklerini bulun.
3. $v(x) = \sum_j q_j \Phi(x - s_j)$'yi döndürün. $\partial U$'nun başka birçok noktasında en büyük $|v - g|$ hatasını hesaplayın.
:::

```go file=examples/N9/green/green.go region=charges

// Fit returns the charges q at the points sources for which the sum of the
// squares of the errors sum_j q[j] Phi(x, sources[j]) - g(x) over the
// points x is smallest.
func Fit(g func(Point) float64, points, sources []Point) []float64 {
    a := make([][]float64, len(points)) // the last column is g
    for i, x := range points {
        a[i] = make([]float64, len(sources)+1)
        for j, y := range sources {
            a[i][j] = Phi(x, y)
        }
        a[i][len(sources)] = g(x)
    }
    return leastSquares(a)
}

// Potential returns the potential at x of the charges q at sources.
func Potential(q []float64, sources []Point, x Point) float64 {
    sum := 0.0
    for j, y := range sources {
        sum += q[j] * Phi(x, y)
    }
    return sum
}

// MaxError returns the largest |u - g| over the points, where u is the
// potential of the charges.
func MaxError(g func(Point) float64, q []float64, sources, points []Point) float64 {
    worst := 0.0
    for _, x := range points {
        worst = math.Max(worst, math.Abs(Potential(q, sources, x)-g(x)))
    }
    return worst
}

```

`leastSquares` fonksiyonu problemi yansımalarla çözer. Matrisin sütunları neredeyse bağımlıdır ve normal denklemler basamakların yarısını kaybettirirdi.

Sonuç ne kadar iyidir? $v$ fonksiyonu $U$ üzerinde kesin olarak harmoniktir ve sınıra kadar pürüzsüzdür. Hatanın hepsi sınırdadır. $u$ çözümse @cor:plp-uniqueness gereğince şu geçerlidir:
$$ \max_{\bar U} |v - u| = \max_{\partial U} |v - g| . $$ {#eq:pgn-error-bound}
Demek ki adım 3 bütün bölgedeki hatayı sınırlar ve $u$'yu bilmemiz gerekmez. $U$'nun içinde bir ızgara kullanan bir yöntemin böyle basit bir sınırı yoktur. Kesin konuşursak program maksimumu sonlu bir nokta kümesi üzerinden alır, dolayısıyla bu sınırı yalnızca yaklaşık olarak bulur.

::: example ex:pgn-ellipsoid-green (Bir elipsoidin Green fonksiyonu)
$U$, merkezi $0$ ve yarı eksenleri $1$, $0.8$ ve $0.6$ olan elipsoit olsun. Dışbükey olduğundan @thm:pgn-regular gereğince bir Green fonksiyonu vardır. $a = (0.3, 0, 0)$ için, sınırdaki değerleri $\Phi(y - a)$ olan $h_a$ fonksiyonu gerekir. $1.7$ katına büyütülmüş elipsoidin üzerine $k$ yük, $\partial U$ üzerine de $4k$ nokta koyuyoruz. O zaman $G(a, b) = \Phi(b - a) - h_a(b)$'dir. Aynısını $b = (-0.2, 0.3, 0.1)$ için yapıyoruz.

| $k$ | $G(a, b)$ | $G(b, a)$ | $\partial U$ üzerindeki hata, $a$ için | $b$ için |
| --- | --- | --- | --- | --- |
| $50$ | $0.03992743$ | $0.03992109$ | $4.5 \cdot 10^{-3}$ | $3.2 \cdot 10^{-3}$ |
| $100$ | $0.03992668$ | $0.03992678$ | $9.7 \cdot 10^{-4}$ | $2.2 \cdot 10^{-3}$ |
| $200$ | $0.03992628$ | $0.03992628$ | $1.4 \cdot 10^{-4}$ | $6.2 \cdot 10^{-4}$ |

İki değer iki farklı denklem sisteminden gelir. @prop:pgn-symmetry önermesindeki simetrinin öngördüğü gibi, giderek daha çok basamakta uyuşurlar. Sınır olmadan potansiyel $\Phi(b - a) = 0.1345$'tir. Soğuk yüzey bunun $\%70$'ini alıp götürür. İçeride hata, sınırdakinden çok daha küçüktür, çünkü sınırdaki hatalar iki işareti de taşır ve ortalamaları küçüktür.
:::

Yükler nerede olmalıdır? Yuvar ve bir $a$ kutbu için cevap görüntü noktasıdır ve bir yük yeterlidir. Yüklerin bulunduğu yüzey o görüntü noktasını kuşatıyorsa hiçbir yük dağılımı, küçük $q_j$ sayılarıyla $\Phi(y - a)$ verilerine yaklaşamaz. Yüklerin potansiyeli yüzeye kadar harmoniktir, $h_a$ ise değildir. Veriler bütün uzay üzerinde bir harmonik fonksiyona genişliyorsa daha büyük bir yüzey daha iyidir (@exr:pgn-ellipsoid-square).

::: check chk:pgn-computing
1. Kural, $g = 1$ ile bir $x$ noktasında $0.23$ veriyor. Ne sonuç çıkarırsınız?
2. @alg:pgn-charges algoritmasında neden hiçbir yük $\bar U$'da olmamalıdır?
3. $\partial U$ üzerindeki en büyük hata $2 \cdot 10^{-6}$'dır. Merkezdeki hata hakkında ne biliyorsunuz?
:::
