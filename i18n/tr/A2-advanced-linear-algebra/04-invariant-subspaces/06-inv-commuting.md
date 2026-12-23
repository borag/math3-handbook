---
title: Değişmeli operatörler
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/06-inv-commuting.md
source_hash: "132f8158"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$V$ üzerindeki iki $S$ ve $T$ operatörü, $ST = TS$ olduğunda değişmelidir. Tek bir operatörün polinomları birbiriyle değişmelidir. Kuantum mekaniğinde de iki nicelik, ancak ve ancak operatörleri değişmeliyse birlikte ölçülebilir. Bu kısım, değişmeli operatörlerin ortak değişmez alt uzaylara, sonra da ortak özvektörlere ve üçgen tabanlara sahip olduğunu gösteriyor.

::: proposition prop:inv-commuting-eigenspaces (Değişmeli operatörler birbirinin alt uzaylarını korur)
$ST = TS$ olsun. O zaman $\ker S$, $\operatorname{im} S$ ve $S$'nin her özuzayı $T$ altında değişmezdir.
:::

::: proof
$Su = 0$ ise $S(Tu) = T(Su) = T0 = 0$ olur, yani $Tu$, $\ker S$ içindedir. $v = Sx$ ise $Tv = TSx = S(Tx)$, $\operatorname{im} S$ içindedir. $S$'nin $\lambda$ için özuzayı $\ker(S - \lambda I)$'dır ve $S - \lambda I$, $T$ ile değişmelidir. Bu yüzden ilk adım ona uygulanır.
:::

::: lean prop:inv-commuting-eigenspaces
:::

@fig:inv-commuting-eigenspaces içindeki resim bir örnek gösteriyor: $A$'nın bir düzlem olan bir özuzayı, $AB = BA$ olan bir $B$ matrisi tarafından kendi içine taşınıyor.

::: figure fig:inv-commuting-eigenspaces {fig=a2-inv-commuting-eigenspaces width=0.6}
$A = \operatorname{diag}(1, 1, 2)$ matrisinin $1$ özdeğeri için özuzayı $E$, yani $z = 0$ düzlemidir. $A$ ile değişmeli olan bir $B$ matrisi, $E$'nin her $u$ vektörünü $E$'nin bir $Bu$ vektörüne götürür. Burada $B$ düzlemi $60^\circ$ döndürür ve $z$ eksenini $\tfrac{3}{2}$ katına uzatır.
:::

::: proposition prop:inv-common-eigenvector (Ortak bir özvektör) {lean="none: Mathlib has the joint generalized eigenspaces of commuting operators, but not a common eigenvector of two commuting operators with split characteristic polynomials"}
$V \neq \{0\}$, $F$ üzerinde sonlu boyutlu olsun. $S$ ve $T$, $V$ üzerinde değişmeli operatörler olsun ve karakteristik polinomları $F$ üzerinde parçalansın. O zaman $S$ ve $T$'nin ortak bir özvektörü vardır. $\mathbb{C}$ üzerinde bu, her değişmeli operatör çifti için geçerlidir.
:::

::: proof
$S$'nin karakteristik polinomunun $F$ içinde bir $\lambda$ kökü vardır, bu yüzden $S$'nin $\lambda$ için özuzayı $E$, $\{0\}$ değildir. @prop:inv-commuting-eigenspaces gereğince $E$, $T$ altında değişmezdir. @cor:inv-charpoly-factors gereğince $T|_E$'nin karakteristik polinomu $T$'ninkini böler, bu yüzden parçalanır ve $T|_E$'nin $E$ içinde bir $v$ özvektörü vardır. O zaman $Tv = \mu v$ olur ve $v$, $E$ içinde olduğu için $Sv = \lambda v$ olur.
:::

::: proposition prop:inv-simultaneous-triangular (Eş zamanlı üçgenleştirme) {lean="none: the statement uses triangularizable operators, which Mathlib does not have"}
$S$ ve $T$, $1 \leq \dim V < \infty$ olan bir $V$ uzayında değişmeli operatörler olsun ve karakteristik polinomları $F$ üzerinde parçalansın. O zaman $V$'nin, hem $S$'ye hem $T$'ye üst üçgen matrisler veren bir tabanı vardır.
:::

::: proof
@thm:inv-triangularization ispatını izleyin ve @prop:inv-common-eigenvector ile bir ortak $v_1$ özvektörü alın. $U = \operatorname{span}(v_1)$ doğrusu her ikisi altında değişmezdir. Bölüm operatörleri değişmelidir, çünkü $(S/U)(T/U)(v + U) = STv + U = TSv + U = (T/U)(S/U)(v + U)$. @cor:inv-charpoly-factors gereğince karakteristik polinomları parçalanır. Bu yüzden tümevarımla $V/U$'nun bir $c_2, \dots, c_n$ tabanı ikisini de üçgen yapar. Bu tabanı o ispattaki gibi $v_2, \dots, v_n$ vektörlerine yükseltin.
:::

Köşegenleştirilebilir operatörler için daha fazlasını söyleyebiliriz. Önce kısıtlama, köşegenleştirilebilirliği korur.

::: lemma lem:inv-restriction-diagonalizable (Köşegenleştirilebilir operatörlerin kısıtlamaları) {lean="none: Mathlib has the restriction of a semisimple operator, but no diagonalizable operators in the sense of a basis of eigenvectors"}
$T$, sonlu boyutlu bir $V$ üzerinde köşegenleştirilebilir olsun ve $U$, $T$ altında değişmez olsun. O zaman $T|_U$ köşegenleştirilebilirdir.
:::

::: proof
$\mu_1, \dots, \mu_r$, $T$'nin farklı özdeğerleri ve $E_1, \dots, E_r$ özuzayları olsun. Böylece @ex:inv-eigenspace-sum gereğince $V = E_1 \oplus \dots \oplus E_r$ olur. $U$ içinden bir $u$ alın ve $u = x_1 + \dots + x_r$ yazın, burada $x_l$, $E_l$ içindedir. $i$'yi sabitleyin ve $l \neq i$ olan bütün $l$ için $T - \mu_l I$ operatörlerinin çarpımını uygulayın. Bu çarpım $l \neq i$ için $x_l$'yi $0$'a, $x_i$'yi $c_i x_i$'ye götürür. Burada $c_i$, $l \neq i$ için $\mu_i - \mu_l$ sayılarının çarpımıdır. Yani $u$'nun görüntüsü $c_i x_i$'dir. @prop:inv-sum-intersection gereğince $U$, her $T - \mu_l I$ altında değişmezdir, dolayısıyla çarpımları altında da değişmezdir ve $c_i x_i$, $U$ içindedir. $c_i \neq 0$ olduğu için $x_i$, $U$ içindedir. Böylece $U = (U \cap E_1) + \dots + (U \cap E_r)$ olur ve bu toplam @thm:inv-direct-sum-many içindeki test 2 gereğince direkttir. Her $U \cap E_l$'nin bir tabanı özvektörlerden oluşur ve bu tabanlar uç uca eklenince $U$'nun $T|_U$ özvektörlerinden oluşan bir tabanı elde edilir.
:::

::: theorem thm:inv-simultaneous-diagonal (Eş zamanlı köşegenleştirme) {lean="none: Mathlib has no diagonalizable operators in the sense of a basis of eigenvectors, so no common basis of eigenvectors of two of them"}
$S$ ve $T$, sonlu boyutlu bir $V$ uzayında köşegenleştirilebilir operatörler olsun. $V$'nin hem $S$'nin hem $T$'nin özvektörlerinden oluşan bir tabanı, ancak ve ancak $ST = TS$ ise vardır.
:::

::: proof
Aynı taban ikisine de köşegen matrisler veriyorsa bu matrisler değişmelidir, yani $ST = TS$ olur. Şimdi $ST = TS$ olsun ve $V = E_1 \oplus \dots \oplus E_r$, $S$'nin özuzaylarına ayrışması olsun. @prop:inv-commuting-eigenspaces gereğince her $E_l$, $T$ altında değişmezdir. @lem:inv-restriction-diagonalizable gereğince $E_l$'nin $T$'nin özvektörlerinden oluşan bir tabanı vardır. Bunların her biri $E_l$ içinde olduğu için aynı zamanda $S$'nin özvektörüdür. @thm:inv-direct-sum-many içindeki test 5 gereğince bu tabanlar uç uca eklenince $V$'nin bir tabanı elde edilir.
:::

::: example ex:inv-commuting-pair (Değişmeli iki matris)
$S = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ ve $T = \begin{bmatrix} a & b \\ b & a \end{bmatrix}$ olsun. $ST$ ve $TS$ çarpımlarının ikisi de $\begin{bmatrix} b & a \\ a & b \end{bmatrix}$ olur. $S$'nin $1$ ve $-1$ özdeğerli $(1, 1)$ ve $(1, -1)$ özvektörleri, $a + b$ ve $a - b$ özdeğerleriyle $T$'nin de özvektörleridir.
:::

::: pitfall pit:inv-not-every-eigenvector (Ortak bir özvektör, her özvektör değil)
$ST = TS$ ise $S$'nin bir özvektörü $T$'nin özvektörü olmak zorunda değildir. $I$ birim matrisi her $T$ ile değişmelidir ve sıfırdan farklı her vektör $I$'nın bir özvektörüdür. Önermeler bir ortak özvektör ya da bir ortak taban verir, daha fazlasını vermez. @thm:inv-simultaneous-diagonal ispatında tabanı $S$'nin her özuzayı içinde dikkatle seçmek gerekir.
:::

Sonuçlar, ikişer ikişer değişmeli olan her operatör ailesine genişler (@exr:inv-common-eigenvector-family). Bölüm 9 bir iç çarpım ekler ve ortak tabanı ortonormal yapar.

::: check chk:inv-commuting
$2 \times 2$ boyutlu hangi $T$ matrisleri $S = \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$ ile değişmelidir? @prop:inv-commuting-eigenspaces önermesini kullanın.
:::
