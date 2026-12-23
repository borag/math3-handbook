---
title: "Jeodezikleri hesaplamak"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/09-rgeo-computing.md
source_hash: "b75b187c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Jeodezikler için bir program iki problem çözer. Birincisinde bir nokta ve bir hız vektörü verilir ve jeodeziği izlersiniz. İkincisinde iki nokta verilir ve birinden öbürüne götüren hız vektörünü ararsınız. Paket `examples/G8/geodesics`'tir.

## Akış

::: algorithm alg:rgeo-flow (Jeodezik akış)
Girdi: bir $g$ metriği, bir $x$ noktası, bir $v$ vektörü, bir $t$ zamanı ve bir $n$ adım sayısı.

1. @alg:lcc-christoffel algoritmasının Christoffel sembolleriyle $a(x, v)^k = -\Gamma^k_{ij}(x) \, v^i v^j$ olsun.
2. Uzunluğu $h = t/n$ olan her adımda Runge-Kutta kuralını $\dot{x} = v$, $\dot{v} = a(x, v)$ sistemine, yani @eq:rgeo-geodesic-field sistemine uygulayın.
3. $n$ adımdan sonra $x$'i ve $v$'yi döndürün. $t = 1$ için nokta $\exp_x(v)$'dir.
:::

```go file=examples/G8/geodesics/geodesics.go region=flow
// acceleration returns the second derivative of the coordinates of a geodesic: a^k = -G^k_ij v^i v^j.
func acceleration(g Metric, x, v []float64) []float64 {
    a := make([]float64, len(x))
    for k, Gk := range connection.Christoffel(g, x) {
        for i := range Gk {
            for j := range Gk[i] {
                a[k] -= Gk[i][j] * v[i] * v[j]
            }
        }
    }
    return a
}

// Flow follows the geodesic with the point x and the velocity v at the time 0. It returns the point and the
// velocity at the time t, by n steps of order 4.
func Flow(g Metric, x, v []float64, t float64, n int) ([]float64, []float64) {
    h := t / float64(n)
    for range n {
        a1 := acceleration(g, x, v)
        v2 := plus(v, h/2, a1)
        a2 := acceleration(g, plus(x, h/2, v), v2)
        v3 := plus(v, h/2, a2)
        a3 := acceleration(g, plus(x, h/2, v2), v3)
        v4 := plus(v, h, a3)
        a4 := acceleration(g, plus(x, h, v3), v4)
        x = plus(x, h/6, plus(plus(v, 2, v2), 1, plus(v4, 2, v3)))
        v = plus(v, h/6, plus(plus(a1, 2, a2), 1, plus(a4, 2, a3)))
    }
    return x, v
}
```

Üç test bu bölümün olgularını kullanır.

- Küre üzerinde kesin jeodezik bir büyük çemberdir. $3$ anında ona uzaklık, $100$ adımla $1.9 \cdot 10^{-8}$, $200$ adımla $1.2 \cdot 10^{-9}$'dur. Adımı yarıya indirdiğinizde hata yaklaşık $16$'da birine iner.
- Üç farklı ekseni olan elipsoit üzerinde hız sabittir. Bir jeodezik için hız $0$ anında $0.747155051797$'dir ve $10$ anında aynı on iki basamağı taşır.
- @fig:rgeo-clairaut içindeki simit üzerinde, @prop:rgeo-killing-clairaut içindeki $f(r)^2 \, \theta'$ sayısı $10^{-9}$'un altında bir hatayla sabit kalır. $c = 1.5$ ve $c = 2.5$ için eksene en küçük uzaklık, en çok $10^{-3}$ hatayla, $c$'dir.

## Atış

$p$ ve $q$ aynı haritanın noktaları olsun. $\exp_p(v) = q$ denklemi, $v$'nin $n$ bileşeni için $n$ denklemli bir sistemdir. Atış yöntemi bunu Newton adımlarıyla çözer.

::: algorithm alg:rgeo-shooting (Atış)
Girdi: bir $g$ metriği, $p$ ve $q$ noktaları ve bir ilk $v$ vektörü.

1. $y = \exp_p(v)$'yi @alg:rgeo-flow ile hesaplayın. $|q - y|$ küçükse durun.
2. $\exp_p$'nin $v$'deki $D$ türevini $\exp_p(v \pm \varepsilon e_j)$ noktalarından hesaplayın.
3. $D w = q - y$'yi çözün. $\exp_p(v + w)$, $q$'ya $y$'den daha yakın olana kadar $w$'yi yarıya indirin. Bunun için dörtten çok yarılama gerekiyorsa vazgeçin.
4. $v$'nin yerine $v + w$ koyun ve adım 1'e gidin.
:::

```go file=examples/G8/geodesics/geodesics.go region=shooting
// Shoot looks for a vector v at p with exp_p(v) = q, by Newton steps that start from the vector v. A step is halved
// until it brings the end point closer to q. Shoot stops when the distance |exp_p(v) - q| in the coordinates is at
// most tol. It returns the last vector and these distances, one for each step.
func Shoot(g Metric, p, q, v []float64, n, steps int, tol float64) ([]float64, []float64) {
    miss := func(v []float64) []float64 { y, _ := Flow(g, p, v, 1, n); return plus(q, -1, y) }
    m := miss(v)
    misses := []float64{norm(m)}
    for len(misses) <= steps && norm(m) > tol {
        w, s := solve(derivative(miss, v), m), 1.0
        next := miss(plus(v, s, w))
        for !(norm(next) < norm(m)) {
            if s /= 2; s < 0.05 {
                return v, misses
            }
            next = miss(plus(v, s, w))
        }
        v, m = plus(v, s, w), next
        misses = append(misses, norm(m))
    }
    return v, misses
}
```

@fig:rgeo-shooting elipsoit üzerinde bir örnek gösteriyor. İlk vektör, koordinatlarda $q - p$'dir. Uç noktaların $q$'ya uzaklıkları şunlardır:

| Adım | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Iska | $4.4 \cdot 10^{-1}$ | $1.1 \cdot 10^{-1}$ | $1.5 \cdot 10^{-2}$ | $2.4 \cdot 10^{-4}$ | $5.2 \cdot 10^{-8}$ | $< 10^{-14}$ |

Adım 2'den itibaren doğru basamakların sayısı her adımda yaklaşık iki katına çıkar.

::: figure fig:rgeo-shooting {fig=g8-rgeo-shooting width=1.0}
Yarı eksenleri $2$, $1.5$ ve $1$ olan elipsoit üzerinde, $(\varphi, \theta)$ koordinatlarında $p = (1.2, 0.2)$'den $q = (1.9, 1.7)$'ye atış. (a) $0$, $1$ ve $2$ numaralı adımların (gri) ve son adımın jeodezikleri. Sonuncusu $2$ numaralı adımın eğrisini neredeyse örter. (b) Koordinatlarda aynı eğriler. Son vektör $v = (-0.2002, 1.8988)$'dir ve jeodeziğin uzunluğu $2.7215$'tir.
:::

Yarı düzlem bir testtir, çünkü uzaklığı @eq:rmet-half-space-distance verir. Program $(0, 1)$'den $(1, 1)$'e $0.9624236501$ uzunluğunu bulur. Kesin değer olan $\operatorname{arcosh} \frac32$'nin on basamağı aynıdır.

::: pitfall pit:rgeo-shooting
Atış, $p$'den $q$'ya bir jeodezik bulur, her zaman bir en kısa jeodezik değil. Hangisini bulacağını ilk vektör belirler. @fig:rgeo-shooting içindeki elipsoit üzerinde program, aynı noktanın $(1.9, 1.7 - 2\pi)$ koordinatlarına giden bir jeodezik de arar. Bulduğu jeodezik yüzeyin öbür tarafından dolaşır ve uzunluğu $7.3499$'dur. Noktaların uzaklığı $\operatorname{inj}(p)$'den küçükse en kısa eğriyi, $|v| < \operatorname{inj}(p)$ olan vektör verir (@thm:rgeo-locally-shortest). $\exp_p$'nin türevinin tersinir olmadığı bir vektörde 3\. adım başarısız olabilir. Bölüm 5 bu vektörleri inceler.
:::

::: check chk:rgeo-computing
1. Elipsoit üzerindeki test neden $(\dot{x}^1, \dot{x}^2)$'nin Öklid uzunluğunu değil de $|\gamma'|$'yü kullanır?
2. $n$ boyutta, adım yarıya indirilmezse, program @alg:rgeo-shooting algoritmasının bir adımında kaç kez bir jeodezik izler?
3. $\mathbb{R}^n$'de $x^i$ koordinatlarıyla atış ne yapar?
:::
