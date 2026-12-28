---
title: "Yarım açılar: 15° ve 22.5°"
source: content/S19-trigonometry/02-special-angles/03-spa-half.md
source_hash: "3b5b3785"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$30^\circ$ ve $45^\circ$ açılarının oranlarını biliyoruz. Bu açıların yarısının oranlarını bulabilir miyiz? Bunu bir ikizkenar üçgenle yaparız. Dik üçgenin bir açısını yarısı kadar bir açıya çevirir ve bütün uzunlukları tam olarak korur.

## İkizkenar üçgenle bir açının yarısını elde etmek

::: lemma lem:spa-half (Bir açının yarısı)
$ABC$, dik açısı $C$'de ve dar açısı $A$ olan bir üçgen olsun. $CA$ dik kenarını $A$'nın ötesine, $AD = AB$ olacak biçimde bir $D$ noktasına kadar uzatın. O zaman $\angle ADB = \frac{A}{2}$ olur ve şu eşitlik geçerlidir:
$$ \tan \frac{A}{2} = \frac{BC}{AB + AC} = \frac{\sin A}{1 + \cos A} . $$
:::

::: proof
$ABD$ üçgeninde $AD = AB$ olduğu için $D$ ve $B$ köşelerindeki taban açıları eşittir (@thm:cgr-base-angles). $BAC$ açısı $ABD$ üçgeninin bir dış açısıdır, bu yüzden komşu olmayan iki iç açının toplamına eşittir (@cor:pll-exterior-angle). Yani $A = 2 \angle ADB$ ve $\angle ADB = \frac{A}{2}$ olur.

$DCB$ üçgeninin dik açısı $C$'dedir ve $D$'deki açısı $\frac{A}{2}$'dir. Bu açının karşı kenarı $BC$, komşu kenarı $DC = DA + AC = AB + AC$'dir. Bu, $\tan \frac{A}{2}$ için birinci biçimi verir. Pay ve paydayı $AB$'ye bölün ve $\frac{BC}{AB} = \sin A$ ile $\frac{AC}{AB} = \cos A$ eşitliklerini kullanın. Bu da ikinci biçimi verir.
:::

İkinci biçim, @exr:rtt-half-tangent içindeki kuraldır ve orada onu açıortay teoremiyle ispatlamıştınız. İşte açıortay kullanmayan ikinci bir ispat. @fig:spa-fifteen ile gösterilen çizim $30^\circ$ ve $45^\circ$ açıları içindir.

::: figure fig:spa-fifteen {fig=s19-spa-fifteen width=1}
(a) Açıları $30^\circ$ ve $60^\circ$ olan, $BC = 1$ dik kenarlı ve $AB = 2$ hipotenüslü üçgen. $CA$ dik kenarı $AD = 2$ kadar uzatılmıştır ve $D$'deki açı $15^\circ$'dir. (b) Yarım kareyle aynı çizim: dik kenarlar 1, hipotenüs $\sqrt2$. $D$'deki açı $22.5^\circ$'dir.
:::

## 15° ve 75° açıları

@lem:spa-half lemmasını, @fig:spa-fifteen (a) içindeki gibi eşkenar üçgenin yarısıyla kullanın. O zaman $BC = 1$, $AC = \sqrt3$ ve $AB = AD = 2$ olur, yani $DC = 2 + \sqrt3$. $DCB$ üçgeninin hipotenüsü $DB$, Pisagor bağıntısından gelir:
$$ DB^2 = 1^2 + (2 + \sqrt3)^2 = 1 + 4 + 4\sqrt3 + 3 = 8 + 4\sqrt3 . $$
Bu kökün daha sade bir biçimi vardır. $(\sqrt6 + \sqrt2)^2 = 6 + 2\sqrt{12} + 2 = 8 + 4\sqrt3$ olduğundan ve $\sqrt6 + \sqrt2$ pozitif olduğundan $DB = \sqrt6 + \sqrt2$ bulunur.

::: proposition prop:spa-fifteen (15° ve 75° açılarının oranları)
$$ \sin 15^\circ = \frac{\sqrt6 - \sqrt2}{4}, \qquad \cos 15^\circ = \frac{\sqrt6 + \sqrt2}{4}, \qquad \tan 15^\circ = 2 - \sqrt3 . $$
$75^\circ$ açısının oranları, sinüs ile kosinüsün yer değiştirmesiyle aynı sayılardır ve $\tan 75^\circ = 2 + \sqrt3$'tür.
:::

::: proof
$DCB$ üçgeninde $D$'deki açı $15^\circ$'dir, karşı kenar 1, komşu kenar $2 + \sqrt3$ ve hipotenüs $\sqrt6 + \sqrt2$'dir. Bu yüzden şunlar bulunur:
$$ \tan 15^\circ = \frac{1}{2 + \sqrt3} = \frac{2 - \sqrt3}{(2 + \sqrt3)(2 - \sqrt3)} = \frac{2 - \sqrt3}{4 - 3} = 2 - \sqrt3, $$
ve $\sin 15^\circ = \frac{1}{\sqrt6 + \sqrt2} = \frac{\sqrt6 - \sqrt2}{6 - 2} = \frac{\sqrt6 - \sqrt2}{4}$.

Kosinüs için $\cos^2 15^\circ = 1 - \sin^2 15^\circ = 1 - \frac{8 - 4\sqrt3}{16} = \frac{8 + 4\sqrt3}{16}$ olur ve bu, $\frac{\sqrt6 + \sqrt2}{4}$ sayısının karesidir. Kosinüs pozitif olduğundan $\cos 15^\circ = \frac{\sqrt6 + \sqrt2}{4}$ olur.

$75^\circ$ açısı $15^\circ$ açısının tümleridir, bu yüzden oranlarını @prop:rtt-complement verir. Özellikle $\tan 75^\circ = \frac{1}{2 - \sqrt3} = 2 + \sqrt3$.
:::

Hesap makinesiyle kontrol: $\frac{\sqrt6 - \sqrt2}{4} \approx \frac{2.4495 - 1.4142}{4} \approx 0.2588$ ve $\sin 15^\circ \approx 0.2588$.

::: pitfall pit:spa-roots (Toplamın karekökü, kareköklerin toplamı değildir)
$\sqrt{8 + 4\sqrt3}$ ifadesi $\sqrt8 + \sqrt{4\sqrt3}$ değildir ve $\sqrt{a + b}$ ifadesi $\sqrt a + \sqrt b$ değildir (@prop:surd-sum). $\sqrt{8 + 4\sqrt3} = \sqrt6 + \sqrt2$ gibi bir iddiayı denemek için sağ tarafın karesini alın ve karşılaştırın. İki tarafın da pozitif olması gerekir.
:::

## 22.5° açısı

Yarım kareyle aynı çizim, $45^\circ$ açısının yarısını verir. @fig:spa-fifteen (b) içinde $BC = AC = 1$ ve $AB = AD = \sqrt2$ olduğundan $DC = 1 + \sqrt2$ olur. O zaman şunu buluruz:
$$ \tan 22.5^\circ = \frac{1}{1 + \sqrt2} = \frac{\sqrt2 - 1}{(\sqrt2 + 1)(\sqrt2 - 1)} = \sqrt2 - 1 \approx 0.4142 . $$ {#eq:spa-tan-22}
Hipotenüs $DB = \sqrt{1 + (1 + \sqrt2)^2} = \sqrt{4 + 2\sqrt2}$'dir. Bu kökün daha sade bir biçimi yoktur ve sinüs ile kosinüs, kök içinde kök olarak çıkar:
$$ \sin 22.5^\circ = \frac{\sqrt{2 - \sqrt2}}{2}, \qquad \cos 22.5^\circ = \frac{\sqrt{2 + \sqrt2}}{2} . $$ {#eq:spa-sin-22}
@exr:spa-twenty-two ile bunları ispatlamanız istenir. Bunları $\cos 45^\circ = \frac{\sqrt2}{2}$ ile karşılaştırın: açının bir kez daha yarısını almak, içeriye bir kök daha koyar. Nedenini @exr:spa-half-cos açıklar.

## On iki kenarlı düzgün bir çokgen

::: example ex:spa-dodecagon (Düzgün on iki kenarlı çokgen)
12 kenarlı düzgün bir çokgenin köşeleri, yarıçapı 1 ve merkezi $O$ olan bir çember üzerindedir. Kenarını, çevre uzunluğunu ve alanını bulun.

$O$ noktasını 12 köşeyle birleştirin. Bu, çokgeni 12 ikizkenar üçgene ayırır. Her üçgenin eşit kenarları 1'dir ve $O$'daki açısı $\frac{360^\circ}{12} = 30^\circ$'dir. @exr:rtt-chord uyarınca kenar $2 \sin 15^\circ = \frac{\sqrt6 - \sqrt2}{2} \approx 0.5176$'dır. Çevre uzunluğu $6(\sqrt6 - \sqrt2) \approx 6.212$'dir.

Bir $OPQ$ üçgeninin alanı için $OP$'yi taban alın. $Q$'dan $OP$ doğrusuna inen yükseklik, hipotenüsü $OQ = 1$ olan bir dik üçgende $30^\circ$ açısının karşısındaki dik kenardır, yani $\sin 30^\circ = \frac12$'dir. Bir üçgenin alanı $\frac12 \cdot 1 \cdot \frac12 = \frac14$'dir ve çokgenin alanı $12 \cdot \frac14 = 3$'tür.
:::

Yarıçapı 1 olan çemberin uzunluğu $2\pi \approx 6.283$, alanı $\pi \approx 3.142$'dir. 12 kenarlı çokgen çembere yakındır, bu yüzden çevre uzunluğu ve alanı bu sayılara yakındır. Arşimet, $\pi$ için sınırları bu türden çokgenlerle buldu ve açının tekrar tekrar yarısını alarak 96 kenara kadar çıktı.

::: check chk:spa-half
1. @lem:spa-half lemmasını 3, 4, 5 üçgeniyle kullanarak 3 uzunluğundaki kenarın karşısındaki açının yarısının tanjantını bulun.
2. $\tan 75^\circ$ ve $\tan 15^\circ$ değerlerini bulun ve çarpımlarının 1 olduğunu kontrol edin. Çarpım neden 1 olmak zorundadır?
3. $\sin 15^\circ$, $\sin 30^\circ$'nin yarısı mıdır? Ondalık değerleri karşılaştırın.
:::
