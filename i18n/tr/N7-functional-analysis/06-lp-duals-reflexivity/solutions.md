---
title: "Çözümler"
source: content/N7-functional-analysis/06-lp-duals-reflexivity/solutions.md
source_hash: "e9069c34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:refl-examples
1. $f = \mathbf{1}_{[0, 1/2]}$ olsun. O zaman $\lVert f \rVert_p = 2^{-1/p}$ ve $|f|^{p - 1} \operatorname{sgn} f = f$ olur. Demek ki $u_f = 2^{(p - 1)/p} f = 2^{1/q} \mathbf{1}_{[0, 1/2]}$'dir.
2. Burada $q = \frac43$ ve $\lVert \varphi_g \rVert = \lVert g \rVert_{4/3} = \big( \int_0^1 t^{8/3} \, dt \big)^{3/4} = (\frac{3}{11})^{3/4}$'tür. Bu norma $u_g \in L^4$'te, yani $L^{4/3}$'ün bir vektörü olarak $g$'nin normlayan fonksiyonunda ulaşılır. $q - 1 = \frac13$ olduğundan bu, $u_g = t^{2/3} / (\frac{3}{11})^{1/4}$'tür.
3. $\int |f|^p \, d\mu < \infty$ olan bir fonksiyon için $f(a) = 0$'dır, dolayısıyla $L^p(\mu) = \{ 0 \}$ olur. Duali $\{ 0 \}$'dır ve $L^q(\mu) = \{ 0 \}$ da öyledir. Demek ki $g \mapsto \varphi_g$ bir izometridir ve çelişki yoktur.
:::

::: answer chk:refl-lp-dual
1. $[0, \frac12]$ üzerinde $g = 1$ ve $(\frac12, 1]$ üzerinde $g = -2$ ile $\varphi = \varphi_g$'dir. $q = \frac32$ ile $\lVert \varphi \rVert = \lVert g \rVert_{3/2} = \big( \frac12 + \frac12 \cdot 2^{3/2} \big)^{2/3} = \big( \frac{1 + 2 \sqrt2}{2} \big)^{2/3}$ olur.
2. Şunları kullanır: her $A$ için $\mathbf{1}_A \in L^p$ olduğunu, $s_k$'lerin düzgün yakınsamasının $L^p$ içinde yakınsama verdiğini, $\int_{E_n} |g|^q \le n^q \mu(E_n)$'nin sonlu olduğunu ve Radon-Nikodym teoreminin uygulanabildiğini.
3. $A = [0, x]$ için $F(x) = \nu(A) = \int_0^{1/2} \min(t, x) \, dt$'dir. Bu, $x \le \frac12$ için $\frac{x}{2} - \frac{x^2}{2}$, $x \ge \frac12$ için $\frac18$'dir. Demek ki $[0, \frac12]$ üzerinde $g(s) = \frac12 - s$ ve $(\frac12, 1]$ üzerinde $g = 0$ olur. $q = \frac32$ ile $\lVert \varphi \rVert = \big( \int_0^{1/2} (\frac12 - s)^{3/2} \, ds \big)^{2/3} = \big( \frac25 \cdot 2^{-5/2} \big)^{2/3} = \frac{1}{2 \cdot 5^{2/3}} \approx 0.171$'dir.
:::

::: answer chk:refl-l1-dual
1. $a_n(t) = \frac{1}{2n} \to 0$, dolayısıyla $\Lambda(t) = 0$'dır. $n \ge 2$ için $a_n(\mathbf{1}_{[0, 1/2]}) = 1$, dolayısıyla $\Lambda = 1$'dir. Hemen her yerde $\mathbf{1}_{\mathbb{Q} \cap [0, 1]} = 0$, dolayısıyla $\Lambda = 0$'dır.
2. @thm:bop-dual-ellp ve @thm:bop-dual-ell1 teoremlerindeki gibi, $1 < p < \infty$ için $\ell^p$'nin duali $\ell^q$, $\ell^1$'in duali ise $\ell^\infty$'dur. $\mathbb{N}$ üzerindeki sayma ölçüsü $\sigma$-sonludur.
3. $n \ge 1/c$ için $a_n(f) = a_n(g)$ olur. Demek ki $a(f) - a(g)$'nin yalnızca sonlu sayıda terimi $\ne 0$'dır ve $\limsup$ ile $\liminf$'i $0$'dır. @thm:hahn-banach-limit-exists gereğince $L(a(f) - a(g)) = 0$ olur.
:::

::: answer chk:refl-reflexive
1. Hayır. $c_{00}$ tam değildir ve refleksif bir uzay tamdır. Doğrudan: $c_0$ için olduğu gibi, $c_{00}^*$, $\ell^1$'dir ve $c_{00}^{**}$, $\ell^\infty$'dur. $\mathbf{1}$ dizisi $J(c_{00})$ içinde değildir.
2. $\sum_k a_k b_k = a_1 + a_2$ olduğundan $b = e_1 + e_2$'dir. Evet: $b \in c_0$'dır ve fonksiyonel $J(e_1 + e_2)$'dir.
3. Hayır. $c^*$ duali @exr:bop-dual-c gereğince $\ell^1$'e izometriktir ve ayrılabilirdir. Demek ki lemma uygulanamaz. $c$ uzayı @chk:refl-properties gereğince refleksif değildir.
:::

::: answer chk:refl-milman-pettis
1. $x = s_n = e_1 + \dots + e_n$. O zaman $\lVert s_n \rVert_\infty = 1 = \lVert \Phi \rVert$ ve $i \le n$ için $\varphi_{e_i}(s_n) = 1 = \Phi(\varphi_{e_i})$ olur.
2. $\delta_X(1) = 0$. $x = (1, 0)$ ve $y = (\frac12, \frac12)$ için $\lVert x \rVert_1 = \lVert y \rVert_1 = 1$, $\lVert x - y \rVert_1 = 1$ ve $\lVert \frac12 (x + y) \rVert_1 = 1$'dir.
3. $J(X)$'in $X^{**}$ içinde kapalı olduğunu kullanır; bu, $X$ tam olduğu ve $J$ normları koruduğu için geçerlidir. $J x_0$ vektörleri, her $\varepsilon$ için $\Phi$'ye $2 \varepsilon$ kadar yaklaşır, dolayısıyla $\Phi$, $J(X)$'in kapanışındadır.
:::

::: answer chk:refl-properties
1. Hayır. $c_0$ uzayı $c$'nin kapalı bir alt uzayıdır ve refleksif değildir. @thm:refl-subspace gereğince $c$ refleksif değildir.
2. Hayır. $(0, y)$ vektörleri, $\ell^1$'e izometrik kapalı bir alt uzay oluşturur.
3. Sınırlı ters teoremi gereğince $\hat T(x + \ker T) = T x$, $X / \ker T$'den $Y$ üzerine bir izomorfizmadır. Çekirdek kapalıdır, dolayısıyla $X / \ker T$, @cor:refl-quotient gereğince refleksiftir ve $Y$, @prop:refl-isomorphic gereğince refleksiftir.
:::

::: answer chk:refl-attain
1. $\lVert \varphi_b \rVert = \lVert b \rVert_2 = \sqrt2$'dir ve norma $u = b / \sqrt2$'de ulaşılır. @prop:refl-no-nearest önermesinin ispatı, $\frac{1}{\sqrt2}$ uzaklığında $z = x_0 - \frac{\varphi_b(x_0)}{\varphi_b(u)} u = e_1 - \frac12 (e_1 + e_2) = (\frac12, -\frac12, 0, \ldots)$ noktasını verir.
2. Evet. $|\int_0^1 t f(t) \, dt| \le \int_0^1 t \, dt \, \lVert f \rVert_\infty = \frac12 \lVert f \rVert_\infty$ olur ve $f = 1$, $\frac12$ verir.
3. $\varphi(t) = \frac18 - \frac38 = -\frac14$'tür, dolayısıyla @eq:refl-kernel-distance gereğince uzaklık $\frac14$'tür. $\varphi$'nin normuna ulaşılmadığından bu uzaklığa ulaşılmaz.
:::

## Alıştırmalar

::: solution exr:refl-norming-x
$\lVert f \rVert_3 = (\int_0^1 t^3)^{1/3} = 4^{-1/3}$, dolayısıyla $u_f = t^2 / \lVert f \rVert_3^2 = 4^{2/3} t^2$ olur. O zaman $\lVert u_f \rVert_{3/2}^{3/2} = 4 \int_0^1 t^3 = 1$ ve $\int_0^1 t \cdot 4^{2/3} t^2 = 4^{2/3}/4 = 4^{-1/3}$'tür. $L^{3/2}$ içinde üs $\frac32 - 1 = \frac12$'dir, dolayısıyla $u_f$'nin normlayan fonksiyonu $|u_f|^{1/2} / \lVert u_f \rVert_{3/2}^{1/2} = 4^{1/3} t = f / \lVert f \rVert_3$'tür.
:::

::: solution exr:refl-c-attain
1. $|\psi(x)| \le \sum_k 2^{-k} |x_k| \le \lVert x \rVert_\infty$ olur ve $\mathbf{1} \in c \subseteq \ell^\infty$, $\psi(\mathbf{1}) = 1$ verir.
2. İki uzayda da $\lVert \psi \rVert = 1$ ve $\psi(e_1) = \frac12$'dir, dolayısıyla @eq:refl-kernel-distance gereğince uzaklık $\frac12$'dir. $\lVert e_1 - z \rVert_\infty = \frac12$ olmak üzere $z \in \ker \psi$ olsun. O zaman $u = 2 (e_1 - z)$ için $\lVert u \rVert_\infty = 1$ ve $\psi(u) = 1$ olur ve bu, her $k$ için $u_k = 1$ olmasını zorunlu kılar. Demek ki $z = e_1 - \frac12 \mathbf{1} = (\frac12, -\frac12, -\frac12, \ldots)$'dir. $c$ içinde bu, tek en yakın noktadır. $c_0$ içinde, $\mathbf{1} \notin c_0$ olduğundan, en yakın nokta yoktur.
3. James teoremi, refleksif olmayan bir uzayın normuna ulaşılmayan bir sınırlı fonksiyoneli olduğunu söyler. Her fonksiyonelin böyle olduğunu söylemez. 4\. madde $c$ üzerinde böyle bir fonksiyonel verir.
4. $|\chi(x)| \le \lVert x \rVert_\infty + |\lim x| \le 2 \lVert x \rVert_\infty$ olur. $x^{(n)}$, $k \le n$ için $1$ ve $k > n$ için $-1$ olsun. O zaman $\chi(x^{(n)}) = (1 - 2^{-n}) - 2^{-n} + 1 = 2 - 2^{1 - n} \to 2$ olur. $\lVert x \rVert_\infty \le 1$ ve $\chi(x) = 2$ ise $\psi(x) = 1$ ve $\lim x = -1$ olur. Ama $\psi(x) = 1$, her $k$ için $x_k = 1$ olmasını zorunlu kılar.
:::

::: solution exr:refl-finite-dim
$e_1, \dots, e_n$, $X$'in bir tabanı olsun. $X$ üzerindeki her doğrusal fonksiyonel sınırlıdır (@cor:nsp-finite-dim), dolayısıyla $X^*$, $e_1^*, \dots, e_n^*$ dual tabanıyla cebirsel dualdir. Demek ki $\dim X^* = n$ ve aynı biçimde $\dim X^{**} = n$ olur. $J$ dönüşümü doğrusaldır ve normları korur (@prop:hahn-bidual-isometry), dolayısıyla birebirdir. Boyutları sonlu ve eşit olan uzaylar arasındaki birebir bir doğrusal dönüşüm örtendir.
:::

::: solution exr:refl-l1-not-attained
1. @prop:refl-holder-norm gereğince $\lVert \varphi \rVert = \lVert t \rVert_\infty = 1$'dir. $\lVert f \rVert_1 \le 1$ ve $\varphi(f) = 1$ olduğunu varsayın. O zaman $\int (1 - t) |f| = \int |f| - \int t |f| \le 1 - \varphi(f) = 0$ olur. Demek ki hemen her yerde $f = 0$ ve $\varphi(f) = 0$ olur; bu bir çelişkidir.
2. $\lVert \varphi \rVert = \lVert t \rVert_q = (q + 1)^{-1/q}$'dur. @prop:refl-holder-norm gereğince maksimum, $L^q$'nun bir vektörü olarak $g(t) = t$'nin normlayan fonksiyonundadır: $f = t^{q - 1} / \lVert t \rVert_q^{q - 1} = (q + 1)^{(q - 1)/q} t^{q - 1}$.
:::

::: solution exr:refl-functional-norms
$L^1$ üzerinde: $\lVert w \rVert_\infty = 1$'dir ve $(0, 1)$ üzerinde $|w| < 1$ olduğundan, @exr:refl-l1-not-attained alıştırmasındaki gibi, norma ulaşılmaz. $L^2$ üzerinde: $\lVert w \rVert_2 = 1/\sqrt2$'dir ve bu norma $\sqrt2 \cos(\pi t)$'de ulaşılır. $L^\infty$ üzerinde: $\lVert w \rVert_1 = \int_0^1 |\cos(\pi t)| \, dt = 2/\pi$'dir ve bu norma, $[0, \frac12)$ üzerinde $1$ ve $(\frac12, 1]$ üzerinde $-1$ olan $\operatorname{sgn} w$'de ulaşılır. $C[0, 1]$ üzerinde: @exr:bop-riesz-1909 alıştırmasının 2. maddesi gereğince norm yine $2/\pi$'dir. Bu norma ulaşılmaz: $|f| \le 1$ ile $\int f w = \int |w|$ olması, $w \ne 0$ olan yerlerde $f = \operatorname{sgn} w$ olmasını zorunlu kılar ve bu, $\frac12$'de sıçrar. Demek ki $\varphi$'nin normuna $L^2$ ve $L^\infty$ üzerinde ulaşılır.
:::

::: solution exr:refl-half-line
1. Burada $g(t) = e^{-t}$ ile $\varphi = \varphi_g$'dir ve $(0, \infty)$ üzerindeki Lebesgue ölçüsü $\sigma$-sonludur. @prop:refl-holder-norm gereğince $\lVert \varphi \rVert = \lVert g \rVert_q = \big( \int_0^\infty e^{-q t} \, dt \big)^{1/q} = q^{-1/q}$'dur. Norma $u_g = e^{-(q - 1) t} / \lVert g \rVert_q^{q - 1} = q^{(q - 1)/q} e^{-(q - 1) t}$'de ulaşılır.
2. $L^1$ üzerinde norm $\lVert g \rVert_\infty = 1$'dir. Bu norma ulaşılmaz: $\lVert f \rVert_1 \le 1$ ile $\varphi(f) = 1$ olması $\int (1 - e^{-t}) |f| \le 0$, dolayısıyla $f = 0$ verir. $L^\infty$ üzerinde norm $\lVert g \rVert_1 = 1$'dir ve ona $f = 1$'de ulaşılır.
:::

::: solution exr:refl-bidual-c
1. $a \mapsto f_a$ dönüşümü, $\ell^1(\mathbb{N}_0)$'dan $c^*$ üzerine bir izometrik izomorfizmadır. $\mathbb{N}_0$ indis kümesi üzerinde @thm:bop-dual-ell1 gereğince, $\ell^1(\mathbb{N}_0)$ üzerindeki her fonksiyonel, tek bir $b \in \ell^\infty(\mathbb{N}_0)$ için $a \mapsto \sum_{k \ge 0} a_k b_k$'dir ve normu $\lVert b \rVert_\infty$'dur. İki dönüşümün bileşkesini almak iddiayı verir.
2. $(J x)(f_a) = f_a(x) = a_0 \lim x + \sum_{k \ge 1} a_k x_k$ olur. Demek ki $b_0 = \lim x$ ve $k \ge 1$ için $b_k = x_k$'dir.
3. 2\. madde gereğince her $J x$ için $b_k = x_k \to \lim x = b_0$ olur. Tersine, $b_k \to b_0$ ise $x = (b_1, b_2, \ldots) \in c$ için $J x = b$ olur. $b = (0, 1, 1, \ldots)$ dizisi için $b_k \to 1 \ne 0$'dır, dolayısıyla $J(c)$'nin dışındadır. $f_a \mapsto \sum_{k \ge 1} a_k$ fonksiyonelini verir. Demek ki $c$ refleksif değildir.
4. Her $a \in \ell^1$, $c_0$ üzerinde $z \mapsto \sum_{k \ge 1} a_k z_k$ ile etki eder. O zaman $(T^* a)(x) = a_1 \lim x + \sum_{k \ge 1} a_{k + 1} (x_k - \lim x)$, dolayısıyla $a'_0 = a_1 - \sum_{k \ge 2} a_k$ ve $k \ge 1$ için $a'_k = a_{k + 1}$ olmak üzere $T^* a = f_{a'}$ olur. $b \in \ell^\infty(\mathbb{N}_0)$ için şu geçerlidir:
$$ (T^{**} b)(a) = \sum_{k \ge 0} a'_k b_k = a_1 b_0 + \sum_{k \ge 2} a_k (b_{k - 1} - b_0) . $$
Demek ki $T^{**} b = (b_0, b_1 - b_0, b_2 - b_0, \ldots)$'dır; bu, $T$'nin formülünde $\lim x$ yerine $b_0$ konmuş hâlidir. $\ell^\infty$ üzerine örtendir ve tersi $z \mapsto (z_1, z_2 + z_1, z_3 + z_1, \ldots)$'dir. 3\. madde gereğince, ancak ve ancak $b_k \to b_0$ ise, yani $T^{**} b \in c_0$ ise $b \in J(c)$ olur. Demek ki $T^{**}$, $J(c)$'yi $c_0$ üzerine ve $c^{**}$'ın geri kalanını $\ell^\infty \setminus c_0$ üzerine gönderir. Bu küme boş değildir, dolayısıyla $J(c) \ne c^{**}$ olur.
5. $\beta \in J(c)$, yani $\beta_k \to \beta_0$ olsun. O zaman $\lVert b - \beta \rVert_\infty \ge \max \big( |\beta_0|, \lim_k |1 - \beta_k| \big) = \max(|\beta_0|, |1 - \beta_0|) \ge \frac12$ olur ve $\beta = \frac12 \mathbf{1}$, $\frac12$ verir. 4\. madde gereğince $T^{**} b = (0, 1, 1, \ldots)$'dir. Her $z \in c_0$ için $\lVert T^{**} b - z \rVert_\infty \ge \lim_k |1 - z_k| = 1$ olur ve $z = 0$, $1$ verir. Aynı akıl yürütme $\mathbf{1}$'in $c_0$'a uzaklığını $1$ olarak verir. $T^{**}$, $J(c)$'yi $c_0$ üzerine gönderdiğinden $1 = \operatorname{dist}(T^{**} b, c_0) \le \lVert T^{**} \rVert \operatorname{dist}(b, J(c)) = \frac12 \lVert T^{**} \rVert$ olur. Demek ki $T^{**}$ bu uzaklığı iki katına çıkarır ve $\lVert T^{**} \rVert \ge 2$'dir.
:::

::: solution exr:refl-l1-dual
1. Her $\mathbf{1}_A$, $L^1$ içindedir ve $\varphi$ doğrusal olduğundan $\nu$ toplamsaldır. Birleşimi $A$ olan ayrık $A_k$'ler ve $B_n = A_1 \cup \dots \cup A_n$ için $\lVert \mathbf{1}_A - \mathbf{1}_{B_n} \rVert_1 = m(A \setminus B_n) \to 0$, dolayısıyla $\nu(B_n) \to \nu(A)$ olur. $m(A) = 0$ ise $L^1$ içinde $\mathbf{1}_A = 0$ ve $\nu(A) = 0$ olur. Radon-Nikodym teoremi (@thm:radn-radon-nikodym) $g$'yi verir.
2. $c > \lVert \varphi \rVert$ olsun ve $B = \{ |g| > c \}$ için $m(B) > 0$ olduğunu varsayın. $f = m(B)^{-1} \mathbf{1}_B \operatorname{sgn} g$ fonksiyonu için $\lVert f \rVert_1 = 1$'dir. 1\. madde ve doğrusallık $\varphi(f) = m(B)^{-1} \int_B |g| > c$ verir; bu olanaksızdır.
3. 1\. madde ve doğrusallık gereğince her basit $s$ için $\varphi(s) = \int s g$ olur. 2\. madde ve Hölder eşitsizliği gereğince $\varphi$ ve $\varphi_g$'nin ikisi de sınırlıdır ve basit fonksiyonlar $L^1$ içinde yoğundur (@thm:lsp-dense). Demek ki $\varphi = \varphi_g$'dir. 2\. madde $\lVert g \rVert_\infty \le \lVert \varphi \rVert$, Hölder eşitsizliği ise $\lVert \varphi \rVert \le \lVert g \rVert_\infty$ verir.
4. $\int |f| \, d\mu = \sum_t |f(t)| < \infty$ olan bir $f$ Borel fonksiyonu yalnızca sayılabilir çoklukta noktada $\ne 0$'dır. Demek ki toplam mutlak yakınsar ve $|\varphi(f)| \le \sum_t |f(t)| = \lVert f \rVert_1$ olur. Tek $\mu$-sıfır kümesi $\varnothing$'dir, dolayısıyla $L^\infty(\mu)$ sınırlı Borel fonksiyonlarının uzayıdır. $\varphi = \varphi_g$ ise her $t$ için $g(t) = \varphi_g(\mathbf{1}_{\{t\}}) = \varphi(\mathbf{1}_{\{t\}}) = \mathbf{1}_N(t)$ olur. Demek ki $g = \mathbf{1}_N$'dir ve bu bir Borel fonksiyonu değildir; bu bir çelişkidir.
:::

::: solution exr:refl-subspace
1. $f \mapsto f|_M$ kısıtlaması $X^*$'dan $M^*$'a doğrusaldır ve $\lVert f|_M \rVert \le \lVert f \rVert$ olur. Demek ki $|\tilde\Phi(f)| \le \lVert \Phi \rVert \lVert f \rVert$'dir. $X$ refleksif olduğundan $\tilde\Phi = J x$ olur.
2. $x \notin M$ ise, $M$ kapalı olduğundan $\operatorname{dist}(x, M) > 0$ olur ve @prop:hahn-distance, $f(x) > 0$ olan bir $f \in M^0$ verir. Ama $f|_M = 0$'dır, dolayısıyla $f(x) = \tilde\Phi(f) = \Phi(0) = 0$ olur.
3. $h \in M^*$ olsun ve $f \in X^*$, $h$'yi genişletsin (@thm:hahn-norming). O zaman $x \in M$ olduğundan $\Phi(h) = \Phi(f|_M) = \tilde\Phi(f) = f(x) = h(x)$ olur. Demek ki $\Phi = J_M x$'tir.
:::

::: solution exr:refl-ell1-explicit
1. Üçgen eşitsizliği ve $\lVert \varphi_x \rVert = \lVert x \rVert_1$, $\le$ verir. $\eta > 0$ olsun. $\sum_{k > n} |x_k| < \eta$ olan bir $n$ ve $\lVert b \rVert_\infty \le 1$ ve $\Psi(b) > \lVert \Psi \rVert - \eta$ olan bir $b$ seçin. $k \le n$ için $b'_k = \operatorname{sgn} x_k$ ve $k > n$ için $b'_k = b_k$ olsun. O zaman $\lVert b' \rVert_\infty \le 1$'dir ve $b' - b$'nin sonlu sayıda terimi $\ne 0$'dır, dolayısıyla $\Psi(b') = \Psi(b)$ olur. Ayrıca $\varphi_x(b') \ge \sum_{k \le n} |x_k| - \sum_{k > n} |x_k| \ge \lVert x \rVert_1 - 2 \eta$ olur. Demek ki $\Phi(b') \ge \lVert x \rVert_1 + \lVert \Psi \rVert - 3 \eta$'dır.
2. $y \in \ell^1$ için $\Phi - J y = \varphi_{x - y} + \Psi$, $\Phi - J y$'nin ayrışımıdır. 1\. madde gereğince $\lVert \Phi - J y \rVert = \lVert x - y \rVert_1 + \lVert \Psi \rVert$ olur. Bu en az $\lVert \Psi \rVert$'dir ve eşitlik ancak ve ancak $y = x$ ise sağlanır.
3. $e_k \to 0$ olduğundan @thm:hahn-banach-limit-exists gereğince $\Phi(e_k) = 0$'dır. Demek ki $x = 0$ ve $\Psi = \Phi$ olur. $|\Phi(b)| \le \lVert b \rVert_\infty$ ve $\Phi(\mathbf{1}) = 1$ olduğundan $\lVert \Phi - J x \rVert = \lVert \Phi \rVert = 1$'dir ve 2. madde gereğince $\Phi$'nin $J(\ell^1)$'e uzaklığı $1$'dir. Demek ki $\Phi \notin J(\ell^1)$ olur ve $\ell^1$ refleksif değildir.
4. $\lambda(A) = \sum_{k \in A} x_k + \Psi(\mathbf{1}_A)$'dır. $x \in \ell^1$ olduğundan ilk terim sayılabilir toplamsaldır. Demek ki $\lambda$, ancak ve ancak $\lambda_\Psi(A) = \Psi(\mathbf{1}_A)$ sayılabilir toplamsal ise öyledir. $\Psi = 0$ ise öyledir. $\Psi \ne 0$ olsun. Sonlu sayıda değer alan diziler $\ell^\infty$ içinde yoğundur, dolayısıyla bir $A$ için $\lambda_\Psi(A) \ne 0$ olur. Ama her $k$ için $\lambda_\Psi(\{ k \}) = \Psi(e_k) = 0$'dır. $\lambda_\Psi$ sayılabilir toplamsal olsaydı $\lambda_\Psi(A) = \sum_{k \in A} \lambda_\Psi(\{ k \}) = 0$ olurdu.
:::

::: solution exr:refl-compute
1. $K = 720$ açıyla `Modulus`, $p = 3$ için $0.00524$, $0.04354$, $0.16694$ ve $p = 4$ için $0.00098$, $0.01601$, $0.09072$ verdi. $p = 4$ için $\varepsilon = \frac12$ ve $\varepsilon = 1$'deki değerler, @chk:bsp-convexity sorusunun ve @ex:bsp-delta-numbers örneğinin sayılarıdır. Formül, $2 \cdot 10^{-5}$ içinde aynı sayıları verir. $p \ge 2$ için @prop:bsp-clarkson önermesinin ispatından gelen sınır, düzlemin modülüdür.
2. $p = \frac32$ için program $0.01588$, $0.06712$, $0.17378$ verdi ve $q = 3$ ile sınır $0.00524$, $0.04353$, $0.16694$'tür. Modül daha büyüktür ve sınır $p < 2$ için keskin değildir.
3. Program $\delta_X(1) \approx 0.0132$, $0.00131$ ve $0.000131$ verdi. $p \to 1$ iken modül, yaklaşık $0.13 (p - 1)$ gibi, $0$'a yakınsar. Düzlemde $\ell^1$ için, @chk:refl-milman-pettis gereğince $\delta_X(1) = 0$'dır.
:::

::: solution exr:refl-lean
Mathlib'de `NormedSpace.inclusionInDoubleDualLi`, doğrusal bir izometri olarak kanonik gömmedir. Normun korunduğunun oradaki ispatı `exists_dual_vector''`'ı, yani @thm:hahn-norming teoremindeki gibi bir normlayan fonksiyoneli kullanır. Doğrusal bir izometri birebirdir.

```lean
import Mathlib.Analysis.Normed.Module.DoubleDual

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]

example (x : E) : ‖NormedSpace.inclusionInDoubleDual ℝ E x‖ = ‖x‖ :=
  (NormedSpace.inclusionInDoubleDualLi (E := E) ℝ).norm_map x

example : Function.Injective (NormedSpace.inclusionInDoubleDual ℝ E) :=
  (NormedSpace.inclusionInDoubleDualLi (E := E) ℝ).injective
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

::: solution exr:refl-hexagon
1. $(1, 0)$'dan $(\frac12, \frac{\sqrt3}{2})$'ye giden kenar, altıgenin bir köşesi olan $(-\frac12, \frac{\sqrt3}{2})$ vektörüdür. Demek ki normu $1$'dir ve öteki kenarlar simetriden çıkar.
2. $\varepsilon \le 1$ için $x = (1, 0)$ ve $y = x + \varepsilon (-\frac12, \frac{\sqrt3}{2})$ olsun. İkisi de aynı kenar üzerindedir, orta noktaları da öyledir. Demek ki $\lVert \frac12 (x + y) \rVert_H = 1$ ve $\delta_X(\varepsilon) = 0$ olur. $\varepsilon > 1$ olsun. Birim yuvarın $\lVert x - y \rVert_H \ge \varepsilon$ olan $(x, y)$ çiftleri kompakt bir küme oluşturur, dolayısıyla infimuma ulaşılır. Bu $0$ olsaydı $\lVert x + y \rVert_H = 2$ olurdu ve $\frac12 (x + y)$'nin bir $f$ normlayan fonksiyoneli için $f(x) = f(y) = 1$ olurdu. Demek ki $x$'ten $y$'ye giden doğru parçası $f = 1$ doğrusunda ve altıgenin sınırında, dolayısıyla tek bir kenarda bulunur. O zaman $\lVert x - y \rVert_H \le 1$ olur; bu bir çelişkidir.
3. $\lVert v \rVert_H$ normu, $v$'nin, uzunluğu $\frac{2}{\sqrt3}$ olan ve $30^\circ, 90^\circ, \dots, 330^\circ$ açılarındaki altı vektörle, yani kenarların dış normalleriyle iç çarpımlarının en büyüğüdür. $x - y = (\frac32, \frac{\sqrt3}{2})$ için en büyüğü $30^\circ$'dedir ve $2$'dir. $\frac12 (x + y) = (\frac14, -\frac{\sqrt3}{4})$ için $\frac12$'dir. Demek ki $\delta_X(2) \le \frac12$ olur. Kesin dışbükey bir uzayda $\lVert x \rVert, \lVert y \rVert \le 1$ ve $\lVert x - y \rVert = 2$ olması $y = -x$ olmasını zorunlu kılar, dolayısıyla orta nokta $0$'dır ve $\delta_X(2) = 1$ olur. Altıgen kesin dışbükey değildir.
4. Uzay, boyutu sonlu olduğundan refleksiftir (@exr:refl-finite-dim). 2\. madde gereğince düzgün dışbükey değildir.
:::

::: solution exr:refl-product
1. $h_{(f, g)}(x, y) = f(x) + g(y)$ olsun. O zaman $|h_{(f, g)}(x, y)| \le \max(\lVert f \rVert, \lVert g \rVert) (\lVert x \rVert + \lVert y \rVert)$ olur. $(x, 0)$ ve $(0, y)$ vektörleri $\lVert h_{(f, g)} \rVert \ge \lVert f \rVert$ ve $\ge \lVert g \rVert$ olduğunu gösterir. Her $h \in (X \times Y)^*$, $f(x) = h(x, 0)$ ve $g(y) = h(0, y)$ ile $h_{(f, g)}$'dir.
2. $\Phi \in (X \times Y)^{**}$ olsun. 1\. madde gereğince $f \mapsto \Phi(h_{(f, 0)})$, $X^*$ üzerinde sınırlı bir fonksiyoneldir, dolayısıyla bir $x \in X$ için $J x$'tir. Aynı biçimde $g \mapsto \Phi(h_{(0, g)})$ bir $J y$'dir. O zaman $\Phi(h_{(f, g)}) = f(x) + g(y) = h_{(f, g)}(x, y)$ olur, dolayısıyla $\Phi$, $(x, y)$'nin kanonik gömme altındaki görüntüsüdür.
3. $L^2[0, 1]$ ve $\ell^3$ refleksiftir (@prop:refl-ellp), dolayısıyla çarpımları 2. madde gereğince refleksiftir. $\ell^2 \times c_0$ içinde $(0, y)$ vektörleri, $c_0$'a izometrik kapalı bir alt uzay oluşturur. @thm:refl-not-reflexive, @prop:refl-isomorphic ve @thm:refl-subspace gereğince $\ell^2 \times c_0$ refleksif değildir.
:::

::: solution exr:refl-kernel-l1
@exr:refl-l1-not-attained gereğince $\lVert \varphi \rVert = 1$'dir ve $\varphi$'nin normuna ulaşılmaz. $\varphi(x_0) = \frac12$ olduğundan @eq:refl-kernel-distance uzaklığı $\frac12$ olarak verir ve @prop:refl-no-nearest gereğince $\ker \varphi$'nin hiçbir noktasında ona ulaşılmaz. $\lVert u_n \rVert_1 = 1$ ve $\varphi(u_n) = 1 - \frac{1}{2n}$ olan $u_n = n \mathbf{1}_{[1 - 1/n, 1]}$'i alın. @prop:refl-no-nearest önermesinin ispatındaki gibi, $c_n = \varphi(x_0) / \varphi(u_n) = \frac{n}{2n - 1}$ ile $f_n = x_0 - c_n u_n$, $\ker \varphi$ içindedir ve $\lVert x_0 - f_n \rVert_1 = c_n \to \frac12$ olur.
:::

::: solution exr:refl-lp-dual-convex
1. $n, m \to \infty$ iken $\varphi \big( \frac12 (f_n + f_m) \big) \to 1$ ve $\lVert \frac12 (f_n + f_m) \rVert_p \ge \varphi \big( \frac12 (f_n + f_m) \big)$ olur. İstenildiği kadar büyük bazı $n, m$'ler için $\lVert f_n - f_m \rVert_p \ge \varepsilon$ ise, @prop:bsp-clarkson gereğince $\delta(\varepsilon) > 0$ olmak üzere, $\lVert \frac12 (f_n + f_m) \rVert_p \le 1 - \delta(\varepsilon)$ olur. Demek ki $(f_n)$ bir Cauchy dizisidir. $f$ limiti için $\lVert f \rVert_p \le 1$ ve $\varphi(f) = 1$, dolayısıyla $\lVert f \rVert_p = 1$ olur.
2. Gerçek $a, b$ için $t \mapsto |a + t b|^p$'nin türevi $p |a + t b|^{p - 1} \operatorname{sgn}(a + t b) \, b$'dir. $|t| \le 1$ için bunun mutlak değeri en çok $p (|a| + |b|)^{p - 1} |b|$'dir. $(|f| + |h|)^{p - 1} \in L^q$ olduğundan $(|f| + |h|)^{p - 1} |h|$ fonksiyonu Hölder eşitsizliği gereğince integrallenebilirdir. Ortalama değer teoremi ve baskın yakınsaklık gereğince $\int |f + t h|^p$'nin fark bölümleri $p \int |f|^{p - 1} \operatorname{sgn} f \, h$'ye yakınsar.
3. $G(t) = \lVert f + t h \rVert_p$ olsun. 2\. madde ve $G(0) = 1$ gereğince $G'(0) = \int |f|^{p - 1} \operatorname{sgn} f \, h = \int u_f h$ olur. $G(t) - 1 - t \varphi(h)$ fonksiyonu $\ge 0$'dır ve $t = 0$'da $0$'dır. Demek ki oradaki türevi $0$'dır ve $\varphi(h) = \int u_f h$ olur. Normu herhangi bir sayı olan $\varphi \ne 0$ için bunu $\varphi / \lVert \varphi \rVert$'ye uygulayın. Bu akıl yürütme $\sigma$-sonluluğu kullanmaz.
:::

::: solution exr:refl-helly
1. 1\. koşuldaki gibi bir $x$ ile $|\sum_i a_i c_i| = |(\sum_i a_i f_i)(x)| \le (M + \eta) \lVert \sum_i a_i f_i \rVert$ olur. $\eta \to 0$ alın.
2. $T$ dönüşümü $\mathbb{R}^n$ üzerine örtendir: öyle olmasaydı bir $a \ne 0$, $T(X)$'e ortogonal olurdu ve o zaman $\sum_i a_i f_i = 0$ olurdu. $T x_j = e_j$ olan $x_j$'ler seçin. $U$ kümesi dışbükeydir. $x$ açık yuvarda ise küçük $t$ için $x + \sum_j t_j x_j$ de açık yuvardadır ve $T$ onu $T x + t$'ye gönderir. Demek ki $U$ açıktır. $c \notin U$ ise $\mathbb{R}^n$ içinde @thm:hahn-separation-open, $u \in U$ için $\sum_i a_i u_i < \sum_i a_i c_i$ olan bir $a \ne 0$ verir. Sol tarafın $U$ üzerindeki supremumu $(M + \eta) \lVert \sum_i a_i f_i \rVert$'dir. 2\. koşulla birlikte $(M + \eta) \lVert \sum_i a_i f_i \rVert \le M \lVert \sum_i a_i f_i \rVert$, dolayısıyla $\sum_i a_i f_i = 0$ ve bağımsızlık gereğince $a = 0$ olur. Demek ki $c \in U$'dur.
3. Bütün $f_i = 0$ ise 2. koşul $c = 0$ verir ve $x = 0$ işe yarar. Değilse maksimal bir bağımsız $f_{i_1}, \dots, f_{i_r}$ alt ailesi seçin ve $f_j = \sum_l \lambda_{j l} f_{i_l}$ yazın. $a = e_j - \sum_l \lambda_{j l} e_{i_l}$ ile 2. koşul $c_j = \sum_l \lambda_{j l} c_{i_l}$ verir. O zaman alt aile için 2. maddenin $x$ vektörü, her $j$ için $f_j(x) = c_j$ eşitliğini sağlar.
:::

::: solution exr:refl-milman-pettis-seq
1. $\varepsilon > 0$ ve $\delta = \delta_X(\varepsilon) > 0$ olsun. $m \ge n$ için $f_n(x_m) = \Phi(f_n) = f_n(x_n)$, dolayısıyla $\lVert \frac12 (x_n + x_m) \rVert \ge \Phi(f_n)$ olur. $u = x_n / (1 + \frac1n)$ ve $v = x_m / (1 + \frac1n)$ vektörleri birim yuvardadır ve $\lVert \frac12 (u + v) \rVert \ge \Phi(f_n) / (1 + \frac1n)$ olur. Büyük $n$ için bu $> 1 - \delta$'dır, dolayısıyla $\lVert u - v \rVert < \varepsilon$ ve $\lVert x_n - x_m \rVert < 2 \varepsilon$ olur.
2. Şimdi $f_n(y_n) = \Phi(f_n) = f_n(x_n)$, dolayısıyla $\lVert \frac12 (x_n + y_n) \rVert \ge \Phi(f_n)$ olur. 1\. maddenin akıl yürütmesi büyük $n$ için $\lVert x_n - y_n \rVert < 2 \varepsilon$ verir. Buradan $y_n \to x$ ve $f(x) = \lim_n f(y_n) = \Phi(f)$ çıkar. $f$ keyfî olduğundan $\Phi = J x$ olur. Normu herhangi bir sayı olan bir $\Phi \ne 0$, normu $1$ olan bir elemanın $\lVert \Phi \rVert$ katıdır, dolayısıyla $J$ örtendir.
:::

::: solution exr:refl-strict-not-enough
1. $N(x) = (\sum_k 2^{-k} x_k^2)^{1/2}$ olsun. Bu, ağırlıklı bir iç çarpımın normudur ve $N(x) \le (\sum_k 2^{-k})^{1/2} \lVert x \rVert_\infty = \lVert x \rVert_\infty$ olur. Demek ki $|||\cdot|||$, iki sınırla birlikte, bir normdur.
2. $|||x||| = |||y||| = 1$ ve $|||x + y||| = 2$ olsun. $\lVert \cdot \rVert_\infty$ ve $N$ için olan iki üçgen eşitsizliği de eşitlik olmalıdır. $N$ için, $x \ne 0$ olduğundan, Cauchy-Schwarz eşitsizliğindeki eşitlik $\lambda \ge 0$ ile $y = \lambda x$ verir. O zaman $|||y||| = \lambda |||x|||$, $\lambda = 1$ verir, dolayısıyla $x = y$ olur.
3. 1\. madde gereğince özdeşlik dönüşümü, $(c_0, \lVert \cdot \rVert_\infty)$'dan $(c_0, |||\cdot|||)$ üzerine bir izomorfizmadır. @thm:refl-not-reflexive ve @prop:refl-isomorphic gereğince yeni uzay refleksif değildir. @thm:refl-milman-pettis gereğince düzgün dışbükey değildir.
:::

::: solution exr:refl-linfty-dual-hb
1. $\frac12$ sabiti $\frac12$ uzaklığındadır. $f$ sürekli, $v = f(\frac12)$ ve $\eta > 0$ olsun. Süreklilik gereğince $\frac12$'nin solundaki bir aralıkta $|1 - f| > |1 - v| - \eta$, sağındaki bir aralıkta ise $|f| > |v| - \eta$ olur. İki aralığın da ölçüsü pozitiftir. Demek ki $\lVert \mathbf{1}_{[0, 1/2]} - f \rVert_\infty \ge \max(|1 - v|, |v|) - \eta \ge \frac12 - \eta$ olur.
2. @prop:hahn-distance gereğince, $C[0, 1]$ üzerinde $\Theta = 0$, $\lVert \Theta \rVert \le 1$ ve $\Theta(\mathbf{1}_{[0, 1/2]}) = \frac12$ olan bir $\Theta \in L^\infty[0, 1]^*$ vardır.
3. $\Theta = \varphi_h$ olduğunu varsayın. O zaman her sürekli $f$ için $\int f h = 0$ olur. Her $\mathbf{1}_{[a, b]}$, $|f_n| \le 1$ olan sürekli $f_n$ fonksiyonlarının her noktadaki limitidir. Baskın yakınsaklık gereğince $\int_a^b h = 0$ olur. Demek ki her $x$ için $\int_0^x h = 0$'dır ve @thm:ldiff-ftc gereğince hemen her yerde $h = 0$ olur. O zaman $\varphi_h(\mathbf{1}_{[0, 1/2]}) = 0 \ne \frac12$ olur.
4. @prop:refl-linfty-dual ve @prop:refl-holder-norm gereğince $\lVert \Lambda - \varphi_h \rVert \le \lVert \Lambda \rVert + \lVert \varphi_h \rVert = 1 + \lVert h \rVert_1$ olur. $\eta > 0$ olsun ve baskın yakınsaklık gereğince $\int_0^c |h| < \eta$ olan bir $c \in (0, 1)$ seçin. $\lVert f \rVert_\infty \le 1$ olmak üzere $f = \mathbf{1}_{[0, c]} - \mathbf{1}_{(c, 1]} \operatorname{sgn} h$ olsun. $n > 1/c$ için $a_n(f) = 1$, dolayısıyla $\Lambda(f) = 1$ olur. Ayrıca $\int f h = \int_0^c h - \int_c^1 |h| \le 2 \eta - \lVert h \rVert_1$'dir. Demek ki $(\Lambda - \varphi_h)(f) \ge 1 + \lVert h \rVert_1 - 2 \eta$ olur. $\Lambda$'nın $L^1$'in görüntüsüne uzaklığı $1$'dir ve ona yalnızca $h = 0$'da ulaşılır. Bu, @prop:refl-linfty-dual önermesinin ikinci iddiasını yeniden ispatlar.
:::

::: solution exr:refl-small-p
1. $\varphi$, $0$'da süreklidir ve $\varphi(0) = 0$'dır. Demek ki bir $r > 0$ için, $d(f) = d(f - 0) < r$ olduğunda $|\varphi(f)| < 1$ olur.
2. $x \mapsto \int_0^x |f|^p$ fonksiyonu baskın yakınsaklık gereğince süreklidir ve $0$'dan $d(f)$'ye gider. Demek ki böyle bir $s$ vardır. $\varphi(f \mathbf{1}_{[0, s]}) + \varphi(f \mathbf{1}_{(s, 1]}) = 1$ olduğundan iki terimden biri en az $\frac12$'dir ve bu yarının iki katı $f_1$'dir. Değeri $d(2 f \mathbf{1}_A) = 2^p \cdot \frac12 d(f) = 2^{p - 1} d(f)$'dir.
3. $\varphi \ne 0$ olduğunu varsayın ve $\varphi(f) = 1$ olan bir $f$ seçin. 2\. maddeyi $f_k / \varphi(f_k)$'ye tekrar tekrar uygulayın. $\varphi(f_k) \ge 1$ olduğundan ona bölmek $d$'yi artırmaz, dolayısıyla $\varphi(f_k) \ge 1$ ve $d(f_k) \le 2^{k (p - 1)} d(f)$ olur. $p < 1$ olduğundan büyük $k$ için $d(f_k) < r$ olur; bu, 1. maddeyle çelişir. Bir norm için $\lVert 2 f \rVert = 2 \lVert f \rVert$ olurdu, ama $d(2 f) = 2^p d(f)$'dir. Ayrıca $\ne \{ 0 \}$ olan bir normlu uzayın, @thm:hahn-norming gereğince, $\ne 0$ olan fonksiyonelleri vardır.
:::

::: solution exr:refl-riesz1910
1. $c_i = |\Delta F_i|^{q - 1} \operatorname{sgn}(\Delta F_i) / (\Delta x_i)^{q - 1}$ ve $f = \sum_i c_i \mathbf{1}_{(x_{i - 1}, x_i]}$ olsun. Hemen her yerde $\mathbf{1}_{(x_{i - 1}, x_i]} = \mathbf{1}_{[0, x_i]} - \mathbf{1}_{[0, x_{i - 1}]}$ olduğundan $\varphi(f) = \sum_i c_i \Delta F_i = S$, yani soldaki toplamdır. $(q - 1) p = q$ ile $\lVert f \rVert_p^p = \sum_i |c_i|^p \Delta x_i = S$ olur. Demek ki $S \le \lVert \varphi \rVert S^{1/p}$ ve $S^{1/q} \le \lVert \varphi \rVert$'dir.
2. $(a_j, b_j)$, $[0, 1]$ içinde ayrık aralıklar olsun. Bir bölüntü elde etmek için aradaki boşlukları ekleyin. Öteki terimler $\ge 0$ olduğundan 1. madde, seçilen aralıklar üzerindeki toplamı sınırlar. $q/p = q - 1$ ile Hölder eşitsizliği şunu verir:
$$ \sum_j |\Delta F_j| = \sum_j \frac{|\Delta F_j|}{(\Delta x_j)^{1/p}} (\Delta x_j)^{1/p} \le \lVert \varphi \rVert \Big( \sum_j (b_j - a_j) \Big)^{1/p} . $$
Demek ki $F$ mutlak süreklidir.
3. $F(0) = \varphi(0) = 0$'dır, dolayısıyla @thm:ldiff-ftc gereğince $F(x) = \int_0^x g$ olur. $n$ düzeyindeki dyadik bölüntü üzerinde $D_n$, $\Delta F_i / \Delta x_i$'ye, yani $g$'nin aralık üzerindeki ortalamasına eşit olan basamak fonksiyonu olsun. $g$'nin bir $x$ Lebesgue noktasında, uzunluğu $2^{-n}$ olan $I \ni x$ dyadik aralığı $B(x, 2^{-n})$ içindedir, dolayısıyla $|D_n(x) - g(x)|$, en çok $|g - g(x)|$'in bu yuvar üzerindeki ortalamasının iki katıdır. Demek ki hemen her yerde $D_n \to g$ olur. 1\. madde gereğince $\int |D_n|^q \le \lVert \varphi \rVert^q$'dur ve Fatou lemması $\int |g|^q \le \lVert \varphi \rVert^q$ verir.
4. $\varphi(\mathbf{1}_{[0, x]}) = F(x) = \int \mathbf{1}_{[0, x]} g$'dir, dolayısıyla basamak fonksiyonları üzerinde $\varphi = \varphi_g$ olur. İkisi de $L^p$ üzerinde sınırlıdır ve basamak fonksiyonları yoğundur (@thm:lsp-dense). Demek ki $\varphi = \varphi_g$'dir.
:::

::: solution exr:refl-james1951
1. Sabit bir zincir için $x \mapsto (x_{k_i} - x_{k_{i + 1}})_i$, $\mathbb{R}^{n - 1}$ içine doğrusaldır ve değerinin Öklid normu bir yarı normdur. Yarı normların bir supremumu bir yarı normdur. $\lVert x \rVert = 0$ ise bütün $x_k$'ler eşittir ve $x_k \to 0$ olduğundan $x = 0$ olur. $k < m$ zinciri $|x_k - x_m| \le \lVert x \rVert$ verir ve $m \to \infty$, $|x_k| \le \lVert x \rVert$ verir. Her indis en çok iki karede görünür ve $(s - t)^2 \le 2 s^2 + 2 t^2$'dir. Demek ki toplam en çok $4 \lVert x \rVert_2^2$'dir.
2. Bir zincir boyunca $(s_n)_{k_i} - (s_n)_{k_{i + 1}}$, yalnızca zincirin $k_i \le n$'den $k_{i + 1} > n$'ye geçtiği yerde, en çok bir kez, $\ne 0$'dır ve o zaman $1$'dir. $(n, n + 1)$ zinciri $1$ verir. $s_m - s_n = e_{n + 1} + \dots + e_m$ için böyle en çok iki adım vardır ve $(n, n + 1, m + 1)$ zincirinde iki tane vardır.
3. $\Phi$ doğrusaldır ve 2. madde gereğince $|f(s_n)| \le \lVert f \rVert$, dolayısıyla $\lVert \Phi \rVert \le 1$ olur. $y \mapsto y_k$ koordinat fonksiyoneli 1. madde gereğince sınırlıdır. $\Phi = J x$ ise her $k$ için $x_k = \lim_n (s_n)_k = 1$ olur ve $x$ sıfır limitli bir dizi değildir.
4. 2\. madde gereğince $m \ne n$ için $\lVert s_m - s_n \rVert = \sqrt2$'dir. Demek ki hiçbir alt dizi bir Cauchy dizisi değildir.
:::
