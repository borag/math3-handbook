---
title: "Karşılaştırmaları hesaplamak"
source: content/G8-riemannian-geometry/09-comparison-theorems/09-rtop-computing.md
source_hash: "ca9e125a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teoremleri, eğriliği sabit olmayan bir elipsoit üzerinde test ediyoruz. Bir menteşe için aynı noktadan çıkan iki jeodeziğe, yani bir başlangıç değer problemine, ve uçlarının uzaklığına, yani bir sınır değer problemine ihtiyacımız var. İkincisini atışla çözüyoruz.

::: algorithm alg:rtop-hinge (Bir yüzey üzerinde bir menteşe)
Girdi: $\mathbb{R}^3$'te bir $F = 0$ yüzeyi, bir $p$ noktası, bir $u$ yönü, $a$, $b$ kenarları, $\alpha$ açısı ve bir $h$ adımı.

1. $p$'den $u$ ve $\cos\alpha \, u + \sin\alpha \, Ju$ yönlerinde çıkan jeodezikleri $a$ ve $b$ süreleri boyunca, en çok $h$ olan adımlarla, $4$ mertebeli bir yöntemle izleyin. Burada $Ju$, $u$'nun çeyrek tur döndürülmüş hâlidir. Uçlar $x$ ve $y$'dir.
2. $x$'ten $y$'ye kirişin $v$ yönüyle ve $t$ uzunluğuyla başlayın.
3. $x$'ten $v$ yönünde çıkan jeodeziği $t$ süresi boyunca, $j'' + Kj = 0$, $j(0) = 0$, $j'(0) = 1$'in $j$ çözümüyle birlikte izleyin. @prop:jac-dexp gereğince $v$'nin $\beta$ açısıyla döndürülmesi, ucu, $O(\beta^2)$ farkıyla, yana doğru $\beta j(t)$ hareket ettirir. $t$'yi ve $v$'yi Newton yöntemiyle düzeltin ve uç $y$ olana kadar bu adımı tekrarlayın.
:::

```go file=examples/G8/comparison/hinge.go region=hinge

// Shoot looks for a geodesic from x to y by Newton's method, from the unit vector v at x and the length t.
func (s Surface) Shoot(x, y, v [3]float64, t, h float64) (float64, [3]float64, bool) {
    for range 30 {
        q := s.flow(x, v, t, h)
        d := add(y, -1, q.x)
        along, across := dot(d, q.v), dot(d, s.turn(q.x, q.v))/q.j
        if math.Abs(along)+math.Abs(across) < 1e-11 {
            return t, v, dot(d, d) < 1e-10
        }
        a := max(-0.5, min(0.5, across))
        v = s.tangent(x, add(add([3]float64{}, math.Cos(a), v), math.Sin(a), s.turn(x, v)))
        t = max(t/2, t+max(-0.5, min(0.5, along)))
    }
    return 0, v, false
}

// Hinge returns the ends x and y of the hinge at p with the sides a, b and the angle g, and the length d of a geodesic
// from x to y. The first side has the direction u.
func (s Surface) Hinge(p, u [3]float64, a, b, g, h float64) (x, y [3]float64, d float64, ok bool) {
    u = s.tangent(p, u)
    w := add(add([3]float64{}, math.Cos(g), u), math.Sin(g), s.turn(p, u))
    x, y = s.flow(p, u, a, h).x, s.flow(p, w, b, h).x
    c := add(y, -1, x)
    d, _, ok = s.Shoot(x, y, s.tangent(x, c), math.Sqrt(dot(c, c)), h)
    return x, y, d, ok
}
```

Atış, $x$'ten $y$'ye bir jeodezik bulur, ama bu bir en kısa jeodezik midir? Yarı eksenleri $1$, $1.2$, $1.5$ olan elipsoit üzerinde en büyük eğrilik $1.5625$'tir, dolayısıyla @thm:rtop-klingenberg gereğince injektiflik yarıçapı en az $\frac{\pi}{1.25} = 2.5133$'tür. $a + b < 2.5133$ ise $d(x, y) < 2.5133$'tür. $x$'ten çıkan ve $2.5133$'ten kısa olan bir jeodezik ise ucuna giden biricik en kısa jeodeziktir.

::: example ex:rtop-ellipsoid (Bir elipsoit üzerinde bir menteşe)
$K(p) = 0.44812$ olan $p = (0.7821, 0.5127, 0.6804)$ noktasını ve kenarları $1$, $1$ ve açısı $60°$ olan, birinci kenarı $\operatorname{grad} z$ yönünde başlayan menteşeyi alın. İkinci kenar, dışarıdan bakıldığında, onun solundadır. $h = 0.01$ ile program @fig:rtop-toponogov içindeki üçgeni bulur. Tablo onu en küçük ve en büyük eğriliğin modelleriyle karşılaştırır. Her satırda doğru değer iki modelin arasındadır. En küçük eğrilik için bu, Toponogov teoremidir. En büyük eğrilik için @cor:rtop-ball sonucudur ve açılar @lem:rtop-equivalent ile çıkar.

| | $k = 0.30864$ | elipsoit | $k = 1.5625$ |
| --- | --- | --- | --- |
| menteşenin uç uzaklığı | $0.96071$ | $0.92143$ | $0.79102$ |
| üçgenin $p$'deki açısı | $57.37°$ | $60°$ | $70.04°$ |
| $x$'teki açı | $65.07°$ | $69.60°$ | $77.54°$ |
| $y$'deki açı | $65.07°$ | $68.15°$ | $77.54°$ |
:::

::: check chk:rtop-computing
1. Adım 3'te, $a + b < 2.5133$ için neden $j(t) \ne 0$'dır?
2. Tablodaki model üçgenlerin kenarları gerçek üçgeninkilerle aynıdır. Açılarının ikisi neden eşittir?
3. Elipsoit üzerinde uzun kenarlı bir menteşe alın. Adım 3'te ne ters gidebilir?
:::
