---
title: "Alıştırmalar"
source: content/G12-lie-groups/08-maximal-tori/exercises.md
source_hash: "97ecfdd7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mtor-so4 {level=1}
$SO(4)$'ün bir $T$ maksimal simidini ve Weyl grubunun her elemanı için $N(T)$'de bir matris verin.
:::

::: exercise exr:mtor-seven-cycle {level=1}
$\mathbb{R}^7$'nin bir permütasyon matrisi, koordinatları uzunluğu $7$ olan tek bir devirle yerinden oynatır. Açılarını bulun.
:::

::: exercise exr:mtor-diag-i {level=1}
$A = \operatorname{diag}(i, -i)$ ve $A^{-1}$'in $SU(2)$'de eşlenik olduğunu gösterin ve $gAg^{-1} = A^{-1}$ olan bir $g$ bulun.
:::

::: exercise exr:mtor-product-rank {level=1}
$U(3) \times Sp(2) \times SO(7)$'nin rankını ve Weyl grubunun mertebesini bulun.
:::

::: exercise exr:mtor-independent {level=2}
$1, x_1, \dots, x_r$, $\mathbb{Q}$ üzerinde bağımsız olmak üzere, $t = \exp(2\pi i\sum_j x_jH_j)$ @thm:mtor-kronecker teoremindeki gibi olsun. $T$ üzerindeki her sürekli $f$ için $\frac1N\sum_{n=1}^N f(t^n) \to \int_T f$ olduğunu gösterin. $f = e^\lambda$ ile başlayın. $t$'nin bir topolojik üreteç olduğu sonucunu yeniden çıkarın.
:::

::: exercise exr:mtor-powers {level=2}
$G$ kompakt bağlantılı bir Lie grubu ve $k \ge 1$ olsun. Her $x \in G$'nin, bir $y \in G$ için $y^k$ olduğunu gösterin. $\operatorname{diag}(-2, -\frac12)$'nin $SL(2, \mathbb{R})$'de karekökü olmadığını gösterin.
:::

::: exercise exr:mtor-abelian-so3 {level=2}
$SO(3)$'ün bütün maksimal değişmeli alt gruplarını bulun. Bunlar bağlantılı olmayabilir.
:::

::: exercise exr:mtor-weyl-even {level=2}
$SO(2n)$'yi, son taban vektörünü sabit bırakan grup olarak $SO(2n + 1)$'e gömün. $SO(2n)$'nin Weyl grubunu, kökler olmadan, $SO(2n + 1)$'inkinden bulun.
:::

::: exercise exr:mtor-trivial-weyl {level=2}
$G$, $N(T) = T$ olan bir $T$ maksimal simidi bulunan kompakt bir Lie grubu olsun. $G$'nin bağlantılı olduğunu varsaymıyoruz. $G = T$ olduğunu gösterin.
:::

::: exercise exr:mtor-fixed-points {level=2}
$T$ grubu $G/T$'ye $s \cdot gT = sgT$ ile etki eder. Sabit noktaların, $n \in N(T)$ olan $nT$ yan kümeleri olduğunu gösterin. $SU(2)/T = S^2$ için bunlar hangi noktalardır?
:::

::: exercise exr:mtor-order-two {level=2}
$SU(4)$'te ve $SO(5)$'te mertebesi $2$ olan elemanların eşlenik sınıflarını bulun.
:::

::: exercise exr:mtor-full-rank {level=2}
$H$, kompakt bağlantılı bir $G$ Lie grubunun kapalı bağlantılı bir alt grubu olsun ve $H$ ile $G$'nin rankı aynı olsun. $Z(G) \subseteq H$ olduğunu gösterin. Rankın daha küçük olduğu ve bunun yanlış olduğu bir örnek verin.
:::

::: exercise exr:mtor-hunt {level=3}
$\mathfrak{t}$ ve $\mathfrak{t}'$, kompakt bir $G$ Lie grubunun Lie cebirinin maksimal değişmeli alt cebirleri olsun.

1. Yalnızca $\mathfrak{t}$'nin elemanlarıyla değişmeli olan bir $H_0 \in \mathfrak{t}$ bulunduğunu gösterin.
2. $X \in \mathfrak{g}$ olsun ve $X'$, $\operatorname{Ad}(G)X$ yörüngesinin $H_0$'a en yakın bir noktası olsun. $X' \in \mathfrak{t}$ olduğunu gösterin.
3. Bir $g \in G$ için $\operatorname{Ad}(g)\mathfrak{t}' = \mathfrak{t}$ olduğu sonucunu çıkarın. Bu, @thm:mtor-conjugacy teoreminin 2. maddesinin ikinci bir ispatıdır.
:::

::: exercise exr:mtor-generator-fixed {level=3}
$G$ kompakt ve bağlantılı olsun ve $x \in G$ için $f_x(gT) = xgT$ olsun.

1. $T$'nin bir $t$ topolojik üretecinin $G/T$ üzerinde tam olarak $|W|$ sabit noktası olduğunu ve her birinde $1 - df_t$'nin tersinir ve determinantının pozitif olduğunu gösterin.
2. Düzenli bir $x$ için ve tekil bir $x$ için $f_x$'in kaç sabit noktası vardır?
:::

::: exercise exr:mtor-commutator {level=4 source=goto1949}
$G$, merkezi sonlu olan kompakt bağlantılı bir Lie grubu olsun. $w = s_{\alpha_1} \cdots s_{\alpha_\ell}$, bir tabanın yansımalarının çarpımı olsun. $w$'nin, $i\mathfrak{t}$'nin $0$'dan başka hiçbir vektörünü sabit bırakmadığını gösterin. $G$'nin her elemanının bir $aba^{-1}b^{-1}$ komütatörü olduğu sonucunu çıkarın.
:::

::: exercise exr:mtor-maximal-rank {level=4 source=boreldesiebenthal1949}
$G = SU(n)$ ve $G = Sp(2)$ için, $G$ ile aynı ranklı kapalı bağlantılı alt grupları, eşleme farkıyla, bulun.
:::

::: exercise exr:mtor-random-angles {level=2 compute=true}
$SO(5)$'in $10\,000$ rastgele elemanının $\pi \ge \theta_1 \ge \theta_2 \ge 0$ açılarını hesaplayın ve onları $T/W$ üçgeninin noktaları olarak çizin. Hangi kenarların yakınında az nokta vardır? Bunu @prop:mtor-singular-codimension ile açıklayın.
:::

::: exercise exr:mtor-lean {level=2 lean=true}
$P$, sonlu bir $G$ grubunun değişmeli bir Sylow alt grubu ve $s, t \in P$, $G$'de eşlenik olsun. $P$'yi normalleyen bir $n$ ile $t = nsn^{-1}$ olduğunu gösterin. @prop:mtor-conjugate-in-t ile karşılaştırın. Bunu Lean'de ispatlayın.

```lean
import Mathlib.GroupTheory.Transfer

example {G : Type*} [Group G] [Finite G] {p : ℕ} [Fact p.Prime] (P : Sylow p G)
    (hP : ∀ a ∈ P, ∀ b ∈ P, a * b = b * a) (s t g : G) (hs : s ∈ P) (ht : t ∈ P)
    (h : t = g * s * g⁻¹) :
    ∃ n ∈ Subgroup.normalizer (P : Set G), t = n * s * n⁻¹ := by
  sorry
```
:::

::: lean exr:mtor-lean
:::
