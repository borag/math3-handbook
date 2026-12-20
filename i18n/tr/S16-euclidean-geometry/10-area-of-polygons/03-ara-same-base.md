---
title: Aynı tabana sahip üçgenler
source: content/S16-euclidean-geometry/10-area-of-polygons/03-ara-same-base.md
source_hash: "7af8ef8d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir üçgenin tepe köşesini tabanına paralel bir doğru boyunca kaydırın. Şekil değişir ve üçgen çok yana yatabilir ama alanı aynı kalır. Öklid bunu *Elemanlar*'ın I. Kitabında 37. önerme olarak, karşıtını da 39. önerme olarak ispatladı [@joyce1996c]. İkisi de @thm:ara-triangle sonucundan hızla çıkar.

::: theorem thm:ara-same-base (Paraleller arasında aynı tabana sahip üçgenler)
$AB$ bir doğru parçası ve $m$, $AB$ doğrusuna paralel bir doğru olsun. $P$ noktası $m$ üzerinde olmak üzere, bütün $ABP$ üçgenlerinin alanı aynıdır.
:::

::: proof
@cor:pgm-parallel-segments gereği, $m$ doğrusunun her noktasının $AB$ doğrusuna uzaklığı aynı $h$ değeridir. Bu yüzden $P$ noktası $m$ üzerinde olan her $ABP$ üçgeninin tabanı $AB$, yüksekliği $h$ olur ve @thm:ara-triangle gereği alanı $\tfrac12 \cdot AB \cdot h$ olur (@fig:ara-same-base (a)).
:::

::: figure fig:ara-same-base {fig=s16-ara-same-base width=0.9}
(a) $ABP$, $ABQ$ ve $ABR$ üçgenlerinin tepeleri $AB$ doğrusuna paralel bir $m$ doğrusu üzerindedir, bu yüzden alanları aynıdır. (b) $C$ noktasından $BD$ doğrusuna çizilen paralel, $AB$ doğrusunu $E$ noktasında keser. $AED$ üçgeninin alanı $ABCD$ dörtgeninin alanına eşittir.
:::

Aynı ispat, bir doğru üzerindeki eşit tabanlı üçgenler için de geçerlidir, çünkü formüle yalnızca tabanın uzunluğu girer. Paralelkenarlar için @thm:ara-parallelogram, Öklid'in 35. önermesini verir: aynı tabana sahip ve aynı paraleller arasındaki paralelkenarların alanları eşittir.

::: theorem thm:ara-same-base-converse (Aynı tabanda eşit alanlar)
$P$ ve $Q$ noktaları $AB$ doğrusunun aynı tarafında olsun. $\operatorname{area}(ABP) = \operatorname{area}(ABQ)$ ise $PQ \parallel AB$ ya da $P = Q$ olur.
:::

::: proof
$AB$ tabanına ait üçgenlerin yükseklikleri $h$ ve $k$ olsun. Alanlar eşit olduğundan $\tfrac12 \cdot AB \cdot h = \tfrac12 \cdot AB \cdot k$ olur, yani $h = k$. $m$, $P$ noktasından $AB$ doğrusuna çizilen paralel olsun (@cor:pll-parallel-exists). $F$, $Q$ noktasından $AB$ doğrusuna inen dikmenin ayağı olsun. $QF$ doğrusu $AB$ doğrusuna diktir, bu yüzden $m$ doğrusuna paralel değildir ve onu bir $Q'$ noktasında keser. $Q'$ noktasının $AB$ doğrusuna uzaklığı $h$'dir ve $m$, $AB$ doğrusunu kesmediği için $Q'$, $AB$ doğrusunun $P$ ile aynı tarafındadır. Şimdi $Q$ ve $Q'$ noktalarının ikisi de $F$ noktasından o tarafa doğru giden ışın üzerindedir ve ikisinin de $F$ noktasına uzaklığı $h$'dir. Aksiyom 2 gereği bunlar aynı noktadır. Yani $Q$ noktası $m$ üzerindedir ve $P = Q$ değilse $PQ \parallel AB$ olur.
:::

İki nokta $AB$ doğrusunun aynı tarafında olmalıdır. $P$ ve $Q$ noktaları karşı taraflarda ve aynı uzaklıkta ise üçgenlerin alanları yine eşittir ama $PQ$ doğrusu $AB$ doğrusunu keser. @exr:ara-opposite-sides, bu durumda $AB$ doğrusunun $PQ$ doğru parçasını ikiye böldüğünü gösterir.

::: example ex:ara-quad-to-triangle (Üçgene dönüştürülen bir dörtgen)
@fig:ara-same-base (b) içindeki gibi $ABCD$ dışbükey bir dörtgen olsun. $C$ noktasından $BD$ köşegenine bir paralel çizin ve bu paralel $AB$ doğrusunu $E$ noktasında kessin. $BCD$ ve $BED$ üçgenlerinin tabanı aynı $BD$'dir ve tepeleri olan $C$ ve $E$, $BD$ doğrusuna paralel bir doğru üzerindedir. @thm:ara-same-base gereği bu üçgenlerin alanları aynıdır. Şimdi $ABCD$ dörtgeni $ABD$ ve $BCD$ üçgenlerinden, $AED$ üçgeni de $ABD$ ve $BED$ üçgenlerinden oluşur. Bu yüzden
$$ \operatorname{area}(AED) = \operatorname{area}(ABD) + \operatorname{area}(BED) = \operatorname{area}(ABD) + \operatorname{area}(BCD) = \operatorname{area}(ABCD) . $$
Aynı adım, $n$ kenarlı bir çokgeni aynı alana sahip $n - 1$ kenarlı bir çokgene dönüştürür. Bunu yineleyin: her dışbükey çokgen, yalnızca cetvel ve gönyeyle aynı alana sahip bir üçgene dönüşür (@exr:ara-pentagon).
:::

::: check chk:ara-same-base
1. $ABCD$ paralelkenarında $P$, $DC$ kenarı üzerinde herhangi bir nokta olsun. $ABP$ üçgeninin alanı neden paralelkenarın alanının yarısıdır?
2. $ABP$ ve $ABQ$ üçgenlerinin ikisinin de alanı 12 cm²'dir ve $P$ ile $Q$ noktaları $AB$ doğrusunun aynı tarafındadır. $PQ$ doğrusu hakkında ne söyleyebilirsiniz?
3. @ex:ara-quad-to-triangle içinde, $\operatorname{area}(ABCD) = \operatorname{area}(ABD) + \operatorname{area}(BCD)$ eşitliğini Aksiyom 7'nin hangi kısmı verir?
:::
