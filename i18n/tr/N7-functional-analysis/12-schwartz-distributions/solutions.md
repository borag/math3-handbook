---
title: "Çözümler"
source: content/N7-functional-analysis/12-schwartz-distributions/solutions.md
source_hash: "46866ac7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lcvx-examples
1. $f(x) = \frac12 |x|$ ile $g(x) = 2 f(x - 1)$'dir. $x = y + 1$ değişken değişikliği ve $\varphi(\cdot + 1)$ için @eq:lcvx-corner, $\int g \, \varphi'' \, dx = 2 \int f(y) \, \varphi''(y + 1) \, dy = 2 \varphi(1)$ verir.
2. Hayır. Bir yarı normdur, ama her sabit fonksiyon için ve $[-1, 1]$ üzerinde sıfır olan her $C^1$ fonksiyonu için $0$'dır.
3. $g' = 2 x$ ve $g'' = 2$'dir. Demek ki $q_0(g) = 1$, $q_1(g) = \max(1, 2) = 2$ ve $q_2(g) = \max(1, 2, 2) = 2$ olur.
:::

::: answer chk:lcvx-seminorms
1. Evet: $|(x_1 + y_1) - (x_2 + y_2)| \le |x_1 - x_2| + |y_1 - y_2|$ ve $p(c x) = |c| \, p(x)$'tir. Bir norm değildir, çünkü $p(1, 1) = 0$'dır. $p < 1$ kümesi, $x_2 = x_1 - 1$ ve $x_2 = x_1 + 1$ doğruları arasında, köşegenin çevresindeki açık şerittir. Dışbükeydir ama sınırlı değildir.
2. $T$ doğrusaldır ve $p_k(T g) = \sup_{|x| \le k} |g(2 x)| = \sup_{|y| \le 2 k} |g(y)| = p_{2 k}(g)$ olur. Demek ki @eq:lcvx-bound, $C = 1$ ve yalnız $p_{2 k}$ yarı normuyla geçerlidir ve @prop:lcvx-continuity gereğince $T$ süreklidir.
3. Evet. $\big| \int_0^5 g \, dx \big| \le 5 \sup_{0 \le x \le 5} |g(x)| \le 5 \, p_5(g)$'dir, dolayısıyla $p_5$ yarı normuyla $C = 5$ olur.
:::

::: answer chk:lcvx-frechet
1. $x = (1, 1, \ldots)$ için $d(0, x) = \sum_{k \ge 1} 2^{-k} = 1$'dir. $x = (0, 5, 0, \ldots)$ için yalnızca $k = 2$ katkı verir ve $d(0, x) = 2^{-2} \min(1, 5) = \frac14$ olur.
2. Hayır. $p_1$ yarı normu süreklidir, dolayısıyla yakınsak bir alt dizinin birinci koordinatları yakınsak olurdu, ama bunlar $j$'dir ve $j \to \infty$ olur. Yine de her $j$ için $d(0, x_j) = \frac12$'dir, dolayısıyla dizi metriğe göre sınırlıdır. Bu türden her $d$ en çok $1$'dir, dolayısıyla $d$'ye göre bir sınır az şey söyler.
3. Evet. Her $k$ için $p_k(g_j) = \sup_{|x| \le k} |x|/j = k/j \to 0$, dolayısıyla $g_j \to 0$ olur; oysa yakınsama $\mathbb{R}$ üzerinde düzgün değildir.
:::

::: answer chk:lcvx-test-functions
1. $P_1(s) = s^2 (1 - 0) = s^2$, dolayısıyla $h'(t) = t^{-2} e^{-1/t}$ olur. Sonra $P_2(s) = s^2 (s^2 - 2 s) = s^4 - 2 s^3$ olur.
2. İkisi de yakınsamaz. Bütün $\varphi_j$'lerin desteği $[-1, 1]$ içindedir ve bunlar düzgün olarak $0$'a yakınsar, dolayısıyla olanaklı tek limit $0$'dır ve o zaman her türev düzgün olarak $0$'a yakınsamalıdır. Birinci dizide $\varphi_j' = \psi' \sin(j x)/j + \psi \cos(j x)$'tir ve her $j$ için $\varphi_j'(0) = \psi(0) = 1/e$ olur. İkincisinde Leibniz kuralı $\varphi_j^{(5)}(0) = \sum_i \binom{5}{i} \psi^{(5 - i)}(0) \, j^{i - 5} \sin^{(i)}(0)$ verir. $i = 5$ terimi $\psi(0) = 1/e$'dir, $i = 1$ ve $i = 3$ terimleri $0$'a yakınsar. Demek ki $5$ mertebeli türevler $0$'a yakınsamaz.
3. $\varphi(x) = \psi(2 x - 1) + \psi(2 x - 5)$. Birinci terim ancak ve ancak $|2 x - 1| < 1$, yani $0 < x < 1$ ise, ikincisi ancak ve ancak $2 < x < 3$ ise pozitiftir.
:::

::: answer chk:lcvx-distributions
1. Birincisi doğrusal değildir: $2 \varphi$, $4 \varphi'(0)^2$ verir. İkincisi $\varphi(1) - \varphi(0) = \langle \delta_1 - \delta_0, \varphi \rangle$'dir. Doğrusaldır ve $|\cdot| \le 2 \, p_0(\varphi)$'dir, dolayısıyla bir distribüsyondur.
2. $[0, 1] \cup \{3\}$. Distribüsyon, açık $\mathbb{R} \setminus ([0, 1] \cup \{3\})$ kümesi üzerinde sıfırdır. $[0, 1]$'in bir noktasının ya da $3$'ün yakınında, $\varphi \ge 0$ olan, o noktada $\varphi > 0$ olan ve desteği küçük olan bir $\varphi$ test fonksiyonu için değer pozitiftir.
3. $0$. Çift bir $\varphi$ için $\varphi(x)/x$ fonksiyonu tek fonksiyondur, dolayısıyla @eq:lcvx-pv içindeki, $|x| \ge \varepsilon$ üzerindeki her integral $0$'dır.
:::

::: answer chk:lcvx-derivatives
1. $\langle \delta'', \varphi \rangle = \varphi''(0)$'dır. Sonra $\langle x \delta'', \varphi \rangle = (x \varphi)''(0) = \big( 2 \varphi'(x) + x \varphi''(x) \big) \big|_{x = 0} = 2 \varphi'(0) = - 2 \langle \delta', \varphi \rangle$ olur. Demek ki $x \delta'' = - 2 \delta'$'dür.
2. $|x| = 2 \cdot \frac12 |x|$'tir, dolayısıyla @prop:lcvx-heaviside gereğince $|x|'' = 2 \delta$ olur.
3. İkisi de $0$'a yakınsar. $\langle \cos(n x), \varphi \rangle = - \frac1n \int \sin(n x) \, \varphi'(x) \, dx$'in modülü en çok $\lVert \varphi' \rVert_1 / n$'dir. Sonra $n \cos(n x) = (\sin(n x))'$ olur ve $\varphi'$'ye uygulanan @prop:lcvx-limits gereğince $\langle n \cos(n x), \varphi \rangle = - \int \sin(n x) \, \varphi'(x) \, dx \to 0$ olur.
:::

::: answer chk:lcvx-fundamental
1. Hemen her yerde $\frac12 \operatorname{sign} x = H - \frac12$'dir, dolayısıyla @prop:lcvx-heaviside gereğince türevi $H' = \delta$'dır. Sonra $(c H + d)' = c \, \delta$ olur. Demek ki $c H + d$, her $d$ için, ancak ve ancak $c = 1$ ise bir temel çözümdür.
2. $r^2 = x^2 + y^2$ ile $\partial_x \log r = x/r^2$ ve $\partial_x^2 \log r = (r^2 - 2 x^2)/r^4 = (y^2 - x^2)/r^4$ olur. Aynı biçimde $\partial_y^2 \log r = (x^2 - y^2)/r^4$'tür. Toplam $0$'dır.
3. $(H * f)(x) = \langle H, f(x - \cdot) \rangle = \int_0^\infty f(x - y) \, dy = \int_{-\infty}^x f(t) \, dt$'dir. Analizin temel teoremi gereğince türevi $f(x)$'tir; @prop:lcvx-solve de $H' = \delta$ ile bunu öngörür.
:::

::: answer chk:lcvx-link-n5
1. $|e^z| = e^{\operatorname{Re} z}$'dir, dolayısıyla $p_n(e^z) = e^n$ olur ve bu değer $z = n$'de alınır. Sonra $p_n(z^k) = n^k$ olur.
2. $H(\mathbb{C})$'de değildir: $p_2(z^k) = 2^k$ sınırlı değildir. $H(D)$'de sınırlıdır: her $K_n$, $D$'nin kompakt bir alt kümesidir, dolayısıyla bir $r_n < 1$ için $K_n \subseteq \{ |z| \le r_n \}$ ve $p_n(z^k) \le r_n^k \le 1$ olur.
3. Evet, $H(D)$'de $z^k \to 0$ olur, çünkü her $n$ için $p_n(z^k) \le r_n^k \to 0$'dır.
:::

## Alıştırmalar

::: solution exr:lcvx-seminorm-examples
1. Bir yarı normdur: iki doğrusal fonksiyonelin modüllerinin toplamıdır. Norm değildir: $f(x) = x^2$, $0$ verir.
2. Bir yarı normdur, norm değildir: sabit fonksiyonlar için $0$'dır.
3. Yarı norm değildir: $|2 f(0)|^2 = 4 |f(0)|^2$'dir, dolayısıyla $f(0) \ne 0$ iken $p(2 f) \ne 2 p(f)$ olur.
4. Bir doğrusal fonksiyonelin modülü olduğundan bir yarı normdur. Norm değildir: $f(x) = x - \frac12$, $0$ verir.

Demek ki üçü yarı normdur ve hiçbiri norm değildir.
:::

::: solution exr:lcvx-jump
$\{ g' \}$ fonksiyonu her sınırlı aralıkta sınırlıdır, dolayısıyla yerel integrallenebilirdir. $\varphi$ bir test fonksiyonu olsun. Her $[a_i, a_{i+1}]$ aralığında, $g$'nin $C^1$ genişlemesi için kısmi integrasyon şunu verir:
$$ - \int_{a_i}^{a_{i+1}} g \, \varphi' \, dx = g(a_i +) \, \varphi(a_i) - g(a_{i+1} -) \, \varphi(a_{i+1}) + \int_{a_i}^{a_{i+1}} \{ g' \} \, \varphi \, dx , $$
burada $\varphi$'nin desteği kompakt olduğundan $\pm \infty$'daki sınır terimleri $0$'dır. $i = 0, \dots, k$ üzerinden toplam şudur:
$$ \langle g', \varphi \rangle = - \int g \, \varphi' \, dx = \int \{ g' \} \, \varphi \, dx + \sum_{i = 1}^k \big( g(a_i +) - g(a_i -) \big) \, \varphi(a_i) . $$
$g(x) = (x + 1) \mathbf{1}_{[0, 1]}(x)$ için noktalar $0$ ve $1$, sıçramalar $1 - 0 = 1$ ve $0 - 2 = -2$'dir ve $\{ g' \} = \mathbf{1}_{(0, 1)}$ olur. Demek ki $g' = \mathbf{1}_{(0, 1)} + \delta_0 - 2 \delta_1$'dir.
:::

::: solution exr:lcvx-max
$\max(x, 0)$ süreklidir ve $x \ne 0$ için noktasal türevi $H$'dir. Sıçrama olmadığından @exr:lcvx-jump gereğince türevi $H$'dir. O zaman ikinci türev @prop:lcvx-heaviside gereğince $H' = \delta$, üçüncü türev $\delta'$'dür.
:::

::: solution exr:lcvx-delta-support
1. $\operatorname{supp} \delta_a = \{a\}$'dır. $\operatorname{supp} \varphi$, $a$'yı içermiyorsa $\langle \delta_a, \varphi \rangle = 0$ olur. $a$'nın her komşuluğunda, $a$ merkezli küçük yarıçaplı tümsek $\varphi(a) > 0$ verir. Sonra $\operatorname{supp} \delta' = \{0\}$'dır. Aynı nedenle $0$'ın dışında sıfırdır ve $0$'ın yakınında $\chi = 1$ olan küçük destekli bir kesme fonksiyonuyla $\varphi(x) = x \chi(x)$, $\langle \delta', \varphi \rangle = - \varphi'(0) = -1$ verir. Son olarak $\operatorname{supp} H = [0, \infty)$'dur. $H$, $(-\infty, 0)$ üzerinde sıfırdır ve $(0, \infty)$ ile kesişen her açık küme üzerinde, desteği hem o kümenin hem $(0, \infty)$'un içinde olan, $0$ olmayan bir $\varphi \ge 0$ test fonksiyonu $\int H \varphi > 0$ verir.
2. $\langle x \delta', \varphi \rangle = \langle \delta', x \varphi \rangle = - (x \varphi)'(0) = - \varphi(0)$'dır, dolayısıyla $x \delta' = - \delta$ olur. $a(x) = x$ fonksiyonu $\operatorname{supp} \delta' = \{0\}$ üzerinde sıfırdır, ama $a \delta' \ne 0$'dır.
:::

::: solution exr:lcvx-pv-derivative
@eq:lcvx-derivative ve @eq:lcvx-pv gereğince $\langle (\operatorname{pv} \frac1x)', \varphi \rangle = - \lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \varphi'(x)/x \, dx$'tir. $[\varepsilon, \infty)$ ve $(-\infty, -\varepsilon]$ üzerinde kısmi integrasyon şunu verir:
$$ \int_{|x| \ge \varepsilon} \frac{\varphi'(x)}{x} \, dx = \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x^2} \, dx - \frac{\varphi(\varepsilon) + \varphi(-\varepsilon)}{\varepsilon} . $$
Taylor formülü gereğince $|\varphi(\varepsilon) + \varphi(-\varepsilon) - 2 \varphi(0)| \le \varepsilon^2 \sup |\varphi''|$'dür. Demek ki limitte $\varphi(\varepsilon) + \varphi(-\varepsilon)$ yerine $2 \varphi(0)$ konabilir ve bu, birinci formülü verir.

İkincisi için $\int_{|x| \ge \varepsilon} \varphi/x^2 \, dx = \int_\varepsilon^\infty (\varphi(x) + \varphi(-x))/x^2 \, dx$ ve $2 \varphi(0)/\varepsilon = \int_\varepsilon^\infty 2 \varphi(0)/x^2 \, dx$'tir. Demek ki limitin içindeki ifade $\int_\varepsilon^\infty (\varphi(x) + \varphi(-x) - 2 \varphi(0))/x^2 \, dx$'tir. İntegrand $0$'ın yakınında $\sup |\varphi''|$ ile, büyük $x$ için $4 \sup |\varphi| / x^2$ ile sınırlıdır. Demek ki $(0, \infty)$ üzerinde integrallenebilirdir ve limit, $(0, \infty)$ üzerindeki integraldir.
:::

::: solution exr:lcvx-x-pv
$\langle x \operatorname{pv} \frac1x, \varphi \rangle = \langle \operatorname{pv} \frac1x, x \varphi \rangle = \lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \varphi(x) \, dx = \int \varphi \, dx$'tir. Demek ki $x \operatorname{pv} \frac1x$, $1$ sabit fonksiyonudur. Sonra $\langle x \delta, \varphi \rangle = (x \varphi)(0) = 0$, dolayısıyla $x \delta = 0$ ve $x (\operatorname{pv} \frac1x + c \, \delta) = 1$ olur.
:::

::: solution exr:lcvx-delta-prime-order
$|\langle \delta', \varphi \rangle| = |\varphi'(0)| \le p_1(\varphi)$ olduğundan mertebe en çok $1$'dir. Mertebenin $0$ olduğunu varsayın. O zaman $K = [-1, 1]$ için, $\varphi \in \mathcal{D}_K$ iken $|\varphi'(0)| \le C \, p_0(\varphi)$ olan bir $C$ vardır. Desteği $K$ içinde olan ve $0$'ın yakınında $\chi = 1$ olan bir $\chi$ kesme fonksiyonu alın ve $\lambda \ge 1$ için $\varphi_\lambda(x) = \chi(x) \sin(\lambda x)/\lambda$ olsun. O zaman $p_0(\varphi_\lambda) \le \sup |\chi| / \lambda$, oysa $\varphi_\lambda'(0) = \chi(0) = 1$ olur. Demek ki her $\lambda$ için $1 \le C \sup |\chi| / \lambda$ olur; bu yanlıştır.
:::

::: solution exr:lcvx-approx-identity
1. $x = \varepsilon y$ değişken değişikliği $\langle g_\varepsilon, \varphi \rangle = \int g(y) \, \varphi(\varepsilon y) \, dy$ verir. $\varepsilon \to 0$ iken her $y$ için $\varphi(\varepsilon y) \to \varphi(0)$ olur ve $|g(y) \varphi(\varepsilon y)| \le \sup |\varphi| \, |g(y)|$'dir. Baskın yakınsaklık gereğince eşleşme $\varphi(0) \int g = \varphi(0)$'a yakınsar. @fig:lcvx-delta içindeki Gauss fonksiyonları, $g(x) = e^{-x^2/2} / \sqrt{2 \pi}$, $\int g = 1$ ve $\varepsilon = s$ ile, $g_s$'lerdir. Demek ki $s \to 0$ iken $\delta$'ya yakınsarlar.
2. $M = \sup |\varphi''|$ olsun. Taylor formülü, $|r(x)| \le M x^2 / 2$ olmak üzere $\varphi(x) = \varphi(0) + x \varphi'(0) + r(x)$ verir. Buradan şu çıkar:
$$ \int_{-1/n}^0 \varphi \, dx - \int_0^{1/n} \varphi \, dx = - \frac{\varphi'(0)}{n^2} + R_n , \qquad |R_n| \le \frac{M}{3 n^3} . $$
$n^2$ çarpanından sonra eşleşme $- \varphi'(0) = \langle \delta', \varphi \rangle$'ye yakınsar.
:::

::: solution exr:lcvx-smooth-no-norm
Bir $\lVert \cdot \rVert$ normunun topolojiyi verdiğini varsayın. Özdeşlik dönüşümü iki yönde de süreklidir ve $q_0 \le q_1 \le \cdots$'dir. @prop:lcvx-continuity gereğince $\lVert g \rVert \le C q_k(g)$ olan $k$ ve $C$, sonra da $q_{k+1}(g) \le C' \lVert g \rVert$ olan bir $C'$ vardır. Demek ki $q_{k+1} \le C C' q_k$ olur. $j \ge 2$ ile $g_j(x) = \sin(j x)$ için $q_k(g_j) \le j^k$'dir ve $|\sin|$ ile $|\cos|$, $[0, j]$ üzerinde $1$ değerini aldığından $q_{k+1}(g_j) \ge \sup_{0 \le x \le 1} |g_j^{(k+1)}(x)| = j^{k+1}$ olur. Demek ki her $j$ için $j^{k+1} \le C C' j^k$ olur; bu yanlıştır.
:::

::: solution exr:lcvx-constant
$\int \theta = 1$ olan bir $\theta \in C_c^\infty(\mathbb{R})$'yi sabitleyin. Bir $\varphi$ test fonksiyonu için $\eta = \varphi - (\int \varphi) \theta$ olsun; o zaman $\int \eta = 0$ olur. $\chi(x) = \int_{-\infty}^x \eta(t) \, dt$ olsun. O zaman $\chi$ pürüzsüzdür ve $\chi' = \eta$'dır. $\varphi$ ve $\theta$, $[-R, R]$'nin dışında sıfırsa, $x < -R$ için $\chi(x) = 0$ ve $x > R$ için $\chi(x) = \int \eta = 0$ olur. Demek ki $\chi$ bir test fonksiyonudur ve şu geçerlidir:
$$ \langle u, \eta \rangle = \langle u, \chi' \rangle = - \langle u', \chi \rangle = 0 . $$
Buradan $\langle u, \varphi \rangle = \langle u, \theta \rangle \int \varphi \, dx$ çıkar ve $u$, $c = \langle u, \theta \rangle$ sabit fonksiyonudur.
:::

::: solution exr:lcvx-smooth-complete
$q_k$'ler normdur, dolayısıyla aile ayırıcıdır ve @thm:lcvx-frechet-metric bir metrik verir. $(g_j)$ bir Cauchy dizisi olsun. @thm:lcvx-frechet-metric teoreminin 3. maddesi gereğince her $k$ için $q_k(g_i - g_j) \to 0$ olur. Demek ki her $m$ için $g_j^{(m)}$ türevleri $[0, 1]$ üzerinde bir düzgün Cauchy dizisi oluşturur ve sürekli bir $G_m$ fonksiyonuna düzgün yakınsar. Şu eşitlikte
$$ g_j^{(m)}(x) = g_j^{(m)}(0) + \int_0^x g_j^{(m+1)}(t) \, dt $$
$j \to \infty$ limiti $G_m(x) = G_m(0) + \int_0^x G_{m+1}(t) \, dt$ verir. Demek ki $G_m$, $C^1$'dir ve $G_m' = G_{m+1}$ olur. Tümevarımla $G_0 \in C^\infty[0, 1]$ ve $G_0^{(m)} = G_m$ olur. O zaman her $k$ için $q_k(g_j - G_0) \to 0$, dolayısıyla metrikte $g_j \to G_0$ olur.
:::

::: solution exr:lcvx-density-c1
$g \in C^1_0(\mathbb{R})$ olsun. Adım 1, bir kesme fonksiyonu. $0 \le \chi \le 1$ olan, $[-1, 1]$ üzerinde $\chi = 1$ olan ve desteği $[-2, 2]$ içinde kalan bir $\chi$ test fonksiyonu alın ve $g_R(x) = \chi(x/R) g(x)$ olsun. $g - g_R$ farkı $[-R, R]$ üzerinde sıfırdır ve şu geçerlidir:
$$ (g - g_R)' = (1 - \chi(x/R)) \, g' - \frac1R \chi'(x/R) \, g . $$
Demek ki $R \ge 1$ için $\sup |g - g_R| + \sup |(g - g_R)'| \le (2 + \sup |\chi'|) \big( \sup_{|x| \ge R} |g| + \sup_{|x| \ge R} |g'| \big)$ olur ve bu, $R \to \infty$ iken $0$'a yakınsar.

Adım 2, bir yumuşatıcı. $f = g_R$, kompakt destekli bir $C^1$ fonksiyonu olsun. @thm:lcvx-mollifier-density teoreminin 1. maddesi gereğince $f * \rho_\varepsilon$ pürüzsüz ve kompakt desteklidir. Bir kısmi integrasyon $(f * \rho_\varepsilon)' = f * \rho_\varepsilon' = f' * \rho_\varepsilon$ verir. Kompakt destekli sürekli $f$ ve $f'$ fonksiyonları için 2. madde gereğince düzgün olarak $f * \rho_\varepsilon \to f$ ve $f' * \rho_\varepsilon \to f'$ olur. Demek ki normda $f * \rho_\varepsilon \to g_R$ olur ve iki adım yoğunluğu verir.
:::

::: solution exr:lcvx-heat
$t > 0$ için $K_t(x) = (4 \pi t)^{-1/2} e^{-x^2/(4 t)}$ olsun. O zaman $E \ge 0$ ve $\int K_t \, dx = 1$'dir, dolayısıyla $E$'nin $[0, T] \times \mathbb{R}$ üzerindeki integrali $T$'dir ve $E$ yerel integrallenebilirdir. Doğrudan bir hesap şunu verir:
$$ \partial_t K_t = \partial_x^2 K_t = \Big( \frac{x^2}{4 t^2} - \frac{1}{2 t} \Big) K_t . $$
$\varphi$, $\mathbb{R}^2$ üzerinde bir test fonksiyonu olsun. Baskın yakınsaklık gereğince şu geçerlidir:
$$ \langle (\partial_t - \partial_x^2) E, \varphi \rangle = - \int_0^\infty \!\! \int K_t \, (\partial_t \varphi + \partial_x^2 \varphi) \, dx \, dt = - \lim_{\varepsilon \to 0} \int_\varepsilon^\infty \!\! \int K_t \, (\partial_t \varphi + \partial_x^2 \varphi) \, dx \, dt . $$
$t \ge \varepsilon$ için, $x$'e göre iki kısmi integrasyon $\partial_x^2$'yi $K_t$'ye aktarır, $t$'ye göre bir kısmi integrasyon ise $t = \varepsilon$'da bir sınır terimi verir. $K_t$'nin sağladığı ısı denklemi gereğince iki katlı integraller birbirini götürür ve şu elde edilir:
$$ \langle (\partial_t - \partial_x^2) E, \varphi \rangle = \lim_{\varepsilon \to 0} \int K_\varepsilon(x) \, \varphi(\varepsilon, x) \, dx . $$
Burada $|\varphi(\varepsilon, x) - \varphi(0, x)| \le \varepsilon \sup |\partial_t \varphi|$'dir ve $s = \sqrt{\varepsilon}$ ve $g = K_1$ ile $K_\varepsilon = g_s$'dir, dolayısıyla @exr:lcvx-approx-identity, $\int K_\varepsilon(x) \, \varphi(0, x) \, dx \to \varphi(0, 0)$ verir. Buradan $(\partial_t - \partial_x^2) E = \delta$ çıkar.
:::

::: solution exr:lcvx-x-power
$j < k$ ise, Leibniz kuralıyla açılan $(x^k \varphi)^{(j)}$'nin her teriminde, $i \le j < k$ olmak üzere bir $x^{k - i}$ çarpanı vardır, dolayısıyla $\langle x^k \delta^{(j)}, \varphi \rangle = (-1)^j (x^k \varphi)^{(j)}(0) = 0$ olur. Demek ki $u = \sum_{j < k} c_j \delta^{(j)}$ için $x^k u = 0$ olur.

Tersine, $x^k u = 0$ olsun. $\operatorname{supp} \varphi$, $0$'ı içermiyorsa $\varphi / x^k$ bir test fonksiyonudur ve $\langle u, \varphi \rangle = \langle x^k u, \varphi / x^k \rangle = 0$ olur. Demek ki $\operatorname{supp} u \subseteq \{0\}$'dır ve @prop:lcvx-point-support gereğince $u = \sum_{j \le m} c_j \delta^{(j)}$ olur. $j \ge k$ için, $0$'da yalnızca $x^k$ üzerinde $k$ türev bulunan terim kalır ve şu geçerlidir:
$$ \langle x^k \delta^{(j)}, \varphi \rangle = (-1)^j \frac{j!}{(j - k)!} \varphi^{(j - k)}(0) , \qquad x^k \delta^{(j)} = (-1)^k \frac{j!}{(j - k)!} \delta^{(j - k)} . $$
Demek ki $0 = x^k u = \sum_{j = k}^m (-1)^k \frac{j!}{(j - k)!} c_j \delta^{(j - k)}$ olur. $\delta^{(i)}$'ler doğrusal bağımsızdır: $0$'ın yakınında $\chi = 1$ olan bir kesme fonksiyonuyla $\langle \delta^{(l)}, x^i \chi \rangle$, $l = i$ için $(-1)^i i!$, öteki durumlarda $0$'dır. Demek ki $j \ge k$ için $c_j = 0$ olur.
:::

::: solution exr:lcvx-schwartz1950
$I = (a, b)$ ve $K = [a, b]$ olsun; uzunluk $|I| = b - a$'dır. $C$ ve $m$, $K$ için @eq:lcvx-distribution-bound sınırının sabitleri olsun. Desteği $I$ içinde olan $\varphi$ için $\varphi^{(j)}(x) = \int_a^x \varphi^{(j+1)}$, dolayısıyla $\sup |\varphi^{(j)}| \le \lVert \varphi^{(j+1)} \rVert_1 \le |I| \sup |\varphi^{(j+1)}|$ olur. Tümevarımla $j \le m$ için $\sup |\varphi^{(j)}| \le |I|^{m - j} \lVert \varphi^{(m+1)} \rVert_1$ olur, dolayısıyla şu geçerlidir:
$$ |\langle u, \varphi \rangle| \le C' \lVert \varphi^{(m+1)} \rVert_1 , \qquad C' = C \max(1, |I|)^m . $$
$\varphi^{(m+1)} = 0$ ise $\varphi$ kompakt destekli bir polinomdur, dolayısıyla $\varphi = 0$ olur. Demek ki $\ell(\varphi^{(m+1)}) = \langle u, \varphi \rangle$, $L^1(I)$'nın bir alt uzayı üzerinde, $|\ell| \le C' \lVert \cdot \rVert_1$ olan iyi tanımlı bir doğrusal fonksiyoneldir. @thm:hahn-complex gereğince aynı sınırla $L^1(I)$'ya genişler. Gerçek $L^1(I)$ uzayı üzerinde, genişlemenin gerçek ve sanal kısımları sınırlı gerçek doğrusal fonksiyonellerdir. @thm:refl-l1-dual gereğince bunlar gerçek $g_1, g_2 \in L^\infty(I)$ ile verilir ve genişleme karmaşık doğrusal olduğundan $g = g_1 + i g_2$ onu karmaşık fonksiyonlar üzerinde de verir. Buradan şu çıkar:
$$ \langle u, \varphi \rangle = \int_I g \, \varphi^{(m+1)} \, dx . $$
$I$'nın dışında $g = 0$ ve $G_1(x) = \int_a^x g$ olsun; $G_1$ sürekli bir fonksiyondur. Kısmi integrasyon $\int g \, \varphi^{(m+1)} = - \int G_1 \varphi^{(m+2)}$ verir. $N = m + 2$ ve $G = (-1)^{m+1} G_1$ ile bu, $(-1)^N \int G \varphi^{(N)} \, dx$'tir. Demek ki $I$ üzerinde $u = G^{(N)}$ olur.
:::

::: solution exr:lcvx-malgrange1956
1. $\langle (D - \lambda)(H e^{\lambda x}), \varphi \rangle = - \int_0^\infty e^{\lambda x} \varphi' \, dx - \lambda \int_0^\infty e^{\lambda x} \varphi \, dx$'tir. Kısmi integrasyon birinci terimi $\varphi(0) + \lambda \int_0^\infty e^{\lambda x} \varphi \, dx$'e çevirir, dolayısıyla sonuç $\varphi(0)$'dır.
2. @exr:lcvx-jump gereğince $D(H y^{(j)}) = H y^{(j+1)} + y^{(j)}(0) \, \delta$'dır. $j \le k - 2$ için $y^{(j)}(0) = 0$ olduğundan tümevarım, $j \le k - 1$ için $D^j (H y) = H y^{(j)}$ ve $D^k (H y) = H y^{(k)} + \delta$ verir. $a_k = 1$ ile $P(D)(H y) = \sum_j a_j D^j (H y) = H \, P(D) y + \delta = \delta$ olur.
3. $y = \sum_j e^{\lambda_j x} / P'(\lambda_j)$ fonksiyonu $P(D) y = 0$'ı çözer ve $y^{(i)}(0) = \sum_j \lambda_j^i / P'(\lambda_j)$'dir. Derecesi en çok $k - 1$ olan bir $Q$ polinomu için Lagrange formülü $Q(z) = \sum_j Q(\lambda_j) \prod_{l \ne j} (z - \lambda_l)/(\lambda_j - \lambda_l)$'dir ve $\prod_{l \ne j} (\lambda_j - \lambda_l) = P'(\lambda_j)$ olur. Demek ki $Q$'da $z^{k-1}$'in katsayısı $\sum_j Q(\lambda_j) / P'(\lambda_j)$'dir. $Q = z^i$ için bu, $i \le k - 2$ iken $0$, $i = k - 1$ iken $1$'dir. Demek ki $y$, 2. maddenin başlangıç değerlerini alır ve çözümün tekliği gereğince 2. maddedeki $y$'dir.
4. $P(z) = z^2 + 1$'in kökleri $\pm i$'dir ve $P'(z) = 2 z$'dir. Demek ki $y = e^{i x}/(2 i) - e^{-i x}/(2 i) = \sin x$ olur ve $H(x) \sin x$, $D^2 + 1$'in bir temel çözümüdür.
:::

::: solution exr:lcvx-rates
1. Çift duyarlıkta Simpson kuralıyla bulunan değerler şunlardır:

| $n$ | $a_n$ | $a_n - 1/e$ | $n^2 (a_n - 1/e)$ |
| --- | --- | --- | --- |
| $10$ | $0.366649488831658$ | $-1.229952 \times 10^{-3}$ | $-0.122995$ |
| $100$ | $0.367867178155515$ | $-1.226302 \times 10^{-5}$ | $-0.122630$ |
| $1000$ | $0.367879318544925$ | $-1.226265 \times 10^{-7}$ | $-0.122627$ |

$\psi$ çift olduğundan $\psi(x) = \psi(0) + \frac12 \psi''(0) x^2 + O(x^4)$ ve $a_n = \psi(0) + \psi''(0)/(6 n^2) + O(n^{-4})$ olur. $\psi''(0) = -2/e$ ile sabit $-1/(3 e) = -0.122626$'dır. $n = 10$ ile $n = 1000$ arasında $\log |a_n - 1/e|$'nin $\log n$'ye göre eğimi $-2.0007$'dir.

2. $\psi$ çift fonksiyon, $\sin(n x)$ tek fonksiyondur, dolayısıyla her $n$ için $\int \psi(x) \sin(n x) \, dx = 0$ olur. $x \psi(x) \sin(n x)$ çarpımı çift fonksiyondur, dolayısıyla sıfırdan farklı bir test verir. Yamuk kuralıyla bulunan değerler şunlardır:

| $n$ | $b_n$ | $k_n$ |
| --- | --- | --- |
| $20$ | $2.4305 \times 10^{-3}$ | $3.41$ |
| $40$ | $2.2788 \times 10^{-4}$ | $4.84$ |
| $80$ | $7.9508 \times 10^{-6}$ | $5.64$ |
| $160$ | $1.5960 \times 10^{-7}$ | $9.04$ |
| $320$ | $-3.0335 \times 10^{-10}$ | $11.00$ |
| $640$ | $-1.4851 \times 10^{-13}$ | |

Burada $k_n$, $b_n$'yi $b_{2n}$ ile karşılaştırır. $x \psi$ bir test fonksiyonu olduğundan $j$ kısmi integrasyon, her $j$ için $|b_n| \le n^{-j} \lVert (x \psi)^{(j)} \rVert_1$ verir. Her $n = 20 \cdot 2^i$ için $k_n \le k$ olduğunu varsayın. O zaman $|b_{2n}| \ge 2^{-k} |b_n|$, dolayısıyla bu $n$'ler boyunca, $c > 0$ ile $|b_n| \ge |b_{20}| \, (n/20)^{-k} = c \, n^{-k}$ olur. Büyük $n$ için bu, $j = k + 1$ ile alınan sınıra aykırıdır. Demek ki $k_n$'ler sınırlı değildir ve $b_n$, $n$'nin her kuvvetinden hızlı azalır. Bu, pürüzsüz bir test fonksiyonu için @prop:lcvx-limits önermesinin 1. maddesinin hızıdır.
:::

::: solution exr:lcvx-lean
```lean
example {E : Type*} [AddCommGroup E] [Module ℝ E] (p : Seminorm ℝ E) (x y : E) :
    p (x + y) ≤ p x + p y :=
  map_add_le_add p x y

example {E : Type*} [AddCommGroup E] [Module ℝ E] (p : Seminorm ℝ E) : p 0 = 0 :=
  map_zero p
```
İkisi de Mathlib ile derlenir. `map_add_le_add` ve `map_zero` lemmaları, $0$'ı $0$'a gönderen alt toplamsal dönüşümlerin her sınıfı için geçerlidir ve `Seminorm` böyle bir sınıftır.
:::
