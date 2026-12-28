---
title: Alıştırmalar
source: content/C3-numerical-linear-algebra/06-eigenvalue-perturbation/exercises.md
source_hash: "7b90fbeb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ept-kappa-2x2 {level=1}
$A$ matrisinin satırları $(1, c)$ ve $(0, 2)$ olsun.

1. Her iki özdeğer için sağ ve sol özvektörleri bulun ve iki koşul sayısının da $\sqrt{1 + c^{2}}$ olduğunu gösterin.
2. $J_2$ Jordan bloğu için sol ve sağ özvektörlerin $y^{*} x = 0$ koşulunu sağladığını gösterin.
:::

::: exercise exr:ept-field-diagonal {level=1}
1. $W(\operatorname{diag}(1, 2)) = [1, 2]$ olduğunu gösterin.
2. $W(\operatorname{diag}(1, i, -1))$ kümesini bulun.
:::

::: exercise exr:ept-diagonal-pseudospectra {level=1}
$A = \operatorname{diag}(0, 1)$ olsun. Her $\varepsilon > 0$ için $\Lambda_\varepsilon(A)$ kümesini betimleyin. Hangi $\varepsilon$ değerleri için bağlantılıdır?
:::

::: exercise exr:ept-dep-2x2 {level=2}
1. Satırları $(1, c)$ ve $(0, 2)$ olan matris için $\operatorname{dep}(A) = \lvert c \rvert$ olduğunu ve $\operatorname{dep}(J_n) = \sqrt{n - 1}$ olduğunu gösterin.
2. Satırları $(p, q)$ ve $(r, s)$ olan gerçek matrisin ancak ve ancak $q = r$ ise ya da hem $q = -r$ hem $p = s$ ise normal olduğunu gösterin.
:::

::: exercise exr:ept-elliptical {level=2}
1. @prop:ept-elliptical-range sonucunu kullanarak satırları $(1, 2)$ ve $(0, 3)$ olan matris için $W(A)$ kümesini bulun ve @fig:ept-field içindeki denklemi kontrol edin.
2. Satırları $(0, 2)$ ve $(0, 0)$ olan matris için $W(A)$ kümesinin kapalı birim disk olduğunu gösterin.
3. Sayısal yarıçap $r(A) = \max \{ \lvert z \rvert : z \in W(A) \}$ olsun. $\lVert A \rVert / 2 \le r(A) \le \lVert A \rVert$ olduğunu ve 2. maddedeki matris için soldaki eşitliğin sağlandığını gösterin.
:::

::: exercise exr:ept-field-basic {level=2}
@prop:ept-spectrum-in-field sonucunun ikinci ve üçüncü maddelerini ispatlayın.
:::

::: exercise exr:ept-nonnormal {level=2}
$A$ matrisinin satırları $(0, t)$ ve $(0, 0)$ olsun, $t > 0$.

1. $E$ matrisinin tek elemanı $(2, 1)$ konumundaki $\delta > 0$ olsun. $2 t > \delta$ olduğunda, özdeğerler herhangi bir sırayla eşlense bile @eq:ept-hw eşitsizliğinin sağlanmadığını gösterin.
2. $x = (\cos \varphi, \sin \varphi)$ ve $\theta = x^{*} A x$ olsun. $\lVert A x - \theta x \rVert = t \sin^{2} \varphi$ olduğunu, buna karşılık $\theta = t \cos \varphi \sin \varphi$ değerinin tek özdeğer olan 0'dan o kadar uzak olduğunu gösterin. Demek ki @prop:ept-residual sonucu keyfî bir çarpanla bozulabilir.
:::

::: exercise exr:ept-canonical-svd {level=2}
$\mathbb{R}^4$ içinde $\operatorname{span}(e_1, e_2)$ ile $(1, 1, 1, 1) / 2$ ve $(1, -1, 1, -1) / 2$ vektörlerinin gerdiği alt uzay arasındaki kanonik açıları ve asli vektörleri bulun.
:::

::: exercise exr:ept-kato-temple-2x2 {level=2}
$A = \operatorname{diag}(1, 3)$ ve $0 < \varphi < \pi / 4$ olmak üzere $x = (\cos \varphi, \sin \varphi)$ olsun. $\theta$ ve $\lVert r \rVert$ değerlerini hesaplayın ve @eq:ept-kato-temple eşitsizliğindeki alt sınırın $\beta = 3$ için tam olarak 1 olduğunu gösterin.
:::

::: exercise exr:ept-wilkinson {level=2}
$A$ matrisinin satırları $(1, c)$ ve $(0, 2)$ olsun, $c > 0$. $A + e \, e_2 e_1^{\mathsf T}$ matrisinin özdeğerlerini eşit yapan, $(2, 1)$ konumundaki $e$ elemanını bulun. $c = 100$ için $\lvert e \rvert$ değerini @eq:ept-wilkinson sınırıyla karşılaştırın.
:::

::: exercise exr:ept-henrici-2x2 {level=3}
1. $n = 2$ için @thm:ept-henrici ispatını izleyin ve $A + E$ matrisinin her özdeğerinin, $A$ matrisinin bir özdeğerine en çok $\lVert E \rVert + (\nu \lVert E \rVert)^{1/2}$ uzaklıkta olduğunu gösterin.
2. $\nu = \lVert N \rVert = 1$ olan $J_n$ için ve büyüklüğü $\varepsilon$ olan köşe pertürbasyonu için, $\varepsilon \to 0$ iken teoremdeki sınırı $\varepsilon^{1/n}$ ile karşılaştırın.
:::

::: exercise exr:ept-davis-kahan-residual {level=3}
$A$ Hermitsel matris olsun, $\hat{X}$ matrisinin $k$ tane ortonormal sütunu olsun ve $M = \hat{X}^{*} A \hat{X}$, $R = A \hat{X} - \hat{X} M$ olsun. $M$ matrisinin özdeğerlerinin $[a, b]$ aralığında, $A$ matrisinin $\Lambda_2$ içindeki özdeğerlerinin ise $(a - \delta, b + \delta)$ aralığının dışında olduğunu varsayın. $X_1$ matrisi @thm:ept-davis-kahan içindeki gibi olmak üzere $\lVert \sin \Theta(X_1, \hat{X}) \rVert \le \lVert R \rVert / \delta$ olduğunu ispatlayın.
:::

::: exercise exr:ept-pseudospectra-components {level=3}
1. $\Lambda_\varepsilon(A)$ kümesinin açık olduğunu ve $\lvert z \rvert < \lVert A \rVert + \varepsilon$ diskinin içinde kaldığını gösterin.
2. $\Lambda_\varepsilon(A^{*})$ kümesinin $\Lambda_\varepsilon(A)$ kümesinin karmaşık eşleniği olduğunu gösterin.
3. $\Lambda_\varepsilon(A)$ kümesinin her bağlantılı bileşeninin $A$ matrisinin bir özdeğerini içerdiğini gösterin. İpucu: sabit $u$ ve $v$ birim vektörleri için $u^{*} (z I - A)^{-1} v$ ifadesine maksimum ilkesini uygulayın.
:::

::: exercise exr:ept-support {level=3}
$H_\phi = (e^{-i \phi} A + e^{i \phi} A^{*}) / 2$ olsun.

1. $\max \{ \operatorname{Re} (e^{-i \phi} z) : z \in W(A) \} = \lambda_1(H_\phi)$ olduğunu ve bu değere $H_\phi$ matrisinin bir birim özvektörü $x$ için $x^{*} A x$ noktasında ulaşıldığını gösterin.
2. @thm:ept-toeplitz-hausdorff sonucunu kullanarak $W(A)$ kümesinin, bütün $\phi$ değerleri için $\operatorname{Re}(e^{-i \phi} z) \le \lambda_1(H_\phi)$ yarı düzlemlerinin kesişimi olduğunu gösterin. Bu, @alg:ept-field-boundary algoritmasını haklı çıkarır.
:::

::: exercise exr:ept-kreiss {level=4 source=trefethen2005}
1. $A^k$ matrisini, $\lvert z \rvert = 1 + 1 / (k + 1)$ çemberi üzerinde $z^k (z I - A)^{-1}$ ifadesinin Cauchy integrali olarak yazın ve $\lVert A^k \rVert \le e (k + 1) K(A)$ olduğunu ispatlayın.
2. Spijker'in bir lemmasının $k + 1$ yerine $n$ koymayı nasıl sağladığını Trefethen ve Embree'den okuyun.
:::

::: exercise exr:ept-gershgorin {level=4 source=gershgorin1931}
Gershgorin'in makalesini okuyun. @fig:ept-bauer-fike içindeki gibi, $V^{-1} (A + E) V$ matrisine onun teoremini uygulayarak, $\lVert V^{-1} E V \rVert_\infty$ değeri en küçük boşluğun yarısından küçük olduğunda $A + E$ matrisinin özdeğerlerini $A$ matrisinin özdeğerleriyle birebir eşleyin. Bir köşegen benzerliğin bir diski küçültürken diğerlerini nasıl büyütebileceğini açıklayın.
:::

::: exercise exr:ept-convection {level=3 compute=true}
$(0, 1)$ üzerinde $u(0) = u(1) = 0$ koşuluyla $- \nu u'' + u'$ için $\nu = 0.02$ ve $h = 1 / 41$ ile merkezî farklar, köşegeninde $2 \nu / h^{2}$, altında $- \nu / h^{2} - 1 / (2 h)$, üstünde $- \nu / h^{2} + 1 / (2 h)$ bulunan, mertebesi 40 olan üç köşegenli $A$ matrisini verir.

1. Özdeğerlerin gerçek olduğunu gösterin ve onları simetrik bir matrise köşegen benzerlik yoluyla bulun.
2. $\varepsilon = 10^{-1}, 10^{-2}, 10^{-3}$ için $\Lambda_\varepsilon(A)$ kümesini `Grid` ile çizin ve özdeğerlerle karşılaştırın.
3. 1\. maddedeki köşegen benzerlik için $\kappa(D)$ değerini bulun ve resimleri açıklayın.
:::

::: exercise exr:ept-lean {level=2 lean=true}
Satırları $(4, 1)$ ve $(2, 5)$ olan matris kesin olarak köşegen baskındır. `det_ne_zero_of_sum_row_lt_diag` kullanarak bu matrisin tekil olmadığını Lean'de ispatlayın.

```lean
import Mathlib

theorem ept_nonsingular : (!![(4 : ℝ), 1; 2, 5]).det ≠ 0 := by
  sorry
```
:::

::: lean exr:ept-lean
:::

## Konuşalım

- Bir program, normal olmayan bir matrisin özdeğerlerini 16 basamakla bildiriyor. Basamaklardan hangilerine inanırdınız ve karar vermek için neyi hesaplardınız?
- Özdeğerler, değerler alanı ve sözde spektrumlar karmaşık düzlemde üç kümedir. $A^k$ ve $e^{tA}$ ile ilgili hangi sorular için hangisi doğru araçtır?
- Bir kütüphane neden tek tek özvektörleri değil de bir özdeğer kümesinin değişmez alt uzayını hesaplamalıdır?
