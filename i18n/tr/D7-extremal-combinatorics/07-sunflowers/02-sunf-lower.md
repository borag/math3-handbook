---
title: Ayçiçeği içermeyen büyük aileler
source: content/D7-extremal-combinatorics/07-sunflowers/02-sunf-lower.md
source_hash: "137a512b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çarpımlar

$\mathcal{F}$ ve $\mathcal{G}$, $\mathcal{F}$'nin hiçbir üyesi $\mathcal{G}$'nin hiçbir üyesiyle kesişmeyecek şekilde iki aile olsun. Bunların *çarpımı* şu ailedir:
$$ \mathcal{F} * \mathcal{G} = \{ A \cup B : A \in \mathcal{F}, \; B \in \mathcal{G} \} . $$
$A$ ve $B$ kümeleri $A \cup B$ kümesinden okunabilir, bu yüzden çarpımın $\lvert \mathcal{F} \rvert \, \lvert \mathcal{G} \rvert$ üyesi vardır. İki ailenin taban kümeleri örtüşüyorsa, önce bunlardan birinin noktalarına yeni adlar veririz.

::: proposition prop:sunf-product (Çarpımlarda yeni ayçiçeği yoktur)
$r \ge 2$ olsun. $\mathcal{F}$ $w_1$-düzgün, $\mathcal{G}$ $w_2$-düzgün olsun; ikisinin de en az bir üyesi olsun ve ikisi de $r$ taç yapraklı ayçiçeği içermesin. $\mathcal{F}$'nin hiçbir üyesi $\mathcal{G}$'nin hiçbir üyesiyle kesişmesin. O zaman $\mathcal{F} * \mathcal{G}$, $r$ taç yapraklı ayçiçeği içermeyen $(w_1 + w_2)$-düzgün bir ailedir. Dolayısıyla bütün $w_1, w_2 \ge 0$ için şu sağlanır:
$$ f_r(w_1 + w_2) \ge f_r(w_1) \, f_r(w_2) . $$ {#eq:sunf-product}
:::

::: proof
Birbirinden farklı $A_1 \cup B_1, \dots, A_r \cup B_r$ kümelerinin, çekirdeği $K$ olan bir ayçiçeği oluşturduğunu varsayalım. $K'$, $K$'nin $\mathcal{F}$'nin taban kümesinde kalan parçası olsun. O zaman $A_i \cap A_j = K'$ eşitliği bütün $i \ne j$ için sağlanır.

$A_1, \dots, A_r$ kümeleri birbirinden farklı olsaydı, $\mathcal{F}$ içinde bir ayçiçeği olurlardı. O hâlde $A_i = A_j$ eşitliği en az bir $i \ne j$ için sağlanır ve $K' = A_i$ olur. Her $A_l$, $K' = A_i$ kümesini içerir, çünkü $K'$, $A_l$ ile listedeki başka bir kümenin kesişimidir. Bu kümelerin hepsinin $w_1$ noktası vardır, bu yüzden hepsi eşittir. Aynı şekilde bütün $B_l$ kümeleri eşittir. O zaman $A_l \cup B_l$ kümeleri birbirinden farklı değildir, bu bir çelişkidir.
:::

::: example ex:sunf-thirty-six (4 elemanlı 36 küme)
$\mathcal{F}$ iki üçgenin altı ayrıtı, $\mathcal{G}$ de bunun altı yeni nokta üzerindeki ikinci bir kopyası olsun. @fig:sunf-product çarpımı bir tablo olarak gösteriyor. Çarpımın, her biri 4 noktalı $6 \cdot 6 = 36$ üyesi vardır ve bunlar toplam 12 nokta üzerindedir. Bunların hiçbir üçü bir ayçiçeği oluşturmaz. 2 elemanlı bloklar yalnızca $2^4 = 16$ küme verirdi, @eq:sunf-erdos-rado üst sınırı ise $4! \cdot 2^4 = 384$'tür.
:::

::: figure fig:sunf-product {fig=d7-sunf-product width=1}
İki ailenin çarpımı. Satırlar $1, \dots, 6$ üzerindeki iki üçgenin altı ayrıtına, sütunlar $a, \dots, f$ üzerindeki iki üçgenin altı ayrıtına aittir. Her hücre dört noktalı bir üyedir. İşaretli satırda bütün üyeler $12$'yi içerir ve bunların $a, \dots, f$ içindeki parçaları yine altı ayrıttır.
:::

Tümevarımla, $m$ üyesi olan ve $r$ taç yapraklı ayçiçeği içermeyen $w_0$-düzgün bir aile, her $q \ge 1$ için $f_r(q w_0) \ge m^q$ verir. Demek ki önemli olan sayı $m^{1/w_0}$, yani nokta başına büyümedir. Üç taç yaprak için bloklar 2 verir, iki üçgen ise $\sqrt 6 = 2.449\ldots$ verir.

::: pitfall pit:sunf-nonuniform (Bütün üyelerin eleman sayısı aynı olmalıdır)
@prop:sunf-product, üyelerinin eleman sayıları farklı olan aileler için yanlıştır. $\mathcal{F} = \{\emptyset, \{1\}\}$ ve $\mathcal{G} = \{\emptyset, \{2\}\}$ olsun. Her birinin iki üyesi vardır, bu yüzden hiçbiri üç taç yapraklı bir ayçiçeği içermez. Ama çarpım $\emptyset$, $\{1\}$ ve $\{2\}$ kümelerini içerir ve bu kümeler çekirdeği boş olan bir ayçiçeği oluşturur. İspattaki “$A_i$ kümesini içerir ve eleman sayısı aynıdır, bu yüzden ona eşittir” adımı burada geçersiz kalır.
:::

## Kopyalar

Sıradaki inşa, herhangi iki üyesi kesişen ailelerde işe yarar. Bölüm 6'da bunlara kesişen aile denir.

::: proposition prop:sunf-copies (Ayrık kopyalar)
$r \ge 2$, $w \ge 1$ olsun ve $\mathcal{F}$, $r$ taç yapraklı ayçiçeği içermeyen, herhangi iki üyesinin ortak bir noktası olan $w$-düzgün bir aile olsun. O zaman $\mathcal{F}$'nin ikişer ikişer ayrık taban kümeleri üzerindeki $r - 1$ kopyasının birleşimi, $r$ taç yapraklı ayçiçeği içermez. Dolayısıyla $f_r(w) \ge (r-1) \lvert \mathcal{F} \rvert$ olur.
:::

::: proof
Birleşimin $r$ üyesinin bir ayçiçeği oluşturduğunu varsayalım. Bunlardan ikisi aynı kopyada bulunur ve ortak bir noktaları vardır. Bu yüzden çekirdek bu kopyanın bir noktasını içerir ve $r$ üyenin hepsi bu kopyada bulunur. Ama kopya, $r$ taç yapraklı ayçiçeği içermez.
:::

İki üçgen buna bir örnektir: $r = 3$ ve $\mathcal{F}$ olarak bir üçgen alınır. Daha büyük tek $r$ sayıları için üçgenin yerini $r$ nokta üzerindeki tam çizge alır.

::: example ex:sunf-complete-graphs (Tek $r$ için ikililer)
$r \ge 3$ tek olsun ve $K_r$ tam çizgesinin iki ayrık kopyasını alalım. Her köşenin derecesi $r - 1$'dir, bu yüzden hiçbir $r$ ayrıtın ortak bir noktası yoktur. Her kopyada en çok $\frac{r-1}{2}$ tane ikişer ikişer ayrık ayrıt vardır, bu yüzden $r$ tane ayrık ayrıt yoktur. Ailenin $2 \binom r2 = r(r-1)$ üyesi vardır. Dolayısıyla tek $r$ için $f_r(2) \ge r(r-1)$ olur. @prop:sunf-product gereğince nokta başına büyüme en az $\sqrt{r(r-1)}$ olur ve bu, blokların verdiği $r - 1$ değerinden fazladır.
:::

## Üçlüler

Üçlüler ve üç taç yaprak için @eq:sunf-product, $w_1 = 2$ ve $w_2 = 1$ ile $f_3(3) \ge 6 \cdot 2 = 12$ verir. Daha fazlası mümkündür. $[6]$ içinde, herhangi ikisi kesişen ve üç taç yapraklı ayçiçeği içermeyen on üçlü vardır. @exr:sunf-six-points bunları bulur. Bunların 12 nokta üzerindeki iki kopyası, @prop:sunf-copies gereğince 20 üyeli bir ailedir.

Bu sayı gerçek değerdir: $f_3(3) = 20$. Bunu H. Abbott ve B. Gardner ispatladı [@abbottgardner1969] ve biz bunu ispatsız olarak ifade ediyoruz. Büyüme $20^{1/3} = 2.714\ldots$ olur ve bu, $\sqrt 6$'dan iyidir. Abbott, Hanson ve Sauer büyümesi daha da fazla olan aileler buldu [@abbott1972]: üç taç yaprak için $f_3(w)^{1/w}$, $\sqrt{10} = 3.162\ldots$ sayısına, $w$ büyük olduğunda, en az istediğimiz kadar yaklaşır.

::: remark rem:sunf-growth (Bir sayı olarak sanı)
$r \ge 2$ ve $w_0 \ge 1$ sayılarını sabit tutalım. $w = q w_0 + s$ ve $0 \le s < w_0$ için @eq:sunf-product, $f_r(w)^{1/w} \ge f_r(w_0)^{q/w}$ verir ve $\frac qw \to \frac{1}{w_0}$ yakınsaması $w \to \infty$ için geçerlidir. Dolayısıyla $f_r(w)^{1/w}$ kendi supremumuna gider; bu supremum sonsuz olabilir. Ayçiçeği sanısı, bu limitin her $r$ için sonlu olduğunu söyler ve ayçiçeği içermeyen her aile bu limit için bir alt sınır verir.
:::

::: check chk:sunf-lower
1. $f_3(1) = 2$, $f_3(2) = 6$ ve $f_3(3) = 20$ değerlerini kullanırsanız, $w = 5$ ve üç taç yaprak için en iyi çarpımın kaç üyesi olur?
2. @prop:sunf-copies ispatındaki çekirdeğin neden bir noktası olmak zorundadır? $\mathcal{F}$'nin iki üyesi ayrıksa kopyaların işe yaramayabileceğini gösteren bir örnek verin.
3. $\mathcal{F}$, $12$, $13$, $23$ ikililerinin ailesi olsun. $\mathcal{F}'$ yeni noktalar üzerindeki bir kopya olmak üzere, $\mathcal{F} * \mathcal{F}'$ çarpımı herhangi iki üyesi kesişen bir aile midir? Bunun iki kopyası $f_3(4)$ için hangi alt sınırı verir?
:::
