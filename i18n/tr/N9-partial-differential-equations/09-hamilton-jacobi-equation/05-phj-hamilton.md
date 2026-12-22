---
title: "Cauchy problemi"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/05-phj-hamilton.md
source_hash: "0094b8fb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bundan sonra değişkenlerden biri zamandır. $H \colon \mathbb{R}^n \to \mathbb{R}$ ve $g \colon \mathbb{R}^n \to \mathbb{R}$ verilsin. **Hamilton-Jacobi denklemi için Cauchy problemi** (Cauchy problem for the Hamilton-Jacobi equation) şudur:
$$ u_t + H(\nabla u) = 0 \quad \text{şurada: } \mathbb{R}^n \times (0, \infty) , \qquad u(x, 0) = g(x) . $$ {#eq:phj-cauchy}
$H$ fonksiyonuna Hamilton fonksiyonu denir. Adlar mekanikten gelir; orada $H$ bir enerjidir ve $x$'e de bağlıdır. Ana örneğimiz $H(p) = \frac12 |p|^2$'dir. Bu kısımda çözümler pürüzsüzdür.

## Hamilton denklemleri

Önce $H = H(p, x)$, $C^2$ sınıfından olsun ve $x$'e de bağlı olsun. Denklem, $n + 1$ tane $(x, t)$ değişkeninde, $F = p_t + H(p, x)$ ile @eq:phj-general denklemidir; burada $p_t$, $u_t$ eğiminin yerini tutar. @eq:phj-system sistemi $t' = 1$'i içerir, dolayısıyla parametre olarak $t$'yi kullanırız. Öteki denklemler şunlardır:
$$ x' = D_pH(p, x) , \qquad p' = -D_xH(p, x) , \qquad z' = p \cdot D_pH(p, x) - H(p, x) . $$ {#eq:phj-hamilton}
$z'$ için $p_t = -H$'yi kullandık. İlk ikisi, $x$ konumları ve $p$ momentumlarıyla, mekaniğin Hamilton denklemleridir. O zaman $z = u$ değeri, yol boyunca bir integraldir.

@eq:phj-cauchy probleminde $H$, $x$'e bağlı değildir. Demek ki $p$ her karakteristik boyunca sabittir ve $x' = DH(p)$ de sabittir. $\xi$'den başlayan karakteristik için $p = \nabla g(\xi)$'dir ve şu elde edilir:
$$ x = X(\xi, t) = \xi + tDH(\nabla g(\xi)) , \qquad u = g(\xi) + t \big( p \cdot DH(p) - H(p) \big) . $$ {#eq:phj-lines}
Demek ki karakteristikler doğrulardır. Eğimi değiştirmeden taşırlar, değer ise sabit bir hızla değişir.

::: proposition prop:phj-smooth (Pürüzsüz çözüm) {lean="none: needs the method of characteristics for the Hamilton-Jacobi equation, which Mathlib does not have"}
$H, g \in C^2(\mathbb{R}^n)$ ve $V = DH \circ \nabla g$ olsun ve $M > 0$ olmak üzere bütün $\xi \in \mathbb{R}^n$ için $\lVert DV(\xi) \rVert \le M$ olduğunu varsayın. O zaman @eq:phj-cauchy probleminin $\mathbb{R}^n \times [0, \frac1M)$ üzerinde $C^2$ sınıfından tek bir çözümü vardır. Bu çözüm @eq:phj-lines ile verilir.
:::

::: proof
Varlık. $0 \le t < \frac1M$ olsun. $V$ dönüşümü $M$ sabitiyle Lipschitz'dir (@cor:chain-convex-lipschitz). Her $x$ için $\xi \mapsto x - tV(\xi)$ dönüşümü $\mathbb{R}^n$'nin bir büzülme dönüşümüdür ve tek bir sabit noktası vardır (@thm:cmap-banach). Demek ki $X(\cdot, t)$, $\mathbb{R}^n$'nin bir birebir örten dönüşümüdür. $I + tDV$ türevi tersinirdir, çünkü $w \ne 0$ için $|tDV w| \le tM|w| < |w|$'dir. $(\xi, t) \mapsto (X(\xi, t), t)$'ye uygulanan @thm:inverse-function gereğince, $\xi(x, t)$ tersi $C^1$ sınıfındandır; $t = 0$'da da böyledir, çünkü aynı akıl yürütme $-\frac1M < t < 0$ için de işler.

$p = \nabla g(\xi)$ ve $Z(\xi, t) = g(\xi) + t(p \cdot DH(p) - H(p))$ olsun, $u(x, t) = Z(\xi(x, t), t)$ olsun. $u(X, t) = Z$'nin $\xi_j$'ye göre türevini alırız. $\partial_j H(p) = DH(p) \cdot \partial_j p$ olduğundan iki terim sadeleşir:
$$ \nabla u \cdot \partial_j X = p_j + t \big( \partial_j p \cdot DH(p) + p \cdot \partial_j V - \partial_j p \cdot DH(p) \big) = p_j + tp \cdot \partial_j V = p \cdot \partial_j X . $$
$\partial_j X$ vektörleri bir tabandır, dolayısıyla $\nabla u = p = \nabla g(\xi(x, t))$'dir. $t$'ye göre türev $u_t + \nabla u \cdot V = p \cdot DH(p) - H(p)$ verir, dolayısıyla $u_t = -H(p) = -H(\nabla u)$ olur. İki türev de $C^1$ sınıfındandır, dolayısıyla $u$, $C^2$ sınıfındandır ve $u(x, 0) = g(x)$'tir.

Teklik. $v$ başka bir $C^2$ çözüm olsun ve $x(t)$, $x(0) = \xi$ ile $x' = DH(\nabla v(x, t))$'yi çözsün. @prop:phj-characteristics önermesindeki gibi $\nabla v(x(t), t)$ sabittir ve $\nabla g(\xi)$'ye eşittir. Demek ki var olduğu sürece $x(t) = X(\xi, t)$'dir. Sınırlı kalır, dolayısıyla $[0, \frac1M)$ üzerinde vardır. O zaman $\frac{d}{dt}v(x(t), t) = p \cdot DH(p) - H(p)$ ve $v(X(\xi, t), t) = Z(\xi, t)$ olur. $X(\cdot, t)$ örten olduğundan $v = u$'dur.
:::

## Pürüzsüz çözümün sonu

Bir uzay boyutunda kesin zamanı zaten biliyoruz. $u$, $C^2$ sınıfından ve $w = u_x$ olsun. $u_t + H(u_x) = 0$ denkleminin $x$'e göre türevi şudur:
$$ w_t + H'(w)w_x = 0 , \qquad w(x, 0) = g'(x) . $$ {#eq:phj-slope}
Bu, $a = H'$ ile @thm:pfo-breaking teoreminin denklemidir. $\inf (H' \circ g')'$ negatif ve sonluysa, $w$, $T = -1/\inf (H' \circ g')'$ zamanına kadar vardır ve daha uzun bir aralıkta $C^2$ sınıfından $u$ çözümü yoktur. $T$'ye kadar çözüm $u(x, t) = g(0) + \int_0^x w(y, t) \, dy - \int_0^t H(w(0, \tau)) \, d\tau$'dur, çünkü bu $u_x = w$ ve $u_t = -H(w)$ verir.

Örneğin $H(p) = \frac12 p^2$ ve $g(x) = \arctan x$, $w(x, 0) = \frac{1}{1 + x^2}$ ile $w_t + ww_x = 0$'ı ve $T = \frac{8}{3\sqrt3} = 1.5396$'yı verir. Bu zamanda $u_{xx} = w_x$ sınırsız hâle gelir, ama $0 < u_x \le 1$'dir. Demek ki $u$'yu, köşeleri olan sürekli bir fonksiyon olarak sürdürmek umulabilir. Sonraki örnek bir köşenin neler yapabileceğini gösteriyor. Formüllerini @sec:phj-hopf-lax türetir.

::: example ex:phj-corners (Verilerde iki köşe)
$n = 1$ ve $H(p) = \frac12 p^2$ olsun. $g(x) = |x|$ verileri için şu fonksiyon alınsın:
$$ u(x, t) = \begin{cases} |x| - \frac t2 , & |x| \ge t , \\ \frac{x^2}{2t} , & |x| \le t . \end{cases} $$ {#eq:phj-ramp}
$|x| > t$ için $u_t = -\frac12$ ve $u_x = \pm 1$'dir. $|x| < t$ için $u_t = -\frac{x^2}{2t^2}$ ve $u_x = \frac xt$'dir. Demek ki denklem iki bölgede de sağlanır. $|x| = t$ doğruları üzerinde değerler de eğimler de uyuşur, dolayısıyla $u$, $t > 0$ için $C^1$ sınıfındandır. Verilerin köşesi hemen kaybolur.

$g(x) = -|x|$ verileri için şu fonksiyon alınsın:
$$ u(x, t) = -|x| - \tfrac t2 . $$ {#eq:phj-corner}
Denklem $x \ne 0$ için sağlanır. $x = 0$'daki köşe her zaman kalır. @fig:phj-corner içindeki resim iki çözümü de gösteriyor.
:::

::: figure fig:phj-corner {fig=n9-phj-corner width=0.95}
$u_t + \frac12 (u_x)^2 = 0$'ın $t = 0, 1, 2$ zamanlarındaki iki çözümü. (a) Aşağı bakan bir köşesi olan $g = |x|$ verileri. $t > 0$ için köşenin yerini $|x| \le t$ üzerinde $\frac{x^2}{2t}$ parabolü alır. (b) Yukarı bakan bir köşesi olan $g = -|x|$ verileri. Köşe kalır ve grafik $\frac12$ hızıyla aşağı iner.
:::

Farkı karakteristikler açıklar. $g = |x|$ için solda $u_x = -1$, sağda $1$ hızıyla başlarlar. Boş bir $|x| < t$ bölgesi bırakırlar; bu bölgeyi $|p| \le 1$ olan $x = pt$ doğruları doldurur. $g = -|x|$ için birbirlerine doğru ilerler ve köşede son bulurlar.

::: check chk:phj-hamilton
1. $n = 1$ ile $H(p, x) = \frac12 p^2 + x$ için Hamilton denklemlerini yazın ve çözün.
2. $H(p) = \frac12 p^2$ olsun ve $g \in C^2(\mathbb{R})$, $g''$ sınırlı olmak üzere dışbükey olsun. Pürüzsüz çözüm ne kadar süre vardır?
:::
