---
title: Dış açı eşitsizliği
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/01-pll-exterior.md
source_hash: "5fe92ebb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda ve sonrakinde yalnızca ilk beş aksiyomu kullanırız. Burada ispatladığımız her şey, paralel doğrularla ilgili hiçbir aksiyom olmadan doğrudur. İlk beş aksiyomun geometrisinin bir adı vardır: *tarafsız geometri*, çünkü paraleller sorusunda hiçbir tarafı tutmaz.

$ABC$ bir üçgen olsun. $BC$ kenarını $C$'nin ötesine, $C$ noktası $B$ ile $D$ arasında kalacak biçimde bir $D$ noktasına kadar uzatın. $\angle ACD$ açısı üçgenin dışındadır ve üçgenin $C$ köşesindeki açısının yanındadır.

::: definition def:pll-exterior-angle (Dış açı ve komşu olmayan iç açılar)
$ABC$ bir üçgen olsun ve $D$, $C$ noktası $B$ ile $D$ arasında kalacak biçimde bir nokta olsun. $\angle ACD$ açısı üçgenin $C$ köşesindeki bir dış açısıdır. Üçgenin diğer iki köşesindeki $\angle A$ ve $\angle B$ açıları, bu dış açının **komşu olmayan iç açı**larıdır.
:::

$\angle ACB$ ve $\angle ACD$ açıları komşu bütünler açılardır, bu yüzden @def:prf-axiom-protractor gereği şunu yazarız:
$$ \angle ACB + \angle ACD = 180^\circ. $$ {#eq:pll-linear-pair}
Her köşede, iki tarafta birer tane olmak üzere iki dış açı vardır ve bunlar ters açılardır. Bu yüzden @thm:prf-vertical-angles gereği eşittirler ve hangisini alacağımız fark etmez.

S12, dış açının komşu olmayan iki iç açının toplamına eşit olduğunu söyler. Bu önerme paralellik aksiyomunu ister ve onu @sec:pll-angle-sum kısmında ispatlarız. Bu aksiyom olmadan da bir eşitsizlik ispatlayabiliriz. Bu eşitsizlik Öklid'e, I. Kitabın 16. önermesine dayanır [@heath1908].

::: theorem thm:pll-exterior-inequality (Dış açı eşitsizliği)
Bir üçgenin bir dış açısı, komşu olmayan iç açılarının her birinden büyüktür.
:::

İspatın fikri @fig:pll-exterior-proof içindedir. $AC$'nin orta noktası $M$'den yararlanarak $A$ köşesindeki açıyı $C$ köşesine kopyalarız ve kopyanın dış açının içine sığdığını görürüz.

::: figure fig:pll-exterior-proof {fig=s16-pll-exterior-proof width=0.6}
Dış açı eşitsizliğinin ispatı. $M$, $AC$'nin orta noktasıdır ve $E$, $BM$ ışını üzerinde $ME = BM$ olan noktadır. $ABM$ ve $CEM$ üçgenleri eştir, bu yüzden taralı iki açı eşittir ve $C$'deki taralı açı, $\angle ACD$ dış açısının bir parçasıdır.
:::

::: proof
$\angle ACD > \angle A$ olduğunu ispatlarız. $M$, $AC$'nin orta noktası olsun. $E$ de $BM$ ışını üzerinde, $M$'nin ötesinde, $ME = BM$ olan nokta olsun. İki nokta da @def:prf-axiom-ruler gereği vardır.

| İfade | Gerekçe |
| --- | --- |
| 1. $AM = CM$ | $M$, $AC$'nin orta noktasıdır |
| 2. $BM = EM$ | $E$'nin seçimi |
| 3. $\angle AMB = \angle CME$ | ters açılar, @thm:prf-vertical-angles |
| 4. $\triangle AMB \cong \triangle CME$ | 1, 3, 2 ve KAK, @def:cgr-axiom-sas |
| 5. $\angle BAM = \angle ECM$ | 4'ün karşılıklı elemanları |
| 6. $E$, $\angle ACD$ açısının içindedir | aşağıya bakın |
| 7. $\angle ACD = \angle ACE + \angle ECD$ | 6 ve açıların toplanması, @def:prf-axiom-protractor |
| 8. $\angle ACD > \angle ACE = \angle A$ | 7 (çünkü $\angle ECD > 0$) ve 5 |

6\. adım bir gerekçe ister, çünkü bir şekil bizi yanıltabilir. $BE$ doğru parçası $AC$ doğrusunu $M$'de keser, bu yüzden $B$ ve $E$, $AC$ doğrusunun farklı taraflarındadır. $BD$ doğru parçası $AC$ doğrusunu $C$'de keser, bu yüzden $B$ ve $D$ de onun farklı taraflarındadır. @def:prf-axiom-plane gereği $E$ ve $D$, $AC$ doğrusunun aynı tarafındadır. Sonra, $AM$ doğru parçası $BC$ doğrusunu kesmez, çünkü $AC$ doğrusu $BC$ doğrusunu yalnızca $C$'de keser ve $C$, $A$ ile $M$ arasında değildir. Bu yüzden $M$, $BC$ doğrusunun $A$ ile aynı tarafındadır. $ME$ doğru parçası da $BC$ doğrusunu kesmez, çünkü $BM$ doğrusu $BC$ doğrusunu yalnızca $B$'de keser ve $B$, $ME$ doğru parçası üzerinde değildir. Bu yüzden $E$, $M$ ile aynı tarafta, yani $A$'nın tarafındadır. $CA$ doğrusunun $D$'nin bulunduğu tarafında ve $CD$ doğrusunun $A$'nın bulunduğu tarafında olan bir nokta, $\angle ACD$ açısının içindedir.

Komşu olmayan diğer açı $\angle B$ için, $F$ noktası $CA$'nın zıt ışını üzerinde olmak üzere $\angle BCF$ dış açısını kullanın. $BC$'nin orta noktasıyla yapılan aynı ispat $\angle BCF > \angle B$ verir. $\angle BCF$ ve $\angle ACD$ açıları ters açılardır, bu yüzden $\angle ACD > \angle B$ de doğrudur.
:::

Eşitsizlikten hemen iki sonuç çıkar.

::: corollary cor:pll-two-angles (Bir üçgenin iki açısı)
Bir üçgenin herhangi iki açısının toplamı $180^\circ$'den küçüktür.
:::

::: proof
$ABC$ üçgeninin $A$ ve $C$ köşelerindeki açıları ve $C$'deki $\angle ACD$ dış açısını alın. @thm:pll-exterior-inequality gereği $\angle A < \angle ACD$. Her iki tarafa $\angle ACB$ ekleyin ve @eq:pll-linear-pair bağıntısını kullanın: $\angle A + \angle ACB < \angle ACD + \angle ACB = 180^\circ$. Üçgenin herhangi iki açısı, bir köşedeki açı ile o köşedeki dış açının komşu olmayan iç açılarından biridir, bu yüzden aynı gerekçe her çift için geçerlidir.
:::

::: corollary cor:pll-one-obtuse (Dar olmayan en çok bir açı)
Bir üçgenin en çok bir dik açısı ya da geniş açısı vardır. Özellikle, bir ikizkenar üçgenin taban açıları dardır.
:::

::: proof
İki açının her biri $90^\circ$ ya da daha büyük olsaydı toplamları en az $180^\circ$ olurdu ve bu @cor:pll-two-angles ile çelişirdi. İkizkenar üçgenin taban açıları @thm:cgr-base-angles gereği eşittir. Dar olmasalardı üçgenin $90^\circ$ ya da daha büyük iki açısı olurdu.
:::

::: example ex:pll-point-on-side
$D$, $ABC$ üçgeninin $BC$ kenarı üzerinde, $B$ ile $C$ arasında bir nokta olsun. $\angle ADC > \angle ABC$ olduğunu ispatlarız. $ABD$ üçgeninde $C$ noktası, $BD$ ışını üzerinde $D$'nin ötesindedir. Bu yüzden $\angle ADC$, $ABD$ üçgeninin $D$'deki bir dış açısıdır ve $\angle ABD = \angle ABC$ onun komşu olmayan iç açılarından biridir. @thm:pll-exterior-inequality gereği $\angle ADC > \angle ABC$.
:::

::: example ex:pll-no-two-perpendiculars
Bir $\ell$ doğrusu üzerinde olmayan bir $P$ noktasından $\ell$'ye dik iki farklı doğru çizilemeyeceğini gösterelim. Böyle iki doğrunun $\ell$'yi $F$ ve $G$ noktalarında kestiğini varsayın. O zaman $PFG$ üçgeninin $F$ ve $G$'de iki dik açısı olur. Bu, @cor:pll-one-obtuse gereği imkânsızdır. Bu sonucu @sec:pll-alternate kısmında yine kullanırız.
:::

::: pitfall pit:pll-inequality-not-sum (Büyük olmak, toplama eşit olmak değildir)
Dış açı eşitsizliği, $\angle ACD$ açısının $\angle A$'dan büyük ve $\angle B$'den büyük olduğunu söyler. $\angle ACD = \angle A + \angle B$ olduğunu söylemez. Bu eşitlik doğrudur ama ispatı Aksiyom 6'yı ister. @sec:pll-angle-sum öncesinde bir ispat yalnızca eşitsizliği kullanabilir.
:::

::: remark rem:pll-sphere (Küre üzerinde eşitsizlik bozulur)
Dünya'nın yüzeyinde “doğrular” büyük çemberler olsun: ekvator ve iki kutuptan geçen çemberler gibi. Bir köşesi Kuzey Kutbu'nda, iki köşesi ekvator üzerinde ve birbirinden çeyrek tur uzakta olan bir üçgen alın. Üç açısının her biri $90^\circ$'dir. Bu yüzden ekvator üzerindeki bir köşedeki dış açı $90^\circ$'dir ve ekvator üzerindeki öbür köşedeki komşu olmayan açıdan büyük değildir. Yukarıdaki ispat bozulur, çünkü iki büyük çember küre üzerinde zıt noktalarda olmak üzere iki kez kesişir ve Aksiyom 1 orada yanlıştır. O zaman ispattaki $E$ noktası yanlış tarafa düşebilir.
:::

::: check chk:pll-exterior
1. Bir üçgenin bir dış açısı $70^\circ$'dir. Komşu olmayan iki iç açı hakkında ne söyleyebilirsiniz? Aynı köşedeki iç açı kaç derecedir?
2. Bir üçgenin açıları $95^\circ$ ve $90^\circ$ olabilir mi? Teoremi söyleyin.
3. @fig:pll-exterior-proof içinde $\triangle ABM$ ile hangi üçgen eştir? Köşelerin eşlemesini yazın.
:::
