---
title: Paralelkenar, üçgen ve yamuk
source: content/S16-euclidean-geometry/10-area-of-polygons/02-ara-formulas.md
source_hash: "10acac1b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, S7'nin Bölüm 7'sindeki üç formülü Aksiyom 7'den ispatlar. İspatlar yalnızca Bölüm 1 ile 5 arasını kullanır. Benzer üçgenleri, temel orantı teoremini ya da Pisagor bağıntısını kullanmaz, çünkü Bölüm 6 ve Bölüm 7'de bu bilgilerin ispatları burada ispatladığımız formülleri kullanmıştı.

## Taban ve yükseklik

$ABCD$ bir paralelkenar olsun ve $AB$ kenarını taban olarak alalım. Karşı kenar $DC$, $AB$'ye paralel bir doğru üzerindedir. @cor:pgm-parallel-segments uyarınca, $AB$ doğrusuna dik olan ve bir ucu bu iki doğrunun her birinde bulunan bütün doğru parçalarının uzunluğu aynıdır. Bu uzunluk, paralelkenarın $AB$ tabanına ait yüksekliğidir. Bu, $DC$ doğrusunun herhangi bir noktasının $AB$ doğrusuna uzaklığıdır (@def:iso-distance-to-line).

$AB$ tabanlı bir $ABC$ üçgeninde yükseklik, karşıdaki $C$ köşesinin $AB$ doğrusuna uzaklığıdır. Üçgenin $A$ ya da $B$ köşesindeki açısı geniş açıysa dikmenin ayağı $AB$ doğru parçasının dışında kalabilir. Her kenar taban olabilir, bu yüzden bir üçgenin üç yüksekliği vardır.

## Paralelkenar

::: theorem thm:ara-parallelogram (Paralelkenarın alanı)
Tabanı $b$, yüksekliği $h$ olan bir paralelkenarın alanı $bh$'dir.
:::

::: proof
$ABCD$, tabanı $AB = b$ olan paralelkenar olsun. $A$ köşesindeki açısı dik açıysa bu bir dikdörtgendir ve Aksiyom 7 (d) alanın $bh$ olduğunu verir. Değilse $A$ ve $B$ köşelerindeki açılardan biri dar açıdır ve köşeleri, @fig:ara-parallelogram içindeki gibi $A$ köşesindeki açı dar olacak şekilde adlandırırız.

$D'$ ve $C'$, $D$ ve $C$ noktalarından $AB$ doğrusuna indirilen dikmelerin ayakları olsun. $DD'$ ve $CC'$ doğru parçalarının uzunluğu $h$'dir ve ikisi de $AB$ doğrusuna dik olduğu için paraleldir (@thm:pll-alternate-parallel). Yani $D'C'CD$, $D'$ ve $C'$ köşelerinde dik açıları olan bir paralelkenardır, bu da bir dikdörtgendir ve $D'C'$ kenarı $DC = AB = b$'ye eşittir (@thm:pgm-properties). $AD'D$ ve $BC'C$ dik üçgenlerinde $AD = BC$ (@thm:pgm-properties) ve $DD' = CC' = h$ olduğundan, bu üçgenler DHK kuralı (@thm:iso-rhs) gereğince eştir. Aksiyom 7 (b) uyarınca alanları aynıdır; bu alana $t$ deyin.

Şimdi şekildeki $AC'CD$ yamuğuna bakın. $BC$ doğru parçası onu $ABCD$ paralelkenarına ve $BC'C$ üçgenine ayırır. $DD'$ doğru parçası onu $AD'D$ üçgenine ve $D'C'CD$ dikdörtgenine ayırır. Parçalar çakışmaz, bu yüzden Aksiyom 7 (c) şunu verir:
$$ \operatorname{area}(ABCD) + t = \operatorname{area}(AC'CD) = t + bh , $$
ve $\operatorname{area}(ABCD) = bh$ olur.
:::

::: figure fig:ara-parallelogram {fig=s16-ara-parallelogram width=0.9}
$ABCD$ paralelkenarı ile $BC'C$ üçgeni $AC'CD$ yamuğunu oluşturur; $D'C'CD$ dikdörtgeni ile eş $AD'D$ üçgeni de aynı yamuğu oluşturur. (a) Biraz yatık bir paralelkenar. (b) Çok yatık bir paralelkenar: $D'$ noktası $B$'nin ötesinde kalır, iki üçgen çakışır ve ispat değişmez.
:::

İspat, S7'deki kes ve taşı resminin özenle yazılmış hâlidir. Orada $AD'D$ üçgeni kesilip öbür uca taşınır. Bu resim yalnızca $D'$ noktası $A$ ile $B$ arasına düştüğünde işe yarar. Burada bir üçgeni taşımak yerine bir üçgen ekliyoruz ve @fig:ara-parallelogram (b) durumu için ek bir işe gerek kalmıyor.

## Üçgen

::: theorem thm:ara-triangle (Üçgenin alanı)
Tabanı $b$, bu tabana ait yüksekliği $h$ olan bir üçgenin alanı $\tfrac12 bh$'dir.
:::

::: proof
$ABC$, tabanı $AB = b$ olan üçgen olsun ve $M$, $BC$'nin orta noktası olsun. @fig:ara-triangle (a) içindeki gibi, $AM$ kenarortayını $M$'nin ötesinde $MD = AM$ olacak şekilde $D$ noktasına uzatın (Aksiyom 2). $ABDC$ dörtgeninin $AD$ ve $BC$ köşegenleri $M$ noktasında birbirini ikiye böler, bu yüzden @thm:pgm-tests (c) uyarınca $ABDC$ bir paralelkenardır. $CD$ kenarı $AB$'ye paraleldir, bu yüzden $AB$ tabanına ait yüksekliği $C$ noktasının $AB$ doğrusuna uzaklığıdır, yani $h$'dir. @thm:ara-parallelogram uyarınca alanı $bh$'dir.

@lem:pgm-convex ve @lem:pgm-diagonals uyarınca $A$ ve $D$ noktaları $BC$ doğrusunun zıt taraflarında bulunur. Bu yüzden $BC$ köşegeni paralelkenarı, çakışmayan $ABC$ ve $DCB$ üçgenlerine ayırır. Bu üçgenler KKK eşlik kuralıyla eştir, çünkü $AB = DC$ ve $AC = DB$ (@thm:pgm-properties) ve $BC$ ortaktır. Aksiyom 7 (b) ve (c) uyarınca her birinin alanı paralelkenarın alanının yarısıdır, yani $\tfrac12 bh$'dir.
:::

::: figure fig:ara-triangle {fig=s16-ara-triangle width=0.85}
(a) $ABC$ üçgeni, köşegenleri $M$ noktasında birbirini ikiye bölen $ABDC$ paralelkenarının yarısıdır. (b) $B$ köşesinde geniş açısı olan bir üçgende, $AB$ tabanına ait yükseklik $AB$ doğru parçasının dışına düşer. İspat yüksekliğin ayağını hiç kullanmaz.
:::

Bir üçgenin üç tabanı ve üç yüksekliği vardır ve teorem her çift için geçerlidir. Bir sayı için üç ifade eşit olmalıdır ve bu, ilk bakışta alanla hiçbir ilgisi olmayan, uzunluklar hakkında bir bilgi verir.

::: corollary cor:ara-heights (Kenarlar ve yükseklikler)
Kenarları $a$, $b$, $c$ ve bu kenarlara ait yükseklikleri $h_a$, $h_b$, $h_c$ olan bir üçgende
$$ a h_a = b h_b = c h_c . $$
Yani en uzun kenara ait yükseklik en kısadır.
:::

::: example ex:ara-heights (Üç yükseklik)
Bir üçgenin kenarları santimetre cinsinden $AB = 10$, $BC = 8$ ve $CA = 6$'dır ve $C$ noktasından $AB$'ye inen yükseklik $4.8$ cm'dir. Alanı $\tfrac12 \cdot 10 \cdot 4.8 = 24$ cm²'dir. $BC$'ye ait yükseklik $2 \cdot 24 / 8 = 6$ cm, $CA$'ya ait yükseklik $2 \cdot 24 / 6 = 8$ cm'dir. $BC$'ye ait yükseklik $CA$ kenarına, $CA$'ya ait yükseklik $BC$ kenarına eşittir: üçgenin $C$ köşesinde dik açısı vardır.
:::

## Yamuk

::: theorem thm:ara-trapezoid (Yamuğun alanı)
Paralel kenarları $a$ ve $c$ olan, bu kenarlar arasındaki uzaklığı $h$ olan bir yamuğun alanı $\tfrac12 (a + c) h$'dir.
:::

::: proof
$ABCD$, $AB \parallel DC$, $AB = a$ ve $DC = c$ olan yamuk olsun. Kenarları kesişmeyen bir yamuk dışbükeydir; bunu şekilden alıyoruz. Bu yüzden @lem:pgm-diagonals uyarınca $AC$ köşegeni onu, çakışmayan $ABC$ ve $ACD$ üçgenlerine ayırır (@fig:ara-trapezoid). $ABC$ üçgeninin tabanı $AB = a$'dır ve yüksekliği $C$ noktasının $AB$ doğrusuna uzaklığıdır, yani $h$'dir. $ACD$ üçgeninin tabanı $DC = c$'dir ve yüksekliği $A$ noktasının $DC$ doğrusuna uzaklığıdır, bu da yine $h$'dir (@cor:pgm-parallel-segments). @thm:ara-triangle ve Aksiyom 7 (c) uyarınca
$$ \operatorname{area}(ABCD) = \tfrac12 ah + \tfrac12 ch = \tfrac12 (a + c) h . $$
:::

::: figure fig:ara-trapezoid {fig=s16-ara-trapezoid width=0.5}
$AC$ köşegeni yamuğu, tabanları $a$ ve $c$ olan ve yüksekliği aynı $h$ olan iki üçgene ayırır.
:::

Paralelkenar, $c = a$ olan bir yamuktur ve formül $\tfrac12 (a + a) h = ah$ verir. Üçgen, $c = 0$ olan sınır durumudur ve $\tfrac12 ah$ verir. $\tfrac12 (a + c)$ çarpanı, paralel kenarların ortalamasıdır. Aynı zamanda yamuğun orta tabanının uzunluğudur (@exr:pgm-trapezoid-midsegment), yani alan, orta taban çarpı yüksekliktir.

::: proposition prop:ara-diagonals (Dik köşegenler)
Köşegenleri birbirine dik olan ve uzunlukları $d_1$ ve $d_2$ olan dışbükey bir dörtgenin alanı $\tfrac12 d_1 d_2$'dir. Bu özellikle her eşkenar dörtgen ve her dışbükey deltoit için geçerlidir.
:::

::: proof
$AC = d_1$ ve $BD = d_2$ köşegenleri $O$ noktasında kesişsin (@lem:pgm-diagonals). $AC$ köşegeni dörtgeni, ortak tabanı $AC$ olan $ABC$ ve $ACD$ üçgenlerine ayırır. $BD$, $AC$'ye dik olduğu için bu tabana ait yükseklikleri $BO$ ve $OD$'dir. Böylece alan $\tfrac12 d_1 \cdot BO + \tfrac12 d_1 \cdot OD = \tfrac12 d_1 (BO + OD) = \tfrac12 d_1 d_2$ olur.
:::

::: remark rem:ara-promise (Bölüm 6 ve Bölüm 7'deki sözler)
Bu kısımdaki ispatlar Aksiyom 7'yi ve Bölüm 1 ile 5 arasını kullandı, başka hiçbir şeyi kullanmadı. Bu yüzden @thm:ara-triangle üzerine kurulu olan Bölüm 6'daki temel orantı teoreminin ispatı artık aksiyomlara dayanır. Bölüm 7'deki Öklid ve Garfield ispatları için de aynısı geçerlidir: @sec:pyt-euclid kısmında sıralanan dört bilgi şunlardır: Aksiyom 7 (b), (c), (d) ve @thm:ara-triangle. Garfield'in ispatı bunlara @thm:ara-trapezoid sonucunu ekler. Bundan sonra benzer üçgenleri ve alanla Pisagor bağıntısını eskisi kadar rahatça kullanabiliriz.
:::

::: check chk:ara-formulas
1. Bir paralelkenarın kenarları 10 cm ve 6 cm'dir ve 10 cm'lik kenara ait yükseklik 4 cm'dir. Alanını ve 6 cm'lik kenara ait yüksekliğini bulun.
2. Bir yamuğun paralel kenarları 7 cm ve 13 cm, alanı 60 cm²'dir. Paralel kenarlar birbirinden ne kadar uzaktadır?
3. @thm:ara-triangle ispatında $ABC$ ve $DCB$ üçgenlerinin çakışmadığını hangi bilgi gösterir?
:::
