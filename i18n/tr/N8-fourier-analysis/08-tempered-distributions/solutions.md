---
title: "Çözümler"
source: content/N8-fourier-analysis/08-tempered-distributions/solutions.md
source_hash: "cb6a16d7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tdis-examples
1. @eq:tdis-one gereğince $\varphi(0) = e^{-\pi}$'dir.
2. $\cos 2\pi x = \frac12(e^{2\pi i x} + e^{-2\pi i x})$'tir, dolayısıyla fonksiyonel $\varphi \mapsto \frac12(\varphi(1) + \varphi(-1))$'dir.
3. Ters çevirme gereğince $\hat \varphi$, $\mathcal{S}(\mathbb{R})$'deki herhangi bir fonksiyon olabilir; örneğin $x \ge 0$ için $e^{-x/2}$'ye eşit olan pozitif bir fonksiyon. O zaman integral ıraksar.
:::

::: answer chk:tdis-definition
1. $|\varphi'(2)| \le \sup |\varphi'| \le q_1(\varphi)$'dir, dolayısıyla $C = N = 1$ olur.
2. Evet. $\frac{\log|x|}{1 + x^2}$ fonksiyonu integrallenebilirdir, dolayısıyla @prop:tdis-examples önermesinin 1. maddesi $m = 1$ ile uygulanır.
3. $e^{-x}$ değildir, çünkü $x \to -\infty$ iken onu hiçbir polinom sınırlamaz. $e^{ix^3}$ öyledir, çünkü her türevi bir polinom ile $e^{ix^3}$'ün çarpımıdır.
:::

::: answer chk:tdis-operations
1. $(x^2 \delta'')(\varphi) = (x^2 \varphi)''(0) = 2\varphi(0)$'dır, dolayısıyla $x^2 \delta'' = 2\delta$ olur.
2. Burada $B = tI$ ve $|\det B| = t^n$'dir, dolayısıyla $\delta(t \, \cdot)(\varphi) = t^{-n} \varphi(0)$ olur.
3. $T = 1$ için $\int \varphi$ sabitidir. $T = x$ için $\int (x - y) \varphi(y) \, dy = x \int \varphi - \int y \varphi(y) \, dy$'dir.
:::

::: answer chk:tdis-fourier
1. $e^{-2\pi i \xi} - e^{2\pi i \xi} = -2i \sin 2\pi \xi$.
2. $\hat x = \frac{i}{2\pi} \delta'$'dür ve dalga onu $1$ kadar öteler. Dönüşüm $\frac{i}{2\pi} \delta_1'$'dür.
3. Hemen her yerde $f = \frac12(1 + \operatorname{sgn})$'dir, dolayısıyla $\hat f = \frac12 \delta + \frac{1}{2\pi i} \operatorname{pv} \frac1\xi$ olur.
:::

::: answer chk:tdis-milestone
1. $\hat{\hat T}(\varphi) = T(\hat{\hat \varphi}) = T(\tilde \varphi) = -T(\varphi)$.
2. 1\. adım. $\varphi \ne 0$'ın desteği kompaktsa $\hat \varphi$'nin desteği kompakt değildir, dolayısıyla $T(\hat \varphi)$'nin bir anlamı yoktur.
3. $T = 1 + \delta$ için $\hat T = \delta + 1$'dir.
:::

::: answer chk:tdis-comb
1. $e^{-\pi i \xi} \delta_{\mathbb{Z}} = \sum_k (-1)^k \delta_k$.
2. $c_n(\delta_{\mathbb{Z}}) = 1$'dir, dolayısıyla $c_n(T) = 2\pi i n$ olur.
3. Hayır. @prop:tdis-periodic önermesinin 1. maddesi gereğince katsayılar polinom hızıyla büyürdü.
:::

::: answer chk:tdis-sobolev
1. Dönüşüm $\frac{2}{1 + 4\pi^2 \xi^2}$'dir. Karesi $|\xi|^{-4}$ gibi azalır, dolayısıyla koşul $2s - 4 < -1$, yani $s < \frac32$'dir.
2. Hayır. Dönüşümü, bir fonksiyon olmayan $\delta$'dır.
3. $\widehat{\Delta T} = -4\pi^2 |\xi|^2 \hat T$ ve $|\xi|^4 (1 + |\xi|^2)^{s - 2} \le (1 + |\xi|^2)^s$ olduğundan $H^{s-2}(\mathbb{R}^n)$'dedir.
:::

::: answer chk:tdis-fundamental
1. İntegral $\hat E_1(0) = 1$'dir.
2. Evet, çünkü $\int_0^1 r^{-2} r^3 \, dr$ sonludur.
3. $P(\xi) = 4\pi^2 \xi^2 - a^2$'nin $\pm \frac{a}{2\pi}$'de basit sıfırları vardır. Bunların yakınında $1/P$, integrallenebilir olmayan $\frac{1}{\xi \mp a/(2\pi)}$'nin bir katı gibi davranır. Her sıfırda alınan bir esas değer bir çözüm verir.
:::

## Çözümler

::: solution exr:tdis-delta-pairs
@prop:tdis-delta-transform gereğince birincisi $\frac12(e^{-2\pi i a \xi} + e^{2\pi i a \xi}) = \cos 2\pi a \xi$, ikincisi $-2i \sin 2\pi a \xi$'dir. @prop:tdis-rules gereğince üçüncüsü $2\pi i \xi \, e^{-2\pi i a \xi}$'dir.
:::

::: solution exr:tdis-square
$(x - 1)^2 = x^2 - 2x + 1$'in dönüşümü $-\frac{1}{4\pi^2} \delta'' - \frac{i}{\pi} \delta' + \delta$'dır. $\varphi$ Gauss fonksiyonu kendi dönüşümüdür; $\varphi(0) = 1$, $\varphi'(0) = 0$ ve $\varphi''(0) = -2\pi$'dir. Demek ki dönüşüm $\frac{1}{2\pi} + 1 = 1.159155$ verir. Doğrudan, $\int (x - 1)^2 e^{-\pi x^2} \, dx = \frac{1}{2\pi} - 0 + 1$'dir.
:::

::: solution exr:tdis-sign
Kısmi integrasyon $\int_0^\infty x \varphi' = -\int_0^\infty \varphi$ ve $\int_{-\infty}^0 (-x) \varphi' = \int_{-\infty}^0 \varphi$ verir. Demek ki $|x|'(\varphi) = -\int |x| \varphi' = \int_0^\infty \varphi - \int_{-\infty}^0 \varphi = \operatorname{sgn}(\varphi)$ olur. @eq:tdis-sign-derivative ile $|x|'' = \operatorname{sgn}' = 2\delta$ olur. Bu denklemin dönüşümü $(2\pi i \xi)^2 U = 2$'dir; $-4\pi^2$'ye böleriz.
:::

::: solution exr:tdis-not-tempered
1. $\sin(e^x)$ fonksiyonu sınırlıdır, dolayısıyla ılımlıdır ve türevi de öyledir. $C_c^\infty(\mathbb{R})$ üzerinde bu türev $e^x \cos(e^x)$ fonksiyonudur.
2. @eq:tdis-weight gereğince $k^5 |\varphi(k)| \le C_4 \, k^5 (1 + k^2)^{-4} q_8(\varphi)$'dir ve $k$ üzerinden toplam yakınsar. İkincisi için, desteği $(-\frac12, \frac12)$ içinde olan ve $\psi(0) = 1$ olan bir $\psi \in C_c^\infty(\mathbb{R})$ alın. $\varphi_k(x) = e^{-k/2} \psi(x - k)$ fonksiyonları, Kısım 8.2'deki gibi, $\mathcal{S}(\mathbb{R})$'de $0$'a yakınsar. $\varphi_k$'deki değer $e^k e^{-k/2} = e^{k/2}$'dir ve bu $\infty$'a ıraksar.
:::

::: solution exr:tdis-cos
$\cos 2\pi a x = \frac12(e^{2\pi i a x} + e^{-2\pi i a x})$ olduğundan birinci dönüşüm $\frac12(\delta_a + \delta_{-a})$'dır. Sonra, $\cos^2 2\pi a x = \frac12 + \frac12 \cos 4\pi a x$ eşitliği $\frac12 \delta + \frac14(\delta_{2a} + \delta_{-2a})$ verir. @prop:tdis-rules önermesinin 2. maddesi gereğince üçüncüsü $\frac{1}{2\pi i} \big( \operatorname{pv} \frac{1}{\xi - a} + \operatorname{pv} \frac{1}{\xi + a} \big)$'dır; buradaki terimler $\operatorname{pv} \frac1\xi$'nin $a$ ve $-a$ kadar ötelemeleridir.
:::

::: solution exr:tdis-pv
Fubini teoremi $m_{\varepsilon, R}(\xi) = \int_{\varepsilon \le |x| \le R} \frac{e^{-2\pi i x \xi}}{x} \, dx$ verir. Çift kısmın katkıları birbirini götürür ve $u = 2\pi x |\xi|$ ile şu elde edilir:
$$ m_{\varepsilon, R}(\xi) = -2i \operatorname{sgn}(\xi) \int_{2\pi \varepsilon |\xi|}^{2\pi R |\xi|} \frac{\sin u}{u} \, du . $$
Dirichlet integrali gereğince bu, $\varepsilon \to 0$ ve $R \to \infty$ iken $-2i \operatorname{sgn}(\xi) \cdot \frac\pi2$'ye yakınsar. $\int_0^t \frac{\sin u}{u} \, du$ integralleri $t$'ye göre sınırlıdır, dolayısıyla $m_{\varepsilon, R}$'ler ortak bir sabitle sınırlıdır. Baskın yakınsaklık gereğince $\operatorname{pv} \frac1x(\hat \varphi) = -\pi i \int \operatorname{sgn}(\xi) \varphi(\xi) \, d\xi$ olur.
:::

::: solution exr:tdis-delta-h
$\delta^{(m)}$'nin dönüşümü $(2\pi i \xi)^m$'dir. $(1 + \xi^2)^s \xi^{2m}$'nin integrali ancak ve ancak $2s + 2m < -1$, yani $s < -m - \frac12$ ise sonludur. $\operatorname{pv} \frac1x$'in dönüşümünün mutlak değeri $\xi \ne 0$ için $\pi$'dir, dolayısıyla koşul, $\delta$ için olduğu gibi, $s < -\frac12$'dir. $\operatorname{sgn}$ bir $H^s(\mathbb{R})$'de olsaydı $\frac{1}{\pi i} \operatorname{pv} \frac1\xi$, $[-1, 1]$ üzerinde karesi integrallenebilir olan bir $g$ fonksiyonu olurdu. Desteği $0$'ı içermeyen test fonksiyonları hemen her yerde $g(\xi) = \frac{1}{\pi i \xi}$ olduğunu gösterir ve bu fonksiyonun karesi $0$'ın yakınında integrallenebilir değildir.
:::

::: solution exr:tdis-division
1. $\chi \in C_c^\infty(\mathbb{R})$, $\chi(0) = 1$ olacak biçimde alınsın ve $\varphi \in \mathcal{S}(\mathbb{R})$ olsun. $\rho = \varphi - \varphi(0) \chi$ fonksiyonu $0$'da sıfırdır, dolayısıyla $\theta(x) = \int_0^1 \rho'(tx) \, dt$ ile $\rho = x\theta$ olur. O zaman $\theta$ pürüzsüzdür ve $|x| \ge 1$ için $\rho(x)/x$'tir, dolayısıyla $\theta \in \mathcal{S}(\mathbb{R})$'dir. Buradan $T(\rho) = (xT)(\theta) = 0$ ve $T(\varphi) = \varphi(0) \, T(\chi)$ çıkar.
2. $x \operatorname{pv} \frac1x = 1$ olduğundan 1. madde $T = \operatorname{pv} \frac1x + c \, \delta$ verir. Esas değer tek, $\delta$ çift distribüsyondur; dolayısıyla $T$ yalnızca $c = 0$ için tek distribüsyon olur.
3. $U$, $\operatorname{sgn}$'nin dönüşümü olsun. O zaman $2\pi i \xi \, U = 2$'dir, dolayısıyla $\pi i U$, 2. maddenin bir çözümüdür. $\operatorname{sgn}$ tek fonksiyon olduğundan bu çözüm de tek distribüsyondur. Demek ki $\pi i U = \operatorname{pv} \frac1\xi$'dir.
:::

::: solution exr:tdis-chirp
$\varphi \in \mathcal{S}(\mathbb{R})$ olsun. $z > 0$ için @thm:ftr-gaussian ve çarpma formülü şunu verir:
$$ \int e^{-\pi z x^2} \, \hat \varphi(x) \, dx = z^{-1/2} \int e^{-\pi \xi^2 / z} \, \varphi(\xi) \, d\xi . $$
İntegral işareti altında türev alınarak görüldüğü gibi, iki taraf da $\operatorname{Re} z > 0$ için holomorftur. Demek ki özdeşlik teoremi (@thm:cif-identity) gereğince orada eşittirler. $\varepsilon \to 0$ ile $z = \varepsilon - i$ olsun. İki üstel fonksiyonun da mutlak değeri en çok $1$'dir, dolayısıyla baskın yakınsaklık uygulanır. $1/z \to i$ ve $z^{-1/2} \to e^{i\pi/4}$ olduğundan limit $\int e^{i\pi x^2} \hat \varphi = e^{i\pi/4} \int e^{-i\pi \xi^2} \varphi$'dir.
:::

::: hint exr:tdis-isomorphism
Çift fonksiyon olan bir $\rho_{1/j}$ yumuşatıcısı ve @lem:tdis-dense lemmasındaki $\chi$ ile $f_j(x) = \chi(x/j) \, (T * \rho_{1/j})(x)$ alın. O zaman @prop:tdis-convolution-smooth gereğince $f_j(\varphi) = T\big( \rho_{1/j} * (\chi(\cdot/j) \varphi) \big)$ olur. Ortalama değer teoremi $q_N(\rho_{1/j} * \theta - \theta) \le \frac{C}{j} q_{N+1}(\theta)$ verir. 2\. madde için, $f_j$'ler üzerinde çakışan iki zayıf-yıldız sürekli dönüşüm $T$'de de çakışır.
:::

::: hint exr:tdis-l2-restriction
Sınır geçerliyse, $\mathcal{S}(\mathbb{R}^n)$ yoğun olduğundan $T$, $L^2(\mathbb{R}^n)$ üzerinde sürekli bir fonksiyonele genişler. Riesz-Fréchet teoremi (@thm:hilb-riesz-frechet) $T(\varphi) = \langle y, \varphi \rangle$ verir, dolayısıyla fonksiyon $\overline{y}$'dir. O zaman @thm:plch-schwartz gereğince $|\hat T(\varphi)| \le C \lVert \hat \varphi \rVert_2 = C \lVert \varphi \rVert_2$ olur. Ters dönüşüm aynı sınırı sağlar, dolayısıyla $T$'nin ve $\hat T$'nin en küçük sabitleri eşittir. $L^2(\mathbb{R}^n)$'den kendi üzerine doğrusal bir izometri, kutuplama gereğince üniterdir.
:::

::: hint exr:tdis-comb
$\varphi \in C_c^\infty(\mathbb{R})$ her tam sayıda sıfırsa, $\theta \in C_c^\infty(\mathbb{R})$ olmak üzere $\varphi = (e^{2\pi i x} - 1) \theta$'dır, dolayısıyla $T(\varphi) = 0$ olur. Desteği $(-1, 1)$ içinde olan ve $\chi(0) = 1$ olan bir $\chi \in C_c^\infty(\mathbb{R})$ alın ve $\varphi$'yi $\sum_k \varphi(k) \chi(\cdot - k)$ ile karşılaştırın. Bu $T(\varphi) = T(\chi) \sum_k \varphi(k)$ verir ve @lem:tdis-dense ile $\mathcal{S}(\mathbb{R})$'ye geçilir. 2\. maddede kurallar iki özelliği birbirine dönüştürür. Gauss fonksiyonu kendi dönüşümüdür ve $\mathbb{Z}$ üzerinden toplamı pozitiftir, dolayısıyla $c = 1$'dir.
:::

::: hint exr:tdis-sobolev-embedding
1\. madde için $h = |x - y|$ olsun. Cauchy-Schwarz eşitsizliği gereğince $|f(x) - f(y)|^2 \le \lVert f \rVert_{H^s}^2 \int |\xi|^{-n - 2\sigma} \min(4, 4\pi^2 h^2 |\xi|^2) \, d\xi$ olur. İntegrali $|\xi| = \frac1h$'de ikiye bölün; her parça $h^{2\sigma}$'nın bir sabit katıdır. 2\. madde için $\int_2^\infty \frac{dr}{r \log^2 r}$ sonludur, $\int_2^\infty \frac{dr}{r \log r}$ sonlu değildir. $|T| \le M$ ise $\int \hat T(\xi) e^{-\pi \delta |\xi|^2} \, d\xi = \int T(x) \, \delta^{-n/2} e^{-\pi |x|^2/\delta} \, dx \le M$ olur. $\delta \to 0$ alın ve $\hat T \ge 0$'ı kullanın.
:::

::: hint exr:tdis-liouville
Denklem $|\xi|^2 \hat T = 0$ olduğunu söyler. Demek ki, $\varphi / |\xi|^2$ bir test fonksiyonu olduğundan, desteği $0$'ı içermeyen her $\varphi \in C_c^\infty(\mathbb{R}^n)$ için $\hat T(\varphi) = 0$'dır. @prop:lcvx-point-support gereğince desteği $\{0\}$ olan bir distribüsyon sonlu bir $\sum_\alpha c_\alpha \partial^\alpha \delta$ toplamıdır. @prop:tdis-delta-transform ile geri dönüştürün. Sınırlı bir fonksiyon ılımlıdır ve sınırlı bir polinom sabittir.
:::

::: hint exr:tdis-schwartz-structure
1. $x \ge 0$ için $(1 + x)^N \varphi^{(j)}(x)$'i, türevinin $[x, \infty)$ üzerindeki integralinin eksi işaretlisi olarak yazın ve $x \le 0$ için aynısını yapın.
2. $\varphi \mapsto \big( (1 + |x|)^N \varphi^{(j)} \big)_{j \le N + 1}$ dönüşümü $\mathcal{S}(\mathbb{R})$'yi birebir olarak $L^1(\mathbb{R})$'nin $N + 2$ kopyasının bir toplamının içine götürür. Görüntüsü üzerinde $T$ sınırlı bir fonksiyoneldir. Onu Hahn-Banach teoremiyle (@thm:hahn-complex) genişletin ve $(L^1)' = L^\infty$'u (@thm:refl-l1-dual) kullanın.
3. $g_j$'nin bir ilkeli süreklidir ve polinom hızıyla büyür. $g_j$'nin art arda $N + 2 - j$ kez ilkelini alın ve sonuçları toplayın.
:::

::: hint exr:tdis-bochner
$|x| \le 1$ için $|e^{-iu} - 1 + iu| \le \frac{u^2}{2}$'yi kullanın. O zaman integrand orada en çok $\frac{\xi^2}{2} |f(x)|$, $|x| > 1$ için ise en çok $\frac{|f(x)|}{4\pi^2 x^2}$'dir. Baskın yakınsaklık sürekliliği verir. $f_R = f \, \mathbf{1}_{[-R, R]}$ için integral işareti altında iki kez türev alabiliriz ve $\ell$'nin $\xi$'ye göre derecesi en çok $1$'dir. Demek ki $E_R'' = \hat f_R$'dir. $\mathcal{S}'(\mathbb{R})$'de $R \to \infty$ limitini alın. $f = 1$ için $E'' = \delta$ ve, derecesi $1$ olan bir polinom farkıyla, $E(\xi) = \frac12 |\xi|$'dir.
:::

::: solution exr:tdis-delta-compute
@eq:tdis-comb-series gereğince limit $\sum_k b(k) = b(0) = 1$'dir. Paketin testi $3.1 \cdot 10^{-3}$, $6.8 \cdot 10^{-4}$, $3.0 \cdot 10^{-5}$ ve $4.0 \cdot 10^{-7}$ hatalarını bulur. Eşleşme $\sum_{|k| \le N} \hat b(k)$'dir, dolayısıyla hata $\sum_{|k| > N} \hat b(k)$'dir. $b \in \mathcal{S}(\mathbb{R})$ olduğundan $\hat b$, $\frac{1}{|k|}$'nin her kuvvetinden hızlı azalır ve bu kuyruk da öyle azalır.
:::

::: solution exr:tdis-lean
Bu, $\hat \delta = 1$, yani $a = 0$ için @prop:tdis-delta-transform önermesinin 1. maddesidir. $1$ sabit fonksiyonu, tanımladığı ölçü olarak görünür.

```lean
import Mathlib.Analysis.Distribution.TemperedDistribution

open MeasureTheory FourierTransform TemperedDistribution

example : 𝓕 (delta (0 : ℝ)) =
    (volume : Measure ℝ).toTemperedDistribution :=
  fourier_delta_zero
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
