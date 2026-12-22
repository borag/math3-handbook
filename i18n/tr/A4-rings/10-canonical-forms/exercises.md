---
title: Alıştırmalar
source: content/A4-rings/10-canonical-forms/exercises.md
source_hash: "3b5a4d97"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:canf-rational-from-factors {level=1}
$\mathbb{Q}$ üzerinde bir $A$ matrisinin değişmez çarpanları $x + 1$, $(x + 1)(x - 2)$ ve $(x + 1)(x - 2)^2$'dir. Matrisin boyutunu, $\chi_A$ ve $m_A$'yı bulun ve rasyonel kanonik biçimini yazın.
:::

::: exercise exr:canf-jordan-from-divisors {level=1}
$\mathbb{C}$ üzerinde bir $A$ matrisinin elemanter bölenleri $(x - 1)^3$, $x - 1$, $(x + 2)^2$, $x + 2$ ve $x - i$'dir. Jordan biçimini ve değişmez çarpanlarını yazın, $\chi_A$ ve $m_A$'yı bulun.
:::

::: exercise exr:canf-similar-three {level=1}
$\mathbb{Q}$ üzerindeki bu matrislerden hangi ikisi benzerdir? Değişmez çarpanları kullanın.
$$ A = \begin{pmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{pmatrix}, \quad B = \begin{pmatrix} 2 & 0 & 1 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{pmatrix}, \quad C = \begin{pmatrix} 2 & 1 & 0 \\ 0 & 2 & 1 \\ 0 & 0 & 2 \end{pmatrix} . $$
:::

::: exercise exr:canf-cayley-check {level=1}
$A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ olsun. $\chi_A$'yı bulun, $\chi_A(A) = 0$ olduğunu kontrol edin ve $A$'nın değişmez çarpanlarını bulun.
:::

::: exercise exr:canf-smith-three {level=2}
$A$ şu matris olsun:
$$ A = \begin{pmatrix} 3 & 1 & 0 \\ -1 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix} . $$
$xI - A$ matrisini satır ve sütun işlemleriyle $\mathbb{Q}[x]$ üzerinde Smith normal biçimine getirin. Sonra $A$'nın rasyonel kanonik biçimini ve Jordan biçimini yazın.
:::

::: exercise exr:canf-minpoly-from-smith {level=2}
$\mathbb{Q}$ üzerinde $6 \times 6$ bir $A$ matrisi için $xI - A$ matrisinin Smith normal biçimi $\operatorname{diag}(1, 1, 1, x, x(x - 1), x(x - 1)^2)$'dir. $\chi_A$'yı, $m_A$'yı, Jordan biçimini ve $A$'nın rankını bulun. $A$ köşegenleştirilebilir mi?
:::

::: exercise exr:canf-nilpotent-classes {level=2}
Nilpotent $3 \times 3$ matrislerin benzerlik sınıflarını listeleyin. Her sınıf için değişmez çarpanları ve $N$ ile $N^2$'nin ranklarını yazın. Nilpotent $5 \times 5$ matrislerin kaç sınıfı vardır?
:::

::: exercise exr:canf-transpose {level=2}
Bir cisim üzerindeki her $A$ kare matrisinin devriği $A^{\mathsf T}$'ye benzer olduğunu @thm:canf-similarity ile ispatlayın. İspatınızı @exr:rcf-transpose ile karşılaştırın.
:::

::: exercise exr:canf-f2-classes {level=2}
$2$ elemanlı cisim üzerindeki $2 \times 2$ matrislerin benzerlik sınıflarını, her sınıftan bir matris ve sınıfın büyüklüğüyle birlikte listeleyin. Bunlardan hangileri $\mathrm{GL}_2$'nin eşlenik sınıflarıdır? Simetrik grup $S_3$'ün eşlenik sınıflarıyla karşılaştırın.
:::

::: exercise exr:canf-diagonalizable {level=2}
Bunlardan hangilerinin $\mathbb{Q}$, $\mathbb{R}$ ve $\mathbb{C}$ üzerinde köşegenleştirilebilir olduğuna karar verin.

1. $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$.
2. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$.
3. $A^3 = A$ olan bir $A$ matrisi.
4. $F^3$ üzerinde $e_1 \mapsto e_2 \mapsto e_3 \mapsto e_1$ devirli permütasyonunun matrisi.

Madde 3 için, $2$ elemanlı cisim üzerinde neler değişir?
:::

::: exercise exr:canf-presentation-dimension {level=3}
Bu alıştırma, @thm:canf-presentation teoreminin ikinci kapsamasını boyut sayarak ispatlar.

1. $K = (xI - A)F[x]^n$ olsun. Sabit sütunların sınıflarının $F[x]^n / K$ uzayını $F$ üzerinde gerdiğini, dolayısıyla boyutunun en çok $n$ olduğunu gösterin.
2. $\varepsilon$ dönüşümünün belirlediği örten $F[x]^n / K \to V_A$ dönüşümünün bir izomorfizma olduğunu çıkarın.
3. $F[x]^n / K$ uzayının boyutunu ikinci bir yoldan, $xI - A$ matrisinin Smith normal biçiminden ve $\det(xI - A)$'nın derecesinden bulun.
:::

::: exercise exr:canf-real-similar {level=3}
@prop:canf-field-extension önermesinin 2. maddesini $F = \mathbb{R}$ ve $E = \mathbb{C}$ için değişmez çarpanları kullanmadan ispatlayın. $S = U + iV$ tersinir, $U$ ve $V$ gerçek olmak üzere $AS = SB$ olsun. Her gerçek $t$ için $A(U + tV) = (U + tV)B$ olduğunu gösterin. Sonra $\det(U + tV)$'nin $t$ değişkenine göre sıfırdan farklı bir polinom olduğunu gösterin ve $U + tV$'nin tersinir olduğu gerçek bir $t$ bulun.
:::

::: exercise exr:canf-classes-three {level=3}
$F$, $q$ elemanlı sonlu bir cisim olsun. $F$ üzerinde $3 \times 3$ matrislerin $q^3 + q^2 + q$ benzerlik sınıfı olduğunu ve $\mathrm{GL}_3(F)$ grubunun $q^3 - q$ eşlenik sınıfı olduğunu gösterin. İlk sayıyı @exr:rcf-f2-classes ile kontrol edin.
:::

::: exercise exr:canf-commuting {level=3}
$A$, $F$ üzerinde $n \times n$ bir matris olsun.

1. $n \times n$ bir $S$ matrisinin, ancak ve ancak $v \mapsto Sv$ dönüşümü bir $V_A \to V_A$ $F[x]$-modül homomorfizması ise $A$ ile değişmeli olduğunu gösterin.
2. $V_A$ devirli olsun, $V_A \cong F[x]/(d)$. Her $F[x]/(d) \to F[x]/(d)$ homomorfizmasının bir $\bar g$ sınıfıyla çarpma olduğunu gösterin. $A$ ile değişmeli olan matrislerin $g(A)$ polinomları olduğunu ve $n$ boyutlu bir uzay oluşturduğunu çıkarın.
3. Değişmez çarpanları $d_1, \dots, d_s$ olan genel bir $A$ için, $A$ ile değişmeli olan matrislerin $\sum_{i, j} \deg \gcd(d_i, d_j)$ boyutlu bir uzay oluşturduğunu gösterin. @prop:modh-hom-cyclic içindeki devirli gruplarda olduğu gibi $\operatorname{Hom}(F[x]/(a), F[x]/(b)) \cong F[x]/(\gcd(a, b))$ olduğunu kullanın.
:::

::: exercise exr:canf-weierstrass {level=4 source=weierstrass1868}
Weierstrass, kuadratik form çiftlerini, yani simetrik matrislerin $xB - A$ demetlerini, $xB - A$ matrisinin $F[x]$ üzerindeki elemanter bölenleriyle sınıflandırdı [@weierstrass1868]. $F$ üzerinde $n \times n$ matrislerin iki demeti $xB - A$ ve $xB' - A'$, sabit tersinir $P$ ve $Q$ matrisleri için $P(xB - A)Q = xB' - A'$ ise *kesin denk* olarak adlandırılır.

1. $B$ ve $B'$ tersinir olsun. $xB - A$ demetinin $xI - B^{-1}A$ ile kesin denk olduğunu gösterin.
2. Weierstrass teoremini bu tür demetler için ispatlayın: $xB - A$ ve $xB' - A'$ demetleri, ancak ve ancak $F[x]$ üzerinde Smith normal biçimleri aynı ise kesin denktir.
3. Makalenin elemanter bölenlere verdiği adı ve “$B$ tersinirdir” koşulunun yerine demetin determinantı üzerinde ihtiyaç duyduğu koşulu bulun.
:::

::: exercise exr:canf-frobenius {level=4 source=frobenius1879}
Frobenius, $xI - A$ matrisinin değişmez çarpanlarını minörlerinin en büyük ortak bölenlerinden okudu [@frobenius1879]. Bunların sonuncusu minimal polinomu verir. $\Delta_{n-1}$, $xI - A$ matrisinin $(n - 1) \times (n - 1)$ minörlerinin monik en büyük ortak böleni olsun.

1. @prop:snf-minors ve @thm:canf-cayley-hamilton ile $m_A = \chi_A / \Delta_{n-1}$ olduğunu gösterin.
2. $\operatorname{adj}(xI - A)$ ek matrisinin elemanları, işaret farkıyla bu minörlerdir. Yani $F[x]$ üzerinde bir $C(x)$ matrisi için $\operatorname{adj}(xI - A) = \Delta_{n-1} C(x)$ olur. $(xI - A) C(x) = m_A(x) I$ olduğunu gösterin.
3. Her iki maddeyi @ex:canf-ranks içindeki $A$ matrisi için kontrol edin.
:::

::: exercise exr:canf-compute {level=2 compute=true}
`examples/A4/canonical` paketini kullanın.

1. @ex:canf-ranks içindeki $A$ matrisinin ve $A + A^{\mathsf T}$ matrisinin değişmez çarpanlarını ve rasyonel kanonik biçimini bulun.
2. $J = J_3(1) \oplus J_2(1) \oplus J_1(-2)$ matrisini kurun ve rastgele tersinir bir tam sayı matrisi $S$ ile $SJS^{-1}$ olarak gizleyin. `Jordan` fonksiyonunun $J$'nin bloklarını yeniden bulduğunu kontrol edin.
3. Elemanları $-2$ ile $2$ arasında olan $10^4$ rastgele $3 \times 3$ matris alın. $V_A$'nın kaç kez devirli olduğunu, yani $A$'nın kaç kez tek bir değişmez çarpanı olduğunu ve `Jordan` fonksiyonunun kaç kez $\chi_A$'nın $\mathbb{Q}$ üzerinde doğrusal çarpanlara ayrıldığını bildirdiğini sayın.
:::

## Konuşalım

- A2 üç ispat verdi: biri rasyonel biçim için, biri Jordan biçimi için, biri Cayley-Hamilton için. Bu bölüm tek bir teorem verdi ve üçünü ondan okudu. Her yaklaşımın, öbürünün gizlediği neyi öğrettiğini bir arkadaşınızla tartışın.
- Jordan biçimi özdeğerleri gerektirir, rasyonel biçim gerektirmez. Kesin aritmetikte hangi biçimi, kayan noktada hangi biçimi hesaplayacağınızı konuşun. Kayan noktada $A$'daki küçük bir değişiklik blokları değiştirebilir.
- Küçük bir proje: $q = 2, 3, 5$ için $q$ elemanlı cisim üzerindeki bütün $2 \times 2$ matrisleri listeleyin, değişmez çarpanlarına göre sınıflara ayırın ve sınıf büyüklüklerini @prop:canf-classes-gl2 ile karşılaştırın.
