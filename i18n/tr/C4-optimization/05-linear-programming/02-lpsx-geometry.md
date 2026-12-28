---
title: Doğrusal programın geometrisi
source: content/C4-optimization/05-linear-programming/02-lpsx-geometry.md
source_hash: "b40b2254"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Diyet bölgesinin köşeleri, $2x_1 + x_2 = 4$, $x_1 + x_2 = 3$, $x_1 + 3x_2 = 6$, $x_1 = 0$, $x_2 = 0$ doğrularından ikisinin kesiştiği ve diğer üç kısıtın sağlandığı noktalardır. Standart biçimde bir köşe, değişkenlerden $n - m$ tanesini sıfıra eşitleyip diğer $m$ tanesi için çözerek bulunur. Bu kısım bağlantıyı kesin hâle getirir ve köşelerden birinin optimal olduğunu ispatlar.

## Temel çözümler

$A$ matrisinin $j$ numaralı sütununa $A_j$ deriz. $m$ tane farklı sütun indisinden oluşan bir $B = (B(1), \dots, B(m))$ listesi için $A_B$, $A_{B(1)}, \dots, A_{B(m)}$ sütunlarından oluşan $m \times m$ matristir ve $x_B = (x_{B(1)}, \dots, x_{B(m)})$ olur. Diğer indisler $N$ kümesini oluşturur.

::: definition def:lpsx-basic-solution (Taban ve temel çözüm)
$A$ matrisinin bir *taban*ı, $A_B$ matrisini tersinir yapan $m$ sütun indisinden oluşan bir $B$ listesidir. Şu koşulları sağlayan $x$ noktasına bu tabanın **temel çözüm**ü (basic solution) denir:
$$ x_B = A_B^{-1} b , \qquad x_j = 0 \ \text{şu değerler için: } j \in N . $$ {#eq:lpsx-basic}
$j$ indisi $B$ içinde olan $x_j$ değişkenlerine temel, diğerlerine temel olmayan değişken denir.
:::

::: lean def:lpsx-basic-solution
:::

Temel çözüm $Ax = A_B x_B = b$ eşitliğini sağlar ama negatif elemanlar içerebilir.

::: definition def:lpsx-basic-feasible (Temel olurlu çözüm)
$x_B \ge 0$ olan bir temel çözüme **temel olurlu çözüm** (basic feasible solution) denir. Bu durumda $B$ olurlu bir tabandır.
:::

::: lean def:lpsx-basic-feasible
:::

@eq:lpsx-diet-standard diyet probleminde üç sütunluk $\binom53 = 10$ liste vardır. Onu da tersinir matris verir ve dördü temel olurlu çözüm verir:

| taban | $(x_1, x_2)$ | diğer temel değişkenler | maliyet |
| --- | --- | --- | --- |
| $x_2, s_2, s_3$ | $(0, 4)$ | $s_2 = 1$, $s_3 = 6$ | $8$ |
| $x_1, x_2, s_3$ | $(1, 2)$ | $s_3 = 1$ | $7$ |
| $x_1, x_2, s_1$ | $(\frac32, \frac32)$ | $s_1 = \frac12$ | $\frac{15}2$ |
| $x_1, s_1, s_2$ | $(6, 0)$ | $s_1 = 8$, $s_2 = 3$ | $18$ |

Bunlar @fig:lpsx-opening içindeki dört köşedir. Diğer altı taban, bölgenin dışında kalan noktalar verir. Örneğin $x_1, x_2, s_2$ tabanı $s_2 = -\frac15$ ile $(\frac65, \frac85)$ noktasını verir: birinci ve üçüncü gereksinimler orada tam karşılanır, ikincisi ise $\frac15$ kadar eksik kalır.

::: proposition prop:lpsx-bfs-extreme (Temel olurlu çözümler uç noktalardır) {lean="none: Mathlib has no link between basic feasible solutions and extreme points, and the proof needs long linear algebra"}
$x \in P$ olsun ve $S = \{ j : x_j > 0 \}$ onun desteği olsun. Aşağıdakiler denktir.

1. $x$, bir tabana göre temel olurlu çözümdür.
2. $j \in S$ için $A_j$ sütunları doğrusal bağımsızdır.
3. $x$, $P$ kümesinin bir uç noktasıdır.
:::

::: proof
*1'den 2 çıkar.* $x$, $B$ tabanının temel çözümü ise $S$ kümesi $B$ içinde yer alır ve $A_B$ matrisinin sütunları bağımsızdır.

*2'den 1 çıkar.* $j \in S$ için $A_j$ sütunları bağımsızdır ve $A$ matrisinin rankı $m$'dir. Bu yüzden onlara $A$ matrisinin sütunlarını, $m$ bağımsız sütuna ulaşana kadar ekleyebiliriz. Bu sütunların indisleri, $S$ kümesini içeren bir $B$ tabanı oluşturur. $j \notin B$ için $x_j = 0$ olduğundan $Ax = b$ denklemi $A_B x_B = b$ olur. Bu durumda $x_B = A_B^{-1} b$ ve $x$, $B$ tabanının temel çözümüdür. $x \ge 0$ olduğundan olurludur.

*2 ile 3 denktir.* $P$ kümesini $\{ x : Ax \le b , \ -Ax \le -b , \ -x \le 0 \}$ çokyüzlüsü olarak yazın. $x$ noktasında aktif kısıtlar, $A$ ve $-A$ matrislerinin bütün satırları ile $j \notin S$ için $-e_j^{\mathsf T}$ satırlarıdır. @prop:cvxs-extreme-active gereğince $x$ ancak ve ancak bu satırlar $\mathbb{R}^n$ uzayını geriyorsa uç noktadır. Yani hepsine ortogonal olan tek $d$ vektörü $d = 0$ ise uç noktadır. Bir $d$ vektörü, $Ad = 0$ ve $j \notin S$ için $d_j = 0$ ise, yani $\sum_{j \in S} d_j A_j = 0$ ise hepsine ortogonaldir. Dolayısıyla $x$ ancak ve ancak bu koşul $d = 0$ sonucunu zorluyorsa uç noktadır. Bu da madde 2'dir.
:::

Bir taban kendi temel çözümünü belirler, ama bir temel olurlu çözüm birkaç tabana ait olabilir. Bu durum, $x_B$ içinde sıfır olan bir eleman bulunduğunda olur ve @sec:lpsx-degeneracy kısmındaki durumdur. Her taban en çok bir nokta verir, bu yüzden $P$ kümesinin en çok $\binom{n}{m}$ tane uç noktası vardır. $n = 2m$ için bu sayı yaklaşık $4^m / \sqrt{\pi m}$ kadardır ve $m = 40$ için $10^{23}$'ten büyüktür.

## Minkowski ve Weyl

Politop, sınırlı bir çokyüzlüdür (@prop:cvxs-minkowski-weyl-bounded). Doğrusal programların olurlu kümeleri, diyet bölgesi gibi çoğu zaman sınırsızdır. Bunlar için teoremin, kümenin sonsuza uzandığı yönleri içeren genel biçimine ihtiyacımız var. $d_1, \dots, d_l$ vektörleri için $\operatorname{cone} \{ d_1, \dots, d_l \} = \{ \sum_j \mu_j d_j : \mu \ge 0 \}$ olsun. Bu, onların ürettiği konidir ve $\operatorname{cone} \emptyset = \{ 0 \}$ olur. Bu türden bir koniye sonlu üreteçli denir.

::: lemma lem:lpsx-cone-generated (Çokyüzlü koniler sonlu üreteçlidir) {lean="none: Mathlib has no proof that a polyhedral cone is finitely generated"}
$M$, $k \times n$ boyutlu bir matris olsun. $K = \{ z \in \mathbb{R}^n : Mz \le 0 \}$ konisi sonlu üreteçlidir.
:::

::: proof
$L = \{ z : Mz = 0 \}$ bir alt uzay olsun ve $K' = K \cap L^\perp$ alalım. Her $z \in K$, $u \in L$ ve $w \in L^\perp$ için $z = u + w$ biçiminde yazılır ve $Mw = Mz \le 0$ olur. Dolayısıyla $K = L + K'$. $L$ alt uzayı, $L$ için bir $u_1, \dots, u_r$ tabanı alındığında, koni olarak $\pm u_1, \dots, \pm u_r$ ile üretilir. $K'$ konisinin sonlu üreteçli olduğunu göstermek kalıyor.

$\mathbf 1$ birlerden oluşan vektör olmak üzere $g = -M^{\mathsf T} \mathbf 1$ olsun. $z \ne 0$ olan $z \in K'$ için $z \notin L$ olduğundan $Mz \ne 0$ olur ve $Mz \le 0$ vektörünün bir elemanı negatiftir. Bu yüzden $\langle g, z \rangle = -\sum_i (Mz)_i > 0$. $T = \{ z \in K' : \langle g, z \rangle = 1 \}$ kümesi bir çokyüzlüdür, çünkü $K'$ kümesi $Mz \le 0$ ve $\langle u_i, z \rangle = 0$ ile belirlenir. $T$ sınırlıdır. Aksi hâlde $\lVert z_k \rVert \to \infty$ olan $z_k \in T$ noktaları vardır ve $z_k / \lVert z_k \rVert$ dizisinin bir alt dizisi bir $w$ birim vektörüne yakınsar. $K'$ kapalı bir koni olduğundan $w \in K'$ olur ve $\langle g, w \rangle = \lim 1 / \lVert z_k \rVert = 0$ bulunur. Bu, $\langle g, w \rangle > 0$ ile çelişir. Demek ki $T$ sınırlı bir çokyüzlüdür ve @prop:cvxs-minkowski-weyl-bounded gereğince bazı $g_i$ noktaları için $T = \operatorname{conv} \{ g_1, \dots, g_N \}$ olur (ya da $T$ boştur). $z \ne 0$ olan her $z \in K'$, $T$ kümesinin bir noktasının pozitif katıdır: $z = \langle g, z \rangle \, (z / \langle g, z \rangle)$. Dolayısıyla $K' = \operatorname{cone} \{ g_1, \dots, g_N \}$ ve $K = \operatorname{cone} \{ \pm u_1, \dots, \pm u_r , g_1, \dots, g_N \}$ olur.
:::

İspat, @prop:cvxs-minkowski-weyl-bounded önermesinin yalnızca ilk yarısını kullanır. Bu yarıyı Bölüm 1'de eksiksiz ispatlamıştık.

Lemma, **Minkowski-Weyl teoremi** (Minkowski-Weyl theorem) sonucunu verir: her çokyüzlü bir politop ile sonlu üreteçli bir koninin toplamıdır ve böyle her toplam bir çokyüzlüdür.

::: theorem thm:lpsx-minkowski-weyl (Minkowski-Weyl teoremi) {lean="none: Mathlib has no Minkowski Weyl theorem"}
Boş olmayan bir $Q \subseteq \mathbb{R}^n$ kümesi ancak ve ancak şu eşitliği sağlayan, $k \ge 1$ olmak üzere $v_1, \dots, v_k$ noktaları ve $l \ge 0$ olmak üzere $d_1, \dots, d_l$ vektörleri varsa bir çokyüzlüdür:
$$ Q = \operatorname{conv} \{ v_1, \dots, v_k \} + \operatorname{cone} \{ d_1, \dots, d_l \} . $$ {#eq:lpsx-minkowski-weyl}
:::

::: proof
$Q = \{ x : Ax \le b \}$ boş olmayan bir çokyüzlü olsun. @lem:lpsx-cone-generated gereğince $C = \{ (x, t) \in \mathbb{R}^{n+1} : Ax - tb \le 0 , \ -t \le 0 \}$ konisi sonlu üreteçlidir. Her üreteçte $t \ge 0$ olur. $t > 0$ olan her üreteci $t = 1$ olacak biçimde ölçekleyin ve bunlara $(v_i, 1)$ deyin. $t = 0$ olan üreteçlere $(d_j, 0)$ deyin. Şimdi $x \in Q$ olması ancak ve ancak $(x, 1) \in C$ olmasına, yani $(x, 1)$ vektörünün şu biçimde yazılabilmesine denktir:
$$ (x, 1) = \sum_i \alpha_i (v_i, 1) + \sum_j \beta_j (d_j, 0) , \qquad \alpha, \beta \ge 0 . $$
Son eleman $\sum_i \alpha_i = 1$ verir, bu da @eq:lpsx-minkowski-weyl eşitliğidir. $Q$ boş olmadığından en az bir $v_i$ vardır.

Tersine, $Q$ kümesi @eq:lpsx-minkowski-weyl ile verilsin. Şu kümeyi ele alalım:
$$ Q^\circ = \{ (a, \beta) \in \mathbb{R}^{n+1} : \langle a, v_i \rangle - \beta \le 0 \ \text{şu değerlerin her biri için: } i , \ \langle a, d_j \rangle \le 0 \ \text{şu değerlerin her biri için: } j \} $$
Bu küme @lem:lpsx-cone-generated lemmasındaki biçimde bir konidir. Bu yüzden sonlu sayıda $(a_1, \beta_1), \dots, (a_r, \beta_r)$ çiftiyle üretilir. $Q = \{ x : \langle a_k, x \rangle \le \beta_k , \ k = 1, \dots, r \}$ olduğunu, yani $Q$ kümesinin bir çokyüzlü olduğunu gösteriyoruz. $x = \sum_i \alpha_i v_i + \sum_j \mu_j d_j$, $Q$ içindeyse her $k$ için $\langle a_k, x \rangle \le \sum_i \alpha_i \beta_k + 0 = \beta_k$ olur. Şimdi $x \notin Q$ olsun. O zaman şu sistemin çözümü yoktur:
$$ \sum_i \alpha_i (v_i, 1) + \sum_j \mu_j (d_j, 0) = (x, 1) , \qquad \alpha, \mu \ge 0 , $$
Farkas lemması (@thm:cvxs-farkas) gereğince, öyle bir $(a', \beta') \in \mathbb{R}^{n+1}$ vardır ki her $i$ için $\langle a', v_i \rangle + \beta' \ge 0$, her $j$ için $\langle a', d_j \rangle \ge 0$ ve $\langle a', x \rangle + \beta' < 0$ olur. $a = -a'$ ve $\beta = \beta'$ alın. O zaman $(a, \beta) \in Q^\circ$ ve $\langle a, x \rangle > \beta$ olur. $\gamma \ge 0$ olmak üzere $(a, \beta) = \sum_k \gamma_k (a_k, \beta_k)$ yazın. $x$ bütün $\langle a_k, x \rangle \le \beta_k$ eşitsizliklerini sağlasaydı $\langle a, x \rangle \le \beta$ de sağlanırdı. Demek ki $x$ bunlardan birini sağlamaz.
:::

Diyet bölgesi için $v_i$ olarak dört köşe, yön olarak da $d_1 = (1, 0)$ ve $d_2 = (0, 1)$ alınabilir: bölge, köşelerin oluşturduğu dörtgen ile birinci çeyrek düzlemin toplamıdır. Bir politop için hiç $d_j$ yoktur ve teorem yine @prop:cvxs-minkowski-weyl-bounded önermesidir.

## Köşelerden biri optimaldir

::: theorem thm:lpsx-fundamental (Doğrusal programlamanın temel teoremi) {lean="none: Mathlib has no fundamental theorem of linear programming"}
$A$ matrisinin rankı $m$ olmak üzere @eq:lpsx-standard problemini ele alın.

1. $P$ boş değilse $P$ kümesinin bir temel olurlu çözümü vardır.
2. $p^*$ optimal değeri sonluysa bu değere ulaşılır ve temel olurlu çözümlerden biri optimaldir.
:::

::: proof
1. $P$ kümesi hiçbir doğru içermez: her gerçek $t$ için $x + td \in P$ ise her $t$ ve her $j$ için $x_j + t d_j \ge 0$ olur, dolayısıyla $d = 0$ bulunur. @prop:cvxs-pointed gereğince $P$ kümesinin bir uç noktası vardır ve @prop:lpsx-bfs-extreme gereğince bu nokta bir temel olurlu çözümdür.

2. $P$ kümesini @eq:lpsx-minkowski-weyl biçiminde yazın. Bir $j$ için $\langle c, d_j \rangle < 0$ ise her $t \ge 0$ için $v_1 + t d_j \in P$ olur ve maliyet $-\infty$'a ıraksar. Demek ki her $j$ için $\langle c, d_j \rangle \ge 0$. $P$ içindeki $x = \sum_i \alpha_i v_i + \sum_j \mu_j d_j$ için şu eşitsizlik geçerlidir:
$$ \langle c, x \rangle \ge \sum_i \alpha_i \langle c, v_i \rangle \ge \min_i \langle c, v_i \rangle . $$
Böylece $P$ üzerindeki minimuma bir $v_i$ noktasında ulaşılır. Optimal noktaların $F = \{ x \in P : \langle c, x \rangle = p^* \}$ kümesi, doğru içermeyen boş olmayan bir çokyüzlüdür. Bu yüzden @prop:cvxs-pointed gereğince bir $x^*$ uç noktası vardır. Bu nokta $P$ içinde de uç noktadır. Gerçekten, $y, z \in P$ ve $0 < t < 1$ için $x^* = (1 - t) y + t z$ olsun. O zaman $\langle c, y \rangle \ge p^*$, $\langle c, z \rangle \ge p^*$ olur ve bunların $1 - t$ ile $t$ ağırlıklı ortalaması $p^*$ olduğundan ikisi de $p^*$ değerindedir. Dolayısıyla $y, z \in F$ ve $y = z = x^*$ olur. @prop:lpsx-bfs-extreme gereğince $x^*$ bir temel olurlu çözümdür.
:::

Böylece standart biçimdeki bir doğrusal program, ilke olarak sonlu bir aramayla çözülebilir. En çok $\binom{n}{m}$ tabanın her birinin temel çözümünü hesaplayın, olurlu olanları tutun ve en ucuzunu seçin. Bu, Bölüm 1'deki @alg:cvxs-vertices algoritmasının tabanlar diliyle ifadesidir. Arama, $P$ kümesinin boş olup olmadığını gösterir ama $p^*$ değerinin sonlu olup olmadığını göstermez. Simpleks yöntemi her iki soruyu da yanıtlar ve çok daha az tabana bakar.

::: check chk:lpsx-geometry
Diyet problemi için $x_2, s_1, s_2$ tabanının temel çözümünü hesaplayın. Olurlu mudur? Düzlemin hangi noktasıdır?
:::
