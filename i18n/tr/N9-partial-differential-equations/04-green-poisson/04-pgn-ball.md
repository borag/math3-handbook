---
title: "Yuvar"
source: content/N9-partial-differential-equations/04-green-poisson/04-pgn-ball.md
source_hash: "e24b981c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Görüntü noktası

$x$, $B(0, r)$ yuvarının bir noktası ve $x \ne 0$ olsun. Dışarıdaki hiçbir noktanın kürenin bütün noktalarına uzaklıkları $x$'inkilerle aynı değildir. Ama uzaklıkları $x$'inkilerle sabit bir oranda olan bir nokta vardır ve bu yeterlidir. Şunu alın:
$$ \tilde x = \frac{r^2}{|x|^2} \, x . $$ {#eq:pgn-image-point}
Bu, $0$'dan çıkıp $x$'ten geçen ışın üzerinde $|x| \, |\tilde x| = r^2$ olan noktadır. $|y| = r$ için şunu hesaplarız:
$$ |x|^2 |y - \tilde x|^2 = |x|^2 r^2 - 2 r^2 \, x \cdot y + r^4 = r^2 \big( |x|^2 - 2 x \cdot y + r^2 \big) = r^2 |y - x|^2 . $$
Dolayısıyla şu geçerlidir:
$$ |y - x| = \frac{|x|}{r} \, |y - \tilde x| \qquad \text{şu koşulla: } |y| = r . $$ {#eq:pgn-ratio}
@fig:pgn-ball-image nedenini gösteriyor. $0xy$ ve $0y\tilde x$ üçgenlerinin $0$'daki açıları aynıdır ve $\frac{|x|}{r} = \frac{r}{|\tilde x|}$'dir. Demek ki benzerdirler.

::: figure fig:pgn-ball-image {fig=n9-pgn-ball-image width=0.7}
$r$ yarıçaplı bir çemberde $x$'in, $|x| \, |\tilde x| = r^2$ olan $\tilde x$ görüntü noktası. $0xy$ ve $0y\tilde x$ üçgenleri, çemberin her $y$ noktası için $\frac{|x|}{r}$ oranıyla benzerdir.
:::

Demek ki $|y| = r$ için $\Phi(y - x)$ değeri $\Phi\big( \frac{|x|}{r} (y - \tilde x) \big)$'e eşittir ve bu, $y$'nin fonksiyonu olarak, yuvarın dışındaki $\tilde x$ dışında harmoniktir. @prop:plp-rotation gereğince $\frac{|x|}{r}$ çarpanı bunu bozmaz. $x = 0$ için küre üzerindeki değer $\Phi(r e_1)$ sabitidir. Demek ki yuvarın Green fonksiyonu şudur:
$$ G(x, y) = \Phi(y - x) - \Phi\Big( \frac{|x|}{r} (y - \tilde x) \Big) \quad (x \ne 0) , \qquad G(0, y) = \Phi(y) - \Phi(r e_1) . $$ {#eq:pgn-ball-green}
$n = 3$ için ikinci terim, $\tilde x$'teki $-\frac{r}{|x|}$ yükünün potansiyelidir. Görüntü yükü mutlak değerce $1$'den büyüktür. Yukarıdaki hesap, bu kez bütün $y$'ler için, şunu verir:
$$ \frac{|x|^2}{r^2} |y - \tilde x|^2 = \frac{|x|^2 |y|^2}{r^2} - 2 x \cdot y + r^2 . $$ {#eq:pgn-symmetric-form}
Bu, @prop:pgn-symmetry önermesinin istediği gibi $x$ ve $y$'ye göre simetriktir ve $x = 0$'ı da kapsar.

## Poisson çekirdeği

Şimdi küre üzerinde $-\partial_\nu G$'yi hesaplıyoruz. $|y| = r$ ve $x \ne 0$ olsun. @eq:pgn-gradient ve zincir kuralı gereğince, $\lambda = \frac{|x|}{r}$ ile, şu geçerlidir:
$$ \nabla_y G(x, y) = -\frac{y - x}{n\omega_n |y - x|^n} + \frac{\lambda^2 (y - \tilde x)}{n\omega_n \lambda^n |y - \tilde x|^n} = -\frac{(y - x) - (\lambda^2 y - x)}{n\omega_n |y - x|^n} , $$
çünkü $\lambda |y - \tilde x| = |y - x|$ ve $\lambda^2 \tilde x = x$'tir. Pay $(1 - \lambda^2) y$'dir. Normal $\nu = \frac{y}{r}$'dir ve $y \cdot \frac{y}{r} = r$'dir. Demek ki $-\partial_\nu G = \frac{(1 - \lambda^2) r}{n\omega_n |x - y|^n}$'dir; bu, bir sonraki tanımdaki fonksiyondur. $x = 0$ için aynı formül $G(0, y)$'den çıkar.

::: definition def:pgn-poisson-ball (Yuvar için Poisson çekirdeği)
Bir $B(0, r)$ yuvarı verildiğinde **yuvar için Poisson çekirdeği** (Poisson kernel for the ball) şudur:
$$ K(x, y) = \frac{r^2 - |x|^2}{n\omega_n r \, |x - y|^n} , \qquad |x| < r , \ |y| = r . $$ {#eq:pgn-kernel}
:::

::: lean def:pgn-poisson-ball
:::

$n = 2$ ve $r = 1$ için bu, $\frac{1}{2\pi} \, \frac{1 - |x|^2}{|x - y|^2}$, yani diskin [[poisson-kernel|Poisson çekirdeğidir]]. $x = 0$ için çekirdek $\frac{1}{n\omega_n r^{n-1}}$'dir ve o zaman integral, küre üzerindeki ortalamadır. $x$ küreye yaklaştığında çekirdek kütlesini $\frac{r}{|x|} x$ noktasının yakınında toplar (@fig:pgn-kernel).

::: figure fig:pgn-kernel {fig=n9-pgn-kernel width=0.8}
$|x| = 0.2$, $0.5$ ve $0.8$ için, $\mathbb{R}^3$'ün birim yuvarının Poisson çekirdeği çarpı $4\pi$ alanı, $x$ ile $y$ arasındaki açıya göre. Küre üzerindeki ortalama her $x$ için $1$'dir. Düşey ölçek logaritmiktir.
:::

## Sürekli veriler için varlık

::: theorem thm:pgn-poisson-ball (Yuvar için Poisson formülü) {lean="none: Mathlib has no Poisson formula for a ball in R^n and no surface integrals on a sphere with the normal derivative"}
$g$, $n \ge 2$ olmak üzere $\mathbb{R}^n$'deki $\partial B(0, r)$ küresi üzerinde sürekli olsun. Şunu alın:
$$ u(x) = \int_{\partial B(0, r)} K(x, y) \, g(y) \, dS(y) \ \ (|x| < r) , \qquad u(x) = g(x) \ \ (|x| = r) . $$ {#eq:pgn-poisson-ball}
O zaman $u$, $B(0, r)$ üzerinde harmonik ve $\bar B(0, r)$ üzerinde süreklidir.
:::

::: proof
*Adım 1: $K$, $x$'e göre harmoniktir.* $|y| = r$ olan bir $y$ alın, sabit kalsın ve $z = x - y$ olsun. $x = y + z$'den $r^2 - |x|^2 = -2 y \cdot z - |z|^2$ elde ederiz ve şu geçerlidir:
$$ n \omega_n r \, K(x, y) = -2 \sum_{i=1}^n y_i \, \frac{z_i}{|z|^n} - |z|^{2 - n} . $$ {#eq:pgn-kernel-split}
$|z|^{2-n}$ fonksiyonu $z \ne 0$ için harmoniktir; $n = 2$ ise sabittir. @eq:pgn-gradient gereğince $\frac{z_i}{|z|^n}$, $\partial_i \Phi(z)$'nin bir sabit katıdır ve harmonik fonksiyonların türevleri harmoniktir. Demek ki $K$, $B(0, r)$ üzerinde $x$'e göre harmoniktir. Ayrıca $K > 0$'dır.

*Adım 2: kütle $1$'dir.* $m(x) = \int_{\partial B(0, r)} K(x, y) \, dS(y)$ olsun. $|x| \le \rho < r$ ve $|y| = r$ için $|x - y| \ge r - \rho$'dur. Demek ki $K$ ve $x$'e göre türevlerinin her biri orada sınırlıdır ve $dS$ ölçüsü sonludur. @thm:mct-parameter-derivative gereğince integralin altında iki kez türev alabiliriz ve türevler süreklidir. Adım 1 gereğince $m$ harmoniktir. $R$ bir ortogonal matrisse $K(Rx, Ry) = K(x, y)$'dir ve $dS$, $R$ altında değişmez (@thm:cvar-polar). Demek ki $m(Rx) = m(x)$'tir ve $m$, $0$ çevresindeki her küre üzerinde sabittir. Ortalama değer özelliği gereğince bu sabit $m(0)$'dır. $K(0, y) = \frac{1}{n\omega_n r^{n-1}}$ olduğundan $m(0) = 1$'dir.

*Adım 3: $u$ harmoniktir.* $M = \max |g|$ olsun. $K(x, y) g(y)$'nin $x$'e göre türevlerinin sınırları, adım 2'deki sınırların $M$ katıdır. Demek ki yine integralin altında türev alabiliriz ve $\Delta u(x) = \int \Delta_x K(x, y) g(y) \, dS(y) = 0$'dır.

*Adım 4: sınır değerleri.* $|x_0| = r$ ve $\varepsilon > 0$ olsun. $|y| = r$, $|y - x_0| < \delta$ için $|g(y) - g(x_0)| \le \varepsilon$ olan bir $\delta > 0$ seçin. $|x| < r$ ve $|x - x_0| < \frac{\delta}{2}$ olsun. Adım 2 gereğince şu geçerlidir:
$$ |u(x) - g(x_0)| = \Big| \int K(x, y) \big( g(y) - g(x_0) \big) \, dS(y) \Big| \le \varepsilon + 2M \int_{|y - x_0| \ge \delta} K(x, y) \, dS(y) . $$ {#eq:pgn-near-boundary}
Son integralde $|x - y| \ge \frac{\delta}{2}$'dir. Demek ki integral en çok $\frac{r^2 - |x|^2}{n\omega_n r} \big( \frac{2}{\delta} \big)^n \cdot n\omega_n r^{n-1}$'dir. $x \to x_0$ iken $|x| \to r$ olur ve bu $0$'a yakınsar. Demek ki $x_0$'a yakın $x$ için $|u(x) - g(x_0)| \le 2\varepsilon$'dur. Küre boyunca $u = g$ süreklidir. Demek ki $u$, $\bar B(0, r)$ üzerinde süreklidir.
:::

İspat hiçbir alt harmonik fonksiyon kullanmaz. Bu önemlidir, çünkü @prop:plp-lift önermesindeki harmonik yükseltme, bir yuvarda Dirichlet probleminin bir çözümünü gerektirir. Demek ki yükseltme her $\bar B \subset U$ yuvarı için vardır.

::: theorem thm:pgn-dirichlet-ball (Bir yuvarda Dirichlet problemi) {lean="none: Mathlib has no Poisson integral for a ball in R^n and no boundary limits of it"}
$B = B(a, r)$, $n \ge 2$ olmak üzere $\mathbb{R}^n$'de bir yuvar olsun ve $g$, $\partial B$ üzerinde sürekli olsun.

1. $\bar B$ üzerinde sürekli, $B$ üzerinde harmonik ve $\partial B$ üzerinde $g$'ye eşit olan tek bir $u$ fonksiyonu vardır. Bu fonksiyon şudur:
$$ u(x) = \frac{r^2 - |x - a|^2}{n\omega_n r} \int_{\partial B} \frac{g(y)}{|x - y|^n} \, dS(y) , \qquad x \in B . $$ {#eq:pgn-poisson-general}
2. $u_1$ ve $u_2$, $g_1$ ve $g_2$ verilerine karşılık geliyorsa $\max_{\bar B} |u_1 - u_2| = \max_{\partial B} |g_1 - g_2|$'dir.
:::

::: proof
$a = 0$ için @thm:pgn-poisson-ball teoreminin fonksiyonu bir çözümdür. Genel $a$ için öteleyin: $u(x + a)$, ancak ve ancak $u$, $B$ üzerinde harmonikse $B(0, r)$ üzerinde harmoniktir. @cor:plp-uniqueness gereğince en çok bir çözüm vardır ve madde 2 geçerlidir.
:::

Bu, bu cildin dönüm noktasının ilk parçasıdır. Bir yuvarda Dirichlet problemi iyi konulmuştur: bir çözüm vardır, başka çözüm yoktur ve çözüm verilere sürekli olarak bağlıdır (@def:pcl-well-posed). Ayrıca $\bar B$ üzerinde sürekli ve $B$ üzerinde harmonik olan her fonksiyon, sınır değerlerinin Poisson integralidir. Demek ki @eq:pgn-poisson-general, Cauchy formülünün holomorf fonksiyonlar için yaptığı gibi, içerideki bütün değerleri küre üzerindeki değerlerden verir.

::: remark rem:pgn-bounded-data (Sıçramalı veriler)
Adım 1-3 yalnızca $g$'nin sınırlı ve ölçülebilir olmasını gerektirir. Adım 4, $g$'nin yalnızca $x_0$ noktasında sürekli olmasını gerektirir. Demek ki sınırlı bir $g$ Borel fonksiyonu için Poisson integrali harmoniktir, $\inf g$ ile $\sup g$ arasındadır ve $g$'nin sürekli olduğu her $x_0$ noktasında limiti $g(x_0)$'dır.
:::

::: example ex:pgn-hemisphere (Üst yarısı sıcak olan yuvar)
$n = 3$, $r = 1$ olsun; kürenin üst yarısında $g = 1$, alt yarısında $0$ olsun. $0 < |h| < 1$ olmak üzere $x = (0, 0, h)$ noktasında ve kürenin $t$ yüksekliğindeki bir $y$ noktası için $|x - y|^2 = 1 + h^2 - 2ht$'dir. Kürenin $t$ ile $t + dt$ arasındaki şeridinin alanı $2\pi \, dt$'dir. Demek ki şu elde edilir:
$$ u(0, 0, h) = \frac{1 - h^2}{2} \int_0^1 \frac{dt}{(1 + h^2 - 2ht)^{3/2}} = \frac12 \Big( 1 + \frac1h \Big( 1 - \frac{1 - h^2}{\sqrt{1 + h^2}} \Big) \Big) . $$ {#eq:pgn-hemisphere}
$h = \frac12$ için değer $\frac12 \big( 1 + 2 \big( 1 - \frac{0.75}{1.118034} \big) \big) = 0.8291796$'dır. $h = -\frac12$'de sıcaklık $1 - 0.8291796 = 0.1708204$'tür. Küçük $h$ için yaklaşık $\frac12 + \frac34 h$'dir. $h \to 1$ iken, @rem:pgn-bounded-data ile söylendiği gibi, $1$'e yakınsar. Ekvatorda $g$ sıçrar ve orada $u$'nun limiti yoktur.
:::

::: check chk:pgn-ball
1. Birim yuvarda $x = (0, 0, \frac12)$ için $\tilde x$'i bulun. @eq:pgn-ratio eşitliğini $y = (0, 0, 1)$ kuzey kutbu için ve $y = (1, 0, 0)$ için kontrol edin.
2. İspatta $r^2 - |x|^2$ çarpanı işini nerede yapar?
3. $|x| < 1$ için $\int_{\partial B(0, 1)} K(x, y) \, y_1 \, dS(y)$ kaçtır?
:::
