---
title: Involütif distribüsyonlar
source: content/G4-manifolds/11-frobenius/02-frb-involutive.md
source_hash: "3d27a715"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yatay düzlemlerin çatısı $\partial/\partial x$, $\partial/\partial y$ alanlarıdır ve bu iki alanın parantezi $0$'dır. $\ker(dz - y \, dx)$ düzlemlerinin çatısı, @eq:frb-contact-frame içindeki $X$, $Y$ alanlarıdır. @eq:vff-bracket-coordinates gereğince $[X, Y] = DY \, X - DX \, Y = -\partial/\partial z$ olur, çünkü $Y$ sabittir ve $X$, $Y$ boyunca $\partial/\partial z$ kadar büyür. Parantez düzlemlerin dışına doğru yönelir. Bu kısım, engelin bu olduğunu gösterir.

## İntegral manifoldları

::: definition def:frb-integral-manifold (İntegral manifoldu)
$\mathcal{D}$, $M$ üzerinde bir distribüsyon olsun. $\mathcal{D}$'nin **integral manifoldu** (integral manifold), her $p \in S$ için $T_pS = \mathcal{D}_p$ olan daldırılmış bir $S \subseteq M$ altmanifoldudur (@def:sie-immersed-submanifold).
:::

::: lean def:frb-integral-manifold
:::

Burada $T_pS$, $S$'nin teğet uzayının içerme dönüşümünün diferansiyeli altındaki görüntüsüdür. $z = c$ düzlemleri $\ker dz$'nin integral manifoldlarıdır ve $0$ merkezli küreler $p^\perp$ düzlemlerinin integral manifoldlarıdır. Bir doğru alanı için, bir yerel çatının integral eğrilerinin görüntüleri integral manifoldlarıdır.

::: definition def:frb-integrable (İntegrallenebilir distribüsyon)
$M$ üzerinde bir $\mathcal{D}$ distribüsyonuna, $M$'nin her noktası $\mathcal{D}$'nin bir integral manifoldu üzerinde bulunuyorsa **integrallenebilir distribüsyon** (integrable distribution) denir.
:::

::: lean def:frb-integrable
:::

::: definition def:frb-involutive (İnvolütif distribüsyon)
$M$ üzerinde bir $\mathcal{D}$ distribüsyonuna, her açık $U$ kümesi için ve $U$ üzerinde $\mathcal{D}$ içinde yer alan her $X$, $Y$ alanı için $[X, Y]$ parantezi de $U$ üzerinde $\mathcal{D}$ içinde yer alıyorsa **involütif** (involutive) denir.
:::

::: lean def:frb-involutive
:::

Her noktanın yakınında bir $X_1, \dots, X_k$ yerel çatısını test etmek yeter. $\mathcal{D}$ içindeki her alan, noktanın yakınında $\sum_i f^i X_i$ biçimindedir. @thm:vff-bracket-jacobi teoreminin 3. maddesi gereğince
$$ [f X_i, g X_j] = fg \, [X_i, X_j] + f \, (X_i g) \, X_j - g \, (X_j f) \, X_i , $$
olur ve son iki terim $\mathcal{D}$ içindedir. Demek ki her $[X_i, X_j]$ parantezi $\mathcal{D}$ içindeyse $\mathcal{D}$ involütiftir. $\ker(dz - y \, dx)$ düzlemleri için $-\partial/\partial z$ parantezi $\mathcal{D}$ içinde değildir, bu yüzden bu düzlemler involütif değildir. $p^\perp$ düzlemleri için dönme alanlarının parantezleri, @eq:vff-rotation-brackets gereğince dönme alanlarıdır, bu yüzden involütiftirler.

::: theorem thm:frb-integrable-involutive (İntegrallenebilir olan involütiftir) {lean="none: this library has distributions, integral manifolds and involutive distributions, but not this result"}
Her integrallenebilir distribüsyon involütiftir.
:::

::: proof
$X$ ve $Y$, $U$ üzerinde $\mathcal{D}$ içinde olsun, $p \in U$ olsun ve $S$, $p$ noktasından geçen, içerme dönüşümü $\iota$ olan bir integral manifoldu olsun. Rank teoremi (@thm:sie-rank-theorem) gereğince $S$'nin $p$ noktasında bir $(V, (s^i))$ haritası ve $M$'nin $p$ noktasında bir $(W, (x^i))$ haritası vardır ve bu haritalarda $\iota(s^1, \dots, s^k) = (s^1, \dots, s^k, 0, \dots, 0)$ olur. Bunları, $\iota(V) \subseteq U \cap W$ olacak şekilde küçültün.

$\iota(V)$ üzerinde $X$ alanı $S$'ye teğettir, bu yüzden $X^{k+1}, \dots, X^n$ bileşenleri orada $0$'dır. Dolayısıyla $\tilde{X} = \sum_{i \le k} X^i(s, 0) \, \partial/\partial s^i$, $V$ üzerinde $d\iota(\tilde{X}) = X \circ \iota$ olan pürüzsüz bir alandır. Yani $\tilde{X}$, $X$ ile $\iota$-ilişkilidir ve aynı biçimde bir $\tilde{Y}$ alanı da $Y$ ile $\iota$-ilişkilidir. @thm:vff-bracket-jacobi teoreminin 4. maddesi gereğince $[\tilde{X}, \tilde{Y}]$, $[X, Y]$ ile $\iota$-ilişkilidir. Böylece $[X, Y]_p = d\iota_p\big( [\tilde{X}, \tilde{Y}]_p \big) \in T_pS = \mathcal{D}_p$ olur.
:::

Demek ki $\ker(dz - y \, dx)$ düzlemlerinin hiçbir noktadan geçen integral manifoldu yoktur. @sec:frb-plane-fields kısmı bunu elle ispatlamıştı. @fig:frb-bracket-gap, iki durumu @prop:vff-bracket-gap önermesindeki dört akışın oluşturduğu boşlukla karşılaştırıyor. Kontak çatı için $0$'dan başlayan dört akış tam da $(0, 0, -t^2) = t^2 [X, Y]$ verir.

::: figure fig:frb-bracket-gap {fig=g4-frb-bracket-gap width=1.0}
Dört akışın oluşturduğu boşluk. (a) $L_z$ ve $L_x$ dönme alanları $p^\perp$ düzlemlerinde yer alır. Birim kürenin bir noktasından başlayan dört akışları küre üzerinde kalır ve boşluk küreye hemen hemen teğettir. (b) @eq:frb-contact-frame içindeki $X$ ve $Y$ alanları. $X$, $Y$, $-X$, $-Y$ akışları $0$'dan başlayarak $t$ süresince $(0, 0, -t^2)$ noktasında biter. Bu nokta başlangıcın tam altındadır ve $X$ ile $Y$'ye teğet olan, $0$'dan geçen her yüzeyin dışındadır.
:::

## Formlarla test

::: proposition prop:frb-form-criterion (Formların ölçütü) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
$M$, boyutu $n \ge 2$ olan bir manifold olsun ve $\theta$, $M$ üzerinde hiçbir yerde sıfır olmayan bir $1$-form olsun. O zaman $\ker\theta$ ancak ve ancak $\theta \wedge d\theta = 0$ ise involütiftir. Bu da ancak ve ancak her noktanın yakınında bir $\beta$ $1$-formu için $d\theta = \beta \wedge \theta$ ise geçerlidir.
:::

::: proof
$X$ ve $Y$, $\ker\theta$ içinde olsun. @eq:dfm-invariant-formula değişmez formülü gereğince
$$ d\theta(X, Y) = X\big( \theta(Y) \big) - Y\big( \theta(X) \big) - \theta([X, Y]) = -\theta([X, Y]) . $$
olur. $\ker\theta_p$ içindeki her vektör, $\ker\theta$ içindeki bir alanın $p$'deki değeridir. Bu alan, @eq:frb-kernel-frame çatısının sabit katsayılı bir bileşimidir. Demek ki $\ker\theta$ ancak ve ancak her $p$ için $d\theta_p$, $\ker\theta_p \times \ker\theta_p$ üzerinde sıfır oluyorsa involütiftir.

Gerisi tek bir noktadaki doğrusal cebirdir. $T_pM$ için, $e_1, \dots, e_{n-1}$ elemanları $\ker\theta_p$ içinde olan bir $e_1, \dots, e_n$ tabanı seçin ve $e^1, \dots, e^n$ dual tabanı, $\theta_p = e^n$ olacak şekilde ölçekleyin. Şöyle yazın:
$$ d\theta_p = \sum_{i < j < n} c_{ij} \, e^i \wedge e^j + \sum_{i < n} b_i \, e^i \wedge e^n . $$
O zaman $d\theta_p$, ancak ve ancak bütün $c_{ij} = 0$ ise $\ker\theta_p$ üzerinde sıfır olur. Ayrıca $\theta_p \wedge d\theta_p = \sum_{i < j < n} c_{ij} \, e^n \wedge e^i \wedge e^j$ olur ve bu $3$-kovektörler bağımsızdır. Yani $p$ noktasında ancak ve ancak bütün $c_{ij} = 0$ ise $\theta \wedge d\theta = 0$ olur. O zaman $\beta = \sum b_i e^i$ ile $d\theta = \beta \wedge \theta$ olur ve taban yerine yerel çatı kullanmak $\beta$'yı pürüzsüz yapar. Tersine, $d\theta = \beta \wedge \theta$ ise $\theta \wedge d\theta = 0$ olur.
:::

Bir $3$-manifoldda $\theta \wedge d\theta$, bir haritada bir hacim formunun katıdır, bu yüzden test tek bir denklemdir.

::: definition def:frb-contact-form (Kontak form) {lean="none: the definition uses the exterior derivative on a manifold, which this library has not defined yet"}
Bir $3$-manifold üzerindeki bir $\theta$ $1$-formu her noktada $\theta \wedge d\theta \ne 0$ koşulunu sağlıyorsa $\theta$'ya **kontak form** (contact form) denir. O zaman $\ker\theta$ düzlem alanına **kontak yapı** (contact structure) denir.
:::

@prop:frb-form-criterion önermesinin ispatına göre bir kontak yapı, involütif olmaktan olabildiğince uzaktır, çünkü her noktada $d\theta(X, Y) = -\theta([X, Y])$ olur. $\ker\theta$ içindeki hiçbir iki alanın, bağımsız oldukları bir noktada parantezi $\ker\theta$ içinde değildir. Boyutu $2m + 1$ olan bir manifoldda koşul $\theta \wedge (d\theta)^m \ne 0$ olur.

::: proposition prop:frb-contact (Kontak düzlemler) {lean="none: this library has not stated it yet"}
$\mathbb{R}^3$ üzerindeki $\theta = dz - y \, dx$ $1$-formu bir kontak formdur ve $\theta \wedge d\theta = dx \wedge dy \wedge dz$ olur. Demek ki $\ker\theta$ involütif değildir ve hiçbir noktanın yakınında ona teğet bir yüzey yoktur. @ex:frb-four-fields örneğindeki $S^3$ üzerindeki $\mathcal{H}$ düzlem alanı da involütif değildir.
:::

::: proof
$d\theta = -dy \wedge dx = dx \wedge dy$ olur. O zaman $\theta \wedge d\theta = dz \wedge dx \wedge dy - y \, dx \wedge dx \wedge dy = dx \wedge dy \wedge dz$ olur, çünkü $dz$'yi iki çarpanın ötesine taşımak işareti değiştirmez. $\ker\theta$ için gerisini @prop:frb-form-criterion ve @thm:frb-integrable-involutive verir.

$S^3$ üzerinde $X_2 = A\mathbf{x}$ ve $X_3 = B\mathbf{x}$ alanları doğrusaldır ve $A$ ile $B$, $j$ ve $k$ ile soldan çarpımların matrisleridir. Doğrusal alanlar için @eq:vff-bracket-coordinates gereğince $[A\mathbf{x}, B\mathbf{x}] = (BA - AB)\mathbf{x}$ olur. Burada $BA - AB$, $kj - jk = -2i$ ile çarpımdır. Yani $[X_2, X_3] = -2X_1$ olur ve bu $\mathcal{H}$'ye ortogonaldir.
:::

Polinom veriler için test kesin aritmetikle yapılır ve `examples/G4/frobenius` paketi onu Bölüm 8'in formlarıyla çalıştırır.

::: algorithm alg:frb-involutive ($\mathbb{R}^3$ üzerinde bir düzlem alanının involütifliği)
Girdi: $\mathbb{R}^3$ üzerinde polinom katsayılı ve hiçbir yerde sıfır olmayan bir $1$-form $\theta$; ya da yoğun bir açık küme üzerinde bağımsız olan iki polinom alanı $X$, $Y$.

1. Form için, kesin tam sayı katsayılarıyla $d\theta$ ve $\theta \wedge d\theta$ hesaplayın.
2. Alanlar için, $[X, Y] = DY \, X - DX \, Y$ parantezini ve $\det(X, Y, [X, Y])$ polinomunu hesaplayın.

Çıktı: $\theta \wedge d\theta = 0$ ise ya da determinant sıfır polinomu ise involütif.
:::

```go file=examples/G4/frobenius/frobenius.go region=involutive
// PField is a vector field on R^n with polynomial components.
type PField []forms.Poly

// Bracket returns the Lie bracket [X, Y] = DY X - DX Y of two polynomial fields, with exact integer arithmetic.
func Bracket(X, Y PField) PField {
    out := make(PField, len(X))
    for i := range X {
        s := forms.Poly{}
        for j := range X {
            s = s.Add(Y[i].Deriv(j).Mul(X[j]))
            s = s.Add(X[i].Deriv(j).Mul(Y[j]).Scale(-1))
        }
        out[i] = s
    }
    return out
}

// Det3 returns the determinant of the 3 x 3 matrix with the columns X, Y and Z, a polynomial on R^3.
func Det3(X, Y, Z PField) forms.Poly {
    term := func(a, b, c forms.Poly) forms.Poly { return a.Mul(b).Mul(c) }
    d := term(X[0], Y[1], Z[2]).Add(term(Y[0], Z[1], X[2])).Add(term(Z[0], X[1], Y[2]))
    d = d.Add(term(Z[0], Y[1], X[2]).Scale(-1)).Add(term(X[0], Z[1], Y[2]).Scale(-1))
    return d.Add(term(Y[0], X[1], Z[2]).Scale(-1))
}

// FieldsInvolutive reports whether the plane field spanned by X and Y on R^3 is involutive: [X, Y] lies in the
// span of X and Y wherever they are independent, which for polynomials means that det(X, Y, [X, Y]) is 0.
func FieldsInvolutive(X, Y PField) bool {
    return len(Det3(X, Y, Bracket(X, Y))) == 0
}

// ThetaDTheta returns the 3-form theta ∧ d theta of a 1-form theta on R^3.
func ThetaDTheta(theta forms.Form) forms.Form {
    return theta.Wedge(theta.D())
}

// FormInvolutive reports whether the plane field ker theta of a nowhere zero 1-form theta on R^3 is involutive,
// by the criterion theta ∧ d theta = 0.
func FormInvolutive(theta forms.Form) bool {
    return len(ThetaDTheta(theta).C) == 0
}
```

Testler, $\theta = dz - y \, dx$ için $\theta \wedge d\theta = dx \wedge dy \wedge dz$ eşitliğini ve onun çatısı için $[X, Y] = -\partial/\partial z$ eşitliğini doğrular. Kürelere teğet olan $(-y, x, 0)$ ve $(-z, 0, x)$ alanları testi geçer.

::: check chk:frb-involutive
1. $\mathbb{R}^3$ üzerinde $\partial/\partial x$ ve $\partial/\partial y + x \, \partial/\partial z$ tarafından gerilen distribüsyon involütif midir?
2. $\theta = dz - x \, dy$ için $\theta \wedge d\theta$ ifadesini hesaplayın.
3. $f$'nin hiç sıfırı olmasın. $\theta = f \, dz$ için $\theta \wedge d\theta = 0$ olduğunu gösterin ve bunu hesaplamadan açıklayın.
:::
