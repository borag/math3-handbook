---
title: Alıştırmalar
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/exercises.md
source_hash: "1d6e1120"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:minp-divide {level=1}
1. $x^5 - 3x^3 + x + 2$ polinomunu $\mathbb{Q}$ üzerinde $x^2 - 1$ polinomuna bölün.
2. Öklid algoritmasıyla $\mathbb{Q}$ üzerinde $\gcd(x^4 + x^3 + 2x^2 + x + 1, \; x^3 - 1)$ polinomunu ve $s a + t b = \gcd(a, b)$ olacak biçimde $s$ ve $t$ polinomlarını bulun.
3. $x^3 + x + 1$ polinomunu $\mathbb{F}_2$ üzerinde $x + 1$ polinomuna bölün.
:::

::: exercise exr:minp-small-matrices {level=1}
Her matrisin minimal polinomunu bulun ve karakteristik polinomla karşılaştırın.
$$ \begin{bmatrix} 3 & 0 \\ 0 & 3 \end{bmatrix}, \quad \begin{bmatrix} 3 & 1 \\ 0 & 3 \end{bmatrix}, \quad \begin{bmatrix} 1 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \quad \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}, \quad \begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{bmatrix}. $$
:::

::: exercise exr:minp-inverse {level=1}
$A = \begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 1 \\ 1 & 0 & 1 \end{bmatrix}$ olsun. $\chi_A$ polinomunu bulun ve Cayley-Hamilton teoremini kullanarak $A^{-1}$ matrisini $A$ cinsinden bir polinom olarak yazın. $A^{-1}$ matrisini bu yolla hesaplayın ve kontrol edin.
:::

::: exercise exr:minp-irreducible {level=1}
1. $x^2 + 1$, $x^2 + x + 1$, $x^3 + x + 1$ ve $x^4 + 1$ polinomlarından hangileri $\mathbb{F}_2$ üzerinde indirgenemezdir?
2. Gerçek kökü olmayan ikinci dereceden her gerçek katsayılı polinomun $\mathbb{R}$ üzerinde indirgenemez olduğunu ve derecesi en az $3$ olan hiçbir gerçek katsayılı polinomun indirgenemez olmadığını gösterin. Eşlenik çiftler hâlinde gelen karmaşık kökleri kullanın.
:::

::: exercise exr:minp-special {level=2}
1. $P$, $P \neq 0$ ve $P \neq I$ olan bir izdüşüm olsun. $m_P = x^2 - x$ olduğunu gösterin.
2. $N$, boyutu $n$ olan bir uzayda $N^{n-1} \neq 0$ koşulunu sağlayan nilpotent bir operatör olsun. $m_N = x^n$ olduğunu gösterin.
3. $C$, $p = x^n + a_{n-1} x^{n-1} + \dots + a_0$ monik polinomunun eşlik matrisi olsun: köşegenin hemen altında birler, son sütununda $(-a_0, -a_1, \dots, -a_{n-1})$ bulunan ve başka yerlerde sıfırlar olan $n \times n$ matris. $k < n$ için $C^k e_1 = e_{k+1}$ olduğunu ve $m_{C, e_1} = p$ olduğunu gösterin. Buradan $m_C = \chi_C = p$ sonucunu çıkarın.
:::

::: exercise exr:minp-power {level=2}
$A = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$ ve $B = \begin{bmatrix} 0 & 1 \\ -2 & 3 \end{bmatrix}$ olsun. $x^{100}$ polinomunu minimal polinoma bölerek $A^{100}$ ve $B^{100}$ matrislerini bulun.
:::

::: exercise exr:minp-invertible {level=2}
$T$'nin ancak ve ancak $m_T$ polinomunun sabit terimi $0$ değilse tersinir olduğunu ve bu durumda $T^{-1}$ operatörünün $T$ cinsinden, derecesi $\deg m_T$'den küçük bir polinom olduğunu gösterin. $T$ ile değişmeli olan bir operatörün $T^{-1}$ ile de değişmeli olduğunu gösterin.
:::

::: exercise exr:minp-same-factors {level=2}
1. Benzer matrislerin minimal polinomlarının aynı olduğunu gösterin.
2. Minimal polinomu $x^2$ ve karakteristik polinomu $x^4$ olan, benzer olmayan iki tane $4 \times 4$ nilpotent matris bulun.
3. $\chi_T$ polinomunun her indirgenemez çarpanının $m_T$ polinomunu böldüğünü gösterin. $F = \mathbb{C}$ için bu, köklerden çıkar. Genel durumda $\dim V$ üzerinden tümevarım yapın: bir Krylov dizisinin gerdiği $W$ değişmez alt uzayını alın ve Bölüm 4'teki blok üçgen biçimle birlikte @exr:minp-special alıştırmasında 3. maddeyi kullanın.
:::

::: exercise exr:minp-krylov-compute {level=2 compute=true}
$A = \begin{bmatrix} 1 & 1 & 0 & 0 \\ -1 & 3 & 0 & 0 \\ 0 & 0 & 2 & 0 \\ 1 & 0 & 0 & 2 \end{bmatrix}$ olsun.

1. $m_A$ polinomunu bulmak için @alg:minp-krylov algoritmasını ya da `examples/A2/minpoly` içindeki `MinPoly` fonksiyonunu kullanın. Sonucu `CharPoly` ile karşılaştırın.
2. $v = e_1$, $e_3$ ve $e_4$ için $m_{A, v}$ polinomunu bulun ve bunların en küçük ortak katının $m_A$ olduğunu kontrol edin.
3. $A$ köşegenleştirilebilir mi? @prop:minp-squarefree önermesini kullanın.
:::

::: exercise exr:minp-lean {level=2 lean=true}
Mathlib ile Lean'de, değişmeli bir halka üzerindeki kare $M$ matrisi için Cayley-Hamilton teoremi `Matrix.aeval_self_charpoly M` ile verilir ve `aeval M M.charpoly = 0` der. Bunu kullanarak $\mathbb{Q}$ üzerindeki $2 \times 2$ türünden her $A$ matrisinin $A^2 - (\operatorname{tr} A) A + (\det A) I = 0$ eşitliğini sağladığını gösterin. `Matrix.charpoly_fin_two` lemması, $2 \times 2$ bir matrisin karakteristik polinomunu verir.
:::

::: lean exr:minp-lean
:::

::: exercise exr:minp-derivative {level=2}
1. $\mathbb{R}$ üzerinde $\mathcal{P}_n$ uzayında türev $D$ operatörünün ve $\mathcal{P}_n$ üzerinde $p(x) \mapsto p(x + 1)$ dönüşümünün minimal polinomunu bulun.
2. $n \geq p$ için $\mathbb{F}_p$ üzerinde $\mathcal{P}_n$ uzayında $D$ operatörünün minimal polinomunu bulun. $D x^p = 0$ olduğuna dikkat edin.
:::

::: exercise exr:minp-primary-proof {level=3}
$T$, $V$ üzerinde etki etsin ve $m_T = fg$ olsun; burada $f$ ve $g$ aralarında asal ve monik olsun. Şu olguların ispatını @thm:minp-primary-decomposition teoremini kullanmadan verin: $V = \ker f(T) \oplus \ker g(T)$, $\ker f(T) = \operatorname{im} g(T)$ ve $T$'nin $\ker f(T)$ üzerindeki minimal polinomu $f$'dir.
:::

::: exercise exr:minp-block-lcm {level=3}
$A = \begin{bmatrix} B & 0 \\ 0 & C \end{bmatrix}$ olsun; burada $B$ ve $C$ kare bloklardır. $m_A$ polinomunun $m_B$ ve $m_C$ polinomlarının en küçük ortak katı olduğunu gösterin. Blok üçgen $A = \begin{bmatrix} B & X \\ 0 & C \end{bmatrix}$ için $m_A$ polinomunun $m_B m_C$ polinomunu böldüğünü gösterin ve $m_A$'nın en küçük ortak kat olmadığı bir örnek verin.
:::

::: exercise exr:minp-roots-of-unity {level=3}
1. $A$, bir $k \geq 1$ için $A^k = I$ olan karmaşık bir matris olsun. $A$'nın köşegenleştirilebilir olduğunu ve özdeğerlerinin $k$. dereceden birim kökler olduğunu gösterin.
2. $A^3 = I$ olan ve $\mathbb{R}$ üzerinde köşegenleştirilemeyen gerçek bir $2 \times 2$ matris bulun.
3. $\mathbb{F}_3$ üzerinde $A^3 = I$ olan ve $\mathbb{F}_3$'ü içeren hiçbir cisim üzerinde köşegenleştirilemeyen bir matris bulun.
:::

::: exercise exr:minp-field-extension {level=3}
$A$, elemanları rasyonel olan bir matris olsun. $\mathbb{Q}$ üzerindeki minimal polinomunun, $\mathbb{C}$ üzerindeki minimal polinomu olduğunu gösterin. Krylov dizisini ya da $m_A$ polinomunun katsayılarının çözdüğü doğrusal denklem sistemini kullanın.
:::

::: exercise exr:minp-semisimple-real {level=3}
1. Gerçek bir kare matrisin ancak ve ancak $\mathbb{C}$ üzerinde köşegenleştirilebilir ise yarı basit olduğunu gösterin.
2. $\mathbb{R}$ üzerinde yarı basit bir operatörün her değişmez alt uzayı için bir değişmez tümleyeni olduğunu gösterin. $m_T$ polinomunun indirgenemez olduğu durumla başlayın.
:::

::: exercise exr:minp-ch-ring {level=4 source=lang2002}
$R$ değişmeli bir halka ve $A$, $R$ üzerinde $n \times n$ bir matris olsun. $R[x]$ içinde hesaplanan $\chi_A = \det(xI - A)$ için $\chi_A(A) = 0$ olduğunu ispatlayın. @thm:minp-cayley-hamilton teoreminin ispatının yalnızca değişmeli halka kurallarını kullandığını kontrol edin ve ispatı tam sayı matrislerine ve polinom matrislerine uygulayın.
:::

::: exercise exr:minp-nilpotent-count {level=4 source=fine1958}
$q$ bir asal sayı ve $\mathbb{F}_q$, $q$ elemanlı cisim olsun. Fine ve Herstein, $\mathbb{F}_q$ üzerindeki $n \times n$ nilpotent matrislerin sayısının $q^{n^2 - n}$ olduğunu ispatladı.

1. Formülü $n = 2$ için, $\mathbb{F}_2$ üzerindeki $2 \times 2$ nilpotent matrisleri sıralayarak, ayrıca $n = 2$ ve herhangi bir $q$ için izi ve determinantı $0$ olan matrisleri sayarak kontrol edin.
2. $\mathbb{F}_q$ üzerinde rastgele seçilen bir $n \times n$ matrisin nilpotent olma olasılığının neden $q^{-n}$ olduğunu açıklayın. Bir program $\mathbb{F}_2$ üzerinde $n = 3$ durumunu bir saniyeden kısa sürede kontrol eder ve $64$ böyle matris bulur.
:::
