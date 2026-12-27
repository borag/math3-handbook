---
title: "Alıştırmalar"
source: content/G12-lie-groups/03-closed-subgroups/exercises.md
source_hash: "4568de0a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gsub-slopes {level=1}
$T^2 = \mathbb{R}^2/\mathbb{Z}^2$ içinde $(0, 0)$'dan geçen, eğimi $1/2$ olan ve eğimi $\pi$ olan doğruların kapanışlarını bulun. Hangisi bir çemberdir ve uzunluğu nedir?
:::

::: exercise exr:gsub-stiefel-dimensions {level=1}
$V_2(\mathbb{R}^4)$ ve $V_2(\mathbb{C}^3)$'ün boyutlarını bir kez @eq:gsub-stiefel ile, bir kez de $A^*A = I$ denklemlerini sayarak bulun.
:::

::: exercise exr:gsub-su3-so3 {level=1}
$SU(3)/SO(3)$'ün, boyutu $5$ olan kompakt bir manifold olduğunu gösterin. Taban noktasındaki teğet uzayı nedir?
:::

::: exercise exr:gsub-stabilizers-so3 {level=1}
$SO(3)$, $\mathbb{R}^3$ üzerinde etki etsin. $e_3$ vektörünün sabitleyenini ve $\mathbb{R}e_3$ doğrusunun sabitleyenini bulun. İki bölüm uzayı hangi manifoldlardır?
:::

::: exercise exr:gsub-hausdorff {level=2}
$H$, bir $G$ Lie grubunun herhangi bir alt grubu olsun. Bölüm topolojisiyle $G/H$'nin ancak ve ancak $H$ kapalı ise bir Hausdorff uzayı olduğunu gösterin.
:::

::: exercise exr:gsub-connected-quotient {level=2}
$H$, $G$'nin kapalı bir alt grubu olsun. $H$ ve $G/H$ bağlantılı ise $G$'nin bağlantılı olduğunu gösterin. Karşıtı doğru mudur?
:::

::: exercise exr:gsub-complex-structures {level=2}
$\mathbb{R}^4$ üzerinde bir karmaşık yapı, $J^2 = -I$ olan bir $J$ doğrusal dönüşümüdür. $J$'nin ortogonal olmasını istiyoruz. Böyle her $J$ için $\mathbb{R}^4$'ün bir $v, Jv, w, Jw$ tabanı vardır ve $J$ bir yönlendirme belirler. $\mathbb{R}^4$'ün yönlendirmesini veren $J$'lerin uzayının $S^2$'ye difeomorf olduğunu gösterin. Bütün ortogonal $J$'lerin uzayı nedir? İpucu: $J \mapsto Je_1$'i ele alın.
:::

::: exercise exr:gsub-opq-compact {level=2}
@thm:gsub-polar kullanmadan, $O(p) \times O(q)$'nun $O(p, q)$'nun maksimal bir kompakt alt grubu olduğunu gösterin. İpucu: $A$'yı içeren kompakt bir $L \supseteq O(p) \times O(q)$ alt grubu $R = \operatorname{diag}(-I_p, I_q)$ matrisini, dolayısıyla $B = RA^{-1}RA$'yı da içerir. $B$'nin özdeğerlerini bulun.
:::

::: exercise exr:gsub-gl-pi1 {level=2}
Her $n \ge 1$ için $GL(n, \mathbb{R})$'nin birim bileşeninin temel grubunu bulun.
:::

::: exercise exr:gsub-frames {level=2}
$T^1S^2$, $p \in S^2$ ve $v$, $p$'de bir birim teğet vektör olmak üzere $(p, v)$ çiftlerinin kümesi olsun. Bunun $SO(3)$'e difeomorf bir manifold olduğunu ve $(p, v) \mapsto p$ dönüşümünün sürekli bir sağ tersi olmadığını gösterin. Bu, $S^2$ üzerindeki vektör alanları hakkında ne söyler?
:::

::: exercise exr:gsub-so12 {level=2}
$x_0^2 - x_1^2 - x_2^2$ formuyla $\mathbb{R}^{1,2}$ üzerinde $SO(1, 2)$'nin yörüngelerini ve her yörüngedeki bir noktanın sabitleyenini bulun. Birim bileşenin yörüngeleriyle karşılaştırın.
:::

::: exercise exr:gsub-sp-u {level=3}
Gerçek $2n \times 2n$ matrislerin bir grubu olarak görülen $U(n)$'nin, $Sp(2n, \mathbb{R})$'nin maksimal bir kompakt alt grubu olduğunu gösterin. $Sp(2n, \mathbb{R})$'nin bağlantılı olduğu ve $\pi_1(Sp(2n, \mathbb{R})) \cong \mathbb{Z}$ olduğu sonucunu çıkarın. $\dim \mathfrak{p}$'yi bulun.
:::

::: exercise exr:gsub-lagrangian {level=3}
$\mathbb{R}^{2n} = \mathbb{C}^n$'nin bir Lagrange alt uzayı, her $v, w \in L$ için $\operatorname{Im}(v^*w) = 0$ olan, boyutu $n$ olan bir $L$ gerçek alt uzayıdır. Bu alt uzayların $\Lambda(n)$ kümesinin $U(n)/O(n)$ olduğunu ve temel grubunun $\mathbb{Z}$ olduğunu gösterin. İpucu: $SU(n)/SO(n)$ basit bağlantılıdır ve $\det^2$, $\Lambda(n)$ üzerinde tanımlıdır.
:::

::: exercise exr:gsub-transitive-subgroup {level=3}
$H$ ve $L$, kompakt bir $G$ grubunun kapalı alt grupları olsun ve $L$ her $gH$ yan kümesiyle kesişsin. $L/(L \cap H)$'nin $G/H$'ye difeomorf olduğunu gösterin. $G/H$'nin bir küre ve $L \ne G$ olduğu üç örnek verin.
:::

::: exercise exr:gsub-sphere-groups {level=4 source=montgomerysamelson1943}
$SO(n)$, $SU(n)$ ve $Sp(n)$ gruplarından hangileri hangi küreler üzerinde geçişli olarak etki eder?

1. Bunlar $\mathbb{R}^n$, $\mathbb{C}^n$ ve $\mathbb{H}^n$ üzerinde matrislerle etki etsin. Birim küre üzerindeki etki hangi $n \ge 1$ için geçişlidir ve sabitleyenler nelerdir?
2. $Sp(2)$'nin $S^4$ üzerinde geçişli bir etkisini ve sabitleyenini bulun. İpucu: bir $v \in \mathbb{H}^2$ birim vektörü için $2vv^* - I$ matrisini ele alın.
3. Kompakt bağlantılı bir $G$ Lie grubu, $m \ge 3$ olmak üzere $S^m$ üzerinde geçişli olarak etki etsin ve $H$ bir sabitleyen olsun. $H$'nin bağlantılı olduğunu ve $\pi_1(H) \cong \pi_1(G)$ olduğunu gösterin. Bir simidin böyle bir küre üzerinde geçişli olarak etki etmediği sonucunu çıkarın.
:::

::: exercise exr:gsub-arcwise {level=4 source=yamabe1950}
$H$, bir $G$ Lie grubunun şu özellikteki bir alt grubu olsun: her $h \in H$, $c(0) = e$ olan ve değerleri $H$ içinde olan pürüzsüz bir $c \colon [0, 1] \to G$ eğrisi için $c(1)$'dir. $H$'nin $G$'nin bağlantılı bir Lie alt grubu olduğunu gösterin. İpucu: $\mathfrak{h}$, böyle bütün eğrilerin $c'(0)$ vektörlerinin kümesi olsun. Bunun bir alt cebir olduğunu gösterin ve @prop:lgp-subalgebra önermesini kullanın.
:::

::: exercise exr:gsub-cubic-orbits {level=2 compute=true}
$SL(3, \mathbb{R})$, boyutu $10$ olan bir uzay oluşturan $x, y, z$ değişkenli kübik formlar üzerinde etki eder. Şu on formun yörünge boyutlarını hesaplayın: $0$, $x^3$, $x^2y$, $x^3 + y^3$, $xyz$, $x(x^2 + yz)$, $y(x^2 - yz)$, $y^2z - x^3 - x^2z$, $y^2z - x^3$ ve $x^3 + y^3 + z^3$. Bulduğunuz en büyük boyut nedir ve neden daha büyük olamaz?
:::

::: exercise exr:gsub-lean {level=1 lean=true}
Bir topolojik grubun açık bir alt grubunun kapalı olduğunu Lean'de ispatlayın.

```lean
import Mathlib.Topology.Algebra.Group.Basic

example {G : Type*} [Group G] [TopologicalSpace G] [IsTopologicalGroup G]
    (H : Subgroup G) (h : IsOpen (H : Set G)) : IsClosed (H : Set G) := by
  sorry
```
:::

::: lean exr:gsub-lean
:::
