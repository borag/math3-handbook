---
title: "Büzülme teoremi"
source: content/N9-partial-differential-equations/10-conservation-laws/05-pcs-contraction.md
source_hash: "73ce82dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yalnızca bir entropi çözümü mü vardır ve verilere sürekli bağlı mıdır? Pürüzsüz çözümler için iki denklem birbirinden çıkarılır. Burada $u - v$ farkı işe yarar bir denklem sağlamaz. Kruzkov'un düşüncesi $k$'deki özgürlüğü kullanmaktır: $u$ için olan eşitsizlikte $k$ yerine $v$'nin bir değerini, $v$ için olan eşitsizlikte ise $u$'nun bir değerini alın [@kruzkov1970].

::: theorem thm:pcs-kruzkov (Kruzkov'un büzülme teoremi) {lean="none: Mathlib has no Kruzkov doubling of variables and no L1 contraction for conservation laws"}
$f \in C^1(\mathbb{R})$ olsun ve $u$ ile $v$, @eq:pcs-law denkleminin $g$ ve $h$ verileriyle entropi çözümleri olsun. Hemen her yerde $|u|, |v| \le B$ olsun ve $M$, @eq:pcs-speed-bound sayısı olsun. O zaman hemen her $t > 0$ ve bütün $a < b$ için şu geçerlidir:
$$ \int_a^b |u(x, t) - v(x, t)| \, dx \le \int_{a - Mt}^{b + Mt} |g(x) - h(x)| \, dx . $$ {#eq:pcs-contraction}
$g - h$, $\mathbb{R}$ üzerinde integrallenebilirse hemen her $t > 0$ için şu geçerlidir:
$$ \int_{-\infty}^\infty |u(x, t) - v(x, t)| \, dx \le \int_{-\infty}^\infty |g(x) - h(x)| \, dx . $$ {#eq:pcs-l1}
:::

Demek ki $t$ anında $[a, b]$ üzerindeki çözüm yalnızca, yanlarının hızı $M$ olan bir koninin tabanındaki verilere bağlıdır. Ortalamada iki çözüm hiçbir zaman birbirinden uzaklaşmaz.

::: proof
Adım 1 değişkenleri ikiye katlar ve şunu ispatlar:
$$ \iint \big( |u - v| \, \varphi_t + Q(u, v) \, \varphi_x \big) \, dx \, dt \ge 0 \qquad \text{şu test fonksiyonlarının her biri için: } \varphi \ge 0 . $$ {#eq:pcs-doubled}
Adım 2'de test fonksiyonu yaklaşık olarak bir koninin gösterge fonksiyonudur. Bu adım, $|u - v|$'nin koninin kesitleri üzerindeki integralinin ortalamada büyümediğini gösterir. Adım 3 bunu hemen her zaman çifti için elde eder. Adım 4'te önceki zaman $0$'a yakınsar.

Adım 1. $v = v(y, s)$'yi başka değişkenlerle yazın. $\zeta_\delta \ge 0$, $\mathbb{R}$ üzerinde $\int \zeta_\delta = 1$ olan ve $[-\delta, \delta]$'nın dışında $0$ olan, pürüzsüz ve çift olan bir fonksiyon olsun. Şunu kullanırız:
$$ \Psi(x, t, y, s) = \varphi(x, t) \, \zeta_\delta(x - y) \, \zeta_\delta(t - s) , $$
burada $\delta$, $\Psi$'nin desteği $t > 0$, $s > 0$ içinde kalacak kadar küçüktür. Sabit tutulan $(y, s)$ için bu, $(x, t)$'nin bir test fonksiyonudur ve $u$ için olan eşitsizlikte $k = v(y, s)$ alırız. Sabit tutulan $(x, t)$ için $(y, s)$'nin bir test fonksiyonudur ve $v$ için olan eşitsizlikte $k = u(x, t)$ alırız. Birinci eşitsizliğin $(y, s)$ üzerinden, ikincinin $(x, t)$ üzerinden integralini alır ve toplarız. İntegrallenen fonksiyonlar sınırlı, ölçülebilir ve kompakt desteklidir, dolayısıyla integrallerin sırası önemli değildir (@thm:fub-fubini). $Q$ simetrik olduğundan şu elde edilir:
$$ \iint \!\! \iint \Big( |u(x, t) - v(y, s)| \, (\Psi_t + \Psi_s) + Q\big( u(x, t), v(y, s) \big) (\Psi_x + \Psi_y) \Big) \, dx \, dt \, dy \, ds \ge 0 . $$
$\zeta_\delta$'nın türevleri büyüktür, ama toplamlarda birbirini götürürler. $\Psi_t + \Psi_s$'de $\varphi$'nin yerinde yalnızca $\varphi_t$, $\Psi_x + \Psi_y$'de ise yalnızca $\varphi_x$ kalır. $y = x - z$ ve $s = t - \tau$ koyun ve küçük $z, \tau$ için şu olsun:
$$ J(z, \tau) = \iint \Big( |u(x, t) - v(x - z, t - \tau)| \, \varphi_t + Q\big( u(x, t), v(x - z, t - \tau) \big) \, \varphi_x \Big) \, dx \, dt . $$
Eşitsizlik $\iint J(z, \tau)\zeta_\delta(z)\zeta_\delta(\tau) \, dz \, d\tau \ge 0$ der: $J$'nin $|z|, |\tau| \le \delta$ üzerindeki bir ortalaması $\ge 0$'dır. $J$, $(0, 0)$'da sürekliyse $\delta \to 0$, $J(0, 0) \ge 0$ verir; bu, @eq:pcs-doubled eşitsizliğidir.

$|u - k|$ ve $Q(u, k)$ fonksiyonları $k$'ye göre $1$ ve $M$ sabitleriyle Lipschitz'dir. Demek ki şu geçerlidir:
$$ |J(z, \tau) - J(0, 0)| \le \big( \max |\varphi_t| + M \max |\varphi_x| \big) \iint_K |v(x - z, t - \tau) - v(x, t)| \, dx \, dt , $$
burada $K$, $\varphi$'nin desteğidir. $K$'nin sınırlı bir komşuluğunun dışında $v$'nin yerine $0$ koyabiliriz. O zaman $v$ düzlem üzerinde integrallenebilirdir ve ötelemenin $L^1$'de sürekliliği (@prop:lsp-translation) gereğince, $(z, \tau) \to (0, 0)$ iken integral $0$'a yakınsar.

Adım 2. $T > 0$ ve $a < b$ olsun; $c = \frac{a + b}{2}$ ve $r = \frac{b - a}{2}$ olsun. $\lambda_\delta \in C^1(\mathbb{R})$ artmayan olsun ve $\le 0$ olan değişken değerleri için $1$'e, $\ge \delta$ olanlar için $0$'a eşit olsun. $\chi \ge 0$, $(0, T)$'de kompakt destekli bir $C^1$ fonksiyonu olsun ve şunu alalım:
$$ \varphi(x, t) = \chi(t) \, \lambda_\delta(\rho) , \qquad \rho = |x - c| - r - M(T - t) . $$
$x = c$ yakınında $\rho < 0$ ve $\lambda_\delta = 1$'dir, dolayısıyla $\varphi$, $C^1$ sınıfındandır. Türevleri $\varphi_t = \chi'\lambda_\delta(\rho) + M\chi\lambda_\delta'(\rho)$ ve, işaret farkıyla, $\varphi_x = \chi\lambda_\delta'(\rho)$'dur. $\lambda_\delta' \le 0$ ve $|Q(u, v)| \le M|u - v|$ olduğundan şu elde edilir:
$$ |u - v| \, \varphi_t + Q(u, v) \, \varphi_x \le |u - v| \, \chi'(t) \, \lambda_\delta(\rho) + \chi \, |\lambda_\delta'(\rho)| \, \big( |Q(u, v)| - M|u - v| \big) \le |u - v| \, \chi'(t) \, \lambda_\delta(\rho) . $$
Bunu @eq:pcs-doubled içinde yerine koyar ve $\delta \to 0$ alırız. Baskın yakınsaklık gereğince şu elde edilir:
$$ \int_0^T \chi'(t) \, m(t) \, dt \ge 0 , \qquad m(t) = \int_{a - M(T - t)}^{b + M(T - t)} |u(x, t) - v(x, t)| \, dx . $$ {#eq:pcs-slices}

Adım 3. $m$ fonksiyonu $(0, T)$ üzerinde sınırlı ve ölçülebilirdir, dolayısıyla hemen her nokta bir Lebesgue noktasıdır (@thm:ldiff-lebesgue-differentiation). $t_1 < t_2$, $m$'nin $(0, T)$'deki Lebesgue noktaları olsun. $\chi'(t) = \zeta_\delta(t - t_1) - \zeta_\delta(t - t_2)$ ve $0$ yakınında $\chi = 0$ olan $\chi$'yi alırız. Bu $\chi$, $t_1$'de $0$'dan $1$'e yükselir ve $t_2$'de $0$'a geri döner. @eq:pcs-slices gereğince $m$'nin $\zeta_\delta(t - t_1)$ ağırlıklı ortalaması, $\zeta_\delta(t - t_2)$ ağırlıklı ortalamasından küçük değildir. $\zeta_\delta(t) = \frac1\delta \zeta_1(\frac t\delta)$ seçersek ağırlıklar, uzunluğu $2\delta$ olan aralıklar üzerinde en çok $\frac C\delta$'dır ve ortalamalar $m(t_1)$ ve $m(t_2)$'ye yakınsar. Demek ki $m(t_1) \ge m(t_2)$'dir.

Adım 4. $t_1$, @def:pcs-entropy-solution tanımının 2. maddesinin $u$ ve $v$ için olan sıfır ölçülü kümelerinin dışındaki Lebesgue noktaları üzerinden $0$'a yakınsasın. Şu geçerli olduğundan
$$ m(t_1) \le \int_{a - MT}^{b + MT} \big( |u(x, t_1) - g| + |g - h| + |h - v(x, t_1)| \big) \, dx , $$
hemen her $t < T$ için $m(t) \le \int_{a - MT}^{b + MT} |g - h| \, dx$ elde ederiz. $m(t)$ içindeki aralık $[a, b]$'yi içerir. Demek ki hemen her $t$ için, bütün rasyonel $T > t$ ve bütün rasyonel $a < b$ için, $|u - v|$'nin $[a, b]$ üzerindeki integrali en çok bu sayıdır. $T$'yi azaltarak $t$'ye yaklaştırır ve gerçek $a, b$'ye rasyonel sayılarla yaklaşırız. İntegraller uçlarına sürekli bağlıdır ve @eq:pcs-contraction çıkar. @eq:pcs-l1 için $a \to -\infty$ ve $b \to \infty$ alın.
:::

::: corollary cor:pcs-unique (Teklik ve karşılaştırma) {lean="none: needs Kruzkov's contraction theorem, which Mathlib does not have"}
$f \in C^1(\mathbb{R})$ olsun.

1. Her sınırlı ölçülebilir $g$ için @eq:pcs-law probleminin, ölçüsü $0$ olan bir küme üzerindeki değişiklikler farkıyla, en çok bir entropi çözümü vardır.
2. $u$ ve $v$, $g$ ve $h$ verileriyle entropi çözümleriyse ve hemen her yerde $g \le h$ ise, hemen her yerde $u \le v$ olur. Özel olarak $c \le g \le C$ ise $c \le u \le C$'dir.
:::

::: proof
1\. madde, $g = h$ ile @eq:pcs-contraction eşitsizliğidir. 2. madde için $u$ ve $v$'nin integral çözümleri olduğunu, dolayısıyla $\iint \big( (u - v)\varphi_t + (f(u) - f(v))\varphi_x \big) = 0$ olduğunu hatırlayın. Bunu @eq:pcs-doubled eşitsizliğine ekler ve $2$'ye böleriz. O zaman $|u - v|$'nin yerine $(u - v)^+ = \max(u - v, 0)$, $Q(u, v)$'nin yerine de $u > v$ olduğu yerde $f(u) - f(v)$, başka yerlerde $0$ geçer. Bunun mutlak değeri en çok $M(u - v)^+$'dır, dolayısıyla Adım 2-4 şunu verir:
$$ \int_a^b (u - v)^+(x, t) \, dx \le \int_{a - Mt}^{b + Mt} (g - h)^+ \, dx = 0 . $$ {#eq:pcs-comparison}
Sabitler entropi çözümüdür ve bu, son iddiayı verir.
:::

Bu, iyi konulmuş bir problem (@def:pcl-well-posed) hakkında ne söyler? Verileri $\int |g - h| \, dx$ ile, entropi çözümlerini ise hemen her zamanda $\int |u - v| \, dx$ ile ölçeriz. O zaman en çok bir çözüm vardır ve bu çözüm verilere sürekli bağlıdır. Geriye varlık kalır. Düzgün dışbükey $f$ için sonraki kısım onu bir formülle verir. Genel $f \in C^1(\mathbb{R})$ için de varlık doğrudur. @eq:pcs-viscous-law içinde $\varepsilon \to 0$ limitiyle ispatlanır [@kruzkov1970; @dafermos2016, Bölüm 6] ve onu kullanmayız.

::: check chk:pcs-contraction
1. $f(u) = \frac12 u^2$ ile, $[-1, 1]$ üzerinde $g = h$ ve $|u|, |v| \le 1$ olsun. $u$ ve $v$, $(x, t)$ düzleminde nerede eşittir?
2. $u$ ve $v$, $x < 0$ için ve $x < d$ için $1$, sağda $0$ ile başlıyorsa, Burgers denklemi için $t$ anında $\int |u - v| \, dx$'i hesaplayın.
3. İspat, $u$'nun eşitsizliği yalnızca bir $k$ için değil, bütün $k$'ler için sağladığını hangi adımda kullanır?
:::
