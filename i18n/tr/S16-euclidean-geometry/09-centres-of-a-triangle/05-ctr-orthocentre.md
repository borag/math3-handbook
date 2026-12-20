---
title: Diklik merkezi ve kâğıt katları
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/05-ctr-orthocentre.md
source_hash: "a0933992"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi açılıştaki kâğıt üçgene dönüyoruz. Önce katların oluşturduğu doğruları adlandıralım.

::: definition def:ctr-altitude (Üçgenin yüksekliği)
Bir üçgende bir köşeden geçen ve karşı kenarın doğrusuna dik olan doğruya **yükseklik** denir.
:::

@thm:pll-perpendicular-exists gereğince her köşeden tek bir yükseklik geçer. Yüksekliğin karşı doğru üzerindeki ayağı, Bölüm 4'teki gibi, köşeden inen dikmenin ayağıdır. S7'de üçgenin yüksekliği bir uzunluktu: bir köşenin karşı kenarın doğrusuna uzaklığı. Bu bölümde yükseklik bir doğrudur. S7'deki uzunluk, bu doğrunun köşeden ayağa kadar olan parçasının uzunluğudur.

## Katlar yüksekliklerdir

Kâğıdı $A$ köşesinden, $BC$ kenarı kendi üzerine düşecek biçimde katlayın ve kat izinin $BC$ doğrusunu $P$ noktasında kestiğini düşünün. Kat, $BC$ doğrusunun kat izinin bir yanındaki parçasını öbür yandaki parçasının üzerine yatırır. Bu yüzden kat izi ile $PB$ ışını arasındaki açıyı, kat izi ile $PC$ ışını arasındaki açının üzerine yatırır ve bu iki açı eşittir. Bu iki açı komşu bütünler açılardır, toplamları $180^\circ$ olur ve her biri $90^\circ$'dir. Kat izi, $A$'dan geçen ve $BC$'ye dik olan doğrudur: $A$'dan çizilen yüksekliktir.

Öyleyse baştaki soru şunu sorar: bir üçgenin üç yüksekliği noktadaş mıdır? @rem:ctr-method içindeki yöntem hemen işe yaramaz, çünkü bir yüksekliğin noktalarını tarif eden bir özellik bilmiyoruz, oysa orta dikmenin noktalarını eşit uzaklıklar tarif eder. Bunun yerine yükseklikleri daha büyük bir üçgenin orta dikmeleri yapacağız (@fig:ctr-orthocentre).

::: theorem thm:ctr-orthocentre (Yükseklikler noktadaştır)
$ABC$ üçgeninin üç yüksekliği $H$ noktasında kesişir.
:::

::: figure fig:ctr-orthocentre {fig=s16-ctr-orthocentre width=0.64}
$A$, $B$, $C$'den karşı kenarlara çizilen paralel doğrular $A'B'C'$ üçgenini oluşturur. $A$, $B$, $C$ noktaları bu üçgenin kenarlarının orta noktalarıdır, bu yüzden $ABC$'nin kesikli çizilen yükseklikleri $A'B'C'$'nin orta dikmeleridir. Yükseklikler $H$ noktasında kesişir.
:::

::: proof
$ABC$'nin her köşesinden karşı kenara paralel bir doğru çizin. Paralellik aksiyomuna (@def:pll-axiom-parallel) göre bu doğrudan yalnızca bir tane vardır. Bu doğrulara, $A$'dan geçene $a'$, $B$'den geçene $b'$ ve $C$'den geçene $c'$ deyin. $b'$ ve $c'$ doğruları kesişir. Paralel olsalardı $CA \parallel b' \parallel c' \parallel AB$ olurdu ve @cor:pll-transitive ile $CA$ ve $AB$ doğruları paralel olurdu. Oysa bunlar $A$'da kesişir. $b'$ ve $c'$'nin kesiştiği noktaya $A'$ deyin. Aynı biçimde $c'$ ve $a'$ doğruları $B'$'de, $a'$ ve $b'$ doğruları $C'$'de kesişir.

$ABA'C$ dörtgeninde $AB \parallel CA'$ ve $AC \parallel BA'$ olduğundan bu dörtgen bir paralelkenardır. Karşılıklı kenarları eşittir (@thm:pgm-properties), yani $BA' = AC$. Aynı biçimde $ACBC'$ de bir paralelkenardır ve $BC' = AC$ olur. Böylece $b'$ doğrusunun $A'$ ve $C'$ noktalarının ikisi de $B$'ye $AC$ uzaklığındadır. Bu noktalar birbirinden farklıdır. $ABA'C$ paralelkenarının $AA'$ ve $BC$ köşegenleri kesişir (@lem:pgm-convex ve @lem:pgm-diagonals), dolayısıyla $AA'$ doğrusu $BC$'ye paralel değildir. Bu yüzden $A'$, $C'$'yi içeren $a'$ doğrusu üzerinde değildir. Böylece $B$, $A'C'$'nin orta noktasıdır. Aynı biçimde $C$, $A'B'$'nin ve $A$, $B'C'$'nin orta noktasıdır. $A'$, $B'$, $C'$ noktaları doğrusal değildir, çünkü $A'B'$ ve $A'C'$ doğruları $c'$ ve $b'$'dir ve bunlar farklı doğrulardır.

$B$'den çizilen yükseklik $CA$'ya diktir. $b'$ olan $A'C'$ doğrusu $CA$'ya paralel olduğundan $B$'den çizilen yükseklik $A'C'$'ye de diktir (@cor:pll-perp-to-parallel). Bu yükseklik $A'C'$'nin orta noktası $B$'den geçer, yani $A'C'$'nin orta dikmesidir. Aynı biçimde $A$'dan ve $C$'den çizilen yükseklikler $B'C'$'nin ve $A'B'$'nin orta dikmeleridir. @thm:ctr-circumcentre, $A'B'C'$ üçgenine uygulanınca, bu üç doğrunun tek bir noktada kesiştiğini verir.
:::

::: definition def:ctr-orthocentre (Diklik merkezi)
Üç yüksekliğin kesiştiği $H$ noktasına üçgenin **diklik merkezi** denir.
:::

İngilizcedeki “orthocentre” (diklik merkezi) sözcüğünün içindeki Yunanca *orthos*, dik açıdaki gibi “düz” ya da “dik” anlamına gelir. İspat teoremden daha fazlasını gösterir: $ABC$'nin diklik merkezi, daha büyük $A'B'C'$ üçgeninin çevrel çemberinin merkezidir. Bu, açılıştaki soruyu cevaplar. Üç kat, üç yüksekliktir ve diklik merkezinde kesişir.

## Diklik merkezi nerededir?

Dar açılı bir üçgende diklik merkezi içeridedir, @fig:ctr-opening (a) içindeki gibi. Dik açısı $C$'de olan bir dik üçgende $CA$ ve $CB$ dik kenarları yüksekliklerden ikisidir, bu yüzden $H = C$ olur. $C$'de geniş açısı olan bir üçgende diklik merkezi dışarıdadır, $C$'nin ötesinde, @fig:ctr-opening (b) içindeki gibi. Orada $A$'dan ve $B$'den çizilen yüksekliklerin ayakları kenarların uzantıları üzerindedir ve kâğıdın katları ancak onları masanın üzerine uzattığımızda kesişir (@exr:ctr-obtuse-h).

::: pitfall pit:ctr-altitude-segments (Yükseklik bir doğrudur, doğru parçası değil)
S7'de yükseklik, bir köşeden ayağa kadar olan doğru parçası olarak çizilmişti. Geniş açılı bir üçgende bu üç doğru parçasının ortak noktası yoktur: ikisi üçgenin dışında kalır ve ayaklarında biter. Teorem doğrular hakkındadır. Doğruları doğru parçalarıyla değiştirirseniz ifade yanlış olur.
:::

::: example ex:ctr-isosceles-centres (İkizkenar üçgen)
$AB = AC$ olsun ve $D$, $BC$'nin orta noktası olsun. @cor:cgr-isosceles-half ile $AD$ doğrusu $BC$'ye diktir ve $\angle A$'yı ikiye böler. Yani $AD$ doğrusu aynı anda $A$'dan çizilen kenarortay, $A$'dan çizilen yükseklik, $\angle A$'nın açıortayı ve $BC$'nin orta dikmesidir. $O$, $I$, $G$ ve $H$ merkezlerinin dördü de bu doğru üzerindedir. Bir eşkenar üçgende aynısı her köşe için geçerlidir ve dört merkez tek bir noktadır.
:::

::: check chk:ctr-orthocentre
1. Bir üçgenin $B$'de dik açısı var. Diklik merkezi neredir?
2. @thm:ctr-orthocentre ispatında $BA' = AC$ eşitliğini hangi teorem verir?
3. @rem:ctr-method içindeki yöntem neden yüksekliklerde hemen işe yaramaz?
4. İkizkenar bir üçgende $AB = AC = 5$ cm ve $BC = 6$ cm'dir. Ağırlık merkezinin $BC$'ye uzaklığı kaçtır?
:::
