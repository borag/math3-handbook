---
title: Tümüyle monoton fonksiyonlar
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/06-lopc-monotone.md
source_hash: "1ac0342d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bütün türevlerin işaretleri

$f \ge 0$ olan bir fonksiyonun dönüşümü pozitif ve azalandır. Daha fazlası doğrudur. @eq:lopc-derivative gereğince her $n$ için $(-1)^n F^{(n)}(s) = \int_0^\infty t^n e^{-st} f(t) \, dt \ge 0$'dır. Hangi fonksiyonlar bu özelliği taşır?

::: definition def:lopc-completely-monotone (Tümüyle monoton fonksiyon) {lean="none: Mathlib has AbsolutelyMonotoneOn for the case with all derivatives nonnegative; the tie comes with the Lean file of the volume"}
Her mertebeden türevi olan bir $F : (0, \infty) \to \mathbb{R}$ fonksiyonu şunu sağlarsa bir **tümüyle monoton fonksiyon** (completely monotone function) olur:
$$ (-1)^n F^{(n)}(s) \ge 0 \qquad \text{şunların hepsi için: } s > 0 \text{ ve } n = 0, 1, 2, \dots $$ {#eq:lopc-completely-monotone}
:::

Demek ki $F$ negatif değildir, azalandır ve dışbükeydir, $-F'$ fonksiyonu da bu özellikleri taşır ve bu böyle sürer. $\frac1s$, $e^{-s}$ ve $\ge 0$ olan her sabit örnektir. @fig:lopc-monotone $\frac{1}{s + 1}$'i gösteriyor. $\frac1s$ fonksiyonu 1 sabit fonksiyonunun dönüşümüdür. $e^{-s}$ fonksiyonu ve pozitif sabitler, aşağıdaki biricikliğin gösterdiği gibi, $f \ge 0$ fonksiyonlarının dönüşümü değildir, ama $e^{-st}$'nin bir ölçüye göre integralleridir. $t = 1$'deki nokta kütlesi için integral $e^{-s}$, $t = 0$'daki nokta kütlesi için 1'dir.

::: figure fig:lopc-monotone {fig=n23-lopc-monotone width=0.8}
$0 \le s \le 3$ için $F(s) = \frac{1}{s + 1}$ tümüyle monoton fonksiyonu ve ilk üç türevi: $F'(s) = -\frac{1}{(s+1)^2}$, $F''(s) = \frac{2}{(s+1)^3}$ ve $F'''(s) = -\frac{6}{(s+1)^4}$. İşaretler dönüşümlüdür ve eğrilerin her biri yön değiştirmeden 0'a yaklaşır.
:::

## Bernstein teoremi

::: theorem thm:lopc-bernstein (Bernstein) {lean="none: Mathlib has no representation theorem for completely monotone functions"}
Bir $F : (0, \infty) \to \mathbb{R}$ fonksiyonu, ancak ve ancak $[0, \infty)$ üzerinde şunu sağlayan pozitif bir $\mu$ Borel ölçüsü varsa tümüyle monotondur:
$$ F(s) = \int_{[0, \infty)} e^{-st} \, d\mu(t) < \infty \qquad \text{şunların hepsi için: } s > 0 . $$ {#eq:lopc-bernstein}
$\mu$ ölçüsü biriciktir. Toplam kütlesi $F(0+) \le \infty$'dur ve $\mu(\{0\}) = F(\infty) = \lim_{s \to \infty} F(s)$'dir.
:::

Asıl kısım, $F$'den $\mu$'nün kurulmasıdır. Plan şöyledir:

1. $F$ bir fonksiyonun dönüşümüyse o fonksiyon, Post-Widder formülünün $L_n$ fonksiyonlarının limitidir. Tümüyle monoton bir $F$ için bu fonksiyonlar vardır ve $\ge 0$'dır. Bu yüzden onları yoğunluk olarak alırız.
2. $F(0+) < \infty$ için her $L_n$'nin toplam kütlesinin aynı, $F(0+) - F(\infty)$, olduğunu gösteririz. $\infty$ noktasındaki Taylor formülü, düzgün olarak $e^{-su}$'ya yakınsayan bir çekirdekle, $L_n$'den $F$'yi geri verir.
3. Bu yoğunlukların dağılım fonksiyonları sınırlı ve azalmayandır. @sec:opol-favard kısmının seçme lemması gereğince bir alt dizi her noktada yakınsar. Limit $\mu$'nün dağılım fonksiyonudur ve integral limite geçer.
4. $F(0+) = \infty$ için bunu $F(s + \varepsilon)$'a uygularız. Biriciklik, farklı $\varepsilon$ sayılarına ait ölçülerin ortak bir $\mu$ ölçüsüne ait olduğunu gösterir.

::: proof
*Ölçüden fonksiyona.* @eq:lopc-bernstein geçerli olsun ve $a > 0$ olsun. $s > a$ ve $n \ge 0$ için $e^{-st}$'nin $s$'ye göre $n$. mertebeden türevi modülce en çok $t^n e^{-at}$'dir ve bu en çok $C_n e^{-at/2}$'dir. $F(\frac a2) < \infty$ olduğundan son fonksiyon $\mu$'ye göre integrallenebilirdir. Demek ki integral altında istediğimiz kadar türev alabiliriz (@thm:mct-parameter-derivative). Bu, $s > a$ için $(-1)^n F^{(n)}(s) = \int t^n e^{-st} \, d\mu(t) \ge 0$ verir ve $a > 0$ keyfîdir.

*Kütle.* $s$ azalarak 0'a giderken $e^{-st}$ artarak 1'e gider. Monoton yakınsaklık (@thm:mct-monotone) gereğince $F(0+) = \mu([0, \infty))$'dur. $s \to \infty$ iken $e^{-st}$, $t > 0$ için 0'a yakınsar ve $t = 0$ için 1'dir. Baskın yakınsaklık gereğince $F(\infty) = \mu(\{0\})$'dır.

*Biriciklik.* Daha fazlasını gösteririz: $\mu$ ve $\nu$, $[0, \infty)$ üzerinde pozitif Borel ölçüleriyse ve bir $a \ge 0$ için, $\int e^{-st} \, d\mu$ ve $\int e^{-st} \, d\nu$ integralleri bütün $s > a$'larda sonlu ve eşitse $\mu = \nu$'dür. $M(v) = \mu([0, v])$ olsun. $s > a$ için $M(v) \le e^{sv} \int e^{-st} \, d\mu(t)$ olduğundan bu sonludur. $s > 0$ için $e^{-st} = \int_t^\infty s e^{-sv} \, dv$ olduğundan Tonelli teoremi (@thm:fub-tonelli) şunu verir:
$$ \int_{[0, \infty)} e^{-st} \, d\mu(t) = s \int_0^\infty e^{-sv} M(v) \, dv . $$ {#eq:lopc-measure-by-parts}
Demek ki $s > a$ için $M$'nin ve $\nu$'ye karşılık gelen fonksiyonun dönüşümleri aynıdır. İkisi de sağdan süreklidir. @cor:lopc-unique gereğince her noktada eşittirler ve o zaman @thm:omeas-stieltjes gereğince $\mu = \nu$'dür.

*İki uçta türevler.* $F$, $F(0+) < \infty$ olan tümüyle monoton bir fonksiyon ve $G_n = (-1)^n F^{(n)}$ olsun. O zaman $G_n \ge 0$, $G_n' = -G_{n+1} \le 0$'dır ve $G_n$ azalandır. $n \ge 1$ için şunu öne sürüyoruz:
$$ s^n G_n(s) \to 0 \quad \text{iki uçta da: } s \to 0+ \text{ ve } s \to \infty . $$ {#eq:lopc-ends}
$G_n$ azalan olduğundan $\frac s2 G_n(s) \le \int_{s/2}^s G_n = G_{n-1}(\frac s2) - G_{n-1}(s)$'dir. $n = 1$ için sağ taraf $F(\frac s2) - F(s)$'dir ve iki uçta da 0'a yakınsar, çünkü $F$'nin orada sonlu limitleri vardır. $n \ge 2$ için $s^n G_n(s) \le 2^n (\frac s2)^{n-1} G_{n-1}(\frac s2)$ elde ederiz ve tümevarım iddiayı verir.

*Yoğunluklar.* $n \ge 1$ ve $u > 0$ için şöyle olsun:
$$ L_n(u) = \frac{1}{n!} \Big( \frac nu \Big)^{n+1} G_n\Big( \frac nu \Big) \ge 0 . $$
$x > 0$ için şunu öne sürüyoruz:
$$ F(x) - F(\infty) = \frac{1}{(n-1)!} \int_x^\infty (y - x)^{n-1} G_n(y) \, dy = \int_0^\infty \Big( 1 - \frac{xu}{n} \Big)_+^{n-1} L_n(u) \, du , $$ {#eq:lopc-taylor}
burada $w_+ = \max(w, 0)$'dır ve $n = 1$ için çekirdek, $u < \frac1x$ için 1 ve $u \ge \frac1x$ için 0'dır. $n = 1$ için birinci integral $\int_x^\infty (-F')$'dir, dolayısıyla birinci eşitlik geçerlidir. $n - 1$'den $n$'ye kısmi integrasyonla geçeriz:
$$ \int_x^\infty (y - x)^{n-1} G_n(y) \, dy = \Big[ -(y - x)^{n-1} G_{n-1}(y) \Big]_x^\infty + (n - 1) \int_x^\infty (y - x)^{n-2} G_{n-1}(y) \, dy . $$
Köşeli parantez @eq:lopc-ends gereğince 0'dır. @eq:lopc-taylor içindeki ikinci eşitlik $y = \frac nu$ değişken değiştirmesidir. $x \to 0+$ iken çekirdek artarak 1'e gider. Demek ki monoton yakınsaklık gereğince
$$ \int_0^\infty L_n(u) \, du = F(0+) - F(\infty) . $$ {#eq:lopc-density-mass}

*Düzgün bir limit.* $w \ge 0$ ve $n \ge 2$ için $\varphi_n(w) = (1 - \frac wn)_+^{n-1}$ olsun. Bu fonksiyonlar azalandır, değerleri $[0, 1]$'dedir ve her $w$ için $\varphi_n(w) \to e^{-w}$'dir. Yakınsaklık $[0, \infty)$ üzerinde düzgündür. Bunu görmek için $\varepsilon > 0$ olsun ve $e^{-w}$ her $[w_{j-1}, w_j]$ üzerinde en çok $\varepsilon$ kadar değişecek ve $e^{-w_m} \le \varepsilon$ olacak biçimde $0 = w_0 < w_1 < \dots < w_m$ noktalarını seçelim. Büyük $n$ için $|\varphi_n - e^{-w}|$ farkı bütün $w_j$'lerde en çok $\varepsilon$'dur. İki fonksiyon da azalır, dolayısıyla fark bu noktaların ardışık ikisi arasında ve $w_m$'den sonra en çok $2\varepsilon$'dur.

@eq:lopc-density-mass kütlesiyle bu, @eq:lopc-taylor formülünü şuna çevirir:
$$ F(x) = F(\infty) + \lim_{n \to \infty} \int_0^\infty e^{-xu} L_n(u) \, du \qquad (x > 0) . $$ {#eq:lopc-almost}

*Ölçülerin limiti.* $v \ge 0$ için $M_n(v) = F(\infty) + \int_0^v L_n(u) \, du$ ve $v < 0$ için $M_n(v) = 0$ olsun. Bu fonksiyonlar azalmayandır ve değerleri $[0, F(0+)]$'dadır. @eq:lopc-measure-by-parts içindeki gibi
$$ F(\infty) + \int_0^\infty e^{-xu} L_n(u) \, du = x \int_0^\infty e^{-xv} M_n(v) \, dv . $$
@lem:opol-selection gereğince her $v$ için $M_{n_j}(v) \to M(v)$ olan bir alt dizi vardır ve $M$ azalmayandır, değerleri $[0, F(0+)]$'dadır. Baskın yakınsaklık ve @eq:lopc-almost gereğince
$$ F(x) = x \int_0^\infty e^{-xv} M(v) \, dv \qquad (x > 0) . $$
$\mu$, azalmayan ve sağdan sürekli olan $M(v+)$ fonksiyonunun Lebesgue-Stieltjes ölçüsü olsun (@thm:omeas-stieltjes). $M = 0$ olan $(-\infty, 0)$ üzerinde kütlesi yoktur, dolayısıyla $v \ge 0$ için $\mu([0, v]) = M(v+)$'dır. Bu, sayılabilir çoklukta nokta dışında $M(v)$'dir. Demek ki @eq:lopc-measure-by-parts her $x > 0$ için $\int e^{-xt} \, d\mu(t) = F(x)$ verir.

*$F(0+) = \infty$ olan fonksiyonlar.* $\varepsilon > 0$ için $s \mapsto F(s + \varepsilon)$ fonksiyonu tümüyle monotondur ve 0'daki limiti $F(\varepsilon) < \infty$'dur. Demek ki bir $\mu_\varepsilon$ ölçüsü vardır. $\nu_\varepsilon$, $\mu_\varepsilon$'a göre yoğunluğu $e^{\varepsilon t}$ olan ölçü olsun. $s > \varepsilon$ için
$$ \int e^{-st} \, d\nu_\varepsilon(t) = \int e^{-(s - \varepsilon) t} \, d\mu_\varepsilon(t) = F(s) . $$
$\varepsilon$ ve $\varepsilon'$ iki pozitif sayıysa $\nu_\varepsilon$ ve $\nu_{\varepsilon'}$ ölçülerinin integralleri bütün $s > \max(\varepsilon, \varepsilon')$ için aynıdır. Yukarıdaki biriciklik gereğince eşittirler. Demek ki bütün $\nu_\varepsilon$'lar aynı $\mu$ ölçüsüdür ve @eq:lopc-bernstein her $s > 0$ için geçerlidir.
:::

İspat, gerçek sayılarla olan formülün neden yararlı olduğunu gösterir. Bromwich integrali bir $f$ fonksiyonu verirdi, ama $f \ge 0$ olduğunu göstermez ve burada $f$ var olmayabilir.

::: example ex:lopc-monotone (Hangi fonksiyonlar tümüyle monotondur?)
$(-1)^n F^{(n)}(s) = \frac{n!}{(s + 1)^{n+1}} > 0$ olduğundan $\frac{1}{s + 1}$ fonksiyonu tümüyle monotondur. Ölçüsünün yoğunluğu $e^{-t}$'dir. Toplam kütle $F(0+) = 1$'dir.

$\frac1s$ fonksiyonunun ölçüsü, kütlesi sonsuz olan, $[0, \infty)$ üzerindeki Lebesgue ölçüsüdür. Daha genel olarak $a > 0$ ile $s^{-a}$'nın yoğunluğu $\frac{t^{a-1}}{\Gamma(a)}$'dır.

$F(s) = \ln\big( 1 + \frac1s \big)$ fonksiyonunun yoğunluğu $\frac{1 - e^{-t}}{t}$'dir. İspat için $H$ bu yoğunluğun dönüşümü olsun. O zaman $H'(s) = -\int_0^\infty (1 - e^{-t}) e^{-st} \, dt = \frac{1}{s + 1} - \frac1s = F'(s)$'dir ve $s \to \infty$ iken hem $H$ hem $F$ 0'a yakınsar.

$e^{-s^2}$ fonksiyonu $(0, \infty)$ üzerinde pozitif ve azalandır, ama tümüyle monoton değildir. İlk yanlış işaret ikinci türevdedir: $(4s^2 - 2) e^{-s^2}$, $s < \frac{1}{\sqrt2}$ için negatiftir. $s = \frac12$'de $-e^{-1/4} = -0.7788$'dir.
:::

Bernstein teoremi, işaretlerin hemen göstermediği özellikleri de verir. Tümüyle monoton bir fonksiyon, karmaşık $s$ ile integral altında aynı türev alma gereğince, $\operatorname{Re} s > 0$ için holomorf olan bir fonksiyonun kısıtlamasıdır. Bir $s > 0$ noktasında 0 ise $\mu = 0$'dır, dolayısıyla her yerde $F = 0$'dır. $\int t e^{-st} \, d\mu$ için Cauchy-Schwarz eşitsizliği de $F'(s)^2 \le F(s) F''(s)$ verir, dolayısıyla $F \ne 0$ ise $\ln F$ dışbükeydir. $e^{-s^2}$ fonksiyonu bu son testi hiçbir noktada geçemez.

::: pitfall pit:lopc-finitely-many-signs (Sonlu sayıda işaret yetmez)
İşaretler bütün mertebelerde doğru olmalıdır. $F(s) = \big( (1 - s)_+ \big)^{5}$ fonksiyonunun 4 mertebesine kadar sürekli türevleri vardır ve hepsinin işareti doğrudur. Ama tümüyle monoton değildir, çünkü 5. mertebeden türevi $s = 1$'de sıçrar. $s = 1$'in yakınında hiçbir onarım yardım etmez: $F$, $s \ge 1$ için 0'dır ve bir noktada 0 olan tümüyle monoton bir fonksiyon her yerde 0'dır.
:::

::: check chk:lopc-monotone
1. $F(s) = \frac{1 + e^{-s}}{s} + 2$'nin ölçüsünü bulun.
2. $\frac{1}{1 + s^2}$ tümüyle monoton mudur?
3. Bernstein teoremindeki gibi $F(s) = \int e^{-st} \, d\mu(t)$ olsun. $F(s + 1)$ fonksiyonunun ölçüsü nedir ve $e^{-s} F(s)$'nin ölçüsü nedir?
:::
