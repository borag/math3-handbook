---
title: "Alıştırmalar"
source: content/G12-lie-groups/10-compact-classification/exercises.md
source_hash: "c1d735fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ccls-su6 {level=1}
Lie cebiri $\mathfrak{su}(6)$ olan bağlantılı Lie gruplarını, merkezleri ve temel gruplarıyla listeleyin.
:::

::: exercise exr:ccls-so3-u1 {level=1}
$SO(3) \times U(1)$'in $X_*(T)$ kafesini ve eş köklerini çizin ve $\pi_1$'i bulun.
:::

::: exercise exr:ccls-spin-centers {level=1}
$\mathrm{Spin}(5)$, $\mathrm{Spin}(6)$ ve $\mathrm{Spin}(7)$'nin merkezlerini bulun.
:::

::: exercise exr:ccls-octonion-product {level=1}
$(1 + e_1)(e_2 + e_4)$'ü @fig:ccls-fano ile hesaplayın ve normu kontrol edin.
:::

::: exercise exr:ccls-u3-dual {level=2}
$U(3)$'ün kök verisini yazın ve onun dualine izomorf olduğunu gösterin. @prop:ccls-dual-invariants önermesini onun için kontrol edin.
:::

::: exercise exr:ccls-psu3-dual {level=2}
$SU(3)$ ile $PSU(3) = SU(3)/Z(SU(3))$'ün kök verilerinin birbirinin duali olduğunu gösterin.
:::

::: exercise exr:ccls-small {level=2}
Boyutu en çok $6$ olan bütün kompakt bağlantılı Lie gruplarını ve boyutu en çok $8$ olan bütün basit olanları bulun.
:::

::: exercise exr:ccls-su2-cubed {level=2}
$SU(2)^3$'ün, tek bir merkezî elemanın ürettiği bir alt grupla bölüm gruplarını izomorfizma farkıyla bulun.
:::

::: exercise exr:ccls-outer-sun {level=2}
$n \ge 3$ olsun. $\operatorname{Aut}(SU(n))/\operatorname{Inn}(SU(n))$'nin mertebesinin $2$ olduğunu ve karmaşık eşlenik almanın iç olmadığını gösterin. $n = 2$ için ne değişir?
:::

::: exercise exr:ccls-not-a-group {level=2}
Birim oktonyonların çarpım altında kapalı olduğunu ve terslerinin bulunduğunu, ama bir grup olmadıklarını gösterin. Hiçbir Lie grubunun $S^7$'ye homeomorf olmadığını gösterin.
:::

::: exercise exr:ccls-spin7-s7 {level=2}
$u \in S^6$ için $L_u$, $\mathbb{O}$ üzerindeki $x \mapsto ux$ dönüşümü olsun. $H$, $L_uL_v$ çarpımlarının ürettiği grup olsun. Şunları gösterin:

1. $r_u$, $\mathbb{R}^7$'nin $r_uu = -u$ olan yansıması olmak üzere $L_uL_wL_u^{-1} = -L_{r_uw}$'dir. $O(8)$'de bütün $L_w$'lerle değişmeli olan bir dönüşüm $\pm1$'dir.
2. $H \cong \mathrm{Spin}(7)$'dir ve $H$'nin $1$'i sabit bırakan alt grubu $G_2$'dir. Demek ki $\mathrm{Spin}(7)/G_2$, $S^7$'ye difeomorftur.
:::

::: exercise exr:ccls-trivial-center {level=2}
Merkezi $\{e\}$ olan bir kompakt bağlantılı Lie grubunun, basit kompakt Lie gruplarının bir çarpımı olduğunu gösterin.
:::

::: exercise exr:ccls-weights {level=3}
$G$ kompakt, bağlantılı ve yarı basit olsun. $G$'nin ancak ve ancak $P$'deki her baskın ağırlık $G$'nin indirgenemez bir temsilinin en yüksek ağırlığı ise basit bağlantılı olduğunu gösterin.
:::

::: exercise exr:ccls-aut-group {level=3}
$G$ kompakt, bağlantılı ve yarı basit olsun. $\operatorname{Aut}(G)$'nin sonlu sayıda bileşeni olan bir kompakt Lie grubu olduğunu ve birim bileşeninin $G/Z(G)$ olduğunu gösterin. Bu, bir simit için doğru mudur?
:::

::: exercise exr:ccls-commuting {level=4 source=borel1961}
$G$ kompakt ve basit bağlantılı olsun ve $x, y \in G$ birbiriyle değişmeli olsun. $Z_G(x)$'in bağlantılı olduğunu ve bir maksimal simidin $x$ ile $y$'yi içerdiğini gösterin. Bu, $SO(3)$'te doğru mudur?
:::

::: exercise exr:ccls-triality {level=4 source=baez2002}
$\mathrm{Spin}(8)$'in, mertebesi $3$ olan ve sabit noktaları $G_2$'ye izomorf bir grup oluşturan bir otomorfizması olduğunu gösterin.
:::

::: exercise exr:ccls-lattices {level=2 compute=true}
$A_5$, $D_4$ ve $D_5$ tipleri için $\mathbb{Z}\Phi$ ile $P$ arasındaki her kafes için $\pi_1$'i ve merkezi hesaplayın.
:::

::: exercise exr:ccls-lean {level=2 lean=true}
Kuaterniyonların normunun çarpımsal olduğunu gösterin. Her biri dört tam sayı karesinin toplamı olan iki sayının çarpımının da böyle bir toplam olduğu sonucunu çıkarın. Birinci iddiayı Lean'de ispatlayın.

```lean
import Mathlib.Algebra.Quaternion
import Mathlib.Basic.Real.Basic

open Quaternion

example (a b : ℍ[ℝ]) : normSq (a * b) = normSq a * normSq b := by
  sorry
```
:::

::: lean exr:ccls-lean
:::
