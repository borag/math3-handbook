---
title: Ultrafiltreler ve kompaktlık
source: content/G1-topology/08-filters-nets/05-fil-ultrafilters.md
source_hash: "39a58dec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F3'te $X$ kümesi üzerinde bir ultrafiltre, her $A \subseteq X$ için $A$ ya da $X \setminus A$ kümesini içeren bir $\mathcal{U}$ filtresidir (@def:club-ultrafilter). Bu, maksimal bir filtreyle aynı şeydir ve içerdiği her birleşimin bir parçasını da içerir: $A \cup B \in \mathcal{U}$ ise $A \in \mathcal{U}$ ya da $B \in \mathcal{U}$ olur (@prop:club-ultrafilter-char). Tümevarımla, $X = A_1 \cup \dots \cup A_k$ ise $\mathcal{U}$ bu $A_i$ kümelerinden birini içerir. Seçim aksiyomu varsayılırsa, Zorn lemması gereğince her filtre bir ultrafiltrenin içinde kalır (@thm:club-ultrafilter-exists). $a$ noktasındaki esas ultrafiltre, $a$'yı içeren kümelerin ailesidir. Bu aile $a$'ya yakınsar, çünkü $a$'nın her komşuluğu $a$'yı içerir. @fig:fil-ultrafilter, bir ultrafiltrenin yaptığı seçimleri gösteriyor.

::: figure fig:fil-ultrafilter {fig=g1-fil-ultrafilter width=1.0}
Kare üzerinde bir $\mathcal{U}$ ultrafiltresi, karenin ikiye her bölünüşünde yalnız bir tarafı alır. (a) Sol yarıyı alır. (b) Bir diskin dışını alır. (c) Alt kısmı alır. (d) Aldığı üç küme, $\mathcal{U}$'nun boş olmayan bir kümesinde kesişir.
:::

## Ultrafiltreler kümelenme noktalarına yakınsar

::: lemma lem:fil-ultra-cluster (Bir ultrafiltrenin kümelenme noktaları)
Bir ultrafiltre, kendi kümelenme noktalarının her birine yakınsar.
:::

::: proof
$x$, $\mathcal{U}$'nun bir kümelenme noktası olsun ve $N$, $x$'in bir komşuluğu olsun. $N \notin \mathcal{U}$ ise $X \setminus N \in \mathcal{U}$ olur ve $N$ bu üyeyle kesişmez. Bu yanlıştır, dolayısıyla $N \in \mathcal{U}$ ve $\mathcal{U} \to x$.
:::

::: lean lem:fil-ultra-cluster
:::

::: proposition prop:fil-image-ultrafilter (Ultrafiltrelerin görüntüleri)
$f \colon X \to Y$ bir dönüşüm ve $\mathcal{U}$, $X$ üzerinde bir ultrafiltre olsun. O zaman $f(\mathcal{U})$, $Y$ üzerinde bir ultrafiltredir.
:::

::: lean prop:fil-image-ultrafilter
:::

İspat @exr:fil-image-ultra alıştırmasındadır. Bölüm 9, bu olguyu bir çarpımın çarpanları üzerine izdüşümleriyle birlikte kullanır.

Ultrafiltrelere karşılık gelen ağların bir adı vardır.

::: definition def:fil-universal-net (Evrensel ağ)
Her $A \subseteq X$ için ya sonunda $A$ içinde ya da sonunda $X \setminus A$ içinde bulunan bir ağa $X$ içinde **evrensel ağ** (universal net) denir.
:::

::: lean def:fil-universal-net
:::

Bir ağ ancak ve ancak kuyruk filtresi bir ultrafiltreyse evrenseldir, çünkü kuyruk filtresi, ağın sonunda içinde bulunduğu kümeleri içerir. Bir indisten itibaren sabit olan her ağ evrenseldir. Evrensel bir dizi bir indisten itibaren sabittir (@exr:fil-universal-sequence), bu yüzden evrensel ağlar için daha büyük indis kümeleri gerekir. @lem:fil-ultra-cluster lemması ve @thm:fil-nets-filters teoreminin 1. maddesi gereğince, evrensel bir ağ kendi kümelenme noktalarının her birine yakınsar. J. L. Kelley 1950'de her ağın evrensel bir alt ağı olduğunu gösterdi [@kelley1950conv]; ispatı @exr:fil-universal-subnet alıştırması verir ve kuyruk filtresini içeren bir ultrafiltre alır.

## Kompaktlık

Kompaktlık, her açık örtünün sonlu bir alt örtüsü olmasını ister. Filtrelerle bu, limitler hakkında bir önermeye dönüşür.

::: theorem thm:fil-compact-ultrafilters (Filtrelerle kompaktlık)
Bir $X$ uzayı için şu önermeler denktir.

1. $X$ kompakttır.
2. $X$ üzerindeki her filtrenin bir kümelenme noktası vardır.
3. $X$ üzerindeki her ultrafiltre yakınsar.
:::

::: proof
(1)'den (2) çıkar. $\mathcal{F}$, $X$ üzerinde bir filtre olsun. $A \in \mathcal{F}$ olan $\overline{A}$ kapalı kümeleri sonlu kesişim özelliğine sahiptir, çünkü $\overline{A_1} \cap \dots \cap \overline{A_k}$ kümesi, $\mathcal{F}$'nin bir üyesi olan ve bu yüzden boş olmayan $A_1 \cap \dots \cap A_k$ kümesini içerir. @thm:tcpt-fip teoremi gereğince bir $x$ noktası her $\overline{A}$ içinde yer alır ve bu nokta $\mathcal{F}$'nin bir kümelenme noktasıdır.

(2)'den (3) çıkar. Bir ultrafiltrenin bir kümelenme noktası vardır ve @lem:fil-ultra-cluster lemması gereğince bu noktaya yakınsar.

(3)'ten (1) çıkar. Bu, @exr:fil-compact-proof alıştırmasıdır. Sonlu kesişim özelliğine sahip bir kapalı küme ailesinden başlar ve onun ürettiği filtreyi bir ultrafiltreye genişletir.
:::

::: lean thm:fil-compact-ultrafilters
:::

(3)'ten (1)'e geçiş ultrafiltrelerin varlığını, dolayısıyla seçim aksiyomunu kullanır. (1)'den (3)'e geçişte seçime gerek yoktur.

*Kare kompakttır.* Önerme 3, $[0, 1]^2$'nin kompakt olduğunun bir ispatını verir. $\mathcal{U}$, kare üzerinde bir ultrafiltre olsun. Kareyi kenarı $\tfrac12$ olan dört kareye bölün; her küçük kare sol ve alt kenarlarını içersin, sağ ve üst kenarlarını içermesin, ama $[0, 1]^2$'nin dış kenarları üzerindeki noktalar kendi karelerinde kalsın. Dört parça ayrıktır ve kareyi örter, bu yüzden bunlardan tek biri $\mathcal{U}$ içindedir. Bu kareyi aynı biçimde dörde bölün ve böyle sürdürün. Seçilen karelerin kapanışları iç içe geçmiş kapalı karelerdir, kenarları $2^{-k}$'dır, bu yüzden tek bir $x$ noktasında kesişir. $B(x, r)$ yuvarı, $\sqrt{2} \cdot 2^{-k} < r$ olan her seçilmiş kareyi içerir, bu yüzden $\mathcal{U}$ içindedir ve $\mathcal{U} \to x$. @fig:fil-compact dört adımı gösteriyor.

::: figure fig:fil-compact {fig=g1-fil-compact width=0.6}
$[0, 1]^2$ üzerinde bir $\mathcal{U}$ ultrafiltresi her adımda dört kareden birini seçer. Kenarları $\tfrac12$, $\tfrac14$, $\tfrac18$ ve $\tfrac1{16}$ olan seçilmiş kareler daha koyu tonlarla çizilmiştir. Bunlar $x$ noktasına yaklaşır ve $\mathcal{U}$, $x$'e yakınsar.
:::

İspat iki olguyu kullanır: kareyi sonlu sayıda küçük parçaya bölebiliriz ve iç içe kapalı kareler kesişir. Bunlar, tam ve tümüyle sınırlı bir metrik uzayın kompakt olduğunu söyleyen N3 teoreminin iki yarısıdır. Bölüm 9, ultrafiltrelerle kompakt uzayların her çarpımının kompakt olduğunu ispatlar ve @exr:fil-product-convergence alıştırması ilk adımı verir.

::: theorem thm:fil-compact-nets (Ağlarla kompaktlık)
Bir $X$ uzayı, ancak ve ancak $X$ içindeki her ağın yakınsak bir alt ağı varsa kompakttır.
:::

::: proof
$X$ kompakt olsun ve $(x_d)$, $X$ içinde bir ağ olsun. @thm:fil-compact-ultrafilters teoremi gereğince kuyruk filtresinin bir $x$ kümelenme noktası vardır. @thm:fil-nets-filters teoreminin 1. maddesi gereğince $x$, ağın bir kümelenme noktasıdır ve @thm:fil-cluster-subnet teoremi $x$'e yakınsayan bir alt ağ verir.

Tersine, her ağın yakınsak bir alt ağı olsun ve $\mathcal{F}$, $X$ üzerinde bir filtre olsun. $\mathcal{F}$'nin ağının yakınsak bir alt ağı vardır, bu yüzden @thm:fil-cluster-subnet teoremi gereğince bir $x$ kümelenme noktası vardır. @thm:fil-nets-filters teoreminin 1. ve 2. maddeleri gereğince $x$, $\mathcal{F}$'nin bir kümelenme noktasıdır. Demek ki her filtrenin bir kümelenme noktası vardır ve @thm:fil-compact-ultrafilters teoremi gereğince $X$ kompakttır.
:::

::: lean thm:fil-compact-nets
:::

Bunu @prop:tcpt-omega-one önermesiyle karşılaştırın: $[0, \omega_1)$ uzayı dizisel kompakttır ve kompakt değildir. İçindeki her dizinin yakınsak bir alt dizisi vardır, ama $(\alpha)_{\alpha < \omega_1}$ ağının $[0, \omega_1)$ içinde bir kümelenme noktası yoktur. Her $\beta < \omega_1$ için $\beta$'nın $[0, \beta + 1)$ komşuluğu, $\alpha > \beta$ olan hiçbir $x_\alpha$'yı içermez. Dolayısıyla ağın yakınsak bir alt ağı yoktur.

## Bir Boole cebirinin ultrafiltreleri {#sec:fil-link-f2 link=F2}

$X$'in alt kümeleri; birleşim, kesişim ve tümleyenle birlikte bir [[boolean-algebra|Boole cebiri]] $\mathcal{P}(X)$ oluşturur. $X$ üzerindeki bir filtre bu cebirin bir [[boolean-filter|filtresi]], $X$ üzerindeki bir ultrafiltre ise bir [[ultrafilter|ultrafiltresidir]]. F2, Stone teoremini ispatladı: her $B$ Boole cebiri, ultrafiltrelerinin kümesinin alt kümelerinden oluşan bir cebire izomorftur. [[stone-representation|Stone temsili]] $b$ elemanını, $b$'yi içeren ultrafiltrelerin kümesine gönderir. Bu kümeler, ultrafiltrelerin kümesi üzerinde bir topolojinin tabanını oluşturur. Bu topolojiyle ultrafiltrelerin kümesi kompakt bir Hausdorff uzayıdır: $B$'nin Stone uzayı. Bu uzayda $\{ \mathcal{U} : b \in \mathcal{U} \}$ kümeleri hem açık hem kapalıdır. $B = \mathcal{P}(\mathbb{N})$ için Stone uzayı, $\mathbb{N}$ üzerindeki ultrafiltrelerin $\beta \mathbb{N}$ uzayıdır ve Bölüm 9 bunu $\mathbb{N}$'nin bir kompaktlaştırması olarak kurar.

::: check chk:fil-ultrafilters
1. $\mathcal{U}$, $\mathbb{N}$ üzerinde esas olmayan bir ultrafiltre olsun ve $\mathbb{N}$'yi $\mathbb{R}$'nin bir alt uzayı olarak görün. $\mathcal{U}$, $\mathbb{R}$ içinde yakınsar mı? @thm:fil-compact-ultrafilters teoremindeki önermelerden hangisi $\mathbb{R}$ için sağlanmaz?
2. Ayrık topolojili bir uzayda hangi ultrafiltreler yakınsar?
3. $[0, 1]^2$'nin kompakt olduğunun ispatında, $\sqrt{2} \cdot 2^{-k} < r$ olduğunda $B(x, r)$ neden kenarı $2^{-k}$ olan seçilmiş kareyi içerir?
:::
