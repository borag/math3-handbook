---
title: Çözümler
source: content/S16-euclidean-geometry/05-parallelograms/solutions.md
source_hash: "d5435fa5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pgm-properties
1. $\angle D = 107^\circ$ ve $\angle A = \angle C = 180^\circ - 107^\circ = 73^\circ$.
2. 5, 5, 7 ve 7. Köşegenler birbirini ortalar.
3. 1., 2. ve 9. satırlar. Bu satırlar @thm:pll-parallel-alternate teoremini kullanır ve bu teoremin ispatı Aksiyom 6'yı kullanır.
:::

::: answer chk:pgm-tests
1. Hayır. $X$ noktası $KM$'nin orta noktasıdır ama $LN$'nin orta noktası değildir. Aslında $KLMN$ hiçbir biçimde paralelkenar değildir, çünkü @thm:pgm-properties (c) gereği bir paralelkenarın köşegenleri birbirini ortalar.
2. Hayır. $BA = BC$ ve $DA = DC$ olan bir $ABCD$ deltoidinde $\angle A = \angle C$ olur ve bu açılar $75^\circ$ olabilirken $\angle B = 120^\circ$ ve $\angle D = 90^\circ$ olabilir. (b) koşulu, karşılıklı açıların her iki çiftini de ister.
3. \(c) koşulu. Kesişme noktası $O$ verilmiştir ve bu, $B$ ile $D$'nin $AC$ doğrusunun farklı taraflarında olduğunu gösterir. Diğer koşullar bu bilgiyi @lem:pgm-diagonals ile elde etmek için dışbükeyliğe ihtiyaç duyar.
:::

::: answer chk:pgm-special
1. Bir dikdörtgen, @thm:pgm-rectangle-rhombus (a) gereği.
2. Bir eşkenar dörtgen. @thm:pgm-tests (c) gereği bir paralelkenardır ve @thm:pgm-rectangle-rhombus (b) gereği köşegenleri birbirine dik olan bir paralelkenar eşkenar dörtgendir.
3. Evet. Bu bir dikdörtgendir, yani bir paralelkenardır ve karşılıklı kenarları eşittir. Komşu iki kenarı eşit olduğundan dört kenarı da eşittir.
:::

::: answer chk:pgm-midpoint
1. 3, 4 ve 5.5.
2. $AX = 4.5$. @thm:pgm-midpoint-converse gereği $X$, $AC$'nin orta noktasıdır.
3. 6. satır, eşit iç ters açılardan paralel doğrulara gider. Bu, yalnızca Aksiyom 1'den 5'e kadar olanları gerektiren @thm:pll-alternate-parallel koşuludur. 8. satır ters yöne, paralel doğrulardan eşit açılara gider ve bu yön Aksiyom 6'yı gerektirir.
:::

::: answer chk:pgm-intercepts
1. 4 cm. İkinci kesen üzerindeki üç parça eşittir ve toplamları 12 cm'dir.
2. $10 + 16 = 26$.
3. Bir kare. Bir karenin köşegenleri eşit ve birbirine diktir, bu yüzden orta noktalar paralelkenarı hem eşkenar dörtgen hem dikdörtgendir.
:::

## Alıştırmalar

::: solution exr:pgm-angles
(a) $\angle C = 64^\circ$ ve $\angle B = \angle D = 180^\circ - 64^\circ = 116^\circ$.

(b) $2 \cdot (11 + 6) = 34$.

(c) $AC = 2 \cdot 4.5 = 9$ ve $OD = \tfrac{1}{2} \cdot 13 = 6.5$.

(d) $\angle A + 3 \angle A = 180^\circ$, bu yüzden $\angle A = \angle C = 45^\circ$ ve $\angle B = \angle D = 135^\circ$.
:::

::: solution exr:pgm-which-test
(a) Evet, (d) koşulu.

(b) Hayır. Dikdörtgen olmayan bir ikizkenar yamukta $AB \parallel DC$ ve $AD = BC$ olur.

(c) Evet, (c) koşulu.

(d) Evet, (b) koşulu.

(e) Hayır. $AB = AD = 2$ ve $CB = CD = 4$ olan bir deltoit.

(f) Hayır. Aynı deltoidin köşegenleri birbirine diktir.
:::

::: solution exr:pgm-midsegment-numbers
(a) $EF = \tfrac{1}{2} BC = 6$, $FD = \tfrac{1}{2} CA = 5$ ve $DE = \tfrac{1}{2} AB = 4$.

(b) $DEF$'nin çevre uzunluğu $15$'tir, yani $ABC$'nin çevre uzunluğu $30$'un yarısıdır.

(c) $DE$, $BC$ ile $CA$'nın orta noktalarını birleştirir, bu yüzden $DE \parallel AB$.
:::

::: solution exr:pgm-family-table
| Özellik | Paralelkenar | Dikdörtgen | Eşkenar dörtgen | Kare |
| --- | --- | --- | --- | --- |
| Köşegenler birbirini ortalar | her zaman | her zaman | her zaman | her zaman |
| Köşegenler eşittir | her zaman değil | her zaman | her zaman değil | her zaman |
| Köşegenler birbirine diktir | her zaman değil | her zaman değil | her zaman | her zaman |
| Her köşegen iki açıyı iki eş açıya ayırır | her zaman değil | her zaman değil | her zaman | her zaman |
| Komşu açıların toplamı $180^\circ$'dir | her zaman | her zaman | her zaman | her zaman |
:::

::: solution exr:pgm-intercepts-numbers
(a) İkinci kesen üzerindeki dört parçanın hepsi $4.2$'ye eşittir; bunun nedeni @thm:pgm-equal-intercepts teoreminin art arda gelen her üç doğruya uygulanmasıdır. Bu yüzden $B_1 B_5 = 4 \cdot 4.2 = 16.8$ ve $B_2 B_4 = 2 \cdot 4.2 = 8.4$.

(b) Hayır. İkinci keseni yönünü koruyarak doğrular boyunca öteleyin. Parçalar $4.2$ kalır ama $A_1 B_1$ değişir.
:::

::: solution exr:pgm-true-false
(a) Doğru. @thm:pgm-tests (c) gereği bir paralelkenardır ve @thm:pgm-rectangle-rhombus (a) gereği köşegenleri eşit olan bir paralelkenar dikdörtgendir.

(b) Yanlış. $A = (0, 1)$, $C = (4, 1)$, $B = (1, 3)$ ve $D = (1, -1)$ alın. Köşegenlerin uzunluğu 4'tür ve dik kesişirler, ama $AB = \sqrt{5}$ ve $BC = \sqrt{13}$. Köşegenler birbirini ortalamaz, bu yüzden dörtgen paralelkenar bile değildir.

(c) Doğru. $\angle A = 90^\circ$ olsun. O zaman $\angle C = 90^\circ$ ve $\angle B = \angle D = 180^\circ - 90^\circ = 90^\circ$ olur; bu, @thm:pgm-properties ve karşı durumlu açılardan çıkar.

(d) Doğru. $\angle A = \angle B = \angle C = 90^\circ$ olsun. $AD$ ve $BC$ doğrularının ikisi de $AB$'ye diktir, bu yüzden @cor:pll-corresponding-parallel gereği paraleldir. $DC$ doğrusu $BC$'ye diktir, bu yüzden @cor:pll-perp-to-parallel gereği $AD$'ye de diktir. Demek ki $\angle D = 90^\circ$.

(e) Yanlış. Kenarları 2, 2, 4 ve 4 olan bir deltoit.

(f) Doğru. $AB = BC$ ise @thm:pgm-properties gereği $CD = AB$ ve $DA = BC$ olur, bu yüzden dört kenar da eşittir.
:::

::: solution exr:pgm-bisectors
$\angle A$ ve $\angle B$ açıları, paralel $AD$ ve $BC$ doğrularının $AB$ keseniyle oluşturduğu karşı durumlu açılardır, bu yüzden $\angle A + \angle B = 180^\circ$. $ABX$ üçgeninde $A$'daki açı $\tfrac{1}{2} \angle A$, $B$'deki açı $\tfrac{1}{2} \angle B$'dir. Üçgenin iç açıları toplamı (@thm:pll-angle-sum) gereği
$$ \angle AXB = 180^\circ - \tfrac{1}{2} (\angle A + \angle B) = 180^\circ - 90^\circ = 90^\circ. $$
:::

::: solution exr:pgm-crossed-proof
(a) $ABC$ ve $CDA$ üçgenlerinde $AB = CD$, $BC = DA$ ve ortak kenar $AC$ vardır. KKK ile $\triangle ABC \cong \triangle CDA$ olur, dolayısıyla $\angle BAC = \angle DCA$.

(b) $\angle BAC$ ve $\angle DCA$ açıları yalnızca $B$ ile $D$, $AC$ doğrusunun farklı taraflarındaysa iç ters açılardır. Çaprazlanmış çerçevede $B$ ve $D$ aynı taraftadır, bu yüzden bu iki açı iç ters açı değildir ve @thm:pll-alternate-parallel uygulanamaz.
:::

::: solution exr:pgm-midpoint-parallelogram
$AC$ ve $MP$ doğru parçalarının orta noktası aynı $N$ noktasıdır. @thm:pgm-tests (c) gereği $AMCP$ bir paralelkenardır, bu yüzden @thm:pgm-properties gereği $CP \parallel AM$ ve $CP = AM$. $M$, $AB$ üzerinde ve $AM = MB$ olduğundan $CP \parallel MB$ ve $CP = MB$ bulunur. $MBCP$ dörtgeni dışbükeydir, bu yüzden @thm:pgm-tests (d) gereği paralelkenardır. Demek ki $MP = BC$ ve $MP \parallel BC$, ayrıca $MN = \tfrac{1}{2} MP = \tfrac{1}{2} BC$.

Bu varsayım 7. ve 8. satırların yerini tutar. (d) koşulu, bir köşegenin farklı taraflarındaki köşeleri bulmak için @lem:pgm-diagonals lemmasını, sonra da eşit iç ters açıları kullanır. Varsayım olmasaydı 7. satırı yeniden ispatlamış olurduk.
:::

::: solution exr:pgm-medial
@thm:pgm-midpoint gereği her orta taban, paralel olduğu kenarın yarısıdır: $EF = \tfrac{1}{2} BC$, $FD = \tfrac{1}{2} CA$ ve $DE = \tfrac{1}{2} AB$. Ayrıca $AF = FB = \tfrac{1}{2} AB$, $BD = DC = \tfrac{1}{2} BC$ ve $CE = EA = \tfrac{1}{2} CA$. Bu yüzden dört üçgenin her birinin kenarları $\tfrac{1}{2} AB$, $\tfrac{1}{2} BC$ ve $\tfrac{1}{2} CA$'dır. KKK ile
$$ \triangle AFE \cong \triangle FBD \cong \triangle EDC \cong \triangle DEF. $$
Her birinde birinci harf, $\tfrac{1}{2} AB$ ile $\tfrac{1}{2} CA$ kenarları arasındaki köşedir, ikinci harf ise $\tfrac{1}{2} AB$ ile $\tfrac{1}{2} BC$ arasındaki köşedir.
:::

::: solution exr:pgm-diagonal-points
$O$, $AC$'nin orta noktası olsun; $ABCD$'nin köşegenleri bu noktada kesişir. $E$ noktası $AB$ ışını üzerinde, $F$ noktası $CD$ ışını üzerindedir. Bu yüzden @lem:prf-ray-one-side gereği $E$, $AC$ doğrusunun $B$'nin bulunduğu tarafında, $F$ ise $D$'nin bulunduğu tarafındadır. @lem:pgm-diagonals gereği bu iki taraf farklıdır. Bu yüzden $\angle OAE = \angle BAC$ ve $\angle OCF = \angle DCA$ açıları, paralel $AB$ ve $DC$ doğrularının iç ters açılarıdır ve eşittir. $AO = CO$ ve $AE = CF$ ile KAK gereği $\triangle AOE \cong \triangle COF$. Demek ki $OE = OF$ ve $\angle AOE = \angle COF$.

$OE$'nin zıt ışını, ters açılar gereği $OC$ ile $\angle AOE$'ye eşit bir açı yapar ve $AC$ doğrusunun $D$'yi içeren tarafındadır. @def:prf-axiom-protractor (b) gereği o tarafta bu açıyı yapan tek bir ışın vardır ve $OF$ böyle bir ışındır. Demek ki $F$, $OE$'nin zıt ışını üzerindedir ve $O$, $E$ ile $F$ arasındadır. Yani $O$, $EF$'nin orta noktasıdır. $AECF$'nin köşegenleri $AC$ ve $EF$ birbirini ortalar ve @thm:pgm-tests (c) gereği $AECF$ bir paralelkenardır. $EF$ doğru parçası $O$'dan geçer.
:::

::: solution exr:pgm-varignon-shapes
(a) @thm:pgm-varignon gereği $PQ \parallel AC$ ve $QR \parallel BD$. $AC \perp BD$ ise @cor:pll-perp-to-parallel gereği $PQ$ doğrusu $BD$'ye, sonra da $QR$'ye diktir. Bu yüzden $PQRS$ paralelkenarının $Q$'da bir dik açısı vardır. @exr:pgm-true-false (c) gereği bu bir dikdörtgendir.

(b) $PQ = \tfrac{1}{2} AC$ ve $QR = \tfrac{1}{2} BD$. $AC = BD$ ise $PQRS$'nin komşu iki kenarı eşittir, bu yüzden @exr:pgm-true-false (f) gereği eşkenar dörtgendir.

(c) Bir kare için hem (a) hem (b) geçerlidir, bu yüzden $PQRS$ bir karedir. Bir ikizkenar yamuğun köşegenleri eşittir (@exr:pgm-isosceles-trapezoid), bu yüzden $PQRS$ bir eşkenar dörtgendir.
:::

::: solution exr:pgm-construct
$AB$ doğru parçasının bir ucu olan $A$'dan bir ışın çizin. Pergelle ışın üzerinde yedi eşit parça işaretleyin: $AP_1 = P_1 P_2 = \dots = P_6 P_7$. $P_7$'yi $B$'ye birleştirin. $P_1, \dots, P_6$ noktalarından, $P_7$'deki açıyı kopyalayarak $P_7 B$'ye paralel doğrular çizin. Bu doğrular $AB$'yi, onu yedi eşit parçaya bölen altı noktada keser. Nedeni, @ex:pgm-divide içindeki gibi, $A$'dan geçen doğrunun $P_7 B$'ye paralel olduğu sekiz paralel doğru için @thm:pgm-equal-intercepts teoremidir.
:::

::: hint exr:pgm-isosceles-trapezoid
$\angle A = 90^\circ$ ise yamuk bir dikdörtgendir. Değilse $DD'$ ve $CC'$ dikmelerini $AB$ doğrusuna indirin ve $AD'D$ ile $BC'C$ üçgenlerini AAK ile karşılaştırın.
:::

::: solution exr:pgm-isosceles-trapezoid
$\angle A = \angle B = 90^\circ$ ise karşı durumlu açılar gereği $ABCD$'de $\angle C = \angle D = 90^\circ$ olur, yani bir dikdörtgendir ve sonuç @thm:pgm-properties ile @thm:pgm-rectangle-rhombus teoreminden çıkar. Değilse $D'$ ve $C'$, $D$ ile $C$'den $AB$ doğrusuna inen dikmelerin ayakları olsun (@thm:pll-perpendicular-exists). $DD'$ ve $CC'$ doğru parçaları, paralel $AB$ ve $DC$ doğruları arasındaki dik doğru parçalarıdır, bu yüzden @cor:pgm-parallel-segments gereği $DD' = CC'$. $AD'D$ üçgeninde $A$'daki açı, $D'$ noktası $AB$ ışını üzerindeyse $\angle A$, zıt ışın üzerindeyse $180^\circ - \angle A$'dır. $\angle A < 90^\circ$ ise ikinci durum olanaksızdır, çünkü üçgenin en az $90^\circ$ olan iki açısı olurdu. $\angle A > 90^\circ$ ise birinci durum aynı nedenle olanaksızdır. Aynısı $B$'de de geçerlidir ve $\angle A = \angle B$. Bu yüzden her iki durumda da üçgenlerin $A$ ve $B$'deki açıları eşittir. $AD'D$ ve $BC'C$ üçgenlerinde bu eşit açılar, $D'$ ve $C'$'de dik açılar ve $DD' = CC'$ vardır. AAK (@thm:pll-aas) gereği eştirler, dolayısıyla $AD = BC$.

Şimdi $DAB$ ve $CBA$ üçgenlerinde $DA = CB$, $\angle DAB = \angle CBA$ ve ortak kenar $AB$ vardır. KAK gereği eştirler, bu yüzden $DB = CA$.
:::

::: hint exr:pgm-trapezoid-midsegment
$K$, $AC$ köşegeninin orta noktası olsun. $ACD$ ve $CAB$ üçgenlerinde orta taban teoremini kullanın, sonra $M$, $K$ ve $N$'nin bir doğru üzerinde olduğunu göstermek için Aksiyom 6'yı kullanın.
:::

::: solution exr:pgm-trapezoid-midsegment
$K$, $AC$'nin orta noktası olsun. $ADC$ üçgeninde $MK$ bir orta tabandır, bu yüzden $MK \parallel DC$ ve $MK = \tfrac{1}{2} DC$. $CBA$ üçgeninde $KN$ bir orta tabandır, bu yüzden $KN \parallel AB$ ve $KN = \tfrac{1}{2} AB$. $MK$ doğrusu $DC$'ye paraleldir ve $DC \parallel AB$, bu yüzden @cor:pll-transitive gereği $MK \parallel AB$. $MK$ ve $KN$ doğruları $K$'den geçer ve $AB$'ye paraleldir, bu yüzden Aksiyom 6 gereği aynı doğrudur. Demek ki $M$, $K$ ve $N$, $AB$'ye paralel bir doğru üzerindedir.

@lem:pgm-diagonals gereği $B$ ve $D$, $AC$ doğrusunun farklı taraflarındadır. $M$ noktası $AD$ ışını üzerinde, $N$ noktası $CB$ ışını üzerindedir, bu yüzden @lem:prf-ray-one-side gereği $M$ ve $N$ de farklı taraflardadır. Bu yüzden $MN$ doğru parçası $AC$ doğrusunu keser ve kesişme noktası, $MN$ ile $AC$ doğrularının tek ortak noktası olan $K$'dir. Demek ki $K$, $M$ ile $N$ arasındadır ve
$$ MN = MK + KN = \tfrac{1}{2} DC + \tfrac{1}{2} AB = \tfrac{1}{2} (AB + DC). $$
:::

::: hint exr:pgm-third
$M$'den $BQ$'ye paralel doğruyu çizin. Bu doğru $AC$'yi $Y$'de kessin. Önce $BCQ$ üçgeninde, sonra $AMY$ üçgeninde @thm:pgm-midpoint-converse teoremini kullanın.
:::

::: solution exr:pgm-third
$M$'den $BQ$'ye paralel çizilen doğru $AC$'yi $Y$'de kessin. $CBQ$ üçgeninde $M$, $CB$'nin orta noktasıdır ve $MY$ doğrusu $BQ$'ye paraleldir. @thm:pgm-midpoint-converse gereği $Y$, $CQ$'nün orta noktasıdır, yani $QY = YC$. $AMY$ üçgeninde $P$, $AM$'nin orta noktasıdır ve $BQ$ doğrusu $P$'den geçer ve $MY$'ye paraleldir. Yine @thm:pgm-midpoint-converse gereği $BQ$ doğrusu $AY$'yi orta noktasında keser. $BQ$ doğrusu $AC$ doğrusunu yalnızca $Q$'da kestiğinden $Q$, $AY$'nin orta noktasıdır ve $AQ = QY$. Demek ki $AQ = QY = YC$ ve $AQ = \tfrac{1}{3} AC$.
:::

::: hint exr:pgm-varignon-dent
Önce $BD$ doğrusunun iki tarafını kullanarak $QR$ ve $PS$ doğrularının farklı olduğunu gösterin. O zaman $PQ$ ve $SR$ doğruları da aynı doğru olamaz.
:::

::: solution exr:pgm-varignon-dent
@thm:pgm-varignon ispatının ilk paragrafı dışbükeyliği kullanmaz: uzunluklarla birlikte $PQ \parallel AC \parallel SR$ ve $QR \parallel BD \parallel PS$ verir. Yalnızca doğruların farklı olduğunu gösteren kısım değişmelidir, çünkü $B$ ve $D$ artık $AC$ doğrusunun aynı tarafındadır.

$BD$ doğrusunu kullanın. $Q$ noktası $BC$ ışını, $R$ noktası $DC$ ışını üzerindedir, bu yüzden @lem:prf-ray-one-side gereği ikisi de $BD$ doğrusunun $C$'yi içeren tarafındadır. $P$ ve $S$ noktaları $BA$ ve $DA$ ışınları üzerindedir, bu yüzden ikisi de $A$'yı içeren tarafındadır. Bu taraflar farklıdır, bu yüzden $BD$'yi kesmeyen $QR$ doğrusu $C$'yi içeren tarafta, $PS$ doğrusu $A$'yı içeren taraftadır. Demek ki $QR$ ve $PS$ doğruları farklıdır ve @cor:pll-transitive gereği paraleldir. $PQ$ ve $SR$ doğruları aynı doğru olsaydı $P$, $Q$, $R$ ve $S$'nin hepsi bu doğru üzerinde olurdu ve $QR$ ile $PS$ doğruları da bu doğru olurdu. Bu yanlıştır. Demek ki $PQ$ ve $SR$ farklı paralel doğrulardır ve $PQRS$ bir paralelkenardır.
:::

::: hint exr:pgm-square-inside
$HAE$, $EBF$, $FCG$ ve $GDH$ üçgenlerinin eş olduğunu gösterin. Sonra $\angle HEF$ açısını, $AB$ doğrusu boyunca $E$'deki açılardan bulun.
:::

::: solution exr:pgm-square-inside
Karenin kenarı $a$ ve $AE = x$ olsun. O zaman $EB = FC = GD = HA = a - x$. $HAE$, $EBF$, $FCG$ ve $GDH$ üçgenlerinin, $a - x$ ve $x$ kenarları arasında bir dik açısı vardır, bu yüzden KAK ile eştirler. Demek ki $HE = EF = FG = GH$ ve $EFGH$ bir eşkenar dörtgendir, yani @prop:pgm-special-parallelogram gereği paralelkenardır.

$\triangle HAE \cong \triangle EBF$ olduğundan $\angle AHE = \angle BEF$. $HAE$ üçgeninde iç açılar toplamı gereği $\angle AHE + \angle AEH = 90^\circ$. Bu yüzden $\angle AEH + \angle BEF = 90^\circ$. $\angle AEH$, $\angle HEF$ ve $\angle FEB$ açıları $E$'deki doğru açıyı doldurur, bu yüzden $\angle HEF = 180^\circ - 90^\circ = 90^\circ$. Bir dik açısı olan paralelkenar, @exr:pgm-true-false (c) gereği dikdörtgendir. Dört kenarı eşit olan bir dikdörtgen karedir.
:::

::: hint exr:pgm-centroid
$X$ ve $Y$, $BG$ ile $CG$'nin orta noktaları olsun. $MNYX$'in köşegenleri $MY$ ve $NX$ olan bir paralelkenar olduğunu ve bunların $G$'de kesiştiğini gösterin.
:::

::: solution exr:pgm-centroid
$X$ ve $Y$, $GB$ ile $GC$'nin orta noktaları olsun. $ABC$ üçgeninde $MN \parallel BC$. $GBC$ üçgeninde $XY \parallel BC$. $BAG$ üçgeninde $MX \parallel AG$ ve $CAG$ üçgeninde $NY \parallel AG$. $MN$ ve $XY$ doğruları farklıdır. Gerçekten, $X$ noktası $BN$ doğrusu üzerindedir ve bu doğru $MN$ doğrusunu yalnızca $N$'de keser. Ama $X \ne N$, çünkü $X$, $B$ ile $G$ arasındadır ve $G$, $B$ ile $N$ arasındadır. Demek ki $X$, $MN$ doğrusu üzerinde değildir. Bu yüzden @cor:pll-transitive gereği $MN \parallel XY$. Aynı biçimde $MX \parallel NY$. Demek ki $MNYX$ bir paralelkenardır.

Köşegenleri, $CM$ doğrusu üzerindeki $MY$ ve $BN$ doğrusu üzerindeki $NX$'tir. Bu doğrular $G$'de kesişir, bu yüzden köşegenler $G$'de kesişir. @thm:pgm-properties (c) gereği $GX = GN$ ve $GY = GM$. $X$, $BG$'nin orta noktası olduğundan $BG = 2 \, GX = 2 \, GN$. Aynı biçimde $CG = 2 \, GY = 2 \, GM$.

Şimdi $A$'dan $BC$'nin orta noktasına giden kenarortay $BN$'yi $G'$'de kessin. $A$ ve $B$'den çıkan kenarortaylar için aynı akıl yürütme $BG' = 2 \, G'N$ verir. Demek ki $G$ ve $G'$, $BN$ doğru parçasının $BG = BG' = \tfrac{2}{3} BN$ olan noktalarıdır. Cetvel aksiyomu gereği böyle tek bir nokta vardır, bu yüzden $G' = G$. Üç kenarortay da $G$'den geçer.
:::

::: hint exr:pgm-bimedians
$PK$ ve $LR$'nin ikisinin de $BC$'ye paralel, $PL$ ve $KR$'nin ikisinin de $AD$'ye paralel olduğunu gösterin. İkinci kısım için iki paralelkenarın köşegenlerini kullanın.
:::

::: solution exr:pgm-bimedians
$ABC$ üçgeninde $PK$ bir orta tabandır, bu yüzden $PK \parallel BC$. $DBC$ üçgeninde $LR$ bir orta tabandır, bu yüzden $LR \parallel BC$. $BAD$ üçgeninde $PL \parallel AD$ ve $CAD$ üçgeninde $KR \parallel AD$. $PK$ ve $LR$ doğruları aynı doğru olsaydı $P$, $K$, $L$ ve $R$ bu doğru üzerinde olurdu ve bu doğru $BC$'ye, $PL$ üzerinden de $AD$'ye paralel olurdu. O zaman $AD \parallel BC$ olurdu, bu yanlıştır. Demek ki $PK$ ve $LR$ farklı doğrulardır, ikisi de $BC$'ye paraleldir ve birbirine paraleldir. Aynı biçimde $PL \parallel KR$. Demek ki $PKRL$ bir paralelkenardır. Köşegenleri $PR$ ve $KL$'dir ve @thm:pgm-properties (c) gereği birbirini ortalar. Bu yüzden $KL$'nin orta noktası $PR$'nin orta noktasıdır.

@thm:pgm-varignon gereği $PQRS$, köşegenleri $PR$ ve $QS$ olan bir paralelkenardır. Bunlar birbirini ortalar, bu yüzden $QS$'nin orta noktası da $PR$'nin orta noktasıdır. Demek ki üç doğru parçasının da orta noktası aynıdır.
:::

::: hint exr:pgm-ruler-only
Cetveli, iki kenarı $A$ ve $B$'den geçecek biçimde yerleştirin ve iki doğruyu da çizin. Sonra cetveli $AB$ boyunca öbür yönde yerleştirin ve iki doğru daha çizin. Köşegeni $AB$ olan bir paralelkenar arayın.
:::

::: solution exr:pgm-ruler-only
Cetveli, bir kenarı $A$'dan, öbür kenarı $B$'den geçecek biçimde yerleştirin. $AB > 3$ cm olduğundan bu mümkündür. $A$'dan geçen kenar boyunca $\ell$ doğrusunu, $B$'den geçen kenar boyunca $m$ doğrusunu çizin. Sonra cetveli $AB$'yi bu kez öbür yöne eğik olarak kesecek, yine bir kenarı $A$'dan, öbür kenarı $B$'den geçecek biçimde yerleştirin; $A$'dan geçen $\ell'$ doğrusunu ve $B$'den geçen $m'$ doğrusunu çizin. $\ell$, $m'$'yü $X$'te; $m$, $\ell'$'yü $Y$'de kessin. $AXBY$ dörtgeninde $AX$, $\ell$ üzerinde ve $BY$, $m$ üzerindedir, bunlar paraleldir; $XB$, $m'$ üzerinde ve $YA$, $\ell'$ üzerindedir, bunlar da paraleldir. Demek ki $AXBY$ bir paralelkenardır. Bir kenar boyunca $XY$ doğrusunu çizin. @thm:pgm-properties (c) gereği bu doğru $AB$'yi orta noktasında keser.
:::
