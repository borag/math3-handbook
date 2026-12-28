---
title: Kesenler üzerindeki eşit parçalar ve orta noktalar paralelkenarı
source: content/S16-euclidean-geometry/05-parallelograms/05-pgm-intercepts.md
source_hash: "adf19d37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çizgili bir kâğıtta aralıkları eşit paralel doğrular vardır. Bir cetveli doğruların üzerine eğik olarak koyun. Doğrular cetvelin kenarını eşit parçalara böler. Cetveli daha çok eğin: parçalar uzar ama birbirine eşit kalır. Bu kısımda, doğruların bir kesen üzerinde ayırdığı parçalarla ilgileneceğiz. Bir kesen üzerindeki parçalar eşitse her kesen üzerindeki parçaların da eşit olduğunu ispatlayacağız.

::: theorem thm:pgm-equal-intercepts (Paralel doğruların kesenler üzerinde ayırdığı eşit parçalar)
$\ell_1$, $\ell_2$ ve $\ell_3$ üç paralel doğru olsun. Bir $t$ kesen bu doğruları $A_1$, $A_2$ ve $A_3$ noktalarında kessin ve $A_1 A_2 = A_2 A_3$ olsun. Başka bir $s$ kesen de bu doğruları $B_1$, $B_2$ ve $B_3$ noktalarında kessin. O zaman $B_1 B_2 = B_2 B_3$ olur.
:::

@fig:pgm-intercepts doğruları ve ispatın kullandığı ek doğru parçasını gösteriyor.

::: figure fig:pgm-intercepts {fig=s16-pgm-intercepts width=0.6}
Üç paralel doğru $t$ üzerinden eşit parçalar ayırır, bu yüzden $s$ üzerinden de eşit parçalar ayırır. $A_1 B_3$ doğru parçası $\ell_2$ doğrusunu orta noktası $X$'te keser.
:::

::: proof
$B_3 = A_3$ ise $A_2$, $A_1 B_1 A_3$ üçgeninin $A_1 A_3$ kenarının orta noktasıdır ve $\ell_2$, $A_2$ noktasından geçen ve $A_1 B_1$ doğrusuna paralel olan doğrudur. @thm:pgm-midpoint-converse gereği $\ell_2$, $B_1 B_3$ doğru parçasını orta noktasında keser. Bu nokta $B_2$'dir. $B_1 = A_1$ durumu da aynıdır. $s$, $t$'ye paralelse $A_1 A_2 B_2 B_1$ ve $A_2 A_3 B_3 B_2$ dörtgenleri paralelkenardır ve @thm:pgm-properties gereği $B_1 B_2 = A_1 A_2 = A_2 A_3 = B_2 B_3$ olur.

Öbür durumlarda $A_1$ ile $B_3$'ü birleştirin. Önce $A_1 B_3$ doğru parçasının $\ell_2$'yi kestiğini gösterelim. $A_2$ bu ikisinin arasında olduğu için $A_1$ ve $A_3$, $\ell_2$'nin farklı taraflarındadır. $A_3 B_3$ doğru parçası $\ell_2$ ile kesişmeyen $\ell_3$ üzerinde olduğu için $A_3$ ve $B_3$, $\ell_2$'nin aynı tarafındadır. Böylece $A_1$ ve $B_3$, $\ell_2$'nin farklı taraflarındadır ve Aksiyom 3 (b) gereği $A_1 B_3$ doğru parçası $\ell_2$'yi bir $X$ noktasında keser.

$A_1 A_3 B_3$ üçgeninde $A_2$, $A_1 A_3$ kenarının orta noktasıdır ve $\ell_2$, $A_2$ noktasından geçen ve $A_3 B_3$ doğrusuna paralel olan doğrudur. @thm:pgm-midpoint-converse gereği $\ell_2$, $A_1 B_3$ doğru parçasını orta noktasında keser, yani $X$, $A_1 B_3$ doğru parçasının orta noktasıdır. Şimdi $B_3 B_1 A_1$ üçgeninde $X$, $B_3 A_1$ kenarının orta noktasıdır ve $\ell_2$, $X$ noktasından geçen ve $A_1 B_1$ doğrusuna paralel olan doğrudur. Yine @thm:pgm-midpoint-converse gereği $\ell_2$, $B_3 B_1$ doğru parçasını orta noktasında keser. Bu nokta hem $\ell_2$ üzerinde hem $s$ üzerinde olduğu için $B_2$'dir. Böylece $B_1 B_2 = B_2 B_3$ olur.
:::

Teorem, istenen sayıda paralel doğru için de geçerlidir. $\ell_1, \ell_2, \dots, \ell_n$ doğruları paralelse ve bir kesenden $A_1 A_2 = A_2 A_3 = \dots = A_{n-1} A_n$ eşit parçalarını ayırıyorsa teoremi art arda gelen her üç doğruya uygulayın. Öbür kesen üzerindeki her parça komşusuna eşit olur, yani bütün parçalar eşittir. Bölüm 6 bu biçimi, paralel doğruların kesenleri aynı oranda böldüğünü ispatlamak için kullanır.

::: example ex:pgm-divide
Bir $AB$ doğru parçasını cetvel ve pergelle üç eşit parçaya böleceğiz. @fig:pgm-divide içindeki resme bakın.

1. $A$ noktasından, $AB$ doğrusu üzerinde olmayan herhangi bir ışın çizin.
2. Pergelle ışın üzerinde $AP_1 = P_1 P_2 = P_2 P_3$ olacak şekilde $P_1$, $P_2$ ve $P_3$ noktalarını işaretleyin.
3. $P_3$'ü $B$'ye birleştirin.
4. $P_1$ ve $P_2$ noktalarından $P_3 B$'ye paralel doğrular çizin. Paralel çizmek için S12, Bölüm 3'teki gibi $P_3$ noktasındaki açıyı $P_2$ ve $P_1$ noktalarına kopyalayın. Eşit yöndeş açılar, @cor:pll-corresponding-parallel gereği paralel doğrular verir.
5. İki doğru $AB$'yi $Q_1$ ve $Q_2$ noktalarında keser. O zaman $AQ_1 = Q_1 Q_2 = Q_2 B$ olur.

Neden: $A$ noktasından da $P_3 B$'ye paralel olan doğruyu çizin. Dört paralel doğru ışından eşit parçalar ayırır, bu yüzden @thm:pgm-equal-intercepts gereği $AB$'den de eşit parçalar ayırır. Aynı yöntem bir doğru parçasını istenen sayıda eşit parçaya böler.
:::

::: figure fig:pgm-divide {fig=s16-pgm-divide width=0.57}
$AB$'nin üç eşit parçaya bölünmesi. $P_1$ ve $P_2$ noktalarından geçen doğrular $P_3 B$'ye paraleldir.
:::

## Orta noktalar paralelkenarı

Şimdi @fig:pgm-opening içindeki soruyu cevaplayabiliriz. Teoremi Pierre Varignon verdi. Teorem, ölümünden sonra 1731'de basılan bir kitaptadır [@oconnor2007v].

::: theorem thm:pgm-varignon (Varignon teoremi)
$ABCD$ dışbükey bir dörtgen olsun. $P$, $Q$, $R$ ve $S$ de $AB$, $BC$, $CD$ ve $DA$ kenarlarının orta noktaları olsun. O zaman $PQRS$ bir paralelkenardır. Kenarları $ABCD$'nin köşegenlerine paraleldir ve onların yarısı kadar uzundur: $PQ = SR = \tfrac{1}{2} AC$ ve $QR = PS = \tfrac{1}{2} BD$.
:::

@fig:pgm-varignon ispatın fikrini gösteriyor: $ABCD$'yi bir köşegen boyunca kesin.

::: figure fig:pgm-varignon {fig=s16-pgm-varignon width=0.53}
Varignon teoreminin ispatı. $AC$ köşegeni $ABCD$'yi $ABC$ ve $ACD$ üçgenlerine ayırır. İki üçgenin $PQ$ ve $SR$ orta tabanlarının ikisi de $AC$'ye paraleldir.
:::

::: proof
$ABC$ üçgeninde $PQ$ bir orta tabandır, bu yüzden @thm:pgm-midpoint gereği $PQ \parallel AC$ ve $PQ = \tfrac{1}{2} AC$ olur. $ADC$ üçgeninde $SR$ bir orta tabandır, bu yüzden $SR \parallel AC$ ve $SR = \tfrac{1}{2} AC$ olur. Aynı biçimde $BD$ köşegeni $QR \parallel BD$, $PS \parallel BD$ ve $QR = PS = \tfrac{1}{2} BD$ verir.

$PQ$ ve $SR$ doğruları farklı doğrulardır. Gerçekten, @lem:pgm-diagonals gereği $B$ ve $D$, $AC$ doğrusunun farklı taraflarındadır. $P$ noktası $AB$ ışını üzerindedir, bu yüzden @lem:prf-ray-one-side gereği $B$'nin tarafındadır. $S$ ise $D$'nin tarafındadır. $PQ$ doğrusu $AC$ doğrusunu kesmez, bu yüzden bütün noktaları $P$'nin tarafındadır. $SR$ doğrusu da $S$'nin tarafındadır. Böylece iki doğrunun ortak noktası yoktur. İkisi de $AC$'ye paraleldir, bu yüzden @cor:pll-transitive gereği birbirine paraleldir. Aynı biçimde $QR \parallel PS$ olur. Böylece $PQRS$ bir paralelkenardır.
:::

Teorem, @fig:pgm-opening (b) içindeki gibi içbükey bir dörtgen için de geçerlidir. Orada köşegenlerden biri dışarıdadır ve ispatta doğruların tarafları için hangi köşegenin kullanılacağını seçmemiz gerekir. Ayrıntıları @exr:pgm-varignon-dent alıştırması istiyor. $PQRS$ paralelkenarının çevresi de basittir: $PQ + QR + RS + SP = AC + BD$, yani $ABCD$'nin köşegenlerinin toplamı.

::: remark rem:pgm-varignon-family
Teoreme göre $PQRS$'nin biçimi yalnızca $ABCD$'nin köşegenlerine bağlıdır. Bu yüzden @sec:pgm-special içindeki sonuçlara göre $AC = BD$ olduğunda $PQRS$ bir eşkenar dörtgen, $AC \perp BD$ olduğunda bir dikdörtgendir. Örneğin bir dikdörtgenin kenarlarının orta noktaları bir eşkenar dörtgen, bir deltoidin kenarlarının orta noktaları bir dikdörtgen oluşturur.
:::

::: check chk:pgm-intercepts
1. Dört paralel doğru bir kesenden her biri 2 cm olan üç parça ayırıyor. Bu doğrular ikinci bir keseni $B_1$, $B_2$, $B_3$ ve $B_4$ noktalarında kesiyor ve $B_1 B_4 = 12$ cm. $B_1 B_2$ uzunluğunu bulun.
2. Dışbükey bir dörtgenin köşegenleri 10 ve 16'dır. Orta noktalar paralelkenarının çevresini bulun.
3. Bir karenin kenarlarının orta noktaları birleştiriliyor. Hangi şekil oluşur?
:::
