---
title: "Sabitleri hesaplamak"
source: content/N11-elliptic-equations/02-sobolev-embeddings/09-esm-computing.md
source_hash: "9c892390"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Radyal bir fonksiyonun oranı

Radyal bir fonksiyon için Sobolev eşitsizliğindeki iki norm, $r$ üzerinden integrallerdir. Yavaş azalan bazıları da içinde olmak üzere birçok fonksiyonu karşılaştırmak istiyoruz. $r = e^s$ değişken değiştirmesi iki bakımdan yardım eder. İntegrantlar doğrunun iki tarafında da üstel olarak azalır. Ayrıca ölçekleme, $u(r) \to u(tr)$, $s$'nin bir kaydırması olur. Demek ki $s$'de eşit adımlı bir kural bütün ölçeklere aynı biçimde davranır.

::: algorithm alg:esm-radial-quotient (Radyal bir fonksiyonun oranı)
Girdi: $u'(r)$ türeviyle birlikte radyal bir $u(r)$ fonksiyonu, $n$ ve $p < n$ sayıları, bir $\frac1m$ adımı ve bir $s_0$ sınırı. Çıktı: $\lVert u \rVert_{L^{p^*}} / \lVert \nabla u \rVert_{L^p}$. $|i| \le m s_0$ olan $r = e^{i/m}$ noktaları üzerinden $r^n |u(r)|^{p^*}$ ve $r^n |u'(r)|^p$'yi toplayın. İki toplamı da $\frac1m$ ile ve birim kürenin $n \omega_n$ alanıyla çarpın ve kökleri alın.
:::

```go file=examples/N11/embeddings/embeddings.go region=quotient
// RadialQuotient returns the norm of u in L^{p*}(R^n) divided by the norm of
// its gradient in L^p(R^n), for 1 <= p < n. It uses r = e^s and the
// trapezoidal rule in s with the step 1/m on [-span, span].
func RadialQuotient(u Radial, n int, p float64, m int, span float64) float64 {
    d := float64(n)
    q := d * p / (d - p)
    steps := int(span) * m
    var top, bottom float64
    for i := -steps; i <= steps; i++ {
        r := math.Exp(float64(i) / float64(m))
        w := math.Pow(r, d) / float64(m) // r^{n-1} dr = r^n ds
        top += w * math.Pow(math.Abs(u.U(r)), q)
        bottom += w * math.Pow(math.Abs(u.DU(r)), p)
    }
    area := d * BallVolume(n) // the area of the unit sphere
    return math.Pow(area*top, 1/q) / math.Pow(area*bottom, 1/p)
}
```

$m = 16$ ve $s_0 = 40$ ile program, $n = 3, 4, 5$ olan ekstremal fonksiyonlar için $0.42726$, $0.31219$ ve $0.25983$ bulur. Bu, noktadan sonra dokuz basamağa kadar @eq:esm-best-constant ile aynıdır. $\mathbb{R}^3$'te başka fonksiyonlar daha azını verir:

| Fonksiyon | Oran | Fonksiyon | Oran |
| --- | --- | --- | --- |
| $(1 + r^2)^{-1/2}$ | $0.42726$ | $(1 + r^{3/2})^{-1}$ | $0.42103$ |
| $(1 + r^2)^{-0.45}$ | $0.42599$ | $(1 + r^3)^{-1}$ | $0.37361$ |
| $(1 + r^2)^{-1}$ | $0.40619$ | $e^{-r}$ | $0.39421$ |
| $(1 + r^2)^{-3}$ | $0.37242$ | $e^{-r^2}$ | $0.35003$ |

Oran duyarlı değildir: öteki yedi fonksiyonun dördü maksimuma $\%10$'dan daha yakındır. Fonksiyon ve ölçeklenmiş kopyaları, $10^{-9}$ farkıyla, aynı sayıyı verir.

## Koridoru olan bir bölgenin sabiti

$p = 2$ için @thm:esm-poincare-wirtinger içindeki en iyi sabit $\lambda^{-1/2}$'dir; burada $\lambda$, ortalaması $0$ olan fonksiyonlar üzerinden $\int |\nabla u|^2 / \int u^2$'nin en küçük değeridir. $U$'nun yerine kenarı $h$ olan kare hücrelerden bir küme, $u$'nun yerine her hücre için tek bir değer koyarız. Enerji, ortak kenarı olan bütün hücre çiftleri üzerinden $(u_a - u_b)^2$ karelerinin toplamıdır. Hiçbir çift sınırı geçmez, dolayısıyla orada hiçbir koşul konmaz.

::: algorithm alg:esm-dumbbell (Hücrelerden oluşan bir bölgenin sabiti)
Girdi: her hücrenin komşularının listesiyle birlikte hücreler. Çıktı: $b$, $a$'nın komşuları üzerinde dolaşmak üzere, $(Lv)_a = h^{-2} \sum_{b \sim a} (v_a - v_b)$'nin en küçük $\lambda > 0$ özdeğeri ve bir özvektör. Hücrelerin $x_1$ koordinatıyla başlayın. Yineleyin: ortalamayı çıkarın, norma bölün ve $w$'nin ortalaması $0$'a eşit olmak üzere $Lw = v$'yi eşlenik gradyanlarla çözün.
:::

```go file=examples/N11/embeddings/embeddings.go region=neumann
// FirstNeumann returns the least eigenvalue > 0 of minus the discrete
// Laplacian on c, and its eigenvector v, by steps of inverse iteration on the
// vectors of mean 0. Then 1/sqrt(lambda) is the constant of
// Poincaré-Wirtinger for p = 2.
func (c Cells) FirstNeumann(steps int) (lambda float64, v []float64) {
    v = append([]float64(nil), c.X...)
    center(v) // subtract the mean, then divide by the norm
    w := make([]float64, len(v))
    for k := 0; k < steps; k++ {
        v = c.solve(v) // the Neumann problem, by conjugate gradients
        center(v)
        c.apply(v, w)
        lambda = dot(v, w)
    }
    return lambda, v
}
```

Genişliği $1$ olan bir koridor için bölge, kenarları $3$ ve $1$ olan bir dikdörtgendir. Kesin değer $\lambda = \frac{\pi^2}{9} = 1.0966$'dır ve $h = \frac{1}{32}$ ile programın hatası $10^{-3}$'ten azdır. $w = \frac12$ genişliği için $h = \frac{1}{32}$, $\frac{1}{64}$ ve $\frac{1}{128}$ iken $\lambda = 0.6501$, $0.6515$ ve $0.6521$ verir. Demek ki sabit yaklaşık $1.24$'tür. @ex:esm-dumbbell örneğinin basit fonksiyonu yalnızca $\lambda \le \frac{4w}{2 + w/3} = 0.923$ sınırını verir. @exr:esm-compute-dumbbell konuyu daha ince koridorlarla sürdürür.

::: check chk:esm-computing
$u(r)$'nin yerine $u(e^{1/m} r)$ konduğunda @alg:esm-radial-quotient içindeki oran, uçlar bir yana, neden değişmez?
:::
