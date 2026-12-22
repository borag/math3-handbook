---
title: Diğer ispatlar ve seçimin bedeli
source: content/G1-topology/09-tychonoff/03-tych-choice.md
source_hash: "4aff6768"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tychonoff teoreminin birkaç ispatı vardır ve her biri seçim aksiyomunu kullanır. Bu kısım alt tabanlarla ikinci bir ispat verir, sonra hiçbir ispatın seçimden kaçınamayacağını gösterir.

## Alexander alt taban lemması

Kompaktlığı test etmek için bütün açık örtülere bakmamız gerekir. J. W. Alexander 1939'da bir alt tabanın kümeleriyle yapılan örtülerin yeterli olduğunu gösterdi [@alexander1939].

::: theorem thm:tych-alexander (Alexander alt taban lemması)
$\mathcal{S}$, $X$ uzayının topolojisinin bir alt tabanı olsun (@def:tsp-subbasis). $X$'in $\mathcal{S}$ üyeleriyle yapılan her örtüsünün sonlu bir alt örtüsü varsa $X$ kompakttır.
:::

İspat Zorn lemmasını kullanır (@thm:cho-zorn). $X$'in kompakt olmadığını varsayın. Sonlu alt örtüsü olmayan açık örtüler arasında Zorn lemması maksimal bir $\mathcal{C}$ verir. $\mathcal{C}$'nin $\mathcal{S}$ içinde kalan üyeleri $X$'i örtemez ve onların örtmediği bir nokta, $\mathcal{C}$'nin sonlu bir alt örtüsüne götürür. Ayrıntıları @exr:tych-alexander-proof alıştırması istiyor.

$X_i$ içinde açık olan $U$ kümeleri için $p_i^{-1}(U)$ kümeleri, çarpım topolojisinin bir alt tabanıdır. Bu alt tabanla lemma, @thm:tych-tychonoff için ikinci bir ispat verir.

::: proof (@thm:tych-tychonoff için ikinci ispat)
$\mathcal{C}$, $\prod_i X_i$ çarpımının alt taban kümeleriyle yapılmış bir örtüsü olsun. Her $i$ için $\mathcal{C}_i$, $p_i^{-1}(U) \in \mathcal{C}$ olacak biçimdeki açık $U \subseteq X_i$ kümelerinin ailesi olsun. Hiçbir $\mathcal{C}_i$'nin $X_i$'yi örtmediğini varsayın. O zaman her $i$ için, $\mathcal{C}_i$'nin hiçbir üyesinde olmayan bir $x_i \in X_i$ noktası seçin. $x = (x_i)$ noktası $\mathcal{C}$'nin hiçbir üyesinde yer almaz ve bu yanlıştır. Demek ki $\mathcal{C}_i$ ailelerinden biri $X_i$'yi örter. $X_i$ kompakt olduğundan $\mathcal{C}_i$'nin sonlu sayıda $U_1, \dots, U_n$ üyesi $X_i$'yi örter ve o zaman $p_i^{-1}(U_1), \dots, p_i^{-1}(U_n)$ çarpımı örter. @thm:tych-alexander gereğince çarpım kompakttır.
:::

::: lean thm:tych-alexander
:::

Burada seçim yine iki yerde devreye girer: Zorn lemmasında ve $x_i$ noktalarının seçiminde.

Üçüncü bir ispat ağları kullanır. Her ağın evrensel bir alt ağı vardır (@exr:fil-universal-subnet) ve bir uzay, ancak ve ancak içindeki her evrensel ağ yakınsıyorsa kompakttır. Bir evrensel ağın bir dönüşüm altındaki görüntüsü evrenseldir, bu yüzden her kompakt çarpana izdüşümü yakınsar. @lem:tych-projection ve @thm:fil-nets-filters teoreminin 1. maddesi gereğince evrensel ağ çarpımda yakınsar. Bu, ultrafiltrelerle yapılan ispatın ağların diliyle yazılmış hâlidir.

## Tychonoff teoremi seçim aksiyomunu gerektirir

1950'de J. L. Kelley, teoremin seçim aksiyomu olmadan ispatlanamayacağını gösterdi [@kelley1950]. ZF içinde, yani F3'ün aksiyomlarından seçim aksiyomu çıkarılınca kalan sistemde çalışıyoruz.

::: theorem thm:tych-kelley (Kelley teoremi)
Kompakt uzayların her çarpımının kompakt olduğunu varsayın. O zaman boş olmayan kümelerin her $(X_i)_{i \in I}$ ailesinin bir seçim fonksiyonu vardır.
:::

::: proof
Hiçbir $X_i$ içinde olmayan bir $\infty$ noktası sabitleyin. $Y_i = X_i \cup \{ \infty \}$ olsun ve $Y_i$'nin açık kümeleri $\emptyset$, $\{ \infty \}$ ve tümleyeni sonlu olan kümeler olsun. Bu kümeler bir topoloji oluşturur. $Y_i$ uzayı kompakttır: bir açık örtüde, $X_i$'nin bir noktasını içeren üyenin tümleyeni sonludur ve sonlu sayıda üye daha onu örter. $X_i$ kümesi kapalıdır, çünkü tümleyeni $\{ \infty \}$ açıktır.

$Y = \prod_i Y_i$ çarpımı, bütün koordinatları $\infty$ olan noktayı içerdiği için hiçbir seçim olmadan boş değildir. Varsayıma göre $Y$ kompakttır. $F_i = p_i^{-1}(X_i)$ kümeleri $Y$ içinde kapalıdır. Bunların sonlu kesişim özelliği vardır: $i_1, \dots, i_n$ indisleri için $k = 1, \dots, n$ olmak üzere $x_k \in X_{i_k}$ seçin; bunun için yalnızca sonlu sayıda seçim gerekir. $i_k$ koordinatı $x_k$, diğer koordinatları $\infty$ olan nokta $F_{i_1} \cap \dots \cap F_{i_n}$ içinde yer alır. @thm:tcpt-fip gereğince bütün $F_i$ kümelerinin kesişimi boş değildir. Bu kesişimdeki bir $y$ noktasının her $i$ için $y_i \in X_i$ koordinatı vardır, dolayısıyla $i \mapsto y_i$ bir seçim fonksiyonudur.
:::

@fig:tych-kelley içindeki resim ispattaki uzayları gösteriyor. Her kapalı $F_i$ kümesi, $i$ koordinatı gerçek bir seçim olan noktaları içerir ve bunların kesişimi seçim fonksiyonlarını içerir.

::: figure fig:tych-kelley {fig=g1-tych-kelley width=0.85}
Dört indis için Kelley'nin $Y_i = X_i \cup \{ \infty \}$ uzayları; her $X_i$ kümesi kendi satırında. Kesikli yol $X_1$ ve $X_2$'den birer nokta alır, diğer satırlarda $\infty$ noktasını alır: $F_1 \cap F_2$ içinde yer alır. Düz yol her $X_i$'den bir nokta alır: bütün $F_i$ kümelerinde yer alır ve bir seçim fonksiyonudur.
:::

$Y_i$ uzayları Hausdorff değildir, çünkü $X_i$ sonsuz olduğunda, $X_i$'nin bir noktasını içeren herhangi iki açık küme kesişir. Bu bir rastlantı değildir. Tychonoff teoreminin kompakt Hausdorff uzayları için olan hâli ZF içinde ultrafiltre lemmasına denktir ve ultrafiltre lemması seçim aksiyomunu gerektirmez. Bu iki olguyu ispatsız veriyoruz. Tablo, bu bölümdeki her ifadenin bedelini gösteriyor.

| İfade | ZF içinde gereken ilke |
| --- | --- |
| Kompakt uzayların sonlu çarpımları kompakttır | yok |
| Kompakt Hausdorff uzaylarının çarpımları kompakttır | ultrafiltre lemması; ifade ona denktir |
| Kompakt uzayların çarpımları kompakttır | seçim aksiyomu; ifade ona denktir |
| $\{ 0, 1 \}^J$ gibi sonlu ayrık uzayların çarpımları kompakttır | ultrafiltre lemması |

::: check chk:tych-choice
1. İkinci ispatta $x_i$ noktaları nerede seçiliyor ve bir seçim neden gerekiyor?
2. Kelley'nin ispatında $x_k$ noktalarının seçimleri neden seçim aksiyomu gerektirmiyor?
3. Kelley'nin $Y_i$ uzayının kapalı kümelerinin $\emptyset$, $Y_i$, $X_i$ ve sonlu kümeler olduğunu gösterin; böylece $Y_i$'nin her noktası kapalı olur.
:::
