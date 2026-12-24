---
title: Çözümler
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/solutions.md
source_hash: "e0a95266"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:inv-direct-sums
Hayır. $(1, 1, 0)$ vektörü ilk iki doğrunun toplamındadır, bu yüzden test 3, $j = 3$ için sağlanmaz. Test 4 de sağlanmaz: üç doğru, boyutu $3$ değil $2$ olan $z = 0$ düzlemini verir. Her doğru çifti yalnızca $0$'da kesişir, @pit:inv-pairwise içindeki gibi.
:::

::: answer chk:inv-projections
Evet: $P^2 = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix} = P$. Görüntüsü $(1, 0)$'dan geçen doğru, çekirdeği $(1, -1)$'den geçen doğrudur. Yani ikinci doğru boyunca birinci doğru üzerine izdüşümdür. Ortogonal değildir, çünkü $P^{\mathsf T} \neq P$ (@prop:inv-orthogonal-case).
:::

::: answer chk:inv-invariant
$\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}(1, 1) = (3, 3)$, bu yüzden doğru değişmezdir: $(1, 1)$ bir özvektördür. $\begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}(1, 1) = (3, 1)$ doğru üzerinde değildir, bu yüzden doğru ikinci matris altında değişmez değildir.
:::

::: answer chk:inv-block-triangular
$Ae_1 = (1, 0, 4)$, $Ae_2 = (2, 3, 5)$ ve $Ae_3 = (0, 0, 6)$. Yalnızca $\operatorname{span}(e_1, e_3)$ değişmezdir. $e_1, e_3, e_2$ tabanında matris $\begin{bmatrix} 1 & 0 & 2 \\ 4 & 6 & 5 \\ 0 & 0 & 3 \end{bmatrix}$ olur. $\begin{bmatrix} 1 & 0 \\ 4 & 6 \end{bmatrix}$ bloğunun özdeğerleri $1$ ve $6$'dır, bölüm operatörünün özdeğeri $3$'tür. Demek ki $A$'nın özdeğerleri $1$, $6$ ve $3$'tür.
:::

::: answer chk:inv-triangularization
Karakteristik polinomu $x^2 + 1$'dir ve $\mathbb{R}$ üzerinde parçalanmaz. Bu yüzden @thm:inv-triangularization gereğince $\mathbb{R}$ üzerinde üçgenleştirilebilir değildir. $\mathbb{C}$ üzerinde köşegende $i$ ve $-i$ ile üçgenleştirilebilir.
:::

::: answer chk:inv-commuting
$S$'nin özuzayları $e_1$ ve $e_2$ doğrularıdır. $ST = TS$ ise iki doğru da $T$ altında değişmezdir, yani $Te_1$, $e_1$'in bir katı ve $Te_2$, $e_2$'nin bir katıdır: $T$ köşegendir. Her köşegen $T$, $S$ ile değişmelidir. Cevap: köşegen matrisler.
:::

## Alıştırmalar

::: solution exr:inv-direct-test
1. Direkt: üç vektör, determinantı $1$ olan bir üçgen matrisin sütunlarıdır, bu yüzden bir tabandır (test 5).
2. Direkt değil: $\dim U + \dim W = 3 + 2 > 4$. Kesişim $(0, 0, 1, 1)$'den geçen doğrudur, bu yüzden $(0, 0, 1, 1) = (0, 0, 1, 1) + 0 = 0 + (0, 0, 1, 1)$ iki biçimde ayrışır.
3. Direkt: $1$, $x$ ve $1 + x + x^2$ bağımsızdır, bu yüzden $\mathcal{P}_2$'nin bir tabanıdır.
4. Direkt: $A^{\mathsf T} = A$ ve $A^{\mathsf T} = -A$ olan bir matris için $A = -A$ olur, yani $A = 0$. Toplam bütün uzaydır, çünkü $A = \tfrac{1}{2}(A + A^{\mathsf T}) + \tfrac{1}{2}(A - A^{\mathsf T})$.
:::

::: solution exr:inv-projection-along
1. $M = \begin{bmatrix} 1 & 1 \\ 2 & -1 \end{bmatrix}$ ve $M^{-1} = \tfrac{1}{3}\begin{bmatrix} 1 & 1 \\ 2 & -1 \end{bmatrix}$. @eq:inv-oblique gereğince $P = \tfrac{1}{3}\begin{bmatrix} 1 & 1 \\ 2 & 2 \end{bmatrix}$. Sonra $P(1, -1) = 0$, $P(1, 2) = (1, 2)$ ve $P^2 = P$.
2. $v = p + t(1, 0, 0)$ yazın, burada $p$ düzlemdedir. $p$'nin elemanlarının toplamı $0$'dır, bu yüzden $t = v_1 + v_2 + v_3$ ve $Pv = (-v_2 - v_3, v_2, v_3)$. Yani $P = \begin{bmatrix} 0 & -1 & -1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$.
:::

::: solution exr:inv-diagonal-invariant
1. $De_j = d_j e_j$, $e_j$'nin gerdiği doğrudadır, bu yüzden herhangi bir alt kümenin gerdiği alt uzay değişmezdir. Boş kümeden (alt uzay $\{0\}$) bütün kümeye kadar $2^3 = 8$ alt küme vardır.
2. Değişmez bir doğru bir özvektör tarafından gerilir (@prop:inv-eigen-line). $1, 2, 3$ özdeğerleri farklıdır, bu yüzden her özuzay bir doğrudur ve değişmez doğrular üç eksendir.
3. Hayır: $D(1, 1, 0) = (1, 2, 0)$, $x = y$ düzleminde değildir.
4. $U$ değişmez olsun. @lem:inv-restriction-diagonalizable ispatı, $U = (U \cap E_1) \oplus (U \cap E_2) \oplus (U \cap E_3)$ olduğunu gösterir, burada $E_j$, $e_j$ eksenidir. Her $U \cap E_j$, $\{0\}$ ya da eksenin kendisidir, bu yüzden $U$, $\{e_1, e_2, e_3\}$ kümesinin bir alt kümesinin gerdiği alt uzaydır.
:::

::: solution exr:inv-check-invariant
$Ae_1 = 2e_1$, bu yüzden $\operatorname{span}(e_1)$ değişmezdir ve kısıtlaması $[2]$'dir. $Ae_2 = (1, 2, 0)$, $e_2$'nin katı değildir, bu yüzden $\operatorname{span}(e_2)$ değişmez değildir. $\operatorname{span}(e_1, e_2)$ değişmezdir ve kısıtlaması $\begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$'dir. $Ae_3 = 3e_3$, bu yüzden $\operatorname{span}(e_3)$ değişmezdir ve kısıtlaması $[3]$'tür. $A(1, 0, 1) = (2, 0, 3)$, $(1, 0, 1)$'in katı değildir, bu yüzden $\operatorname{span}(e_1 + e_3)$ değişmez değildir.
:::

::: solution exr:inv-rotation
1. $R$'nin matrisi blok köşegendir: $xy$-düzleminde dönme bloğu, $z$-ekseninde $1$ vardır. Karakteristik polinomu $(x - 1)(x^2 - 2x\cos\theta + 1)$'dir. İkinci dereceden çarpanın diskriminantı $4\cos^2\theta - 4 < 0$'dır, bu yüzden tek gerçek özdeğer $1$'dir. $R - I$'nın rankı $2$ olduğundan özuzayı $L$'dir.
2. Madde 1 ve @prop:inv-eigen-line gereğince tek değişmez doğru $L$'dir. $L^\perp$ düzlemi @ex:inv-rotations gereğince değişmezdir. $U$, $U \neq L^\perp$ olan değişmez bir düzlem olsun. $\mathbb{R}^3$'te $0$'dan geçen iki farklı düzlem bir doğruda kesişir, bu yüzden $U \cap L^\perp$ bir doğrudur ve @prop:inv-sum-intersection gereğince değişmezdir. O zaman bu doğru $L$'dir, ama $L$, $L^\perp$ içinde değildir. Yani böyle bir $U$ yoktur.
3. $\theta = \pi$ için $R = \operatorname{diag}(-1, -1, 1)$. $xy$-düzleminin her doğrusu $-1$ için bir özuzay doğrusudur, bu yüzden çok daha fazla değişmez alt uzay vardır: $L^\perp$'nin her doğrusu, $L$, $L$'yi içeren her düzlem ve $L^\perp$.
:::

::: solution exr:inv-derivative
Her $\mathcal{P}_k$, @ex:inv-derivative gereğince değişmezdir. $U \neq \{0\}$ değişmez olsun ve $p$, $U$'nun en büyük dereceli polinomlarından biri ve derecesi $k$ olsun. O zaman $p, Dp, \dots, D^k p$, $U$ içindedir ve dereceleri $k, k - 1, \dots, 0$'dır. Farklı dereceli polinomlar bağımsızdır, bu yüzden bu $k + 1$ polinom $\mathcal{P}_k$'nin bir tabanıdır ve $\mathcal{P}_k \subseteq U$. $U$'nun her polinomunun derecesi en çok $k$'dir, bu yüzden $U \subseteq \mathcal{P}_k$. Böylece $U = \mathcal{P}_k$.
:::

::: solution exr:inv-shift
1. $La = \lambda a$, her $k$ için $a_{k+1} = \lambda a_k$ demektir, yani $a = a_0(1, \lambda, \lambda^2, \dots)$. Her $\lambda$ bir özdeğerdir ve özvektörler geometrik dizilerdir.
2. $a$ kuralı sağlıyorsa $La$ da sağlar, çünkü $La$ için $k$'deki kural, $a$ için $k + 1$'deki kuraldır. Toplamlar ve katlar kuralı korur, bu yüzden $U$ bir alt uzaydır. $U$'nun bir dizisi $a_0$ ve $a_1$ ile belirlenir, bu yüzden $a \mapsto (a_0, a_1)$, $U$'dan $\mathbb{R}^2$'ye bir izomorfizmadır ve $\dim U = 2$.
3. $Lf = (0, 1, 1, 2, \dots) = g$ ve $Lg = (1, 1, 2, 3, \dots) = f + g$. Yani $[L|_U] = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$, karakteristik polinomu $x^2 - x - 1$ ve özdeğerleri $\tfrac{1}{2}(1 \pm \sqrt{5})$'tir.
:::

::: solution exr:inv-quotient-matrix
1. İlk sütun $e_1$'dir, bu yüzden $U$ değişmezdir ve @prop:inv-quotient-block gereğince $A/U$ matrisi $\begin{bmatrix} 4 & 5 \\ 6 & 7 \end{bmatrix}$'dir. @cor:inv-charpoly-factors gereğince $\chi_A = (x - 1)(x^2 - 11x - 2)$.
2. $A(1, 1, 1) = (2, 2, 2)$, bu yüzden $U$ değişmezdir ve özdeğeri $2$'dir. $(1, 1, 1), e_2, e_3$ tabanında: $Ae_2 = (1, 0, 1) = (1, 1, 1) - e_2$ ve $Ae_3 = (1, 1, 0) = (1, 1, 1) - e_3$. Yani $A/U$ matrisi $-I$'dır ve $A$'nın özdeğerleri $2$, $-1$ ve $-1$'dir.
:::

::: solution exr:inv-projection-eigen
1. $v \neq 0$ için $Pv = \lambda v$ ise $\lambda v = Pv = P^2 v = \lambda^2 v$, yani $\lambda^2 = \lambda$ ve $\lambda$, $0$ ya da $1$'dir.
2. @thm:inv-projection-correspondence gereğince $V = \operatorname{im} P \oplus \ker P$. $\operatorname{im} P$'nin sıfırdan farklı her vektörü $1$ için bir özvektördür, $\ker P$'nin sıfırdan farklı her vektörü $0$ için bir özvektördür. $\operatorname{im} P$'nin bir tabanı ve ardından $\ker P$'nin bir tabanı, $r = \operatorname{rank} P$ tane birli $\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$ matrisini verir.
3. Benzer matrislerin izi aynıdır ve köşegen matrisin izi $r$'dir.
:::

::: solution exr:inv-compute-oblique
1. Dört vektör bağımsızdır ve program şunu döndürür:
$$ P = \frac{1}{2}\begin{bmatrix} 1 & -1 & 1 & 1 \\ -1 & 1 & 1 & 1 \\ 1 & -1 & 1 & 1 \\ -1 & 1 & 1 & 1 \end{bmatrix} . $$
$W$'nin sütunları $0$'a gider, $U$'nun sütunları kendilerine gider, $P^2 = P$ ve iz $2 = \dim U$'dur.
2. Hayır: $p_{14} = \tfrac{1}{2}$ ve $p_{41} = -\tfrac{1}{2}$, bu yüzden $P^{\mathsf T} \neq P$.
3. Şimdi $(1, 0, 1, 0) + (0, 1, 0, 1) = (1, 1, 0, 0) + (0, 0, 1, 1)$, bu yüzden $U \cap W$, $(1, 1, 1, 1)$ vektörünü içerir. $M$ matrisi tekildir ve fonksiyon `ErrNotComplement` hatasını döndürür.
:::

::: solution exr:inv-lean-kernel
$Tu = 0$ ise $T(Su) = S(Tu) = 0$, bu yüzden $Su$, $\ker T$ içindedir. $v = Tx$ ise $Sv = STx = T(Sx)$, $\operatorname{im} T$ içindedir. Örnek için $T = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ olsun, $\ker T = \operatorname{span}(e_2)$, ve $S = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ olsun. O zaman $Se_2 = e_1$, $\ker T$ içinde değildir. Burada $ST = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix} \neq TS = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$.
:::

::: hint exr:inv-projection-family
$P_1 + \dots + P_k = I$ eşitliğini $P_j$ ile çarparak $P_j^2 = P_j$ elde edin. Her $v$, $P_1 v + \dots + P_k v$'dir, bu yüzden görüntüler $V$'yi gerer. $v_i = P_i x_i$ olmak üzere $v_1 + \dots + v_k = 0$ ise $P_j$ uygulayın: $P_j v_j = v_j$ dışındaki bütün terimler yok olur. Sonra @thm:inv-direct-sum-many içindeki test 2'yi kullanın.
:::

::: hint exr:inv-real-odd
1. Karakteristik polinomun derecesi tek sayıdır ve katsayıları gerçektir, bu yüzden hem pozitif hem negatif değerler alır ve bir gerçek kökü vardır. 2. Özvektör $(1, \omega^2, \omega)$'dır. Gerçek ve sanal kısımları $(1, -\tfrac{1}{2}, -\tfrac{1}{2})$ ve $(0, -\tfrac{\sqrt{3}}{2}, \tfrac{\sqrt{3}}{2})$'dir. Bunlar $x + y + z = 0$ düzlemini gerer.
:::

::: hint exr:inv-quotient-diagonalizable
1. @lem:inv-restriction-diagonalizable ispatı gereğince $U = (U \cap E_1) \oplus \dots \oplus (U \cap E_r)$. $E_l$ içinde $U \cap E_l$'nin bir $W_l$ tümleyenini seçin ve $W = W_1 \oplus \dots \oplus W_r$ olsun. 2. $W$'nin özvektörlerden oluşan bir tabanının yan kümeleri, $V/U$'nun $T/U$'nun özvektörlerinden oluşan bir tabanıdır. 3. Köşegenin hemen üstünde birler, başka yerlerde sıfırlar olan $3 \times 3$ matrisi ve $U = \operatorname{span}(e_1)$ alın.
:::

::: hint exr:inv-triangularize-3
$\chi_A = (x - 2)^3$ ve $A - 2I$'nın rankı $1$'dir. Özuzay, $e_3$ ve $(1, 1, 0)$ ile gerilen $x = y$ düzlemidir. $Q = [\,e_3 \;\; (1, 1, 0) \;\; e_1\,]$ ile $Q^{-1} A Q = \begin{bmatrix} 2 & 0 & 1 \\ 0 & 2 & -1 \\ 0 & 0 & 2 \end{bmatrix}$ elde edersiniz.
:::

::: hint exr:inv-commuting-projections
$(PQ)^2 = PQPQ = P^2 Q^2 = PQ$. Çekirdek için $v = (v - Qv) + Qv$ yazın. Örnek için $P = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ ve $(1, 1)$'den geçen doğru üzerine ortogonal izdüşüm $Q$'yu alın.
:::

::: hint exr:inv-common-eigenvector-family
$\mathcal{F}$'nin operatörleri, bütün operatörlerin uzayında sonlu boyutlu bir alt uzay gerer. Bu alt uzayın $\mathcal{F}$'nin elemanlarından oluşan bir $T_1, \dots, T_r$ tabanını alın. $T_1, \dots, T_r$'nin ortak bir özvektörü, her bileşiminin de ortak özvektörüdür. Bunu $r$ üzerinden tümevarımla bulun: $T_1$'in bir özuzayı $T_2, \dots, T_r$ altında değişmezdir ve bunlar onun üzerinde değişmelidir. Üçgen taban için @prop:inv-simultaneous-triangular ispatını tekrarlayın.
:::

::: hint exr:inv-nilpotent-chain
$U \neq \{0\}$ değişmez olsun. $U$'nun sıfırdan farklı vektörleri arasından, sıfırdan farklı ilk elemanı en küçük $p$ yerinde olan $u$'yu seçin. O zaman $u, Su, \dots, S^{n-p} u$ vektörlerinin sıfırdan farklı ilk elemanları $p, p + 1, \dots, n$ yerlerindedir, bu yüzden bağımsızdırlar ve $V_{n-p+1}$'i gererler. $p$'nin seçimi gereğince $U \subseteq V_{n-p+1}$. $\operatorname{diag}(0, 0, 1)$ için $e_1$ ve $e_3$ doğrularını alın.
:::
