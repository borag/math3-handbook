---
title: Köşegenleştirilebilirlik
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/06-minp-diagonalizable.md
source_hash: "1a11516e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, köşegenleştirilebilirliği özvektörleri sayarak belirledi: bir matris, her özdeğerin geometrik katlılığı cebirsel katlılığına eşit olduğunda köşegenleştirilebilirdir (A1, @cor:eig-diagonalizable-multiplicities). Minimal polinom ise özvektör gerektirmeyen bir test verir.

::: theorem thm:minp-diagonalizable (Köşegenleştirilebilirlik) {lean="none: Mathlib has no diagonalizable operators in the sense of a basis of eigenvectors"}
$F$ üzerinde sonlu boyutlu bir uzayda $T$ operatörü, ancak ve ancak minimal polinomu $F$ üzerinde farklı köklerle parçalanıyorsa köşegenleştirilebilirdir:
$$ m_T = (x - \lambda_1)(x - \lambda_2) \cdots (x - \lambda_k), \qquad \lambda_i \neq \lambda_j \text{ şu değerler için: } i \neq j. $$
:::

::: proof
$T$'nin özvektörlerden oluşan bir tabanı olsun ve $\lambda_1, \dots, \lambda_k$ farklı özdeğerleri olsun. $p = (x - \lambda_1) \cdots (x - \lambda_k)$ alın. Özdeğeri $\lambda_j$ olan bir $v$ özvektörü için $p(T)$'nin çarpanları değişmelidir ve $(T - \lambda_j I) v = 0$ olduğundan $p(T) v = 0$ olur. Böylece $p(T)$ bir tabanın üzerinde sıfırdır ve $p(T) = 0$ bulunur. Demek ki $m_T$, $p$'yi böler ve farklı köklere sahiptir. Her $\lambda_j$, @thm:minp-minimal-polynomial gereğince $m_T$'nin köküdür, dolayısıyla aslında $m_T = p$ olur.

Tersine, $\lambda_i$ farklı olmak üzere $m_T = (x - \lambda_1) \cdots (x - \lambda_k)$ olsun. $x - \lambda_i$ çarpanları indirgenemez ve farklıdır, her birinin üssü $1$'dir. @thm:minp-primary-decomposition gereğince $V$, özuzaylar olan $\ker(T - \lambda_i I)$ uzaylarının direkt toplamıdır. Her özuzayın bir tabanını bir araya koyarsak $V$'nin özvektörlerden oluşan bir tabanını elde ederiz.
:::

::: example ex:minp-diagonalizable (Üç test)
1. Bir $P$ izdüşümü $P^2 = P$ eşitliğini sağlar, bu yüzden $m_P$, $x^2 - x = x(x - 1)$'i böler. Bunun kökleri farklıdır, dolayısıyla her izdüşüm köşegenleştirilebilirdir ve özdeğerleri $0$ ile $1$'dir.
2. $F$'nin karakteristiği $2$ değilse, $A^2 = I$ olan bir matris köşegenleştirilebilirdir: $m_A$, $x^2 - 1 = (x - 1)(x + 1)$'i böler ve $1 \neq -1$'dir.
3. $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ kayma matrisinin minimal polinomu $m = (x - 1)^2$'dir ve katlı bir kökü vardır. Köşegenleştirilebilir değildir (@fig:minp-roots).
4. Dik açılı dönmenin minimal polinomu $m = x^2 + 1$'dir. $\mathbb{R}$ üzerinde parçalanmaz, bu yüzden dönme $\mathbb{R}$ üzerinde köşegenleştirilebilir değildir. $\mathbb{C}$ üzerinde $(x - i)(x + i)$ olur ve dönme $\mathbb{C}$ üzerinde köşegenleştirilebilirdir.
:::

::: pitfall pit:minp-char-two (Karakteristik 2)
$\mathbb{F}_2$ üzerinde $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ matrisi $A^2 = \begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix} = I$ eşitliğini sağlar. Ama $\mathbb{F}_2$ üzerinde $x^2 - 1 = (x + 1)^2$ olduğundan $m_A = (x + 1)^2$ olur ve $A$ köşegenleştirilebilir değildir. 2. maddedeki test $1 \neq -1$ koşulunu ister.
:::

::: figure fig:minp-roots {fig=a2-minp-roots width=0.9}
Karakteristik polinomu aynı, $(x - 1)^2$, ama minimal polinomları farklı iki matris. Solda: $m = x - 1$ olan $I$; her doğru değişmezdir. Sağda: $m = (x - 1)^2$ olan $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ kayma matrisi; bir nokta ızgarası yatay doğrular boyunca hareket eder ve yalnızca yatay eksen bir özdoğrudur.
:::

Değişmez bir alt uzaya $T|_U$ kısıtlamasının minimal polinomu $m_T$'yi böler, çünkü $m_T$ bu kısıtlamayı sıfırlar. Farklı $x - \lambda_i$ çarpanlarının bir çarpımının böleni de yine böyle bir çarpımdır. Bu, Bölüm 4'teki bir lemmanın (@lem:inv-restriction-diagonalizable) kısa bir ispatını verir.

::: corollary cor:minp-restriction (Kısıtlamalar) {lean="none: Mathlib has the restriction of a semisimple operator, but no diagonalizable operators in the sense of a basis of eigenvectors"}
$T$ köşegenleştirilebilir ve $U$, $T$ altında değişmez ise $T|_U$ köşegenleştirilebilirdir.
:::

## Kök bulmadan bir test

@thm:minp-diagonalizable teoremini uygulamak için $m_T$'nin katlı kökü olup olmadığını bilmemiz gerekir. Bunu kökleri bulmadan belirleyebiliriz. $m$'nin katlı bir $\lambda$ kökü, yani $m = (x - \lambda)^2 g$ olan bir $\lambda$, $m' = 2(x - \lambda) g + (x - \lambda)^2 g'$ türevinin de köküdür. Burada $m'$ formal türevdir; katsayılardan $(x^k)' = k x^{k-1}$ ile tanımlanır ve her cisim üzerinde çarpım kuralına uyar.

::: proposition prop:minp-squarefree (Katlı kökler)
$F$, $\mathbb{Q}$, $\mathbb{R}$ veya $\mathbb{C}$ olsun. $F$ üzerinde sıfırdan farklı bir $m$ polinomunun ancak ve ancak $\gcd(m, m') \neq 1$ ise $\mathbb{C}$ içinde katlı bir kökü vardır.
:::

::: proof
EBOB, $F$ üzerinde ve $\mathbb{C}$ üzerinde aynıdır, çünkü Öklid algoritması $F$ üzerinde çalışır ve $\mathbb{C}$ üzerinde aynı kalanları verir. $m = (x - \lambda)^2 g$ ise $x - \lambda$ hem $m$'yi hem $m'$'yi böler. Tersine, $x - \lambda$ hem $m$'yi hem $m'$'yi bölsün ve $m = (x - \lambda) h$ yazalım. O zaman $m' = h + (x - \lambda) h'$ olur, dolayısıyla $x - \lambda$, $h$'yi böler ve $\lambda$ katlı bir köktür.
:::

::: lean prop:minp-squarefree
:::

Demek ki rasyonel bir matris, ancak ve ancak $\gcd(m_A, m_A') = 1$ ise $\mathbb{C}$ üzerinde köşegenleştirilebilirdir. Hem $m_A$ hem de EBOB, $\mathbb{Q}$ üzerinde kesin hesaplardan gelir: Krylov ve Öklid. Bölümün başındaki matriste $m_A = x^2 - 5x - 2$ ve $m_A' = 2x - 5$ olur, kalan $-\tfrac{33}{4}$ sabitidir. Bu yüzden matris $\mathbb{R}$ üzerinde köşegenleştirilebilirdir ve özdeğerleri $\tfrac{1}{2}(5 \pm \sqrt{33})$'tür.

::: check chk:minp-diagonalizable
Özvektör bulmadan, şu gerçek matrislerden hangilerinin köşegenleştirilebilir olduğunu belirleyin: $\begin{bmatrix} 2 & 0 \\ 0 & 3 \end{bmatrix}$, $\begin{bmatrix} 2 & 5 \\ 0 & 2 \end{bmatrix}$, $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ ve $A^3 = A$ olan gerçek bir $3 \times 3$ matris.
:::
