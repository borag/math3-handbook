---
title: Alt uzaylar ve çarpımlar
source: content/G1-topology/06-countability-separation/04-sax-products.md
source_hash: "f743583d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün çoğu özelliği alt uzaylara ve çarpımlara geçer, ama çarpan sayısına dikkat etmek gerekir. Normallik bunun dışındadır: Sorgenfrey doğrusunun iki kopyasının çarpımında bile bozulur.

::: proposition prop:sax-products (Alt uzaylar ve çarpımlar)
1. $T_0$, $T_1$, Hausdorff, regüler, birinci sayılabilir ve ikinci sayılabilir özellikleri her alt uzaya geçer. Normallik ve Lindelöf özelliği her kapalı alt uzaya geçer.
2. $T_0$, $T_1$, Hausdorff ve regüler özellikleri her çarpıma geçer. Birinci sayılabilir, ikinci sayılabilir ve ayrılabilir özellikleri her sayılabilir çarpıma geçer.
:::

::: proof
Birkaç maddeyi ispatlıyoruz; diğerleri benzerdir ve @exr:sax-subspace-regular ile @exr:sax-closed-subspace-normal alıştırmaları bunlardan ikisini ele alır. Regüler uzayların bir $X = \prod_i X_i$ çarpımı için $x \in U$ olsun ve $U$ açık olsun. O zaman $U$, $x$ çevresinde bir $\prod_i U_i$ temel kümesi içerir ve sonlu bir $J$ kümesinin dışındaki her $i$ için $U_i = X_i$ olur. Her $i \in J$ için $x_i \in V_i \subseteq \overline{V_i} \subseteq U_i$ olacak şekilde açık bir $V_i$ seçin ve $i \notin J$ için $V_i = X_i$ alın. @prop:spq-product-closure gereğince $\prod_i V_i$ kümesinin kapanışı $\prod_i \overline{V_i}$ olur ve bu küme $U$ içinde kalır. Demek ki @prop:sax-regular-nbhd gereğince $X$ regülerdir. Sayılabilir $\mathcal{B}_i$ tabanlarına sahip ikinci sayılabilir uzayların sayılabilir bir çarpımı için, sonlu sayıda $i$ için $B_i \in \mathcal{B}_i$ ve diğer bütün $i$ için $B_i = X_i$ olan $\prod_i B_i$ çarpımları sayılabilir bir taban oluşturur.
:::

::: lean prop:sax-products
:::

Ayrılabilirlik alt uzaylara geçmez; normallik ve Lindelöf özelliği de çarpımlara geçmez. Tek bir sayma argümanı üçünü birden gösterir. Bu argüman, kapalı ayrık bir kümenin alt kümelerini, sayılabilir yoğun bir kümenin alt kümeleriyle karşılaştırır.

::: theorem thm:sax-jones (Jones lemması)
$X$ ayrılabilir normal bir uzay ve $D$, $X$'in alt uzay topolojisi ayrık olan kapalı bir alt kümesi olsun. O zaman $2^{|D|} \le 2^{\aleph_0}$ olur. Özel olarak $|D| < \mathfrak{c}$.
:::

::: proof
$Q$ sayılabilir yoğun bir alt küme olsun. $A \subseteq D$ olsun. $D$ ayrık olduğundan $D$'nin her alt kümesi $D$ içinde kapalıdır, $D$ kapalı olduğundan da $X$ içinde kapalıdır. Demek ki $A$ ve $D \setminus A$ ayrık kapalı kümelerdir ve $U_A \supseteq A$ ile $V_A \supseteq D \setminus A$ olacak şekilde ayrık açık kümeler vardır. $A \mapsto U_A \cap Q$ dönüşümünün birebir olduğunu gösteriyoruz. $A \ne B$ olsun; diyelim ki bir $a \in A \setminus B$ noktası var. O zaman $a \in U_A$ olur ve $a \in D \setminus B \subseteq V_B$ olur. Yani $U_A \cap V_B$ boş olmayan açık bir kümedir ve $Q$ içinden bir $q$ noktası içerir. O zaman $q \in U_A$ olur ve $U_B$, $V_B$ ile kesişmediği için $q \notin U_B$ olur. Dolayısıyla $U_A \cap Q \ne U_B \cap Q$. Bu, $D$'nin alt kümelerinden $Q$'nun alt kümelerine birebir bir dönüşüm verir ve $|\mathcal{P}(Q)| = 2^{\aleph_0}$ olur. $|D| = \mathfrak{c}$ olsaydı, @thm:cantor-power-set ve @prop:crd-continuum gereğince $2^{|D|} = 2^{\mathfrak{c}} > \mathfrak{c} = 2^{\aleph_0}$ olurdu ve bu mümkün değildir.
:::

@fig:sax-jones içindeki resim, ispatı aşağıda tanımlanan Moore düzleminde gösterir. Sorgenfrey düzlemi $\mathbb{R}_{\ell}^2$, Sorgenfrey doğrusunun iki kopyasının çarpımıdır. Temel açık kümeleri $[a, b) \times [c, d)$ kareleridir.

::: proposition prop:sax-sorgenfrey-plane (Sorgenfrey düzlemi)
Sorgenfrey düzlemi ayrılabilir ve regülerdir, ama normal değildir. Demek ki iki normal uzayın çarpımı normal olmayabilir ve iki Lindelöf uzayının çarpımı Lindelöf uzayı olmayabilir.
:::

::: proof
Sorgenfrey doğrusu ayrılabilir ve regülerdir, bu yüzden @prop:sax-products gereğince karesi de öyledir. $L = \{ (x, -x) : x \in \mathbb{R} \}$ karşı köşegen olsun. $L$ olağan düzlemde kapalıdır ve $\mathbb{R}_{\ell}^2$ topolojisi daha incedir, bu yüzden $L$ kapalıdır. $[x, x + 1) \times [-x, -x + 1)$ karesi $L$ ile yalnızca $(x, -x)$ noktasında kesişir: içindeki bir $(y, -y)$ noktası için $y \ge x$ ve $-y \ge -x$ olur, yani $y = x$ (@fig:sax-sorgenfrey-plane). Demek ki $L$ ayrıktır ve $|L| = |\mathbb{R}| = \mathfrak{c}$ olur. @thm:sax-jones gereğince uzay normal değildir. @sec:sax-normal kısmında gördüğümüz gibi Sorgenfrey doğrusu normaldir ve Lindelöf uzayıdır. Düzlem Lindelöf uzayı olsaydı, @thm:sax-lindelof-normal onu normal yapardı.
:::

::: figure fig:sax-sorgenfrey-plane {fig=g1-sax-sorgenfrey-plane width=0.7}
Sorgenfrey düzleminin karşı köşegeni $L$. Her $(x, -x)$ noktasının, köşesi o noktada olan $[x, x + 1) \times [-x, -x + 1)$ temel karesi vardır ve burada küçük çizilmiştir. Kare noktanın üstünde ve sağında yer alır ve $L$ ile yalnızca köşesinde kesişir.
:::

Karşı köşegen ayrılabilirliğin alt uzaylara geçmediğini de gösterir: $L$, ayrılabilir bir uzayın sayılamaz ayrık bir alt uzayıdır. Normal olmayan regüler bir uzayın ikinci örneği kapalı üst yarı düzlemde yaşar.

::: definition def:sax-moore-plane (Moore düzlemi)
$\Gamma = \{ (x, y) \in \mathbb{R}^2 : y \ge 0 \}$ olsun. $y > 0$ olan bir noktanın temel komşulukları, o noktanın çevresinde $y > 0$ içinde kalan açık disklerdir. Bir $(x, 0)$ noktasının temel komşulukları, $D$, merkezi $(x, r)$ ve yarıçapı $r > 0$ olan açık disk olmak üzere $\{ (x, 0) \} \cup D$ kümeleridir. Bu kümeler $\Gamma$ üzerinde bir topolojinin tabanını oluşturur. $\Gamma$ uzayına **Moore düzlemi** (Moore plane) denir. Niemytzki düzlemi de denir.
:::

$D$ diski $y = 0$ eksenine yalnızca $(x, 0)$ noktasında dokunur. Bu yüzden $(x, 0)$ noktasının bir temel komşuluğu eksenin başka hiçbir noktasını içermez. @fig:sax-moore-plane bu kümeleri gösterir.

::: figure fig:sax-moore-plane {fig=g1-sax-moore-plane width=0.9}
Moore düzlemi. Eksenin üstündeki bir noktanın çevresinde küçük açık diskler vardır. Eksen üzerindeki bir noktanın, eksene o noktada dokunan ve her birine o nokta eklenmiş açık diskleri vardır. $a$ noktasında yarıçapları $r$ ve $r/2$ olan ikisi, $b$ noktasında ise biri çizilmiştir.
:::

::: proposition prop:sax-moore-plane (Moore düzlemi)
Moore düzlemi ayrılabilir, birinci sayılabilir ve regülerdir. Normal değildir ve Lindelöf uzayı değildir.
:::

::: proof
Her temel küme $y > 0$ içinde açık bir disk içerir, bu yüzden koordinatları rasyonel ve $y > 0$ olan noktalar sayılabilir yoğun bir küme oluşturur. $1/n$ yarıçaplı temel kümeler sayılabilir komşuluk tabanları verir. Regülerlik @exr:sax-moore-regular alıştırmasıdır. $L = \mathbb{R} \times \{ 0 \}$ ekseni kapalıdır, çünkü $y > 0$ yarı düzlemi açıktır. Ayrıktır da, çünkü $(x, 0)$ noktasının bir temel komşuluğu $L$ ile yalnızca $(x, 0)$ noktasında kesişir. Demek ki $|L| = \mathfrak{c}$ olur ve @thm:sax-jones, $\Gamma$'nın normal olmadığını gösterir. @thm:sax-lindelof-normal gereğince $\Gamma$ o zaman Lindelöf uzayı da değildir.
:::

::: figure fig:sax-jones {fig=g1-sax-jones width=0.9}
Moore düzleminde Jones lemması. Eksenin noktaları bir $A$ kümesine ve tümleyenine ayrılır. $U_A$ açık kümesi, $A$'nın noktalarındaki teğet disklerin birleşimidir, $V_A$ ise diğer noktalardaki teğet disklerin birleşimidir. $U_A$ içindeki rasyonel bir $q$ noktası bu ayrımı kaydeder.
:::

Baire kategori teoremi (@thm:baire-category) daha fazlasını verir: eksenin rasyonel noktaları ile eksenin diğer noktaları kapalı kümelerdir ve bu iki kümeyi içeren ayrık açık kümeler yoktur [@steen1978]. Jones, lemmasını, noktalara büzülen sayılabilir açık örtü aileleri olan böyle uzayların bir incelemesinde ispatlamıştır [@jones1937].

::: check chk:sax-products
1. Moore düzleminin $\mathbb{Z} \times \{ 0 \}$ alt uzayının kapalı ve ayrık olduğunu gösterin. Jones lemması, $\{ (n, 0) : n \text{ çift} \}$ ve $\{ (n, 0) : n \text{ tek} \}$ kümelerini içeren ayrık açık kümeleri dışlar mı?
2. Sorgenfrey düzlemi birinci sayılabilir midir? İkinci sayılabilir midir?
3. @prop:sax-sorgenfrey-plane önermesindeki kapalı $L$ kümesinin Lindelöf uzayı olmadığını gösterin.
:::
