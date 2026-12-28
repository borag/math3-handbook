---
title: Çözümler
source: content/S16-euclidean-geometry/06-similar-triangles/solutions.md
source_hash: "0f8bc597"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:smr-intercept
1. @thm:smr-intercept gereğince $AE / AC = AD / AB = 2/8$ olur, yani $AE = 12 \cdot \tfrac{1}{4} = 3$ ve $EC = 12 - 3 = 9$.
2. @cor:smr-intercept-third gereğince $DE / BC = AD / AB = \tfrac{1}{4}$ olur, yani $DE = 2.5$.
3. $\operatorname{A}(BDE) = \operatorname{A}(CDE)$ olduğunu gösteren adım. $B$ ve $C$ noktaları $DE$ doğrusuna paralel bir doğru üzerindedir, bu yüzden $DE$ tabanı üzerindeki iki üçgenin yüksekliği aynıdır.
4. $AD : DB = \sqrt{2} : 1$ ise hem $AD$ içine hem $DB$ içine tam sayıda kez sığan bir parça yoktur. Çünkü öyle olsaydı $AD / DB$ bir kesir olurdu. Yani $AB$'yi bölebileceğimiz eşit bir parça yoktur.
:::

::: answer chk:smr-converse
1. Evet. $AD / AB = 4/10 = 0.4$ ve $AE / AC = 6/15 = 0.4$ olduğundan @thm:smr-intercept-converse gereğince $DE$, $BC$'ye paraleldir.
2. $AE / 15 = 3 / 10$ olduğundan $AE = 4.5$.
3. $4 + 3 = 7$ eşit adım işaretleyin, yedinci adımı $B$ ile birleştirin ve dördüncü adımdan paralel çizin. Bu paralel $AB$'yi $X$ noktasında keser ve $AX : XB = 4 : 3$ olur.
4. $AE' / AC = AE / AC$ eşitliğinden $E' = E$ sonucunu çıkaran son adım.
:::

::: answer chk:smr-similar
1. $\angle Y = \angle Q$ ve $YZ = 3 \cdot QR = 15$.
2. Birinci üçgenin açıları $40^\circ$, $75^\circ$ ve $180^\circ - 40^\circ - 75^\circ = 65^\circ$'dir. İkincisinin açıları $75^\circ$, $65^\circ$ ve $40^\circ$'dir. Bu yüzden @thm:smr-aa gereğince benzerdirler: açısı $40^\circ$ olan köşeler birbiriyle, $75^\circ$ olanlar birbiriyle ve $65^\circ$ olanlar birbiriyle eşleşir.
3. İki eşkenar üçgen her zaman benzerdir: bütün açıları $60^\circ$'dir, bu yüzden AA uygulanır. İki ikizkenar üçgenin benzer olması gerekmez: birinde eşit kenarlar arasındaki açı $20^\circ$, ötekinde $100^\circ$ olabilir.
4. AKA eşlik kuralı (@thm:cgr-asa), $AB'C'$ ve $DEF$ üçgenleri için.
:::

::: answer chk:smr-sas-sss
1. 15, 21, 30 kenarları 5, 7, 10'un 3 katıdır, bu yüzden bu üçgen @thm:smr-sss gereğince benzerdir. 10, 14, 21 için oranlar $10/5 = 2$, $14/7 = 2$ ve $21/10 = 2.1$'dir, bu yüzden benzer değildir.
2. Evet. Eşit açılar $B$ ve $E$ köşelerindedir ve bu açıların kollarındaki kenarların oranları $DE / AB = 6/4 = 1.5$ ve $EF / BC = 9/6 = 1.5$'tir. @thm:smr-sas gereğince $\triangle ABC \sim \triangle DEF$ olur.
3. Kenarları 3 ve 5 ile 6 ve 10 olan dikdörtgenler benzerdir: bütün açılar dik açıdır ve kenarların oranı 2'dir. Kenarları 3 ve 5 ile 5 ve 7 olan dikdörtgenler benzer değildir: $5/3 \ne 7/5$ ve öbür eşleme $5/5 \ne 7/3$ verir.
4. KKK eşlik kuralı (@thm:cgr-sss), $AB'C'$ ve $DEF$ üçgenleri için.
:::

::: answer chk:smr-uses
1. $H = \tfrac{2}{3.2} \cdot 40 = 25$ m.
2. $AT = \tfrac{30}{10} \cdot 8 = 24$ m.
3. $BD / DC = 5/7$ olduğundan $BD = \tfrac{5}{12} \cdot 9 = 3.75$.
4. Güneş ışınları paraleldir, zemin düzdür ve çubuk ile piramit zemine dik durur.
:::

::: answer chk:smr-area
1. Çevre uzunluğu $3 \cdot 12 = 36$ cm, alan $3^2 \cdot 6 = 54\ \text{cm}^2$'dir.
2. $k^2 = 50 / 8 = 6.25$ olduğundan $k = 2.5$.
3. $AD / AB = 1/3$ olduğundan $ADE$ üçgeninin alanı $ABC$ alanının $\tfrac{1}{9}$'udur ve $DBCE$ yamuğunun alanı $\tfrac{8}{9}$'udur.
4. Resim bir üçgeni yarı boyda 4 kopyaya böler, bu da $k = 2$ verir. $k = 3$ için 9 kopyaya bölünebilir, ama $k = \sqrt{2}$ için her üçgende işe yarayan böyle bir bölme yoktur. @thm:smr-area-ratio ispatı her $k$ için geçerlidir.
:::

## Alıştırmalar

::: solution exr:smr-intercept-numbers
@thm:smr-intercept gereğince $AE / EC = AD / DB = 3/5$ olur, yani $EC = 4.5 \cdot \tfrac{5}{3} = 7.5$ cm ve $AC = 4.5 + 7.5 = 12$ cm. @cor:smr-intercept-third gereğince $DE / BC = AD / AB = 3/8$ olur, yani $DE = 12 \cdot \tfrac{3}{8} = 4.5$ cm.
:::

::: solution exr:smr-converse-numbers
(a) $AD / DB = 6/4 = 1.5$ ve $AE / EC = 9/6 = 1.5$. Oranlar eşittir, bu yüzden @thm:smr-intercept-converse gereğince $DE$, $BC$'ye paraleldir.

(b) $AD / AB = 5/8 = 0.625$ ve $AE / AC = 7/11 \approx 0.636$. Oranlar farklıdır, bu yüzden $DE$, $BC$'ye paralel değildir. Paralel olsaydı @thm:smr-intercept bunları eşit yapardı.
:::

::: solution exr:smr-divide-board
(a) $A$'dan çıkan bir ışın üzerinde 7 eşit adım işaretleyin, yedinci adımı $B$ ile birleştirin ve ikinci adımdan paralel çizin. Parçalar $\tfrac{2}{7} \cdot 11 \approx 3.14$ cm ve $\tfrac{5}{7} \cdot 11 \approx 7.86$ cm olmalıdır.

(b) 3 eşit adım işaretleyin, üçüncüyü $B$ ile birleştirin ve birinci ile ikinci adımdan paralel çizin. Her parça $10 / 3 \approx 3.33$ cm'dir. Milimetre bölmeli bir cetvel bu uzunluğu tam olarak işaretleyemez, ama çizim işaretleyebilir.
:::

::: solution exr:smr-matching
(a) $\angle P = \angle X$, $\angle Q = \angle Y$, $\angle R = \angle Z$.

(b) $XY = 2.5 \cdot PQ = 10$, $YZ = 2.5 \cdot QR = 15$ ve $PR = XZ / 2.5 = 8$.
:::

::: solution exr:smr-which-test
(a) Üçüncü açılar $\angle C = 180^\circ - 35^\circ - 85^\circ = 60^\circ$ ve $\angle F = 180^\circ - 60^\circ - 35^\circ = 85^\circ$'dir. Yani ikisinin de açıları $35^\circ$, $60^\circ$ ve $85^\circ$'dir ve AA gereğince $A \to E$, $B \to F$, $C \to D$ eşlemesiyle $\triangle ABC \sim \triangle EFD$ olur.

(b) Artan sırayla kenarlar 3, 5, 7 ve 4.5, 7.5, 10.5'tir ve oranlar $1.5$'tir. Bu yüzden üçgenler KKK benzerlik kuralı gereğince benzerdir. Eşleme $AB = 3$'ü $EF = 4.5$'e, $BC = 5$'i $FD = 7.5$'e ve $CA = 7$'yi $DE = 10.5$'e gönderir. $B$ köşesi $AB$ ve $BC$'nin ortak köşesidir, bu yüzden $EF$ ve $FD$'nin ortak köşesi $F$'ye gider. Aynı biçimde $A \to E$ ve $C \to D$: $\triangle ABC \sim \triangle EFD$.

(c) Eşit açılar $A$ ve $E$ köşelerindedir. $A$'daki kenarlar 4 ve 6, $E$'deki kenarlar $ED = 8$ ve $EF = 12$'dir ve oranları 2'dir. KAK benzerlik kuralı gereğince $A \to E$, $B \to D$, $C \to F$ eşlemesiyle $\triangle ABC \sim \triangle EDF$ olur.
:::

::: solution exr:smr-shadow
Bayrak direği ile kız dik durur ve ışınlar paraleldir, bu yüzden üçgenler AA gereğince benzerdir. Yükseklik $\tfrac{1.5}{1.8} \cdot 9.6 = 8$ m'dir.
:::

::: solution exr:smr-area-numbers
(a) Çevre uzunluğu @prop:smr-lengths gereğince $3 \cdot 14 = 42$ cm, alan @thm:smr-area-ratio gereğince $9 \cdot 9 = 81\ \text{cm}^2$'dir.

(b) $k^2 = 2$ olduğundan $k = \sqrt{2} \approx 1.41$.
:::

::: solution exr:smr-x-shape
$\angle AOB$ ve $\angle COD$ ters açılardır, bu yüzden eşittirler (@thm:prf-vertical-angles). $\angle OAB$ ve $\angle OCD$, $AC$ doğrusunun kestiği $AB$ ve $CD$ paralelleri üzerinde iç ters açılardır, bu yüzden eşittirler (@thm:pll-parallel-alternate). @thm:smr-aa gereğince $O \to O$, $A \to C$, $B \to D$ eşlemesiyle $\triangle OAB \sim \triangle OCD$ olur. Karşılıklı kenarlar $OA / OC = OB / OD = AB / CD$ verir. Sayılarla $AB = 5 \cdot \tfrac{6}{4} = 7.5$ bulunur.
:::

::: solution exr:smr-altitude-mean
$ABC$ üçgeninin $A$ ve $B$ köşelerindeki açılarının toplamı $90^\circ$'dir (@cor:pll-angle-facts (a)). $ACH$ dik üçgeninde $C$'deki açı $90^\circ - \angle A$'dır, yani $\angle B$'ye eşittir. $ACH$ ve $CBH$ üçgenlerinin $H$'de dik açıları vardır ve $\angle ACH = \angle CBH$'dir. AA gereğince $A \to C$, $C \to B$, $H \to H$ eşlemesiyle $\triangle ACH \sim \triangle CBH$ olur. Bu yüzden $AH / CH = CH / BH$, yani $CH^2 = AH \cdot HB$.

$AH = 4$ ve $HB = 9$ ile: $CH^2 = 36$ ve $CH = 6$. @ex:smr-altitude gereğince $AC^2 = AH \cdot AB = 4 \cdot 13 = 52$ ve $BC^2 = BH \cdot AB = 9 \cdot 13 = 117$, yani $AC = 2\sqrt{13} \approx 7.21$ ve $BC = 3\sqrt{13} \approx 10.82$.
:::

::: solution exr:smr-bisector-numbers
@thm:smr-angle-bisector gereğince $BD / DC = AB / AC = 8/12 = 2/3$, yani $BD = \tfrac{2}{5} \cdot 15 = 6$ ve $DC = 9$. $B$'den çıkan açıortay için $AE / EC = BA / BC = 8/15$, yani $AE = \tfrac{8}{23} \cdot 12 = \tfrac{96}{23} \approx 4.17$ ve $EC = \tfrac{15}{23} \cdot 12 = \tfrac{180}{23} \approx 7.83$.
:::

::: solution exr:smr-trapezoid
(a) @exr:smr-x-shape alıştırmasındaki gibi $\triangle OAB \sim \triangle OCD$ ve $OAB$'nin $OCD$'ye oranı $AB / CD = 3$'tür, yani $AO : OC = 3 : 1$.

(b) @thm:smr-area-ratio gereğince $\operatorname{A}(AOB) : \operatorname{A}(COD) = 9 : 1$.

(c) $AOB$'nin alanı 27'dir. $AOD$ ve $COD$ üçgenlerinin $AO$ ve $OC$ tabanları $AC$ doğrusu üzerindedir ve ortak köşeleri $D$'dir, bu yüzden @lem:smr-same-height gereğince $\operatorname{A}(AOD) = 3 \cdot \operatorname{A}(COD) = 9$. Aynı biçimde $\operatorname{A}(BOC) = 9$. Yamuğun alanı $27 + 9 + 9 + 3 = 48$'dir.
:::

::: solution exr:smr-equivalence
(a) $A \to A$, $B \to B$, $C \to C$ eşlemesiyle her açı kendisine eşittir ve her oran 1'dir.

(b) Eşitlikleri sağdan sola okuduğumuzda eşit açılar eşit kalır. Oranlar $AB / DE = 1/k$, $BC / EF = 1/k$ ve $CA / FD = 1/k$'dir.

(c) Açılar: $\angle A = \angle D = \angle G$ ve öbür köşelerde de aynı biçimde. Oranlar: $GH / AB = (GH / DE) \cdot (DE / AB) = m k$ ve öbür iki kenar çifti için de aynıdır.
:::

::: solution exr:smr-find-error
$A$ açısı $AB$ ve $AC$ kenarları arasındadır, ama $ABC$'nin verilen kenarları $AB$ ve $BC$'dir. $AB$ ile $BC$ arasındaki açı $B$ açısıdır. Yani eşit açı orantılı kenarlar arasında değildir ve bu KAK değil, KKA'dır (@pit:smr-ssa). $\angle A = \angle D$ yerine $\angle B = \angle E$ yazarsak sonuç doğru olur: o zaman KAK, $\triangle ABC \sim \triangle DEF$ verir.
:::

::: solution exr:smr-mirror
$T$ ağacın ayağı, $P$ tepesi, $M$ ayna, $L$ ise Canan'ın gözlerinin ($E$) tam altındaki zemin noktası olsun. $PM$ ve $ME$ ışınları zeminle eşit açılar yapar, bu yüzden $\angle PMT = \angle EML$ olur. Ağaç ve Canan dik durur, bu yüzden $T$ ve $L$'deki açılar dik açıdır. AA gereğince $\triangle PTM \sim \triangle ELM$ ve $PT / EL = TM / LM$. Yani $PT = 1.5 \cdot \tfrac{12}{1.6} = 11.25$ m.
:::

::: solution exr:smr-half-area
(a) $ADE$ üçgeni $ABC$'ye $k = AD / AB$ oranıyla benzerdir ve alanı $ABC$ alanının $k^2$ katıdır. $k^2 = \tfrac{1}{4}$ olduğundan $k = \tfrac{1}{2}$ bulunur, yani $AD = 6$ cm: $D$, $AB$'nin orta noktasıdır.

(b) Şimdi $k^2 = \tfrac{1}{2}$, yani $k = 1 / \sqrt{2}$ ve $AD = 12 / \sqrt{2} = 6\sqrt{2} \approx 8.49$ cm, yani en yakın milimetreye yuvarlanınca 85 mm.
:::

::: solution exr:smr-midsegment
$D$ ve $E$, $AB$ ile $AC$'nin orta noktaları olsun. O zaman $AD / AB = \tfrac{1}{2} = AE / AC$, bu yüzden @thm:smr-intercept-converse gereğince $DE$, $BC$'ye paraleldir. @cor:smr-intercept-third gereğince $DE / BC = AD / AB = \tfrac{1}{2}$, yani $DE = \tfrac{1}{2} BC$.
:::

::: hint exr:smr-medians
$ABM$ ve $DEN$ üçgenlerini karşılaştırın: $B$ ve $E$ köşelerindeki açılar ve bu açıların kenarları hakkında ne biliyorsunuz?
:::

::: solution exr:smr-medians
$B$ ve $E$ köşelerindeki açılar eşittir, $DE = k \cdot AB$ ve $EN = \tfrac{1}{2} EF = \tfrac{1}{2} k \cdot BC = k \cdot BM$. KAK (@thm:smr-sas) gereğince $\triangle ABM \sim \triangle DEN$ ve oran $k$'dir, yani $DN = k \cdot AM$.

Açıortaylar için, $A$ açısının açıortayı $BC$'yi $P$'de, $D$ açısının açıortayı $EF$'yi $Q$'da kessin. O zaman $\angle BAP = \tfrac{1}{2} \angle A = \tfrac{1}{2} \angle D = \angle EDQ$ ve $\angle B = \angle E$. AA gereğince $\triangle ABP \sim \triangle DEQ$ ve oran $DE / AB = k$'dir, yani $DQ = k \cdot AP$.
:::

::: hint exr:smr-bisector-converse
$A$ açısının açıortayı $BC$'yi $D'$'de kessin. $D' = D$ olduğunu göstermek için @thm:smr-angle-bisector ve @lem:smr-one-point kullanın.
:::

::: solution exr:smr-bisector-converse
$A$ açısının açıortayı $BC$'yi $D'$'de kessin. @thm:smr-angle-bisector gereğince $BD' / D'C = AB / AC = BD / DC$. Bu sayıya $r$ deyin. $BD' / D'C = r$ eşitliğinden $BD' / BC = BD' / (BD' + D'C) = r / (r + 1)$ bulunur ve aynı biçimde $BD / BC = r / (r + 1)$. @lem:smr-one-point gereğince $BC$ doğru parçasında bu orana sahip tek bir nokta vardır, bu yüzden $D' = D$ ve $AD$ açıortaydır.
:::

::: hint exr:smr-square-in-triangle
Karenin kenarı $s$ olsun. Karenin üst kenarı $A$'da küçük bir üçgen keser. Bu üçgenin $ABC$'ye oranı nedir ve yüksekliği nedir?
:::

::: solution exr:smr-square-in-triangle
Kare $PQRS$ olsun, $P$ ve $Q$ $BC$ üzerinde, $S$ $AB$ üzerinde, $R$ $AC$ üzerinde olsun ve $s$ kenarı olsun. $SR$ kenarı karede $PQ$'nun karşısındadır, bu yüzden $BC$'ye paraleldir. @lem:smr-parallel-similar gereğince $\triangle ASR \sim \triangle ABC$ ve oran $SR / BC = s / a$'dır. $ASR$'nin $A$'dan yüksekliği, $ABC$'nin yüksekliği eksi $SR$ ile $BC$ paralelleri arasındaki uzaklıktır, yani $h - s$. @prop:smr-lengths gereğince $(h - s) / h = s / a$. O zaman $ah - as = hs$ ve $s = ah / (a + h)$. $a = h$ için kenar $s = a/2$'dir.
:::

::: hint exr:smr-poles
İplerin kesiştiği nokta $X$ olsun ve $Y$, $X$'in altındaki zemin noktası olsun. Bir kenarı ip, bir kenarı zemin olan iki üçgenin her birinde @cor:smr-intercept-third sonucunu birer kez kullanın ve iki denklemi toplayın.
:::

::: solution exr:smr-poles
Birinci direk $AB$ ve ayağı $B$, ikincisi $CD$ ve ayağı $D$ olsun. $AD$ ve $CB$ ipleri $X$'te kesişir ve $Y$, $X$'ten zemine inen dikmenin ayağıdır, yükseklik $y = XY$. $AB$, $XY$ ve $CD$ doğru parçalarının hepsi zemine diktir, bu yüzden paraleldirler (@thm:pll-alternate-parallel). $DBA$ üçgeninde $XY$ doğrusu $AB$'ye paraleldir, bu yüzden @cor:smr-intercept-third gereğince $y / a = DY / DB$. $BDC$ üçgeninde $XY$ doğrusu $CD$'ye paraleldir, bu yüzden $y / b = BY / BD$. Toplayın: $y / a + y / b = (DY + BY) / BD = 1$. Yani $y = ab / (a + b)$. $a = 3$ m ve $b = 6$ m için $y = 18 / 9 = 2$ m.
:::

::: hint exr:smr-external-bisector
Üçgeni $AB > AC$ olacak biçimde adlandırın. $C$'den $AD$'ye paralel çizin. Bu paralel $AB$'yi bir $E$ noktasında keser. $AE = AC$ olduğunu gösterin, sonra $BAD$ üçgeninde @thm:smr-intercept teoremini uygulayın. $AB = AC$ ise dış açıortayı $BC$ doğrusuyla karşılaştırın.
:::

::: hint exr:smr-golden
(a) Bütün açıları bulun: $BCD$ üçgeninin açıları $36^\circ$, $72^\circ$ ve $72^\circ$'dir. (b) $DC = 1 - x$ yazın ve @def:smr-similar içindeki oranları kullanın. (c) Düzgün bir beşgende bir kenar ile karşı köşeden çıkan iki köşegen, açıları $36^\circ$, $72^\circ$ ve $72^\circ$ olan bir üçgen oluşturur.
:::
