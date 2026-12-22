---
title: "Çözümler"
source: content/N9-partial-differential-equations/02-transport-characteristics/solutions.md
source_hash: "8ed350b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pfo-opening
1. $u = \sin(x + 2t)$. Hız $-2$'dir, dolayısıyla dalga sola ilerler.
2. $u = e^{-t}(x - 3t)^2$. O zaman $u_t = -u - 6e^{-t}(x - 3t)$ ve $3u_x = 6e^{-t}(x - 3t)$'dir, dolayısıyla $u_t + 3u_x + u = 0$ olur.
3. Duman $x - bt < 0$ olduğunda, yani $t = 3$'ten sonra gelir. Okunan değer $6 - 2t \le -1$ olduğunda, $t = 3.5$'ten başlayarak sabittir.
:::

::: answer chk:pfo-flow
1. Akış $\varphi_t(x, y) = (x + t, ye^{2t})$'dir, dolayısıyla $u = g(x - t, ye^{-2t})$ olur.
2. Fonksiyon, $(2, 3)$ yönündeki doğrular üzerinde sabittir. Demek ki $f \in C^1(\mathbb{R})$ ile $u = f(3x - 2y)$'dir.
3. $\omega(1) = 1$'dir, dolayısıyla açı $\pi$'dir. $\pi$ anında $(1, 0)$'da olan parçacık $(-1, 0)$'dan başlamıştır ve $u(1, 0, \pi) = -1$'dir.
:::

::: answer chk:pfo-quasilinear
1. $x' = 1$, $y' = z$, $z' = -z$. Demek ki $x = x_0 + s$, $z = z_0 e^{-s}$ ve $y = y_0 + z_0(1 - e^{-s})$ olur.
2. $y = 1$ üzerinde teğet $(1, 0)$ ve $a = (1, x)$'tir, determinant $x$'tir. Veriler $x \ne 0$ için karakteristik olmayan verilerdir. $y = x$ üzerinde teğet $(1, 1)$ ve $a = (x, x)$'tir, dolayısıyla veriler her noktada karakteristiktir.
3. $x = \xi + s$, $y = s$, $z' = z^2$, $z(0) = 1$, $y < 1$ için $u = \frac{1}{1 - y}$ verir.
:::

::: answer chk:pfo-breaking
1. $\arctan$ için $F' > 0$ ve $T = \infty$'dur. $-\arctan$ için $F' = -\frac{1}{1 + x^2}$'nin minimumu $-1$'dir, dolayısıyla $T = 1$ olur.
2. $F = (1 + x)^{-2}$ hızı pozitiftir, dolayısıyla değerler sağa ilerler. Hız azalır, dolayısıyla büyük değerler küçüklere yetişir ve profil dikleşir.
3. Burada $F' = -3x^2$'nin infimumu $-\infty$'dur. Demek ki $T = 0$'dır ve @thm:pfo-breaking teoreminin 2. maddesi her $T' > 0$'ı dışlar.
:::

::: answer chk:pfo-continuity
1. $\operatorname{div} b = 3$ ve $J_t = e^{3t}$. Demek ki $\rho = e^{-3t} \rho_0(e^{-t}x)$ olur.
2. Türev $\int \rho_t \, dx + \rho b \big|_{\varphi_t(\xi_1)}^{\varphi_t(\xi_2)} = \int \big( \rho_t + (\rho b)_x \big) dx = 0$'dır.
3. Evet: $\partial_1 x_2 + \partial_2(-\sin x_1) = 0$.
:::

::: answer chk:pfo-population
1. $a \ge t$ için $u = g(a - t)$, $a < t$ için $u = 0$.
2. $P' = u(0, t) - \mu P = (\beta_0 - \mu)P$'dir, dolayısıyla $P(t) = P(0)e^{(\beta_0 - \mu)t}$ olur.
3. Genel olarak hayır. $R_0$ iki katına çıkar, ama sabit hızlarla $r_0$, $\beta_0 - \mu$'den $2\beta_0 - \mu$'ye değişir.
:::

::: answer chk:pfo-generalized
1. $x \ne bt$ olan bütün noktalarda.
2. $\int_0^\infty \int \psi_t \, dx \, dt = -\int \psi(x, 0) \, dx$. $\int \psi(x, 0) \, dx \ne 0$ olan her $\psi$ bunu gösterir.
3. Bütün $x$ ve $t$'ler için $|g_k(x - bt) - g(x - bt)| \le \sup |g_k - g| \to 0$.
:::

::: answer chk:pfo-upwind
1. $\lambda = 20\tau \le 1$'dir, dolayısıyla $0 < \tau \le 0.05$ olur.
2. Bir adımdan sonra $U_1 = \frac12$, iki adımdan sonra $U_1 = \frac34$ ve $U_2 = \frac14$'tür. $j \le 0$ için değerler $1$ kalır, ötekiler $0$ kalır.
3. $\lambda = 1$ için şema soldaki komşuyu kopyalar ve rüzgâr bir zaman adımında tam bir hücre yol alır. $b(x)$ değişiyorsa, $\frac{b(x)\tau}{h} = 1$ her ızgara noktasında sağlanamaz.
:::

## Çözümler

::: solution exr:pfo-gauss-shift
@prop:pfo-constant gereğince $u = e^{-(x - 3t)^2}$'dir. $t = 2$'de maksimum $1$'dir ve $x = 6$'dadır.
:::

::: solution exr:pfo-growth-line
$(\xi, 0)$'dan başlayın. O zaman $x = \xi + s$, $y = 2s$ ve $z = \xi e^s$ olur. Demek ki $s = \frac y2$, $\xi = x - \frac y2$ ve $u = (x - \frac y2)e^{y/2}$'dir. Kontrol: $u_x = e^{y/2}$ ve $2u_y = -e^{y/2} + u$'dur, toplamları $u$'dur. Veriler karakteristik olmayan verilerdir ve her karakteristik doğru $y = 0$ ile bir kez buluşur, dolayısıyla başka çözüm yoktur.
:::

::: solution exr:pfo-linear-field
$x' = x$, $x = 0$ düşey doğrusundan uzaklaşarak yayılan $(\xi e^t, t)$ eğrilerini verir. @thm:pfo-transport gereğince çözüm $u = g(xe^{-t})$'dir. $t \to \infty$ iken $g(0)$'a yakınsar, çünkü $g$ süreklidir: $0$ yakınındaki değerler bütün doğruya yayılır.
:::

::: solution exr:pfo-tanh
$F' = -\cosh^{-2} x$ minimumu olan $-1$'i $0$'da alır. Demek ki $T = 1$'dir. $g(0) = 0$ olduğundan çözüm $x = 0$'da kırılır.
:::

::: solution exr:pfo-hyperbolas
1. $(x_0 e^s, y_0 e^{-s})$ karakteristikleri $xy = \text{sabit}$ hiperbollerinin kollarıdır. Açık çeyrek düzlemde $(x, y)$'den geçen karakteristik, köşegenle bir kez, $(\sqrt{xy}, \sqrt{xy})$'de buluşur. Bir çözüm onun üzerinde sabittir, dolayısıyla $u(x, y) = xy$'dir ve bu bir çözümdür.
2. Her iki fonksiyon da, $C^1$ sınıfından $f$ ile $f(xy)$ biçimindedir: $f(p) = p$ ve $f(p) = p + \min(p, 0)^2$. Demek ki $xu_x - yu_y = xyf' - xyf' = 0$ olur. Köşegen üzerinde $p = x^2 \ge 0$ ve $f(p) = x^2$'dir. $xy < 0$ olan karakteristikler köşegenle hiçbir zaman buluşmaz, dolayısıyla veriler orada hiçbir şey söylemez. 1. maddedeki gibi, $u$'yu $xy > 0$ olan yerde belirlerler.
:::

::: solution exr:pfo-source
Birinci terim $e^{-ct}g(x - bt)$, $C^1$ sınıfındandır ve çarpım kuralı gereğince denklemi $f = 0$ ile çözer. İkincisi için, $f$'yi $s < 0$ için $f(x, s) = f(x, 0)$ ile genişletin. $G(x, t, s) = e^{-c(t - s)} f(x - b(t - s), s)$ olsun. Bu fonksiyon süreklidir ve sürekli türevleri $\nabla_x G$ ile şudur:
$$ G_t = -cG - b \cdot \nabla_x G . $$
Burada $s$ sabittir, dolayısıyla $f$'nin son değişkenine göre türevi gerekmez. $V(x, t, r) = \int_0^r G(x, t, s) \, ds$ olsun. Kompakt kutular üzerinde @lem:li-differentiate-under gereğince, $V$'nin $x$ ve $t$'ye göre türevleri $G$'nin türevlerinin integralleridir ve süreklidir. Ayrıca $V_r = G(x, t, r)$ süreklidir. Demek ki $V$, $C^1$ sınıfındandır ve zincir kuralı gereğince $v(x, t) = V(x, t, t)$, $C^1$ sınıfındandır ve şunu sağlar:
$$ v_t = G(x, t, t) + \int_0^t G_t \, ds = f(x, t) - cv - b \cdot \nabla v . $$
Demek ki $v$, @eq:pfo-source denklemini çözer ve $v(x, 0) = 0$'dır. İki terimin toplamının başlangıç değeri $g$'dir.
:::

::: solution exr:pfo-quasilinear-line
$(\xi, \xi, \frac\xi2)$ noktasından başlayan $x' = z$, $y' = 1$, $z' = 1$ sistemi $y = \xi + s$, $z = \frac\xi2 + s$ ve $x = \xi + \frac{\xi s}{2} + \frac{s^2}{2}$ verir. $s = y - \xi$ ile $x = \xi + \frac{y(y - \xi)}{2}$, dolayısıyla $\xi = \frac{2x - y^2}{2 - y}$ elde ederiz. O zaman şu elde edilir:
$$ u = y - \frac\xi2 = \frac{4y - y^2 - 2x}{2(2 - y)} . $$
$y = x$ üzerinde bu, $\frac{2x - x^2}{2(2 - x)} = \frac x2$'dir. Teğet $(1, 1)$, yön $(\frac\xi2, 1)$'dir. Yalnızca $\xi = 2$ için, $(2, 2)$ noktasında paraleldirler. Formül $y < 2$ için bir çözüm verir ve $y = 2$'de anlamı yoktur, dolayısıyla $c = 2$'dir.
:::

::: solution exr:pfo-only-zero
Bir $\omega$ birim vektörünü sabit tutun ve $0 \le r \le 1$ için $w(r) = r u(r\omega)$ olsun. O zaman $w' = u + r\omega \cdot \nabla u(r\omega) = 0$ olur. Demek ki $w(r) = w(0) = 0$'dır ve $r > 0$ için $u(r\omega) = 0$ olur. Süreklilik gereğince $u(0) = 0$'dır. Merkez olmadan aynı hesap, çember üzerinde $C^1$ sınıfından $f$ ile $u = \frac{f(\omega)}{r}$ verir. Bu fonksiyonlar, $k = -1$ ile @ex:pfo-euler örneğindeki gibi, $-1$. dereceden homojendir. $f = 0$ olmadıkça $0$ yakınında sınırsızdırlar.
:::

::: solution exr:pfo-square-integral
@thm:pfo-transport gereğince $u(x, t) = g(\varphi_{-t}(x))$'tir. $x = \varphi_t(\xi)$ koyun; bu, @eq:pfo-jacobian gereğince Jacobi determinantı $J_t = 1$ olan bir $C^1$ birebir örten dönüşümdür:
$$ \int u(x, t)^2 \, dx = \int g(\xi)^2 J_t(\xi) \, d\xi = \int g(\xi)^2 \, d\xi . $$
$g$ sürekli ve kompakt destekli olduğundan integraller sonludur. Aynı ispat, $h(0) = 0$ olan her sürekli $h$ için geçerlidir, çünkü o zaman $h \circ g$ de kompakt desteklidir. $h(0) \ne 0$ ise $\mathbb{R}^n$ üzerindeki integral yakınsamaz.
:::

::: solution exr:pfo-characteristic-data
$e \ne 0$, $a$'ya dik bir vektör olsun ve noktaları $x = x_0 + sa + re$ olarak yazın. $(s, r)$ koordinatlarında denklem $u_s + cu = 0$'dır. $C^1$ çözümleri, $w \in C^1(\mathbb{R})$ keyfî olmak üzere $u = e^{-cs}w(r)$'dir. $r = 0$ olan $L$ üzerinde $u = e^{-cs}w(0)$ elde ederiz. $g' + cg = 0$ ise $g(s) = e^{-cs}g(0)$'dır ve $w(0) = g(0)$ olan her $w$ bir çözüm verir; örneğin her $\kappa \in \mathbb{R}$ için $w(r) = g(0) + \kappa r$. Bir yerde $g' + cg \ne 0$ ise, $g$, $e^{-cs}$'nin bir katı değildir ve çözüm yoktur.
:::

::: solution exr:pfo-cube-root
1. $\Phi_T' = 1 + Tg'$, $\xi_0$'da $0$'dır. $g'$'nün orada bir minimumu olduğundan $g''(\xi_0) = 0$, dolayısıyla $\Phi_T''(\xi_0) = 0$ olur. Üçüncü türev $Tg'''(\xi_0)$'dır. $\Phi_T' \ge 0$'dır ve yalnızca yalıtılmış noktalarda $0$'dır, dolayısıyla $\Phi_T$ kesin artandır. $g$ sınırlı olduğundan $\Phi_T$ iki yönde de sınırsızdır ve bir birebir örten dönüşümdür.
2. $x = \Phi_T(\xi)$ ve $\eta = \xi - \xi_0$ olsun. O zaman $\Phi_T(\xi_0) = x^*$'dır ve Taylor formülü $x - x^* = \frac16 Tg'''(\xi_0) \eta^3 (1 + o(1))$ verir. $\Phi_T$'nin tersi süreklidir, dolayısıyla $x \to x^*$ iken $\eta \to 0$ ve $\eta = \big( \frac{6(x - x^*)}{Tg'''(\xi_0)} \big)^{1/3}(1 + o(1))$ olur. Şimdi $u - g(\xi_0) = g(\xi) - g(\xi_0) = -\frac1T \eta (1 + o(1))$'dir.
3. Tümsek için $\xi_0 = \frac{1}{\sqrt3}$, $x^* = \sqrt3$ ve $g'' = (6\xi^2 - 2)(1 + \xi^2)^{-3}$'tür. $\xi_0$'da birinci çarpan $0$'dır, dolayısıyla $g'''(\xi_0) = 12\xi_0 (1 + \xi_0^2)^{-3} = \frac{12}{\sqrt3} \cdot \frac{27}{64} = \frac{81}{16\sqrt3}$ olur. O zaman $Tg'''(\xi_0) = \frac{8}{3\sqrt3} \cdot \frac{81}{16\sqrt3} = \frac92$'dir ve şu elde edilir:
$$ u(x, T) - \tfrac34 \approx -\tfrac{3\sqrt3}{8} \big( \tfrac43 (x - \sqrt3) \big)^{1/3} . $$
Sinüs için $\xi_0 = x^* = \pi$, $T = 1$ ve $g'''(\pi) = 1$'dir. $g'$'nün minimumları $\pi + 2\pi k$ yalıtılmış noktalarındadır. $u \approx -\big( 6(x - \pi) \big)^{1/3}$ elde ederiz. İki durumda da teğet, bir küp kökünki gibi, düşeydir.
:::

::: solution exr:pfo-two-transports
1. @thm:schwarz gereğince $v_t - cv_x = u_{tt} + cu_{xt} - cu_{tx} - c^2 u_{xx} = 0$'dır. Demek ki, $C^1$ sınıfından olan $v_0 = v(\cdot, 0) = h + cg'$ ile $v(x, t) = v_0(x + ct)$ olur.
2. Sönüm $0$ ve kaynak $v$ ile @prop:pfo-source gereğince şu elde edilir:
$$ u(x, t) = g(x - ct) + \int_0^t v_0\big( x - c(t - s) + cs \big) \, ds = g(x - ct) + \frac{1}{2c} \int_{x - ct}^{x + ct} (h + cg') \, dy , $$
burada $y = x - ct + 2cs$'dir. $g'$'lü parça $\frac12 \big( g(x + ct) - g(x - ct) \big)$'dir ve formül çıkar.
:::

::: solution exr:pfo-population
3\. madde. $\psi(r) = \int_0^A e^{-ra}\beta(a)S(a) \, da$ olsun. $\int \beta > 0$ ve $\beta$ parçalı sürekli olduğundan, $0 < \alpha < \alpha'$ olan bir $[\alpha, \alpha']$ aralığı üzerinde $\beta \ge \delta > 0$'dır ve $S > 0$'dır. Demek ki $\psi$ kesin azalandır. Süreklidir, çünkü sınırlı bir aralıktaki $r$ için integrant sınırlıdır (@thm:mct-dominated). $r > 0$ için, $r \to \infty$ iken $\psi(r) \le \frac{\sup \beta}{r} \to 0$ olur. $r < 0$ için, $r \to -\infty$ iken $\psi(r) \ge \delta S(\alpha')(\alpha' - \alpha)e^{-r\alpha} \to \infty$ olur. Demek ki $\psi(r) = 1$'in tek bir $r_0$ kökü vardır. $\psi(0) = R_0$ olduğundan ve $\psi$ azaldığından, ancak ve ancak $R_0 > 1$ ise $r_0 > 0$, ancak ve ancak $R_0 = 1$ ise $r_0 = 0$ olur.

4\. madde. 2. madde ve doğrusallık gereğince $v = u - c_1 e^{r_0 t}w_0$, @eq:pfo-age ve @eq:pfo-births denklemlerinin bir $C^1$ çözümüdür ve $v(a, 0) = g - c_1 w_0 \ge 0$'dır. $v$ için olan @eq:pfo-age-solution eşitliğini @eq:pfo-births denkleminde yerine koyun. İntegralin $a \ge t$ üzerindeki parçası yalnızca $v(a - t, 0) \ge 0$ içerir, dolayısıyla şu elde edilir:
$$ D(t) \ge \int_0^t \beta(a)S(a)D(t - a) \, da . $$
$D^- = \max(-D, 0)$ ve $K = \sup \beta$ olsun. $D \ge -D^-$ ve $S \le 1$ olduğundan $D(t) \ge -K\int_0^t D^-(s) \, ds$, dolayısıyla $D^-(t) \le K\int_0^t D^-(s) \, ds$ elde ederiz. Grönwall eşitsizliği (@thm:dep-gronwall) gereğince $D^- = 0$'dır. Demek ki $D \ge 0$'dır ve @eq:pfo-age-solution $v \ge 0$ verir. Üst sınır, $c_2 e^{r_0 t}w_0 - u$ için aynı akıl yürütmedir.
:::

::: solution exr:pfo-spread
1. $k$ üzerinde tümevarımla ve $\binom{k}{m} + \binom{k}{m-1} = \binom{k+1}{m}$ ile $U_j^k = \sum_m w_m U_{j-m}^0$ olur. Burada $U_{j-m}^0 = 1$, tam olarak $m \ge j$ için sağlanır. İkinci özdeşlik, $\big( \lambda e^s + 1 - \lambda \big)^k$ için binom teoreminin $e^{-k\lambda s}$ ile çarpımıdır. $q = \lambda(1 - \lambda)$ olsun. Parantezin açılımı şudur:
$$ p(s) = 1 + \tfrac{q}{2}s^2 + \tfrac{q(1 - 2\lambda)}{6}s^3 + \tfrac{q(1 - 3q)}{24}s^4 + \dots , $$
çünkü $\lambda(1 - \lambda)^4 + (1 - \lambda)\lambda^4 = q(1 - 3q)$'dur. Solda $\frac{s^2}{2}$ ve $\frac{s^4}{24}$'ün katsayıları iki toplamdır. $p(s)^k$'de bunlar $kq = \sigma^2$ ve şudur:
$$ kq(1 - 3q) + 24 \tbinom k2 \tfrac{q^2}{4} = 3k^2q^2 + kq(1 - 6q) \le 3\sigma^4 + \sigma^2 . $$
2. $j > N$ için fark $\sum_{m \ge j} w_m$, $j \le N$ için $1 - \sum_{m \ge j} w_m = \sum_{m < j} w_m$'dir. $j > N$ üzerinden toplamda, $m > N$ olan her $w_m$, $m - N$ kez geçer. $j \le N$ üzerinden toplamda, $m < N$ olan her $w_m$, $N - m$ kez geçer.
3. $E_p = \sum_m |m - N|^p w_m$ olsun. $\sum w_m = 1$ ile Cauchy-Schwarz eşitsizliği gereğince $E_1 \le E_2^{1/2} = \sigma$ olur. $k\lambda h = bt_k$ olduğundan hata en çok $h\sigma = \sqrt{h^2 k\lambda(1 - \lambda)} = \sqrt{(1 - \lambda)bt_k h}$'dir. Alt sınır için, $\frac32$ ve $3$ üsleriyle Hölder eşitsizliği şunu verir:
$$ E_2 = \sum_m |m - N|^{2/3} |m - N|^{4/3} w_m \le E_1^{2/3} E_4^{1/3} . $$
Demek ki $\sigma \ge 1$ için $E_1 \ge E_2^{3/2} E_4^{-1/2} \ge \sigma^3 (3\sigma^4 + \sigma^2)^{-1/2} \ge \frac\sigma2$ olur. Sabit bir zamanda hatanın mertebesi tam olarak $\sqrt h$'dir.
:::

::: solution exr:pfo-lagrange1779
1. $W_x = G_1\varphi_x + G_2\psi_x$ ve benzerleri sağlandığından, zincir kuralı gereğince $PW_x + QW_y + RW_z = 0$ olur. $W(x, y, u) = 0$'ın türevini alın: $W_x + W_z u_x = 0$ ve $W_y + W_z u_y = 0$. Demek ki şu elde edilir:
$$ W_z (Pu_x + Qu_y) = -PW_x - QW_y = RW_z , $$
ve $W_z \ne 0$'a böleriz.
2. $\Phi(x, y) = \varphi(x, y, u(x, y))$ olsun. O zaman $z = u(x, y)$ noktalarında $P\Phi_x + Q\Phi_y = P\varphi_x + Q\varphi_y + (Pu_x + Qu_y)\varphi_z = 0$ olur. Aynısı $\Psi(x, y) = \psi(x, y, u(x, y))$ için de geçerlidir. Demek ki satırları $\nabla\Phi$ ve $\nabla\Psi$ olan matris $(P, Q) \ne 0$ vektörünü $0$'a gönderir ve determinantı $0$'dır.
3. $\varphi = \frac yx$ için: $x \cdot (-\frac{y}{x^2}) + y \cdot \frac1x = 0$. $\psi = z - xy$ için: $-xy - xy + 2xy = 0$. $\psi$, $\varphi$'nin bir $f$ fonksiyonuysa şu elde edilir:
$$ u = xy + f\big( \tfrac yx \big) , \qquad f \in C^1(\mathbb{R}) , $$
ve $G(p, q) = q - f(p)$, $W_z = 1$ ile 1. madde, bunun bir çözüm olduğunu gösterir. Tersine, $u$, $x > 0$ için bir $C^1$ çözüm olsun. Bir $s \mapsto (xe^s, ye^s)$ ışını boyunca $u - xy$ fonksiyonu, 2. maddedeki gibi, sabittir. Her ışın $x = 1$ doğrusuyla bir kez, $(1, \frac yx)$'te buluşur. Demek ki $C^1$ sınıfından olan $f(p) = u(1, p) - p$ ile $u(x, y) - xy = f(\frac yx)$ olur.
:::

::: solution exr:pfo-courant1928
1. $h_k = \frac{bt}{k\lambda}$ alın; böylece $\tau = \frac tk$ olur ve $(0, t)$, $k$ adımdan sonra $j = 0$ olan ızgara noktasıdır. $U_0^k$ değeri yalnızca $|i| \le k$ olan $g(ih_k)$'lere, dolayısıyla $g$'nin $[-\frac{bt}{\lambda}, \frac{bt}{\lambda}]$ içindeki değerlerine bağlıdır. $\lambda > 1$ olduğundan $-bt$ noktası bu aralığın dışındadır. Kompakt destekli, $g(-bt) = 1$ olan ve aralık üzerinde $g = 0$ olan bir $g \in C^\infty(\mathbb{R})$ seçin. O zaman bütün $k$'ler için $U_0^k = 0$'dır, ama $u(0, t) = g(-bt) = 1$'dir.
2. @prop:pfo-centered gereğince $\cos\frac{j\pi}{2}$ verilerinin supremumu $1$'dir ve $k$ adımdan sonra supremum en az $\frac{1}{\sqrt2}(1 + \lambda^2)^{k/2}$'dir; bu, $k$'ye göre sınırsızdır.
3. $\varepsilon > 0$ olsun. $g$'nin bir $g_\varepsilon$ yumuşatması $C^\infty$ sınıfındandır. $g$ düzgün sürekli olduğundan, yumuşatıcının desteği yeterince küçükse $\sup|g - g_\varepsilon| \le \varepsilon$'u sağlar. İkinci türevi, sınırlı $g$ ile yumuşatıcının ikinci türevinin evrişimidir. Demek ki bir $M_\varepsilon$ ile sınırlıdır. $V_j^k$, şemanın $g_\varepsilon$ için değerleri olsun. Şema doğrusaldır ve maksimum ilkesi gereğince $|U_j^k - V_j^k| \le \varepsilon$ olur. Kesin çözümler de en çok $\varepsilon$ kadar farklıdır. $g_\varepsilon$ için @eq:pfo-upwind-error ile şu elde edilir:
$$ \sup_j |U_j^k - u(jh, t_k)| \le 2\varepsilon + \tfrac12 bt_{\max} M_\varepsilon h . $$
Bu, bütün küçük $h$'ler için $3\varepsilon$'dan küçüktür.
:::

::: solution exr:pfo-order
`examples/N9/transport` içindeki `Errors` fonksiyonu bu değerleri verir. İlk iki sütun tümsek için en büyük hatalar, son ikisi basamak için toplamlardır.

| $h$ | tümsek, $\lambda = 0.8$ | tümsek, $\lambda = 0.5$ | basamak, $\lambda = 0.8$ | basamak, $\lambda = 0.5$ |
| --- | --- | --- | --- | --- |
| $1/20$ | 0.03775 | 0.08729 | 0.0784 | 0.1254 |
| $1/40$ | 0.01942 | 0.04656 | 0.0559 | 0.0889 |
| $1/80$ | 0.00985 | 0.02410 | 0.0397 | 0.0630 |
| $1/160$ | 0.00496 | 0.01227 | 0.0281 | 0.0446 |
| $1/320$ | 0.00249 | 0.00619 | 0.0199 | 0.0315 |

Tümsek için çarpan $2$'ye yakınsar; bu, @thm:pfo-upwind teoreminin $1$ mertebesidir. Basamak için $\sqrt2 = 1.414$'e yakındır; bu, @exr:pfo-spread alıştırmasının $\frac12$ mertebesidir. İki sınırdaki $1 - \lambda$ çarpanının öngördüğü gibi, daha küçük olan Courant sayısının hatası daha büyüktür.
:::

::: solution exr:pfo-lean
$g$'nin türevlenebilir olması yeter, çünkü zincir kuralına yalnızca bir noktada gerek duyarız.

```lean
import Mathlib.Analysis.Calculus.Deriv.Add
import Mathlib.Analysis.Calculus.Deriv.Comp
import Mathlib.Analysis.Calculus.Deriv.Mul

example (g : ℝ → ℝ) (b x t : ℝ) (hg : Differentiable ℝ g) :
    deriv (fun s => g (x - b * s)) t + b * deriv (fun y => g (y - b * t)) x = 0 := by
  have h := (hg (x - b * t)).hasDerivAt
  have h1 : HasDerivAt (fun s => g (x - b * s)) (deriv g (x - b * t) * (-(b * 1))) t :=
    h.comp t (((hasDerivAt_id t).const_mul b).const_sub x)
  have h2 : HasDerivAt (fun y => g (y - b * t)) (deriv g (x - b * t) * 1) x :=
    h.comp x ((hasDerivAt_id x).sub_const (b * t))
  rw [h1.deriv, h2.deriv]
  ring
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
