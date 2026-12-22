---
title: Alıştırmalar
source: content/A6-modules/08-tensor-algebras/exercises.md
source_hash: "fd66b477"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:talg-dimensions {level=1}
$k$ bir cisim olsun.

1. $T^3(k^2)$, $S^3(k^2)$ ve $\Lambda^3(k^2)$ uzaylarının boyutlarını bulun.
2. $V = k^n$ için $\dim S^2(V) + \dim \Lambda^2(V) = \dim T^2(V)$ olduğunu gösterin.
:::

::: exercise exr:talg-wedge {level=1}
$\Lambda(\mathbb{Z}^2)$ içinde $(e_1 + e_2) \wedge (e_1 - e_2)$ ve $(e_1 + 2e_2) \wedge (3e_1 + 4e_2)$ çarpımlarını hesaplayın. Katsayıları determinantlarla karşılaştırın.
:::

::: exercise exr:talg-fitting-z4 {level=1}
$\mathbb{Z}/4$, $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ ve $\mathbb{Z}$ gruplarının $\mathbb{Z}$ üzerindeki Fitting ideallerini bulun. Hangi ideal ilk ikisini birbirinden ayırır?
:::

::: exercise exr:talg-wedge-z2z2 {level=2}
$M = \mathbb{Z}/2 \oplus \mathbb{Z}/2$, $\mathbb{Z}$ üzerinde ve üreteçleri $e_1$ ile $e_2$ olan bir modül olsun.

1. $\Lambda^2(M)$ modülünün $e_1 \wedge e_2$ ile üretildiğini ve $k \geq 3$ için $\Lambda^k(M) = 0$ olduğunu gösterin.
2. $((a, b), (c, d)) \mapsto ad - bc$ dönüşümünü $2$ modülünde kullanarak $\Lambda^2(M) \cong \mathbb{Z}/2$ olduğunu gösterin.
3. Aynı yolla $\Lambda^2(\mathbb{Z}/4 \oplus \mathbb{Z}/6) \cong \mathbb{Z}/2$ olduğunu gösterin.
:::

::: exercise exr:talg-sym-sum {level=2}
$M$ ve $N$ birer modül olsun. @thm:talg-polynomials içindeki evrensel özelliği ve @thm:tnsm-algebra teoreminin 3. maddesini kullanarak cebirler olarak $S(M) \otimes S(N) \cong S(M \oplus N)$ olduğunu gösterin. Bu, $M = N = R$ için ne verir?
:::

::: exercise exr:talg-det-z6 {level=2}
$\mathbb{Z}/6$ üzerinde $A = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \\ 1 & 0 & 1 \end{bmatrix}$ olsun.

1. $\det A$ ve $\operatorname{adj}(A)$ değerlerini bulun. $A$ tersinir mi?
2. @eq:talg-adjugate eşitliğini kullanarak $(\mathbb{Z}/6)^3$ içinde $Av = 0$ olan bir $v \neq 0$ bulun.
3. $A$, $\mathbb{Z}/5$ üzerinde tersinir mi? $\mathbb{Z}/9$ üzerinde?
:::

::: exercise exr:talg-clifford-split {level=2}
1. $\operatorname{Cl}(\mathbb{R}, x^2) \cong \mathbb{R}[x]/(x^2 - 1)$ olduğunu gösterin.
2. $e \mapsto (1, -1)$ dönüşümünün bir $\operatorname{Cl}(\mathbb{R}, x^2) \cong \mathbb{R} \times \mathbb{R}$ izomorfizması verdiğini gösterin. $u^2 = u$ olan ve $u \neq 0, 1$ koşulunu sağlayan iki idempotent eleman bulun.
:::

::: exercise exr:talg-presented-symmetric {level=2}
$M$ modülünün sunum matrisi $n$ satırlı ve $k$ sütunlu $A = (a_{ij})$ olsun. $J$, $R[x_1, \dots, x_n]$ halkasının $\ell_j = \sum_i a_{ij} x_i$ biçimindeki $k$ doğrusal formla üretilen ideali olsun. $S(M) \cong R[x_1, \dots, x_n]/J$ olduğunu gösterin. Bunu kullanarak $S(\mathbb{Z}/2)$ cebirini yeniden bulun, sonra $S(\mathbb{Z} \oplus \mathbb{Z}/3)$ cebirini bulun.
:::

::: exercise exr:talg-fitting-generators {level=2}
$R = \mathbb{Z}[x]$ ve $I = (2, x)$ olsun. $I$'yı üreteçleri $2$ ve $x$ olan bir $R$-modül olarak alın.

1. Bağıntıların $(-x, 2)$ vektörünün katları olduğunu gösterin.
2. $I$ modülünün Fitting ideallerini bulun ve $I$'nın esas olmadığını çıkarın.
3. $R/I \cong \mathbb{Z}/2$ modülünün bir $R$-modül olarak Fitting ideallerini bulun.
:::

::: exercise exr:talg-cayley-hamilton-two {level=2}
1. Değişmeli bir halka üzerinde $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$ için $A^2 - (a + d)A + (ad - bc)I = 0$ eşitliğini elle kontrol edin.
2. $A$, $n \times n$ boyutunda ve $\det A$ tersinir bir eleman olsun. @thm:talg-cayley-hamilton teoremini kullanarak $A^{-1}$ matrisini $A$ cinsinden bir polinom olarak yazın.
:::

::: exercise exr:talg-even-clifford {level=2}
$e_1, \dots, e_n$, $n \geq 1$ olmak üzere $(V, q)$ uzayının ortogonal bir tabanı olsun. Çift kısım $\operatorname{Cl}^0(V, q)$, $|S|$ çift olan $e_S$ elemanlarının gerdiği alt uzaydır.

1. $\operatorname{Cl}^0(V, q)$ uzayının boyutu $2^{n-1}$ olan bir alt cebir olduğunu gösterin.
2. $\operatorname{Cl}^0(\mathbb{R}^2, -x^2 - y^2) \cong \mathbb{C}$ olduğunu gösterin.
:::

::: exercise exr:talg-compute {level=2 compute=true}
`examples/A6/algebras` içindeki `Mul` ve `Fitting` fonksiyonlarını ya da @alg:talg-clifford ve @alg:talg-fitting algoritmalarını izleyen kendi programınızı kullanın.

1. $\operatorname{Cl}(\mathbb{R}^3, -x^2 - y^2 - z^2)$ cebirinde $e_S e_T$ çarpımlarının $8 \times 8$ tablosunu yazdırın.
2. $w = e_{123}$ olsun. $w$'nin her $e_S$ ile değişmeli olduğunu, $w^2 = 1$ olduğunu ve $u = (1 + w)/2$ için $u^2 = u$ olduğunu kontrol edin.
3. Sunum matrisi $\begin{bmatrix} 6 & 4 & 0 \\ 2 & 0 & 8 \end{bmatrix}$ olan grubun Fitting ideallerini bulun ve grubu Smith biçiminde yazın.
:::

::: exercise exr:talg-lean {level=2 lean=true}
Mathlib içinde `ExteriorAlgebra.ι R`, $M \to \Lambda(M)$ dönüşümüdür ve `ExteriorAlgebra.ι_sq_zero` özelliği `ι R m * ι R m = 0` eşitliğini söyler. @eq:talg-anticommute eşitliğini $M = \mathbb{Q}^3$ için ispatlayın. $u + v$ toplamının karesini metindeki gibi açın.

```lean
example (u v : Fin 3 → ℚ) :
    ExteriorAlgebra.ι ℚ u * ExteriorAlgebra.ι ℚ v =
      -(ExteriorAlgebra.ι ℚ v * ExteriorAlgebra.ι ℚ u) := by
  sorry
```
:::

::: exercise exr:talg-annihilator-power {level=3}
$M$, $n$ elemanla üretilen bir modül olsun.

1. $\operatorname{Ann}(M)^n \subseteq \operatorname{Fitt}_0(M) \subseteq \operatorname{Ann}(M)$ olduğunu gösterin.
2. İki kapsamayı da $M = \mathbb{Z}/2 \oplus \mathbb{Z}/2$ ve $n = 2$ için kontrol edin. Hangisi bir eşitliktir?
3. $\operatorname{Fitt}_0(M)$ ile $\operatorname{Ann}(M)$'nin $R$'nin aynı asal ideallerinde yer aldığını çıkarın.
:::

::: exercise exr:talg-block-det {level=3}
Değişmeli bir halka üzerinde $A$, $p \times p$; $B$, $p \times s$; $D$ de $s \times s$ boyutunda olsun. Şunu iki yolla gösterin:
$$ \det \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} = \det A \det D $$
Bir yol @prop:talg-adjugate ispatındaki $\mathbb{Q}$'dan aktarmadır, öbür yol @eq:talg-det-top eşitliğidir.
:::

::: exercise exr:talg-wedge-rank {level=3}
$R \neq 0$ değişmeli bir halka olsun.

1. $\Lambda^n$ ve @thm:talg-exterior-basis teoremini kullanarak $R^m \cong R^n$ ise $m = n$ olduğunu gösterin. @cor:lmod-ibn-commutative ile karşılaştırın.
2. $R^m \to R^n$ örten bir doğrusal dönüşüm olsun. Bu dönüşüme $\Lambda^n$ uygulanınca elde edilen dönüşümün örten olduğunu gösterin ve $m \geq n$ olduğunu çıkarın.
:::

::: exercise exr:talg-clifford1878 {level=4 source=clifford1878}
Clifford, $-x_1^2 - \dots - x_n^2$ formlarının cebirlerinin yapısını buldu [@clifford1878]. $C = \operatorname{Cl}(\mathbb{R}^3, -x^2 - y^2 - z^2)$ ve $w = e_{123}$ olsun.

1. $w$'nin merkezî olduğunu ve $w^2 = 1$ olduğunu gösterin. Ayrıca $u_\pm = (1 \pm w)/2$ elemanlarının $u_+ + u_- = 1$ ve $u_+ u_- = 0$ koşullarını sağlayan merkezî idempotentler olduğunu gösterin.
2. $i = e_{23}$, $j = e_3 e_1$ ve $k = e_{12}$ elemanlarının @eq:rng-hamilton-rules bağıntılarını sağladığını gösterin. Böylece çift kısım $C^0$, $\mathbb{H}$ ile izomorftur.
3. $x \mapsto (xu_+, xu_-)$ dönüşümünün $C \cong Cu_+ \times Cu_-$ verdiğini ve $Cu_\pm \cong \mathbb{H}$ olduğunu gösterin. Yani $C \cong \mathbb{H} \times \mathbb{H}$.
:::

::: exercise exr:talg-fitting1936 {level=4 source=fitting1936}
Fitting değişmezleri, esas ideal bölgesi üzerindeki bir modülü belirler ama daha büyük halkalar üzerinde belirlemez [@fitting1936]. $k$ bir cisim olmak üzere $R = k[x, y]$ olsun.

1. $R \oplus R/(x, y)$ modülünün sunum matrisinin $\begin{bmatrix} 0 & 0 \\ x & y \end{bmatrix}$ olduğunu gösterin ve Fitting ideallerini bulun.
2. Bunu @ex:talg-fitting-xy içindeki $(x, y)$ ideali ile karşılaştırın ve iki modülün izomorf olmadığını gösterin.
3. Bir esas ideal bölgesi üzerinde, aynı Fitting ideallerine sahip iki sonlu üreteçli modülün izomorf olduğunu gösterin.
:::
