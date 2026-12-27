---
title: "Sabitin hesaplanması"
source: content/T3-analytic-number-theory/10-large-sieve/09-anls-computing.md
source_hash: "cb6b81a8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Verilen noktalar ve $N$ için @eq:anls-ls içindeki en iyi $\Delta$ sabitini hesaplayabiliriz. Teorem bundan ne kadar uzaktır?

## Bir matris

@lem:anls-duality gereğince $\Delta$, $\sum_n \big|\sum_r b_r e(n\alpha_r)\big|^2$'nin $\sum |b_r|^2 = 1$ küresi üzerindeki en büyük değeridir. $n$ üzerinden toplam, ortadaki frekansı $c = M + \frac{N + 1}2$ olan bir geometrik seridir:
$$ \sum_{n = M + 1}^{M + N} e(n\theta) = e(c\theta) \, \frac{\sin \pi N\theta}{\sin \pi\theta} . $$
$e(c(\alpha_r - \alpha_s))$ çarpanı, $b'_r = b_r e(c\alpha_r)$ sayısını $b_r$ yerine koyarsak ortadan kalkar ve $|b'_r| = |b_r|$ olur. Demek ki $\Delta$, $M$'ye bağlı değildir ve şu gerçek simetrik matrisin en büyük özdeğeridir:
$$ K = (k_{rs}) , \qquad k_{rr} = N , \quad k_{rs} = \frac{\sin \pi N(\alpha_r - \alpha_s)}{\sin \pi(\alpha_r - \alpha_s)} \quad (r \ne s) . $$ {#eq:anls-kernel}
Bunun formu bir kareler toplamıdır, dolayısıyla hiçbir özdeğer negatif değildir.

::: algorithm alg:anls-best-constant (Verilen noktalar için en iyi sabit)
**Girdi:** $\alpha_1, \dots, \alpha_R$ noktaları, $N$ uzunluğu ve adım sayısı.

1. @eq:anls-kernel ile verilen $K$ matrisini hesaplayın.
2. $\mathbb R^R$'de $Kx \ne 0$ olan bir $x$ vektörüyle başlayın.
3. Her adımda $y = Kx$'i ve $\rho = \frac{x \cdot y}{x \cdot x}$ oranını hesaplayın. $x$'in yerine $\frac y{\lVert y \rVert_2}$ koyun; burada $\lVert y \rVert_2 = \sqrt{y \cdot y}$'dir.

**Çıktı:** son $\rho$ oranı.
:::

```go file=examples/T3/largesieve/constant.go region=power
// Power returns the quotient x·Kx / x·x after the given number of steps x -> Kx, for a symmetric matrix K.
func Power(K [][]float64, steps int) float64 {
    x := make([]float64, len(K))
    for r := range x {
        x[r] = 1 + 1/float64(r+2)
    }
    quotient := 0.0
    for range steps {
        y := make([]float64, len(K))
        xy := 0.0
        for r, row := range K {
            for s, k := range row {
                y[r] += k * x[s]
            }
            xy += x[r] * y[r]
        }
        quotient = xy / Energy(x)
        size := math.Sqrt(Energy(y))
        for r := range y {
            x[r] = y[r] / size
        }
    }
    return quotient
}
```

Her $\rho$ oranı, formun bir vektördeki bir değeridir, dolayısıyla her adımdan sonra $\rho \le \Delta$'dır (@prop:rayleigh-quotient-extremum). İlk vektörün en büyük özdeğerin uzayında bir bileşeni varsa $\rho$, $\Delta$'ya yakınsar. Yukarıdan bir sınır için izi kullanırız. $K^j$'nin özdeğerleri $K$'nin özdeğerlerinin kuvvetleridir ve hiçbiri negatif değildir, dolayısıyla
$$ \Delta \le \big(\operatorname{tr} K^j\big)^{1/j} \le R^{1/j} \Delta . $$ {#eq:anls-trace}
$j = 2^{16}$ için matrisin karesini 16 kez almamız gerekir ve $R \le 128$ için $R^{1/j} < 1.0001$'dir. İki sınır, tablonun bütün basamaklarında uyuşur. Bu basamaklar kayan noktalı sayılarla hesaplanmıştır, ispatlanmamıştır. Son iki sütundaki sınırlar ispatlanmıştır.

| $Q$ | $N$ | Nokta | En iyi sabit | $N + \frac1\delta - 1$ | $N + Q^2$ |
| --- | --- | --- | --- | --- | --- |
| 10 | 50 | 32 | 81.39 | 139 | 150 |
| 10 | 100 | 32 | 137.05 | 189 | 200 |
| 10 | 200 | 32 | 228.54 | 289 | 300 |
| 20 | 200 | 128 | 352.58 | 579 | 600 |

Teorem burada en çok 2 çarpanıyla sapar. Yalnız en küçük uzaklığı kullanır, oysa @fig:anls-farey içindeki komşuların çoğu birbirinden daha uzaktır. @fig:anls-constant, 200'e kadar bütün $N$'leri gösterir. $N = 1$ için en iyi sabit, noktaların sayısı olan 32'dir.

::: figure fig:anls-constant {fig=t3-anls-constant width=0.85}
Paydaları en çok 10 olan kesirler. Düz çizgi: $N \le 200$ için en iyi sabit. Kesikli: $N + \frac1\delta - 1 = N + 89$. Noktalı: $N + Q^2 = N + 100$. Çizgi ve nokta: @prop:anls-weak önermesinden $\pi N + 90$.
:::

## Eleğin sınırı

İkinci program @thm:anls-sieve teoremindeki en iyi $Q$'yu bulur. $L$'yi bütün $Q$'lar için bir kerede hesaplar.

::: algorithm alg:anls-sieve-bound (Eleğin sınırı)
**Girdi:** $N$ uzunluğu, bir $Q$ üst sınırı ve $p \le Q$ asalları için $\nu(p)$ sayıları.

1. $1 \le q \le Q$ için $h(q) = 1$ koyun.
2. Her $p \le Q$ asalı ve $p$'nin her $q \le Q$ katı için $h(q)$'yu $\frac{\nu(p)}{p - \nu(p)}$ ile, $p^2 \mid q$ ise 0 ile çarpın.
3. Her $q$ için $L(q) = h(1) + \dots + h(q)$'yu hesaplayın.

**Çıktı:** $1 \le q \le Q$ için $\frac{N + q^2}{L(q)}$'nun en küçük değeri ve bu $q$.
:::

İş miktarı, Eratosthenes kalburundaki gibi $O(Q \log\log Q)$'dur. Program `examples/T3/largesieve/sieve.go` dosyasıdır ve @sec:anls-sieve kısmındaki tablonun ikinci sütunu ondan gelir. Bir test, 100 rastgele sınıf kümesi için sınırı gerçekteki sayıyla karşılaştırır. Sayı hiçbir zaman sınırın üstünde değildir.

::: check chk:anls-computing
1. $N = 4$ ve $0, \frac12$ noktaları için $K$'yi hesaplayın. Hangi $\Delta$'yı elde edersiniz?
2. $K$'nin izi neden $RN$'dir ve @eq:anls-trace, $j = 1$ için hangi sınırı verir?
:::
