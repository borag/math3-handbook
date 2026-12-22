---
title: Alıştırmalar
source: content/A2-advanced-linear-algebra/07-rational-form/exercises.md
source_hash: "080570b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rcf-companion {level=1}
Her polinomun eşlik matrisini yazın ve karakteristik polinomunun bu polinom olduğunu kontrol edin: $x^2 - 3x + 2$, $x^3 + 1$ ve $(x - 1)^3$.
:::

::: exercise exr:rcf-three-by-three {level=1}
Her matris için $\mathbb{Q}$ üzerinde değişmez çarpanları ve rasyonel kanonik biçimi bulun.
$$ \begin{bmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}, \quad \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}, \quad \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end{bmatrix}. $$
:::

::: exercise exr:rcf-cyclic-vector {level=1}
$A$, @exr:rcf-three-by-three içindeki üçüncü matris olsun. $e_1$'in $A$'nın bir devirli vektörü olmadığını ve $v = (0, 1, 1)$'in bir devirli vektör olduğunu gösterin. $S^{-1} A S = C(\chi_A)$ koşulunu sağlayan bir $S$ bulun.
:::

::: exercise exr:rcf-smith-forms {level=2}
Her matrisin $\mathbb{Q}[x]$ üzerinde Smith biçimini, @alg:rcf-smith ile ve minörlerin EBOB'larıyla bulun.
$$ \begin{bmatrix} x & x^2 \\ x^3 & x^5 \end{bmatrix}, \qquad \begin{bmatrix} x & 1 & 0 \\ 0 & x & 1 \\ 1 & 0 & x \end{bmatrix}. $$
:::

::: exercise exr:rcf-similar-pairs {level=2}
Bu matrislerden hangileri $\mathbb{Q}$ üzerinde benzerdir?
$$ A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}, \quad B = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \quad C = \begin{bmatrix} 2 & 1 \\ -1 & 0 \end{bmatrix}, \quad D = \begin{bmatrix} 0 & -1 \\ 1 & 2 \end{bmatrix}. $$
:::

::: exercise exr:rcf-dictionary {level=2}
$V$ üzerindeki bir $T$ operatörü hakkındaki her önermeyi $V_T$ modülünün diliyle söyleyin.

1. $T$'nin $\lambda$ özdeğerine ait bir özvektörü vardır.
2. $V = W_1 \oplus W_2$ ve $W_1$ ile $W_2$, $T$ altında değişmezdir.
3. $T$ nilpotenttir.
4. $V$ üzerindeki $S$ operatörü $T$ ile değişmelidir.
:::

::: exercise exr:rcf-min-char {level=2}
$\mathbb{Q}$ üzerinde bir $A$ matrisinin değişmez çarpanları $x + 1$, $(x + 1)(x - 2)$ ve $(x + 1)(x - 2)^2$'dir. Boyutunu, $\chi_A$'yı, $m_A$'yı, elemanter bölenlerini ve Jordan biçimini bulun.
:::

::: exercise exr:rcf-count-classes {level=2}
1. $\mathbb{Q}$ üzerinde $\chi = (x^2 + 1)^2$ olan $4 \times 4$ matrislerin kaç benzerlik sınıfı vardır? Her birinin rasyonel kanonik biçimini verin.
2. $\chi = x^2 (x - 1)^2$ için aynısını yapın.
:::

::: exercise exr:rcf-compute-similar {level=2 compute=true}
Şu matrisler verilsin:
$$ A = \begin{bmatrix} 0 & -1 & 1 & 1 \\ 0 & 1 & 0 & 0 \\ 0 & -1 & 1 & -1 \\ 1 & 1 & -1 & 0 \end{bmatrix}, \quad B = \begin{bmatrix} -4 & -7 & -5 & 3 \\ 0 & 1 & 0 & 0 \\ 2 & 3 & 3 & -1 \\ -1 & -1 & -1 & 2 \end{bmatrix}, \quad C = \begin{bmatrix} 3 & -2 & -1 & 0 \\ 7 & -4 & 6 & -8 \\ -4 & 2 & -9 & 10 \\ -6 & 3 & -10 & 12 \end{bmatrix}. $$

1. Her matrisin $\chi$'sini `examples/A2/minpoly` içindeki `CharPoly` ile bulun.
2. Her birinin değişmez çarpanlarını `examples/A2/smith` içindeki `InvariantFactors` ile bulun ve hangi çiftlerin $\mathbb{Q}$ üzerinde benzer olduğuna `Similar` ile karar verin.
3. Üçünün hiçbirinin $\mathbb{Q}$ üzerinde neden Jordan biçimi yoktur? Hangileri $\mathbb{R}$ üzerinde benzerdir?
:::

::: exercise exr:rcf-lean {level=2 lean=true}
Lean ve Mathlib ile $x^2 + a_1 x + a_0$ polinomunun eşlik matrisinin karakteristik polinomunun bu polinom olduğunu ispatlayın: `a₀ a₁ : ℚ` için `!![0, -a₀; 1, -a₁]` matrisinin `charpoly = X ^ 2 + C a₁ * X + C a₀` olduğunu gösterin. $2 \times 2$ bir matrisin karakteristik polinomu için olan formülü kullanın.
:::

::: lean exr:rcf-lean
:::

::: exercise exr:rcf-transpose {level=3}
Bir cisim üzerindeki her $A$ kare matrisinin, devriği $A^{\mathsf T}$ ile benzer olduğunu ispatlayın.
:::

::: exercise exr:rcf-f2-classes {level=3}
$\mathbb{F}_2$ üzerinde $3 \times 3$ matrislerin tam $14$ benzerlik sınıfı olduğunu gösterin.
:::

::: exercise exr:rcf-commutant {level=3}
$T$ devirli olsun. $ST = TS$ olan her $S$ operatörünün $T$'nin bir polinomu olduğunu ispatlayın. Bu sonucun bozulduğu, devirli olmayan bir $T$ operatörü bulun.
:::

::: exercise exr:rcf-max-vector {level=3}
Smith biçimini kullanmadan, her $T$ için $m_{T,v} = m_T$ olan bir $v$ vektörü olduğunu ispatlayın. Buradan @cor:rcf-cyclic-test sonucunu doğrudan çıkarın: $m_T = \chi_T$ ise $T$ devirlidir.
:::

::: exercise exr:rcf-cancellation {level=3}
$A$, $B$ ve $C$ kare matrisler olsun ve $A$ ile $B$ aynı boyutta olsun. $A \oplus C \sim B \oplus C$ ise $A \sim B$ olduğunu ispatlayın.
:::

::: exercise exr:rcf-frobenius {level=4 source=frobenius1879}
Frobenius, $xI - A \approx xI - B$ olmasından $A \sim B$ sonucunun, modül kullanmadan yalnızca matris cebiriyle çıkarılabildiğini ispatladı. $F[x]$ üzerinde $P$ ve $Q$ tersinir olmak üzere $P(x)(xI - A) = (xI - B)Q(x)$ olsun. $P(x) = (xI - B)P_1(x) + S$ ve $Q(x) = Q_1(x)(xI - A) + R$ yazarak, $1$ dereceli monik matrislere soldan ve sağdan bölün. Burada $S$ ve $R$ sabittir. $S = R$ ve $BS = SA$ olduğunu gösterin. Sonra $S$'nin tersinir olduğunu, dolayısıyla $B = SAS^{-1}$ olduğunu gösterin.
:::

::: exercise exr:rcf-smith-integers {level=4 source=smith1861}
@thm:rcf-smith-form içindeki algoritma, polinomların bölünmesi yerine tam sayıların kalanlı bölünmesi kullanılarak $\mathbb{Z}$ üzerinde de çalışır.

1. $M = \begin{bmatrix} 2 & 4 \\ 6 & 8 \end{bmatrix}$ matrisinin $\mathbb{Z}$ üzerinde Smith biçimini bulun ve minörlerin EBOB'larıyla kontrol edin.
2. $\mathbb{Z}^2 / M\mathbb{Z}^2$ grubunun $\mathbb{Z}/2 \oplus \mathbb{Z}/4$ ile izomorf olduğunu ve $|\det M|$ elemanı olduğunu gösterin.
:::
