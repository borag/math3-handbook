---
title: Alıştırmalar
source: content/A6-modules/11-artin-wedderburn/exercises.md
source_hash: "d6f0c431"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:artw-q-m2q {level=1}
$R = \mathbb{Q} \times M_2(\mathbb{Q})$ olsun.

1. İzomorfizma farkıyla basit $R$-modüllerini ve her birinin endomorfizma halkasını bulun.
2. ${}_R R$ modülünü basit modüllerin direkt toplamı olarak yazın ve $\mathbb{Q}$ üzerindeki boyutu kontrol edin.
:::

::: exercise exr:artw-m3h {level=1}
$R = M_3(\mathbb{H})$ olsun. $\dim_{\mathbb{R}} R$ değerini, basit $R$-modülü $S$'yi ve $\dim_{\mathbb{R}} S$ değerini bulun. $\operatorname{End}_R(S) \cong \mathbb{H}$ olduğunu gösterin ve ${}_R R$ içindeki $S$ kopyalarının sayısını bulun.
:::

::: exercise exr:artw-c-c4 {level=1}
$C_4 = \langle x \rangle$ olmak üzere $\mathbb{C}[C_4] \cong \mathbb{C}^4$ olduğunu gösterin. $xe = ie$ koşulunu sağlayan ilkel idempotent $e$ elemanını bulun.
:::

::: exercise exr:artw-which-simple {level=1}
Hangi halkaların basit, hangilerinin yarı basit olduğuna karar verin: $M_3(\mathbb{F}_5)$, $\mathbb{Z}/7 \times \mathbb{Z}/7$, $\mathbb{H}$, üst üçgen matrisler $T_2(\mathbb{Q})$, Weyl cebiri $A_1(\mathbb{Q})$ ve $\mathbb{Z}$.
:::

::: exercise exr:artw-m2z-ideals {level=2}
1. $\begin{bmatrix} 4 & 6 \\ 0 & 10 \end{bmatrix}$ matrisinin ürettiği $M_2(\mathbb{Z})$ içindeki iki yanlı ideali bulun.
2. $L$, satırları $\mathbb{Z}(1, 2)$ içinde olan tam sayı matrislerinin kümesi olsun. $L$'nin bir sol ideal olduğunu, ama iki yanlı ideal olmadığını gösterin.
3. $M_2(\mathbb{Z})/M_2(n\mathbb{Z}) \cong M_2(\mathbb{Z}/n)$ olduğunu gösterin ve bunun basit halka olduğu $n$ değerlerini bulun.
:::

::: exercise exr:artw-r-c3 {level=2}
$C_3 = \langle x \rangle$ olsun. $\mathbb{R}[C_3] \cong \mathbb{R} \times \mathbb{C}$ olduğunu, iki merkezî idempotent $\frac{1}{3}(1 + x + x^2)$ ve $\frac{1}{3}(2 - x - x^2)$ ile birlikte gösterin. $\mathbb{C}[C_3]$ ve $\mathbb{Q}[C_3]$ halkalarını cisimlerin çarpımı olarak yazın.
:::

::: exercise exr:artw-d4-q8 {level=2}
$D_4 = \langle r, s \mid r^4 = s^2 = 1, \ srs^{-1} = r^{-1} \rangle$ olsun.

1. $\mathbb{R}[D_4] \cong \mathbb{R}^4 \times M_2(\mathbb{R})$ olduğunu gösterin. $\frac{1}{2}(1 \pm r^2)$ merkezî idempotentlerini kullanın ve $r$ ile $s$'yi sırasıyla $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ ve $\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}$ matrislerine gönderin.
2. $\mathbb{R}[D_4]$ halkasının merkezinin bir tabanını bulun ve boyutunu Madde 1 ile karşılaştırarak kontrol edin.
:::

::: exercise exr:artw-center-mnd {level=2}
$D$ bir bölme halkası olsun. $M_n(D)$ halkasının merkezinin, $c$ elemanı $D$'nin merkezinde olan $cI$ skaler matrislerinin kümesi olduğunu gösterin. $D, D'$ cisim olmak üzere $M_n(D) \cong M_m(D')$ olmasının $n = m$ ve $D \cong D'$ sonucunu zorunlu kıldığını çıkarın.
:::

::: exercise exr:artw-q-c3c3 {level=2}
$\mathbb{Q}[C_3 \times C_3] \cong \mathbb{Q} \times \mathbb{Q}(\zeta_3)^4$ ve $\mathbb{Q}[C_9] \cong \mathbb{Q} \times \mathbb{Q}(\zeta_3) \times \mathbb{Q}(\zeta_9)$ olduğunu gösterin. İki halkanın, $\mathbb{C}$ üzerinde ikisi de $\mathbb{C}^9$ olduğu hâlde, izomorf olmadığını gösterin.
:::

::: exercise exr:artw-brauer-fails {level=2}
$R = T_3(\mathbb{Q})$, üst üçgen $3 \times 3$ matrislerin halkası olsun.

1. $\mathbb{Q} E_{11}$ ve $\mathbb{Q} E_{13}$ kümelerinin $R$'nin minimal sol idealleri olduğunu gösterin.
2. Bunlardan hangisi bir $e$ idempotenti için $Re$ biçimindedir ve hangisinin ${}_R R$ içinde bir tümleyeni vardır? @lem:artw-brauer ile karşılaştırın.
:::

::: exercise exr:artw-weyl-char-p {level=3}
$k$, $\operatorname{char} k = p > 0$ olan bir cisim olsun ve $A$, $k$ üzerinde $X$ ile $\partial$ tarafından $\partial X - X \partial = 1$ bağıntısıyla üretilen halka olsun. $X^p$ elemanının $A$ içinde merkezî olduğunu gösterin. $X$, $x$ olarak ve $\partial$, $d/dx$ olarak etki etsin. $X^p \neq 0$ olduğunu göstermek için $k[x]$ modülünü, $A X^p \neq A$ olduğunu göstermek için $k[x]/(x^p)$ modülünü kullanın. Böylece $A$ basit değildir.
:::

::: exercise exr:artw-central-idempotents {level=3}
$R \cong R_1 \times \dots \times R_r$ olsun ve her $R_i$ basit olsun. $R$'nin her iki yanlı idealinin, bir $S$ alt kümesi için $\prod_{i \in S} R_i$ biçiminde olduğunu gösterin; böylece $R$'nin tam olarak $2^r$ tane iki yanlı ideali vardır. $e_i$, $R_i$'nin birimini $R$'nin bir elemanı olarak göstersin. $e_1, \dots, e_r$ elemanlarının, $0$'dan farklı iki ortogonal merkezî idempotentin toplamı olmayan, $e \neq 0$ merkezî idempotentlerin tamamı olduğunu gösterin.
:::

::: exercise exr:artw-dim8 {level=3}
1. İzomorfizma farkıyla $8$ boyutlu yarı basit $\mathbb{C}$-cebirlerini listeleyin.
2. $M_2(\mathbb{C})^2$ halkasının hiçbir $G$ grubu için $\mathbb{C}[G]$ olmadığını gösterin. Diğer ikisinden hangisi, $G$ değişmeli bir grup olmak üzere, $\mathbb{C}[G]$ biçimindedir?
:::

::: exercise exr:artw-end-infinite {level=3}
$V$, bir $k$ cismi üzerinde sayılabilir sonsuz boyutlu bir vektör uzayı olsun ve $R = \operatorname{End}_k(V)$ olsun. Sonlu ranklı dönüşümlerin $0 \neq I \neq R$ koşulunu sağlayan bir iki yanlı ideal $I$ oluşturduğunu gösterin. $v_1, v_2, \dots$, $V$'nin bir tabanı olsun ve $W_m = \langle v_1, \dots, v_m \rangle$ olsun. $R$'nin sol Artin olmadığını göstermek için $\{f : f(W_m) = 0\}$ sol ideallerini kullanın.
:::

::: exercise exr:artw-wedderburn1908 {level=4 source=wedderburn1908}
$A$, bir $k$ cismi üzerinde sonlu boyutlu bir cebir olsun.

1. İki nilpotent iki yanlı idealin toplamının nilpotent olduğunu gösterin. $A$'nın en büyük nilpotent iki yanlı ideali $N$'ye sahip olduğunu çıkarın.
2. $A/N$ halkasının $0$ dışında nilpotent iki yanlı ideali olmadığını gösterin. @thm:artw-no-nilpotent ile $A/N$'nin yarı basit olduğunu çıkarın.
3. $A = T_2(k)$ için $N$ ve $A/N$'yi bulun ve bulduğunuz $N$'nin en büyük nilpotent ideal olduğunu gösterin.
:::

::: exercise exr:artw-artin1927 {level=4 source=artin1927}
Artin, sol ideallerde her iki zincir koşulunu da varsaydı. Bu alıştırma, azalan koşulun diğeri olmadan ne kadar ileri gittiğini gösterir.

1. $R$, sıfır böleni olmayan bir sol Artin halkası ve $a \neq 0$ olsun. $a$'nın bir sol tersi olduğunu göstermek için $Ra \supseteq Ra^2 \supseteq \dots$ zincirini kullanın. $R$'nin bir bölme halkası olduğunu çıkarın.
2. $0$ dışında nilpotent elemanı olmayan bir sol Artin halkasının, bölme halkalarının sonlu çarpımı olduğunu gösterin.
3. $\mathbb{Z}$ halkasının sıfır böleni olmadığını ve bir bölme halkası olmadığını gösterin. Hangi varsayım bozulur?
:::

::: exercise exr:artw-compute {level=2 compute=true}
`examples/A6/wedderburn` içindeki `CyclicQ`, `RealCyclic` ve `AbelianQ` fonksiyonlarını ya da @alg:artw-blocks algoritmasını izleyen kendi programınızı kullanın.

1. $n \leq 24$ için $\mathbb{Q}[C_n]$ halkasındaki cisimlerin boyutlarını ve $\mathbb{R}[C_n] \cong \mathbb{R}^a \times \mathbb{C}^b$ olacak şekilde $(a, b)$ ikilisini listeleyin. $a + 2b = n$ olduğunu kontrol edin.
2. $n \leq 24$ için hangi $n$ değerlerinde $\mathbb{Q}[C_n]$ ve $\mathbb{R}[C_n]$ halkalarının çarpan sayısı aynıdır?
3. $16$ mertebeli beş değişmeli grubun beş farklı $\mathbb{Q}[G]$ halkası verdiğini gösterin.
:::

::: exercise exr:artw-lean {level=2 lean=true}
Mathlib'de `IsSimpleRing R`, $R$'nin basit bir halka olduğunu söyler. @thm:artw-matrix-simple içindeki gibi $M_2(\mathbb{Q})$ halkasının basit olduğunu gösterin.

```lean
example : IsSimpleRing (Matrix (Fin 2) (Fin 2) ℚ) := by
  sorry
```
:::
