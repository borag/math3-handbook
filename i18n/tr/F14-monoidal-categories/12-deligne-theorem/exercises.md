---
title: Alıştırmalar
source: content/F14-monoidal-categories/12-deligne-theorem/exercises.md
source_hash: "109834b1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dlgn-shapes-of-three {level=1}
Karakteristik 0'da $\dim X = 4$ olsun. $\lambda = (3)$, $(2, 1)$ ve $(1^3)$ için $\dim S_\lambda(X)$'i hesaplayın ve @eq:dlgn-schur-decomposition formülünü bulduğunuz sayılarla kontrol edin.
:::

::: exercise exr:dlgn-powers-of-a-cycle {level=1}
$c \in S_n$, uzunluğu $n$ olan bir devir ve $k \geq 1$ olsun. $X^{\otimes n}$ üzerinde $\operatorname{tr}(P_{c^k})$'yi $t = \dim X$ cinsinden bulun.
:::

::: exercise exr:dlgn-composites {level=1}
2'den 3'e $\pi$'nin blokları $\{1, 1'\}, \{2\}, \{2', 3'\}$ olsun; burada $i'$ bir alt noktadır. 3'ten 1'e $\sigma_1$ ve $\sigma_2$'nin blokları $\{1, 1'\}, \{2, 3\}$ ve $\{1\}, \{2, 3, 1'\}$ olsun. $\mathsf{Par}(t)$'de $\sigma_1 \circ \pi$ ve $\sigma_2 \circ \pi$'yi hesaplayın.
:::

::: exercise exr:dlgn-rectangle {level=1}
@fig:dlgn-hook-shape kuralını kullanın. $S_\lambda$'nın $p|q$ boyutlu bir süper uzayı sıfırladığı en küçük $\lambda$'nın kaç kutusu vardır? $2|1$ boyutlu bir süper uzayı sıfırlayan 7 kutulu bütün $\lambda$'ları bulun.
:::

::: exercise exr:dlgn-sum-of-dimensions {level=2}
@thm:dlgn-dimension durumunda $\sum_{\lambda \vdash n} f^\lambda \dim S_\lambda(X) = t^n$ olduğunu gösterin. Sonra bundan $\sum_{\lambda} (f^\lambda)^2 = n!$ eşitliğini çıkarın.
:::

::: exercise exr:dlgn-square-of-a-sum {level=2}
$X$ ve $Y$, @thm:dlgn-dimension içindeki gibi bir kategorinin nesneleri, $S^2$ de simetrik kare olsun. $S^2(X \oplus Y) \cong S^2 X \oplus S^2 Y \oplus (X \otimes Y)$ olduğunu gösterin. Bu, polinomların hangi özdeşliğidir?
:::

::: exercise exr:dlgn-transpose {level=2}
$\lambda'$, $\lambda$'nın devrik diyagramı olsun. $\dim S_\lambda$'nın $-t$'deki değerini $\dim S_{\lambda'}$'nün $t$'deki değeriyle karşılaştırın. Bu, $K^d$ ve $0|d$ boyutlu bir süper uzay hakkında ne söyler?
:::

::: exercise exr:dlgn-golden {level=2}
$X$, $\operatorname{End}(I) = K$ olan ve sonlu direkt toplamları bulunan bir kompakt kapalı doğrusal monoidal kategoride $X \otimes X \cong I \oplus X$ sağlayan bir nesne olsun. $\dim X$ için bir denklem bulun ve onu $L_3 \in \mathsf{Ver}_5$ için kontrol edin. Karakteristik 0'da hiçbir simetrik füzyon kategorisinin böyle bir nesnesi olmadığını gösterin.
:::

::: exercise exr:dlgn-two-points {level=2}
$K$'nin karakteristiği 0 olsun. $\operatorname{Rep}(S_t)$'deki $\operatorname{End}(X)$ cebirini $t = 1$ ve $t = 0$ için betimleyin. İki durumda da $X$'in $\operatorname{Rep}(S_t) / \mathcal{N}$'deki görüntüsünü bulun.
:::

::: exercise exr:dlgn-six-points {level=2}
$K$'nin karakteristiği 0 olmak üzere, $S_3$, $V = K^3$ üzerinde etki etsin. $S_3$ ile değişmeli olan $V^{\otimes 3} \to V^{\otimes 3}$ dönüşümlerinin uzayının boyutunu iki yolla bulun: bölüntülerle ve $V$'nin karakteriyle.
:::

::: exercise exr:dlgn-lean {level=2 lean=true}
@eq:dlgn-cycles formülünü, bir vektör uzayının kendisiyle tensör çarpımının iki çarpanının transpozisyonu için ispatlayın. `TensorProduct.comm K M M` dönüşümü takastır.

```lean
import Mathlib.LinearAlgebra.Trace
import Mathlib.LinearAlgebra.TensorProduct.Basis
import Mathlib.LinearAlgebra.Dimension.Free
import Mathlib.LinearAlgebra.FiniteDimensional.Basic

open TensorProduct

example {K M : Type*} [Field K] [AddCommGroup M] [Module K M] [FiniteDimensional K M] :
    LinearMap.trace K (M ⊗[K] M) (TensorProduct.comm K M M).toLinearMap =
      Module.finrank K M := by
  sorry
```
:::

::: exercise exr:dlgn-super-negligible {level=3}
$\mathsf{sVect}_K$'de yalnızca $0$'ın ihmal edilebilir olduğunu gösterin. Sonra $\mathcal{C}$ kompakt kapalı ve $\operatorname{End}(I) = K$ ile doğrusal olmak üzere, $F \colon \mathcal{C} \to \mathsf{sVect}_K$ $K$-doğrusal, simetrik, güçlü monoidal bir funktör olsun. $F(f) = 0$ ise $f$'nin ihmal edilebilir olduğunu gösterin. Karşıtı doğru mudur?
:::

::: exercise exr:dlgn-killed-powers {level=3}
$K$'nin karakteristiği 0 ve $t = n$ olsun. Hangi $S_\lambda(X)$'ler $\operatorname{Rep}(S_t)$'de $0$'dır, hangileri $\mathcal{N}$'ye göre bölümde $0$ olur? Bu neden @prop:dlgn-growth-schur ile çelişmez?
:::

::: exercise exr:dlgn-temperley-lieb-one {level=3}
$\mathcal{N}$, bir $K$ cismi üzerinde $\delta = 1$ olan Temperley-Lieb kategorisindeki (@def:rgpv-temperley-lieb) ihmal edilebilir morfizmaların ideali olsun. $n$'den $m$'ye diyagramların bir $\sum_i a_i D_i$ bileşiminin ancak ve ancak $\sum_i a_i = 0$ ise $\mathcal{N}$'de olduğunu gösterin. Bölümü betimleyin.
:::

::: exercise exr:dlgn-verlinde-products {level=3}
$J_2 \otimes J_p \cong J_p \oplus J_p$ olduğunu gösterin. Sonra $1 \leq r, s < p$ için $\mathsf{Ver}_p$'de şunu gösterin:
$$ L_r \otimes L_s \cong \bigoplus_{i = 1}^{m} L_{\lvert r - s \rvert + 2 i - 1} , \qquad m = \min(r, s, p - r, p - s) . $$
:::

::: exercise exr:dlgn-jucys-murphy {level=4 source=okounkovvershik1996}
$K$'nin karakteristiği 0 ve $\lambda \vdash n$ olsun.

1. $K[S_n]$'nin $J_1, \dots, J_n$ elemanlarının birbirleriyle değişmeli olduğunu gösterin.
2. $S^\lambda$'nın, şekli $\lambda$ olan $T$ standart tablolarıyla numaralanan ve $J_i v_T = c_T(i) v_T$ sağlayan bir $(v_T)$ tabanı olduğunu gösterin. Burada $c_T(i)$, $T$'nin $i$ sayısını taşıyan kutusunun içeriğidir.
3. $(c_T(1), \dots, c_T(n))$ vektörünün $T$'yi ve şeklini belirlediğini gösterin.
:::

## Konuşalım

- Öğretin: $\frac{1}{2}$ noktalı bir nesnenin neden mümkün olduğunu ve neden bir uzay olamayacağını formülsüz açıklayın.
- Proje: 2'den 2'ye diyagramlar üzerinde $\operatorname{tr}(\sigma \pi)$ izlerinin matrislerinin ranklarını birçok $t$ için hesaplamak üzere `partitions` paketini kullanın. Rank hangi $t$'lerde düşer?
