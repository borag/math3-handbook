---
title: Spektral yarıçap
source: content/A2-advanced-linear-algebra/13-matrix-analysis/02-man-spectral-radius.md
source_hash: "9d06e8f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A = V \Lambda V^{-1}$ biçiminde köşegenleştirilebilir bir matris için kuvvetler $A^k = V \Lambda^k V^{-1}$ olur ve büyüklüğü en büyük olan özdeğer, bu kuvvetlerin nasıl büyüdüğünü belirler. Bu kısım, $k \to \infty$ limitinde $A^k$'nin büyümesini her matris için aynı sayının belirlediğini gösterir ve bu sayıyı $I + A + A^2 + \cdots$ serisini toplamak için kullanır. Karmaşık matrislerle çalışırız. Gerçek bir matris, elemanları gerçek olan karmaşık bir matristir.

::: definition def:man-spectral-radius (Spektral yarıçap)
$n \times n$ boyutlu karmaşık bir $A$ matrisinin **spektral yarıçap**ı (spectral radius) şudur:
$$ \rho(A) = \max \{ |\lambda| : \lambda \text{, şu matrisin bir özdeğeri: } A \} . $$
:::

::: lean def:man-spectral-radius
:::

$\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ dönmesinin özdeğerleri $\pm i$'dir ve $\rho = 1$'dir. $\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ matrisi için $\rho = 0$'dır, ama bu matris 0 değildir. Bu yüzden $\rho$ bir norm değildir. $\rho$, her operatör normu için bir alt sınırdır.

::: proposition prop:man-rho-norm (Spektral yarıçap ve normlar)
$\lVert \cdot \rVert$, $\mathbb{C}^n$ üzerinde bir norm olsun. Her $n \times n$ boyutlu $A$ matrisi için operatör normunda $\rho(A) \le \lVert A \rVert$ olur.
:::

::: proof
$x \ne 0$ olmak üzere $Ax = \lambda x$ olsun. O zaman $|\lambda| \, \lVert x \rVert = \lVert Ax \rVert \le \lVert A \rVert \, \lVert x \rVert$ olur, dolayısıyla $|\lambda| \le \lVert A \rVert$ olur.
:::

::: lean prop:man-rho-norm
:::

Sınır, $\begin{bmatrix} 0 & 100 \\ 0 & 0 \end{bmatrix}$ matrisinde olduğu gibi zayıf olabilir. Ama her matris için spektral yarıçapa yakın kalan bir norm vardır.

::: lemma lem:man-norm-near-rho (Spektral yarıçapa yakın bir norm) {lean="none: the proof needs the Schur triangular form and a scaling by a diagonal matrix, and it is long"}
$A$, $n \times n$ boyutlu karmaşık bir matris ve $\varepsilon > 0$ olsun. $\mathbb{C}^n$ üzerinde, operatör normu $\lVert A \rVert \le \rho(A) + \varepsilon$ koşulunu sağlayan bir norm vardır.
:::

::: proof
@thm:spec-schur gereğince $A = U T U^*$ yazılır. Burada $U$ üniterdir, $T$ üst üçgendir ve $T$'nin köşegen elemanları $A$'nın özdeğerleridir. $t > 0$ için $D = \operatorname{diag}(1, t, \dots, t^{n-1})$ olsun. $D^{-1} T D$ matrisinin $(i, j)$ elemanı $t^{j-i} t_{ij}$'dir. Yani $D^{-1} T D$ matrisinin köşegeni $T$'nin köşegenidir ve köşegenin üstündeki elemanları $t \to 0$ iken 0'a yakınsar. $t$'yi, bu elemanların büyüklükleri her satırda toplamda $\varepsilon$'dan küçük kalacak kadar küçük seçin. O zaman @eq:man-norm-formulas gereğince $\lVert D^{-1} T D \rVert_\infty \le \rho(A) + \varepsilon$ olur. $S = U D$ ve $\lVert x \rVert = \lVert S^{-1} x \rVert_\infty$ alın. Bu bir normdur. $S^{-1} A S = D^{-1} T D$ olduğundan şunu elde ederiz:
$$ \lVert A x \rVert = \lVert D^{-1} T D \, S^{-1} x \rVert_\infty \le (\rho(A) + \varepsilon) \lVert x \rVert . $$
:::

## Gelfand formülü

::: theorem thm:man-gelfand (Gelfand formülü)
$A$, $n \times n$ boyutlu karmaşık bir matris olsun ve $\lVert \cdot \rVert$, $n \times n$ boyutlu matrisler üzerinde bir norm olsun. O zaman şu eşitlik geçerlidir:
$$ \rho(A) = \lim_{k \to \infty} \lVert A^k \rVert^{1/k} . $$ {#eq:man-gelfand}
Ayrıca $k \to \infty$ iken ancak ve ancak $\rho(A) < 1$ ise $A^k \to 0$ olur.
:::

::: proof
$\varepsilon > 0$ olsun ve $\lVert \cdot \rVert_N$, @lem:man-norm-near-rho içindeki operatör normu olsun. Matrisler üzerindeki iki norm denktir. Yani öyle $c, C > 0$ sabitleri vardır ki her $B$ için $c \lVert B \rVert_N \le \lVert B \rVert \le C \lVert B \rVert_N$ olur. $T^k$ üçgen biçimi gereğince $A^k$'nin özdeğerleri $\lambda^k$ sayılarıdır, dolayısıyla $\rho(A^k) = \rho(A)^k$ olur. @prop:man-rho-norm ve @prop:man-operator-norm-rules gereğince şunu elde ederiz:
$$ c \, \rho(A)^k \le c \lVert A^k \rVert_N \le \lVert A^k \rVert \le C \lVert A \rVert_N^k \le C (\rho(A) + \varepsilon)^k . $$
$k$. dereceden kökü alın. $c^{1/k} \to 1$ ve $C^{1/k} \to 1$ olduğundan, yeterince büyük $k$ için $\rho(A) - \varepsilon \le \lVert A^k \rVert^{1/k} \le \rho(A) + 2\varepsilon$ elde ederiz. Bu, @eq:man-gelfand bağıntısını ispatlar.

$\rho(A) < 1$ ise $\rho(A) + \varepsilon < 1$ olacak biçimde bir $\varepsilon$ seçin. O zaman $\lVert A^k \rVert_N \le (\rho(A) + \varepsilon)^k \to 0$ olur. $\rho(A) \ge 1$ ise $|\lambda| \ge 1$ ve $x \ne 0$ olmak üzere $Ax = \lambda x$ olsun. O zaman $A^k x = \lambda^k x$ ifadesi 0'a yakınsamaz, dolayısıyla $A^k$ da 0'a yakınsamaz.
:::

::: lean thm:man-gelfand
:::

Spektral yarıçap, başta değil sonunda ne olacağını söyler. @fig:man-gelfand, $\rho(A) = 0.9$ olan üçgen bir matrisi gösteriyor. Bu matrisin kuvvetleri azalmadan önce $\lVert A \rVert_2$'nin beş katından fazlasına kadar büyür. Böyle bir büyüme ancak normal olmayan bir matriste görülür. @exr:man-normal-powers alıştırmasında görüldüğü gibi, normal bir matriste her $k$ için $\lVert A^k \rVert_2 = \rho(A)^k$ olur.

::: figure fig:man-gelfand {fig=a2-man-gelfand width=0.95}
$\rho(A) = 0.9$ ve $\lVert A \rVert_2 = 2.31$ olan $A = \begin{bmatrix} 0.9 & 2 \\ 0 & 0.8 \end{bmatrix}$ matrisinin kuvvetleri. (a) $\lVert A^k \rVert_2$, $k = 6$'da 5.42'ye kadar büyür, sonra $0.9^k$ gibi azalır (kesikli çizgi). (b) $\lVert A^k \rVert_2^{1/k}$, $\rho(A)$'ya yukarıdan ve yavaşça yakınsar: $k = 20$'de 1.04, $k = 80$'de 0.934'tür.
:::

## Neumann serisi

$|a| < 1$ olan bir $a$ sayısı için geometrik seri $1/(1 - a) = 1 + a + a^2 + \cdots$ eşitliğini verir. Aynısı matrisler için de geçerlidir.

::: proposition prop:man-neumann (Neumann serisi) {lean="none: Lean proves the Neumann series only when the operator norm of A is below 1. Mathlib has no version under the weaker hypothesis that the spectral radius is below 1"}
$\rho(A) < 1$ olsun. O zaman $I - A$ tersinirdir ve
$$ (I - A)^{-1} = \sum_{k=0}^{\infty} A^k , $$ {#eq:man-neumann}
olur; burada seri eleman eleman yakınsar. Bir operatör normunda $\lVert A \rVert < 1$ ise $\lVert (I - A)^{-1} \rVert \le 1 / (1 - \lVert A \rVert)$ olur.
:::

::: proof
$S_m = I + A + \dots + A^{m-1}$ olsun. O zaman $(I - A) S_m = I - A^m$ olur. $\varepsilon$ ve $\lVert \cdot \rVert_N$ değerlerini @thm:man-gelfand ispatındaki gibi seçin ve $q = \rho(A) + \varepsilon < 1$ alın. Bir $B$ matrisinin her elemanının büyüklüğü, bir $C'$ sabiti için en çok $C' \lVert B \rVert_N$'dir. Dolayısıyla $A^k$'nin her elemanının büyüklüğü en çok $C' q^k$'dir. Geometrik seriyle karşılaştırınca $S_m$, bir $S$ matrisine eleman eleman yakınsar. $A^m \to 0$ olduğundan $(I - A) S_m = I - A^m$ ifadesinin limiti $(I - A) S = I$ olur. Sınır için $\lVert S_m \rVert \le \sum_{k < m} \lVert A \rVert^k \le 1 / (1 - \lVert A \rVert)$ olur ve limitin normu da aynı sınıra uyar.
:::

Seri, bir yinelemenin ne zaman yakınsadığını açıklar. Bir yöntem, $x = Bx + c$ denklemini çözmek için herhangi bir $x_0$'dan başlar ve $x_{k+1} = B x_k + c$ hesaplar. Hata $e_k = x_k - x$ için $e_{k+1} = B e_k$ olur, dolayısıyla $e_k = B^k e_0$ olur. @thm:man-gelfand gereğince yöntem ancak ve ancak $\rho(B) < 1$ ise her başlangıçtan yakınsar ve o zaman $x = (I - B)^{-1} c = \sum_k B^k c$ olur. @exr:man-iteration bunu Jacobi yöntemine uygular.

::: check chk:man-spectral-radius
1. $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ ve $\begin{bmatrix} 0 & 2 \\ 2 & 0 \end{bmatrix}$ için $\rho(A)$ değerini bulun.
2. $A = \begin{bmatrix} 0.5 & 100 \\ 0 & 0.5 \end{bmatrix}$ için $A^k \to 0$ olur mu? $\lVert A \rVert_\infty$ kaçtır?
3. $A = \begin{bmatrix} 0 & 0.5 \\ 0.5 & 0 \end{bmatrix}$ için $\sum_k A^k$ serisini toplayın.
:::
