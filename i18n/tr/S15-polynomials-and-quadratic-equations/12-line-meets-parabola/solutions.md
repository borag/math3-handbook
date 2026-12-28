---
title: Çözümler
source: content/S15-polynomials-and-quadratic-equations/12-line-meets-parabola/solutions.md
source_hash: "bbbced75"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sys-substitution
1. $x^2 - 2x = x + 4$ denkleminden $x^2 - 3x - 4 = 0$ bulunur, yani $x = 4$ ya da $x = -1$. Sonra $y = x + 4$ ile çözümler $(4, 8)$ ve $(-1, 3)$ olur. Kontrol: $16 - 8 = 8$ ve $1 + 2 = 3$.
2. $y = 3 - x$ ile $x^2 + (3 - x)^2 = 29$ bulunur, yani $x^2 - 3x - 10 = 0$. Buradan $x = 5$ ya da $x = -2$ olur ve çözümler $(5, -2)$ ile $(-2, 5)$'tir.
3. $y = 2x + 1$ ile $x(2x + 1) = 3$ bulunur, yani $2x^2 + x - 3 = 0$. Buradan $x = 1$ ya da $x = -\frac32$ olur ve çözümler $(1, 3)$ ile $\left(-\frac32, -2\right)$'dir.
4. Öğrenci $y$'yi çemberin denkleminden hesaplamış. $y = x + 1$ ile 3 kökü yalnızca $(3, 4)$'ü, $-4$ kökü yalnızca $(-4, -3)$'ü verir. $(3, -4)$ ve $(-4, 3)$ ikilileri doğru üzerinde değildir.
:::

::: answer chk:sys-how-many
1. (a) $x^2 - 4x + 4 = 0$, $D = 0$: tek nokta, $(2, 2)$. (b) $x^2 - 5x + 6 = 0$, $D = 1 > 0$: iki nokta, $(2, 2)$ ve $(3, 4)$. (c) $x^2 - 2x + 2 = 0$, $D = -4 < 0$: hiç nokta yok.
2. $x^2 - 6x + 11 - n = 0$ denkleminde $D' = 9 - 11 + n = n - 2$ olur. Bu yüzden $n > 2$ olduğunda iki nokta vardır.
3. $x^2 + 2x + 1 = (x + 1)^2 = 0$ denkleminin çift katlı kökü $-1$'dir. Ortak nokta $(-1, 2)$'dir.
4. Hayır. Birleşik denklem ikinci derecedendir ve en çok iki kökü vardır (@prop:zp-at-most-two).
:::

::: answer chk:sys-tangent
1. Burada $t = -2$ olduğundan teğet $y = -4x - 4$'tür.
2. $x^2 - 4x + 3 = 0$ denkleminde $D = 4 > 0$ olduğundan $y = 4x - 3$ doğrusu parabolü iki noktada keser, yani teğet değildir. $x^2 - 4x + 4 = (x - 2)^2$: $y = 4x - 4$ doğrusu $(2, 4)$ noktasında teğettir.
3. $f(1) = 1$ ve eğim $2 \cdot 2 \cdot 1 - 1 = 3$'tür. Teğet $y = 1 + 3(x - 1) = 3x - 2$'dir.
4. $-8 = 2t - t^2$ denkleminden $t^2 - 2t - 8 = 0$ bulunur, yani $t = 4$ ya da $t = -2$. Teğetler $y = 8x - 16$ ve $y = -4x - 4$'tür.
:::

::: answer chk:sys-symmetric
1. (a) ve (c) simetriktir. (b) simetrik değildir, çünkü $x - y$ ifadesi $y - x$ olur.
2. $16 - 2P = 10$ ile $P = 3$ bulunur ve $t^2 - 4t + 3 = 0$ denkleminden 1 ile 3 çıkar. Çözümler $(1, 3)$ ve $(3, 1)$'dir.
3. $x^2 y + x y^2 = PS = 3P = 6$ olduğundan $P = 2$ olur. Sonra $t^2 - 3t + 2 = 0$ denkleminden 1 ile 2 çıkar. Çözümler $(1, 2)$ ve $(2, 1)$'dir.
4. $9 - 2P = 5$ ile $P = 2$ bulunur. Ortak noktalar $(1, 2)$ ve $(2, 1)$'dir.
:::

::: answer chk:sys-two-parabolas
1. $x^2 - 3 = 2x^2 - 7$ denkleminden $x^2 = 4$ bulunur. Ortak noktalar $(2, 1)$ ve $(-2, 1)$'dir.
2. $x^2 + 4x = x^2 + 2x + 6$ denkleminden $2x = 6$, yani $x = 3$ bulunur. Ortak nokta $(3, 21)$'dir.
3. $x^2 + 1 = x^2 - 1$ denkleminden $1 = -1$ bulunur. Bu her $x$ için yanlıştır.
4. $x^2 = -x^2 + n$ denkleminden $2x^2 = n$ bulunur. İki ortak nokta ancak ve ancak $n > 0$ olduğunda vardır.
:::

## Alıştırmalar

::: solution exr:sys-solve
(a) $x^2 - 2x - 3 = 0$: $(3, 9)$ ve $(-1, 1)$. (b) $x^2 - 2x - 3 = 0$: $(3, 6)$ ve $(-1, -2)$. (c) $y = x - 2$ ve $x^2 - 2x - 8 = 0$: $(4, 2)$ ve $(-2, -4)$. (d) $y = x - 5$ ve $2x^2 - 10x + 12 = 0$: $(2, -3)$ ve $(3, -2)$.
:::

::: solution exr:sys-how-many
(a) $x^2 + 2x + 1 = 0$: tek nokta, $(-1, 2)$. (b) $x^2 + 2x + 2 = 0$ denkleminde $D = -4$: hiç nokta yok. (c) $x^2 + x - 2 = 0$: iki nokta, $(1, 6)$ ve $(-2, 3)$. (d) Düşey bir doğru: tek nokta, $(7, 66)$.
:::

::: solution exr:sys-tangent-check
(a) $x^2 - 4x + 4 = (x - 2)^2$: $(2, 4)$ noktasında teğet. (b) $x^2 + 6x + 9 = (x + 3)^2$: $(-3, 9)$ noktasında teğet. (c) $x^2 - 2x + 2 = 0$ denkleminde $D = -4$: ortak nokta yok, yani teğet değil. (d) Tek ortak nokta var, $(1, 1)$, ama doğru düşey olduğundan teğet değildir.
:::

::: solution exr:sys-tangent-at
(a) $y = 6x - 9$ (b) $y = -x - \frac14$ (c) $y = 0$.
:::

::: solution exr:sys-symmetric-basic
(a) $t^2 - 9t + 20 = 0$: $(4, 5)$ ve $(5, 4)$. (b) $t^2 - t - 6 = 0$: $(3, -2)$ ve $(-2, 3)$. (c) $S^2 = 4 < 20 = 4P$: çözüm yok.
:::

::: solution exr:sys-two-parabolas
(a) $2x^2 = 8$: $(2, 3)$ ve $(-2, 3)$. (b) $3x = 6$: tek nokta, $(2, 6)$.
:::

::: solution exr:sys-n
Birleşik denklem $x^2 - 2x - n = 0$'dır ve $D' = 1 + n$ olur. $n > -1$ ise iki nokta, $n = -1$ ise tek nokta, $n < -1$ ise hiç nokta yoktur. $n = -1$ için denklem $(x - 1)^2 = 0$ olur ve nokta $(1, 1)$'dir.
:::

::: solution exr:sys-k-origin
Birleşik denklem $x^2 - (1 + k)x + 4 = 0$'dır ve $D = (1 + k)^2 - 16$ olur. Buna göre $D = 0$ olması için $1 + k = 4$ ya da $1 + k = -4$ gerekir, yani $k = 3$ ya da $k = -5$. $k = 3$ için: $(x - 2)^2 = 0$ ve değme noktası $(2, 6)$'dır. $k = -5$ için: $(x + 2)^2 = 0$ ve değme noktası $(-2, 10)$'dur.
:::

::: solution exr:sys-tangent-general
(a) $f(2) = 0$ ve eğim $2 \cdot 2 - 2 = 2$: $y = 2x - 4$. Kontrol: $x^2 - 2x - (2x - 4) = (x - 2)^2$. (b) $f(3) = 0$ ve eğim $-2 \cdot 3 + 2 = -4$: $y = -4x + 12$. Kontrol: $-x^2 + 2x + 3 - (-4x + 12) = -(x - 3)^2$.
:::

::: solution exr:sys-tangent-point
$y = 2tx - t^2$ teğeti $(1, -3)$ noktasından geçerse $-3 = 2t - t^2$ olur, yani $t^2 - 2t - 3 = 0$. Buradan $t = 3$ ya da $t = -1$ bulunur. Teğetler, değme noktası $(3, 9)$ olan $y = 6x - 9$ ve değme noktası $(-1, 1)$ olan $y = -2x - 1$'dir.
:::

::: solution exr:sys-rectangle
(a) $x + y = 7$ ve $x^2 + y^2 = 25$. Buradan $49 - 2P = 25$, $P = 12$ olur ve kenarlar 3 cm ile 4 cm'dir. (b) $xy = 12$ ve $x^2 + y^2 = 25$. Buradan $S^2 = 25 + 24 = 49$ olur ve kenarlar pozitif olduğundan $S = 7$'dir. Kenarlar yine 3 cm ile 4 cm'dir. (c) $x + y = 7$ ve $x^2 + y^2 = 16$ ile $P = \frac{33}{2}$ bulunur. Ama $S^2 - 4P = 49 - 66 < 0$ olduğundan böyle bir dikdörtgen yoktur.
:::

::: solution exr:sys-circle-line
$x^2 + (2x - 5)^2 = 10$ denkleminden $5x^2 - 20x + 15 = 0$, yani $x^2 - 4x + 3 = 0$ bulunur. Buradan $x = 1$ ya da $x = 3$ olur ve noktalar $(1, -3)$ ile $(3, 1)$'dir. Kontrol: $1 + 9 = 10$ ve $9 + 1 = 10$.
:::

::: solution exr:sys-word
Kenarlara $x$ m ve $y$ m deyin. O zaman $xy = 60$ ve $x^2 + y^2 = 169$ olur. Buradan $S^2 = 169 + 120 = 289$ ve $S = 17$ bulunur. Kenarlar $t^2 - 17t + 60 = 0$ denkleminin kökleridir: bahçe 12 m uzunluğunda ve 5 m genişliğindedir.
:::

::: solution exr:sys-ball
(a) $2 + x - 0.1x^2 = 0.5x + 1$ denkleminden $x^2 - 5x - 10 = 0$ bulunur, yani $x = \frac{5 \pm \sqrt{65}}{2}$. Rampa üzerinde yalnızca pozitif kök vardır: $x = \frac{5 + \sqrt{65}}{2} \approx 6.53$. Yükseklik $0.5x + 1 = \frac{9 + \sqrt{65}}{4} \approx 4.27$ m'dir. (b) Top ile rampa arasındaki yükseklik farkı $1 + 0.5x - 0.1x^2 = -0.1(x - 2.5)^2 + 1.625$'tir. En büyük fark $x = 2.5$ için 1.625 m'dir.
:::

::: hint exr:sys-symmetric-hard
$S$ ve $P$ ile sistem $S + P = 11$, $SP = 30$ olur. Buna göre $S$ ve $P$, bir sırayla, 5 ve 6'dır. $S = 5$, $P = 6$ için 2 ve 3 bulunur. $S = 6$, $P = 5$ için 1 ve 5 bulunur. Çözümler $(2, 3)$, $(3, 2)$, $(1, 5)$ ve $(5, 1)$'dir.
:::

::: hint exr:sys-circle-tangent
Burada $P = \frac{S^2 - 25}{2}$'dir. Tek ortak nokta $S^2 = 4P$ olduğunda vardır, yani $S^2 = 2S^2 - 50$, ya da $S^2 = 50$. Buradan $S = 5\sqrt2$ ya da $S = -5\sqrt2$ olur. Çift katlı kök $\frac{S}{2}$'dir, yani nokta $\left(\frac{S}{2}, \frac{S}{2}\right)$'dir. Bu noktaya çizilen yarıçapın eğimi 1, doğrunun eğimi $-1$'dir. Çarpımları $-1$'dir.
:::

::: hint exr:sys-tangent-perpendicular
(a) $2tx - t^2 = 2ux - u^2$ denklemini çözün: denklem $2(t - u)x = (t - u)(t + u)$ olur. $t - u \ne 0$ ile bölün. Sonra $y = 2t \cdot \frac{t + u}{2} - t^2 = tu$ bulunur. (b) Eğimler $2t$ ve $2u$'dur. Teğetler $4tu = -1$ olduğunda diktir, yani $tu = -\frac14$. (a) şıkkına göre bu, kesişme noktasının $y$ koordinatıdır.
:::

::: hint exr:sys-two-points-line
$r$ de $s$ de $x^2 = mx + n$ denkleminin, yani $x^2 - mx - n = 0$ denkleminin köküdür. Bu denklemin en çok iki kökü vardır, bu yüzden kökleri tam olarak $r$ ve $s$'dir. Vieta formülleri $r + s = m$ ve $rs = -n$ verir. $r = -1$ ve $s = 2$ için: $m = 1$ ve $n = 2$, yani doğru $y = x + 2$'dir.
:::

::: hint exr:sys-parabola-through
$(2, 4)$ noktası parabol üzerindedir: $4a + 2b = 4$. @prop:sys-tangent-general önermesine göre $x = 2$ noktasındaki teğetin eğimi $4a + b$'dir ve $y = 4$ doğrusunun eğimi 0'dır. Bu yüzden $b = -4a$ ve $4a - 8a = 4$ olur. Buradan $a = -1$ ve $b = 4$ bulunur. Kontrol: $-x^2 + 4x - 4 = -(x - 2)^2$.
:::

::: hint exr:sys-archimedes
(a) Teğetler $y = 2rx - r^2$ ve $y = 2sx - s^2$'dir. @exr:sys-tangent-perpendicular alıştırmasındaki gibi çözün. (b) Kirişin eğimi $\frac{s^2 - r^2}{s - r} = r + s$'dir ve $M$ noktasındaki teğetin eğimi $2 \cdot \frac{r + s}{2} = r + s$'dir. (c) $x = r$ noktasındaki teğet $y = (2ar + b)x + c - ar^2$'dir. Kirişin eğimi $\frac{f(s) - f(r)}{s - r} = a(r + s) + b$'dir. (d) $R = (-1, 1)$, $M = (0, 0)$ ve $Q = (1, 1)$. Üçgenin tabanı 2, yüksekliği 1'dir, yani alanı 1'dir. Kiriş ile parabol arasında kalan alan $\frac43$'tür.
:::
