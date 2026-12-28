---
title: Çözümler
source: content/S16-euclidean-geometry/08-circle-theorems/solutions.md
source_hash: "05a2a167"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cir-chords
1. 5. $O$'dan inen dikmenin ayağı $M$, kirişin orta noktasıdır, bu yüzden $MB = 12$ ve $OM^2 = 13^2 - 12^2 = 25$ olur.
2. @cor:cir-line-twice: bir doğru ile bir çemberin en çok iki ortak noktası vardır, yarıçap ne olursa olsun.
3. 9 cm, @prop:cir-equal-chords ile.
:::

::: answer chk:cir-tangents
1. $PO = 13$. $OAP$ üçgeninin $A$'da bir dik açısı vardır (@thm:cir-tangent-radius), bu yüzden $PO^2 = 5^2 + 12^2 = 169$ olur.
2. @prop:cir-line-distance gereği sırasıyla iki, bir ve sıfır ortak nokta.
3. $50^\circ$. $OAPB$ deltoidinin $A$ ve $B$'deki açıları dik açıdır ve dört açısının toplamı $360^\circ$ olur, bu yüzden $\angle APB = 360^\circ - 90^\circ - 90^\circ - 130^\circ$ bulunur.
:::

::: answer chk:cir-inscribed
1. @thm:cir-inscribed gereği büyük yay üzerinde $70^\circ$, küçük yay üzerinde $110^\circ$.
2. $56^\circ$. @cor:cir-semicircle gereği $\angle ACB = 90^\circ$ olur, bu yüzden $\angle ABC = 90^\circ - 34^\circ$ bulunur.
3. 3\. durumda merkez $ABC$ üçgeninin içinde değildir. Bu yüzden üçgenin $A$, $B$ ve $C$'deki açıları taban açılarının toplamı değildir ve 2. durumdaki hesap geçerli olmaz.
:::

::: answer chk:cir-cyclic
1. @thm:cir-cyclic gereği $\angle C = 180^\circ - 75^\circ = 105^\circ$ ve $\angle D = 180^\circ - 110^\circ = 70^\circ$.
2. Evet. Deltoit dışbükeydir ve $\angle B + \angle D = 90^\circ + 90^\circ = 180^\circ$ olur, bu yüzden @thm:cir-cyclic-converse gereği ($B$, $D$ çiftine uygulanarak) kirişler dörtgenidir.
3. @thm:cir-tangent-chord gereği öbür tarafta $40^\circ$, @thm:cir-cyclic ispatındaki gibi aynı tarafta $180^\circ - 40^\circ = 140^\circ$.
:::

::: answer chk:cir-power
1. @thm:cir-intersecting-chords gereği $PD = 6 \cdot 4 / 3 = 8$.
2. @prop:cir-tangent-secant gereği $\sqrt{5 \cdot 20} = 10$.
3. @prop:cir-power gereği kuvvet $3^2 - 5^2 = -16$ ve $PA \cdot PB = 16$ olur.
:::

## Alıştırmaların çözümleri

::: solution exr:cir-chord-numbers
@thm:cir-chord-perp gereği $O$'dan inen dikme kirişi orta noktasında keser, bu yüzden Pisagor bağıntısıyla $r^2 = d^2 + (c/2)^2$ olur.

(a) $d^2 = 169 - 25 = 144$, yani $d = 12$.

(b) $(c/2)^2 = 625 - 49 = 576$, yani $c/2 = 24$ ve $c = 48$.

(c) $r^2 = 36 + 64 = 100$, yani $r = 10$.
:::

::: solution exr:cir-words
(a) Doğru: çap, uçları çember üzerinde olan bir doğru parçasıdır.

(b) Doğru, çembere teğetin tanımı ile (@def:cir-tangent).

(c) Doğru, @thm:cir-chord-perp (a) ile.

(d) Yanlış. Aynı küçük yayı görüyorlarsa çevre açı, merkez açının yarısıdır (@thm:cir-inscribed).

(e) Yanlış. Kare olmayan bir eşkenar dörtgen kirişler dörtgeni değildir (@ex:cir-rectangle-cyclic). Kirişler dörtgeni olan paralelkenarlar yalnızca dikdörtgenlerdir (@exr:cir-parallelogram).

(f) Doğru. Bir üçgenin köşeleri doğrusal değildir, bu yüzden @prop:cir-three-points uygulanır.
:::

::: solution exr:cir-angle-numbers
(a) @thm:cir-inscribed (a) gereği $\angle ACB = 42^\circ$. $D$ noktası, $AB$'nin $O$'ya göre öbür tarafındadır, bu yüzden @thm:cir-inscribed (b) gereği $\angle ADB = 180^\circ - 42^\circ = 138^\circ$.

(b) $\angle AOB = 2 \cdot 62^\circ = 124^\circ$ ve $\angle ADB = 180^\circ - 62^\circ = 118^\circ$.

(c) @cor:cir-semicircle gereği $\angle ACB = 90^\circ$, bu yüzden $\angle CBA = 90^\circ - 27^\circ = 63^\circ$.
:::

::: solution exr:cir-cyclic-numbers
(a) @thm:cir-cyclic gereği $\angle C = 180^\circ - 68^\circ = 112^\circ$ ve $\angle D = 180^\circ - 97^\circ = 83^\circ$.

(b) $2x + 3x = 180$, yani $x = 36$ ve açılar $72^\circ$ ile $108^\circ$ olur.

(c) $\angle ABC$ ve $\angle CBE$ açıları komşu bütünler açılardır, bu yüzden $\angle ABC = 106^\circ$ olur. Sonra $\angle D = 180^\circ - 106^\circ = 74^\circ$. $B$'deki dış açı, karşıdaki $D$ köşesindeki iç açıya eşittir.
:::

::: solution exr:cir-power-numbers
(a) @thm:cir-intersecting-chords gereği $8 \cdot 3 = 4 \cdot PD$, yani $PD = 6$.

(b) @prop:cir-tangent-secant gereği $PB = PA + AB = 16$, bu yüzden $PT^2 = 4 \cdot 16 = 64$ ve $PT = 8$.

(c) @prop:cir-secants gereği $3 \cdot 10 = 5 \cdot PD$, yani $PD = 6$ ve $CD = PD - PC = 1$.
:::

::: solution exr:cir-tangent-numbers
(a) $\angle OAP$ açısı bir dik açıdır (@thm:cir-tangent-radius), bu yüzden $PA^2 = 10^2 - 6^2 = 64$ ve $PA = 8$.

(b) $OAPB$ deltoidinin $A$ ve $B$'deki açıları dik açıdır, bu yüzden $\angle AOB \approx 360^\circ - 180^\circ - 73.7^\circ = 106.3^\circ$ olur. @exr:cir-tangent-angle bu kuralı ispatlar.
:::

::: solution exr:cir-diameter-longest
Her çapın uzunluğu $2r$'dir. $AB$, çap olmayan bir kiriş olsun. O zaman $O$, $AB$ doğrusu üzerinde değildir (@thm:cir-chord-perp ispatına bakın) ve $OAB$ bir üçgendir. Üçgen eşitsizliği (@thm:iso-triangle-inequality) gereği $AB < OA + OB = 2r$.
:::

::: solution exr:cir-parallel-chords
$ABDC$ dışbükey dörtgeninin kenarları $AB$, $BD$, $DC$ ve $CA$'dır ve dört köşesi çember üzerindedir, bu yüzden kirişler dörtgenidir. $A$ ve $D$'deki karşılıklı açıları $\angle BAC + \angle BDC = 180^\circ$ verir (@thm:cir-cyclic). $AB$ ve $CD$ doğruları paraleldir ve dışbükeylik gereği $B$ ile $D$, kesenleri $AC$'nin aynı tarafındadır. Bu yüzden karşı durumlu açıların toplamı $180^\circ$'dir: $\angle BAC + \angle ACD = 180^\circ$ (@thm:pll-parallel-alternate). Dolayısıyla $\angle ACD = \angle BDC$.

$B$ ve $D$ noktaları $AC$ doğrusunun aynı tarafındadır, bu yüzden @cor:cir-same-arc gereği $\angle ADC = \angle ABC$. $BC$ kesenine göre paralel doğrular $\angle ABC = \angle BCD$ eşit iç ters açılarını verir, çünkü $A$ ve $D$, $BC$'nin farklı taraflarındadır (@lem:pgm-diagonals). Yani $\angle ADC = \angle BCD$.

$ACD$ ve $BDC$ üçgenlerinin ortak kenarı $CD$'dir, $\angle ACD = \angle BDC$ ve $\angle ADC = \angle BCD$ olur. AKA eşlik kuralı (@thm:cgr-asa) ile, $A \to B$, $C \to D$, $D \to C$ eşlemesiyle eştirler. Yani $AC = BD$.
:::

::: solution exr:cir-tangent-angle
@thm:cir-equal-tangents (c) gereği $OP$ doğrusu $AB$'nin orta dikmesidir. Bu doğru $AB$'yi $Y$ orta noktasında kessin. $OAP$ dik üçgeninde $O$ ve $P$'deki açılar dardır, bu yüzden $A$'dan inen dikmenin ayağı $Y$, $O$ ile $P$ arasındadır. Öyle olmasaydı $AYO$ ve $AYP$ üçgenlerinden birinin $90^\circ$ ya da daha büyük iki açısı olurdu, bu da @cor:pll-one-obtuse ile çelişir. $Y$, $A$ ile $B$ arasında olduğundan hem $\angle AOB$ hem $\angle APB$ açısının içindedir, bu yüzden
$$\angle AOB + \angle APB = (\angle AOY + \angle YOB) + (\angle APY + \angle YPB).$$
$OAP$ ve $OBP$ dik üçgenlerinde dar açıların toplamı $90^\circ$'dir (@cor:pll-angle-facts), yani $\angle AOP + \angle APO = 90^\circ$ ve $\angle BOP + \angle BPO = 90^\circ$. Toplam $180^\circ$ olur.

$C$ büyük yay üzerindeyse $O$ ile aynı taraftadır, bu yüzden @thm:cir-inscribed (a) gereği $\angle ACB = \tfrac{1}{2}\angle AOB$ ve $\angle APB = 180^\circ - 2\angle ACB$ olur.
:::

::: solution exr:cir-pitot
Çember $AB$, $BC$, $CD$ ve $DA$ kenarlarına $K$, $L$, $M$ ve $N$ noktalarında değsin. @thm:cir-equal-tangents (a) gereği her köşeden çizilen iki teğet parçası eşittir: $AK = AN = a$, $BK = BL = b$, $CL = CM = c$ ve $DM = DN = d$. Her değme noktası kendi kenarı üzerindedir, bu yüzden $AB = a + b$, $CD = c + d$, $BC = b + c$ ve $DA = d + a$ olur. $AB + CD$ ve $BC + DA$ toplamlarının ikisi de $a + b + c + d$'ye eşittir.
:::

::: solution exr:cir-parallelogram
Bir paralelkenarın karşılıklı açıları eşittir, $\angle A = \angle C$ (@thm:pgm-properties). Kirişler dörtgeniyse $\angle A + \angle C = 180^\circ$ olur (@thm:cir-cyclic), bu yüzden $\angle A = \angle C = 90^\circ$ ve aynı biçimde $\angle B = \angle D = 90^\circ$ olur. Yani dikdörtgendir.

$ABCD$, $AB \parallel DC$ olan bir yamuk olsun. Bu yamuk dışbükeydir. Paralel doğrular, $AD$ ve $BC$ kesenlerinin aynı tarafındaki iç açılar olarak $\angle A + \angle D = 180^\circ$ ve $\angle B + \angle C = 180^\circ$ verir. $ABCD$ kirişler dörtgeniyse $\angle A + \angle C = 180^\circ$ olur, bu yüzden $\angle C = \angle D$ ve $\angle A = 180^\circ - \angle D = 180^\circ - \angle C = \angle B$ bulunur. Tersine, $\angle A = \angle B$ ise $\angle A + \angle C = \angle B + \angle C = 180^\circ$ olur ve @thm:cir-cyclic-converse gereği $ABCD$ kirişler dörtgenidir.
:::

::: solution exr:cir-median-right
$M$ noktası $AB$'nin orta noktasıdır, bu yüzden $MA = MB = \tfrac{1}{2}AB = MC$ olur. Yani $A$, $B$ ve $C$, merkezi $M$ ve yarıçapı $MA$ olan çember üzerindedir ve $AB$ bu çemberin bir çapıdır. @cor:cir-semicircle (a) gereği $\angle ACB = 90^\circ$.
:::

::: solution exr:cir-horizon
Kilometre cinsinden çalışın; $2R = 12\,742$ olur. @ex:cir-horizon içindeki gibi, $h$ yüksekliğinden ufka olan uzaklık $\sqrt{h(2R + h)}$'dir. Deniz feneri için $\sqrt{0.045 \cdot 12\,742.045} \approx \sqrt{573.4} \approx 23.9$ km. Gemi için $\sqrt{0.010 \cdot 12\,742.01} \approx \sqrt{127.4} \approx 11.3$ km. Fenerlerin arasındaki görüş doğrusu denizin üstünden geçmelidir. En büyük uzaklıkta doğru, iki lambanın ufkunun ortak bir noktasında denize değer, bu yüzden uzaklık yaklaşık $23.9 + 11.3 = 35.2$ km'dir.
:::

::: solution exr:cir-common-chord
Merkezler farklıdır: merkezleri aynı olan ve bir ortak noktası bulunan iki çemberin yarıçapı aynıdır, yani aynı çemberdir. $O_1$ merkezi $A$'ya ve $B$'ye eşit uzaklıktadır, çünkü ikisi de birinci çember üzerindedir. Aynısı $O_2$ için de geçerlidir. @thm:iso-perp-bisector gereği iki merkez de $AB$'nin orta dikmesi üzerindedir. İki farklı nokta bir doğruyu belirler, bu yüzden $O_1 O_2$ doğrusu bu orta dikmedir.
:::

::: solution exr:cir-altitudes
$\angle BEC$ ve $\angle BFC$ açıları dik açıdır, bu yüzden @cor:cir-semicircle (b) gereği $E$ ve $F$ noktaları çapı $BC$ olan çember üzerindedir. Dar açılı bir üçgende dikme ayakları kenarlar üzerindedir, bu yüzden $E$, $A$ ile $C$ arasında, $F$ de $A$ ile $B$ arasındadır.

$E$ ve $B$ noktaları $CF$ doğrusunun farklı taraflarındadır. Gerçekten, $F$, $A$ ile $B$ arasındadır, bu yüzden $A$ ve $B$ farklı taraflardadır ve $E$, $CA$ ışını üzerinde olduğundan $A$'nın tarafındadır. @thm:cir-cyclic ispatındaki gibi $\angle FEC + \angle FBC = 180^\circ$ olur. $\angle AEF$ ve $\angle FEC$ açıları komşu bütünler açılardır, bu yüzden $\angle AEF = 180^\circ - \angle FEC = \angle FBC = \angle ABC$.
:::

::: solution exr:cir-arc-locus
$M$, $AB$'nin orta noktası olsun. $M$ çemberin içindedir (@lem:cir-inside), bu yüzden $MP$ doğrusu bir kesendir ve çemberi $MP$ ışını üzerindeki bir $P'$ noktasında keser. $P'$ noktası, $AB$'nin $P$ ve $C$'nin bulunduğu tarafındadır (@lem:prf-ray-one-side), bu yüzden @cor:cir-same-arc gereği $\angle AP'B = \angle ACB = \angle APB$ olur. $P \ne P'$ ise biri $M$ ile öbürü arasındadır ve @thm:cir-cyclic-converse ispatındaki dış açı gerekçesi $P$ ve $P'$'deki açıların farklı olduğunu gösterir. Yani $P = P'$.
:::

::: solution exr:cir-tangent-chord-converse
$A$'daki teğet $AB$ doğrusu değildir, bu yüzden $AB$'nin iki tarafında da noktaları vardır. $T'$, $T$ tarafındaki bir nokta olsun. @thm:cir-tangent-chord gereği $\angle T'AB = \angle ACB = \angle TAB$. $AT$ ve $AT'$ ışınları $AB$ doğrusunun aynı tarafındadır ve $AB$ ile aynı açıyı yapar, bu yüzden Aksiyom 4 (b) ile aynı ışındırlar. Yani $T$, $A$'daki teğet üzerindedir.
:::

::: solution exr:cir-two-tangent-circles
$O_1$ ve $O_2$ merkezler olsun. $O_1 P$ ve $O_2 P$ yarıçaplarının ikisi de $\ell$'ye diktir (@thm:cir-tangent-radius) ve çemberler $\ell$'nin farklı taraflarındadır, bu yüzden $P$, $\ell$'ye dik tek bir $m$ doğrusu üzerinde $O_1$ ile $O_2$ arasındadır.

$AB$ doğrusu $m$ ise $A$ ve $B$'deki teğetlerin ikisi de $m$'ye diktir, bu yüzden paraleldir. Değilse $O_1 PA$ ve $O_2 PB$ üçgenleri ikizkenardır. $P$'deki açıları ters açılardır, bu yüzden eşittir ve taban açıları da eşittir: $\angle O_1 AP = \angle O_2 BP$. Bunlar, $O_1 A$ ve $O_2 B$ doğruları ile $AB$ kesenine göre iç ters açılardır, bu yüzden $O_1 A \parallel O_2 B$ olur (@thm:pll-alternate-parallel). $A$'daki teğet $O_1 A$'ya diktir, bu yüzden $O_2 B$'ye de diktir (@cor:pll-perp-to-parallel). $B$'deki teğet de $O_2 B$'ye diktir. Bir doğruya dik olan iki farklı doğru paraleldir (@cor:pll-corresponding-parallel), bu yüzden iki teğetin farklı doğrular olduğunu göstermek yeterlidir. $A$'daki teğet birinci çemberle yalnızca $A$'da kesişir ve $AB$ doğrusu bu çemberin $A$'dan farklı $P$ noktasını da içerir, bu yüzden $A$'daki teğet $AB$ doğrusu değildir. Hem $A$'dan hem $B$'den geçen doğru $AB$ doğrusudur, bu yüzden $A$'daki teğet $B$'den geçmez ve $B$'deki teğet değildir. Yani teğetler farklıdır ve paraleldir.
:::

::: solution exr:cir-all-isosceles
(a) @thm:cir-inscribed gereği bir çevre açının ölçüsü, gördüğü yayın ölçüsünün yarısıdır. Eşit $\angle BAP$ ve $\angle CAP$ açıları, $A$'yı içermeyen $BP$ ve $CP$ yaylarını görür, bu yüzden bu yayların ölçüleri eşittir. İkisi de $180^\circ$'den küçüktür, çünkü her açı $\angle A < 180^\circ$ açısının yarısıdır. Yani eşit $\angle BOP = \angle COP$ merkez açılı küçük yaylardır. @prop:cir-equal-chords gereği $PB = PC$ olur ve @thm:iso-perp-bisector gereği $P$, $BC$'nin orta dikmesi üzerindedir.

$A$'daki açıortay ile $BC$'nin orta dikmesi farklı doğrulardır. Aynı olsalardı $A$, $BC$'nin orta dikmesi üzerinde olurdu ve $AB = AC$ olurdu. İki farklı doğru en çok bir kez kesişir, bu yüzden $P$ onların kesiştiği noktadır, yani @pit:cgr-all-isosceles içindeki $P$ noktasıdır.

(b) $BC$ doğru parçası $AP$ doğrusunu $D$'de keser, bu yüzden $B$ ve $C$, $AP$ doğrusunun farklı taraflarındadır. İkisi de çember üzerindedir, bu yüzden $AP$ kirişiyle @thm:cir-cyclic ispatındaki gibi $\angle ABP + \angle ACP = 180^\circ$ olur. İkisi de dik açı olsaydı $ABP$ ve $ACP$ üçgenlerinin $B$ ve $C$'de dik açıları, $A$'da eşit açıları ve ortak kenarı $AP$ olurdu. AAK eşlik kuralı (@thm:pll-aas) gereği eş olurlardı ve $AB = AC$ olurdu.

(c) (b) gereği iki açıdan biri geniş, öbürü dardır. Noktaları $\angle ABP > 90^\circ > \angle ACP$ olacak biçimde adlandırın.

$E$ ayağı $B$ değildir, çünkü $\angle ABP \ne 90^\circ$. $E$, $BA$ ışını üzerinde olsaydı $PBE$ üçgeninin $E$'de bir dik açısı ve $B$'de geniş $\angle PBE = \angle PBA$ açısı olurdu, bu da @cor:pll-one-obtuse ile çelişir. Yani $E$, $BA$'nın zıt ışını üzerindedir: $AB$ doğrusu üzerinde $B$'nin ötesindedir, $AB$ kenarının dışındadır.

$F$ ayağı $C$ değildir, çünkü $\angle ACP \ne 90^\circ$ ve $A$ da değildir, çünkü $\angle PAC = \tfrac{1}{2}\angle A < 90^\circ$. $F$, $C$'nin ötesinde olsaydı $PCF$ üçgeninin $F$'de dik açısı ve $C$'de $\angle PCF = 180^\circ - \angle ACP > 90^\circ$ açısı olurdu. $F$, $A$'nın ötesinde olsaydı $PAF$ üçgeninin $F$'de dik açısı ve $A$'da $\angle PAF = 180^\circ - \angle PAC > 90^\circ$ açısı olurdu. İkisi de olanaksızdır, bu yüzden $F$, $A$ ile $C$ arasında, kenarın üzerindedir.

Yani yanlış ispatın 4. adımında $AC = AF + FC$ ama $AB = AE - EB$ olur ve sonuç geçersiz olur.
:::

::: solution exr:cir-power-line
$P$ noktası $AB$ doğrusu üzerindedir ama $A$ ile $B$ arasında değildir, bu yüzden @lem:cir-inside gereği iki çemberin de dışındadır. $PT_1$ ve $PT_2$, iki çembere çizilen teğet parçaları olsun. @prop:cir-tangent-secant gereği $PT_1^2 = PA \cdot PB$ ve $PT_2^2 = PA \cdot PB$ olur. Yani $PT_1 = PT_2$.

Ortak bir teğet çemberlere $T_1$ ve $T_2$ noktalarında değsin ve $AB$ doğrusunu $M$'de kessin. Bir teğetin değme noktasından başka her noktası kendi çemberinin dışındadır, bu yüzden @lem:cir-inside gereği $M$, $A$ ile $B$ arasında değildir. $M = A$ olsaydı ortak teğet iki çembere de $A$'da değerdi. O zaman iki merkez de $A$'da bu teğete dik olan doğru üzerinde olurdu. Ama merkezlerden geçen doğru $AB$'nin orta dikmesidir ve $A$'dan geçmez. $M = B$ için de aynısı geçerlidir. Bu yüzden ilk kısım gereği $MT_1 = MT_2$. $T_1 \ne T_2$ noktaları $M$'den geçen tek bir doğru üzerindedir ve $M$ onlara eşit uzaklıktadır, bu yüzden $M$, $T_1 T_2$'nin orta noktasıdır.
:::
