---
title: Çevrel çemberin merkezi
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/02-ctr-circumcentre.md
source_hash: "86ccb5eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç köy, üçünden de eşit uzaklıkta olan tek bir kuyu kazmak istiyor. Kuyuyu nereye kazmalıdırlar? $A$ ve $B$ köylerinden eşit uzaklıktaki bir nokta, @thm:iso-perp-bisector gereğince $AB$ doğru parçasının orta dikmesi üzerindedir. O hâlde kuyu, $ABC$ üçgeninin üç kenarının orta dikmelerinin üçü üzerinde de bulunmalıdır. Bölüm 8, bunlardan ikisinin kesiştiği noktayı $A$, $B$ ve $C$ noktalarından geçen çemberin merkezi olarak buldu (@prop:cir-three-points). Teorem üçüncü doğruyu da ekler: üç orta dikmenin her zaman bir ortak noktası vardır.

::: theorem thm:ctr-circumcentre (Orta dikmeler noktadaştır)
Bir $ABC$ üçgeninin üç kenarının orta dikmeleri tek bir $O$ noktasında kesişir ve $OA = OB = OC$ olur. $A$, $B$ ve $C$ noktalarından eşit uzaklıktaki tek nokta budur.
:::

::: proof
$m$, $AB$'nin orta dikmesi olsun, $n$ de $BC$'nin orta dikmesi olsun. $A$, $B$, $C$ noktaları doğrusal olmadığı için @prop:cir-three-points gereğince $m$ ve $n$ doğruları bir $O$ noktasında kesişir.

$O$, $m$ üzerinde olduğundan $OA = OB$ olur. $O$, $n$ üzerinde olduğundan da $OB = OC$ olur (@thm:iso-perp-bisector). Böylece $OA = OC$ elde edilir ve aynı teorem gereğince $O$, $CA$'nın orta dikmesi üzerindedir. Yani üç orta dikme $O$ noktasında kesişir.

Bir $P$ noktası için $PA = PB = PC$ ise $P$, $m$ üzerindedir ve $n$ üzerindedir. İki farklı doğru en fazla bir kez kesişir (@thm:prf-lines-meet-once), bu yüzden $P = O$ olur.
:::

Merkezi $O$ ve yarıçapı $OA$ olan çember $A$, $B$ ve $C$ noktalarından geçer.

::: definition def:ctr-circumcentre (Çevrel çemberin merkezi ve çevrel çember)
@thm:ctr-circumcentre içindeki $O$ noktasına $ABC$ üçgeninde **çevrel çemberin merkezi** denir. Merkezi $O$ olan ve üç köşeden geçen çembere üçgenin **çevrel çember**i denir, yarıçapı $R = OA$ da çevrel çemberin yarıçapıdır.
:::

İngilizcedeki “circumcentre” (çevrel çemberin merkezi) sözcüğü, “çevresinde” anlamına gelen Latince *circum* sözcüğünden gelir: çevrel çember üçgenin çevresini dolanır. @prop:cir-three-points gereğince üç köşeden geçen tek çember budur.

Doğrusal üç nokta hiçbir çemberin üzerinde değildir, çünkü bir doğru bir çemberi en fazla iki noktada keser (@cor:cir-line-twice; @exr:ctr-collinear ikinci bir ispat verir). Neredeyse bir doğru üzerinde olan üç noktadan geçen bir çember çizilirse yarıçapı çok büyük olur.

::: example ex:ctr-well (Üç köy)
$A$, $B$ ve $C$ köyleri, $AB = 10$ km, $BC = 8$ km ve $CA = 6$ km olan bir üçgenin köşelerindedir. $6^2 + 8^2 = 10^2$ olduğundan $C$ köşesindeki açı bir dik açıdır (Pisagor bağıntısının karşıtı, S12). Üç köyden eşit uzaklıktaki kuyu, çevrel çemberin merkezidir. Aşağıdaki @prop:ctr-right-triangle gereğince bu merkez $AB$'nin orta noktasıdır ve her köy kuyuya 5 km uzaklıktadır.
:::

## Çevrel çemberin merkezi nerededir?

@fig:ctr-circumcentre üç üçgenin çevrel çemberinin merkezini gösteriyor. Dar açılı bir üçgende merkez içeridedir, dik üçgende en uzun kenarın üzerindedir, geniş açılı bir üçgende ise dışarıdadır.

::: figure fig:ctr-circumcentre {fig=s16-ctr-circumcentre width=0.98}
Kenarların kesikli çizilen orta dikmeleri, çevrel çemberin merkezi $O$ noktasında kesişir. (a) Dar açılı bir üçgen: $O$ içeridedir. (b) Dik açısı $C$ köşesinde olan bir dik üçgen: $O$, $AB$'nin orta noktasıdır. (c) Geniş açısı $C$ köşesinde olan bir geniş açılı üçgen: $O$ dışarıdadır ve $AB$'ye göre $C$'nin karşı tarafındadır.
:::

Dik üçgen durumunu orta taban teoremiyle ispatlarız.

::: proposition prop:ctr-right-triangle (Dik üçgenin çevrel çemberinin merkezi)
$ABC$, dik açısı $C$ köşesinde olan bir üçgen olsun ve $M$, hipotenüs $AB$'nin orta noktası olsun. O hâlde $M$ çevrel çemberin merkezidir: $MA = MB = MC$.
:::

::: proof
Çapı $AB$ olan çemberin merkezi $M$'dir ve @cor:cir-semicircle (b) gereğince bu çember $C$'den geçer. Böylece $MA = MB = MC$ olur.

İşte orta taban teoremiyle ikinci bir ispat. $N$, $BC$'nin orta noktası olsun. $BAC$ üçgeninde orta taban teoremi (@thm:pgm-midpoint) gereğince $MN$ doğrusu $AC$'ye paraleldir. $BC$ doğrusu $AC$'ye dik olduğundan $MN$'ye de diktir (@cor:pll-perp-to-parallel). Yani $MN$, $BC$'nin orta noktası $N$'den geçen ve $BC$'ye dik olan doğrudur, bu da $BC$'nin orta dikmesidir ve $MB = MC$ olur (@thm:iso-perp-bisector). Ayrıca $M$, $AB$'nin orta noktası olduğundan $MA = MB$ olur.
:::

Demek ki bir dik üçgende hipotenüse ait kenarortay, hipotenüsün yarısına eşittir. Karşıtı da doğrudur. Bir üçgenin çevrel çemberinin merkezi $AB$ kenarı üzerindeyse $AB$ çevrel çemberin bir çapıdır ve @cor:cir-semicircle (a) gereğince $C$ köşesindeki açı dik açıdır. @exr:ctr-right-converse bunu çember kullanmadan yeniden ispatlar. Çevre açı teoremiyle (@thm:cir-inscribed) @fig:ctr-circumcentre içindeki (a) ve (c) durumları da ispatlanabilir (@exr:ctr-circumcentre-position).

::: check chk:ctr-circumcentre
1. Dik kenarları 5 cm ve 12 cm olan bir dik üçgenin çevrel çemberinin yarıçapını bulun.
2. @thm:ctr-circumcentre ispatı Bölüm 8'deki hangi sonucu kullanır, hangi adım için?
3. Üçüncü orta dikmenin $m$ ve $n$ doğrularıyla kesiştiğini neden göstermemiz gerekmez?
4. $A$, $B$, $C$ noktaları merkezi $P$ olan bir çember üzerindedir. $P$'nin neden $AC$'nin orta dikmesi üzerinde olduğunu açıklayın.
:::
