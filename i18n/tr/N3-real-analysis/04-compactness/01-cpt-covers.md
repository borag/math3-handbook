---
title: Açık örtüler ve kompakt kümeler
source: content/N3-real-analysis/04-compactness/01-cpt-covers.md
source_hash: "47725f69"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kümenin her noktası bir ailenin kümelerinden birinde bulunuyorsa, küme bu aile tarafından örtülür. Bu kısımdaki kümeler bir $X$ metrik uzayının açık kümeleridir ve aileler sonsuz olabilir. Soru, bunlardan sonlu sayıdakinin işi ne zaman zaten gördüğüdür.

::: definition def:cpt-open-cover (Açık örtü)
$A$, bir $X$ metrik uzayının alt kümesi olsun. $A \subseteq \bigcup_{i \in I} U_i$ olduğunda, $X$'in açık kümelerinden oluşan bir $\mathcal{U} = (U_i)_{i \in I}$ ailesine $A$'nın bir **açık örtü**sü (open cover) denir. $J \subseteq I$ olmak üzere, hâlâ $A$'nın bir açık örtüsü olan bir $(U_i)_{i \in J}$ alt ailesine $\mathcal{U}$'nun bir **alt örtü**sü (subcover) denir. $J$ sonlu ise alt örtü sonludur.
:::

::: lean def:cpt-open-cover
:::

$I$ indis kümesi sonlu, sayılabilir ya da sayılamaz olabilir. Her $x \in \mathbb{R}$ için bir tane olmak üzere $(x - 1, x + 1)$ aralıkları, $\mathbb{R}$ ile indislenen ve $\mathbb{R}$'yi örten bir açık örtü oluşturur. $n \in \mathbb{Z}$ için $(n - 1, n + 1)$ aralıkları bir alt örtü oluşturur ve bu alt örtü sayılabilirdir. Hiçbir sonlu alt aile $\mathbb{R}$'yi örtmez, çünkü sınırlı aralıkların sonlu birleşimi sınırlıdır.

::: definition def:cpt-compact (Kompakt küme)
Bir $X$ metrik uzayının bir $K$ alt kümesi için, $K$'nin her açık örtüsünün sonlu bir alt örtüsü varsa $K$'ye **kompakt küme** (compact set) ya da kısaca **kompakt** denir. $X$ metrik uzayı, kendi içinde kompakt bir küme olduğunda kompakttır.
:::

::: lean def:cpt-compact
:::

Tanım, her açık örtü için sonlu bir alt örtü ister. $K$'nin kompakt olmadığını göstermek için sonlu alt örtüsü olmayan bir açık örtü yeterlidir. $K$'nin kompakt olduğunu göstermek için bütün açık örtüleri aynı anda ele almamız gerekir.

::: example ex:cpt-first-examples (Kompakt kümeler ve kompakt olmayan kümeler)
1. Sonlu bir $K = \{ x_1, \dots, x_n \}$ kümesi kompakttır. Bir açık örtü verildiğinde, her $k$ için $x_k$'yi içeren bir $U_{i_k}$ üyesi seçin. O zaman $U_{i_1}, \dots, U_{i_n}$ kümeleri $K$'yi örter.
2. $(0, 1]$ aralığı kompakt değildir. $n \ge 1$ için $U_n = (1/n, 2)$ kümeleri onu örter, çünkü her $x > 0$ için yeterince büyük $n$ değerlerinde $x > 1/n$ olur. Kümeler $n$ ile büyür, bu yüzden sonlu bir alt ailenin birleşimi, $N$ ailenin en büyük indisi olmak üzere $U_N$'dir. Bu birleşim $(0, 1]$ aralığının $1/N$ noktasını içermez (@fig:cpt-no-subcover).
3. Ayrık metrikle donatılmış $\mathbb{N}$ kümesi kompakt değildir. Her $B(n, \tfrac12) = \{n\}$ yuvarı açıktır ve bu yuvarlar $\mathbb{N}$'yi örter. Bir alt örtü bunların her birini tutmak zorundadır, bu yüzden hiçbir alt örtü sonlu değildir.
4. $\mathbb{R}$'nin $K = \{0\} \cup \{ 1/n : n \ge 1 \}$ kümesi kompakttır. Bir açık örtü verildiğinde $0$'ı içeren bir $U$ üyesi seçin. $U$ bir $(-r, r)$ aralığı içerir, dolayısıyla her $n > 1/r$ için $1/n$'yi içerir. Kalan sonlu sayıdaki noktanın her biri bir üyede bulunur ve bu üyeler $U$ ile birlikte $K$'yi örter.
:::

::: figure fig:cpt-no-subcover {fig=n3-cpt-no-subcover width=0.85}
Renkli çizilen $(0, 1]$ aralığı ve onun $U_n = (1/n, 2)$ aralıklarından oluşan açık örtüsünün bazı üyeleri. $(0, 1]$ aralığının her noktası bir $U_n$ içindedir, ama aralıklar $n$ ile büyür ve bunlardan herhangi sonlu sayıdakinin birleşimi $U_N$'dir. Bu birleşim $0$'a yakın noktaları içermez.
:::

2\. ve 4. maddeler tek bir noktada ayrılır. $0$ olmadan $\{ 1/n \}$ kümesi kompakt değildir: $(\tfrac{1}{n} - \tfrac{1}{3n^2}, \tfrac1n + \tfrac{1}{3n^2})$ aralıklarının her biri kümenin tek bir noktasını içerir ve bu aralıklar birlikte kümeyi örter. $0$ yığılma noktasını eklemek kümeyi kompakt yapar. Sonraki önerme bunu açıklar.

## Kompakt kümeler kapalı ve sınırlıdır

::: proposition prop:cpt-closed-bounded (Kompakt kümeler kapalı ve sınırlıdır)
Bir $X$ metrik uzayının her kompakt $K$ kümesi kapalı ve sınırlıdır.
:::

::: proof
$K$ boşsa ispatlanacak bir şey yoktur. Değilse bir $a \in K$ noktası sabitleyin. $n \ge 1$ için $B(a, n)$ yuvarları $X$'i örter, dolayısıyla $K$'yi de örter. Sonlu bir alt örtünün en büyük yarıçapı $N$'dir ve yuvarlar $n$ ile büyür, bu yüzden $K \subseteq B(a, N)$ olur. Yani $K$ sınırlıdır.

Kapalılık için bir $x \notin K$ noktası alın ve $U_n = \{ y \in X : d(y, x) > 1/n \}$ olsun. Her $U_n$ açıktır: $d(y, x) > 1/n$ ise üçgen eşitsizliği $B(y, d(y, x) - 1/n)$ yuvarını $U_n$ içine yerleştirir. Her $y \in K$ noktası $x$'ten farklıdır, bu yüzden $d(y, x) > 0$ olur ve yeterince büyük $n$ için $y \in U_n$ olur. Yani $U_n$ kümeleri $K$'yi örter. Kümeler $n$ ile büyür, bu yüzden sonlu bir alt örtü, bir $N$ için $K \subseteq U_N$ verir. O zaman $B(x, 1/N)$ yuvarı $K$ ile kesişmez. Yani $K$'nin tümleyeni açıktır ve $K$ kapalıdır.
:::

::: lean prop:cpt-closed-bounded
:::

Karşıtı genel olarak geçersizdir. @ex:cpt-first-examples örneğinin 3. maddesinde ayrık metrikle donatılmış $\mathbb{N}$ uzayı kendi içinde kapalı ve sınırlıdır, çünkü bütün uzaklıklar en çok 1'dir, ama kompakt değildir. @sec:cpt-totally-bounded, $\ell^2$'nin kompakt olmayan kapalı ve sınırlı bir kümesini verir ve $\ell^1$, $\ell^\infty$ ile $C[0, 1]$ içinde de böyle kümeler vardır. $\mathbb{R}^m$ içinde karşıtı doğrudur ve bu, @sec:cpt-heine-borel kısmındaki Heine ve Borel teoremidir.

::: proposition prop:cpt-closed-subset (Kompakt kümelerin kapalı alt kümeleri)
$K$, bir $X$ metrik uzayının kompakt bir kümesi olsun ve $F \subseteq K$, $X$'in kapalı bir kümesi olsun. O zaman $F$ kompakttır.
:::

::: proof
$\mathcal{U}$, $F$'nin bir açık örtüsü olsun. $X \setminus F$ tümleyeni açıktır ve onu $\mathcal{U}$'ya eklemek $X$'in, dolayısıyla $K$'nin bir açık örtüsünü verir. $K$'nin sonlu bir alt örtüsü $F$'yi örter. Bu alt örtü, $F$'nin hiçbir noktasını içermeyen $X \setminus F$'yı içerebilir. Onu çıkardıktan sonra $\mathcal{U}$'nun kalan sonlu sayıdaki üyesi $F$'yi örter.
:::

::: lean prop:cpt-closed-subset
:::

## Kompaktlık daha büyük uzaya bağlı değildir

Bir $K$ kümesinin kompakt olup olmaması yalnızca $K$'ye ve onun kendi uzaklıklarına bağlıdır, çevresindeki uzaya bağlı değildir. Bu önemlidir, çünkü kompakt bir kümeyi çoğu zaman kendi başına bir metrik uzay olarak ele alırız.

::: proposition prop:cpt-intrinsic (Kompaktlık alt uzayın bir özelliğidir)
$K$, bir $X$ metrik uzayının alt kümesi olsun. $K$, ancak ve ancak alt uzay metriğiyle donatılmış $K$ metrik uzayı kompakt ise $X$'in kompakt bir kümesidir.
:::

::: proof
@prop:mtop-relatively-open gereğince $K$ uzayının açık kümeleri, $U$ kümesi $X$'te açık olmak üzere $U \cap K$ kümeleridir. $K$'nin $X$'te kompakt olduğunu varsayın ve $(V_i)$, $K$'nin $K$'deki açık kümelerle bir örtüsü olsun. $U_i$, $X$'te açık olmak üzere $V_i = U_i \cap K$ yazın. $U_i$ kümeleri $K$'nin $X$'te bir açık örtüsünü oluşturur, bu yüzden bunlardan sonlu sayıda küme $K$'yi örter ve karşılık gelen $V_i$ kümeleri de $K$'yi örter. Diğer yön aynı akıl yürütmenin geriye doğru okunmasıdır: $X$'teki bir $(U_i)$ açık örtüsünden $K$ uzayının $(U_i \cap K)$ örtüsüne geçin.
:::

::: lean prop:cpt-intrinsic
:::

Yani $X$'in kompakt bir kümesi kendi başına kompakt bir metrik uzaydır ve kompakt bir metrik uzay, onu aynı uzaklıklarla içeren her uzayda kompakttır. @prop:cpt-closed-bounded gereğince bu durumda böyle her uzayda kapalıdır. Aynı şeyi tam uzaylar için söyleyen @thm:cmpl-closed-subspace teoreminin 1. maddesiyle karşılaştırın. Tamlık bir kümeyi kompakt yapmaya yetmez, çünkü $\mathbb{R}$ tamdır ve kompakt değildir. Öte yandan kompaktlık tamlığı verir. Sonraki kısımlar bunu gösterir.

::: check chk:cpt-covers
1. $[0, \infty)$ için sonlu alt örtüsü olmayan bir açık örtü ve $(0, 1)$ için sonlu alt örtüsü olmayan bir açık örtü verin.
2. $K$ ve $L$, $X$'in kompakt kümeleri olsun. $K \cap L$'nin kompakt olduğunu gösterin.
3. $\{ 1/n : n \ge 1 \} \cup \{ 1 + 1/n : n \ge 1 \}$ kümesi kompakt mıdır? $0$ ve $1$ noktalarını eklersek ne değişir?
:::
