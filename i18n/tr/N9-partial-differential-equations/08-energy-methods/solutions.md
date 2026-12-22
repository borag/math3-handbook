---
title: "Çözümler"
source: content/N9-partial-differential-equations/08-energy-methods/solutions.md
source_hash: "ca58c0d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pne-opening
1. Örneğin $a \ge 0$ ile $\partial_\nu w = -a w$, ya da $\partial U$'nun bir parçası üzerinde $w = 0$ ve geri kalanı üzerinde $\partial_\nu w = 0$.
2. $-\int_U |\nabla w|^2 \, dx - \int_U w^2 \, dx$'tir, dolayısıyla enerji ısı için olduğundan daha hızlı düşer.
3. Burada $|\nabla w|^2 = x^2 + y^2 = r^2$'dir ve sol taraf $2\pi \int_0^1 r^3 \, dr = \frac\pi2$'dir. $r = 1$ için $w = \frac12 \sin 2\theta$ ve $\partial_\nu w = 2w$'dir. Sağ taraf $\int_0^{2\pi} \frac12 \sin^2 2\theta \, d\theta = \frac\pi2$'dir.
:::

::: answer chk:pne-laplace
1. İki, her disk için bir tane.
2. $D(u) = 1$ olan $u = x$ harmonik fonksiyonu. $v = x^2$ için $D(v) = \frac43$ ve $D(v - u) = \int_0^1 (2x - 1)^2 \, dx = \frac13$'tür. Gerçekten de $\frac43 = 1 + \frac13$'tür.
3. @eq:pne-pythagoras gereğince $\int_U |\nabla v - \nabla u|^2 \, dx = D(v) - D(u) \le \varepsilon$'dur. Gradyanlar ortalamada yakındır.
:::

::: answer chk:pne-counterexample
1. İntegral $\pi \sum_k 2^k 2^{-2sk}$'dir ve ancak ve ancak $s > \frac12$ ise sonludur.
2. $u = \frac12 x(1 - x)$. Teoremin 1. maddesi gereğince $D(u) = \int_0^1 u \, dx = \frac{1}{12}$'dir, dolayısıyla $J(u) = \frac{1}{24} - \frac{1}{12} = -\frac{1}{24}$'tür.
3. 1\. maddede, Riesz-Fréchet teoreminde. Tam olmayan bir uzayda sınırlı bir fonksiyonel $D(u, \cdot)$ biçiminde olmak zorunda değildir.
:::

::: answer chk:pne-waves
1. $\frac12 \int_0^\pi (g'^2 + h^2) \, dx = \frac12 \big( 4 \cdot \frac\pi2 + \frac\pi2 \big) = \frac{5\pi}{4}$.
2. $E + \frac12 \kappa \int_{\partial U} u^2 \, dS$, çünkü $E' = -\kappa \int_{\partial U} u \, u_t \, dS$'dir. Eklenen kısım yayın enerjisidir.
3. Hayır, her zaman $u = 0$ olması dışında. $u = 0$ ile durgun hâlde enerji $0$'dır ve enerji sabittir.
:::

::: answer chk:pne-cone
1. Hız $2$'dir, dolayısıyla merkezi $0$ ve yarıçapı $6$ olan kapalı disk üzerinde uyuşmalıdırlar.
2. $u = F(x + t) + G(x - t)$ olsun. İntegrallenen fonksiyon sağ uçta $(u_t - u_x)^2 = 4G'(x - t)^2$, sol uçta $(u_t + u_x)^2 = 4F'(x + t)^2$'dir. Sağ uçta $x - t = x_0 + t_0 - 2t$'dir ve bu, $(x_0 - t_0, x_0 + t_0)$'ı baştan başa geçer. Demek ki $G$ orada sabittir, aynı yolla $F$ de. Bunlar konide geçen bütün değişken değerleridir.
3. $5$'tir. $5$ sabiti, bu yuvar üzerinde verileri aynı olan bir çözümdür.
:::

::: answer chk:pne-heat
1. $\lambda_1 = \frac{3\pi^2}{a^2}$, dolayısıyla hız $\frac{6\pi^2}{a^2}$'dir. $2a$ için bunun dörtte biridir.
2. $\frac{d}{dt} \lVert u \rVert^2 = -2D(u) + 6 \lVert u \rVert^2 \le -2(\lambda_1 - 3) \lVert u \rVert^2$. Demek ki $\lambda_1 > 3$ için işler.
3. Son adımda: $\varepsilon \le s \le t$ için $D(s) \ge D(t)$.
:::

::: answer chk:pne-backward
1. $y = \frac12 e^{-2\pi^2 t}$, $y' = -\pi^2 e^{-2\pi^2 t}$ ve $y'' = 2\pi^4 e^{-2\pi^2 t}$. Demek ki eşitlikle $(y')^2 = \pi^4 e^{-4\pi^2 t} = y \, y''$'dür.
2. Evet. O zaman $\partial U$ üzerinde $\partial_\nu w = 0$'dır ve bütün sınır integralleri yine $0$'dır.
3. Sınır $\delta^{t}$'dir. $t = \frac12$ için $10^{-3}$, $t = \frac{1}{10}$ için $10^{-0.6} = 0.25$'tir.
:::

::: answer chk:pne-damping
1. $\lambda_1 = 2\pi^2$, dolayısıyla $a = 2\sqrt2 \, \pi = 8.89$'dur ve bu aynı zamanda en iyi hızdır (kök çift katlı olduğundan ona ulaşılmaz).
2. Fonksiyon, $z = \beta + i\omega$ ve $z^2 - 3z + \pi^2 = 0$ ile $e^{-zt} \sin \pi x$'in gerçek kısmıdır. Demek ki $\beta = \frac32$ ve $\omega = \sqrt{\pi^2 - \frac94} = 2.760$'tır. $3 < 2\pi$ olduğundan hız $3$'tür.
3. $t = 0$'da $\frac12 \int h^2$ enerjisinin tamamı kinetiktir. $t = R$'de her yarı $\frac14 \int h^2$'dir.
:::

::: answer chk:pne-schemes
1. Çarpım $\lVert U^{k+1} - U^k \rVert^2 = -\frac\mu2 \langle D(U^{k+1} + U^k), D(U^{k+1} - U^k) \rangle = \frac\mu2 \big( \lVert DU^k \rVert^2 - \lVert DU^{k+1} \rVert^2 \big)$'dir ve en az $0$'dır.
2. $s = \sin^2 \frac{19\pi}{40} = 0.99384$, dolayısıyla çarpan $\frac{1 - 19.877}{1 + 19.877} = -0.904$'tür.
3. $V = U_1^k$ ve $W = U_1^{k+1}$ ile enerji $\frac{\delta}{2\tau^2} \big( (W - V)^2 + 2\lambda^2 VW \big) = \frac{\delta}{2\tau^2} \big( V^2 + W^2 - 2(1 - \lambda^2) VW \big)$'dir. Bu, ancak ve ancak $|1 - \lambda^2| < 1$ ise, yani $\lambda < \sqrt2$ ise pozitiftir. İnce bir ızgara üzerinde sınır $1$'e yaklaşır.
:::

::: answer chk:pne-n11-link
1. Evet. $0 < x < 1$ için $u(x)^2 = \big( \int_0^x u' \, ds \big)^2 \le \int_0^1 u'^2 \, ds$'dir.
2. $B(v, v) \ge a_0 D(v)$, $a_0 > 0$'ı gerektirir. $A = 0$ ve $f \ne 0$ için çözüm yoktur.
:::

## Alıştırmalar

::: solution exr:pne-sine-energy
Kinetik enerji $\frac12 \int_0^\pi \sin^2 x \sin^2 t \, dx = \frac\pi4 \sin^2 t$, potansiyel enerji $\frac12 \int_0^\pi \cos^2 x \cos^2 t \, dx = \frac\pi4 \cos^2 t$'dir. Toplam $\frac\pi4$'tür. $\cos t = 0$ için, tel düz olduğunda, bunun tamamı kinetiktir.
:::

::: solution exr:pne-insulated
$m' = \int_0^1 u_{xx} \, dx = u_x(1, t) - u_x(0, t) = 0$'dır. $w = u - m$ fonksiyonu aynı problemi çözer ve @eq:pne-heat-energy gereğince $\frac{d}{dt} \frac12 \int_0^1 w^2 \, dx = -\int_0^1 w_x^2 \, dx \le 0$'dır. Başlangıcı aynı olan iki çözümün farkı problemi $0$ başlangıcıyla çözer, dolayısıyla $m = 0$ ve $\int_0^1 w^2 \, dx \le 0$'dır. Buradan fark $0$'dır.
:::

::: solution exr:pne-saddle
$|\nabla u|^2 = 4(x^2 + y^2)$'dir, dolayısıyla $D(u) = 2\pi \int_0^1 4r^3 \, dr = 2\pi$'dir. Çember üzerinde $x^2 = 1 - y^2$'dir, dolayısıyla $v = 1 - 2y^2$'nin sınır değerleri aynıdır. $D(v) = 16 \int y^2 = 16 \cdot \frac\pi4 = 4\pi$'dir. Son olarak $v - u = 1 - x^2 - y^2$ için $D(v - u) = 2\pi$ ve $4\pi = 2\pi + 2\pi$'dir.
:::

::: solution exr:pne-neumann-condition
Diverjans teoremi gereğince $-\int_U f \, dx = \int_U \Delta u \, dx = \int_{\partial U} \partial_\nu u \, dS = \int_{\partial U} b \, dS$'dir. Dengede, $U$'da üretilen ısı ile $\partial U$'dan içeri akan ısının toplamı $0$'dır.
:::

::: solution exr:pne-robin
$w$ farkı için $\Delta w = 0$'dır ve $\partial U$ üzerinde $\partial_\nu w = -aw$'dir. @eq:pne-laplace-energy gereğince $\int_U |\nabla w|^2 \, dx = -\int_{\partial U} a w^2 \, dS \le 0$'dır. Demek ki iki integral de $0$'dır ve $U$ bağlantılı olduğundan $w$ bir $c$ sabitidir. O zaman $c^2 \int_{\partial U} a \, dS = 0$'dır. $a \ge 0$ sürekli olduğundan ve özdeş olarak $0$ olmadığından integral pozitiftir. Demek ki $c = 0$'dır. $U$'nun, sınırı üzerinde $a = 0$ olan bir bileşeni varsa orada bir sabit ekleyebiliriz.
:::

::: solution exr:pne-klein-gordon
$E = \frac12 \int_U (u_t^2 + |\nabla u|^2 + u^2) \, dx$ olsun. $\partial U$ üzerinde $u_t = 0$ ise @eq:pne-by-ut gereğince $E' = \int_U u_t (u_{tt} - \Delta u + u) \, dx = 0$'dır. Verileri aynı olan iki çözümün farkı için $t = 0$'da $E = 0$'dır, dolayısıyla bütün $t$'ler için $E = 0$'dır. $u^2$ terimi farkın $0$ olduğunu doğrudan verir.
:::

::: solution exr:pne-heat-decay
$y(t) = \lVert u(\cdot, t) \rVert^2$ ve $D(t) = D(u(\cdot, t))$ olsun. $t > 0$ için @eq:pne-heat-energy $y' = -2D$ verir. $u(\cdot, t)$ fonksiyonu $\bar U$ üzerinde $C^2$ sınıfından ve $\partial U$ üzerinde $0$'dır, dolayısıyla @prop:psv-classical gereğince $V(U)$'dadır. $c_k$, onun $\varphi_k$ özfonksiyonlarına göre katsayıları olsun. O zaman @thm:psv-eigenfunctions gereğince $D = \sum \lambda_k c_k^2 \ge \lambda_1 y$'dir. Demek ki $(0, T]$ üzerinde $(e^{2\lambda_1 t} y)' \le 0$'dır. $u$, $\bar U \times [0, T]$ kompakt kümesi üzerinde sürekli olduğundan $y$, $y(0) = \lVert g \rVert^2$ ile $0$'da süreklidir. Bu, birinci sınırı verir.

$t > 0$ için $\partial U$ üzerinde $u_t = 0$'dır. @eq:pne-by-ut gereğince $D' = -2 \int_U u_t \, \Delta u \, dx = -2 \int_U u_t^2 \, dx \le 0$'dır. $0 < \varepsilon < t$ için bu, @eq:pne-heat-balance bağıntısını verir, dolayısıyla $2(t - \varepsilon) D(t) \le y(\varepsilon) \le \lVert g \rVert^2$'dir. $\varepsilon \to 0$ olsun.
:::

::: solution exr:pne-density
$E = \frac12 \int_0^L (\rho u_t^2 + u_x^2) \, dx$ olsun. O zaman $E' = \int_0^L (u_t u_{xx} + u_x u_{xt}) \, dx = [u_t u_x]_0^L = 0$'dır. Verileri aynı olan iki çözümün $w$ farkı için $E = 0$'dır. Demek ki $w_t = 0$ ve $w = 0$'dır. Yoğunluk en az $\rho_0 = \min \rho > 0$'dır, dolayısıyla $\int_0^L u_t^2 \, dx \le \frac{2E(0)}{\rho_0}$'dır. $u(0, t) = 0$ olduğundan $|u(x, t)| \le \int_0^L |u_x| \, dx \le \sqrt{2L \, E(0)}$'dır.
:::

::: solution exr:pne-source
$\varphi = v - u$ olsun; o zaman $\partial U$ üzerinde $\varphi = 0$'dır. @thm:pne-dirichlet teoreminin ispatındaki gibi $\int_U \nabla u \cdot \nabla\varphi \, dx = -\int_U \varphi \, \Delta u \, dx = \int_U f \varphi \, dx$'tir. Demek ki $J(u + \varphi) = J(u) + \int_U \nabla u \cdot \nabla\varphi \, dx - \int_U f\varphi \, dx + \frac12 D(\varphi) = J(u) + \frac12 D(\varphi)$'dir.
:::

::: solution exr:pne-equipartition
$H(x) = \int_{-R}^x h \, ds$, $F = \frac12 (g + H)$ ve $G = \frac12 (g - H)$ olsun. d'Alembert formülü $u = F(x + t) + G(x - t)$'dir. @cor:pne-support gereğince $|x| > R + t$ için $u$, $0$'dır, dolayısıyla integraller sonludur. Şu geçerlidir:
$$ u_x^2 - u_t^2 = (F' + G')^2 - (F' - G')^2 = 4 F'(x + t) \, G'(x - t) . $$
$F'$ ve $G'$, $(-R, R)$'nin dışında $0$ olduğundan, $|x + t| < R$ ve $|x - t| < R$ olmadıkça çarpım $0$'dır. O zaman $2t = (x + t) - (x - t) < 2R$'dir. Demek ki $t \ge R$ için çarpım bütün $x$'ler için $0$'dır ve iki integral eşittir. Toplamları, sabit olan $2E$'dir.

$h = 0$ için yarıların farkı $\frac12 \int g'(x + t) \, g'(x - t) \, dx$'tir. $0 < s < R$ olsun ve $g$, merkezleri $\pm s$ olan iki eş dar tümsekten oluşsun. $\psi$ tümseklerden biri olmak üzere, tümsekler $s$'den darsa, $t = s$'de fark $\frac12 \int \psi'^2 \, dx > 0$'dır. $s$, $R$'ye yakın olabildiğinden, daha küçük hiçbir zaman bütün veriler için işlemez.
:::

::: solution exr:pne-cubic
*Madde 1.* $q = \frac12 u_t^2 + \frac12 |\nabla u|^2 + \frac14 u^4$ olsun. O zaman $q_t = u_t (\Delta u - u^3) + \nabla u \cdot \nabla u_t + u^3 u_t = \operatorname{div}(u_t \nabla u)$'dur. @thm:pne-cone teoreminin ispatındaki gibi türev, $B = B_{t_0 - t}$ ile $-\int_{\partial B} (q - u_t \, \partial_\nu u) \, dS$'dir ve @eq:pne-flux ve $u^4 \ge 0$ gereğince en çok $0$'dır.

*Madde 2.* $w = u - \tilde u$ olsun. O zaman $p = u^2 + u\tilde u + \tilde u^2$ ile $w_{tt} = \Delta w - pw$'dir ve konide $0 \le p \le M$'dir. $e(t) = \frac12 \int_{B_{t_0 - t}} (w_t^2 + |\nabla w|^2 + w^2) \, dx$ olsun. Önceki gibi kenardaki terimler en çok $0$'dır, dolayısıyla $0 < t < t_0$ için şu geçerlidir:
$$ e'(t) \le \int_{B_{t_0 - t}} (1 - p) \, w \, w_t \, dx \le (1 + M) \int_{B_{t_0 - t}} |w \, w_t| \, dx \le (1 + M) \, e(t) . $$
Demek ki $e^{-(1 + M)t} e(t)$ artmaz. $t = 0$'da $0$'dır, dolayısıyla $e = 0$'dır ve konide $w = 0$'dır.
:::

::: solution exr:pne-damped
$z = u_t + \beta u$ olsun. Denklem $z_t = \Delta u - (a - \beta) u_t = \Delta u - (a - \beta) z + \gamma u$ verir. Ayrıca $\partial U$ üzerinde $z = 0$'dır ve $u_t = z - \beta u$'dur. Demek ki şunlar geçerlidir:
$$ \frac{d}{dt} \, \tfrac12 \lVert z \rVert^2 = -\int_U \nabla z \cdot \nabla u \, dx - (a - \beta) \lVert z \rVert^2 + \gamma \langle z, u \rangle , $$
$$ \frac{d}{dt} \, \tfrac12 \big( D(u) - \gamma \lVert u \rVert^2 \big) = \int_U \nabla u \cdot \nabla z \, dx - \beta D(u) - \gamma \langle u, z \rangle + \beta\gamma \lVert u \rVert^2 . $$
Toplam $F' = -(a - \beta) \lVert z \rVert^2 - \beta D(u) + \beta\gamma \lVert u \rVert^2 = -2\beta F - (a - 2\beta) \lVert z \rVert^2 \le -2\beta F$'dir. Demek ki $F(t) \le e^{-2\beta t} F(0)$'dır.

Şimdi karşılaştırın. Her $t$ için @prop:psv-classical gereğince $u \in V(U)$'dur, dolayısıyla @exr:pne-heat-decay alıştırmasının çözümündeki gibi $\lambda_1 \lVert u \rVert^2 \le D(u)$'dur. $\theta = 1 - \frac{\gamma}{\lambda_1} \in (0, 1)$ olsun. O zaman $F \ge \frac12 \lVert z \rVert^2 + \frac\theta2 D(u)$'dur. $\beta \le a - \beta$'dan $\beta^2 \le \gamma < \lambda_1$ elde ederiz. Demek ki $\lVert u_t \rVert^2 \le 2 \lVert z \rVert^2 + 2\beta^2 \lVert u \rVert^2 \le 2 \lVert z \rVert^2 + 2D(u)$'dur ve şu geçerlidir:
$$ E \le \lVert z \rVert^2 + \tfrac32 D(u) \le \tfrac3\theta F . $$
Öte yandan $\frac12 \lVert z \rVert^2 \le \lVert u_t \rVert^2 + \beta^2 \lVert u \rVert^2$ ve $\beta^2 - \frac\gamma2 \le \frac{\beta^2}{2} \le \frac{\lambda_1}{2}$'dir. Demek ki $F \le \lVert u_t \rVert^2 + \frac12 D(u) + \frac12 D(u) = 2E$'dir. Bunlar birlikte $E(t) \le \frac3\theta F(t) \le \frac3\theta e^{-2\beta t} F(0) \le \frac6\theta e^{-2\beta t} E(0)$ verir.
:::

::: solution exr:pne-caccioppoli
*Madde 1.* $\eta^2 u \nabla u$ alanı $B(x_0, 2R)$'nin sınırının yakınında $0$'dır ve diverjansı $\eta^2 |\nabla u|^2 + 2\eta u \nabla u \cdot \nabla\eta$'dır. Diverjansın integrali $0$'dır, dolayısıyla şu geçerlidir:
$$ \int \eta^2 |\nabla u|^2 \, dx = -2 \int \eta u \nabla u \cdot \nabla\eta \, dx \le \frac12 \int \eta^2 |\nabla u|^2 \, dx + 2 \int u^2 |\nabla\eta|^2 \, dx . $$
Buradan $\int \eta^2 |\nabla u|^2 \, dx \le 4 \int u^2 |\nabla\eta|^2 \, dx \le \frac{16}{R^2} \int_{B(x_0, 2R)} u^2 \, dx$'tir.

*Madde 2.* $|u| \le M$ olsun. $u$'nun bütün türevleri harmoniktir. $v$, $u$'nun $k$. mertebeden bir türevi olsun. 1\. maddeyi $k - 1, \dots, 0$ mertebeli türevlere $R, 2R, \dots, 2^{k-1}R$ yarıçaplarıyla uygulayın. Bu şunu verir:
$$ \int_{B(0, R)} v^2 \, dx \le \frac{16^k}{R^{2k}} \int_{B(0, 2^k R)} u^2 \, dx \le 16^k \, M^2 \omega_n 2^{kn} R^{n - 2k} . $$
$2k > n$ için sağ taraf $R \to \infty$ iken $0$'a yakınsar, dolayısıyla $v = 0$'dır. $k$. mertebeden bütün türevler $0$'dır ve $u$ bir polinomdur. Sınırlı bir polinom her doğru üzerinde sabittir, dolayısıyla $u$ sabittir.
:::

::: solution exr:pne-maxwell
$q = \frac12 (|E|^2 + |B|^2)$ olsun. O zaman $q_t = E \cdot \operatorname{curl} B - B \cdot \operatorname{curl} E = -\operatorname{div}(E \times B)$'dir. @thm:pne-cone teoreminin ispatındaki gibi, $q$'nun $B_{t_0 - t}$ üzerindeki $e(t)$ integralinin türevi $-\int_{\partial B_{t_0 - t}} \big( q + (E \times B) \cdot \nu \big) \, dS$'dir. $|E \times B| \le |E| |B| \le q$ olduğundan $e' \le 0$ elde ederiz. $e(0) = 0$ ve $e \ge 0$'dan $e = 0$ elde ederiz. Demek ki konide $E = B = 0$'dır. $\operatorname{div} E = \operatorname{div} B = 0$ denklemleri gerekmez.
:::

::: solution exr:pne-weierstrass
*Madde 1.* $A = \arctan \frac1\varepsilon$ olsun. O zaman $v_\varepsilon(-1) = 0$, $v_\varepsilon(1) = 1$ ve $v_\varepsilon' = \frac{1}{2A} \cdot \frac{\varepsilon}{x^2 + \varepsilon^2}$'dir. $x^2 \le x^2 + \varepsilon^2$ ile şu geçerlidir:
$$ J(v_\varepsilon) \le \frac{1}{4A^2} \int_{-1}^1 \frac{\varepsilon^2}{x^2 + \varepsilon^2} \, dx = \frac{2 \varepsilon A}{4A^2} = \frac{\varepsilon}{2A} \le \frac{2\varepsilon}{\pi} , $$
çünkü $A \ge \frac\pi4$'tür. $J(v) = 0$ ise $x \ne 0$ için, süreklilik gereğince de her yerde $v' = 0$'dır. O zaman $v$ sabittir; bu, $v(-1) \ne v(1)$ ile çelişir.

*Madde 2.* Fark $\int_0^l \int_0^{l'} W_y \, dy \, dx$'tir. $\big( |W_y| - \frac12 \big)^2 \ge 0$'dan $|W_y| \le W_y^2 + \frac14$ elde ederiz. Dikdörtgen üzerinden integral alın ve $\iint W_y^2 \le D$'yi kullanın.

*Madde 3.* $\frac12 (v_j + v_k)$ ortalaması $\mathcal{A}$'dadır, dolayısıyla Dirichlet integrali en az $d$'dir. $\int \nabla v \cdot \nabla w \, dx$ formu için paralelkenar yasası gereğince şu geçerlidir:
$$ D(v_j - v_k) = 2D(v_j) + 2D(v_k) - 4D\big( \tfrac12 (v_j + v_k) \big) \le 2D(v_j) + 2D(v_k) - 4d \to 0 . $$
Demek ki gradyanlar ortalamada bir Cauchy dizisi oluşturur. $\mathcal{A}$ sınıfı tam değildir ve limiti başka bir yerde bulmak gerekir. Hilbert onu dikdörtgenler üzerindeki integrallerle buldu. $v_j - v_1$ farklarının limiti, tanımı gereğince $V(U)$ uzayındadır.
:::

::: solution exr:pne-friedrichs-lewy
*Madde 1.* $2u_t (u_{tt} - u_{xx}) = (u_t^2 + u_x^2)_t - (2u_t u_x)_x$'tir. $G$ bölgesi $\varphi$'nin grafiği ile $t_1 - |x - x_1|$'in grafiği arasındadır ve $|\varphi'| < 1$ gereğince $P$'den geçen her doğru grafikle yalnızca bir kez buluşur. Green teoremi (@thm:green-general) gereğince, $(\nu_x, \nu_t)$ dışa doğru normaliyle, şu geçerlidir:
$$ 0 = \int_{\partial G} \big( (u_t^2 + u_x^2) \, \nu_t - 2u_t u_x \, \nu_x \big) \, dS . $$
Grafik üzerinde $u = 0$'dır, dolayısıyla $u$'nun grafik boyunca türevi $u_x + \varphi' u_t = 0$'dır. $u_t = 0$ ile $u_x = 0$ elde ederiz ve integralin bu kısmı $0$'dır. Soldaki doğru üzerinde normal $\frac{1}{\sqrt2} (-1, 1)$, integrallenen fonksiyon $\frac{1}{\sqrt2} (u_t + u_x)^2$'dir. Sağdaki doğru üzerinde $\frac{1}{\sqrt2} (u_t - u_x)^2$'dir. Demek ki soldaki doğru üzerinde $u_t + u_x = 0$'dır. Bu, $u$'nun, doğrunun $(1, 1)$ yönündeki türevidir. Demek ki $u$ onun üzerinde sabittir ve $u(P) = 0$'dır.

*Madde 2.* $I_t = (x_0 - t_0 + t, x_0 + t_0 - t)$ ve $e(t) = \frac12 \int_{I_t} (u_t^2 + u_x^2 + u^2) \, dx$ olsun. @exr:pne-cubic alıştırmasındaki gibi iki uçtaki terimler en çok $0$'dır. $|\alpha|$, $|\beta|$ ve $|\gamma|$, $M$ ile sınırlı olsun. O zaman şu geçerlidir:
$$ e'(t) \le \int_{I_t} u_t \, (\alpha u_t + \beta u_x + \gamma u + u) \, dx \le (3M + 1) \int_{I_t} (u_t^2 + u_x^2 + u^2) \, dx = (6M + 2) \, e(t) . $$
$e(0) = 0$ olduğundan $e = 0$ ve üçgende $u = 0$ çıkar.
:::

::: solution exr:pne-leapfrog-energy
`examples/N9/energy` içindeki `Energies` ile hesaplayın. $\lambda = 0.9$ için enerji $2.637867$, $\lambda = 1$ için $2.631111$'dir. $10^5$ adımda ikisi de $10^{-12}$'den daha az değişir. $\lambda = 1.05$ için $2.627467$'dir ve $20$ adım boyunca, en çok $10^{-7}$ farkla, sabittir. $40$ adımdan sonra program yaklaşık $-330$ olan bir enerji verir. Bu değer yuvarlama hatasıdır, dolayısıyla işlemlerin başka bir sırası başka bir değer verir. Kısa süre sonra sayılar makine için fazla büyüktür. Kesin satırların enerjisi sabittir. Ama satırlar büyüdüğünden burada büyük sayıların bir farkıdır ve bu sayılardaki yuvarlama hataları enerjiden büyüktür. Sabit bir enerji satırları yalnızca pozitifse denetler.
:::

::: solution exr:pne-lean-energy
Fonksiyon $[0, \infty)$ üzerinde antitondur, çünkü türevi içeride en çok $0$'dır. Demek ki $E(t) \le E(0) = 0$'dır.

```lean
import Mathlib.Analysis.Calculus.Deriv.MeanValue

open Set

theorem energy_zero {E : ℝ → ℝ} (hd : Differentiable ℝ E)
    (h0 : E 0 = 0) (hpos : ∀ t, 0 ≤ E t) (h' : ∀ t, 0 < t → deriv E t ≤ 0) :
    ∀ t, 0 ≤ t → E t = 0 := by
  have hanti : AntitoneOn E (Ici 0) :=
    antitoneOn_of_deriv_nonpos (convex_Ici 0) hd.continuous.continuousOn
      hd.differentiableOn fun t ht => h' t (by simpa using ht)
  intro t ht
  have h1 : E t ≤ E 0 := hanti self_mem_Ici ht ht
  exact le_antisymm (h0 ▸ h1) (hpos t)
```
:::
