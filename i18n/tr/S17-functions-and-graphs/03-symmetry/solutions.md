---
title: Çözümler
source: content/S17-functions-and-graphs/03-symmetry/solutions.md
source_hash: "7fdfae83"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:eo-even
1. $3x^2 - 5$ çifttir. $x^2 - x$ çift değildir: $f(1) = 0$ ve $f(-1) = 2$. $\frac{2}{x^4 + 1}$ çifttir. $\sqrt x$ çift değildir, çünkü tanım kümesi $[0, \infty)$ simetrik değildir. $\sqrt{9 - x^2}$ ifadesinin tanım kümesi $[-3, 3]$ simetriktir ve ifade çifttir.
2. $f(-4) = f(4) = -7$ ve $f(1) = f(-1) = 2$.
3. $(-3, 5)$ ve $(2, 0)$.
4. $\mathbb{R}$ üzerinde evet: $f(-x) = 6 = f(x)$. $[0, 1]$ üzerinde hayır: tanım kümesi simetrik değildir.
:::

::: answer chk:eo-odd
1. $5x^3 - x$ tektir. $x^3 + x^2$ ne tektir ne çifttir: $f(1) = 2$ ve $f(-1) = 0$. $\frac{x}{x^2 - 4}$, simetrik olan $x \ne \pm2$ tanım kümesinde tektir. $x^3 - 2$ tek değildir, çünkü $f(0) = -2 \ne 0$. $\frac1x$ tektir.
2. $f(-3) = -4$. Tanım kümesinde 0 varsa @prop:eo-odd-zero uyarınca $f(0) = 0$ olur.
3. $(2, -5)$.
4. $f(-x) = (-x)|-x| = -x|x| = -f(x)$, yani $f$ tek fonksiyondur.
:::

::: answer chk:eo-algebra
1. $x^7 - 3x$ tektir ve $x^4 + x^2 - 1$ çifttir (@prop:eo-polynomial). $x^5 + 1$ ne tektir ne çifttir: $f(0) = 1$ ve $f(1) = 2 \ne f(-1) = 0$. $\frac{x^2}{x^4 + 1}$, çiftin çifte bölümüdür, yani çifttir. $\frac{x^3}{x^2 - 1}$, tekin çifte bölümüdür, yani $x \ne \pm1$ tanım kümesinde tektir.
2. $f^2$ iki tek fonksiyonun çarpımıdır, bu yüzden çifttir. $g^2$ çifttir ve $f g^2$, tek ile çiftin çarpımıdır, yani tektir.
3. Bütün üsler çifttir, bu yüzden fonksiyon @prop:eo-polynomial uyarınca çifttir ve grafiği @thm:eo-even-graph uyarınca $y$ eksenine göre simetriktir.
4. $f(-x) = -x^3 + ax^2 - x$ ve $-f(x) = -x^3 - ax^2 - x$. Bunlar, ancak ve ancak her $x$ için $2ax^2 = 0$ ise her $x$ için eşittir. $x = 1$ ile bu $a = 0$ verir ve $a = 0$ koşulu sağlar. Demek ki $a = 0$.
:::

::: answer chk:eo-split
1. $E(x) = 2x^4 - 3$ ve $O(x) = -x^3 + 5x$.
2. $(x - 2)^2 = x^2 - 4x + 4$, bu yüzden $E(x) = x^2 + 4$ ve $O(x) = -4x$.
3. $E(3) = \frac{10 + 4}{2} = 7$, $O(3) = \frac{10 - 4}{2} = 3$, $E(-3) = E(3) = 7$ ve $O(-3) = -O(3) = -3$.
4. $O(x) = \frac12\left(\frac{1}{x + 2} - \frac{1}{2 - x}\right) = \frac12 \cdot \frac{(2 - x) - (x + 2)}{4 - x^2} = \frac{-x}{4 - x^2}$.
:::

::: answer chk:eo-centres
1. $f(t - 3) = (t - 3)^2 + 6(t - 3) + 2 = t^2 - 7$ çifttir. @thm:eo-line ile $m = -3$ alınca grafik $x = -3$ doğrusuna göre simetriktir.
2. Burada $p = 3$, bu yüzden $m = -1$ ve $f(-1) = -1 + 3 = 2$. Merkez $(-1, 2)$'dir.
3. $m = 1$ ve $t = 4$ ile: $f(-3) = f(5) = 7$.
4. $f(1 - t) + f(1 + t) = 4$. $t = 3$ ile: $f(-2) + f(4) = 4$, bu yüzden $f(-2) = 4$. $t = 0$ ile: $2f(1) = 4$, bu yüzden $f(1) = 2$.
:::

## Alıştırmalar

::: solution exr:eo-classify
(a) Çift: bütün üsler çifttir. (b) Tek: bütün üsler tektir. (c) Ne tek ne çift: $f(1) = 2$ ve $f(-1) = 0$, yani $f(-1) \ne f(1)$ ve $f(-1) \ne -f(1)$. (d) Çift: sabit fonksiyon için $f(-x) = 7 = f(x)$. (e) $x \ne 0$ tanım kümesinde tek. (f) Ne tek ne çift: $f(0) = 1 \ne 0$, bu yüzden tek değildir ve $f(1) = 2 \ne f(-1) = 0$, bu yüzden çift değildir.
:::

::: solution exr:eo-values
$f(-2) = 5$, $f(3) = -1$, $g(-2) = -5$, $g(3) = 1$ ve $g(0) = 0$.
:::

::: solution exr:eo-complete
Çift: $x \le 0$ için köşeler $(0, 0)$, $(-1, 2)$ ve $(-3, -1)$'dir. Tek: köşeler $(0, 0)$, $(-1, -2)$ ve $(-3, 1)$'dir.
:::

::: solution exr:eo-sets
(a) Simetrik. (b) Değil: 2'yi içerir ama $-2$'yi içermez. (c) Değil: $-1$'i içerir ama 1'i içermez. (d) Simetrik. (e) Simetrik.
:::

::: solution exr:eo-points
(a) $(-1, 4)$, $(3, 2)$ ve $(-5, -1)$. (b) $(-1, -4)$, $(3, -2)$ ve $(-5, 1)$.
:::

::: solution exr:eo-pair
$f(1) = 1 - 1 - 1 + 2 = 1$ ve $f(-1) = -1 - 1 + 1 + 2 = 1$. Ama $f(2) = 4$ ve $f(-2) = -8 - 4 + 2 + 2 = -8$. Demek ki $f$ çift değildir.
:::

::: solution exr:eo-fractions
(a) $x \ne \pm3$ tanım kümesi simetriktir ve $\frac{-x}{(-x)^2 - 9} = -\frac{x}{x^2 - 9}$. Tek.

(b) Tanım kümesi $\mathbb{R}$'dir ve yalnızca çift kuvvetler görünür. Çift.

(c) Tanım kümesi $x \ne -1$ olan bütün $x$'lerdir. 1'i içerir ama $-1$'i içermez, bu yüzden simetrik değildir. Ne tek ne çift.

(d) Tanım kümesi $\mathbb{R}$'dir. $\frac{-x^3 + x}{x^2 + 4} = -\frac{x^3 - x}{x^2 + 4}$. Tek.
:::

::: solution exr:eo-roots
(a) İkisi de $4 - x^2 \ge 0$ ister, yani $-2 \le x \le 2$. $[-2, 2]$ tanım kümesi simetriktir.

(b) $f(-x) = \sqrt{4 - (-x)^2} = \sqrt{4 - x^2} = f(x)$ ve $g(-x) = -x\sqrt{4 - x^2} = -g(x)$.

(c) $f$'nin grafiğinin bir $(x, y)$ noktası için $y \ge 0$ ve $y^2 = 4 - x^2$ olur, yani $x^2 + y^2 = 4$. Noktanın orijine uzaklığı 2'dir. Grafik, merkezi $(0, 0)$ ve yarıçapı 2 olan çemberin üst yarısıdır. @thm:eo-even-graph ile söylendiği gibi $y$ eksenine göre simetriktir.
:::

::: solution exr:eo-split-ex
(a) $E(x) = x^4 - 5$ ve $O(x) = -3x^3 + 2x$.

(b) $(x + 3)^2 = x^2 + 6x + 9$, bu yüzden $E(x) = x^2 + 9$ ve $O(x) = 6x$.

(c) $E(x) = \frac12\left(\frac{1}{3 + x} + \frac{1}{3 - x}\right) = \frac{3}{9 - x^2}$ ve $O(x) = \frac12\left(\frac{1}{3 + x} - \frac{1}{3 - x}\right) = \frac{-x}{9 - x^2}$.

(d) $f(-x) = \frac{-x}{-x - 1} = \frac{x}{x + 1}$. Bu yüzden $E(x) = \frac12 \cdot \frac{x(x + 1) + x(x - 1)}{x^2 - 1} = \frac{x^2}{x^2 - 1}$ ve $O(x) = \frac12 \cdot \frac{x(x + 1) - x(x - 1)}{x^2 - 1} = \frac{x}{x^2 - 1}$. Kontrol: $\frac{x^2 + x}{x^2 - 1} = \frac{x(x + 1)}{(x - 1)(x + 1)} = \frac{x}{x - 1}$.
:::

::: solution exr:eo-axis-find
(a) $f(t + 5) = t^2 - 22$ çifttir, bu yüzden doğru $x = 5$'tir.

(b) $f(t - 2) = 2(t - 2)^2 + 8(t - 2) - 1 = 2t^2 - 9$ çifttir, bu yüzden doğru $x = -2$'dir.

(c) Kökler 1 ve 7'dir, orta noktaları 4'tür. $f(t + 4) = (t + 3)(t - 3) = t^2 - 9$ çifttir, bu yüzden doğru $x = 4$'tür.

(d) $x^4 - 8x^3 + 24x^2 - 32x + 20 = (x - 2)^4 + 4$. Bu yüzden $f(t + 2) = t^4 + 4$ çifttir ve doğru $x = 2$'dir.
:::

::: solution exr:eo-centre-find
(a) $p = -3$, bu yüzden $m = 1$ ve $f(1) = 0$. Merkez $(1, 0)$'dır.

(b) $p = 6$, bu yüzden $m = -2$ ve $f(-2) = -8 + 24 - 18 = -2$. Merkez $(-2, -2)$'dir.

(c) $m = -1$ ve $c = 2$ ile $g(t) = \frac5t$ tek fonksiyondur. Merkez $(-1, 2)$'dir.

(d) $2x - 1 = 2(x - 3) + 5$, bu yüzden $y = 2 + \frac{5}{x - 3}$. Merkez $(3, 2)$'dir.
:::

::: solution exr:eo-signs
(a) tek (b) tek (c) çift (d) çift (e) tek, çünkü $f^3 = f^2 \cdot f$ çift ile tekin çarpımıdır (f) çift (g) tek
:::

::: solution exr:eo-extremes
(a) $[-5, 0]$ içindeki $x$ için $f(x) = f(-x)$ olur ve $-x$, $[0, 5]$ içindedir. Bu yüzden $f$, $[-5, 5]$ üzerinde $[0, 5]$ üzerindeki değerlerin aynısını alır. En büyük değer 8'dir ve $x = 3$ ile $x = -3$'te alınır. En küçük değer 1'dir ve yalnızca $x = 0$'da alınır.

(b) $[0, 5]$ üzerinde değerler $[-2, 6]$ içindedir. $[-5, 0]$ içindeki $x$ için $g(x) = -g(-x)$ olur, bu yüzden orada değerler $[-6, 2]$ içindedir. $[-5, 5]$ üzerindeki en büyük değer 6'dır ve $x = 4$'te alınır. En küçük değer $-6$'dır ve $x = -4$'te alınır.
:::

::: solution exr:eo-of-square
(a) $\mathbb{R}$ tanım kümesi simetriktir ve $f(-x) = h\big((-x)^2\big) = h(x^2) = f(x)$.

(b) $h(u) = \sqrt{u + 1}$ ve $h(u) = (u - 3)^3$ kullanın.

(c) $f(x) = x^2(x + 2)^2$ alın. O zaman $f(t - 1) = (t - 1)^2(t + 1)^2 = (t^2 - 1)^2$ çifttir. @thm:eo-line ile $m = -1$ alınca grafik $x = -1$ doğrusuna göre simetriktir.
:::

::: hint exr:eo-compose
(a) $f\big(g(-x)\big) = f\big(g(x)\big)$. (b) $f\big(g(-x)\big) = f\big(-g(x)\big) = -f\big(g(x)\big)$. (c) Çift: $f\big(g(-x)\big) = f\big(-g(x)\big) = f\big(g(x)\big)$.
:::

::: hint exr:eo-two-symmetries
(a) $x = 1$ doğrusuna göre simetri $f(1 + s) = f(1 - s)$ verir. Bu yüzden $f(x + 2) = f\big(1 + (x + 1)\big) = f\big(1 - (x + 1)\big) = f(-x) = f(x)$. (b) Şimdi $f(1 + s) = -f(1 - s)$ olur ve $f$ tek fonksiyondur. Bu yüzden $f(x + 2) = -f(-x) = f(x)$.
:::

::: hint exr:eo-general-cubic
$F(x) = x^3 + \frac ba x^2 + \frac ca x + \frac da$ olsun, böylece fonksiyon $aF$ olur. @prop:eo-cubic-centre uyarınca $m = -\frac{b}{3a}$ ile $F(m - t) + F(m + t) = 2F(m)$. $a$ ile çarpın ve @thm:eo-centre kullanın.
:::

::: hint exr:eo-parabola-no-centre
$(m, k)$ bir merkez olsun. O zaman $g(t) = f(t + m) - k = at^2 + (2am + b)t + \big(f(m) - k\big)$ tek fonksiyondur, bu yüzden her $t$ için $g(t) + g(-t) = 2at^2 + 2\big(f(m) - k\big) = 0$ olur. $t = 0$ durumu $f(m) = k$ verir. Sonra $t = 1$ durumu $2a = 0$ verir ve bu yanlıştır.
:::

::: hint exr:eo-poly-converse
$p$ çift olsun. Tek kısmı $\frac{p(x) - p(-x)}{2}$ her $x$'te 0'dır. Bunu hesaplayın: bu, $p$'nin üssü tek sayı olan terimlerinden oluşan polinomdur. Bu bilgi uyarınca bütün katsayıları 0'dır.
:::

::: hint exr:eo-euler
(a) $f(x) + 2f(-x) = (E + O) + 2(E - O) = 3E - O$. $x^2 + x$ ifadesinin çift kısmı $x^2$, tek kısmı $x$'tir. Parçalar tek biçimde belirlendiği için (@thm:eo-split) $3E = x^2$ ve $-O = x$ olur. Bu yüzden $f(x) = \frac{x^2}{3} - x$. Kontrol: $\frac{x^2}{3} - x + 2\left(\frac{x^2}{3} + x\right) = x^2 + x$. (b) Denklem $(1 + a)E + (1 - a)O = h_E + h_O$ olur; burada $h_E$ ve $h_O$, $h$'nin kısımlarıdır. Bu yüzden $E = \frac{h_E}{1 + a}$ ve $O = \frac{h_O}{1 - a}$ olur ve bu ikili denklemi sağlar. (c) Sol taraf $2E$ çifttir. $h$ çiftse $f = \frac h2 + O$, $x$, $x^3$ ya da $5x$ gibi her tek $O$ fonksiyonu için bir çözümdür.
:::
