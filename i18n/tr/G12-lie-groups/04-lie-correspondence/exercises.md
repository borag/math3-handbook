---
title: "Alıştırmalar"
source: content/G12-lie-groups/04-lie-correspondence/exercises.md
source_hash: "e2264ce0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lcor-so3-groups {level=1}
Lie cebiri $\mathfrak{so}(3)$'e izomorf olan bütün bağlantılı Lie gruplarını izomorfizma farkıyla bulun.
:::

::: exercise exr:lcor-spin4-kernel {level=1}
@thm:lcor-low-rank teoreminin 2. maddesinde, $x \mapsto -x$ dönüşümünü veren bütün $(p, q)$ çiftlerini ve sabit tutulan bir $p$ için $x \mapsto \bar pxp$ dönüşümünü veren bütün çiftleri bulun. Hangi çiftler $1$ kuaterniyonunu sabit bırakır?
:::

::: exercise exr:lcor-abelian-groups {level=1}
Cebiri $\mathbb{R}^n$ olan basit bağlantılı Lie grubunu bulun. Sonra @cor:lcor-equivalence ve @lem:gexp-discrete ile, boyutu $n$ olan bütün bağlantılı değişmeli Lie gruplarını izomorfizma farkıyla bulun.
:::

::: exercise exr:lcor-not-product {level=1}
$SU(2) \times SU(2)$'nin, $SU(2)$'nin $H_1, H_2$ alt grupları için $H_1 \times H_2$ olmayan bağlantılı ve kapalı bir $K$ Lie alt grubunu bulun. Lie cebirini bulun.
:::

::: exercise exr:lcor-so3-su2 {level=2}
Her $SO(3) \to SU(2)$ Lie grubu homomorfizmasının aşikâr olduğunu gösterin.
:::

::: exercise exr:lcor-heisenberg-groups {level=2}
Lie cebiri Heisenberg grubununki olan bütün bağlantılı Lie gruplarını izomorfizma farkıyla bulun.
:::

::: exercise exr:lcor-derivation {level=2}
$x, y, z$, $\mathrm{Heis}$'in $\mathfrak{n}_3$ cebirinin $[x, y] = z$ olan tabanı olsun ve $D$, $Dx = x$, $Dy = -y$, $Dz = 0$ olan türetme olsun. $\mathrm{Heis}$'in $d(\alpha_t)_e = e^{tD}$ olan $\alpha_t$ otomorfizmalarını @eq:gliea-heisenberg koordinatlarında bulun. Sonra $\mathrm{Heis} \rtimes \mathbb{R}$'nin merkezini bulun.
:::

::: exercise exr:lcor-light-cone {level=2}
$SL(2, \mathbb{C})$, @eq:lcor-hermitian ile verilen matrisler üzerinde etki etsin.

1. $\det X = 0$ ve $\operatorname{tr} X > 0$ olan matrislerin, $v \in \mathbb{C}^2$, $v \ne 0$ olmak üzere $vv^*$ matrisleri olduğunu gösterin. Ne zaman $vv^* = ww^*$ olur?
2. $A$'nın, $\det X = 0$, $X \ne 0$ olan $\mathbb{R}X$ ışık doğruları üzerindeki etkisini $\zeta = v_1/v_2 \in \mathbb{C} \cup \{\infty\}$ sayısıyla betimleyin.
3. $SL(2, \mathbb{C}) \to SO(1, 3)_0$'ın çekirdeğinin $\{I, -I\}$ olduğunu yeniden gösterin.
:::

::: exercise exr:lcor-wedge {level=2}
$\Lambda^2\mathbb{C}^4$ üzerinde $\omega \wedge \eta = B(\omega, \eta) \, e_1 \wedge e_2 \wedge e_3 \wedge e_4$ olsun.

1. $B$'nin simetrik ve dejenere olmayan bir form olduğunu ve $SL(4, \mathbb{C})$'nin onu koruduğunu gösterin.
2. $SL(4, \mathbb{R})$'den $SO(3, 3)_0$ üzerine, çekirdeği $\{I, -I\}$ olan bir homomorfizma bulunduğunu gösterin.
:::

::: exercise exr:lcor-un-characters {level=2}
$n \ge 1$ olsun. Bütün $\mathfrak{u}(n) \to \mathfrak{u}(1) = i\mathbb{R}$ Lie cebiri homomorfizmalarını bulun. Bunlar için, evrensel örtü grubunu kullanmadan, böyle bir dönüşümün ancak ve ancak $t \mapsto \operatorname{diag}(e^{2\pi it}, 1, \dots, 1)$ ilmeği üzerinde integralleniyorsa $U(n) \to U(1)$'e integrallendiğini ispatlayın. Hangi homomorfizmaları elde edersiniz?
:::

::: exercise exr:lcor-su2-gl2r {level=2}
Her sürekli $SU(2) \to GL(2, \mathbb{R})$ homomorfizmasının aşikâr olduğunu gösterin.
:::

::: exercise exr:lcor-center-sl2 {level=3}
$p \colon \widetilde G \to SL(2, \mathbb{R})$ evrensel örtü olsun. $\widetilde G$'nin merkezinin sonsuz devirli olduğunu ve $\ker p$'yi $2$ indeksiyle içerdiğini gösterin.
:::

::: exercise exr:lcor-automorphisms {level=3}
$G$ basit bağlantılı bir Lie grubu olsun. $\operatorname{Aut}(G)$'nin, Lie cebiri $\operatorname{Der}(\mathfrak{g})$ olan ve $(f, g) \mapsto f(g)$'yi pürüzsüz yapan bir Lie grubu yapısı olduğunu gösterin.
:::

::: exercise exr:lcor-ideal-closed {level=3}
$G$ basit bağlantılı bir Lie grubu ve $\mathfrak{n}$, $\mathfrak{g}$'nin bir ideali olsun. Cebiri $\mathfrak{n}$ olan bağlantılı Lie alt grubunun kapalı ve normal olduğunu gösterin. $G$ yalnızca bağlantılı ise bunun geçersiz olabileceğini bir örnekle gösterin.
:::

::: exercise exr:lcor-heisenberg-not-matrix {level=4 source=birkhoff1936}
$\Gamma$, $\mathrm{Heis}$'in merkezinin aşikâr olmayan ayrık bir alt grubu olsun. $\mathrm{Heis}$ bir matris grubu olduğu hâlde, $\mathrm{Heis}/\Gamma$'nın hiçbir $n$ için $GL(n, \mathbb{C})$'nin bir alt grubuna izomorf olmadığını gösterin.
:::

::: exercise exr:lcor-solvable-subgroups {level=4 source=witte2001}
$G$, cebiri çözülebilir olan basit bağlantılı bir Lie grubu olsun. $G$'nin her bağlantılı Lie alt grubunun kapalı ve basit bağlantılı olduğunu gösterin.
:::

::: exercise exr:lcor-ten-paths {level=2 compute=true}
$D = \operatorname{diag}(3, \frac13)$ olsun ve $0 \le t \le 1$ için $\gamma_j(t) = R(2\pi jt) \, D R(-2\pi j^2t)D^{-1}$ olsun. $\gamma_1, \dots, \gamma_{10}$'un dolanım sayılarını @alg:lcor-winding ile hesaplayın. Sonucu açıklayın. Algoritma $\gamma_{10}$ için $100$ eşit adımla ne verir ve neden?
:::

::: exercise exr:lcor-lean-kernel {level=2 lean=true}
Şunu Lean'de ispatlayın: bütün $x$ kuaterniyonları için $qx\bar q = x$ olan bir $q$ birim kuaterniyonu $1$ ya da $-1$'dir.

```lean
import Mathlib.Algebra.Quaternion
import Mathlib.Basic.Real.Basic

open Quaternion

theorem kernel_conj (q : ℍ[ℝ]) (hq : normSq q = 1)
    (h : ∀ x : ℍ[ℝ], q * x * star q = x) : q = 1 ∨ q = -1 := by
  sorry
```
:::

::: lean exr:lcor-lean-kernel
:::
