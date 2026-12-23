---
title: "Taşımayı hesaplamak"
source: content/G8-riemannian-geometry/02-levi-civita-connection/09-lcc-computing.md
source_hash: "b79c6cc8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Taşıma için bir programın iki parçaya gereksinimi vardır: formülle verilen bir metriğin Christoffel sembolleri ve @eq:lcc-parallel-equation doğrusal denklemi için bir yöntem. Paket `examples/G8/connection`'dır.

## Christoffel sembolleri

Semboller $g_{ij}$'nin birinci türevlerini gerektirir. $\varepsilon_i \varepsilon_j = 0$ olan bir $a + \sum_i a_i \varepsilon_i$ dual sayısı bir değeri ve onun bütün kısmi türevlerini taşır. Dual sayıların çarpımı çarpım kuralıdır ve bir $h$ fonksiyonu $h(a) + h'(a) \sum_i a_i \varepsilon_i$ ile etki eder. $g_{ij}$'nin formülünü $x^i + \varepsilon_i$'de hesaplarsanız sonuç, yuvarlama dışında hatasız olarak, $g_{ij}(x)$'i ve bütün $\partial_l g_{ij}(x)$'leri içerir.

::: algorithm alg:lcc-christoffel (Bir metriğin Christoffel sembolleri)
Girdi: dual sayılar üzerinde bir $g$ metriği ve bir $x$ noktası.

1. $h = g(x^1 + \varepsilon_1, \dots, x^n + \varepsilon_n)$'yi hesaplayın.
2. $h$'nin değerlerinin matrisinin $(g^{kl})$ tersini hesaplayın.
3. $\partial_l g_{ij}$'yi $h$'den okuyarak @eq:lcc-christoffel içindeki toplamları döndürün.
:::

```go file=examples/G8/connection/connection.go region=christoffel
// Christoffel returns the symbols G[k][i][j] of the Levi-Civita connection of the metric g at the point x.
func Christoffel(g Metric, x []float64) [][][]float64 {
    n := len(x)
    at := make([]Dual, n)
    for i, v := range x {
        at[i] = Var(v, i)
    }
    h := g(at) // h[i][j].D[l] is the derivative of g_ij in the direction l
    inv := inverse(h)
    G := make([][][]float64, n)
    for k := range G {
        G[k] = make([][]float64, n)
        for i := range G[k] {
            G[k][i] = make([]float64, n)
            for j := range G[k][i] {
                for l := range n {
                    G[k][i][j] += inv[k][l] * (h[j][l].D[i] + h[i][l].D[j] - h[i][j].D[l]) / 2
                }
            }
        }
    }
    return G
}
```

## Runge-Kutta adımları

::: algorithm alg:lcc-transport (Bir eğri boyunca taşıma)
Girdi: bir $g$ metriği, bir $c$ eğrisi, $c(a)$'da bir $v$ vektörü ve bir $n$ adım sayısı.

1. @eq:lcc-along-chart içindeki gibi $F(t, v)^k = -\Gamma^k_{ij}(c(t)) \, \dot{c}^i(t) \, v^j$ olsun.
2. Uzunluğu $h = (b - a)/n$ olan her adımda $F$'yi Runge ve Kutta kuralıyla dört kez hesaplayın ve ağırlıklı ortalamanın $h$ ile çarpımını $v$'ye ekleyin.
3. $n$ adımdan sonra $v$'yi döndürün.
:::

Paketin `Transport` fonksiyonu bunu yapar. Eğrinin tamamından sonraki hata yaklaşık olarak bir sabit çarpı $h^4$'tür. $60^\circ$'deki çember bir testtir, çünkü kesin sonuç $-v$'dir. @fig:lcc-error içindeki resim $4$'ten $256$'ya kadar adım sayıları için hatayı gösterir. Adım yarıya indirildiğinde hata $16.0$'a bölünür.

::: figure fig:lcc-error {fig=g8-lcc-error width=0.8}
Küre üzerinde $60^\circ$'deki çemberin bir turu için programın hatası; $n$ adım sayısına karşı, iki logaritmik ölçekte. Hata $n = 4$ için $9.9 \cdot 10^{-3}$, $n = 256$ için $5.9 \cdot 10^{-10}$'dur. Doğrunun eğimi $-4$'tür.
:::

## İki test

Yönlendirilmiş bir yüzey üzerinde, basit bir bölgenin pozitif yönlendirilmiş sınırının çevresinde taşıma, her vektörü, $2\pi$'nin katları farkıyla, $\int K \, dA$ kadar döndürür (@thm:lgb-holonomy). Küre üzerinde bu, @eq:lcc-latitude-angle eşitliğidir. @fig:lcc-transport içindeki elipsoit üzerinde $(\varphi, \theta) = (1.2 + r \cos t, \, 0.5 + r \sin t)$ eğrilerini alın. Program açıyı $300$ adımlı taşımayla, $K$'nin disk üzerindeki integralini ise ayrı bir toplamla hesaplar.

| $r$ | Taşımayla açı | $K$'nin integrali |
| --- | --- | --- |
| 0.1 | 0.040584 | 0.040584 |
| 0.4 | 0.656210 | 0.656210 |
| 0.5 | 1.016184 | 1.016184 |

Paralel bir vektörün bileşenleri, vektör uzunluğunu koruduğunda bile değişir. Bu yüzden uzunluğu $\sum_i (v^i)^2$ ile değil, $g_{ij} v^i v^j$ ile test edin.

::: check chk:lcc-computing
1. $\varepsilon^2 = 0$ ile $\sin(x + \varepsilon)$ ve $1/(x + \varepsilon)$'u hesaplayın.
2. $16$ adımla hata $3.9 \cdot 10^{-5}$'tir. $160$ adımla yaklaşık ne kadardır?
:::
