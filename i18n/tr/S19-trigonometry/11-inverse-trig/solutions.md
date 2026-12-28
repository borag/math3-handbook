---
title: Çözümler
source: content/S19-trigonometry/11-inverse-trig/solutions.md
source_hash: "2f8d6a66"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:atr-arcsine
1. $\arcsin\frac{\sqrt3}{2} = \frac{\pi}{3}$, $\arcsin\left(-\frac12\right) = -\frac{\pi}{6}$ ve $\arcsin(-1) = -\frac{\pi}{2}$.
2. $\sin(\arcsin 0.3) = 0.3$. Sonra, $\sin\frac{2\pi}{3} = \frac{\sqrt3}{2}$ olduğundan $\arcsin\left(\sin\frac{2\pi}{3}\right) = \frac{\pi}{3}$.
3. $\arcsin 0.25 \approx 14.48^\circ \approx 0.2527$.
:::

::: answer chk:atr-arccos-arctan
1. $\arccos\left(-\frac12\right) = \frac{2\pi}{3}$, $\arccos\frac{\sqrt2}{2} = \frac{\pi}{4}$ ve $\arctan(-1) = -\frac{\pi}{4}$.
2. Arkkosinüs hiçbir zaman negatif olmaz. $\cos\left(-\frac{\pi}{3}\right) = \frac12$ olduğundan değer $\arccos\frac12 = \frac{\pi}{3}$ olur.
3. En büyük açı olan $C$, 7 uzunluğundaki kenarın karşısındadır. O hâlde $\cos C = \frac{16 + 25 - 49}{2 \cdot 4 \cdot 5} = -0.2$ ve $C = \arccos(-0.2) \approx 101.54^\circ$.
:::

::: answer chk:atr-rules
1. @thm:atr-complement gereğince $\frac{\pi}{2}$.
2. $a = \arccos\frac{5}{13}$ olsun. O hâlde $\sin a = \frac{12}{13}$ ve $\tan a = \frac{12}{5}$. Sonra, $\cos\left(\arctan\frac34\right) = \frac{1}{\sqrt{1 + 9/16}} = \frac45$.
3. $a = \arctan x$ olsun. O hâlde $\cos 2a = 2\cos^2 a - 1 = \frac{2}{1 + x^2} - 1 = \frac{1 - x^2}{1 + x^2}$.
:::

::: answer chk:atr-sums
1. $\frac14 \cdot \frac35 = \frac{3}{20} < 1$ ve $\frac{1/4 + 3/5}{1 - 3/20} = \frac{17/20}{17/20} = 1$. Yani toplam $\arctan 1 = \frac{\pi}{4}$ olur.
2. $\frac{1/2 + 1/4}{1 - 1/8} = \frac{3/4}{7/8} = \frac67$, yani toplam $\arctan\frac67$ olur.
3. Hayır, çünkü $(-2)(-3) = 6 > 1$. Arktanjant tek fonksiyon olduğundan toplam $-(\arctan 2 + \arctan 3) = -\frac{3\pi}{4}$ olur.
:::

## Alıştırmalar

::: solution exr:atr-values
(a) $\frac{\pi}{4}$ (b) $\frac{3\pi}{4}$ (c) $\frac{\pi}{6}$ (d) $-\frac{\pi}{3}$ (e) $\pi$ (f) $0$
:::

::: solution exr:atr-calculator
(a) $\arcsin 0.3 \approx 0.3047 \approx 17.46^\circ$, $\arccos(-0.8) \approx 2.4981 \approx 143.13^\circ$ ve $\arctan 4 \approx 1.3258 \approx 75.96^\circ$.

(b) $x \approx 17.46^\circ$ ve $x \approx 180^\circ - 17.46^\circ = 162.54^\circ$. Hesap makinesi yalnızca ilkini verir.
:::

::: solution exr:atr-domain
(a) Hayır, çünkü $1.2 > 1$. (b) Hayır, çünkü $\sqrt2 > 1$. (c) Evet, çünkü $\frac{\pi}{4} \approx 0.785$ sayısı $[-1, 1]$ içinde yer alır. (d) Evet, arktanjant her gerçek sayı için tanımlıdır.
:::

::: solution exr:atr-cancel
(a) $0.4$ (b) $\frac{\pi}{7}$ (c) $\frac{\pi}{7}$, çünkü $\sin\frac{6\pi}{7} = \sin\frac{\pi}{7}$ (d) $\frac{\pi}{3}$ (e) $-\frac{\pi}{4}$, çünkü $\tan\frac{3\pi}{4} = -1$
:::

::: solution exr:atr-compose
(a) $\frac{12}{13}$ (b) $\cos\left(\arcsin\frac35\right) = \frac45$ olduğundan tanjant $\frac34$'tür. (c) $\frac{1}{\sqrt5}$ (d) $\frac{-3/4}{\sqrt{1 + 9/16}} = -\frac35$
:::

::: solution exr:atr-ramp
(a) $\arctan\frac{1}{12} \approx 4.76^\circ$. (b) $\arctan 0.08 \approx 4.57^\circ$. (c) Açının kosinüsü $\frac{1.5}{4} = 0.375$ olduğundan açı $\arccos 0.375 \approx 67.98^\circ$'dir.
:::

::: solution exr:atr-reciprocal-pair
$x > 0$ ve $a = \arctan x$ olsun, yani $0 < a < \frac{\pi}{2}$. O hâlde $0 < \frac{\pi}{2} - a < \frac{\pi}{2}$ olur ve şu eşitlik geçerlidir:
$$ \tan\left(\frac{\pi}{2} - a\right) = \frac{\cos a}{\sin a} = \frac{1}{\tan a} = \frac1x . $$
Yani $\frac{\pi}{2} - a = \arctan\frac1x$. $x < 0$ için bunu $-x > 0$ sayısına uygulayın ve arktanjantın tek fonksiyon olduğunu kullanın: $\arctan x + \arctan\frac1x = -\left(\arctan(-x) + \arctan\frac{1}{-x}\right) = -\frac{\pi}{2}$.
:::

::: solution exr:atr-double
(a) $a = \arcsin x$ olsun. O hâlde $\cos 2a = 1 - 2\sin^2 a = 1 - 2x^2$.

(b) $a = \arctan x$ olsun. @prop:atr-compositions gereğince $\sin 2a = 2\sin a\cos a = 2 \cdot \frac{x}{\sqrt{1 + x^2}} \cdot \frac{1}{\sqrt{1 + x^2}} = \frac{2x}{1 + x^2}$.

(c) @eq:dha-tan-double gereğince $\tan 2a = \frac{2/3}{1 - 1/9} = \frac34$.
:::

::: solution exr:atr-two-sums
$\frac12 \cdot \frac15 < 1$ olduğundan $\arctan\frac12 + \arctan\frac15 = \arctan\frac{7/10}{9/10} = \arctan\frac79$. Sonra $\frac79 \cdot \frac18 < 1$ ve $\arctan\frac79 + \arctan\frac18 = \arctan\frac{65/72}{65/72} = \arctan 1 = \frac{\pi}{4}$.
:::

::: solution exr:atr-graph-sketch
(a) Arksinüs grafiğinin 2 çarpanıyla yatay uzatılmış hâli. Tanım kümesi $[-2, 2]$, görüntü kümesi $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$.

(b) Tanım kümesi $[-1, 1]$, görüntü kümesi $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$. @thm:atr-complement gereğince $\arccos x - \frac{\pi}{2} = -\arcsin x$, yani grafik, arksinüs grafiğinin $x$ eksenine göre yansımasıdır.

(c) Arktanjant grafiğinin 2 çarpanıyla düşey uzatılmış hâli. Tanım kümesi $\mathbb{R}$, görüntü kümesi $(-\pi, \pi)$, asimptotlar $y = \pm\pi$ doğrularıdır.
:::

::: solution exr:atr-solve
(a) $x = \sin\frac{\pi}{3} = \frac{\sqrt3}{2}$. (b) $2x - 1 = \cos\frac{\pi}{3} = \frac12$, yani $x = \frac34$. (c) $x = \tan 1.5 \approx 14.10$; $1.5 < \frac{\pi}{2}$ olduğundan bu değer kabul edilir. (d) Çözüm yok, çünkü $2 > \frac{\pi}{2}$ ve arktanjant yalnızca $\frac{\pi}{2}$'den küçük değerler alır. (e) Aynı nedenle çözüm yok.
:::

::: solution exr:atr-sin-sin
(a) $\frac{\pi}{2} \le x \le \frac{3\pi}{2}$ için $-\frac{\pi}{2} \le \pi - x \le \frac{\pi}{2}$ ve $\sin(\pi - x) = \sin x$. Yani $\pi - x$, $\sin x$'in arksinüsüdür.

(b) Grafik, $y = x$ doğrusu boyunca $\left(-\frac{\pi}{2}, -\frac{\pi}{2}\right)$ noktasından $\left(\frac{\pi}{2}, \frac{\pi}{2}\right)$ noktasına çıkar, $y = \pi - x$ doğrusu boyunca $\left(\frac{3\pi}{2}, -\frac{\pi}{2}\right)$ noktasına iner ve $y = x - 2\pi$ doğrusu boyunca yeniden çıkar. Periyodu $2\pi$ olan, doğru parçalarından oluşan bir zikzaktır.

(c) Grafik, $-1 \le x \le 1$ için $y = x$ doğrusunun parçasıdır. $[-1, 1]$ dışında tanımlı değildir.
:::

::: solution exr:atr-arccos-arctan
$0 < x \le 1$ ve $a = \arccos x$ olsun, yani $0 \le a < \frac{\pi}{2}$. @prop:atr-compositions gereğince $\tan a = \frac{\sqrt{1 - x^2}}{x}$ ve $a$, $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ içinde yer alır, dolayısıyla $a$ bu sayının arktanjantıdır.

$-1 \le x < 0$ için $a$ açısı $\left(\frac{\pi}{2}, \pi\right]$ içinde yer alır. O hâlde $a - \pi$, $\left(-\frac{\pi}{2}, 0\right]$ içinde yer alır ve tanjantı aynıdır. Yani $\arccos x = \pi + \arctan\frac{\sqrt{1 - x^2}}{x}$.
:::

::: solution exr:atr-inclination
Eğim 1: $\frac{\pi}{4} = 45^\circ$. Eğim $-1$: $\pi - \frac{\pi}{4} = \frac{3\pi}{4} = 135^\circ$. Eğim $\sqrt3$: $\frac{\pi}{3} = 60^\circ$. Eğim $-2$: $\pi + \arctan(-2) \approx 2.0344 \approx 116.57^\circ$.
:::

::: hint exr:atr-three-squares-again
\(a) için önce $\arctan\frac12$ ile $\arctan\frac13$ değerlerini toplayın. (b) için $\arctan 2 = \frac{\pi}{2} - \arctan\frac12$ yazın.
:::

::: solution exr:atr-three-squares-again
(a) @ex:atr-grid gereğince $\arctan\frac12 + \arctan\frac13 = \frac{\pi}{4} = \arctan 1$. Yani üçünün toplamı $\frac{\pi}{2}$'dir.

(b) @eq:atr-reciprocal gereğince $\arctan 1 = \frac{\pi}{2} - \arctan 1$, $\arctan 2 = \frac{\pi}{2} - \arctan\frac12$ ve $\arctan 3 = \frac{\pi}{2} - \arctan\frac13$. Üç eşitliği toplayın ve (a) maddesini kullanın: toplam $\frac{3\pi}{2} - \frac{\pi}{2} = \pi$'dir.
:::

::: hint exr:atr-half-seventh
Önce $2\arctan\frac12 = \arctan\frac12 + \arctan\frac12$ toplamını tek bir arktanjant olarak bulun.
:::

::: solution exr:atr-half-seventh
$\frac12 \cdot \frac12 < 1$ olduğundan $2\arctan\frac12 = \arctan\frac{1}{1 - 1/4} = \arctan\frac43$. Sonra $\frac43 \cdot \left(-\frac17\right) < 1$ ve arktanjant tek fonksiyon olduğundan şunu buluruz:
$$ \arctan\frac43 - \arctan\frac17 = \arctan\frac{4/3 - 1/7}{1 + 4/21} = \arctan\frac{25/21}{25/21} = \arctan 1 = \frac{\pi}{4} . $$
:::

::: hint exr:atr-one-seventh
@exr:atr-double gereğince $2\arctan\frac13 = \arctan\frac34$.
:::

::: solution exr:atr-one-seventh
$\frac13 \cdot \frac13 < 1$ için @thm:atr-arctan-sum gereğince $2\arctan\frac13 = \arctan\frac{2/3}{8/9} = \arctan\frac34$. Sonra $\frac34 \cdot \frac17 < 1$ olur ve şunu buluruz:
$$ \arctan\frac34 + \arctan\frac17 = \arctan\frac{3/4 + 1/7}{1 - 3/28} = \arctan\frac{25/28}{25/28} = \frac{\pi}{4} . $$
:::

::: hint exr:atr-arcsin-sum
$a = \arcsin\frac35$ ve $b = \arcsin\frac{5}{13}$ olsun. $\sin(a + b)$ ile $\cos(a + b)$ değerlerini bulun.
:::

::: solution exr:atr-arcsin-sum
İki açı da dar açıdır ve $\cos a = \frac45$, $\cos b = \frac{12}{13}$ olur. Toplam formülleri gereğince şunlar bulunur:
$$ \sin(a + b) = \frac35 \cdot \frac{12}{13} + \frac45 \cdot \frac{5}{13} = \frac{56}{65} , \qquad \cos(a + b) = \frac45 \cdot \frac{12}{13} - \frac35 \cdot \frac{5}{13} = \frac{33}{65} . $$
$a + b$ açısı $(0, \pi)$ içinde yer alır ve kosinüsü pozitiftir, bu yüzden $\left(0, \frac{\pi}{2}\right)$ içinde yer alır. Böylece $a + b$, $\frac{56}{65}$ sayısının arksinüsüdür.
:::

::: hint exr:atr-arctan-sum-cases
@thm:atr-arctan-sum teoreminin ispatını izleyin. $\cos(a + b)$'nin işaretini bulun.
:::

::: solution exr:atr-arctan-sum-cases
$a = \arctan x$ ve $b = \arctan y$ olsun. İkisi de $\left(0, \frac{\pi}{2}\right)$ içinde yer alır, yani $0 < a + b < \pi$. Teoremin ispatındaki gibi $\cos(a + b) = \cos a \cos b\,(1 - xy)$.

(a) $xy = 1$ ise $\cos(a + b) = 0$, yani $a + b = \frac{\pi}{2}$.

(b) $xy > 1$ ise $\cos(a + b) < 0$, yani $\frac{\pi}{2} < a + b < \pi$. $a + b - \pi$ açısı $\left(-\frac{\pi}{2}, 0\right)$ içinde yer alır ve tanjantı yine $\frac{x + y}{1 - xy}$ olur. Yani $a + b - \pi = \arctan\frac{x + y}{1 - xy}$.

(c) $\arctan 2 + \arctan 3 = \pi + \arctan(-1) = \frac{3\pi}{4}$.
:::

::: hint exr:atr-telescoping
\(a) için @thm:atr-arctan-sum teoremini $x = \frac1n$ ve $y = -\frac{1}{n + 1}$ ile kullanın. (b) için her terimi bir fark olarak yazın.
:::

::: solution exr:atr-telescoping
(a) Burada $xy = -\frac{1}{n(n + 1)} < 1$ olur ve şu eşitlik geçerlidir:
$$ \frac{\frac1n - \frac{1}{n + 1}}{1 + \frac{1}{n(n + 1)}} = \frac{\frac{1}{n(n + 1)}}{\frac{n(n + 1) + 1}{n(n + 1)}} = \frac{1}{n^2 + n + 1} . $$
(b) Terimler $n = 1, 2, \ldots, N$ için değerlerdir. (a) maddesine göre toplam şudur:
$$ \left(\arctan 1 - \arctan\frac12\right) + \left(\arctan\frac12 - \arctan\frac13\right) + \cdots + \left(\arctan\frac1N - \arctan\frac{1}{N + 1}\right) . $$
Aradaki bütün terimler birbirini götürür ve toplam $\frac{\pi}{4} - \arctan\frac{1}{N + 1}$ olur.

(c) $N$ büyüdükçe $\frac{1}{N + 1}$ sayısı 0'a yaklaşır, arktanjantı da öyle. Toplam $\frac{\pi}{4}$ sayısına yaklaşır.
:::
