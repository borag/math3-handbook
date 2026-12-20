---
title: Ağırlık merkezi
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/04-ctr-centroid.md
source_hash: "057510a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sert kartondan bir üçgen kesin ve onu bir kurşun kalemin ucunda dengelemeye çalışın. Üçgenin dengede durduğu tek bir nokta vardır. Bu kısım o noktayı geometriyle bulur.

::: definition def:ctr-median (Üçgenin kenarortayı)
Bir üçgende bir köşeden karşı kenarın orta noktasına çizilen doğru parçasına **kenarortay** denir.
:::

$ABC$ üçgeninin üç kenarortayı vardır. Bu kısımda $D$, $E$ ve $F$ sırasıyla $BC$, $CA$ ve $AB$ kenarlarının orta noktalarıdır. Böylece kenarortaylar $AD$, $BE$ ve $CF$ olur (@fig:ctr-centroid). İngilizcede istatistikteki ortanca da “median” adını taşır, ama bu başka bir kavramdır.

::: theorem thm:ctr-centroid (Kenarortaylar noktadaştır)
$ABC$ üçgeninin üç kenarortayı tek bir $G$ noktasında kesişir. Bu nokta her kenarortayı köşeden başlayarak $2 : 1$ oranında böler:
$$ AG = 2\,GD , \qquad BG = 2\,GE , \qquad CG = 2\,GF . $$
:::

::: figure fig:ctr-centroid {fig=s16-ctr-centroid width=0.57}
$AD$, $BE$ ve $CF$ kenarortayları $G$ noktasında kesişir. $FE$ orta tabanı $BC$'ye paraleldir ve onun yarısı kadar uzundur. Boyalı $GFE$ ve $GCB$ üçgenleri $1 : 2$ oranıyla benzerdir.
:::

::: proof
$E$ noktası $A$ ile $C$ arasındadır, $F$ noktası da $A$ ile $B$ arasındadır. @lem:ctr-cevians-cross gereği $BE$ ve $CF$ kenarortayları, $B$ ile $E$ arasında ve $C$ ile $F$ arasında bulunan bir $G$ noktasında kesişir.

Orta taban teoremine (@thm:pgm-midpoint) göre $FE \parallel BC$ ve $FE = \tfrac{1}{2} BC$ olur. $GFE$ ve $GCB$ üçgenlerini karşılaştıralım. $\angle FGE$ ve $\angle CGB$ açıları ters açılardır, bu yüzden eşittir (@thm:prf-vertical-angles). $\angle GFE$ ve $\angle GCB$ açıları, $FE$ ve $BC$ paralellerini kesen $CF$ doğrusunun oluşturduğu iç ters açılardır. $E$ ve $B$ noktaları $CF$ doğrusunun zıt taraflarındadır, çünkü $BE$ doğru parçası $CF$ doğrusunu $G$ noktasında keser. Bu yüzden bu açılar eşittir (@thm:pll-parallel-alternate). AA benzerlik kuralına (@thm:smr-aa) göre $\triangle GFE \sim \triangle GCB$ olur ve oran şöyledir:
$$ \frac{GE}{GB} = \frac{GF}{GC} = \frac{FE}{CB} = \frac{1}{2} . $$
Yani $BG = 2\,GE$ ve $CG = 2\,GF$ olur. Özellikle $G$, $BE$ doğru parçası üzerinde $BG = \tfrac{2}{3} BE$ koşulunu sağlayan noktadır.

Şimdi aynısını $BE$ ve $AD$ kenarortaylarıyla yapalım. Bu kenarortaylar, $BE$ doğru parçası üzerindeki bir $G'$ noktasında kesişir ve $BG' = 2\,G'E$ olur, yani $BG' = \tfrac{2}{3} BE$ bulunur. Cetvel aksiyomuna (@def:prf-axiom-ruler) göre $BE$ doğru parçasında $B$'ye uzaklığı $\tfrac{2}{3} BE$ olan tek bir nokta vardır. Böylece $G' = G$ olur, $AD$ kenarortayı $G$ noktasından geçer ve aynı gerekçe $AG = 2\,GD$ eşitliğini verir.
:::

::: definition def:ctr-centroid (Ağırlık merkezi)
Üç kenarortayın kesiştiği $G$ noktasına üçgenin ağırlık merkezi denir.
:::

İspat, $G$ noktasını her köşeden karşı kenarın orta noktasına giden yolun üçte ikisinde bulunan nokta olarak buldu. Bir kenarortay biliniyorsa bu bilgi, diğer ikisine gerek kalmadan $G$ noktasını o kenarortay üzerinde belirler.

::: remark rem:ctr-balance (Kartonun neden ağırlık merkezinde dengelendiği)
Karton üçgeni $BC$'ye paralel ince şeritlere kesin. $AD$ kenarortayı, Bölüm 6'daki temel orantı teoremine göre her şeridi orta noktasından keser (@exr:ctr-median-strips). Böylece her şerit kenarortay üzerinde dengelenir ve bütün üçgen $AD$ doğrusu üzerinde dengelenir. Aynı şekilde $BE$ ve $CF$ üzerinde de dengelenir. Dolayısıyla üçgen, üç doğrunun hepsinin üzerinde bulunduğu $G$ noktasında dengelenir. Arşimet bu gerekçeyi düzlemsel şekillerin dengesi üzerine yazdığı kitapta verdi [@heath1897]. N2'de aynı nokta, integrallerle hesaplanan kütle merkezi olarak karşımıza çıkar.
:::

::: example ex:ctr-median-numbers (Bir kenarortay üzerindeki uzunluklar)
$ABC$ üçgeninde $AD$ kenarortayının uzunluğu 12 cm'dir. O hâlde $AG = 8$ cm ve $GD = 4$ cm olur. $BG = 7$ cm ise $BE$ kenarortayı $7 + 3.5 = 10.5$ cm uzunluğundadır.
:::

::: example ex:ctr-centroid-coordinates (Koordinatlarla ağırlık merkezi)
$A = (0, 0)$, $B = (6, 0)$ ve $C = (0, 9)$ olsun. $BC$'nin orta noktası $D = (3, 4.5)$ olur. $A$'dan $D$'ye giden yolun üçte ikisindeki nokta $G = (2, 3)$ olur. Koordinatları köşelerin koordinatlarının aritmetik ortalamasıdır: $\tfrac{1}{3}(0 + 6 + 0) = 2$ ve $\tfrac{1}{3}(0 + 0 + 9) = 3$. @exr:ctr-centroid-mean bunun her üçgen için geçerli olduğunu gösterir.
:::

::: check chk:ctr-centroid
1. Bir üçgenin $CF$ kenarortayı 9 cm'dir. $CG$ ve $GF$ uzunluklarını bulun.
2. @thm:ctr-centroid ispatında $FE \parallel BC$ sonucunu hangi teorem verir?
3. $BE$ ve $CF$ kenarortayları neden kesişir?
4. Bir üçgenin köşeleri $(1, 2)$, $(5, 2)$ ve $(3, 8)$ noktalarıdır. Ağırlık merkezini bulun.
:::
