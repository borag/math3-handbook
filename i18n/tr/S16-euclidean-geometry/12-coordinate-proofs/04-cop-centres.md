---
title: Bir üçgenin merkezleri
source: content/S16-euclidean-geometry/12-coordinate-proofs/04-cop-centres.md
source_hash: "e588aae1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, Bölüm 9'un temel sonuçlarını koordinatlarla yeniden ispatlar ve o bölümün adlarını kullanır: kenarortay, ağırlık merkezi, çevrel çemberin merkezi, yükseklik, diklik merkezi ve Euler doğrusu. İspatlar yalnızca Bölüm 1 ile 7 arasını ve bu kısımdan önceki kısımları kullanır. Bölüm 7'den buraya gelen bir okurun yalnızca @def:ctr-median, @def:ctr-centroid ve @def:ctr-altitude tanımlarına ve çevrel çemberin merkezinin üç köşeye eşit uzaklıktaki nokta olduğu bilgisine (@thm:ctr-circumcentre) ihtiyacı vardır.

## Ağırlık merkezi köşelerin ortalamasıdır

::: theorem thm:cop-centroid (Koordinatlarla ağırlık merkezi)
Bir $ABC$ üçgeninin üç kenarortayı şu noktada kesişir:
$$ G = \left( \frac{x_A + x_B + x_C}{3},\ \frac{y_A + y_B + y_C}{3} \right) , $$ {#eq:cop-centroid}
ve $G$, her kenarortayı köşeden başlayarak $2 : 1$ oranında böler.
:::

::: proof
$D$, $BC$'nin orta noktası olsun; @cor:cop-midpoint gereğince $D = \left( \frac{x_B + x_C}{2}, \frac{y_B + y_C}{2} \right)$ olur. $m = 2$ ve $n = 1$ ile @eq:cop-section bölen nokta formülüne göre, $AD$ kenarortayını $A$'dan başlayarak $2 : 1$ oranında bölen noktanın $x$ koordinatı şudur:
$$ \frac{1 \cdot x_A + 2 \cdot \frac{x_B + x_C}{2}}{3} = \frac{x_A + x_B + x_C}{3} , $$
aynı yolla $y$ koordinatı da $\frac{y_A + y_B + y_C}{3}$ bulunur. Demek ki bu nokta $G$'dir.

$G$'nin formülü, köşelerin adlarını değiştirdiğimizde değişmez. Bu yüzden $B$'den ve $C$'den çıkan kenarortaylar için aynı hesap aynı $G$ noktasını verir. Böylece $G$ üç kenarortayın üzerindedir ve her birini $2 : 1$ oranında böler.
:::

Bu, @thm:ctr-centroid teoremini yeniden ispatlar. Bölüm 9'daki ispat orta taban teoremini ve iki benzer üçgeni gerektiriyordu. Burada iş, bölen nokta formülünü bir kez kullanmaktan ve adlar üzerine bir gözlemden ibarettir.

::: example ex:cop-centroid (Sayılarla bir ağırlık merkezi)
Köşeleri $(1, 2)$, $(7, 0)$ ve $(4, 7)$ olan üçgenin ağırlık merkezi $\left( \frac{1 + 7 + 4}{3}, \frac{2 + 0 + 7}{3} \right) = (4, 3)$ noktasıdır.
:::

## Dik üçgenin çevrel çemberinin merkezi

::: example ex:cop-right-circumcentre (Hipotenüsün orta noktası)
$ABC$ üçgeninin $C$ köşesinde dik açısı olsun. @prop:ctr-right-triangle önermesini yeniden ispatlıyoruz: $AB$ hipotenüsünün orta noktası $M$, $A$, $B$ ve $C$'ye eşit uzaklıktadır.

$C$'yi orijine, $x$ eksenini $CB$ boyunca, $y$ eksenini $CA$ boyunca koyun. Bu mümkündür, çünkü $CA \perp CB$'dir. O zaman $a, b > 0$ olmak üzere $C = (0, 0)$, $B = (2a, 0)$ ve $A = (0, 2b)$ olur. Dik açı bir koşul olduğundan bir dik üçgen için iki harf yeter. Orta nokta $M = (a, b)$'dir ve @eq:cop-distance gereğince şunlar bulunur:
$$ MC^2 = a^2 + b^2 , \qquad MB^2 = (a - 2a)^2 + b^2 = a^2 + b^2 , \qquad MA^2 = a^2 + (b - 2b)^2 = a^2 + b^2 . $$
:::

## Diklik merkezi, çevrel çemberin merkezi ve Euler doğrusu

Sonraki ispatlarda $BC$ kenarını $x$ eksenine, $A$'dan inen yüksekliği $y$ eksenine koyarız. O zaman köşeler şunlardır:
$$ A = (0, a) , \qquad B = (b, 0) , \qquad C = (c, 0) , $$
burada $a \ne 0$ ve $b \ne c$'dir (@fig:cop-centres). Genel bir üçgenin gerektirdiği gibi üç harf vardır (@pit:cop-special-position). $b$ ve $c$ sayıları pozitif, negatif ya da sıfır olabilir, ama ikisi birden sıfır olamaz. $b$ ile $c$ aynı işaretliyse yüksekliğin ayağı olan $(0, 0)$ noktası $BC$ kenarının dışında kalır ve $B$ ya da $C$ köşesindeki açı geniş açıdır. $b = 0$ ya da $c = 0$ ise üçgenin $B$ ya da $C$ köşesinde dik açısı vardır.

::: figure fig:cop-centres {fig=s16-cop-centres width=0.85}
$A = (0, a)$, $B = (b, 0)$, $C = (c, 0)$ yerleştirmesi; çevrel çemberin merkezi $O$, ağırlık merkezi $G$ ve diklik merkezi $H$. (a) $a = 4$, $b = -2$, $c = 5$ olan dar açılı bir üçgen. (b) $a = 3$, $b = 1$, $c = 5$ olan ve $B$ köşesinde geniş açısı bulunan bir üçgen; $H$ ve $O$ noktaları üçgenin dışındadır.
:::

::: theorem thm:cop-orthocentre (Koordinatlarla diklik merkezi)
Yukarıdaki yerleştirmede $ABC$ üçgeninin üç yüksekliği şu noktada kesişir:
$$ H = \left( 0,\ -\frac{bc}{a} \right) . $$
:::

::: proof
$A$'dan inen yükseklik, $A$'dan geçen ve $BC$'ye dik olan doğrudur. $BC$ doğrusu $x$ eksenidir, bu yüzden bu yükseklik $y$ eksenidir, yani $x = 0$ doğrusudur.

$B$'den inen yükseklik, $B$'den geçen ve $AC$'ye dik olan doğrudur. $c \ne 0$ ise $AC$ doğrusunun eğimi $\frac{0 - a}{c - 0} = -\frac{a}{c}$'dir ve @thm:cop-perpendicular gereğince yüksekliğin eğimi $\frac{c}{a}$ olur. Yüksekliğin denklemi şudur:
$$ y = \frac{c}{a}\,(x - b) . $$
$c = 0$ ise $AC$ doğrusu $y$ eksenidir ve $B$'den inen yükseklik $x$ eksenidir, yani $y = 0$ doğrusudur. Bu, aynı denklemde $c = 0$ almakla elde edilen denklemdir. Böylece her durumda $B$'den inen yükseklik $x = 0$ doğrusunu $y = -\frac{bc}{a}$ noktasında keser.

Aynı yolla, $b$ ile $c$'nin yerleri değiştirilerek, $C$'den inen yükseklik $y = \frac{b}{a}(x - c)$ doğrusudur ve $x = 0$ doğrusunu $y = -\frac{cb}{a}$ noktasında keser. Bu, aynı noktadır. Demek ki üç yüksekliğin üçü de $H = \left( 0, -\frac{bc}{a} \right)$ noktasından geçer.
:::

::: theorem thm:cop-circumcentre (Koordinatlarla çevrel çemberin merkezi)
Yukarıdaki yerleştirmede $A$, $B$ ve $C$'ye eşit uzaklıktaki nokta şudur:
$$ O = \left( \frac{b + c}{2},\ \frac{a^2 + bc}{2a} \right) . $$
:::

::: proof
$O = (p, q)$, $OB = OC$ olan bir nokta olsun. @eq:cop-distance gereğince $(p - b)^2 + q^2 = (p - c)^2 + q^2$ olur. Buradan $-2bp + b^2 = -2cp + c^2$, yani $2(c - b)\,p = c^2 - b^2$ bulunur. $b \ne c$ olduğundan $p = \frac{b + c}{2}$'dir.

Şimdi $OA = OB$ koşulunu ekleyelim:
$$ p^2 + (q - a)^2 = (p - b)^2 + q^2 , $$
buradan $-2aq + a^2 = -2bp + b^2 = -b(b + c) + b^2 = -bc$ olur. $a \ne 0$ olduğundan $q = \frac{a^2 + bc}{2a}$'dır. Demek ki $A$, $B$ ve $C$'ye eşit uzaklıkta tek bir nokta vardır ve bu nokta $O$'dur.
:::

::: theorem thm:cop-euler-line (Koordinatlarla Euler doğrusu)
$O$, $G$ ve $H$ bir üçgenin sırasıyla çevrel çemberinin merkezi, ağırlık merkezi ve diklik merkezi olsun. $H \ne O$ ise $G$, bir doğru üzerinde $H$ ile $O$ arasındadır ve $GH = 2\,OG$'dir. $H = O$ ise $G = H = O$'dur.
:::

::: proof
Yukarıdaki yerleşimi kullanın. @eq:cop-centroid gereğince $G = \left( \frac{b + c}{3}, \frac{a}{3} \right)$'tür. @thm:cop-orthocentre ve @thm:cop-circumcentre teoremlerinden şunlar çıkar:
$$ x_H + 2\,x_O = 0 + (b + c) , \qquad y_H + 2\,y_O = -\frac{bc}{a} + \frac{a^2 + bc}{a} = a . $$
Böylece
$$ x_G = \frac{x_H + 2\,x_O}{3} , \qquad y_G = \frac{y_H + 2\,y_O}{3} . $$
$H \ne O$ ise $G$, $HO$ doğru parçasını $H$'den başlayarak $2 : 1$ oranında bölen noktadır ($m = 2$ ve $n = 1$ ile @eq:cop-section). @prop:cop-section gereğince $G$, $H$ ile $O$ arasındadır ve $HG = \frac23 HO$, $GO = \frac13 HO$ olur, yani $GH = 2\,OG$'dir. $H = O$ ise formüller $G = H$ verir.
:::

Bu, @thm:ctr-euler-line teoremini yeniden ispatlar. Bölüm 9'daki ispat bir çift benzer üçgen kullanıyordu ve $O$ bir kenarortay üzerindeyken ayrı bir akıl yürütme gerektiriyordu. Yukarıdaki ispatta durum ayrımı yoktur: aynı formüller dar açılı, dik ve geniş açılı üçgenler için geçerlidir.

::: remark rem:cop-equilateral (Üç merkezin tek nokta olduğu durum)
$H = O$ ne zaman olur? $\frac{b + c}{2} = 0$ olmalıdır, yani $c = -b$'dir. O zaman $\frac{b^2}{a} = \frac{a^2 - b^2}{2a}$ olur, yani $a^2 = 3b^2$'dir. Bu durumda $AB^2 = AC^2 = a^2 + b^2 = 4b^2$ ve $BC^2 = 4b^2$ olur, dolayısıyla üçgen eşkenardır. Demek ki Bölüm 9'un söylediği gibi $H = O$ yalnızca eşkenar üçgende olur.
:::

Baştaki $A = (0, 6)$, $B = (-2, 0)$, $C = (3, 0)$ üçgeninde $a = 6$, $b = -2$ ve $c = 3$'tür. Formüller $H = (0, 1)$, $O = \left( \frac12, \frac{36 - 6}{12} \right) = \left( \frac12, \frac52 \right)$ ve $G = \left( \frac13, 2 \right)$ verir; bunlar elle bulduğumuz noktalardır.

::: check chk:cop-centres
1. Köşeleri $(-2, 1)$, $(4, -3)$ ve $(1, 8)$ olan üçgenin ağırlık merkezini bulun.
2. Bu kısmın yerleşiminde $a = 2$, $b = -1$ ve $c = 4$ alın. $H$, $O$ ve $G$'yi bulun ve $G = \frac13 (H + 2O)$ eşitliğini her koordinat için ayrı ayrı kontrol edin.
3. @thm:cop-orthocentre teoreminin ispatında $A$'dan inen yükseklik için neden hiç eğim gerekmez?
:::
