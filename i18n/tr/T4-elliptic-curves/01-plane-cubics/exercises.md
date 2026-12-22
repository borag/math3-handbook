---
title: Alıştırmalar
source: content/T4-elliptic-curves/01-plane-cubics/exercises.md
source_hash: "39f6b108"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cubc-third-point {level=1}
$(-1, 0)$ ve $(0, 1)$ noktaları $y^2 = x^3 + 1$ eğrisi üzerindedir. Bu iki noktadan geçen doğrunun eğriyi kestiği üçüncü noktayı ve kiriş-teğet kuralıyla $(-1, 0) + (0, 1)$ toplamını bulun.
:::

::: exercise exr:cubc-p2-f3 {level=1}
$\mathbb{P}^2(\mathbb{F}_3)$ düzleminin noktalarını, her birinin sıfırdan farklı son koordinatı 1 olacak şekilde listeleyin ve sayın. Her doğru üzerinde kaç nokta vardır ve kaç doğru vardır?
:::

::: exercise exr:cubc-node-check {level=1}
$y^2 = x^3 + 3x^2$ kübiği tekil olmayan bir eğri midir? Tekil noktalarını bulun, her birinin düğüm mü sivri nokta mı olduğunu söyleyin ve oradaki teğet doğruları bulun. Sonra eğriyi $y = tx$ doğrularıyla parametrelendirin.
:::

::: exercise exr:cubc-homogenize {level=1}
Dördüncü eğri $y^2 + y = x^3 - x$ için homojen $F$ biçimini yazın. Sonsuzdaki noktalarını bulun, her birinde $\nabla F$ değerini hesaplayın ve $O$ noktasının teğet doğrusu $Z = 0$ olan bir büküm olduğunu gösterin.
:::

::: exercise exr:cubc-lean-point {level=1 lean=true}
$(3, 5)$ noktasının $y^2 = x^3 - 2$ eğrisi üzerinde olduğunu Lean'de ispatlayın. Mathlib'de `WeierstrassCurve` yapısı $a_1, a_2, a_3, a_4, a_6$ katsayılarına sahiptir ve `WeierstrassCurve.Affine.equation_iff`, `WeierstrassCurve.Affine.Equation` tanımını açar.

```lean
import Mathlib.AlgebraicGeometry.EllipticCurve.Affine.Basic

/-- The curve y^2 = x^3 - 2 over ℚ, with a₆ = -2. -/
def E : WeierstrassCurve ℚ := ⟨0, 0, 0, 0, -2⟩

example : E.toAffine.Equation 3 5 := by
  sorry
```
:::

::: exercise exr:cubc-tangent-17 {level=2}
$(-1, 4)$ noktası $y^2 = x^3 + 17$ eğrisi üzerindedir. Oradaki teğet doğruyu, bu doğrunun eğriyi kestiği üçüncü noktayı ve $2 \cdot (-1, 4)$ noktasını bulun.
:::

::: exercise exr:cubc-flexes-e2 {level=2}
$y^2 = x^3 + 1$ eğrisinin $\mathbb{C}$ üzerindeki bükümlerini bulun. Bunlardan hangileri rasyoneldir? ($y_0 \neq 0$ olmak üzere $(x_0, y_0)$ noktasında, $f(x) - (y_0 + m(x - x_0))^2$ ifadesinin $x_0$ noktasındaki ikinci türevini alın. Burada $f = x^3 + 1$ ve $m$ teğetin eğimidir.)
:::

::: exercise exr:cubc-node-param {level=2}
@prop:cubc-node-cusp önermesinin 1. maddesini ispatlayın. $2 \neq 0$ olan bir cisim üzerinde $y^2 = x^3 + x^2$ eğrisinin $(0, 0)$ noktasında teğetleri $y = \pm x$ olan bir düğümü vardır ve başka tekil noktası yoktur. $t \mapsto (t^2 - 1, t^3 - t)$ dönüşümü, eğrinin afin noktalarının üzerine örtendir ve $\pm 1$ değerlerinin ikisinin de $(0, 0)$ noktasına gitmesi dışında birebirdir.
:::

::: exercise exr:cubc-pq-count {level=2}
$q$ bir asal kuvveti olsun. $\mathbb{P}^2(\mathbb{F}_q)$ düzleminin $q^2 + q + 1$ noktası ve $q^2 + q + 1$ doğrusu olduğunu, her doğrunun $q + 1$ noktası bulunduğunu ve her noktanın $q + 1$ doğru üzerinde olduğunu gösterin.
:::

::: exercise exr:cubc-e4-multiples {level=2}
$P = (0, 0)$ noktası $y^2 + y = x^3 - x$ eğrisi üzerinde olsun. @ex:cubc-e4-multiples örneğini sürdürün: $4P = P + 3P$ ve $5P = P + 4P$ noktalarını hesaplayın. Sonra $2P + 2P$ noktasını hesaplayın ve $4P$ ile karşılaştırın.
:::

::: exercise exr:cubc-chord-sequence {level=2 compute=true}
`examples/T4/cubic` içindeki `Multiples` ile $y^2 = x^3 + 17$ eğrisi üzerindeki $P = (-2, 3)$ için $P, 2P, \ldots, 10P$ noktalarını hesaplayın. $x(nP)$ değerinin paydasının basamak sayısı ne kadar hızlı artıyor? Her payda bir tam kare midir?
:::

::: exercise exr:cubc-singular-test-proof {level=3}
@thm:cubc-singular-test teoremini ispatlayın. (Önce $F_X(x, y, 1) = f_x(x, y)$ ve $F_Y(x, y, 1) = f_y(x, y)$ olduğunu gösterin, sonra $F_Z(a, b, 1)$ değerini bulmak için @lem:cubc-taylor içindeki Euler özdeşliğini kullanın.)
:::

::: exercise exr:cubc-rational-third-proof {level=3}
@thm:cubc-rational-third teoremini ispatlayın. (Doğruyu, $P = Q$ ise teğet doğruyu geren ve $P = [p]$ olacak şekilde $p$, $q \in K^3$ vektörlerini seçin ve $K[s, t]$ içinde $G(s, t) = F(sp + tq)$ polinomunun çarpanlarına bakın.)
:::

::: exercise exr:cubc-weierstrass-smooth-proof {level=3}
@prop:cubc-weierstrass-smooth önermesini ispatlayın. Sonra $p$ tek sayı olmak üzere $\mathbb{F}_p$ üzerinde bir $f$ kübiğinin katlı kökünün $\mathbb{F}_p$ içinde olduğunu gösterin. Böylece $y^2 = f(x)$ eğrisinin $\overline{\mathbb{F}_p}$ üzerindeki bir tekil noktasının koordinatları $\mathbb{F}_p$ içindedir.
:::

::: exercise exr:cubc-bezout-conic-param {level=3}
$2 \neq 0$ olan herhangi bir cisim üzerinde, @sec:cubc-intersection kısmındaki $\varphi$ dönüşümü hakkında söylenenleri ispatlayın.

1. Hiçbir doğru $Q$ içinde bulunmaz.
2. $\varphi(s, t)$ değeri $Q$ üzerindedir ve $(s, t) \neq (0, 0)$ için 0 değildir.
3. $[s : t] \mapsto [\varphi(s, t)]$ dönüşümü, $\mathbb{P}^1(K)$ kümesinden $Q$ eğrisinin $K$ üzerindeki noktalarına giden birebir örten bir dönüşümdür.
:::

::: exercise exr:cubc-nine-flexes {level=3}
$C : F = 0$, $\mathbb{C}$ üzerinde tekil olmayan bir düzlem kübiği olsun ve $H = \det(\partial^2F/\partial X_i\partial X_j)$ onun Hesse matrisinin determinantı, yani 3. dereceden homojen bir polinom ya da 0 olsun.

1. $R = [0 : 0 : 1]$, $C$ üzerinde teğet doğrusu $Y = 0$ olan bir nokta olsun, yani $F(x, y, 1) = y + ax^2 + bxy + cy^2 + (\text{3. dereceden terimler})$. $R$ noktasının ancak ve ancak $a = 0$ ise bir büküm olduğunu, $a = 0$ olmasının da ancak ve ancak $H(R) = 0$ ise gerçekleştiğini gösterin.
2. $F \mapsto F \circ A$ projektif koordinat değişimi $H$ polinomunu $(\det A)^2 \, H \circ A$ polinomuna dönüştürür. Buradan, $C$ üzerindeki bir noktanın ancak ve ancak $H$ orada sıfırsa bir büküm olduğunu çıkarın.
3. $C$ eğrisinin en çok dokuz bükümü olduğunu göstermek için Bézout teoremini (@rem:cubc-bezout) kullanın.
:::

::: exercise exr:cubc-newton {level=4 source=newton1704}
Newton'un 1704 tarihli *Enumeratio linearum tertii ordinis* kitabı gerçek kübik eğrileri 72 türe ayırır [@newton1704]. Sınıflarından biri $a \neq 0$ olmak üzere $y^2 = ax^3 + bx^2 + cx + d$ biçimindeki ıraksak parabollerdir ve Newton bunların beş biçimi olduğunu söyler.

1. $a = 1$ alın. $f = x^3 + bx^2 + cx + d$ kübiklerini gerçek köklerine göre ayırın: üç farklı kök, bir basit kök ve iki karmaşık kök, bir basit kökün altında ya da üstünde çift katlı bir kök, bir üç katlı kök. Her durumda $y^2 = f(x)$ eğrisinin eskizini çizin.
2. Her durumda eğrinin tekil olmayan bir eğri olup olmadığını, değilse bir düğümü mü yoksa sivri noktası mı olduğunu söyleyin. Newton'un beş biçiminden hangisinin tekil noktası yalıtılmış bir gerçek noktadır ve bu nokta neden @def:cubc-node-cusp anlamında bir düğümdür?
:::

::: exercise exr:cubc-fermat-tangent {level=4 source=weil1984}
Weil'in anlattığı biçimiyle [@weil1984, Bölüm II], $y^2 = x^3 - 2$ üzerinde Fermat'nın teğet yöntemi bir rasyonel noktadan başka bir nokta üretir.

1. $y \neq 0$ olmak üzere $y^2 = x^3 + c$ eğrisinin bir $(x, y)$ rasyonel noktasındaki teğetin, eğriyi birinci koordinatı $x' = (x^4 - 8cx)/(4y^2)$ olan bir noktada yeniden kestiğini gösterin.
2. $c = -2$ için $(3, 5)$ noktasından başlayın ve formülü iki kez uygulayın. @sec:cubc-examples kısmındaki $129/100$ ve $2\,340\,922\,881/58\,675\,600$ değerlerini kontrol edin.
3. $v(r)$, sıfırdan farklı bir rasyonel $r$ sayısında 2'nin üssü olsun. $k \geq 1$ olmak üzere $v(x) = -2k$ ise $v(y) = -3k$ ve $v(x') = -2k - 2$ olduğunu gösterin. $(3, 5)$ noktasından başlayarak tekrarlanan teğet yönteminin sonsuz sayıda rasyonel nokta verdiğini çıkarın.
:::
