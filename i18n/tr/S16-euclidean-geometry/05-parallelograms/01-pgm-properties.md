---
title: Paralelkenarın özellikleri
source: content/S16-euclidean-geometry/05-parallelograms/01-pgm-properties.md
source_hash: "280ac9ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$ABCD$ dörtgeninin dört köşesi $A$, $B$, $C$ ve $D$'dir. Bu köşelerden hiçbir üçü bir doğru üzerinde değildir. Dört kenarı da $AB$, $BC$, $CD$ ve $DA$'dır. Harflerin sırası önemlidir: $A$ ve $C$ karşılıklı köşelerdir, $AB$ ve $CD$ kenarları da karşılıklı kenarlardır. $AC$ ve $BD$ doğru parçaları dörtgenin köşegenleridir. S7, Bölüm 3'te olduğu gibi paralelkenar, iki çift kenarı paralel olan dörtgendir. Yani $AB \parallel DC$ ve $AD \parallel BC$ olduğunda $ABCD$ bir paralelkenardır. Burada iki doğru parçasının üzerinden geçtiği doğrular paralelse, bu doğru parçalarına paralel deriz.

S7, paralelkenarların kenarlarını ve açılarını ölçtü ve karşılıklı kenarların eşit, karşılıklı açıların da eşit olduğunu buldu. Bir gerekçe de verdi: paralelkenarı bir köşegen boyunca kesin ve bir yarısını döndürerek diğerinin üzerine oturtun. Bu kısımda bu özellikleri aksiyomlardan ispatlayacağız. Köşegenlerle ilgili bir özelliği de ispatlayacağız.

## Köşegenler kesişir

Paralelkenarın her çiziminde iki köşegen kesişir. İspat buna ihtiyaç duyar, çünkü $B$ ve $D$ köşelerinin $AC$ doğrusunun farklı taraflarında olması gerekir. Ancak o zaman @fig:pgm-properties içindeki $A$ ve $C$ açıları bir iç ters açı çifti olur. Bunu her dışbükey dörtgen için ispatlıyoruz. @def:pll-convex tanımını hatırlayın: bir çokgenin her kenarı için diğer bütün köşeler o kenardan geçen doğrunun aynı tarafında kalıyorsa, çokgen dışbükeydir. Bu köşelerin hiçbiri o doğru üzerinde değildir.

::: lemma lem:pgm-convex (Paralelkenar dışbükeydir)
Her paralelkenar dışbükey bir çokgendir.
:::

::: proof
$ABCD$ bir paralelkenar olsun. $AB$ kenarını alın. $DC$ doğrusu $AB$ doğrusuna paraleldir, bu yüzden $CD$ doğru parçası $AB$ doğrusunu kesmez. Aksiyom 3 (b) gereği (@def:prf-axiom-plane) $C$ ve $D$, $AB$ doğrusunun aynı tarafındadır. Her kenar karşısındaki kenara paralel olduğu için aynı gerekçe diğer üç kenar için de geçerlidir.
:::

::: lemma lem:pgm-diagonals (Dışbükey bir dörtgenin köşegenleri kesişir)
$ABCD$ dışbükey bir dörtgen olsun. O zaman $B$ ve $D$, $AC$ doğrusunun farklı taraflarındadır ve $A$ ile $C$, $BD$ doğrusunun farklı taraflarındadır. Böylece $AC$ ve $BD$ köşegenleri, $A$ ile $C$ arasında ve $B$ ile $D$ arasında olan bir $O$ noktasında kesişir.
:::

::: proof
Önce $D$, $AC$ doğrusu üzerinde değildir. Üzerinde olsaydı $A$ da $CD$ doğrusu üzerinde olurdu, oysa dışbükeylik $A$'yı $CD$ doğrusunun bir tarafına koyar. Aynı biçimde $B$ de $AC$ doğrusu üzerinde değildir.

$B$ ve $D$ köşelerinin $AC$ doğrusunun aynı tarafında olduğunu varsayın. Dışbükeylik gereği $B$, $AD$ doğrusunun $C$'nin bulunduğu tarafındadır. Yani $B$, $\angle CAD$ açısının iç bölgesindedir (@def:prf-angle). Yine dışbükeylik gereği $C$, $AB$ doğrusunun $D$'nin bulunduğu tarafındadır ve $AD$ doğrusunun $B$'nin bulunduğu tarafındadır. Yani $C$, $\angle BAD$ açısının iç bölgesindedir. Açıların toplanması, @def:prf-axiom-protractor (c), şimdi iki denklem verir:
$$ \angle CAD = \angle CAB + \angle BAD, \qquad \angle BAD = \angle BAC + \angle CAD. $$
Bunları toplayın ve $\angle CAD + \angle BAD$ terimlerini sadeleştirin. Sonuç $0 = 2 \angle BAC$ olur. Ama bir açının ölçüsü $0$'dan büyüktür. Bu bir çelişkidir, dolayısıyla $B$ ve $D$, $AC$ doğrusunun farklı taraflarındadır. Aynı gerekçe, harfler kaydırılarak $BCDA$ dörtgeni için uygulanırsa $A$ ve $C$'nin $BD$ doğrusunun farklı taraflarında olduğunu gösterir.

Aksiyom 3 (b) gereği $BD$ doğru parçası $AC$ doğrusunu bir $O$ noktasında, $AC$ doğru parçası da $BD$ doğrusunu bir $O'$ noktasında keser. $AC$ ve $BD$ doğruları farklıdır, bu yüzden @thm:prf-lines-meet-once gereği tek bir noktada kesişirler. $O$ ve $O'$ ikisi de iki doğrunun üzerindedir, dolayısıyla $O = O'$ olur. Bu nokta iki köşegenin de üzerindedir. Hiçbir köşe öbür köşegenin doğrusu üzerinde olmadığından bu nokta bir köşe değildir.
:::

Bu lemma, @fig:pgm-diagonals (b) içindeki gibi içbükey bir dörtgen için yanlıştır. Orada $AC$ köşegeni dörtgenin dışında kalır ve $B$ ile $D$, $AC$ doğrusunun aynı tarafındadır. İspatta başarısız olan adımlar “$B$, $\angle CAD$ açısının iç bölgesindedir” ve “$C$, $\angle BAD$ açısının iç bölgesindedir” adımlarıdır: ikisi de dışbükeylikten yararlanmıştı. Burada bunların yerine $D$, $\angle BAC$ açısının iç bölgesindedir.

::: figure fig:pgm-diagonals {fig=s16-pgm-diagonals width=0.68}
(a) Dışbükey bir dörtgende köşegenler, ikisinin de içinde kalan bir $O$ noktasında kesişir. (b) $D$ köşesi içbükey olan bir dörtgende $BD$ köşegeni içeride, $AC$ köşegeni (kesikli) ise dışarıda kalır. $AC$ ile $BD$ doğru parçaları kesişmez.
:::

## Üç özellik

::: theorem thm:pgm-properties (Paralelkenarın özellikleri)
$ABCD$, köşegenleri $O$ noktasında kesişen bir paralelkenar olsun. O zaman:

(a) karşılıklı kenarlar eşittir: $AB = CD$ ve $BC = DA$;

(b) karşılıklı açılar eşittir: $\angle A = \angle C$ ve $\angle B = \angle D$;

(c) köşegenler birbirini ortalar: $AO = OC$ ve $BO = OD$.
:::

::: figure fig:pgm-properties {fig=s16-pgm-properties width=0.83}
(a) $AC$ köşegeni paralelkenarı iki üçgene ayırır ve $A$ ile $C$ köşelerindeki iç ters açılar ikişer ikişer eşittir. (b) $AOB$ ve $COD$ üçgenleri köşegenlerin yarılarını verir.
:::

::: proof
@lem:pgm-convex ve @lem:pgm-diagonals gereği $B$ ve $D$, $AC$ doğrusunun farklı taraflarındadır; $A$ ve $C$ de $BD$ doğrusunun farklı taraflarındadır. @fig:pgm-properties (a) içindeki resme bakın.

| İfade | Gerekçe |
| --- | --- |
| 1. $\angle BAC = \angle DCA$ | $AB$ ve $DC$ paralel doğrularının $AC$ kesenine göre iç ters açıları, @thm:pll-parallel-alternate |
| 2. $\angle BCA = \angle DAC$ | $BC$ ve $AD$ paralel doğrularının $AC$ kesenine göre iç ters açıları, @thm:pll-parallel-alternate |
| 3. $AC = CA$ | aynı doğru parçası |
| 4. $\triangle ABC \cong \triangle CDA$ | AKA, @thm:cgr-asa, 1, 3 ve 2 ile |
| 5. $AB = CD$, $BC = DA$ ve $\angle B = \angle D$ | 4'ün karşılıklı elemanları |
| 6. $\angle A = \angle BAC + \angle CAD$ ve $\angle C = \angle DCA + \angle ACB$ | dışbükeylik gereği $C$, $\angle BAD$ açısının içindedir ve $A$, $\angle BCD$ açısının içindedir; açıların toplanması, @def:prf-axiom-protractor |
| 7. $\angle A = \angle C$ | 6, 1 ve 2 ile |

Bu, (a) ve (b) özelliklerini ispatlar. (c) için @fig:pgm-properties (b) içindeki resme bakın.

| İfade | Gerekçe |
| --- | --- |
| 8. $\angle OAB = \angle OCD$ | 1'deki açılarla aynıdır, çünkü $O$ hem $AC$ ışını hem de $CA$ ışını üzerindedir |
| 9. $\angle OBA = \angle ODC$ | $AB$ ve $DC$ paralel doğrularının $BD$ kesenine göre iç ters açıları, @thm:pll-parallel-alternate |
| 10. $\triangle OAB \cong \triangle OCD$ | AKA, 8, 5'ten $AB = CD$ ve 9 ile |
| 11. $AO = CO$ ve $BO = DO$ | 10'un karşılıklı elemanları |
:::

9\. satırdaki açılar iç ters açılardır, çünkü $A$ ve $C$, $BD$ doğrusunun farklı taraflarındadır. @lem:pgm-diagonals lemmasının ikinci yarısı burada kullanılır.

İki paralel doğrunun karşı durumlu açılarının toplamı $180^\circ$'dir (@thm:pll-parallel-alternate). $AB$ kenarı, $AD$ ve $BC$ paralel doğrularının kesenidir ve $C$ ile $D$ onun aynı tarafındadır. Yani $\angle A + \angle B = 180^\circ$ olur. Aynı biçimde bir paralelkenarın her komşu açı çiftinin toplamı $180^\circ$'dir. Böylece bir açı dördünü de belirler.

::: example ex:pgm-numbers
$PQRS$ paralelkenarında $\angle P = 58^\circ$, $PQ = 9$, $QR = 5$ ve köşegenler $O$ noktasında kesişiyor, $PO = 6$ ve $QO = 4$. O zaman $\angle R = 58^\circ$ ve $\angle Q = \angle S = 180^\circ - 58^\circ = 122^\circ$ olur. Kenarlar $RS = 9$ ve $SP = 5$'tir. Köşegenler $PR = 2 \cdot 6 = 12$ ve $QS = 2 \cdot 4 = 8$'dir. Köşegenler eşit değildir ve birbirinin yarısı da değildir. Teoremde bunların öyle olduğunu söyleyen hiçbir şey yoktur.
:::

## Paralel doğrular arasındaki uzaklık değişmez

\(a) özelliğinin iki paralel doğru için kullanışlı bir biçimi vardır.

::: corollary cor:pgm-parallel-segments (Paralel doğrular arasındaki paralel doğru parçaları)
$\ell$ ve $m$ paralel doğrular olsun. İki paralel doğru $\ell$'yi $A$ ve $B$ noktalarında, $m$'yi $D$ ve $C$ noktalarında kesiyorsa $AD = BC$ olur. Özellikle, bir ucu $\ell$ üzerinde, öbür ucu $m$ üzerinde olan ve $\ell$'ye dik olan bütün doğru parçalarının uzunluğu aynıdır.
:::

::: proof
$ABCD$ dörtgeninde $AB \parallel DC$ (bu kenarlar $\ell$ ve $m$ üzerindedir) ve $AD \parallel BC$ olur. Yani bu bir paralelkenardır ve @thm:pgm-properties (a) özelliği $AD = BC$ verir. $\ell$'ye dik olan iki doğru @cor:pll-corresponding-parallel gereği paraleldir, bu yüzden ikinci cümle birincinin özel bir hâlidir.
:::

Böylece $\ell$ ile $m$ arasındaki dik doğru parçasının uzunluğu, onu nereye çizdiğimize bağlı değildir. Buna paralel doğrular arasındaki uzaklık deriz. Raylar, yazı defterinin çizgileri ve bir cetvelin iki kenarı paralel doğrulardır. Bu sonuç, bir yerde ölçülen aralığın her yerde aynı aralık olduğunu söyler.

::: check chk:pgm-properties
1. $ABCD$ paralelkenarında $\angle B = 107^\circ$. Diğer üç açıyı bulun.
2. Bir paralelkenarın köşegenleri 10 ve 14'tür. Köşegenlerin dört yarısı kaçar birimdir?
3. @thm:pgm-properties ispatında hangi satır Aksiyom 6'yı kullanır?
:::
