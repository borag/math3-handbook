---
title: Alıştırmalar
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/exercises.md
source_hash: "9e4ceaf3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:exu-quadratic-t {level=1}
$y(0) = c$ koşuluyla $y' = 2ty^2$ denklemini çözün ve her $c \in \mathbb{R}$ için maksimal aralığı bulun. Hangi $c$ değerleri için çözüm bütün $\mathbb{R}$ üzerinde vardır?
:::

::: exercise exr:exu-abs-lipschitz {level=1}
$f(t, y) = |y|$ fonksiyonunun $y = 0$ doğrusu üzerinde türevlenebilir olmamasına rağmen $\mathbb{R}^2$ üzerinde $y$ değişkenine göre bir Lipschitz koşulunu sağladığını gösterin. $y(0) = c$ koşuluyla $y' = |y|$ denkleminin bütün çözümlerini bulun.
:::

::: exercise exr:exu-flow-scalar {level=1}
$\mathbb{R}$ üzerinde $x' = x$ ve $x' = -x + 1$ denklemlerinin akışı $\varphi_t$'yi bulun. @eq:exu-group eşitliğini kontrol edin ve ikisinin de yörüngelerini ve denge noktalarını bulun.
:::

::: exercise exr:exu-tan-interval {level=2}
$y(t_0) = y_0$ koşuluyla $y' = 1 + y^2$ denkleminin maksimal çözümünü ve maksimal aralığını bulun. Aralığın uzunluğunun her başlangıç noktası için $\pi$ olduğunu gösterin ve bunu, $(t_0, 0)$ noktası çevresindeki en iyi kutu için @thm:exu-picard-lindelof teoremindeki aralıkla karşılaştırın.
:::

::: exercise exr:exu-t2-y2 {level=2}
$y' = t^2 + y^2$ denkleminin hiçbir çözümünün bütün $\mathbb{R}$ üzerinde var olmadığını ispatlayın. Her çözümün maksimal aralığının $(-1 - \pi, 1 + \pi)$ içinde kaldığını gösterin. İpucu: $|t| \ge 1$ için $y' = 1 + y^2$ ile karşılaştırın ve $\arctan y$ fonksiyonunu düşünün.
:::

::: exercise exr:exu-sin-global {level=2}
$x' = \sin x + t$ denkleminin her çözümünün bütün $\mathbb{R}$ üzerinde var olduğunu ve $t = 0$ anında farklı değerler alan iki çözümün hiçbir zaman kesişmediğini gösterin. Aynısı $x' = \sin(x^2) + t^3$ için de doğru mudur?
:::

::: exercise exr:exu-flow-matrix {level=2}
$A$, $n \times n$ türünde bir matris olsun. @thm:lsys-exp-solution teoremini kullanarak $\mathbf{x}' = A\mathbf{x}$ denkleminin akışının $\varphi_t(\boldsymbol{\xi}) = e^{tA}\boldsymbol{\xi}$ olduğunu gösterin. Sonra @thm:exu-flow teoremini kullanarak $e^{(t + s)A} = e^{tA}e^{sA}$ eşitliğini yeniden ispatlayın. Bu ispat $e^{tA}$ hakkında hangi bilgileri kullanır?
:::

::: exercise exr:exu-log-lipschitz {level=2}
$y \ne 0$ için $f(y) = -y\log|y|$ ve $f(0) = 0$ olsun.

1. $y \ne z$ ve $|y|, |z| \le e^{-2}$ için $|f(y) - f(z)| \le 3|y - z| \log(1/|y - z|)$ olduğunu gösterin. İpucu: $y$ ve $z$ aynı işaretliyse $f(y) - f(z)$ farkını $f'$ fonksiyonunun bir integrali olarak yazın ve $|\log s|$ fonksiyonunun $(0, 1)$ üzerinde azaldığını kullanın.
2. @thm:exu-osgood teoreminden, $y' = f(y)$ denkleminin $y = 0$ doğrusunun bir noktasından geçen tek çözümünün $y = 0$ olduğunu çıkarın.
3. $y(0) = y_0 > 0$ koşuluyla $y' = f(y)$ denklemini $u = \log y$ yerine koyma yöntemiyle çözün. Çözümün her $t$ için var olduğunu, hiçbir zaman $0$'a ulaşmadığını ve $t \to \infty$ iken $1$'e yakınsadığını gösterin.
:::

::: exercise exr:exu-sqrt-nonunique {level=2}
$y(0) = 0$ koşuluyla $y' = \sqrt{|y|}$ denkleminin bütün çözümlerini ve $y(0) = -1$ koşuluyla bütün çözümlerini bulun. $y(0) = -1$ koşullu problemin $(-\infty, 2)$ üzerinde tek bir çözümü olduğunu, ama $\mathbb{R}$ üzerinde sonsuz sayıda çözümü olduğunu gösterin.
:::

::: exercise exr:exu-hard-spring {level=2}
$x'' = -x - x^3$ denklemini bir sistem olarak yazın ve $H = \tfrac12 y^2 + \tfrac12 x^2 + \tfrac14 x^4$ fonksiyonunun bir ilk integral olduğunu gösterin. Düzey kümelerinin kompakt olduğunu gösterin ve bütün çözümlerin her zaman için var olduğunu çıkarın. Sağ taraf @prop:exu-linear-growth önermesindeki büyüme koşulunu sağlar mı?
:::

::: exercise exr:exu-blowup-compute {level=2 compute=true}
$y(0) = 1$ koşuluyla $y' = y^2 - t$ denkleminin çözümünü, patlayana kadar klasik Runge-Kutta yöntemiyle izleyin ve patlama zamanını dört basamak doğrulukla tahmin edin. Patlamaya yakın yerde adım küçülmelidir ya da program $w = 1/y$ değişkenine geçmelidir: $w$ için denklemi türetin ve onu kullanın. Aynısını $y(0) = 0.8$ ve $y(0) = 0.75$ için yineleyin. $y(0)$, @fig:foe-opening içindeki değer olan $0.7290$'a yaklaşırken patlama zamanına ne olur?
:::

::: exercise exr:exu-lean {level=2 lean=true}
Lean ve Mathlib'de `ODE_solution_unique` teoremi şunu söyler: $[a, b]$ üzerinde $\mathbf{x}' = \mathbf{v}(t, \mathbf{x})$ denkleminin $a$ noktasında aynı değeri alan iki çözümü, $\mathbf{v}(t, \cdot)$ fonksiyonu her iki çözümü de içeren bir küme üzerinde Lipschitz ise $[a, b]$ üzerinde çakışır. Bunu kullanarak, $f' = f$, $g' = g$ ve $f(0) = g(0)$ koşullarını sağlayan $f, g \colon \mathbb{R} \to \mathbb{R}$ fonksiyonlarının her $b$ için $[0, b]$ üzerinde çakıştığını ispatlayın. Sonra $f' = f$ ve $f(0) = 1$ koşullarını sağlayan bir fonksiyonun $[0, b]$ üzerinde $\exp$ olduğunu çıkarın.
:::

::: lean exr:exu-lean
:::

::: exercise exr:exu-comparison {level=3}
$f$, $\mathbb{R}^2$ üzerinde sürekli ve yerel Lipschitz olsun. $y$ de $y(t_0) = b$ koşuluyla $y' = f(t, y)$ denkleminin $(\omega_-, \omega_+)$ üzerindeki maksimal çözümü olsun.

1. Her $t$ ve her $y \ge 1$ için $f(t, y) \ge y^2$ olsun ve $b \ge 1$ olsun. $\omega_+ \le t_0 + 1/b$ olduğunu gösterin.
2. Her yerde $|f(t, y)| \le 1 + y^2$ olsun. $\omega_+ \ge t_0 + \pi/2 - \arctan|b|$ olduğunu gösterin.
3. Her iki maddeyi de $y(0) = 1$ koşuluyla $y' = y^2 + 1/(1 + t^2)$ denklemine uygulayın.
:::

::: exercise exr:exu-bounded-global {level=3}
$\mathbf{f} \colon \mathbb{R}^n \to \mathbb{R}^n$ yerel Lipschitz olsun. $\mathbf{x}$ de $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ denkleminin $(\omega_-, \omega_+)$ üzerindeki maksimal çözümü olsun.

1. $\mathbf{x}$, $[0, \omega_+)$ üzerinde sınırlıysa $\omega_+ = \infty$ olduğunu gösterin.
2. $\omega_+ = \infty$ ve $t \to \infty$ iken $\mathbf{x}(t) \to \mathbf{p}$ ise $\mathbf{f}(\mathbf{p}) = \mathbf{0}$ olduğunu gösterin.
3. $\omega_+ = \infty$ olan ama yakınsamayan sınırlı bir çözüm örneği verin.
:::

::: exercise exr:exu-periodic {level=3}
$\mathbf{x}$, bir $t_1 < t_2$ için $\mathbf{x}(t_1) = \mathbf{x}(t_2)$ olan ve $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ denkleminin bir maksimal çözümü olsun. $T = t_2 - t_1$ olsun. $\mathbf{x}$ fonksiyonunun bütün $\mathbb{R}$ üzerinde tanımlı olduğunu, her $t$ için $\mathbf{x}(t + T) = \mathbf{x}(t)$ olduğunu ve yörüngenin $\mathbf{x}([t_1, t_2])$ kapalı eğrisi olduğunu gösterin. $\mathbf{x}$ sabit değilse, $\mathbf{x}(t + p) = \mathbf{x}(t)$ eşitliğini her $t$ için sağlayan en küçük bir $p > 0$ sayısının var olduğunu gösterin.
:::

::: exercise exr:exu-sublevel {level=3}
$\mathbf{f} \colon \mathbb{R}^n \to \mathbb{R}^n$ yerel Lipschitz olsun.

1. $H \colon \mathbb{R}^n \to \mathbb{R}$, $C^1$ sınıfından olsun, her yerde $\nabla H \cdot \mathbf{f} \le 0$ olsun ve her $\{ H \le c \}$ kümesi kompakt olsun. Bu kümelerin pozitif değişmez olduğunu ve her çözümün her $t \ge 0$ için var olduğunu gösterin.
2. Öklid normu için, $\lVert \mathbf{x} \rVert = R$ olan her $\mathbf{x}$ için $\mathbf{x} \cdot \mathbf{f}(\mathbf{x}) < 0$ olsun. $\bar B(\mathbf{0}, R)$ kapalı yuvarının pozitif değişmez olduğunu gösterin.
3. $\mathbf{0}$ merkezli her kapalı yuvarın $x' = -x + y^2$, $y' = -y - xy$ sistemi için pozitif değişmez olduğunu ve her çözümün her $t \ge 0$ için var olduğunu gösterin.
:::

::: exercise exr:exu-osgood-paper {level=4 source=osgood1898}
Osgood 1898 tarihli makalesinde [@osgood1898], $f$ sürekli olduğunda Lipschitz koşulu olmadan $dy/dx = f(x, y)$ denkleminin bir çözümü olduğunu ispatladı ve çözümün tek olması için $f$ üzerinde daha zayıf bir koşul verdi. @def:exu-osgood-condition tanımındaki koşul şu anlamda daha fazla zayıflatılamaz. $\omega$, $[0, \infty)$ üzerinde sürekli, artan ve içbükey olsun; $\omega(0) = 0$ olsun, $r > 0$ için $\omega(r) > 0$ olsun ve $\int_0^1 dr/\omega(r) < \infty$ olsun.

1. $a, b \ge 0$ için $|\omega(a) - \omega(b)| \le \omega(|a - b|)$ olduğunu ve $f(y) = \omega(|y|)$ fonksiyonunun $|f(y) - f(z)| \le \omega(|y - z|)$ eşitsizliğini sağladığını gösterin.
2. $y' = \omega(|y|)$, $y(0) = 0$ probleminin, $y = 0$ çözümünden başka, $t > 0$ için pozitif olan bir çözümü olduğunu gösterin.
3. Hangi $\omega(r) = r^\alpha$ fonksiyonları @eq:exu-osgood-integral koşulunu sağlar?
:::

::: exercise exr:exu-lindelof-paper {level=4 source=lindelof1894}
Picard, yinelemelerinin $|t - t_0| \le h$ aralığında yakınsadığını ispatladı. Burada $h$, $a$, $b/M$ ve $1/L$ sayılarından küçüktür ve $L$ Lipschitz sabitidir. Lindelöf'ün notu [@lindelof1894] $1/L$ sınırını kaldırır. Onun sonucunu, $|t - t_0| \le a$, $|y - y_0| \le b$ dikdörtgeni üzerinde tek bir denklem için, $h = \min(a, b/M)$ ile ispatlayın. Yinelemelerin dikdörtgen içinde kaldığını ve şu eşitsizliği tümevarımla gösterin:
$$ |\varphi_{k+1}(t) - \varphi_k(t)| \le \frac{M L^k |t - t_0|^{k+1}}{(k + 1)!} , $$
buradan düzgün yakınsaklığı çıkarın. Aynı aralığa ulaşan N3'teki ağırlıklı normla (@def:cmap-weighted-norm) karşılaştırın.
:::
