---
title: Kirişler ve merkez
source: content/S16-euclidean-geometry/08-circle-theorems/01-cir-chords.md
source_hash: "9c99af20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1 çemberin kesin tanımını verdi: merkezi $O$ ve yarıçapı $r > 0$ olan çember, $OP = r$ olan bütün $P$ noktalarının kümesidir. Bu bölümde, başka türlü söylemediğimiz sürece “çember”, merkezi $O$ ve yarıçapı $r$ olan bir çember demektir. $P$ noktası çemberin üzerindeyken $OP$ doğru parçasına da yarıçap denir. Yani bu sözcük hem doğru parçasının hem de onun uzunluğu olan $r$'nin adıdır. Bir $X$ noktası, $OX < r$ ise çemberin *içindedir*, $OX > r$ ise çemberin *dışındadır*.

::: definition def:cir-chord (Kiriş ve merkez açı)
Bir çemberin iki ucu çemberin üzerinde olan doğru parçasına **kiriş** denir. Merkezden geçen bir kiriş çaptır. $AB$ kirişi bir çap değilse, merkezdeki $\angle AOB$ açısı onun **merkez açı**sıdır.
:::

@fig:cir-chord (a) içinde $AB$ bir kiriştir ve $\angle AOB$ onun merkez açısıdır. $AB$ çapının bizim anlamımızda bir merkez açısı yoktur, çünkü $A$, $O$ ve $B$ doğrusaldır.

::: figure fig:cir-chord {fig=s16-cir-chord width=0.85}
(a) $AB$ kirişi, merkez açısı $\angle AOB$ ve orta noktası $M$. $OM$ doğrusu $AB$'ye diktir. (b) $A$ ile $B$ arasındaki $X$ noktası çemberin içindedir. $B$'nin ötesindeki $Y$ noktası çemberin dışındadır.
:::

## Bir kirişin noktaları

Bir şekil, kirişin çemberin içinde kaldığını gösterir. İlk lemma bunu ispatlar ve $AB$ doğrusunun öbür noktalarının nerede olduğunu da söyler. Bu bölümdeki konumla ilgili pek çok olgu ona dayanır.

::: lemma lem:cir-inside (Bir kirişin noktaları)
$A$ ve $B$ bir çemberin iki noktası olsun ve $X$, $AB$ doğrusunun $A$ ve $B$'den farklı bir noktası olsun. $X$, $A$ ile $B$ arasındaysa $X$ çemberin içindedir. $X$, $A$ ile $B$ arasında değilse $X$ çemberin dışındadır.
:::

::: proof
Önce $AB$'nin bir çap olduğunu varsayalım. O zaman $O$, $AB$'nin orta noktasıdır. $AB$ doğrusuna, $O$ 0'da olacak şekilde bir cetvel yerleştirin (@def:prf-axiom-ruler). Böylece $A$ ve $B$, $-r$ ve $r$ sayılarında olur. $x$ sayısındaki bir $X$ noktası, ancak ve ancak $-r < x < r$, yani $OX = |x| < r$ ise $A$ ile $B$ arasındadır (@prop:prf-between-numbers).

Şimdi @fig:cir-chord (b) içindeki gibi $AB$'nin çap olmadığını varsayalım. $OAB$ üçgeninde $OA = OB = r$ olur. Taban açıları $\angle OAB$ ve $\angle OBA$, @thm:cgr-base-angles gereği eşittir ve @cor:pll-one-obtuse gereği dardır.

$X$, $A$ ile $B$ arasında olsun. $\angle OXA$ ve $\angle OXB$ açıları bir komşu bütünler açı çifti oluşturur, bu yüzden bunlardan biri en az $90^\circ$'dir. Noktalara bu açı $\angle OXB$ olacak şekilde ad verin. $OXB$ üçgeninde $X$'teki açı, $B$'deki dar açıdan büyüktür. Bu yüzden @thm:iso-larger-side (b) gereği $X$'in karşısındaki $OB$ kenarı, $B$'nin karşısındaki $OX$ kenarından daha uzundur. Yani $OX < r$.

$X$, $AB$ doğrusu üzerinde olsun ama $A$ ile $B$ arasında olmasın. Bir doğrunun üç noktasından biri öbür ikisinin arasındadır (@prop:prf-between-numbers). Bu yüzden ya $A$, $X$ ile $B$ arasındadır ya da $B$, $A$ ile $X$ arasındadır. Noktalara $B$, $A$ ile $X$ arasında olacak şekilde ad verin. $\angle OBA$ ve $\angle OBX$ açıları bir komşu bütünler açı çifti oluşturur, bu yüzden $\angle OBX = 180^\circ - \angle OBA$ olur ve bu $90^\circ$'den büyüktür. $OBX$ üçgeninde $OX$ kenarı geniş açının karşısındadır, bu yüzden @cor:iso-longest-side gereği en uzun kenardır. Yani $OX > OB = r$.
:::

::: corollary cor:cir-line-twice (Bir doğru bir çemberi en çok iki noktada keser)
Bir doğru ile bir çemberin en çok iki ortak noktası vardır.
:::

::: proof
Bir doğrunun üç noktasının çemberin üzerinde olduğunu varsayalım. Bunlardan biri öbür ikisinin arasındadır. @lem:cir-inside gereği o nokta çemberin içindedir, yani çemberin üzerinde değildir. Bu bir çelişkidir.
:::

## Merkezden inen dikme

@fig:cir-chord (a) içinde, merkezden kirişin orta noktasına giden doğru kirişe dik görünüyor. Gerçekten de diktir.

::: theorem thm:cir-chord-perp (Merkezden inen dikme kirişi ikiye böler)
$AB$, merkezi $O$ olan bir çemberin kirişi olsun ve $M$, $AB$'nin orta noktası olsun.

(a) $AB$'nin orta dikmesi $O$'dan geçer.

(b) $AB$ bir çap değilse $OM$ doğrusu $AB$'ye diktir ve $M$, $O$'dan $AB$ doğrusuna inen dikmenin ayağıdır.
:::

::: proof
(a) $OA = OB = r$ olur. Yani $O$, $A$ ve $B$'ye eşit uzaklıktadır ve @thm:iso-perp-bisector gereği $AB$'nin orta dikmesi üzerindedir.

(b) Önce $O$'nun $AB$ doğrusu üzerinde olmadığını gösterelim. Üzerinde olsaydı $O$, doğrunun $OA = OB$ olan bir noktası olurdu ve böyle tek nokta orta nokta $M$'dir. (Doğrunun $A$'nın ya da $B$'nin ötesindeki bir noktası uçlardan birine öbüründen daha yakındır.) O zaman $AB$ bir çap olurdu. Yani $O \ne M$. $AB$'nin orta dikmesi $M$'den ve (a) gereği $O$'dan geçer, bu yüzden $OM$ doğrusudur. Yani $OM \perp AB$. @thm:pll-perpendicular-exists gereği $O$'dan geçen ve $AB$ doğrusuna dik olan tek bir doğru vardır, bu yüzden dikme ayağı $M$'dir.
:::

Sözcüklerle: merkezden bir kirişe inen dikme kirişi orta noktasında keser ve merkezden bir kirişin orta noktasına giden doğru kirişe diktir.

::: example ex:cir-chord-length (Bir kirişin uzunluğu)
Bir çemberin yarıçapı 10 cm'dir ve $AB$ kirişi merkezden 6 cm uzaktadır. $M$, $O$'dan $AB$'ye inen dikmenin ayağı olsun. @thm:cir-chord-perp gereği $M$, $AB$'nin orta noktasıdır. $OMB$ üçgeninin $M$'de bir dik açısı vardır, bu yüzden Pisagor bağıntısına (Bölüm 7) göre $MB^2 = 10^2 - 6^2 = 64$ olur. Yani $MB = 8$ cm ve $AB = 16$ cm'dir.
:::

## Üç noktadan geçen çember

Toprağın içinde kırık bir yuvarlak tabağın bir parçası bulunuyor. Bütün tabağı çizmek için merkezine ihtiyacımız var. Parçanın kenarında üç nokta işaretleyin: $A$, $B$ ve $C$. @thm:cir-chord-perp (a) gereği merkez, $AB$'nin orta dikmesi üzerinde ve $BC$'nin orta dikmesi üzerindedir. Merkez, bu iki doğrunun kesiştiği noktadır (@fig:cir-three-points). Sonraki önerme bunun her zaman işe yaradığını gösterir.

::: proposition prop:cir-three-points (Üç noktadan geçen tek çember)
$A$, $B$ ve $C$ doğrusal olmayan üç nokta olsun. $A$, $B$ ve $C$'den geçen tek bir çember vardır. Bu çemberin merkezi, $AB$ ve $BC$'nin orta dikmelerinin kesiştiği noktadır.
:::

::: figure fig:cir-three-points {fig=s16-cir-three-points width=0.5}
$AB$'nin orta dikmesi $m$ ile $BC$'nin orta dikmesi $n$, $O$'da kesişir. Merkezi $O$ olan ve $B$'den geçen çember $A$'dan ve $C$'den de geçer.
:::

::: proof
$m$ ve $n$, $AB$ ve $BC$'nin orta dikmeleri olsun.

$m$ ve $n$ doğruları kesişir. Kesişmediklerini, yani $m \parallel n$ olduğunu varsayalım. $AB$ doğrusu $m$'ye diktir, bu yüzden @cor:pll-perp-to-parallel gereği $n$'ye de diktir. $BC$ doğrusu da $n$'ye diktir. Demek ki $AB$ ve $BC$ doğrularının ikisi de $n$'ye diktir ve $B$'den geçer. $B$ noktası $n$ üzerinde değildir, çünkü $B$, $B$'ye ve $C$'ye eşit uzaklıkta değildir. Bu yüzden @thm:pll-perpendicular-exists gereği iki doğru aynı doğrudur ve $A$, $B$, $C$ doğrusaldır. Bu bir çelişkidir.

$O$, $m$ ile $n$'nin kesiştiği nokta olsun. @thm:iso-perp-bisector gereği $OA = OB$ ve $OB = OC$ olur. Yani merkezi $O$ ve yarıçapı $OB$ olan çember üç noktadan da geçer.

Böyle tek bir çember vardır. $A$, $B$ ve $C$'den geçen herhangi bir çemberin merkezi $A$ ve $B$'ye, ayrıca $B$ ve $C$'ye eşit uzaklıktadır, bu yüzden $m$ üzerinde ve $n$ üzerindedir. İki farklı doğru en çok bir kez kesişir (@thm:prf-lines-meet-once), bu yüzden merkez $O$'dur ve yarıçap $OB$'dir.
:::

Yani iki farklı çemberin en çok iki ortak noktası vardır: üç ortak noktaları olsaydı aynı çember olurlardı. Bölüm 9 bu çembere bir ad verir ve üçüncü orta dikmenin de $O$'dan geçtiğini gösterir.

## Eşit kirişler

Uzunlukları aynı olan kirişler merkeze aynı uzaklıktadır ve karşıtı da doğrudur.

::: proposition prop:cir-equal-chords (Eşit kirişler)
$AB$ ve $CD$, aynı çemberin ikisi de çap olmayan iki kirişi olsun. Şu üç ifade denktir: (i) $AB = CD$; (ii) $\angle AOB = \angle COD$; (iii) kirişler merkeze eşit uzaklıktadır.
:::

::: proof
(i) ve (ii). $OAB$ ve $OCD$ üçgenlerinde $OA = OC$ ve $OB = OD$ olur, çünkü dördü de yarıçaptır. $AB = CD$ ise KKK eşlik kuralı (@thm:cgr-sss) gereği üçgenler eştir ve $\angle AOB = \angle COD$ olur. $\angle AOB = \angle COD$ ise KAK eşlik kuralı gereği üçgenler eştir ve $AB = CD$ olur.

(i) ve (iii). $M$ ve $N$, $AB$ ve $CD$'nin orta noktaları olsun. @thm:cir-chord-perp gereği $OM$ ve $ON$, $O$'dan kirişlere olan uzaklıklardır ve $OMB$ ile $OND$ üçgenlerinin $M$ ve $N$'de dik açıları vardır. Hipotenüsleri $OB$ ve $OD$ eşittir. $AB = CD$ ise $MB = ND$ olur ve DHK kuralı (@thm:iso-rhs) gereği üçgenler eştir, yani $OM = ON$ olur. $OM = ON$ ise DHK kuralı yine eşliği verir, yani $MB = ND$ olur ve $AB = 2MB = 2ND = CD$ bulunur.
:::

::: check chk:cir-chords
1. Bir çemberin yarıçapı 13'tür ve bir kirişin uzunluğu 24'tür. Kiriş merkezden ne kadar uzaktadır?
2. Bir öğrenci, çember yeterince büyükse bir doğrunun onu üç noktada kesebileceğini söylüyor. Hangi sonuç bunun yanlış olduğunu gösterir?
3. Bir çemberin iki kirişinin ikisi de merkezden 4 cm uzaktadır ve bunlardan biri 9 cm uzunluğundadır. Öbürünün uzunluğu kaçtır?
:::
