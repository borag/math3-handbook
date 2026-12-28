---
title: Alıştırmalar
source: content/F14-monoidal-categories/11-tannakian-categories/exercises.md
source_hash: "512462d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:tnag-product {level=1}
$\mathcal{O}(\mathbb{G}_a \times \mathbb{G}_m) = K[x, y, y^{-1}]$ üzerindeki $\Delta$, $\varepsilon$ ve $S$'yi yazın. Sonra bunu, aynı noktalar üzerindeki $(r, t)(r', t') = (r + t r', t t')$ grup işlemi için yapın.
:::

::: exercise exr:tnag-gm-gm {level=1}
Bir cisim üzerinde her $\mathbb{G}_m \to \mathbb{G}_m$ homomorfizmasının tam olarak bir $n$ tam sayısı için $t \mapsto t^n$ olduğunu gösterin. Bunların hangileri kapalı gömmedir?
:::

::: exercise exr:tnag-mu-real {level=1}
$\mu_n$'nin $\mathbb{R}$ üzerindeki ve $e^2 = 0$ olan $\mathbb{R}[e]$ üzerindeki noktalarını bulun.
:::

::: exercise exr:tnag-ga-gm {level=1}
Bir $K$ cismi için $K[x] = \mathcal{O}(\mathbb{G}_a)$'nın tek grup benzeri elemanının $1$ olduğunu gösterin. Hangi $\mathbb{G}_a \to \mathbb{G}_m$ homomorfizmaları vardır?
:::

::: exercise exr:tnag-mu-reps {level=2}
$K$ herhangi bir cisim, $\rho$ da $\mathcal{O}(\mu_n)$'nin $V$ üzerinde bir koetkisi olsun. $\rho(v) = \sum_{i \in \mathbb{Z}/n} E_i(v) \otimes x^i$ yazın. Bir koetkinin yasalarından, $E_i$'lerin bir $\mathbb{Z}/n$-derecelendirmesinin izdüşümleri olduğunu gösterin. Bu neden $K$ içinde bir birim kök gerektirmez?
:::

::: exercise exr:tnag-ga-ga {level=2}
Karakteristiği 0 olan bir $K$ cismi üzerinde ve karakteristiği $p$ olan bir cisim üzerinde bütün $\mathbb{G}_a \to \mathbb{G}_a$ homomorfizmalarını bulun.
:::

::: exercise exr:tnag-alpha-reps {level=2}
$K$'nin karakteristiği $p > 0$ olsun. $\alpha_p$'nin bir temsilinin, $N^p = 0$ olan bir $N$ doğrusal dönüşümüyle birlikte bir uzay olduğunu gösterin. Karakteristik 0'da $\mathbb{G}_a$ için ne elde edersiniz?
:::

::: exercise exr:tnag-filtered {level=2}
Bir nesne, bir $F \subseteq V$ alt uzayıyla birlikte sonlu boyutlu bir $V$ uzayıdır. Bir morfizma, $f(F) \subseteq F'$ olan bir $f$ doğrusal dönüşümüdür. Bu kategorinin bir Abel kategorisi olmadığını gösterin. Neden @thm:tnag-deligne-milne ile bir çelişki yoktur?
:::

::: exercise exr:tnag-finite-order {level=2}
$K$, karakteristiği 0 olan cebirsel kapalı bir cisim olsun. $V$ sonlu boyutlu ve $f$, mertebesi sonlu, tersinir bir doğrusal dönüşüm olmak üzere, $(V, f)$ ikililerinin kategorisinin grubunu bulun. Bu grup cebirsel midir?
:::

::: exercise exr:tnag-gm-generators {level=2}
$V$, $\mathbb{G}_m$'nin, dereceleri $n_1, \dots, n_r$ olan bir temsili olsun. Ne zaman bir tensör üretecidir?
:::

::: exercise exr:tnag-lean {level=2 lean=true}
$K[x, x^{-1}] \to R$ homomorfizmalarının, gruplar olarak, $R$'nin tersinir elemanları olduğunu gösterin. Mathlib'de `WithConv` evrişim çarpımını işaretler. `AddMonoidAlgebra.liftMulEquiv` kullanın.

```lean
import Mathlib.RingTheory.Bialgebra.MonoidAlgebra
import Mathlib.Algebra.Polynomial.Laurent

open LaurentPolynomial

noncomputable example {K R : Type*} [Field K] [CommRing R] [Algebra K R] :
    WithConv (K[T;T⁻¹] →ₐ[K] R) ≃* Rˣ :=
  sorry
```
:::

::: exercise exr:tnag-dimension-two {level=3}
$K$, karakteristiği 2 olan bir cisim olsun. $K$ üzerinde boyutu 2 olan değişmeli Hopf cebirlerinin, izomorfizma farkıyla, tam olarak üç tane olduğunu gösterin. Bunlar hangi gruplardır?
:::

::: exercise exr:tnag-integers-real {level=3}
$G$, $\mathbb{Z}$'nin $\mathbb{R}$ üzerindeki sonlu boyutlu temsillerinin kategorisinin grubu olsun. $G(\mathbb{R})$'nin, bir $r$ gerçek sayısı ile $\chi(\bar{\lambda}) = \overline{\chi(\lambda)}$ olan bir $\chi \colon \mathbb{C}^\times \to \mathbb{C}^\times$ homomorfizmasından oluşan $(r, \chi)$ ikililerinin grubu olduğunu gösterin.
:::

::: exercise exr:tnag-base-change {level=3}
$\mathcal{T}_{\mathbb{C}}$, $\mathcal{T}$'nin (@sec:tnag-tannakian), $\mathcal{T}$ içinde $\iota^2 = -1$ olan bir $\iota$ endomorfizmasıyla birlikte $V$ nesnelerinin kategorisi olsun. Bunun, sonlu boyutlu $\mathbb{Z}$-dereceli karmaşık uzayların kategorisine denk olduğunu gösterin. $\iota(x, y) = (-y, x)$ ile $X \oplus X$'ten hangi nesneyi elde edersiniz ve endomorfizmaları nelerdir?
:::

::: exercise exr:tnag-unipotent {level=4 source=milne2017}
$G$, bir cisim üzerinde bir afin grup şeması ve $A = \mathcal{O}(G)$ olsun. Şunların denk olduğunu gösterin.

1. Sonlu boyutlu her $V \neq 0$ temsilinin $\rho(v) = v \otimes 1$ olan bir $v \neq 0$ vektörü vardır.
2. $A$, $\Delta(C_r) \subseteq \sum_{i = 0}^r C_i \otimes C_{r - i}$ olan $K = C_0 \subseteq C_1 \subseteq \dots$ alt uzaylarının birleşimidir.

Böyle bir $G$'ye *unipotent* denir. Karakteristik 0'da $\mathbb{G}_a$ için $C_r$'leri bulun.
:::

## Konuşalım

- Öğretin: bir grup şemasının neden cisimler üzerindeki noktalarından daha fazlası olduğunu $\mu_3$ ile açıklayın.
- Proje: birçok $n$ ve $p$ için $\mu_n$'nin $\mathbb{F}_p$ üzerindeki noktalarını saymak üzere `groupschemes` paketini kullanın. Bir formül tahmin edin ve onu ispatlayın.
