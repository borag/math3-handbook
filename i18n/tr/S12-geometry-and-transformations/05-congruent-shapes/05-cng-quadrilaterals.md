---
title: Dörtgenlerde eşlik
source: content/S12-geometry-and-transformations/05-congruent-shapes/05-cng-quadrilaterals.md
source_hash: "969f5f1f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S7'de dörtgenler ailesiyle tanıştınız: [[parallelogram|paralelkenar]], [[rectangle|dikdörtgen]], [[rhombus|eşkenar dörtgen]], [[kite|deltoit]] ve [[square|kare]]. Bu şekillerin kenarları, açıları ve [[diagonal|köşegenleri]] hakkındaki bilgileri katlayarak ve ölçerek buldunuz. Şimdi bir köşegen her şekli iki üçgene ayırıyor ve eşlik kuralları bu bilgileri ispatlıyor.

## Paralelkenar

S7'de @prop:shp-para-opposite, paralelkenarın karşılıklı kenarlarının eşit olduğunu, karşılıklı açılarının da eşit olduğunu söylüyordu. Orada gerekçe, bir köşegen boyunca kesip yarısını döndürmekti. Şimdi bir ispatımız var.

::: theorem thm:cng-parallelogram (Paralelkenarın kenarları, açıları ve köşegenleri)
$ABCD$ bir paralelkenar olsun.

1. Karşılıklı kenarları eşittir: $AB = CD$ ve $BC = DA$.
2. Karşılıklı açıları eşittir: $\angle A = \angle C$ ve $\angle B = \angle D$.
3. Köşegenleri birbirini ortalar.
:::

@fig:cng-parallelogram ispatın iki adımını gösteriyor.

::: figure fig:cng-parallelogram {fig=s12-cng-parallelogram width=0.8}
(a) $AC$ köşegeni paralelkenarı $ABC$ ve $CDA$ üçgenlerine ayırır. Bir ve iki yay, iki iç ters açı çiftini gösterir. (b) Köşegenler $M$'de kesişir ve her biri iki eş parçaya ayrılır.
:::

::: proof
1\. ve 2. maddeler. $AC$ köşegeni $AB$ ve $DC$ paralel doğrularını keser. @thm:apl-alternate gereğince $\angle BAC = \angle DCA$ olur. $AC$ aynı zamanda $AD$ ve $BC$ paralel doğrularını da keser, bu yüzden $\angle BCA = \angle DAC$ olur. $ABC$ ve $CDA$ üçgenlerinin ortak kenarı $AC$'dir ve bu kenarın uçlarındaki açılar eşittir. @thm:cng-asa gereğince $ABC \cong CDA$ olur. Böylece $AB = CD$, $BC = DA$ ve $\angle B = \angle D$ bulunur. $A$ açısı, $BAC$ ve $CAD$ açılarının toplamıdır. $C$ açısı da bunlara eşit iki açının toplamıdır. Böylece $\angle A = \angle C$ olur.

3\. madde. Köşegenler $M$'de kesişsin. $ABM$ ve $CDM$ üçgenlerini karşılaştırın. 1. madde gereğince $AB = CD$ olur. $AC$ köşegeni $\angle BAM = \angle DCM$ eşitliğini, $BD$ köşegeni de $\angle ABM = \angle CDM$ eşitliğini verir. İkisi de @thm:apl-alternate ile bulunur. @thm:cng-asa gereğince $ABM \cong CDM$ olur. Böylece $AM = CM$ ve $BM = DM$ bulunur.
:::

1\. maddenin karşıtı da doğrudur. $ABCD$ dörtgeninde $AB = CD$ ve $BC = DA$ ise @thm:cng-sss gereğince $ABC \cong CDA$ olur. Böylece $\angle BAC = \angle DCA$ olur ve @thm:apl-parallel-test, $AB \parallel DC$ sonucunu verir. Aynı biçimde $AD \parallel BC$ olur, yani $ABCD$ bir paralelkenardır.

Paralelkenar için yalnızca bir kenar çiftini kullanan ikinci bir kural vardır.

::: proposition prop:cng-para-test (Eşit ve paralel bir kenar çifti)
$ABCD$ dörtgeninde $AB = DC$ ve $AB \parallel DC$ ise bu dörtgen bir paralelkenardır.
:::

::: proof
$AC$ köşegeni $AB$ ve $DC$ paralel doğrularını keser, bu yüzden @thm:apl-alternate gereğince $\angle BAC = \angle DCA$ olur. $ABC$ ve $CDA$ üçgenlerinde $AB = CD$ vardır, $AC$ ortak kenardır ve aralarındaki açılar eşittir. @thm:cng-sas gereğince $ABC \cong CDA$ olur. Böylece $\angle BCA = \angle DAC$ bulunur. Bunlar, $BC$ ve $AD$ doğrularının $AC$ keseniyle yaptığı iç ters açılardır. @thm:apl-parallel-test gereğince $AD \parallel BC$ olur.
:::

Bir öteleme böyle bir dörtgen verir. $AB$ doğru parçasını $DC$'ye öteleyin. Doğru parçaları eşittir ve paraleldir ya da aynı doğru üzerindedir. Aynı doğru üzerinde değillerse @prop:cng-para-test, $ABCD$'nin bir paralelkenar olduğunu gösterir.

## Dikdörtgen, eşkenar dörtgen, deltoit ve kare

Dikdörtgenin dört dik açısı vardır. Karşılıklı iki kenarın ikisi de üçüncü kenara diktir, bu yüzden @cor:apl-test-forms gereğince paraleldir. Yani dikdörtgen bir paralelkenardır ve @thm:cng-parallelogram onun için de geçerlidir.

::: proposition prop:cng-rectangle (Dikdörtgenin köşegenleri)
Bir dikdörtgenin köşegenleri eşittir.
:::

::: proof
$ABCD$ bir dikdörtgen olsun. $ABC$ ve $BAD$ üçgenlerini karşılaştırın. Ortak kenarları $AB$'dir. $B$ ve $A$ köşelerindeki açıların ikisi de diktir. Dikdörtgen bir paralelkenar olduğu için $BC = AD$ olur. @thm:cng-sas gereğince $ABC \cong BAD$ olur. Böylece $AC = BD$ bulunur.
:::

::: proposition prop:cng-kite (Deltoidin köşegenleri)
$ABCD$, $AB = AD$ ve $CB = CD$ olan bir deltoit olsun. O zaman $AC$ doğrusu, $BD$ köşegeninin orta dikmesidir. Yani köşegenler dik kesişir ve $AC$, $BD$'yi ortalar.
:::

::: proof
$A$ noktası $B$'ye ne kadar uzaksa $D$'ye de o kadar uzaktır. @thm:cng-equidistant gereğince $A$, $BD$'nin orta dikmesi üzerindedir. $C$ de öyledir. İki farklı nokta tek bir doğru belirler, bu yüzden $AC$ doğrusu bu orta dikmedir.
:::

Eşkenar dörtgenin dört kenarı eşittir. Bu yüzden iki biçimde deltoittir: $AB = AD$ ve $CB = CD$ ile, ayrıca $BA = BC$ ve $DA = DC$ ile. @prop:cng-kite gereğince her köşegen diğerinin orta dikmesidir. Ayrıca karşılıklı kenarları eşittir, yani eşkenar dörtgen bir paralelkenardır.

Karenin dört dik açısı ve dört eşit kenarı vardır. Bu yüzden hem dikdörtgendir hem de eşkenar dörtgendir ve yukarıdaki bütün özelliklere sahiptir. @fig:cng-special üç durumu gösteriyor.

::: figure fig:cng-special {fig=s12-cng-special width=0.9}
Köşegenlerinin dört yarısı eşit olan bir dikdörtgen, köşegenleri dik açıyla kesişen bir eşkenar dörtgen ve $AB = AD$, $CB = CD$ olan bir $ABCD$ deltoidi.
:::

::: pitfall pit:cng-converse (Bir bilgi ve karşıtı)
Dikdörtgenin köşegenleri eşittir. Bir öğrenci bunu karşıtından okur: “Köşegenleri eşit olan bir dörtgen dikdörtgendir.” Bu yanlıştır. 6 cm'lik iki doğru parçasını dik kesişecek biçimde çizin. Kesişme noktası birinin orta noktası olsun, ötekinin ise bir ucundan 1 cm uzakta olsun. Dört uç, köşegenleri eşit olan bir deltoit oluşturur ve bu deltoidin hiç dik açısı yoktur. Karşıtı yalnızca paralelkenar için geçerlidir. @exr:cng-rectangle-test bunu gösterir.
:::

::: example ex:cng-rhombus (Eşkenar dörtgenin bir köşegeni)
$ABCD$ eşkenar dörtgeninin kenarları 5 cm'dir ve $AC$ köşegeni 8 cm'dir. $BD$ köşegeni kaç cm'dir?

Adım 1. Köşegenler $M$ noktasında dik kesişir ve birbirini ortalar. Yani $AM = 4$ cm olur.

Adım 2. $ABM$ üçgeninin $M$'de dik açısı vardır ve $AB = 5$ cm, $AM = 4$ cm'dir. $AM$'yi çizin, $M$'de ona dik doğruyu çizin ve $A$ merkezli 5 cm yarıçaplı bir yay çizin. Yay, bu dik doğruyu $B$'de keser ve $BM = 3$ cm ölçersiniz. Bölüm 9 bu uzunluğu bir hesapla bulur (@thm:pyth-theorem).

Adım 3. Böylece $BD = 2\,BM = 6$ cm olur.
:::

::: check chk:cng-quadrilaterals
1. $ABCD$ paralelkenarında $AB = 7$ ve $\angle A = 65^\circ$ olsun. $CD$ ve $\angle C$ değerlerini bulun.
2. Bir paralelkenarın köşegenleri 10 ve 6'dır. Dört yarım köşegenin uzunlukları kaçtır?
3. Her eşkenar dörtgen bir deltoit midir? Her deltoit bir eşkenar dörtgen midir?
:::
