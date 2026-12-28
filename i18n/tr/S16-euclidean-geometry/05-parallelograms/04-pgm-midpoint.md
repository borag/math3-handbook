---
title: Orta taban teoremi
source: content/S16-euclidean-geometry/05-parallelograms/04-pgm-midpoint.md
source_hash: "bdbbb978"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$ABC$ bir üçgen olsun ve $M$ ile $N$, $AB$ ve $AC$ kenarlarının orta noktaları olsun. $MN$ doğru parçası üçgenin bir **orta taban**ıdır. Her üçgenin her kenar çifti için bir tane olmak üzere üç orta tabanı vardır. Birkaç üçgen çizin ve ölçün: $MN$ orta tabanı hep $BC$'ye paralel görünür ve onun yarısı kadar uzundur.

::: theorem thm:pgm-midpoint (Orta taban teoremi)
$M$ ve $N$, $ABC$ üçgeninin $AB$ ve $AC$ kenarlarının orta noktaları olsun. O hâlde $MN \parallel BC$ ve $MN = \tfrac{1}{2} BC$ olur.
:::

İspatın fikri, orta tabanı iki katına çıkarmaktır. $MN$'yi $N$'nin ötesine, $NP = MN$ olacak şekilde bir $P$ noktasına kadar uzatın. O zaman $MP$, $MN$'nin iki katıdır ve $MBCP$'nin bir paralelkenar olduğunu göstereceğiz, böylece $MP = BC$ olur. @fig:pgm-midpoint (b) çizimi gösteriyor. İspatta, noktaların doğruların hangi tarafında olduğuna dikkat etmek gerekir. Bu yüzden onu iki sütunlu yazıyoruz ve 7. ve 8. satırları ispattan sonra açıklıyoruz.

::: figure fig:pgm-midpoint {fig=s16-pgm-midpoint width=0.83}
(a) $MN$ orta tabanı $BC$'ye paraleldir ve onun yarısı kadar uzundur. (b) İspat: $P$, $MN$ ışını üzerindedir ve $NP = MN$ olur. $AMN$ ve $CPN$ üçgenleri eştir, $MBC$ ve $CPM$ üçgenleri de eştir.
:::

::: proof
| İfade | Gerekçe |
| --- | --- |
| 1. $N$, $M$ ile $P$ arasında olacak ve $NP = NM$ olacak şekilde bir $P$ noktası vardır | cetvel aksiyomu, @def:prf-axiom-ruler |
| 2. $AN = CN$ ve $\angle ANM = \angle CNP$ | $N$, $AC$'nin orta noktasıdır; ters açılar, @thm:prf-vertical-angles |
| 3. $\triangle ANM \cong \triangle CNP$ | KAK, @def:cgr-axiom-sas, 2 ile ve $NM = NP$ ile |
| 4. $CP = AM = MB$ ve $\angle NAM = \angle NCP$ | 3'ün karşılıklı elemanları; $M$, $AB$'nin orta noktasıdır |
| 5. $M$ ve $P$, $AC$ doğrusunun farklı taraflarındadır | $MP$ doğru parçası $AC$ doğrusunu $N$'de keser, Aksiyom 3 (a), @def:prf-axiom-plane |
| 6. $AB \parallel CP$ | 4 ve 5'e göre $\angle MAC$ ve $\angle PCA$ eşit iç ters açılardır, @thm:pll-alternate-parallel |
| 7. $B$ ve $P$, $MC$ doğrusunun farklı taraflarındadır | aşağıya bakın |
| 8. $\angle BMC = \angle PCM$ | $AB$ ve $CP$ paralel doğrularının $MC$ keseninin iç ters açıları, 7 ile, @thm:pll-parallel-alternate |
| 9. $\triangle MBC \cong \triangle CPM$ | KAK, 4'ten $MB = CP$ ile, 8 ile ve ortak $MC$ kenarı ile |
| 10. $BC = PM$ ve $\angle BCM = \angle PMC$ | 9'un karşılıklı elemanları |
| 11. $MP \parallel BC$ | 7 ve 10'a göre $\angle PMC$ ve $\angle BCM$ eşit iç ters açılardır, @thm:pll-alternate-parallel |
| 12. $MN \parallel BC$ ve $MN = \tfrac{1}{2} MP = \tfrac{1}{2} BC$ | $N$, $MP$ doğrusu üzerindedir ve onun orta noktasıdır; 10 ve 11 |
:::

7\. satır, @lem:prf-ray-one-side lemmasını üç kez kullanır. $M$ noktası $MC$ doğrusu üzerindedir ve $B$, $MA$ ışınının zıt ışını üzerindedir. Bu yüzden $B$, $MC$ doğrusunun $A$'dan farklı tarafındadır. $C$ noktası $MC$ doğrusu üzerindedir ve $N$, $CA$ ışını üzerindedir. Bu yüzden $N$, $A$ ile aynı taraftadır. Son olarak $M$ noktası $MC$ doğrusu üzerindedir ve $P$, $MN$ ışını üzerindedir. Bu yüzden $P$, $N$ ile aynı taraftadır, yani $A$ ile aynı taraftadır. Böylece $P$ ve $B$ farklı taraflardadır. Bir çizim bunu bir bakışta gösterir. İspat bunu çizimden almamalıdır, çünkü yanlış bir ispatın çizimi de doğru görünür, @pit:cgr-all-isosceles içindeki gibi.

Aksiyom 6'yı kullanan tek satır, 8. satırdır. Yani orta taban teoremi Öklid geometrisinin bir teoremidir ve paralellik aksiyomuna ihtiyaç duyar. @exr:pgm-midpoint-parallelogram alıştırmasında @thm:pgm-tests (d) ile bir ispat vereceksiniz. Bu ispat $MBCP$'nin dışbükey olduğunu varsayar ve 7. ve 8. satırların işini bu varsayım üstlenir.

::: example ex:pgm-pond
Bir gölet $B$ ve $C$ direklerinin arasında uzanıyor, bu yüzden $BC$'yi şerit metreyle ölçemeyiz. Her iki direğe de kuru zeminden ulaşılabilen bir $A$ noktası seçin. $AB$ ve $AC$'yi ölçün, orta noktalarını $M$ ve $N$ ile işaretleyin. $MN$'yi ölçün. $MN = 23$ m ise @thm:pgm-midpoint gereğince $BC = 46$ m olur.
:::

Orta taban teoreminin karşıtı, ikinci bir orta nokta yerine bir paralel doğrudan başlar.

::: theorem thm:pgm-midpoint-converse (Orta taban teoreminin karşıtı)
$M$, $ABC$ üçgeninin $AB$ kenarının orta noktası olsun. $M$'den geçen ve $BC$'ye paralel olan doğru, $AC$ kenarını orta noktasında keser.
:::

::: proof
$N$, $AC$'nin orta noktası olsun. @thm:pgm-midpoint gereğince $MN$ doğrusu $BC$'ye paraleldir. Verilen doğru da $BC$'ye paraleldir ve $M$'den geçer. $M$ noktası $BC$ doğrusu üzerinde değildir, bu yüzden Aksiyom 6'ya (@def:pll-axiom-parallel) göre $M$'den geçen ve $BC$'ye paralel olan yalnızca bir doğru vardır. Böylece verilen doğru $MN$ doğrusudur ve $AC$'yi $N$'de keser.
:::

Bu ispat @thm:pll-parallel-alternate teoremindeki örüntüyü izler: özelliğe sahip nesneyi kurun, sonra bir teklik aksiyomuyla onun başladığımız nesne olduğunu gösterin.

Bir üçgenin üç orta tabanı onu dört üçgene böler. Orta taban teoremine göre her orta taban bir kenarın yarısıdır, bu yüzden dört küçük üçgenin üç kenarı aynıdır ve KKK ile eştirler (@exr:pgm-medial). Ortadaki üçgen orta noktalar üçgenidir ve çevre uzunluğu $ABC$'nin çevre uzunluğunun yarısıdır.

::: check chk:pgm-midpoint
1. Bir üçgenin kenarları 6, 8 ve 11'dir. Üç orta tabanının uzunlukları nedir?
2. $ABC$ üçgeninde $M$, $AB$'nin orta noktasıdır ve $M$'den geçen, $BC$'ye paralel doğru $AC$'yi $X$'te keser. $AC = 9$ ise $AX$'i bulun.
3. @thm:pgm-midpoint ispatında 6. satır neden Aksiyom 6'ya ihtiyaç duymayan @thm:pll-alternate-parallel teoremini kullanabiliyor da 8. satır @thm:pll-parallel-alternate teoremine ihtiyaç duyuyor?
:::
