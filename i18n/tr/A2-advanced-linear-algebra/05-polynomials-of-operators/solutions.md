---
title: Çözümler
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/solutions.md
source_hash: "454020c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:minp-polynomials
$x^4 - 1 = (x - 1)(x^3 + x^2 + x + 1) + 0$, bu yüzden algoritma tek bir bölmeden sonra durur ve EBOB $x^3 + x^2 + x + 1$ olur. $\mathbb{F}_2$ üzerinde $x^3 + x + 1$ polinomu $0$'da ve $1$'de $1$ değerini alır. Derecesi $3$'tür ve kökü yoktur, bu yüzden indirgenemezdir.
:::

::: answer chk:minp-evaluation
$A^2 = \begin{bmatrix} 1 & 3 \\ 0 & 4 \end{bmatrix}$, bu yüzden $A^2 - 3A = \begin{bmatrix} -2 & 0 \\ 0 & -2 \end{bmatrix}$. Ayrıca $A(A - 3I) = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix} \begin{bmatrix} -2 & 1 \\ 0 & -1 \end{bmatrix} = \begin{bmatrix} -2 & 0 \\ 0 & -2 \end{bmatrix}$. $A$'nın $1$ ve $2$ özdeğerleri $p(1) = p(2) = -2$ değerine gider.
:::

::: answer chk:minp-minimal-polynomial
$P^2 = P$ ve $P$ skaler değildir, bu yüzden $m_P = x^2 - x$. $\operatorname{diag}(1, -1, 1)$ matrisini $(x - 1)(x + 1)$ sıfırlar ve matris skaler değildir, bu yüzden minimal polinomu $x^2 - 1$'dir.
:::

::: answer chk:minp-cayley-hamilton
$\chi_A = x^2 - 3x + 1$, bu yüzden $A^2 - 3A + I = 0$ ve $A(3I - A) = I$. Böylece $A^{-1} = 3I - A = \begin{bmatrix} 1 & -1 \\ -1 & 2 \end{bmatrix}$ olur; $AA^{-1} = I$ eşitliği sonucu doğrular.
:::

::: answer chk:minp-primary
Bézout: $(x - 1) - (x - 2) = 1$. $x - 1$ çarpanı için $q = x - 2$ ve $s = -1$ alın: $E_1 = 2I - A = \begin{bmatrix} 1 & -1 \\ 0 & 0 \end{bmatrix}$, görüntüsü $e_1$ vektörünün doğrusudur. $x - 2$ için: $E_2 = A - I = \begin{bmatrix} 0 & 1 \\ 0 & 1 \end{bmatrix}$, görüntüsü $(1, 1)$ vektörünün doğrusudur. Bunlar $1$ ve $2$ için özdoğrulardır.
:::

::: answer chk:minp-diagonalizable
$\operatorname{diag}(2, 3)$: evet, $m = (x - 2)(x - 3)$. İkinci matris: hayır, $m = (x - 2)^2$, çünkü matris $2I$ değildir. Yer değiştirme matrisi: evet, $m = x^2 - 1 = (x - 1)(x + 1)$. $A^3 = A$ olan bir matris: evet, $m$ polinomu $x(x - 1)(x + 1)$ polinomunu böler ve bunun gerçek kökleri farklıdır.
:::

::: answer chk:minp-jordan-chevalley
$S = 3I$ ve $N = A - 3I = \begin{bmatrix} 2 & 4 \\ -1 & -2 \end{bmatrix}$, $N^2 = 0$. Matris $3I$ değildir, bu yüzden $m_A = (x - 3)^2$ ve $N \neq 0$.
:::

## Alıştırmalar

::: solution exr:minp-divide
1. $x^5 - 3x^3 + x + 2 = (x^3 - 2x)(x^2 - 1) + (2 - x)$.
2. $a = (x + 1) b + (2x^2 + 2x + 2)$ ve $b = \tfrac{1}{2}(x - 1)(2x^2 + 2x + 2)$. Böylece $\gcd(a, b) = x^2 + x + 1$ ve $x^2 + x + 1 = \tfrac{1}{2} a - \tfrac{1}{2}(x + 1) b$. Aslında $a = (x^2 + 1)(x^2 + x + 1)$ ve $b = (x - 1)(x^2 + x + 1)$.
3. $\mathbb{F}_2$ üzerinde $x^3 + x + 1 = (x^2 + x)(x + 1) + 1$. Kalan, $x = 1$ için $1 + 1 + 1 = 1$ değeridir.
:::

::: solution exr:minp-small-matrices
1. $m = x - 3$ ve $\chi = (x - 3)^2$.
2. $m = \chi = (x - 3)^2$.
3. $m = (x - 1)(x - 2)$ ve $\chi = (x - 1)^2 (x - 2)$.
4. $m = x^2$ ve $\chi = x^3$.
5. Birlerden oluşan $J$ matrisi için $J^2 = 3J$ ve matris skaler değildir, bu yüzden $m = x^2 - 3x = x(x - 3)$ ve $\chi = x^2 (x - 3)$.
:::

::: solution exr:minp-inverse
$\chi_A = x^3 - 3x^2 + 3x - 3$. Böylece $A(A^2 - 3A + 3I) = 3I$ ve
$$ A^{-1} = \tfrac{1}{3}(A^2 - 3A + 3I) = \tfrac{1}{3} \begin{bmatrix} 1 & -2 & 2 \\ 1 & 1 & -1 \\ -1 & 2 & 1 \end{bmatrix}. $$
:::

::: solution exr:minp-irreducible
1. $\mathbb{F}_2$ üzerinde: $x^2 + 1 = (x + 1)^2$ indirgenemez değildir. $x^2 + x + 1$ ve $x^3 + x + 1$ polinomlarının kökü yoktur ve dereceleri en çok $3$'tür, bu yüzden indirgenemezdirler. $x^4 + 1 = (x + 1)^4$, çünkü karakteristik $2$'de kare alma toplamsaldır.
2. Çarpanlarına ayrılan ikinci dereceden bir gerçek polinomun birinci dereceden bir çarpanı vardır, dolayısıyla gerçek bir kökü vardır. $m \geq 3$ dereceli bir gerçek $p$ polinomunun karmaşık bir $z$ kökü vardır. $z$ gerçekse $x - z$, $p$'nin gerçek bir çarpanıdır. Değilse $\bar{z}$ da bir köktür ve $(x - z)(x - \bar{z}) = x^2 - 2 \operatorname{Re}(z) x + |z|^2$, derecesi $2 < m$ olan gerçek bir çarpandır.
:::

::: solution exr:minp-special
1. $P^2 - P = 0$, bu yüzden $m_P \mid x(x - 1)$. $m_P = x$ ise $P = 0$, $m_P = x - 1$ ise $P = I$ olur. Böylece $m_P = x^2 - x$.
2. Cayley-Hamilton teoremine göre bir $j \leq n$ için $m_N = x^j$. $N^{n-1} \neq 0$ olduğundan $j = n$.
3. $C$'nin ilk $n - 1$ sütunu $k < n$ için $Ce_k = e_{k+1}$ verir, bu yüzden $C^k e_1 = e_{k+1}$. $e_1, Ce_1, \dots, C^{n-1} e_1$ vektörleri bağımsızdır, bu yüzden $\deg m_{C, e_1} = n$. Ayrıca $C^n e_1 = Ce_n = -a_0 e_1 - \dots - a_{n-1} e_n$, bu yüzden $p(C) e_1 = 0$ ve $m_{C, e_1} = p$. Şimdi $p = m_{C, e_1}$, $m_C$'yi böler; $m_C$ de derecesi $n$ olan $\chi_C$'yi böler. Üçü de $n$ dereceli moniktir, bu yüzden eşittirler.
:::

::: solution exr:minp-power
$m_A = (x - 2)^2$. $x^{100}$'ün kalanı $r = \alpha + \beta x$ biçimindedir ve $r(2) = 2^{100}$, $r'(2) = 100 \cdot 2^{99}$. Böylece $r = 100 \cdot 2^{99} x - 99 \cdot 2^{100}$ ve $A^{100} = \begin{bmatrix} 2^{100} & 100 \cdot 2^{99} \\ 0 & 2^{100} \end{bmatrix}$.

$m_B = \chi_B = x^2 - 3x + 2 = (x - 1)(x - 2)$. Kalan $r(1) = 1$ ve $r(2) = 2^{100}$ koşullarını sağlar, bu yüzden $r = (2^{100} - 1) x - (2^{100} - 2)$ ve $B^{100} = (2^{100} - 1) B - (2^{100} - 2) I = \begin{bmatrix} 2 - 2^{100} & 2^{100} - 1 \\ 2 - 2^{101} & 2^{101} - 1 \end{bmatrix}$.
:::

::: solution exr:minp-invertible
$c = m_T(0)$ olmak üzere $m_T = x g(x) + c$ yazın. $c \neq 0$ ise $T g(T) = -cI$, bu yüzden $T^{-1} = -\tfrac{1}{c} g(T)$ olur; bu, $\deg m_T - 1$ dereceli bir polinomdur. $c = 0$ ise $m_T = xg$ ve $g(T) \neq 0$; $g(T) v \neq 0$ olan bir $v$ alın. O zaman $T(g(T) v) = 0$, yani $T$'nin sıfırdan farklı bir çekirdeği vardır. $T$ ile değişmeli olan bir operatör, $T$'nin her polinomuyla değişmelidir, dolayısıyla $T^{-1}$ ile de değişmelidir.
:::

::: solution exr:minp-same-factors
1. $p(S^{-1} A S) = S^{-1} p(A) S$ ifadesi ancak ve ancak $p(A) = 0$ ise $0$'dır.
2. $N_1$'in sıfırdan farklı elemanları yalnızca $(N_1)_{12} = (N_1)_{34} = 1$ olsun, $N_2$'nin sıfırdan farklı tek elemanı da $(N_2)_{12} = 1$ olsun. İkisinin de karesi $0$'dır ve ikisi de $0$ değildir, bu yüzden ikisi için de $m = x^2$ ve $\chi = x^4$ olur. Rankları $2$ ve $1$'dir, bu yüzden benzer değillerdir.
3. $W$, bir $v \neq 0$ için Krylov dizisinin gerdiği alt uzay olsun. @exr:minp-special alıştırmasındaki 3. madde gereğince $v, Tv, \dots$ tabanında $T|_W$ kısıtlamasının matrisi bir eşlik matrisidir, bu yüzden $\chi_{T|_W} = m_{T, v}$. Bölüm 4'e göre $\chi_T = \chi_{T|_W} \chi_{T/W}$. $\chi_T$'nin indirgenemez bir $p$ çarpanı ya $m_T$'yi bölen $m_{T,v}$'yi böler ya da $\chi_{T/W}$'yi böler. O zaman boyut üzerinden tümevarımla $p$, $m_{T/W}$'yi böler; $m_T$ de $T/W$'yi sıfırladığından $m_{T/W}$, $m_T$'yi böler.
:::

::: solution exr:minp-krylov-compute
1. $m_A = (x - 2)^3 = x^3 - 6x^2 + 12x - 8$ ve $\chi_A = (x - 2)^4$.
2. $m_{A, e_1} = (x - 2)^3$, $m_{A, e_3} = x - 2$ ve $m_{A, e_4} = x - 2$, çünkü $e_3$ ve $e_4$ özvektörlerdir. En küçük ortak kat $(x - 2)^3$'tür.
3. Hayır: $\gcd(m_A, m_A') = (x - 2)^2 \neq 1$, bu yüzden $m_A$'nın katlı bir kökü vardır.
:::

::: solution exr:minp-lean
Mathlib, $\chi_M$ polinomunu `M.charpoly` diye yazar ve `Matrix.charpoly_fin_two` onu $x^2 - (\operatorname{tr} M) x + \det M$ biçiminde yeniden yazar. Cayley-Hamilton'ı bununla yeniden yazın ve polinomu $A$'da değerlendirin:

```lean
open Matrix Polynomial

example (A : Matrix (Fin 2) (Fin 2) ℚ) :
    A ^ 2 - A.trace • A + A.det • (1 : Matrix (Fin 2) (Fin 2) ℚ) = 0 := by
  have h := aeval_self_charpoly A
  rw [charpoly_fin_two] at h
  simpa [Algebra.smul_def, trace_fin_two, sub_eq_add_neg, add_assoc] using h
```

Bölümün başındaki matris için `aeval_self_charpoly !![(1 : ℚ), 2; 3, 4]`, `aeval A A.charpoly = 0` tipinde bir terimdir.
:::

::: solution exr:minp-derivative
1. $D$ dereceyi bir azaltır, bu yüzden $D^{n+1} = 0$ ve $D^n x^n = n! \neq 0$: $m_D = x^{n+1}$. $S p(x) = p(x + 1)$ kaydırması için $(S - I) p = p(x + 1) - p(x)$ de dereceyi bir azaltır. Böylece $m_S = (x - 1)^{n+1}$.
2. $D^p x^k = k(k - 1) \cdots (k - p + 1) x^{k - p}$ ve $p$ ardışık tam sayının çarpımı $p$ ile bölünür. Böylece $\mathbb{F}_p$ üzerinde $D^p = 0$. Ayrıca $\mathbb{F}_p$'de $D^{p-1} x^{p-1} = (p - 1)! \neq 0$. Böylece $m_D = x^p$.
:::

::: hint exr:minp-primary-proof
@lem:minp-coprime-kernels içindeki gibi $sf + tg = 1$ eşitliğini kullanın. $\ker f(T) = \operatorname{im} g(T)$ için: $v = g(T) w$ ise $f(T) v = m_T(T) w = 0$; $f(T) v = 0$ ise $v = g(T) t(T) v$. Minimal polinom için @thm:minp-primary-decomposition ispatında 2. madde için yapılanı izleyin.
:::

::: hint exr:minp-block-lcm
$p(A)$, blokları $p(B)$ ve $p(C)$ olan bir blok köşegen matristir, bu yüzden ancak ve ancak $m_B$ ve $m_C$, $p$'yi bölüyorsa $p(A) = 0$ olur. Üçgen durumda $m_B(A) m_C(A)$, sol üst bloğu sıfır olan bir matrisle sağ alt bloğu sıfır olan bir matrisin çarpımıdır; ikisi de blok üçgendir. Örnek için $B = C = [0]$ ve $X = [1]$ alın: $m_B = m_C = x$ ama $m_A = x^2$.
:::

::: hint exr:minp-roots-of-unity
1. $m_A$, $x^k - 1$'i böler ve $\mathbb{C}$ üzerinde $\gcd(x^k - 1, k x^{k-1}) = 1$. 2. $120^\circ$'lik bir dönme. 3. $\mathbb{F}_3$ üzerinde $x^3 - 1 = (x - 1)^3$; $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ alın, $A^3 = \begin{bmatrix} 1 & 3 \\ 0 & 1 \end{bmatrix} = I$.
:::

::: hint exr:minp-field-extension
$I, A, A^2, \dots$ üzerindeki Krylov algoritması satır indirgeme yapar. İlk bağımlılık ve katsayıları, elemanları rasyonel mi karmaşık mı gördüğümüze bağlı değildir. Cisim büyüdüğünde rank değişmez.
:::

::: hint exr:minp-semisimple-real
1. Derecesi $2$ olan gerçek bir indirgenemez çarpanın iki farklı eşlenik kökü vardır ve farklı gerçek indirgenemez çarpanların ortak karmaşık kökü yoktur. 2. $m_T$ indirgenemezse, sıfırdan farklı her $v$, $Tv, T^2 v, \dots$ ile birlikte üzerinde $m_{T, v} = m_T$ olan bir alt uzay gerer. Tümleyeni böyle alt uzaylardan kurun. Genel durumda bunu her birincil bileşende uygulayın.
:::

::: hint exr:minp-ch-ring
$B(x) = \operatorname{adj}(xI - A)$ polinomunun katsayıları $R$ içindedir ve $M \operatorname{adj} M = \det(M) I$ eşitliği her değişmeli halkada geçerlidir, çünkü iki taraf da elemanların aynı polinomlarıdır. Teleskopik toplam bu durumda kelimesi kelimesine işler. Lang teoremi herhangi bir değişmeli halka üzerindeki matrisler için ifade eder [@lang2002].
:::

::: hint exr:minp-nilpotent-count
1. Cayley-Hamilton teoremine göre $2 \times 2$ bir matris ancak ve ancak $\operatorname{tr} A = \det A = 0$ ise nilpotenttir. $A = \begin{bmatrix} a & b \\ c & -a \end{bmatrix}$ için koşul $bc = -a^2$'dir. $a = 0$ için $2q - 1$ tane $(b, c)$ ikilisi vardır; $a \neq 0$ olan $q - 1$ değerin her biri için $b$, $q - 1$ değerden herhangi biridir ve $c$ belirlenmiştir. Toplam $2q - 1 + (q - 1)^2 = q^2$ eder. $\mathbb{F}_2$ üzerinde bunlar $0$, $E_{12}$, $E_{21}$ ve $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ matrisleridir. 2. Toplam $q^{n^2}$ matris vardır.
:::
