---
title: "Bir yarı düzlemde Laplace denklemi"
source: content/N8-fourier-analysis/12-applications-to-differential-equations/04-fpde-half-plane.md
source_hash: "99738fb2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$U = \{ (x, y) : x \in \mathbb{R}, \ y > 0 \}$ üst yarı düzlem olsun. $U$ üzerinde, $y = 0$ doğrusunda $u = f$ olan harmonik bir $u$ fonksiyonu ararız: kenardaki sıcaklığı verilmiş kararlı bir sıcaklık. Tablonun $e^{-2\pi y|\xi|}$ çarpanı, @ex:ftr-four örneğinin 4. maddesi ve bir ölçek değişikliği gereğince, N5'teki bir çekirdeğin dönüşümüdür.

::: definition def:fpde-half-plane-kernel (Yarı düzlem için Poisson çekirdeği)
Şu fonksiyon ailesine **yarı düzlem için Poisson çekirdeği** (Poisson kernel for the half-plane) denir:
$$ P_y(x) = \frac{1}{\pi} \, \frac{y}{x^2 + y^2} , \qquad y > 0 , \qquad \text{burada } \hat P_y(\xi) = e^{-2\pi y |\xi|} . $$ {#eq:fpde-half-plane-kernel}
:::

::: lean def:fpde-half-plane-kernel
:::

N5 bu çekirdek için $Q_y$ yazdı. $P_y > 0$, $\int P_y = \hat P_y(0) = 1$ ve $P_y(x) = y^{-1} P_1(x/y)$'dir. Demek ki @lem:fpde-means, $\varepsilon = y$ ile uygulanır. Çarpanların çarpımı $P_y * P_{y'} = P_{y + y'}$ verir. $z = x + iy$ ile $P_y(x) = -\frac1\pi \operatorname{Im} \frac1z$'dir ve bu, $U$ üzerinde harmoniktir. Çekirdek yalnızca $x^{-2}$ gibi azalır (@fig:fpde-half-plane).

::: figure fig:fpde-half-plane {fig=n8-fpde-half-plane width=0.8}
$y = 0.1$, $0.5$ ve $1$ yüksekliklerinde yarı düzlem için Poisson çekirdeği. $x = 0$'daki değerler $\frac{1}{\pi y} = 3.183$, $0.637$ ve $0.318$'dir, her alan ise $1$'dir.
:::

::: theorem thm:fpde-half-plane (Yarı düzlemde Dirichlet problemi) {lean="none: Mathlib has no Poisson integral for the half-plane"}
1. $f$, $\mathbb{R}$ üzerinde sınırlı ve sürekli olsun. O zaman $u(x, y) = (P_y * f)(x)$, $U$ üzerinde harmoniktir, $|u| \le \sup |f|$'dir ve $(x, y) \to (x_0, 0)$ iken $u(x, y) \to f(x_0)$ olur. $u$, $U$ üzerinde bu sınır değerlerini alan yegâne sınırlı harmonik fonksiyondur.
2. $1 \le p < \infty$ olmak üzere $f \in L^p(\mathbb{R})$ olsun. O zaman $u(x, y) = (P_y * f)(x)$, $U$ üzerinde harmoniktir, $\lVert u(\cdot, y) \rVert_p \le \lVert f \rVert_p$'dir ve $y \to 0$ iken $L^p$'de $u(\cdot, y) \to f$ olur.
3. $f \in L^2(\mathbb{R})$ için $\mathcal{F} u(\cdot, y) = e^{-2\pi y|\xi|} \mathcal{F} f$'dir.
:::

::: proof
$U$'nun kompakt bir alt kümesindeki $(x, y)$ için $P_y(x - s)$'nin $x$ ve $y$'ye göre türevleri en çok $\frac{C}{1 + s^2}$'dir ve $s$'nin bu fonksiyonu her $L^q$'dedir. Demek ki sınırlı $f$ için ve $f \in L^p$ için integral altında türev alabiliriz ve $u$, çekirdek gibi, harmoniktir. Sınırlar ve limitler @lem:fpde-means lemmasıdır.

Teklik için $w$, sınır değerleri aynı olan iki sınırlı çözümün farkı olsun. $w$'yi gerçek alabiliriz. $y = 0$ için $w = 0$ ile, kapalı yarı düzlemde süreklidir. @thm:harm-schwarz-reflection gereğince $w(x, -y) = -w(x, y)$ ile $\mathbb{C}$ üzerinde harmonik bir fonksiyona genişler. Genişleme sınırlıdır, dolayısıyla @cor:harm-liouville gereğince sabittir ve bu sabit $0$'dır.

3\. madde için @thm:ftr-convolution, formülü $f \in \mathcal{S}(\mathbb{R})$ için verir. İki taraf da $L^2$ normu için $f$'ye göre süreklidir ve $\mathcal{S}(\mathbb{R})$ orada yoğundur.
:::

Sınırlılık koşulu atılamaz: $u(x, y) = y$ harmoniktir ve doğru üzerinde $0$'dır.

::: remark rem:fpde-corner (Neden bütün ılımlı veriler için değil)
$e^{-2\pi y|\xi|}$ fonksiyonunun $\xi = 0$'da bir köşesi vardır, dolayısıyla yavaş artan bir fonksiyon değildir. Genel bir $\hat f \in \mathcal{S}'(\mathbb{R})$ ile çarpımı tanımlı değildir. İntegral de aynı sınırlamayı gösterir: $f(x) = x^2$ için $P_y(x - s) \, s^2$ çarpımı $|s| \to \infty$ iken $\frac y\pi$'ye yakınsar ve integral ıraksar.
:::

## Diskten yarı düzleme

N5, birim diskteki harmonik fonksiyonları @thm:harm-poisson-formula ile buldu. $\phi(z) = \frac{z - i}{z + i}$ dönüşümü $U$'yu disk üzerine, $i$'yi $0$'a, doğruyu ise $1$ noktası çıkarılmış çember üzerine götürür. Doğrunun bir $s$ noktası, $\frac{d\theta}{ds} = \frac{\phi'(s)}{i \, \phi(s)} = \frac{2}{(s + i)(s - i)} = \frac{2}{1 + s^2}$ olmak üzere $e^{i\theta} = \phi(s)$'ye gider. $z \in U$ için $1 - |\phi(z)|^2 = \frac{4y}{|z + i|^2}$ ve $|\phi(s) - \phi(z)|^2 = \frac{4 |s - z|^2}{(1 + s^2) |z + i|^2}$'dir. Demek ki diskin çekirdeği bizimkine dönüşür:
$$ \frac{1}{2\pi} \, \frac{1 - |\phi(z)|^2}{|\phi(s) - \phi(z)|^2} \, d\theta = \frac1\pi \, \frac{y}{|s - z|^2} \, ds = P_y(x - s) \, ds . $$
Harmonik bir fonksiyon, holomorf bir değişken değişikliğinden sonra harmonik kalır.

## Eşlenik fonksiyon

$U$ üzerinde gerçek harmonik bir $u$, bir $u + iv$ holomorf fonksiyonunun gerçek kısmıdır. $v$'nin sınır değerleri nelerdir? Şöyle olsun:
$$ \tilde P_y(x) = \frac1\pi \, \frac{x}{x^2 + y^2} , \qquad \text{dolayısıyla} \qquad P_y(x) + i \tilde P_y(x) = \frac{i}{\pi z} , \quad z = x + iy . $$

::: proposition prop:fpde-conjugate (Sınır değeri olarak Hilbert dönüşümü) {lean="none: Mathlib has no Hilbert transform and no conjugate Poisson kernel"}
$f \in L^2(\mathbb{R})$ gerçek, $u(\cdot, y) = P_y * f$ ve $v(\cdot, y) = \tilde P_y * f$ olsun. O zaman $u + iv$, $U$ üzerinde holomorftur, $v(\cdot, y) = P_y * (Hf)$'dir ve $y \to 0$ iken $L^2$'de $v(\cdot, y) \to Hf$ olur.
:::

::: proof
$(u + iv)(z) = \frac i\pi \int \frac{f(s)}{z - s} \, ds$'dir. İntegral altında türev alabildiğimizden bu, $U$ üzerinde holomorftur. $\tilde P_y$ fonksiyonu $L^2(\mathbb{R})$'dedir. Dönüşümü $-i \operatorname{sgn}(\xi) \, e^{-2\pi y|\xi|}$'dir, çünkü bu fonksiyonun ters dönüşümü şudur:
$$ 2 \operatorname{Re} \Big( -i \int_0^\infty e^{-2\pi(y - ix)\xi} \, d\xi \Big) = \operatorname{Re} \frac{-i}{\pi (y - ix)} = \frac1\pi \, \frac{x}{x^2 + y^2} . $$
@prop:plch-product gereğince $\tilde P_y * f$, $-i \operatorname{sgn}(\xi) e^{-2\pi y|\xi|} \mathcal{F} f = e^{-2\pi y|\xi|} \mathcal{F}(Hf)$'nin ters dönüşümüdür. @thm:fpde-half-plane gereğince bu, $P_y * (Hf)$'dir ve $L^2$'de $Hf$'ye yakınsar.
:::

::: example ex:fpde-conjugate (Bir eşlenik fonksiyon çifti)
$f(x) = \frac{1}{1 + x^2} = \pi P_1(x)$ olsun. O zaman $P_y * f = \pi P_{1 + y}$'dir, dolayısıyla şu geçerlidir:
$$ u(x, y) = \frac{1 + y}{x^2 + (1 + y)^2} , \qquad v(x, y) = \frac{x}{x^2 + (1 + y)^2} , \qquad u + iv = \frac{i}{z + i} . $$
$y = 0$'da, esas değer kullanmadan, $Hf(x) = \frac{x}{1 + x^2}$ olduğunu okuruz.
:::

::: check chk:fpde-half-plane
1. $U$ üzerinde sınır değerleri $\cos x$ olan sınırlı harmonik fonksiyonu bulun.
2. $U$ üzerinde, sınır değerleri $0$ olan ve $0 \le u \le y$ eşitsizliğini sağlayan harmonik fonksiyonlar hangileridir?
3. $f \in L^2(\mathbb{R})$ gerçek olsun. $\lVert u(\cdot, y) \rVert_2$ ile $\lVert v(\cdot, y) \rVert_2$'yi karşılaştırın.
:::
