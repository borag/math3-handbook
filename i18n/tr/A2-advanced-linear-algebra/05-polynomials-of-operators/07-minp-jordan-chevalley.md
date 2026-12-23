---
title: Yarı basit artı nilpotent
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/07-minp-jordan-chevalley.md
source_hash: "b3b6b6e2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ kayma matrisi, $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ olmak üzere $I + N$ biçimindedir: birbiriyle değişmeli olan köşegenleştirilebilir bir parça ile nilpotent bir parça. Bu kısım, her karmaşık operatörün bu biçimde ve yalnızca tek bir biçimde ayrıştığını gösterir.

::: definition def:minp-semisimple (Yarı basit operatör)
$F$ üzerindeki sonlu boyutlu bir uzayda bir $S$ operatörünün minimal polinomu, $F$ üzerinde birbirinden farklı monik indirgenemez polinomların çarpımı ise $S$'ye **yarı basit operatör** (semisimple operator) denir.
:::

::: lean def:minp-semisimple
:::

$\mathbb{C}$ üzerinde indirgenemez polinomların derecesi $1$'dir. Bu yüzden @thm:minp-diagonalizable gereğince karmaşık bir uzaydaki bir operatör ancak ve ancak köşegenleştirilebilir ise yarı basittir. $\mathbb{R}$ üzerinde dik açı kadar dönme, $m = x^2 + 1$ ile yarı basittir ama köşegenleştirilebilir değildir. Bir gerçek matris ancak ve ancak $\mathbb{C}$ üzerinde köşegenleştirilebilir ise yarı basittir (@exr:minp-semisimple-real). Ad, Bölüm 7'deki modüller teorisinden gelir: bir operatör ancak ve ancak her değişmez alt uzayının değişmez bir tümleyeni varsa yarı basittir.

::: theorem thm:minp-jordan-chevalley (Jordan-Chevalley ayrışımı) {lean="none: Mathlib has the Jordan-Chevalley decomposition with S semisimple over a perfect field, but not the form with S diagonalizable for a split characteristic polynomial"}
$V$, $F$ üzerinde sonlu boyutlu bir uzay ve $T$, karakteristik polinomu $F$ üzerinde parçalanan bir operatör olsun. Şu koşulları sağlayan $S$ ve $N$ operatörleri vardır ve bunlar tektir:

1. $T = S + N$;
2. $S$ köşegenleştirilebilir ve $N$ nilpotent;
3. $SN = NS$.

$S$ ve $N$'nin ikisi de $T$'nin polinomudur.
:::

::: proof
Varlık. $m_T = (x - \lambda_1)^{e_1} \cdots (x - \lambda_k)^{e_k}$ olsun ve $\lambda_i$ birbirinden farklı olsun. $V_1, \dots, V_k$ ve $E_1, \dots, E_k$, @thm:minp-primary-decomposition içindeki birincil bileşenler ve izdüşümler olsun. Şunu alın:
$$ S = \lambda_1 E_1 + \dots + \lambda_k E_k, \qquad N = T - S. $$
$E_i$ operatörleri $T$'nin polinomu olduğu için ikisi de $T$'nin polinomudur, dolayısıyla değişmelidirler. $V_i$ üzerinde $S$, $\lambda_i I$ gibi etki eder. Bu yüzden $V_i$ uzaylarının tabanlarından oluşan bir taban, $S$'nin özvektörlerinden oluşur ve $S$ köşegenleştirilebilirdir. $V_i$ üzerinde $N$, $T - \lambda_i I$ gibi etki eder ve $(T - \lambda_i I)^{e_i}$, $V_i$ üzerinde sıfırdır. $e = \max e_i$ için $N^e$ her $V_i$ üzerinde sıfırdır, dolayısıyla $N^e = 0$.

Teklik. $T = S' + N'$ böyle ikinci bir çift olsun. O zaman $S'$, $T = S' + N'$ ile değişmelidir, dolayısıyla $T$'nin her polinomuyla, özellikle $S$ ve $N$ ile de değişmelidir. Aynı biçimde $N'$ de $S$ ve $N$ ile değişmelidir. Şimdi $S - S' = N' - N$ olur. Sol taraf köşegenleştirilebilirdir, çünkü $S$ ve $S'$ köşegenleştirilebilir ve değişmelidir, yani ortak bir özvektör tabanları vardır (Bölüm 4, @thm:inv-simultaneous-diagonal). Sağ taraf nilpotenttir: $N^a = 0$ ve $N'^b = 0$ ise, değişmeli $N'$ ve $-N$ için binom formülü $(N' - N)^{a + b} = 0$ olduğunu gösterir. Tek özdeğeri $0$ olan köşegenleştirilebilir bir operatör $0$'dır. Demek ki $S = S'$ ve $N = N'$.
:::

$(S, N)$ çiftine $T$'nin **Jordan-Chevalley ayrışımı** (Jordan-Chevalley decomposition) denir. $S$ ve $N$ onun yarı basit parçası ve nilpotent parçasıdır. Her $V_i$ birincil bileşeni üzerinde yarı basit parça $\lambda_i$ çarpanıyla uzatma, nilpotent parça ise kayma uygular (@fig:minp-stretch-shear).

::: figure fig:minp-stretch-shear {fig=a2-minp-stretch-shear width=0.95}
$m_A = (x - 2)^2$ olan $A = \begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$ matrisi, $S = 2I$ ve $N = A - 2I$ ile $S + N$ biçimindedir ve $N^2 = 0$'dır. Bir birim kare ve görüntüleri: $S$ altında ($2$ katına uzatma), $N$ altında ($(1, -1)$ vektörünün doğrusu üzerine bir dönüşüm, $N^2 = 0$) ve $A = S + N$ altında.
:::

::: example ex:minp-jordan-chevalley (3'e 3'lük bir ayrışım)
$A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$ olsun; bu matris için $m_A = (x - 2)^2 (x - 3)$'tür. $(x - 2)^2$ ve $x - 3$ için Bézout özdeşliği $(x - 2)^2 - (x - 1)(x - 3) = 1$'dir. Böylece $E_1 = -(A - I)(A - 3I) = \operatorname{diag}(1, 1, 0)$ ve $E_2 = (A - 2I)^2 = \operatorname{diag}(0, 0, 1)$ olur. Sonra $S = 2E_1 + 3E_2 = \operatorname{diag}(2, 2, 3)$ ve $N = A - S$ olur. $N$'nin sıfırdan farklı tek elemanı, $1$. satır ve $2$. sütundaki $1$'dir.
:::

::: pitfall pit:minp-diagonal-part (Köşegen, yarı basit parça değildir)
Bir üçgen matriste köşegen kısım ile köşegenin üstündeki kısım değişmeli olmak zorunda değildir. $A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$ için $D = \operatorname{diag}(1, 2)$ köşegeni ve $A - D = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ değişmeli değildir. Burada $m_A = (x - 1)(x - 2)$ olduğundan $A$ köşegenleştirilebilirdir: $S = A$ ve $N = 0$. @ex:minp-jordan-chevalley örneğinde iki parça değişmelidir, çünkü köşegen dışındaki $1$, $2$ özdeğerinin bloğunun içinde durur.
:::

## Üstel

A1, köşegenleştirilebilir $A$ için $e^{tA}$ değerini hesapladı (A1, @thm:exp-diagonal). Ayrışım bunu her karmaşık $A$ için verir. $S$ ile $N$ değişmeli olduğu için $e^{t(S + N)} = e^{tS} e^{tN}$ olur; ispat sayılardakiyle aynıdır. $N^e = 0$ olduğundan $e^{tN}$ serisi biter:
$$ e^{tA} = e^{tS} \left( I + tN + \frac{t^2}{2!} N^2 + \dots + \frac{t^{e-1}}{(e-1)!} N^{e-1} \right). $$
Kayma için $S = I$ ve $N^2 = 0$ olduğundan $e^{tA} = e^t (I + tN) = \begin{bmatrix} e^t & t e^t \\ 0 & e^t \end{bmatrix}$ bulunur. $t e^t$ çarpanı yenidir: köşegenleştirilebilir bir matristen gelemez. Bölüm 6, $N$'yi en basit biçimiyle, yani kaydırmaların toplamı olarak yazar ve $x' = Ax$ denkleminin bütün çözümlerini ondan okur.

::: check chk:minp-jordan-chevalley
$\begin{bmatrix} 5 & 4 \\ -1 & 1 \end{bmatrix}$ matrisinin Jordan-Chevalley ayrışımını bulun. Karakteristik polinomu $(x - 3)^2$'dir.
:::
