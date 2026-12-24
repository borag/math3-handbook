---
title: Çokgenler
source: content/S7-shapes-area-and-volume/03-family-of-shapes/01-shp-polygons.md
source_hash: "a659e18c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir üçgenin, bir karenin ve Canan'ın uçurtmasının kenarlarının hepsi düzdür. Bu kısımda bu şekillerin ortak yanını bulacak ve her birine kenar sayısına göre bir ad vereceksiniz.

## Çokgen nedir?

**Çokgen**, kenarları denen düz [[line-segment|doğru parçalarından]] oluşan, düzlemsel ve kapalı bir şekildir. İki kenarın kesiştiği nokta çokgenin bir [[vertex-of-angle|köşesidir]]. Bir şeklin çokgen olması için şu dört koşulun dördü de sağlanmalıdır:

1. şekil düzlemseldir, sayfadaki bir çizim gibi;
2. bütün kenarları düzdür;
3. şekil kapalıdır: çevresini dolaşıp başladığınız yere dönebilirsiniz;
4. kenarları yalnızca uçlarında kesişir, her köşede iki kenar.

@fig:shp-polygon-or-not içindeki altı şekli bu dört koşulla kontrol edin.

::: figure fig:shp-polygon-or-not {fig=s7-shp-polygon-or-not width=0.8}
Altı şekil. Hangileri çokgendir?
:::

::: example ex:shp-which-polygons (Çokgen mi, değil mi?)
@fig:shp-polygon-or-not içindeki şekillere bakın. A şeklinin beş düz kenarı var ve şekil kapalı, bu yüzden bir çokgendir. B şekli kapalı değildir: iki ucu birleşmez. C şekli bir oka benzer. İçe doğru bir çentiği vardır ama yedi kenarı da düzdür, kenarları yalnızca uçlarında kesişir ve şekil kapalıdır. Bu yüzden C bir çokgendir. D şeklinin eğri bir kenarı var, bu yüzden çokgen değildir. E şekli bir üçgendir, yani çokgendir. F şeklinde iki kenar ortada birbirini keser, bu yüzden F çokgen değildir.
:::

## Kenar sayısına göre adlar

Bir çokgene kenar sayısına göre ad veririz. Üç kenarlı bir çokgen üçgendir. Dört kenarlı bir çokgen dörtgendir. Kısım 4 dörtgenler hakkındadır. Beş kenarlı bir çokgen **beşgen**dir. Altı kenarlı bir çokgen **altıgen**dir. Sekiz kenarlı bir çokgen **sekizgen**dir. @fig:shp-polygon-names her türden bir çokgen gösteriyor.

::: figure fig:shp-polygon-names {fig=s7-shp-polygon-names width=0.85}
3, 4, 5, 6 ve 8 kenarlı çokgenler. Her köşe bir noktayla işaretlenmiştir.
:::

İngilizcede bu adlar, sayılar için kullanılan eski sözcüklerden gelir: “tri” üç, “penta” beş, “hexa” altı, “octa” sekiz demektir.

::: proposition prop:shp-sides-corners (Kenarlar ve köşeler)
Bir çokgenin köşe sayısı kenar sayısına eşittir.
:::

::: proof (Neden işe yarar)
Çokgenin çevresinde yürüyün ve her köşede durun. Art arda gelen iki köşe arasında bir kenar boyunca yürürsünüz. Başladığınız yere döndüğünüzde her kenar boyunca bir kez yürümüş ve her köşede bir kez durmuş olursunuz. Yani her kenara bir köşe düşer: kenarın sonundaki köşe. İki sayı eşittir.
:::

Ad yalnızca kenar sayısını söyler. Bir altıgen uzun ya da kısa olabilir, hatta bir çentiği bile olabilir.

## Düzgün çokgenler

Bazı çokgenler özeldir, çünkü bütün parçaları aynıdır. **Düzgün çokgen**, bütün kenarları eşit ve bütün açıları eşit olan çokgendir. Kare, dört kenarlı bir düzgün çokgendir. Üç kenarı eşit olan bir üçgen, üç kenarlı bir düzgün çokgendir.

İki kenarın eşit olduğunu göstermek için üzerlerine aynı sayıda kısa çizgi çizeriz. Bu çizgiler eşitlik işaretleridir. İki açının eşit olduğunu göstermek için içlerine aynı sayıda yay çizeriz. @fig:shp-regular bu işaretleri kullanıyor.

::: figure fig:shp-regular {fig=s7-shp-regular width=0.75}
(a) Bir düzgün altıgen. (b) Kenarları eşit ama açıları birbirine eşit olmayan bir altıgen. (c) Açıları eşit ama kenarları birbirine eşit olmayan bir dikdörtgen.
:::

::: pitfall pit:shp-two-things (Düzgün çokgen için iki şey gerekir)
Eren, @fig:shp-regular içindeki (b) resminde yer alan altıgene bakıp şöyle diyor: “Bütün kenarları eşit, o hâlde düzgündür.” Ama iki açısı öbür dördünden küçüktür. Düzgün çokgenin kenarlarının eşit olması ve açılarının da eşit olması gerekir. (c) resmindeki dikdörtgende ise öbür kusur vardır: dört açısı eşittir ama kenarları eşit değildir. İki şekil de düzgün çokgen değildir.
:::

## Düzgün bir çokgenin açıları

Bölüm 2'de bir üçgenin açılarının toplamının $180^\circ$ olduğunu (@prop:prot-triangle-sum) ve dört kenarlı bir şeklin açılarının toplamının $360^\circ$ olduğunu (@prop:prot-four-sides) bulmuştunuz. Aynı fikir çentiği olmayan her çokgen için işe yarar. Bir köşeden, yanında olmayan bütün köşelere doğrular çizin. Bunlar çokgeni üçgenlere ayırır. 5 kenarlı bir çokgen 3 üçgen, 6 kenarlı bir çokgen 4 üçgen verir. Her seferinde üçgen sayısı kenar sayısından ikisi azdır. Düzgün çokgende bütün açılar eşittir, bu yüzden toplamı açı sayısına böleriz.

::: example ex:shp-regular-angles (Düzgün beşgenin açısı)
Düzgün bir beşgen 3 üçgen verir, bu yüzden açılarının toplamı $3 \times 180 = 540$ derecedir. Beş açısının her biri $540 \div 5 = 108$ derecedir. Tablo öbür düzgün çokgenleri gösteriyor.
:::

| Düzgün çokgen | Kenar | Üçgen | Açıların toplamı | Her açı |
|:--|--:|--:|--:|--:|
| üçgen | 3 | 1 | $180^\circ$ | $60^\circ$ |
| kare | 4 | 2 | $360^\circ$ | $90^\circ$ |
| beşgen | 5 | 3 | $540^\circ$ | $108^\circ$ |
| altıgen | 6 | 4 | $720^\circ$ | $120^\circ$ |
| sekizgen | 8 | 6 | $1080^\circ$ | $135^\circ$ |

Düzgün bir çokgenin kenarı ne kadar çoksa her açısı o kadar büyüktür. Ama her açı, $180^\circ$ olan doğru açıdan küçük kalır.

::: check chk:shp-polygons
1. Daire bir çokgen midir? Nedenini söyleyin.
2. Bir çokgenin 8 köşesi var. Kaç kenarı vardır ve adı nedir?
3. Bir şeklin dört kenarı eşit ve dört açısı dik. Bu şekil düzgün çokgen midir? Bilinen adı nedir?
:::
