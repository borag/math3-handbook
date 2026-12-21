---
title: Sürekli dönüşümler kurmak
source: content/G1-topology/02-maps-and-homeomorphisms/02-tmap-building.md
source_hash: "01e26d91"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çoğu dönüşüm daha basit dönüşümlerden kurulur. Bu kısım kuralları verir. Kurallar N3'tekilerle aynıdır ve ispatları daha kısadır.

::: proposition prop:tmap-composition (Sabitler, birim dönüşüm ve bileşkeler)
$X \to Y$ biçimindeki her sabit dönüşüm ve $X$'in birim dönüşümü süreklidir. $f \colon X \to Y$ ve $g \colon Y \to Z$ sürekli ise $g \circ f$ de süreklidir.
:::

::: proof
Değeri $c$ olan bir sabit dönüşümün ters görüntüsü, $c \in V$ olup olmamasına göre $X$ ya da $\varnothing$ olur. Birim dönüşüm altında $V$'nin ters görüntüsü $V$'dir. $Z$'de açık bir $W$ için $(g \circ f)^{-1}(W) = f^{-1}(g^{-1}(W))$ olur. $g^{-1}(W)$ açıktır, bu yüzden $f$ altındaki ters görüntüsü de açıktır.
:::

::: lean prop:tmap-composition
:::

$X$'in bir $A$ alt kümesi için, $U$ kümesi $X$'te açık olmak üzere $U \cap A$ kümeleri $A$ üzerinde bir topoloji oluşturur. Bölüm 3 bu topolojiyi, alt uzay topolojisini inceler. Burada onu kısıtlamalar için kullanırız. $A \setminus (U \cap A) = (X \setminus U) \cap A$ olduğundan, $A$'nın kapalı kümeleri, $F$ kümesi $X$'te kapalı olmak üzere $F \cap A$ kümeleridir.

$f \colon X \to Y$ sürekli ve $A \subseteq X$ ise $f|_A$ kısıtlaması süreklidir, çünkü $(f|_A)^{-1}(V) = f^{-1}(V) \cap A$ olur. $f(X) \subseteq B \subseteq Y$ ise değer kümesi $B$ olarak alınan $f$ dönüşümü süreklidir, çünkü $V \cap B$'nin ters görüntüsü $f^{-1}(V)$'dir. Demek ki sürekli bir dönüşümün tanım kümesini ve değer kümesini küçültebilir ya da değer kümesini büyütebiliriz; süreklilik korunur.

Sonraki teorem, @fig:tmap-pasting içindeki gibi, $X$'in parçaları üzerinde verilen dönüşümleri yapıştırır.

::: theorem thm:tmap-pasting (Yapıştırma lemması)
$A$ ve $B$ kümeleri $X$'te kapalı olmak üzere $X = A \cup B$ olsun. $f \colon A \to Y$ ve $g \colon B \to Y$ sürekli dönüşümler olsun ve $A \cap B$ üzerinde $f = g$ olsun. O zaman $A$ üzerinde $h = f$, $B$ üzerinde $h = g$ olan $h \colon X \to Y$ dönüşümü süreklidir. Aynısı, $X$'in kapalı kümelerden oluşan sonlu bir örtüsü için ve $X$'in açık kümelerden oluşan herhangi bir örtüsü için de geçerlidir.
:::

::: proof
İki kapalı küme durumunu ispatlayalım; öteki durumları @exr:tmap-pasting-proof alıştırması ele alır. $F$, $Y$'de kapalı olsun. O zaman $h^{-1}(F) = f^{-1}(F) \cup g^{-1}(F)$ olur. $f^{-1}(F)$ kümesi $A$'da kapalıdır, bu yüzden $X$'in kapalı bir $C$ kümesi için $C \cap A$ biçimindedir ve iki kapalı kümenin kesişimi olarak $X$'te kapalıdır. Aynı şekilde $g^{-1}(F)$ de $X$'te kapalıdır. Böylece $h^{-1}(F)$ iki kapalı kümenin birleşimidir ve kapalıdır.
:::

::: figure fig:tmap-pasting {fig=g1-tmap-pasting width=0.95}
(a) Kapalı $A = [0, 1]$ parçasında $x$ dönüşümü ile kapalı $B = [1, 2]$ parçasında $2 - x$ dönüşümü $1$'de aynı değeri alır ve yapıştırılan dönüşüm süreklidir. (b) $A = [0, 1)$ üzerinde $0$ ve $B = [1, 2]$ üzerinde $1$ dönüşümü: her parça süreklidir ama $A$ kapalı değildir ve yapıştırılan dönüşüm $1$'de sıçrar.
:::

Yapıştırma lemması sonsuz kapalı örtüler için geçersizdir: $\{ x \}$ kümeleri $\mathbb{R}$'de kapalıdır ve $\mathbb{R}$'yi örter ve her dönüşüm bunların her birinde süreklidir. @fig:tmap-pasting içindeki (b) resmi, bir parça kapalı olmadığında da lemmanın geçersiz olduğunu gösterir.

Bir alt taban (@def:tsp-subbasis), bir tabandan daha küçük bir test verir.

::: proposition prop:tmap-subbasis-test (Alt taban testi)
$\mathcal{S}$, $Y$'nin topolojisinin bir alt tabanı olsun. Bir $f \colon X \to Y$ dönüşümü, ancak ve ancak her $S \in \mathcal{S}$ için $f^{-1}(S)$ açık ise süreklidir.
:::

::: proof
Koşul gereklidir, çünkü her $S \in \mathcal{S}$ açıktır. Tersine, @prop:tsp-subbasis-generates gereğince $Y$'nin her açık kümesi, $\mathcal{S}$'nin üyelerinin sonlu kesişimlerinin birleşimidir. Ters görüntüler birleşimleri ve kesişimleri korur, bu yüzden bir açık kümenin ters görüntüsü açık kümelerin sonlu kesişimlerinin birleşimidir ve açıktır.
:::

::: lean prop:tmap-subbasis-test
:::

$(a, \infty)$ ve $(-\infty, b)$ açık ışınları $\mathbb{R}$'nin bir alt tabanını oluşturur. Bu yüzden bir $f \colon X \to \mathbb{R}$ dönüşümü, ancak ve ancak her $a$ ve $b$ için $\{ f > a \}$ ve $\{ f < b \}$ kümeleri açık ise süreklidir. @exr:tmap-subbasis-order alıştırması bu testi kullanır.

::: check chk:tmap-building
1. $x \le 0$ için $f(x) = x$ ve $x \ge 0$ için $f(x) = x^2$ olsun. $f \colon \mathbb{R} \to \mathbb{R}$ dönüşümünün sürekli olduğunu gösterin.
2. $R$, açık kümeleri $\varnothing$, $\mathbb{R}$ ve $a \in \mathbb{R}$ için $(a, \infty)$ olan $\mathbb{R}$ olsun. Olağan topolojisiyle $\mathbb{R}$'den $R$'ye birim dönüşümün sürekli olduğunu ve $R$'den $R$'ye $x \mapsto -x$ dönüşümünün sürekli olmadığını gösterin.
3. $\mathbb{R}$'yi ne açık ne de kapalı olan iki ayrık kümeyle örtün ve bunların üzerinde, yapıştırıldığında sürekli olmayan bir dönüşüm veren sürekli dönüşümler verin.
:::
