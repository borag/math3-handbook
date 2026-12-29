---
title: Alıştırmalar
source: content/N24-integral-equations/01-volterra-equations/exercises.md
source_hash: "f7da24a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:volt-golden {level=1}
$k(t, s) = 1 + t - s$ olsun.

1. Rezolvent çekirdeğini Laplace dönüşümüyle bulun.
2. $u(t) = 1 + \int_0^t (1 + t - s) u(s) \, ds$ denklemini çözün.
:::

::: exercise exr:volt-oscillator {level=1}
$f \in C[0, T]$ olsun ve $u(0) = u'(0) = 0$ ile $u'' + u = f$ olsun.

1. Bu problemi $u$ için bir Volterra denklemi olarak yazın.
2. $u(t) = \int_0^t \sin(t - s) f(s) \, ds$ olduğunu rezolvent çekirdeğinden çıkarın.
:::

::: exercise exr:volt-product-kernel {level=1}
$k(t, s) = ts$ olsun. Yinelenmiş çekirdekleri ve rezolvent çekirdeğini hesaplayın. Sonra $u(t) = t + \int_0^t t s \, u(s) \, ds$ denklemini çözün.
:::

::: exercise exr:volt-hyperbolic {level=1}
$u(t) = t + \int_0^t (t - s) u(s) \, ds$ denklemini iki yolla çözün: bir diferansiyel denklemle ve yinelenmiş çekirdeklerle.
:::

::: exercise exr:volt-mittag-integers {level=2}
1. $z \in \mathbb{C}$ için $E_2(z^2) = \cosh z$ olduğunu gösterin. Gerçek $t$ için $E_2(-t^2)$ nedir?
2. $E_\beta(\lambda t^\beta)$'nın @eq:volt-power-equation denklemini $\beta = 2$ için de çözdüğünü gösterin.
3. Hangi $t > 0$ için $E_2(-t) = 0$'dır? $0 < \beta < 1$ için, @exr:volt-mittag-positive gereğince, böyle bir $t$ yoktur ve $E_1(-t) = e^{-t}$ hiçbir zaman 0 değildir.
:::

::: exercise exr:volt-rank-one {level=2}
$p, q \in C[0, T]$ ve $k(t, s) = p(t) q(s)$ olsun.

1. Yinelenmiş çekirdekleri ve rezolvent çekirdeğini bulun.
2. $u(t) = 1 + \int_0^t \frac{1 + s}{1 + t} u(s) \, ds$ denklemini çözün ve çözümü kontrol edin.
:::

::: exercise exr:volt-bounded-data {level=2}
$g$ ve $k$, sırasıyla $[0, T]$ ve $\Delta$ üzerinde, $|g| \le G$ ve $|k| \le M$ ile sınırlı ve Borel ölçülebilir olsun.

1. $u = g + Ku$'nun tam olarak bir sınırlı Borel ölçülebilir çözümü olduğunu ve $|u(t)| \le G e^{Mt}$ olduğunu gösterin.
2. $g$ sürekli olduğu hâlde $u$'nun bir sıçraması olabileceğini bir örnekle gösterin.
:::

::: exercise exr:volt-integro-differential {level=2}
$u(0) = 1$ ile $u'(t) = -u(t) + \int_0^t e^{-(t - s)} u(s) \, ds$ olsun.

1. Bunu bir $u = 1 + a * u$ Volterra denklemi olarak yazın ve çözün.
2. $\lim_{t \to \infty} u(t)$'yi bulun. $\frac{1}{1 - \int_0^\infty a}$ ile karşılaştırın.
:::

::: exercise exr:volt-third-derivative {level=2}
$[0, T]$ üzerinde $\int_0^t \frac{(t - s)^2}{2} u(s) \, ds = f(t)$ denklemini ele alın.

1. Hangi $f$'ler için bir $u \in C[0, T]$ çözümü vardır? Onu bulun.
2. Denklemi $f(t) = \sin t - t$ için çözün. $f(t) = t^2$ için ne olur?
3. $\max |u_n| \to \infty$ olan ve $f_n$ verileri 0'a düzgün yakınsayan $u_n$ fonksiyonları bulun.
:::

::: exercise exr:volt-uniform-life {level=2}
$(0, 1)$ üzerinde $f = 1$ ve $(1, \infty)$ üzerinde $f = 0$ olsun.

1. Yenileme yoğunluğunun $(0, 1)$ üzerinde $h(t) = e^t$ ve $(1, 2)$ üzerinde $h(t) = e^t - t e^{t - 1}$ olduğunu gösterin.
2. $h$'nin $t = 1$'deki sıçraması ne kadar büyüktür? Onu ilk ampulle açıklayın.
3. $\lim_{t \to \infty} h(t)$'yi bulun ve $h(2)$ ile karşılaştırın.
:::

::: exercise exr:volt-erfc-lambda {level=2}
$\lambda \in \mathbb{R}$ olsun ve $u \in C[0, T]$, $u(t) = 1 + \int_0^t \frac{\lambda}{\sqrt{\pi (t - s)}} u(s) \, ds$'nin çözümü olsun.

1. Denklemi bir kez kendi içine koyun ve $(0, T]$ üzerinde $u$ için bir diferansiyel denklem bulun.
2. Onu çözün ve $u(t) = e^{\lambda^2 t} \operatorname{erfc}(-\lambda \sqrt t)$ olduğunu gösterin. @prop:volt-mittag-leffler önermesini kullanmayın.
3. $\lambda > 0$ için $t \to \infty$ iken $u$ nasıl davranır?
:::

::: exercise exr:volt-nonlinear {level=3}
$g \in C[0, T]$ ve $b > 0$ olsun. $D$, $0 \le s \le t \le T$, $x \in \mathbb{R}$ ve $|x - g(s)| \le b$ olan bütün $(t, s, x)$'lerin kümesi olsun. $g$ gerçek olsun ve $k \colon D \to \mathbb{R}$, $|k(t, s, x) - k(t, s, y)| \le L |x - y|$ ile sürekli olsun. Şu denklemi ele alın:
$$ u(t) = g(t) + \int_0^t k(t, s, u(s)) \, ds . $$

1. Denklemin, $|u - g| \le b$ olan tam olarak bir $u \in C[0, \tau]$ çözümü olacak biçimde bir $\tau \in (0, T]$ bulunduğunu gösterin. @thm:cmap-banach teoremini kullanın.
2. $k$, $0 \le s \le t \le T$ ve $x \in \mathbb{R}$ olan bütün $(t, s, x)$'ler için tanımlı ve sürekli olsun ve aynı sınırı sağlasın. $C[0, T]$'de tam olarak bir çözüm olduğunu gösterin.
3. $u(t) = 1 + \int_0^t u(s)^2 \, ds$'nin $C[0, 1]$'de çözümü olmadığını gösterin.
:::

::: exercise exr:volt-small-kernel {level=3}
$q = \int_0^\infty |a(t)| \, dt < 1$ ile $a \in L^1(0, \infty)$ olsun.

1. @thm:volt-paley-wiener teoremini kullanmadan $r \in L^1(0, \infty)$ ve $\lVert r \rVert_1 \le \frac{q}{1 - q}$ olduğunu gösterin.
2. $u = g + a * u$ ve $g$ sınırlı ise hemen her $t$ için $|u(t)| \le \frac{1}{1 - q} \sup |g|$ olduğunu gösterin.
3. $\frac{q}{1 - q}$ ve $\frac{1}{1 - q}$ sayılarının küçültülemeyeceğini gösterin.
:::

::: exercise exr:volt-mass-one {level=3}
$a \ge 0$ ve $\int_0^\infty a(t) \, dt = 1$ olsun.

1. @thm:volt-paley-wiener teoremini kullanmadan $r$'nin $(0, \infty)$ üzerinde integrallenebilir olmadığını gösterin.
2. $u = 1 + a * u$'nun çözümünün artan olduğunu ve $\infty$'a ıraksadığını gösterin.
3. Şimdi $1 < \int_0^\infty a(t) \, dt < \infty$ olsun. $\int_0^\infty e^{-ct} a(t) \, dt = 1$ olan tam olarak bir $c > 0$ bulunduğunu ve $e^{-ct} r(t)$'nin integrallenebilir olmadığını gösterin.
:::

::: exercise exr:volt-mittag-positive {level=3}
$0 < \beta < 1$ olsun ve $\zeta^\beta$ ile $\zeta^{\beta - 1}$, $\mathbb{C} \setminus (-\infty, 0]$ üzerindeki esas kuvvetler olsun.

1. $F(t) = E_\beta(-t^\beta)$ olsun. $\operatorname{Re} z > 1$ için $\hat F(z) = \Phi(z)$ olduğunu gösterin; burada $\Phi(z) = \frac{z^{\beta - 1}}{z^\beta + 1}$'dir.
2. Yarığın etrafındaki bir kontur üzerinde Cauchy formülünü kullanarak $z > 0$ için şunu gösterin:
$$ \Phi(z) = \frac{\sin \pi\beta}{\pi} \int_0^\infty \frac{1}{x + z} \cdot \frac{x^{\beta - 1}}{x^{2\beta} + 2 x^\beta \cos \pi\beta + 1} \, dx . $$
3. $t > 0$ için şunu çıkarın:
$$ E_\beta(-t^\beta) = \frac{\sin \pi\beta}{\pi} \int_0^\infty e^{-xt} \, \frac{x^{\beta - 1}}{x^{2\beta} + 2 x^\beta \cos \pi\beta + 1} \, dx . $$ {#eq:volt-mittag-integral}
$t > 0$ için $E_\beta(-t) > 0$ olduğu ve $t \to \infty$ iken $E_\beta(-t)$'nin 0'a azalarak yakınsadığı sonucuna varın.
:::

::: exercise exr:volt-limit {level=4}
$a \in L^1(0, \infty)$ olsun ve $g$ sınırlı ve ölçülebilir olmak üzere $u = g + a * u$ olsun.

1. $a$, @eq:volt-pw-condition koşulunu sağlasın ve $t \to \infty$ iken $g(t) \to g_\infty$ olsun. Şunu gösterin:
$$ g(t) + (r * g)(t) \to \frac{g_\infty}{1 - \int_0^\infty a(t) \, dt} . $$
2. $[0, \infty)$ üzerindeki her sınırlı sürekli $g$ için $u$'nun sınırlı olduğunu varsayın. $a$'nın @eq:volt-pw-condition koşulunu sağladığını gösterin. Düzgün sınırlılık ilkesini kullanın (@thm:baire-uniform-boundedness).
:::

::: exercise exr:volt-normal-life {level=2 compute=true}
Bir ampulün ömrünün dağılımı, 0'da kesilmiş, ortalaması 2 ve standart sapması $\sigma$ olan bir normal dağılımdır. Demek ki $t > 0$ için $f(t) = c \, e^{-(t - 2)^2 / (2\sigma^2)}$'dir ve $c$, integrali 1 yapar.

1. $\sigma = \frac12$ ve $\sigma = 1$ için $c \sigma \sqrt{2\pi}$'yi ve $\mu$ ortalama ömrünü hesaplayın.
2. $t = 1, 2, 3, 4, 6, 8, 10, 20$ için $h(t)$'yi @alg:volt-trapezoid ile hesaplayın. Sayıları adımın yarısıyla kontrol edin.
3. $t = 20$'deki değerleri $\frac1\mu$ ile karşılaştırın. İki hızdan hangisi önce yerine oturur ve neden?
:::

::: exercise exr:volt-lean {level=2 lean=true}
$M, T \in \mathbb{R}$ olsun ve $a_0, a_1, \dots$, $|a_n| \le \frac{M^{n+1} T^n}{n!}$ olan gerçek sayılar olsun. Bunlar, $k_{n+1}$ için @eq:volt-iterated-bound sınırlarıdır. $\sum a_n$'nin yakınsadığını ve $\big| \sum_n a_n \big| \le M e^{MT}$ olduğunu Lean'de ispatlayın.
:::

## Konuşalım

1. Bir tasarruf hesabı ya da kalın duvarlı bir evin sıcaklığı için bir Volterra denkleminin çekirdeği ne olurdu?
2. $[0, T]$ üzerindeki bir $k(t, s)$ çekirdeğinin her zaman bir rezolvent çekirdeği vardır. Paley-Wiener teoremine yine de neden ihtiyacımız var?
3. Hangi ömür dağılımları için $1 - \hat f(z)$'nin $\operatorname{Re} z = 0$ doğrusu üzerinde $z \ne 0$ olan bir sıfırı vardır?
