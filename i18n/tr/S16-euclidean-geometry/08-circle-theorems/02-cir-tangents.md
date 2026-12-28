---
title: Teğetler
source: content/S16-euclidean-geometry/08-circle-theorems/02-cir-tangents.md
source_hash: "19da5f45"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@cor:cir-line-twice gereği bir doğru, bir çemberi iki noktada keser, tek bir noktada keser ya da hiç kesmez. Bu üç durumun adları vardır.

::: definition def:cir-tangent (Kesen ve teğet)
Bir çemberi iki noktada kesen doğruya çemberin **kesen**i denir. Bir çemberle tek bir ortak noktası olan doğruya **çembere teğet** denir. Ortak noktaya değme noktası denir ve doğrunun çembere orada değdiğini söyleriz.
:::

Düz bir yoldaki tekerlek bir teğeti gösterir: yol, tekerleğe aksın tam altındaki bir noktada değer. Yol, aşağıyı gösteren jant teline diktir. İlk teorem bunun her zaman olduğunu söyler.

::: theorem thm:cir-tangent-radius (Teğet, yarıçapa diktir)
$P$, merkezi $O$ olan bir çemberin bir noktası olsun ve $\ell$, $P$'den geçen bir doğru olsun.

(a) $\ell \perp OP$ ise $\ell$, çembere $P$'de teğettir.

(b) $\ell$, çembere $P$'de teğet ise $\ell \perp OP$.
:::

@fig:cir-tangent teoremin iki kısmını gösteriyor.

::: figure fig:cir-tangent {fig=s16-cir-tangent width=0.85}
(a) $\ell$ doğrusu $OP$'ye diktir. $\ell$'nin $P$'den başka her $Q$ noktası için $OQ > OP$ olur, bu yüzden $Q$ çemberin dışındadır. (b) $\ell$ doğrusu $OP$'ye dik değildir. $FQ = FP$ olan $Q$ noktası, $\ell$'nin çember üzerindeki ikinci noktasıdır.
:::

::: proof
(a) Burada $P$, $O$'dan $\ell$'ye indirilen dikmenin ayağıdır (@fig:cir-tangent (a)). $\ell$'nin $P$'den farklı her $Q$ noktası için @thm:iso-shortest bize $OQ > OP = r$ verir. Yani $Q$ çemberin dışındadır ve $\ell$ çemberi yalnızca $P$'de keser.

(b) Karşıt tersini ispatlarız: $\ell$, $OP$'ye dik değilse $\ell$ çemberi ikinci bir noktada keser. $\ell$ doğrusu $O$'dan geçiyorsa cetvel aksiyomuna göre $OP$'nin zıt ışınında $OQ = r$ olan bir $Q$ noktası vardır ve $Q$, $\ell$'nin çember üzerindeki ikinci noktasıdır. $\ell$ doğrusu $O$'dan geçmiyorsa $F$, $O$'dan $\ell$'ye indirilen dikmenin ayağı olsun (@fig:cir-tangent (b)). $\ell$, $OP$'ye dik olmadığı için $F \ne P$ olur. Cetvel aksiyomuna göre $\ell$ üzerinde, $F$'nin $P$ ile $Q$ arasında olduğu ve $FQ = FP$ olan bir $Q$ noktası vardır. $OFP$ ve $OFQ$ üçgenlerinin ortak kenarı $OF$'dir, $F$'de dik açıları vardır ve $FP = FQ$'dur. KAK eşlik kuralına göre eştirler, bu yüzden $OQ = OP = r$ olur. Yani $P$'den farklı $Q$ noktası çember üzerindedir.
:::

@thm:prf-perpendicular-unique gereği $P$'den geçen ve $OP$'ye dik olan tek bir doğru vardır, bu yüzden bir çemberin her noktasında tek bir teğeti vardır. (a) maddesinin ispatı, teğetin $P$'den başka her noktasının çemberin dışında olduğunu da gösterir. Sonraki not, çemberin teğetinin hangi tarafında kaldığını söyler.

::: remark rem:cir-one-side (Çember, her teğetin bir tarafında kalır)
$\ell$, $P$'deki teğet olsun. Çemberin $P$'den farklı her $Q$ noktası, $\ell$'nin $O$ merkeziyle aynı tarafındadır. Gerçekten, $OQ$ doğru parçasının $Q$'dan farklı her $X$ noktası için $OX < OQ = r$ olur, bu yüzden $X$ çemberin içindedir ve $\ell$ üzerinde değildir. $Q$ noktası da $Q \ne P$ olduğundan $\ell$ üzerinde değildir. Yani $OQ$ doğru parçası $\ell$'yi kesmez ve Aksiyom 3 (b) gereği $Q$, $O$'nun tarafındadır.
:::

## Merkezden uzaklık

Bir doğrunun kesen mi teğet mi olduğu yalnızca merkezden uzaklığına bağlıdır (@def:iso-distance-to-line).

::: proposition prop:cir-line-distance (Bir doğru ve bir çember)
$d$, $O$ merkezinden bir $\ell$ doğrusuna olan uzaklık olsun.

(a) $d > r$ ise doğru çemberi kesmez.

(b) $d = r$ ise doğru çembere teğettir.

(c) $d < r$ ise doğru çemberin kesenidir.
:::

::: proof
$F$, $O$'dan $\ell$'ye indirilen dikmenin ayağı olsun, yani $OF = d$. @thm:iso-shortest gereği $\ell$'nin her $Q$ noktası için $OQ \ge d$ olur.

(a) $\ell$'nin her noktası $O$'dan en az $d > r$ uzaktadır, bu yüzden çemberin dışındadır.

(b) $F$ noktası çember üzerindedir ve $\ell \perp OF$'dir. @thm:cir-tangent-radius (a) gereği $\ell$, $F$'deki teğettir.

(c) $t = \sqrt{r^2 - d^2}$ olsun, bu pozitif bir sayıdır. Cetvel aksiyomuna göre $\ell$ üzerinde, $F$'nin aralarında olduğu ve $FQ_1 = FQ_2 = t$ olan iki nokta $Q_1$ ve $Q_2$ vardır. $d = 0$ ise $F = O$ olur ve $OQ_1 = OQ_2 = t = r$ olur. $d > 0$ ise $OFQ_1$ üçgeninin $F$'de dik açısı vardır ve Pisagor bağıntısına (Bölüm 7) göre $OQ_1^2 = d^2 + t^2 = r^2$ olur. Aynı şekilde $OQ_2 = r$ olur. Yani $\ell$ çemberi $Q_1$ ve $Q_2$ noktalarında keser.
:::

Çemberin içindeki bir $X$ noktasının $O$'ya uzaklığı $r$'den küçüktür, bu yüzden $X$'ten geçen her doğrunun $O$'ya uzaklığı en çok $OX < r$ olur. (c) gereği bir çemberin içindeki bir noktadan geçen her doğru bir kesendir ve @lem:cir-inside gereği nokta, doğrunun çemberi kestiği iki noktanın arasında yer alır.

## Bir noktadan iki teğet

Bir çemberin dışındaki $P$ noktasından çembere iki teğet çizebiliriz. Bunların var olduğu, Bölüm 11'deki çember aksiyomundan çıkar. Burada böyle iki teğetin ortak özelliğini ispatlarız.

::: theorem thm:cir-equal-tangents (Bir noktadan çizilen iki teğet)
$P$, merkezi $O$ olan bir çemberin dışında bir nokta olsun ve $P$'den çizilen iki farklı teğet çembere $A$ ve $B$ noktalarında değsin. O zaman

(a) $PA = PB$;

(b) $\angle APO = \angle BPO$ ve $\angle AOP = \angle BOP$;

(c) $PO$ doğrusu, $AB$ kirişinin orta dikmesidir.
:::

@fig:cir-equal-tangents iki teğeti ve bunların yarıçaplarla oluşturduğu deltoidi gösteriyor.

::: figure fig:cir-equal-tangents {fig=s16-cir-equal-tangents width=0.6}
$P$'den çizilen teğetler çembere $A$ ve $B$'de değer. $OAP$ ve $OBP$ dik üçgenleri eştir, bu yüzden $PA = PB$ olur ve $OAPB$ bir deltoittir.
:::

::: proof
@thm:cir-tangent-radius (b) gereği $\angle OAP = \angle OBP = 90^\circ$ olur (@fig:cir-equal-tangents). $OAP$ ve $OBP$ dik üçgenlerinin ortak hipotenüsü $OP$'dir ve dik kenarları eşittir: $OA = OB = r$. DHK kuralı (@thm:iso-rhs) gereği $O \to O$, $A \to B$, $P \to P$ eşlemesiyle $\triangle OAP \cong \triangle OBP$ olur. Karşılıklı elemanların eşitliği (a) ve (b) maddelerini verir. (c) için $P$ ve $O$ noktalarının ikisi de $A$ ve $B$'den eşit uzaklıktadır ve $P \ne O$'dur. @thm:iso-perp-bisector gereği ikisi de $AB$'nin orta dikmesi üzerindedir, bu yüzden $PO$ doğrusu bu orta dikmedir.
:::

$PA$ ve $PB$ doğru parçaları, $P$'den çizilen teğet doğru parçalarıdır. Yani teorem şunu söyler: bir noktadan bir çembere çizilen iki teğet doğru parçası eşittir.

::: example ex:cir-tangent-lengths (Üç kenara değen bir çember)
$ABC$ üçgeninde $AB = 7$, $BC = 8$ ve $CA = 9$ olsun. Bir çember üç kenara $BC$ üzerindeki $D$, $CA$ üzerindeki $E$ ve $AB$ üzerindeki $F$ noktalarında değiyor. Böyle bir çemberin var olduğunu Bölüm 9 gösterir. $x = AE = AF$, $y = BF = BD$ ve $z = CD = CE$ olsun; çiftlerin eşitliği @thm:cir-equal-tangents (a) ile gelir. O zaman $x + y = 7$, $y + z = 8$ ve $z + x = 9$ olur. Taraf tarafa toplarsak $2(x + y + z) = 24$ olur, yani $x + y + z = 12$. Buradan $z = 12 - 7 = 5$, $x = 12 - 8 = 4$ ve $y = 12 - 9 = 3$ bulunur.
:::

::: pitfall pit:cir-touch-cross (Diğer eğrilere teğetler)
Çemberle tek ortak noktası olan bir doğru, @rem:cir-one-side gereği çembere değen ama onun içinden geçmeyen doğruyla aynıdır. Diğer eğrilerde bu iki fikir farklıdır. $x = 1$ doğrusu $y = x^2$ parabolüyle yalnızca $(1, 1)$ noktasında kesişir ama parabolü orada keser ve S15'teki anlamda bir teğet değildir. Tek ortak nokta tanımını çemberden başka eğriler için kullanmayın.
:::

::: check chk:cir-tangents
1. $P$'den çizilen bir teğet, yarıçapı 5 olan bir çembere $A$'da değiyor ve $PA = 12$. $PO$'yu bulun.
2. Bir çemberin yarıçapı 4'tür. Merkezine uzaklığı 3 olan bir doğruyla kaç ortak noktası vardır? Uzaklık 4 ise? Uzaklık 5 ise?
3. $P$'den çizilen teğetler, merkezi $O$ olan bir çembere $A$ ve $B$'de değiyor ve $\angle AOB = 130^\circ$. $\angle APB$ açısını bulun.
:::
