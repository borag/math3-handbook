---
title: "Çözümler"
source: content/N9-partial-differential-equations/06-wave-equation/solutions.md
source_hash: "c2cff165"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pwv-opening
1. $c = \sqrt{\tau/\rho}$ iki katına çıkar, $\frac{2L}{c}$ periyodu ise yarıya iner.
2. İlk ikisi. $(x - ct)^3$ için bu, @eq:pwv-two-waves biçimidir; $x^2 + c^2t^2$ için iki taraf da $2c^2$'dir. $\sin x \sin t$ için $u_{tt} = -u$ ve $c^2 u_{xx} = -c^2 u$'dur, dolayısıyla yalnızca $c = 1$ için bir çözümdür.
3. $h = c$ ile $u(x, t) = v(x, ct) = ct$.
:::

::: answer chk:pwv-dalembert
1. $\frac12 \big( (x + 2t)^2 + (x - 2t)^2 \big) = x^2 + 4t^2$ ve $\frac14 \int_{x - 2t}^{x + 2t} y \, dy = \frac18 \big( (x + 2t)^2 - (x - 2t)^2 \big) = xt$'dir. Demek ki $u = x^2 + 4t^2 + xt$'dir. Kontrol: $u_{tt} = 8 = 4u_{xx}$, $u(x, 0) = x^2$ ve $u_t(x, 0) = x$.
2. $h = 0$ için yalnızca $10 - t \in [-1, 1]$ iken, yani $9 \le t \le 11$ için. $h \ne 0$ için de yalnızca aynı sürede hareket edebilir, çünkü $t \ge 11$ için $h$'nin integrali sabittir. Ama $0$ olmayan bir yükseklikte kalabilir.
3. @eq:pwv-stability gereğince en çok $0.01 + 5 \cdot 0.02 = 0.11$.
:::

::: answer chk:pwv-reflection
1. $h(0) = 1 \ne 0$. Öteki ikisi geçerlidir, çünkü $g(0) = 0$ ve $g''(0) = 0$'dır. Bütün $t \ge 0$ için $u(0, t) = 0$ ise $u_t(0, 0) = 0$'dır ve bu, $h(0)$ olmalıdır.
2. $\tilde g(\frac38) = \frac43 \cdot \frac58 = \frac56$ ve $\tilde g(\frac18) = \frac12$'dir. Demek ki $u = \frac12 \big( \frac56 + \frac12 \big) = \frac23$'tür.
3. $t = \frac Lc$. O zaman $[x - L, x + L]$ aralığı, $\tilde h$ tek fonksiyonunun tam bir periyodudur ve integrali $0$'dır.
:::

::: answer chk:pwv-spherical-means
1. $|x + rz|^2 = |x|^2 + 2r \, x \cdot z + r^2$'nin ortalaması $M = |x|^2 + r^2$'dir. O zaman $\Delta_x M = 2n$ ve $M_{rr} + \frac{n-1}{r} M_r = 2 + 2(n - 1) = 2n$'dir.
2. $\nabla w(x) \cdot z$'nin bütün $z$ yönleri üzerinden ortalamasıdır ve $z$ ile $-z$'deki değerler birbirini götürür.
3. $u(\cdot, t)$'nin bir ortalaması $r \to 0$ iken sınırlıdır. Demek ki $r \to 0$ iken $F(r - t) = rM \to 0$ olur ve her $t \in [0, T]$ için $F(-t) = 0$'dır.
:::

::: answer chk:pwv-kirchhoff
1. $M_h(x, t) = |x|^2 + t^2$'dir, dolayısıyla $u = t|x|^2 + t^3$'tür. O zaman $u_{tt} = 6t = \Delta u$, $u(x, 0) = 0$ ve $u_t(x, 0) = |x|^2$'dir.
2. Adım 1 gereğince $\partial_t^2 N_g = \Delta_x N_g$'dir. $t = 0$'da $N_g(\cdot, 0)$ fonksiyonu bütün $x$'ler için $0$'dır, dolayısıyla Laplasyeni $0$'dır.
3. $t < 1$ için bütün küre yuvarın içindedir ve $u(0, t) = t$'dir. $t > 1$ için dışındadır ve $u(0, t) = 0$'dır. Fonksiyon $x = 0$, $t = 1$'de sürekli değildir ve öteki bütün noktalarda süreklidir.
:::

::: answer chk:pwv-poisson
1. Kutupsal koordinatlarda $\frac{1}{2\pi} \int_0^t \frac{2\pi r}{\sqrt{t^2 - r^2}} \, dr = \big[ -\sqrt{t^2 - r^2} \, \big]_0^t = t$'dir.
2. @prop:pwv-huygens önermesinin 1. maddesi gereğince yalnızca $5 < t < 9$ için.
3. Hayır. Zar $\mathbb{R}^2$'de bir problemdir. $h$ özdeş olarak $0$ değilse, $c = 1$ ile, $x = 0$ için @eq:pwv-tail bütün $t > a$ için $u \ge \frac{I}{2\pi t} > 0$ verir. Merkez $0$'a yalnızca limitte geri döner.
:::

::: answer chk:pwv-focus
1. @chk:pwv-kirchhoff içindeki gibi, $\frac{1}{2r} \int_{r-t}^{r+t} s^3 \, ds = \frac{(r + t)^4 - (r - t)^4}{8r} = \frac{8r^3t + 8rt^3}{8r} = r^2t + t^3$'tür.
2. $u(0, t) = \gamma(t) + t\gamma'(t)$'dir ve $[4, \infty)$ üzerinde $\gamma = 0$'dır.
3. Sınır $\frac15 (0 + 0 + 1) = 0.2$'dir. Değer $0.05$'tir. (Oradaki $h$ fonksiyonunun bir sıçraması vardır, ama sınır, biraz daha büyük bir yuvarla, $h_k$'lerin limitine geçer.)
:::

::: answer chk:pwv-sources
1. $M_1 = 1$'dir, dolayısıyla $\int_0^t (t - s) \, ds = \frac{t^2}{2}$'dir. Öteki biçimde $\frac{1}{4\pi} \int_0^t \frac{4\pi r^2}{r} \, dr = \frac{t^2}{2}$'dir.
2. $t - 500 \, \mathrm{s}$ anındaki, yaklaşık $8$ dakika önceki değeri.
3. $u_t$'nin integrantının $s = t$ üst ucundaki değeridir, bu da $N_t(x, 0, t) = f(x, t)$'dir. $u_t$ için uçtaki değer $N(x, 0, t) = 0$'dır.
:::

::: answer chk:pwv-leapfrog
1. Nokta $j = 0$ olsun. @eq:pwv-leapfrog-start gereğince $U^1$ satırı $j = \pm 1$'de $\frac12$, başka yerlerde $0$'dır. O zaman $U_j^2 = U_{j+1}^1 + U_{j-1}^1 - U_j^0$, $j = \pm 2$'de $\frac12$ ve $j = 0$'da $\frac12 + \frac12 - 1 = 0$'dır. $U^3$ satırı $j = \pm 3$'te $\frac12$'dir. Bunlar birbirinden uzaklaşan iki darbedir.
2. $q = (2 + \sqrt 3)^2 = 7 + 4\sqrt 3 = 13.93$.
3. Şema doğrusaldır, dolayısıyla hatanın kendisi, $U^0 = 0$ ile, şemanın bir çözümüdür. @prop:pwv-leapfrog önermesinin 2. maddesi gereğince $1000$ adımdan sonraki normu en çok $1000 \cdot 10^{-16} = 10^{-13}$'tür.
:::

## Alıştırmalar

::: solution exr:pwv-sine
$u = \frac12 \big( \sin(x + ct) + \sin(x - ct) \big) = \sin x \cos ct$. $m \in \mathbb{Z}$ olmak üzere $x = m\pi$ noktaları hiçbir zaman hareket etmez.
:::

::: solution exr:pwv-cosine
$u = \frac{1}{2c} \int_{x - ct}^{x + ct} \cos y \, dy = \frac{1}{2c} \big( \sin(x + ct) - \sin(x - ct) \big) = \frac1c \cos x \sin ct$.
:::

::: solution exr:pwv-domain
$(3, 2)$'nin bağımlılık bölgesi $[1, 5]$'tir. Üçgenin kenarları $x = t$ ve $x = 6 - t$'dir, dolayısıyla her noktası için $[x - t, x + t] \subseteq [0, 6]$'dır ve $[0, 6]$ üzerindeki veriler yeter. $(3, 3)$ noktası bunların hepsini gerektirir. $[0, 1]$ üzerindeki veriler $u(4, t)$'yi, $[4 - t, 4 + t]$, $[0, 1]$ ile kesişiyorsa, yani $t \ge 3$ için, değiştirebilir.
:::

::: solution exr:pwv-spherical-waves
1. $\mathbb{R}^3$'te radyal bir fonksiyon için $\Delta u = u_{rr} + \frac2r u_r = \frac1r (ru)_{rr}$'dir. $ru = F(r - t)$ ile bu, $\frac1r F''(r - t) = u_{tt}$'dir.
2. $u(\cdot, t)$, $0$'ın yakınında sınırlıysa $r \to 0$ iken $F(r - t) = ru \to 0$ olur. Demek ki her $t$ için $F(-t) = 0$'dır ve $F = 0$'dır. Yalnızca dışa ilerleyen bir dalga, merkezde bir kaynak gerektirir.
3. Hayır. $\mathbb{R}^2$'de $\Delta u = u_{rr} + \frac1r u_r$'dir ve $u = \frac{F}{r}$ için şu geçerlidir:
$$ u_{rr} + \frac1r u_r - u_{tt} = \Big( \frac{F''}{r} - \frac{2F'}{r^2} + \frac{2F}{r^3} \Big) + \Big( \frac{F'}{r^2} - \frac{F}{r^3} \Big) - \frac{F''}{r} = \frac{F}{r^3} - \frac{F'}{r^2} . $$
Bu, bütün $r > 0$ ve $t$'ler için yalnızca, bütün $r > 0$ ve $s$'ler için $F(s) = rF'(s)$ ise $0$'dır, dolayısıyla $F = 0$'dır.
:::

::: solution exr:pwv-parallelogram
$\xi = x + ct$ ve $\eta = x - ct$ ile $u(x, t) = U(\xi, \eta)$ olsun. O zaman $u_x = U_\xi + U_\eta$ ve $u_t = c(U_\xi - U_\eta)$'dır, dolayısıyla $u_{tt} - c^2 u_{xx} = -4c^2 U_{\xi\eta}$'dır. Denklem $U_{\xi\eta} = 0$ olduğunu söyler.

$t$, $\alpha$ kadar ve $x$, $c\alpha$ kadar artınca $\xi$, $2c\alpha$ kadar artar ve $\eta$ aynı kalır. $t$, $\beta$ kadar artıp $x$, $c\beta$ kadar azalınca $\eta$, $2c\beta$ kadar azalır ve $\xi$ aynı kalır. Demek ki kapalı paralelkenar yeni değişkenlerde, $\xi_1 = \xi_0 + 2c\alpha$ ve $\eta_1 = \eta_0 - 2c\beta$ olmak üzere, bir $R = [\xi_0, \xi_1] \times [\eta_1, \eta_0]$ dikdörtgenidir. İki kez kullanılan temel teorem gereğince şu geçerlidir:
$$ \int_R U_{\xi\eta} \, d\xi \, d\eta = U(\xi_1, \eta_0) - U(\xi_0, \eta_0) - U(\xi_1, \eta_1) + U(\xi_0, \eta_1) . $$
Eski değişkenlerde bunlar $(x + c\alpha, t + \alpha)$'daki, $(x, t)$'deki, üst köşedeki ve $(x - c\beta, t + \beta)$'daki değerlerdir. $u$ denklemi çözüyorsa sol taraf $0$'dır ve bu, kuraldır.

Tersine, kural bütün bu paralelkenarlar için geçerli olsun. O zaman $U_{\xi\eta}$'nın her küçük dikdörtgen üzerindeki integrali $0$'dır. $U_{\xi\eta}$ bir noktada $0$ olmasaydı, sürekli olduğundan, o nokta etrafındaki küçük bir dikdörtgende işareti değişmezdi ve integral $0$ olmazdı. Demek ki $U_{\xi\eta} = 0$'dır.
:::

::: solution exr:pwv-free-end
1. Bütün $t \ge 0$ için $u_x(0, t) = 0$ olmasından $g'(0) = u_x(0, 0) = 0$ elde ederiz. $g'(0) = 0$ olsun ve $\tilde g$ çift fonksiyona genişletme olsun. $C^2$ sınıfındandır: $\tilde g'$, $g'$'nün tek fonksiyona genişletmesidir, $g'(0) = 0$ olduğundan süreklidir ve $\tilde g''$, $g''$'nün çift fonksiyona genişletmesidir. $u$, $\tilde g$ ve $h = 0$ için d'Alembert çözümü olsun. $x$'e göre çift fonksiyondur, dolayısıyla $u_x(0, t) = 0$'dır. Demek ki şu geçerlidir:
$$ u = \tfrac12 \big( g(x + ct) + g(x - ct) \big) \ (x \ge ct) , \qquad u = \tfrac12 \big( g(ct + x) + g(ct - x) \big) \ (0 \le x \le ct) . $$
Çözüm biriciktir. $u$ bir çözümse $x$'e göre çift fonksiyona genişletmesi $\mathbb{R} \times [0, \infty)$ üzerinde $C^2$ sınıfındandır, çünkü $u_x$ ve $u_{xt}$, $x = 0$'da $0$'dır. Denklemi $\tilde g$ ve $0$ verileriyle çözer ve @thm:pwv-dalembert uygulanır.
2. Darbenin ve ayna görüntüsünün işaretleri aynıdır ve $x = 0$'da toplanırlar. Uç $2$ yüksekliğine çıkar.
:::

::: solution exr:pwv-right-wave
$u = G(x - ct)$ ise $g = G$ ve $h = -cG' = -cg'$'dür. Tersine, $h = -cg'$ olsun. O zaman @eq:pwv-dalembert $\frac12 \big( g(x + ct) + g(x - ct) \big) - \frac12 \big( g(x + ct) - g(x - ct) \big) = g(x - ct)$ verir. Demek ki koşul $h = -cg'$'dür.
:::

::: solution exr:pwv-period
$\tilde g$ ve $\tilde h$, $2\pi$ periyotlu tek fonksiyona genişletmeler olsun ve $u$'yu aynı yolla genişletin. @prop:pwv-reflection gereğince $u$, @eq:pwv-dalembert ile verilir. $\tilde g(y + 2\pi) = \tilde g(y)$ ve $\tilde g(-y) = -\tilde g(y)$'den şunu elde ederiz:
$$ \tilde g(x + t + \pi) = \tilde g(x + t - \pi) = -\tilde g(\pi - x - t) , \qquad \tilde g(x - t - \pi) = -\tilde g(\pi - x + t) . $$
$\tilde h$'nin $[x - t - \pi, x + t + \pi]$ üzerindeki integralinde $y = \pi - y'$ alın. Yeni aralık $[-x - t, 2\pi - x + t]$'dir ve $\tilde h(\pi - y') = -\tilde h(y' - \pi) = -\tilde h(y' + \pi)$'dir. $y'' = y' + \pi$ ile bu, $-\int_{\pi - x - t}^{3\pi - x + t} \tilde h$'dir. Tam bir periyot atılabilir, çünkü integrali $0$'dır, ve $-\int_{\pi - x - t}^{\pi - x + t} \tilde h$ kalır. Demek ki $u(x, t + \pi) = -u(\pi - x, t)$'dir. Bu kuralın iki kez kullanılması $u(x, t + 2\pi) = u(x, t)$ verir. $\sin 2x \cos 2t$ çözümünün $\pi$ periyodu vardır.
:::

::: solution exr:pwv-duration
1. @prop:pwv-huygens gereğince, $t$ yerine $ct$ ile, $ct \le d - a$ için ve $ct \ge d + a$ için $u = 0$'dır. Ses $\frac{d - a}{c}$ ile $\frac{d + a}{c}$ arasındadır ve en çok $\frac{2a}{c}$ sürer. Bu, $d$'ye bağlı değildir.
2. $\frac{99}{340} = 0.291 \, \mathrm{s}$'den $\frac{101}{340} = 0.297 \, \mathrm{s}$'ye kadar. $\frac{2}{340} \, \mathrm{s}$ sürer, bu da $5.9$ milisaniyedir.
:::

::: solution exr:pwv-epd
1. İntegral altında $M_r = \frac{1}{n\omega_n} \int_{S^{n-1}} \nabla w(x + rz) \cdot z \, d\sigma(z)$'dir. $z \mapsto \nabla w(x + rz)$ alanı $\bar B$ kapalı birim yuvarı üzerinde $C^1$ sınıfındandır ve diverjansı $r \, \Delta w(x + rz)$'dir. Küre üzerinde $z$, dışa doğru birim normaldir. Demek ki şu geçerlidir:
$$ M_r = \frac{r}{n\omega_n} \int_{\bar B} \Delta w(x + rz) \, dz = \frac{r^{1-n}}{n\omega_n} \int_{B(x, r)} \Delta w \, dy , $$
ve kutupsal koordinatlarda $r^{n-1} M_r = \int_0^r s^{n-1} M_{\Delta w}(x, s) \, ds$'dir. $r$'ye göre türev $M_{rr} + \frac{n-1}{r} M_r = M_{\Delta w} = \Delta_x M$ verir. $w = u(\cdot, t)$ için bu, $M_{\Delta u}$'dur ve $u_{tt} = \Delta u$, $M_{\Delta u} = M_{u_{tt}} = M_{tt}$ verir.
2. 1\. madde gereğince @eq:pwv-epd içindeki birinci denklemin sağ tarafı, $x$'e göre $C^2$ sınıfından her $u$ fonksiyonu için $M_{\Delta u}$'dur. Sol taraf $M_{u_{tt}}$'dir. Demek ki $u_{tt} - \Delta u$'nun her $\partial B(x, r)$ küresi üzerindeki ortalaması $0$'dır. $r \to 0$ iken bu ortalama $u_{tt}(x, t) - \Delta u(x, t)$'ye yakınsar, çünkü fonksiyon süreklidir.
:::

::: solution exr:pwv-decay
1. $d = |x|$ olsun. $d = 0$ ise $S$, $t \ge a$ için boştur, $t < a$ için ise alanı $4\pi t^2 \le 4\pi a^2$ olan bütün küredir. $d > 0$ olsun ve $\theta$, $x$'te $y - x$ ile $-x$ arasındaki açı olsun. $y \in \partial B(x, t)$ için $|y| < a$ koşulu, $\kappa = \frac{d^2 + t^2 - a^2}{2dt}$ ile $\cos\theta > \kappa$ demektir. Demek ki $S$ ya boştur ya bütün küredir ya da $0 < \theta_0 < \pi$ olmak üzere bir $\theta < \theta_0$ kapağıdır. Bütün küreyse $\bar B(x, t)$ yuvarı $\bar B(0, a)$'nın içindedir, dolayısıyla $t \le a$'dır. Kapağın alanı $2\pi t^2 (1 - \cos\theta_0)$'dır.

   $\theta_0 \le \frac\pi2$ olsun. Kapağın kenarı, $\partial B(0, a)$ küresi üzerinde $t \sin\theta_0$ yarıçaplı bir çemberdir, dolayısıyla $t \sin\theta_0 \le a$'dır. $0 \le \cos\theta_0 \le 1$ olduğundan $1 - \cos\theta_0 \le 1 - \cos^2\theta_0 = \sin^2\theta_0$'dır. Alan en çok $2\pi t^2 \sin^2\theta_0 \le 2\pi a^2$'dir. $\theta_0 > \frac\pi2$ olsun. O zaman kapak, $t$ yarıçaplı bir büyük çember içerir ve bu çember $B(0, a)$'nın içindedir, dolayısıyla $t \le a$'dır. Alan en çok $4\pi t^2 \le 4\pi a^2$'dir.
2. @eq:pwv-kirchhoff-surface içinde integrant $S$'nin dışında $0$'dır, çünkü $|y| \ge a$ için $g$, $\nabla g$ ve $h$, $0$'dır. En çok $A + tA_1 + tB$'dir. $t \ge a$ için şu geçerlidir:
$$ |u| \le \frac{4\pi a^2}{4\pi t^2} (A + tA_1 + tB) = \frac at \Big( \frac at A + aA_1 + aB \Big) \le \frac at (A + aA_1 + aB) . $$
$t < a$ için ortalama en çok $A + tA_1 + tB \le A + aA_1 + aB$'dir ve $\frac at > 1$'dir.
3. $r = |x| = t \ge \frac a2$ için, $\gamma = 0$ ile @eq:pwv-radial, $u = \frac{1}{2t} \int_0^{2t} s \, \eta(s) \, ds$'dir ve $2t \ge a$'dır. İntegral pozitiftir, çünkü $\eta \ge 0$ süreklidir ve $[0, a]$ üzerinde özdeş olarak $0$ değildir.
:::

::: solution exr:pwv-telegraph
1. $u = e^{-t} v$ ile $u_t = e^{-t}(v_t - v)$ ve $u_{tt} = e^{-t}(v_{tt} - 2v_t + v)$'dir. Demek ki $u_{tt} + 2u_t + u = e^{-t} v_{tt}$'dir ve denklem $v_{tt} = v_{xx}$'e dönüşür. Veriler $v(x, 0) = g(x)$ ve $v_t(x, 0) = h(x) + g(x)$'tir. Demek ki şu geçerlidir:
$$ u(x, t) = e^{-t} \Big( \frac{g(x + t) + g(x - t)}{2} + \frac12 \int_{x - t}^{x + t} \big( g(y) + h(y) \big) \, dy \Big) . $$
2. $v = F(x + t) + G(x - t)$'dir; burada $F$'den $G$'ye geçen bir sabit farkıyla $F = \frac12 (g + H)$, $G = \frac12 (g - H)$ ve $H(x) = \int_{-\infty}^x (g + h) \, dy$'dir. Büyük $x$ için $H$'nin değeri $I = \int_{\mathbb{R}} (g + h) \, dy$'dir. Demek ki $F$ ve $G$'nin ikisi birden, ancak ve ancak $I = 0$ ise, sınırlı bir aralığın dışında $0$ olabilir. $I \ne 0$ için darbeler arasında $\frac12 e^{-t} I$ düzeyi kalır. İkisi de ancak ve ancak $H = 0$, yani $h = -g$ ise $\frac12 g$'dir: $u = \frac12 e^{-t} \big( g(x + t) + g(x - t) \big)$. Sönüm bir iletiyi $e^{-t}$ çarpanıyla zayıflatır, ama biçimini değiştirmez, çünkü çarpan bütün parçalar için aynıdır. Bir yükselteç onu eski hâline getirebilir. Oliver Heaviside, dengeli bir kablonun bir iletiyi bozmadığını buldu.
:::

::: solution exr:pwv-five
1. $\frac1r \partial_r (r^3 M) = \frac1r (3r^2 M + r^3 M_r) = 3rM + r^2 M_r$'dir. $n = 5$ için @eq:pwv-epd, $M_{tt} = M_{rr} + \frac4r M_r$ olduğunu söyler. $v_r = 3M + 5rM_r + r^2 M_{rr}$'dir. Denklem gereğince $r^2 M_{rr} = r^2 M_{tt} - 4rM_r$'dir, dolayısıyla $v_r = 3M + rM_r + r^2 M_{tt}$'dir ve şu geçerlidir:
$$ v_{rr} = 4M_r + rM_{rr} + 2rM_{tt} + r^2 M_{ttr} = 3rM_{tt} + r^2 M_{ttr} = v_{tt} , $$
çünkü $rM_{rr} + 4M_r = rM_{tt}$'dir. Üçüncü türevler vardır, çünkü $u \in C^3$'tür.
2. $v$ fonksiyonu $\mathbb{R} \times [0, \infty)$ üzerinde $C^2$ sınıfındandır ve $r$'ye göre tek fonksiyondur. Verileri $v(r, 0) = \frac1r \partial_r (r^3 M_g) =: \varphi(r)$ ve $v_t(r, 0) = \frac1r \partial_r (r^3 M_h) =: \psi(r)$'dir. d'Alembert formülü gereğince $v_r(0, t) = \frac12 \big( \varphi'(t) + \varphi'(-t) \big) + \frac12 \big( \psi(t) - \psi(-t) \big) = \varphi'(t) + \psi(t)$'dir, çünkü $\varphi'$ çift, $\psi$ tek fonksiyondur. Ve $v_r(0, t) = 3M(0, t) = 3u(x, t)$'dir. Bu, @eq:pwv-five formülüdür.
3. $g$'nin $2$. mertebeye kadar, $h$'nin $1$. mertebeye kadar türevleri geçer. Yalnızca $\partial B(x, t)$ üzerindeki ortalamalar ve bunların $t$'ye göre türevleri görünür. $g$ ve $h$, bu küreyi içeren bir açık kümede $0$ ise $u(x, t) = 0$'dır, dolayısıyla Huygens ilkesi geçerlidir. $h = |x|^2$ için $M_h = |x|^2 + t^2$'dir ve şu elde edilir:
$$ u = \frac{1}{3t} \, \partial_t \big( t^3|x|^2 + t^5 \big) = t|x|^2 + \frac53 t^3 . $$
O zaman $u_{tt} = 10t$ ve $\Delta u = 2 \cdot 5 \, t = 10t$'dir. Ayrıca $t = 0$'da $u = 0$ ve $u_t = |x|^2$'dir.
:::

::: solution exr:pwv-wall
1. $x^* = (x_1, x_2, -x_3)$ olsun. Tek fonksiyona genişletmeler $\tilde g(x) = g(x) - g(x^*)$ ve $\tilde h(x) = h(x) - h(x^*)$'dır, çünkü $B(p, a)$, $x_3 > 0$'ın içindedir. Bunlar $C^3$ ve $C^2$ sınıfındandır. $w$, @thm:pwv-kirchhoff teoreminden $g$ ve $h$ için $\mathbb{R}^3$ üzerindeki çözüm olsun. O zaman $u(x, t) = w(x, t) - w(x^*, t)$'nin verileri $\tilde g$ ve $\tilde h$'dir; denklemi çözer ve $x = x^*$ için $0$'dır. $x_3 \ge 0$ için veriler $g$ ve $h$'dir.

   Teklik: $u$, duvara kadar $C^2$ sınıfından iki çözümün farkı olsun. Duvar üzerinde $u$ ve onun duvar boyunca ve $t$'ye göre türevleri $0$'dır. Demek ki orada $\partial_3^2 u = u_{tt} - u_{x_1x_1} - u_{x_2x_2} = 0$'dır. @prop:pwv-reflection önermesinin ispatındaki gibi, $x_3$'e göre tek fonksiyona genişletme $\mathbb{R}^3 \times [0, \infty)$ üzerinde $C^2$ sınıfındandır. Denklemi $0$ verileriyle çözer, dolayısıyla @thm:pwv-kirchhoff gereğince $0$'dır.
2. $u(x, t) = w(x, t) + w(x^*, t)$. $x_3$'e göre çift fonksiyondur, dolayısıyla duvar üzerinde $\partial u / \partial x_3 = 0$'dır. $x_3 \ge 0$ için veriler yine $g$ ve $h$'dir.
3. Yankı $\pm w(x^*, t)$'dir, yani $B(p^*, a)$'nın dışında $0$ olan ayna görüntüsünden gelen dalgadır. @prop:pwv-huygens gereğince ses $|x - p| - a < t < |x - p| + a$'da, yankı ise $|x - p^*| - a < t < |x - p^*| + a$'dadır. Demek ki yankı $|x - p^*| - a$ anında ya da daha sonra başlar. $|x - p^*| - |x - p| > 2a$ ise aralarında kesinlikle sessizlik vardır. Bu, odakları $p$ ve $p^*$ olan bir hiperboloidin bir kanadının $p$ tarafındaki bir bölgedir. Boş değildir, çünkü $x = p$'de fark $2b > 2a$'dır.
:::

::: solution exr:pwv-functions
1. @exr:pwv-parallelogram içindeki gibi $u(x, t) = U(\xi, \eta)$ olsun. Kural, bütün $\xi_0 < \xi_1$ ve $\eta_1 < \eta_0$ için $U(\xi_1, \eta_1) + U(\xi_0, \eta_0) = U(\xi_1, \eta_0) + U(\xi_0, \eta_1)$ olduğunu söyler. $\xi_0$ ile $\xi_1$'in ya da $\eta_0$ ile $\eta_1$'in yerlerini değiştirirsek eşitlik değişmez; bunların ikisi eşitse eşitlik aşikârdır. Demek ki dört sayının hepsi için geçerlidir. $\xi_0 = \eta_0 = 0$ alın: $U(\xi, \eta) = U(\xi, 0) + U(0, \eta) - U(0, 0)$. $F(\xi) = U(\xi, 0)$ ve $G(\eta) = U(0, \eta) - U(0, 0)$ alın. İkisi de süreklidir.
2. $F_k(\xi) = k^2 \int_0^{1/k} \int_0^{1/k} F(\xi + y + z) \, dy \, dz$ olsun ve $G_k$ aynı yolla kurulsun. @prop:pwv-generalized önermesinin ispatındaki gibi bunlar $C^2$ sınıfındandır ve sınırlı aralıklar üzerinde düzgün olarak $F$ ve $G$'ye yakınsar. Demek ki $u_k = F_k(x + ct) + G_k(x - ct)$, $C^2$ sınıfından çözümlerdir ve sınırlı kümeler üzerinde düzgün olarak $u_k \to u$ olur.
3. Limit süreklidir, çünkü yakınsama sınırlı kümeler üzerinde düzgündür. Her $u_k$, @prop:pwv-parallelogram gereğince kuralı sağlar. Kural yalnızca dört değer içerir, dolayısıyla limite geçer.
4. Kural, ya da pürüzsüz çözümlerin limiti, $F(x + ct) + G(x - ct)$ toplamına bütün sürekli $F$ ve $G$'ler için açık bir anlam verir. Bu anlamda Euler haklıydı: çekilip bırakılan bir tele izin vardır ve formül onu betimler. D'Alembert, bir köşede fonksiyonun ikinci türevlerinin olmadığı, dolayısıyla denklemin kendisinin orada geçerli olmadığı konusunda haklıydı. Tartışma “çözüm” sözcüğünün anlamı üzerineydi ve cevap, ikisinin de elinde olmayan bir tanım gerektirir.
:::

::: solution exr:pwv-light-rays
1. $y \ne x$ için $|\nabla\varrho| = 1$, $\Delta\varrho = \frac2\varrho$, $\nabla \frac1\varrho = -\frac{1}{\varrho^2} \nabla\varrho$ ve $\Delta \frac1\varrho = 0$'dır. Zincir kuralı gereğince $\nabla [\varphi] = [\nabla\varphi] - [\varphi_t] \nabla\varrho$ ve aynı yolla $\operatorname{div} [\nabla u] = [\Delta u] - [\nabla u_t] \cdot \nabla\varrho$'dur. Üç terimin diverjansları şunlardır:
$$ \begin{aligned} \operatorname{div} \Big( \frac1\varrho [\nabla u] \Big) &= -\frac{1}{\varrho^2} \nabla\varrho \cdot [\nabla u] + \frac1\varrho [\Delta u] - \frac1\varrho [\nabla u_t] \cdot \nabla\varrho , \\ -\operatorname{div} \Big( [u] \nabla \frac1\varrho \Big) &= \frac{1}{\varrho^2} \nabla\varrho \cdot [\nabla u] - \frac{1}{\varrho^2} [u_t] , \\ \operatorname{div} \Big( \frac1\varrho [u_t] \nabla\varrho \Big) &= -\frac{1}{\varrho^2} [u_t] + \frac1\varrho [\nabla u_t] \cdot \nabla\varrho - \frac1\varrho [u_{tt}] + \frac{2}{\varrho^2} [u_t] . \end{aligned} $$
Toplam $\frac1\varrho [\Delta u - u_{tt}] = 0$'dır. $u \in C^2$ olduğundan bütün terimler $y \ne x$ için süreklidir.
2. $\varepsilon > 0$, $\bar B(x, \varepsilon) \subseteq U$ olacak biçimde olsun. $U \setminus \bar B(x, \varepsilon)$'da diverjans teoremi gereğince, $V$ alanının $\partial U$'dan geçen akısı, $x$'ten dışa yönelik $\nabla\varrho$ normaliyle $\partial B(x, \varepsilon)$'dan geçen akısına eşittir. Bu küre üzerinde şu geçerlidir:
$$ V \cdot \nabla\varrho = \frac1\varepsilon [\nabla u] \cdot \nabla\varrho + \frac{1}{\varepsilon^2} [u] + \frac1\varepsilon [u_t] . $$
İlk ve son terim en çok $\frac C\varepsilon$'dur ve alan $4\pi\varepsilon^2$'dir, dolayısıyla onların payı $0$'a yakınsar. Ortadaki terim, $u(y, t - \varepsilon)$'un küre üzerindeki ortalamasının $4\pi$ katını verir ve bu, $4\pi u(x, t)$'ye yakınsar. $\partial U$'dan geçen akı $\varepsilon$'a bağlı değildir, dolayısıyla $4\pi u(x, t)$'dir.
3. $U = B(x, t)$ için $\partial U$ üzerinde $\varrho = t$'dir, dolayısıyla $[u] = u(y, 0) = g(y)$, $[u_t] = h(y)$, $[\partial_\nu u] = \nabla g \cdot \frac{y - x}{t}$, $\partial_\nu \varrho = 1$ ve $\partial_\nu \frac1\varrho = -\frac{1}{t^2}$'dir. İntegral $\frac{1}{4\pi t^2} \int \big( \nabla g \cdot (y - x) + g + th \big) \, dS$'ye dönüşür. Bu, @eq:pwv-kirchhoff-surface Kirchhoff formülüdür.
:::

::: solution exr:pwv-order
1. $\lambda = \frac12$ için $t = \frac34$'teki hatalar $1.73 \cdot 10^{-2}$, $4.47 \cdot 10^{-3}$, $1.12 \cdot 10^{-3}$ ve $2.81 \cdot 10^{-4}$'tür. Komşuların oranları $3.88$, $3.98$ ve $3.99$'dur, dolayısıyla mertebe $2$'dir. $\lambda = 1$ için bütün hatalar $10^{-14}$'ten küçüktür: @prop:pwv-leapfrog önermesinin 1. maddesinin söylediği gibi bunlar yuvarlama hatalarıdır. $t = 1$ anı yanlış bir resim verirdi. Orada iki dalga için de $\sin k\pi t = 0$'dır ve hızdaki bir hata, değeri yalnızca ikinci mertebede değiştirir.
2. Oranlar $1.8678$, $1.8726$ ve $1.8742$'dir. Alttan $q = 1.8773$'e büyürler. Başlangıç, çarpanları $q$'dan biraz küçük olan, $\theta$'sı $\pi$'ye yakın dalgaları içerir ve bunlar karşılaştırıldığında yavaşça söner.
:::

::: solution exr:pwv-lean
$t$'nin ya da $x$'in fonksiyonları olarak $F(x - t)$ ve $G(x + t)$ için kurallar `HasDerivAt.comp_const_sub`, `comp_const_add`, `comp_sub_const` ve `comp_add_const`'tır. Onları bir kez, fonksiyonlar olarak, birinci türevler için, bir kez daha da ikinci türevler için kullanırız. $-1$ işareti $t$'ye göre iki kez geçer ve `neg_neg` onu kaldırır.

```lean
import Mathlib.Analysis.Calculus.Deriv.Shift
import Mathlib.Analysis.Calculus.Deriv.Add

theorem two_waves {F G : ℝ → ℝ} (hF : Differentiable ℝ F) (hG : Differentiable ℝ G)
    (hF' : Differentiable ℝ (deriv F)) (hG' : Differentiable ℝ (deriv G)) (x t : ℝ) :
    deriv (fun s => deriv (fun r => F (x - r) + G (x + r)) s) t =
      deriv (fun y => deriv (fun z => F (z - t) + G (z + t)) y) x := by
  have ht : (fun s => deriv (fun r => F (x - r) + G (x + r)) s) =
      fun s => -deriv F (x - s) + deriv G (x + s) := funext fun s =>
    (((hF (x - s)).hasDerivAt.comp_const_sub x s).add
      ((hG (x + s)).hasDerivAt.comp_const_add x s)).deriv
  have hx : (fun y => deriv (fun z => F (z - t) + G (z + t)) y) =
      fun y => deriv F (y - t) + deriv G (y + t) := funext fun y =>
    (((hF (y - t)).hasDerivAt.comp_sub_const y t).add
      ((hG (y + t)).hasDerivAt.comp_add_const y t)).deriv
  have h₁ := ((hF' (x - t)).hasDerivAt.comp_const_sub x t).neg.add
    ((hG' (x + t)).hasDerivAt.comp_const_add x t)
  have h₂ := ((hF' (x - t)).hasDerivAt.comp_sub_const x t).add
    ((hG' (x + t)).hasDerivAt.comp_add_const x t)
  rw [ht, hx]
  exact (h₁.deriv.trans (by rw [neg_neg])).trans h₂.deriv.symm
```
:::
