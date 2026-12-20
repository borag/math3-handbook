---
title: AAK kuralı ve işe yaramayan bir üçlü
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/06-pll-aas.md
source_hash: "b84d9292"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, eş üçgenler için üç kural verdi: KAK (@def:cgr-axiom-sas), AKA (@thm:cgr-asa) ve KKK (@thm:cgr-sss). AKA kuralında verilen kenar, verilen iki açının arasındadır. Peki kenar aralarında değilse ne olur?

::: theorem thm:pll-aas (AAK kuralı)
$ABC$ ve $DEF$ üçgenlerinde $\angle A = \angle D$, $\angle B = \angle E$ ve $BC = EF$ olsun. O zaman $\triangle ABC \cong \triangle DEF$ olur.
:::

::: proof
| İfade | Gerekçe |
| --- | --- |
| 1. $\angle A = \angle D$ ve $\angle B = \angle E$ | verilen |
| 2. $\angle C = \angle F$ | 1 ve @cor:pll-angle-facts (c) |
| 3. $BC = EF$ | verilen |
| 4. $\triangle ABC \cong \triangle DEF$ | $\angle B = \angle E$, $BC = EF$, $\angle C = \angle F$ ve AKA, @thm:cgr-asa |
:::

$BC$ kenarı, $B$ ve $C$ köşelerindeki açıların arasındadır. Bu yüzden üçüncü açıların eşit olduğunu bildiğimiz anda AKA kuralı uygulanır. Köşelerin sırası her zamanki gibi önemlidir: eşit $BC$ kenarı $A$ açısının karşısındadır ve $EF$ kenarı, ona karşılık gelen $D$ açısının karşısındadır.

İspat iç açılar toplamını, dolayısıyla Aksiyom 6'yı kullanır. AAK kuralı tarafsız geometride de doğrudur, ama o zaman ispat iç açılar toplamından kaçınmalıdır. @exr:pll-aas-neutral, dış açı eşitsizliğiyle böyle bir ispat verir.

::: example ex:pll-equal-altitudes
$AB = AC$ olan bir $ABC$ ikizkenar üçgeninde, $B$'den $AC$ doğrusuna inen dikme doğruyu $D$'de, $C$'den $AB$ doğrusuna inen dikme doğruyu $E$'de keser. $D$ ve $E$ kenarlar üzerinde olduğunda $BD = CE$ olduğunu ispatlayalım. $BDC$ ve $CEB$ üçgenlerini karşılaştırın. Dik açıları eşittir: $\angle BDC = \angle CEB$. $\angle DCB$ ve $\angle EBC$ açıları ikizkenar üçgenin taban açılarıdır ve @thm:cgr-base-angles gereği eşittir. $BC$ kenarı ortaktır ve iki üçgende de dik açının karşısındadır. $B \leftrightarrow C$, $D \leftrightarrow E$, $C \leftrightarrow B$ eşlemesiyle AAK kuralından $\triangle BDC \cong \triangle CEB$ buluruz, dolayısıyla $BD = CE$ olur.
:::

::: example ex:pll-aas-bridge
Paralel $\ell$ ve $m$ doğrularını $AC$ ve $BD$ doğru parçaları kesiyor; $A$, $B$ noktaları $\ell$ üzerinde, $C$, $D$ noktaları $m$ üzerindedir. Doğru parçaları $M$'de kesişir ve $AB = CD$'dir. $M$'nin her iki doğru parçasının orta noktası olduğunu ispatlayalım. @thm:pll-parallel-alternate gereği $\angle BAM = \angle DCM$ olur; bunlar $AC$ kesenine göre iç ters açılardır. @thm:prf-vertical-angles gereği $\angle AMB = \angle CMD$ olur. Verilen $AB$ ve $CD$ kenarları, bu ters açıların karşısındadır. AAK kuralından $\triangle AMB \cong \triangle CMD$ olur, dolayısıyla $AM = CM$ ve $BM = DM$ bulunur.
:::

Şimdi işe yaramayan üçlüye gelelim. İki kenar ve aralarında olmayan bir açı, bir üçgeni belirlemez.

::: pitfall pit:pll-ssa (KKA bir kural değildir)
İki üçgenin iki kenarı ve bir açısı eşit olsun; açı bu iki kenarın arasında olmasın. Bu üçgenlerin eş olması gerekmez. @fig:pll-ssa içinde $ABC$ ve $ABC'$ üçgenlerinin ortak $AB$ kenarı, $A$'da ortak açısı ve $BC = BC'$ eşitliği vardır. Ama $AC \ne AC'$ olduğundan eş değildirler. $B$ merkezli çember, $A$'dan çıkan ışını iki noktada keser ve her nokta bir üçgen verir. Gerekçe olarak “KKA” yazan bir ispat yanlıştır. Bölüm 4, verilen açı dik açı olduğunda bu yolun işe yaradığını gösterir.
:::

::: figure fig:pll-ssa {fig=s16-pll-ssa width=0.57}
$ABC$ ve $ABC'$ üçgenlerinin $AB$ kenarı aynıdır, $A$'daki açısı aynıdır ve $BC = BC'$'dir, ama eş değildirler.
:::

AAA diye bir kural da yoktur. Üç açısı da aynı olan iki üçgen farklı büyüklükte olabilir; S12'deki bir büyütme bunu gösterir. Bu tür üçgenler benzerdir ve Bölüm 6, benzer üçgenler için kuralları ispatlar.

Eş üçgenler için şimdiye kadarki kurallar şunlardır.

| Kural | Verilenler | Durum |
| --- | --- | --- |
| KAK | iki kenar ve aralarındaki açı | Aksiyom 5 |
| AKA | iki açı ve aralarındaki kenar | @thm:cgr-asa |
| KKK | üç kenar | @thm:cgr-sss |
| AAK | iki açı ve aralarında olmayan bir kenar | @thm:pll-aas |
| KKA | iki kenar ve aralarında olmayan bir açı | kural değil |
| AAA | üç açı | kural değil |

::: check chk:pll-aas
1. İki üçgende $\angle A = \angle D = 40^\circ$, $\angle C = \angle F = 75^\circ$ ve $AB = DE$ olsun. Bu üçgenler eş midir? Hangi kuralla?
2. Bir üçgende $AB = 7$, $BC = 5$ ve $\angle A = 30^\circ$ olsun. Bu veriler üçgeni belirler mi? @fig:pll-ssa içindeki resmi kullanın.
3. AAA neden eş üçgenler için bir kural değildir?
:::
