---
title: Dönmeler
source: content/S12-geometry-and-transformations/04-slides-flips-turns/04-mov-turns.md
source_hash: "5fc58dc9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dönme, sayfanın bir noktasını iğneyle sabitler ve sayfayı o nokta etrafında çevirir. S7, Bölüm 4'te [[turn-symmetry|dönme simetrisini]] denemek için aydınger kâğıdına çizilmiş bir şekli döndürmüştünüz. Bir dönmenin bir merkezi ve bir açısı vardır, ayrıca yönünü de söylemeliyiz. Bu kitapta dönme her zaman saat yönünün tersine gider, yani akrebin ve yelkovanın gittiği yönün tersine. S7, Bölüm 1 bu yöne [[anticlockwise|saat yönünün tersi]] der.

::: definition def:mov-turn (Dönme)
$O$ bir nokta ve $\theta$ derece cinsinden bir açı olsun. $O$ noktası etrafında $\theta$ kadar **dönme**, $O$'yu yerinde bırakan ve $O$'dan farklı her $P$ noktasını şu iki özelliğe sahip $P'$ noktasına götüren harekettir:

1. $OP' = OP$;
2. $OP$ ışınından $OP'$ ışınına, saat yönünün tersine ölçülen açı $\theta$'dır.

$O$ noktasına **dönme merkezi** denir. Dönmeye günlük dilde döndürme de denir.
:::

@fig:mov-turn-def içinde $70^\circ$'lik dönme $P$'yi $P'$'ye götürür. $P$ noktası merkezi $O$ olan bir çember üzerinde hareket eder, çünkü $O$'ya uzaklığı değişmez. $\theta$ harfi Yunan alfabesindeki teta harfidir. Onu bir açının ölçüsü için kullanırız.

::: figure fig:mov-turn-def {fig=s12-mov-turn-def width=0.5}
$O$ etrafında $70^\circ$'lik dönme. $OP$ ve $OP'$ doğru parçalarının uzunluğu aynıdır ve $OP$'den $OP'$'ye saat yönünün tersine açı $70^\circ$'dir.
:::

Üç dönmenin adı vardır. Çeyrek dönüş, bir dik açı kadar, yani $90^\circ$'lik dönmedir. $180^\circ$'lik dönme bir **yarım dönüş**tür. $360^\circ$'lik dönme bir [[full-turn|tam dönüştür]] ve her noktayı başladığı yere geri getirir. Saat yönünde $90^\circ$'lik bir dönme, her noktayı saat yönünün tersine $270^\circ$'lik dönmenin götürdüğü yere götürür. Bu yüzden ikinci bir yöne ihtiyacımız yoktur.

## Orijin etrafında yarım dönüş

::: proposition prop:mov-half-turn (Orijin etrafında yarım dönüş)
Orijin $O$ etrafında yarım dönüş, $(x, y) \mapsto (-x, -y)$ hareketidir.
:::

::: proof
$O$'dan farklı bir $P(x, y)$ noktası alın ve $Q = (-x, -y)$ olsun. $O$'dan $P$'ye gitmek için $x$ kadar sağa ve $y$ kadar yukarı gidersiniz. $O$'dan $Q$'ya gitmek için aynı yürüyüşü ters yönde yaparsınız: $x$ kadar sola ve $y$ kadar aşağı. Böylece $Q$, $PO$ doğrusu üzerindedir, $O$'nun öbür tarafındadır ve $OQ = OP$ olur. $OQ$ ışını, $OP$ ışınının tersi yönünü gösterir, bu yüzden $OP$'den $OQ$'ya açı bir doğru açıdır, $180^\circ$. Demek ki $Q$, $P$'nin görüntüsünün iki özelliğine de sahiptir ve $Q = P'$ olur. Orijin $(-0, -0) = (0, 0)$ noktasına gider, yani yerinden oynamaz.
:::

İspat, $O$'nun her $PP'$ doğru parçasının orta noktası olduğunu gösterir. @fig:mov-half-turn bir üçgeni ve görüntüsünü gösteriyor. Yarım dönüşü S10'daki simetriklerle karşılaştırın. $(x, y) \mapsto (-x, -y)$ kuralı, önce $x$ eksenine göre, sonra $y$ eksenine göre yansımadır. S7, Bölüm 4'te aynı bilgiyi görmüştünüz: birbirine dik iki simetri doğrusu bir yarım dönüş verir.

::: figure fig:mov-half-turn {fig=s12-mov-half-turn width=0.65}
Orijin etrafında yarım dönüş, $A(2, 1)$, $B(5, 1)$, $C(3, 3)$ noktalarını $A'(-2, -1)$, $B'(-5, -1)$, $C'(-3, -3)$ noktalarına götürür. Bir noktadan görüntüsüne çizilen her kesikli doğru parçasının orta noktası orijindir.
:::

## Orijin etrafında çeyrek dönüş

Bir çeyrek dönüş, koordinat düzleminin dört yönünü değiştirir. “Sağa” yönünü “yukarı”ya, “yukarı”yı “sola”, “sola”yı “aşağı”ya ve “aşağı”yı “sağa” çevirir. Kuralı bulmak için bunu kullanırız.

::: proposition prop:mov-quarter-turn (Orijin etrafında çeyrek dönüş)
Orijin etrafında saat yönünün tersine çeyrek dönüş, $(x, y) \mapsto (-y, x)$ hareketidir.
:::

::: proof
$P = (x, y)$ ve $E = (x, 0)$ olsun. $O$'dan $P$'ye gitmek için $x$ ekseni boyunca $O$'dan $E$'ye, sonra $E$'den $P$'ye dik açıyla yürürsünüz. Dönme bu yürüyüşü, $O$'dan $E'$'ye ve $E'$'den $P'$'ye bir yürüyüşe götürür. Hareketlerin temel bilgisine göre iki parçanın uzunlukları aynıdır ve $E'$ köşesindeki açı bir dik açıdır.

Önce @fig:mov-quarter-turn içindeki gibi $x > 0$ ve $y > 0$ olsun. İlk parça $x$ kadar sağa gider, bu yüzden dönmeden sonra $x$ kadar yukarı gider ve $E' = (0, x)$ olur. $E$'de yürüyüş soluna döner ve $y$ kadar yukarı gider. Bir dönme aydınger kâğıdını ters çevirmez, bu yüzden sola dönüş sola dönüş olarak kalır (@prop:mov-sense). $E'$'de yürüyüş yine soluna döner. “Yukarı”nın solu “sola”dır. Böylece $P' = (0 - y, \; x) = (-y, x)$ olur.

$x$ ya da $y$ negatifse yürüyüşün bir parçası ters yöne gider ve dönme onun yönünü aynı biçimde değiştirir. Örneğin $x < 0$ ise ilk parça $-x$ kadar sola gider, bu yüzden dönmeden sonra $-x$ kadar aşağı gider ve yine $(0, x)$ noktasına varır. Böylece her durumda $P' = (-y, x)$ olur.
:::

::: figure fig:mov-quarter-turn {fig=s12-mov-quarter-turn width=0.6}
Orijin etrafında çeyrek dönüş, $P(4, 2)$ noktasını $P'(-2, 4)$ noktasına götürür. 4 sağa ve 2 yukarı yürüyüşü, 4 yukarı ve 2 sola yürüyüşe dönüşür. $POP'$ açısı bir dik açıdır.
:::

Çeyrek dönüş, $(1, 0)$ noktasını $(0, 1)$ noktasına götürür, yani pozitif $x$ ekseni üzerindeki bir noktayı pozitif $y$ ekseni üzerindeki bir noktaya. Bu, yönü kontrol etmek için iyi bir yoldur. $(x, y) \mapsto (y, -x)$ kuralı $(1, 0)$ noktasını $(0, -1)$ noktasına götürür: bu, saat yönündeki çeyrek dönüştür, yani saat yönünün tersine $270^\circ$'lik dönmedir.

::: pitfall pit:mov-quarter-sign (İşaret yeni birinci koordinata konur)
Bir öğrenci $(3, 5)$ noktasını çeyrek tur döndürür ve $(5, -3)$ yazar. Bu, saat yönündeki dönmedir. $(1, 0)$ ile deneyin: saat yönünün tersine çeyrek dönüş $(0, 1)$ vermelidir. Doğru görüntü $(-5, 3)$'tür: koordinatların yerlerini değiştirin, sonra yeni birinci koordinatın işaretini değiştirin.
:::

## Başka bir nokta etrafında dönme

Bir dönmenin merkezi orijin olmak zorunda değildir. Merkezi bir öteleme ile orijine taşıyın, orada döndürün ve geri öteleyin.

::: example ex:mov-turn-about-p ($(2, 1)$ noktası etrafında çeyrek dönüş)
$A(4, 5)$ noktasını $P(2, 1)$ noktası etrafında çeyrek tur döndürün.

Adım 1. $P$'den $A$'ya gidin: $4 - 2 = 2$ sağa ve $5 - 1 = 4$ yukarı. Yani $P$'den $A$'ya $2$ birim sağa ve $4$ birim yukarı gidilir.

Adım 2. Yürüyüşü çeyrek tur döndürün: $(2, 4) \mapsto (-4, 2)$.

Adım 3. $P$'den $4$ birim sola ve $2$ birim yukarı gidin: $A' = (2 - 4, \; 1 + 2) = (-2, 3)$.

Genel olarak, $P(p, q)$ etrafında çeyrek dönüş, $(p + u, \; q + v)$ noktasını $(p - v, \; q + u)$ noktasına götürür.
:::

## Merkezi bulmak

Bir şekli ve bir dönme altındaki görüntüsünü görüyorsunuz ama merkezi görmüyorsunuz. Merkez nerede? $O$ merkezi, $A$'ya ne kadar uzaksa $A'$'ya de o kadar uzaktır, çünkü $OA' = OA$. $A$'ya ve $A'$'ya eşit uzaklıktaki noktalar, @prop:ruc-equidistant gereği $AA'$ doğru parçasının orta dikmesinin noktalarıdır. Bölüm 5 bu bilgiyi ispatlar (@thm:cng-equidistant).

::: proposition prop:mov-find-centre (Merkez orta dikmelerin üzerindedir)
Bir dönme $A$'yı $A'$'ya ve $B$'yi $B'$'ye götürüyorsa ($A' \ne A$ ve $B' \ne B$), merkezi $AA'$ doğru parçasının orta dikmesi üzerinde ve $BB'$ doğru parçasının orta dikmesi üzerindedir. İki orta dikme kesişiyorsa merkez, onların kesişme noktasıdır.
:::

::: proof
$O$ merkezi için $OA = OA'$ olduğundan, @prop:ruc-equidistant gereği $AA'$ doğru parçasının orta dikmesi üzerindedir. Aynı biçimde $BB'$ doğru parçasının orta dikmesi üzerindedir. Kesişen iki doğrunun tam olarak bir ortak noktası vardır, bu yüzden $O$ o noktadır.
:::

@fig:mov-find-centre yöntemi gösteriyor. $AA'$ ve $BB'$ doğru parçalarını çizin, orta dikmelerini cetvel ve pergelle çizin ve kesiştikleri noktayı işaretleyin.

::: figure fig:mov-find-centre {fig=s12-mov-find-centre width=0.7}
$ABC$ üçgenini $A'B'C'$ üçgenine götüren dönmenin $O$ merkezi, $AA'$ doğru parçasının orta dikmesi üzerinde ve $BB'$ doğru parçasının orta dikmesi üzerindedir. İki kesikli orta dikme $O$'da kesişir.
:::

::: check chk:mov-turns
1. $(5, -2)$ noktasını orijin etrafında bir yarım tur, bir de çeyrek tur döndürün.
2. Orijin etrafında bir çeyrek dönüş bir noktayı $(-3, 7)$ noktasına götürüyor. Bu nokta hangisiydi?
3. Orijin etrafında iki çeyrek dönüşle aynı işi yapan dönme hangisidir? Kurallarla kontrol edin.
4. $(6, 1)$ noktasını $(3, 3)$ noktası etrafında çeyrek tur döndürün.
:::
