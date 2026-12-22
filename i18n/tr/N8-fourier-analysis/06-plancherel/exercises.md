---
title: "Alıştırmalar"
source: content/N8-fourier-analysis/06-plancherel/exercises.md
source_hash: "e475604f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:plch-exp-norms {level=1}
$a > 0$ ve $\mathbb{R}$ üzerinde $f(x) = e^{-a|x|}$ olsun. $\lVert f \rVert_2^2 = \frac1a$ ve $\hat f(\xi) = \frac{2a}{a^2 + 4\pi^2 \xi^2}$ olduğunu gösterin. Buradan $\int_{-\infty}^{\infty} \frac{d\xi}{(a^2 + 4\pi^2 \xi^2)^2} = \frac{1}{4a^3}$ olduğunu çıkarın.
:::

::: exercise exr:plch-sinc-square {level=1}
$a > 0$ olsun. $\mathbf{1}_{[-a, a]}$'nın dönüşümünü bulun ve buradan $\int_{-\infty}^{\infty} \big( \frac{\sin 2\pi a \xi}{\pi \xi} \big)^2 \, d\xi = 2a$ olduğunu çıkarın.
:::

::: exercise exr:plch-h3 {level=1}
$h_3(x) = 4\sqrt{2\pi} \, (4\pi x^3 - 3x) e^{-\pi x^2}$ olduğunu gösterin ve @prop:ftr-derivative önermesinin türev kurallarını kullanarak $\mathcal{F} h_3 = i h_3$ olduğunu kontrol edin.
:::

::: exercise exr:plch-double {level=2}
Her $f \in L^2(\mathbb{R}^n)$ ve hemen her $x$ için $\mathcal{F}(\mathcal{F} f)(x) = f(-x)$ olduğunu gösterin. Hermite fonksiyonlarını kullanmayın.
:::

::: exercise exr:plch-oscillator {level=2}
$-h_n'' + 4\pi^2 x^2 h_n = 2\pi (2n + 1) h_n$ olduğunu gösterin. $C$, Kısım 6.4'ün operatörü ve $D g = x g + \frac{1}{2\pi} g'$ olsun. $n = 0$ için sağ taraf $0$ olmak üzere $D h_n = \frac{2n}{\sqrt{2\pi}} h_{n-1}$ olduğunu kontrol edin ve $C D + D C$'yi iki yolla hesaplayın.
:::

::: exercise exr:plch-sinc-cube {level=2}
$B = \pi \mathbf{1}_{[-1/(2\pi), 1/(2\pi)]}$ olsun. $\hat B(x) = \frac{\sin x}{x}$ olduğunu gösterin, $B * B$'yi hesaplayın ve Plancherel teoremini kullanarak $\int_{-\infty}^{\infty} \big( \frac{\sin x}{x} \big)^3 \, dx = \frac{3\pi}{4}$ olduğunu gösterin.
:::

::: exercise exr:plch-hilbert-cos {level=2}
$H_\varepsilon$, @prop:plch-principal-value önermesindeki gibi olsun. $\cos \notin L^2(\mathbb{R})$ olmasına rağmen, $\varepsilon \to 0$ iken her $x$ için $H_\varepsilon \cos(x) \to \sin x$ olduğunu gösterin.
:::

::: exercise exr:plch-hilbert-interval {level=2}
$a < b$ olsun. $x \ne a, b$ için $H \mathbf{1}_{[a, b]}(x) = \frac{1}{\pi} \ln \big| \frac{x - a}{x - b} \big|$ ve $\int_{-\infty}^{\infty} \frac{1}{\pi^2} \ln^2 \big| \frac{x - a}{x - b} \big| \, dx = b - a$ olduğunu gösterin.
:::

::: exercise exr:plch-chirp {level=2}
@eq:plch-chirp eşitliğini ispatlayın ve $c_p$'yi bulun. $c_4 = 1.0676$ olduğunu ve $\lVert \hat f_t \rVert_{4/3} / \lVert f_t \rVert_4 \to \infty$ olduğunu, bunun da $t^{1/4}$ gibi gerçekleştiğini gösterin.
:::

::: exercise exr:plch-schwartz-second {level=3}
@thm:plch-schwartz teoreminin ikinci bir ispatını verin. $f \in \mathcal{S}(\mathbb{R}^n)$ için @eq:plch-autocorrelation ile verilen $A_f$ otokorelasyonunun $\mathcal{S}(\mathbb{R}^n)$'de olduğunu ve $\hat A_f = |\hat f|^2$ olduğunu, @prop:plch-autocorrelation önermesini kullanmadan gösterin. Sonra $A_f$ için ters çevirme formülünü $0$'da hesaplayın.
:::

::: exercise exr:plch-gauss-proof {level=3}
$f \in L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$ ve $g = A_f$ olsun. $\lVert \hat f \rVert_2 = \lVert f \rVert_2$ olduğunu @thm:plch-schwartz teoremini ve @prop:plch-autocorrelation önermesini kullanmadan ispatlayın.

1. $g$'nin sürekli ve integrallenebilir olduğunu ve $\hat g = |\hat f|^2$ olduğunu gösterin.
2. $G_\delta(x) = \delta^{-n/2} e^{-\pi |x|^2 / \delta}$, Bölüm 5'in $\hat G_\delta(\xi) = e^{-\pi \delta |\xi|^2}$ olan Gauss çekirdeği olsun (@eq:ftr-gauss-kernel). $\int |\hat f|^2 \hat G_\delta = \int g \, G_\delta$ olduğunu gösterin.
3. $\delta \to 0$ alın ve $\lVert \hat f \rVert_2 = \lVert f \rVert_2$ sonucuna ulaşın.
:::

::: exercise exr:plch-generating {level=3}
@prop:plch-hermite-transform önermesini $\sum_{n \ge 0} H_n(y) \frac{t^n}{n!} = e^{2yt - t^2}$ üreteç fonksiyonuyla ispatlayın. Bu özdeşliği @eq:plch-rodrigues ve Taylor formülünden gösterin. Buradan $\sum_n h_n(x) \frac{t^n}{n!}$ için kapalı bir biçim çıkarın, dönüşümünü alın ve $t^n$'nin katsayılarını karşılaştırın.
:::

::: exercise exr:plch-conjugate {level=3}
$f \in L^2(\mathbb{T})$ için, $\tilde f \in L^2(\mathbb{T})$ katsayıları $-i \operatorname{sgn}(n) \hat f(n)$ olan fonksiyon olsun.

1. $\lVert \tilde f \rVert_2^2 = \lVert f \rVert_2^2 - |\hat f(0)|^2$ ve $\tilde{\tilde f} = -f + \hat f(0)$ olduğunu gösterin.
2. $f$ gerçek olduğunda $\tilde f$'nin de gerçek olduğunu ve $f + i \tilde f$'de hiç negatif frekans bulunmadığını gösterin.
3. $0 \le r < 1$ olmak üzere $f(\theta) = \frac{1 - r^2}{1 - 2r \cos \theta + r^2}$ için $\tilde f$'yi bulun.
:::

::: exercise exr:plch-projections {level=3}
$k = 0, 1, 2, 3$ için $L^2(\mathbb{R}^n)$ üzerinde $P_k = \frac14 \sum_{j=0}^{3} i^{jk} \mathcal{F}^j$ olsun. Yalnızca $\mathcal{F}$'nin üniter olduğunu ve $\mathcal{F}^4 = I$ olduğunu kullanın. $P_k$'lerin ortogonal izdüşümler olduğunu, $j \ne k$ için $P_j P_k = 0$ ve $P_0 + P_1 + P_2 + P_3 = I$ olduğunu ve $\mathcal{F} P_k = (-i)^k P_k$ olduğunu gösterin. Buradan $P_k$'nin görüntüsünün, $(-i)^k$'nin özuzayı olduğunu çıkarın.
:::

::: exercise exr:plch-plancherel-1910 {level=4 source=plancherel1910}
Plancherel, $f \in L^2(\mathbb{R})$'nin dönüşümünü bir integralin türeviyle tanımladı. Hemen her $\xi$ için şunun geçerli olduğunu gösterin:
$$ \mathcal{F} f(\xi) = \frac{d}{d\xi} \int_{-\infty}^{\infty} f(x) \, \frac{e^{-2\pi i x \xi} - 1}{-2\pi i x} \, dx . $$
:::

::: exercise exr:plch-wiener {level=4 source=wiener1933}
Wiener, $L^2(\mathbb{R})$ üzerindeki dönüşümü Hermite fonksiyonlarından kurdu. $e_n = h_n / \lVert h_n \rVert_2$ olsun ve $W f = \sum_n (-i)^n \langle e_n, f \rangle e_n$ diye tanımlayın.

1. @thm:plch-hermite-basis ve @thm:hilb-parseval teoremlerini kullanarak $W$'nin üniter olduğunu ve $W^4 = I$ olduğunu gösterin.
2. $a$ gerçek ve $g(x) = e^{-\pi (x - a)^2}$ olsun. $g$'yi @exr:plch-generating alıştırmasındaki üreteç fonksiyonla açın ve $W g = \hat g$ olduğunu gösterin.
3. $f \in L^1(\mathbb{R}) \cap L^2(\mathbb{R})$ olsun. Her $n$ için $\int \hat f \, h_n = \int (W f) \, h_n$ olduğunu gösterin. Buradan $W f = \hat f$ olduğunu, dolayısıyla $n = 1$ için @thm:plch-plancherel teoreminin 2. maddesini çıkarın.
:::

::: exercise exr:plch-hermite-compute {level=2 compute=true}
`examples/N8/plancherel` içindeki `Hermite` fonksiyonunu kullanarak $e_0, \dots, e_{19}$'u $[-10, 10]$ üzerinde $0.001$ adımıyla hesaplayın.

1. $\langle e_j, e_k \rangle$ iç çarpımlarının matrisini ve bu matrisin birim matrise en büyük uzaklığını yamuk kuralıyla hesaplayın.
2. $\xi \in [-3, 3]$ için $\mathcal{F} e_5$'i `Transform` ile hesaplayın ve $-i e_5$ ile karşılaştırın.
3. 1\. maddedeki toplamların neden yamuk kuralının $h^2$ mertebesinin çok ötesinde doğru olduğunu açıklayın.
:::

::: exercise exr:plch-lean {level=2 lean=true}
Mathlib'de `MeasureTheory.Lp.norm_fourier_eq`, $L^2$ üzerindeki Fourier dönüşümünün normu koruduğunu söyler. Lean'de her `f : Lp (α := ℝ) ℂ 2` için $\lVert \mathcal{F} f \rVert = \lVert f \rVert$ olduğunu ifade edin ve bunu lemmayı uygulayarak ispatlayın. Bu, @thm:plch-plancherel teoreminin hangi maddesidir?
:::

## Konuşalım

- $f \in L^2$ olduğunda $\int f(x) e^{-2\pi i x \xi} \, dx$ integrali her $\xi$ için ıraksayabilir, ama $\mathcal{F} f$ yine de tanımlıdır. Bir arkadaşınıza $\mathcal{F} f$'nin hangi anlamda $f$'nin dönüşümü olduğunu açıklayın.
- Dönüşümün dört özdeğeri vardır: $1, -i, -1, i$. $\mathcal{F}^2$'nin bir fonksiyona ne yaptığını ve $\mathcal{F}^4 = I$'nın neden bundan çıktığını tartışın.
- Hilbert dönüşümü $L^2$ normunu korur, ama sınırlı bir kutuyu sınırsız bir fonksiyona dönüştürür. Hangi normları denetim altında tuttuğunu tartışın.
- Proje: birkaç $t$ için $e^{-\pi (1 - i t) x^2}$'nin kesilmiş hâllerinin dönüşümlerini hesaplayın ve $|\hat f_t|$'yi $|f_t|$'nin yanında çizin.
