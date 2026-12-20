---
title: Çözümler
source: content/A2-advanced-linear-algebra/07-rational-form/solutions.md
source_hash: "52ef5af6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rcf-module
$A^2 = 0$, bu yüzden $(x^2 + 3x + 5) \cdot (a, b) = (3A + 5I)(a, b) = (5a + 3b, 5b)$. Her vektörü sıfırlayan polinomlar $m_A = x^2$'nin katlarıdır. Alt modüller değişmez alt uzaylardır (@prop:rcf-dictionary): $\{0\}$, $e_1$'in doğrusu ve $\mathbb{Q}^2$. Değişmez bir doğru bir özdoğrudur ve tek özdoğru $\ker A$'dır.
:::

::: answer chk:rcf-cyclic
1. $C = \begin{bmatrix} 0 & 0 & -5 \\ 1 & 0 & 2 \\ 0 & 1 & 0 \end{bmatrix}$. $xI - C$ matrisinde birinci satır artı $x$ çarpı ikinci satır artı $x^2$ çarpı üçüncü satır $(0, 0, x^3 - 2x + 5)$ olur. 2. ve 3. satırların ve 1. ve 2. sütunların minörü $\det \begin{bmatrix} -1 & x \\ 0 & -1 \end{bmatrix} = 1$'dir, bu yüzden $\chi_C = x^3 - 2x + 5$.
2. Hayır: $e_1$ bir özvektördür, bu yüzden $Z(e_1)$ bir doğrudur. Hiçbir vektör devirli değildir, çünkü $m_A = (x - 1)(x - 2)$ polinomunun derecesi $2$'dir, dolayısıyla her $v$ için $\dim Z(v) = \deg m_{A,v} \leq 2$ olur.
:::

::: answer chk:rcf-smith
$\operatorname{diag}(x, x + 1)$ için: $D_1 = \gcd(x, x + 1) = 1$ ve $D_2 = x(x + 1)$, bu yüzden Smith biçimi $\operatorname{diag}(1, x^2 + x)$'tir. $\operatorname{diag}(x - 1, x - 1)$ için: $D_1 = x - 1$ ve $D_2 = (x - 1)^2$, bu yüzden matris zaten Smith biçimindedir.
:::

::: answer chk:rcf-invariant-factors
Üçünün çarpımı $\chi_A$'dır, bu yüzden $d_3 = (x - 3)^3 (x^2 + 1)^2 / \big((x - 3) \cdot (x - 3)(x^2 + 1)\big) = (x - 3)(x^2 + 1)$. Derecelerin toplamı $1 + 3 + 3 = 7$'dir ve $m_A = d_3 = (x - 3)(x^2 + 1)$.
:::

::: answer chk:rcf-rational-form
$xI - A = \operatorname{diag}(x - 1, x - 1, x - 2)$ için $D_1 = 1$, $D_2 = x - 1$ ve $D_3 = (x - 1)^2 (x - 2)$ bulunur. Değişmez çarpanlar $x - 1$ ve $(x - 1)(x - 2) = x^2 - 3x + 2$'dir ve rasyonel kanonik biçim $[1] \oplus \begin{bmatrix} 0 & -2 \\ 1 & 3 \end{bmatrix}$'tir. İki değişmez çarpanı olduğu için devirli değildir.
:::

::: answer chk:rcf-elementary-divisors
$x$'in üsleri $2, 2, 1$'dir; $x - 1$ ve $x^2 - 2$ birer kez görünür. Böylece $d_3 = x^2 (x - 1)(x^2 - 2)$, $d_2 = x^2$ ve $d_1 = x$ olur ve boyut $5 + 2 + 1 = 8$'dir. $\mathbb{R}$ üzerinde $x^2 - 2 = (x - \sqrt{2})(x + \sqrt{2})$ ve Jordan biçimi $J_1(0) \oplus J_2(0) \oplus J_2(0) \oplus J_1(1) \oplus J_1(\sqrt{2}) \oplus J_1(-\sqrt{2})$'dir.
:::

::: answer chk:rcf-field
1. Evet. $\mathbb{C}$ üzerinde benzerdirler, bu yüzden @thm:rcf-field-independent gereğince $\mathbb{Q}$ üzerinde de benzerdirler.
2. $\mathbb{R}$ üzerinde evet: $\chi = x^2 - 2$ polinomunun iki gerçek kökü vardır, $\pm\sqrt{2}$, bu yüzden matris $\mathbb{R}$ üzerinde köşegenleştirilebilirdir. $\mathbb{Q}$ üzerinde hayır: $\mathbb{Q}$ üzerindeki bir köşegen matrisin özdeğerleri rasyoneldir ve $\pm\sqrt{2}$ rasyonel değildir.
:::

## Alıştırmalar

::: solution exr:rcf-companion
$C(x^2 - 3x + 2) = \begin{bmatrix} 0 & -2 \\ 1 & 3 \end{bmatrix}$; izi $3$, determinantı $2$'dir. $C(x^3 + 1) = \begin{bmatrix} 0 & 0 & -1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$. $(x - 1)^3 = x^3 - 3x^2 + 3x - 1$ olduğundan $C((x - 1)^3) = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & -3 \\ 0 & 1 & 3 \end{bmatrix}$. Her durumda @thm:rcf-cyclic-companion ispatındaki satır işlemi $\chi$'yi verir.
:::

::: solution exr:rcf-three-by-three
1. $xI - 2I = (x - 2) I$ için $D_j = (x - 2)^j$ olur. Değişmez çarpanlar üç kez $x - 2$'dir ve biçim $2I$'nin kendisidir.
2. $P$ matrisi $e_1 \to e_2 \to e_3 \to e_1$ dönüşümünü yapar, bu yüzden $e_1$ devirli bir vektördür ve $m_{P, e_1} = x^3 - 1$'dir. Tek değişmez çarpan $x^3 - 1$'dir ve $C(x^3 - 1) = P$.
3. $m = \chi = (x - 1)^2 (x - 2) = x^3 - 4x^2 + 5x - 2$, bu yüzden tek bir değişmez çarpan vardır ve biçim $\begin{bmatrix} 0 & 0 & 2 \\ 1 & 0 & -5 \\ 0 & 1 & 4 \end{bmatrix}$'dir.
:::

::: solution exr:rcf-cyclic-vector
$Ae_1 = e_1$, bu yüzden $Z(e_1)$ bir doğrudur. $v = (0, 1, 1)$ için: $Av = (1, 1, 2)$ ve $A^2 v = (2, 1, 4)$. Bu üç sütunlu $S$ matrisinin $\det S = -1$'dir, bu yüzden sütunlar bir tabandır ve $v$ devirlidir. @thm:rcf-cyclic-companion gereğince $S^{-1} A S = C(x^3 - 4x^2 + 5x - 2)$.
:::

::: solution exr:rcf-smith-forms
1. Pivot olan $x$ diğer elemanları böler. İkinci satırdan birinci satırın $x^2$ katını, ikinci sütundan birinci sütunun $x$ katını çıkarın. Bu, $\operatorname{diag}(x, x^5 - x^4)$ verir ve $x$, $x^4(x - 1)$'i böler. Kontrol: $D_1 = x$ ve $D_2 = x^6 - x^5$.
2. $D_1 = 1$. 1. ve 2. satırların ve 2. ve 3. sütunların minörü $\det \begin{bmatrix} 1 & 0 \\ x & 1 \end{bmatrix} = 1$'dir, bu yüzden $D_2 = 1$. Birinci satıra göre açılım $D_3 = x \cdot x^2 - 1 \cdot (0 - 1) = x^3 + 1$ verir. Smith biçimi $\operatorname{diag}(1, 1, x^3 + 1)$'dir.
:::

::: solution exr:rcf-similar-pairs
Dördünün de $\chi = (x - 1)^2$'dir. $B = I$ için değişmez çarpanlar $x - 1, x - 1$'dir. $A$, $C$ ve $D$ skaler değildir, bu yüzden $m = (x - 1)^2 = \chi$ olur ve her birinin tek değişmez çarpanı $(x - 1)^2$'dir. Böylece $A$, $C$ ve $D$ birbirine benzerdir ve hiçbiri $B$'ye benzer değildir.
:::

::: solution exr:rcf-dictionary
1. $V_T$ içinde $(x - \lambda) \cdot v = 0$ olan bir $v \neq 0$ vardır.
2. $V_T$, $W_1$ ve $W_2$ alt modüllerinin direkt toplamıdır.
3. $V_T$'nin her elemanını bir $x^k$ kuvveti sıfırlar.
4. $S$, bir $V_T \to V_T$ modül dönüşümüdür (@prop:rcf-dictionary içindeki madde 2).
:::

::: solution exr:rcf-min-char
Boyut $1 + 2 + 3 = 6$'dır. $\chi_A = (x + 1)^3 (x - 2)^3$ ve $m_A = (x + 1)(x - 2)^2$'dir. Elemanter bölenler üç kez $x + 1$, $x - 2$ ve $(x - 2)^2$'dir. Jordan biçimi $J_1(-1) \oplus J_1(-1) \oplus J_1(-1) \oplus J_1(2) \oplus J_2(2)$'dir.
:::

::: solution exr:rcf-count-classes
1. İki. $x^2 + 1$, $\mathbb{Q}$ üzerinde indirgenemez olduğundan listeler şunlardır: tek polinom $(x^2 + 1)^2$, biçimi $C(x^4 + 2x^2 + 1)$ (açılıştaki $B$ matrisi) ve $x^2 + 1, x^2 + 1$, biçimi $C(x^2 + 1) \oplus C(x^2 + 1)$ ($A$ matrisi).
2. Dört. $x$ için elemanter bölenler $x^2$ ya da $x, x$'tir; $x - 1$ için $(x - 1)^2$ ya da $x - 1, x - 1$'dir. Dört değişmez çarpan listesi şunlardır: $x^2 (x - 1)^2$; $x$ ve $x(x - 1)^2$; $x - 1$ ve $x^2 (x - 1)$; ve iki kez $x(x - 1)$.
:::

::: solution exr:rcf-compute-similar
1. Üçünün de $\chi = x^4 - 2x^3 - x^2 + 4x - 2 = (x - 1)^2 (x^2 - 2)$'dir.
2. $A$ ve $B$'nin değişmez çarpanları $x - 1$ ve $x^3 - x^2 - 2x + 2 = (x - 1)(x^2 - 2)$'dir. $C$'nin tek değişmez çarpanı $\chi$'dir, bu yüzden devirlidir. Böylece $A \sim B$ ve $C$ ikisine de benzer değildir.
3. $x^2 - 2$'nin rasyonel kökü yoktur, bu yüzden $\chi$ polinomu $\mathbb{Q}$ üzerinde parçalanmaz. @thm:rcf-field-independent gereğince $\mathbb{R}$ üzerinde de aynı çiftler benzerdir. $\mathbb{R}$ üzerindeki Jordan biçimleri $A$ ve $B$ için $\operatorname{diag}(1, 1, \sqrt{2}, -\sqrt{2})$, $C$ için $J_2(1) \oplus \operatorname{diag}(\sqrt{2}, -\sqrt{2})$'dir.
:::

::: solution exr:rcf-lean
$2 \times 2$ bir matris için $\chi_M = x^2 - (\operatorname{tr} M) x + \det M$ formülüyle yeniden yazın, sonra izi ve determinantı hesaplayın:

```lean
open Polynomial Matrix

example (a₀ a₁ : ℚ) :
    (!![0, -a₀; 1, -a₁] : Matrix (Fin 2) (Fin 2) ℚ).charpoly = X ^ 2 + C a₁ * X + C a₀ := by
  rw [Matrix.charpoly_fin_two]
  simp [Matrix.trace_fin_two, Matrix.det_fin_two]
```

İz $-a_1$'dir ve determinant $0 \cdot (-a_1) - (-a_0) \cdot 1 = a_0$'dır.
:::

::: hint exr:rcf-transpose
$xI - A^{\mathsf T} = (xI - A)^{\mathsf T}$. $P(xI - A)Q = D$ köşegen ise bunun devriğini alın. Bir elemanter matrisin devriği elemanterdir ve $D^{\mathsf T} = D$.
:::

::: hint exr:rcf-f2-classes
$\mathbb{F}_2$ üzerinde dereceleri toplamı $3$ olan değişmez çarpan listelerini sayın. Derecesi $3$ olan tek bir çarpan: $8$ monik kübik. Derecesi $2$ olan $d_2$'yi bölen derecesi $1$ olan bir $d_1$: $2 \cdot 2 = 4$. Derecesi $1$ olan üç eşit çarpan: $2$.
:::

::: hint exr:rcf-commutant
$v$ devirli olsun. O zaman bir $p$ için $Sv = p(T)v$ olur. Her $k$ için $S T^k v = p(T) T^k v$ olduğunu gösterin. Sorunun ikinci yarısı için $F^2$ üzerinde $T = I$ alın.
:::

::: hint exr:rcf-max-vector
$m_T = q_1^{e_1} \cdots q_r^{e_r}$ olarak çarpanlarına ayırın. $(m_T / q_j)(T) \neq 0$ olduğundan bir $u_j$ için $(m_T / q_j)(T) u_j \neq 0$ olur. $w_j = (m_T / q_j^{e_j})(T) u_j$ için $m_{T, w_j} = q_j^{e_j}$ olduğunu gösterin. Sonra @lem:minp-coprime-kernels ile $w = w_1 + \dots + w_r$ için $m_{T,w} = m_T$ olduğunu gösterin.
:::

::: hint exr:rcf-cancellation
@thm:rcf-elementary-form gereğince bir blok köşegen matrisin elemanter bölenleri, blokların elemanter bölenlerinin bir araya konmasıdır. $C$'nin bölenlerini iki listeden de çıkarın.
:::

::: hint exr:rcf-frobenius
İki bölmeden sonra $(xI - B)(P_1 - Q_1)(xI - A) = (xI - B)R - S(xI - A)$ olur. Sağ tarafın $x$'e göre derecesi en çok $1$'dir. Böylece $P_1 = Q_1$ olur ve $x$'in ve $1$'in katsayıları $R = S$ ve $BS = SA$ verir. Bir matris polinomu $W(x) = \sum_k W_k x^k$ için $W_\ell(B) = \sum_k B^k W_k$ olsun; o zaman $S = P_\ell(B)$. Aynısını $P(x)^{-1}$ için, $A$ ile $B$'nin yerini değiştirerek yapın ve $S'$'yü bulun. $I = P(x) P(x)^{-1}$'in $B$'deki değerini alın ve $B^k S = S A^k$'yi kullanarak $S S' = I$'yı bulun.
:::

::: hint exr:rcf-smith-integers
1. İkinci satırdan birinci satırın $3$ katını, sonra ikinci sütundan birinci sütunun $2$ katını çıkarın ve bir işareti değiştirin: $\operatorname{diag}(2, 4)$. EBOB'lar $D_1 = 2$ ve $D_2 = |\det M| = 8$'dir.
2. $\mathbb{Z}$ üzerinde tersinir $P$ ve $Q$ ile $PMQ = D$ ise, $v \mapsto Pv$ dönüşümü, @thm:rcf-rational-form ispatındaki gibi $M \mathbb{Z}^2$'yi $D \mathbb{Z}^2 = 2\mathbb{Z} \oplus 4\mathbb{Z}$ üzerine götürür.
:::
