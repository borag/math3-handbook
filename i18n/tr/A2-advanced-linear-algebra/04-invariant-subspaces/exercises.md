---
title: Alıştırmalar
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/exercises.md
source_hash: "6b8783ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:inv-direct-test {level=1}
Her toplamın direkt olup olmadığına karar verin. Direkt değilse, iki farklı biçimde ayrışan sıfırdan farklı bir vektör bulun.

1. $\mathbb{R}^3$ içinde $(1, 0, 0)$, $(0, 1, 0)$ ve $(1, 1, 1)$ noktalarından geçen doğrular.
2. $\mathbb{R}^4$ içinde, $x_1 = x_2$ olan vektörlerin alt uzayı $U$ ve $W = \operatorname{span}((1, 0, 0, 0), (0, 0, 1, 1))$ alt uzayı.
3. $\mathcal{P}_2$ içinde $1$'den, $x$'ten ve $1 + x + x^2$'den geçen doğrular.
4. Gerçek $2 \times 2$ matrisler uzayında simetrik matrisler ve $A^{\mathsf T} = -A$ koşulunu sağlayan matrisler.
:::

::: exercise exr:inv-projection-along {level=1}
1. $\mathbb{R}^2$'nin $(1, 2)$ noktasından geçen doğruya, $(1, -1)$ noktasından geçen doğru boyunca izdüşümünün matrisini bulun. $P^2 = P$ olduğunu kontrol edin.
2. $\mathbb{R}^3$'ün $x + y + z = 0$ düzlemine, $(1, 0, 0)$ noktasından geçen doğru boyunca izdüşümünün matrisini bulun.
:::

::: exercise exr:inv-diagonal-invariant {level=1}
$D = \operatorname{diag}(1, 2, 3)$ matrisi $\mathbb{R}^3$ üzerinde etki etsin.

1. $\{e_1, e_2, e_3\}$ kümesinin her alt kümesinin gerdiği alt uzayın $D$ altında değişmez olduğunu gösterin. Bu türden kaç alt uzay vardır?
2. $D$'nin bütün değişmez doğrularını bulun.
3. $x = y$ düzlemi $D$ altında değişmez midir?
4. @lem:inv-restriction-diagonalizable lemmasını kullanarak $D$'nin madde 1'deki alt uzaylardan başka değişmez alt uzayı olmadığını gösterin.
:::

::: exercise exr:inv-check-invariant {level=1}
$A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$ olsun. Şu alt uzaylardan hangileri $A$ altında değişmezdir: $\operatorname{span}(e_1)$, $\operatorname{span}(e_2)$, $\operatorname{span}(e_1, e_2)$, $\operatorname{span}(e_3)$, $\operatorname{span}(e_1 + e_3)$? Değişmez olan her biri için kısıtlamanın matrisini verin.
:::

::: exercise exr:inv-rotation {level=2}
$R$, $\mathbb{R}^3$'ün $z$-ekseni $L$ etrafında $0 < \theta < \pi$ olan bir $\theta$ açısı kadar dönmesi olsun.

1. $R$'nin tek gerçek özdeğerinin $1$ olduğunu ve özuzayının $L$ olduğunu gösterin.
2. $R$'nin yalnızca $\{0\}$, $L$, $L^\perp$ düzlemi ve $\mathbb{R}^3$ değişmez alt uzaylarına sahip olduğunu ispatlayın. $U \neq L^\perp$ olan bir düzlem için $U \cap L^\perp$ kümesine bakın.
3. $\theta = \pi$ olduğunda ne değişir?
:::

::: exercise exr:inv-derivative {level=2}
$D$, $\mathcal{P}_n$ üzerindeki türev olsun. $D$'nin değişmez alt uzaylarının $\{0\}$ ile $\mathcal{P}_0, \mathcal{P}_1, \dots, \mathcal{P}_n$ olduğunu ispatlayın. Değişmez bir $U$ alt uzayında derecesi en büyük olan bir polinomdan başlayın.
:::

::: exercise exr:inv-shift {level=2}
$L$, gerçek diziler uzayında $L(a_0, a_1, a_2, \dots) = (a_1, a_2, a_3, \dots)$ ile verilen sola kaydırma olsun.

1. Her $\lambda$ gerçek sayısının $L$'nin bir özdeğeri olduğunu gösterin ve özvektörlerini bulun.
2. Her $k$ için $a_{k+2} = a_{k+1} + a_k$ koşulunu sağlayan dizilerin $2$ boyutlu bir değişmez $U$ alt uzayı oluşturduğunu gösterin.
3. $f = (1, 0, 1, 1, 2, \dots)$, $g = (0, 1, 1, 2, 3, \dots)$ tabanında $L|_U$'nun matrisini ve özdeğerlerini bulun.
:::

::: exercise exr:inv-quotient-matrix {level=2}
1. $A = \begin{bmatrix} 1 & 2 & 3 \\ 0 & 4 & 5 \\ 0 & 6 & 7 \end{bmatrix}$ ve $U = \operatorname{span}(e_1)$ olsun. $e_2 + U$, $e_3 + U$ tabanında $A/U$'nun matrisini bulun ve $A$'nın karakteristik polinomunu çarpanlarına ayırın.
2. $A = \begin{bmatrix} 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix}$ ve $U = \operatorname{span}((1, 1, 1))$ olsun. $U$'nun değişmez olduğunu gösterin, $e_2 + U$, $e_3 + U$ tabanında $A/U$'nun matrisini bulun ve $A$'nın özdeğerlerini bulun.
:::

::: exercise exr:inv-projection-eigen {level=2}
$P$, $n$ boyutlu bir $V$ uzayında bir izdüşüm olsun.

1. $P$'nin her özdeğerinin $0$ ya da $1$ olduğunu gösterin.
2. $P$'nin köşegenleştirilebilir olduğunu ve köşegen matrisinin $\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$ olduğunu gösterin.
3. $\mathbb{R}$ üzerinde $P$'nin izinin rankına eşit olduğunu gösterin.
:::

::: exercise exr:inv-compute-oblique {level=2 compute=true}
$\mathbb{R}^4$ içinde $U = \operatorname{span}((1, 0, 1, 0), (0, 1, 0, 1))$ ve $W = \operatorname{span}((1, 1, 0, 0), (0, 0, 1, -1))$ olsun.

1. @alg:inv-oblique-projection algoritmasını ya da `examples/A2/proj` içindeki `Oblique` fonksiyonunu kullanarak $U$ üzerine $W$ boyunca $P$ izdüşümünü bulun. $P^2 = P$ olduğunu, $P$'nin $W$ üzerinde $0$ olduğunu ve $P$'nin izinin $2$ olduğunu kontrol edin.
2. $P$ bir ortogonal izdüşüm müdür?
3. $W$'nin ikinci vektörünü $(0, 0, 1, 1)$ ile değiştirin. Algoritma ne bildirir ve neden?
:::

::: exercise exr:inv-lean-kernel {level=2 lean=true}
$S$ ve $T$, $V$ üzerinde $ST = TS$ olan operatörler olsun. $\ker T$ ve $\operatorname{im} T$ alt uzaylarının $S$ altında değişmez olduğunu ispatlayın. $\mathbb{R}^2$ üzerinde, birbiriyle değişmeli olmayan ve $\ker T$'nin $S$ altında değişmez olmadığı $S$ ve $T$ operatörlerine bir örnek verin.
:::

::: lean exr:inv-lean-kernel
:::

::: exercise exr:inv-projection-family {level=3}
$P_1, \dots, P_k$, $V$ üzerinde $i \neq j$ için $P_i P_j = 0$ ve $P_1 + \dots + P_k = I$ koşullarını sağlayan operatörler olsun. Her $P_j$'nin bir izdüşüm olduğunu, $V = \operatorname{im} P_1 \oplus \dots \oplus \operatorname{im} P_k$ olduğunu ve $P_j$'nin $\operatorname{im} P_j$ üzerine, diğer görüntülerin toplamı boyunca izdüşüm olduğunu ispatlayın. Bu, @prop:inv-projection-family önermesinin karşıtıdır ve $k = 2$ için @thm:inv-projection-correspondence teoremidir.
:::

::: exercise exr:inv-real-odd {level=3}
1. Boyutu tek sayı olan bir gerçek uzay üzerindeki her operatörün bir özvektörü olduğunu ispatlayın.
2. $A = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$ olsun. $\omega = e^{2\pi i/3}$ özdeğeri için karmaşık bir özvektör bulun ve @prop:inv-real-invariant önermesinin ispatını kullanarak $A$'nın değişmez bir düzlemini bulun. Bu hangi düzlemdir?
:::

::: exercise exr:inv-quotient-diagonalizable {level=3}
$T$, sonlu boyutlu bir $V$ uzayında köşegenleştirilebilir olsun ve $U$, $T$ altında değişmez olsun.

1. $U$'nun, $T$ altında yine değişmez olan bir $W$ tümleyeni olduğunu ispatlayın.
2. $T/U$'nun köşegenleştirilebilir olduğunu ispatlayın.
3. Her iki maddenin de üçgenleştirilebilir ama köşegenleştirilebilir olmayan bir operatör için geçersiz olduğunu bir örnekle gösterin.
:::

::: exercise exr:inv-triangularize-3 {level=3}
$A = \begin{bmatrix} 1 & 1 & 0 \\ -1 & 3 & 0 \\ 1 & -1 & 2 \end{bmatrix}$ olsun. $2$'nin tek özdeğer olduğunu gösterin, özuzayını bulun ve $A$'nın köşegenleştirilebilir olmadığını gösterin. Sonra $Q^{-1} A Q$ üst üçgen olacak biçimde tersinir bir $Q$ bulun.
:::

::: exercise exr:inv-commuting-projections {level=3}
$P$ ve $Q$, $V$ üzerinde $PQ = QP$ olan izdüşümler olsun. $PQ$'nun, görüntüsü $\operatorname{im} P \cap \operatorname{im} Q$ ve çekirdeği $\ker P + \ker Q$ olan bir izdüşüm olduğunu ispatlayın. $PQ \neq QP$ olduğunda $PQ$'nun izdüşüm olmak zorunda olmadığını $\mathbb{R}^2$ içinde bir örnekle gösterin.
:::

::: exercise exr:inv-common-eigenvector-family {level=4 source=axler2024}
$\mathcal{F}$, sonlu boyutlu karmaşık bir $V \neq \{0\}$ uzayında, bir küme olarak sonsuz da olabilen ve $\mathcal{F}$ içindeki her $S, T$ için $ST = TS$ koşulunu sağlayan operatörler kümesi olsun. $\mathcal{F}$'nin bütün operatörlerinin ortak bir özvektörü olduğunu ispatlayın. $V$'nin bir tabanının hepsini birden üst üçgen yaptığını çıkarın.
:::

::: exercise exr:inv-nilpotent-chain {level=4 source=roman2008}
$S$, $F^n$ üzerinde @ex:inv-shift içindeki kaydırma olsun ve $V_j$, ilk $n - j$ elemanı $0$ olan vektörlerin alt uzayı olsun, böylece $\dim V_j = j$ olur. $V_0, V_1, \dots, V_n$ alt uzaylarının $S$'nin tek değişmez alt uzayları olduğunu ispatlayın. Demek ki değişmez alt uzaylar bir zincir oluşturur, yani herhangi ikisinden biri öbürünün içinde yer alır. $F^3$ üzerindeki $\operatorname{diag}(0, 0, 1)$ operatörünün, hiçbiri öbürünü içermeyen iki değişmez alt uzayı olduğunu gösterin.
:::
