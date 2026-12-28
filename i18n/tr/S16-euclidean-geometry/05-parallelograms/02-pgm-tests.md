---
title: Paralelkenar olma koşulları
source: content/S16-euclidean-geometry/05-parallelograms/02-pgm-tests.md
source_hash: "2d1eab5d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:pgm-properties bir paralelkenardan yola çıkar ve onun özelliklerini ispatlar. Karşıtları ise bu özelliklerden yola çıkar. Bir dörtgenin karşılıklı kenarları eşitse bu dörtgen paralelkenar mıdır? Böyle bir karşıt bir koşul verir: uzunluklarla ya da açılarla ilgili bilgilerden, iki doğru çiftinin paralel olduğunu ispatlamamızı sağlar. @pit:prf-converse-used kutusundan zaten biliyoruz ki bir karşıtın kendi ispatı gerekir.

::: theorem thm:pgm-tests (Paralelkenar olma koşulları)
$ABCD$ dörtgeni aşağıdaki koşullardan birini sağlıyorsa bir paralelkenardır:

(a) $ABCD$ dışbükeydir ve karşılıklı kenarların her iki çifti de eşittir: $AB = CD$ ve $BC = DA$;

(b) $ABCD$ dışbükeydir ve karşılıklı açıların her iki çifti de eşittir: $\angle A = \angle C$ ve $\angle B = \angle D$;

(c) köşegenler birbirini ortalar: $O$ noktasında kesişirler ve $AO = OC$, $BO = OD$ olur;

(d) $ABCD$ dışbükeydir ve karşılıklı kenarların bir çifti eşit ve paraleldir: $AB = CD$ ve $AB \parallel DC$.
:::

@fig:pgm-tests, (c) ve (d) ispatlarının kullandığı üçgenleri gösteriyor.

::: figure fig:pgm-tests {fig=s16-pgm-tests width=0.83}
(a) Teoremin (c) koşulu: köşegenler birbirini ortalar ve $AOB$ ile $COD$ üçgenleri eştir. (b) Teoremin (d) koşulu: bir kenar çifti eşit ve paraleldir ve $AC$ köşegeni iki eş üçgen verir.
:::

::: proof
(c) @fig:pgm-tests (a) içindeki resme bakın. $\angle AOB$ ve $\angle COD$ ters açılardır, bu yüzden @thm:prf-vertical-angles gereği eşittirler. $AO = CO$ ve $BO = DO$ ile birlikte KAK (@def:cgr-axiom-sas) $\triangle AOB \cong \triangle COD$ verir. Böylece $\angle OAB = \angle OCD$ olur, yani $\angle CAB = \angle ACD$. $BD$ doğru parçası $AC$ doğrusunu $O$ noktasında keser, bu yüzden Aksiyom 3 (a) gereği $B$ ve $D$, $AC$ doğrusunun farklı taraflarındadır. Böylece $\angle CAB$ ve $\angle ACD$, $AB$ ve $DC$ doğrularının $AC$ kesenine göre iç ters açılarıdır ve eşittirler. @thm:pll-alternate-parallel gereği $AB \parallel DC$ olur. Aynı yolla $AOD$ ve $COB$ üçgenleri eştir ve $AD \parallel BC$ olur.

(a) @lem:pgm-diagonals gereği $B$ ve $D$, $AC$ doğrusunun farklı taraflarındadır. $AB = CD$, $BC = DA$ ve ortak kenar $AC$ ile KKK (@thm:cgr-sss) $\triangle ABC \cong \triangle CDA$ verir. Böylece $\angle BAC = \angle DCA$ ve $\angle BCA = \angle DAC$ olur. Bunlar iki çift eşit iç ters açıdır, bu yüzden @thm:pll-alternate-parallel gereği $AB \parallel DC$ ve $BC \parallel AD$ olur.

(b) $\angle A = \angle C = \alpha$ ve $\angle B = \angle D = \beta$ olsun. Dışbükey bir dörtgenin iç açılarının toplamı $360^\circ$'dir (@thm:pll-polygon-sum), bu yüzden $2\alpha + 2\beta = 360^\circ$ ve $\alpha + \beta = 180^\circ$ olur. $AB$ doğrusu, $AD$ ile $BC$ doğrularının bir kesenidir ve dışbükeylik gereği $C$ ve $D$, $AB$ doğrusunun aynı tarafındadır. Böylece $\angle A$ ve $\angle B$ toplamı $180^\circ$ olan karşı durumlu açılardır ve @cor:pll-corresponding-parallel gereği $AD \parallel BC$ olur. Aynı yolla $\angle A + \angle D = 180^\circ$ eşitliği $AB \parallel DC$ verir.

(d) @fig:pgm-tests (b) içindeki resme bakın. @lem:pgm-diagonals gereği $B$ ve $D$, $AC$ doğrusunun farklı taraflarındadır, bu yüzden $\angle BAC$ ve $\angle DCA$, paralel $AB$ ve $DC$ doğrularının iç ters açılarıdır. @thm:pll-parallel-alternate gereği bunlar eşittir. $AB = CD$ ve ortak kenar $AC$ ile KAK $\triangle BAC \cong \triangle DCA$ verir. Böylece $\angle BCA = \angle DAC$ olur ve bu iç ters açılar, @thm:pll-alternate-parallel gereği $BC \parallel AD$ verir.
:::

\(c) koşulu dışbükeylik varsayımı istemez, çünkü $O$ kesişme noktası verilmiştir. Diğer üç koşul dörtgenin dışbükey olduğunu varsayar ve sonraki “Dikkat” kutusu (a) için bunun gerekli olduğunu gösterir.

::: pitfall pit:pgm-crossed (Dört çubuk çaprazlanabilir)
İkisi 5, ikisi 3 uzunluğunda dört çubuk alın. Bunları, iki uzun çubuk karşılıklı olacak biçimde @fig:pgm-crossed (a) içindeki gibi bir halka olarak birleştirin. $ABCD$ çerçevesinde $AB = CD$ ve $BC = DA$ olur ve bu çerçeve bir paralelkenardır. Ama aynı dört çubuk @fig:pgm-crossed (b) içindeki çerçeveyi de oluşturur. Burada $AB$ ve $CD$ uzun kenarları çaprazlanır. Bu çerçevenin de karşılıklı kenarları eşittir, yine de $AB$ ve $CD$ paralel değildir, çünkü kesişirler. (a) ispatı ilk adımında bozulur: burada $B$ ve $D$, $AC$ doğrusunun aynı tarafındadır ve eşit açılar iç ters açı değildir. Demek ki “karşılıklı kenarlar eşit” ifadesi yalnızca dışbükey bir dörtgen için, ya da $AC$ köşegeninin farklı taraflarında $B$ ve $D$ bulunan bir dörtgen için bir koşuldur.
:::

::: figure fig:pgm-crossed {fig=s16-pgm-crossed width=0.75}
Aynı dört çubuk: ikisi 5, ikisi 3 uzunluğunda. (a) Bir paralelkenar. (b) $AB = CD$ ve $BC = DA$ olan çaprazlanmış bir çerçeve. $AB$ ve $CD$ kenarları kesişir, bu yüzden bu bir paralelkenar değildir.
:::

Koşullar ve özellikler birlikte şunu söyler: dışbükey bir dörtgen, ancak ve ancak karşılıklı kenarları eşitse paralelkenardır; yine ancak ve ancak karşılıklı açıları eşitse paralelkenardır. Herhangi bir dörtgen, ancak ve ancak köşegenleri birbirini ortalıyorsa paralelkenardır. Bunların her biri paralelkenarın tanımı olarak kullanılabilir ve bazı kitaplar bunlardan birini kullanır.

::: example ex:pgm-same-midpoint
Aynı doğru üzerinde olmayan $AC$ ve $BD$ doğru parçalarının orta noktası aynı $O$ noktasıdır. O zaman (c) koşulu gereği $ABCD$ bir paralelkenardır. Bu, cetvel ve pergelle paralelkenar çizmenin bir yolunu verir: orta noktalarında kesişen iki doğru parçası çizin ve uçlarını birleştirin. Ayrıca $A$, $B$ ve $C$ verildiğinde $ABCD$ paralelkenarının dördüncü köşesi $D$'yi de verir. $AC$'nin orta noktası $O$'yu bulun ve $BO$'yu $O$'nun ötesine kendi uzunluğu kadar uzatın.
:::

::: example ex:pgm-points-on-diagonal
$ABCD$ paralelkenarında $E$ ve $F$ noktaları $AC$ köşegeni üzerindedir ve $AE = CF$ olur. $EBFD$'nin bir paralelkenar olduğunu ispatlarız.

$ABCD$'nin köşegenleri $O$ noktasında kesişir ve @thm:pgm-properties (c) gereği $AO = OC$ ve $BO = OD$ olur. $E$'nin $A$ ile $O$ arasında olduğunu varsayalım. O zaman $F$, $O$ ile $C$ arasındadır ve $OE = AO - AE = CO - CF = OF$ olur. Böylece $EF$ ve $BD$ doğru parçalarının orta noktası aynı $O$ noktasıdır ve (c) koşulu $EBFD$'nin bir paralelkenar olduğunu gösterir. $E$, $O$ ile $C$ arasındaysa $E$ ile $F$'nin yerleri değiştirilerek aynı akıl yürütme geçerlidir.
:::

::: example ex:pgm-lamp
Bir masa lambası başını, dört çubuktan oluşan bir çerçeveyle yatay tutar. Eşit uzunlukta iki çubuk kola sabitlenmiştir ve eşit uzunlukta iki çubuk daha onların uçlarını birleştirir. Eklemler döner, bu yüzden kol hareket ettikçe çerçevenin açıları değişir. Çerçeve dışbükey kalır ve karşılıklı kenarları eşit kalır, bu yüzden (a) koşulu gereği her konumda bir paralelkenardır. Böylece baştaki çubuk, tabandaki çubuğa paralel kalır ve baş eğilmez. Birçok katlanır mekanizma aynı fikri kullanır: çekmeceleri dışarı kayan alet kutuları, bazı araba krikoları ve çizimleri kopyalamak için kullanılan pantograf.
:::

::: check chk:pgm-tests
1. $KLMN$ dörtgeninde köşegenler $X$ noktasında kesişir ve $KX = 4$, $XM = 4$, $LX = 3$ ve $XN = 5$ olur. (c) koşuluna göre $KLMN$ bir paralelkenar mıdır?
2. Dışbükey bir dörtgende $\angle A = \angle C = 75^\circ$ olsun. Bu dörtgen mutlaka paralelkenar mıdır?
3. Hangi koşul dörtgenin dışbükey olduğunu varsaymaz ve neden?
:::
