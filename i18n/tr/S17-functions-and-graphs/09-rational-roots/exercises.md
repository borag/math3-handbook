---
title: Alıştırmalar
source: content/S17-functions-and-graphs/09-rational-roots/exercises.md
source_hash: "274dcc4d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rrt-integer-candidates {level=1}
Kök olabilecek tam sayıları sıralayın, sonra bütün kökleri bulun.

(a) $x^3 - 2x^2 - 5x + 6$ (b) $x^3 - x^2 - 4x + 4$
:::

::: exercise exr:rrt-list {level=1}
Her polinomun aday köklerini sıralayın. Sonra varsa rasyonel kökleri bulun.

(a) $2x^3 - x + 3$ (b) $3x^2 + 5x - 2$ (c) $4x^3 - 1$
:::

::: exercise exr:rrt-check-root {level=1}
(a) $\frac{2}{3}$ sayısının $3x^3 - 2x^2 + 3x - 2$ polinomunun bir kökü olduğunu gösterin ve bu polinomu çarpanlarına ayırın.

(b) $\frac{3}{2}$ sayısının neden kök olmadığını hesap yapmadan açıklayın.
:::

::: exercise exr:rrt-factor {level=1}
$2x^3 - 3x^2 - 3x + 2$ polinomunu tam sayı katsayılı, birinci dereceden çarpanlara ayırın.
:::

::: exercise exr:rrt-no-rational {level=1}
(a) $x^3 + x + 1$ polinomunun rasyonel kökü olmadığını gösterin.

(b) Bu polinomun $-1$ ile 0 arasında bir kökü olduğunu gösterin.
:::

::: exercise exr:rrt-sqrt-irrational {level=1}
$\sqrt{5}$ ve $\sqrt[3]{3}$ sayılarının irrasyonel sayı olduğunu ispatlayın. $x^2 - 5$ ve $x^3 - 3$ polinomlarının aday köklerini kullanın.
:::

::: exercise exr:rrt-solve-cubic {level=2}
$2x^3 - 5x^2 - 4x + 3 = 0$ denklemini çözün.
:::

::: exercise exr:rrt-quartic {level=2}
$x^4 + x^3 - 7x^2 - x + 6$ polinomunun bütün köklerini bulun ve polinomu çarpanlarına ayırın.
:::

::: exercise exr:rrt-mixed {level=2}
$x^4 - 4x^2 + 3$ polinomunun bütün gerçek köklerini bulun. Bunlardan hangileri rasyoneldir?
:::

::: exercise exr:rrt-fractions-coeff {level=2}
$x^3 + \frac{1}{2}x^2 - \frac{5}{2}x + 1$ polinomunun köklerini bulun. İpucu: önce onu tam sayı katsayılı bir polinoma dönüştürün.
:::

::: exercise exr:rrt-parameter {level=2}
$k$ hangi tam sayılar olduğunda $x^3 + kx + 2$ polinomunun rasyonel bir kökü vardır? Böyle her $k$ için polinomun bütün rasyonel köklerini yazın.
:::

::: exercise exr:rrt-depress {level=2}
(a) $x^3 + 3x^2 - 2$ polinomunda $x = t - 1$ yazın ve $t^3 - 3t$ elde ettiğinizi gösterin.

(b) $x^3 + 3x^2 - 2 = 0$ denklemini çözün.
:::

::: exercise exr:rrt-irrational-sum {level=2}
(a) $1 + \sqrt{2}$ sayısının $x^2 - 2x - 1$ polinomunun bir kökü olduğunu gösterin.

(b) $1 + \sqrt{2}$ sayısının irrasyonel olduğunu iki yolla ispatlayın: bu polinomun aday kökleriyle ve @prop:rrt-sum-rational ile.
:::

::: exercise exr:rrt-cardano-clean {level=2}
$t^3 + 9t - 26$ polinomu için Cardano formülünü kullanın. Formülün bir tam sayı verdiğini ve bu tam sayının tek gerçek kök olduğunu gösterin.
:::

::: exercise exr:rrt-parity {level=3}
$f$, tam sayı katsayılı bir polinom olsun.

(a) Bütün $a$ ve $b$ tam sayıları için $a - b$ sayısının $f(a) - f(b)$ sayısını böldüğünü gösterin. İpucu: $a^k - b^k = (a - b)\left(a^{k-1} + a^{k-2}b + \cdots + b^{k-1}\right)$.

(b) İspatlayın: $f(0)$ ve $f(1)$ ikisi de tek sayı ise $f$ polinomunun tam sayı kökü yoktur.

(c) $x^5 + 3x + 7$ polinomunun, aday kök listesi yapmadan, tam sayı kökü olmadığını gösterin.
:::

::: exercise exr:rrt-cardano-sum {level=3}
Şunu ispatlayın:
$$ \sqrt[3]{2 + \sqrt{5}} + \sqrt[3]{2 - \sqrt{5}} = 1. $$
İpucu: bu sayıyı kök olarak alan indirgenmiş üçüncü dereceden bir polinom bulun.
:::

::: exercise exr:rrt-monic-trick {level=3}
$f(x) = 2x^3 + x^2 + x - 1$ olsun.

(a) $y = 2x$ yazın ve $4f(x) = y^3 + y^2 + 2y - 4$ olduğunu gösterin.

(b) $y^3 + y^2 + 2y - 4$ polinomunun rasyonel köklerini bulun ve bunlardan $f$ polinomunun rasyonel köklerini çıkarın.

(c) Bu yolla tam sayı katsayılı her polinomun nasıl monik bir polinoma dönüştürülebileceğini açıklayın.
:::

::: exercise exr:rrt-negative-d {level=3}
$f(x) = x^3 - 15x - 4$ olsun, @ex:rrt-negative-d içindeki gibi.

(a) $f$ polinomunun üç kökünü de bulun.

(b) $i^2 = -1$ olan bir $i$ sayısı olduğunu ve onunla olağan kurallara göre hesap yaptığımızı varsayın. $(2 + i)^3 = 2 + 11i$ ve $(2 - i)^3 = 2 - 11i$ olduğunu gösterin.

(c) Cardano formülünde $\sqrt{-121} = 11i$ yazın. Bu, $f$ polinomunun hangi kökünü verir?
:::

::: exercise exr:rrt-sum-sqrt {level=3}
$\sqrt{2} + \sqrt{5}$ sayısını kök olarak alan, tam sayı katsayılı, dördüncü dereceden bir polinom bulun. $\sqrt{2} + \sqrt{5}$ sayısının irrasyonel olduğunu ispatlayın.
:::

::: exercise exr:rrt-theodorus {level=4 source=oconnor1999th}
Platon, Theaitetos diyaloğunda Kireneli Theodoros'un 3'ün, 5'in ve 17'ye kadar olan diğer sayıların kareköklerinin irrasyonel olduğunu ispatladığını aktarır. O zamanın diliyle bu uzunluklar birimle ölçülemezdir.

(a) 2'den 17'ye kadar hangi $n$ doğal sayıları için $\sqrt{n}$ irrasyoneldir?

(b) (a) maddesindeki cevabınızı @thm:rrt-roots ile ispatlayın.

(c) $\sqrt{3}$ sayısının irrasyonel olduğunu rasyonel kök teoremini kullanmadan ispatlayın. En sade biçimde bir $\frac{p}{q}$ kesri ve @prop:prm-euclid kullanın, F1'de $\sqrt{2}$ için yapılan ispattaki gibi.

(d) (c) maddesindeki ispat $\sqrt{4}$ için neden başarısız olur?
:::

## Konuşalım

1. Arkadaşınız şöyle diyor: “Rasyonel kök teoremi bir polinomun köklerini verir.” Teorem ne verir, ne vermez?
2. Hangi polinomların aday kök listesi kısa, hangilerinin uzundur? $x^3 + 5x - 1$ ile $12x^3 + 5x - 30$ polinomlarını karşılaştırın.
3. F1'deki, $\sqrt{2}$ sayısının irrasyonel olduğunu gösteren ispatı Kısım 4'teki ispatla karşılaştırın. Hangisini $\sqrt[3]{7}$ için değiştirmek daha kolaydır?
4. Üçüncü dereceden bir polinom için, rasyonel kök araması ne zaman Cardano formülünden iyidir, formül ne zaman daha iyidir?
