---
title: Yerel bağlantılılık
source: content/G1-topology/04-connected-spaces/05-tcon-local.md
source_hash: "ca64f049"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bağlantılılık, bütün uzayın bir özelliğidir. İkinci bir özellik, her noktanın yakınında, istediğimiz kadar küçük bağlantılı kümeler ister.

::: definition def:tcon-locally-connected (Yerel bağlantılı uzay)
Her $x \in X$ ve $x$'in her $N$ komşuluğu için $x \in V \subseteq N$ olan bağlantılı bir $V$ açık kümesi varsa $X$ topolojik uzayına **yerel bağlantılı** (locally connected) denir.
:::

::: lean def:tcon-locally-connected
:::

::: definition def:tcon-locally-path-connected (Yerel yol bağlantılı uzay)
Her $x \in X$ ve $x$'in her $N$ komşuluğu için $x \in V \subseteq N$ olan yol bağlantılı bir $V$ açık kümesi varsa $X$ topolojik uzayına **yerel yol bağlantılı** (locally path-connected) denir.
:::

::: lean def:tcon-locally-path-connected
:::

@thm:tcon-paths gereğince, yerel yol bağlantılı bir uzay yerel bağlantılıdır. $\mathbb{R}^n$ uzayı yerel yol bağlantılıdır, çünkü açık yuvarları dışbükeydir. $\mathbb{R}^n$'nin her açık alt kümesi de öyledir. Ayrık bir uzay yerel yol bağlantılıdır, çünkü her nokta bir açık kümedir. Ama iki ya da daha fazla noktası varsa bağlantılı değildir. Yani yerel özellik, bütünsel özelliği vermez.

Bütünsel özellik de yerel özelliği vermez. @prop:tcon-comb içindeki tarak uzayı $K$ yol bağlantılıdır ve $x = (0, \tfrac12)$ noktasında yerel bağlantılı değildir. $N$, $K$'nin $x$'e uzaklığı $\tfrac14$'ten küçük olan noktalarının kümesi olsun ve $V \subseteq N$, $x \in V$ olacak şekilde açık olsun. O zaman $V$, bir $n$ için $(1/n, \tfrac12)$ noktasını içerir. $1/(n + 1) < c < 1/n$ olacak şekilde bir $c$ alın. $N$'nin hiçbir noktasının birinci koordinatı $c$ değildir. Bu yüzden $V$, birinci koordinatı $c$'den küçük olan noktalarıyla birinci koordinatı $c$'den büyük olan noktalarının birleşimidir. İki küme de $V$ içinde açıktır ve boş değildir. Dolayısıyla $V$ bağlantılı değildir. @fig:tcon-local içindeki resim $N$ kümesini gösterir.

::: figure fig:tcon-local {fig=g1-tcon-local width=0.75}
$x = (0, \tfrac12)$ yakınında tarak uzayı. $x$ merkezli $\tfrac14$ yarıçaplı daire, tarağı düşey doğru parçalarından oluşan bir $N$ kümesinde keser. $N$ içinde $x$'i içeren bir açık küme iki doğru parçasının parçalarını içerir ve aralarındaki $c$ noktasından geçen düşey bir doğru onu ayırır.
:::

::: theorem thm:tcon-open-path-connected (Açık kümelerin bileşenleri)
$X$ bir topolojik uzay olsun.

1. $X$ uzayı, ancak ve ancak $X$'in her $U$ açık kümesi için $U$'nun her bileşeni açık ise yerel bağlantılıdır.
2. $X$ yerel yol bağlantılı olsun ve $U$, $X$'te açık olsun. O zaman $U$'nun yol bileşenleri açıktır ve bunlar $U$'nun bileşenleridir. Özel olarak, $X$'in açık ve bağlantılı her alt kümesi yol bağlantılıdır.
:::

::: proof
*Madde 1.* $X$ yerel bağlantılı olsun, $C$, $U$'nun bir bileşeni olsun ve $x \in C$ alalım. $x \in V \subseteq U$ olacak şekilde bağlantılı bir açık $V$ vardır. $C$, $x$'i içeren ve $U$'da bulunan en büyük bağlantılı küme olduğundan $V \subseteq C$ olur. Demek ki $C$ açıktır. Tersine, $N$, $x$'in bir komşuluğu olsun ve $U \subseteq N$, $x \in U$ olacak şekilde açık olsun. $x$'in $U$ içindeki bileşeni açık ve bağlantılıdır, $x$'i içerir ve $N$ içinde kalır.

*Madde 2.* $P$, $U$'nun bir yol bileşeni olsun ve $x \in P$ alalım. $x \in V \subseteq U$ olacak şekilde yol bağlantılı bir açık $V$ vardır. $V$'nin her noktası $x$'e $V$ içinde bir yolla bağlanır, dolayısıyla $V \subseteq P$ olur. Demek ki $P$ açıktır. $U$'nun öteki yol bileşenleri de açıktır, bu yüzden $P$ aynı zamanda $U$ içinde kapalıdır. $C$, $x$'in $U$ içindeki bileşeni olsun. O zaman @thm:tcon-paths gereğince $P \subseteq C$ olur. $P \cap C = P$ kümesi $C$ içinde açık-kapalıdır ve boş değildir, dolayısıyla $C$'ye eşittir.
:::

::: lean thm:tcon-open-path-connected
:::

$X = \mathbb{R}^n$ için madde 2, @thm:mcon-open-path-connected sonucunu yeniden verir. Düzlemin açık bir kümesi açık bileşenlere ayrılır ve @fig:tcon-open-set içindeki gibi, her bileşenin içinde herhangi iki nokta bir yolla bağlanır.

::: figure fig:tcon-open-set {fig=g1-tcon-open-set width=0.8}
Düzlemin, $C_1$, $C_2$ ve $C_3$ olmak üzere üç bileşeni olan bir $U$ açık kümesi. $C_1$ içindeki bir yol, $C_1$'in iki noktasını birleştirir. $U$ içindeki hiçbir yol $C_1$'i $C_2$'ye bağlamaz.
:::

::: check chk:tcon-local
1. $\mathbb{R}$'nin $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ alt uzayı yerel bağlantılı mıdır?
2. $\mathbb{Q}$'nun yerel bağlantılı olmadığını gösterin.
3. $X$ bağlantılı ve yerel yol bağlantılı olsun. $X$'in yol bağlantılı olduğunu gösterin.
:::
