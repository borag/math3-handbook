---
title: Çözümler
source: content/S16-euclidean-geometry/02-congruent-triangles/solutions.md
source_hash: "4f62907d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cgr-matching
1. $YZ = VW$ ve $\angle W = \angle Z$.
2. Evet. İkisi de $A \to Q$, $B \to R$ ve $C \to P$ eşlemesini verir; yalnızca çiftleri sıraladığımız düzen farklıdır.
3. Hayır. İkincisi $C \to Q$, $A \to R$ ve $B \to P$ eşlemesini verir ve bu farklı bir eşlemedir.
:::

::: answer chk:cgr-sas
1. İki kenarın kesiştiği $Q$ köşesindeki $\angle PQR$ açısı.
2. Evet: $\angle B$ açısı $AB$ ile $BC$ arasındadır ve $\triangle ABC \cong \triangle XYZ$.
3. Hayır. $A$ köşesindeki açı $AB$ ile $BC$ kenarlarının arasında değildir, bu yüzden bu bir KAK durumu değildir.
:::

::: answer chk:cgr-base-angles
1. $\angle Q = \angle R$ ve taban $QR$'dir.
2. $\angle C = \angle B = 73^\circ$. Uzunluklara gerek yoktur.
3. $A \to A$, $B \to B$, $C \to C$ eşlemesi yalnızca $\angle B = \angle B$ verir. $B$'yi $C$'ye gönderen eşlemeye ihtiyacımız var.
:::

::: answer chk:cgr-asa
1. $KM$.
2. $B \to Q$ ve $C \to R$, dolayısıyla $A \to P$ ve $\triangle ABC \cong \triangle PQR$.
3. Zıt ışın üzerinde olsaydı $C'$, komşu bütünler açılar nedeniyle $DE$ ile $180^\circ - \angle EDF$ açısını yapardı. O zaman, $\angle EDF = 90^\circ$ değilse 2. satır yanlış olurdu ve KAK kuralı uygulanamazdı. $\angle EDF = 90^\circ$ ise $C'$ ve $F$ noktaları $DE$ doğrusunun farklı taraflarında kalır ve 6. satır yanlış olurdu.
:::

::: answer chk:cgr-sss
1. $A \to Y$, $B \to Z$ ve $C \to X$, dolayısıyla $\triangle ABC \cong \triangle YZX$.
2. O zaman $CG$ doğru parçası, düzlemin ayrılması gereği $AB$ doğrusunu bir $H$ noktasında keser ve $ACG$ ile $BCG$ ikizkenar üçgenleri vardır.
3. Evet. Köşegen çerçeveyi iki üçgene böler. KKK ile her üçgenin açıları belirlidir. Çubuklar ayrılmadan üçgenlerden biri köşegenin öbür tarafına geçemez, bu yüzden çerçevenin açıları da değişmez.
:::

::: answer chk:cgr-using
1. KKK, ortak kenar $AC$ ile.
2. Hayır. $P$ köşesindeki açı $PQ$ ile $QR$ arasında değildir. Bu bir KKA durumudur ve KKA bir eşlik kuralı değildir.
3. 4\. adım. $E$ noktası $B$'nin ötesindedir, bu yüzden $AB = AE - EB$ olur, $AE + EB$ değil. Şekil $P$'yi üçgenin içine koymuştu ve ispat bunu şekilden okudu.
:::

## Alıştırmalar

::: solution exr:cgr-list-parts
(a) $PQ = ST$, $QR = TU$, $RP = US$, $\angle P = \angle S$, $\angle Q = \angle T$ ve $\angle R = \angle U$.

(b) $\angle R = \angle U$ ve $QR = TU$.

(c) $\triangle RPQ \cong \triangle UST$.
:::

::: solution exr:cgr-find-matching
(a) $K \to X$, $L \to Z$ ve $M \to Y$.

(b) KAK: $KL = XZ$, $\angle L = \angle Z$, $LM = ZY$ ve açı iki kenarın arasındadır. Dolayısıyla $\triangle KLM \cong \triangle XZY$.

(c) $\angle X$.
:::

::: solution exr:cgr-which-test
(a) KAK, $\triangle ABC \cong \triangle DEF$. (b) AKA, $\triangle ABC \cong \triangle DEF$. (c) Eşlik kuralı yok: $A$ köşesindeki açı $AB$ ile $BC$ arasında değildir. (d) Eşlik kuralı yok. (e) KKK, $\triangle ABC \cong \triangle EFD$. (f) $C \to E$, $A \to D$, $B \to F$ eşlemesiyle AKA, dolayısıyla $\triangle ABC \cong \triangle DFE$.
:::

::: solution exr:cgr-included
(a) $\angle HGI$, yani $G$ köşesindeki açı. (b) $HI$. (c) $HI$ ve $IG$ kenarları $I$'da kesişir. $G$ ve $H$ köşelerindeki açılar aradaki açı değildir.
:::

::: solution exr:cgr-letter-error
(a) Veriler $A \to D$, $B \to E$ ve $C \to F$ eşlemesini değil, $A \to E$, $B \to F$ ve $C \to D$ eşlemesini verir.

(b) $\triangle ABC \cong \triangle EFD$.

(c) Hayır. Veriler $\angle A = \angle E$ olduğunu verir. $\angle A$ ile $\angle D$ hakkında hiçbir şey söylemez.
:::

::: solution exr:cgr-base-angle-values
(a) $\angle C = 52^\circ$ ve $\angle A = 180^\circ - 104^\circ = 76^\circ$.

(b) $\angle B + \angle C = 140^\circ$ ve $\angle B = \angle C$, bu yüzden her biri $70^\circ$'dir.

(c) $\angle A = \angle B = \angle C$, bu yüzden her biri $60^\circ$'dir.
:::

::: solution exr:cgr-perp-midpoint
Eşleme $A \to B$, $M \to M$, $P \to P$'dir.

| İfade | Gerekçe |
| --- | --- |
| 1. $AM = BM$ | $M$, $AB$'nin orta noktasıdır |
| 2. $\angle AMP = \angle BMP = 90^\circ$ | $PM$, $AB$'ye diktir |
| 3. $MP = MP$ | aynı doğru parçası |
| 4. $\triangle AMP \cong \triangle BMP$ | KAK, 1, 2 ve 3 ile |
| 5. $PA = PB$ | 4'ün karşılıklı elemanları |
:::

::: solution exr:cgr-bisect-other
$\triangle AMD$ ile $\triangle BMC$'yi, $A \to B$, $M \to M$, $D \to C$ eşlemesiyle karşılaştırın. $AM = BM$ ve $DM = CM$'dir, çünkü $M$ iki doğru parçasının da orta noktasıdır. $\angle AMD$ ve $\angle BMC$ ters açılardır, bu yüzden @thm:prf-vertical-angles gereği eşittirler. KAK ile $\triangle AMD \cong \triangle BMC$. Dolayısıyla $AD = BC$ ve $\angle MAD = \angle MBC$.
:::

::: solution exr:cgr-quad-diagonal
(a) Eşleme $A \to C$, $B \to D$, $C \to A$'dır. O zaman $AB = CD$ ve $BC = DA$ verilmiştir, $CA = AC$ ise aynı doğru parçasıdır. KKK kuralı gereği $\triangle ABC \cong \triangle CDA$ olur.

(b) $\angle ABC$ açısı $\angle CDA$ açısına karşılık gelir, bu yüzden eşittirler.

(c) $\angle BAC$, $\angle DCA$'ya ve $\angle BCA$, $\angle DAC$'ye karşılık gelir.
:::

::: solution exr:cgr-bisector-points
$\triangle ABP$ ile $\triangle ACP$'yi, $A \to A$, $B \to C$, $P \to P$ eşlemesiyle karşılaştırın. $AB = AC$'dir, $AP$ açıyı iki eş açıya ayırdığı için $\angle BAP = \angle CAP$'dir ve $AP = AP$'dir. KAK ile $\triangle ABP \cong \triangle ACP$, dolayısıyla $PB = PC$ ve $\angle ABP = \angle ACP$.
:::

::: solution exr:cgr-medians-isosceles
Birinci ispat. $AM = \tfrac{1}{2}AB = \tfrac{1}{2}AC = AN$. $A \to A$, $B \to C$, $N \to M$ eşlemesiyle $\triangle ABN$ ve $\triangle ACM$ içinde: $AB = AC$, $A$ köşesindeki açı iki üçgende de aynı açıdır ve $AN = AM$'dir. KAK ile üçgenler eştir, dolayısıyla $BN = CM$.

İkinci ispat. $MB = \tfrac{1}{2}AB = \tfrac{1}{2}AC = NC$. $\angle MBC$ ve $\angle NCB$ açıları $\angle B$ ve $\angle C$ taban açılarıdır, bu yüzden @thm:cgr-base-angles gereği eşittirler. $BC = CB$ ile KAK, $M \to N$, $B \to C$, $C \to B$ eşlemesiyle $\triangle MBC \cong \triangle NCB$ verir. Dolayısıyla $MC = NB$.
:::

::: solution exr:cgr-base-points
$\triangle ABD$ ile $\triangle ACE$'yi, $A \to A$, $B \to C$, $D \to E$ eşlemesiyle karşılaştırın. $AB = AC$ ve $BD = CE$'dir. $D$ noktası $BC$ ışını üzerinde, $E$ noktası $CB$ ışını üzerindedir, bu yüzden $\angle ABD = \angle ABC$ ve $\angle ACE = \angle ACB$'dir. Bunlar @thm:cgr-base-angles gereği eşittir. KAK ile $\triangle ABD \cong \triangle ACE$, dolayısıyla $AD = AE$.
:::

::: solution exr:cgr-overlap-columns
(a) Eşleme $A \to A$, $B \to C$, $E \to D$'dir.

| İfade | Gerekçe |
| --- | --- |
| 1. $AB = AC$ | verilen |
| 2. $\angle BAE = \angle CAD$ | aynı açı: $E$, $AC$ ışını üzerinde ve $D$, $AB$ ışını üzerindedir |
| 3. $AE = AD$ | verilen |
| 4. $\triangle ABE \cong \triangle ACD$ | KAK, 1, 2 ve 3 ile |
| 5. $BE = CD$ | 4'ün karşılıklı elemanları |

(b) $D$, $A$ ile $B$ arasında ve $E$, $A$ ile $C$ arasındadır, bu yüzden cetvel aksiyomu ile $DB = AB - AD = AC - AE = EC$. $D \to E$, $B \to C$, $C \to B$ eşlemesiyle $\triangle DBC$ ve $\triangle ECB$ içinde: $DB = EC$, @thm:cgr-base-angles gereği $\angle DBC = \angle ECB$ ve $BC = CB$. KAK ile üçgenler eştir, dolayısıyla $\angle BDC = \angle CEB$.
:::

::: solution exr:cgr-circular
Bu bölümde KKK kuralının ispatı (@thm:cgr-sss) her durumda @thm:cgr-base-angles teoremini kullanır. Bu yüzden taban açıları teoremini KKK kuralıyla ispatlamak, ispatlanması gerekeni baştan varsaymak olur: ispat kendi içinde döner. Öğrencinin gerekçesi, KKK kuralının başka bir yolla ispatlandığı ya da aksiyom olarak alındığı bir kitapta doğru bir ispattır.
:::

::: solution exr:cgr-pond
$\triangle ACB$ ile $\triangle DCE$'yi, $A \to D$, $C \to C$, $B \to E$ eşlemesiyle karşılaştırın. $CA = CD$ ve $CB = CE$'dir. $CD$ ışını $CA$ ışınının zıttıdır ve $CE$ ışını $CB$ ışınının zıttıdır, bu yüzden $\angle ACB$ ve $\angle DCE$ ters açılardır ve @thm:prf-vertical-angles gereği eşittirler. KAK ile üçgenler eştir, dolayısıyla $AB = DE = 46$ m.
:::

::: solution exr:cgr-ssa-draw
(a) $A$ köşesindeki açının kolunu çizin ve $B$ merkezli, 6 cm yarıçaplı bir çember çizin. Çember kolu iki noktada keser, bu yüzden iki üçgen vardır. Bunlarda $AC \approx 9.2$ cm ve $AC \approx 3.0$ cm olur.

(b) Yalnızca bir üçgen vardır: $AC \approx 13.5$ cm. 9 cm yarıçaplı çember kolu taşıyan doğruyu iki kez keser, ama ikinci nokta $A$'nın öbür tarafında, zıt ışın üzerindedir. Orada $A$ köşesindeki açı $40^\circ$ değil $140^\circ$'dir.

(c) Üçgen yoktur. $B$'nin kolu taşıyan doğruya uzaklığı yaklaşık 5.1 cm'dir ve bu 4 cm'den fazladır, bu yüzden 4 cm yarıçaplı çember kola ulaşmaz.
:::

::: solution exr:cgr-bisect-construction
$AB = AC$'dir, çünkü $B$ ve $C$ merkezi $A$ olan bir çember üzerindedir. $BD = CD$'dir, çünkü iki çemberin yarıçapı aynıdır. $AD = AD$'dir. KKK ile $\triangle ABD \cong \triangle ACD$, $A \to A$, $B \to C$, $D \to D$ eşlemesiyle. Dolayısıyla $\angle BAD = \angle CAD$. $D$ açının içinde olduğundan $AD$ ışını $\angle BAC$ açısını iki eş açıya ayırır.
:::

::: hint exr:cgr-pentagon
$ABC$, $BCD$, $CDE$, $DEA$ ve $EAB$ üçgenlerini karşılaştırın. Her birinde beşgenin iki kenarı ve aralarındaki açı vardır.
:::

::: solution exr:cgr-pentagon
(a) $A \to B$, $B \to C$, $C \to D$ eşlemesiyle $\triangle ABC$ ve $\triangle BCD$ içinde: $AB = BC$, $\angle ABC = \angle BCD$ ve $BC = CD$. KAK ile eştirler, dolayısıyla $AC = BD$. Aynı biçimde $BD = CE$, $CE = DA$ ve $DA = EB$. Bunlar beş köşegendir.

(b) $ABC$ üçgeninde $BA = BC$'dir, bu yüzden @thm:cgr-base-angles gereği $\angle BAC = \angle BCA$. $ACD$ üçgeninde (a) gereği $AC = AD$'dir, bu yüzden tepesi $A$ olan bir ikizkenar üçgendir.
:::

::: hint exr:cgr-equilateral-outward
$\triangle ABQ$ ile $\triangle APC$'yi karşılaştırın. Bir eşkenar üçgenin her açısı, @cor:cgr-equilateral ve iç açılar toplamı gereği $60^\circ$'dir. $\angle BAQ = \angle PAC = \angle BAC + 60^\circ$ olduğunu gösterin.
:::

::: solution exr:cgr-equilateral-outward
$Q$ noktası $AC$ doğrusunun $B$'ye göre öbür tarafındadır ve $\angle BAC + 60^\circ < 180^\circ$'dir. Bu yüzden açıölçer aksiyomu ile $C$, $\angle BAQ$ açısının içindedir ve $\angle BAQ = \angle BAC + \angle CAQ = \angle BAC + 60^\circ$. Aynı biçimde $\angle PAC = \angle PAB + \angle BAC = 60^\circ + \angle BAC$. Dolayısıyla $\angle BAQ = \angle PAC$. Ayrıca eşkenar üçgenlerin kenarları olarak $AB = AP$ ve $AQ = AC$'dir. KAK ile, $A \to A$, $B \to P$, $Q \to C$ eşlemesiyle $\triangle ABQ \cong \triangle APC$ elde ederiz. Dolayısıyla $BQ = PC$.
:::

::: hint exr:cgr-two-isosceles
Önce KKK kuralıyla $AD$'nin $\angle BAC$ açısını iki eş açıya ayırdığını gösterin. Sonra $M$, $AD$ doğru parçasının $BC$ doğrusunu kestiği nokta olsun ve $\triangle ABM$ ile $\triangle ACM$'yi karşılaştırın.
:::

::: solution exr:cgr-two-isosceles
$\triangle ABD$ ve $\triangle ACD$ içinde $AB = AC$, $DB = DC$ ve $AD = AD$'dir. KKK ile $\triangle ABD \cong \triangle ACD$, dolayısıyla $\angle BAD = \angle CAD$.

$A$ ve $D$ noktaları $BC$ doğrusunun farklı taraflarındadır, bu yüzden $AD$ doğru parçası bu doğruyu @def:prf-axiom-plane gereği bir $M$ noktasında keser. $AD$ doğrusu $B$'den ya da $C$'den geçmez, bu yüzden $M$ bunların hiçbiri değildir. $M$, $AD$ ışını üzerindedir, bu yüzden $\angle BAM = \angle CAM$. $AB = AC$ ve $AM = AM$ ile KAK, $\triangle ABM \cong \triangle ACM$ verir. Dolayısıyla $BM = CM$ ve $\angle AMB = \angle AMC$.

$M$, $BC$ doğrusu üzerindedir, $BM = CM$ ve $B \ne C$'dir. Cetvel aksiyomu gereği $M$'nin sayısı $B$ ile $C$'nin sayılarının tam ortasındadır, bu yüzden $M$, $BC$'nin orta noktasıdır. O zaman $\angle AMB$ ve $\angle AMC$ komşu bütünler açılardır, bu yüzden toplamları $180^\circ$'dir. Eşit oldukları için her biri $90^\circ$'dir.
:::

::: hint exr:cgr-hilbert
Aksiyomu iki kez kullanın, ikincisinde $B$ ile $C$ harflerinin yerini değiştirin. Üçüncü kenar için $EF$ ışını üzerinde $EG = BC$ olan $G$ noktasını alın ve AKA kuralının ispatını örnek alın.
:::

::: solution exr:cgr-hilbert
$AB = DE$, $AC = DF$ ve $\angle A = \angle D$ olsun. Aksiyom $\angle B = \angle E$ verir. Aynı aksiyom $ACB$ ve $DFE$ üçgenlerine, $AC = DF$, $AB = DE$ ve $\angle A = \angle D$ ile uygulanınca $\angle C = \angle F$ verir.

Geriye $BC = EF$'yi ispatlamak kalır. Cetvel aksiyomu gereği $EF$ ışınında $EG = BC$ olan bir $G$ noktası vardır. Aksiyomu $BAC$ ve $EDG$ üçgenlerine uygulayın: $BA = ED$, $BC = EG$ ve $G$, $EF$ ışını üzerinde olduğu için $\angle ABC = \angle DEF = \angle DEG$'dir. Dolayısıyla $\angle BAC = \angle EDG$. O zaman $\angle EDG = \angle EDF$. $G$ ve $F$ noktaları $E$'den çıkan tek bir ışın üzerindedir, bu yüzden @lem:prf-ray-one-side gereği $DE$ doğrusunun aynı tarafındadırlar. Açıölçer aksiyomu ile $DG$ ve $DF$ ışınları aynı ışındır. Dolayısıyla $G$, yalnızca $F$'de kesişen $DF$ ve $EF$ doğruları üzerindedir (@thm:prf-lines-meet-once). Yani $G = F$ ve $EF = EG = BC$. Altı elemanın hepsi eşittir.
:::

::: hint exr:cgr-quadrilateral-test
(b) Her uzunluğu uzaklık formülüyle bulun. (c) $D$ noktasının $AC$ doğrusunun hangi tarafında olabileceğini sorun.
:::

::: solution exr:cgr-quadrilateral-test
(a) Kenarları 1 cm olan bir kare ve kenarları 1 cm, bir açısı $60^\circ$ olan bir eşkenar dörtgen.

(b) İkisinde de $AB = \sqrt{5}$ ve $BC = \sqrt{13}$'tür. $CD = CD' = \sqrt{4.25}$ ve $DA = D'A = \sqrt{4.25}$'tir ve $AC = 4$'tür. Ama $BD = \sqrt{1 + 6.25} = \sqrt{7.25} \approx 2.69$ ve $BD' = \sqrt{1 + 2.25} = \sqrt{3.25} \approx 1.80$'dir. Birinci dörtgen dışbükeydir, ikincisi içbükeydir (ok ucu biçiminde).

(c) KKK ile $ABC$ üçgeni $AB$, $BC$ ve $CA$ ile, $ACD$ üçgeni $AC$, $CD$ ve $DA$ ile belirlenir. Ama iki üçgen $AC$ boyunca iki yolla birleştirilebilir: $D$, $AC$ doğrusunun $B$'ye göre öbür tarafında ya da aynı tarafında olabilir. İki yol, $D$ noktasını ve onun $AC$ doğrusuna göre simetriği olan $D'$ noktasını verir.
:::
