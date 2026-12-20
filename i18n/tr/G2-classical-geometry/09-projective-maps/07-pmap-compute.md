---
title: Bilgisayarla projektif dönüşümler
source: content/G2-classical-geometry/09-projective-maps/07-pmap-compute.md
source_hash: "333c8b4e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 8'deki examples/G2/projective paketi, $\mathbb{F}_p$ üzerinde birleştirme ve kesişimleri hesaplar. Bu kısım pakete üç şey ekler: dört noktayı dört noktaya götüren projektif dönüşüm, çapraz oran ve Pascal teoremi için bir test. Her hesap kesindir ve hiçbiri son adıma kadar bölme gerektirmez.

## Dört noktanın dönüşümü

@thm:pmap-frame teoreminin ispatı şu adımları verir. Bir projektif dönüşümün matrisi yalnızca bir çarpan farkıyla belirlidir, bu yüzden program bölme işlemleri yerine determinantları kullanabilir.

::: algorithm alg:pmap-four-points (Dört noktanın projektif dönüşümü)
1. $q_0, q_1, q_2, q_3$ çatısı verilince $d = |q_0\, q_1\, q_2|$ değerini, $a$, $b$, $c$ değerlerini de aynı determinantta $q_3$'ü sırasıyla $q_0$, $q_1$ ya da $q_2$'nin yerine koyarak hesaplayın
2. $d$, $a$, $b$, $c$ değerlerinden biri $0$ ise noktalardan üçünün bir doğru üzerinde olduğunu bildirin
3. $Q$, sütunları $a q_0$, $b q_1$, $c q_2$ olan matris olsun
4. $p_0, \dots, p_3$ çatısını $q_0, \dots, q_3$ çatısına götürmek için $P$ matrisini $p_i$ noktalarından aynı biçimde kurun ve $Q \operatorname{adj}(P)$ matrisini döndürün
:::

Cramer kuralı gereğince $d q_3 = a q_0 + b q_1 + c q_2$ olur. Böylece $Q$, $e_1$, $e_2$, $e_3$ vektörlerini $q_0$, $q_1$, $q_2$ vektörlerinin katlarına, $(1, 1, 1)$ vektörünü de $d q_3$ vektörüne götürür. Ek matris $P \operatorname{adj}(P) = (\det P) I$ eşitliğini sağlar, bu yüzden $\operatorname{adj}(P)$, $P^{-1}$ matrisinin bir katıdır ve ters almayı gerektirmez. Sütunları, $P$'nin satır çiftlerinin vektörel çarpımlarıdır.

```go file=examples/G2/projective/maps.go region=four-points
// FromFrame returns a matrix that maps the standard frame [1:0:0], [0:1:0],
// [0:0:1], [1:1:1] to the points q[0], q[1], q[2], q[3]. It returns false
// when three of the four points are collinear.
func (pl Plane) FromFrame(q [4]Vec) (Mat, bool) {
    // Write q[3] = (a q[0] + b q[1] + c q[2]) / d by Cramer's rule.
    d := pl.Det(Mat{q[0], q[1], q[2]})
    a := pl.Det(Mat{q[3], q[1], q[2]})
    b := pl.Det(Mat{q[0], q[3], q[2]})
    c := pl.Det(Mat{q[0], q[1], q[3]})
    if d == 0 || a == 0 || b == 0 || c == 0 {
        return Mat{}, false
    }
    // The columns are a q[0], b q[1] and c q[2].
    var m Mat
    for i := 0; i < 3; i++ {
        m[i] = [3]int{pl.mod(a * q[0][i]), pl.mod(b * q[1][i]), pl.mod(c * q[2][i])}
    }
    return m, true
}

// FourPoints returns the matrix of the projective map that sends p[i] to
// q[i] for i = 0, 1, 2, 3. It returns false unless both lists are frames.
func (pl Plane) FourPoints(p, q [4]Vec) (Mat, bool) {
    a, okA := pl.FromFrame(p)
    b, okB := pl.FromFrame(q)
    if !okA || !okB {
        return Mat{}, false
    }
    return pl.Mul(b, pl.Adj(a)), true
}
```

Aynı adımlar float64 üzerinde bir fotoğrafı düzeltir. @fig:pmap-opening içindeki resmin programı, zeminin dört köşesini fotoğrafta görünen dört köşeye götürür. Bu dönüşümün tersi fotoğrafın her noktasını zemine geri götürür ve böylece fotoğrafı kare karolu bir plana çevirir. Bunu @exr:pmap-rectify alıştırmasında deneyeceksiniz.

## Çapraz oran

Program, bir doğrunun dört noktası için @def:pmap-cross-ratio tanımındaki $|x\, y|$ determinantlarına doğrunun bir tabanında ihtiyaç duyar. Program bir taban seçmez.

::: algorithm alg:pmap-cross-ratio (Dört noktanın çapraz oranı)
1. bir doğrunun $a$, $b$, $c$, $d$ noktaları verilince $n = a \times b$ vektörünü hesaplayın ve $n_k \ne 0$ olan bir $k$ seçin
2. doğrunun $x$, $y$ noktaları için $|x\, y|$ yerine $(x \times y)_k$ değerini kullanın
3. $(c \times a)_k\, (d \times b)_k$ çarpımı ile $(c \times b)_k\, (d \times a)_k$ çarpımının $p$ modülündeki tersinin çarpımını döndürün
:::

Doğrunun $W$ düzlemindeki $x$ ve $y$ için $x \times y$ vektörü $W$'ye ortogonaldir. Dolayısıyla, tabana bağlı olan sabit bir $m \ne 0$ vektörü için $x \times y = |x\, y|\, m$ olur. $m_k$ çarpanı payda iki, paydada iki kez geçer, bu yüzden sadeleşir.

```go file=examples/G2/projective/maps.go region=cross-ratio
// CrossRatio returns (A, B; C, D) for four points on one line, with A, B, C
// distinct and D different from A. For points x, y of the line, the cross
// product x × y is |x y| n for one fixed vector n, so the coordinate k of the
// cross product with n[k] != 0 gives the determinants up to one factor.
func (pl Plane) CrossRatio(a, b, c, d Vec) int {
    n := pl.Cross(a, b)
    k := 0
    for n[k] == 0 {
        k++
    }
    det := func(x, y Vec) int { return pl.Cross(x, y)[k] }
    num := det(c, a) * det(d, b)
    den := det(c, b) * det(d, a)
    return pl.mod(pl.mod(num) * pl.inv(den))
}
```

## Pascal teoremi

@prop:pmap-conic-parametrization içindeki $[s^2 : st : t^2]$ noktaları, $xz = y^2$ koniğinin $p + 1$ noktasının hepsini verir. Bir altıgenin her kenarı bir vektörel çarpımdır ve karşılıklı kenarların her kesişimi bir vektörel çarpım daha demektir.

```go file=examples/G2/projective/maps.go region=pascal
// Pascal checks Pascal's theorem for the hexagon a[0], ..., a[5]. The side
// i joins a[i] and a[i+1]. It returns true when the three points where
// opposite sides meet are collinear.
func (pl Plane) Pascal(a [6]Vec) bool {
    side := func(i int) Vec { return pl.Cross(a[i], a[(i+1)%6]) }
    x := pl.Cross(side(0), side(3))
    y := pl.Cross(side(1), side(4))
    z := pl.Cross(side(2), side(5))
    return pl.Collinear(x, y, z)
}
```

## Testler

Testler programı bu bölümün teoremleriyle karşılaştırır.

- $p = 2$, $3$ ve $5$ için test, dört noktadan oluşan bütün listeleri dener. @alg:pmap-four-points algoritmasının 2. adımı bir listeyi ancak ve ancak liste bir çatı değilse reddeder. Çatıların sayısı $168$, $5616$ ve $372\,000$'dir; bu, $\mathrm{PGL}_3(\mathbb{F}_p)$'nin mertebesi olan $p^3(p^3 - 1)(p^2 - 1)$ sayısıdır. Her çatı standart çatının görüntüsüdür.
- $p = 101$ için test, $1000$ rastgele çatıyı rastgele çatılara götürür ve görüntüleri kontrol eder.
- $p = 13$ için test, bir doğru üzerinde $2000$ rastgele dörtlü alır. Rastgele bir projektif dönüşümün çapraz oranı koruduğunu ve @thm:pmap-six-values içindeki $x \mapsto 1/x$ ile $x \mapsto 1 - x$ kurallarını kontrol eder. Rastgele bir çatının tam dörtgeninin, @prop:pmap-complete-quadrilateral içindeki gibi, bir harmonik dörtlü verdiğini kontrol eder.
- $p = 7$ ve $11$ için test, Pascal teoremini koniğin farklı noktalarından oluşan her sıralı altıgen üzerinde dener: $20\,160$ ve $665\,280$ altıgen.

::: check chk:pmap-compute
1. $\mathbb{F}_5$ üzerinde @alg:pmap-four-points algoritmasını kullanarak standart çatıyı $[1:1:0]$, $[0:1:1]$, $[1:0:1]$, $[1:1:1]$ noktalarına götürün.
2. $\mathbb{F}_7$ üzerinde, $\mathbf{P}^1$ doğrusu üzerindeki $[0:1]$, $[1:0]$, $[1:1]$, $[3:1]$ noktalarının çapraz oranını hesaplayın.
3. Pascal testi neden $p = 3$ ile yapılamaz? $p = 5$ için kaç altıgen test edilirdi?
:::
