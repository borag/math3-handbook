---
title: "Altın üçgen: 18°, 36°, 54° ve 72°"
source: content/S19-trigonometry/02-special-angles/04-spa-golden.md
source_hash: "0915d3b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 3'teki yarı açı bulma yöntemi $30^\circ$ ya da $45^\circ$ ile başlar. Düzgün beşgenin köşegenleriyle ortaya çıkan $36^\circ$ ve $72^\circ$'lik açılara hiç ulaşmaz. Bu açılar için yeni bir üçgene ihtiyacımız var. Bir doğru bu üçgeni, kendisinin daha küçük bir kopyasına ve bir ikizkenar üçgene ayırır.

## Kendi kopyasını içeren üçgen

Tepe açısı $36^\circ$ olan ikizkenar üçgene **altın üçgen** denir. Taban açıları eşittir ve toplamları $180^\circ - 36^\circ = 144^\circ$ eder, bu yüzden her biri $72^\circ$'dir. @fig:spa-golden (a) eşit kenarları 1 olan bir altın üçgeni gösteriyor.

::: figure fig:spa-golden {fig=s19-spa-golden width=0.95}
(a) $AB = AC = 1$ ve tepe açısı $36^\circ$ olan $ABC$ altın üçgeni. $B$ açısının açıortayı $AC$'yi $D$'de keser ve $AD = BD = BC = x$ olur. (b) Kenarı 1 olan $ABCDE$ düzgün beşgeni. $AC$ ve $AD$ köşegenleri $A$'da $36^\circ$'lik açı yapar.
:::

::: theorem thm:spa-golden (Altın üçgenin tabanı)
Eşit kenarları 1 olan bir altın üçgende taban şudur:
$$ x = \frac{\sqrt5 - 1}{2} \approx 0.618 . $$
:::

::: proof
@fig:spa-golden (a) içindeki gibi $ABC$ üçgeni, $AB = AC = 1$ ve $\angle A = 36^\circ$ olan üçgen olsun. $x = BC$ olsun. $B$ açısının açıortayı $AC$'yi $D$'de keser ve $72^\circ$'lik açıyı $36^\circ$'lik iki açıya ayırır.

$ABD$ üçgeninde $A$ ve $B$ köşelerindeki açıların ikisi de $36^\circ$'dir. Bu yüzden $AD = BD$ olur (@thm:iso-converse).

$BCD$ üçgeninde $B$ köşesindeki açı $36^\circ$, $C$ köşesindeki açı $72^\circ$'dir. Bu yüzden $D$ köşesindeki açı $180^\circ - 36^\circ - 72^\circ = 72^\circ$ olur. $C$ ve $D$ köşelerindeki açılar eşit olduğundan $BD = BC = x$ bulunur. Bir önceki adımda $AD = BD$ bulmuştuk; öyleyse $AD = x$ ve $DC = 1 - x$ olur.

$ABC$ ve $BCD$ üçgenlerinin açıları aynıdır: $36^\circ$, $72^\circ$ ve $72^\circ$. Bu yüzden AA benzerlik kuralıyla benzerdirler (@thm:smr-aa). $ABC$ üçgeninde tabanın eşit kenara oranı $\frac{x}{1}$'tir. $BCD$ üçgeninde taban, $36^\circ$'lik açının karşısındaki $DC$ kenarıdır ve eşit kenarlar $BC = BD = x$'tir. Böylece şu eşitlikler bulunur:
$$ \frac{x}{1} = \frac{1 - x}{x}, \qquad x^2 = 1 - x, \qquad x^2 + x - 1 = 0 . $$
Kök formülüyle (@thm:qf-formula) $x = \frac{-1 \pm \sqrt5}{2}$ bulunur. Bir uzunluk pozitiftir, bu yüzden $x = \frac{\sqrt5 - 1}{2}$'dir.
:::

Bu üçgenle S16'daki @exr:smr-golden içinde karşılaşmıştınız. $\frac{1}{x} = \frac{2}{\sqrt5 - 1} = \frac{\sqrt5 + 1}{2} \approx 1.618$ sayısı, S15 Bölüm 7'deki altın orandır ve üçgene adını verir.

## 36° ve 72°'nin oranları

@fig:spa-golden (a) içindeki her ikizkenar üçgen iki dik üçgene ayrılır. Tepeden tabanın orta noktasına çizilen doğru tabana diktir (@cor:cgr-isosceles-half). Oranları bu verir.

::: corollary cor:spa-golden-values (36° ve 72°'nin kosinüsleri)
$$ \cos 72^\circ = \sin 18^\circ = \frac{\sqrt5 - 1}{4} \approx 0.3090, \qquad \cos 36^\circ = \sin 54^\circ = \frac{\sqrt5 + 1}{4} \approx 0.8090 . $$
:::

::: proof
$M$, $BC$'nin orta noktası olsun. $ABM$ üçgeninde dik açı $M$'dedir, $B$'deki açı $72^\circ$'dir ve hipotenüs $AB = 1$'dir. Komşu kenar $BM = \frac{x}{2}$'tir. Böylece $\cos 72^\circ = \frac{x}{2} = \frac{\sqrt5 - 1}{4}$ olur.

Şimdi $ABD$ üçgeni ikizkenardır: $DA = DB = x$, taban $AB = 1$ ve taban açıları $36^\circ$'dir. $N$, $AB$'nin orta noktası olsun. $ADN$ üçgeninde dik açı $N$'dedir, $A$'daki açı $36^\circ$'dir, hipotenüs $AD = x$ ve komşu kenar $AN = \frac12$'dir. Böylece şunu buluruz:
$$ \cos 36^\circ = \frac{1/2}{x} = \frac{1}{2x} = \frac12 \cdot \frac{\sqrt5 + 1}{2} = \frac{\sqrt5 + 1}{4} . $$
$18^\circ$ ve $54^\circ$'nin sinüsleri @prop:rtt-complement ile bulunur.
:::

Öbür oranlar @prop:rtt-basic ile bulunur. Örneğin $\sin^2 36^\circ = 1 - \frac{(\sqrt5 + 1)^2}{16} = 1 - \frac{6 + 2\sqrt5}{16} = \frac{10 - 2\sqrt5}{16}$ olur, bu yüzden şu değer bulunur:
$$ \sin 36^\circ = \frac{\sqrt{10 - 2\sqrt5}}{4} \approx 0.5878 . $$
İki kosinüs arasında kısa bir bağıntı vardır:
$$ \cos 36^\circ - \cos 72^\circ = \frac{\sqrt5 + 1}{4} - \frac{\sqrt5 - 1}{4} = \frac12 . $$ {#eq:spa-difference}

::: pitfall pit:spa-golden-order (Hangi kök hangi açıya ait)
İki kosinüs yalnızca bir işaretle ayrılır, bu yüzden kolayca karıştırılır. Büyüklükle kontrol edin: $72^\circ$, $90^\circ$'ye yakındır, bu yüzden kosinüsü küçüktür (@prop:rtt-increasing). Küçük değer olan $\frac{\sqrt5 - 1}{4} \approx 0.31$, $72^\circ$'ye aittir.
:::

## Düzgün beşgen

Altın üçgen her düzgün beşgenin içinde bulunur. Düzgün beşgenin her açısı $108^\circ$'dir (@cor:pll-regular).

::: example ex:spa-pentagon (Düzgün beşgenin köşegeni)
$ABCDE$ düzgün beşgeninin kenarı 1'dir. Bir köşegenin $d$ uzunluğunu bulun.

$ABC$ üçgeninde $BA = BC = 1$ ve $B$'deki açı $108^\circ$'dir, bu yüzden taban açıları $\frac{180^\circ - 108^\circ}{2} = 36^\circ$'dir. Yani $\angle BAC = 36^\circ$ olur ve aynı şekilde $\angle EAD = 36^\circ$ olur. Beşgenin $A$'daki açısı $108^\circ$'dir, bu yüzden @fig:spa-golden (b) içindeki gibi $\angle CAD = 108^\circ - 36^\circ - 36^\circ = 36^\circ$ olur.

$ABC$ ve $AED$ üçgenleri KAK ile eştir, bu yüzden $AC = AD = d$ olur. Şimdi $ACD$, eşit kenarları $d$ ve tabanı $CD = 1$ olan bir altın üçgendir. Eşit kenarları 1 olan altın üçgenin $d$ katıdır, bu yüzden $1 = d \cdot \frac{\sqrt5 - 1}{2}$ olur. Böylece şu değer bulunur:
$$ d = \frac{2}{\sqrt5 - 1} = \frac{\sqrt5 + 1}{2} \approx 1.618 . $$
Köşegen, kenarın altın oranla çarpımıdır. Bunu görmenin ikinci bir yolu var. $B$'den inen yükseklik $ABC$ üçgenini iki dik üçgene ayırır. Bu üçgenlerin hipotenüsü $BA = 1$, $A$'daki açısı $36^\circ$ ve komşu kenarı $\frac{d}{2}$'dir. Böylece $d = 2 \cos 36^\circ$ olur, aynı sayı.
:::

## Hangi açıların tam değeri var

Artık $0^\circ$ ile $90^\circ$ arasında $15^\circ$'nin ve $18^\circ$'nin bütün katları için ve ayrıca $22.5^\circ$ ile $67.5^\circ$ için tam değerlerimiz var. Bölüm 9 bir farkın sinüsü için bir kural verir. Onunla $\sin 3^\circ = \sin(18^\circ - 15^\circ)$ de karekökler içeren bir tam değere sahip olur ve $3^\circ$'nin her katı da öyle. $1^\circ$ ise farklıdır: sinüsü, tam sayılar, dört işlem ve kareköklerle yazılamaz. Böyle açılar için tek kullanışlı değeri hesap makinesi verir.

::: check chk:spa-golden
1. Bir altın üçgenin taban açıları neden $72^\circ$'dir?
2. $\cos 36^\circ = \frac{\sqrt5 + 1}{4}$ ile $\cos^2 36^\circ$ değerini bulun ve $\cos^2 36^\circ = \frac{1 + \cos 72^\circ}{2}$ olduğunu kontrol edin.
3. Kenarı 10 cm olan bir düzgün beşgenin köşegeni, milimetreye yuvarlanırsa kaç santimetredir?
:::
