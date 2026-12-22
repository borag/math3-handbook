---
title: Afin dönüşümler bilgisayarla
source: content/G2-classical-geometry/05-affine-geometry/07-afg-compute.md
source_hash: "c0725837"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

examples/G2/affine paketi, düzlemin rasyonel koordinatlı noktalarıyla Go'nun `math/big` paketindeki kesin kesirlerle hesap yapar. Bu yüzden bir noktanın bir doğru üzerinde olup olmadığının testi yuvarlama hatası içermez. Programlar şu vektörel çarpıma dayanır:
$$ (B - A) \times (C - A) = (b_1 - a_1)(c_2 - a_2) - (b_2 - a_2)(c_1 - a_1) . $$
Bu, $ABC$ üçgeninin işaretli alanının iki katıdır. $A$, $B$, $C$ saat yönünün tersine dönüyorsa pozitiftir, bir doğru üzerindeyse sıfırdır.

## Barisentrik koordinatlar

$X - A = \lambda_1 (B - A) + \lambda_2 (C - A)$ olsun. Her iki tarafın $C - A$ ile vektörel çarpımı ve $B - A$'nın her iki tarafla vektörel çarpımı, $v \times v = 0$ olduğu için $\lambda_1$ ve $\lambda_2$ değerlerini verir. Bu, Cramer kuralıdır.

::: algorithm alg:afg-barycentric (Barisentrik koordinatlar)
1. $d \gets (B - A) \times (C - A)$; $d = 0$ ise durun: noktalar bir doğru üzerindedir
2. $\lambda_1 \gets (X - A) \times (C - A) / d$
3. $\lambda_2 \gets (B - A) \times (X - A) / d$
4. $(1 - \lambda_1 - \lambda_2, \ \lambda_1, \ \lambda_2)$ döndürün
:::

```go file=examples/G2/affine/affine.go region=barycentric
// Barycentric returns the barycentric coordinates of x with respect to the
// triangle abc. It fails when a, b and c are collinear.
func Barycentric(x, a, b, c Point) ([3]*big.Rat, error) {
    d := cross(a, b, c)
    if d.Sign() == 0 {
        return [3]*big.Rat{}, errors.New("the three points are collinear")
    }
    l1 := new(big.Rat).Quo(cross(a, x, c), d)
    l2 := new(big.Rat).Quo(cross(a, b, x), d)
    l0 := sub(sub(big.NewRat(1, 1), l1), l2)
    return [3]*big.Rat{l0, l1, l2}, nil
}
```

Burada `cross(a, b, c)`, $(B - A) \times (C - A)$ değeridir. @thm:afg-maps-basis gereğince, paketin `AffineMap` fonksiyonu üç görüntü noktasını $X$'in barisentrik koordinatlarıyla birleştirir ve testler bunu @ex:afg-map-triangle örneğinde kontrol eder.

## Düzlemde dışbükey örtü

Düzlemin sonlu sayıda noktasının dışbükey örtüsü dışbükey bir çokgendir. [Andrew'un monoton zinciri]{.idx} noktaları soldan sağa sıralar ve alt sınırı ile üst sınırı birer geçişte kurar [@andrew1979]. Saat yönünün tersine dolaşılan bir sınır her köşede sola döner. Bu yüzden program, yol sağa dönüş yaptığı ya da hiç dönmediği sürece yolun son noktasını siler.

::: algorithm alg:afg-hull (Monoton zincirle dışbükey örtü)
1. noktaları $x$'e göre, $x$'i eşit olanları $y$'ye göre sıralayın
2. bu sırayla her $Q$ noktası için: yolun sonunda $(V - U) \times (Q - U) \le 0$ olacak biçimde iki $U$, $V$ noktası olduğu sürece $V$'yi silin; sonra $Q$'yu yola ekleyin. Yol alt sınırdır
3. üst sınırı elde etmek için adım 2'yi noktalar ters sırada olacak biçimde yineleyin
4. alt sınırı son noktası olmadan, ardından üst sınırı son noktası olmadan döndürün
:::

```go file=examples/G2/affine/affine.go region=hull
// Hull returns the vertices of the convex hull of the points, counterclockwise
// from the point with the least x (and then the least y). A point inside an
// edge of the hull is not a vertex.
func Hull(pts []Point) []Point {
    p := slices.Clone(pts)
    slices.SortFunc(p, func(a, b Point) int {
        if c := a.X.Cmp(b.X); c != 0 {
            return c
        }
        return a.Y.Cmp(b.Y)
    })
    if len(p) < 3 {
        return p
    }
    lower := chain(p)
    slices.Reverse(p)
    upper := chain(p)
    return append(lower[:len(lower)-1], upper[:len(upper)-1]...)
}

// chain walks through the points in order and keeps a path that turns left
// at each of its inner vertices.
func chain(p []Point) []Point {
    var h []Point
    for _, q := range p {
        for len(h) >= 2 && cross(h[len(h)-2], h[len(h)-1], q).Sign() <= 0 {
            h = h[:len(h)-1]
        }
        h = append(h, q)
    }
    return h
}
```

Her nokta her yola bir kez girer ve en çok bir kez çıkar. Bu yüzden geçişler, $N$ nokta sayısıyla orantılı bir zaman alır, sıralama ise $N \log N$ ile orantılı bir zaman alır. Bir afin dönüşüm dışbükey örtüleri korur. Bir test, @ex:afg-map-triangle örneğindeki dönüşüm altında görüntünün örtüsünün, örtünün görüntüsü olduğunu kontrol eder. @exr:afg-helly-discs alıştırması Helly teoremini rastgele diskler üzerinde test eder.

::: check chk:afg-compute
1. $A = (0, 0)$, $B = (2, 1)$, $C = (1, 3)$ için $(B - A) \times (C - A)$ değerini hesaplayın. Noktalar saat yönünün tersine mi dönüyor?
2. Madde 1'deki üçgen ve $X = (1, 1)$ için @alg:afg-barycentric algoritmasını elle çalıştırın.
3. $(0, 0)$, $(1, 0)$, $(2, 0)$, $(1, 1)$ noktalarından hangilerini @alg:afg-hull döndürür ve hangi sırayla?
:::
