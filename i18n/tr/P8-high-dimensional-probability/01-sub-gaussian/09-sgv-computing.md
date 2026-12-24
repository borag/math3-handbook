---
title: Hesaplama
source: content/P8-high-dimensional-probability/01-sub-gaussian/09-sgv-computing.md
source_hash: "51c9044b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Madenî para toplamları için kesin kuyruğu hesaplayabilir ve karşılaştırabiliriz. `examples/P8/tails` paketi kesin kuyrukları, bu bölümün sınırlarını ve sonlu dağılımların normlarını içerir.

## Logaritmalarla kuyruklar

600 tura gelmesinin olasılığı $\binom{1000}{600}\,2^{-1000}$ sayısıdır. Binom katsayısı yaklaşık $10^{290}$'dır, yani en büyük kayan noktalı sayıya yakındır ve 2000 atış için taşar. Bu yüzden program her terimin logaritmasını hesaplar. Terimleri toplamak için en büyüğünü dışarı alır:
$$ \log\sum_j e^{l_j} = L + \log\sum_j e^{l_j - L} , \qquad L = \max_j l_j . $$ {#eq:sgv-logsumexp}
O zaman toplamın her terimi en çok 1'dir ve bir terim 1'e eşittir.

::: algorithm alg:sgv-binomial-tail (Bir binom kuyruğunun logaritması)
```go file=examples/P8/tails/tails.go region=logtail
// logSumExp returns log(sum of exp(l_j)) without overflow or underflow.
func logSumExp(l []float64) float64 {
    top := math.Inf(-1)
    for _, v := range l {
        top = math.Max(top, v)
    }
    if math.IsInf(top, -1) {
        return top
    }
    s := 0.0
    for _, v := range l {
        s += math.Exp(v - top)
    }
    return top + math.Log(s)
}

// logBinomial returns log P(S = k) for S with the law Bin(n, p), 0 < p < 1.
func logBinomial(n, k int, p float64) float64 {
    a, _ := math.Lgamma(float64(n + 1))
    b, _ := math.Lgamma(float64(k + 1))
    c, _ := math.Lgamma(float64(n - k + 1))
    return a - b - c + float64(k)*math.Log(p) + float64(n-k)*math.Log1p(-p)
}

// LogBinomialTail returns log P(S >= k) for S with the law Bin(n, p).
func LogBinomialTail(n, k int, p float64) float64 {
    if k <= 0 {
        return 0
    }
    var l []float64
    for j := k; j <= n; j++ {
        l = append(l, logBinomial(n, j, p))
    }
    return logSumExp(l)
}
```
:::

Test, 600 tura için bulunan sonucu kesin tam sayıların bir toplamıyla karşılaştırır. Poisson kuyruğu aynı fonksiyonu kullanır ve serbestlik derecesi çift olan ki-kare dağılımının kuyruğu sonlu bir Poisson toplamıdır.

| dağılım ve olay | kesin | Bennett | Bernstein | Hoeffding |
| --- | --- | --- | --- | --- |
| 1000 hilesiz para, en az 600 tura | $1.4 \cdot 10^{-10}$ | $6.9 \cdot 10^{-9}$ | $7.2 \cdot 10^{-9}$ | $2.1 \cdot 10^{-9}$ |
| 600 zar, en az 140 kez altı | $1.7 \cdot 10^{-5}$ | $2.0 \cdot 10^{-4}$ | $2.1 \cdot 10^{-4}$ | $4.8 \cdot 10^{-3}$ |
| beklenen değeri 100 olan Poisson, en az 150 | $1.9 \cdot 10^{-6}$ | $2.0 \cdot 10^{-5}$ | $2.2 \cdot 10^{-5}$ | yok |

Hoeffding eşitsizliği paralar için en iyisi, zarlar için en kötüsüdür.

## İkiye bölme ile bir norm

Sonlu sayıda nokta üzerindeki bir dağılım için $F(s) = \mathbb{E}\exp(X^2/s^2)$ sonlu bir toplamdır ve $s$'ye göre azalır. $m$, $|X|$'in en büyük değeriyse $F(2m) \le e^{1/4} < 2$ olur ve program $(0, 2m]$ aralığıyla başlar.

::: algorithm alg:sgv-psi2 (Sonlu bir dağılımın ikiye bölme ile bulunan normu)
```go file=examples/P8/tails/tails.go region=psi2
// Psi2 returns the psi_2 norm of the law with the probability p[i] at x[i].
// It keeps lo below the norm and hi at or above it, and halves the interval.
func Psi2(x, p []float64) float64 {
    return orlicz(x, p, func(u float64) float64 { return u * u })
}

// Psi1 returns the psi_1 norm of the same law.
func Psi1(x, p []float64) float64 {
    return orlicz(x, p, func(u float64) float64 { return u })
}

// orlicz returns the least s with E exp(e(|X|/s)) <= 2.
func orlicz(x, p []float64, e func(float64) float64) float64 {
    m := 0.0
    for i := range x {
        if p[i] > 0 {
            m = math.Max(m, math.Abs(x[i]))
        }
    }
    if m == 0 {
        return 0
    }
    lo, hi := 0.0, 2*m // exp(e(1/2)) <= exp(1/2) < 2, so hi is large enough
    for range 60 {
        s := (lo + hi) / 2
        mean := 0.0
        for i := range x {
            if p[i] > 0 {
                mean += p[i] * math.Exp(e(math.Abs(x[i])/s))
            }
        }
        if mean <= 2 {
            hi = s
        } else {
            lo = s
        }
    }
    return hi
}
```
:::

Küçük $s$ için üstel fonksiyon taşarak sonsuz olur. Bunun bir zararı yoktur: sonsuz, 2'den büyüktür. Üç noktalı dağılım için sonuç @eq:sgv-three-points ile uyuşur. Yoğunluğu olan bir dağılımın yerine birçok nokta üzerindeki bir dağılım konabilir: 2000 nokta, $0.7727$ normunu verir; bu, $[-1, 1]$ üzerindeki düzgün dağılımın normudur.

::: check chk:sgv-computing
1. Program neden $1 - \mathbb{P}(H \le 599)$ değerini kayan noktalı sayılarla hesaplamaz?
2. Her birini $\frac{1}{3}$ olasılıkla almak üzere $-1, 0, 1$ değerlerini alan bir değişkenin $\lVert \cdot \rVert_{\psi_2}$ normunu elle bulun.
:::
