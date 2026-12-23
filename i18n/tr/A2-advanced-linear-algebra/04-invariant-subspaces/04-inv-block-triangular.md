---
title: Blok üçgen matrisler
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/04-inv-block-triangular.md
source_hash: "237fbb0c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tabanı alt uzayın bir tabanıyla başlarsak, değişmez bir alt uzay $T$'nin matrisinde bir sıfır bloğu olarak görünür. Bu kısımda $V$'nin boyutu $n$'dir ve $U$, $0 < m < n$ olmak üzere $m$ boyutlu bir alt uzaydır. $U$'nun bir $u_1, \dots, u_m$ tabanını alırız ve bunu $V$'nin bir $\mathcal{B} = (u_1, \dots, u_m, w_1, \dots, w_{n-m})$ tabanına genişletiriz. $W = \operatorname{span}(w_1, \dots, w_{n-m})$ olsun; bu, $U$'nun bir tümleyenidir.

::: theorem thm:inv-block-triangular (Değişmez alt uzaylar ve bloklar) {lean="none: Mathlib has block triangular matrices, but not the link between an invariant subspace and the blocks of the matrix in an adapted basis"}
1. $U$, ancak ve ancak şu eşitlik sağlanıyorsa $T$ altında değişmezdir:
$$ [T]_{\mathcal{B}} = \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} $$ {#eq:inv-block}
Burada $A$, $m \times m$ boyutlu, $D$, $(n - m) \times (n - m)$ boyutlu ve sıfır bloğu $(n - m) \times m$ boyutludur. O zaman $A$, $T|_U$'nun $u_1, \dots, u_m$ tabanındaki matrisidir.
2. $U$ ve $W$'nin ikisi de, ancak ve ancak ayrıca $B = 0$ ise $T$ altında değişmezdir. O zaman $D$, $T|_W$'nin $w_1, \dots, w_{n-m}$ tabanındaki matrisidir.
:::

::: proof
1. $[T]_{\mathcal{B}}$'nin $j$. sütunu, $j$. taban vektörünün görüntüsünün koordinatlarını taşır (A1, @def:matrix-of-map). Bir tabandaki koordinatlar tektir, bu yüzden bir vektör, ancak ve ancak son $n - m$ koordinatı $0$ ise $U$ içindedir. Böylece ilk $m$ sütunun son $n - m$ elemanı, ancak ve ancak her $Tu_j$, $U$ içindeyse sıfırdır ve bu da ancak ve ancak $U$ değişmezse gerçekleşir. Bu durumda $Tu_j = a_{1j} u_1 + \dots + a_{mj} u_m$ olur; bu da $A$'nın $j$. sütununun $T|_U(u_j)$'nin koordinatlarını taşıdığını söyler.

2. Aynı biçimde, son $n - m$ sütunun ilk $m$ elemanı, ancak ve ancak her $Tw_j$, $W$ içindeyse sıfırdır.
:::

@fig:inv-block-shape içindeki resim bu biçimi gösteriyor. Birden fazla değişmez alt uzay olduğunda ve $V = V_1 \oplus \dots \oplus V_k$ iken aynı ispat, $j$. bloğu $T|_{V_j}$'nin matrisi olan bir blok köşegen matris verir. Açılıştaki örnek, $\mathbb{R}^3 = (\text{düzlem}) \oplus (\text{doğru})$ durumudur.

::: figure fig:inv-block-shape {fig=a2-inv-block-shape width=0.95}
(a) $T$'nin, $U$'nun bir tabanıyla başlayan bir tabandaki matrisi. İlk $m$ sütun $u_1, \dots, u_m$'nin görüntüleridir, bu yüzden $A$ bloğunun altında sıfırlar vardır. (b) Düzlemde $U$, özvektörlerden oluşan bir doğrudur: $Tu$ $U$ üzerinde kalır ve $Tw = bu + dw$, $w$'nin doğrusundan ayrılır.
:::

::: pitfall pit:inv-basis-order (Tabanın sırası önemlidir)
Sıfır bloğu yalnızca $U$'nun tabanı başta geldiğinde sol alt köşededir. Sonda gelirse sıfırlar sağ üst köşeye kayar. Sol alttaki bir sıfır bloğu $W$ hakkında hiçbir şey söylemez: $W$ tümleyeni yalnızca ayrıca $B = 0$ olduğunda değişmezdir.
:::

$D$ bloğunun da bir anlamı vardır: Bölüm 2'deki $V/U$ bölüm uzayı üzerinde bir operatörün matrisidir. $V/U$'nun $v + U$ yan kümelerinden oluşan uzay olduğunu ve ancak ve ancak $v - v'$ farkı $U$ içindeyse $v + U = v' + U$ olduğunu hatırlayın.

::: definition def:inv-quotient-operator (Bölüm operatörü)
$U$, $T$ altında değişmez olsun. $(T/U)(v + U) = Tv + U$ ile verilen $T/U \colon V/U \to V/U$ dönüşümüne **bölüm operatörü** (quotient operator) denir.
:::

::: lean def:inv-quotient-operator
:::

Formül, $v$'nin kendi yan kümesindeki seçimine bağlı değildir. $v + U = v' + U$ ise $v - v'$, $U$'dadır, bu yüzden $Tv - Tv' = T(v - v')$ da $U$'dadır ve $Tv + U = Tv' + U$ olur. Burada $U$'nun değişmez olduğunu kullanırız. $T/U$ operatörü, $T$ doğrusal olduğu için doğrusaldır.

::: proposition prop:inv-quotient-block (Bölüm operatörünün bloğu) {lean="none: Mathlib has the quotient of an operator by an invariant subspace, but not its matrix as a block of the matrix of T"}
$U$, $T$ altında değişmez olsun ve matris @eq:inv-block biçiminde olsun. $w_1 + U, \dots, w_{n-m} + U$ yan kümeleri $V/U$'nun bir tabanıdır ve $D$, $T/U$'nun bu tabandaki matrisidir.
:::

::: proof
Her $v$, $U$'da bir $u$ için $u + c_1 w_1 + \dots + c_{n-m} w_{n-m}$ biçimindedir, bu yüzden $v + U = c_1(w_1 + U) + \dots + c_{n-m}(w_{n-m} + U)$ olur ve yan kümeler gerer. $c_1(w_1 + U) + \dots + c_{n-m}(w_{n-m} + U) = 0 + U$ ise $c_1 w_1 + \dots + c_{n-m} w_{n-m}$, $U$'dadır, yani $u_1, \dots, u_m$'nin bir bileşimidir. $\mathcal{B}$ tabanı bağımsızdır, bu yüzden bütün $c_l = 0$ olur. Matrisin $j$. sütunu $Tw_j = \sum_i b_{ij} u_i + \sum_l d_{lj} w_l$ verir, dolayısıyla $(T/U)(w_j + U) = \sum_l d_{lj} (w_l + U)$ olur.
:::

Böylece $A$, $T$'yi $U$'nun içinde betimler; $D$ ise $U$'daki kısmı yok saydığımızda $T$'nin geri kalana ne yaptığını betimler. Blok matrisin determinantı ikisinin çarpımıdır.

::: lemma lem:inv-block-det (Bir blok üçgen matrisin determinantı)
$A$, $m \times m$ ve $D$, $k \times k$ boyutlu olsun. O zaman
$$ \det \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} = \det A \, \det D . $$
:::

::: proof
$m$ üzerinden tümevarım. Blok matrise $M$ diyelim ve $\det M$'yi ilk sütunu boyunca açalım (A1, @prop:cofactor-expansion). Bu sütunun yalnızca ilk $m$ elemanı $a_{11}, \dots, a_{m1}$ sıfırdan farklı olabilir. $M$'nin $i \leq m$ satırını ve $1$. sütununu silersek, $A$'nın yerinde $A_{i1}$ bulunan blok matrisi elde ederiz; burada $A_{i1}$, $A$'nın $i$. satırı ve $1$. sütunu silinmiş hâlidir. $m = 1$ için bu $D$'dir, dolayısıyla $\det M = a_{11} \det D$ olur. $m > 1$ için tümevarım her $i$ için $\det D \det A_{i1}$ verir ve
$$ \det M = \sum_{i=1}^{m} (-1)^{i+1} a_{i1} \det A_{i1} \det D = \det A \, \det D . $$
İspat yalnızca elemanların toplamlarını ve çarpımlarını kullanır, bu yüzden lemma elemanlar $x$'in polinomları olduğunda da geçerlidir.
:::

::: lean lem:inv-block-det
:::

::: corollary cor:inv-charpoly-factors (Karakteristik polinom çarpanlarına ayrılır)
$U$, $T$ altında değişmez ise $T$'nin karakteristik polinomu, $T|_U$ ile $T/U$'nun karakteristik polinomlarının çarpımıdır.
:::

::: proof
@eq:inv-block ile $xI - [T]_{\mathcal{B}}$, köşegen blokları $xI - A$ ve $xI - D$ olan bir blok üçgen matristir. @lem:inv-block-det sonucunu uygulayın ve $D$ için @prop:inv-quotient-block sonucunu kullanın.
:::

::: lean cor:inv-charpoly-factors
:::

Böylece $T$'nin özdeğerleri, cebirsel katlılıklarıyla birlikte, $T|_U$'nun özdeğerleri ile $T/U$'nun özdeğerlerinin birleşimidir. Açılıştaki örnekte $U$ düzlemi $x^2 - 2x + 2$ verir ve bölüm operatörünün matrisi $1 \times 1$ boyutlu $[2]$ matrisidir.

::: example ex:inv-quotient-small (Düzlemde bir bölüm operatörü)
$T$'nin $\mathbb{R}^2$ üzerindeki matrisi $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ olsun ve $U$, $Tu = 3u$ olan $u = (1, 1)$ özvektörünün doğrusu olsun. $w = (0, 1)$ alın. O zaman $Tw = (1, 2) = u + w$ olur, bu yüzden $u, w$ tabanında
$$ [T]_{\mathcal{B}} = \begin{bmatrix} 3 & 1 \\ 0 & 1 \end{bmatrix} . $$
Bölüm operatörü $w + U$ yan kümesini $1$ ile çarpar ve karakteristik polinom $(x - 3)(x - 1)$'dir. $w$'nin doğrusu değişmez değildir, çünkü $B = 1 \neq 0$. $(1, -1)$'in doğrusu değişmez bir tümleyendir.
:::

::: check chk:inv-block-triangular
$A = \begin{bmatrix} 1 & 2 & 0 \\ 0 & 3 & 0 \\ 4 & 5 & 6 \end{bmatrix}$ olsun. $\operatorname{span}(e_1, e_2)$, $\operatorname{span}(e_1, e_3)$ ve $\operatorname{span}(e_2, e_3)$ düzlemlerinden hangileri $A$ altında değişmezdir? Cevabı kullanarak $A$'nın özdeğerlerini bulun.
:::
