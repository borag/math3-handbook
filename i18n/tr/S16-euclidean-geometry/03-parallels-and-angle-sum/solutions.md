---
title: Çözümler
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/solutions.md
source_hash: "5cb1806c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pll-exterior
1. @thm:pll-exterior-inequality uyarınca her komşu olmayan iç açı $70^\circ$'den küçüktür. Aynı köşedeki iç açı ile dış açı komşu bütünler açılardır, bu yüzden $180^\circ - 70^\circ = 110^\circ$ olur.
2. Hayır. İki açının toplamı $185^\circ$ eder ve @cor:pll-two-angles uyarınca bir üçgenin herhangi iki açısının toplamı $180^\circ$'den küçüktür.
3. $CEM$ üçgeni; eşleme $A \leftrightarrow C$, $B \leftrightarrow E$, $M \leftrightarrow M$.
:::

::: answer chk:pll-alternate
1. Evet. @cor:pll-corresponding-parallel gereği eşit yöndeş açılar paralel doğrular verir.
2. $\angle QPR$ açısının $Q$ noktasındaki iç ters eşi, $t$ doğrusunun $R$'nin bulunmadığı tarafındadır. Onu bir açı olarak adlandırmak için $m$ üzerinde o tarafta bir noktaya ihtiyacımız var ve $S$ böyle bir noktadır. $Q$, $R$ ile $S$ arasında olduğundan $QS$ ışını $RQ$ kenarını uzatır, bu yüzden $\angle SQP$, $PQR$ üçgeninin bir dış açısıdır.
3. Çizim gereği $Q$ noktası, $\ell$ doğrusunun $P$'nin bulunmadığı tarafındadır. @def:prf-axiom-plane uyarınca bir doğrunun farklı taraflarındaki iki noktayı birleştiren doğru parçası o doğruyu keser.
:::

::: answer chk:pll-postulate
1. Bir doğrunun dışındaki bir noktadan, verilen doğruya paralel en fazla bir doğru geçer. @cor:pll-parallel-exists en az bir doğru olduğunu söyler ve bunun için yalnızca ilk beş aksiyom yeter. Demek ki tek bir doğru vardır.
2. $73^\circ$'lik açı $\ell$ ile $m$ arasındaysa, $m$ doğrusunda aynı taraftaki karşı durumlu açı @thm:pll-parallel-alternate uyarınca $180^\circ - 73^\circ = 107^\circ$ olur.
3. Kesişirler, çünkü $85^\circ + 92^\circ = 177^\circ < 180^\circ$. @thm:pll-euclid-fifth uyarınca, kesenin bu iki açının bulunduğu tarafında kesişirler.
:::

::: answer chk:pll-angle-sum
1. Üçüncü açı $180^\circ - 38^\circ - 57^\circ = 85^\circ$ olur. Dış açılar, $180^\circ$'den her açının çıkarılmasıyla bulunur: $142^\circ$, $123^\circ$ ve $95^\circ$.
2. @cor:pll-angle-facts (a) uyarınca $90^\circ - 24^\circ = 66^\circ$.
3. @thm:pll-parallel-alternate teoremini kullanan 2. ve 3. adımlar. 1. adım @cor:pll-parallel-exists sonucunu, 4. adım açıölçer aksiyomunu kullanır, bu yüzden Aksiyom 6'ya ihtiyaçları yoktur.
4. Hayır. Birinci neden: iki taban açısı eşittir, dolayısıyla ikisi de $90^\circ$ olurdu ve @cor:pll-one-obtuse böyle iki açıyı yasaklar. İkinci neden: iç açılar toplamına göre üçüncü açı $180^\circ - 90^\circ - 90^\circ = 0^\circ$ olurdu, oysa bir üçgenin açısı $0^\circ$'den büyüktür. Birinci neden Aksiyom 6'ya ihtiyaç duymaz.
:::

::: answer chk:pll-polygons
1. İç açılar toplamı $6 \cdot 180^\circ = 1080^\circ$ ve düzgün sekizgenin her açısı $1080^\circ / 8 = 135^\circ$'dir.
2. $n$ kenarlı düzgün çokgenin her dış açısı $360^\circ / n$'dir. $25^\circ$ için $n = 360/25 = 14.4$ olması gerekirdi; bu bir doğal sayı değildir, yani hayır. $24^\circ$ için $n = 15$, yani evet.
3. Her $A_1 A_k$ köşegeninin çokgenin $A_1$'deki açısının ve $A_k$'deki açısının içinde kaldığını bilmek için kullanırız. O zaman açıların toplanması gereği üçgenlerin açılarının toplamı tam olarak çokgenin açılarının toplamına eşit olur.
:::

::: answer chk:pll-aas
1. Evet, AAK ile. $AB$ kenarı $C$ açısının karşısındadır, $DE$ de karşılık gelen $F$ açısının karşısındadır. Eşleme $A \leftrightarrow D$, $B \leftrightarrow E$, $C \leftrightarrow F$'dir.
2. Hayır. $A$'daki açı $30^\circ$ olduğundan $B$'den $AC$ doğrusuna uzaklık, $AB$'nin yarısı olan $3.5$'tir. Yarıçap 5'tir; bu, $3.5$'ten büyük ve $AB = 7$'den küçüktür. Bu yüzden $B$ merkezli, yarıçapı 5 olan çember, @fig:pll-ssa içindeki gibi $A$'dan çıkan ışını iki kez keser. $AC \approx 9.6$ ve $AC \approx 2.5$ olan iki üçgen vardır.
3. Büyütme bütün açıları korur ve uzunlukları değiştirir. Örneğin birinin kenarı 1, ötekinin kenarı 2 olan iki eşkenar üçgenin bütün açıları $60^\circ$'dir, ama bu üçgenler eş değildir.
:::

## Alıştırmalar

::: solution exr:pll-eight-angles
$72^\circ$'lik açının bulunduğu kesişme noktasında ters açı $72^\circ$'dir (@thm:prf-vertical-angles), öbür iki açı da $180^\circ - 72^\circ = 108^\circ$'dir (komşu bütünler açılar, @eq:pll-linear-pair). Doğrular paralel olduğundan, öbür kesişme noktasındaki her açı @thm:pll-parallel-alternate uyarınca ilk kesişme noktasındaki yöndeşine eşittir. Böylece yedi açının üçü $72^\circ$, dördü $108^\circ$'dir.
:::

::: solution exr:pll-exterior-numbers
@cor:pll-exterior-angle uyarınca diğer komşu olmayan iç açı $125^\circ - 50^\circ = 75^\circ$'dir. Dış açının köşesindeki iç açı $180^\circ - 125^\circ = 55^\circ$'dir. Kontrol edin: $50^\circ + 75^\circ + 55^\circ = 180^\circ$.
:::

::: solution exr:pll-ratio-angles
Açılar $x$, $2x$ ve $3x$ olsun. O zaman $6x = 180^\circ$, yani $x = 30^\circ$ ve açılar $30^\circ$, $60^\circ$ ve $90^\circ$'dir. Bu bir dik üçgendir.
:::

::: solution exr:pll-polygon-numbers
(a) $(10 - 2) \cdot 180^\circ = 1440^\circ$.

(b) $1440^\circ / 10 = 144^\circ$.

(c) @cor:pll-exterior-sum uyarınca dış açıların toplamı $360^\circ$'dir, yani $360 / 24 = 15$ kenar vardır.
:::

::: solution exr:pll-which-parallel
(a) Evet, çünkü $100^\circ + 80^\circ = 180^\circ$; @cor:pll-corresponding-parallel bunu verir.

(b) Hayır, paralel değildirler. Paralel olsalardı iç ters açılar @thm:pll-parallel-alternate uyarınca eşit olurdu.

(c) Evet; @cor:pll-corresponding-parallel gereği eşit yöndeş açılar paralel doğrular verir.
:::

::: solution exr:pll-isosceles-apex
@thm:cgr-base-angles uyarınca iki taban açısı da $34^\circ$'dir. Eşit kenarlar arasındaki açı $180^\circ - 2 \cdot 34^\circ = 112^\circ$'dir. O köşedeki dış açı $180^\circ - 112^\circ = 68^\circ$'dir; bu, @cor:pll-exterior-angle sonucunun söylediği gibi $34^\circ + 34^\circ$'ye de eşittir.
:::

::: solution exr:pll-zigzag
$k$, $X$'ten geçen ve $U$'dan geçen doğruya paralel olan doğru olsun (@cor:pll-parallel-exists). @cor:pll-transitive uyarınca $k$, $V$'den geçen doğruya da paraleldir. $Y$, $k$ üzerinde, $X$'in $U$ ve $V$ noktalarının bulunduğu tarafında bir nokta olsun. $k$ doğrusu iki paralelin arasında kalır, bu yüzden $U$ ve $V$, $k$'nin farklı taraflarındadır ve $XY$ ışını $\angle UXV$ açısının içinde kalır.

| İfade | Gerekçe |
| --- | --- |
| 1. $\angle UXY = a$ | iki paralelin $UX$ kesenine göre iç ters açıları, @thm:pll-parallel-alternate |
| 2. $\angle YXV = b$ | $VX$ kesenine göre iç ters açılar, @thm:pll-parallel-alternate |
| 3. $x = \angle UXY + \angle YXV$ | $Y$, $\angle UXV$ açısının içindedir; açıların toplanması |
| 4. $x = a + b$ | 1, 2 ve 3 |
:::

::: solution exr:pll-co-interior-columns
$t$ keseni, paralel doğrulardan $\ell$'yi $P$'de, $m$'yi $Q$'da kessin. $\alpha$, $P$'de doğrular arasındaki bir açı olsun, $\beta$ da onun $Q$'daki karşı durumlu açısı olsun. $\gamma$, $Q$'da doğrular arasındaki öbür açı olsun.

| İfade | Gerekçe |
| --- | --- |
| 1. $\ell$ ve $m$ paraleldir | verilen |
| 2. $\gamma = \alpha$ | $\alpha$ ve $\gamma$ iç ters açılardır; 1 ve @thm:pll-parallel-alternate |
| 3. $\beta + \gamma = 180^\circ$ | $\beta$ ve $\gamma$ komşu bütünler açılardır, @eq:pll-linear-pair |
| 4. $\alpha + \beta = 180^\circ$ | 2 ve 3 |
:::

::: solution exr:pll-isosceles-parallel
$F$, $AB$'nin zıt ışını üzerinde bir nokta olsun; böylece $\angle CAF$, $A$'daki dış açı olur. $E$, $\ell$ üzerinde ve $AC$ doğrusunun $B$'nin bulunmadığı tarafında bir nokta olsun. O zaman $AE$ ışını $\angle CAF$ açısının içinde kalır.

| İfade | Gerekçe |
| --- | --- |
| 1. $\angle EAC = \angle ACB$ | $AC$ kesenine göre iç ters açılar, @thm:pll-parallel-alternate |
| 2. $\angle FAE = \angle ABC$ | $BF$ kesenine göre yöndeş açılar, @thm:pll-parallel-alternate |
| 3. $\angle ABC = \angle ACB$ | $AB = AC$ ve @thm:cgr-base-angles |
| 4. $\angle FAE = \angle EAC$ | 1, 2 ve 3 |

Demek ki $\ell$, $A$'daki dış açıyı iki eş açıya ayırır.
:::

::: solution exr:pll-median-right
| İfade | Gerekçe |
| --- | --- |
| 1. $MA = MB = MC$ | verilen ve $M$, $BC$'nin orta noktasıdır |
| 2. $\angle MAB = \angle B$ | 1, $MAB$ üçgeni ve @thm:cgr-base-angles |
| 3. $\angle MAC = \angle C$ | 1, $MAC$ üçgeni ve @thm:cgr-base-angles |
| 4. $\angle BAC = \angle MAB + \angle MAC$ | $M$, $B$ ile $C$ arasındadır, bu yüzden $\angle BAC$ açısının içindedir; açıların toplanması |
| 5. $\angle BAC = \angle B + \angle C$ | 2, 3 ve 4 |
| 6. $\angle B + \angle C + \angle BAC = 180^\circ$ | @thm:pll-angle-sum |
| 7. $2\angle BAC = 180^\circ$, yani $\angle BAC = 90^\circ$ | 5 ve 6 |
:::

::: solution exr:pll-quadrilateral-sum
| İfade | Gerekçe |
| --- | --- |
| 1. $C$, $\angle DAB$ açısının içindedir ve $A$, $\angle BCD$ açısının içindedir | $ABCD$ dışbükeydir; @def:pll-convex sonrasındaki özellik |
| 2. $\angle DAB = \angle DAC + \angle CAB$ | 1 ve açıların toplanması |
| 3. $\angle BCD = \angle BCA + \angle ACD$ | 1 ve açıların toplanması |
| 4. $\angle CAB + \angle B + \angle BCA = 180^\circ$ | $ABC$ üçgeni, @thm:pll-angle-sum |
| 5. $\angle DAC + \angle ACD + \angle D = 180^\circ$ | $ACD$ üçgeni, @thm:pll-angle-sum |
| 6. $\angle DAB + \angle B + \angle BCD + \angle D = 360^\circ$ | 4 ve 5'i toplayın, sonra 2 ve 3'ü kullanın |

Dışbükeylik 1. adımda kullanılır. Dörtgen dışbükey olmazsa $AC$ köşegeni, @exr:pll-dart alıştırmasındaki gibi dörtgenin dışında kalabilir.
:::

::: solution exr:pll-find-error
İspat @thm:pll-polygon-sum teoremini kullanır, bu teoremin ispatı da @thm:pll-angle-sum teoremini kullanır. Böylece “ispat”, ispatlaması gerekeni varsayar; @pit:pll-circular içindeki gibi kısır döngüdür. Daha küçük bir eksik de var: $ABDC$ dörtgeninin dışbükey olduğunu göstermez, oysa @thm:pll-polygon-sum bunu ister.
:::

::: solution exr:pll-aas-use
$ABD$ ve $ACD$ üçgenlerini karşılaştırın. Bunlarda $\angle ABD = \angle ACD$ (verilen), $\angle ADB = \angle ADC = 90^\circ$ ve ortak $AD$ kenarı vardır. Her iki üçgende de $AD$ kenarı, $B$ ya da $C$'deki açının karşısındadır. AAK kuralı (@thm:pll-aas) gereği, $B \leftrightarrow C$, $D \leftrightarrow D$, $A \leftrightarrow A$ eşlemesiyle üçgenler eştir, dolayısıyla $BD = CD$. AKA doğrudan uygulanamaz, çünkü bilinen $AD$ kenarı bilinen iki açının arasında değildir.
:::

::: solution exr:pll-ssa-numbers
$B$ merkezli, yarıçapı 4 cm olan çember, $A$'daki açının ikinci kenarını iki kez keser. İki üçgende $AC \approx 6.2$ cm ve $AC \approx 1.4$ cm olur. $BC = 6$ cm iken $A$ noktası, $B$ merkezli 6 cm yarıçaplı çemberin içindedir, çünkü $AB = 5 < 6$. $A$'dan çıkan ışının $C$ ve $C'$ noktaları için $BC = BC' = 6$ olsun ve $C$, $A$ ile $C'$ arasında olsun. $BCC'$ üçgeni ikizkenardır, bu yüzden @cor:pll-one-obtuse uyarınca $\angle BCC'$ dardır. O zaman onunla komşu bütünler olan $\angle BCA$ geniştir. Bölüm 4, bir üçgenin büyük açısının karşısındaki kenarın daha uzun olduğunu ispatlar, bu yüzden $ABC$ üçgeninde $AB > BC$ yani $5 > 6$ çıkar. Bu yanlıştır, dolayısıyla yalnızca bir üçgen vardır.
:::

::: solution exr:pll-star
İhtiyacımız olan kesişme noktalarına ad verelim. $P$, $AC$ ile $BE$'nin kesiştiği nokta, $Q$ de $AD$ ile $BE$'nin kesiştiği nokta olsun. O zaman $P$, $A$ ile $C$ arasında, $Q$, $A$ ile $D$ arasındadır ve $P$, $Q$ ikisi de $B$ ile $E$ arasındadır; $P$, $B$'ye daha yakındır.

$PCE$ üçgeninde $C$'deki açı $\angle ACE$ uç açısıdır, $E$'deki açı da $\angle CEB$ uç açısıdır. $\angle APE$ açısı bu üçgenin $P$'deki bir dış açısıdır, bu yüzden @cor:pll-exterior-angle uyarınca $\angle APQ = \angle APE = \angle C + \angle E$. Aynı şekilde $QDB$ üçgeninde $D$ ve $B$'deki açılar oradaki uç açılarıdır ve $\angle AQP = \angle AQB = \angle D + \angle B$. Şimdi $APQ$ üçgeninin iç açıları toplamı $180^\circ$'dir:
$$ \angle A + (\angle C + \angle E) + (\angle D + \angle B) = 180^\circ. $$
:::

::: hint exr:pll-bisectors-angle
$BIC$ üçgeninde $B$ ve $C$'deki açılar $\tfrac12 \angle B$ ve $\tfrac12 \angle C$'dir. İç açılar toplamını iki kez kullanın: bir kez $BIC$ için, bir kez $ABC$ için.
:::

::: hint exr:pll-exterior-bisectors
$B$ ve $C$'deki dış açılar $180^\circ - \angle B$ ve $180^\circ - \angle C$'dir. $BJC$ üçgeninde $B$ ve $C$'deki açılar bunların yarısıdır. O zaman $\angle BJC = 180^\circ - \tfrac12 (360^\circ - \angle B - \angle C) = \tfrac12(\angle B + \angle C)$.
:::

::: hint exr:pll-proclus
İlk yön için, bir $n$ doğrusunun $\ell$'yi $P$'de kestiğini ve $m$'yi kesmediğini varsayın. O zaman $\ell$ ve $n$, $P$'den $m$'ye çizilen iki paraleldir. İkinci yön için $\ell$ ve $\ell'$, $P$'den $m$'ye çizilen iki paralel olsun. O zaman $\ell'$, $\ell$'yi keser ve $\ell$'ye eşit değildir, bu yüzden S, $\ell'$'nin $m$'yi kestiğini söyler.
:::

::: hint exr:pll-dart
$BD$'yi $D$'nin ötesinde bir $E$ noktasına kadar uzatın. $ABD$ ve $CBD$ üçgenlerinde @cor:pll-exterior-angle uyarınca $\angle ADE = \angle DAB + \angle ABD$ ve $\angle EDC = \angle DCB + \angle DBC$. Toplayın ve $\angle ADC = \angle DAB + \angle ABC + \angle BCD$ olduğunu gösterin. Sonra $180^\circ$'den büyük olan $360^\circ - \angle ADC$ açısını ekleyin.
:::

::: hint exr:pll-aas-neutral
$G$, $BA$ ışınında $BG = ED$ olan nokta olsun. $\triangle GBC \cong \triangle DEF$ olduğunu KAK ile gösterin; böylece $\angle BGC = \angle D = \angle A$. $G$, $B$ ile $A$ arasındaysa $\angle BGC$, $AGC$ üçgeninin bir dış açısıdır ve $\angle A$ onun komşu olmayan bir iç açısıdır. $A$, $B$ ile $G$ arasındaysa rolleri değiştirin. Her iki durum da @thm:pll-exterior-inequality ile çelişir.
:::

::: hint exr:pll-saccheri
(a) $\triangle DAB \cong \triangle CBA$ olduğunu KAK ile gösterin; böylece $BD = AC$. Sonra $\triangle ADC \cong \triangle BCD$ olduğunu KKK ile gösterin. (b) $AD$ ve $BC$ doğrularının ikisi de $AB$'ye diktir, bu yüzden @cor:pll-corresponding-parallel uyarınca paraleldirler. $DC$ keseniyle $D$ ve $C$'deki açılar karşı durumludur, dolayısıyla @thm:pll-parallel-alternate uyarınca toplamları $180^\circ$'dir. (a) uyarınca bu açılar eşittir.
:::

::: hint exr:pll-legendre
$M$, $BC$'nin orta noktası olsun ve $E$, $AM$ ışınında $M$'nin ötesinde $ME = AM$ olan nokta olsun. O zaman KAK kuralı gereği $\triangle AMB \cong \triangle EMC$ olur. $AEC$ üçgeninin iç açıları toplamının $ABC$ ile aynı olduğunu ve $A$ ile $E$'deki açılarının toplamının $\angle A$ olduğunu, dolayısıyla birinin en çok $\tfrac12 \angle A$ olduğunu gösterin. En çok $\angle A / 2^n$ olan bir açı elde etmek için bunu $n$ kez yineleyin. Toplam $180^\circ + \varepsilon$ olsaydı, $\angle A / 2^n < \varepsilon$ olacak biçimde bir $n$ seçin. O zaman diğer iki açının toplamı $180^\circ$'den büyük olurdu ve bu @cor:pll-two-angles ile çelişirdi.
:::
