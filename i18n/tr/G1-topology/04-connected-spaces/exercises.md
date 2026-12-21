---
title: Alıştırmalar
source: content/G1-topology/04-connected-spaces/exercises.md
source_hash: "734ba2cb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tcon-plane-sets {level=1}
$\mathbb{R}^2$'nin bu alt kümelerinden hangileri bağlantılı, hangileri yol bağlantılıdır?

1. En az bir koordinatı rasyonel olan noktaların kümesi.
2. İki koordinatı da rasyonel olan noktaların kümesi.
3. $(0, 0)$ ve $(2, 0)$ merkezli, yarıçapı $1$ olan açık dairelerin birleşimi.
4. Aynı birleşime $(1, 0)$ noktası eklenmiş hâli.
:::

::: exercise exr:tcon-q-cantor {level=1}
1. $\mathbb{Q}$'nun bileşenlerinin onun noktaları olduğunu ve yarı bileşenlerinin de öyle olduğunu gösterin.
2. Cantor kümesinin bileşenlerinin onun noktaları olduğunu gösterin.
:::

::: exercise exr:tcon-sorgenfrey {level=1}
Sorgenfrey doğrusunda her $[a, b)$ kümesinin açık-kapalı olduğunu gösterin ve doğrunun tümüyle bağlantısız olduğunu çıkarın. Doğru yerel bağlantılı mıdır?
:::

::: exercise exr:tcon-union-proof {level=2}
@thm:tcon-union içindeki madde 2'yi ispatlayın. $A_1 \cup \dots \cup A_n$ kümesinin bağlantılı olduğunu tümevarımla gösterin ve madde 1'i bu kümelere uygulayın.
:::

::: exercise exr:tcon-cofinite {level=2}
$X$, sonlu tümleyenler topolojisi verilmiş sonsuz bir küme olsun.

1. $X$'in bağlantılı olduğunu ve $X$'in her sonsuz alt kümesinin de bağlantılı olduğunu gösterin.
2. @exr:mcon-countable ile karşılaştırın: iki ya da daha fazla noktası olan bağlantılı bir metrik uzay sayılamazdır. İki ya da daha fazla noktası olan sayılabilir bir bağlantılı uzay bulun.
:::

::: exercise exr:tcon-path-relation {level=2}
@def:tcon-path-component içindeki $\simeq$ bağıntısının bir denklik bağıntısı olduğunu gösterin. Geçişkenlik adımı için yolu $[0, 1]$ üzerinde tek bir dönüşüm olarak yazın ve bunun sürekli olduğunu @thm:tmap-pasting yardımıyla gösterin.
:::

::: exercise exr:tcon-interval-square {level=2}
1. $[0, 1]$ ile $[0, 1]^2$'nin homeomorf olmadığını gösterin.
2. Çemberden herhangi iki nokta çıkarılınca kalan uzayın bağlantılı olmadığını, @fig:tcon-cut-points içindeki teta eğrisinden uygun iki nokta çıkarılınca kalan uzayın ise bağlantılı olduğunu gösterin. Bu iki uzayın homeomorf olmadığını çıkarın.
3. $S^1$ çemberi ile $S^2$ küresinin homeomorf olmadığını gösterin.
:::

::: exercise exr:tcon-sine-local {level=2}
1. Topoloğun sinüs eğrisinin $(0, 0)$ noktasında yerel bağlantılı olmadığını gösterin.
2. Yerel bağlantılı bir uzayın bir bileşeninin açık-kapalı olduğunu gösterin.
:::

::: exercise exr:tcon-lean {level=2 lean=true}
Mathlib'de bir `s` kümesi, `IsConnected s` sağlandığında bağlantılıdır. Bu iki olguyu Lean'de ispatlayın.

1. Bağlantılı bir kümenin sürekli bir dönüşüm altındaki görüntüsü bağlantılıdır.
2. Her `i` için `s i`, `X i` uzayının bağlantılı bir alt kümesi olsun. O zaman `Set.univ.pi s` çarpım kümesi bağlantılıdır.
:::

::: lean exr:tcon-lean
:::

::: exercise exr:tcon-products-proof {level=3}
$(X_i)_{i \in I}$ boş olmayan uzaylar olsun ve $X = \prod_i X_i$ boş olmasın.

1. $X$ bağlantılı ise her $X_i$'nin bağlantılı olduğunu gösterin.
2. @thm:tcon-products ispatında $X_F$ kümesinin $\prod_{i \in F} X_i$ ile homeomorf olduğu adımı ayrıntılı yazın.
3. İki ya da daha fazla noktası olan sonsuz sayıda $X_i$ varsa, bu ispattaki $D$ kümesinin kapalı olmadığını gösterin.
:::

::: exercise exr:tcon-quasi-proof {level=3}
@prop:tcon-quasi içindeki madde 1 ve 2'yi ispatlayın.
:::

::: exercise exr:tcon-local-quotient {level=3}
$X$ yerel bağlantılı olsun ve $q \colon X \to Y$ bir bölüm dönüşümü olsun.

1. $W$, $Y$'de açık olsun ve $C$, $W$'nin bir bileşeni olsun. $q^{-1}(C)$'nin, $q^{-1}(W)$ açık kümesinin bileşenlerinin bir birleşimi olduğunu gösterin.
2. $Y$'nin yerel bağlantılı olduğunu çıkarın.
:::

::: exercise exr:tcon-cofinite-paths {level=3}
$X = \mathbb{N}$ olsun ve ona sonlu tümleyenler topolojisini verin. $X$'in yol bağlantılı olmadığını gösterin. $\gamma(0) \ne \gamma(1)$ olan bir $\gamma$ yolu alın ve @exr:mcon-sierpinski alıştırmasını $\gamma^{-1}(n)$ kümelerine uygulayın.
:::

::: exercise exr:tcon-compact-quasi {level=3}
$X$ kompakt bir Hausdorff uzayı olsun. Bölüm 6, $X$'in iki ayrık kapalı kümesinin ayrık açık kümeler içinde yer aldığını ispatlar. Bu olguyu kullanarak $X$'in her $Q$ yarı bileşeninin bağlantılı olduğunu ve dolayısıyla $Q$'nun bir bileşen olduğunu gösterin.

1. $Q = A \cup B$ olsun; burada $A$ ve $B$ ayrık, kapalı ve boş olmayan kümelerdir. $U \supseteq A$ ve $V \supseteq B$ olacak şekilde ayrık açık kümeler alın.
2. $Q$'nun bir noktasını içeren ve $W$ kesişimi $W \subseteq U \cup V$ koşulunu sağlayan sonlu sayıda açık-kapalı küme bulunduğunu gösterin.
3. $W \cap U$ kümesinin açık-kapalı olduğunu gösterin ve bir çelişki bulun.
:::

::: exercise exr:tcon-sura-bura {level=4 source=engelking1989}
Šura-Bura lemmasına göre kompakt bir $X$ Hausdorff uzayında her $C$ bileşeni, onu içeren açık-kapalı kümelerin kesişimidir.

1. Lemmayı @exr:tcon-compact-quasi alıştırmasından çıkarın.
2. $C \subseteq U$ olacak şekilde $U$ açık olsun. $C \subseteq W \subseteq U$ olan açık-kapalı bir $W$ kümesi bulunduğunu gösterin.
3. Tümüyle bağlantısız olan kompakt bir Hausdorff uzayının, açık-kapalı kümelerden oluşan bir tabana sahip olduğunu çıkarın.
:::

::: exercise exr:tcon-lennes {level=4 source=lennes1911}
Lennes, hiçbiri ötekinin kapanışıyla kesişmeyen iki kümeye ayrılmış dedi ve boş olmayan iki ayrılmış kümenin birleşimi olmayan bir kümeye bağlantılı dedi.

1. Bir $X$ uzayının bir $A$ alt kümesinin, ancak ve ancak boş olmayan iki ayrılmış kümenin birleşimi değilse @def:tcon-connected anlamında bağlantılı olduğunu gösterin.
2. İki ayrık kapalı kümenin ayrılmış olduğunu, $(0, 1)$ ile $(1, 2)$'nin ayrılmış olduğunu, $(0, 1]$ ile $(1, 2)$'nin ise ayrılmış olmadığını gösterin.
:::
