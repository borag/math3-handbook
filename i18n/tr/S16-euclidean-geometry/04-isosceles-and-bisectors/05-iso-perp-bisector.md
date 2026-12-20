---
title: Orta dikme bir geometrik yer olarak
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/05-iso-perp-bisector.md
source_hash: "2a013c88"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün açılış sorusu, iki kasabaya eşit uzaklıktaki noktaları arıyor. Böyle sorular, bir koşulla tanımlanan bir nokta kümesini sorar. Böyle bir kümenin bir adı vardır.

::: definition def:iso-locus (Geometrik yer)
Verilen bir koşulu sağlayan bütün noktaların kümesine **geometrik yer** denir. İngilizcede adı *locus*, çoğulu *loci*'dir.
:::

Bir geometrik yeri bulmak için iki şeyi ispatlamamız gerekir: koşulu sağlayan her nokta adını verdiğimiz kümededir ve o kümenin her noktası koşulu sağlar. Yalnızca bir yönün ispatı yetmez. Örneğin $AB$'nin orta noktası $A$'ya ve $B$'ye eşit uzaklıktadır, ama geometrik yerin tamamı değildir.

S12'den hatırlayın: $AB$ doğru parçasının *orta dikmesi*, $AB$'nin orta noktasından geçen ve $AB$'ye dik olan doğrudur. @prop:prf-midpoint ve @thm:prf-perpendicular-unique gereği her doğru parçasının tek bir orta dikmesi vardır. @fig:iso-perp-bisector içinde bu doğru $m$'dir.

::: figure fig:iso-perp-bisector {fig=s16-iso-perp-bisector width=0.6}
$m$ doğrusu $AB$'nin orta dikmesidir ve $M$ orta noktadır. $m$ üzerindeki bir $P$ noktası, KAK ile eş olan $PMA$ ve $PMB$ üçgenlerini verir, bu yüzden $PA = PB$.
:::

::: theorem thm:iso-perp-bisector (Orta dikme teoremi)
$A \ne B$ iki nokta olsun. Bir $P$ noktası için ancak ve ancak $P$, $AB$'nin orta dikmesi üzerindeyse $PA = PB$ olur. Yani $AB$'nin orta dikmesi, $A$'ya ve $B$'ye eşit uzaklıktaki noktaların geometrik yeridir.
:::

::: proof
@fig:iso-perp-bisector içindeki gibi $m$ orta dikme ve $M$, $AB$'nin orta noktası olsun.

*$m$ üzerindeki noktalar $A$'ya ve $B$'ye eşit uzaklıktadır.* $P$, $m$ üzerinde olsun. $P = M$ ise orta noktanın tanımından $PA = PB$ olur. $P \ne M$ ise bu @exr:cgr-perp-midpoint alıştırmasıdır:

| İfade | Gerekçe |
| --- | --- |
| 1. $MA = MB$ | $M$ orta noktadır |
| 2. $\angle PMA = \angle PMB = 90^\circ$ | $m \perp AB$, $M$ noktasında |
| 3. $PM = PM$ | aynı doğru parçası |
| 4. $\triangle PMA \cong \triangle PMB$ | 1, 2, 3 ve KAK (@def:cgr-axiom-sas) |
| 5. $PA = PB$ | 4 |

*$A$'ya ve $B$'ye eşit uzaklıktaki noktalar $m$ üzerindedir.* $PA = PB$ olsun. $P$, $AB$ doğrusu üzerindeyse $P$, $A$ ile $B$ arasındadır. Değilse uçlardan biri, diyelim $A$, $P$'ye eşittir ya da $P$ ile $B$ arasındadır, o zaman $PB = PA + AB > PA$ olur (@prop:prf-between-numbers). Yani $P$, @prop:prf-midpoint gereği orta nokta $M$'dir ve $m$ üzerindedir. $P$, $AB$ doğrusu üzerinde değilse:

| İfade | Gerekçe |
| --- | --- |
| 1. $PA = PB$, $MA = MB$, $PM = PM$ | Verilen, orta nokta, aynı doğru parçası |
| 2. $\triangle PMA \cong \triangle PMB$ | 1 ve KKK (@thm:cgr-sss) |
| 3. $\angle PMA = \angle PMB$ | 2 |
| 4. $\angle PMA + \angle PMB = 180^\circ$ | komşu bütünler açılar (@def:prf-linear-pair) |
| 5. $\angle PMA = 90^\circ$ | 3 ve 4 |
| 6. $PM$ doğrusu $m$'dir | 5 ve $M$ noktasında @thm:prf-perpendicular-unique |
:::

İspatın ikinci yarısı, @prop:iso-apex-line içindeki ile aynı akıl yürütmedir: $PAB$ ikizkenar üçgeninde, tepe noktasından tabanın orta noktasına çizilen doğru tabana diktir.

Teoremin yararlı bir sonucu vardır. Bir doğru, iki noktasıyla belirlenir (Aksiyom 1). Bu yüzden her biri $A$'ya ve $B$'ye eşit uzaklıkta olan iki nokta, orta dikmeyi belirler.

::: corollary cor:iso-two-points (İki nokta orta dikmeyi belirler)
$P \ne Q$ noktaları için $PA = PB$ ve $QA = QB$ olsun. O zaman $PQ$ doğrusu $AB$'nin orta dikmesidir.
:::

::: proof
@thm:iso-perp-bisector gereği $P$ ve $Q$ ikisi de $AB$'nin orta dikmesi üzerindedir. Aksiyom 1 gereği $P$ ve $Q$ noktalarından yalnızca bir doğru geçer, bu doğru da orta dikmedir.
:::

S12'deki cetvel ve pergelle çizimin neden işe yaradığı buradan anlaşılır. $A$ ve $B$ merkezli, yarıçapları eşit iki çember çizin. Kesiştikleri $P$ ve $Q$ noktalarında $PA = PB$ ve $QA = QB$ olur. $PQ$ doğrusu orta dikmedir. (Çemberlerin kesişmesi için Bölüm 11'deki çember aksiyomu gerekir.)

::: example ex:iso-kite (Bir deltoidin köşegenleri)
$ABCD$ deltoidinde $AB = AD$ ve $CB = CD$ olsun, $A \ne C$ olsun. @cor:iso-two-points gereği $AC$ doğrusu, diğer köşegen $BD$'nin orta dikmesidir. Yani deltoidin köşegenleri diktir ve $AC$ doğrusu $BD$'nin orta noktasından geçer.
:::

::: example ex:iso-station (İki kasaba arasındaki istasyon)
$A$ ve $B$ kasabaları, düz bir $r$ demir yolunun aynı yanında bulunuyor. $SA = SB$ olması için istasyon $S$, $r$ üzerinde nereye yapılmalı? @thm:iso-perp-bisector gereği $S$, $AB$'nin orta dikmesi $m$ üzerinde ve aynı zamanda $r$ üzerinde olmalıdır. Yani $S$, $m$ ile $r$'nin kesiştiği noktadır. $m$, $r$'ye paralel değilse böyle tek bir nokta vardır (@thm:prf-lines-meet-once). $m$, $r$'ye paralelse, yani $AB$, $r$'ye dikse, böyle bir istasyon yoktur. Bu, açılış sorusunu cevaplar.
:::

::: example ex:iso-two-loci (İki koşulu sağlayan nokta)
$A$, $B$, $C$ doğrusal olmasın. $A$ ve $B$'ye eşit uzaklıkta, aynı zamanda $B$ ve $C$'ye eşit uzaklıkta olan $P$ noktalarını bulun. @thm:iso-perp-bisector gereği birinci koşul $P$'yi $AB$'nin orta dikmesi $m_1$ üzerine, ikinci koşul $P$'yi $BC$'nin orta dikmesi $m_2$ üzerine koyar. Yani cevap, $m_1$ ile $m_2$'nin ortak noktalarının kümesidir: kesişiyorlarsa bir nokta, paralelseler hiç nokta yoktur. İki geometrik yer birlikte çoğu zaman bu biçimde tek bir nokta verir.
:::

::: pitfall pit:iso-one-direction (Yalnızca bir yönü ispatlamak)
Bir öğrenci şöyle yazıyor: “Orta dikme üzerindeki her nokta $A$'ya ve $B$'ye eşit uzaklıktadır, o hâlde orta dikme geometrik yerdir.” Bu, yalnızca orta dikmenin geometrik yerin bir parçası olduğunu ispatlar. Doğrunun dışındaki başka bir nokta da $A$'ya ve $B$'ye eşit uzaklıkta olabilir. Bir geometrik yeri adlandırmak için, @thm:iso-perp-bisector içindeki gibi iki yönü de ispatlayın.
:::

Bölüm 9 bu teoremi, doğrusal olmayan üç nokta $A$, $B$, $C$ için kullanır. $AB$ ile $BC$'nin orta dikmeleri üzerindeki bir nokta $A$, $B$ ve $C$'ye eşit uzaklıktadır, bu yüzden $AC$'nin orta dikmesi üzerinde de bulunur. Üç orta dikme tek bir noktada kesişir. Bu nokta, $A$, $B$ ve $C$'den geçen çemberin merkezidir.

::: check chk:iso-perp-bisector
1. $PA = PB = 7$ cm ve $AB = 10$ cm. $AB$'nin orta noktası $M$, $A$'ya kaç cm uzaklıktadır ve $\angle PMA$ kaçtır?
2. Bir düzlemde sabit bir $O$ noktasına 3 cm uzaklıktaki noktaların geometrik yerini sözle anlatın.
3. $P$ ve $Q$ noktalarının her biri $A$'ya ve $B$'ye 5 cm uzaklıktadır ve $P \ne Q$. $PQ$ ile $AB$ doğruları arasındaki açı kaçtır?
:::
