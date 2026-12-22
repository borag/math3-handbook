---
title: "Çözümler"
source: content/N8-fourier-analysis/12-applications-to-differential-equations/solutions.md
source_hash: "6d4e8dc0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fpde-examples
1. Çarpan $e^{t (2\pi i \xi)^3} = e^{-8\pi^3 i \xi^3 t}$'dir ve mutlak değeri $1$'dir.
2. Schrödinger denkleminin çarpanının mutlak değeri her $\xi$ için $1$'dir. Isının ve yarı düzlemin çarpanları $0$'a yakınsar. Kosinüs ikisini de yapmaz.
3. $\hat u_t = -(1 + 4\pi^2 |\xi|^2) \hat u$'dur, dolayısıyla $\hat u = e^{-t} e^{-4\pi^2 t|\xi|^2} \hat f$ ve $u(\cdot, t) = e^{-t} K_t * f$ olur.
:::

::: answer chk:fpde-heat
1. @prop:fpde-heat-good-kernel gereğince $K_t * K_1 = K_{t + 1}$'dir.
2. $u_t = 2 = u_{xx}$ ve $u(x, 0) = x^2$'dir. $u$, $0 \le t \le T$ için düzgün olarak, $x$'e göre polinom hızıyla büyür, dolayısıyla @prop:fpde-heat-uniqueness, $u(\cdot, t) = K_t * f$ verir.
3. $\mathcal{S}'(\mathbb{R}^n)$'de $K_t = K_t * \delta \to \delta$'dır. Bu, $L^1$'de yakınsaklık değildir. $x \ne 0$ için $K_t(x) \to 0$ olduğundan $L^1$'deki bir $h$ limiti hemen her yerde $0$ olurdu, ama $\lVert K_t \rVert_1 = 1$'dir.
:::

::: answer chk:fpde-wave
1. $u(0, t) = \frac12 \int_{-t}^t g$'dir; bu, $t \le 1$ için $t$, $t \ge 1$ için $1$'dir.
2. $\xi = 0$ yakınında, $0$'da türevi olmayan $2\pi t|\xi|$'ye yakındır. Yavaş artan bir fonksiyonun her mertebeden türevleri vardır.
3. $\lVert \hat u(t) \rVert_2 = \lVert C_t \hat f \rVert_2 \le \lVert \hat f \rVert_2$'dir. $t \ne 0$ için hemen her yerde $|C_t| < 1$'dir, dolayısıyla eşitlik yalnızca $f = 0$ için vardır.
:::

::: answer chk:fpde-half-plane
1. $u(x, y) = e^{-y} \cos x$. Harmoniktir, sınırlıdır ve doğru değerleri alır; böyle yalnızca bir fonksiyon vardır.
2. $u$, $u(x, -y) = -u(x, y)$ ile genişletilsin. Genişleme $\mathbb{R}^2$ üzerinde harmoniktir ve $|u| \le |y|$'dir. Demek ki derecesi en çok $1$ olan ve $y = 0$ için sıfır olan bir polinomdur (@exr:tdis-liouville). Demek ki $0 \le c \le 1$ ile $u = cy$'dir.
3. Eşittirler, çünkü $e^{-2\pi y|\xi|} \mathcal{F} f$ ve $-i \operatorname{sgn}(\xi) e^{-2\pi y|\xi|} \mathcal{F} f$ dönüşümlerinin mutlak değerleri hemen her yerde aynıdır.
:::

::: answer chk:fpde-multipliers
1. $u \mapsto u(\cdot + h)$ ötelemesine.
2. $1 - 4\pi^2|\xi|^2$ çarpanı $|\xi| = \frac{1}{2\pi}$ küresi üzerinde sıfırdır. Örneğin $u(x) = \cos x_1$.
3. $\hat \delta = 1$'dir ve $\mathbb{R}^3$ üzerinde $\int (1 + |\xi|^2)^s \, d\xi < \infty$ ancak ve ancak $s < -\frac32$ ise geçerlidir. Demek ki bu $s$'ler için $\delta \in H^s$'dir ve $u - \Delta u = \delta$'nın $\frac{e^{-|x|}}{4\pi|x|}$ çözümü, $s < \frac12$ için $H^s$'dedir.
:::

::: answer chk:fpde-schrodinger
1. $u(x, t) = e^{2\pi i k x - 4\pi^2 i k^2 t} = e^{2\pi i k (x - 2\pi k t)}$. Hız $2\pi k$, yani paketin $4\pi k$ hızının yarısıdır.
2. Aynı denklemi. $v(x, t) = \overline{u(x, -t)}$ için $i v_t(x, t) = -i \, \overline{u_t(x, -t)} = \overline{(i u_t)(x, -t)} = -\overline{\Delta u(x, -t)} = -\Delta v(x, t)$'dir.
3. Hayır, çünkü her $t$ için $\lVert u(t) \rVert_2 = \lVert f \rVert_2 > 0$'dır.
:::

::: answer chk:fpde-link-n4
1. Terimler $(a_k \cos k\pi t + b_k \sin k\pi t) \sin k\pi x$'tir ve her biri $t$'ye göre $2$ periyotludur.
2. $k = 1, 2, \dots$ için $\xi = \frac k2$'de okunan $e^{-4\pi^2 t \xi^2}$.
:::

## Çözümler

::: solution exr:fpde-gaussian
$e^{-\pi x^2}$'nin dönüşümü $e^{-\pi \xi^2}$'dir, dolayısıyla $\hat u(\xi, t) = e^{-\pi(1 + 4\pi t) \xi^2}$'dir ve şu geçerlidir:
$$ u(x, t) = \frac{1}{\sqrt{1 + 4\pi t}} \, e^{-\pi x^2/(1 + 4\pi t)} . $$
Yükseklik $(1 + 4\pi t)^{-1/2}$, alan ise $\hat u(0, t) = 1$'dir.
:::

::: solution exr:fpde-standing
$u(x, t) = \frac12 \big( \sin(x + t) + \sin(x - t) \big) = \sin x \cos t$'dir. $k \in \mathbb{Z}$ olmak üzere $x = k\pi$ noktaları hiç hareket etmez. Zıt yönlerdeki iki dalganın toplamı duran bir dalgadır.
:::

::: solution exr:fpde-hyperbolic
Çarpan $(2\pi i \xi_1)^2 - (2\pi i \xi_2)^2 = -4\pi^2 (\xi_1^2 - \xi_2^2)$'dir. $\xi_1 = \pm \xi_2$ doğrularının ikisi üzerinde de sıfırdır. Demek ki bölme güvenli değildir ve operatör eliptik değildir.
:::

::: solution exr:fpde-moments
$x_j K_t$ fonksiyonu $x_j$'ye göre tek fonksiyondur ve integrallenebilirdir, dolayısıyla integrali $0$'dır. @eq:ftr-gauss-kernel gereğince $\hat K_t(\xi) = e^{-4\pi^2 t|\xi|^2}$ ve $\int (-2\pi i x_j)^2 K_t(x) \, dx = \partial_j^2 \hat K_t(0) = -8\pi^2 t$'dir. Demek ki $\int x_j^2 K_t = 2t$'dir ve $j$ üzerinden toplam $2nt$'dir. Uzaklığın karesinin ortalamasının karekökü $\sqrt{2nt}$'dir ve $\sqrt t$ gibi büyür.
:::

::: solution exr:fpde-one-wave
d'Alembert formülü $\frac12 \big( f(x + t) + f(x - t) \big) + \frac12 \big( f(x + t) - f(x - t) \big) = f(x + t)$ verir. Burada $u_t = u_x = f'(x + t)$'dir. Demek ki $\frac12 \int |u_t|^2 = \frac12 \int |u_x|^2$'dir ve iki parça eşit ve sabittir.
:::

::: solution exr:fpde-plane-box
1. $u(x, y) = \frac1\pi \int_{-1}^{1} \frac{y \, ds}{(x - s)^2 + y^2} = \frac1\pi \Big( \arctan \frac{x + 1}{y} - \arctan \frac{x - 1}{y} \Big)$'dir. Demek ki $u(0, 1) = \frac2\pi \arctan 1 = \frac12$'dir.
2. $u(1, y) = \frac1\pi \arctan \frac2y \to \frac12$; bu, sıçramanın iki yanının ortalamasıdır.
:::

::: solution exr:fpde-double-pole
$e^{-|x|}$'in dönüşümü $\frac{2}{1 + 4\pi^2 \xi^2}$'dir, dolayısıyla $\hat u = \frac12 \big( \frac{2}{1 + 4\pi^2 \xi^2} \big)^2$ olur. Böylece $u$, $e^{-|x|}$'in kendisiyle evrişiminin yarısıdır. $x \ge 0$ için $e^{-|x - y| - |y|}$'nin $y < 0$, $0 \le y \le x$ ve $y > x$ üzerinden integralleri $\frac12 e^{-x}$, $x e^{-x}$ ve $\frac12 e^{-x}$'tir. Demek ki
$$ u(x) = \frac12 (1 + |x|) \, e^{-|x|} . $$
@thm:fpde-elliptic gereğince bu, $\mathcal{S}'(\mathbb{R})$'deki yegâne çözümdür. $x > 0$ için $u' = -\frac12 x e^{-x}$ ve $u'' = \frac12 (x - 1) e^{-x}$ elde ederiz ve $u'' = u - e^{-|x|}$ süreklidir. Ama $u'''$, $0$'da sıçrar, dolayısıyla $u$ iki kez sürekli türevlenebilirdir, üç kez değildir.
:::

::: solution exr:fpde-multiplier-norm
Plancherel teoremi $\lVert T_m f \rVert_2 = \lVert m \mathcal{F} f \rVert_2 \le \lVert m \rVert_\infty \lVert f \rVert_2$ verir. $0 \le c < \lVert m \rVert_\infty$ olsun. $|m| > c$ olan kümenin ölçüsü pozitiftir, dolayısıyla $0 < |A| < \infty$ olan bir $A$ kümesi içerir. $f = \mathcal{F}^{-1} \mathbf{1}_A$ için $\lVert T_m f \rVert_2 \ge c \lVert f \rVert_2$ elde ederiz. Demek ki norm $\lVert m \rVert_\infty$'dur.

Hemen her yerde $|m| = 1$ ise $T_m$ normu korur ve tersi $T_{\bar m}$'dir, dolayısıyla üniterdir. Tersine, $T_m$ üniter olsun. O zaman her $f$ için $\int (|m|^2 - 1) |\mathcal{F} f|^2 = 0$'dır. Ölçüsü sonlu olan her $A$ için $\mathcal{F} f = \mathbf{1}_A$ alarak hemen her yerde $|m| = 1$ elde ederiz.
:::

::: solution exr:fpde-backward
$u_k(x, t) = e^{-k} e^{-4\pi^2 k^2 t} \cos(2\pi k x)$ denklemi çözer ve $t = 0$'daki değerleri $f_k$'dir. Yegâne sınırlı çözümdür. $-1$ anından başlayarak uygulanan @prop:fpde-heat-uniqueness gereğince böyle bir $u$, $f_k = K_1 * u(\cdot, -1)$ eşitliğini sağlar. Demek ki $\hat f_k = e^{-4\pi^2 \xi^2} \hat u(\cdot, -1)$, $u(\cdot, -1)$'i ve onunla birlikte daha sonraki bütün değerleri belirler.

$f_k$'nin $j$. mertebeden türevi en çok $(2\pi k)^j e^{-k} \to 0$'dır. $t < 0$ için $\sup_x |u_k(x, t)| = e^{4\pi^2 k^2 |t| - k} \to \infty$ olur. Demek ki zamanda geriye doğru çözüm verilere sürekli bağlı değildir.
:::

::: solution exr:fpde-large-time
$(K_t * f - M K_t)(x) = \int \big( K_t(x - y) - K_t(x) \big) f(y) \, dy$'dir. Tonelli teoremi ve $x = \sqrt t \, z$ ölçek değişikliği şunu verir:
$$ \lVert K_t * f - M K_t \rVert_1 \le \int |f(y)| \, \big\lVert K_1( \cdot - y/\sqrt t) - K_1 \big\rVert_1 \, dy . $$
$t \to \infty$ iken içteki norm her $y$ için $0$'a yakınsar (@prop:lsp-translation) ve en çok $2$'dir. Baskın yakınsaklık iddiayı verir. İki verinin integrali aynıysa çözümlerinin farkı $L^1$'de $0$'a yakınsar: yalnızca toplam $M$ miktarı hatırlanır.
:::

::: solution exr:fpde-plane-growth
$u$'yu gerçek ve $a \ge 0$ alabiliriz. @thm:harm-schwarz-reflection gereğince $u$ fonksiyonu $u(x, -y) = -u(x, y)$ ile $\mathbb{R}^2$ üzerinde harmonik bir fonksiyona genişler. Bu fonksiyon $|u(x, y)| \le C (1 + |x| + |y|)^a$ eşitsizliğini sağlar, dolayısıyla $\Delta u = 0$ olan bir ılımlı distribüsyondur. @exr:tdis-liouville gereğince bir polinomdur. Her doğru üzerinde $1$. kuvvetten daha yavaş büyüyen bir polinom sabittir. Bu sabit $u(0, 0) = 0$'dır. $u = y$ fonksiyonu $a = 1$'e izin verilmediğini gösterir.
:::

::: solution exr:fpde-poisson-regularity
$f = -\Delta u$ olsun; o zaman $4\pi^2|\xi|^2 \hat u = \hat f$'dir. $|\xi| \ge 1$ için $1 + |\xi|^2 \le 2|\xi|^2$'dir, dolayısıyla şu geçerlidir:
$$ (1 + |\xi|^2)^{s + 2} |\hat u|^2 \le 4 |\xi|^4 (1 + |\xi|^2)^s |\hat u|^2 = \frac{4}{(2\pi)^4} (1 + |\xi|^2)^s |\hat f|^2 , $$
ve bu integrallenebilirdir. $|\xi| \le 1$ için $(1 + |\xi|^2)^{s + 2}$ ağırlığı sınırlıdır ve $|\hat u|^2$ integrallenebilirdir. Demek ki $u \in H^{s + 2}(\mathbb{R}^n)$'dir.

$u = 1$ için $\Delta u = 0$'dır ve bu her $H^s$'dedir, ama $\hat u = \delta$ bir fonksiyon değildir. Demek ki $u$ hiçbir $H^s$'de değildir.
:::

::: solution exr:fpde-decay
1. $p = \infty$ için bu, @prop:fpde-dispersion, $p = 2$ için ise @thm:fpde-schrodinger sonucudur. $2 < p < \infty$ için şu geçerlidir:
$$ \lVert u(t) \rVert_p^p = \int |u|^{p - 2} |u|^2 \, dx \le \lVert u(t) \rVert_\infty^{p - 2} \, \lVert u(t) \rVert_2^2 \le \big( (4\pi|t|)^{-n/2} \lVert f \rVert_1 \big)^{p - 2} \, \lVert f \rVert_2^2 . $$
$\frac n2 \cdot \frac{p - 2}{p} = n \big( \frac12 - \frac1p \big)$ olduğundan $p$. dereceden kök iddiayı verir.
2. $\varepsilon > 0$ olsun ve $\lVert f - h \rVert_2 \le \varepsilon$ olan bir $h \in \mathcal{S}(\mathbb{R}^n)$ seçin. $v$, $h$ verisiyle çözüm olsun. $|v(\cdot, t)|^2$'nin $R$ yarıçaplı yuvar üzerinden integrali en çok yuvarın hacmi ile $(4\pi|t|)^{-n} \lVert h \rVert_1^2$'nin çarpımıdır ve bu $0$'a yakınsar. @thm:fpde-schrodinger teoreminin 3. maddesi gereğince $\lVert u(t) - v(t) \rVert_2 = \lVert f - h \rVert_2 \le \varepsilon$'dur. Demek ki $u(t)$'nin yuvarın $L^2$'sindeki normu, büyük $|t|$ için en çok $2\varepsilon$'dur.
:::

::: solution exr:fpde-kirchhoff
$\rho = |\xi|$ olsun. Ortalama dönmeler altında değişmez, dolayısıyla $\xi = \rho e_3$ alabiliriz. Kürenin, $x_3$ ekseniyle $\theta$ açısı yapan bir noktası için $y \cdot \xi = t\rho \cos\theta$'dır. Ortalama şudur:
$$ \frac12 \int_0^\pi e^{2\pi i t \rho \cos\theta} \sin\theta \, d\theta = \frac12 \int_{-1}^1 e^{2\pi i t \rho s} \, ds = \frac{\sin(2\pi t \rho)}{2\pi t \rho} . $$
Ters çevirme gereğince $g(x + y) = \int \hat g(\xi) \, e^{2\pi i x \cdot \xi} e^{2\pi i y \cdot \xi} \, d\xi$'dir. $|y| = t$ üzerinden ortalama alır ve Fubini teoremini kullanırız:
$$ t \, M_t g(x) = \int \hat g(\xi) \, \frac{\sin(2\pi t|\xi|)}{2\pi|\xi|} \, e^{2\pi i x \cdot \xi} \, d\xi = \int S_t \, \hat g \, e^{2\pi i x \cdot \xi} \, d\xi . $$
Bu, @thm:fpde-wave teoreminin çözümünün $g$'ye ait parçasıdır. Aynı formül $f$ için de geçerlidir. $\partial_t S_t = C_t$ olduğundan, integral altında $t$'ye göre türev almak $\partial_t \big( t \, M_t f(x) \big) = \int C_t \hat f \, e^{2\pi i x \cdot \xi} \, d\xi$ verir; bu, $f$'ye ait parçadır.
:::

::: solution exr:fpde-fourier-line
$y = x + 2\sqrt t \, q$ değişken değişikliği integrali $\int K_t(x - y) f(y) \, dy$'ye çevirir; burada $K_t(x - y) |f(y)| \le \frac{A}{\sqrt{4\pi t}} e^{ay^2 - (x - y)^2/(4t)}$'dir. $0 < \tau < b < \frac{1}{4a}$ olmak üzere $\tau \le t \le b$ ve $|x| \le R$ için üs, $c = \frac{1}{4b} - a > 0$ ile en çok $-cy^2 + \frac{R}{2\tau} |y|$'dir. Demek ki integral yakınsar.

$(x, t)$, $\mathbb{R} \times (0, \frac{1}{4a})$'nın kompakt bir alt kümesinde kalsın. $K_t(x - y)$'nin $x$ ve $t$'ye göre her türevi, $K_t(x - y)$ ile $y$ cinsinden, katsayıları sınırlı bir polinomun çarpımıdır. Demek ki bütün türevler integral altında alınabilir ve $u_t = u_{xx}$, $K_t$ için olan denklemden çıkar.

Limit için birinci biçimi kullanın. $|x - x_0| \le 1$ ve $t \le \frac{1}{32a}$ ise $(x + 2\sqrt t \, q)^2 \le 2x^2 + 8tq^2$'dir. Demek ki integrali alınan fonksiyon en çok $A e^{2ax^2} e^{8atq^2 - q^2} \le C e^{-3q^2/4}$'tür. $(x, t) \to (x_0, 0)$ iken her $q$ için $f(x_0) e^{-q^2}$'ye yakınsar. Baskın yakınsaklık $u(x, t) \to f(x_0) \frac{1}{\sqrt\pi} \int e^{-q^2} \, dq = f(x_0)$ verir.

Bu zaman olabilecek en iyisidir. $f(x) = e^{ax^2}$ için $x = 0$'daki integral $\frac{1}{\sqrt\pi} \int e^{(4at - 1)q^2} \, dq = (1 - 4at)^{-1/2}$'dir. $t \to \frac{1}{4a}$ iken $\infty$'a ıraksar ve $t \ge \frac{1}{4a}$ için integral ıraksar.
:::

::: solution exr:fpde-tychonoff
Plan, $g^{(k)}$'yi sınırlamak, türevi alınmış bütün serilerin kompakt kümeler üzerinde düzgün yakınsadığını göstermek ve terimleri karşılaştırmaktır.

*Sınır.* $e^{-1/z^2}$ fonksiyonu $z \ne 0$ için holomorftur. Sabit ve küçük bir $\theta \in (0, 1)$ ile $|\zeta| \le \theta$ için, süreklilik gereğince $\operatorname{Re} (1 + \zeta)^{-2} \ge \frac12$'dir. Demek ki $t > 0$ ve $|z - t| \le \theta t$ için $|e^{-1/z^2}| \le e^{-1/(2t^2)}$ elde ederiz. $\theta t$ yarıçaplı çember üzerinde Cauchy kestirimi $|g^{(k)}(t)| \le \frac{k!}{(\theta t)^k} e^{-1/(2t^2)}$ verir. Özel olarak her $g^{(k)}(t)$, $t$ sağdan $0$'a yaklaşırken $0$'a yakınsar. Demek ki $g$'nin $\mathbb{R}$ üzerinde her mertebeden türevleri vardır ve bunlar $t \le 0$ için $0$'dır.

*Yakınsaklık.* $k! \, k! \le (2k)!$ olduğundan $t > 0$ için şu geçerlidir:
$$ \sum_{k \ge 0} \frac{|g^{(k)}(t)|}{(2k)!} \, x^{2k} \le e^{-1/(2t^2)} \sum_{k \ge 0} \frac{1}{k!} \Big( \frac{x^2}{\theta t} \Big)^k = \exp\Big( \frac{x^2}{\theta t} - \frac{1}{2t^2} \Big) . $$
$|x| \le R$ olsun. Sağdaki sınır $t \to 0$ iken $0$'a yakınsar, dolayısıyla $t$'si küçük olan terimlerin toplamı küçüktür. $t \ge \tau > 0$ için terimler en çok $\frac{1}{k!} \big( \frac{R^2}{\theta \tau} \big)^k$'dir. Demek ki seri $|x| \le R$, $t \in \mathbb{R}$ için düzgün yakınsar. $t$'ye göre $j$. ve $x$'e göre $i$. mertebeden bir türevin terimleri $\frac{g^{(k + j)}(t)}{(2k - i)!} x^{2k - i}$'dir. $(k + j)! \le j! \, 2^{k + j} k!$ ve $\frac{(2k)!}{(2k - i)!} \le (2k)^i \le C_i 2^k$'dir. Demek ki $x^2$ yerine $R_1 = \max(R, 1)$ ile $R_1^2$ konunca bu terimler en çok
$$ C \, \frac{1}{(\theta t)^j} \, \frac{1}{k!} \Big( \frac{4 R_1^2}{\theta t} \Big)^k e^{-1/(2t^2)} , $$
kadardır ve aynı akıl yürütme işe yarar. Demek ki $u$'nun $\mathbb{R}^2$ üzerinde her mertebeden türevleri vardır ve bunlar türevi alınmış terimlerin toplamlarıdır.

*Denklem.* Şunu elde ederiz:
$$ u_{xx} = \sum_{k \ge 1} \frac{g^{(k)}(t)}{(2k - 2)!} \, x^{2k - 2} = \sum_{k \ge 0} \frac{g^{(k + 1)}(t)}{(2k)!} \, x^{2k} = u_t . $$
$t \le 0$ için bütün terimler $0$'dır. $t > 0$ için $u(0, t) = g(t) = e^{-1/t^2} \ne 0$'dır.
:::

::: solution exr:fpde-heat-compute
$t = 1$'deki kesin çözüm, $w = 1 + 4\pi$ ile $u(x) = w^{-1/2} e^{-\pi x^2/w}$'dir. En büyük hatalar $L = 8$ için $6.7 \cdot 10^{-3}$, $L = 16$ için $9.9 \cdot 10^{-8}$ ve $L = 24$ için, yuvarlama hatalarının büyüklüğü olan, yaklaşık $10^{-15}$'tir.

Program, verileri $L$ periyotlu olan ve aralık üzerinde $f$'ye eşit olan çözümü bulur. Burada $f$ dışarıda en çok $e^{-16\pi} < 10^{-21}$'dir, dolayısıyla bu veriler yuvarlama farkıyla $\sum_m f(x + mL)$, çözüm ise $\sum_m u(x + mL)$'dir. Demek ki $x$'teki hata, $m \ne 0$ üzerinden toplamdır. En büyük değerini, komşu kopyanın $u(\frac L2)$ eklediği $x = -\frac L2$ ucunda alır. $L = 8$ için bu $w^{-1/2} e^{-16\pi/w} = 6.7 \cdot 10^{-3}$, $L = 16$ için $w^{-1/2} e^{-64\pi/w} = 9.9 \cdot 10^{-8}$'dir. Aynı $L$ ile daha çok örnek almak yarar sağlamaz.
:::

::: solution exr:fpde-lean
```lean
import Mathlib.Analysis.Distribution.FourierMultiplier

open SchwartzMap Laplacian Real

example (n : ℕ) (f : 𝓢(EuclideanSpace ℝ (Fin n), ℂ)) :
    Δ f = -(2 * π) ^ 2 • fourierMultiplierCLM ℂ (‖·‖ ^ 2) f :=
  laplacian_eq_fourierMultiplierCLM f
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
