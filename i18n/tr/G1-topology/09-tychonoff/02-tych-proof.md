---
title: Ultrafiltrelerle bir ispat
source: content/G1-topology/09-tychonoff/02-tych-proof.md
source_hash: "3b74cb97"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İspat, kompaktlığı ultrafiltrelerle sınar (@thm:fil-compact-ultrafilters): bir uzay, ancak ve ancak üzerindeki her ultrafiltre yakınsıyorsa kompakttır. Bir çarpım için bir olgu daha gerekir: çarpımdaki yakınsama, her koordinattaki yakınsamadır. İzdüşümler için $p_i \colon \prod_j X_j \to X_i$ yazın. $p_i(\mathcal{F})$ ise @eq:fil-image-filter ile verilen görüntü filtresidir.

::: lemma lem:tych-projection (Çarpımda yakınsama)
$\prod_i X_i$ üzerindeki bir $\mathcal{F}$ filtresi, ancak ve ancak her $i$ için $p_i(\mathcal{F}) \to x_i$ ise $x$'e yakınsar.
:::

::: proof
Her $p_i$ süreklidir, bu yüzden $\mathcal{F} \to x$ ise @thm:fil-closure-filters teoreminin 2. maddesi gereğince $p_i(\mathcal{F}) \to x_i$ olur. Karşıt yön için $N$, $x$'in bir komşuluğu olsun. $N$, $x$'i içeren bir $B = \prod_i U_i$ temel açık kümesini içerir. Burada $\{ i_1, \dots, i_n \}$ sonlu kümesinin dışındaki $i$ için $U_i = X_i$ olur. Her $U_{i_k}$, $x_{i_k}$'nin bir komşuluğudur, bu yüzden $p_{i_k}(\mathcal{F})$ içindedir ve $p_{i_k}^{-1}(U_{i_k}) \in \mathcal{F}$ olur. Bu $n$ kümenin kesişimi $B$'dir, dolayısıyla $B \in \mathcal{F}$ ve sonra $N \in \mathcal{F}$ olur. Böylece $\mathcal{F} \to x$ olur.
:::

::: lean lem:tych-projection
:::

Temel açık kümelerin yalnızca sonlu sayıda koordinatı kısıtlaması ispatın can alıcı noktasıdır: bir filtre sonlu kesişimler altında kapalıdır, sonsuz kesişimler altında değil. Kutu topolojisinde lemma geçersizdir, teorem de geçersizdir (@prop:tych-box).

## İspat

::: proof (@thm:tych-tychonoff ispatı)
Her $X_i$ kompakt olmak üzere $X = \prod_i X_i$ olsun ve $\mathcal{U}$, $X$ üzerinde bir ultrafiltre olsun. Her $i$ için $p_i(\mathcal{U})$ görüntüsü, @prop:fil-image-ultrafilter gereğince $X_i$ üzerinde bir ultrafiltredir. $X_i$ uzayı kompakttır, bu yüzden $p_i(\mathcal{U})$, @thm:fil-compact-ultrafilters gereğince yakınsar. Her $i$ için $p_i(\mathcal{U})$ ultrafiltresinin bir $x_i$ limitini seçin ve $x = (x_i)_{i \in I}$ olsun. O zaman her $i$ için $p_i(\mathcal{U}) \to x_i$ olur, dolayısıyla @lem:tych-projection gereğince $\mathcal{U} \to x$ olur. $X$ üzerindeki her ultrafiltre yakınsar, bu yüzden @thm:fil-compact-ultrafilters gereğince $X$ kompakttır.
:::

@fig:tych-projections içindeki resim ispatı üç çarpan için gösteriyor. Çarpım üzerindeki ultrafiltre, $x$ noktasına doğru küçülen birkaç kümesiyle çizilmiştir. Her izdüşüm bu kümeleri, $x_i$'ye doğru küçülen görüntü ultrafiltresinin kümelerine gönderir.

::: figure fig:tych-projections {fig=g1-tych-projections width=0.9}
Üç aralığın çarpımı üzerinde bir $\mathcal{U}$ ultrafiltresi, kutularından oluşan iç içe bir dizi olarak çizilmiştir. İzdüşümler bu kutuları çarpanlar üzerinde iç içe aralık dizilerine gönderir. Bu diziler $x_1$, $x_2$ ve $x_3$ limitlerine yaklaşır. $x = (x_1, x_2, x_3)$ noktası $\mathcal{U}$'nun limitidir.
:::

## Seçimin girdiği yer

İspat, @fig:tych-proof-map içindeki resimde işaretlendiği gibi, seçim aksiyomunu iki yerde kullanır.

1. @thm:fil-compact-ultrafilters testi: her ultrafiltrenin yakınsadığı bir uzay kompakttır. Bunun ispatı, bir filtreyi ultrafiltre lemması (@thm:club-ultrafilter-exists) ile bir ultrafiltreye genişletir. Bu lemmayı F3 Zorn lemması ile ispatlamıştı.
2. $x_i$ limitlerinin seçimi. Kompakt bir uzayın Hausdorff olması gerekmez, bu yüzden $p_i(\mathcal{U})$'nun birçok limiti olabilir ve ispat çarpanların her birinde aynı anda bir limit seçer. Bu, boş olmayan kümelerden oluşan bir aile için bir seçim fonksiyonudur.

::: figure fig:tych-proof-map {fig=g1-tych-proof-map width=0.95}
Tychonoff teoreminin ispatının adımları. Renkli iki adım seçim aksiyomunu kullanır: kompaktlık testindeki ultrafiltre lemması ve her çarpanda bir limit seçilmesi. Çarpanlar Hausdorff olduğunda limitler tektir ve ikinci adım seçime ihtiyaç duymaz.
:::

Her $X_i$ bir Hausdorff uzayı olduğunda, @thm:fil-closure-filters teoreminin 3. maddesi gereğince her $p_i(\mathcal{U})$ ultrafiltresinin tek bir limiti vardır, bu yüzden $x$ noktası seçim yapılmadan tanımlanır. O zaman çarpım da bir Hausdorff uzayıdır.

::: proposition prop:tych-hausdorff-product (Hausdorff uzaylarının çarpımları)
Hausdorff uzaylarının bir çarpımı bir Hausdorff uzayıdır.
:::

::: proof
$\prod_i X_i$ içinde $x \ne y$ olsun. O zaman bir $i$ için $x_i \ne y_i$ olur. $X_i$ içinde $x_i$'yi içeren $U$ ve $y_i$'yi içeren $V$ ayrık açık kümelerini alın. $p_i^{-1}(U)$ ve $p_i^{-1}(V)$ kümeleri açıktır, ayrıktır ve sırasıyla $x$'i ve $y$'yi içerir.
:::

::: lean prop:tych-hausdorff-product
:::

Yani kompakt Hausdorff uzayları için ispat yalnızca ultrafiltre lemmasını kullanır. Bu, seçim aksiyomundan daha zayıf bir ilkedir ve Kısım 3, teoremin bu durumunun ona denk olduğunu belirtir.

::: check chk:tych-proof
1. @lem:tych-projection ispatı, bir temel açık kümenin yalnızca sonlu sayıda koordinatı kısıtladığı olgusunu nerede kullanıyor?
2. Her $X_i$ aşikâr topolojiyle verilmiş olsun. $p_i(\mathcal{U})$'nun limitleri nelerdir ve ispat kaç farklı $x$ noktası seçebilir?
3. Her $X_i$ bir Hausdorff uzayı olduğunda ispattaki $x$ limit noktası neden tektir?
:::
