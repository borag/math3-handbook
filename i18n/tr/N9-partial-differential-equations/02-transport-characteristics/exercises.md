---
title: "Alıştırmalar"
source: content/N9-partial-differential-equations/02-transport-characteristics/exercises.md
source_hash: "ba56c02d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pfo-gauss-shift {level=1}
$u(x, 0) = e^{-x^2}$ ile $u_t + 3u_x = 0$'ı çözün. $t = 2$ anında maksimum nerededir ve ne kadar büyüktür?
:::

::: exercise exr:pfo-growth-line {level=1}
Düzlemde $u(x, 0) = x$ ile $u_x + 2u_y = u$'yu çözün. Çözümünüzü denklemde kontrol edin.
:::

::: exercise exr:pfo-linear-field {level=1}
$u_t + xu_x = 0$'ın karakteristik eğrilerini bulun ve onları $(x, t)$ düzleminde kabaca çizin. Denklemi $u(x, 0) = g(x)$, $g \in C^1(\mathbb{R})$ ile çözün. Sabit $x$ için $\lim_{t \to \infty} u(x, t)$ nedir?
:::

::: exercise exr:pfo-tanh {level=1}
$u(x, 0) = -\tanh x$ ile $u_t + uu_x = 0$ olsun. Kırılma zamanını ve çözümün kırıldığı yeri bulun.
:::

::: exercise exr:pfo-hyperbolas {level=2}
$u(x, x) = x^2$ ile $xu_x - yu_y = 0$'ı ele alın.

1. Karakteristikleri bulun ve problemi $x > 0$, $y > 0$ açık çeyrek düzleminde çözün. Orada başka çözüm olmadığını gösterin.
2. $u = xy$ ve $u = xy + \min(xy, 0)^2$'nin bütün düzlemde iki $C^1$ çözüm olduğunu gösterin. Bu neden 1. maddeyle çelişmez?
:::

::: exercise exr:pfo-source {level=2}
@prop:pfo-source ispatını tamamlayın: @eq:pfo-source-solution fonksiyonunun $\mathbb{R}^n \times [0, \infty)$ üzerinde $C^1$ sınıfından olduğunu ve @eq:pfo-source denklemini sağladığını gösterin.
:::

::: exercise exr:pfo-quasilinear-line {level=2}
$u(x, x) = \frac x2$ ile $uu_x + u_y = 1$'i çözün. Veriler $y = x$ doğrusunun hangi noktasında karakteristiktir? Formülünüzün $y < c$ için bir çözüm verdiği en büyük $c$'yi bulun.
:::

::: exercise exr:pfo-only-zero {level=2}
$u$, $x^2 + y^2 \le 1$ kapalı diski üzerinde $C^1$ sınıfından ve $xu_x + yu_y = -u$ olsun. $u = 0$ olduğunu gösterin. Merkezi çıkarılmış diskte denklemi hangi fonksiyonlar çözer?
:::

::: exercise exr:pfo-square-integral {level=2}
$b$, @thm:pfo-transport teoremindeki gibi ve $\operatorname{div} b = 0$ olsun; $u$ da kompakt destekli bir $g \in C^1(\mathbb{R}^n)$ için çözüm olsun. $\int_{\mathbb{R}^n} u(x, t)^2 \, dx$'in $t$'ye bağlı olmadığını gösterin. İspatınız hangi sürekli $h$ fonksiyonları için $\int h(u) \, dx$'e de uygulanır?
:::

::: exercise exr:pfo-characteristic-data {level=3}
$a \ne 0$ olmak üzere $a \in \mathbb{R}^2$, $c \in \mathbb{R}$ ve $L = \{x_0 + sa : s \in \mathbb{R}\}$ olsun. Bir $C^1$ $g(s)$ fonksiyonu verilsin. $\mathbb{R}^2$ üzerinde $a \cdot \nabla u + cu = 0$'ın, bütün $s$'ler için $u(x_0 + sa) = g(s)$ olan $C^1$ çözümlerini ele alın. $g' + cg = 0$ ise sonsuz sayıda çözüm olduğunu, aksi hâlde hiç çözüm olmadığını gösterin.
:::

::: exercise exr:pfo-cube-root {level=3}
$g \in C^3(\mathbb{R})$ sınırlı olmak üzere $u_t + uu_x = 0$ olsun ve $T = -1/\min g'$ sonlu ve pozitif olsun. $g'(\xi) = -\frac1T$'nin yalnızca yalıtılmış noktalarda sağlandığını, $\xi_0$'ın bunlardan biri olduğunu ve $g'''(\xi_0) > 0$ olduğunu varsayın. $x^* = \xi_0 + Tg(\xi_0)$ olsun.

1. $\Phi_T'(\xi_0) = \Phi_T''(\xi_0) = 0$ ve $\Phi_T'''(\xi_0) = Tg'''(\xi_0)$ olduğunu ve $\Phi_T$'nin $\mathbb{R}$'nin bir birebir örten dönüşümü olduğunu gösterin. Demek ki $u(x, T) = g(\Phi_T^{-1}(x))$ tanımlıdır.
2. $x \to x^*$ iken şunu gösterin:
$$ u(x, T) - g(\xi_0) = -\frac1T \Big( \frac{6 (x - x^*)}{T g'''(\xi_0)} \Big)^{1/3} (1 + o(1)) . $$
3. Bunu $g(x) = \frac{1}{1 + x^2}$ için hesaplayın ve $g(x) = \sin x$'in $x = \pi$ yakınındaki profilini aynı yolla hesaplayın.
:::

::: exercise exr:pfo-two-transports {level=3}
$c > 0$ olsun ve $u \in C^2(\mathbb{R} \times [0, \infty))$, $g \in C^2(\mathbb{R})$ ve $h \in C^1(\mathbb{R})$ olmak üzere, $u(x, 0) = g(x)$ ve $u_t(x, 0) = h(x)$ ile $u_{tt} = c^2 u_{xx}$'i sağlasın.

1. $v = u_t + cu_x$'in bir taşıma denklemini sağladığını gösterin ve $v$'yi bulun.
2. $u_t + cu_x = v$'yi @prop:pfo-source ile çözün ve şunu gösterin:
$$ u(x, t) = \frac{g(x + ct) + g(x - ct)}{2} + \frac{1}{2c} \int_{x - ct}^{x + ct} h(y) \, dy . $$
:::

::: exercise exr:pfo-population {level=3}
@prop:pfo-population önermesinin 3. ve 4. maddelerini ispatlayın. 4. madde için $v = u - c_1 e^{r_0 t}w_0(a)$ olsun, $D(t) = v(0, t)$'nin $D(t) \ge \int_0^t \beta(a) S(a) D(t - a) \, da$'yı sağladığını gösterin ve $\max(-D, 0)$ için bir sınır bulun.
:::

::: exercise exr:pfo-spread {level=3}
$0 < \lambda < 1$ olsun ve $U_j^k$, $j \le 0$ için $U_j^0 = 1$, $j > 0$ için $U_j^0 = 0$ değerlerinden rüzgâr yönlü şemayla hesaplansın. $w_m = \binom km \lambda^m (1 - \lambda)^{k-m}$, $N = k\lambda$ bir tam sayı ve $\sigma^2 = k\lambda(1 - \lambda)$ olsun.

1. $U_j^k = \sum_{m \ge j} w_m$ olduğunu ve $s \in \mathbb{R}$ için $\sum_m w_m e^{(m - N)s} = \big( \lambda e^{(1 - \lambda)s} + (1 - \lambda)e^{-\lambda s} \big)^k$ olduğunu gösterin. $\sum_m (m - N)^2 w_m = \sigma^2$ ve $\sum_m (m - N)^4 w_m \le 3\sigma^4 + \sigma^2$ sonucuna varın.
2. Kesin değerler $j \le N$ için $u_j = 1$ ve $j > N$ için $u_j = 0$ olsun. $h \sum_j |U_j^k - u_j| = h \sum_m |m - N| w_m$ olduğunu gösterin.
3. Bu hatanın en çok $\sqrt{(1 - \lambda)bt_k h}$, $\sigma \ge 1$ ise en az bu sayının yarısı olduğunu gösterin.
:::

::: exercise exr:pfo-lagrange1779 {level=4 source=lagrange1779}
Lagrange, $P, Q, R$, $(x, y, u)$'nun $(P, Q) \ne (0, 0)$ olan $C^1$ sınıfından fonksiyonları olmak üzere, $Pu_x + Qu_y = R$ denklemini iki integral aracılığıyla çözdü. Bunlar, $(x, y, z)$'nin $C^1$ sınıfından ve aşağıdakileri sağlayan $\varphi, \psi$ fonksiyonlarıdır:
$$ P\varphi_x + Q\varphi_y + R\varphi_z = 0 , \qquad P\psi_x + Q\psi_y + R\psi_z = 0 . $$

1. $G \in C^1(\mathbb{R}^2)$ ve $W(x, y, z) = G(\varphi, \psi)$ olsun. $u$, $W(x, y, u(x, y)) = 0$ olan ve bu noktalarda $W_z \ne 0$ olan bir $C^1$ fonksiyonu olsun. $u$'nun denklemi çözdüğünü gösterin.
2. $u$ bir $C^1$ çözüm olsun. $(x, y)$'nin $\varphi(x, y, u(x, y))$ ve $\psi(x, y, u(x, y))$ fonksiyonlarının Jacobi determinantının $0$ olduğunu gösterin. Demek ki hiçbiri ötekinden bağımsız olarak değişmez.
3. $x > 0$ için $xu_x + yu_y = 2xy$'yi $\varphi = \frac yx$ ve $\psi = z - xy$ integralleriyle çözün. Oradaki bütün $C^1$ çözümleri bulduğunuzu gösterin.
:::

::: exercise exr:pfo-courant1928 {level=4 source=courant1928}
$b > 0$ ile $u_t + bu_x = 0$'ı ve şu biçimdeki şemaları ele alın:
$$ U_j^{k+1} = \alpha U_{j-1}^k + \beta U_j^k + \gamma U_{j+1}^k , \qquad U_j^0 = g(jh) , $$
burada $\alpha, \beta, \gamma$ yalnızca $\lambda = \frac{b\tau}{h}$'ye bağlıdır ve $h \to 0$ iken $\lambda$ sabittir.

1. $\lambda > 1$ olsun. Böyle her şema ve her $t > 0$ için, kompakt destekli öyle bir $g \in C^\infty(\mathbb{R})$ ve öyle bir $h_i \to 0$ dizisi bulun ki $(0, t)$'de hesaplanan değerler $u(0, t)$'ye yakınsamasın.
2. $0 < \lambda \le 1$ olsun. Merkezi şema için, $k$'ye ve verilere bağlı olmayan bir $C$ sayısıyla $\sup_j |U_j^k| \le C \sup_j |U_j^0|$ sınırının bulunmadığını gösterin. Demek ki $\lambda \le 1$ koşulu kararlılık vermez.
3. $0 < \lambda \le 1$ olsun ve $g$ sınırlı ve düzgün sürekli olsun. Rüzgâr yönlü şemanın düzgün yakınsadığını gösterin: $h \to 0$ iken, $t_k \le t_{\max}$ için düzgün olarak, $\sup_j |U_j^k - u(jh, t_k)| \to 0$.
:::

::: exercise exr:pfo-order {level=2 compute=true}
Rüzgâr yönlü şemayı, $b = 1$ ile, hareket eden profili içeren bir aralık üzerinde programlayın. $\lambda = 0.8$ ve $\lambda = 0.5$ ile $h = \frac{1}{20}, \frac{1}{40}, \dots, \frac{1}{320}$ için, $t = 1$'de $g(x) = e^{-4x^2}$ için en büyük hatayı hesaplayın. $x \le 0$ için $g = 1$, $x > 0$ için $g = 0$ olan basamak için $h \sum_j |U_j - u_j|$'yi de hesaplayın. $h$ yarıya indirildiğinde her hata hangi çarpanla küçülür? @thm:pfo-upwind ve @exr:pfo-spread ile karşılaştırın.
:::

::: exercise exr:pfo-lean {level=2 lean=true}
Mathlib ile Lean'de ifade edip ispatlayın: $g \colon \mathbb{R} \to \mathbb{R}$ türevlenebilirse ve $u(x, t) = g(x - bt)$ ise, her noktada $u_t + bu_x = 0$ olur.
:::

## Konuşalım

- Bir sınıf arkadaşınıza, $b > 0$ için $g(x - bt)$'nin neden sağa ilerlediğini, $g$ için bir formül kullanmadan öğretin. Sonra arkadaşınız size, her değer sabit kaldığı hâlde $u_t + uu_x = 0$'ın çözümünün neden biçim değiştirdiğini açıklasın.
- Bir trafik haberi, her araba ileri giderken bir trafik sıkışıklığının ucunun geriye doğru hareket ettiğini söylüyor. Bu bölümün denklemlerinden hangisi bunu betimleyebilir? $a(u)$'nun işareti ne olmalıdır?
- Merkezi fark bölümü $u_x$'e tek yanlı olandan daha iyi yaklaşır, ama ondan kurulan şema başarısız olur. Bir mühendise, doğruluğun yanında başka neyin gerektiğini nasıl açıklardınız?
- Proje: uzun bir yolda, yoğunluğu $\rho$ ve hızı $v(\rho) = 1 - \rho$ olan arabalar için denge yasasını yazın. Yoğun bir bölgeye doğru yükselen pürüzsüz bir başlangıç yoğunluğu seçin. Kırılma zamanını @thm:pfo-breaking ile öngörün, karakteristikleri çizin ve yanını $a(\rho)$ hızının işaretine göre seçen bir rüzgâr yönlü şemayla yapılan bir hesapla karşılaştırın.
