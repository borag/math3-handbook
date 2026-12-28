---
title: Bir doğruya giden en kısa yol
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/04-iso-shortest.md
source_hash: "be462e22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tarlada $P$ noktasında duruyorsunuz ve yanınızdan düz bir yol $\ell$ geçiyor. Yola giden en kısa yol hangisi? Herkes yola dik yürür. Bu kısım, bu seçimin doğru olduğunu ispatlar ve sonucu bir noktanın bir doğruya uzaklığını tanımlamak için kullanır. Sonra bölümün geri kalanında ihtiyacımız olan, dik üçgenler için bir eşlik kuralını ispatlar.

Bir $P$ noktası ve bir $\ell$ doğrusu için $P$'den geçen ve $\ell$'ye dik olan tek bir doğru vardır: $P$, $\ell$ üzerinde değilse @thm:pll-perpendicular-exists ile, $\ell$ üzerindeyse @thm:prf-perpendicular-unique ile.

::: definition def:iso-foot (Dikme ayağı)
$P$, $\ell$ doğrusu üzerinde olmayan bir nokta olsun. $P$'den geçen ve $\ell$'ye dik olan doğru, $\ell$'yi bir $F$ noktasında keser. Bu $F$ noktasına $P$'den $\ell$'ye inen dikmenin ayağı, kısaca **dikme ayağı** denir. $P$, $\ell$ üzerindeyse dikme ayağı $P$'nin kendisidir.
:::

@fig:iso-shortest içinde $F$, $P$'den inen dikmenin ayağıdır ve $Q$, $\ell$ üzerindeki başka bir noktadır.

::: figure fig:iso-shortest {fig=s16-iso-shortest width=0.55}
$F$, $P$'den $\ell$'ye inen dikmenin ayağıdır. $\ell$ üzerindeki her başka $Q$ noktası için $PFQ$ üçgeninin $F$'deki açısı diktir, bu yüzden $PQ > PF$.
:::

::: theorem thm:iso-shortest (Dikme en kısa doğru parçasıdır)
$P$, $\ell$ doğrusu üzerinde olmayan bir nokta ve $F$, $P$'den $\ell$'ye inen dikmenin ayağı olsun. O zaman $\ell$ üzerindeki her $Q \ne F$ noktası için $PQ > PF$ olur.
:::

::: proof
@fig:iso-shortest içindeki gibi $\ell$ üzerinde $Q \ne F$ bir nokta alalım. $PF$ doğrusu $\ell$'yi yalnızca $F$'de kestiği için (@thm:prf-lines-meet-once) $P$, $F$ ve $Q$ noktaları doğrusal değildir. $\triangle PFQ$ içinde $F$'deki açı diktir, bu yüzden $PQ$ hipotenüstür ve @cor:iso-longest-side gereği $PQ > PF$ olur.
:::

Demek ki $P$'den $\ell$ üzerindeki bir noktaya giden bütün doğru parçaları arasında $PF$ en kısadır ve en kısa olan yalnızca odur. Bu, bir tanımı haklı çıkarır.

::: definition def:iso-distance-to-line (Bir noktanın bir doğruya uzaklığı)
$F$, $P$'den $\ell$'ye inen dikmenin ayağı olsun. $PF$ uzunluğu $P$ noktasının $\ell$ doğrusuna olan uzaklığıdır; bu uzunluğa kısaca **doğruya uzaklık** denir. Buna $P$'den $\ell$'ye uzaklık da deriz. $P$, $\ell$ üzerindeyse uzaklık 0'dır.
:::

::: example ex:iso-road (Yol ve tarla)
Bir $P$ evi, $PF$ dikmesi boyunca ölçüldüğünde düz bir yoldan 120 m uzaktadır. $P$'den, yolun $F$'ye 50 m uzaklıktaki $Q$ noktasına giden bir patika, @thm:iso-shortest gereği 120 m'den uzundur. Pisagor bağıntısına (S12) göre uzunluğu $\sqrt{120^2 + 50^2} = 130$ m'dir. Bölüm 7, Pisagor bağıntısını aksiyomlarımızdan ispatlar. Burada yalnızca patikanın daha uzun olduğunu bilmemiz yeter.
:::

::: pitfall pit:iso-slanted-distance (Eğik bir doğru parçası boyunca ölçmek)
Bir noktanın bir doğruya uzaklığı dikme boyunca ölçülür. $P$'den $\ell$'ye uzaklığı eğik bir $PQ$ doğru parçası boyunca ölçen bir öğrenci, @thm:iso-shortest gereği fazla büyük bir sayı bulur. Aynı biçimde, iki paralel doğru arasındaki uzaklık ortak bir dikme boyunca ölçülür. Bir üçgenin yüksekliği, bir köşeden karşı kenarı taşıyan doğruya inen dikme boyunca ölçülür, bir kenar boyunca değil.
:::

## Hipotenüsleri eşit dik üçgenler

İki kenar ve aralarında olmayan bir açı, bir üçgeni her zaman belirlemez: KKA bir eşlik kuralı değildir (@pit:cgr-ssa). Önemli bir istisna vardır. Açı dik açı olduğunda, karşısındaki kenar hipotenüstür ve verilenler üçgeni belirler.

::: theorem thm:iso-rhs (Dik açı, hipotenüs, kenar)
$ABC$ ve $DEF$, $C$ ve $F$ köşelerinde dik açıları olan üçgenler olsun. $AB = DE$ ve $AC = DF$ ise $\triangle ABC \cong \triangle DEF$ olur ve eşleme $A \leftrightarrow D$, $B \leftrightarrow E$, $C \leftrightarrow F$ olur.
:::

Bu kurala DHK kuralı denir: dik açı, hipotenüs ve kenar. @fig:iso-rhs ispattaki çizimi gösteriyor.

::: figure fig:iso-rhs {fig=s16-iso-rhs width=0.85}
(a) $ABC$ dik üçgeni. (b) $DE = AB$ ve $DF = AC$ olan $DEF$ dik üçgeni. $FE$ ışınının zıt ışını üzerindeki $G$ noktası için $FG = CB$'dir. Bu yüzden $\triangle DFG$, $\triangle ACB$'nin bir kopyasıdır ve $\triangle DEG$ ikizkenardır.
:::

::: proof
@fig:iso-rhs içindeki gibi, $FE$ ışınının zıt ışını üzerinde $FG = CB$ olan $G$ noktasını seçelim (Aksiyom 2). $\angle DFE$ ve $\angle DFG$ komşu bütünler açılardır ve $\angle DFE = 90^\circ$ olduğundan $\angle DFG = 90^\circ$ olur.

| İfade | Gerekçe |
| --- | --- |
| 1. $DF = AC$, $\angle DFG = \angle ACB$, $FG = CB$ | Verilen, iki açı da dik açıdır ve $G$'nin seçimi |
| 2. $\triangle DFG \cong \triangle ACB$ | 1 ve KAK (@def:cgr-axiom-sas) |
| 3. $DG = AB = DE$ | 2 ve verilen $AB = DE$ |
| 4. $\angle G = \angle E$ | 3 ve $\triangle DEG$ içinde @thm:cgr-base-angles |
| 5. $\triangle DFG \cong \triangle DFE$ | 4, $F$'deki dik açılar ve $DG = DE$: AAK (@thm:pll-aas) |
| 6. $\triangle ABC \cong \triangle DEF$ | 2 ve 5, $A \leftrightarrow D$, $C \leftrightarrow F$, $B \leftrightarrow G \leftrightarrow E$ ile |
:::

5\. satır, Bölüm 3'teki AAK kuralını kullanır: iki açı, yani $\angle G$ ve dik açı, ve dik açının karşısındaki $DG$ kenarı. Bölüm 7 Pisagor bağıntısını ispatladıktan sonra DHK kuralı için ikinci bir ispat vardır: üçüncü kenarlar $\sqrt{AB^2 - AC^2}$ ve $\sqrt{DE^2 - DF^2}$ olduğundan eşittir ve KKK eşlik verir.

::: example ex:iso-rhs-use (Bir noktadan eşit uzaklıklar)
$\ell$ doğrusunun $F$ ve $G$ noktaları, $\ell$ üzerinde olmayan bir $P$ noktasına aynı uzaklıktadır: $PF = PG$. $H$, $P$'den inen dikmenin ayağı olsun. O zaman $\triangle PHF$ ve $\triangle PHG$ üçgenlerinin $H$'de dik açıları, eşit hipotenüsleri $PF = PG$ ve ortak kenarı $PH$ vardır. @thm:iso-rhs gereği eştirler, bu yüzden $HF = HG$ olur. Dikme ayağı $FG$'nin orta noktasıdır.
:::

::: check chk:iso-shortest
1. Bir $P$ noktası bir $\ell$ doğrusuna 5 cm uzaklıktadır. $P$'den $\ell$ üzerindeki bir noktaya giden bir doğru parçası 4 cm uzunluğunda olabilir mi? $P$'den $\ell$'ye giden iki farklı doğru parçası 5 cm olabilir mi?
2. İki dik üçgenin hipotenüsleri 13 cm'dir ve her birinin 5 cm'lik bir dik kenarı vardır. Eş midirler? Kuralın adını söyleyin.
3. İki dik üçgenin dik kenarları 5 cm ile 12 cm ve 12 cm ile 5 cm'dir. Eş midirler? Kuralın adını söyleyin.
:::
