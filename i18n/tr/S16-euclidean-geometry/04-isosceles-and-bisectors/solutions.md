---
title: Çözümler
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/solutions.md
source_hash: "ceb10649"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:iso-converse
1. $\angle X = \angle Z$, bu yüzden bu açıların karşısındaki kenarlar eşittir: $YZ = XY$. $\angle Y = 180^\circ - 144^\circ = 36^\circ$.
2. $180^\circ - 2 \cdot 35^\circ = 110^\circ$.
3. $4x + 40 = 180$, yani $x = 35$ ve açılar $70^\circ$, $70^\circ$ ve $40^\circ$'dir. İki açı eşit olduğu için üçgen, @thm:iso-converse gereği ikizkenardır.
4. @prop:iso-apex-line gereği $\angle A$'nın açıortayı, $BC$'nin orta noktasından geçen doğrudur ve $BC$'ye diktir. Bu yüzden $BD = 5$ cm ve $\angle ADB = 90^\circ$.
:::

::: answer chk:iso-larger-side
1. $\angle C = 180^\circ - 72^\circ - 54^\circ = 54^\circ$. En büyük açı $\angle A$'dır, bu yüzden en uzun kenar $BC$'dir. $\angle B = \angle C$ olduğu için $AC$ ve $AB$ kenarları eşittir.
2. 8 olan kenarın karşısındaki açı.
3. $KL = LM$, bu yüzden $\angle M = \angle K$ ($KL$ ve $LM$'nin karşısındaki açılar). En uzun kenar $KM = 9$'dur, bu yüzden en büyük açı $\angle L$'dir.
:::

::: answer chk:iso-triangle-inequality
1. Evet: $6 + 7 = 13 > 12$. Hayır: $6 + 7 = 13$, 13'ten büyük değildir.
2. $7 - 3 < x < 7 + 3$, yani $x$, 5, 6, 7, 8 ya da 9'dur.
3. $AB + BC = AC$, bu yüzden üç nokta doğrusaldır ve $B$, $A$ ile $C$ arasındadır.
:::

::: answer chk:iso-shortest
1. Hayır: @thm:iso-shortest gereği $P$'den $\ell$'ye giden her doğru parçası en az 5 cm uzunluğundadır. Hayır: yalnızca dikme ayağına giden doğru parçası 5 cm'dir, diğerleri daha uzundur.
2. Evet, DHK kuralıyla (@thm:iso-rhs).
3. Evet, KAK ile: dik açı iki dik kenarın arasındadır. Birinin 5 olan dik kenarını ötekinin 5 olan dik kenarıyla eşleyin.
:::

::: answer chk:iso-perp-bisector
1. $MA = 5$ cm ve @thm:iso-perp-bisector gereği $\angle PMA = 90^\circ$.
2. Merkezi $O$, yarıçapı 3 cm olan çember.
3. $90^\circ$, çünkü $PQ$ doğrusu $AB$'nin orta dikmesidir (@cor:iso-two-points).
:::

::: answer chk:iso-angle-bisector
1. 4 cm, @thm:iso-angle-bisector (a) gereği.
2. $35^\circ$. Açı $90^\circ$'den küçüktür, bu yüzden dikme ayakları kolların üzerindedir (@exr:iso-feet-on-arms) ve @thm:iso-angle-bisector (b) gereği $P$ açıortay üzerindedir.
3. Dikme ayaklarının kolların üzerinde olduğunu göstermek için: bir üçgen hem dik açıya hem geniş açıya sahip olamaz.
:::

## Alıştırmalar

::: solution exr:iso-find-angles
(a) $\angle R = 180^\circ - 40^\circ - 70^\circ = 70^\circ = \angle Q$. $Q$ ve $R$'nin karşısındaki kenarlar eşittir: $PR = PQ$ (@thm:iso-converse).

(b) $2\angle C + 2\angle C + \angle C = 180^\circ$, yani $\angle C = 36^\circ$ ve $\angle A = \angle B = 72^\circ$. $A$ ve $B$'nin karşısındaki kenarlar eşittir: $BC = AC$.

(c) $\angle X = 180^\circ - 120^\circ = 60^\circ$ (komşu bütünler açılar), bu yüzden $\angle Z = 60^\circ$. Üç açı da eşittir ve üçgen, @cor:iso-equilateral gereği eşkenardır.
:::

::: solution exr:iso-order-sides
(a) $\angle C = 70^\circ$. @thm:iso-larger-side gereği kenarların sırası, karşılarındaki açıların sırasıdır: $BC < AC < AB$.

(b) $DE$'nin karşısındaki açı $\angle F$, $EF$'nin karşısındaki $\angle D$, $DF$'nin karşısındaki $\angle E$'dir. Yani $\angle F < \angle D < \angle E$.
:::

::: solution exr:iso-which-lengths
(a) Hayır, $4 + 5 < 10$. Bu uzaklıklara sahip üç nokta yoktur, çünkü bütün noktalar için $AB + BC \ge AC$'dir. (b) Evet, $6 + 6 > 11$. (c) Hayır, $1.5 + 2.5 = 4$: noktalar doğrusaldır ve diğerlerine 1.5 ve 2.5 uzaklıkta olan nokta onların arasındadır. (d) Evet, $7 + 24 > 25$.
:::

::: solution exr:iso-isosceles-third
@cor:iso-difference gereği $9 < x < 21$, yani $x$, 10'dan 20'ye kadar olan 11 sayıdan biridir. Üçgen ikizkenarsa $x$, 6 ya da 15'tir ve yalnızca 15'e izin vardır. Çevre uzunluğu $6 + 15 + 15 = 36$ cm'dir.
:::

::: solution exr:iso-locus-words
(a) Noktalar hem $AB$'nin orta dikmesi üzerinde hem de $A$ merkezli, yarıçapı 5 cm olan çember üzerindedir. Böyle iki nokta vardır, $AB$'nin her iki tarafında birer tane, her biri $AB$'nin orta noktasına 4 cm uzaklıkta (Pisagor bağıntısıyla $\sqrt{25 - 9} = 4$).

(b) $\ell$'ye paralel, her iki tarafında birer tane olan ve her biri $\ell$'ye 2 cm uzaklıkta bulunan iki doğru.

(c) Dik açının açıortayı, köşesi hariç, @thm:iso-angle-bisector ve @exr:iso-feet-on-arms gereği.
:::

::: solution exr:iso-true-false
(a) Doğru: iki açı eşittir (@thm:iso-converse). (b) Doğru: $AB$, $\angle C$'nin karşısındadır ve $AC$, $\angle B$'nin karşısındadır (@thm:iso-larger-side). (c) Doğru, @cor:iso-longest-side gereği. (d) Yanlış: en büyük açı en uzun kenarın, yani 5'in karşısındadır.
:::

::: solution exr:iso-distance-numbers
(a) Hayır: $P$'den $\ell$'ye giden her doğru parçası en az 6 cm uzunluğundadır (@thm:iso-shortest). 6 cm için bir nokta vardır: dikme ayağı $F$. 10 cm için iki nokta vardır, $F$'nin her iki tarafında birer tane (@ex:iso-rhs-use bunların $F$'ye eşit uzaklıkta olduğunu gösterir).

(b) $FQ = \sqrt{10^2 - 6^2} = 8$ cm.
:::

::: solution exr:iso-apex-bisector
$X$, $AB$'ye zıt ışın üzerinde olsun; böylece $\angle XAC$, $A$'daki dış açıdır. $AY$ onun açıortayı olsun ve $AY \parallel BC$ olsun. O zaman @thm:pll-parallel-alternate gereği $\angle YAC = \angle C$ (iç ters açılar) ve $\angle XAY = \angle B$ (yöndeş açılar). $\angle XAY = \angle YAC$ olduğu için $\angle B = \angle C$ bulunur ve @thm:iso-converse gereği $AB = AC$'dir.
:::

::: solution exr:iso-equal-altitudes
$BEC$ ve $CFB$ üçgenlerinin $E$ ve $F$'de dik açıları, ortak hipotenüsleri $BC$ ve $BE = CF$ vardır. @thm:iso-rhs gereği, $B \leftrightarrow C$, $E \leftrightarrow F$, $C \leftrightarrow B$ eşlemesiyle eştirler. Yani $\angle ECB = \angle FBC$. $E$, $AC$ doğru parçası üzerinde ve $F$, $AB$ üzerinde olduğu için bu, $\angle C = \angle B$ demektir ve @thm:iso-converse gereği $AB = AC$'dir.
:::

::: solution exr:iso-converse-alt
$\angle B = \angle C$ olsun ve $AB \ne AC$ varsayalım; diyelim $AC > AB$ (öbür durum $B$ ile $C$ yer değiştirerek aynıdır). @thm:iso-larger-side (a) gereği $\angle B > \angle C$ olur ve bu bir çelişkidir. Yani $AB = AC$.

@thm:iso-larger-side (a) maddesinin ispatı Aksiyom 2'yi, taban açıları teoremini, dış açı eşitsizliğini ve Aksiyom 4 (c)'yi kullanır. @thm:iso-converse teoremini kullanmaz, bu yüzden yeni ispat döngüsel değildir.
:::

::: solution exr:iso-hypotenuse
@cor:iso-longest-side gereği $AB > AC$ ve $AB > BC$. $AB < AC + BC$ üçgen eşitsizliğidir. $AC < AB$ ve $BC < AB$ eşitsizliklerini toplamak $AC + BC < 2AB$ verir.
:::

::: solution exr:iso-cevian-shorter
$\angle ADB$ ve $\angle ADC$ açıları komşu bütünler açılardır, bu yüzden biri en az $90^\circ$'dir. $\angle ADB \ge 90^\circ$ ise bu açı $\triangle ADB$'nin en büyük açısıdır, bu yüzden @cor:iso-longest-side gereği $AB > AD$ olur (açı $90^\circ$ ise @thm:iso-larger-side gereği). $\angle ADC \ge 90^\circ$ ise aynı şekilde $AC > AD$ olur ve $AB > AC > AD$ bulunur.
:::

::: solution exr:iso-quadrilateral-diagonals
$OAB$, $OBC$, $OCD$ ve $ODA$ üçgenlerinde üçgen eşitsizliği $AB < OA + OB$, $BC < OB + OC$, $CD < OC + OD$ ve $DA < OD + OA$ verir. Toplayınca $p < 2(OA + OC) + 2(OB + OD) = 2(AC + BD)$ bulunur, çünkü $O$, $A$ ile $C$ arasında ve $B$ ile $D$ arasındadır.

$ABC$, $ACD$, $ABD$ ve $BCD$ üçgenlerinde: $AC < AB + BC$, $AC < CD + DA$, $BD < AB + DA$ ve $BD < BC + CD$. Toplayınca $2(AC + BD) < 2p$ bulunur.
:::

::: solution exr:iso-half-perimeter
$PAB$, $PBC$ ve $PCA$ üçgenlerinde üçgen eşitsizliği $PA + PB > AB$, $PB + PC > BC$ ve $PC + PA > CA$ verir. Toplayınca $2(PA + PB + PC) > AB + BC + CA$ bulunur.
:::

::: solution exr:iso-three-villages
$P \ne Q$ olan iki noktanın her birinin $A$, $B$ ve $C$'ye eşit uzaklıkta olduğunu varsayalım. @cor:iso-two-points gereği $PQ$ doğrusu hem $AB$'nin hem de $BC$'nin orta dikmesidir. Yani $AB$ ve $BC$ doğrularının ikisi de $PQ$'ye diktir ve ikisi de $B$'den geçer. @thm:pll-perpendicular-exists gereği böyle yalnızca bir doğru vardır, bu yüzden $A$, $B$ ve $C$ bir doğru üzerindedir. Bu, verilene aykırıdır.
:::

::: solution exr:iso-find-error
İlk cümle $m$'yi $P$'den geçirir. Bu, ispatlamak istediğimiz şeydir, bu yüzden ispat döngüseldir (@pit:prf-circular). Ayrıca ispat zaten verilen $PA = PB$'yi gösterir. Doğru bir ispat, @thm:iso-perp-bisector ispatının ikinci yarısıdır: $P$'yi orta nokta $M$'ye birleştirin, $\triangle PMA \cong \triangle PMB$ olduğunu KKK ile ispatlayın ve $PM \perp AB$ sonucuna varın.
:::

::: solution exr:iso-feet-on-arms
$P$ iç bölgede olduğu için Aksiyom 4 (c) gereği $\angle AOP < \angle AOB \le 90^\circ$'dir. $F = O$ ise $\angle AOP = 90^\circ$ olur ve bu yanlıştır. $F$, $OA$'ya zıt ışın üzerindeyse $\angle POF = 180^\circ - \angle AOP > 90^\circ$ olur ve $\triangle POF$'nin $F$'de dik açısı, $O$'da geniş açısı vardır; bu @thm:pll-angle-sum ile çelişir. Yani $F$, $OA$ ışını üzerindedir ve $F \ne O$.
:::

::: hint exr:iso-two-lines-locus
$F$ ve $G$, $\ell_1$ ve $\ell_2$ üzerindeki dikme ayakları olsun. Önce $PF = PG$ iken $F \ne O$ ve $G \ne O$ olduğunu gösterin. Sonra $OFP$ ve $OGP$ üçgenlerinde DHK kuralını kullanın.
:::

::: solution exr:iso-two-lines-locus
$F$ ve $G$, $P$'den $\ell_1$ ve $\ell_2$'ye indirilen dikmelerin ayakları olsun.

$OP$ doğrusu dört açıdan birini iki eş açıya ayırsın. $OP$ doğrusu iki zıt ışından oluşur. Bunlardan biri bir açıyı iki eş açıya ayırıyorsa, öbürü @thm:prf-vertical-angles gereği ters açısını iki eş açıya ayırır. Yani $OP$ ışını dört açıdan birini iki eş açıya ayırır ve @thm:iso-angle-bisector (a) gereği $PF = PG$ olur.

Tersine, $PF = PG$ olsun. $P$ iki doğrunun da üzerinde değildir: $P$, $\ell_1$ üzerinde olsaydı $PF = 0 = PG$ olurdu ve $P$ iki doğru üzerinde de olurdu, yani $P = O$ olurdu. Demek ki $P$, dört açıdan birinin iç bölgesindedir. Bu açının kolları $\ell_1$ üzerindeki $r_1$ ve $\ell_2$ üzerindeki $r_2$ olsun, ölçüsü $\theta$ olsun ve $a$, $r_1$ ile $OP$ ışını arasındaki açı olsun. Aksiyom 4 (c) gereği $OP$ ışını ile $r_2$ arasındaki açı $\theta - a$'dır. $F$, $r_1$ üzerindeyse $\angle FOP = a$; $F$ zıt ışın üzerindeyse $\angle FOP = 180^\circ - a$'dır (komşu bütünler açılar). Aynı şekilde $\angle GOP$, $\theta - a$ ya da $180^\circ - \theta + a$'dır.

Dikme ayakları $O$'dan farklıdır: $F = O$ ise $PG = PF = PO$ olur, bu yüzden @thm:iso-shortest gereği $G = O$ olur ve iki doğru da $O$'da $OP$'ye dik olur; bu @thm:prf-perpendicular-unique ile çelişir. Bu yüzden $OFP$ ve $OGP$ dik üçgenleri vardır. Ortak hipotenüsleri $OP$'dir ve $PF = PG$'dir, bu yüzden @thm:iso-rhs gereği eştirler ve $\angle FOP = \angle GOP$ olur. Dört durumdan ikisi $\theta = 180^\circ$ verir ve bu yanlıştır. Diğer ikisi $a = \theta - a$ ve $180^\circ - a = 180^\circ - \theta + a$ verir. İkisi de $\theta = 2a$ der, bu yüzden $OP$ ışını $r_1$ ile $r_2$ arasındaki açıyı iki eş açıya ayırır.
:::

::: hint exr:iso-inside-point
Üçgen eşitsizliğini iki kez kullanın: $\triangle PDC$'de ve $\triangle BAD$'de.
:::

::: solution exr:iso-inside-point
$\triangle PDC$'de $PC < PD + DC$. Yani
$$PB + PC < PB + PD + DC = BD + DC,$$
çünkü $P$, $B$ ile $D$ arasındadır. $\triangle BAD$'de $BD < BA + AD$. Yani
$$BD + DC < BA + AD + DC = AB + AC,$$
çünkü $D$, $A$ ile $C$ arasındadır. İkisi birlikte $PB + PC < AB + AC$ verir. Bu, Öklid'in I.21 önermesidir.
:::

::: hint exr:iso-ssa-larger
$AC < DF$ ise $DF$ ışını üzerinde $DG = AC$ olacak şekilde $G$ seçin ve $\triangle EGF$'ye bakın.
:::

::: solution exr:iso-ssa-larger
$AC = DF$ ise üçgenler KAK ile eştir. $AC \ne DF$ varsayalım; diyelim $AC < DF$ (öbür durum üçgenler yer değiştirerek aynıdır). $DF$ ışını üzerinde $DG = AC$ olacak şekilde $G$ seçin; o zaman $G$, $D$ ile $F$ arasındadır. KAK ile $\triangle ABC \cong \triangle DEG$, yani $EG = BC = EF$. İkizkenar $\triangle EGF$'de $\angle EGF$ ve $\angle EFG$ taban açıları eşittir ve toplamları $180^\circ$'den küçüktür, bu yüzden $\angle EGF < 90^\circ$. Yani $\angle EGD = 180^\circ - \angle EGF > 90^\circ$ ve $\triangle DEG$'de bu açının karşısındaki $DE$ kenarı en uzundur (@cor:iso-longest-side): $DE > EG$. Bu, $AB > BC$ demektir ve $BC \ge AB$ ile çelişir. Yani $AC = DF$.
:::

::: hint exr:iso-polygon-inequality
$n$ üzerinden tümevarım kullanın ve herhangi üç nokta için $AB + BC \ge AC$ eşitsizliğinden yararlanın.
:::

::: solution exr:iso-polygon-inequality
$n = 2$ için iki taraf da $A_1A_2$'dir. İddianın $n$ nokta için doğru olduğunu varsayın ve $n + 1$ nokta alın. $A_1, \ldots, A_n$ için iddia gereği
$$A_1A_n \le A_1A_2 + \cdots + A_{n-1}A_n.$$
Herhangi üç nokta için $A_1A_{n+1} \le A_1A_n + A_nA_{n+1}$: noktalar doğrusal değilse bu üçgen eşitsizliğidir, doğrusalsa cetvelden (Aksiyom 2) çıkar. Böylece
$$A_1A_{n+1} \le A_1A_2 + \cdots + A_{n-1}A_n + A_nA_{n+1}.$$
:::

::: hint exr:iso-heron-reflection
$B$'yi $\ell$'ye göre yansıtın: $H$, $B$'den $\ell$'ye inen dikmenin ayağı ve $B'$, $HB$'ye zıt ışın üzerinde $HB' = HB$ olan nokta olsun. O zaman $\ell$ üzerindeki her $X$ için $XB = XB'$'dür.
:::

::: solution exr:iso-heron-reflection
$H$ ve $B'$ ipucundaki gibi olsun. $\ell$ doğrusu $BB'$'ye orta noktası $H$'de diktir, bu yüzden $BB'$'nin orta dikmesidir ve $\ell$ üzerindeki her $X$ için $XB = XB'$'dür (@thm:iso-perp-bisector). $A$ ve $B'$ noktaları $\ell$'nin farklı taraflarındadır, bu yüzden $AB'$ doğru parçası $\ell$'yi bir $X_0$ noktasında keser (Aksiyom 3). $\ell$ üzerindeki herhangi bir $X$ için
$$AX + XB = AX + XB' \ge AB' = AX_0 + X_0B' = AX_0 + X_0B,$$
olur. Eşitlik ancak ve ancak $X$ noktası $AB'$ doğru parçası üzerindeyse, yani $X = X_0$ ise geçerlidir. Demek ki en iyi nokta $X_0$'dır. $X_0$'da $X_0A$ ve $X_0B$ doğruları $\ell$ ile eşit açılar yapar: gelme açısı yansıma açısına eşittir.
:::

::: hint exr:iso-median-half-sum
$AM$'yi $M$'nin ötesine, $MD = AM$ olacak şekilde $D$'ye uzatın ve $\triangle AMB$ ile $\triangle DMC$'yi karşılaştırın.
:::

::: solution exr:iso-median-half-sum
$MA$'ya zıt ışın üzerinde $MD = MA$ olacak şekilde $D$ seçin. $AMB$ ve $DMC$ üçgenlerinde $MA = MD$, $MB = MC$ ve $M$'deki açılar eşittir (ters açılar, @thm:prf-vertical-angles). KAK ile eştirler, bu yüzden $DC = AB$. $C$ noktası $AD$ doğrusu üzerinde değildir, çünkü bu doğru $BC$ doğrusunu yalnızca $M$'de keser. $\triangle ACD$'de $AD < AC + CD$, yani $2AM < AC + AB$.
:::

::: hint exr:iso-hinge
$\triangle DEF$'yi $AB$ üzerine kopyalayın: $AB$'nin $C$ ile aynı tarafında, $\angle BAG = \angle EDF$ ve $AG = AC$ olan $G$'yi alın. Sonra $\angle GAC$'nin açıortayı $BC$'yi $K$'de kessin ve $KG = KC$ olduğunu gösterin.
:::

::: solution exr:iso-hinge
Aksiyom 4 (b) ve Aksiyom 2 gereği, $AB$ doğrusunun $C$ ile aynı tarafında, $\angle BAG = \angle D$ ve $AG = DF = AC$ olan $G$ noktasını seçin. $\angle BAG < \angle BAC$ olduğu için $AG$ ışını $\angle BAC$'nin iç bölgesindedir ve $G \ne C$. KAK ile $\triangle ABG \cong \triangle DEF$, yani $BG = EF$.

$\angle GAC$'nin açıortayı $\angle BAC$'nin iç bölgesindedir, bu yüzden $BC$ doğru parçasını bir $K$ noktasında keser. $AGK$ ve $ACK$ üçgenlerinde $AG = AC$, ortak kenar $AK$ ve $A$'da eşit açılar vardır, bu yüzden KAK ile eştirler ve $KG = KC$. O zaman
$$BC = BK + KC = BK + KG \ge BG = EF.$$
Eşitlik için $K$'nin $BG$ doğru parçası üzerinde olması gerekir. O zaman $G$, $BC$ doğrusu üzerinde, $KC$ ışınında ve $KG = KC$ olur, yani $G = C$ olur ve bu yanlıştır. Yani $BC > EF$.

Karşıt: $AB = DE$, $AC = DF$ ve $BC > EF$ ise $\angle A > \angle D$'dir. $\angle A = \angle D$ olsaydı KAK $BC = EF$ verirdi; $\angle A < \angle D$ olsaydı teorem $BC < EF$ verirdi. İkisi de $BC > EF$ ile çelişir.
:::

::: hint exr:iso-steiner-lehmus
$\angle B > \angle C$ varsayın. $DBC$ ve $ECB$ üçgenlerinde @exr:iso-hinge ile $CD > BE$ bulun. Sonra $BDFE$ bir paralelkenar olacak şekilde $F$'yi seçin (Bölüm 5); böylece $DF = BE$ ve $EF = BD = CE$ olur. $CEF$ ve $CDF$ üçgenlerinin $C$ ve $F$'deki açılarını karşılaştırın ve @thm:iso-larger-side ile $CD < DF = BE$ sonucunu çıkarın; bu bir çelişkidir.
:::
