---
title: Çözümler
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/solutions.md
source_hash: "0fe276c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cs-square-equal
1. $x + 3 = \pm 4$, bu yüzden $x = 1$ ya da $x = -7$. Ayrıca $x = 5 \pm \sqrt{2}$.
2. $(x - 1)^2 = \frac{9}{4}$, bu yüzden $x - 1 = \pm\frac{3}{2}$ ve $x = \frac{5}{2}$ ya da $x = -\frac{1}{2}$.
3. (a) Tek çözüm var, $x = 7$. (b) Yok, çünkü $(x + 1)^2 = -3 < 0$. (c) İki çözüm var, çünkü $(x + 1)^2 = 3 > 0$: $x = -1 \pm \sqrt{3}$.
4. İkinci çözüm. $x + 6 = \pm 5$ eşitliğinden $x = -1$ ve $x = -11$ bulunur.
:::

::: answer chk:cs-completing
1. (a) $(x + 6)^2 - 36$ (b) $(x - 2)^2 + 3$ (c) $\left(x + \frac{3}{2}\right)^2 - \frac{13}{4}$.
2. $(-7)^2 = 49$ ekleyin: $x^2 - 14x + 49 = (x - 7)^2$.
3. $x^2 + 8x + 16 = 36$, bu yüzden $(x + 4)^2 = 36$, $x + 4 = \pm 6$ ve $x = 2$ ya da $x = -10$.
4. $x = 1$ için sol taraf $1 - 6 = -5$, sağ taraf $25 - 36 = -11$ olur. Parantezin içinde 6'nın yarısı olmalıdır: $x^2 - 6x = (x - 3)^2 - 9$.
:::

::: answer chk:cs-leading
1. (a) $2(x + 2)^2 - 7$ (b) $-(x - 3)^2 + 9$ (c) $3\left(x - \frac{1}{2}\right)^2 + \frac{1}{4}$.
2. $h = -\frac{-20}{10} = 2$ ve $k = 23 - \frac{400}{20} = 3$. Bu yüzden $5x^2 - 20x + 23 = 5(x - 2)^2 + 3$.
3. $x = 0$ için polinom 5 eder, $2(0 - 1)^2 + 4 = 6$ ise farklıdır. Doğru biçim $2(x - 1)^2 + 3$'tür: parantezdeki $-1$ dışarıda $-2$ olur ve $5 - 2 = 3$.
4. $4\left(x + \frac{3}{2}\right)^2 = 4x^2 + 12x + 9$, bu yüzden $c = 9$.
:::

::: answer chk:cs-solving
1. (a) $(x + 1)^2 = 9$, bu yüzden $x = 2$ ya da $x = -4$. (b) $(x - 4)^2 = 3$, bu yüzden $x = 4 \pm \sqrt{3}$. (c) $x^2 + 2x = \frac{1}{3}$, bu yüzden $(x + 1)^2 = \frac{4}{3}$ ve $x = -1 \pm \frac{2}{\sqrt{3}} = -1 \pm \frac{2\sqrt{3}}{3}$.
2. $x^2 + 4x + 9 = (x + 2)^2 + 5$ ve $(x + 2)^2 + 5 \ge 5 > 0$. Yani sol taraf hiçbir zaman 0 olmaz.
3. Sayılara $n$ ve $n + 2$ deyin. O zaman $n^2 + 2n = 143$, bu yüzden $(n + 1)^2 = 144$ ve $n + 1 = \pm 12$. Sayılar 11 ve 13 ya da $-13$ ve $-11$'dir.
4. Yalnızca tersi yapılamayan adımlar bir çözüm ekleyebilir; örneğin 0 ile çarpma ya da iki tarafın karesini alma. Yöntem yalnızca iki tarafa bir sayı ekler ya da $a \ne 0$ sayısına böler ve bu iki adımın da tersi yapılabilir.
:::

::: answer chk:cs-least-value
1. $x^2 - 10x + 30 = (x - 5)^2 + 5$. En küçük değer 5'tir ve $x = 5$ için alınır.
2. $-2x^2 + 8x + 1 = -2(x - 2)^2 + 9$. En büyük değer 9'dur ve $x = 2$ için alınır.
3. $x^2 - 6x + 10 = (x - 3)^2 + 1 \ge 1 > 0$.
4. Simetriden dolayı $h$, 1 ile 9'un aritmetik ortalamasıdır, yani $h = 5$. O zaman $x^2 + bx + c = (x - 5)^2 + k$, bu yüzden $b = -10$.
:::

## Alıştırmalar

::: solution exr:cs-solve-square
(a) $x - 4 = \pm 5$, bu yüzden $x = 9$ ya da $x = -1$. (b) $x = -1 \pm \sqrt{3}$. (c) $2x + 1 = \pm 3$, bu yüzden $x = 1$ ya da $x = -2$. (d) Çözüm yok, çünkü bir karenin değeri negatif olmaz. (e) $(x + 2)^2 = 4$, bu yüzden $x = 0$ ya da $x = -4$. (f) Yalnızca $x = \frac{1}{2}$.
:::

::: solution exr:cs-complete
(a) $(x + 2)^2 - 4$ (b) $(x - 6)^2 - 35$ (c) $\left(x + \frac{7}{2}\right)^2 - \frac{49}{4}$ (d) $\left(x - \frac{1}{2}\right)^2 - \frac{9}{4}$ (e) $\left(x + \frac{1}{3}\right)^2 - \frac{1}{9}$
:::

::: solution exr:cs-make-square
(a) 49: $(x + 7)^2$. (b) $\frac{81}{4}$: $\left(x - \frac{9}{2}\right)^2$. (c) $\frac{1}{4}$: $\left(y + \frac{1}{2}\right)^2$. (d) 9: $(2x + 3)^2$. (e) $b^2$: $(x + b)^2$.
:::

::: solution exr:cs-general
(a) $2(x - 2)^2 - 5$ (b) $-(x + 3)^2 + 10$ (c) $3(x + 1)^2 - 3$ (d) $5\left(x - \frac{1}{2}\right)^2 + \frac{3}{4}$
:::

::: solution exr:cs-solve
(a) $(x + 2)^2 = 9$, bu yüzden $x = 1$ ya da $x = -5$. (b) $(x - 3)^2 = 2$, bu yüzden $x = 3 \pm \sqrt{2}$. (c) $\left(x + \frac{3}{2}\right)^2 = \frac{13}{4}$, bu yüzden $x = \frac{-3 \pm \sqrt{13}}{2}$. (d) $x^2 + 2x = \frac{3}{2}$, bu yüzden $(x + 1)^2 = \frac{5}{2}$ ve $x = -1 \pm \frac{\sqrt{10}}{2}$. (e) $(x + 1)^2 = -3$, bu yüzden çözüm yoktur.
:::

::: solution exr:cs-least
(a) $(x + 3)^2 + 5$: en küçük değer 5'tir ve $x = -3$ için alınır. (b) $\left(x - \frac{5}{2}\right)^2 - \frac{9}{4}$: en küçük değer $-\frac{9}{4}$'tür ve $x = \frac{5}{2}$ için alınır. (c) $3(x - 2)^2 - 11$: en küçük değer $-11$'dir ve $x = 2$ için alınır. (d) $-(x - 1)^2 + 4$: en büyük değer 4'tür ve $x = 1$ için alınır.
:::

::: solution exr:cs-error
(a) 16 sayısı yalnızca sol tarafa eklenmiş. Doğrusu: $(x + 4)^2 = 25$, bu yüzden $x = 1$ ya da $x = -9$.

(b) 9 sağ taraftan çıkarılmış; eklenmesi gerekir. Doğrusu: $(x - 3)^2 = 11$, bu yüzden $x = 3 \pm \sqrt{11}$.

(c) $x - 3 = -4$ kökü kaybolmuş. Doğrusu: $x = 7$ ya da $x = -1$.

(d) Yalnızca sol taraf 2'ye bölünmüş. Doğrusu: $x^2 + 4x = 5$, bu yüzden $(x + 2)^2 = 9$ ve $x = 1$ ya da $x = -5$.
:::

::: solution exr:cs-khwarizmi
(a) $x^2 - 10x = -21$, bu yüzden $x^2 - 10x + 25 = 4$ ve $(x - 5)^2 = 4$. Yani $x = 7$ ya da $x = 3$.

(b) $x^2 - 10x + 21 = (x - 3)(x - 7)$ ve kökler 3 ile 7'dir.

(c) $x < 0$ için sol taraf $x^2 + 21$ pozitiftir, sağ taraf $10x$ ise negatiftir. Bu yüzden eşit olmazlar.
:::

::: solution exr:cs-babylon
(a) 7'yi 2'ye bölmek, katsayının yarısı olan $\frac{7}{2}$'yi verir. Karesi $\frac{49}{4}$ köşe parçasıdır ve 60'ı ekleyince $\left(x + \frac{7}{2}\right)^2 = 60 + \frac{49}{4} = \frac{289}{4}$ olur. Karekök $x + \frac{7}{2} = \frac{17}{2}$'dir ve $\frac{7}{2}$ çıkarınca $x = 5$ bulunur. Uzunluk 12'dir ve $5 \cdot 12 = 60$.

(b) $w = \sqrt{\frac{b^2}{4} + c}$ alın; bu durumda $w^2 = \frac{b^2}{4} + c$ ve $x = w - \frac{b}{2}$. O zaman $x^2 + bx = \left(x + \frac{b}{2}\right)^2 - \frac{b^2}{4} = w^2 - \frac{b^2}{4} = c$. Ve $x > 0$, çünkü $w^2 > \frac{b^2}{4}$ eşitsizliğinden @prop:surd-increasing ile $w > \frac{b}{2}$ bulunur.
:::

::: solution exr:cs-frame
Çerçeveli fotoğrafın kenarları $(20 + 2x)$ cm ve $(30 + 2x)$ cm'dir, bu yüzden $(20 + 2x)(30 + 2x) = 1200$. Açın: $4x^2 + 100x + 600 = 1200$, bu yüzden $x^2 + 25x = 150$. Tam kareye tamamlayın: $\left(x + \frac{25}{2}\right)^2 = 150 + \frac{625}{4} = \frac{1225}{4}$. Yani $x + \frac{25}{2} = \pm\frac{35}{2}$ ve $x = 5$ ya da $x = -30$. Çerçeve 5 cm genişliğindedir. Kontrol edin: $30 \cdot 40 = 1200$.
:::

::: solution exr:cs-positive
(a) $(x - 1)^2 + 2 \ge 2$. (b) $4\left(x + \frac{1}{2}\right)^2 + 1 \ge 1$. (c) $-\left(x - \frac{1}{2}\right)^2 - \frac{3}{4} \le -\frac{3}{4}$.

(d) $x^2 + xy + y^2 = \left(x + \frac{y}{2}\right)^2 + \frac{3y^2}{4}$. İki terim de en az 0'dır, bu yüzden toplam en az 0'dır. Toplam yalnızca $y = 0$ ve $x + \frac{y}{2} = 0$ olduğunda, yani $x = y = 0$ olduğunda 0 olur.
:::

::: solution exr:cs-which-k
(a) $(x + 3)^2 = 9 - k$. $k < 9$ ise iki kök, $k = 9$ ise bir kök, $k > 9$ ise kök yoktur.

(b) $\left(x + \frac{k}{2}\right)^2 = \frac{k^2}{4} - 4$. $k^2 > 16$ ise, yani $k > 4$ ya da $k < -4$ ise iki kök vardır. $k = 4$ ya da $k = -4$ ise bir kök vardır. $-4 < k < 4$ ise kök yoktur.
:::

::: solution exr:cs-two-letters
(a) $(x - 2)^2 + (y + 3)^2 = 0$. İki kare de 0 olmalıdır, bu yüzden tek çözüm $x = 2$, $y = -3$'tür.

(b) $(x + 1)^2 - 1 + 2(y - 2)^2 - 8 + 1 = (x + 1)^2 + 2(y - 2)^2 - 8$. En küçük değer $-8$'dir ve $x = -1$, $y = 2$ için alınır.
:::

::: solution exr:cs-symmetry
(a) Simetriden dolayı $h = \frac{1 + 7}{2} = 4$ ve $h = -\frac{b}{2}$, bu yüzden $b = -8$. Doğrudan: $1 + b + c = 49 + 7b + c$ eşitliğinden $6b = -48$ bulunur.

(b) Köklerde değer aynıdır, yani 0'dır, bu yüzden $h = \frac{-3 + 5}{2} = 1$. O zaman $b = -2h = -2$ ve $(x + 3)(x - 5) = x^2 - 2x - 15$ eşitliğinden $c = -15$ bulunur.

(c) Kökler 2 ve 8'dir, bu yüzden $h = 5$. En küçük değer $(5 - 2)(5 - 8) = -9$'dur.
:::

::: hint exr:cs-monic-formula
(a) $q$'yu çıkarın ve iki tarafa $\frac{p^2}{4}$ ekleyin. (b) @prop:cs-shifted-square önermesini $h = \frac{p}{2}$ ve $k = \frac{p^2}{4} - q$ ile kullanın. (c) $x = 3 \pm \sqrt{9 - 4} = 3 \pm \sqrt{5}$ ve $x = -\frac{1}{2} \pm \sqrt{\frac{1}{4} + 3} = \frac{-1 \pm \sqrt{13}}{2}$.
:::

::: hint exr:cs-quartic
(a) $\left(x^2 + 1\right)^2 = x^4 + 2x^2 + 1$. (b) İki kare farkı: $\left(x^2 + 1 - x\right)\left(x^2 + 1 + x\right) = \left(x^2 - x + 1\right)\left(x^2 + x + 1\right)$. (c) $\left(x^2 + 3\right)^2 - 9x^2 = \left(x^2 - 3x + 3\right)\left(x^2 + 3x + 3\right)$. (d) $x = 10$ için: $10\,101 = 91 \cdot 111$.
:::

::: hint exr:cs-integer
$n^2 + 6n + 20 = (n + 3)^2 + 11$. Bu, $m \ge 0$ olmak üzere $m^2$ ise $\left(m - (n + 3)\right)\left(m + (n + 3)\right) = 11$ olur. 11 asal olduğu için iki çarpan, sırası ne olursa olsun, 1 ve 11 ya da $-1$ ve $-11$'dir. O zaman $n + 3 = \pm 5$. Yani $n = 2$ ya da $n = -8$ ve iki durumda da değer 36'dır.
:::

::: hint exr:cs-cubic
(b) $(y - 2)^3 + 6(y - 2)^2 + 9(y - 2) + 1 = y^3 - 3y - 1$. (c) $(y + s)^3 + b(y + s)^2 + \dots$ ifadesinde $y^2$'li terim $(3s + b)y^2$'dir, bu yüzden $s = -\frac{b}{3}$. Tam kareye tamamlama, $x^2 + bx + c$ ifadesindeki $x$'li terimi yok etmek için $-\frac{b}{2}$ ötelemesini kullanır.
:::

::: hint exr:cs-least-two
(a) $x^2 + (10 - x)^2 = 2(x - 5)^2 + 50$, bu yüzden en küçük değer 50'dir ve $x = y = 5$ için alınır. (b) İki tarafı açın. (c) (b)'de $S = x + y$ alın: $x^2 + y^2 \ge \frac{S^2}{2}$. Eşitlik ancak ve ancak $x = \frac{S}{2}$ ise, yani $x = y$ ise sağlanır.
:::

::: hint exr:cs-continued
(a) $\left(x + \frac{1}{2}\right)^2 = \frac{5}{4}$, bu yüzden $r = \frac{\sqrt{5} - 1}{2} \approx 0.618$. $r^2 + r = 1$ eşitliğinden $r(1 + r) = 1$ bulunur. (b) $\frac{1}{2}, \frac{2}{3}, \frac{3}{5}, \frac{5}{8}, \frac{8}{13}$, yani 0.5, 0.667, 0.6, 0.625, 0.615: değerler sırayla $r$'nin iki yanında yer alır. Paylar ve paydalar Fibonacci sayılarıdır. (c) $\frac{1}{1 + x_n} - \frac{1}{1 + r} = \frac{(1 + r) - (1 + x_n)}{(1 + x_n)(1 + r)}$. Bütün $x_n$ pozitiftir, bu yüzden $(1 + x_n)(1 + r) > 1 + r$ ve $\frac{1}{1 + r} = r < 0.62$. (d) $\frac{1}{r} = \frac{2}{\sqrt{5} - 1} = \frac{2(\sqrt{5} + 1)}{4} = \frac{1 + \sqrt{5}}{2}$.
:::
