---
title: "Alıştırmalar"
source: content/T2-algebraic-number-theory/05-geometry-of-numbers/exercises.md
source_hash: "c139cff2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:geon-covolume {level=1}
Tabanı $(4, 1)$, $(1, 3)$ olan kafesin eş hacmini bulun. $(5, 4)$, $(-3, 2)$ de onun bir tabanı mıdır?
:::

::: exercise exr:geon-rotated-square {level=1}
Kenarı $3$ olan bir karenin merkezi $0$'dadır. Karenin her dönmesi için, karenin $\mathbb{Z}^2$'nin $0$'dan başka bir noktasını içerdiğini gösterin.
:::

::: exercise exr:geon-163 {level=1}
$K = \mathbb{Q}(\sqrt{-163})$ için $M_K$'yi hesaplayın. Her $\mathfrak{a}$ ideali, küçük bir $k$ tam sayısı için $\operatorname{N}(\alpha) = k\operatorname{N}\mathfrak{a}$ olan bir $\alpha \neq 0$ içerir. $k$ için @thm:geon-small-element teoreminden hangi sınırı, @prop:idfn-class-bound önermesinin ispatından hangi sınırı elde edersiniz?
:::

::: exercise exr:geon-congruence {level=1}
$x \equiv 3y \pmod 7$ olan $(x, y) \in \mathbb{Z}^2$ noktalarının indeksi $7$ olan bir alt kafes olduğunu gösterin ve bir taban bulun.
:::

::: exercise exr:geon-bases {level=2}
@prop:geon-bases önermesini ispatlayın.
:::

::: exercise exr:geon-index {level=2}
@prop:geon-index önermesini ispatlayın. @prop:fab-index-det önermesini kullanın.
:::

::: exercise exr:geon-compact {level=2}
@cor:geon-compact sonucunu, @lem:geon-blichfeldt lemmasının 2. maddesi olmadan, @thm:geon-minkowski teoreminden ispatlayın.
:::

::: exercise exr:geon-x2-2y2 {level=2}
$p$, $p \equiv 1$ ya da $3 \pmod 8$ olan bir asal olsun. $p = x^2 + 2y^2$'nin tam sayılarda bir çözümü olduğunu bir elipsle gösterin.
:::

::: exercise exr:geon-real-quadratic {level=2}
$K$ gerçek kuadratik bir cisim olsun. $d_K \geq 5$'i @thm:geon-ramified-prime ve @thm:nrmd-stickelberger teoremlerinden çıkarın.
:::

::: exercise exr:geon-short-plane {level=2}
$\mathbb{R}^2$'deki her $\Lambda$ kafesinin, $\lvert v \rvert \leq \sqrt{4\operatorname{covol}(\Lambda)/\pi}$ olan bir $v \neq 0$ vektörü içerdiğini gösterin. Sabiti A7, @lem:dede-short-vector içindekiyle karşılaştırın.
:::

::: exercise exr:geon-linear-forms {level=3}
@prop:geon-linear-forms önermesini ispatlayın.
:::

::: exercise exr:geon-volume {level=3}
@lem:geon-volume lemmasının 1. maddesinin ispatını tamamlayın. $B_{1,0}(t)$ ve $B_{0,1}(t)$ dışbükey cisimlerini, sonra da tümevarımın iki integralini hesaplayın.
:::

::: exercise exr:geon-circle {level=3}
$\Lambda$, $\mathbb{R}^2$'de bir kafes ve $N(R)$, onun $\lvert x \rvert \leq R$ diskindeki noktalarının sayısı olsun. $\lvert N(R) - \pi R^2/\operatorname{covol}(\Lambda) \rvert \leq cR$ eşitsizliğini bütün $R \geq 1$'ler için sağlayan bir $c$ sabitinin var olduğunu gösterin.
:::

::: exercise exr:geon-growth {level=3}
$c$, $1 < c < \frac{e\sqrt\pi}{2} = 2.40\ldots$ olan bir sayı olsun. $n$ yeterince büyükse, derecesi $n$ olan bütün $K$ sayı cisimleri için $\sqrt{\lvert d_K \rvert} > c^n$ olduğunu gösterin. Tümüyle gerçek cisimler için hangi $c$ sayıları olanaklıdır?
:::

::: exercise exr:geon-good-basis {level=3}
$\mathbb{R}^2$'deki her $\Lambda$ kafesinin, $\lvert v \rvert\lvert w \rvert \leq \frac{2}{\sqrt3}\operatorname{covol}(\Lambda)$ olan bir $v, w$ tabanı olduğunu gösterin.
:::

::: exercise exr:geon-dense {level=4 source=gauss1831a}
Bir kafesin sıfırdan farklı bütün vektörlerinin uzunluğu en az $1$'dir. $\mathbb{R}^2$'de olanaklı en küçük eş hacim nedir? $\mathbb{R}^3$'te nedir? $\mathbb{R}^3$ için kısa vektörlerden oluşan bir $a, b, c$ tabanı seçin ve iç çarpımlarının determinantını $\lvert a \rvert^2\lvert b \rvert^2\lvert c \rvert^2$ ile karşılaştırın.
:::

::: exercise exr:geon-thousand {level=2 compute=true}
$\mathbb{Z}[\sqrt{-5}]$'in normu en çok $720$ olan $1000$ ideali vardır. Her biri için en küçük $\operatorname{N}(\alpha)/\operatorname{N}\mathfrak{a}$ oranını @alg:geon-short ile bulun. Her değer ne sıklıkla ortaya çıkar ve bu ne anlama gelir?
:::

::: exercise exr:geon-lean {level=2 lean=true}
Düzlemde alanı $4$'ten büyük olan simetrik bir dışbükey kümenin $\mathbb{Z}^2$'nin $0$'dan başka bir noktasını içerdiğini Lean'de ispatlayın. Minkowski teoreminin Mathlib'deki biçimini, `exists_ne_zero_mem_lattice_of_measure_mul_two_pow_lt_measure`'ü kullanın.

```lean
import Mathlib.MeasureTheory.Group.GeometryOfNumbers
import Mathlib.MeasureTheory.Measure.Lebesgue.EqHaar
import Mathlib.Algebra.Module.ZLattice.Basic

open MeasureTheory in
example (C : Set (Fin 2 → ℝ))
    (hsym : ∀ x ∈ C, -x ∈ C) (hconv : Convex ℝ C)
    (hvol : 4 < volume C) :
    ∃ a : Fin 2 → ℤ, a ≠ 0 ∧ (fun i => (a i : ℝ)) ∈ C := by
  sorry
```
:::
