---
title: Karşıtı
source: content/S12-geometry-and-transformations/09-pythagoras/04-pyth-converse.md
source_hash: "1edd8b78"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pisagor bağıntısı şunu söyler: bir üçgenin $C$ köşesinde dik açı varsa $a^2 + b^2 = c^2$ olur. Şimdi cümleyi tersine çevirin: $a^2 + b^2 = c^2$ ise üçgenin $C$ köşesinde dik açı var mıdır? Bu yeni cümle, bağıntının karşıtıdır. Karşıt yeni bir iddiadır ve kendi ispatını ister. Örneğin “bir şekil kareyse dört kenarı eşittir” cümlesi doğrudur, ama karşıtı yanlıştır, çünkü eşkenar dörtgenin de dört kenarı eşittir.

## On iki düğümlü ip

Bölüm 3'ün girişinde iki bahçıvan iplerle kenarları 3 m, 4 m ve 5 m olan bir üçgen yapmıştı. Yapı ustaları da aynı fikri kullanır. Aralarında eşit uzaklıklar olan 12 düğümlü bir ip halkasını üç kazığın çevresinde gerer ve kenarlara 3, 4 ve 5 parça düşürür. @fig:pyth-rope bunu gösteriyor. 3 ve 4 parçalık kenarlar arasındaki köşe bir dik açıdır. Neden?

::: figure fig:pyth-rope {fig=s12-pyth-rope width=0.45}
Aralarında eşit uzaklıklar olan 12 düğümlü bir ip halkası, kenarlarına 3, 4 ve 5 parça düşecek biçimde gerilip üçgen yapılmış. 3 ve 4 parçalık kenarlar arasındaki açı bir dik açıdır.
:::

Kenarların uzunlukları 3, 4 ve 5'tir ve $3^2 + 4^2 = 9 + 16 = 25 = 5^2$ olur. Demek ki karşıt doğruysa ipin neden işe yaradığını o açıklar.

::: theorem thm:pyth-converse (Pisagor bağıntısının karşıtı)
$ABC$ üçgeninin kenarları için $a^2 + b^2 = c^2$ ise $C$ köşesindeki açı bir dik açıdır.
:::

::: proof
$C'$ köşesinde dik açısı olan, $C'B' = a$ ve $C'A' = b$ dik kenarlı ikinci bir $A'B'C'$ üçgeni çizin. Bölüm 3, cetvel ve pergelle dik açının nasıl çizileceğini ve bir uzunluğun nasıl taşınacağını gösterdi. Bu üçgenin $A'B'$ hipotenüsüne $d$ deyin. @fig:pyth-converse bunu gösteriyor.

@thm:pyth-theorem ile $d^2 = a^2 + b^2$ olur. Koşula göre $a^2 + b^2 = c^2$'dir. Böylece $d^2 = c^2$ olur. $d$ ve $c$ pozitif uzunluklardır ve kareleri eşittir, bu yüzden @thm:sqr-one-root ile $d = c$ olur.

Şimdi iki üçgenin üç kenarı aynıdır: $a$, $b$ ve $c = d$. [[sss-test|KKK eşlik kuralı]] (@thm:cng-sss) ile bu üçgenler eştir. Bu yüzden $c$ kenarının karşısındaki açıları eşittir (@prop:cng-parts). $C'$ köşesindeki açı dik açı olduğundan $C$ köşesindeki açı da dik açıdır.
:::

::: figure fig:pyth-converse {fig=s12-pyth-converse width=0.85}
(a) $a^2 + b^2 = c^2$ olan bir $ABC$ üçgeni. $C$ köşesindeki açı henüz bilinmiyor. (b) $C'$ köşesinde dik açısı olan ve dik kenarları $a$ ile $b$ olan bir $A'B'C'$ üçgeni. Hipotenüsü $d$, $c$'ye eşittir, bu yüzden iki üçgen eştir.
:::

İspat, karşıtını ispatlamak için bağıntıyı kullanır. Bu, geometride sık olur.

::: example ex:pyth-test (Dik mi, değil mi?)
Bu üçgenlerden hangilerinin dik açısı vardır? (a) Kenarları 6, 8 ve 10 olan üçgen. (b) Kenarları 5, 6 ve 8 olan üçgen.

Çözüm. En uzun kenarı kontrol edin, çünkü yalnızca hipotenüs en uzun kenar olabilir (@prop:pyth-longest). (a) $6^2 + 8^2 = 36 + 64 = 100 = 10^2$. @thm:pyth-converse ile üçgenin 10 olan kenarın karşısında bir dik açısı vardır. (b) $5^2 + 6^2 = 25 + 36 = 61$, ama $8^2 = 64$. Toplam, en uzun kenarın karesine eşit değildir. Üçgenin dik açısı olsaydı bağıntı $61 = 64$ verirdi. Demek ki dik açısı yoktur.
:::

## Dar mı, geniş mi

$a^2 + b^2$, $c^2$'ye eşit değilse ne olur? @fig:pyth-not-right içindeki iki üçgen bir cevap düşündürüyor. $C$ köşesindeki açı dar açıyken $a^2 + b^2$ toplamı $c^2$'den büyüktü. Geniş açıyken küçüktü. Bunu ispatlamak için @fig:pyth-acute-obtuse içindeki gibi $B$'den $CA$ doğrusuna bir dikme çizin ve dikmenin ayağına $H$ deyin. Bu dikme, @prop:apl-one-perpendicular-through ile vardır ve tektir. $h = BH$ ve $x = CH$ olsun.

::: figure fig:pyth-acute-obtuse {fig=s12-pyth-acute-obtuse width=0.95}
$B$'den $CA$ doğrusuna inen dikme, doğruyu $H$ noktasında keser. (a) $C$ köşesindeki açı dar açıdır ve $H$, $C$'nin $A$ ile aynı yanındadır. (b) $C$ köşesindeki açı geniş açıdır ve $H$, $C$'nin öbür yanındadır.
:::

::: proposition prop:pyth-acute-obtuse ($C$ köşesindeki açı ve kareler)
$ABC$ üçgeninde:

1. $C$ köşesindeki açı dar açıysa $c^2 = a^2 + b^2 - 2bx$ olur, yani $c^2 < a^2 + b^2$;
2. $C$ köşesindeki açı geniş açıysa $c^2 = a^2 + b^2 + 2bx$ olur, yani $c^2 > a^2 + b^2$.
:::

::: proof
Önce $H$ nerededir? $H$, $C$ değildir, çünkü $C$ köşesindeki açı dik değildir. Bu yüzden $BHC$, $H$ köşesinde dik açısı olan bir üçgendir ve $C$ köşesindeki açısı dar açıdır, çünkü iç açılar toplamı $180^\circ$'dir (@thm:asum-triangle-sum). $H$, $C$'den başlayıp $A$'dan geçen ışın üzerindeyse bu dar açı, $ACB$ açısıdır. $H$, $C$'nin öbür yanındaysa $ACB$ açısı bu dar açının bütünleridir, yani geniş açıdır. Böylece $C$'de dar açı (a) durumunu, geniş açı (b) durumunu verir. İki durumda da $x > 0$ olur.

Bağıntıyı $BHC$ dik üçgeninde kullanın: $a^2 = x^2 + h^2$.

(1) $H$'den $A$'ya uzaklık $b - x$ ya da $x - b$'dir ve karesi iki durumda da $(b - x)^2$ olur. $BHA$ dik üçgeninde ($H = A$ ise $c = h$ olur ve satır yine geçerlidir),
$$
c^2 = (b - x)^2 + h^2 = b^2 - 2bx + x^2 + h^2 = b^2 - 2bx + a^2 .
$$
Burada $(b - x)^2 = b^2 - 2bx + x^2$, farkın karesi kuralıdır. Bunu @sec:pyth-proof içindeki gibi bir resimle kontrol edebilirsiniz. $2bx > 0$ olduğundan $c^2 < a^2 + b^2$ elde ederiz.

(2) $H$'den $A$'ya uzaklık $b + x$'tir. $BHA$ dik üçgeninde,
$$
c^2 = (b + x)^2 + h^2 = b^2 + 2bx + x^2 + h^2 = b^2 + 2bx + a^2 ,
$$
yani $c^2 > a^2 + b^2$.
:::

Her açı ya dar, ya dik, ya geniştir ve her durum farklı bir sonuç verir. Bu yüzden sonuçlar ters yönde de geçerlidir.

::: theorem thm:pyth-angle-test ($C$ köşesindeki açı için test)
$ABC$ üçgeninde $C$ köşesindeki açı

- ancak ve ancak $c^2 < a^2 + b^2$ ise dar açıdır;
- ancak ve ancak $c^2 = a^2 + b^2$ ise dik açıdır;
- ancak ve ancak $c^2 > a^2 + b^2$ ise geniş açıdır.
:::

::: proof
Açının üç durumu birbirini dışlar, karşılaştırmanın üç durumu da öyle. @thm:pyth-theorem ve @prop:pyth-acute-obtuse ile açının her durumu, kendi satırındaki karşılaştırma durumunu verir. Şimdi $c^2 < a^2 + b^2$ olsun. Açı dik olsaydı $c^2 = a^2 + b^2$ olurdu. Geniş olsaydı $c^2 > a^2 + b^2$ olurdu. İkisi de yanlıştır, bu yüzden açı dar açıdır. Diğer iki satır da aynı biçimde gösterilir.
:::

Bir üçgenin türünü bulmak için testi en uzun kenar $c$ üzerinde kullanın. Diğer iki açı her zaman dar açıdır. $A$ köşesindeki açı için $a$ kenarı $c$'den uzun değildir, bu yüzden $a^2 \le c^2 < b^2 + c^2$ olur ve harfleri başka bir sırayla yazılan @thm:pyth-angle-test, $A$ köşesindeki açının dar açı olduğunu söyler. Aynısı $B$ için de geçerlidir.

::: check chk:pyth-converse
1. Kenarları 9, 40 ve 41 olan üçgen bir dik üçgen midir?
2. Bir üçgenin kenarları 4, 5 ve 6'dır. Bu üçgen dar açılı mı, dik mi, geniş açılı mı?
3. Bir öğrenci şöyle diyor: “2, 3, 4 üçgeninde $2^2 + 3^2 = 13$ ve 13, 16 değildir, yani dik açısı yoktur. O hâlde dar açılıdır.” Neresi yanlış?
:::
