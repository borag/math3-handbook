---
title: "Çözümler"
source: content/N9-partial-differential-equations/05-heat-equation/solutions.md
source_hash: "f24303f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pht-opening
1. $9$ saat sonra. Zaman, uzaklığın karesi gibi büyür.
2. $u = x$ için iki taraf da $0$'dır. $u = x^2 + 2t$ için iki taraf da $2$'dir. $x = t^{1/2} \cdot \frac{x}{\sqrt t}$'dir, dolayısıyla $\alpha = -\frac12$'dir; $x^2 + 2t = t \big( \frac{x^2}{t} + 2 \big)$'dir, dolayısıyla $\alpha = -1$'dir.
3. $K_1(0) = (4\pi)^{-1/2} = 0.2821$. Değer $\sqrt{100} = 10$'da birine iner.
:::

::: answer chk:pht-cauchy
1. Doğrusallık ve @ex:pht-gaussian gereğince $u(x, t) = 3 + e^{-4t} \cos 2x$'tir.
2. Burada $a = \frac18$'dir, dolayısıyla $0 < t < T_a = 2$ için.
3. @eq:pht-envelope içindeki sınırda $(4\pi\tau_0)^{-n/2}$ çarpanı vardır ve $p(z, \frac1t)$ yalnızca $\frac1t \le \frac{1}{\tau_0}$ için sınırlıdır.
4. $u(x, t) = \int_{-\infty}^x K_t(z) \, dz = \frac12 \big( 1 + \operatorname{erf}\big( \frac{x}{\sqrt{4t}} \big) \big)$. $x$ sabit tutulduğunda bu $\frac12$'ye yakınsar.
:::

::: answer chk:pht-duhamel
1. $s$ anındaki $e^{-s} \cos x$ başlangıcı $e^{-(t-s)} e^{-s} \cos x = e^{-t} \cos x$ olur. Demek ki $u = t e^{-t} \cos x$'tir. Kontrol: $u_t = e^{-t} \cos x - u$ ve $u_{xx} = -u$'dur.
2. Adım 2'de, integraller altında türev almaya izin veren $h_{x_i}$ ve $h_{x_i x_j}$ sınırları için. Adım 3'te integrallenebilir sınır için, Adım 4'te ise kesilen parçanın büyüklüğü için.
3. Yalnızca birincisi: $h(x, t, t - \varepsilon) = 1$. Burada $h = 1$ ve $\Delta h = 0$'dır.
:::

::: answer chk:pht-half-line
1. $\frac{x}{\sqrt{4kt}} = \frac{0.1}{\sqrt{4 \cdot 10^{-6} \cdot 10^4}} = 0.5$. Sıcaklık $20 \cdot 0.5205 = 10.4$ derecedir.
2. Karesiyle, $T_0^2$ ile. Sıcaklığın yarısı, yaşın dörtte birini, $24$ milyon yılı verir.
3. Uzunluk periyodun kareköküyle orantılıdır ve $35 \, \mathrm{m}$, $3.5 \, \mathrm{m}$'nin $10$ katıdır. Demek ki periyot $100$ yıldır.
:::

::: answer chk:pht-maximum
1. Maksimum $1$'dir ve tabandaki $(0, 0)$'da alınır. Minimum $-2$'dir ve yanlardaki $(\pm 1, 1)$'de alınır.
2. Evet. Her $T' < T$ için teorem $\overline{U_{T'}}$ üzerinde geçerlidir, dolayısıyla $t < T$ için $u \le \max_{\Gamma_T} u$'dur. Süreklilik gereğince bu $t = T$'de de geçerlidir.
3. $w = \frac{x(1-x)}{2}$ olsun. O zaman $w_t = 0 = w_{xx} + 1$'dir ve $\Gamma_T$ üzerinde $w \ge 0 = u$'dur. @cor:pht-uniqueness-bounded sonucunun 3. maddesi $u \le w$ verir.
:::

::: answer chk:pht-growth
1. $\sigma = S - t$ olsun; o zaman $\Phi_S = \sigma^{-1/2} e^{x^2/(4\sigma)}$'dır. Buradan $\partial_t \Phi_S = \big( \frac{1}{2\sigma} + \frac{x^2}{4\sigma^2} \big) \Phi_S$'dir. Ayrıca $\partial_x \Phi_S = \frac{x}{2\sigma} \Phi_S$ ve $\partial_x^2 \Phi_S = \big( \frac{1}{2\sigma} + \frac{x^2}{4\sigma^2} \big) \Phi_S$'dir.
2. Alttan sınıra, $u \ge -Ae^{a|x|^2}$'ye; bu, $-u$ için üstten sınırdır. Sağlanır, çünkü $u$ sınırlıdır.
3. Evet. $4aT < 1$ olan bir $a > 0$ seçin. Öyle bir $A$ sayısı vardır ki bütün $x$'ler için $|x| \le Ae^{ax^2}$ olur. Demek ki hem $u$ hem veriler sınırları sağlar ve @cor:pht-well-posed uygulanır.
:::

::: answer chk:pht-tychonoff
1. Burada $\varphi' = 2t$, $\varphi'' = 2$'dir ve sonraki türevler $0$'dır. Demek ki $u = t^2 + tx^2 + \frac{x^4}{12}$ ve $u_t = 2t + x^2 = u_{xx}$'tir.
2. Adım 1'deki, $t = 0$ yakınında düzgün yakınsaklık için. İçinde $\frac8t$ bulunan birinci sınır, düzgün yakınsaklığı yalnızca $t \ge \tau_0 > 0$ için verir.
3. $u_x$'in bütün terimlerinde $x$'in üssü tek sayıdır, dolayısıyla $v(0, t) = 0$'dır. Ama $v$, $0$ değildir. Yoksa bütün $x$'ler için $u(x, t) = \varphi(t)$ olurdu ve o zaman $u_{xx} = 0$, $u_t = \varphi'(t)$'ye eşit olmazdı.
:::

::: answer chk:pht-smoothing
1. $|x|$ için hayır, çünkü $0$'da analitik değildir (@prop:pht-interior). $x^2$ için evet: $u = x^2 + 2(t - 1)$.
2. Orada bir açık küme üzerinde $\zeta = 1$'dir, dolayısıyla $\zeta_s$, $\nabla\zeta$ ve $\Delta\zeta$, $0$'dır.
3. Hata $\varepsilon e^{100 \cdot 0.1} = \varepsilon e^{10}$'dur, yaklaşık $22\,000 \, \varepsilon$.
:::

::: answer chk:pht-schemes
1. $\tau \le 5 \cdot 10^{-5}$ için. Demek ki en az $20\,000$ adım gerektirir.
2. $\lambda = \frac12$ için değerler $0, \frac12, 0, \frac12, 0$'dır. $\lambda = 1$ için $0, 1, -1, 1, 0$'dır.
3. En büyük $W_i$ bir uçtaysa $0$'dır; bu, @eq:pht-implicit-maximum içindeki birinci sınırda bulunan $0$'ı verir. Hata için $E_0^k = E_N^k = 0$ olduğu kullanılır.
:::

::: answer chk:pht-p4-link
1. $\int_{-1}^1 K_{1/2}(x) \, dx = \operatorname{erf}\big( \frac{1}{\sqrt2} \big) = 0.683$.
2. $u(x, t) = \mathbb{E} \, g(x + B_t) = (K_{t/2} * g)(x)$.
3. $(K_{t/2} * \cos)(0) = e^{-t/2}$'dir.
:::

## Alıştırmalar

::: solution exr:pht-kernel-solves
İkisi de $\big( \frac{x^2}{4t^2} - \frac{1}{2t} \big) K_t(x)$'tir. İkincisi için $\partial_x K_t = -\frac{x}{2t} K_t$'dir ve bir türev daha $-\frac{1}{2t} K_t + \frac{x^2}{4t^2} K_t$ verir. Sıcaklık $x^2 > 2t$ olan yerde, yani uzaklığın karesinin ortalamasının karekökünün dışında yükselir, içinde ise düşer.
:::

::: solution exr:pht-polynomial
Bunlar $x^2 + 2t$, $x^3 + 6xt$ ve $x^4 + 12x^2 t + 12t^2$'dir. Sonuncusu için $u_t = 12x^2 + 24t = u_{xx}$'tir. $T > 0$ olsun ve $4aT < 1$ olan bir $a > 0$ seçin. Bir $q$ polinomu, bir $B$ sayısıyla, bütün $x$'ler ve $0 \le t \le T$ için $|q(x, t)| \le Be^{ax^2}$'yi sağlar. Demek ki veriler sonucun varsayımını sağlar ve $q$, çözümün biricik olduğu $\mathcal{E}_T$'dedir. Bu her $T$ için geçerlidir.
:::

::: solution exr:pht-gaussian-width
$c = -1$ ve $n = 3$ ile $u = (1 + 4t)^{-3/2} e^{-|x|^2/(1 + 4t)}$'dir. En büyük değer olan $(1 + 4t)^{-3/2}$, $1 + 4t = 4$ için, dolayısıyla $t = \frac34$'te $\frac18$'dir. $e^{-|x|^2/q}$'nun $\mathbb{R}^3$ üzerindeki integrali $(\pi q)^{3/2}$'dir, dolayısıyla $u$'nun integrali her zaman $\pi^{3/2}$'dir.
:::

::: solution exr:pht-half-time
$\frac{1}{2\sqrt t} = 0.47694$ olması gerekir, dolayısıyla $t = \frac{1}{4 \cdot 0.47694^2} = 1.099$'dur. $|x| < b$ tabakası için $u(bx, b^2 t)$ fonksiyonu birinci problemin çözümüdür, dolayısıyla zaman $1.099 \, b^2$'dir.
:::

::: solution exr:pht-semigroup
Şu geçerlidir:
$$ -\frac{|x - y|^2}{4s} - \frac{|y|^2}{4t} = -\frac{s + t}{4st} \Big| y - \frac{t}{s + t} x \Big|^2 - \frac{|x|^2}{4(s + t)} . $$
Gerçekten de $|y|^2$'li ve $x \cdot y$'li terimler uyuşur, $|x|^2$ için ise $\frac{1}{4s} = \frac{t}{4s(s + t)} + \frac{1}{4(s + t)}$ olması gerekir ve bu doğrudur. Birinci üstel fonksiyonun $y$ üzerinden integrali $\big( \frac{4\pi st}{s + t} \big)^{n/2}$'dir. $(4\pi s)^{-n/2} (4\pi t)^{-n/2}$ çarpanlarıyla birlikte bu, $(4\pi(s + t))^{-n/2}$ verir. Demek ki evrişim $K_{s+t}(x)$'tir.
:::

::: solution exr:pht-decay
1. Bütün $z$'ler için $K_t(z) \le (4\pi t)^{-n/2}$'dir ve $|u| \le \int K_t(x - y) |g(y)| \, dy$'dir.
2. $\iint K_t(x - y) |g(y)| \, dx \, dy = \int |g|$ olduğundan, @thm:fub-tonelli gereğince $K_t(x - y) g(y)$ fonksiyonu $\mathbb{R}^n \times \mathbb{R}^n$ üzerinde integrallenebilirdir. Demek ki @thm:fub-fubini $\int u \, dx = \int g(y) \int K_t(x - y) \, dx \, dy = m$ verir.
3. $\phi(z) = e^{-|z|^2/4}$ olsun. Gradyanının uzunluğu $\frac{|z|}{2} \phi(z) \le 1$'dir, dolayısıyla ortalama değer teoremi gereğince $|\phi(z) - \phi(z')| \le |z - z'|$'dir. Ayrıca $|\phi(z) - \phi(z')| \le 1$'dir. $t^{n/2} K_t(z) = (4\pi)^{-n/2} \phi(z/\sqrt t)$ olduğundan şu geçerlidir:
$$ t^{n/2} |u(x, t) - mK_t(x)| \le (4\pi)^{-n/2} \int_{\mathbb{R}^n} \min\Big( 1, \frac{|y|}{\sqrt t} \Big) |g(y)| \, dy . $$
Sağ taraf $x$'e bağlı değildir. İntegrantı en çok $|g|$'dir ve her $y$ için $t \to \infty$ iken $0$'a yakınsar. @thm:mct-dominated gereğince integral $0$'a yakınsar.
:::

::: solution exr:pht-reaction
1. $v = e^{-ct} u$ olsun. O zaman $v_t = e^{-ct}(u_t - cu) = v_{xx}$ ve $v(\cdot, 0) = g$'dir. Demek ki $u = e^{ct} (K_t * g)$ bir çözümdür ve $\mathcal{E}_T$'deki yegâne çözümdür, çünkü $v$ öyledir.
2. Fonksiyon denklemi $\mu = c - \frac{\pi^2}{L^2}$ ise çözer. Ancak ve ancak $L > \frac{\pi}{\sqrt c}$ ise büyür.
:::

::: solution exr:pht-drift
$v_t = v_{xx}$ ve $u(x, t) = v(x + bt, t)$ ise $u_t = bv_x + v_t = bu_x + u_{xx}$'tir. Demek ki $u(x, t) = (K_t * g)(x + bt)$'dir. $g = e^{-x^2}$ için $u = (1 + 4t)^{-1/2} e^{-(x + bt)^2/(1 + 4t)}$ elde ederiz; en büyük değer $x = -bt$'dedir.
:::

::: solution exr:pht-odd
1. $u(-x, t) = \int K_t(-x - y) g(y) \, dy$'de $y \to -y$ değişken değiştirmesini yapın ve $K_t$'nin çift fonksiyon olduğunu kullanın. Sonuç $\int K_t(x - y) g(-y) \, dy$'dir; bu, $-u(x, t)$ ya da $u(x, t)$'dir.
2. $(0, \infty)$ üzerinde sınırlı ve ölçülebilir $g$ için $u(x, t) = \int_0^\infty (K_t(x - y) + K_t(x + y)) g(y) \, dy$ olsun. Bu, $\tilde g$ çift fonksiyona genişletme olmak üzere $K_t * \tilde g$'dir, dolayısıyla @thm:pht-cauchy denklemi ve $g$'nin sürekli olduğu $x_0 > 0$ noktalarında $g(x_0)$ limitini verir. 1\. madde ve pürüzsüzlük gereğince $u(\cdot, t)$ pürüzsüzdür ve çift fonksiyondur, dolayısıyla $u_x(0, t) = 0$'dır.
3. Çift fonksiyona genişletme sıcak tabakadır. Demek ki $u(0, t) = \operatorname{erf}\big( \frac{1}{2\sqrt t} \big)$'dir.
:::

::: solution exr:pht-explicit
1. $\lambda \le \frac12$ olsun ve bütün $U_j^k$'ler, $a \le 0 \le b$ olan bir $[a, b]$ aralığında olsun. $0 < j < N$ için $U_j^{k+1}$ değeri, bunların üçünün, ağırlıkları $\ge 0$ ve ağırlıklarının toplamı $1$ olan bir ortalamasıdır, dolayısıyla o da $[a, b]$ aralığındadır; iki uç değer olan $0$ da öyledir. Tümevarım 1. maddeyi verir. Aynı yolla $\max_j |E_j^{k+1}| \le \max_j |E_j^k| + r$'dir ve tümevarım $kr$'li sınırı verir.
2. $u_j^k = u(jh, t_k)$ olsun. $t$'ye göre Taylor formülü, $t_k$ ile $t_{k+1}$ arasında bir $\xi$ zamanıyla $\frac{u_j^{k+1} - u_j^k}{\tau} = u_t(jh, t_k) + \frac\tau2 u_{tt}(jh, \xi)$ verir. $u_{j+1}^k$ ve $u_{j-1}^k$ için $x$'e göre $4$. mertebeye kadar Taylor formülü, $u_{xx}(jh, t_k)$'den farkı en çok $\frac{h^2}{12} M$ olan bir ikinci fark verir. $u_t = u_{xx}$ olduğundan ($t = 0$'da süreklilik gereğince) şu geçerlidir:
$$ u_j^{k+1} = \lambda u_{j-1}^k + (1 - 2\lambda) u_j^k + \lambda u_{j+1}^k + \tau\varrho_j^k , \qquad |\varrho_j^k| \le M \Big( \frac\tau2 + \frac{h^2}{12} \Big) . $$
$E_j^k = U_j^k - u_j^k$ hatası uçlarda ve $k = 0$ için $0$'dır. Demek ki $r = \tau M \big( \frac\tau2 + \frac{h^2}{12} \big)$ ile 1. adım sınırı verir, çünkü $k\tau = t_k$'dir.
3. $U_j^k = q(-1)^j$ ise $U_j^{k+1} = q(-1)^j(-\lambda + 1 - 2\lambda - \lambda) = (1 - 4\lambda) q (-1)^j$'dir. $\lambda > \frac12$ için $1 - 4\lambda < -1$'dir, dolayısıyla kuvvetler sınırsızdır.
:::

::: solution exr:pht-ancient
$|u| \le M$ olsun.

1. $t \le 0$ ve $\tau > 0$'ı sabitleyin. $0 \le s \le \tau$ için $(x, s) \mapsto u(x, t - \tau + s)$ fonksiyonu, başlangıcı $u(\cdot, t - \tau)$ olan sınırlı bir çözümdür ve $K_s * u(\cdot, t - \tau)$ böyle bir başka çözümdür. Fark ve onun eksi işaretlisi için @thm:pht-growth gereğince bunlar eşittir. $s = \tau$ alın.
2. Gerçek $x, x'$ için şu geçerlidir:
$$ |u(x, t) - u(x', t)| \le M \int_{\mathbb{R}} |K_\tau(x - y) - K_\tau(x' - y)| \, dy \le M |x - x'| \int_{\mathbb{R}} |K_\tau'(z)| \, dz = \frac{M|x - x'|}{\sqrt{\pi\tau}} . $$
İkinci adım için farkı $K_\tau'$'nün bir integrali olarak yazın ve integrallerin sırasını değiştirin. Son adım @eq:pht-kernel-gradient eşitliğidir. Şimdi $\tau \to \infty$ olsun; sol taraf $\tau$'ya bağlı değildir. Demek ki her $t$ için $u(\cdot, t)$ sabittir. O zaman $u_t = u_{xx} = 0$'dır ve $u$ sabittir.
3. $u = e^{x + t}$.
:::

::: solution exr:pht-periodic
$\mathbb{R}$ üzerindeki integrali, uzunluğu $1$ olan aralıklar üzerindeki integrallere bölün. $g$'nin periyodu $1$ olduğundan şu geçerlidir:
$$ u(x, t) = \sum_{j \in \mathbb{Z}} \int_0^1 K_t(x - y + j) g(y) \, dy = \int_0^1 P(x - y) g(y) \, dy , \qquad P(z) = \sum_{j \in \mathbb{Z}} K_t(z + j) . $$
Şimdi $\int_{\mathbb{R}} K_t = \sum_j \int_0^1 K_t(z + j + s) \, ds$'dir. $|K_t(z + j) - K_t(z + j + s)|$ farkı $0 \le s \le 1$ için en çok $\int_{z+j}^{z+j+1} |K_t'|$'dür. $j$ üzerinden toplarız:
$$ |P(z) - 1| \le \int_{\mathbb{R}} |K_t'| = 2K_t(0) = \frac{1}{\sqrt{\pi t}} . $$
Demek ki $|u - m| = \big| \int_0^1 (P(x - y) - 1) g(y) \, dy \big| \le \frac{1}{\sqrt{\pi t}} \max |g|$'dir.

Sınır keskin değildir. $u(\cdot, s) - m$ fonksiyonu periyodiktir ve ortalaması $0$'dır. Ondan başlarsak sınır, $\frac4\pi$ süresi sonra maksimumunun en çok yarısı kadar olduğunu söyler. Bunu yineleriz ve $\max |u(\cdot, t) - m|$'nin üstel olarak azaldığını buluruz. $\cos 2\pi x$ başlangıcı gerçek hızı, $e^{-4\pi^2 t}$'yi verir.
:::

::: solution exr:pht-mean-value
1. $\sigma = -s$ alın. $(4\pi\sigma)^{-n/2} e^{-|y|^2/(4\sigma)} > r^{-n}$ koşulu $|y|^2 < 2n\sigma \log\frac{r^2}{4\pi\sigma}$ demektir. Demek ki $E(r)$ yalnızca $0 < \sigma < \frac{r^2}{4\pi}$ için boş değildir ve $-\sigma$ anındaki kesiti, $\sigma \to 0$ iken $\rho(\sigma)^2 = 2n\sigma \log\frac{r^2}{4\pi\sigma} \to 0$ olmak üzere, $\rho(\sigma)$ yarıçaplı bir yuvardır. Küçük $r$ için $E(r)$'nin kapanışı, $u$'nun pürüzsüz olduğu yerdedir.
2. $K_t$ ısı denklemini çözdüğünden $k_s = -\Delta k$'dir. Demek ki $w_s + \Delta w = \frac{k_s}{k} + \frac{\Delta k}{k} - \frac{|\nabla k|^2}{k^2} = -|\nabla w|^2$'dir. $w = -\frac n2 \log(4\pi\sigma) - \frac{|y|^2}{4\sigma}$'dan $\nabla w = -\frac{y}{2\sigma}$ elde ederiz.
3. $\psi$ fonksiyonu $E(r)$'de pozitiftir ve her kesitin kenarında $0$'dır; $\nabla\psi = \nabla w$, $\psi_s = w_s$'dir. Her kesitte önce $\psi$ ile, sonra $\frac{\psi^2}{2}$ ile kısmi integrasyon yaparız:
$$ \int u |\nabla w|^2 \, dy = -\int \psi (\nabla u \cdot \nabla w + u \Delta w) \, dy = \int \Big( \frac{\psi^2}{2} \Delta u + u \psi w_s + u \psi |\nabla w|^2 \Big) \, dy . $$
Burada $-\int \psi \nabla\psi \cdot \nabla u = \int \frac{\psi^2}{2} \Delta u$'yu ve 2. maddeyi kullandık. Şimdi $u\psi w_s = u \big( \frac{\psi^2}{2} \big)_s$'dir. $s < -\varepsilon$ üzerinden integral alırız ve $E(r)$'nin dışında $0$ ile genişletilmiş, sürekli bir türevi olan $\frac{\psi^2}{2}$ ile $s$'ye göre kısmi integrasyon yaparız. Sonuç, $-\iint u_s \frac{\psi^2}{2}$ artı $s = -\varepsilon$'daki $\int u \frac{\psi^2}{2} \, dy$ terimidir. Orada $\psi \le \frac n2 \log\frac{r^2}{4\pi\varepsilon}$'dur ve kesitin hacmi bir sabit ile $\big( \varepsilon \log\frac{r^2}{4\pi\varepsilon} \big)^{n/2}$'nin çarpımıdır, dolayısıyla bu terim $0$'a yakınsar. $u_s = \Delta u$ olduğundan $\frac{\psi^2}{2}$'li terimler birbirini götürür. Bütün integraller yakınsar: kesit üzerinde $|\nabla w|^2 \le \frac{n}{2\sigma} \log\frac{r^2}{4\pi\sigma}$'dır, dolayısıyla integrali en çok, logaritmanın bir kuvveti ile $\sigma^{n/2 - 1}$'in çarpımıdır.
4. $\psi_+ = \max(\psi, 0)$ olsun. 3\. madde gereğince, $s < 0$ olan bütün $(y, s)$'ler üzerinden $I(r) = \iint u |\nabla w|^2 \psi_+ \, dy \, ds$'dir. $r$'nin fonksiyonu olarak $\psi_+$, ölçüsü $0$ olan $\psi = 0$ kümesi dışında, türevi $0$ ya da $\frac nr$ olmak üzere $0$ ya da $w + n\log r$'dir. Baskın yakınsaklık gereğince $I'(r) = \frac nr \iint_{E(r)} u |\nabla w|^2 = \frac nr I(r)$'dir. Demek ki $r^{-n} I(r)$ sabittir.

Geriye $r \to 0$ yapmak kalır. $c$, $u = 1$ için $r^{-n} I(r)$'nin değeri olsun. $E(r)$ orijine büzüldüğünden ve $u$ orada sürekli olduğundan $r^{-n} I(r) \to c \, u(0, 0)$ olur, dolayısıyla bütün küçük $r$'ler için $r^{-n} I(r) = c \, u(0, 0)$'dır. $c$ için $\int_{|y| < \rho} |y|^2 \, dy = \frac{n\omega_n}{n + 2} \rho^{n+2}$'yi ve $\rho^2 = 2n\sigma l$ ve $d\sigma = -\sigma \, dl$ ile $l = \log\frac{r^2}{4\pi\sigma}$ değişkenini kullanırız:
$$ c = r^{-n} \int \frac{1}{4\sigma^2} \, \frac{n\omega_n}{n + 2} (2n\sigma l)^{n/2 + 1} \, d\sigma = \frac{n\omega_n (2n)^{n/2+1}}{4(n + 2)(4\pi)^{n/2}} \int_0^\infty l^{n/2+1} e^{-nl/2} \, dl . $$
Son integral $\big( \frac2n \big)^{n/2+2} \Gamma\big( \frac n2 + 2 \big)$'dir ve $\Gamma\big( \frac n2 + 2 \big) = \frac{n + 2}{2} \Gamma\big( \frac n2 + 1 \big)$'dir. Demek ki $c = \pi^{-n/2} \omega_n \Gamma\big( \frac n2 + 1 \big) = 1$'dir. $|\nabla w|^2 = \frac{|y|^2}{4s^2}$ olduğundan bu, @eq:pht-mean-value formülüdür.
:::

::: solution exr:pht-slow
1. $\int K_t(y) g(y) \, dy$'de $y$ yerine $\sqrt t \, y$ koyun. $\sqrt t \, K_t(\sqrt t \, y) = K_1(y)$ olduğundan bu, iddiadır.
2. $y \ne 0$ olsun ve $p = \sqrt{\log(1 + ty^2)}$ ve $q = \sqrt{\log(1 + t)}$ olsun. O zaman şu geçerlidir:
$$ p - q = \frac{1}{p + q} \log\frac{1 + ty^2}{1 + t} \to 0 \qquad (t \to \infty) , $$
çünkü logaritma $\log y^2$'ye yakınsar ve $p + q \to \infty$ olur. Demek ki her $y \ne 0$ için $g(\sqrt t \, y) - g(\sqrt t) \to 0$ olur. $K_1(y) \big( g(\sqrt t \, y) - g(\sqrt t) \big)$ integrantı en çok $2K_1(y)$'dir, dolayısıyla @thm:mct-dominated $u(0, t) - g(\sqrt t) \to 0$ verir. $q$ sayısı sürekli olarak $\infty$'a büyür, dolayısıyla $g(\sqrt t) = \cos q$, istenildiği kadar büyük zamanlarda $1$ ve $-1$ değerlerini alır. Dolayısıyla $u(0, t)$ yeniden ve yeniden $1$'e ve $-1$'e yaklaşır.
3. Veriler ne integrallenebilirdir ne de periyodiktir.
:::

::: solution exr:pht-widder
1. $t$'yi sabitleyin ve $S \le T - t$ olsun. $\chi$ sürekli olsun; $0 \le \chi \le 1$, $|y| \le R$ için $\chi = 1$ ve $|y| \ge R + 1$ için $\chi = 0$ olsun. $v(x, s) = \int K_s(x - y) \chi(y) u(y, t) \, dy$ olsun. $\chi u(\cdot, t)$ verileri süreklidir ve bir $M$ sayısından büyük değildir, dolayısıyla $v$ bir çözümdür ve $s \ge 0$ için süreklidir. $|x| \ge r > R + 1$ ve $0 < s \le S$ için @prop:pht-kernel önermesinin 2. maddesi $v(x, s) \le M \int_{|z| \ge r - R - 1} K_s(z) \, dz \le \frac{2SM}{(r - R - 1)^2}$ verir. Büyük $r$ için bu, verilen bir $\varepsilon > 0$'dan büyük değildir. $(-r, r)$ üzerindeki silindirde $v - \varepsilon$ çözümü, parabolik sınır üzerinde en çok $u(x, t + s)$'dir: $s = 0$'da $\chi \le 1$ olduğundan, $|x| = r$'de ise $u \ge 0$ olduğundan. @thm:pht-maximum gereğince bu, içeride de geçerlidir. $r \to \infty$ ve $\varepsilon \to 0$ olsun. Demek ki $v \le u(\cdot, t + \cdot)$'dir. $R \to \infty$ olsun. Monoton yakınsaklık gereğince iddia çıkar.
2. $g = u(\cdot, 0)$ olsun. 1\. madde gereğince $\int K_T(y) g(y) \, dy \le u(0, T)$ sonludur, dolayısıyla $G(y) = g(y) e^{-y^2/(4T)}$ integrallenebilirdir. @thm:pht-cauchy teoreminin ispatı, $a = \frac{1}{4T}$ ve $g = G e^{ay^2}$ sınırıyla işler; burada $A$ sabitinin yerini integrallenebilir $G$ fonksiyonu alır. Adım 1'de integrant $G(y)$ çarpanını alır. Adım 3'te $|z| > \delta$ ve $|x| \le R$ için sınır şudur:
$$ K_t(z) \, e^{|x - z|^2/(4T)} \le e^{R^2/(2T)} \, (4\pi t)^{-1/2} \, e^{-\delta^2/(8t)} \qquad \Big( t \le \frac T4 \Big) , $$
ve bu $0$'a yakınsar. Demek ki $K_t * g$, $0 < t < T$ için bir çözümdür ve $g$ başlangıcıyla $t \ge 0$ için süreklidir. 1\. madde gereğince en çok $u$'dur. Demek ki fark, $[0, T)$ üzerinde, başlangıcı $0$ olan bir $\ge 0$ çözümdür.
3. $u$ fonksiyonu süreklidir, dolayısıyla $w$'nin sürekli $w_t = u$ türevi vardır. $\varepsilon > 0$ için $w_\varepsilon(x, t) = \int_\varepsilon^t u \, ds$ olsun. İntegral altında türev alabiliriz, dolayısıyla $\partial_x^2 w_\varepsilon = \int_\varepsilon^t u_s \, ds = u(x, t) - u(x, \varepsilon)$'dur. Buradan, $\alpha_\varepsilon, \beta_\varepsilon$ sayılarıyla şu çıkar:
$$ w_\varepsilon(x, t) = \alpha_\varepsilon + \beta_\varepsilon x + \int_0^x (x - y) \big( u(y, t) - u(y, \varepsilon) \big) \, dy . $$
$\varepsilon \to 0$ olsun. Sol taraf $w$'ye yakınsar ve sınırlı kümeler üzerinde düzgün olarak $u(y, \varepsilon) \to 0$ olur. Demek ki $\alpha_\varepsilon$ ve $\beta_\varepsilon$ da yakınsar ve $w = \alpha + \beta x + \int_0^x (x - y) u(y, t) \, dy$'dir. Demek ki $w_{xx} = u = w_t \ge 0$'dır ve $w$, $x$'e göre dışbükeydir.
4. Dışbükeylik gereğince $w(x, t) \le \frac12 \big( w(x + z, t) + w(x - z, t) \big)$'dir. $0 \le z \le 1$ üzerinden ortalama $w(x, t) \le \frac12 \int_{x-1}^{x+1} w(y, t) \, dy$ verir. Bu aralık üzerinde $K_s(y) \ge (4\pi s)^{-1/2} e^{-(|x| + 1)^2/(4s)}$'dir. $w$ fonksiyonu 1. maddenin varsayımlarını sağlar. $w_t = u \ge 0$ olduğundan $t$ ile artar. Demek ki $t \le T - s$ için şu geçerlidir:
$$ w(x, t) \le \sqrt{\pi s} \, e^{(|x| + 1)^2/(4s)} \int_{\mathbb{R}} K_s(y) w(y, t) \, dy \le \sqrt{\pi s} \, e^{(|x| + 1)^2/(4s)} \, w(0, T) . $$
$(|x| + 1)^2 \le 2x^2 + 2$ olduğundan bu, @eq:pht-growth-solution biçiminde bir sınırdır. @thm:pht-growth gereğince $[0, T - s]$ üzerinde $w \le 0$'dır. Demek ki orada $w = 0$ ve $u = w_t = 0$'dır. $s > 0$ sayısı keyfîydi ve $u$ süreklidir, dolayısıyla $[0, T]$ üzerinde $u = 0$'dır. 2\. maddede aralık $[0, T)$ idi. Sonucu her $T' < T$ için $[0, T']$ üzerinde kullanırız.
5. Ne kadar küçük olursa olsun her $T > 0$ için $\mathbb{R} \times (0, T]$'de negatif değerler alır.
:::

::: solution exr:pht-tychonoff-1935
1. $\operatorname{Re} z > 0$ üzerinde $z^{-p}$ fonksiyonu, logaritmanın esas dalıyla holomorftur. $(1 + w)^{-p}$ fonksiyonu $w = 0$'da süreklidir ve oradaki değeri $1$'dir, dolayısıyla $|w| \le \theta$ için $\operatorname{Re} (1 + w)^{-p} \ge \frac12$ olan bir $\theta \in (0, 1)$ vardır. $|z - t| = \theta t$ çemberi üzerinde $z = t(1 + w)$ ve $|e^{-1/z^p}| \le e^{-1/(2t^p)}$'dir. Cauchy kestirimi (@thm:cif-estimates) iddiayı verir.
2. $s = \frac1t$ alın. $s^k e^{-s^p/2}$ maksimumunu $s^p = \frac{2k}{p}$'de alır, dolayısıyla bir $C_1$ sabitiyle $|\varphi_p^{(k)}| \le k! \, C_1^k \, k^{k/p}$'dir. Bu, bütün türevlerin $0$ olduğu $t \le 0$'da da geçerlidir. @thm:pht-tychonoff teoreminin ispatının 1. adımındaki terimlerin sınırlarının oranları şimdi $k^{1 + 1/p}/k^2$ büyüklüğündedir. $p > 1$ olduğundan bunlar $0$'a yakınsar. Demek ki seri önceki gibi yakınsar. Oradaki 3. maddedeki gibi $|u| \le \exp\big( \frac{x^2 s}{\theta} - \frac{s^p}{2} \big)$'dir. $x \ne 0$ için $s = |x|^{2/(p-1)} \sigma$ alın. Üs $|x|^{2p/(p-1)} \big( \frac\sigma\theta - \frac{\sigma^p}{2} \big)$'dir ve parantezin $\sigma > 0$ üzerinde sonlu bir $C$ maksimumu vardır.
3. $p \ge 1 + \frac2\varepsilon$ alın. O zaman $\frac{2p}{p-1} = 2 + \frac{2}{p-1} \le 2 + \varepsilon$'dur. $q \le 2 + \varepsilon$ için $|x|^q \le 1 + |x|^{2+\varepsilon}$ olduğundan 2. maddenin çözümü bu sınıftadır, $0$ da öyledir. İkisinin de başlangıcı $0$'dır.
4. @thm:pht-growth teoreminin ispatının 1. adımını, yuvar yerine $U = (0, r)$ aralığı üzerinde, $v = u - \mu\Phi_S$ ile yineleyin. Tabanda ve $x = 0$'da $v \le 0$'dır, $x = r$'de ise büyük $r$ için $v \le 0$'dır. Demek ki $v \le 0$'dır ve $\mu \to 0$, $t \le \frac{1}{8a}$ için $u \le 0$ verir. Aynısı $-u$ için de geçerlidir. Sonra adım adım ilerleyin.
:::

::: solution exr:pht-orders
1. $x(1 - x)$'in sinüs katsayıları, tek sayı olan $m$ için $\frac{8}{(m\pi)^3}$, çift sayı olan $m$ için $0$'dır. Izgara noktalarındaki en büyük hatalar şunlardır.

| $N$ | açık, $\lambda = 0.4$ | açık, $\lambda = \frac16$ | kapalı, $\lambda = 0.4$ | kapalı, $\tau = h$ |
|---|---|---|---|---|
| $16$ | $4.19 \cdot 10^{-4}$ | $2.11 \cdot 10^{-7}$ | $1.01 \cdot 10^{-3}$ | $2.36 \cdot 10^{-2}$ |
| $32$ | $1.04 \cdot 10^{-4}$ | $1.32 \cdot 10^{-8}$ | $2.53 \cdot 10^{-4}$ | $1.29 \cdot 10^{-2}$ |
| $64$ | $2.61 \cdot 10^{-5}$ | $8.22 \cdot 10^{-10}$ | $6.33 \cdot 10^{-5}$ | $6.79 \cdot 10^{-3}$ |
| $128$ | $6.51 \cdot 10^{-6}$ | $5.14 \cdot 10^{-11}$ | $1.58 \cdot 10^{-5}$ | $3.48 \cdot 10^{-3}$ |

Oranların $2$ tabanında logaritmaları $2$, $4$, $2$ ve yavaşça $1$ mertebelerini verir.

2. Katsayılar şimdi $\frac{2}{m\pi} \big( \cos \frac{m\pi}{4} - \cos \frac{3m\pi}{4} \big)$'tür. Sıçramalarda $1$ değeriyle $\lambda = 0.4$ için hata, $N = 16$ için $2.33 \cdot 10^{-2}$, $N = 128$ için $3.18 \cdot 10^{-3}$'tür ve mertebe yalnızca $1$'dir. Izgara üzerindeki başlangıç, yaklaşık $h$ kadar fazla geniş olan bir bloktur. Orada $\frac12$ değeriyle hatalar $2.30 \cdot 10^{-3}$ ve $3.59 \cdot 10^{-5}$'tir ve mertebe yine $2$'dir. $\lambda = \frac16$ için de mertebe $1$ ya da $2$'dir, artık $4$ değildir. Paketin `TestOrdersAtJump` testi 2. maddeyi yineler.
:::

::: solution exr:pht-lean-mass
Mathlib, `integral_gaussian b : ∫ x : ℝ, Real.exp (-b * x ^ 2) = √(π / b)` ifadesini verir. Onu $b = \frac{1}{4t}$ ile kullanır ve sabit çarpanı integralin dışına alırız.

```lean
import Mathlib.Analysis.SpecialFunctions.Gaussian.GaussianIntegral

open Real MeasureTheory

theorem heat_kernel_mass {t : ℝ} (ht : 0 < t) :
    ∫ x : ℝ, (√(4 * π * t))⁻¹ * exp (-(1 / (4 * t)) * x ^ 2) = 1 := by
  rw [integral_const_mul, integral_gaussian]
  have h : π / (1 / (4 * t)) = 4 * π * t := by field_simp
  rw [h]
  exact inv_mul_cancel₀ (by positivity)
```
:::
