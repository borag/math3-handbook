---
title: Alıştırmalar
source: content/F14-monoidal-categories/04-hopf-algebras/exercises.md
source_hash: "3395f768"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hpfm-counit {level=1}
$\varepsilon$ ve $\varepsilon'$, $C$ üzerindeki aynı $\Delta$ koçarpımı için kobirimler olsun. $\varepsilon = \varepsilon'$ olduğunu gösterin.
:::

::: exercise exr:hpfm-ordinal-count {level=1}
1. $\mathsf{Ord}$'da 15 tane $4 \to 3$ morfizması olduğunu gösterin.
2. $n \ge 1$ için $m \to n$ morfizmalarının sayısını bulun.
:::

::: exercise exr:hpfm-two-variables {level=1}
$x$ ve $y$ ilkel olmak üzere, $K[x, y]$ içinde $\Delta(x^2 y)$'yi hesaplayın.
:::

::: exercise exr:hpfm-cocommutative {level=1}
$G$ sonlu bir grup olsun. $K[G]$'nin kodeğişmeli olduğunu ve $K^G$'nin ancak ve ancak $G$ bir Abel grubu ise kodeğişmeli olduğunu gösterin.
:::

::: exercise exr:hpfm-matrix-dual {level=2}
$C$, @ex:hpfm-coalgebras örneğindeki $n \times n$ matrislerin kocebiri olsun. Evrişimle $C^*$'ın $M_n(K)$ cebirine izomorf olduğunu gösterin.
:::

::: exercise exr:hpfm-maps {level=2}
1. Bir $f \colon C \to D$ kocebir morfizmasının $G(C)$'yi $G(D)$'ye gönderdiğini gösterin.
2. $G$ ve $H$ birer grup olsun. $K[G] \to K[H]$ bicebir dönüşümlerinin $G \to H$ homomorfizmalarına karşılık geldiğini gösterin.
:::

::: exercise exr:hpfm-functions {level=2}
$M$ sonlu bir monoid olsun.

1. $K^M$'nin $\Delta(f)(m, n) = f(mn)$ ve $\varepsilon(f) = f(1)$ ile bir bicebir olduğunu gösterin.
2. Grup benzeri elemanlarını bulun. $M$'den, çarpmasıyla alınan $K$'ye en çok $|M|$ homomorfizma olduğu sonucunu çıkarın.
:::

::: exercise exr:hpfm-matrices {level=2}
$n \ge 2$ olsun. $M_n(K)$'nin hiçbir bicebir yapısı olmadığını gösterin.
:::

::: exercise exr:hpfm-matrix-functions {level=2}
$A = K[x_{ij}]$, $n^2$ değişkenli polinom cebiri olsun.

1. $\Delta(x_{ij}) = \sum_k x_{ik} \otimes x_{kj}$ ve $\varepsilon(x_{ij}) = \delta_{ij}$'nin $A$'yı bir bicebir yaptığını gösterin.
2. $\det(x_{ij})$'nin grup benzeri olduğunu gösterin. $A$'nın bir Hopf cebiri olmadığı sonucunu çıkarın.
:::

::: exercise exr:hpfm-sl2 {level=2}
$A = K[a, b, c, d] / (ad - bc - 1)$ olsun; koçarpımı, satırları $(a, b)$ ve $(c, d)$ olan matris için @exr:hpfm-matrix-functions alıştırmasındaki koçarpım olsun. $A$'nın bir bicebir olduğunu gösterin, $S$'yi üreteçler üzerinde bulun ve @eq:hpfm-antipode eşitliğini kontrol edin.
:::

::: exercise exr:hpfm-dimension-two {level=2}
$H$, $\mathbb{C}$ üzerinde boyutu 2 olan bir Hopf cebiri olsun. $H \cong \mathbb{C}[\mathbb{Z}/2]$ olduğunu gösterin. ($\varepsilon$'un çekirdeği boyutu 1 olan bir idealdir. İçinden bir $x$ alın ve $\Delta(x)$'i bir bilinmeyen sayıyla yazın.)
:::

::: exercise exr:hpfm-lean {level=2 lean=true}
@thm:hpfm-antipode ispatında $L$ ve $R$ dönüşümleri, evrişim altında $\mu$'nün tersleridir. Bunu verilmiş kabul edin ve $S(xy) = S(y) S(x)$ olduğunu Lean'de ispatlayın. Mathlib'de `toConv f`, evrişim cebirinin bir elemanı olarak alınan $f$ doğrusal dönüşümüdür.

```lean
import Mathlib.RingTheory.HopfAlgebra.Convolution

open HopfAlgebra LinearMap TensorProduct WithConv

example {K H : Type*} [Field K] [Ring H] [HopfAlgebra K H]
    (hL : toConv (antipode K ∘ₗ mul' K H) * toConv (mul' K H) = 1)
    (hR : toConv (mul' K H) * toConv (mul' K H ∘ₗ
      map (antipode K) (antipode K) ∘ₗ (TensorProduct.comm K H H).toLinearMap) = 1)
    (x y : H) : antipode K (x * y) = antipode K y * antipode K x := by
  sorry
```
:::

::: exercise exr:hpfm-grouplike-taft {level=3}
$H_{n, q}$'nun grup benzeri elemanlarının $1, g, \dots, g^{n - 1}$ olduğunu gösterin.
:::

::: exercise exr:hpfm-frobenius-unique {level=3}
$A$, formu $\tau$ olan bir Frobenius cebiri olsun. @thm:hpfm-frobenius içindeki madde 3'teki gibi yalnız bir koçarpım olduğunu gösterin.
:::

::: exercise exr:hpfm-sub-bialgebra {level=3}
$H$ bir Hopf cebiri, $B \subseteq H$ de $\Delta(B) \subseteq B \otimes B$ olan sonlu boyutlu bir alt cebir olsun. $S(B) \subseteq B$ olduğunu, dolayısıyla $B$'nin bir Hopf cebiri olduğunu gösterin. $H = K[G]$ için bu, gruplar üzerine hangi önermedir?
:::

::: exercise exr:hpfm-commutative-pictures {level=4 source=kassel1995}
$H$, simetrik bir monoidal kategoride $\mu \circ \sigma = \mu$ olan bir Hopf monoidi olsun. $S \circ S = 1_H$ olduğunu, eleman kullanmadan, bir resim zinciriyle ispatlayın. Dual sonucu ifade edin ve neden yeni bir ispat gerekmediğini açıklayın.
:::

## Konuşalım

- Öğretin: bir kümenin neden yalnız bir yolla kopyalanabildiğini ve bir vektör uzayının neden birçok koçarpımı olduğunu bir arkadaşınıza açıklayın. Bir madenî paranın iki yüzünü önce bir küme olarak, sonra taban vektörleri olarak kullanın.
- Bir grup, bir çarpım ve bir birimle verilebilir ve o zaman ters bir özelliktir. Bir Hopf cebirinin hangi parçaları veri, hangileri özelliktir?
- Proje: Go paketini, bir bicebirin antipodunu kayma dönüşümünden bulacak şekilde genişletin. Onu 3 elemanlı bütün monoidlerin monoid cebirlerinde test edin.
