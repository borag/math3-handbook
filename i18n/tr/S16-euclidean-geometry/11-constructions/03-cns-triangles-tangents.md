---
title: Üçgenler ve teğetler
source: content/S16-euclidean-geometry/11-constructions/03-cns-triangles-tangents.md
source_hash: "4e016b5f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Verilerinden bir üçgen

@prop:cns-sss-exists önermesi üç kenardan bir üçgen çizer. Başka iki veri grubu da bir üçgeni belirler. Bölüm 2 ve 3'teki eşlik kuralları, bu verilerle çizilen bütün üçgenlerin birbirine eş olduğunu söyler.

::: proposition prop:cns-sas-asa (KAK ve AKA verilerinden bir üçgen)
(a) $b, c > 0$ olsun ve $0^\circ < \alpha < 180^\circ$ olsun. $AC = b$, $AB = c$ ve $\angle A = \alpha$ olan bir $ABC$ üçgeni vardır ve bu koşulları sağlayan herhangi iki üçgen eştir.

(b) $a > 0$ olsun ve $\beta + \gamma < 180^\circ$ olacak biçimde $\beta, \gamma > 0$ olsun. $BC = a$, $\angle B = \beta$ ve $\angle C = \gamma$ olan bir $ABC$ üçgeni vardır ve bu koşulları sağlayan herhangi iki üçgen eştir.
:::

::: proof
(a) Bir $AX$ ışını çizin ve büyüklüğü $\alpha$ olan verilmiş bir açıyı @prop:cns-copy-angle ile kopyalayarak $\angle XAY = \alpha$ olan bir açı çizin. $AX$ ışını üzerinde $AB = c$ olacak biçimde $B$ noktasını, $AY$ ışını üzerinde $AC = b$ olacak biçimde $C$ noktasını işaretleyin. O zaman $ABC$ üçgeninin parçaları istenen gibidir. Böyle iki üçgen KAK eşlik kuralına göre eştir (@def:cgr-axiom-sas).

(b) Uzunluğu $a$ olan bir $BC$ doğru parçası çizin ve $BC$ doğrusunun bir tarafında $\angle CBX = \beta$ ve $\angle BCY = \gamma$ olacak biçimde $BX$ ve $CY$ ışınlarını çizin. $BC$ doğrusu, $BX$ ve $CY$ doğrularının kesenidir ve bu taraftaki iç açıların toplamı $\beta + \gamma < 180^\circ$ olur. Öklid'in beşinci postülatına göre (@thm:pll-euclid-fifth) iki doğru bu tarafta bir $A$ noktasında kesişir. O zaman $ABC$ üçgeninin parçaları istenen gibidir. Böyle iki üçgen AKA eşlik kuralına göre eştir (@thm:cgr-asa).
:::

$\beta + \gamma \ge 180^\circ$ ise iç açılar toplamı gereği üçgen yoktur. Şimdi verilerin iki kenar ve aralarında olmayan bir açı olduğunu düşünelim. O zaman üçüncü kenarın çemberi bir doğruyu iki noktada ya da bir noktada kesebilir ya da hiç kesmeyebilir; üçgenlerin sayısı da buna göre değişir.

::: example ex:cns-ssa (İki kenar ve başka bir açı)
$\angle A = 30^\circ$, $AB = 10$ ve $BC = 7$ olan bir $ABC$ üçgeni çizin. $A$ noktasında $30^\circ$'lik açıyı çizin ve bir kolu üzerinde $AB = 10$ olacak biçimde $B$ noktasını işaretleyin. $C$ noktası öbür kolun üzerinde, $B$'den uzaklığı 7 olan yerde olmalıdır. Bu yüzden merkezi $B$, yarıçapı 7 olan çemberi çizin (@fig:cns-ssa).

$F$, $B$ noktasından öbür kola indirilen dikmenin ayağı olsun. $ABF$ üçgeninin açıları $30^\circ$, $60^\circ$ ve $90^\circ$'dir ve hipotenüsü 10'dur, bu yüzden @prop:pyt-special gereğince $BF = 5$ olur. $5 < 7$ olduğundan çember $AF$ doğrusunu $C_1$ ve $C_2$ olmak üzere iki noktada keser (@prop:cir-line-distance) ve $FC_1 = FC_2 = \sqrt{49 - 25} = \sqrt{24} \approx 4.9$ olur. Ayrıca $AF = 5\sqrt3 \approx 8.7$ olduğundan iki nokta da kolun üzerindedir ve $A$'dan uzaklıkları $AC_1 \approx 3.8$ ve $AC_2 \approx 13.6$'dır. İki üçgen vardır: $ABC_1$ ve $ABC_2$. Bu üçgenler eş değildir.

$BC = 4$ için üçgen yoktur, çünkü $4 < 5$. $BC = 5$ için bir üçgen vardır ve bu üçgenin $C$ köşesinde dik açısı vardır. $BC = 12$ için yine yalnızca bir üçgen vardır: çemberin ikinci noktası kolun zıt ışını üzerindedir.
:::

::: figure fig:cns-ssa {fig=s16-cns-ssa width=0.65}
$A$'daki $30^\circ$'lik açı ve $AB = 10$. Merkezi $B$, yarıçapı 7 olan çember öbür kolu $C_1$ ve $C_2$'de keser, çünkü $BF = 5$ uzaklığı 7'den küçüktür.
:::

Bölüm 2'deki @pit:cgr-ssa uyarısının arkasındaki çizim budur: iki kenar ve aralarında olmayan bir açı her zaman bir üçgeni belirlemez.

## Üç noktadan geçen çember

$A$, $B$ ve $C$ doğrusal olmayan üç nokta olsun. @prop:cir-three-points gereğince $AB$ ve $BC$'nin orta dikmeleri, bu üç noktadan geçen tek çemberin $O$ merkezinde kesişir. Böylece çember üç adımda çizilir: @prop:cns-perp-bisector ile iki orta dikme, sonra merkezi $O$ olan ve $A$'dan geçen çember. Bölüm 9 bu çemberi her üçgen için kullanır.

## Teğetler

Merkezi $O$ olan bir çemberin $T$ noktasındaki teğeti, $T$'den geçen ve $OT$'ye dik olan doğrudur (@thm:cir-tangent-radius). Onu @prop:cns-perpendiculars (a) ile çizeriz. Çemberin dışındaki bir noktadan iki teğet vardır. Bölüm 8 bunların eşit olduğunu ispatladı, var olduklarını göstermeyi bu bölüme bıraktı.

::: theorem thm:cns-tangents (Dıştaki bir noktadan çizilen teğetler)
$P$, merkezi $O$ ve yarıçapı $r$ olan bir çemberin dışında bir nokta olsun ve $M$, $OP$'nin orta noktası olsun. Çapı $OP$ olan çember, verilen çemberi tam iki noktada keser: $T_1$ ve $T_2$. $PT_1$ ve $PT_2$ doğruları çembere teğettir ve $P$'den geçen tek teğetler bunlardır (@fig:cns-tangents).
:::

::: figure fig:cns-tangents {fig=s16-cns-tangents width=0.6}
Çapı $OP$ olan çember (kesikli), verilen çemberi $T_1$ ve $T_2$'de keser. $T_1$ ve $T_2$'deki açılar dik açıdır, bu yüzden $PT_1$ ve $PT_2$, $P$'den çizilen teğetlerdir.
:::

::: proof
Çapı $OP$ olan çemberin merkezi $M$'dir, yarıçapı $\frac12 OP$'dir ve merkezlerin uzaklığı $OM = \frac12 OP$'dir. $p = OP$ olsun; o zaman $p > r$ olur. Aksiyom 8'in koşulunu $r$ ve $\frac12 p$ yarıçapları ile $\frac12 p$ uzaklığı için kontrol edelim: $\frac12 p < r + \frac12 p$ doğrudur, $\frac12 p - r < \frac12 p$ doğrudur ve $r < p$ olduğundan $r - \frac12 p < \frac12 p$ doğrudur. @prop:cns-two-circles gereğince çemberlerin tam iki ortak noktası vardır: $T_1$ ve $T_2$.

$T_1$ noktası çapı $OP$ olan çemberin üzerindedir ve $O$ ya da $P$ değildir, bu yüzden @cor:cir-semicircle (a) gereğince $\angle O T_1 P = 90^\circ$ olur. Böylece $P T_1$ doğrusu, $O T_1$ yarıçapına ucunda diktir ve @thm:cir-tangent-radius (a) gereğince bir teğettir. Aynısı $T_2$ için de geçerlidir.

Tersine, $P$'den geçen bir teğet çembere $T$'de değsin. @thm:cir-tangent-radius (b) gereğince $\angle OTP = 90^\circ$ olur ve @cor:cir-semicircle (b) gereğince $T$, çapı $OP$ olan çemberin üzerindedir. Yani $T$, iki çemberin ortak noktasıdır ve $T = T_1$ ya da $T = T_2$'dir.
:::

Böylece @thm:cir-equal-tangents teoremindeki iki teğet her zaman vardır ve başka teğet yoktur. O teoreme göre $PT_1 = PT_2$'dir ve $O T_1 P$ üçgeninde Pisagor bağıntısı ile her teğet parçasının uzunluğu $\sqrt{OP^2 - r^2}$'dir.

::: check chk:cns-triangles-tangents
1. $BC = 6$, $\angle B = 100^\circ$ ve $\angle C = 85^\circ$ olan bir üçgen çizin. Ne sorun çıkar?
2. @ex:cns-ssa örneğinde $BC = 10$ için kaç üçgen vardır?
3. Bir $P$ noktası, yarıçapı 5 cm olan bir çemberin merkezinden 13 cm uzaklıktadır. $P$'den çizilen teğet parçalarının uzunluğu kaçtır?
:::
