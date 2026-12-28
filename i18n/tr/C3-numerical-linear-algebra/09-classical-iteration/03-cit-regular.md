---
title: Düzenli parçalanışlar
source: content/C3-numerical-linear-algebra/09-classical-iteration/03-cit-regular.md
source_hash: "f3e89e36"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A = M - N$ parçalanışı, $G = M^{-1} N$ matrisiyle $M x_{k+1} = N x_k + b$ yinelemesini verir. Varga, $A^{-1}$'in işaretinin yakınsamayı belirlediği bir parçalanış sınıfı buldu.

::: definition def:cit-regular-splitting (Düzenli parçalanış)
$M$ tersinir, $M^{-1} \ge 0$ ve $N \ge 0$ ise $A = M - N$ parçalanışına **düzenli parçalanış** (regular splitting) denir.
:::

::: lean def:cit-regular-splitting
:::

$A = D - L - U$ olsun. Burada $D > 0$ köşegen bir matristir ve $L, U \ge 0$ olur. O zaman Jacobi ($M = D$, $N = L + U$) ve Gauss-Seidel ($M = D - L$, $N = U$) düzenlidir. Gauss-Seidel için $D^{-1} L$ kesin alt üçgendir, bu yüzden $(D^{-1} L)^{n} = 0$ olur ve
$$ (D - L)^{-1} = \Bigl( \sum_{k=0}^{n-1} (D^{-1} L)^{k} \Bigr) D^{-1} \ge 0 . $$

## Düzenli bir parçalanışın yakınsaması

::: theorem thm:cit-regular-splitting (Varga) {lean="none: the proof uses a nonnegative eigenvector for the spectral radius of a nonnegative matrix, lem:cit-nonnegative, and Mathlib has no Perron-Frobenius theorem"}
$A = M - N$ düzenli bir parçalanış ve $G = M^{-1} N$ olsun. O zaman ancak ve ancak $A$ tersinir ve $A^{-1} \ge 0$ ise $\rho(G) < 1$ olur. Bu durumda
$$ \rho(G) = \frac{\tau}{1 + \tau} , \qquad \tau = \rho(A^{-1} N) . $$ {#eq:cit-varga}
:::

::: proof
$\rho(G) < 1$ olsun. $G \ge 0$ olduğu için $(I - G)^{-1} = \sum_{k \ge 0} G^{k} \ge 0$ olur. $A = M(I - G)$ eşitliğinden $A$'nın tersinir olduğunu ve $A^{-1} = (I - G)^{-1} M^{-1} \ge 0$ olduğunu buluruz.

Tersine, $A^{-1} \ge 0$ olsun, dolayısıyla $A^{-1} N \ge 0$ olur. @lem:cit-nonnegative ile $\lambda = \rho(G)$, $G$'nin bir özdeğeridir ve özvektörü $w \ge 0$, $w \ne 0$ alınabilir. $N w = \lambda M w = \lambda (A + N) w$ eşitliğinden $(1 - \lambda) N w = \lambda A w$ bulunur. $\lambda = 1$ ise $A w = 0$ olur ve bu olanaksızdır. Bu yüzden
$$ A^{-1} N w = \frac{\lambda}{1 - \lambda} \, w . $$
Sol taraf $\ge 0$ ve $w$'nin pozitif bir elemanı var, bu yüzden $\lambda / (1 - \lambda) \ge 0$ olur. $\lambda \ge 0$ ile birlikte bu, $\lambda < 1$ verir. Ayrıca $\lambda / (1 - \lambda) \le \tau$ olduğundan $\lambda \le \tau / (1 + \tau)$ olur.

Öbür eşitsizlik için @lem:cit-nonnegative, $A^{-1} N v = \tau v$ olacak şekilde $v \ge 0$, $v \ne 0$ verir. $M = A + N = A(I + A^{-1} N)$ eşitliğinden $G = (I + A^{-1} N)^{-1} A^{-1} N$ bulunur, dolayısıyla $G v = \frac{\tau}{1 + \tau} v$ olur. Böylece $\rho(G) \ge \tau / (1 + \tau)$ elde edilir.
:::

$t \mapsto t / (1 + t)$ fonksiyonu $[0, \infty)$ üzerinde artandır. Bu yüzden daha küçük bir $\tau$ daha hızlı bir yineleme verir ve bu, iki parçalanışı karşılaştırmanın bir yolunu sunar.

::: proposition prop:cit-comparison (Parçalanışların karşılaştırılması) {lean="none: it follows from the theorem of Varga, thm:cit-regular-splitting, and the monotonicity of the spectral radius in lem:cit-nonnegative, which are also not stated"}
$A^{-1} \ge 0$ olsun ve $A = M_1 - N_1 = M_2 - N_2$ iki düzenli parçalanış olsun. $N_1 \le N_2$ ise $\rho(M_1^{-1} N_1) \le \rho(M_2^{-1} N_2) < 1$ olur.
:::

::: proof
$A^{-1} \ge 0$ olduğundan $0 \le A^{-1} N_1 \le A^{-1} N_2$ olur ve @lem:cit-nonnegative ile $\tau_1 \le \tau_2$ bulunur. @eq:cit-varga eşitliğini her iki parçalanışa uygulayın.
:::

Örnek: 5 noktalı matris için Jacobi'de $N = B$ ve $A = 4I - B$ olur. $A^{-1} B$ matrisinin özdeğerleri, $B$'nin her $\beta$ özdeğeri için $\beta / (4 - \beta)$ sayılarıdır. Böylece $\tau = \cos \pi h / (1 - \cos \pi h)$ olur. O zaman $\tau / (1 + \tau) = \cos \pi h$ bulunur ve bu, @eq:cit-jacobi-eig ile uyuşur.

## Stein-Rosenberg teoremi

::: theorem thm:cit-stein-rosenberg (Stein-Rosenberg) {lean="none: the proof uses the Perron-Frobenius facts of lem:cit-nonnegative, and Mathlib has no Perron-Frobenius theorem"}
$A = D - L - U$ olsun. Burada $D$ köşegen ve pozitiftir, $L, U \ge 0$ da sırasıyla kesin alt üçgen ve kesin üst üçgendir. O zaman ancak ve ancak $\rho(G_{GS}) < 1$ ise $\rho(G_J) < 1$ olur. Bu durumda $\rho(G_{GS}) \le \rho(G_J)$ olur.
:::

::: proof
Jacobi ve Gauss-Seidel, $A$'nın düzenli parçalanışlarıdır. Bunlardan biri yakınsıyorsa @thm:cit-regular-splitting ile $A^{-1} \ge 0$ olur. O zaman aynı teorem diğerinin de yakınsadığını gösterir. İki parçalanışta $N_{GS} = U \le L + U = N_J$ olur, dolayısıyla @prop:cit-comparison, $\rho(G_{GS}) \le \rho(G_J)$ verir.
:::

Teoremdeki $A$ matrisi bir Z-matristir. İki yöntem de yakınsadığında $A^{-1} \ge 0$ olur, bu yüzden @thm:cit-m-matrix ile $A$ bir M-matristir. Yani köşegeni pozitif bir Z-matris için Jacobi, ancak ve ancak $A$ bir M-matris olduğunda yakınsar. Stein ve Rosenberg'in özgün teoremi $\rho(G_J) \ge 1$ durumunu da kapsar: o zaman $\rho(G_{GS}) \ge \rho(G_J)$ olur, yani Gauss-Seidel daha kötü yöntemdir (@exr:cit-stein-rosenberg-pf).

Teorem yalnızca spektral yarıçapları karşılaştırır. 5 noktalı matris için @sec:cit-young kısmı $\rho(G_{GS}) = \rho(G_J)^{2}$ kesin bağıntısını gösterir. İşaret koşulları olmadan genel bir karşılaştırma yoktur: bazı matrislerde Jacobi yakınsar, Gauss-Seidel yakınsamaz; başka matrislerde ise tersi doğrudur.

::: check chk:cit-regular
1. $A = \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$ için Jacobi parçalanışının $\tau = \rho(A^{-1} N)$ değerini bulun ve @eq:cit-varga eşitliğini kontrol edin.
2. $A^{-1} \ge 0$ iken $M = A$, $N = 0$ parçalanışı düzenlidir. @thm:cit-regular-splitting bunun için ne verir?
3. @thm:cit-stein-rosenberg, köşegen dışındaki elemanları pozitif olan simetrik pozitif tanımlı bir matrise neden uygulanamaz?
:::
