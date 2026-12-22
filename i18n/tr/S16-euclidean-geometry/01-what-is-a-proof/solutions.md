---
title: Çözümler
source: content/S16-euclidean-geometry/01-what-is-a-proof/solutions.md
source_hash: "dc3f0a92"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:prf-why
1. Evet, doğrulardan hiçbir üçü aynı noktadan geçmediği sürece 16.
2. $41^2 + 41 + 41 = 41 \cdot 43 = 1763$. Bu bir asal sayı değildir.
3. Hayır: bir ölçüm gerekçeler listesinde yoktur. Evet: bir tanım bir gerekçedir.
:::

::: answer chk:prf-terms
1. Nokta, doğru, uzaklık ve açı ölçüsü.
2. Çok geniş. Bir kenarın iki ucunda dik açıları, diğer iki köşede $60^\circ$ ve $120^\circ$ açıları olan bir dörtgenin iki dik açısı vardır ve dikdörtgen değildir.
3. 10, her nokta çifti için bir tane.
:::

::: answer chk:prf-ruler
1. $PQ = |-3 - 5| = 8$ ve orta noktanın sayısı $\frac{-3 + 5}{2} = 1$'dir.
2. $A$, çünkü $BA + AC = 4 + 3 = 7 = BC$.
3. Evet: $A$, $AB$ ışınının başlangıcıdır. Evet: $B$, $BA$ ışınının başlangıcıdır.
4. Evet. $P$, $Q$ ile aynı taraftadır ve $R$ değildir, bu yüzden $P$ ile $R$ farklı taraflardadır ve $PR$ doğru parçası Aksiyom 3 (b) gereğince $\ell$ ile kesişir.
:::

::: answer chk:prf-angles
1. Hayır. Bir açının kolları aynı doğru üzerinde değildir ve burada $A$, $O$ ve $B$ doğrusaldır.
2. $180^\circ - 47^\circ = 133^\circ$.
3. Aksiyom 4 (c) gereğince $2\angle DOB + \angle DOB = 81^\circ$, bu yüzden $\angle DOB = 27^\circ$.
4. İki çift.
:::

::: answer chk:prf-first-theorems
1. $\angle 1 + 3\angle 1 = 180^\circ$, bu yüzden $\angle 1 = 45^\circ$ ve $\angle 2 = 135^\circ$. @thm:prf-vertical-angles gereğince $\angle 3 = \angle 1 = 45^\circ$ ve $\angle AOD = \angle 2 = 135^\circ$.
2. Verilen: farklı $\ell$ ve $m$ doğruları. İspatlanacak: ortak iki farklı noktaları yoktur.

| İfade | Gerekçe |
| --- | --- |
| 1. $P \ne Q$ noktaları hem $\ell$ hem $m$ üzerinde olsun | olmayana ergi için varsayım |
| 2. $\ell$ ve $m$ ikisi de $P$ ve $Q$'yu içerir | 1 |
| 3. $\ell = m$ | 2 ve Aksiyom 1 (a) |
| 4. Bu veriyle çelişir, bu yüzden varsayım yanlıştır | 3 ve $\ell \ne m$ verilmiştir |

3. Dik açının iki komşusu onunla komşu bütünler açı oluşturur, bu yüzden her biri $180^\circ - 90^\circ = 90^\circ$'dir. Dördüncü açı dik açının ters açısıdır, bu yüzden @thm:prf-vertical-angles gereğince $90^\circ$'dir.
:::

::: answer chk:prf-converse
1. Hipotez: bir nokta $P$'de $\ell$'ye dik olan doğru üzerindedir. Hüküm: nokta $A$'ya ve $B$'ye eşit uzaklıktadır.
2. “İki doğru kesişirse dik olurlar.” Yanlıştır: iki doğru $30^\circ$'lik bir açıyla kesişebilir.
3. “$n$ çift değilse $n^2$ çift değildir”, yani $n$ tekse $n^2$ tektir.
:::

## Alıştırmalar

::: solution exr:prf-name-reason
(a) Bir teorem, @thm:prf-lines-meet-once. (b) Bir aksiyom, Aksiyom 1 (a). (c) Bir tanım, @def:prf-between. (d) Bir aksiyom, Aksiyom 4 (d). (e) Bir teorem, @prop:prf-midpoint.
:::

::: solution exr:prf-six-points-lines
Her nokta çifti, Aksiyom 1 (a) gereğince tek bir doğru verir. İki farklı çift aynı doğruyu vermez, çünkü aksi hâlde üç nokta doğrusal olurdu, tıpkı @ex:prf-four-points içindeki gibi. $\frac{6 \cdot 5}{2} = 15$ çift vardır, bu yüzden 15 doğru olur. Üç nokta doğrusalsa, bunların 3 çifti üç doğru yerine bir doğru verir, bu yüzden $15 - 3 + 1 = 13$ doğru olur.
:::

::: solution exr:prf-ruler-numbers
(a) $PQ = |-4 - 3| = 7$, $QR = |3 - 1| = 2$ ve $PR = |-4 - 1| = 5$.

(b) $R$, çünkü sayısı 1, $-4$ ile $3$ arasındadır. Kontrol: $PR + RQ = 5 + 2 = 7 = PQ$.

(c) $\frac{-4 + 3}{2} = -\frac{1}{2}$.
:::

::: solution exr:prf-three-lines
$B$, $\angle AOC$'nin iç bölgesindedir, bu yüzden Aksiyom 4 (c) gereğince $\angle AOC = 40^\circ + 75^\circ = 115^\circ$. $OA$ ve $OD$ ışınları zıttır, bu yüzden $\angle AOC$ ile $\angle COD$ komşu bütünler açı oluşturur ve $\angle COD = 180^\circ - 115^\circ = 65^\circ$. Sonra $\angle DOE = \angle AOB = 40^\circ$, $\angle EOF = \angle BOC = 75^\circ$ ve $\angle FOA = \angle COD = 65^\circ$, her seferinde @thm:prf-vertical-angles gereğince, çünkü $OD$, $OE$ ve $OF$ sırasıyla $OA$, $OB$ ve $OC$'nin zıttıdır. Kontrol: altı açının toplamı $360^\circ$'dir.
:::

::: solution exr:prf-linear-pair-x
$(4x - 12) + (x + 7) = 180$, bu yüzden $5x - 5 = 180$ ve $x = 37$. Açılar $136^\circ$ ve $44^\circ$'dir.
:::

::: solution exr:prf-converses
Dört ifade de doğrudur ve dört karşıtı da yanlıştır.

(a) “Bir üçgen ikizkenarsa eşkenardır.” Kenarları 5, 5 ve 3 olan bir üçgen ikizkenardır ve eşkenar değildir.

(b) “İki açı eşitse dik açıdır.” $40^\circ$'lik iki açı.

(c) “Bir sayı 3'e bölünebiliyorsa 6'ya bölünebilir.” 9 sayısı.

(d) “$M$, $A$ ile $B$ arasındaysa $M$, $AB$'nin orta noktasıdır.” $A$'nın 0'da, $B$'nin 4'te olduğu bir cetvelde 1'deki $M$ noktası.
:::

::: solution exr:prf-definitions
(a) “Şekil” çok geniştir. Dik kesişen iki doğru dört dik açı oluşturur ve dikdörtgen değildir. Daha iyisi: dikdörtgen, dört dik açısı olan bir dörtgendir.

(b) Doğrular sonsuza gider, bu yüzden “şekilde” ifadesi çizime bağlıdır. Daha iyisi: iki doğrunun (düzlemde) ortak noktası yoksa bu doğrular paraleldir.

(c) Çok geniştir. $AB$'nin orta noktasından geçen dikme üzerindeki her noktada $AM = MB$ olur. Daha iyisi: $AB$'nin orta noktası, $A$ ile $B$ arasında olan ve $AM = MB$ sağlayan $M$ noktasıdır.
:::

::: solution exr:prf-vertical-x
Ters açılar eşittir, bu yüzden $5x - 20 = 3x + 30$ ve $x = 25$. Bu iki açı $105^\circ$'dir. Diğer ikisi onlarla komşu bütünler açı oluşturur, bu yüzden her biri $75^\circ$'dir.
:::

::: solution exr:prf-midpoint-formula
@prop:prf-between-numbers gereğince, $m$ sayılı bir nokta, ancak ve ancak $a < m < b$ olduğunda $A$ ile $B$ arasındadır. Böyle bir $m$ için $AM = m - a$ ve $MB = b - m$. Yani $AM = MB$ demek $m - a = b - m$ demektir, yani $m = \frac{a + b}{2}$. Bu sayı $a$ ile $b$ arasındadır, bu yüzden orta noktanın sayısıdır.
:::

::: solution exr:prf-collinear-test
(a) Olmayana ergi için noktaların doğrusal olduğunu varsayalım. @cor:prf-one-between gereğince bunlardan biri diğer ikisinin arasındadır, bu yüzden bir uzaklık diğer ikisinin toplamıdır. Ama $3 + 5 = 8 \ne 7$, $3 + 7 = 10 \ne 5$ ve $5 + 7 = 12 \ne 3$. Demek ki noktalar doğrusal değildir.

(b) $PQ + QR = 2 + 6 = 8 = PR$, bu yüzden $Q$, $P$ ile $R$ arasındadır.
:::

::: solution exr:prf-right-angle-four
| İfade | Gerekçe |
| --- | --- |
| 1. $\angle AOC = 90^\circ$ | Verilen |
| 2. $OA$, $OB$ zıt ışınlardır; $OC$, $OD$ zıt ışınlardır | Verilen, @def:prf-segment-ray |
| 3. $\angle AOC + \angle COB = 180^\circ$ | 2, Aksiyom 4 (d) |
| 4. $\angle COB = 90^\circ$ | 1 ve 3 |
| 5. $\angle BOD = \angle AOC = 90^\circ$ | 2, @thm:prf-vertical-angles ve 1 |
| 6. $\angle DOA = \angle COB = 90^\circ$ | 2, @thm:prf-vertical-angles ve 4 |
:::

::: solution exr:prf-bisectors-perpendicular
$P$, $\angle AOC$'nin iç bölgesindedir, bu yüzden Aksiyom 4 (c) gereğince $\angle AOC = \angle AOP + \angle POC = 2\angle POC$. Aynı biçimde $\angle COB = 2\angle COQ$. $\angle AOC$ ile $\angle COB$ komşu bütünler açı oluşturur, bu yüzden $2\angle POC + 2\angle COQ = 180^\circ$ ve $\angle POC + \angle COQ = 90^\circ$. $C$, $\angle POQ$'nun iç bölgesinde olduğundan Aksiyom 4 (c) bize $\angle POQ = \angle POC + \angle COQ = 90^\circ$ verir.
:::

::: solution exr:prf-find-error
Hatalı olan adım 1'dir. Teoremin hükmünü söyler ve gerekçesi de yanlıştır: $N$'nin orta nokta olması $AN = \frac{1}{2}AM$ verir, $\frac{1}{4}AB$ vermez. Bu, @pit:prf-circular içindeki gibi döngüsel bir akıl yürütmedir. Adım 1'i çıkarın, 2'den 4'e kadar olan adımlar doğru bir ispattır.
:::

::: solution exr:prf-pattern-fails
Hayır. $2^{11} - 1 = 2047 = 23 \cdot 89$ ve bu bir asal sayı değildir, oysa 11 asaldır. Dört durum, bütün asallar hakkında bir ifadeyi ispatlamaz.
:::

::: solution exr:prf-sides-same-opposite
Yalnızca iki taraf vardır. $C$, $B$ ile aynı tarafta değildir ve $A$, $B$ ile aynı taraftadır, bu yüzden $A$ ile $C$ farklı taraflardadır. Aksiyom 3 (b) gereğince $AC$ doğru parçası $\ell$ ile kesişir.
:::

::: hint exr:prf-regions-formula
Doğruları tek tek çizin. Önceden çizilmiş $k$ doğruyu kesen yeni bir doğru $k + 1$ parçaya bölünür. Her parça bölgelere ne yapar?
:::

::: solution exr:prf-regions-formula
Çember çizili ve hiç doğru yokken başlayın: 1 bölge. Doğruları tek tek çizin. Önceden çizilmiş doğruların $k$ tanesini $k$ farklı noktada kesen yeni bir doğru $k + 1$ parçaya bölünür ve her parça bir bölgeyi ikiye ayırır. Yani doğru $k + 1$ bölge ekler: doğru için 1 ve her kesişim için 1. Sonuçta her doğru 1 eklemiştir ve her kesişme noktası 1 eklemiştir. Çemberin içindeki bir kesişme noktası, dört farklı uç noktası olan iki doğrudan gelir. $n$ noktanın herhangi 4 tanesi tek bir kesişim verir: bu 4 noktanın oluşturduğu dörtgenin iki köşegeninin kesişimi. Yani $\binom{n}{4}$ kesişim vardır ve bölge sayısı $1 + \binom{n}{2} + \binom{n}{4}$'tür. $n = 1, \dots, 6$ için bu $1$, $1 + 1 = 2$, $1 + 3 = 4$, $1 + 6 + 1 = 8$, $1 + 10 + 5 = 16$ ve $1 + 15 + 15 = 31$ verir. $n = 7$ için $1 + 21 + 35 = 57$ verir.
:::

::: hint exr:prf-segment-in-ray
Doğru üzerine $A$ 0'da ve $B$ $b > 0$'da olacak şekilde bir cetvel koyun ve her ışının noktalarının sayılarını bulun.
:::

::: solution exr:prf-segment-in-ray
$AB$ doğrusu üzerine $A$ 0'da ve $B$ $b > 0$'da olacak şekilde bir cetvel koyun (Aksiyom 2 (c)). @prop:prf-between-numbers gereğince $AB$ doğru parçası, sayıları $[0, b]$ aralığında olan noktaların kümesidir. Bir $C$ noktası için $B$'nin $A$ ile $C$ arasında olması ancak ve ancak $c > b$ olmasıdır, bu yüzden $AB$ ışını sayıları $\ge 0$ olan noktaların kümesidir. Bir $C$ noktası için $A$'nın $B$ ile $C$ arasında olması ancak ve ancak $c < 0$ olmasıdır, bu yüzden $BA$ ışını sayıları $\le b$ olan noktaların kümesidir. İki ışının ortak noktalarının sayıları $\ge 0$ ve $\le b$'dir: bunlar $AB$ doğru parçasının noktalarıdır.
:::

::: hint exr:prf-four-point-model
\(b) şıkkında noktadan geçen doğruları sıralayın. Noktadan geçen bir doğru, ikinci noktası verilen doğru üzerinde değilse verilen doğruyu kesmez.
:::

::: solution exr:prf-four-point-model
(a) Her nokta çifti bir doğrudur, bu yüzden iki farklı noktadan tek bir doğru geçer. Her doğrunun 2 noktası vardır. Hiçbir doğrunun 3 noktası yoktur, bu yüzden $A$, $B$ ve $C$ aynı doğru üzerinde değildir.

(b) Bir nokta, diyelim $A$, ve ondan geçmeyen bir doğru, diyelim $\{B, C\}$, alın. $A$'dan geçen doğrular $\{A, B\}$, $\{A, C\}$ ve $\{A, D\}$'dir. İlk ikisi $\{B, C\}$'yi keser, $\{A, D\}$ kesmez. Yani $A$'dan geçen tek bir doğru verilen doğruyu kesmez. Her seçim için aynısı geçerlidir: verilen doğru diğer 3 noktanın 2'sini içerir ve üçüncüsü onu kesmeyen tek doğruyu verir. Bu küçük dünya, yalnızca 4 noktası olmasına rağmen Bölüm 3'teki paralellik aksiyomunun özelliğine bile sahiptir. Aksiyom 2 bunu dışarıda bırakır.
:::

::: hint exr:prf-bisector-unique
Varlık için Aksiyom 4 (b)'yi $\frac{1}{2}\angle AOB$ sayısıyla kullanın. Teklik için, herhangi bir açıortayın $OA$ ile $\frac{1}{2}\angle AOB$ açısı yaptığını gösterin.
:::

::: solution exr:prf-bisector-unique
Bir açıortay vardır. Aksiyom 4 (b) gereğince, $D$ noktası $OA$ doğrusunun $B$'yi içeren tarafında olan ve $\angle AOD = \frac{1}{2}\angle AOB$ sağlayan bir $OD$ ışını vardır. $\angle AOD < \angle AOB$ olduğundan, verilen olgu gereğince $D$ noktası $\angle AOB$'nin iç bölgesindedir. Aksiyom 4 (c) gereğince $\angle DOB = \angle AOB - \angle AOD = \frac{1}{2}\angle AOB = \angle AOD$.

Yalnızca bir tane vardır. $OE$ bir açıortay olsun. O zaman $E$ iç bölgededir, bu yüzden Aksiyom 4 (c) gereğince $\angle AOE + \angle EOB = \angle AOB$ ve iki parça eşittir, bu yüzden $\angle AOE = \frac{1}{2}\angle AOB$. Ayrıca $E$, $OA$'nın $B$'yi içeren tarafındadır. Aksiyom 4 (b) içindeki teklik gereğince $OE$ ve $OD$ ışınları aynıdır.
:::

::: hint exr:prf-pasch
$A$ ve $B$, $\ell$'ye göre nerededir? Sonra $\ell$'nin $C$'yi içeren tarafına bakın.
:::

::: solution exr:prf-pasch
$\ell$ doğrusu $AB$ doğru parçasını $A$ ya da $B$ olmayan bir noktada keser. $A$ ve $B$, $\ell$'nin aynı tarafında olsaydı, Aksiyom 3 (a) gereğince $AB$, $\ell$'yi kesmezdi. Yani $A$ ve $B$ farklı taraflardadır. $C$ noktası $\ell$ üzerinde değildir, bu yüzden iki taraftan birindedir. $C$, $A$ ile aynı taraftaysa $C$ ve $B$ farklı taraflardadır ve $BC$ doğru parçası Aksiyom 3 (b) gereğince $\ell$'yi keser. $C$, $B$ ile aynı taraftaysa $A$ ve $C$ farklı taraflardadır ve $AC$ doğru parçası $\ell$'yi keser.
:::
