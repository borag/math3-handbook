---
title: Alıştırmalar
source: content/F14-monoidal-categories/10-tannaka-finite-groups/exercises.md
source_hash: "0a21f91b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:tnfg-cyclic-three {level=1}
$\mathbb{C}$ üzerinde $\mathbb{Z}/3$ için $\operatorname{End}(\omega)$'yı sayı üçlüleriyle betimleyin. $(1, 0, 0)$'a $\mathbb{C}[\mathbb{Z}/3]$'ün hangi elemanı karşılık gelir? Hangi üçlüler tensör otomorfizmasıdır?
:::

::: exercise exr:tnfg-klein {level=1}
$\mathbb{C}$ üzerinde $\mathbb{Z}/2 \times \mathbb{Z}/2$ için bütün tensör otomorfizmalarını @sec:tnfg-opening kısmındaki yöntemle bulun.
:::

::: exercise exr:tnfg-trivial {level=1}
$f \colon H \to G$ aşikâr homomorfizma olsun. $f^*$'ı betimleyin. Hangi $G$'ler için tamdır ve hangi $H$'ler için her $W$, bir $f^* V$'nin bir bölümüdür?
:::

::: exercise exr:tnfg-modular {level=2}
$K$'nin karakteristiği $p$ olsun, $G = \mathbb{Z}/p$'nin üreteci $g$ olsun ve $x = g - 1$ olsun.

1. $K[G] = K[x]/(x^p)$ ve $\Delta(x) = x \otimes 1 + 1 \otimes x + x \otimes x$ olduğunu gösterin.
2. $p = 2$ için $\Delta(a) = a \otimes a$, $\varepsilon(a) = 1$ denklemlerini $a = \alpha + \beta x$ için çözün.
:::

::: exercise exr:tnfg-not-natural {level=2}
$K = \mathbb{C}$ ve $\theta_V(v) = \dim(V) \, v$ olsun. Bu ailenin @eq:tnfg-tensor eşitliklerini sağladığını, @eq:tnfg-natural eşitliğini ise sağlamadığını gösterin.
:::

::: exercise exr:tnfg-center {level=2}
$\operatorname{Rep}_K(G)$'nin birim funktörünün doğal endomorfizmalarını bulun. Monoidal olanların, $G$'nin merkezinin elemanları olduğunu gösterin.
:::

::: exercise exr:tnfg-minus-one {level=2}
$K = \mathbb{Q}$ için ve $K = \mathbb{C}$ için $\omega_{-1}(K^{\mathbb{Z}/2})$ hangi cebirdir? Hangi durumda $\omega_{-1} \cong \omega$ olur?
:::

::: exercise exr:tnfg-abelianization {level=2}
$K = \mathbb{C}$ olsun. $\operatorname{Rep}_K(G)$'deki doğruların izomorfizma sınıflarının $\otimes$ altında sonlu bir grup oluşturduğunu ve bu grubun $G/[G, G]$'yi izomorfizma farkıyla belirlediğini gösterin. $S_3$ için ne elde edersiniz?
:::

::: exercise exr:tnfg-count {level=2}
Kaç tane $F \colon \operatorname{Rep}_K(S_3) \to \operatorname{Rep}_K(\mathbb{Z}/2)$ güçlü monoidal funktörü, monoidal funktörler olarak $\omega_H \circ F = \omega_G$ eşitliğini sağlar? Monoidal izomorfizma farkıyla kaç tane vardır?
:::

::: exercise exr:tnfg-alpha-p {level=2}
@ex:tnfg-not-group içindeki madde 1'deki $K[y]/(y^p)$ Hopf cebirinin tek grup benzeri elemanının $1$ olduğunu gösterin.
:::

::: exercise exr:tnfg-infinite {level=2}
$K$ cebirsel kapalı olsun. $\mathbb{Z}$'nin bir $V$ temsili, tersinir bir $T$ dönüşümüyle birlikte bir uzaydır ve $V$, üzerlerinde $T - \lambda$'nın nilpotent olduğu $V_\lambda$ uzaylarının toplamıdır. $\theta_V$, $V_\lambda$ üzerinde $\lambda$ olsun. $\theta$'nın, unutkan funktörün bir tensör otomorfizması olduğunu ve bir tam sayının etkisi olmadığını gösterin.
:::

::: exercise exr:tnfg-determines {level=2}
$K$ cebirsel kapalı, $F \colon \operatorname{Rep}_K(G) \to \operatorname{Rep}_K(H)$ da takaslar için $K$-doğrusal örgülü bir denklik olsun. $G \cong H$ olduğunu gösterin.
:::

::: exercise exr:tnfg-lean {level=2 lean=true}
Boşlukları `MonoidAlgebra.isGroupLikeElem_iff_mem_range_of` ile ve Mathlib'deki Tannaka teoremi olan `TannakaDuality.FiniteGroup.equiv` ile doldurun.

```lean
import Mathlib.RepresentationTheory.Tannaka
import Mathlib.RingTheory.Bialgebra.MonoidAlgebra

open CategoryTheory TannakaDuality
universe u

example {K G : Type*} [Field K] [Group G] (a : MonoidAlgebra K G)
    (h : IsGroupLikeElem K a) : ∃ g, MonoidAlgebra.of K G g = a := by
  sorry

noncomputable example {K G H : Type u} [Field K]
    [Group G] [Finite G] [Group H] [Finite H]
    (e : Aut (FiniteGroup.forget K G) ≃* Aut (FiniteGroup.forget K H)) :
    G ≃* H :=
  sorry
```
:::

::: exercise exr:tnfg-subcategories {level=3}
$N$ ve $N'$, $G$'nin normal alt grupları olsun. $\mathcal{D}_N \cap \mathcal{D}_{N'}$'ye ve @prop:tnfg-normal içindeki türden olup $\mathcal{D}_N$ ile $\mathcal{D}_{N'}$'yi içeren en küçük kategoriye hangi normal alt gruplar karşılık gelir?
:::

::: exercise exr:tnfg-faithful {level=3}
$V$, $G$'nin, üzerinde yalnızca $1$'in birim dönüşüm olarak etki ettiği bir temsili olsun. $G$'nin her indirgenemez temsilinin, $n \geq 0$ olan bir $V^{\otimes n}$'nin bir alt temsiline izomorf olduğunu gösterin.
:::

::: exercise exr:tnfg-g-sets {level=3}
$K$ cebirsel kapalı olsun. Üzerinde $G$'nin etki ettiği sonlu bir $X$ kümesi için, $(gf)(x) = f(g^{-1} x)$ ile $K^X$ fonksiyonları $\operatorname{Rep}_K(G)$'de değişmeli bir cebirdir. $\operatorname{Rep}_K(G)$'deki hangi değişmeli $B$ cebirleri bu yolla ortaya çıkar? Böyle cebirlerin homomorfizmaları nelerdir?
:::

::: exercise exr:tnfg-sweedler {level=3}
$K$'nin karakteristiği 2'den farklı, $H$ de Sweedler cebiri (@ex:hpfm-sweedler) olsun. $H$ sol modülünün ayrışmaz direkt toplam terimlerini bulun. Sonra $\mathsf{mod}_H$ için $\operatorname{Aut}^{\otimes}(\omega)$'nın iki elemanı olduğunu gösterin. Unutkan funktörleri koruyan bir $\mathsf{mod}_H \to \operatorname{Rep}_K(G)$ monoidal denkliği neden yoktur?
:::

::: exercise exr:tnfg-all-fibre {level=3}
$K$'nin karakteristiği 2'den farklı olsun. $\operatorname{Rep}_K(\mathbb{Z}/2)$ üzerindeki her $\omega'$ lif funktörünün bir $\omega_d$'ye izomorf olduğunu gösterin. $\omega'(L)$'de bir $l \neq 0$ vektörüyle başlayın.
:::

::: exercise exr:tnfg-quaternions {level=3}
$K$'nin karakteristiği 2'den farklı ve $G = \mathbb{Z}/2 \times \mathbb{Z}/2$ olsun. Her $V$, üzerlerinde $(1, 0)$'ın $(-1)^i$ ile, $(0, 1)$'in $(-1)^j$ ile etki ettiği $V_{ij}$ parçalarının toplamıdır. $\omega'$, $v \in V_{ij}$ ve $w \in W_{kl}$ için $\varphi(v \otimes w) = (-1)^{jk} v \otimes w$ ile unutkan funktör olsun. $\omega'$'nün bir lif funktörü olduğunu, $\omega'(K^G)$'nin bir matris cebiri olduğunu ve $\omega' \not\cong \omega$ olduğunu gösterin.
:::

::: exercise exr:tnfg-cyclic-fibre {level=4 source=delignemilne1982}
$K$ ilkel bir $n$. dereceden birim kök içersin. $\operatorname{Rep}_K(\mathbb{Z}/n)$ üzerindeki lif funktörlerinin izomorfizma sınıflarının $K^\times / (K^\times)^n$'nin elemanlarına karşılık geldiğini gösterin. $\omega'(K^{\mathbb{Z}/n})$ hangi cebirdir?
:::

## Konuşalım

- Öğretin: bir temsilin bir vektörünün neden bütün aileyi belirlediğini @fig:tnfg-evaluate ile açıklayın.
- Bir arkadaşınız şöyle diyor: $G$'nin temsillerinden $G$ hakkında bilinebilecek her şey, karakter tablosudur. Ona ne dersiniz?
- Proje: `tannaka` paketini $\mathbb{F}_5$ üzerinde $D_4$ ve $Q_8$ için kullanın. Program farkı nasıl görür?
