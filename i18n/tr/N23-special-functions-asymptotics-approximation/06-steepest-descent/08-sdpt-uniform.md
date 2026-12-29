---
title: Düzgün açılımlar
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/08-sdpt-uniform.md
source_hash: "c7181cdf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir uç noktanın yakınında eyer noktası

$a \ge 0$ ve $I(a, x) = \int_a^\infty g(t) \, e^{-xt^2} \, dt$ olsun. $a > 0$ için $t^2$'nin minimumu $a$ uç noktasındadır ve orada $\varphi' = 2a \ne 0$'dır. Demek ki $\mu = \alpha = 1$ ile @thm:sdpt-laplace şunu verir:
$$ I(a, x) \sim \frac{g(a)}{2ax} \, e^{-xa^2} \qquad (x \to \infty , \ a > 0 \text{ sabit}) . $$ {#eq:sdpt-simple}
$a = 0$ için aynı teorem $\mu = 2$ ile $I(0, x) \sim \frac{g(0)}2 \sqrt{\frac\pi x}$ verir. İki formül birbirine uymaz. $x$ sabitken $a \to 0$ ise @eq:sdpt-simple sonsuza ıraksar, integral ise ıraksamaz. Verilen bir $a$ için $x$ ne kadar büyük olmalıdır? $a\sqrt x$'in büyük olması gerekir ve hiçbir $x$ bütün $a$'lar için yetmez.

$a$ parametreli bir açılımın hata terimlerindeki sabitler $a$'ya bağlı değilse, bu açılım bir kümedeki $a$'lar için bir **düzgün asimptotik açılım**dır (uniform asymptotic expansion). Böyle bir açılım elde etmek için, bir biçimden ötekine geçişi betimleyebilen bir fonksiyon kullanmalıyız. Burada bu fonksiyon $\operatorname{erfc}$'dir (@def:gmfn-erf).

::: theorem thm:sdpt-uniform-erfc (Bir uç noktanın yakınında eyer noktası) {lean="none: Mathlib has no name for the error function"}
$g \colon [0, \infty) \to \mathbb{C}$ iki kez sürekli türevlenebilir olsun ve $|g''| \le M$ olsun. O zaman bütün $x > 0$ ve bütün $a \ge 0$ için
$$ \int_a^\infty g(t) \, e^{-xt^2} \, dt = \frac{g(0)}2 \sqrt{\frac\pi x} \, \operatorname{erfc}(a \sqrt x) + \frac{g(a) - g(0)}{2ax} \, e^{-xa^2} + E , $$ {#eq:sdpt-uniform-erfc}
$$ |E| \le \frac{\sqrt\pi \, M}{8} \, x^{-3/2} \, e^{-xa^2} . $$
$a = 0$ için $\frac{g(a) - g(0)}a$ oranı $g'(0)$'dır.
:::

::: proof
$t \ge 0$ için $h(t) = \int_0^1 g'(st) \, ds$ olsun. O zaman $g(t) = g(0) + t \, h(t)$, $h(0) = g'(0)$ ve $a > 0$ için $h(a) = \frac{g(a) - g(0)}a$'dır. İntegral işareti altında türev alabiliriz: $h'(t) = \int_0^1 s \, g''(st) \, ds$, dolayısıyla $|h'(t)| \le \frac M2$'dir. Özel olarak $|h(t)| \le |g'(0)| + \frac{Mt}2$'dir. @eq:gmfn-erf gereğince $g(0)$ sabiti @eq:sdpt-uniform-erfc formülünün birinci terimini verir. Öteki parça, kısmi integrasyonla
$$ \int_a^\infty h(t) \, t \, e^{-xt^2} \, dt = \frac{h(a)}{2x} \, e^{-xa^2} + \frac{1}{2x} \int_a^\infty h'(t) \, e^{-xt^2} \, dt $$
şeklindedir, çünkü $t \to \infty$ için $h(t) \, e^{-xt^2} \to 0$'dır. Sağdaki birinci terim @eq:sdpt-uniform-erfc formülünün ikinci terimidir ve son terim $E$'dir. $t = a + s$ ile $t^2 \ge a^2 + s^2$'dir. Demek ki
$$ |E| \le \frac{M}{4x} \int_a^\infty e^{-xt^2} \, dt \le \frac{M}{4x} \, e^{-xa^2} \int_0^\infty e^{-xs^2} \, ds = \frac{\sqrt\pi \, M}{8} \, x^{-3/2} \, e^{-xa^2} . $$
:::

$E$ için sınır bütün $a \ge 0$ için aynı anda geçerlidir ve $a\sqrt x$ üzerinde bir koşul yoktur. $a \sqrt x$ büyükse $\operatorname{erfc}(a\sqrt x) \approx \frac{e^{-xa^2}}{a\sqrt{\pi x}}$'tir (@prop:gmfn-erfc-bounds). O zaman ilk iki terimin toplamı @eq:sdpt-simple formülünün değeridir. Adımı $g$ yerine $h'$ ile yinelersek $\operatorname{erfc}$ ve $e^{-xa^2}$ içeren başka terimler elde ederiz. @fig:sdpt-uniform, tek bir $x$ için formülleri karşılaştırır.

::: figure fig:sdpt-uniform {fig=n23-sdpt-uniform width=0.8}
$g(t) = \frac{1}{1+t}$ için $I(a, 20)$ integrali, $e^{20a^2}$ ile çarpılmış olarak, $0 \le a \le 1$ için (sürekli çizgi). @eq:sdpt-uniform-erfc değerleri (kesikli) bütün $a$'lar için ona yakındır. Basit formül @eq:sdpt-simple (noktalı) 0'da sonsuza gider.
:::

::: example ex:sdpt-uniform (Bir $x$ için sayılar)
$g(t) = \frac{1}{1 + t}$ ve $x = 20$ olsun. Burada $M = 2$'dir.

| $a$ | $I(a, 20)$ | Düzgün formül | Basit formül |
| --- | --- | --- | --- |
| $0$ | $0.17715$ | $0.17317$ | değer yok |
| $0.05$ | $0.12915$ | $0.12634$ | $0.45297$ |
| $0.2$ | $0.032074$ | $0.031442$ | $0.046805$ |
| $1$ | $2.4870 \cdot 10^{-11}$ | $2.4562 \cdot 10^{-11}$ | $2.5764 \cdot 10^{-11}$ |

Düzgün formülün bağıl hatası bu satırlarda en çok $\%2.3$'tür.
:::

## Buluşan iki eyer noktası

Aynı problem $J_n(n/\cosh\alpha)$ için ortaya çıkar. Debye teoremi her sabit $\alpha > 0$ için, @prop:sdpt-cauchy-bessel ise $\alpha = 0$ için geçerlidir. $n = 100$ ve $\alpha = 0.1$ için Debye formülü gerçek değerden $\%41$ büyük bir değer verir. Geçişi betimleyen fonksiyon $\mathrm{Ai}$'dir.

::: remark rem:sdpt-cfu (Chester, Friedman ve Ursell teoremi)
$f(w, \alpha)$ iki değişkene göre holomorf olsun ve $w \mapsto f(w, \alpha)$'nın iki basit eyer noktası $w_1(\alpha)$ ve $w_2(\alpha)$, $\alpha = \alpha_0$'da, $f_{www}$ üçüncü türevinin 0 olmadığı bir noktada buluşsun. O zaman, $\alpha_0$ yakınındaki bütün $\alpha$'lar için, bu noktanın yakınında öyle bir holomorf değişken değiştirmesi vardır ki
$$ f(w, \alpha) = \frac{v^3}3 - \zeta(\alpha) \, v + c(\alpha) . $$ {#eq:sdpt-cfu}
Eyer noktaları $v = \pm\sqrt{\zeta}$'ya karşılık gelir, dolayısıyla $w_1$, $\sqrt\zeta$'ya karşılık geliyorsa $\frac43 \zeta^{3/2} = f(w_2) - f(w_1)$'dir. $g \, e^{xf}$'nin, $\mathrm{Ai}$'nin yolu gibi vadiden vadiye giden bir yol üzerindeki integralinin, $\alpha_0$ yakınındaki $\alpha$'lar için düzgün bir açılımı vardır. Terimleri $\mathrm{Ai}(x^{2/3} \zeta)$ ve $\mathrm{Ai}'(x^{2/3} \zeta)$ içerir. Bu sonuç Chester, Friedman ve Ursell'e aittir [@chesterfriedmanursell1957]; ispatlar [@olver1974] ve [@wong2001] içinde de vardır. Sonucu ispatsız ifade ediyoruz ve bu cildin hiçbir ispatı onu kullanmaz.
:::

@eq:sdpt-debye-f için $c = 0$ ve $\frac23 \zeta^{3/2} = \alpha - \tanh\alpha$'dır. Baş terim şudur:
$$ J_n \Big( \frac{n}{\cosh\alpha} \Big) \approx \Big( \frac{4\zeta}{\tanh^2\alpha} \Big)^{1/4} \, \frac{\mathrm{Ai}(n^{2/3} \zeta)}{n^{1/3}} $$ {#eq:sdpt-bessel-uniform}
Bu yaklaşım $\alpha > 0$ için düzgündür [@olver2026, 10.20]. $n = 100$ ve $\alpha = 0.1$ için bu, gerçek değerden yalnızca $\%0.0032$ büyüktür ve $n = 10$ için $\alpha = 0.1$, $0.3$, $1$ ve $2$ değerlerinin hepsinde hata $\%0.4$'ün altındadır. $n^{2/3} \zeta$ büyükse $\mathrm{Ai}$ için @thm:sdpt-airy teoremini kullanabiliriz ve @eq:sdpt-bessel-uniform Debye formülüne dönüşür. $\alpha \to 0$ için birinci çarpan $2^{1/3}$'e yakınsar ve @prop:sdpt-cauchy-bessel elde edilir.

::: check chk:sdpt-uniform
1. @eq:sdpt-uniform-erfc içinde hangi $g$ için, bütün $a$ ve $x$'lerde, $E = 0$'dır?
2. $x \to \infty$ iken $\frac{1}{a + x} \sim \frac1x$, $a \ge 0$ için düzgün müdür? $0 \le a \le 1$ için düzgün müdür?
3. $\alpha \to 0$ için @eq:sdpt-bessel-uniform içindeki birinci çarpanın $2^{1/3}$'e yakınsadığını gösterin.
:::
