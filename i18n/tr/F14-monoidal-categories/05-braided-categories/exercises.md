---
title: Alıştırmalar
source: content/F14-monoidal-categories/05-braided-categories/exercises.md
source_hash: "4bc9bcf4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:brcr-four-braids {level=1}
$s_1 s_2 s_3$, $s_1 s_2^{-1} s_1 s_2^{-1}$, $s_2^2$ ve $s_1 s_3^{-1} s_2$'nin üs toplamını ve $S_4$ içindeki permütasyonunu bulun.
:::

::: exercise exr:brcr-unit-strict {level=1}
$\mathcal{C}$ katı bir örgülü monoidal kategori olsun. $\sigma_{A, I} = 1_A$ olduğunu doğrudan @eq:brcr-hexagons eşitliklerinden gösterin.
:::

::: exercise exr:brcr-klein-signs {level=1}
$\mathbb{Z}/2 \times \mathbb{Z}/2$'nin, $\mathbb{Q}^\times$ içindeki değerleri $\pm 1$ olan 16 bikarakteri olduğunu gösterin. Bunlardan kaçı simetri verir?
:::

::: exercise exr:brcr-conjugate {level=1}
$s_1$ ve $s_2$'nin $B_3$ içinde eşlenik olduğunu gösterin.
:::

::: exercise exr:brcr-inverse-braiding {level=2}
$\sigma$, $\mathcal{C}$'nin bir örgüsü olsun. $\bar\sigma_{A, B} = \sigma_{B, A}^{-1}$'in de bir örgü olduğunu ve ancak ve ancak $\sigma$ bir simetri ise $\bar\sigma = \sigma$ olduğunu gösterin.
:::

::: exercise exr:brcr-abelianized {level=2}
$n \ge 2$ olsun. $B_n$'nin değişmelileştirmesinin $\mathbb{Z}$'ye izomorf olduğunu gösterin.
:::

::: exercise exr:brcr-pure-three {level=2}
$N$, $B_3 \to S_3$'ün çekirdeği olsun. $s_1^2$, $s_2^2$ ve $s_2 s_1^2 s_2^{-1}$'in $N$'nin üç farklı elemanı olduğunu ve $N$'nin indeksinin 6 olduğunu gösterin.
:::

::: exercise exr:brcr-two-three {level=2}
$B_3$ içinde $a = s_1 s_2 s_1$ ve $b = s_1 s_2$ olsun. $a^2 = b^3$ olduğunu ve bu elemanın merkezî olduğunu gösterin. $B_3$'ün sunumunun $\langle a, b \mid a^2 = b^3 \rangle$ olduğunu gösterin.
:::

::: exercise exr:brcr-opposite {level=2}
$(M, \mu, \eta)$ bir örgülü monoidal kategoride bir monoid olsun. $\mu \circ \sigma_{M, M}$ ve $\mu \circ \sigma_{M, M}^{-1}$'in $M$ üzerinde, birimi $\eta$ olan birleşmeli çarpımlar olduğunu gösterin.
:::

::: exercise exr:brcr-super-tensor {level=2}
$K$ içinde $2 \neq 0$ olsun ve $A = K[x] / (x^2 - 1)$ olsun; burada $x$'in paritesi tektir. $\mathsf{sVect}_K$ içinde oluşturulan $A \otimes A$'nın $M_2(K)$ cebirine izomorf olduğunu gösterin. Takasla ne elde edersiniz?
:::

::: exercise exr:brcr-deterministic {level=2}
@ex:brcr-coin içindeki deterministik morfizmaların, kümeler arasındaki dönüşümler olduğunu gösterin.
:::

::: exercise exr:brcr-lean {level=2 lean=true}
Yang-Baxter denklemini Lean'de `yang_baxter` lemması olmadan ispatlayın. İkisi de `BraidedCategory` ad alanında olan `braiding_naturality_right` lemmasını ve `braiding_tensor_right_hom` altıgenini kullanın.

```lean
import Mathlib.CategoryTheory.Monoidal.Braided.Basic
open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] [BraidedCategory C] (X Y Z : C) :
    (α_ X Y Z).inv ≫ (β_ X Y).hom ▷ Z ≫ (α_ Y X Z).hom ≫ Y ◁ (β_ X Z).hom ≫
      (α_ Y Z X).inv ≫ (β_ Y Z).hom ▷ X ≫ (α_ Z Y X).hom =
    X ◁ (β_ Y Z).hom ≫ (α_ X Z Y).inv ≫ (β_ X Z).hom ▷ Y ≫ (α_ Z X Y).hom ≫
      Z ◁ (β_ X Y).hom := by
  sorry
```
:::

::: exercise exr:brcr-center-count {level=2 compute=true}
`braids` paketinin `FromPerms` ve `Center` fonksiyonlarını kullanın. $D_4$ ve $Q_8$ için merkezlerin her ikisinin de 22 basit nesnesi olduğunu gösterin.
:::

::: exercise exr:brcr-weighted-flip {level=3}
$V = K^2$ olsun ve dört $q_{ij} \in K^\times$ sayısıyla $c(e_i \otimes e_j) = q_{ij} \, e_j \otimes e_i$ olsun.

1. $V^{\otimes 3}$ üzerinde $c_1 c_2 c_1 = c_2 c_1 c_2$ olduğunu gösterin. Ne zaman $c^2 = 1$ olur?
2. Bir $G$ grubu ve $\mathsf{Vect}_K(G)$ üzerinde, $V$'nin bir derecelenmesi için $c = \sigma_{V, V}$ olan bir örgü bulun.
:::

::: exercise exr:brcr-quadratic {level=3}
$\chi$ ve $\chi'$, $\mathbb{Z}/3$'ün, değerleri $\mathbb{C}^\times$ içinde olan bikarakterleri, $F$ de iki örgülü kategori arasında bir doğrusal örgülü denklik olsun.

1. $\mathbb{Z}/3$'ün, bütün $a$ için $\chi'(\varphi(a), \varphi(a)) = \chi(a, a)$ olan bir $\varphi$ otomorfizması olduğunu gösterin.
2. @ex:brcr-z3 içindeki üç örgüden herhangi ikisinin bu anlamda denk olmadığını gösterin.
:::

::: exercise exr:brcr-center-double {level=3}
$\mathcal{C}$ bir örgülü monoidal kategori olsun. $A \mapsto (A, \sigma_{A, -})$ ve $A \mapsto (A, \sigma_{-, A}^{-1})$'in iki tam sadık monoidal $\mathcal{C} \to \mathcal{Z}(\mathcal{C})$ funktörü verdiğini gösterin. Bunların her biri $\mathcal{C}$ üzerindeki hangi örgüler için örgülüdür?
:::

::: exercise exr:brcr-faithful {level=4 compute=true source=kasselturaev2008}
1. $B_2$'nin $F_2$ üzerindeki Artin etkisinin sadık olduğunu gösterin.
2. $s_1, s_2$ harfleriyle, uzunluğu en çok 6 olan 127 sözcük vardır. Bunlardan $F_3$ üzerindeki etkisi aynı olan herhangi ikisinin $B_3$ içinde eşit olduğunu bir programla gösterin.
:::

## Konuşalım

- *Öğretin.* Bir arkadaşınıza iki iple, bir çift çaprazlamanın aşikâr olmadığını gösterin ve bunun $\sigma_{A, B}$ içeren bir formül için ne anlama geldiğini açıklayın.
- Bir resim ne zaman hangi ipin önde olduğu bilgisine ihtiyaç duyar?
- Proje: Go paketini, iki ip örgüsünün eşit olup olmadığına Artin'in etkisiyle karar verecek biçimde genişletin. Onu rastgele sözcükler üzerinde test edin.
