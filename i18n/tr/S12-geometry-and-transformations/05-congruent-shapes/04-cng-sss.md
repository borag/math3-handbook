---
title: Üç kenar ve işe yaramayan kurallar
source: content/S12-geometry-and-transformations/05-congruent-shapes/04-cng-sss.md
source_hash: "89974e23"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün girişinin gösterdiği gibi, üç çubuktan oluşan bir üçgen biçimini korur. Üç kenar bir üçgeni belirler. Burada bunu ispatlıyoruz ve Bölüm 3'teki çizimleri açıklamak için kullanıyoruz.

## Üç kenar

::: theorem thm:cng-sss (KKK eşlik kuralı)
$ABC$ ve $DEF$ üçgenleri için şunlar doğru olsun:
$$
AB = DE, \qquad BC = EF, \qquad CA = FD.
$$
O zaman $ABC \cong DEF$ olur.
:::

@thm:cng-sss ile verilen önerme **KKK eşlik kuralı**dır. İspatı @thm:cng-equidistant teoremini kullanır, bu yüzden ikizkenar üçgenden sonra gelir. @fig:cng-sss-proof fikri gösteriyor.

::: figure fig:cng-sss-proof {fig=s12-cng-sss-proof width=0.85}
(a) Üç çift kenarı eşit olan iki üçgen. (b) Hareketlerden sonra $A$, $D$ üzerinde ve $B$, $E$ üzerindedir. $C'$ noktası $F$ olmasaydı $DE$ doğrusu $C'F$ doğru parçasının orta dikmesi olurdu, ama kesikli çizgiyle gösterilen orta dikme $D$ ve $E$ noktalarından geçmez.
:::

::: proof
@thm:cng-sas ispatının 1'den 3'e kadar olan adımlarını yapın. Bu adımlar yalnızca $AB = DE$ eşitliğini kullanır. Şimdi $A$, $D$ üzerinde, $B$, $E$ üzerinde ve $C$, $DE$ doğrusunun $F$ ile aynı tarafındaki bir $C'$ noktasındadır. Hareketler uzunlukları korur, bu yüzden
$$
DC' = AC = DF, \qquad EC' = BC = EF.
$$
$C' \ne F$ olduğunu varsayalım. O zaman $D$ noktası $C'$ ve $F$ noktalarına eşit uzaklıktadır, dolayısıyla @thm:cng-equidistant gereği $D$, $C'F$ doğru parçasının orta dikmesi üzerindedir. Aynı biçimde $E$ de onun üzerindedir. İki farklı nokta tek bir doğruyu belirler, bu yüzden $DE$ doğrusu $C'F$ doğru parçasının orta dikmesidir. Ama $C'F$ doğru parçası orta dikmesini orta noktasında keser, yani $C'$ ve $F$, $DE$ doğrusunun karşı taraflarındadır. Bu yanlıştır, o hâlde $C' = F$. @thm:cng-sas ispatındaki gibi, hareketler $ABC$ üçgenini $DEF$ üçgenine taşır.
:::

::: example ex:cng-rigid (Üçgen çerçeve neden biçimini korur)
Bu bölümün girişinde üç çubuktan oluşan bir çerçeve biçimini korudu ama dört çubuktan oluşan bir çerçeve korumadı. Bunu KKK eşlik kuralıyla açıklayın.

Adım 1. Çubuklar üçgenin üç kenarını belirler. Çerçevenin alabileceği her biçimin bu üç kenarı vardır.

Adım 2. @thm:cng-sss gereği böyle her biçim ilkine eştir. Bu yüzden açılar değişemez ve çerçeve biçimini korur.

Adım 3. Dört kenar bir dörtgeni belirlemez. Girişteki kare ile itilmiş eşkenar dörtgenin dört kenarı aynıdır ama açıları farklıdır. Bir köşegen boyunca konan beşinci çubuk çerçeveyi iki üçgene böler ve her biri biçimini korur. Bu yüzden ustalar bahçe kapılarına ve çatı çerçevelerine çapraz destekler koyar.
:::

## Çizimler neden işe yarıyor

Bölüm 3 birkaç çizim verdi ve ispatlarını sonraya bıraktı. Bu bölümün kuralları ispatları verir.

@ex:ruc-copy-angle içindeki açının kopyalanması, üç kenarı aynı olan $OAB$ ve $PA'B'$ üçgenlerini oluşturur. @thm:cng-sss gereği bu üçgenler eştir ve @prop:cng-parts gereği $P$ köşesindeki açı $O$ köşesindeki açıya eşittir. Bu, @prop:ruc-copy-angle önermesini ispatlar.

@ex:ruc-angle-bisector içindeki açıortay çizimi, $OA = OB$, $AC = BC$ ve ortak kenar $OC$ olan $OAC$ ve $OBC$ üçgenlerini oluşturur. @thm:cng-sss gereği $OAC \cong OBC$, bu yüzden $AOC$ ve $BOC$ açıları eşittir. $OC$ ışını açının açıortayıdır.

@ex:ruc-perp-bisector içindeki orta dikme çizimi, her biri $A$ ve $B$ noktalarına eşit uzaklıkta olan $P$ ve $Q$ noktalarını verir. @thm:cng-equidistant gereği ikisi de orta dikme üzerindedir, bu yüzden $PQ$ doğrusu orta dikmedir.

@prop:mov-find-centre içindeki dönme merkezini bulma yöntemi @prop:ruc-equidistant önermesine dayanır. Şimdi @thm:cng-equidistant bu önermeyi ispatlar, dolayısıyla yöntem de ispatlanmış olur.

## İşe yaramayan kurallar

Bir üçgenin üç elemanı onu her zaman belirlemez. @fig:cng-not-tests iki durumu gösteriyor.

::: figure fig:cng-not-tests {fig=s12-cng-not-tests width=0.9}
(a) Açıları $40^\circ$, $60^\circ$ ve $80^\circ$ olan ama büyüklükleri farklı iki üçgen. (b) $ABC$ ve $ABC'$ üçgenlerinde $AB = 6$, $\angle A = 30^\circ$ ve $BC = BC' = 4$ olur, ama bu üçgenler eş değildir.
:::

Üç eşit açı eşlik vermez. Bir üçgenin büyütülmüş kopyasının açıları aynıdır ama kenarları daha uzundur. Bölüm 6, biçimi aynı ama büyüklüğü farklı olan bu tür çiftleri inceler.

İki kenar ve bunların arasında olmayan bir açı da eşlik vermez. @fig:cng-not-tests (b)'de, $B$ merkezli ve yarıçapı 4 olan çember, $A$ köşesindeki açının kolunu iki noktada keser. Böylece verilen elemanlara sahip iki farklı üçgen vardır. Bu durumu @fig:ruc-ssa içinde görmüştünüz.

İki açı ve bunların arasında olmayan bir kenar ise eşlik verir. Bölüm 2'deki @thm:asum-triangle-sum gereği bir üçgenin üç açısının toplamı $180^\circ$'dir. Bu yüzden bir üçgenin iki açısı başka bir üçgenin iki açısına eşitse üçüncü açılar da eşittir. O zaman verilen kenar iki çift eşit açının arasında kalır ve @thm:cng-asa uygulanır. Buna AAK eşlik kuralı diyoruz.

::: pitfall pit:cng-ssa (KKA bir eşlik kuralı değildir)
Bir öğrenci $AB = DE$, $BC = EF$ ve $\angle A = \angle D$ görür ve “üçgenler KAK eşlik kuralıyla eştir” yazar. Ama $A$ açısı $AB$ ve $BC$ kenarlarının arasında değildir. Açı, verilen iki kenarın kesiştiği köşede olmalıdır.
:::

Tablo kuralları özetliyor.

| Verilen eşit elemanlar | Eş mi? | Gerekçe |
| --- | --- | --- |
| üç kenar (KKK) | evet | @thm:cng-sss |
| iki kenar ve aralarındaki açı (KAK) | evet | @thm:cng-sas |
| bir kenar ve uçlarındaki açılar (AKA) | evet | @thm:cng-asa |
| iki açı ve başka bir kenar (AAK) | evet | iç açılar toplamı ve AKA |
| üç açı (AAA) | her zaman değil | @fig:cng-not-tests (a) |
| iki kenar ve başka bir açı (KKA) | her zaman değil | @fig:cng-not-tests (b) |

::: check chk:cng-sss
1. İki üçgenin kenarları 5, 6 ve 7'dir. Bu üçgenler eş midir? Hangi kural uygulanır?
2. $ABC$ ve $DEF$ üçgenlerinde $\angle A = \angle D = 50^\circ$, $\angle B = \angle E = 70^\circ$ ve $BC = EF$ olsun. Bu üçgenler eş midir? Neden?
3. Açıları $90^\circ$, $45^\circ$ ve $45^\circ$ olan ama eş olmayan iki üçgen çizin.
:::
