---
title: AKA kuralı
source: content/S16-euclidean-geometry/02-congruent-triangles/04-cgr-asa.md
source_hash: "3b8ff274"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir üçgenin iki açısının ortak bir kenarı vardır. $ABC$ üçgeninde $A$ ve $B$ köşelerindeki açıların ikisinin de bir kolu $AB$ kenarıdır. $AB$, $\angle A$ ve $\angle B$ açılarının arasındaki kenardır; ona kısaca **aradaki kenar** deriz.

Bir üçgenin bir kenarını ve bu kenarın iki ucundaki açıları bildiğinizi varsayın. Kenarı çizin ve iki ucuna, kenarın aynı tarafında kalacak biçimde iki açıyı çizin. İki serbest kol tek bir noktada kesişir, bu nokta üçüncü köşedir. Yani yine veriler üçgeni belirliyor gibi görünür. Bu kez bunu KAK kuralından ispatlayabiliriz.

::: theorem thm:cgr-asa (AKA)
$ABC$ ve $DEF$ üçgenlerinde şu eşitlikler olsun:
$$ \angle A = \angle D, \qquad AB = DE, \qquad \angle B = \angle E. $$
O zaman $\triangle ABC \cong \triangle DEF$ olur.
:::

İspatın fikri @fig:cgr-asa içindedir. $AC = DF$ olduğunu bilmiyoruz. Bu yüzden bu özelliğe sahip bir $C'$ noktası alırız, sonra $C'$ noktasının $F$ noktası olduğunu gösteririz.

::: figure fig:cgr-asa {fig=s16-cgr-asa width=0.87}
AKA kuralının ispatı. (a) Veriler: $AB$ kenarı ve uçlarındaki açılar. (b) $DF$ ışını üzerinde $DC' = AC$ olan $C'$ noktası. İspat, $C'$ noktasının çizimdeki gibi $F$ noktasından ayrı olamayacağını gösterir: $C' = F$.
:::

::: proof
@fig:cgr-asa içindeki resme bakın.

| İfade | Gerekçe |
| --- | --- |
| 1. $DF$ ışını üzerinde $DC' = AC$ olan bir $C'$ noktası vardır | cetvel aksiyomu, @def:prf-axiom-ruler |
| 2. $\angle EDC' = \angle EDF = \angle BAC$ | $C'$ noktası $DF$ ışını üzerindedir; verilen |
| 3. $DE = AB$ | verilen |
| 4. $\triangle ABC \cong \triangle DEC'$ | KAK, @def:cgr-axiom-sas, 1, 2 ve 3 ile |
| 5. $\angle DEC' = \angle ABC = \angle DEF$ | 4'ün karşılıklı elemanları; verilen |
| 6. $C'$ ve $F$ noktaları $DE$ doğrusunun aynı tarafındadır | $D$ noktasından çıkan tek bir ışın üzerindedirler, @lem:prf-ray-one-side |
| 7. $EC'$ ve $EF$ ışınları aynı ışındır | 5 ve 6: $DE$ doğrusunun bir tarafında $E$ noktasından çıkan yalnızca bir ışın $ED$ ile bu açıyı yapar, @def:prf-axiom-protractor |
| 8. $C' = F$ | $C'$ ve $F$ noktaları $DF$ doğrusu üzerinde ve $EF$ doğrusu üzerindedir; bu doğrular yalnızca bir noktada kesişir, @thm:prf-lines-meet-once |
| 9. $\triangle ABC \cong \triangle DEF$ | 4 ve 8 |
:::

8\. satırdaki $DF$ ve $EF$ doğruları farklı doğrulardır, çünkü $D$, $E$ ve $F$ bir üçgenin köşeleridir.

Böylece KAK kuralı, Bölüm 1'in aksiyomlarıyla birlikte AKA kuralını ispatlar. Bundan sonra AKA kuralını KAK kuralı kadar rahatça kullanırız.

::: example ex:cgr-river
Bir asker bir nehrin kıyısında, $S$ noktasında duruyor ve karşı kıyıdaki bir $T$ noktasına olan $ST$ uzaklığını, yani nehrin genişliğini bulmak istiyor. Elinde hiçbir araç yok. Dimdik durur; gözleri $S$ noktasının tam üstündeki $E$ noktasındadır. Şapkasını, siperliğinin kenarı $T$ noktasına giden bakış doğrusu üzerine gelene kadar eğer. Sonra arkasını döner, başının eğimini aynı tutar ve kendi kıyısında, siperliğin kenarından geçen bakış doğrusu üzerindeki $U$ noktasını not eder. $SU$ uzaklığını adımlarıyla ölçer. Bu, nehrin genişliğidir.

Neden işe yarar? Zemin düzdür ve asker dik durur, bu yüzden $\angle EST = \angle ESU = 90^\circ$ olur. Eğimi aynıdır, bu yüzden $\angle SET = \angle SEU$ olur. $ES$ kenarı ortaktır ve $E$ ile $S$ köşelerindeki iki açının arasındaki kenardır. AKA kuralına göre $E \to E$, $S \to S$, $T \to U$ eşlemesiyle $\triangle EST \cong \triangle ESU$ olur. Demek ki $ST = SU$.
:::

Dördüncü bir kural daha vardır: AAK, yani iki açı ve bu açıların arasında olmayan bir kenar. O da doğrudur, ama ispatı için üçgenin iç açıları toplamı gerekir ve bunu Bölüm 3 ispatlar. Şimdilik açıların arasında olmayan bir kenar bize yetmez.

::: check chk:cgr-asa
1. $KLM$ üçgeninde $\angle K$ ve $\angle M$ açılarının arasındaki kenarı söyleyin.
2. $ABC$ ve $PQR$ üçgenlerinde $\angle B = \angle Q$, $BC = QR$ ve $\angle C = \angle R$ olduğunu biliyoruz. AKA kuralının verdiği eşliği yazın.
3. AKA kuralının ispatında $C'$ noktasını neden $DF$ doğrusunun herhangi bir yerinde değil de $DF$ ışını üzerinde alırız?
:::
