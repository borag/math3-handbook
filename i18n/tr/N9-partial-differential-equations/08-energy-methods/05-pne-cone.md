---
title: "Sonlu hız"
source: content/N9-partial-differential-equations/08-energy-methods/05-pne-cone.md
source_hash: "27e4a3b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$300$ metre uzaklıkta bir lamba yanıp söner. Bir mikrosaniye boyunca buradaki hiç kimse bunu bilemez. Kirchhoff formülü bunu $\mathbb{R}^3$'te, enerji ise her boyutta gösterir. Fikir, enerjiyi $1$ hızıyla küçülen bir yuvarda ölçmektir. Hiçbir dalga ona dışarıdan girecek kadar hızlı değildir.

## Bir konideki enerji

$x_0 \in \mathbb{R}^n$ ve $t_0 > 0$ olsun. Tepesi $(x_0, t_0)$ olan *geriye doğru koni*, $0 \le t \le t_0$ ve $|x - x_0| \le t_0 - t$ olan bütün $(x, t)$'lerin kümesidir. Merkezi $x_0$ ve yarıçapı $r$ olan açık yuvar için $B_r$ yazarız. $u$'nun, $t$ anındaki kesitteki enerjisi şudur:
$$ e(t) = \frac12 \int_{B_{t_0 - t}} \big( u_t^2 + |\nabla u|^2 \big) \, dx , \qquad 0 \le t \le t_0 . $$ {#eq:pne-cone-energy}

::: theorem thm:pne-cone (Enerjiyle sonlu hız) {lean="none: needs the divergence theorem on a truncated cone for the energy identity, which Mathlib does not have"}
$n \ge 1$ olsun, $\Omega \subseteq \mathbb{R}^n$, $\bar B_{t_0} \subset \Omega$ olan bir açık küme olsun ve $u$, $\Omega \times [0, t_0]$ üzerinde $C^2$ sınıfından olsun. Geriye doğru konide $u_{tt} = \Delta u$ geçerli olsun.

1. $e$ fonksiyonu artmaz. $0 < t < t_0$ için şu geçerlidir:
$$ e'(t) = -\frac12 \int_{\partial B_{t_0 - t}} \big( u_t^2 + |\nabla u|^2 - 2 u_t \, \partial_\nu u \big) \, dS \le 0 . $$ {#eq:pne-cone-rate}
2. $t = 0$'da $\bar B_{t_0}$ üzerinde $u = u_t = 0$ ise bütün konide $u = 0$'dır.
:::

::: proof
Plan: yuvar küçülür; bu, kenarındaki enerjiyi dışarıda bırakır ve kenardan içeri enerji akar, ama hiçbir zaman bundan fazlası değil.

*Madde 1.* $q = \frac12 (u_t^2 + |\nabla u|^2)$ olsun ve $0 < t < t_0$ ve $0 < r \le t_0$ için $\Phi(r, t) = \int_{B_r} q(x, t) \, dx$ olsun. Kutupsal koordinatlarla (@thm:cvar-polar) $\Phi(r, t)$, $s$'ye göre sürekli olan $\int_{\partial B_s} q \, dS$'nin $0 < s < r$ üzerinden integralidir. Demek ki $\partial_r \Phi = \int_{\partial B_r} q \, dS$'dir. @thm:mct-parameter-derivative gereğince $\partial_t \Phi = \int_{B_r} q_t \, dx$'tir. İkisi de $(r, t)$'ye göre süreklidir. Konide şu geçerlidir:
$$ q_t = u_t \, u_{tt} + \nabla u \cdot \nabla u_t = u_t \, \Delta u + \nabla u \cdot \nabla u_t = \operatorname{div} ( u_t \nabla u ) . $$ {#eq:pne-local-balance}
$e(t) = \Phi(t_0 - t, t)$ olduğundan, zincir kuralı ve yuvardaki diverjans teoremi şunu verir:
$$ e'(t) = -\int_{\partial B_{t_0 - t}} q \, dS + \int_{\partial B_{t_0 - t}} u_t \, \partial_\nu u \, dS , $$
ve bu, @eq:pne-cone-rate eşitliğidir. Oradaki integrallenen fonksiyon negatif değildir, çünkü şu geçerlidir:
$$ 2 |u_t \, \partial_\nu u| \le 2 |u_t| \, |\nabla u| \le u_t^2 + |\nabla u|^2 . $$ {#eq:pne-flux}
Demek ki $(0, t_0)$ üzerinde $e' \le 0$'dır. $u$'nun türevleri $t = 0$'a ve $t = t_0$'a kadar süreklidir, dolayısıyla $e$, $[0, t_0]$ üzerinde süreklidir ve orada artmaz.

*Madde 2.* Burada $t = 0$'da $B_{t_0}$ üzerinde $\nabla u = 0$ ve $u_t = 0$'dır, dolayısıyla $e(0) = 0$'dır. $0 \le e(t) \le e(0)$ olduğundan konide $u_t = 0$ elde ederiz. $(x, t)$ konideyse $0 \le s \le t$ için $(x, s)$ de konidedir. Buradan $u(x, t) = u(x, 0) + \int_0^t u_t(x, s) \, ds = 0$'dır.
:::

@fig:pne-cone bu dengeyi gösteriyor. $-u_t \nabla u$ vektörü enerjinin akışıdır. Büyüklüğü en çok $q$ yoğunluğudur, dolayısıyla enerji en çok $1$ hızıyla hareket eder. Yuvardan çıkan kaybolmaz: dışarıdadır. Şekildeki örnekte $e$ iki basamakta düşer, çünkü $g'^2$'nin, $x = 0$'ın her iki yanında birer tane olmak üzere, iki tümseği vardır. Bunlar kenarı birbiri ardından geçer ve $t = \frac12$'de enerjinin yarısı çıkmıştır.

::: figure fig:pne-cone {fig=n9-pne-cone width=0.95}
(a) $n = 1$ için, tepesi $(0, 1)$ olan geriye doğru koni. Kesitler $1$ hızıyla küçülür ve enerji kenardan çıkabilir ama giremez. (b) $g(x) = e^{-10x^2}$ ile $u = \frac12 (g(x + t) + g(x - t))$ için kesitlerdeki $e(t)$ enerjisi, $e(0)$'a bölünmüş. Karşılaştırma için, değişmeyen $(-1, 1)$ aralığındaki enerji, aynı ölçekte.
:::

::: definition def:pne-finite-speed (Sonlu yayılma hızı) {lean="none: an informal name for the property that waves move with at most a speed, not a definition to state"}
Şu özelliği olan bir $c$ sayısı varsa bir evrim denkleminin **sonlu yayılma hızı** (finite speed of propagation) vardır. Bütün $x_0$ ve $t_0 > 0$ için, $|x - x_0| \le c \, t_0$ yuvarında verileri aynı olan iki çözümün $(x_0, t_0)$'daki değeri aynıdır.
:::

$u_{tt} = \Delta u$'nun iki $C^2$ çözümünün farkı teoremin 2. maddesini sağlar, dolayısıyla dalga denkleminin hızı, birimlerimizde $c = 1$ ile, sonludur (@fig:pne-influence). Isı denklemi için, sınırlı çözümler arasında bile, böyle bir $c$ yoktur (@def:pht-infinite-speed). Yuvarda farklı olan veriler için 1. madde iki çözümü karşılaştırır: farkın $B_{t_0 - t}$'deki enerjisi en çok, başlangıçta $B_{t_0}$'daki enerjisidir.

::: figure fig:pne-influence {fig=n9-pne-influence width=0.95}
$u_{tt} = u_{xx}$'in durgun hâlden başlayan iki çözümü, $t = 0$, $0.4$ ve $0.8$ anlarında. Birincisi $g(x) = e^{-8x^2}$ ile, ikincisi $g(x) + 0.7 \, \beta(x)$ ile başlar. Burada $1 < x < 2$ için $\beta(x) = \big( 1 - 4 (x - \frac32)^2 \big)^3$, başka yerlerde $\beta = 0$'dır. Veriler $|x| \le 1$ için, çözümler ise $|x| \le 1 - t$ için, yani gölgeli parçada, uyuşur.
:::

::: corollary cor:pne-support (Desteği kompakt olan dalgalar) {lean="none: needs the energy inequality on cones for the wave equation, which Mathlib does not have"}
$u$, $\mathbb{R}^n \times [0, T]$ üzerinde $u_{tt} = \Delta u$'nun bir $C^2$ çözümü olsun ve $t = 0$'da $|x| > R$ için $u = u_t = 0$ olsun. O zaman $|x| > R + t$ için $u(x, t) = 0$'dır ve $\mathbb{R}^n$ üzerindeki $E(t)$ enerjisi sonlu ve sabittir.
:::

::: proof
$|x| > R + t$ ise, merkezi $x$ ve yarıçapı $t$ olan kapalı yuvar $|y| \le R$ olan hiçbir nokta içermez. Demek ki teoremin 2. maddesi $u(x, t) = 0$ verir. $U$, $|x| < R + T + 1$ yuvarı olsun. $\partial U$'nun yakınında bütün $t$'ler için $u = 0$'dır, dolayısıyla @eq:pne-wave-energy $E' = 0$ verir.
:::

## Üç boyutta Cauchy problemi

::: corollary cor:pne-wave-r3 ($\mathbb{R}^3$'te dalga denklemi için Cauchy problemi) {lean="none: needs Kirchhoff's formula and the energy inequality on cones, which Mathlib does not have"}
$T > 0$ olsun. $X$, $g \in C^3(\mathbb{R}^3)$, $h \in C^2(\mathbb{R}^3)$ ve $g$, $\nabla g$, $h$ sınırlı olan bütün $(g, h)$ çiftlerinin, şu uzaklıkla birlikte, kümesi olsun:
$$ \sup |g - \tilde g| + \sup |\nabla g - \nabla\tilde g| + \sup |h - \tilde h| . $$ {#eq:pne-distance}
$Y$, $\mathbb{R}^3 \times [0, T]$ üzerinde $C^2$ sınıfından sınırlı fonksiyonların, $\sup |u - \tilde u|$ uzaklığıyla birlikte, kümesi olsun. O zaman $u_{tt} = \Delta u$, $u(\cdot, 0) = g$, $u_t(\cdot, 0) = h$ problemi @def:pcl-well-posed anlamında iyi konulmuştur. Çözümü Kirchhoff formülüdür ve iki çözümün $Y$'deki uzaklığı, verilerinin uzaklığının en çok $\max(1, T)$ katıdır.
:::

::: proof
*Varlık.* @thm:pwv-kirchhoff gereğince @eq:pwv-kirchhoff formülü $C^2$ sınıfından bir çözüm verir. @eq:pwv-kirchhoff-bound gereğince sınırlıdır: $|u(x, t)| \le \sup |g| + t \sup |\nabla g| + t \sup |h|$.

*Teklik.* İki çözümün farkının verileri $0$'dır. $0 < t_0 \le T$ için @thm:pne-cone teoreminin 2. maddesi, her $x_0$ için, farkın $(x_0, t_0)$'da $0$ olduğunu verir.

*Verilere bağımlılık.* Denklem doğrusaldır. Demek ki $u - \tilde u$, $(g - \tilde g, h - \tilde h)$ için çözümdür ve sınır, $t \le T$ ile, ona uygulanır.
:::

Bu, yuvardan ve ısı için Cauchy probleminden sonra, bu kitabın dönüm noktasının üçüncü parçasıdır. Buradaki teklik, sonsuzda $u$ için bir sınır gerektirmez. Isı için böyle bir sınır gereklidir (@thm:pht-tychonoff). Farkı yaratan konidir: çok uzakta olanın buraya varacak zamanı yoktur.

::: check chk:pne-cone
1. $\mathbb{R}^2$'de $u_{tt} = 4 \Delta u$ olsun. Çözümlerin $((0, 0), 3)$'te uyuşması için iki veri takımı hangi küme üzerinde uyuşmalıdır?
2. $n = 1$ olsun. @eq:pne-cone-rate içinde bütün $t$'ler için $e' = 0$'ın yalnızca $u$ konide sabitse geçerli olduğunu gösterin.
3. $\mathbb{R}^n$'deki bir $C^2$ dalgası için $h = 0$ ve $|x| \le 2$ için $g = 5$'tir. $t \le 2$ için $u(0, t)$ nedir?
:::
