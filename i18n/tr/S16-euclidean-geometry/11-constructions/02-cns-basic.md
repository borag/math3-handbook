---
title: Temel çizimler ve ispatları
source: content/S16-euclidean-geometry/11-constructions/02-cns-basic.md
source_hash: "1e078aae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımdaki her çizim S12'de yalnızca çizilmişti. Burada her biri bir önermedir: adımlar, sonra iddia, sonra bir ispat. İspat iki kısımdan oluşur. Önce, adımların kullandığı her nokta var olmalıdır; bunun için Aksiyom 8'i ya da @prop:cir-line-distance önermesini kullanırız. Sonra, sonucun istenen özelliği taşıması gerekir ve bunun için Bölüm 2 ile 4 arasındaki teoremleri kullanırız.

Bir $AB$ doğru parçasını başlangıç noktası $E$ olan bir ışının üzerine kopyalamak için merkezi $E$, yarıçapı $AB$ olan çemberi çizin. Cetvel aksiyomuna göre ışının üzerinde $EX = AB$ olan tek bir $X$ noktası vardır ve bu nokta çember üzerindedir. Böylece çember ışını tek bir noktada keser ve $EX = AB$ olur.

## Bir açıyı kopyalamak

::: proposition prop:cns-copy-angle (Bir açıyı kopyalamak)
$\angle ABC$ bir açı, $ED$ bir ışın olsun. Bir $r > 0$ yarıçapı seçin. Merkezi $B$, yarıçapı $r$ olan çember $BA$ ve $BC$ ışınlarını $P$ ve $Q$ noktalarında keser. Merkezi $E$, yarıçapı $r$ olan çember $ED$ ışınını $X$ noktasında keser. Merkezi $X$, yarıçapı $PQ$ olan çember, $E$ merkezli çemberi $ED$ doğrusunun her iki tarafında birer $Y$ noktasında keser ve
$$ \angle XEY = \angle ABC . $$
Adımlar @fig:cns-copy-angle ile gösterilmiştir.
:::

::: figure fig:cns-copy-angle {fig=s16-cns-copy-angle width=0.85}
(a) $B$ merkezli yay kolları $P$ ve $Q$ noktalarında keser. (b) $E$ merkezli aynı yay $ED$ ışınını $X$ noktasında keser, $X$ merkezli $PQ$ yarıçaplı yay ise onu $Y$ noktasında keser. $BPQ$ ve $EXY$ üçgenleri eştir.
:::

::: proof
$P$, $Q$ ve $X$ noktaları, kopyalanan bir doğru parçasında olduğu gibi cetvel aksiyomuna göre vardır. Şimdi $E$ merkezli $r$ yarıçaplı çember ile $X$ merkezli $PQ$ yarıçaplı çember için Aksiyom 8'in koşulunu kontrol edelim. Merkezler arasındaki uzaklık $EX = r$'dir. $P$, $B$, $Q$ noktaları doğrusal değildir, bu yüzden $BPQ$ üçgeninde üçgen eşitsizliğine göre
$$ PQ < BP + BQ = 2r . $$
Böylece $PQ - r < r$ olur. $PQ > 0$ olduğu için ayrıca $r - PQ < r$ ve $r < r + PQ$ olur. Bu, $|r - PQ| < r < r + PQ$ koşuludur ve Aksiyom 8, $ED$ doğrusunun her iki tarafında birer $Y$ noktası verir.

$BPQ$ ve $EXY$ üçgenlerinde $BP = EX = r$, $BQ = EY = r$ ve $PQ = XY$ olur. KKK eşlik kuralına göre (@thm:cgr-sss) $B \to E$, $P \to X$, $Q \to Y$ eşlemesiyle $\triangle BPQ \cong \triangle EXY$ olur. Buradan $\angle XEY = \angle PBQ$ bulunur. $P$, $BA$ ışını üzerinde ve $Q$, $BC$ ışını üzerinde olduğu için $\angle PBQ = \angle ABC$'dir.
:::

## Bir doğru parçasını ve bir açıyı iki eş parçaya bölmek

::: proposition prop:cns-perp-bisector (Orta dikme)
$AB$ bir doğru parçası olsun. Merkezleri $A$ ve $B$, yarıçapı $AB$ olan çemberler, $AB$ doğrusunun farklı taraflarında bulunan iki $P$ ve $Q$ noktasında kesişir. $PQ$ doğrusu $AB$'nin orta dikmesidir. $AB$ doğru parçasını orta noktası $M$'de keser (@fig:cns-bisect (a)).
:::

::: figure fig:cns-bisect {fig=s16-cns-bisect width=0.85}
(a) $A$ ve $B$ merkezli $AB$ yarıçaplı çemberler $P$ ve $Q$ noktalarında kesişir ve $PQ$, $AB$'nin orta dikmesidir. (b) $A$ merkezli bir yay $AB = AC$ verir. $B$ ve $C$ merkezli $BC$ yarıçaplı yaylar $BC$'nin ötesinde $D$ noktasında kesişir ve $AD$ ışını açıyı iki eş açıya ayırır.
:::

::: proof
$d = AB$ ve iki yarıçap da $d$ olduğunda, Aksiyom 8'in $0 < d < 2d$ koşulu sağlanır. Böylece @prop:cns-two-circles önermesine göre $AB$'nin iki tarafında birer tane olmak üzere tam iki ortak nokta vardır: $P$ ve $Q$. Bunların her biri $A$'ya ne kadar uzaksa $B$'ye de o kadar uzaktır: $PA = AB = PB$ ve $QA = QB$. @thm:iso-perp-bisector gereğince ikisi de $AB$'nin orta dikmesi üzerindedir. Bunlar farklı noktalardır, bu yüzden $PQ$ doğrusu bu orta dikmedir (@cor:iso-two-points). Tanım gereği bu doğru $AB$'nin orta noktası $M$'den geçer.
:::

$\frac12 AB$'den büyük her yarıçap aynı biçimde işe yarar, çünkü o zaman $0 < AB < 2r$ olur. $\frac12 AB$'ye eşit ya da ondan küçük bir yarıçap almayın: o zaman çemberler kesişmez ya da yalnızca $M$'de birbirine değer.

::: proposition prop:cns-angle-bisector (Bir açının açıortayı)
$\angle BAC$, $AB = AC$ olan bir açı olsun. Böyle bir açı elde etmek için merkezi $A$ köşesi olan bir çember çizin; bu çemberin kollar üzerindeki noktaları $B$ ile $C$ olsun. $B$ ve $C$ merkezli, $BC$ yarıçaplı çemberlerin, $BC$ doğrusunun $A$'yı içermeyen tarafında bir $D$ ortak noktası vardır. $AD$ ışını $\angle BAC$'nin açıortayıdır.
:::

::: proof
$D$ noktası, @prop:cns-perp-bisector önermesindeki gibi yarıçaplar $BC$'ye eşit alınarak Aksiyom 8 ile vardır. O zaman $DB = DC = BC$ ve $AB = AC$ olur. $A$ ve $D$ noktaları $BC$'nin farklı taraflarındadır, bu yüzden $A \ne D$'dir ve @cor:iso-two-points gereğince $AD$ doğrusu $BC$'nin orta dikmesidir. Böylece $AD$ doğrusu $BC$ doğrusunu $BC$'nin orta noktası $M$'de ve yalnızca orada keser (@thm:prf-lines-meet-once).

$A$ ve $D$ farklı taraflarda olduğu için $AD$ doğru parçası, Aksiyom 3'e göre $BC$ doğrusunu keser. Bu ortak nokta iki doğru üzerinde de olduğundan $M$'dir. Böylece $M$, $A$ ile $D$ arasındadır ve $AD$ ışını $AM$ ışınıdır. @cor:cgr-isosceles-half gereğince $AM$, $ABC$ ikizkenar üçgeninde $\angle BAC$'nin açıortayıdır.
:::

Bu ispat, Bölüm 2'deki @exr:cgr-bisect-construction alıştırmasını da çözer; orada iki çemberin kesiştiğini varsaymak gerekmişti. $D$'yi $BC$'nin ötesinde almak, ispatı kısa tutan bir seçimdir. $A$ tarafındaki $D$ noktası da, $A$'dan farklıysa işe yarar (@exr:cns-same-side).

## Dikmeler ve paraleller

::: proposition prop:cns-perpendiculars (Dikmeler)
$\ell$ bir doğru ve $P$ bir nokta olsun.

(a) $P$, $\ell$ üzerindeyse $\ell$ üzerinde $A \ne P$ olan bir nokta seçin. Merkezi $P$ olan ve $A$'dan geçen çember $\ell$'yi yeniden bir $B$ noktasında keser. $AB$'nin orta dikmesi, $\ell$'ye $P$ noktasında çizilen dikmedir.

(b) $P$, $\ell$ üzerinde değilse $\ell$ üzerinde bir $X$ noktası ve $r > PX$ olan bir yarıçap seçin. Merkezi $P$, yarıçapı $r$ olan çember $\ell$'yi $A$ ve $B$ noktalarında keser. $AB$'nin orta dikmesi, $P$'den $\ell$'ye inen dikmedir (@fig:cns-perp-parallel (a)).
:::

::: figure fig:cns-perp-parallel {fig=s16-cns-perp-parallel width=0.85}
(a) $P$ merkezli çember $\ell$'yi $A$ ve $B$ noktalarında keser ve $AB$'nin orta dikmesi $PQ$, $P$'den $\ell$'ye inen dikmedir. (b) $m$ doğrusu $\ell$'ye diktir ve $n$ doğrusu $P$ noktasında $m$'ye diktir. O zaman $n$, $\ell$'ye paraleldir.
:::

::: proof
(a) Cetvel aksiyomuna göre $PA$ ışınının zıt ışınında $PB = PA$ olan bir $B$ noktası vardır. Böylece $P$, $AB$'nin orta noktasıdır. $AB$'nin orta dikmesi $P$'den geçer ve $AB$'ye, yani $\ell$'ye diktir. @thm:prf-perpendicular-unique gereğince bu, $\ell$'ye $P$ noktasında çizilen dikmedir.

(b) $\ell$ üzerindeki $X$ noktası çemberin içindedir, çünkü $PX < r$'dir. Bu yüzden @prop:cir-line-distance gereğince $\ell$ doğrusu çemberi $A$ ve $B$ noktalarında keser (@fig:cns-perp-parallel (a)). O zaman $PA = PB = r$ olur ve $P$, $AB$'nin orta dikmesi üzerinde bulunur (@thm:iso-perp-bisector). Bu doğru $P$'den geçer ve $\ell$'ye diktir. @thm:pll-perpendicular-exists gereğince bu, $P$'den $\ell$'ye inen dikmedir.
:::

(b)'de $AB$'nin orta dikmesini @prop:cns-perp-bisector ile çizeriz. Bu çizimin verdiği iki noktadan biri, verilen $P$ noktası olabilir; doğru yine aynıdır.

::: proposition prop:cns-parallel (Bir noktadan geçen paralel)
$\ell$ bir doğru ve $P$, $\ell$ üzerinde olmayan bir nokta olsun. @prop:cns-perpendiculars (b) ile $P$'den $\ell$'ye inen $m$ dikmesini, sonra @prop:cns-perpendiculars (a) ile $m$'ye $P$ noktasında dik olan $n$ doğrusunu çizin. O zaman $n$, $P$'den geçen ve $\ell$'ye paralel olan doğrudur.
:::

::: proof
$m$ doğrusu $\ell$ ve $n$ için bir kesendir ve her ikisiyle de dik açı yapar (@fig:cns-perp-parallel (b)). Bu yüzden $m$ üzerindeki iç ters açıların ikisi de $90^\circ$'dir ve eşittir. @thm:pll-alternate-parallel gereğince $n$, $\ell$'ye paraleldir. Paralellik aksiyomuna göre $P$'den geçen ve $\ell$'ye paralel olan tek doğru odur.
:::

S12 paraleli başka bir yolla çizmişti: $P$'den geçen bir doğrunun $\ell$ ile yaptığı açıyı kopyalayın, böylece iki doğru eşit yöndeş açılar yapsın. Bunun ispatı da paralel doğrular için aynı koşula dayanır (@cor:pll-corresponding-parallel); yalnızca dikmeler yerine @prop:cns-copy-angle kullanılır.

::: check chk:cns-basic
1. @prop:cns-copy-angle önermesinde çizilen açının verilen açıya eş olduğunu hangi teorem gösterir?
2. 6 cm'lik bir doğru parçasını iki eş parçaya bölmek için 3 cm yarıçaplı çemberler kullanabilir misiniz? 4 cm yarıçaplı çemberler kullanabilir misiniz?
3. @prop:cns-parallel önermesindeki $n$ doğrusu neden $\ell$'ye paraleldir ve $P$'den geçen başka bir paralel neden yoktur?
:::
