---
title: Entropi toplamını hesaplamak
source: content/P8-high-dimensional-probability/10-chaining/09-chn-computing.md
source_hash: "6b7163db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir küme için kesin örtme sayılarını bulmak zordur. Açgözlü bir seçim, tek bir çalıştırmada bütün yarıçaplar için iyi ağlar verir: her zaman kendinden önceki noktalara en uzak olan noktayı ekleyin.

::: algorithm alg:chn-dudley (Açgözlü ağlarla entropi toplamı)
1. girdi: $t_1, \ldots, t_V$ noktaları ve bir $d$ uzaklığı
2. $j = 1$, $c_1 = t_1$, $Q = 0$ ve $\rho_1 = \max_i d(t_i, c_1)$ olsun
3. $\rho_j > 0$ olduğu sürece:
4. | $c_{j+1}$, $\{c_1, \ldots, c_j\}$ kümesine uzaklığı en büyük olan bir $t_i$ noktası olsun
5. | $\rho_{j+1} = \max_i \min_{l \le j+1} d(t_i, c_l)$ olsun
6. | $(\rho_j - \rho_{j+1}) \sqrt{\log(j+1)}$ sayısını $Q$'ya ekleyin ve $1$ sayısını $j$'ye ekleyin
7. $Q$'yu döndürün
:::

::: proposition prop:chn-greedy (Açgözlü ağlar her yarıçapta iyidir) {lean="none: Mathlib has no greedy nets"}
$T = \{t_1, \ldots, t_V\}$ olsun. $G(\varepsilon)$, $\rho_j < \varepsilon$ koşulunu sağlayan en küçük $j$ olsun. O zaman $N(T, d, \varepsilon) \le G(\varepsilon) \le N(T, d, \varepsilon/2)$ olur. Dolayısıyla $Q = \int_0^\infty \sqrt{\log G(\varepsilon)} \, d\varepsilon$ sayısı, $T$'nin entropi integrali $I$ olmak üzere $I \le Q \le 2I$ eşitsizliklerini sağlar.
:::

::: proof
İlk $j = G(\varepsilon)$ merkez, yarıçapı $\varepsilon$ olan bir ağ oluşturur, çünkü $\rho_j < \varepsilon$ olur. $j \ge 2$ için, $2 \le i \le j$ olan her $c_i$ merkezinin kendinden önceki merkezlere uzaklığı $\rho_{i-1} \ge \rho_{j-1} \ge \varepsilon$ idi. Dolayısıyla @prop:rmn-packing gereğince $G(\varepsilon) \le P(T, d, \varepsilon) \le N(T, d, \varepsilon/2)$ olur. $\sqrt{\log N(T, d, \varepsilon/2)}$ fonksiyonunun integrali $2I$'dır. $\rho_{j+1} < \varepsilon \le \rho_j$ için $G(\varepsilon) = j + 1$ olur ve bu, $Q$ için formülü verir.
:::

$X_t = \langle g, t \rangle$ için buradan $w(T) \le 4 \sqrt2 \, I \le 4 \sqrt 2 \, Q$ elde edilir. Merkezler kümesine uzaklıklar bir listede tutulur, bu yüzden maliyet en çok yaklaşık $V^2$ uzaklık hesabıdır.

```go file=examples/P8/chaining/chaining.go region=nets

// Nets lists the points in the greedy order, which starts at points[0] and
// then always takes a point with the largest distance from the points before
// it. The number radii[j] is the largest distance of a point from the first
// j+1 points of the order, and the last radius is 0.
func Nets(points [][]float64) (order []int, radii []float64) {
    near := make([]float64, len(points))
    for i := range near {
        near[i] = math.Inf(1)
    }
    next := 0
    for {
        order = append(order, next)
        near[next] = 0
        c := points[next]
        for i, p := range points {
            near[i] = min(near[i], Dist(p, c))
            if near[i] > near[next] {
                next = i
            }
        }
        radii = append(radii, near[next])
        if near[next] == 0 {
            return order, radii
        }
    }
}
```

@alg:gcp-width aynı kümenin genişliğini örneklemlerden kestirir. Tablo, $\mathbb{R}^n$ içindeki $200$ standart Gauss noktası ve $g$'nin $10\,000$ örneklemi içindir.

| $n$ | Entropi toplamı $Q$ | Sınır $4 \sqrt 2 \, Q$ | $w(T)$ kestirimi |
|---|---|---|---|
| $2$ | $5.58$ | $31.6$ | $3.38$ |
| $5$ | $8.53$ | $48.2$ | $5.64$ |
| $20$ | $18.15$ | $102.7$ | $12.46$ |

Üç durumun hepsinde $w(T)$, $Q/2$ ile $Q$ arasındadır.

::: check chk:chn-computing
1. @alg:chn-dudley algoritmasını doğru üzerindeki $0, 1, 3$ noktaları için $c_1 = 0$ alarak elle çalıştırın.
2. Bütün noktalar $2$ ile çarpılırsa $Q$ nasıl değişir? Peki $w(T)$ nasıl değişir?
:::
