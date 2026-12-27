---
title: İspat
source: content/S12-geometry-and-transformations/02-triangle-angle-sum/02-asum-proof.md
source_hash: "dcce893c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda üçgenin iç açıları toplamını her üçgen için, her adımın bir gerekçesiyle ispatlıyoruz. Sonra ondan beş kısa sonuç çıkarıyoruz.

## Üçgenin iç açıları toplamı

$ABC$ üçgeninin üç açısı vardır: $A$ köşesinde $\angle CAB$, $B$ köşesinde $\angle ABC$ ve $C$ köşesinde $\angle BCA$. Şekilde bir köşede başka açı yoksa bu açılara $\angle A$, $\angle B$ ve $\angle C$ deriz.

::: definition def:asum-angle-sum (Üçgenin iç açıları toplamı)
Bir üçgenin üç açısının ölçülerinin toplamına **üçgenin iç açıları toplamı** denir.
:::

::: theorem thm:asum-triangle-sum (Üçgenin iç açıları toplamı)
Her $ABC$ üçgeninde,
$$\angle A + \angle B + \angle C = 180^\circ.$$
:::

::: proof
@fig:asum-proof içindeki gibi üçgenin açıları $A$'da $a$, $B$'de $b$ ve $C$'de $c$ olsun. $C$ noktası $AB$ doğrusu üzerinde değildir. Bu yüzden @thm:apl-one-parallel gereği $C$'den geçen ve $AB$'ye paralel olan tam olarak bir $l$ doğrusu vardır. $l$ üzerinde $C$'nin $A$ tarafında kalan bir $D$ noktası ve $C$'nin $B$ tarafında kalan bir $E$ noktası seçin.

$AC$ doğrusu, paralel $l$ ve $AB$ doğrularının bir kesenidir. $\angle DCA$ ve $\angle CAB$ açıları paralel doğruların arasında, $AC$'nin farklı taraflarında bulunur. Yani bunlar iç ters açılardır ve @thm:apl-alternate gereği $\angle DCA = a$ olur.

Aynı biçimde $BC$, $l$ ve $AB$ doğrularının bir kesenidir ve $\angle ECB$ ile $\angle CBA$ açıları iç ters açılardır. Yani $\angle ECB = b$ olur.

$C$'de $\angle DCA$, $\angle ACB$ ve $\angle BCE$ açıları $l$ doğrusu üzerinde yan yana durur ve birlikte $\angle DCE$ doğru açısını doldurur. Bu yüzden @prop:prot-on-a-line gereği
$$a + c + b = 180^\circ.$$
Bu üçgenin hiçbir ölçüsünü kullanmadık, bu yüzden ispat her üçgen için geçerlidir.
:::

::: figure fig:asum-proof {fig=s12-asum-proof width=0.65}
$C$'den geçen $l$ doğrusu $AB$'ye paraleldir. $A$'daki $a$ açısı, $C$'deki $a$ açısının iç ters açısıdır. $B$'deki $b$ açısı da $C$'deki $b$ açısının iç ters açısıdır. $C$'de $a$, $c$ ve $b$ açıları bir doğru açıyı doldurur.
:::

$l$ doğrusu üçgenin bir parçası değildir. İspatın işlemesi için onu çizdik. Bu, @ex:apl-zigzag içindeki $k$ doğrusu gibi bir yardımcı doğrudur. Geometrideki birçok ispat iyi bir yardımcı doğruyla başlar.

İspatın nelerden yararlandığına bakın: bir noktadan geçen paralel, eşit iç ters açılar ve bir doğru üzerindeki açılar. İlk ikisi Bölüm 1'de paralel doğruların temel bilgisinden ispatlandı. Doğru üzerindeki açıları S7'den biliyorsunuz. Demek ki üçgenin iç açıları toplamı bu temel bilgiye dayanır. Bu yüzden hiçbir doğrunun paralel olmadığı bir top üzerinde geçerli değildir.

## İç açılar toplamından beş sonuç

Bir teoremden birkaç satırda çıkan önermeye sonuç denir.

::: corollary cor:asum-third-angle (Üçüncü açı)
Bir üçgenin iki açısı $x$ ve $y$ ise üçüncü açı $180^\circ - x - y$ olur. Yani bir üçgenin iki açısı ikinci bir üçgenin iki açısına eşitse üçüncü açılar da eşittir.
:::

::: proof
Üç açının toplamı $180^\circ$ olduğu için üçüncü açı $180^\circ - x - y$ olur. Bu sayı iki üçgende de aynıdır.
:::

Bölüm 6, ikinci cümleyi aynı biçimli üçgenler için kullanır.

::: corollary cor:asum-right-triangle (Dik üçgenin açıları)
Bir dik üçgende dik açı olmayan iki açı dar açıdır ve tümler açılardır.
:::

::: proof
Diğer iki açının toplamı $180^\circ - 90^\circ = 90^\circ$ olur. Yani bunlar [[complementary-angles|tümler]] açılardır ve her biri $90^\circ$'den küçüktür.
:::

::: corollary cor:asum-one-large (En çok bir büyük açı)
Bir üçgende dik açı ya da geniş açı olan açı en çok bir tanedir. Diğer iki açı dar açıdır.
:::

::: proof
Bir üçgenin iki açısının her birinin $90^\circ$ ya da daha büyük olduğunu varsayın. Bu ikisinin toplamı $180^\circ$ ya da daha büyük olur. O zaman üçüncü açı $0^\circ$ ya da daha küçük olur ve bir üçgenin böyle bir açısı yoktur. Demek ki $90^\circ$ ya da daha büyük olan açı en çok bir tanedir, diğer ikisi $90^\circ$'den küçüktür.
:::

::: corollary cor:asum-sixty (Üç eşit açı)
Bir üçgenin üç açısı eşitse her biri $60^\circ$ olur. Özellikle bir eşkenar üçgenin her açısı $60^\circ$'dir.
:::

::: proof
Eşit üç $x$ açısının toplamı $3x = 180^\circ$ olur, yani $x = 60^\circ$. S7'de bir ikizkenar üçgenin katlanması, taban açılarının eşit olduğunu gösterdi (@prop:shp-iso-base). Bir eşkenar üçgen iki türlü ikizkenardır, bu yüzden üç açısı eşittir.
:::

S7'deki katlama bir resimdir, ispat değildir. Bölüm 5, bir ikizkenar üçgenin taban açılarının eşit olduğunu eş üçgenlerle ispatlar (@thm:cng-base-angles). Bundan sonra @cor:asum-sixty sonucunun ikinci cümlesi yalnızca ispatlara dayanır.

::: corollary cor:asum-one-perpendicular (Bir noktadan tek dikme)
$l$ bir doğru ve $P$, $l$ üzerinde olmayan bir nokta olsun. O zaman $P$'den geçen ve $l$'ye dik olan yalnızca bir doğru vardır.
:::

::: proof
@fig:asum-one-perp içindeki gibi, $P$'den geçen iki farklı doğrunun $l$'ye dik olduğunu ve $l$'yi $A$ ile $B$'de kestiğini varsayın. O zaman $A$ ve $B$ farklı noktalardır, çünkü iki doğru yalnızca $P$'de kesişir ve $P$, $l$ üzerinde değildir. Yani $PAB$, $A$'da bir dik açısı ve $B$'de bir dik açısı olan bir üçgendir. Bu, @cor:asum-one-large gereği mümkün değildir. Demek ki yalnızca bir dik doğru vardır.
:::

::: figure fig:asum-one-perp {fig=s12-asum-one-perp width=0.5}
$P$'den geçen iki doğru $l$'ye dik olsaydı $PAB$ üçgeninin iki dik açısı olurdu. Şekil, olamayacak bir durumu gösteriyor.
:::

Bölüm 1, aynı bilgiyi @prop:apl-one-perpendicular-through içinde paralel doğrularla ispatladı. Yeni ispat daha kısadır ama daha temel değildir: iç açılar toplamı da paralel doğruların temel bilgisine dayanır.

## Denklemlerden açılar

::: example ex:asum-equations (Bir üçgendeki bilinmeyen açılar)
Her üçgenin açılarını bulun.

(a) Açılar $x$, $2x$ ve $3x$'tir. @thm:asum-triangle-sum gereği $x + 2x + 3x = 180$, yani $6x = 180$ ve $x = 30$. Açılar $30^\circ$, $60^\circ$ ve $90^\circ$'dir. Bu, geometri takımındaki gönyelerden birinin biçimidir.

(b) Açılar $(x + 10)^\circ$, $(2x - 5)^\circ$ ve $(x + 15)^\circ$'dir. O zaman $(x + 10) + (2x - 5) + (x + 15) = 180$, yani $4x + 20 = 180$, $4x = 160$ ve $x = 40$. Açılar $50^\circ$, $75^\circ$ ve $55^\circ$'dir. Kontrol: $50 + 75 + 55 = 180$.

(c) Bir ikizkenar üçgenin eşit kenarları arasındaki açı $40^\circ$'dir. İki taban açısı eşittir, bunlara $y$ deyin. O zaman $40 + 2y = 180$, yani $2y = 140$ ve $y = 70$. Taban açıları $70^\circ$'dir.
:::

::: pitfall pit:asum-big-triangle (Daha büyük üçgenin açıları daha büyük değildir)
Kim şöyle diyor: “Benim üçgenimin kenarları Eren'in üçgeninin kenarlarının iki katı uzunlukta, o hâlde açılarının toplamı $360^\circ$ eder.” @thm:asum-triangle-sum için verilen ispat hiçbir uzunluk kullanmadı. Büyük bir üçgenin de küçük bir üçgenin de iç açıları toplamı $180^\circ$'dir. Bir üçgenin kenarları iki katına çıkınca açıları aynı kalır.
:::

::: check chk:asum-proof
1. Bir üçgenin iki açısı $38^\circ$ ve $97^\circ$. Üçüncü açıyı bulun.
2. Bir üçgenin açıları $91^\circ$, $90^\circ$ ve $-1^\circ$ olabilir mi? Hangi sonuç bunu hemen söyler?
3. Bir dik üçgenin bir dar açısı $27^\circ$. Diğerini bulun.
4. Bir üçgenin açıları $(3x)^\circ$, $(x + 20)^\circ$ ve $(2x - 20)^\circ$. $x$'i ve üç açıyı bulun.
5. @thm:asum-triangle-sum ispatında, $BC$ kesenine göre hangi açılar iç terstir?
:::
