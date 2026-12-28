---
title: Çözümler
source: content/S17-functions-and-graphs/12-sign-charts/solutions.md
source_hash: "d4731dac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sgn-chart
1. $(-2)^3 = -8$, $-4$ ve $-7$ çarpanları negatiftir, 5 ise pozitiftir. Üç negatif çarpan negatif bir sayı verir.
2. Sıfırlar $-3$, 2 ve 5'tir, hepsi farklıdır ve sabit 1'dir. Sağdan sola işaretler $+$, $-$, $+$, $-$'dir. Böylece $(x + 3)(x - 2)(x - 5) < 0$ eşitsizliğinin çözüm kümesi $(-\infty, -3) \cup (2, 5)$ olur.
3. $x(5 - x) = -x(x - 5)$ olduğundan eşitsizlik $x(x - 5) \le 0$ olur. @prop:dom-two-factors ile çözüm kümesi $[0, 5]$'tir.
:::

::: answer chk:sgn-polynomial
1. $x^3 - 4x = x(x - 2)(x + 2)$ ve sıfırlar $-2$, 0 ve 2'dir. Sağdan sola işaretler $+$, $-$, $+$, $-$'dir. Çözüm kümesi $(-\infty, -2] \cup [0, 2]$'dir.
2. Kökler $-1$ (kuvveti 3), 2 (kuvveti 2) ve 5'tir (kuvveti 1). $(5, \infty)$ üzerinde işaret $+$'dır. İşaret 5'te değişir, bu yüzden $(2, 5)$ üzerinde $-$'dir. İşaret 2'de değişmez, bu yüzden $(-1, 2)$ üzerinde $-$'dir. İşaret $-1$'de değişir, bu yüzden $(-\infty, -1)$ üzerinde $+$'dır. Çözüm kümesi $(-\infty, -1) \cup (5, \infty)$'dur.
3. $x^2 + 2x + 5$ çarpanının diskriminantı $4 - 20 = -16 < 0$'dır ve baş katsayısı 1'dir. @prop:sgn-no-root ile eşitsizliğin çözümleri $x - 3 \ge 0$ eşitsizliğinin çözümleriyle aynıdır. Çözüm kümesi $[3, \infty)$'dur.
:::

::: answer chk:sgn-rational
1. Sıfırlar $-2$ ve 4'tür. Bölüm $(-2, 4)$ üzerinde negatiftir, 4'te 0'dır ve $-2$ tanım kümesinde değildir. Çözüm kümesi $(-2, 4]$'tür.
2. Tanım kümesi $x \ne 0$'dır. $\frac{1}{x} - 1 = \frac{1 - x}{x} < 0$, yani $\frac{x - 1}{x} > 0$ elde ederiz. Çözüm kümesi $(-\infty, 0) \cup (1, \infty)$'dur.
3. Tanım kümesi $x \ne 3$'tür. $\frac{x + 1}{x - 3} - 2 = \frac{x + 1 - 2x + 6}{x - 3} = \frac{7 - x}{x - 3} \ge 0$, yani $\frac{x - 7}{x - 3} \le 0$ elde ederiz. Çözüm kümesi $(3, 7]$'dir.
:::

::: answer chk:sgn-abs-roots
1. İki taraf da negatif olmadığı için kare alırız: $x^2 - 4x + 4 \le x^2 + 8x + 16$, yani $-12 \le 12x$. Çözüm kümesi $[-1, \infty)$'dur.
2. $x \ge -1$ durumu: $x + 1 > 2x$ eşitsizliği $x < 1$ verir, yani $-1 \le x < 1$. $x < -1$ durumu: $-x - 1 > 2x$ eşitsizliği $x < -\frac{1}{3}$ verir, yani bütün $x < -1$ değerleri çözümdür. Çözüm kümesi $(-\infty, 1)$'dir.
3. @prop:sgn-sqrt önermesinin 1. maddesine göre $2x + 3 \ge 0$, $x > 0$ ve $2x + 3 < x^2$ koşulları gerekir. Son koşul $(x - 3)(x + 1) > 0$'dır, yani $x < -1$ ya da $x > 3$. Hepsi birlikte çözüm kümesi $(3, \infty)$'dur.
:::

::: answer chk:sgn-uses
1. $x^2 - 5x + 4 = (x - 1)(x - 4) \ge 0$ olmalıdır. En geniş tanım kümesi $(-\infty, 1] \cup [4, \infty)$'dur.
2. $x^2 - x - 2 = (x - 2)(x + 1) > 0$ eşitsizliğini çözeriz. Parabol, doğrunun $(-\infty, -1) \cup (2, \infty)$ üzerinde yukarısındadır.
3. Duvar boyunca kenar $30 - 2x$ metredir, bu yüzden $0 < x < 15$. $x(30 - 2x) \ge 100$ olmalıdır, yani $x^2 - 15x + 50 \le 0$, ya da $(x - 5)(x - 10) \le 0$. Demek ki $x$, 5 m ile 10 m arasındadır.
:::

## Alıştırmalar

::: solution exr:sgn-product-sign
(a) Üç çarpan negatiftir, bu yüzden sayı negatiftir. (b) $(-1.5)^4$ kuvveti pozitiftir, $-2$ ve $-7$ negatiftir. İki negatif çarpan pozitif bir sayı verir. (c) Çarpanlar $-2$, $-5$ ve $-3$'tür. Üç negatif çarpan negatif bir sayı verir.
:::

::: solution exr:sgn-chart-basic
(a) Sıfırlar $-4$ ve 1'dir. Çözüm kümesi $(-\infty, -4) \cup (1, \infty)$'dur.

(b) Sıfırlar $-3$, 0 ve 2'dir ve sağdan sola işaretler $+$, $-$, $+$, $-$'dir. Çözüm kümesi $(-\infty, -3] \cup [0, 2]$'dir.

(c) $(2 - x)(x + 5) = -(x - 2)(x + 5)$ olduğundan eşitsizlik $(x - 2)(x + 5) \le 0$ olur. Çözüm kümesi $[-5, 2]$'dir.
:::

::: solution exr:sgn-poly-factored
(a) $x \ne -2$ için $(x + 2)^2 > 0$ olduğundan $x - 1 > 0$ olmalıdır. Çözüm kümesi $(1, \infty)$'dur. $-2$ bir çözüm değildir, çünkü orada değer 0'dır.

(b) $x \ne 3$ için $x + 1 \le 0$ olmalıdır ve $x = 3$'te değer 0'dır. Çözüm kümesi $(-\infty, -1] \cup \{3\}$'tür.

(c) 0 kökünün kuvveti 2, 4 kökünün kuvveti 3'tür. İşaret $(4, \infty)$ üzerinde $+$, $(0, 4)$ üzerinde $-$ ve $(-\infty, 0)$ üzerinde $-$'dir. Çözüm kümesi $\{0\} \cup [4, \infty)$'dur.
:::

::: solution exr:sgn-quotient-basic
(a) Sıfırlar $-1$ ve 3'tür ve bölüm bu ikisinin arasında negatiftir. Çözüm kümesi $(-1, 3)$'tür.

(b) Sıfırlar $-\frac{1}{2}$ ve 2'dir. Bölüm $\left(-\infty, -\frac{1}{2}\right)$ üzerinde ve $(2, \infty)$ üzerinde pozitiftir, $-\frac{1}{2}$'de 0'dır. Çözüm kümesi $\left(-\infty, -\frac{1}{2}\right] \cup (2, \infty)$'dur.
:::

::: solution exr:sgn-abs-basic
(a) $-5 < x - 3 < 5$, yani $-2 < x < 8$. Çözüm kümesi $(-2, 8)$'dir.

(b) $2x + 1 \le -3$ ya da $2x + 1 \ge 3$, yani $x \le -2$ ya da $x \ge 1$. Çözüm kümesi $(-\infty, -2] \cup [1, \infty)$'dur.
:::

::: solution exr:sgn-domain-basic
(a) $x^2 - 9 = (x - 3)(x + 3) \ge 0$. En geniş tanım kümesi $(-\infty, -3] \cup [3, \infty)$'dur.

(b) $x - x^2 > 0$ olmalıdır, yani $x(1 - x) > 0$, ya da $x(x - 1) < 0$. En geniş tanım kümesi $(0, 1)$'dir.
:::

::: solution exr:sgn-poly-cubic
(a) 1'deki değer 0'dır ve $x^3 - 7x + 6 = (x - 1)(x^2 + x - 6) = (x - 1)(x - 2)(x + 3)$. Sağdan sola işaretler $+$, $-$, $+$, $-$'dir. Çözüm kümesi $(-\infty, -3) \cup (1, 2)$'dir.

(b) Bölüm 9'a göre $2x^3 + 3x^2 - 8x + 3 = (x + 3)(2x - 1)(x - 1)$ olur. Sıfırlar $-3$, $\frac{1}{2}$ ve 1'dir, baş katsayı 2'dir. Çözüm kümesi $\left[-3, \frac{1}{2}\right] \cup [1, \infty)$'dur.
:::

::: solution exr:sgn-poly-quartic
$x^4 - 5x^2 + 4 = (x^2 - 1)(x^2 - 4) = (x + 2)(x + 1)(x - 1)(x - 2)$. Sağdan sola işaretler $+$, $-$, $+$, $-$, $+$'dır. Çözüm kümesi $[-2, -1] \cup [1, 2]$'dir.
:::

::: solution exr:sgn-no-root-factor
(a) $x^3 - 8 = (x - 2)(x^2 + 2x + 4)$ ve $x^2 + 2x + 4$ ifadesinin diskriminantı $4 - 16 < 0$'dır. @prop:sgn-no-root ile $x - 2 > 0$ olmalıdır. Çözüm kümesi $(2, \infty)$'dur.

(b) $x^4 + x^2 - 2 = (x^2 + 2)(x^2 - 1)$ ve $x^2 + 2 > 0$'dır. $(x - 1)(x + 1) \le 0$ olmalıdır. Çözüm kümesi $[-1, 1]$'dir.
:::

::: solution exr:sgn-rational-move
(a) Tanım kümesi $x \ne 2$'dir. $\frac{x + 1}{x - 2} - 3 = \frac{7 - 2x}{x - 2} \le 0$, yani $\frac{2x - 7}{x - 2} \ge 0$ elde ederiz. Çözüm kümesi $(-\infty, 2) \cup \left[\frac{7}{2}, \infty\right)$'dur.

(b) Tanım kümesi $x \ne 1$ ve $x \ne -2$'dir. Şunu elde ederiz:
$$ \frac{1}{x - 1} - \frac{2}{x + 2} = \frac{x + 2 - 2(x - 1)}{(x - 1)(x + 2)} = \frac{4 - x}{(x - 1)(x + 2)} < 0, $$
yani $\frac{x - 4}{(x - 1)(x + 2)} > 0$. $-2$, 1 ve 4 sıfırları farklıdır ve sağdan sola işaretler $+$, $-$, $+$, $-$'dir. Çözüm kümesi $(-2, 1) \cup (4, \infty)$'dur.
:::

::: solution exr:sgn-rational-repeated
Tanım kümesi $x \ne 0$ ve $x \ne 3$'tür. $x \ne 1$ için pay pozitiftir, bu yüzden bölüm $x(x - 3)$'ün işaretini taşır. Bu, $(-\infty, 0)$ üzerinde ve $(3, \infty)$ üzerinde pozitiftir. $x = 1$'de değer 0'dır, bu yüzden 1 de bir çözümdür. Çözüm kümesi $(-\infty, 0) \cup \{1\} \cup (3, \infty)$'dur. $x = 1$ çözümü kolayca gözden kaçar.
:::

::: solution exr:sgn-abs-two
$x \ge 1$ için toplam $2x + 1$'dir ve $2x + 1 < 5$ eşitsizliği $x < 2$ verir. $-2 \le x < 1$ için toplam $(1 - x) + (x + 2) = 3 < 5$'tir, bu yüzden bu $x$ değerlerinin hepsi çözümdür. $x < -2$ için toplam $-2x - 1$'dir ve $-2x - 1 < 5$ eşitsizliği $x > -3$ verir. Çözüm kümesi $(-3, 2)$'dir.
:::

::: solution exr:sgn-sqrt-ineq
(a) $x + 3 \ge 0$, $x - 3 > 0$ ve $x + 3 < (x - 3)^2$ olmalıdır. Son koşul $x^2 - 7x + 6 > 0$, ya da $(x - 1)(x - 6) > 0$'dır. $x > 3$ ile birlikte bu, $x > 6$ verir. Çözüm kümesi $(6, \infty)$'dur.

(b) $x < 2$ durumu: $4 - x \ge 0$ olmalıdır ve bu doğrudur. $x \ge 2$ durumu: $4 - x > (x - 2)^2$, yani $x^2 - 3x < 0$ olmalıdır, bu da $0 < x < 3$ verir. Bu durum $2 \le x < 3$ verir. Çözüm kümesi $(-\infty, 3)$'tür.
:::

::: solution exr:sgn-graphs-above
$x^3 - x^2 - 2x = x(x - 2)(x + 1) > 0$ eşitsizliğini çözeriz. Sağdan sola işaretler $+$, $-$, $+$, $-$'dir. Üçüncü dereceden polinom, $(-1, 0) \cup (2, \infty)$ üzerinde doğrunun yukarısındadır ve grafikler $x = -1$, 0 ve 2'de kesişir.
:::

::: solution exr:sgn-box-design
(a) Taban $24 - 2x$ ile $9 - 2x$ boyutlarındadır ve yükseklik $x$'tir. Kenarlar pozitif olmalıdır, bu yüzden $0 < x < 4.5$.

(b) $V(x) = 4x^3 - 66x^2 + 216x$ ve $2(x - 2)^2(2x - 25) = 2(2x^3 - 33x^2 + 108x - 100) = 4x^3 - 66x^2 + 216x - 200$.

(c) $0 < x < 4.5$ için $2x - 25$ çarpanı negatiftir ve $(x - 2)^2 \ge 0$'dır. Bu yüzden $V(x) \le 200$ olur ve eşitlik yalnızca $x = 2$ için sağlanır. En büyük hacim, $x = 2$ cm için 200 cm³'tür.
:::

::: solution exr:sgn-parameter
(a) $k^2 - 16 < 0$ ise @prop:par-sign ile değer her $x$ için pozitiftir. $k^2 - 16 \ge 0$ ise ikinci dereceden ifadenin bir kökü vardır ve orada değeri 0'dır. Demek ki cevap $-4 < k < 4$'tür.

(b) $k = 0$ için $x = 1$'deki değer $4 > 0$'dır. $k > 0$ için $x = 0$'daki değer $k > 0$'dır. $k < 0$ için kök olmamalıdır, yani $16 - 4k^2 < 0$, ya da $k^2 > 4$. O zaman @prop:par-sign ile değer $k$'nin işaretini taşır, bu da negatiftir. $-2 \le k < 0$ ise bir kök vardır ve değeri 0'dır. Demek ki cevap $k < -2$'dir.
:::

::: solution exr:sgn-means-apply
(a) $x = \frac{a}{b} > 0$ alın. O zaman @prop:sgn-reciprocal ile $\frac{a}{b} + \frac{b}{a} = x + \frac{1}{x} \ge 2$ olur ve eşitlik yalnızca $x = 1$ için, yani $a = b$ için sağlanır.

(b) $(x - 2)^2(x + 4) = (x^2 - 4x + 4)(x + 4) = x^3 - 12x + 16$. $x > 0$ için şu eşitsizlik vardır:
$$ x^2 + \frac{16}{x} - 12 = \frac{x^3 - 12x + 16}{x} = \frac{(x - 2)^2(x + 4)}{x} \ge 0, $$
çünkü $(x - 2)^2$, $x + 4$ ve $x$ çarpanlarının üçü de negatif değildir ve $x > 0$'dır. Eşitlik yalnızca $x = 2$ için sağlanır.
:::

::: solution exr:sgn-abs-quadratic
İpucu. $x \le 0$ ise $3x \le 0 \le \lvert x^2 - 4 \rvert$ olur, bu yüzden çözüm yoktur. $x > 0$ için @prop:abs-basic, $-3x < x^2 - 4 < 3x$ verir. Sağ kısım $(x - 4)(x + 1) < 0$, sol kısım $(x + 4)(x - 1) > 0$'dır. $x > 0$ ile birlikte çözüm kümesi $(1, 4)$'tür.
:::

::: solution exr:sgn-sum-fractions
İpucu. Ortak payda $x(x - 1)(x - 2)$ ile toplam şudur:
$$ \frac{(x - 1)(x - 2) + x(x - 2) + x(x - 1)}{x(x - 1)(x - 2)} = \frac{3x^2 - 6x + 2}{x(x - 1)(x - 2)}. $$
Payın kökleri $1 \pm \frac{\sqrt{3}}{3}$'tür, yaklaşık 0.42 ve 1.58. $0 < 1 - \frac{\sqrt{3}}{3} < 1 < 1 + \frac{\sqrt{3}}{3} < 2$ olduğundan beş sıfır birbirinden farklıdır; sabit çarpan 3'tür. @prop:sgn-rational ve @cor:sgn-alternate ile çözüm kümesi şudur:
$$ \left(0, 1 - \tfrac{\sqrt{3}}{3}\right) \cup \left(1, 1 + \tfrac{\sqrt{3}}{3}\right) \cup (2, \infty). $$
:::

::: solution exr:sgn-three-means
İpucu. (a) İki tarafı da açın; her biri $a^3 + b^3 + c^3 - 3abc$ eder.

(b) $a, b, c \ge 0$ için (a)'nın sağ tarafındaki iki çarpan da negatif değildir. $a^3 = u$, $b^3 = v$ ve $c^3 = w$ alınca $u + v + w \ge 3\sqrt[3]{uvw}$ elde ederiz. Eşitlik yalnızca $u = v = w$ olduğunda sağlanır.

(c) $0 < x < 6$ için $4x$, $12 - 2x$ ve $12 - 2x$ sayıları pozitiftir ve toplamları 24'tür. (b)'ye göre çarpımları en çok $8^3 = 512$'dir. Bu yüzden $x(12 - 2x)^2 \le \frac{512}{4} = 128$ olur. Eşitlik $4x = 12 - 2x$ olduğunda, yani $x = 2$ için sağlanır.
:::
