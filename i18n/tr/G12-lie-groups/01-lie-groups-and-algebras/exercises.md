---
title: "Alıştırmalar"
source: content/G12-lie-groups/01-lie-groups-and-algebras/exercises.md
source_hash: "fccb7ab1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gliea-dims {level=1}
$U(2)$, $SU(4)$, $Sp(3)$ ve $SO(7)$'nin boyutlarını bulun. Bunlardan ikisi aynıdır. Bu iki grup izomorf olabilir mi?
:::

::: exercise exr:gliea-plane-motions {level=1}
Düzlemin bütün izometrilerinin $E(2)$ grubunun iki bileşeni olduğunu gösterin ve ikisini de betimleyin.
:::

::: exercise exr:gliea-affine {level=1}
$a > 0$ olan $x \mapsto ax + b$ dönüşümlerinin grubunda $\exp(xv_1 + yv_2)$'yi hesaplayın. Sonra $\operatorname{Ad}(\exp X) = e^{\operatorname{ad} X}$ eşitliğini $v_1, v_2$ tabanında kontrol edin.
:::

::: exercise exr:gliea-centers {level=1}
$U(n)$ ve $SO(4)$'ün merkezlerini bulun. $SU(n)$ için @ex:gliea-center-sun örneğine bakın.
:::

::: exercise exr:gliea-gl-components {level=2}
1. $GL(n, \mathbb{C})$'nin bağlantılı olduğunu gösterin. İpucu: $A \in GL(n, \mathbb{C})$ için $z \mapsto \det(I + z(A - I))$'nin kaç sıfırı vardır?
2. $GL(n, \mathbb{R})$'nin iki bileşeni olduğunu gösterin.
:::

::: exercise exr:gliea-un-quotient {level=2}
$F \colon SU(n) \times U(1) \to U(n)$, $F(A, z) = zA$ olsun.

1. $F$'nin, çekirdeği $n$ mertebeli devirli grup olan örten bir homomorfizma olduğunu gösterin.
2. $SU(n) \times U(1)$ ve $U(n)$ manifoldlarının difeomorf olduğunu gösterin.
3. $n \ge 2$ için grupların izomorf olmadığını gösterin.
:::

::: exercise exr:gliea-o2-normal {level=2}
$O(2)$'nin, merkezin içinde olmayan sonsuz sayıda ayrık normal alt grubunu bulun.
:::

::: exercise exr:gliea-sp-intersection {level=2}
$M(n, \mathbb{H})$'yi, @prop:gliea-quaternionic önermesindeki gibi, $M(2n, \mathbb{C})$'nin bir alt kümesi olarak alın. $Sp(n) = U(2n) \cap Sp(2n, \mathbb{C})$ olduğunu gösterin.
:::

::: exercise exr:gliea-heisenberg {level=2}
$\mathrm{Heis}$'in merkezini ve adjoint temsilini @eq:gliea-heisenberg eşitliğinden hesaplayın. @eq:gliea-ad eşitliğini ve $\ker \operatorname{Ad}$'nin merkez olduğunu kontrol edin.
:::

::: exercise exr:gliea-ker-ad {level=2}
$G = O(2)$ için $\ker \operatorname{Ad} = SO(2)$ olduğunu ve merkezin $\{I, -I\}$ olduğunu gösterin. @cor:gliea-center ispatının hangi adımı bozulur?
:::

::: exercise exr:gliea-dim-two {level=2}
@prop:lalg-dim-two gereğince, izomorfizma farkıyla, boyutu 2 olan iki gerçek Lie cebiri vardır. Her biri için bağlantılı bir Lie grubu bulun. Bunlardan biri için izomorf olmayan iki tane bulun.
:::

::: exercise exr:gliea-aut-heisenberg {level=3}
$x, y, z$, $\mathrm{Heis}$'in $\mathfrak{n}_3$ Lie cebirinin $[x, y] = z$ olan tabanı olsun. Cebirin bütün otomorfizmalarını matris olarak bulun. Bunların, boyutu 6 olan ve iki bileşeni bulunan bir Lie grubu oluşturduğunu gösterin.
:::

::: exercise exr:gliea-momentum {level=3}
$G = \mathbb{R}^{1,3} \rtimes O(1, 3)$ olsun, Lie cebiri $\mathfrak{g}$ olsun ve $\ell$, $\mathfrak{g}$ üzerinde doğrusal bir fonksiyon olsun. Grup $g \cdot \ell = \ell \circ \operatorname{Ad}(g^{-1})$ ile etki eder. $p_i = \ell(P_i)$ koyun. $p_0^2 - p_1^2 - p_2^2 - p_3^2$'nin $\ell$ ve $g \cdot \ell$ için aynı olduğunu gösterin.
:::

::: exercise exr:gliea-sl2-real-forms {level=3}
$\mathfrak{g}$, $\mathfrak{sl}(2, \mathbb{C})$'nin bir gerçek formu olsun. $\mathfrak{g}$'nin $\mathfrak{sl}(2, \mathbb{R})$'ye ya da $\mathfrak{su}(2)$'ye izomorf olduğunu gösterin. İpucu: bir $X \in \mathfrak{g}$ için $\kappa(X, X) > 0$ ise $\operatorname{ad} X$'in özdeğerlerini bulun.
:::

::: exercise exr:gliea-schur-commuting {level=4 source=schur1905b}
$\mathcal{A}$, birbiriyle değişmeli karmaşık $n \times n$ matrislerin bir uzayı olsun. $\dim \mathcal{A} \le \lfloor n^2/4 \rfloor + 1$ olduğunu gösterin ve boyutu bu olan bir cebir bulun. İpucu: bütün matrisleri üst üçgen yapın. Sonra ilk satırı ve ilk sütunu atılmış blokla ve son satırı ve son sütunu atılmış blokla tümevarım kullanın.
:::

::: exercise exr:gliea-bianchi {level=4 source=bianchi1898}
$\mathfrak{g}$, boyutu 3 olan gerçek bir Lie cebiri, türetilmiş cebiri $\mathfrak{g}' = [\mathfrak{g}, \mathfrak{g}]$ olsun. $\mathfrak{g}$'yi izomorfizma farkıyla $\mathfrak{g}'$'nün boyutuna göre sınıflandırın. Boyut 2 için cebirin, eşlenme ve bir $c \ne 0$ çarpanı farkıyla, tersinir gerçek bir $2 \times 2$ matrisle verildiğini gösterin. Boyut 3 için iki cebir olduğunu gösterin.
:::

::: exercise exr:gliea-cubic {level=2 compute=true}
$\mathbb{R}^3$ üzerindeki bir $f$ kübik formunun grubu $\{ A \in GL(3, \mathbb{R}) : f(Av) = f(v) \text{, şu vektörlerin her biri için: } v \}$'dir. Bunun Lie cebirinin boyutunu bir sıfır uzayı yoluyla bulan bir program yazın. $xyz$, $x^3 + y^3 + z^3$ ve katsayıları rastgele tam sayılar olan formları deneyin.
:::

::: exercise exr:gliea-lean {level=2 lean=true}
Tersinir bir matrisle eşlemenin matrislerin komütatörünü koruduğunu Lean'de ispatlayın.

```lean
import Mathlib.LinearAlgebra.Matrix.NonsingularInverse
import Mathlib.Algebra.Lie.OfAssociative
import Mathlib.Basic.Real.Basic

example {n : Type*} [Fintype n] [DecidableEq n] (g : (Matrix n n ℝ)ˣ)
    (X Y : Matrix n n ℝ) :
    (g : Matrix n n ℝ) * ⁅X, Y⁆ * (↑g⁻¹ : Matrix n n ℝ) =
      ⁅(g : Matrix n n ℝ) * X * (↑g⁻¹ : Matrix n n ℝ),
        (g : Matrix n n ℝ) * Y * (↑g⁻¹ : Matrix n n ℝ)⁆ := by
  sorry
```
:::

::: lean exr:gliea-lean
:::
