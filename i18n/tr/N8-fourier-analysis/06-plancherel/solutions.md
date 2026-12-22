---
title: "Çözümler"
source: content/N8-fourier-analysis/06-plancherel/solutions.md
source_hash: "cdaa5b15"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:plch-examples
1. $\int e^{-|x|} \, dx = 2$ ve $\int e^{-2|x|} \, dx = 1$'dir, dolayısıyla $e^{-|x|}$ iki uzayda da vardır. $\frac{1}{1 + |x|}$ fonksiyonu, $\int_0^R \frac{dx}{1 + x} = \ln(1 + R)$ olduğundan integrallenebilir değildir, ama $\int \frac{dx}{(1 + |x|)^2} = 2$'dir, dolayısıyla $L^2$'dedir.
2. $\hat s_R(0) = \frac{2}{\pi} \operatorname{Si}(\pi R)$'dir ve bu $\frac{2}{\pi} \cdot \frac{\pi}{2} = 1 = \chi(0)$'a yakınsar.
3. Kısım 6.3'ün gösterdiği gibi, uzaklığın karesi $\frac{1}{\pi^2 R}$'ye yakındır, dolayısıyla uzaklık $R^{-1/2}$ gibi azalır. $R$'yi $4$ ile çarpmak onu yarıya indirir.
:::

::: answer chk:plch-schwartz
1. Burada $\hat f = f$'dir ve iki taraf da $\int e^{-2\pi x^2} \, dx = \frac{1}{\sqrt 2}$'ye eşittir.
2. $\check g(x) = \hat g(-x)$'tir ve $x \mapsto -x$ değişken değişikliği $\lVert \check g \rVert_2 = \lVert \hat g \rVert_2 = \lVert g \rVert_2$ verir.
3. $b = 2\pi$ ile $\lVert f \rVert_2^2 = \frac{\sqrt\pi}{2 (2\pi)^{3/2}} = \frac{1}{4\sqrt2 \, \pi}$ olur. $\hat f = -i f$ olduğundan dönüşümün normu aynıdır.
:::

::: answer chk:plch-extension
1. $\varepsilon > 0$ verilsin, $\delta = \varepsilon$ alın. O zaman $\lVert f - g \rVert < \delta$, $\lVert T f - T g \rVert < \varepsilon$ verir.
2. $f$, $L^1 \cap L^2$'dedir, dolayısıyla $\mathcal{F} f(\xi) = \int_0^1 e^{-2\pi i x \xi} \, dx = \frac{1 - e^{-2\pi i \xi}}{2\pi i \xi} = e^{-\pi i \xi} \frac{\sin \pi \xi}{\pi \xi}$ olur.
3. $\frac{\sin 2\pi x}{2\pi x} = s(2x)$ fonksiyonunun dönüşümü $\frac12 \chi(\frac{\xi}{2}) = \frac12 \mathbf{1}_{[-1, 1]}$'dir. İki fonksiyon da gerçektir, dolayısıyla integral $\langle \chi, \frac12 \mathbf{1}_{[-1, 1]} \rangle = \frac12$'dir.
:::

::: answer chk:plch-hermite
1. $H_2 = 2y \cdot 2y - 2 = 4y^2 - 2$ ve $H_3 = 2y (4y^2 - 2) - 4 \cdot 2y = 8y^3 - 12y$.
2. $\lVert h_2 \rVert_2^2 = 2^{3/2} \cdot 2 = 4\sqrt2$.
3. $\mathcal{F} f = -i e_1 + i e_3$'tür. $e_1$ ve $e_3$ bağımsız olduğundan bu, $e_1 + e_3$'ün bir katı değildir. Demek ki $f$ bir özvektör değildir.
:::

::: answer chk:plch-convolution
1. $|f g| \le \frac12 (|f|^2 + |g|^2)$'dir ve sağ taraf integrallenebilirdir.
2. $A_f(x)$, $[0, 2] \cap [-x, 2 - x]$ kümesinin uzunluğudur, dolayısıyla $A_f(x) = \max(2 - |x|, 0)$'dır.
3. $A_f(-x) = \int \overline{f(y)} f(y - x) \, dy$ içinde $y = z + x$ koyun. Bu, $\int \overline{f(z + x)} f(z) \, dz = \overline{A_f(x)}$ verir.
:::

::: answer chk:plch-hilbert
1. @thm:plch-hilbert-unitary gereğince $H(H f) = -f$ ve $\lVert H f \rVert_2 = \lVert f \rVert_2$ olur.
2. $g \mapsto g(-\cdot)$ yansıması $\mathcal{F}$ ve $\mathcal{F}^{-1}$ ile değişmelidir. Demek ki $\mathcal{F} f$ çift fonksiyondur ve $m$ tek fonksiyon olduğundan $m \, \mathcal{F} f$ tek fonksiyondur. Demek ki $H f$ tek fonksiyondur.
3. Kutu sınırlıdır, ama Hilbert dönüşümü @eq:plch-hilbert-box gereğince $\pm 1$ yakınında sınırsızdır.
:::

::: answer chk:plch-lp
1. $p = 1$ için $p' = \infty$'dur ve eşitsizlik $\lVert \hat f \rVert_\infty \le \lVert f \rVert_1$ olduğunu söyler. $p = 2$ için $\lVert \mathcal{F} f \rVert_2 \le \lVert f \rVert_2$ olduğunu söyler; Plancherel teoremi bunu bir eşitliğe güçlendirir.
2. $q = 2$ ve $p = 1$ ile $\lVert \hat f_\lambda \rVert_2 / \lVert f_\lambda \rVert_1 = \lambda^{1/2} \lVert \hat f \rVert_2 / \lVert f \rVert_1$ olur ve bu, Gauss fonksiyonu için $\lambda \to \infty$ iken sınırsızdır.
3. $p = \frac43$ için $\frac14 - \frac{1}{2p} = -\frac18$ üssü negatiftir. Oran $|t|$'ye göre azalır ve $t = 0$'daki değeri, Gauss fonksiyonunun $0.936687$ oranıdır.
:::

## Çözümler

::: solution exr:plch-exp-norms
$\lVert f \rVert_2^2 = 2 \int_0^\infty e^{-2ax} \, dx = \frac1a$'dır. Sonra $\hat f(\xi) = 2 \operatorname{Re} \int_0^\infty e^{-(a + 2\pi i \xi) x} \, dx = 2 \operatorname{Re} \frac{1}{a + 2\pi i \xi} = \frac{2a}{a^2 + 4\pi^2 \xi^2}$ olur. $f \in L^1 \cap L^2$ olduğundan @thm:plch-plancherel teoreminin 2. maddesi $4a^2 \int \frac{d\xi}{(a^2 + 4\pi^2 \xi^2)^2} = \frac1a$ verir ve integral $\frac{1}{4a^3}$'tür.
:::

::: solution exr:plch-sinc-square
$\int_{-a}^{a} e^{-2\pi i x \xi} \, dx = \frac{e^{2\pi i a \xi} - e^{-2\pi i a \xi}}{2\pi i \xi} = \frac{\sin 2\pi a \xi}{\pi \xi}$. Gösterge fonksiyonu $L^1 \cap L^2$'dedir ve $\lVert \mathbf{1}_{[-a, a]} \rVert_2^2 = 2a$'dır; integrali Plancherel teoremi verir.
:::

::: solution exr:plch-h3
$y = \sqrt{2\pi} x$ ile $H_3(y) = 8y^3 - 12y = 4\sqrt{2\pi} \, (4\pi x^3 - 3x)$ olur. $g = e^{-\pi x^2}$ olsun, dolayısıyla $\hat g = g$'dir. $x^k g$'nin dönüşümü $(\frac{i}{2\pi})^k g^{(k)}$'dir. Burada $g' = -2\pi \xi g$ ve $g''' = (12\pi^2 \xi - 8\pi^3 \xi^3) g$'dir, dolayısıyla $x g$ ve $x^3 g$'nin dönüşümleri $-i \xi g$ ve $i (\xi^3 - \frac{3\xi}{2\pi}) g$'dir. Demek ki $\mathcal{F} h_3 = 4\sqrt{2\pi} \, i \, (4\pi \xi^3 - 6\xi + 3\xi) g = i h_3$ olur.
:::

::: solution exr:plch-double
$f \in \mathcal{S}(\mathbb{R}^n)$ için @thm:ftr-inversion gereğince $\mathcal{F}(\hat f)(x) = \int \hat f(\xi) e^{2\pi i (-x) \cdot \xi} \, d\xi = f(-x)$ olur. $f \mapsto \mathcal{F} \mathcal{F} f$ ve $f \mapsto f(-\cdot)$ dönüşümleri $L^2(\mathbb{R}^n)$'nin izometrileridir, dolayısıyla süreklidirler. Yoğun $\mathcal{S}(\mathbb{R}^n)$ kümesinde çakışırlar, dolayısıyla $L^2(\mathbb{R}^n)$ üzerinde de çakışırlar.
:::

::: solution exr:plch-oscillator
$y = \sqrt{2\pi} x$ değişkeninde $C = \frac{1}{\sqrt{2\pi}} (y - \frac{d}{dy})$ ve $D = \frac{1}{\sqrt{2\pi}} (y + \frac{d}{dy})$'dir. @prop:plch-hermite-transform önermesinin ispatı $C h_n = \frac{1}{\sqrt{2\pi}} h_{n+1}$ verir; ayrıca $D h_n = \frac{1}{\sqrt{2\pi}} H_n'(y) e^{-y^2/2} = \frac{2n}{\sqrt{2\pi}} h_{n-1}$ olur. Demek ki $C D h_n = \frac{n}{\pi} h_n$ ve $D C h_n = \frac{n + 1}{\pi} h_n$, dolayısıyla $(C D + D C) h_n = \frac{2n + 1}{\pi} h_n$ olur. Öte yandan $\frac{d}{dx}(x g) = x g' + g$ eşitliği $C D + D C = 2x^2 - \frac{1}{2\pi^2} \frac{d^2}{dx^2}$ verir. $2\pi^2$ ile çarpmak iddiayı verir.
:::

::: solution exr:plch-sinc-cube
$\hat B(x) = \pi \int_{-1/(2\pi)}^{1/(2\pi)} e^{-2\pi i x \xi} \, d\xi = \frac{\sin x}{x}$. $B * B$ evrişimi $\pi^2 \max(\frac1\pi - |\xi|, 0)$ üçgenidir ve @thm:ftr-convolution gereğince dönüşümü $(\frac{\sin x}{x})^2$'dir. Bütün fonksiyonlar gerçektir, dolayısıyla Plancherel teoremi şunu verir:
$$ \int \Big( \frac{\sin x}{x} \Big)^3 dx = \langle \mathcal{F}(B * B), \mathcal{F} B \rangle = \langle B * B, B \rangle = \pi^3 \int_{-1/(2\pi)}^{1/(2\pi)} \Big( \frac1\pi - |\xi| \Big) d\xi = \pi^3 \cdot \frac{3}{4\pi^2} = \frac{3\pi}{4} . $$
:::

::: solution exr:plch-hilbert-cos
$\cos(x - y) = \cos x \cos y + \sin x \sin y$ diye açın. $\frac{\cos y}{y}$ içeren terim tek fonksiyondur ve simetrik küme üzerindeki integrali $0$'dır. Demek ki $H_\varepsilon \cos(x) = \frac{2}{\pi} \sin x \int_\varepsilon^{1/\varepsilon} \frac{\sin y}{y} \, dy$ olur ve bu, Dirichlet integrali gereğince $\sin x$'e yakınsar.
:::

::: solution exr:plch-hilbert-interval
$c = \frac{a + b}{2}$ ve $r = \frac{b - a}{2}$ olsun, dolayısıyla $\mathbf{1}_{[a, b]}(x) = \mathbf{1}_{[-1, 1]}(\frac{x - c}{r})$'dir. $-i \operatorname{sgn}(\xi)$ çarpanı $r > 0$ olan $\xi \mapsto r \xi$ altında değişmez, dolayısıyla $H$ bu genleşmeyle ve ötelemelerle değişmelidir. @eq:plch-hilbert-box gereğince şu geçerlidir:
$$ H \mathbf{1}_{[a, b]}(x) = \frac{1}{\pi} \ln \Big| \frac{(x - c)/r + 1}{(x - c)/r - 1} \Big| = \frac{1}{\pi} \ln \Big| \frac{x - a}{x - b} \Big| . $$
Bu fonksiyon gerçektir ve @thm:plch-hilbert-unitary $\lVert H \mathbf{1}_{[a, b]} \rVert_2^2 = b - a$ verir.
:::

::: solution exr:plch-chirp
$\lVert f_t \rVert_p^p = \int e^{-p\pi x^2} \, dx = p^{-1/2}$'dir, dolayısıyla $\lVert f_t \rVert_p = p^{-1/(2p)}$ olur. $q = p'$ ile
$$ \lVert \hat f_t \rVert_q^q = (1 + t^2)^{-q/4} \int e^{-q\pi \xi^2 / (1 + t^2)} \, d\xi = (1 + t^2)^{-q/4} \Big( \frac{1 + t^2}{q} \Big)^{1/2} , $$
dolayısıyla $\lVert \hat f_t \rVert_q = q^{-1/(2q)} (1 + t^2)^{-1/4 + 1/(2q)}$ olur. $\frac{1}{2q} = \frac12 - \frac{1}{2p}$ olduğundan üs $\frac14 - \frac{1}{2p}$ ve $c_p = p^{1/(2p)} p'^{-1/(2p')}$'dir. $p = 4$ için $c_4 = 4^{1/8} (\frac43)^{-3/8} = 1.0676$'dır ve oran $c_4 (1 + t^2)^{1/8}$, yani $t^{1/4}$ mertebesindedir.
:::

::: hint exr:plch-schwartz-second
$f^*(x) = \overline{f(-x)}$ ile $A_f = f^* * f$'dir ve iki Schwartz fonksiyonunun evrişimi bir Schwartz fonksiyonudur. $f^*$'ın dönüşümü $\overline{\hat f}$'dir. Ters çevirme $A_f(0) = \int |\hat f|^2$ verir ve $A_f(0) = \lVert f \rVert_2^2$'dir. İç çarpımları polarizasyon verir.
:::

::: hint exr:plch-gauss-proof
$|A_f| \le |f^*| * |f|$ integrallenebilirdir ve $A_f$, @prop:lsp-translation gereğince süreklidir. Çarpma formülü (@thm:ftr-multiplication) Gauss fonksiyonunu öbür tarafa taşır. $\delta^{-n/2} e^{-\pi |x|^2 / \delta}$ çekirdekleri bir yaklaşık birim oluşturur, dolayısıyla sağ taraf $A_f(0) = \lVert f \rVert_2^2$'ye yakınsar. Sol taraf, monoton yakınsaklık gereğince, artarak $\int |\hat f|^2$'ye yakınsar.
:::

::: hint exr:plch-generating
$t = 0$'da $t \mapsto e^{-(y - t)^2}$ için Taylor formülü ve @eq:plch-rodrigues üreteç fonksiyonu verir. O zaman $a = \sqrt{2/\pi} \, t$ ile $\sum_n h_n(x) \frac{t^n}{n!} = e^{t^2} e^{-\pi (x - a)^2}$ olur. Dönüşümü $e^{t^2 - \pi \xi^2 - 2\pi i a \xi}$'dir ve bu, $\xi$'de $t$ yerine $-it$ konmuş aynı seridir. Baskın yakınsaklık gereğince serinin dönüşümü terim terim alınabilir.
:::

::: hint exr:plch-conjugate
Bölüm 3'ün Parseval özdeşliğini kullanın (@thm:ltwo-parseval-fejer). $\tilde{\tilde f}$'nin katsayıları $(-i \operatorname{sgn} n)^2 \hat f(n)$'dir. Gerçek bir $f$ için $\hat f(-n) = \overline{\hat f(n)}$'dir ve bu özellik korunur. 3\. maddedeki fonksiyonun katsayıları $r^{|n|}$'dir ve $\tilde f(\theta) = \frac{2r \sin \theta}{1 - 2r \cos \theta + r^2}$ olur.
:::

::: hint exr:plch-projections
$\sum_{k=0}^{3} i^{jk}$ toplamı, $4$ sayısı $j$'yi bölüyorsa $4$, bölmüyorsa $0$'dır. Bu, $\sum_k P_k = I$ verir; $\mathcal{F}^a \mathcal{F}^b = \mathcal{F}^{a + b}$ ve $\mathcal{F}^4 = I$ ile birlikte $j \ne k$ için $P_j P_k = 0$ ve $P_k^2 = P_k$ verir. $(\mathcal{F}^j)^* = \mathcal{F}^{4 - j}$ olduğundan $P_k^* = P_k$'dir. $\mathcal{F} f = (-i)^k f$ ise $P_k f = f$ olur.
:::

::: hint exr:plch-plancherel-1910
Çekirdek $\int_0^\xi e^{-2\pi i x \eta} \, d\eta$'dır; bu, $\xi > 0$ için $\mathbf{1}_{[0, \xi]}$'nin, $\xi < 0$ için $-\mathbf{1}_{[\xi, 0]}$'ın dönüşümüdür. $u, v \in L^2$ için Plancherel teoremi ve @eq:plch-rules, $\int (\mathcal{F} u) v = \int u (\mathcal{F} v)$ verir. Demek ki integral $\int_0^\xi \mathcal{F} f(\eta) \, d\eta$'ya eşittir ve bunun türevi, Lebesgue türev teoremi gereğince hemen her yerde $\mathcal{F} f(\xi)$'dir.
:::

::: hint exr:plch-wiener
2\. madde için $t = \sqrt{\pi/2} \, a$ ile $g = e^{-\pi a^2 / 2} \sum_n h_n \frac{t^n}{n!}$'dir; bu seri $L^2$'de yakınsar ve @exr:plch-generating alıştırmasının ipucu $W g = \hat g$ verir. 3\. madde için çarpma formülü (@thm:ftr-multiplication) ve @prop:plch-hermite-transform, $\int \hat f \, h_n = \int f \, \hat h_n = (-i)^n \int f \, h_n$ verir ve bu, $\int (W f) \, h_n$'dir. Demek ki $\hat f - W f$, sınırlı bir fonksiyon ile $L^2$'deki bir fonksiyonun toplamıdır ve her $h_n$ ile çarpımının integrali $0$'dır. @thm:plch-hermite-basis teoreminin ispatı yalnızca $\int |u(x)| e^{-\pi x^2 + 2\pi |x \xi|} \, dx < \infty$ koşulunu gerektirir ve bu, böyle $u$'lar için sağlanır. Demek ki hemen her yerde $\hat f = W f$'dir.
:::

::: solution exr:plch-hermite-compute
Paketin testi, matrisin her elemanının birim matrisinkinden $10^{-14}$'ten az farklı olduğunu ve $\mathcal{F} e_5$'in her noktada $-i e_5$'ten $10^{-14}$'ten az farklı olduğunu bulur. Euler-Maclaurin formülü gereğince yamuk kuralının hatası, integrandın $\pm 10$'daki mertebesi tek sayı olan türevlerini içeren terimlerin toplamıdır. Hermite fonksiyonları için bunlar yuvarlama hatasının çok altındadır, dolayısıyla kural yuvarlama farkıyla kesindir.
:::

::: solution exr:plch-lean
Bu, @thm:plch-plancherel teoreminin 1. maddesi, yani dönüşümün $L^2$ üzerinde normu korumasıdır. `𝓕` gösterimi `open FourierTransform` ile gelir.

```lean
import Mathlib.Analysis.Fourier.LpSpace

open MeasureTheory FourierTransform

example (f : Lp (α := ℝ) ℂ 2) : ‖𝓕 f‖ = ‖f‖ :=
  MeasureTheory.Lp.norm_fourier_eq f
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
