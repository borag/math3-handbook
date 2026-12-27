---
title: Piramitler
source: content/S12-geometry-and-transformations/12-cones-and-spheres/01-cone-pyramids.md
source_hash: "e942c7c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir [[pyramid|piramidin]] çokgen biçiminde bir yüzü vardır: tabanı. Bir de tabanın düzleminin dışında bir noktası vardır: tepesi. Diğer yüzler, tabanın kenarlarını tepeye bağlayan üçgenlerdir. Bu kısımda bir piramidin hacmini bulacağız. Önce kumla tahmin edeceğiz, sonra bir küpün içinde göreceğiz, sonra da ispatlayacağız.

## Bir piramidin parçaları

Bir piramidin $h$ yüksekliği, tepeden tabanın düzlemine olan uzaklıktır ve tabana dik ölçülür. Düzlemin tepenin tam altındaki noktasına yüksekliğin ayağı denir. @fig:cone-parts içindeki (a) gibi dik bir piramitte ayak, tabanın merkezidir. (b) gibi eğik bir piramitte ayak tabanın dışında kalabilir. O zaman yükseklik hiçbir ayrıtın uzunluğu değildir.

::: figure fig:cone-parts {fig=s12-cone-parts width=0.9}
(a) Dik bir kare piramit. Kesikli çizgiyle gösterilen $h$ yüksekliği, tepeden tabanın merkezine dik olarak iner. (b) Eğik bir piramit. Yüksekliğinin ayağı tabanın dışındadır. (c) Yarıçapı $r$ ve yüksekliği $h$ olan bir koni.
:::

Bir piramit adını tabanından alır: üçgen piramit bir üçgenin üzerinde durur, kare piramit bir karenin üzerinde durur. Üçgen piramidin dört yüzü vardır ve her biri bir üçgendir. Bu yüzden her yüz taban olabilir ve karşısındaki köşe de tepe olur.

## Kumla bir deney

Kartondan yapılmış, tabanı ve yüksekliği aynı olan içi boş bir kare piramit ile içi boş bir kare prizma alın. @fig:cone-sand (a) bunu gösteriyor. Piramidi kuru kumla doldurun ve kumu prizmaya boşaltın. Prizma dolana kadar bunu yineleyin.

::: figure fig:cone-sand {fig=s12-cone-sand width=0.85}
(a) Tabanı ve yüksekliği aynı olan içi boş bir kare piramit ve içi boş bir kare prizma. (b) Dolu bir piramidin kumu, prizmayı yüksekliğinin üçte birine kadar doldurur.
:::

Bir piramit dolusu kum, (b) içindeki gibi prizmayı yüksekliğinin üçte birine kadar doldurur. Üç piramit dolusu kum prizmayı doldurur. Demek ki piramidin hacmi, prizmanın hacminin üçte biri gibi görünüyor. Bir deney ispat değildir, çünkü kumla yapılan ölçüm hiçbir zaman kesin değildir. Ama bize ispatlanacak bir tahmin verir.

## Üç piramit bir küp yapar

Ayrıtı $a$ olan bir küp ve onun bir $V$ köşesini alın. Küpün üç yüzü $V$ noktasında birleşir, diğer üç yüzü $V$'ye değmez. @fig:cone-cube-three (a) içindeki gibi $V$'yi bu üç uzak yüzün bütün köşeleriyle birleştirin. Doğrular küpü üç piramide böler.

::: figure fig:cone-cube-three {fig=s12-cone-cube-three width=1.0}
(a) Ayrıtı $a$ olan bir küp. $V$ köşesinden üç uzak yüzün köşelerine çizilen doğrular küpü üç piramide böler. (b) Yan yana konmuş üç piramit. Her birinin tepesi $V$'dir, tabanı küpün bir yüzüdür ve yüksekliği $a$'dır.
:::

Her piramidin tabanı küpün bir kare yüzüdür ve tepesi $V$'dir. Tabanın alanı $a^2$'dir. Küpün bir ayrıtı $V$'den tabana dik olarak gider, bu yüzden yükseklik $a$'dır. Küpün $V$'den geçen uzun köşegeni etrafında yapılan bir dönme her piramidi bir sonrakinin üzerine taşır. Yani üç piramit birbirinin kopyasıdır ve hacimleri eşittir. Birlikte küpü doldururlar, bu yüzden her birinin hacmi şudur:
$$\frac{1}{3}a^3 = \frac{1}{3} \times a^2 \times a.$$
Bu, kumun bize söylediği gibi, taban alanının yükseklikle çarpımının üçte biridir. Şimdi aynı kuralı her piramit için ispatlayalım.

## Bir piramidin kesitleri

Bir piramidi, @fig:cone-sections içindeki gibi, tabandan $z$ yükseklikte, tabana paralel bir düzlemle kesin. Kesit, her yan ayrıtında bir köşesi bulunan bir çokgendir. Tabana benzer ama daha küçüktür.

::: figure fig:cone-sections {fig=s12-cone-sections width=0.6}
Yüksekliği $h$ olan bir kare piramit ve onu tabana paralel olarak $z$ yüksekliğinde kesen bir düzlem. Koyu renkli kesit, tepenin $h - z$ altındadır. Tabanın daha küçük bir kopyasıdır.
:::

::: proposition prop:cone-section (Bir piramidin kesiti)
Bir piramidin taban alanı $B$, yüksekliği $h$ olsun. Tabana paralel ve $z$ yükseklikteki bir düzlem ($0 \le z \le h$), piramidi tabanın küçültülmüş bir kopyası biçiminde keser. Bu küçültmenin ölçek çarpanı şudur:
$$k = \frac{h - z}{h}.$$
Yani kesitin alanı $k^2 B$'dir.
:::

::: proof (Neden işe yarar)
Düzlem tepenin $h - z$ altındadır, taban ise $h$ altındadır. Tepeden herhangi bir yan ayrıt boyunca aşağı yürüyün. Ayrıt düzgün biçimde indiği için düzlemle, ayrıtın $\frac{h - z}{h}$ kadarını geçtikten sonra karşılaşırsınız. Yani kesitin her köşesi, tepeden tabanın bir köşesine giden yolun aynı $k$ kadarındadır. Bu, tepeden $k$ ölçek çarpanıyla yapılan bir küçültmedir ve Bölüm 6'daki @prop:simf-basic ile, bütün uzunlukları $k$ ile çarpılmış bir taban kopyası verir. S9'a göre, ölçek çarpanı $k$ olan bir kopyanın alanı $k \times k$ katıdır.
:::

Tabanda $z = 0$ ve $k = 1$ olur, yani kesit tabanın kendisidir. Tepede $z = h$ ve $k = 0$ olur, yani kesit bir noktadır. Yarı yükseklikte $k = \frac{1}{2}$ olur ve kesitin alanı tabanın alanının dörtte biridir.

Ölçek çarpanı yalnızca $z$ ve $h$'ye bağlıdır, tabanın biçimine bağlı değildir. Bu, iki piramidi karşılaştırmanın bir yolunu verir.

::: proposition prop:cone-same-volume (Eşit tabanlar, eşit yükseklikler)
Taban alanları eşit ve yükseklikleri eşit olan iki piramidin hacimleri eşittir.
:::

::: proof
İki piramidi aynı zemine oturtun. Her tabanın alanı $B$, her yükseklik $h$ olsun. @prop:cone-section ile, zemine paralel ve $z$ yüksekliğindeki bir düzlem her piramidi aynı $k = \frac{h - z}{h}$ ile, alanı $k^2 B$ olan bir biçimde keser. $h$ yüksekliğinin üstünde düzlem iki piramidi de kesmez. Yani kesitlerin alanları her yükseklikte eşittir ve Cavalieri ilkesi (@prop:cyl-cavalieri) hacimlerin eşit olduğunu söyler.
:::

İki taban farklı biçimlerde olabilir. Taban alanı ve yüksekliği aynı olan bir kare piramit ile bir üçgen piramidin hacmi aynıdır.

## Bir piramidin hacmi

::: theorem thm:cone-pyramid-volume (Bir piramidin hacmi)
Taban alanı $B$ ve yüksekliği $h$ olan bir **piramidin hacmi** şudur:
$$V = \frac{1}{3}Bh.$$
:::

::: proof
Önce taban $ABC$ üçgeni olsun. @fig:cone-prism-three (a) içindeki gibi, üzerine $h$ yüksekliğinde bir $ABCA'B'C'$ üçgen prizma kurun. Üst ucu $A'B'C'$, $ABC$'nin bir kopyasıdır ve prizmanın hacmi @thm:cyl-slanted-prism ile $Bh$'dir. Prizmayı $A'BC$ ve $A'B'C$ düzlemleri boyunca kesin. (b) içindeki gibi tabanları üçgen olan üç piramit elde edersiniz:

- $T_1 = ABCA'$, tabanı $ABC$, tepesi $A'$;
- $T_2 = BCB'A'$, tabanı $BCB'$, tepesi $A'$;
- $T_3 = CB'C'A'$, tabanı $CB'C'$, tepesi $A'$.

$T_3$'e başka bir gözle bakın: tabanı $A'B'C'$, tepesi $C$ olsun. O zaman $T_1$ ve $T_3$'ün tabanlarının alanı aynı $B$'dir, bunlar prizmanın iki ucudur. İkisinin de yüksekliği $h$'dir, bu da uçlar arasındaki uzaklıktır. Yani @prop:cone-same-volume ile $T_1$ ve $T_3$'ün hacimleri eşittir.

Şimdi $T_2$ ve $T_3$'e tepe $A'$ ile bakın. Tabanları $BCB'$ ve $CB'C'$, $BCC'B'$ yan yüzünün $B'C$ köşegeniyle kesilmiş iki yarısıdır. Yan yüz bir paralelkenardır, bu yüzden iki yarının alanları eşittir. İki taban aynı düzlemde yer alır ve tepeleri aynıdır, bu yüzden iki piramidin yüksekliği aynıdır. Yani $T_2$ ve $T_3$'ün hacimleri de eşittir.

Üç piramidin hacmi eşittir ve birlikte prizmayı doldururlar. Bu yüzden $T_1$'in hacmi $\frac{1}{3}Bh$'dir.

Şimdi taban alanı $B$ ve yüksekliği $h$ olan herhangi bir piramit alın. Taban alanı $B$ ve yüksekliği $h$ olan bir üçgen piramidin hacmi, ispatın ilk kısmına göre $\frac{1}{3}Bh$'dir. @prop:cone-same-volume ile iki piramidin hacimleri eşittir.
:::

::: figure fig:cone-prism-three {fig=s12-cone-prism-three width=1.0}
(a) $A'BC$ ve $A'B'C$ düzlemleri boyunca kesilmiş bir $ABCA'B'C'$ üçgen prizma. (b) Birbirinden ayrılmış üç piramit: $ABCA'$, $BCB'A'$ ve $CB'C'A'$. Hacimleri eşittir.
:::

Bölüm 11, @pit:cyl-only-base içinde açık bir soru bıraktı: tabanı ve yüksekliği aynı olan bir piramit ile bir kutunun hacmi farklıdır. Şimdi cevabı biliyoruz. Piramidin hacmi kutunun hacminin üçte biridir.

::: example ex:cone-giza (Büyük Piramit)
Mısır'daki Giza Büyük Piramidi yaklaşık 4500 yıl önce yapıldı. Bu bir kare piramittir. Tabanının her kenarı yaklaşık 230 m uzunluğundaydı ve yüksekliği yaklaşık 146 m idi. Hacmi yaklaşık şu kadardı:
$$V = \frac{1}{3} \times 230^2 \times 146 = \frac{1}{3} \times 52\,900 \times 146 \approx 2\,570\,000\ \text{m}^3.$$
Bu, iki buçuk milyon metreküpten fazla taş demektir.
:::

::: check chk:cone-pyramids
1. Taban kenarı 9 cm ve yüksekliği 10 cm olan bir kare piramidin hacmini bulun.
2. Hacmi $40\ \text{cm}^3$ ve taban alanı $15\ \text{cm}^2$ olan bir piramidin yüksekliğini bulun.
3. @fig:cone-sections içindeki piramidin yüksekliği 12 cm ve düzlem tabanın 9 cm üstündedir. Kesit, taban alanının kaçta kaçıdır?
:::
