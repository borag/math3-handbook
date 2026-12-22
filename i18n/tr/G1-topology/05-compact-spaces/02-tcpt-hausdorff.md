---
title: Hausdorff uzayları ve kompakt kümeler
source: content/G1-topology/05-compact-spaces/02-tcpt-hausdorff.md
source_hash: "30f72850"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir metrik uzayda birbirinden farklı iki $x$ ve $y$ noktası, yarıçapı $d(x, y)/2$ olan ayrık yuvarların içinde yer alır. Kompakt metrik uzaylar üzerindeki birçok ispat bu olguyu kullanır ve bir topolojik uzayın bu özelliği taşıması gerekmez.

::: definition def:tcpt-hausdorff (Hausdorff uzayı)
$X$ topolojik uzayında birbirinden farklı her $x$ ve $y$ noktası için $x \in U$ ve $y \in V$ olacak biçimde ayrık açık $U$ ve $V$ kümeleri varsa, $X$ topolojik uzayına **Hausdorff uzayı** (Hausdorff space) denir.
:::

::: lean def:tcpt-hausdorff
:::

Her metrik uzay bir Hausdorff uzayıdır, bir Hausdorff uzayının her alt uzayı da öyledir. Sorgenfrey doğrusu bir Hausdorff uzayıdır, çünkü topolojisi $\mathbb{R}$'nin olağan topolojisinden daha incedir. Şu uzaylar Hausdorff uzayı değildir:

- iki ya da daha çok noktalı, aşikâr topolojili bir uzay ve Sierpiński uzayı;
- sonlu tümleyenler topolojili sonsuz bir küme, çünkü boş olmayan herhangi iki açık küme kesişir;
- @prop:spq-two-origins önermesindeki iki orijinli doğru.

::: proposition prop:tcpt-unique-limits (Limitler tektir)
Bir Hausdorff uzayında bir dizinin en çok bir limiti vardır.
:::

::: proof
$x \ne y$ olmak üzere $x_n \to x$ ve $x_n \to y$ olsun. $x \in U$ ve $y \in V$ olacak biçimde ayrık açık $U$ ve $V$ kümelerini alın. Büyük $n$ için $x_n$ noktası hem $U$ içinde hem $V$ içinde yer alır, bu da mümkün değildir.
:::

::: lean prop:tcpt-unique-limits
:::

Bunun karşıtı yanlıştır. Sayılabilir tümleyenler topolojili sayılamaz bir küme Hausdorff uzayı değildir, çünkü boş olmayan herhangi iki açık küme kesişir. Ama bu uzayda bir dizi ancak bir indisten itibaren sabitse yakınsar (@prop:tsp-cocountable-sequences), bu yüzden dizinin en çok bir limiti vardır.

Şimdi kompakt kümeleri yararlı kılan olguları ispatlayalım. İlki hiçbir ayırma özelliği gerektirmez.

::: theorem thm:tcpt-closed-subset (Kapalı alt kümeler)
$X$ kompakt uzayının kapalı bir $F$ alt kümesi kompakttır.
:::

::: proof
$\mathcal{U}$, $X$'in açık kümelerinden oluşan ve birleşimi $F$'yi içeren bir aile olsun. Ona $X \setminus F$ açık kümesini ekleyin. Bu, $X$'in bir açık örtüsünü verir ve bu örtünün sonlu bir alt örtüsü vardır. Alt örtüdeki $\mathcal{U}$ kümeleri $F$'yi örter.
:::

::: lean thm:tcpt-closed-subset
:::

::: theorem thm:tcpt-compact-closed (Kompakt kümeler kapalıdır)
$X$ bir Hausdorff uzayı, $K \subseteq X$ kompakt ve $x \in X \setminus K$ olsun. O zaman $U \supseteq K$ ve $V \ni x$ olacak biçimde ayrık açık $U$ ve $V$ kümeleri vardır. Özel olarak $K$ kapalıdır.
:::

::: proof
Her $y \in K$ için $U_y \ni y$ ve $V_y \ni x$ olacak biçimde ayrık açık $U_y$ ve $V_y$ kümelerini alın. $U_y$ kümeleri $K$'yi örter, bu yüzden bunların sonlu tanesi, $U_{y_1}, \dots, U_{y_n}$, $K$'yi örter. $U$ bunların birleşimi ve $V = V_{y_1} \cap \dots \cap V_{y_n}$ olsun. O zaman $U$ ve $V$ açıktır, $K \subseteq U$, $x \in V$ ve $U \cap V = \varnothing$ olur. Yani $K$'nin dışındaki her noktanın $K$'yi kesmeyen bir açık komşuluğu vardır ve $X \setminus K$ açıktır.
:::

::: lean thm:tcpt-compact-closed
:::

@fig:tcpt-separate ispatı gösteriyor. Hausdorff özelliği olmadan teorem bozulur: sonlu tümleyenler topolojili sonsuz bir uzayda her alt küme kompakttır ve yalnızca sonlu alt kümeler ile bütün uzay kapalıdır.

::: figure fig:tcpt-separate {fig=g1-tcpt-separate width=0.8}
Bir $K$ kompakt kümesi ve dışındaki bir $x$ noktası. $K$'nin her $y_i$ noktasının, $x$ çevresindeki bir $V_i$ açık kümesini kesmeyen bir $U_i$ açık kümesi vardır. Üç $U_i$ kümesi $K$'yi örter ve üç $V_i$ kümesinin kesişimi $x$ çevresindeki boyalı kümedir.
:::

::: theorem thm:tcpt-image (Sürekli görüntüler)
$f \colon X \to Y$ sürekli ve $K \subseteq X$ kompakt olsun. O zaman $f(K)$ kompakttır.
:::

::: proof
$\mathcal{V}$, $Y$'nin açık kümelerinden oluşan ve birleşimi $f(K)$'yi içeren bir aile olsun. $V \in \mathcal{V}$ için $f^{-1}(V)$ ters görüntüleri açıktır ve birleşimleri $K$'yi içerir. Bunların sonlu tanesi, $f^{-1}(V_1), \dots, f^{-1}(V_n)$, $K$'yi içerir. O zaman $V_1, \dots, V_n$ kümeleri $f(K)$'yi içerir.
:::

::: lean thm:tcpt-image
:::

Demek ki kompakt bir uzaydan $\mathbb{R}$'ye giden sürekli bir dönüşüm sınırlıdır ve @thm:mcont-extreme-value teoremindeki gibi bir en büyük ve bir en küçük değeri vardır. Görüntüsü $\mathbb{R}$'nin kompakt bir alt kümesidir, dolayısıyla kapalı ve sınırlıdır. Bu üç teorem, N3'ün metrik uzaylar için @thm:mcont-compact-bijection olarak ispatladığı sonucu verir.

::: theorem thm:tcpt-homeomorphism (Kompakt bir uzaydan birebir örten dönüşümler)
$X$ kompakt, $Y$ bir Hausdorff uzayı ve $f \colon X \to Y$ sürekli olsun. O zaman $f$ bir kapalı dönüşümdür. $f$ birebir örten ise homeomorfizmadır.
:::

::: proof
$F \subseteq X$ kapalı olsun. O zaman @thm:tcpt-closed-subset gereğince $F$ kompakttır, @thm:tcpt-image gereğince $f(F)$ kompakttır ve @thm:tcpt-compact-closed gereğince kapalıdır. $f$ birebir örten ise ters dönüşüm $g$, her kapalı $F$ için $g^{-1}(F) = f(F)$ eşitliğini sağlar. Yani $g$ süreklidir ve $f$ bir homeomorfizmadır.
:::

::: lean thm:tcpt-homeomorphism
:::

Bu teorem, iki uzayın homeomorf olduğunu ispatlamanın yaygın bir yoludur. Örneğin $t \mapsto (\cos 2\pi t, \sin 2\pi t)$ ile verilen $[0, 1] \to S^1$ dönüşümü $0$ ile $1$'i aynı noktaya götürür ve $[0, 1]/\{0, 1\}$ bölüm uzayından $S^1$ üzerine sürekli bir birebir örten dönüşüm verir. Bölüm uzayı, $[0, 1]$'in sürekli görüntüsü olarak kompakttır ve $S^1$ bir Hausdorff uzayıdır, bu yüzden ikisi homeomorftur. Her iki koşul da önemlidir. Ayrık topolojili $[0, 1]$ aralığından olağan topolojili $[0, 1]$ aralığına giden birim dönüşüm, bir Hausdorff uzayı üzerine sürekli bir birebir örten dönüşümdür. Bu dönüşüm homeomorfizma değildir, çünkü ayrık uzay kompakt değildir.

::: check chk:tcpt-hausdorff
1. Şu uzaylardan hangileri Hausdorff uzayıdır: $\mathbb{Q}$, Sierpiński uzayı, sayılabilir tümleyenler topolojisiyle $\mathbb{R}$?
2. İki orijinli $L$ doğrusunda $K = q([-1, 1] \times \{ 1 \})$ kümesinin kompakt olduğunu ve $0_2$ noktasının bu kümenin kapanışında yer aldığını gösterin. Yani $K$ kapalı değildir.
3. $[0, 1)$ aralığından $S^1$ üzerine sürekli bir birebir örten dönüşüm bulun. Burada @thm:tcpt-homeomorphism neden uygulanamaz?
:::
