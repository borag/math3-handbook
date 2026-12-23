---
title: "İntegrallenebilir bir fonksiyonun dönüşümü"
source: content/N8-fourier-analysis/05-fourier-transform/02-ftr-l1.md
source_hash: "43fc9346"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çember üzerinde integrallenebilir bir fonksiyonun katsayıları, mutlak değerinin ortalamasıyla sınırlıdır ve $0$'a yakınsar (@thm:fser-riemann-lebesgue). $\mathbb{R}^n$ üzerinde de aynısı geçerlidir; bir dizinin yerini burada düzgün süreklilik alır. $\lVert f \rVert_1 = \int_{\mathbb{R}^n} |f|$ yazarız.

::: theorem thm:ftr-riemann-lebesgue (Riemann-Lebesgue lemması)
$f \in L^1(\mathbb{R}^n)$ olsun. O zaman her $\xi$ için $|\hat f(\xi)| \le \lVert f \rVert_1$ olur, $\hat f$ fonksiyonu $\mathbb{R}^n$ üzerinde düzgün süreklidir ve $|\xi| \to \infty$ iken $\hat f(\xi) \to 0$ olur.
:::

::: proof
Sınır geçerlidir, çünkü @eq:ftr-transform integrandının modülü $|f|$'dir. Dönüşüm doğrusaldır, dolayısıyla $f, g \in L^1(\mathbb{R}^n)$ için $\sup_\xi |\hat f(\xi) - \hat g(\xi)| \le \lVert f - g \rVert_1$ olur.

$\xi, h \in \mathbb{R}^n$ için şu geçerlidir:
$$ |\hat f(\xi + h) - \hat f(\xi)| \le \int_{\mathbb{R}^n} |f(x)| \, \big| e^{-2\pi i x \cdot h} - 1 \big| \, dx . $$
Sağ taraf $\xi$'ye bağlı değildir. $2 |f|$ sınırıyla, baskın yakınsaklık (@thm:mct-dominated) gereğince $h \to 0$ iken $0$'a yakınsar. Demek ki $\hat f$ düzgün süreklidir.

$Q = [a_1, b_1] \times \dots \times [a_n, b_n]$ bir kutu olsun. $\prod_j \mathbf{1}_{[a_j, b_j]}(x_j) e^{-2\pi i x_j \xi_j}$ çarpımının integrali @thm:fub-fubini gereğince çarpanlarına ayrılır, dolayısıyla şu geçerlidir:
$$ \widehat{\mathbf{1}_Q}(\xi) = \prod_{j=1}^{n} \int_{a_j}^{b_j} e^{-2\pi i x_j \xi_j} \, dx_j , \qquad \Big| \int_{a_j}^{b_j} e^{-2\pi i x_j \xi_j} \, dx_j \Big| \le \min\Big( b_j - a_j, \frac{1}{\pi |\xi_j|} \Big) . $$
Koordinatlardan en az biri için $|\xi_j| \ge |\xi| / \sqrt{n}$'dir, dolayısıyla $|\widehat{\mathbf{1}_Q}(\xi)| \le \frac{\sqrt n}{\pi |\xi|} \prod_{k \ne j} (b_k - a_k)$ olur ve bu $0$'a yakınsar. Doğrusallık gereğince her $s$ basamak fonksiyonu için $\hat s(\xi) \to 0$ olur. $\varepsilon > 0$ olsun. Basamak fonksiyonları $L^1(\mathbb{R}^n)$'de yoğundur (@thm:lsp-dense), dolayısıyla $\lVert f - s \rVert_1 < \varepsilon$ olan bir $s$ vardır. O zaman $|\hat f(\xi)| \le \varepsilon + |\hat s(\xi)|$ ve $\limsup_{|\xi| \to \infty} |\hat f(\xi)| \le \varepsilon$ olur.
:::

::: lean thm:ftr-riemann-lebesgue
:::

Demek ki $\hat f$, sonsuzda $0$'a yakınsayan sürekli fonksiyonların $C_0(\mathbb{R}^n)$ uzayındadır. Lemma bir hız vermez. @ex:ftr-four örneğinin 1. maddesindeki $\frac{\sin \pi \xi}{\pi \xi}$ dönüşümü $0$'a $\frac{1}{\pi |\xi|}$ gibi yakınsar ve @fig:ftr-riemann-lebesgue içindeki resim bunun ne kadar yavaş olduğunu gösteriyor. Bu dönüşüm integrallenebilir değildir (@prop:lint-sinc), dolayısıyla $f$ fonksiyonu $L^1$'de olduğunda $\hat f$ orada olmak zorunda değildir. @exr:ftr-slow-decay, dönüşümleri $|\xi|$'nin verilen herhangi bir kuvvetinden daha yavaş azalan integrallenebilir fonksiyonlar kurar.

::: figure fig:ftr-riemann-lebesgue {fig=n8-ftr-riemann-lebesgue width=0.85}
$[-\frac12, \frac12]$'nin gösterge fonksiyonunun $[0, 10]$ üzerindeki $\frac{\sin \pi \xi}{\pi \xi}$ dönüşümü ve $\pm \frac{1}{\pi \xi}$ zarfı (kesikli çizgi). Sıfırlar, sıfırdan farklı tam sayılardır. $\xi = 9.5$ noktasında dönüşümün büyüklüğü hâlâ $\frac{1}{9.5 \pi} \approx 0.0335$'tir.
:::

Sonraki kurallar, dönüşümün $\mathbb{R}^n$'nin hareketlerine nasıl yanıt verdiğini söyler. Tersinir bir $A$ matrisi için $A^{-1}$'in transpozunu $A^{-\mathsf T}$ ile gösteririz.

::: proposition prop:ftr-rules (Öteleme, modülasyon ve doğrusal dönüşümler)
$f \in L^1(\mathbb{R}^n)$ ve $h, \eta \in \mathbb{R}^n$ olsun, $A$ da tersinir bir gerçek $n \times n$ matrisi olsun.

1. $g(x) = f(x - h)$ ise $\hat g(\xi) = e^{-2\pi i h \cdot \xi} \hat f(\xi)$ olur.
2. $g(x) = e^{2\pi i x \cdot \eta} f(x)$ ise $\hat g(\xi) = \hat f(\xi - \eta)$ olur.
3. $g(x) = f(A x)$ ise $\hat g(\xi) = |\det A|^{-1} \hat f(A^{-\mathsf T} \xi)$ olur. Özel olarak $\delta > 0$ için $f(\delta x)$ fonksiyonunun dönüşümü $\delta^{-n} \hat f(\xi / \delta)$, $f(-x)$ fonksiyonunun dönüşümü $\hat f(-\xi)$'dir.
4. $\overline{f}$ fonksiyonunun dönüşümü $\overline{\hat f(-\xi)}$'dir. Demek ki $f$ gerçek değerli bir çift fonksiyonsa $\hat f$ de gerçek değerli bir çift fonksiyondur.
:::

::: proof
Madde 1: öteleme altında değişmezlik (@prop:lint-translation) gereğince $x = y + h$ koyun. O zaman $e^{-2\pi i (y + h) \cdot \xi} = e^{-2\pi i h \cdot \xi} e^{-2\pi i y \cdot \xi}$ olur. Madde 2: $e^{2\pi i x \cdot \eta} e^{-2\pi i x \cdot \xi} = e^{-2\pi i x \cdot (\xi - \eta)}$. Madde 3: $y = Ax$ koyun. @thm:cvar-change-of-variables gereğince $dy = |\det A| \, dx$'tir ve $x \cdot \xi = A^{-1} y \cdot \xi = y \cdot A^{-\mathsf T} \xi$ olur. Genleşme $A = \delta I$, yansıma $A = -I$ durumudur. Madde 4: @eq:ftr-transform eşitliğinin eşleniğini alın. $f$ gerçek değerli bir çift fonksiyonsa 3 ve 4. maddeler $\hat f(\xi) = \hat f(-\xi) = \overline{\hat f(\xi)}$ verir.
:::

::: lean prop:ftr-rules
:::

Öteleme bir faza, modülasyon da ötelemeye dönüşür. Genleşme, $x$'teki genişliği $\xi$'deki genişlikle takas eder. @fig:ftr-dilation içindeki resim bunu @ex:ftr-four örneğinin 3. maddesindeki Gauss fonksiyonu için gösteriyor. $e^{-\pi x^2 / \delta^2}$ fonksiyonunun dönüşümü $\delta \, e^{-\pi \delta^2 \xi^2}$'dir, dolayısıyla dar bir fonksiyonun dönüşümü geniştir. Bölüm 11 bu takası belirsizlik ilkesi olarak kesin biçimde ifade eder.

::: figure fig:ftr-dilation {fig=n8-ftr-dilation width=0.95}
(a) $\delta = \frac12$ (düz çizgi) ve $\delta = 2$ (kesikli çizgi) için $e^{-\pi x^2 / \delta^2}$ Gauss fonksiyonları. (b) Bunların $\delta \, e^{-\pi \delta^2 \xi^2}$ dönüşümleri. Dar fonksiyonun dönüşümü $\frac12$ yüksekliğinde, alçak ve geniş; geniş fonksiyonun dönüşümü $2$ yüksekliğinde, yüksek ve dardır. Her dönüşümün integrali $1$'dir, yani fonksiyonun $0$'daki değeridir.
:::

$\mathbb{R}^n$ üzerinde bir $f$ fonksiyonu, $f(x)$ yalnızca $|x|$'e bağlıysa radyaldir (@def:cvar-radial). Dönmeler onu değiştirmez ve 3. madde bunu dönüşüme aktarır.

::: proposition prop:ftr-radial (Radyal fonksiyonlar)
$f \in L^1(\mathbb{R}^n)$ radyal olsun. O zaman $\hat f$ radyaldir.
:::

::: proof
$A$ bir ortogonal matris olsun. O zaman $|\det A| = 1$, $A^{-\mathsf T} = A$ ve $f(Ax) = f(x)$'tir, dolayısıyla @prop:ftr-rules önermesinin 3. maddesi $\hat f(A \xi) = \hat f(\xi)$ verir. $|\xi| = |\xi'|$ olan herhangi iki nokta, bir ortogonal $A$ için $\xi' = A\xi$ eşitliğini sağlar, dolayısıyla $\hat f(\xi') = \hat f(\xi)$ olur.
:::

::: lean prop:ftr-radial
:::

::: check chk:ftr-l1
1. @prop:ftr-rules önermesinin 1. maddesini kullanarak $\mathbf{1}_{[0, 1]}$'in dönüşümünü @ex:ftr-four örneğinin 1. maddesinden bulun.
2. $e^{-|x|} \cos(2\pi x)$ fonksiyonunun dönüşümünü @prop:ftr-rules önermesinin 2. maddesiyle bulun.
3. $f \in L^1(\mathbb{R}^2)$ ve $f(x_1, x_2) = f(x_2, x_1)$ olsun. $\hat f$'nin hangi simetrisi vardır?
:::
