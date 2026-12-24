---
title: Kaç simetri doğrusu var?
source: content/S7-shapes-area-and-volume/04-folding-and-turning/02-symm-how-many.md
source_hash: "68cf03db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı şekillerin simetri doğrusu yoktur, bazılarının bir tane vardır, bazılarının ise çok sayıda vardır. Bu kısımda bildiğiniz şekillerin simetri doğrularını sayacaksınız.

## Dikdörtgenler, kareler ve üçgenler

Kâğıttan bir [[rectangle|dikdörtgen]] kesin ve katlayın. İki kısa kenarı üst üste getiren kat yeri, bir simetri doğrusudur. İki uzun kenarı üst üste getiren kat yeri ise ikinci bir simetri doğrusudur. @fig:symm-shapes-lines bu iki doğruyu ve dört başka şeklin simetri doğrularını gösteriyor.

::: figure fig:symm-shapes-lines {fig=s7-symm-shapes-lines width=1.0}
Bir dikdörtgenin, bir [[square|karenin]], bir eşkenar üçgenin, bir ikizkenar üçgenin ve bir çeşitkenar üçgenin simetri doğruları.
:::

Karenin hem dikdörtgenin iki doğrusu hem de iki doğrusu daha vardır: köşeden köşeye giden kat yerleri. Bir eşkenar üçgenin üç doğrusu vardır. Her biri bir köşeden karşısındaki kenarın ortasına gider. Bir ikizkenar üçgenin yalnız bir doğrusu vardır, iki eşit kenarının arasındadır. Bir çeşitkenar üçgenin simetri doğrusu yoktur. Üç kenarının üç ayrı uzunluğu vardır, bu yüzden hiçbir katlama bir kenarı aynı uzunlukta bir kenarın üzerine getiremez.

::: pitfall pit:symm-diagonal (Bir dikdörtgenin köşegeni)
Canan şöyle diyor: “Köşeden köşeye giden doğru dikdörtgeni aynı büyüklükte iki üçgene ayırır. O hâlde bu bir simetri doğrusudur.” Dikdörtgeni bu doğru boyunca katlayın ve @fig:symm-rect-diagonal içindeki resme bakın. B köşesi dikdörtgenin dışında kalan $B'$ noktasına düşer. İki üçgenin büyüklüğü ve biçimi aynıdır ama katlama birini ötekinin üzerine getirmez. Demek ki bu doğru bir simetri doğrusu değildir. Kare olmayan bir dikdörtgenin yalnızca iki simetri doğrusu vardır.
:::

::: figure fig:symm-rect-diagonal {fig=s7-symm-rect-diagonal width=0.45}
ABCD dikdörtgenini AC boyunca katlayın. B köşesi DC kenarının üstünde kalan $B'$ noktasına düşer, bu yüzden yarılar çakışmaz.
:::

Bunu görmenin ikinci bir yolu var. @prop:symm-point-image gereğince, B ile görüntüsünü birleştiren doğru parçası kat yerine diktir. B köşesi D köşesine düşseydi, BD doğru parçası AC'ye dik olmak zorunda kalırdı. Kare olmayan bir dikdörtgende BD, AC'ye dik değildir, bu yüzden B köşesi D köşesine düşemez.

## Düzgün çokgenler

Bölüm 3'te düzgün çokgenlerle tanıştınız. Bütün kenarlarının uzunluğu aynıdır ve bütün açıları aynı büyüklüktedir. @fig:symm-regular içindeki resme bakın. Düzgün beşgenin 5 simetri doğrusu vardır. Düzgün altıgenin 6, 4 kenarlı düzgün bir çokgen olan karenin 4, eşkenar üçgenin 3 simetri doğrusu vardır. Bir kural var mı?

::: figure fig:symm-regular {fig=s7-symm-regular width=1.0}
(a) Düzgün bir beşgen: 5 doğru. (b) Düzgün bir altıgen: 6 doğru. (c) Bir [[circle|daire]]: merkezden geçen her doğru bir simetri doğrusudur.
:::

::: proposition prop:symm-regular (Düzgün çokgenin doğruları)
$n$ kenarlı bir düzgün çokgenin tam olarak $n$ simetri doğrusu vardır.
:::

::: proof (Neden işe yarar)
Önce $n$ doğru buluruz. $n$ tek sayı ise, beşgende olduğu gibi, her doğru bir köşeden karşısındaki kenarın ortasına gider. $n$ köşe olduğu için $n$ doğru vardır. $n$ çift sayı ise, altıgende olduğu gibi, doğruların yarısı iki karşılıklı köşeyi, yarısı da iki karşılıklı kenarın ortalarını birleştirir. Bu da $n \div 2 + n \div 2 = n$ doğru eder.

Şimdi daha fazlasının olmadığını gösteririz. Bir köşe seçin ve ona A deyin. Şekli kendisiyle çakıştıran bir katlama her köşeyi bir köşenin üzerine getirir. Yani A köşesini $n$ köşeden birinin üzerine getirir. A köşesi başka bir B köşesine düşerse, kat yeri, @prop:symm-point-image gereğince AB'nin ortasından geçen ve AB'ye dik olan doğrudur. A köşesi yerinde kalırsa, iki komşusu yer değiştirir. İkisi de yerinde kalamaz, çünkü o zaman kat yeri bir kenar boyunca olurdu ve şeklin tamamı kat yerinin bir yanında kalırdı. Bu durumda kat yeri, komşuları birleştiren doğru parçasının ortasından geçen ve ona dik olan doğrudur. Her iki durumda da A köşesinin düşebileceği her köşe en çok bir kat yeri verir. $n$ köşe olduğu için en çok $n$ kat yeri vardır.
:::

Daire bir çokgen değildir, çünkü kenarı ve köşesi yoktur. Ama onu çevreleyen çemberin her noktası merkeze aynı uzaklıktadır. Kâğıttan bir daireyi, iki yarısı tam üst üste gelecek biçimde ikiye katlayın. Kat yeri her zaman merkezden geçer ve her zaman bir simetri doğrusudur. Demek ki bir dairenin sayabileceğimizden fazla simetri doğrusu vardır.

## Harfler

Bazı büyük harfler, basit bir biçimde yazdığımızda simetriktir. @fig:symm-letters içinde A, T ve M harflerinin yukarıdan aşağıya giden bir simetri doğrusu vardır. E harfinin yatay bir simetri doğrusu vardır. H ve X harflerinde ikisi de vardır. N, Z ve F harflerinin simetri doğrusu yoktur.

::: figure fig:symm-letters {fig=s7-symm-letters width=1.0}
Büyük harfler ve simetri doğruları. N, Z ve F harflerinin simetri doğrusu yoktur.
:::

::: example ex:symm-words (Simetri doğrusu olan sözcükler)
ATA sözcüğünün, T harfinin ortasından geçen düşey bir simetri doğrusu vardır. Sol yarıdaki her harfin görüntüsü sağ yarıdadır. KEK sözcüğünün yatay bir simetri doğrusu vardır, çünkü K ve E harflerinin her birinin yatay bir simetri doğrusu vardır. Simetri doğrusu olan başka sözcükler bulmaya çalışın.
:::

::: check chk:symm-count
1. Düzgün bir sekizgenin kaç simetri doğrusu vardır? Nerede olduklarını anlatın.
2. Kare olmayan bir eşkenar dörtgenin iki simetri doğrusu vardır. Bunlar nerededir?
3. Adınızın hangi harflerinin simetri doğrusu var? Onları çizin.
:::
