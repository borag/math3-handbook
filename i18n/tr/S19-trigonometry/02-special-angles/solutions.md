---
title: Çözümler
source: content/S19-trigonometry/02-special-angles/solutions.md
source_hash: "b2e03533"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:spa-values
1. Kısım 1'deki tabloya bakın. Yarım karede iki dik kenar da 1'dir ve hipotenüs $\sqrt2$'dir. Eşkenar üçgenin yarısında dik kenarlar 1 ve $\sqrt3$'tür, hipotenüs 2'dir.
2. $\sin A = \frac{1}{\sqrt2} = \frac{\sqrt2}{2}$, bu yüzden $A = 45^\circ$. $\tan B = \frac{\sqrt3}{3} = \tan 30^\circ$, bu yüzden $B = 30^\circ$.
3. $\cos 30^\circ = \frac{\sqrt3}{2} \approx 0.866$, $\sin 30^\circ = \frac12$'den büyüktür. @prop:rtt-increasing ile: $\cos 30^\circ = \sin 60^\circ$ ve $\sin 60^\circ > \sin 30^\circ$.
:::

::: answer chk:spa-exact
1. $\frac34 + \frac12 - 1 = \frac14$.
2. $\dfrac{2(\sqrt3 + 1)}{(\sqrt3 - 1)(\sqrt3 + 1)} = \dfrac{2(\sqrt3 + 1)}{2} = \sqrt3 + 1$.
3. İki dik kenar da $8 \cdot \frac{\sqrt2}{2} = 4\sqrt2$'dir ve alan $\frac12 (4\sqrt2)^2 = 16$'dır.
4. Sol taraf $\cos 60^\circ = \frac12$'dir. Sağ taraf $\sqrt3 - 1 \approx 0.732$'dir. Birbirinden farklıdırlar, bu yüzden formül yanlıştır.
:::

::: answer chk:spa-half
1. 3'ün karşısındaki $A$ açısı için $\sin A = \frac35$ ve $\cos A = \frac45$'tür. Böylece $\tan \frac{A}{2} = \frac{3/5}{1 + 4/5} = \frac{3}{9} = \frac13$.
2. $(2 + \sqrt3)(2 - \sqrt3) = 4 - 3 = 1$. Çarpımın 1 olması gerekir, çünkü $\tan(90^\circ - A) = \frac{1}{\tan A}$ (@prop:rtt-complement).
3. Hayır. $\sin 15^\circ \approx 0.2588$ ve $\sin 30^\circ$'nin yarısı $0.25$'tir. Birbirine yakındırlar ama eşit değildirler. Sinüs, açıyla orantılı değildir.
:::

::: answer chk:spa-golden
1. Taban açıları eşittir (@thm:cgr-base-angles) ve üç açının toplamı $180^\circ$'dir. Bu yüzden her taban açısı $\frac{180^\circ - 36^\circ}{2} = 72^\circ$'dir.
2. $\cos^2 36^\circ = \frac{(\sqrt5 + 1)^2}{16} = \frac{6 + 2\sqrt5}{16} = \frac{3 + \sqrt5}{8}$. Ayrıca $\frac{1 + \cos 72^\circ}{2} = \frac12 \left(1 + \frac{\sqrt5 - 1}{4}\right) = \frac{3 + \sqrt5}{8}$. İkisi aynıdır.
3. $10 \cdot \frac{1 + \sqrt5}{2} \approx 16.18$ cm, yani yaklaşık 16.2 cm.
:::

## Alıştırmalar

::: solution exr:spa-evaluate
(a) $2 \cdot \frac12 + 1 = 2$. (b) $\frac34 - \frac14 = \frac12$. (c) $\sqrt3 \cdot \frac{\sqrt3}{3} = 1$. (d) $\frac{\sqrt2}{2} \cdot \frac{\sqrt2}{2} = \frac12$.
:::

::: solution exr:spa-find-angle
(a) $\sin A = \frac{\sqrt3}{2}$, bu yüzden $A = 60^\circ$. (b) $A = 45^\circ$. (c) $\cos A = \frac12$, bu yüzden $A = 60^\circ$. (d) $\tan^2 A = \frac13$ ve $\tan A > 0$, bu yüzden $\tan A = \frac{1}{\sqrt3}$ ve $A = 30^\circ$. Her cevap, @cor:rtt-one-angle gereği tek cevaptır.
:::

::: solution exr:spa-sides
(a) Dik kenarlar $12 \sin 30^\circ = 6$ ve $12 \cos 30^\circ = 6\sqrt3$'tür.

(b) Karşı dik kenar $5 \tan 60^\circ = 5\sqrt3$'tür ve hipotenüs $\frac{5}{\cos 60^\circ} = 10$'dur.

(c) Üçgen bir karenin yarısı olduğu için diğer dik kenar da 7'dir. Hipotenüs $7\sqrt2$'dir.
:::

::: solution exr:spa-rationalize
(a) $\frac{1}{\sqrt3} = \frac{\sqrt3}{3}$. (b) $\frac{2}{\sqrt2} = \sqrt2$. (c) $1 - \frac{\sqrt3}{3} = \frac{3 - \sqrt3}{3}$, bu yüzden sayı $\frac{3}{3 - \sqrt3} = \frac{3(3 + \sqrt3)}{9 - 3} = \frac{3 + \sqrt3}{2}$'tür.
:::

::: solution exr:spa-equilateral
Yükseklik üçgeni, hipotenüsü $a$ olan ve tabanda $60^\circ$ açısı bulunan iki dik üçgene böler. Yükseklik $60^\circ$'nin karşısındaki kenardır, bu yüzden $a \sin 60^\circ = \frac{\sqrt3}{2} a$'dır. Alan $\frac12 \cdot a \cdot \frac{\sqrt3}{2} a = \frac{\sqrt3}{4} a^2$'dir. $a = 6$ için: yükseklik $3\sqrt3 \approx 5.20$ ve alan $9\sqrt3 \approx 15.59$'dur.
:::

::: solution exr:spa-check-table
$30^\circ$ için: $\frac14 + \frac34 = 1$ ve $\frac{1/2}{\sqrt3/2} = \frac{1}{\sqrt3} = \frac{\sqrt3}{3}$. $45^\circ$ için: $\frac24 + \frac24 = 1$ ve $\frac{\sqrt2/2}{\sqrt2/2} = 1$. $60^\circ$ için: $\frac34 + \frac14 = 1$ ve $\frac{\sqrt3/2}{1/2} = \sqrt3$.
:::

::: solution exr:spa-ladder
Merdivenin ayağı duvardan $6 \cos 60^\circ = 3$ m uzaktadır. Merdiven $6 \sin 60^\circ = 3\sqrt3 \approx 5.20$ m yüksekliğe ulaşır.
:::

::: solution exr:spa-rhombus
Kısa köşegen, eşkenar dörtgeni iki kenarı 4 olan ve aralarındaki açı $60^\circ$ olan iki üçgene böler. Bu üçgenlerin diğer açıları da $60^\circ$'dir, bu yüzden eşkenardırlar ve kısa köşegen 4'tür. Uzun köşegen, bu üçgenlerin iki yüksekliğidir: $2 \cdot 4 \sin 60^\circ = 4\sqrt3$. Alan, kenarı 4 olan iki eşkenar üçgenin alanıdır. @exr:spa-equilateral ile bu alan $2 \cdot \frac{\sqrt3}{4} \cdot 16 = 8\sqrt3$'tür.
:::

::: solution exr:spa-trapezoid
Kısa kenarın uçlarından yükseklikleri indirin. Bunlar, uzun kenar üzerinde dik kenarı $\frac{10 - 4}{2} = 3$ olan ve $60^\circ$ açısı bulunan iki dik üçgen keser. Eğik kenar $\frac{3}{\cos 60^\circ} = 6$'dır ve yükseklik $3 \tan 60^\circ = 3\sqrt3$'tür. Alan $\frac{10 + 4}{2} \cdot 3\sqrt3 = 21\sqrt3$'tür.
:::

::: solution exr:spa-test-formula
(a) $A = 30^\circ$ için: $\cos 60^\circ = \frac12$ ve $\cos^2 30^\circ - \sin^2 30^\circ = \frac34 - \frac14 = \frac12$. Formül denemeyi geçer ve Bölüm 10 bunu ispatlar.

(b) $A = 30^\circ$ için: $\tan 60^\circ = \sqrt3 \approx 1.732$ ama $2 \tan 30^\circ \approx 1.155$. Yanlıştır.

(c) $A = 45^\circ$ için: $\frac{\sqrt2}{2} + \frac{\sqrt2}{2} = \sqrt2 \ne 1$. Yanlıştır.
:::

::: solution exr:spa-seventy-five
@prop:spa-fifteen ile $\sin 75^\circ = \cos 15^\circ = \frac{\sqrt6 + \sqrt2}{4}$ ve $\cos 75^\circ = \sin 15^\circ = \frac{\sqrt6 - \sqrt2}{4}$. Böylece ifade şuna eşittir:
$$ \frac{(\sqrt6 + \sqrt2)^2 + (\sqrt6 - \sqrt2)^2}{16} = \frac{(8 + 4\sqrt3) + (8 - 4\sqrt3)}{16} = 1 . $$
Bölüm 9, bunun $\sin(75^\circ + 15^\circ)$ olduğunu gösterir.
:::

::: solution exr:spa-octagon
Sekizgen, eşit kenarları 1 ve merkezdeki açısı $45^\circ$ olan 8 ikizkenar üçgenden oluşur. @exr:rtt-chord ve @eq:spa-sin-22 ile kenar $2 \sin 22.5^\circ = \sqrt{2 - \sqrt2} \approx 0.765$'tir. Bir kenarı üçgenin tabanı olarak alın. Yüksekliği $\sin 45^\circ = \frac{\sqrt2}{2}$'dir, bu yüzden bir üçgenin alanı $\frac{\sqrt2}{4}$'dir. Sekizgenin alanı $8 \cdot \frac{\sqrt2}{4} = 2\sqrt2 \approx 2.828$'dir. Bu, $\pi \approx 3.142$'den küçüktür ve 12 kenarlı çokgenin alanı olan 3'ten de küçüktür.
:::

::: solution exr:spa-order
$\cos 15^\circ$ değeri 0 ile 1 arasındadır ve $\tan 15^\circ = \frac{\sin 15^\circ}{\cos 15^\circ}$'dir. Pozitif bir sayıyı 1'den küçük bir sayıya bölmek onu büyütür, bu yüzden $\sin 15^\circ < \tan 15^\circ$ olur. Sonra $\tan 15^\circ = 2 - \sqrt3 < 2 - 1.7 = 0.3$ olur ve @prop:rtt-increasing ile $\cos 15^\circ > \cos 30^\circ = \frac{\sqrt3}{2} > 0.8$ olur. Son olarak $\cos 15^\circ < 1 < 2 + \sqrt3 = \tan 75^\circ$ olur.
:::

::: solution exr:spa-product
@cor:spa-golden-values ile $\sin 18^\circ \cdot \cos 36^\circ = \frac{\sqrt5 - 1}{4} \cdot \frac{\sqrt5 + 1}{4} = \frac{5 - 1}{16} = \frac14$.
:::

::: hint exr:spa-twenty-two
@fig:spa-fifteen (b) içindeki $DCB$ üçgeninden $\sin^2 22.5^\circ = \frac{1}{4 + 2\sqrt2}$ değerini bulun ve paydayı rasyonel yapın. Sonra $\cos^2 = 1 - \sin^2$ eşitliğini kullanın.
:::

::: solution exr:spa-twenty-two
@fig:spa-fifteen (b) içindeki $DCB$ üçgeninde $22.5^\circ$'nin karşısındaki kenar 1'dir ve hipotenüs $\sqrt{4 + 2\sqrt2}$'dir. Böylece şunu buluruz:
$$ \sin^2 22.5^\circ = \frac{1}{4 + 2\sqrt2} = \frac{4 - 2\sqrt2}{16 - 8} = \frac{2 - \sqrt2}{4} . $$
Sonra $\cos^2 22.5^\circ = 1 - \frac{2 - \sqrt2}{4} = \frac{2 + \sqrt2}{4}$. İki oran da pozitiftir, bu yüzden pozitif kökleri alırız: $\sin 22.5^\circ = \frac{\sqrt{2 - \sqrt2}}{2}$ ve $\cos 22.5^\circ = \frac{\sqrt{2 + \sqrt2}}{2}$.
:::

::: hint exr:spa-half-cos
$AB = 1$ iken dik kenarlar $BC = \sin A$ ve $AC = \cos A$'dır ve $DC = 1 + \cos A$'dır. $\sin^2 A = 1 - \cos^2 A = (1 - \cos A)(1 + \cos A)$ eşitliğini kullanın.
:::

::: solution exr:spa-half-cos
(a) $DB^2 = BC^2 + DC^2 = \sin^2 A + (1 + \cos A)^2 = \sin^2 A + \cos^2 A + 1 + 2 \cos A = 2 + 2 \cos A$.

(b) $DCB$ üçgeninde $\cos \frac{A}{2} = \frac{DC}{DB}$, bu yüzden şunu buluruz:
$$ \cos^2 \frac{A}{2} = \frac{(1 + \cos A)^2}{2(1 + \cos A)} = \frac{1 + \cos A}{2} . $$
Aynı biçimde $\sin^2 \frac{A}{2} = \frac{BC^2}{DB^2} = \frac{(1 - \cos A)(1 + \cos A)}{2(1 + \cos A)} = \frac{1 - \cos A}{2}$. Oranlar pozitiftir, bu yüzden pozitif kökleri alırız.

(c) $A = 22.5^\circ$ ve @eq:spa-sin-22 ile şunu buluruz:
$$ \cos 11.25^\circ = \sqrt{\frac{1 + \frac12\sqrt{2 + \sqrt2}}{2}} = \frac{\sqrt{2 + \sqrt{2 + \sqrt2}}}{2} . $$
$\cos A = \frac{\sqrt{u}}{2}$ ise (b), $\cos \frac{A}{2} = \sqrt{\frac{2 + \sqrt u}{4}} = \frac{\sqrt{2 + \sqrt u}}{2}$ verir. Yani her yarılama, eski kökü yeni bir kökün içine yerleştirir.
:::

::: hint exr:spa-star
Beşgenin her açısı $108^\circ$'dir ve @ex:spa-pentagon içindeki gibi $\angle ABE = \angle BCA = 36^\circ$'dir. $BCP$ üçgeninin açılarını bulun.
:::

::: solution exr:spa-star
(a) $ABE$ üçgeni, $A$ köşesindeki tepe açısı $108^\circ$ olan bir ikizkenar üçgendir, bu yüzden $\angle ABE = 36^\circ$. Sonra $\angle PBC = 108^\circ - 36^\circ = 72^\circ$. Aynı biçimde $\angle BCP = \angle BCA = 36^\circ$. Böylece $\angle BPC = 180^\circ - 72^\circ - 36^\circ = 72^\circ$. $B$ ve $P$ köşelerindeki açılar eşittir, bu yüzden $CP = CB = 1$ (@thm:iso-converse).

(b) @ex:spa-pentagon ile $AC = \frac{1 + \sqrt5}{2}$. Böylece $AP = AC - CP = \frac{\sqrt5 - 1}{2} \approx 0.618$.

(c) $BD$ köşegeni $AC$ ile bir $Q$ noktasında kesişir. $B$'den ve beşgenin merkezinden geçen doğruya göre yansıma, $A$ ile $C$'yi ve $BE$ ile $BD$ köşegenlerini birbiriyle değiştirir. Bu yüzden $AQ = CP = 1$ ve $Q$, $P$ ile $C$ arasında yer alır. Küçük beşgenin kenarı şudur:
$$ PQ = AC - AP - QC = \frac{1 + \sqrt5}{2} - 2 \cdot \frac{\sqrt5 - 1}{2} = \frac{3 - \sqrt5}{2} \approx 0.382 . $$
:::

::: hint exr:spa-double
$c = \frac{\sqrt5 + 1}{4}$ değerini denklemde yerine koyun ve açın. (b) için @chk:spa-golden içindeki $c^2$ değerini kullanın.
:::

::: solution exr:spa-double
(a) $c^2 = \frac{6 + 2\sqrt5}{16}$, bu yüzden $4c^2 = \frac{3 + \sqrt5}{2}$ ve $2c = \frac{\sqrt5 + 1}{2}$. Sonra $4c^2 - 2c - 1 = \frac{3 + \sqrt5 - \sqrt5 - 1}{2} - 1 = 0$.

(b) @cor:spa-golden-values ile $2c^2 - 1 = \frac{3 + \sqrt5}{4} - 1 = \frac{\sqrt5 - 1}{4} = \cos 72^\circ$.
:::

::: hint exr:spa-irrational
$\sin 15^\circ = r$ olsun ve $r$ rasyonel olsun. 4 ile çarpın ve iki tarafın karesini alın.
:::

::: solution exr:spa-irrational
$\sin 15^\circ = r$ rasyonel olsun. O zaman $\sqrt6 - \sqrt2 = 4r$. İki tarafın karesini alın: $8 - 2\sqrt{12} = 16r^2$, yani $8 - 4\sqrt3 = 16r^2$. Böylece $\sqrt3 = \frac{8 - 16r^2}{4} = 2 - 4r^2$ olur ve bu rasyoneldir. Bu yanlıştır, bu yüzden $\sin 15^\circ$ irrasyoneldir.
:::

::: hint exr:spa-euclid
Merkezi, her çokgenin iki komşu köşesiyle birleştirin. Merkezdeki açılar $72^\circ$, $60^\circ$ ve $36^\circ$'dir. @exr:rtt-chord ve @thm:spa-golden sonuçlarını kullanın.
:::

::: solution exr:spa-euclid
(a) Altıgen için merkezdeki açı $60^\circ$'dir. İki kenarı 1 ve bu kenarlar arasındaki açı $60^\circ$ olan üçgen, @ex:spa-hexagon içindeki gibi eşkenardır, bu yüzden $h = 1$. Ongen için merkezdeki açı $36^\circ$'dir. Üçgen, eşit kenarları 1 olan bir altın üçgendir, bu yüzden @thm:spa-golden ile $t = \frac{\sqrt5 - 1}{2}$.

(b) Beşgen için merkezdeki açı $72^\circ$'dir. @exr:rtt-chord ile $p = 2 \sin 36^\circ$. Kısım 4'teki $\sin^2 36^\circ = \frac{10 - 2\sqrt5}{16}$ ile $p^2 = \frac{10 - 2\sqrt5}{4}$.

(c) $h^2 + t^2 = 1 + \frac{6 - 2\sqrt5}{4} = \frac{10 - 2\sqrt5}{4} = p^2$. Pisagor bağıntısının karşıtı (@thm:pyt-converse) ile, kenarları $h$, $t$ ve $p$ olan bir üçgenin $p$'nin karşısında bir dik açısı vardır. Bu, Öklid'in *Elemanlar* adlı eserinin XIII. kitabının 10. önermesidir ve orada düzgün yirmiyüzlüyü kurmak için kullanılır.
:::
