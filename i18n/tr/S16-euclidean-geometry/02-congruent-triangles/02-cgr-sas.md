---
title: KAK aksiyomu
source: content/S16-euclidean-geometry/02-congruent-triangles/02-cgr-sas.md
source_hash: "bb24ba65"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir üçgenin iki kenarı bir köşede kesişir ve orada bir açı oluşturur. $ABC$ üçgeninde $AB$ ve $AC$ kenarları $A$ köşesinde kesişir ve $\angle BAC$ açısı bu kenarların arasında kalır. $\angle BAC$, $AB$ ve $AC$ kenarlarının arasındaki açıdır; ona kısaca **aradaki açı** deriz. $\angle B$ açısı $AB$ ve $AC$ kenarlarının arasında değildir: yalnızca $AB$ kenarının bir ucunda yer alır.

Bir üçgenin iki kenarını ve bu kenarların arasındaki açıyı bildiğinizi varsayın. Açıyı çizin ve iki uzunluğu kollarının üzerine işaretleyin. İki işaret öbür iki köşedir ve aralarındaki doğru parçası üçüncü kenardır. Demek ki iki kenar ve aradaki açı üçgeni belirliyor gibi görünür. İlk kuralımız tam da bunu söyler ve onu bir aksiyom olarak kabul ederiz.

::: definition def:cgr-axiom-sas (Aksiyom 5: KAK)
$ABC$ ve $DEF$ üçgenlerinde şu eşitlikler olsun:
$$ AB = DE, \qquad \angle A = \angle D, \qquad AC = DF. $$
O zaman $\triangle ABC \cong \triangle DEF$ olur.
:::

KAK adı, elemanları üçgen üzerindeki sıralarıyla sayar: bir kenar, ucundaki açı ve sonraki kenar. @fig:cgr-sas işaretleri gösteriyor.

::: figure fig:cgr-sas {fig=s16-cgr-sas width=0.83}
KAK verileri: $AB = DE$ (bir çentik), $AC = DF$ (iki çentik) ve $A$ ile $D$ köşelerindeki aradaki açılar eşittir. Aksiyom üçgenlerin eş olduğunu söyler, dolayısıyla $BC = EF$, $\angle B = \angle E$ ve $\angle C = \angle F$ de olur.
:::

## Neden bir aksiyom?

Öklid KAK kuralını ispatlamıştı. Birinci kitabının dördüncü önermesi olan ispatı, $ABC$ üçgenini $DEF$ üçgeninin üzerine koyar: $A$ noktası $D$ üzerine, $AB$ ise $DE$ boyunca gelir. Sonra geri kalanın da çakışması gerektiğini söyler [@heath1908]. Bu yönteme üst üste koyma denir. Bir üçgeni taşır ve taşırken üçgenin uzunluklarını ve açılarını koruduğunu varsayar. Öklid'in postülatlarının hiçbiri böyle taşımaların var olduğunu söylemez, Bölüm 1'deki dört aksiyomumuzun hiçbiri de söylemez.

Gerçekten de ilk dört aksiyom KAK kuralını ispatlayamaz. Sonraki not, ilk dört aksiyomun geçerli olduğu ama KAK kuralının geçerli olmadığı bir dünya verir. Bu yüzden listeye KAK kuralını ya da taşımalarla ilgili bir aksiyomu eklemeliyiz. Hilbert'ten [@hilbert1902] bu yana çoğu modern sistem KAK kuralını ya da onun bir kısmını seçer.

::: remark rem:cgr-taxicab
Koordinat düzleminde $(x_1, y_1)$ noktasından $(x_2, y_2)$ noktasına uzaklığı, bir taksinin sokaklardan oluşan bir ızgarada gitmesi gibi, $|x_1 - x_2| + |y_1 - y_2|$ olarak ölçün. Doğruları ve alışılmış açı ölçüsünü değiştirmeyin. İlk dört aksiyomun hâlâ geçerli olduğu kontrol edilebilir. Şimdi $A = (0, 0)$, $B = (2, 0)$, $C = (0, 2)$ ve $D = (0, 0)$, $E = (1, 1)$, $F = (-1, 1)$ alın. Taksi uzaklığında $AB = 2 = DE$ ve $AC = 2 = DF$ olur, $A$ ve $D$ köşelerindeki açıların ikisi de dik açıdır. Ama $BC = 2 + 2 = 4$ iken $EF = 2 + 0 = 2$ olur. Yani bu dünyada KAK kuralı geçerli değildir.
:::

## KAK kuralının ilk kullanımı

Aksiyom, ispatlar için bir araçtır. İşte onunla yapılan ilk ispat; @def:prf-two-column içindeki gibi iki sütunludur. @fig:cgr-bisect içindeki resme bakın.

::: figure fig:cgr-bisect {fig=s16-cgr-bisect width=0.45}
$AB$ ve $CD$ doğru parçalarının orta noktası aynı $M$ noktasıdır. $AMC$ ve $BMD$ üçgenleri KAK kuralı gereği eştir.
:::

::: example ex:cgr-bisect
$AB$ ve $CD$ doğru parçaları, @fig:cgr-bisect içindeki gibi, ikisinin de orta noktası olan bir $M$ noktasında kesişiyor. $AC = BD$ olduğunu ispatlayalım.

Önce eşlemeyi seçeriz. $M$ köşesindeki eşit kenarlar $AM$ ile $BM$ ve $CM$ ile $DM$ kenarlarıdır. Böylece $A \to B$, $M \to M$ ve $C \to D$ olur ve $\triangle AMC$ üçgenini $\triangle BMD$ üçgeniyle karşılaştırırız.

| İfade | Gerekçe |
| --- | --- |
| 1. $AM = BM$ | $M$, $AB$ doğru parçasının orta noktasıdır |
| 2. $\angle AMC = \angle BMD$ | ters açılar, @thm:prf-vertical-angles |
| 3. $CM = DM$ | $M$, $CD$ doğru parçasının orta noktasıdır |
| 4. $\triangle AMC \cong \triangle BMD$ | KAK, @def:cgr-axiom-sas, 1, 2 ve 3 ile |
| 5. $AC = BD$ | 4'ün karşılıklı elemanları |

Aynı eşlik, ek bir çaba gerektirmeden $\angle MAC = \angle MBD$ ve $\angle MCA = \angle MDB$ eşitliklerini de verir.
:::

2\. satıra bakın. $\angle AMC$ açısı, 1. ve 3. satırlardaki $AM$ ve $CM$ kenarlarının arasında kalır. Yani KAK kuralının istediği gibi aradaki açıdır. KAK kuralını kullanmadan önce açının iki kenarın arasında, onların kesiştiği köşede durduğunu kontrol edin. Böyle olmadığında nelerin ters gidebileceğini @sec:cgr-using gösterir.

::: check chk:cgr-sas
1. $PQR$ üçgeninde $PQ$ ve $QR$ kenarlarının arasındaki açı hangisidir?
2. $ABC$ ve $XYZ$ üçgenlerinde $AB = XY$, $BC = YZ$ ve $\angle B = \angle Y$ olduğunu biliyoruz. KAK bir eşlik verir mi? Veriyorsa eşliği harfler doğru sırada olacak biçimde yazın.
3. Aynı üçgenlerde $AB = XY$, $BC = YZ$ ve $\angle A = \angle X$ olduğunu biliyoruz. KAK bir eşlik verir mi?
:::
