---
title: Üçgen eşitsizliği
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/03-iso-triangle-inequality.md
source_hash: "1ed28831"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S12, Bölüm 3'te üç çubukla üçgenler kurdunuz ve 3 cm, 4 cm ve 8 cm uzunluğundaki çubukların bir üçgen oluşturacak biçimde kapanmadığını gördünüz. Kural şudur: her kenar, diğer ikisinin toplamından kısa olmalıdır. S12 bu kurala üçgen eşitsizliği dedi ve onu cetvel ve pergelle kontrol etti. Şimdi bunu aksiyomlardan ispatlayacağız.

::: theorem thm:iso-triangle-inequality (Üçgen eşitsizliği)
Her $ABC$ üçgeninde
$$ AB + BC > AC. $$ {#eq:iso-triangle-inequality}
Aynısı her kenar için geçerlidir: herhangi iki kenarın toplamı üçüncü kenardan büyüktür.
:::

İspat, @fig:iso-triangle-inequality içindeki gibi $AB$ kenarını $B$'nin ötesine uzatır.

::: figure fig:iso-triangle-inequality {fig=s16-iso-triangle-inequality width=0.6}
$AB$'yi $B$'nin ötesine, $BD = BC$ olacak biçimde $D$'ye kadar uzatın. O zaman $AD = AB + BC$ olur, $BCD$ üçgeni ikizkenardır ve $\triangle ACD$ içinde $C$ köşesindeki açı $D$ köşesindeki açıdan büyüktür.
:::

::: proof
$BA$'nın zıt ışını üzerinde, @fig:iso-triangle-inequality içindeki gibi, $BD = BC$ olan $D$ noktasını seçin (Aksiyom 2). O zaman $B$, $A$ ile $D$ arasındadır, bu yüzden $AD = AB + BD = AB + BC$ olur.

| İfade | Gerekçe |
| --- | --- |
| 1. $\angle BCD = \angle BDC$ | $BC = BD$ ve $\triangle BCD$ içinde @thm:cgr-base-angles |
| 2. $B$, $\angle ACD$'nin iç bölgesindedir | $B$, $A$ ile $D$ arasındadır |
| 3. $\angle ACD = \angle ACB + \angle BCD > \angle BCD$ | 2 ve Aksiyom 4 (c) |
| 4. $\angle ACD > \angle ADC$ | 3 ve 1, çünkü $\angle ADC = \angle BDC$ |
| 5. $AD > AC$ | 4 ve $\triangle ACD$ içinde @thm:iso-larger-side (b) |
| 6. $AB + BC > AC$ | 5, çünkü $AD = AB + BC$ |

Köşelere hangi adları verdiğimiz önemli değildir, bu yüzden aynı ispat her kenar için geçerlidir.
:::

Eşitsizlikte eşitlik hâli yoktur, çünkü $A$, $B$ ve $C$ doğrusal değildir. Doğrusal üç nokta için, Bölüm 1'deki gibi, $B$ noktası $A$ ile $C$ arasındaysa $AB + BC = AC$ olur. İkisi birlikte, herhangi üç nokta için şunu verir:
$$ AB + BC \ge AC, $$
ve eşitlik ancak ve ancak $B$ noktası $AC$ doğru parçası üzerindeyse olur. $A$'dan $C$'ye bir $B$ noktası üzerinden giden en kısa yol, $B$'nin düz doğru parçası üzerinde olduğu yoldur.

::: corollary cor:iso-difference (Bir kenar, diğerlerinin farkından büyüktür)
Her üçgende $|AB - BC| < AC < AB + BC$ olur.
:::

::: proof
Sağdaki eşitsizlik @eq:iso-triangle-inequality ile aynıdır. Soldaki için teoremi diğer iki kenara uygulayın: $AC + BC > AB$ eşitsizliği $AB - BC < AC$ verir, $AC + AB > BC$ eşitsizliği ise $BC - AB < AC$ verir. Bu ikisi $|AB - BC| < AC$ demektir.
:::

::: example ex:iso-which-triangles (Hangi üç uzunluk bir üçgen oluşturur?)
En uzun uzunluğu, diğer ikisinin toplamıyla karşılaştırmak yeterlidir.

(a) 3, 4 ve 8: $3 + 4 = 7 < 8$, bu yüzden böyle bir üçgen yoktur.

(b) 5, 5 ve 9: $5 + 5 = 10 > 9$, bu yüzden üçgen vardır. İkizkenar ve incedir.

(c) 2, 3 ve 5: $2 + 3 = 5$, yani 5'ten büyük değildir. Üç nokta doğrusal olurdu, bu yüzden üçgen yoktur.
:::

En uzun uzunluğu kontrol etmek neden yeterlidir? $a$, $b$, $c$ uzunluklarının en uzunu $c$ ise $a + c > b$ ve $b + c > a$ hemen sağlanır, bu yüzden yalnızca $a + b > c$ sağlanmayabilir. Kontrolün yeterli olduğunu, yani $a + b > c$ iken kenarları $a$, $b$, $c$ olan bir üçgenin var olduğunu göstermek için iki çemberin kesiştiğini söyleyen Bölüm 11'deki aksiyom gerekir.

::: example ex:iso-third-side (Üçüncü kenarın olası değerleri)
Bir üçgenin iki kenarı 4 cm ve 9 cm'dir. @cor:iso-difference gereği üçüncü kenar $x$ için $9 - 4 < x < 9 + 4$, yani $5 < x < 13$ olur. Üçgen ayrıca ikizkenarsa $x$, 4 ya da 9'dur ve yalnızca $x = 9$ değeri 5 ile 13 arasındadır. Demek ki üçüncü kenar 9 cm'dir.
:::

::: example ex:iso-road-crossing (Bir yolu geçen patika)
$A$ ve $B$ köyleri, düz bir $\ell$ yolunun iki farklı tarafında yer alıyor. Bir patika $A$'dan yolun bir $X$ noktasına, oradan da $B$'ye gidiyor. Hangi $X$ noktası $AX + XB$ uzunluğunu en kısa yapar? Aksiyom 3 (b) gereği $AB$ doğru parçası $\ell$ ile bir $X_0$ noktasında kesişir ve $AX_0 + X_0B = AB$ olur. $\ell$ üzerindeki başka her $X$ noktası için $A$, $X$, $B$ doğrusal değildir, çünkü $AB$ doğrusu $\ell$ ile yalnızca $X_0$'da kesişir. Bu yüzden üçgen eşitsizliğine göre $AX + XB > AB$ olur. En iyi nokta, $AB$ düz doğru parçasının yolu kestiği $X_0$'dır. $A$ ve $B$, $\ell$'nin aynı tarafında olduğunda soru daha zordur; @exr:iso-heron-reflection onu çözer.
:::

::: pitfall pit:iso-straight-line-proof (Düz doğrunun en kısa olduğuna dair bir ispat)
“$AC$ doğru parçası $A$'dan $C$'ye giden en kısa yoldur, bu yüzden $AB + BC > AC$.” Bu akıl yürütme, ispatlaması gereken şeyi kullanır. Düz bir doğru parçasının köşeli bir yoldan kısa olduğu önermesi, üçgen eşitsizliğinin kendisidir. Bir ispat, yukarıdaki gibi ona aksiyomlardan ulaşmalıdır.
:::

::: check chk:iso-triangle-inequality
1. Kenarları 6, 7 ve 12 olan bir üçgen var mıdır? Kenarları 6, 7 ve 13 olan bir üçgen var mıdır?
2. Bir üçgenin iki kenarı 7 ve 3'tür. Üçüncü kenar hangi doğal sayılar olabilir?
3. $A$, $B$, $C$ noktaları için $AB = 4$, $BC = 6$ ve $AC = 10$ olsun. Bu noktalar hakkında ne söyleyebilirsiniz?
:::
