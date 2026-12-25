---
title: "Projektif uzay hastır"
source: content/G13-schemes/07-proj/05-prj-proper.md
source_hash: "cc25b9c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hareketli noktalarla ispat

::: theorem thm:prj-space-proper (Projektif uzay hastır) {lean="none: Mathlib has no projective space over a scheme"}
$S$ bir şema ve $n \ge 0$ olsun. $\mathbb{P}^n_S \to S$ morfizması hastır.
:::

::: proof
Bu, @ex:vlc-projective-space örneğinin akıl yürütmesidir. Oradaki gibi $S = \operatorname{Spec}\mathbb{Z}$ olduğunu varsayabiliriz ve morfizma sonlu tiplidir. @prop:prj-separated gereğince ayrılmıştır. @thm:vlc-proper gereğince $\mathbb{P}^n_{\mathbb{Z}}$'nin, değerleri bir $R$ değerleme halkasının kesirler cisminde olan bir $(a_0 : \dots : a_n)$ noktasını, değerleri $R$'de olan tam olarak bir noktaya genişletmeliyiz. Morfizma ayrılmış olduğundan en çok bir tane vardır.

$a_i$, değeri en küçük olan bir bileşen olsun. O zaman $a_i \ne 0$'dır ve bütün $b_j = a_j/a_i$'ler $R$'dedir. $b_i = 1$ olduğundan $b$ vektörü unimodülerdir. @lem:schm-vector-map lemmasının $[b]$ morfizması verilen noktayı genişletir.
:::

Bu, şimdi bütün değerleme halkaları için, @sec:prj-opening kısmının kuralıdır (@fig:prj-proper). $\mathbb{A}^n$ için $(a_1, \dots, a_n)$ noktası sabittir, bölmemize izin yoktur ve $v(a_i) < 0$ olan bir bileşenin limiti yoktur.

::: figure fig:prj-proper {fig=g13-prj-proper width=0.95}
$(2/3 : 5/7 : 6)$ noktasının $\mathbb{Z}_{(3)}$ üzerindeki kaldırması. Sütunlar bileşenlerin $-1$, $0$ ve $1$ olan $3$-adik değerlerini gösterir. Değeri en küçük olan bileşene bölmek bütün sütunları $1$ kadar yukarı taşır. O zaman hiçbir değer negatif değildir ve bir bileşen tersinirdir.
:::

## Yok etmeyle ispat

İkinci ispat değerleme halkaları kullanmaz. Kapalı kümelerin görüntülerinin kapalı olduğunu doğrudan gösterir ve onları hesaplar. Fikir şudur: homojen denklemlerden oluşan bir sistemin, bir cisim üzerinde $\mathbb{P}^n$'de ortak sıfırı, ancak ve ancak denklemler bir derecenin bütün formlarını üretiyorsa yoktur. Bu, bir matrisin rankı hakkında bir ifadedir.

$A$ bir halka, $S_\bullet = A[x_0, \dots, x_n]$ ve $I$ bir homojen ideal olsun. $m \ge 0$ için $N_m$, $m$ dereceli tek terimlilerin sayısı olsun; demek ki $S_m$, rankı $N_m$ olan bir serbest $A$-modülüdür. $I$'nın, sonlu ya da sonsuz sayıda, homojen $F_\lambda$ üreteçlerini seçin. $x^\alpha$ tek terimlileriyle, derecesi $m$ olan $x^\alpha F_\lambda$ çarpımları $I \cap S_m$ $A$-modülünü üretir. Bunların katsayıları, $N_m$ satırlı bir $M_m$ matrisinin sütunlarıdır. $J_m \subseteq A$, $M_m$'nin $N_m$ boyutlu minörlerinin ürettiği ideal olsun.

::: theorem thm:prj-elimination (Kapalı bir kümenin görüntüsü) {lean="none: the proof is long and is left to a later pass"}
$\pi : \mathbb{P}^n_A \to \operatorname{Spec} A$ izdüşüm olsun. $V_+(I)$'nın görüntüsü kapalıdır ve
$$ \pi(V_+(I)) = V\Big( \sum_m J_m \Big) = V(I^{\mathrm{sat}} \cap A) . $$ {#eq:prj-image}
:::

::: proof
$\mathfrak{p}$, $A$'nın bir asalı ve $\kappa = \kappa(\mathfrak{p})$ olsun. @prop:prj-base-change gereğince $V_+(I)$'nın $\mathfrak{p}$ üzerindeki lifi, $T_\bullet = (S_\bullet/I) \otimes_A \kappa$ olmak üzere $\operatorname{Proj} T_\bullet$'dir. Bu, ancak ve ancak her $x_i$, $T_\bullet$'de nilpotent ise boştur ($I = 0$ ile @lem:prj-radical). $x_i$'ler sonlu sayıda olduğundan ve $T_\bullet$'yi ürettiğinden bu, bir $m$ için $T_m = 0$ demektir.

*Minörler.* $T_m = \kappa^{N_m}/(\text{şunun sütunları: } M_m)$'dir. Demek ki $T_m = 0$, ancak ve ancak $M_m$'nin $\kappa$ üzerindeki rankı $N_m$ ise, yani $N_m$ boyutlu bir minör $\mathfrak{p}$'de değilse geçerlidir. Bu yüzden $\mathfrak{p}$, ancak ve ancak bütün $J_m$'ler $\mathfrak{p}$'nin içindeyse görüntüdedir.

*Sıfırlayanlar.* $Q_m = S_m/(I \cap S_m)$, sonlu üreteçli bir $A$-modülü, ve $\mathfrak{c}_m \subseteq A$ onun sıfırlayanı olsun. Nakayama lemması gereğince $T_m = Q_m \otimes_A \kappa$, ancak ve ancak $(Q_m)_{\mathfrak{p}} = 0$ ise $0$'dır. $Q_m$ sonlu üreteçli olduğundan bu, ancak ve ancak bir $c \in A \setminus \mathfrak{p}$, $Q_m$'yi sıfırlıyorsa, yani $\mathfrak{c}_m \not\subseteq \mathfrak{p}$ ise geçerlidir. $x_i$'ler $Q_m$'den $Q_{m + 1}$'i üretir, dolayısıyla $\mathfrak{c}_m \subseteq \mathfrak{c}_{m + 1}$'dir. Bu ideallerin birleşimi, bir $m$ için $c\,S_m \subseteq I$ olan $c \in A$'lardan oluşur. $S_m$, $S_+^m$'yi ürettiğinden bu $I^{\mathrm{sat}} \cap A$'dır. Demek ki görüntü $V(I^{\mathrm{sat}} \cap A)$'dır.
:::

*@thm:prj-space-proper teoreminin ikinci ispatı.* Morfizma, önceki gibi, ayrılmıştır ve sonlu tiplidir. $S' \to S$ bir morfizma ve $Z$, $\mathbb{P}^n_{S'}$'nün kapalı bir alt kümesi olsun. $S'$'nün bir alt kümesi, bir afin açık örtünün $\operatorname{Spec} A$ üyeleriyle kesişimleri kapalı ise kapalıdır. $\operatorname{Spec} A$ üzerinde $Z$ kümesi $V_+(I)$ biçimindedir ve @thm:prj-elimination gereğince görüntüsü kapalıdır. Demek ki morfizma evrensel kapalıdır. $\square$

$I^{\mathrm{sat}} \cap A$ ideali kümeden fazlasını söyler. $c \in A$ elemanı, $\operatorname{Proj} S_\bullet/I$ kapalı alt şeması üzerinde, ancak ve ancak bütün $i$'ler için $c/1 \in I_{(i)}$, yani $c \in I^{\mathrm{sat}}$ ise $0$'dır (@eq:prj-sat-test). Demek ki bu, şema anlamında görüntünün idealidir (@prop:fpr-image). Varyeteler için matrislerle ispat @thm:mrat-complete teoremidir.

::: example ex:prj-image (İki görüntü)
1. $A[x, y]$'de $A = k[a, b, c, d]$ ve $I = (ax + by, cx + dy)$ olsun. $m = 1$ için $M_1$ matrisi $2 \times 2$'dir ve $J_1$, $ad - bc$ ile üretilir. Bir $\kappa(\mathfrak{p})$ cisminde $ad - bc$, $0$ ise iki formun $\mathbb{P}^1$'de bir ortak sıfırı vardır. Demek ki görüntü $V(ad - bc)$, yani tersi olmayan matrislerdir.
2. $A = \mathbb{Z}$ ve $I = (x^2 + y^2, x - 3y)$ olsun. $2$ derecesinde çarpımlar $x^2 + y^2$, $x^2 - 3xy$ ve $xy - 3y^2$'dir ve
$$ \det \begin{pmatrix} 1 & 1 & 0 \\ 0 & -3 & 1 \\ 1 & 0 & -3 \end{pmatrix} = 9 + 1 = 10 . $$ {#eq:prj-determinant}
Demek ki görüntü $\{ (2), (5) \}$'in içindedir. $3^2 + 1 = 10$ olduğundan iki asal üzerinde de $(3 : 1)$ bir sıfırdır. Afin doğruda $\mathbb{Z}$ üzerindeki $3u = 1$ kapalı alt şemasının görüntüsü, kapalı olmayan $\operatorname{Spec}\mathbb{Z} \setminus \{ (3) \}$'tür. Bunun $\mathbb{P}^1$'deki kapanışının $3$ üzerinde, sonsuzda bir noktası vardır.
:::

::: check chk:prj-proper
1. $(4 : 6 : 10)$ noktasını $\mathbb{Z}_{(2)}$ üzerinde ve $\mathbb{Z}_{(3)}$ üzerinde kaldırın. İkisi için ortak bir vektör var mıdır?
2. $I = (tx, y) \subseteq k[t][x, y]$ olsun. $J_1$'i, $I^{\mathrm{sat}} \cap k[t]$'yi ve $V_+(I)$'nın görüntüsünü bulun.
3. $I$ sonlu üreteçli olmasa da $S_m/(I \cap S_m)$ modülü neden sonlu üreteçlidir?
4. $\mathbb{Z}[a, b, c]$ üzerinde $I = (ax^2 + bxy + cy^2, 2ax + by, bx + 2cy)$ olsun. $\operatorname{Spec}\mathbb{Z}[a, b, c]$'nin hangi noktaları için $V_+(I)$'nın lifi boş değildir? Kalan sınıfı cisminin karakteristiğinin $2$ olduğu duruma ayrıca bakın.
:::
