---
title: Noktasal yakınsama
source: content/G1-topology/12-function-spaces/01-fsp-pointwise.md
source_hash: "e77a7bbc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X$ bir küme, $Y$ bir topolojik uzay olsun. Bütün $X \to Y$ dönüşümlerinin $Y^X$ kümesi, $X$'in her noktası için bir tane olmak üzere $Y$'nin kopyalarının çarpımıdır ve $x$ noktasındaki çarpana izdüşüm $f \mapsto f(x)$ dönüşümüdür. Böylece $Y^X$, @def:spq-product içindeki çarpım topolojisine sahiptir.

::: definition def:fsp-pointwise (Noktasal yakınsama topolojisi)
$Y^X$ üzerindeki çarpım topolojisine **noktasal yakınsama topolojisi** (topology of pointwise convergence) denir. Bu topolojinin alt taban açık kümeleri, $x \in X$ ve $U$, $Y$ içinde açık olmak üzere $\{ f : f(x) \in U \}$ kümeleridir. $X$ ve $Y$ uzay olduğunda, sürekli dönüşümlerin $C(X, Y)$ kümesi alt uzay topolojisine sahiptir.
:::

::: lean def:fsp-pointwise
:::

$f$'nin bir temel komşuluğu, sonlu sayıda $x_1, \dots, x_k$ noktasını ve $f(x_i)$'yi içeren $U_i$ açık kümelerini sabitler. Bu komşuluk, her $i$ için $g(x_i) \in U_i$ olan $g$ dönüşümlerini içerir. $g$'nin grafiği $k$ pencereden geçmelidir ve başka yerlerde serbesttir (@fig:fsp-pointwise).

::: figure fig:fsp-pointwise {fig=g1-fsp-pointwise width=0.7}
$\mathbb{R}^{[0, 1]}$ üzerindeki noktasal yakınsama topolojisinde $f$'nin bir temel komşuluğu. Bu komşuluk üç $x_1, x_2, x_3$ noktasını ve her $f(x_i)$ değerini içeren açık bir aralığı sabitler. $g$ dönüşümü üç pencereden geçer, bu yüzden komşuluğun içindedir, ama pencereler arasında $f$'den uzaktır.
:::

Ad, bir sonraki önermeden gelir. Bu önerme, filtreler yerine ağlarla ifade edilmiş @lem:tych-projection lemmasıdır.

::: proposition prop:fsp-pointwise-product (Çarpımda yakınsama)
$Y^X$ içindeki bir $(f_i)$ ağı, ancak ve ancak her $x \in X$ için $Y$ içinde $f_i(x) \to f(x)$ ise noktasal yakınsama topolojisinde $f$'ye yakınsar.
:::

::: lean prop:fsp-pointwise-product
:::

İspatı @exr:fsp-pointwise-product alıştırması istiyor. Sürekli dönüşümlerin noktasal limitleri sürekli olmak zorunda değildir, bu yüzden $C(X, Y)$ genel olarak $Y^X$'in kapalı bir alt kümesi değildir. $[0, 1]$ üzerindeki $f_n(x) = x^n$ dönüşümleri, N3'teki örnektir (@ex:nsp-two-failures). Bunlar, $[0, 1)$ üzerinde $0$, $1$ noktasında $1$ olan dönüşüme noktasal olarak yakınsar (@fig:fsp-power).

::: figure fig:fsp-power {fig=g1-fsp-power width=0.55}
$[0, 1]$ üzerinde $n = 1, 2, 4, 8, 16$ için $x^n$ dönüşümleri. Her $x < 1$ noktasında değerler $0$'a gider ve $x = 1$ noktasında hepsi $1$'dir. Noktasal limit $1$ noktasında sıçrar. Dizinin hiçbir grafiği bütün aralıkta limite $1/4$'ten yakın kalmaz.
:::

$\mathbb{R}^{[0, 1]}$ uzayı bu topolojiyle birinci sayılabilir değildir ve diziler onun kapalı kümelerini bulamaz. Baire tezinde, $[0, 1]$ üzerindeki sürekli fonksiyonlardan oluşan bir dizinin noktasal limitinin yoğun bir kümenin noktalarında sürekli olduğunu ispatladı [@baire1899]. $\mathbb{Q}$ üzerinde $1$, başka yerlerde $0$ olan fonksiyon hiçbir yerde sürekli değildir, bu yüzden $C([0, 1], \mathbb{R})$ içindeki hiçbir dizi ona noktasal olarak yakınsamaz. Yine de bu fonksiyon $C([0, 1], \mathbb{R})$'nin kapanışındadır, çünkü bu kapanış bütün $\mathbb{R}^{[0, 1]}$'dir (@exr:fsp-closure-dense). @thm:fil-closure-nets gereğince, sürekli fonksiyonlardan oluşan bir ağ ona yakınsar. Demek ki fonksiyon uzaylarında Bölüm 8'deki ağlar gereklidir.

::: check chk:fsp-pointwise
1. Noktasal yakınsama topolojisine sahip $\mathbb{R}^{\mathbb{R}}$ içinde $f_n(x) = x/n$ dizisi yakınsar mı? Neye yakınsar?
2. $1/n$ noktasında $n$, başka yerlerde $0$ olan $f_n = n \cdot \mathbf{1}_{\{ 1/n \}}$ dizisi $[0, 1]$ üzerinde noktasal olarak yakınsar mı?
3. $\{ f \in \mathbb{R}^{[0, 1]} : f(0) \le f(1) \}$ kümesi noktasal yakınsama topolojisinde kapalı mıdır?
:::
