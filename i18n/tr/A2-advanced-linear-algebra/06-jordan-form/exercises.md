---
title: Alıştırmalar
source: content/A2-advanced-linear-algebra/06-jordan-form/exercises.md
source_hash: "0bcaef29"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:jor-small {level=1}
Her matrisin $\mathbb{R}$ üzerindeki Jordan biçimini ve birincisi için bir Jordan tabanı bulun.
$$ \begin{bmatrix} 1 & 1 \\ -1 & 3 \end{bmatrix}, \quad \begin{bmatrix} 4 & 0 \\ 0 & 4 \end{bmatrix}, \quad \begin{bmatrix} 0 & 1 \\ -2 & 3 \end{bmatrix}. $$
:::

::: exercise exr:jor-three-by-three {level=1}
Her matrisin Jordan biçimini $A - \lambda I$ matrisinin kuvvetlerinin ranklarından bulun.
$$ \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}, \quad \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix}, \quad \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & -3 & 3 \end{bmatrix}. $$
:::

::: exercise exr:jor-chain-basis {level=1}
$N = \begin{bmatrix} 0 & 1 & 1 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}$ olsun. $N^2 v \neq 0$ olan bir $v$ vektörü bulun, $N^2 v, Nv, v$ zincirini yazın ve bu vektörleri sütun olarak alan $S$ matrisinin $S^{-1} N S = J_3(0)$ verdiğini kontrol edin.
:::

::: exercise exr:jor-rank-data {level=2}
1. Nilpotent bir $8 \times 8$ $N$ matrisi için $\operatorname{rank} N = 5$, $\operatorname{rank} N^2 = 2$ ve $N^3 = 0$ olsun. Blok boyutlarını ve nokta diyagramını bulun.
2. $\chi = (x - 1)^4 (x + 1)^2$ olan karmaşık $6 \times 6$ matrislerin kaç benzerlik sınıfı vardır?
3. Bunlardan kaçında $m = (x - 1)^2 (x + 1)$ olur?
:::

::: exercise exr:jor-exp {level=2}
$A = \begin{bmatrix} 1 & 1 \\ -1 & 3 \end{bmatrix}$ olsun. $A = 2I + N$ yazın, @thm:jor-exp-block ile $e^{tA}$ matrisini hesaplayın ve $x(0) = (1, 0)$ için $x' = Ax$ denklemini çözün.
:::

::: exercise exr:jor-similar-pairs {level=2}
1. $\begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 1 \\ 0 & 0 & 2 \end{bmatrix}$ ve $\begin{bmatrix} 2 & 1 & 1 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}$ matrisleri benzer midir?
2. Her karmaşık kare $A$ matrisinin $A^{\mathsf{T}}$ ile benzer olduğunu gösterin. $(A - \lambda I)^k$ matrislerinin ranklarını kullanın ya da bir blokta Jordan tabanının sırasını tersine çevirin.
:::

::: exercise exr:jor-commuting-block {level=2}
$J = J_n(\lambda)$ olsun. $BJ = JB$ olan $B$ matrislerinin $J$'nin polinomları olduğunu gösterin: bunlar her köşegen boyunca sabit olan üst üçgen matrislerdir. $N = J - \lambda I$ için $BN = NB$ ile başlayın ve elemanları karşılaştırın.
:::

::: exercise exr:jor-power-limit {level=2}
$J = J_2(0.9)$ olsun. $J^m \to 0$ olduğunu ve $J^m$ matrisinin $(1, 2)$ elemanının $m (0.9)^{m-1}$ olduğunu gösterin. Bu elemanın $m \geq 1$ üzerindeki en büyük değerini ve bu değeri veren $m$ değerlerini bulun.
:::

::: exercise exr:jor-compute-structure {level=2 compute=true}
Şu matris verilsin:
$$ A = \begin{bmatrix} 0 & 1 & 4 & 2 & -1 & 3 \\ 11 & -4 & 6 & 0 & -4 & 4 \\ 13 & -7 & -1 & -4 & -2 & -2 \\ -13 & 7 & 2 & 5 & 2 & 2 \\ -3 & 2 & 3 & 2 & 0 & 3 \\ -7 & 4 & -1 & 1 & 2 & 0 \end{bmatrix}. $$

1. `examples/A2/minpoly` içindeki `CharPoly` fonksiyonuyla $\chi_A$ polinomunu ve rasyonel köklerini bulun.
2. @alg:jor-structure algoritmasını ya da `examples/A2/jordan` içindeki `Structure` fonksiyonunu kullanarak $A$ matrisinin Jordan biçimini bulun. Rank dizilerini verin.
3. $m_A$ polinomunu blok boyutlarından bulun ve `MinPoly` ile kontrol edin.
:::

::: exercise exr:jor-lean {level=2 lean=true}
Mathlib ile Lean'de `N3 : Matrix (Fin 3) (Fin 3) ℚ`, `!![0, 1, 0; 0, 0, 1; 0, 0, 0]` olarak yazılan $J_3(0)$ nilpotent bloğu olsun. `N3 ^ 3 = 0 ∧ N3 ^ 2 ≠ 0` olduğunu ispatlayın. Bu, $J_3(0)$ matrisinin nilpotentlik indeksinin $3$ olduğunu söyler.
:::

::: lean exr:jor-lean
:::

::: exercise exr:jor-resonance {level=2}
$A = C_2(0, 1)$ olsun; bu, @def:jor-real-form tanımındaki gerçek Jordan bloğunun $a = 0$, $b = 1$ durumudur. $A$ matrisinin özdeğerlerini bulun ve $x(0) = e_3$ için $x' = Ax$ çözümünün sınırlı olmadığını gösterin. @fig:jor-real-blocks içindeki resimle karşılaştırın.
:::

::: exercise exr:jor-nilpotent-partitions {level=3}
$N^3 = 0$ olan nilpotent $6 \times 6$ $N$ matrislerinin benzerlik sınıflarının sayısını bulun. Her sınıf için $N$ ve $N^2$ matrislerinin ranklarını verin.
:::

::: exercise exr:jor-bounded {level=3}
$A$ bir karmaşık kare matris olsun. $x' = Ax$ denkleminin her çözümünün $t \geq 0$ için ancak ve ancak her özdeğer için $\operatorname{Re} \lambda \leq 0$ ise ve $\operatorname{Re} \lambda = 0$ olan her özdeğerin yalnızca $1$ boyutlu blokları varsa sınırlı olduğunu gösterin. Aynı sonucu $u_{k+1} = A u_k$ için ifade edin ve ispatlayın.
:::

::: exercise exr:jor-exp-form {level=3}
$e^{J_k(\lambda)}$ matrisinin $J_k(e^{\lambda})$ ile benzer olduğunu gösterin. $e^A$ matrisinin Jordan biçimini $A$ matrisinin Jordan biçiminden bulun.
:::

::: exercise exr:jor-cyclic {level=3}
$\chi_T$ parçalansın. $m_T = \chi_T$ eşitliğinin ancak ve ancak $T$'nin her özdeğerinin tek bir Jordan bloğu varsa sağlandığını gösterin. Bu durumun ancak ve ancak $T$'nin her özuzayının boyutu $1$ ise geçerli olduğunu da gösterin.
:::

::: exercise exr:jor-square-block {level=3}
1. $k \geq 2$ için $J_k(0)^2$ matrisinin boyutları $\lceil k/2 \rceil$ ve $\lfloor k/2 \rfloor$ olan iki Jordan bloğu olduğunu gösterin. $e_k, N e_k, N^2 e_k, \dots$ zincirine bakın ve onu çift numaralı ve tek numaralı adımlara ayırın.
2. $\lambda \neq 0$ için $J_k(\lambda)^2$ matrisinin $J_k(\lambda^2)$ ile benzer olduğunu gösterin.
:::

::: exercise exr:jor-sqrt-nilpotent {level=4 source=hornjohnson1991}
Nilpotent bir matrisin ancak ve ancak blok boyutları, gerektiği kadar sıfır eklendiğinde, iki boyutu en çok $1$ farklı olan çiftlere ayrılabiliyorsa bir karekökü olduğunu gösterin. @exr:jor-square-block alıştırmasını kullanın. $J_2(0)$, $J_2(0) \oplus J_1(0)$ ve $J_3(0) \oplus J_1(0)$ matrislerinden hangilerinin karekökü vardır?
:::

::: exercise exr:jor-dispute {level=4 source=brechenmacher2007}
$n$. mertebeden bir kare $A$ matrisi için $D_j$, $xI - A$ matrisinin $j \times j$ minörlerinin monik en büyük ortak böleni olsun ve $D_0 = 1$ alın.

1. $A = J_k(\lambda)$ için $D_k = (x - \lambda)^k$ ve $j < k$ için $D_j = 1$ olduğunu gösterin.
2. $A = J_2(\lambda) \oplus J_1(\lambda)$ ve $A = \lambda I_3$ için $D_1, D_2, D_3$ polinomlarını bulun.
3. Benzer matrislerin $D_j$ polinomlarının aynı olduğunu gösterin. O zaman Weierstrass'ın değişmez çarpanları olan $D_j / D_{j-1}$ oranları, özdeğer gerektirmeyen bir benzerlik testi verir. Bölüm 7 bu testin eksiksiz olduğunu ispatlar.
:::
