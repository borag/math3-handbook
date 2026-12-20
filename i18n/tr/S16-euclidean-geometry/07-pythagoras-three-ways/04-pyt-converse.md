---
title: Karşıt teorem
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/04-pyt-converse.md
source_hash: "ad9f3e59"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki ip, kenarları 3, 4 ve 5 olan bir üçgendir ve $3^2 + 4^2 = 5^2$ olur. Pisagor bağıntısı bu üçgenin açısının dik olduğunu söylemez. Bağıntı, dik açıdan bir eşitliğe gider. İpin ise öbür yöne, eşitlikten dik açıya ihtiyacı vardır. Bir önerme ile karşıtı farklı önermelerdir (@pit:prf-converse-used), bu yüzden bir ispat gerekir. Öklid bunu, bağıntının hemen ardından, I. Kitabın 48. Önermesi olarak verir [@heath1908].

::: theorem thm:pyt-converse (Pisagor bağıntısının karşıtı)
$ABC$, kenarları $a = BC$, $b = CA$ ve $c = AB$ olan bir üçgen olsun. $a^2 + b^2 = c^2$ ise $C$ köşesindeki açı bir dik açıdır.
:::

İspat, dik olduğunu bildiğimiz ikinci bir üçgen kurar ve bu üçgenin birinci üçgenin bir kopyası olduğunu gösterir (@fig:pyt-converse).

::: figure fig:pyt-converse {fig=s16-pyt-converse width=0.85}
(a) $a^2 + b^2 = c^2$ olan bir $ABC$ üçgeni. (b) Dik kenarları $FE = a$ ve $FD = b$ olan $DEF$ dik üçgeni. Pisagor bağıntısına göre hipotenüsü $c$'dir, bu yüzden iki üçgen KKK eşlik kuralına göre eştir.
:::

::: proof
$F$ köşeli bir dik açı çizin (Aksiyom 4) ve kollarının üzerinde $FE = a$ ve $FD = b$ olacak şekilde $E$ ve $D$ noktalarını seçin (Aksiyom 2), @fig:pyt-converse (b) içindeki gibi.

| Önerme | Gerekçe |
| --- | --- |
| 1. $DE^2 = a^2 + b^2$ | $F$'de dik açısı olan $\triangle DEF$ içinde Pisagor bağıntısı (@thm:pyt-similar) |
| 2. $DE^2 = c^2$ | 1 ve verilen $a^2 + b^2 = c^2$ eşitliği |
| 3. $DE = c$ | 2 ve iki uzunluk da pozitiftir |
| 4. $\triangle ABC \cong \triangle DEF$ | $BC = EF$, $CA = FD$, $AB = DE$ ve KKK eşlik kuralı (@thm:cgr-sss) |
| 5. $\angle C = \angle F = 90^\circ$ | 4, eş üçgenlerin karşılıklı açıları |
:::

İspat, bağıntının kendisini $DEF$ üçgeninde kullanır. Bu bir kısır döngü değildir: ispatlanmış olan bağıntıyı, farklı bir önermeyi, yani karşıtını ispatlamak için kullanırız.

::: example ex:pyt-rope (İp ve yapı ustaları)
@fig:pyt-opening içindeki ipin kenarları 3, 4 ve 5'tir ve $9 + 16 = 25$ olduğundan @thm:pyt-converse uyarınca 5 kenarının karşısındaki açı bir dik açıdır. Bir odanın köşesini kontrol eden usta, bir duvarda 3 m, öbür duvarda 4 m işaretler. İşaretler birbirinden 5 m uzaktaysa köşe bir dik açıdır. Sonraki teoremin gösterdiği gibi, işaretler 5.1 m uzaktaysa açı dik açıdan büyüktür. Büyük bir yapıda usta bu sayıların bir katını kullanır: 6 m, 8 m ve 10 m ya da 9 m, 12 m ve 15 m.
:::

## Dar mı, geniş mi

Teorem ve karşıtı şunu söyler: $C$'deki açı, ancak ve ancak $c^2 = a^2 + b^2$ olduğunda diktir. Açı dik değilse $c^2$'nin büyüklüğü bize daha fazlasını söyler. İspat, @fig:pyt-acute-obtuse içindeki gibi $A$'dan $BC$ doğrusuna bir dikme indirir.

::: theorem thm:pyt-acute-obtuse (Dar, dik ya da geniş)
Kenarları $a = BC$, $b = CA$ ve $c = AB$ olan bir $ABC$ üçgeninde:

(a) $\angle C$ dar açıysa $c^2 < a^2 + b^2$;

(b) $\angle C$ geniş açıysa $c^2 > a^2 + b^2$.

Yani $C$'deki açı, ancak ve ancak $c^2$, $a^2 + b^2$'den küçük, ona eşit ya da ondan büyük olduğunda sırasıyla dar, dik ya da geniştir.
:::

::: figure fig:pyt-acute-obtuse {fig=s16-pyt-acute-obtuse width=0.95}
$A$'dan $BC$ doğrusuna inen dikmenin ayağı $H$, $x = CH$. (a) $\angle C$ dar açıysa $H$, $CB$ ışını üzerindedir. (b) $\angle C$ geniş açıysa $H$, $CB$ ışınının zıt ışını üzerindedir.
:::

::: proof
$H$, $A$'dan $BC$ doğrusuna inen dikmenin ayağı olsun, $x = CH$ ve $y = AH$ olsun. $\angle C$ dik açı olmadığından $H \ne C$ olur, yani $x > 0$. $ACH$ dik üçgeninde Pisagor bağıntısına göre $b^2 = x^2 + y^2$.

(b) $\angle C$ geniş açı olsun, @fig:pyt-acute-obtuse (b) içindeki gibi. $H$, $CB$ ışını üzerinde olsaydı $ACH$ üçgeninin $C$'de geniş açısı, $H$'de dik açısı olurdu ve bu, iç açılar toplamına aykırı olurdu. Demek ki $H$, $CB$ ışınının zıt ışını üzerindedir ve $C$, $H$ ile $B$ arasındadır, bu yüzden $HB = x + a$. $AHB$ dik üçgeninde
$$ c^2 = y^2 + (x + a)^2 = (x^2 + y^2) + a^2 + 2ax = a^2 + b^2 + 2ax > a^2 + b^2 . $$

(a) $\angle C$ dar açı olsun, @fig:pyt-acute-obtuse (a) içindeki gibi. $H$, $CB$ ışınının zıt ışını üzerinde olsaydı $\angle ACH$, $\angle ACB$ ile komşu bütünler açı olurdu ve geniş açı olurdu. Bu, $ACH$ dik üçgeninde olamaz. Demek ki $H$, $CB$ ışını üzerindedir ve $HB = |a - x|$. $H = B$ ise $c = y$ olur ve aşağıdaki formül yine geçerlidir. $AHB$ dik üçgeninde
$$ c^2 = y^2 + (a - x)^2 = (x^2 + y^2) + a^2 - 2ax = a^2 + b^2 - 2ax < a^2 + b^2 . $$

Son cümle için: açının üç durumu birbirini dışlar, sayıların üç durumu da öyle. Açının her durumu, (a), (b) ve @thm:pyt-similar uyarınca sayıların bir durumunu verir. Bu yüzden sayıların her durumu, açının tek bir durumundan gelir.
:::

$c^2 = a^2 + b^2 \pm 2ax$ formülleri, $c^2$'nin $a^2 + b^2$'den ne kadar uzak olduğunu gösterir. S19'da $x$ uzunluğu, $b$ ile $C$'deki açının kosinüsünün çarpımı olur ve formüller tüm üçgenler için tek bir kurala, kosinüs teoremine dönüşür.

::: example ex:pyt-classify (Hangi tür üçgen)
Bir üçgenin kenarları 7, 8 ve 11'dir. Dik ya da geniş bir açının karşısında yalnızca en büyük kenar olabilir (@thm:iso-larger-side), bu yüzden $11^2 = 121$ ile $7^2 + 8^2 = 113$'ü karşılaştırın. $121 > 113$ olduğundan 11 kenarının karşısındaki açı geniştir. Kenarları 6, 7 ve 9 olan bir üçgende $81 < 36 + 49 = 85$ olur, bu yüzden en büyük açısı dardır ve üçgen dar açılı üçgendir.
:::

::: pitfall pit:pyt-largest-side (En büyük kenarla kontrol edin)
Bir üçgenin dik olup olmadığını kontrol etmek için en büyük kenarı $c$'nin yerine koyun. 5, 12 ve 13 kenarları $5^2 + 13^2 = 194 \ne 144 = 12^2$ verir. Bu yalnızca 12 kenarının karşısındaki açının dik olmadığını ispatlar. Aslında bu açı dardır. En büyük kenarla yapılan kontrol, $25 + 144 = 169 = 13^2$, üçgenin 13 kenarının karşısında bir dik açısı olduğunu gösterir.
:::

::: check chk:pyt-converse
1. Şu üçlülerden hangileri bir dik üçgenin kenarlarıdır: 8, 15, 17; 6, 9, 11; 1.5, 2, 2.5; 1, 1, $\sqrt2$?
2. Kenarları 4, 5, 6 ve 4, 5, 7 olan üçgenleri dar açılı ya da geniş açılı olarak sınıflandırın.
3. @thm:pyt-converse ispatında verilen $a^2 + b^2 = c^2$ eşitliği nerede devreye giriyor?
:::
