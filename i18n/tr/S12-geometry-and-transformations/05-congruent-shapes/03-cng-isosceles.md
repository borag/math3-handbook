---
title: İkizkenar üçgenler ve orta dikme
source: content/S12-geometry-and-transformations/05-congruent-shapes/03-cng-isosceles.md
source_hash: "79793bd5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir [[isosceles-triangle|ikizkenar üçgen]]in iki kenarı eşittir. Üçgeni simetri doğrusu boyunca katlarsanız taban açıları üst üste düşer. KAK eşlik kuralı bu katlamayı bir ispata dönüştürür.

## Taban açıları

::: theorem thm:cng-base-angles (İkizkenar üçgenin taban açıları)
$AB = AC$ olan bir $ABC$ üçgeninde $B$ ve $C$ köşelerindeki açılar eşittir.
:::

İspat, üçgeni kendisiyle karşılaştırır, ama köşeleri başka bir sırayla okur. @fig:cng-isosceles aynı üçgeni iki kez gösteriyor: bir kez $ABC$ olarak, bir kez de $ACB$ olarak.

::: figure fig:cng-isosceles {fig=s12-cng-isosceles width=0.55}
(a) $AB = AC$ olan $ABC$ üçgeni. (b) Aynı üçgen, $ACB$ olarak okunmuş. İki okumada iki kenar ve aralarındaki açı eşittir.
:::

::: proof
$ABC$ üçgenini $ACB$ üçgeniyle karşılaştırın. Bunlar aynı üç noktadır, yalnızca $B$ ile $C$ yer değiştirir. Elimizde şunlar var:
$$
AB = AC, \qquad AC = AB, \qquad \angle BAC = \angle CAB.
$$
Yani iki okumada iki kenar ve aralarındaki açı eşittir. @thm:cng-sas gereği $ABC \cong ACB$ olur. Karşılıklı açılar @prop:cng-parts gereği eşittir. İlk okumadaki $B$ açısı, ikinci okumadaki $C$ açısına karşılık gelir. Demek ki $\angle B = \angle C$.
:::

Bu ispat kısadır ama ilk kez gören öğrenciyi şaşırtabilir. İkinci bir üçgen çizilmez. İspattaki hareket, $B$'yi $C$'ye ve $C$'yi $B$'ye götüren, simetri doğrusuna göre yansımadır.

Karşıtı da doğrudur. Burada AKA eşlik kuralı işi görür.

::: theorem thm:cng-base-angles-converse (Eşit taban açıları eşit kenarlar verir)
$\angle B = \angle C$ olan bir $ABC$ üçgeninde $AB$ ve $AC$ kenarları eşittir.
:::

::: proof
$ABC$ üçgenini yine $ACB$ ile karşılaştırın. Elimizde şunlar var:
$$
\angle B = \angle C, \qquad BC = CB, \qquad \angle C = \angle B.
$$
Yani iki okumada bir kenar ve bu kenarın uçlarındaki iki açı eşittir. @thm:cng-asa gereği $ABC \cong ACB$ olur. İlk okumadaki $AB$ kenarı, ikinci okumadaki $AC$ kenarına karşılık gelir, bu yüzden $AB = AC$.
:::

Üç kenarı eşit olan bir üçgen üç farklı biçimde ikizkenardır. Bu yüzden @thm:cng-base-angles gereği üç açısı da eşittir. @thm:cng-base-angles-converse gereği üç açısı eşit olan bir üçgenin üç kenarı da eşittir.

::: pitfall pit:cng-base-angles (Taban açıları hangileridir?)
Taban açıları, üçüncü kenarın, yani tabanın uçlarındadır. Eşit kenarların kesiştiği köşede değildir. $PQ = QR$ olan bir $PQR$ üçgeninde eşit kenarlar $Q$'da kesişir, bu yüzden taban $PR$'dir ve eşit açılar $P$ ile $R$'dedir. Önce iki eşit kenarın kesiştiği köşeyi bulun, sonra diğer iki köşeyi alın.
:::

## Orta dikme

Bölüm 3'te @prop:ruc-equidistant önermesini ispatsız kullandık. Bu önerme, bir $P$ noktasının, ancak ve ancak $PA = PB$ ise $AB$ doğru parçasının orta dikmesi üzerinde olduğunu söyler. Şimdi iki yönü de ispatlıyoruz. @fig:cng-equidistant ispattaki üçgenleri gösteriyor.

::: figure fig:cng-equidistant {fig=s12-cng-equidistant width=0.5}
$P$ noktası $AB$'nin orta dikmesi üzerindedir ve $M$, $AB$'nin orta noktasıdır. $PMA$ ve $PMB$ üçgenleri eştir, bu yüzden $PA = PB$.
:::

::: theorem thm:cng-equidistant (Eşit uzaklıktaki noktalar)
$AB$ bir doğru parçası ve $M$ onun orta noktası olsun.

1. $P$, $AB$'nin orta dikmesi üzerindeyse $PA = PB$ olur.
2. $PA = PB$ ise $P$, $AB$'nin orta dikmesi üzerindedir.
:::

::: proof
1\. madde. $P = M$ ise $PA = MA = MB = PB$ olur. $P \ne M$ ise $PMA$ ve $PMB$ üçgenlerini karşılaştırın. $PM$ kenarı ortaktır ve $MA = MB$'dir. $M$'deki açıların ikisi de dik açıdır, çünkü $PM$ doğrusu $AB$'ye diktir. @thm:cng-sas gereği $PMA \cong PMB$ olur, bu yüzden $PA = PB$.

2\. madde. $PA = PB$ olsun. $P = M$ ise $P$ orta dikme üzerindedir. $P$ noktası, $AB$ doğrusu üzerinde başka bir yerde olamaz. Doğrunun, doğru parçası dışında kalan bir noktası uçlardan birine ötekinden daha yakındır. Doğru parçası üzerinde $M$'den farklı bir nokta da öyledir.

O hâlde $P$, $AB$ doğrusunun dışında olsun. $PAB$ üçgeni $PA = PB$ olan bir ikizkenar üçgendir, bu yüzden @thm:cng-base-angles gereği $\angle A = \angle B$ olur. Bu durumda $PMA$ ve $PMB$ üçgenlerinde $PA = PB$, $\angle A = \angle B$ ve $MA = MB$ vardır. @thm:cng-sas gereği $PMA \cong PMB$ olur. Bu yüzden $PMA$ ve $PMB$ açıları eşittir. Bunlar aynı zamanda $AB$ doğrusu üzerinde komşu açılardır, yani toplamları $180^\circ$'dir. Demek ki her biri $90^\circ$'dir ve $PM$ doğrusu $AB$'ye $M$'de diktir. @prop:apl-one-perpendicular gereği böyle yalnızca bir doğru vardır: orta dikme. Yani $P$ onun üzerindedir.
:::

@thm:cng-equidistant ile Bölüm 3'teki orta dikme çizimi artık ispatlanmış olur. İki noktadan ve görüntülerinden bir dönmenin merkezini bulan @prop:mov-find-centre da ispatlanmış olur.

::: example ex:cng-isosceles-angle (İkizkenar üçgende bir açı)
$ABC$ üçgeninde $AB = AC$ ve $\angle A = 40^\circ$ olsun. $\angle B$ açısını bulun.

Adım 1. @thm:cng-base-angles gereği $\angle B = \angle C$.

Adım 2. Bir üçgenin açılarının toplamı @thm:asum-triangle-sum gereği $180^\circ$'dir. Yani $2\,\angle B = 180^\circ - 40^\circ = 140^\circ$.

Adım 3. Demek ki $\angle B = 70^\circ$.
:::

::: check chk:cng-isosceles
1. $KLM$ üçgeninde $\angle L = \angle M = 55^\circ$ ve $KL = 6$. $KM$ kaç birim uzunluğundadır?
2. $P$ noktası için $PA = PB = 5$ ve $M$, $AB$'nin orta noktasıdır. $PMA$ açısı kaç derecedir?
3. @thm:cng-base-angles ispatında hangi hareket ilk okumayı ikinci okumanın üzerine götürür?
:::
