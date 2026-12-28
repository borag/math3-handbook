---
title: Dikdörtgenler, eşkenar dörtgenler ve kareler
source: content/S16-euclidean-geometry/05-parallelograms/03-pgm-special.md
source_hash: "8ae5f468"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S7, Bölüm 3'teki adları kullanıyoruz. Dikdörtgen, dört dik açısı olan bir dörtgendir. Eşkenar dörtgen, dört kenarı eşit olan bir dörtgendir. Kare, dört dik açısı ve dört eşit kenarı olan bir dörtgendir, bu yüzden hem dikdörtgendir hem de eşkenar dörtgendir. Önce bu şekillerin paralelkenar olduğunu kontrol ederiz, böylece @thm:pgm-properties bunlara uygulanabilir.

::: proposition prop:pgm-special-parallelogram (Dikdörtgenler ve eşkenar dörtgenler paralelkenardır)
Her dikdörtgen ve her eşkenar dörtgen bir paralelkenardır.
:::

::: proof
$ABCD$ bir dikdörtgen olsun. $AB$ ve $DC$ doğrularının ikisi de $AD$ doğrusuna diktir, bu yüzden @cor:pll-corresponding-parallel gereği paraleldirler. Aynı biçimde $AD$ ve $BC$ doğrularının ikisi de $AB$ doğrusuna diktir, bu yüzden paraleldirler.

$ABCD$ dört kenarı da $s$ olan bir eşkenar dörtgen olsun. Önce $B$ ile $D$ noktalarının $AC$ doğrusunun farklı taraflarında olduğunu gösteririz. Aynı tarafta olduklarını varsayın. $ABC$ ve $ADC$ üçgenlerinde $AB = AD$, $BC = DC$ vardır ve $AC$ ortak kenardır, bu yüzden KKK ile eştirler ve $\angle CAB = \angle CAD$ olur. $AB$ ve $AD$ ışınları $AC$ doğrusunun aynı tarafındadır ve $AC$ ışınıyla aynı açıyı yaparlar. @def:prf-axiom-protractor (b) gereği bunlar aynı ışındır. @def:prf-axiom-ruler gereği bu ışın üzerinde $A$'dan uzaklığı $s$ olan tek bir nokta vardır, dolayısıyla $B = D$ olur. Bu yanlıştır, bu yüzden $B$ ve $D$ farklı taraflardadır. Şimdi @thm:pgm-tests (a) ispatı kelimesi kelimesine işler: KKK, $\triangle ABC \cong \triangle CDA$ sonucunu verir ve eşit iç ters açılar $AB \parallel DC$ ile $BC \parallel AD$ sonucunu verir.
:::

Demek ki dikdörtgen ve eşkenar dörtgen, paralelkenarın bütün özelliklerine sahiptir. Her birinin ayrıca köşegenleriyle ilgili, genel bir paralelkenarda bulunmayan bir özelliği vardır ve bu özellik aynı zamanda bir koşuldur.

::: theorem thm:pgm-rectangle-rhombus (Dikdörtgenin, eşkenar dörtgenin ve karenin köşegenleri)
$ABCD$ bir paralelkenar olsun.

(a) $ABCD$ ancak ve ancak köşegenleri eşitse dikdörtgendir: $AC = BD$.

(b) $ABCD$ ancak ve ancak köşegenleri birbirine dikse eşkenar dörtgendir: $AC \perp BD$.

(c) $ABCD$ ancak ve ancak $AC$ köşegeni $\angle A$ açısının açıortayı ise eşkenar dörtgendir.

(d) $ABCD$ ancak ve ancak köşegenleri eşit ve birbirine dikse karedir.
:::

@fig:pgm-family üç durumu gösteriyor.

::: figure fig:pgm-family {fig=s16-pgm-family width=0.87}
\(a) Dikdörtgenin köşegenleri eşittir; (b) eşkenar dörtgenin köşegenleri birbirine diktir ve her biri iki açıyı iki eş açıya ayırır; (c) karenin köşegenleri eşit ve birbirine diktir.
:::

::: proof
Her maddede ispatın ilk yarısı özelliği, ikinci yarısı koşulu gösterir.

(a) $ABCD$ bir dikdörtgen olsun. $DAB$ ve $CBA$ üçgenlerinde @thm:pgm-properties gereği $DA = CB$ vardır, dik açılar $\angle DAB = \angle CBA$ eşittir ve $AB$ ortak kenardır. KAK ile eştirler, bu yüzden $DB = CA$ olur. Şimdi $ABCD$, $AC = BD$ olan bir paralelkenar olsun. $DAB$ ve $CBA$ üçgenlerinde $DA = CB$, $AB = BA$ ve $DB = CA$ vardır, bu yüzden KKK ile eştirler ve $\angle DAB = \angle CBA$ olur. Bunlar $AD$ ve $BC$ paralel doğrularının karşı durumlu açılarıdır, bu yüzden @thm:pll-parallel-alternate gereği toplamları $180^\circ$ eder. Dolayısıyla her biri $90^\circ$'dir. Karşılıklı açılar eşittir, bu yüzden $\angle C = \angle A = 90^\circ$ ve $\angle D = \angle B = 90^\circ$ olur ve $ABCD$ bir dikdörtgendir.

(b) Köşegenler $O$ noktasında kesişsin. @thm:pgm-properties gereği $O$ her birinin orta noktasıdır. $ABCD$ bir eşkenar dörtgen olsun. O zaman $BA = BC$ ve $O$, $AC$'nin orta noktasıdır. @cor:cgr-isosceles-half gereği $BO$ doğru parçası $AC$'ye diktir. Yani $BD \perp AC$. Şimdi $ABCD$, $AC \perp BD$ olan bir paralelkenar olsun. $AOB$ ve $COB$ üçgenlerinde $AO = CO$ vardır, $O$'daki açılar diktir ve $OB$ ortak kenardır. KAK ile $AB = CB$ olur. Karşılıklı kenarlar da eşittir, bu yüzden dört kenarın hepsi eşittir.

(c) $ABCD$ bir eşkenar dörtgen olsun. KKK ile $\triangle ABC \cong \triangle ADC$ olur, bu yüzden $\angle BAC = \angle DAC$ ve $AC$, $\angle A$ açısını iki eş açıya ayırır. Şimdi $ABCD$, $\angle BAC = \angle DAC$ olan bir paralelkenar olsun. Paralel doğruların iç ters açıları $\angle DAC = \angle BCA$ ve $\angle BAC = \angle DCA$ sonucunu verir. Yani $\angle BCA = \angle DAC = \angle BAC = \angle DCA$ olur. $ABC$ ve $ADC$ üçgenlerinde $\angle BAC = \angle DAC$, ortak kenar $AC$ ve $\angle BCA = \angle DCA$ vardır. AKA ile eştirler, bu yüzden $AB = AD$ olur. Karşılıklı kenarlar eşit olduğundan dört kenarın hepsi eşittir.

(d) Kare hem dikdörtgendir hem de eşkenar dörtgendir, bu yüzden köşegenleri (a) gereği eşit, (b) gereği birbirine diktir. Bir paralelkenarın köşegenleri eşit ve birbirine dikse, (a) gereği dikdörtgen, (b) gereği eşkenar dörtgendir, yani karedir.
:::

::: example ex:pgm-carpenter
Bir marangoz bir kapı için çerçeve yapıyor. İki uzun kenarı aynı uzunlukta, iki kısa kenarı da aynı uzunlukta keser ve bunları birleştirir. Çerçeve dışbükeydir, bu yüzden @thm:pgm-tests (a) gereği bir paralelkenardır. Sonra iki köşegeni bir şerit metreyle ölçer. Eşitlerse çerçeve @thm:pgm-rectangle-rhombus (a) gereği bir dikdörtgendir ve köşeleri diktir. Tek bir ölçüm dört köşeyi birden kontrol eder. İlk adım önemlidir: teorem paralelkenarlar hakkındadır ve sonraki “Dikkat” kutusu, köşegenleri eşit olduğu hâlde dikdörtgen olmayan bir çerçeve gösterir.
:::

## Yanlış karşıtlar

S7'deki gibi yamuk, en az bir çift kenarı paralel olan bir dörtgendir. $ABCD$, $AB \parallel DC$ olan bir yamuk olsun. $AB$'nin uçlarındaki açıları eşitse, yani $\angle A = \angle B$ ise, buna **ikizkenar yamuk** denir. Her dikdörtgen bir ikizkenar yamuktur. @exr:pgm-isosceles-trapezoid alıştırmasında bir ikizkenar yamukta $AD = BC$ ve $AC = BD$ olduğunu ispatlayacaksınız.

::: pitfall pit:pgm-false-converses (Koşul gibi görünen yanlış ifadeler)
Aşağıdaki her ifade bir koşul gibi görünür ve her biri yanlıştır. @fig:pgm-false her birine bir karşı örnek verir.

1. “Köşegenleri eşit olan bir dörtgen dikdörtgendir.” Dikdörtgen olmayan bir ikizkenar yamuğun köşegenleri eşittir.
2. “Bir çift kenarı paralel, öbür çift kenarı eşit olan bir dörtgen paralelkenardır.” Aynı ikizkenar yamukta $AB \parallel DC$ ve $AD = BC$ vardır.
3. “Köşegenleri birbirine dik olan bir dörtgen eşkenar dörtgendir.” Kenarları 2, 2, 4 ve 4 olan bir deltoidin köşegenleri birbirine diktir.
4. “Bir köşegeni iki açıyı iki eş açıya ayıran bir dörtgen eşkenar dörtgendir.” Aynı deltoitte, eşit kenarlar arasındaki köşelerden geçen köşegen, iki uçtaki açıları da ikiye böler.

@thm:pgm-rectangle-rhombus içindeki doğru koşullar bir paralelkenarla başlar. Birini kullanmadan önce dörtgenin paralelkenar olduğunu ispatlayın.
:::

::: figure fig:pgm-false {fig=s16-pgm-false width=0.75}
Karşı örnekler. (a) Bir ikizkenar yamuk: $AB \parallel DC$, $AD = BC$ ve $AC = BD$ vardır ama ne paralelkenar ne de dikdörtgendir. (b) Bir deltoit: köşegenleri birbirine diktir ve $KM$, $K$ ile $M$'deki açıları iki eş açıya ayırır ama eşkenar dörtgen değildir.
:::

İfade 2, @thm:pgm-tests (d) koşuluna çok yakındır ama aynı değildir. Orada eşit kenarlar paralel kenarlardır. Eşit olan çift ile paralel olan çift farklı çiftlerse dörtgen bir paralelkenar ya da bir ikizkenar yamuk olabilir.

::: check chk:pgm-special
1. Bir paralelkenarın köşegenlerinin uzunlukları 7 ve 7'dir. Bu nasıl bir paralelkenardır?
2. Bir dörtgenin köşegenleri birbirine diktir ve birbirini ortalar. Bu nasıl bir dörtgendir ve hangi sonuçlar bunu gösterir?
3. Bir dörtgenin dört açısı da diktir ve iki komşu kenarı eşittir. Kare midir?
:::
