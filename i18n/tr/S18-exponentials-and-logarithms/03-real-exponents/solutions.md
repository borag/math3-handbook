---
title: Çözümler
source: content/S18-exponentials-and-logarithms/03-real-exponents/solutions.md
source_hash: "fd2ae41d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rexp-order
1. $0.6 < 0.65 < \frac{2}{3}$ ve $3 > 1$ olduğu için $3^{0.6} < 3^{0.65} < 3^{2/3}$ olur.
2. Taban $0.8$, 1'den küçüktür ve $\frac{1}{3} < \frac{1}{2}$ olduğu için $0.8^{1/3} > 0.8^{1/2}$ olur.
3. $9^r = 3^{2r} = 3^{-1/2}$ olduğundan $2r = -\frac{1}{2}$ ve $r = -\frac{1}{4}$ olur.
4. $c = b^{1/3}$ olsun. $c \le 1$ ise $c^3 \le 1$ olur. Ama $c^3 = b > 1$. Demek ki $c > 1$ olur.
:::

::: answer chk:rexp-squeeze
1. $2^{1.7} < 2^{\sqrt{3}} < 2^{1.8}$, yani $3.249 < 2^{\sqrt{3}} < 3.482$.
2. $9^{1/2} - 1 = 2$ ve $\frac{9 - 1}{2} = 4$ olur, ayrıca $2 \le 4$.
3. $\frac{3}{10^6} = 0.000003$'ten küçük.
4. $u < v$ olan iki sayı bütün aralıklarda bulunsaydı, her genişlik en az $v - u$ olurdu. Ama genişlikler her pozitif sayıdan daha küçük olur.
:::

::: answer chk:rexp-laws
1. $5^{\sqrt{3} + 2 - \sqrt{3}} = 5^2 = 25$ ve $7^{\sqrt{2} \cdot \sqrt{8}} = 7^{4} = 2401$.
2. $4^{\pi} = 2^{2\pi}$ olduğundan $\frac{4^{\pi}}{2^{\pi}} = 2^{2\pi - \pi} = 2^{\pi}$.
3. Kuvvetin kuvveti kuralına göre $\left(3^{\sqrt{2}}\right)^2 = 3^{2\sqrt{2}}$.
4. Örneğin $1.4143$ ve $1.4145$. $1.4143^2 = 2.00024\ldots > 2$ olduğu için ikisi de $\sqrt{2}$'nin üstündedir.
:::

::: answer chk:rexp-bases
1. $\left(\frac{1}{3}\right)^{\pi} = 3^{-\pi}$. Taban $\frac{1}{3}$, 1'den küçüktür ve $\pi > 3$ olduğu için $\left(\frac{1}{3}\right)^{\pi} < \left(\frac{1}{3}\right)^3$.
2. $(0, 1)$ ve $(-1, 2)$ grafiğin üzerindedir. $(1, 2)$ noktası grafikte değildir, çünkü $\left(\frac{1}{2}\right)^1 = \frac{1}{2}$.
3. $\sqrt[3]{-2} \approx -1.26$, eksenin altındadır. $\left(\sqrt[3]{-2}\right)^2 \approx 1.59$, yukarısındadır. $(-2)^1 = -2$, aşağısındadır.
4. $\sqrt{2}$'ye yakın ve paydası tek sayı olan üslerde $-3$'ün kuvvetlerinin bir bölümü $3^{\sqrt{2}}$'ye, bir bölümü $-3^{\sqrt{2}}$'ye yaklaşır; bu yüzden sıkıştırma olmaz. @prop:rexp-no-negative önermesindeki gibi üs kuralları da bozulurdu.
:::

::: answer chk:rexp-compare
1. $5^{30} = 125^{10}$ ve $2^{70} = 128^{10}$ olduğundan $2^{70}$ daha büyüktür.
2. $0.5^{-\sqrt{2}} = 2^{\sqrt{2}}$ ve $0.5^{-1.5} = 2^{1.5}$. $\sqrt{2} < 1.5$ olduğu için $0.5^{-1.5}$ daha büyüktür.
3. $\sqrt{2}^{\,2} = 2 = 2^1$ ve $\sqrt{2} > 1$ olduğu için $2^{\sqrt{2}}$ daha büyüktür.
4. $4 < 5 < 9$ olduğundan $2 < \sqrt{5} < 3$ ve $3^2 < 3^{\sqrt{5}} < 3^3$.
:::

## Alıştırmalar

::: solution exr:rexp-order-list
Üsler $-0.5 < \frac{1}{4} < 0.3 < \frac{1}{3}$ ve taban 4, 1'den büyüktür. Bu yüzden $4^{-0.5} < 4^{1/4} < 4^{0.3} < 4^{1/3}$.
:::

::: solution exr:rexp-order-small
Taban 1'den küçüktür, bu yüzden daha büyük üs daha küçük kuvveti verir: $\left(\frac{2}{3}\right)^{1.5} < \left(\frac{2}{3}\right)^{0.5} < \left(\frac{2}{3}\right)^{0} < \left(\frac{2}{3}\right)^{-1}$.
:::

::: solution exr:rexp-solve-rational
İki tarafı da tek bir tabanla yazın ve @prop:rexp-equal önermesini kullanın. (a) $2^{2r} = 2^3$, yani $r = \frac{3}{2}$. (b) $3^{3r} = 3^{-1}$, yani $r = -\frac{1}{3}$. (c) $2^{-r} = 2^4$, yani $r = -4$. (d) $10^{2r} = 10^{-3}$, yani $r = -\frac{3}{2}$.
:::

::: solution exr:rexp-squeeze-three
$5^{1.7} \approx 15.43$ ve $5^{1.8} \approx 18.12$, genişlik $2.69$. Sonra $5^{1.73} \approx 16.19$ ve $5^{1.74} \approx 16.45$, genişlik $0.26$.
:::

::: solution exr:rexp-simplify
(a) $4^0 = 1$. (b) $3^{5} = 243$. (c) $\left(\frac{6}{2}\right)^{\pi} = 3^{\pi}$. (d) $2^{(\sqrt{2} + 1)(\sqrt{2} - 1)} = 2^{2 - 1} = 2$.
:::

::: solution exr:rexp-graph-points
$\left(\frac{1}{3}\right)^{-1} = 3$, $\left(\frac{1}{3}\right)^{2} = \frac{1}{9}$ ve $\left(\frac{1}{3}\right)^{1/2} = \frac{1}{\sqrt{3}} = \frac{\sqrt{3}}{3}$. Yani $(0, 0)$ dışındaki bütün noktalar grafiğin üzerindedir. 0'da değer 1'dir.
:::

::: solution exr:rexp-same-exponent
(a) $4^{\sqrt{2}}$, çünkü $\sqrt{2} > 0$ ve $4 > 3$. (b) $0.7^{-\pi}$, çünkü üs negatiftir ve $0.7 < 0.8$. (c) $5^{0.3}$, çünkü taban 1'den büyüktür ve $0.3 > -0.3$.
:::

::: solution exr:rexp-races
(a) $2^{300} = 8^{100}$ ve $3^{200} = 9^{100}$ olduğundan $3^{200}$ daha büyüktür. (b) $5^{40} = 25^{20}$ ve $3^{60} = 27^{20}$ olduğundan $3^{60}$ daha büyüktür. (c) $2^{\sqrt{8}} = 2^{2\sqrt{2}}$ ve $4^{\sqrt{2}} = 2^{2\sqrt{2}}$. İkisi eşittir.
:::

::: solution exr:rexp-roots-bases
$\sqrt{2}^{\,\sqrt{3}} = 2^{\sqrt{3}/2}$ ve $\sqrt{3}^{\,\sqrt{2}} = 3^{\sqrt{2}/2}$. Bunların kareleri $2^{\sqrt{3}}$ ve $3^{\sqrt{2}}$'dir. @ex:rexp-roots-race örneğine göre $3^{\sqrt{2}}$ daha büyüktür. Pozitif sayılarda karesi büyük olan sayı daha büyüktür. Demek ki $\sqrt{3}^{\,\sqrt{2}}$ daha büyüktür.
:::

::: solution exr:rexp-bound-check
(a) $n = 1, 2, 3, 4$ için sol taraf $2$, $0.732$, $0.442$ ve $0.316$, sağ taraf $2$, $1$, $0.667$ ve $0.5$ olur. (b) $10^{1/100} - 1 \le \frac{10 - 1}{100} = 0.09$.
:::

::: solution exr:rexp-width
Bir satırın üsleri $r$ ve $s = r + \frac{1}{10^k}$ olsun, $r < 1.5$. Genişliği, @prop:rexp-root-bound önermesine göre $3^r\left(3^{1/10^k} - 1\right) \le 3^{1.5} \cdot \frac{2}{10^k}$ olur. $3^{1.5} = 3\sqrt{3} < 5.2$ olduğundan genişlik $10.4/10^k$ sayısından, dolayısıyla $11/10^k$ sayısından da küçüktür. $k = 5$ için bu $0.00011 < 0.001$ olur, yani 5 ondalık basamak yeter.
:::

::: solution exr:rexp-solve-real
@prop:rexp-order-real önermesine göre iki farklı üs iki farklı kuvvet verir. (a) $4 \cdot 2^{\sqrt{3}} = 2^{2 + \sqrt{3}}$, yani $x = 2 + \sqrt{3}$. (b) $3^{-x} = 3^{2\sqrt{2}}$, yani $x = -2\sqrt{2}$. (c) $x^2 = 4$, yani $x = 2$ ya da $x = -2$.
:::

::: solution exr:rexp-base-order
$q = \frac{1}{n}$ olsun, ayrıca $p = u^{1/n}$ ve $w = v^{1/n}$ olsun. $p \ge w$ ise $p^n \ge w^n$ olur, çünkü bu, pozitif sayılar arasındaki $n$ eşitsizliğin çarpımıdır. Bu da $u \ge v$ demektir ve yanlıştır. Demek ki $p < w$. $q = \frac{m}{n}$ için $p < w$ eşitsizliğinin $m$ kopyasını çarpın: $u^q = p^m < w^m = v^q$.
:::

::: solution exr:rexp-estimate-pi
$3 < \pi < 3.5$ olduğundan $8 = 2^3 < 2^{\pi} < 2^{3.5} = 8\sqrt{2} < 8 \cdot 1.5 = 12$. $3.1 < \pi < 3.2$ ile $8.57 < 2^{\pi} < 9.19$ buluruz.
:::

::: solution exr:rexp-minus-27
(a) $\sqrt[3]{-27} = -3$ ve $(-3)^2 = 9$. (b) $\sqrt[6]{(-27)^2} = \sqrt[6]{729} = 3$. $\frac{1}{3}$ üssü $\frac{2}{6}$'ye eşittir ama iki okuma $-3$ ve $3$ verir. Yani $(-27)^{1/3}$ sembolünün iki değeri olurdu.
:::

::: hint exr:rexp-irrational-power
$c$ rasyonel ise $a = b = \sqrt{2}$ alın. $c$ irrasyonel ise $a = c$ ve $b = \sqrt{2}$ alın: o zaman $a^b = \sqrt{2}^{\,\sqrt{2} \cdot \sqrt{2}} = \sqrt{2}^{\,2} = 2$.
:::

::: hint exr:rexp-product-bases
$s - r \le \frac{1}{n}$ olan rasyonel $r \le x \le s$ için hem $(ab)^x$ hem de $a^x b^x$, $(ab)^r = a^r b^r$ ile $(ab)^s = a^s b^s$ arasında kalır. Genişlik, @prop:rexp-root-bound önermesine göre en çok $(ab)^s \cdot \frac{ab - 1}{n}$ olur.
:::

::: hint exr:rexp-near-zero
$0 \le x \le \frac{1}{n}$ için $1 \le 2^x \le 2^{1/n}$ eşitsizliğini ve @prop:rexp-root-bound önermesini kullanın. $x < 0$ için $2^x \ge 2^{-1/n} = \frac{1}{2^{1/n}} \ge \frac{n}{n + 1}$ eşitsizliğini kullanın.
:::
