---
title: Çözümler
source: content/S17-functions-and-graphs/06-inverse/solutions.md
source_hash: "e3ff7087"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:finv-one-to-one
1. $5 - 3x$ birebirdir: $5 - 3x_1 = 5 - 3x_2$ eşitliğinden $x_1 = x_2$ çıkar. $x^2 - 2x$ birebir değildir: 0 ve 2 ikisi de 0 verir. $\frac{2}{x + 4}$ birebirdir: payı 2 olan eşit kesirlerin paydaları da eşittir, bu yüzden $x_1 + 4 = x_2 + 4$. $|x - 1|$ birebir değildir: 0 ve 2 ikisi de 1 verir.
2. Parabolü tepe noktası biçiminde $y = a(x - p)^2 + q$ olarak yazın. $p - 1$ ve $p + 1$ girdilerinin ikisi de $a + q$ verir. Bu yüzden $y = a + q$ yatay doğrusu grafikle iki noktada kesişir.
3. $2 \le x_1 < x_2$ olsun. O zaman $0 \le x_1 - 2 < x_2 - 2$ olur. @prop:finv-square-increasing gereği $(x_1 - 2)^2 < (x_2 - 2)^2$.
:::

::: answer chk:finv-inverse
1. $y = \frac{x - 4}{3}$ denklemini çözün: $x = 3y + 4$. Yani $f^{-1}(x) = 3x + 4$. Kontrol edin: $f^{-1}(f(x)) = 3 \cdot \frac{x - 4}{3} + 4 = x$ ve $f(f^{-1}(x)) = \frac{3x + 4 - 4}{3} = x$.
2. $y(x + 2) = 3x$ eşitliğinden $x(3 - y) = 2y$ bulunur. $y = 3$ için bu $0 = 6$ der, yani 3 bir çıktı değildir. $y \ne 3$ için $x = \frac{2y}{3 - y}$ olur ve bu sayı hiçbir zaman $-2$ olmaz, yani tanım kümesindedir. $f$ fonksiyonunun görüntü kümesi $y \ne 3$ olan bütün sayılardır ve $x \ne 3$ için $f^{-1}(x) = \frac{2x}{3 - x}$ olur.
3. $f^{-1}(7) = 2$, $f^{-1}(-1) = 5$ ve $f\big(f^{-1}(7)\big) = f(2) = 7$.
:::

::: answer chk:finv-mirror
1. $(2, 0)$, $(3, 1)$ ve $(11, 3)$.
2. $f(x) = 4x - 2$. $f^{-1}$ fonksiyonunun grafiğinin eğimi $\frac14$ olur ve grafik $(-2, 0)$ noktasından geçer. $y = 4x - 2$ denklemini çözün: $f^{-1}(x) = \frac{x + 2}{4}$.
3. $f$ artandır, tıpkı @ex:finv-sum-increasing içindeki gibi. @prop:finv-meet gereği grafikler yalnızca $f(a) = a$ olan yerde kesişir, yani $a^3 - 8 = 0$. Böylece $a = 2$ olur ve nokta $(2, 2)$'dir.
:::

::: answer chk:finv-restrict
1. $x \ge -1$ için $y = (x + 1)^2$ denklemini çözün: $x + 1 = \sqrt y$. Yani $x \ge 0$ için $f^{-1}(x) = \sqrt x - 1$.
2. $f(x) = (x + 3)^2 - 4$. $x \le -3$ için $x + 3 = -\sqrt{y + 4}$ olur. Yani $x \ge -4$ için $f^{-1}(x) = -3 - \sqrt{x + 4}$.
3. $(-\infty, 0]$ aralığı. Orada $|x| = -x$ olur, görüntü kümesi $[0, \infty)$ olur ve $y = -x$ denkleminden $x = -y$ bulunur.
:::

::: answer chk:finv-rules
1. $f = s_7 \circ m_{1/4}$: 4'e bölün, sonra 7 ekleyin. Ters çevrilmiş dizi $m_4 \circ s_{-7}$ olur: 7 çıkarın, sonra 4 ile çarpın. Yani $f^{-1}(x) = 4(x - 7) = 4x - 28$.
2. $(g \circ f)(x) = 2x^3 - 1$ ve $(g \circ f)^{-1} = f^{-1} \circ g^{-1}$ eşitliği $\sqrt[3]{\frac{x + 1}{2}}$ verir. $(f \circ g)(x) = (2x - 1)^3$ ve $(f \circ g)^{-1} = g^{-1} \circ f^{-1}$ eşitliği $\frac{\sqrt[3]{x} + 1}{2}$ verir.
3. $f(f(x)) = 6 - (6 - x) = x$. Grafik, $6 - x = x$ olan yerde, yani $(3, 3)$ noktasında $y = x$ doğrusuyla kesişir.
:::

## Alıştırmalar

::: solution exr:finv-test
(a) Birebirdir: $4 - 7x_1 = 4 - 7x_2$ eşitliğinden $x_1 = x_2$ çıkar.

(b) Birebir değildir: $f(1) = f(-1) = 2$.

(c) Birebir değildir: $f(0) = f(1) = 0$.

(d) Birebirdir: $\frac{1}{x_1 + 2} = \frac{1}{x_2 + 2}$ eşitliğinden $x_1 + 2 = x_2 + 2$ çıkar.

(e) Birebir değildir: $|1| = |-1|$.

(f) Birebirdir: $\sqrt{x_1} = \sqrt{x_2}$ eşitliğinin iki tarafının karesini alınca $x_1 = x_2$ çıkar.
:::

::: solution exr:finv-formula
(a) $y = 5x - 2$ eşitliğinden bütün gerçek $x$ için $f^{-1}(x) = \frac{x + 2}{5}$ bulunur.

(b) Bütün gerçek $x$ için $f^{-1}(x) = 3x - 4$.

(c) $x^3 = y + 8$ eşitliğinden bütün gerçek $x$ için $f^{-1}(x) = \sqrt[3]{x + 8}$ bulunur.

(d) $y - 2 = \frac1x$. $\frac1x \ne 0$ olduğundan 2 çıktısı oluşmaz. $y \ne 2$ için $x = \frac{1}{y - 2}$ olur. Yani $x \ne 2$ için $f^{-1}(x) = \frac{1}{x - 2}$.
:::

::: solution exr:finv-table
(a) $f$ tablosunu alt satırdan üst satıra doğru okuyun.

| $x$ | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| $f^{-1}(x)$ | 3 | 5 | 4 | 1 | 2 |

Böylece $f^{-1}\big(f^{-1}(1)\big) = f^{-1}(3) = 4$.

(b) $g(1) = g(3) = 2$ olduğundan $g$ birebir değildir. 2 çıktısının iki girdisi vardır ve $g^{-1}(2)$ tanımlanamaz. Ayrıca 4, $g$ fonksiyonunun bir çıktısı değildir.
:::

::: solution exr:finv-values
$f$ fonksiyonu artandır, çünkü küp artandır. Bu yüzden her değerin tek bir girdisi vardır. $2x^3 + 1 = 17$ eşitliğinden $x^3 = 8$ çıkar, yani $f^{-1}(17) = 2$. Aynı biçimde $f^{-1}(1) = 0$, $f^{-1}(-15) = -2$ ve $f^{-1}(-53) = -3$.
:::

::: solution exr:finv-graph-points
(a) Koordinatları değiştirin: $(-3, -2)$, $(1, 0)$, $(4, 1)$ ve $(5, 3)$. $f(1) = 4$ olduğundan $f^{-1}(4) = 1$.

(b) @thm:finv-mirror gereği $f^{-1}$ grafiğinin her noktası, $f$ grafiğindeki bir noktanın $y = x$ doğrusuna göre yansımasıdır.
:::

::: solution exr:finv-kelvin
(a) $C = K - 273.15$. Ters fonksiyon $K \mapsto K - 273.15$ fonksiyonudur.

(b) $100 + 273.15 = 373.15$ kelvin. 0 kelvin de $0 - 273.15 = -273.15$ Celsius derecedir.
:::

::: solution exr:finv-fraction
$y(x + 3) = 2x - 1$ eşitliğinden $x(y - 2) = -1 - 3y$ bulunur. $y = 2$ için bu $0 = -7$ der, yani 2 bir çıktı değildir. $y \ne 2$ için
$$ x = \frac{3y + 1}{2 - y}. $$
Bu sayı hiçbir zaman $-3$ olmaz, yani tanım kümesindedir. Böylece $x \ne 2$ için $f^{-1}(x) = \frac{3x + 1}{2 - x}$. $f$ fonksiyonunun görüntü kümesi $y \ne 2$ olan bütün sayılardır. $f^{-1}$ fonksiyonunun görüntü kümesi $f$ fonksiyonunun tanım kümesidir, yani $x \ne -3$ olan bütün sayılar. Kontrol edin: $f(0) = -\frac13$ ve $f^{-1}\big(-\frac13\big) = \frac{-1 + 1}{2 + 1/3} = 0$.
:::

::: solution exr:finv-restrict
(a) $x^2 + 6x = (x + 3)^2 - 9$.

(b) Her kısıtlamanın görüntü kümesi $[-9, \infty)$ aralığıdır. $(x + 3)^2 = y + 9$ eşitliğinden: $[-3, \infty)$ üzerinde $x + 3 = \sqrt{y + 9}$, yani $f^{-1}(x) = -3 + \sqrt{x + 9}$. $(-\infty, -3]$ üzerinde $x + 3 = -\sqrt{y + 9}$, yani $f^{-1}(x) = -3 - \sqrt{x + 9}$. İki ters fonksiyonun da tanım kümesi $[-9, \infty)$ aralığıdır.

(c) $f^{-1}(16) = -3 + \sqrt{25} = 2$. Kontrol edin: $f(2) = 4 + 12 = 16$ ve $2 \ge -3$.
:::

::: solution exr:finv-increasing
(a) Küp artandır, tıpkı @ex:finv-sum-increasing içindeki gibi, $3x$ de artandır. $x_1 < x_2$ olsun. O zaman $x_1^3 < x_2^3$ ve $3x_1 < 3x_2$ olur. Toplayın: $f(x_1) < f(x_2)$.

(b) $f(1) = 4$, $f(2) = 14$ ve $f(-3) = -36$. Yani $f^{-1}(4) = 1$, $f^{-1}(14) = 2$ ve $f^{-1}(-36) = -3$.

(c) @prop:finv-meet gereği grafikler yalnızca $f(a) = a$ olan yerde kesişir: $a^3 + 2a = 0$, yani $a(a^2 + 2) = 0$. $a^2 + 2 > 0$ olduğundan $a = 0$. Tek ortak nokta $(0, 0)$'dır.
:::

::: solution exr:finv-compose
(a) $(g \circ f)(x) = (2x + 1)^3$. $y = (2x + 1)^3$ denklemini çözün: $2x + 1 = \sqrt[3]{y}$, yani $(g \circ f)^{-1}(x) = \frac{\sqrt[3]{x} - 1}{2}$. @thm:finv-composite ile: $f^{-1}(x) = \frac{x - 1}{2}$ ve $g^{-1}(x) = \sqrt[3]{x}$, yani $f^{-1}\big(g^{-1}(x)\big) = \frac{\sqrt[3]{x} - 1}{2}$. İki cevap aynıdır.

(b) $(f \circ g)(x) = 2x^3 + 1$ ve $(f \circ g)^{-1}(x) = g^{-1}\big(f^{-1}(x)\big) = \sqrt[3]{\frac{x - 1}{2}}$.
:::

::: solution exr:finv-self
(a) $x \ne 3$ için
$$ 3f(x) + 4 = \frac{3(3x + 4) + 4(x - 3)}{x - 3} = \frac{13x}{x - 3}, \qquad f(x) - 3 = \frac{(3x + 4) - 3(x - 3)}{x - 3} = \frac{13}{x - 3}. $$
İkinci kesir hiçbir zaman 0 olmaz, bu yüzden $f(x) \ne 3$ ve $f(f(x))$ tanımlıdır. Bölün: $f(f(x)) = x$. @prop:finv-self gereği $f^{-1} = f$.

(b) $g$ kendi tersiyse $g(g(0)) = 0$ olur. Burada $g(0) = -\frac12$ ve $g\big(-\frac12\big) = \frac{1 - k/2}{-5/2} = \frac{k - 2}{5}$. Yani $k = 2$. $k = 2$ için (a) maddesindeki hesap $2g(x) + 1 = \frac{5x}{x - 2}$ ve $g(x) - 2 = \frac{5}{x - 2}$ verir, bu yüzden $g(g(x)) = x$.
:::

::: solution exr:finv-meet
(a) $x^2$ fonksiyonu $[0, \infty)$ üzerinde artandır, bu yüzden @prop:finv-meet uygulanır. $x^2 = x$ eşitliğinden $x = 0$ ya da $x = 1$ bulunur. Ortak noktalar $(0, 0)$ ve $(1, 1)$'dir.

(b) Fonksiyon $[0, \infty)$ üzerinde artandır. $x^2 + 1 = x$ denkleminin diskriminantı $1 - 4 < 0$'dır, yani denklemin çözümü yoktur. @prop:finv-meet gereği iki grafik kesişmez. Resimde $f$ grafiği $y = x$ doğrusunun yukarısında, $f^{-1}$ grafiği altında kalır.
:::

::: solution exr:finv-moved
(a) $y - 1 = (x - 2)^3$ eşitliğinden $x = 2 + \sqrt[3]{y - 1}$ bulunur. Yani $g^{-1}(x) = \sqrt[3]{x - 1} + 2$.

(b) Burada $f(x) = x^3$, $h = 2$ ve $k = 1$. @ex:finv-moved, $g^{-1}(x) = f^{-1}(x - 1) + 2 = \sqrt[3]{x - 1} + 2$ verir, cevap aynıdır.

(c) $y = \sqrt[3]{x}$ grafiğinin 1 birim sağa ve 2 birim yukarı ötelenmiş hâli.
:::

::: solution exr:finv-disc
(a) Yarıçap hiçbir zaman negatif olmaz. $[0, \infty)$ üzerinde alan artandır, bu yüzden $A$ orada birebirdir. $r \ge 0$ için $A = \pi r^2$ eşitliğinden $A \ge 0$ olmak üzere $r = \sqrt{A / \pi}$ bulunur.

(b) $r = \sqrt{50/\pi} \approx 3.99$ cm.
:::

::: solution exr:finv-mobius
İpucu. (a) $y(cx + d) = ax + b$ denklemini $x$ için çözün ve $y = \frac ac$ değerinin bir çıktı olmadığını gösterin. (b) $f^{-1} = f$ eşitliği, izin verilen bütün $x$ için $(dx - b)(cx + d) = (ax + b)(-cx + a)$ demektir. Açın ve $x^2$ katsayılarını karşılaştırın: $c(a + d) = 0$, yani $a + d = 0$. Tersine, $d = -a$ yazarsanız $f^{-1}(x) = \frac{-ax - b}{-cx + a} = \frac{ax + b}{cx - a} = f(x)$ olur. (c) Burada her $x \ne -2$ için $\frac{2x + 4}{x + 2} = 2$ olur. Fonksiyon sabittir ve tersi yoktur.
:::

::: solution exr:finv-root-sum
İpucu. (a) Hem $x$ hem $\sqrt x$ artandır. (c) maddesine göre her $y \ge 0$ bir çıktıdır. (b) $f(4) = 6$ ve $f(9) = 12$. (c) $u = \sqrt x \ge 0$ alarak $u^2 + u = y$ denklemini çözün. $u \ge 0$ olan kök $u = \frac{-1 + \sqrt{1 + 4y}}{2}$ olur, yani $f^{-1}(x) = \left(\frac{-1 + \sqrt{1 + 4x}}{2}\right)^2$.
:::

::: solution exr:finv-pieces
İpucu. (a) Üç durumu kontrol edin: iki girdi de en çok 1, iki girdi de 1'den büyük ve $x_1 \le 1 < x_2$. Son durumda $f(x_1) \le 2 < f(x_2)$ olur. (b) İlk parçanın görüntü kümesi $(-\infty, 2]$, ikinci parçanın görüntü kümesi $(2, \infty)$'dur. Yani $x \le 2$ için $f^{-1}(x) = \frac x2$ ve $x > 2$ için $f^{-1}(x) = x - 1$.
:::

::: solution exr:finv-one-sided
İpucu. (a) $x \ge 0$ için $(\sqrt x)^2 = x$. (b) $f(g(-1)) = \sqrt{1} = 1$. (c) @prop:finv-check için $g$ fonksiyonunun tanım kümesinin $f$ fonksiyonunun görüntü kümesi, yani $[0, \infty)$ olması gerekir. Ters fonksiyon, $g$ fonksiyonunun $[0, \infty)$ üzerindeki kısıtlamasıdır. (d) @prop:finv-check ispatındaki gibi, $f(x_1) = f(x_2)$ eşitliğine $g$ uygulayın.
:::

::: solution exr:finv-cubic
İpucu. (a) $(x + 1)^3 = x^3 + 3x^2 + 3x + 1$, yani $f(x) = (x + 1)^3 + 4$. (b) $f$, ötelenmiş küptür ve $f^{-1}(x) = \sqrt[3]{x - 4} - 1$. (c) $f^{-1}(12) = 1$ ve $f^{-1}(4) = -1$.
:::

::: solution exr:finv-herschel
İpucu. (a) $n$ üzerinden tümevarım kullanın. @thm:finv-composite gereği $(f^{n + 1})^{-1} = (f \circ f^n)^{-1} = (f^n)^{-1} \circ f^{-1}$ olur ve birleşme özelliği $(f^{-1})^n \circ f^{-1} = (f^{-1})^{n + 1}$ verir. (b) $f \circ f^{-1} = \mathrm{id}$ çiftlerini birer birer sadeleştirin. (c) Burada $f^{-1}(x) = \frac{x - 1}{2}$, yani $f(x) + 1 = 2(x + 1)$ ve $f^{-1}(x) + 1 = \frac{x + 1}{2}$. Her yönde tümevarım kullanın ya da hem $f$ hem $f^{-1}$ için, ikisinin de sabit noktası $-1$ olmak üzere, @thm:fcomp-linear-iterate uygulayın. (d) $f(\frac{1}{f(2)}) = f(\frac14) = \frac12 \ne 2$. $f \circ f^{-1} = f^0 = \mathrm{id}$ kuralı bozulur.
:::
