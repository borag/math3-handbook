---
title: "Çözümler"
source: content/N7-functional-analysis/04-hahn-banach/solutions.md
source_hash: "7c166fa5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hahn-examples
1. $\lVert (t, t) \rVert_\infty = |t|$, dolayısıyla $\lVert f \rVert = 1$ olur. Bir genişleme, $a + b = 1$ olmak üzere $F(x, y) = a x + b y$'dir ve normu $|a| + |b|$'dir. Bu, ancak ve ancak $a, b \ge 0$ ise $1$'dir. Demek ki genişlemeler, $0 \le a \le 1$ olmak üzere $F = (a, 1 - a)$'dır, yani bütün bir doğru parçasıdır.
2. $\lVert (t, t) \rVert_1 = 2 |t|$, dolayısıyla $\lVert f \rVert = \frac12$ olur. $a + b = 1$ olan bir $F = (a, b)$ genişlemesinin normu $\max(|a|, |b|) \ge \frac12 (a + b) = \frac12$'dir ve eşitlik yalnızca $a = b = \frac12$ için sağlanır. Demek ki genişleme tektir.
3. $L = \lim x$ olsun. $L \ge 0$ ise çift $k$'ler boyunca $|x_k - y_k| = |x_k + 1| \to L + 1 \ge 1$ olur. $L < 0$ ise tek $k$'ler boyunca $|x_k - y_k| = |x_k - 1| \to 1 - L > 1$ olur. İki durumda da $\lVert x - y \rVert_\infty \ge 1$'dir.
:::

::: answer chk:hahn-analytic
1. $|x| + 2|y|$ bir normdur, dolayısıyla alt doğrusaldır. $\max(x, 0)$, iki doğrusal dönüşümün maksimumu olduğundan alt doğrusaldır. $x^2 + y^2$ alt doğrusal değildir, çünkü $(x, y)$'yi iki katına çıkarmak onu $4$ ile çarpar. $|x - y| - x$, bir yarı norm ile bir doğrusal dönüşümün toplamı olduğundan alt doğrusaldır.
2. $p(t, 0) = \max(t, 0)$'dır. $\varphi t \le \max(t, 0)$ sınırı $t > 0$ için $\varphi \le 1$, $t < 0$ için $\varphi \ge 0$ verir. Demek ki $0 \le \varphi \le 1$'dir. $\varphi = \frac12$ için, $t = 1$'de $b = \inf_t (\max(t, 1) - \frac{t}{2}) = \frac12$ ve $t = -1$'de $a = \sup_t (\frac{t}{2} - \max(t, -1)) = \frac12$ olur. Demek ki tek değer $c = \frac12$'dir ve $F(x, y) = \frac12 (x + y)$ olur.
3. $N_1$ birleşiminin bir alt uzay ve $g_1$'in iyi tanımlı olduğunu göstermek için. Bir zincirin iki çifti karşılaştırılabilirdir, dolayısıyla $N_1$'in iki vektörü zincirin bir alt uzayında birlikte bulunur ve iki çift ortak bir noktada aynı değeri verir.
:::

::: answer chk:hahn-normed
1. Dual norm $\lVert \cdot \rVert_1$'dir. $x_0 = (1, 1)$ için $|a| + |b| = 1$ ve $a + b = 1$ gerekir, dolayısıyla normlayan fonksiyoneller, $0 \le a \le 1$ olmak üzere $(a, 1 - a)$'dır. $x_0 = (1, 0)$ için $a = 1$, dolayısıyla $b = 0$ gerekir ve $(1, 0)$ tek normlayan fonksiyoneldir.
2. Yalnızca sonlu sayıda $a_k \ne 0$ terimi olan $a$'lar için ve bunların hepsi için. Böyle bir $a$ için, $a_k$'lerin işaretleri $\varphi_a(x) = \lVert a \rVert_1$ olan bir $x \in c_0$ oluşturur. Sonsuz çoklukta $a_k \ne 0$ ise $\pm \lVert a \rVert_1$ değeri, bütün bu $k$'ler için tek bir işaretle $x_k = \pm \operatorname{sgn} a_k$ olmasını gerektirir ve bu $x$, $c_0$ içinde değildir.
3. $M \subseteq \overline{M}$, $(\overline{M})^0 \subseteq M^0$ verir. $M$ üzerinde $0$ olan sınırlı bir $f$, süreklilik gereğince $\overline{M}$ üzerinde $0$'dır. Demek ki $M^0 \subseteq (\overline{M})^0$ olur.
:::

::: answer chk:hahn-bidual
1. $J$ özdeşliktir. $J x$ fonksiyoneli $a \in X^*$'ı $\langle a, x \rangle$'e gönderir, dolayısıyla eşleşmede $x$ vektörüyle verilir ve normu $\lVert x \rVert_1$'dir.
2. $\Phi(\varphi_a) = \sum_k a_k k/(k + 1)$. $x \in c_0$ olmak üzere $\Phi = J x$ ise $x_k = \Phi(\varphi_{e_k}) = k/(k + 1)$ olur. Bu dizi $1$'e yakınsar, dolayısıyla $c_0$ içinde değildir.
3. $X^*$ duali tamdır, dolayısıyla $X^{**}$ bir Banach uzayıdır (@prop:bop-dual-complete). @prop:hahn-bidual-isometry gereğince $J$, $X$'ten $J(X)$ üzerine bir izometridir. $X$ tam ise $J(X)$ tamdır, dolayısıyla $X^{**}$ içinde kapalıdır. $J(X)$ kapalı ise bir Banach uzayının kapalı bir alt kümesi olarak tamdır. $X$ içindeki bir $(x_n)$ Cauchy dizisi, bir $J x$'e yakınsayan $(J x_n)$ Cauchy dizisini verir. O zaman $\lVert x_n - x \rVert = \lVert J x_n - J x \rVert \to 0$, dolayısıyla $X$ tamdır.
:::

::: answer chk:hahn-minkowski
1. Daire için, ancak ve ancak $\lVert x \rVert_2 \le 2 t$ ise $x \in t C$ olur, dolayısıyla $p_C(x) = \lVert x \rVert_2/2$'dir. Yarı düzlem için, ancak ve ancak $x < t$ ise $(x, y) \in t C$ olur, dolayısıyla $p_C(x, y) = \max(x, 0)$'dır. Bu $p_C$, $x \le 0$ yarı düzlemi üzerinde $0$'dır.
2. $p_C(-2, 3) = \max(2, -3, 1) = 2$. Işın $C$'den, $x = -1$ kenarı üzerindeki $(-2, 3)/2 = (-1, \frac32)$ noktasında çıkar.
3. $0$ merkezli ve $\frac12$ yarıçaplı daireyi içerir, dolayısıyla yutucudur. Dengeli değildir: $(1.2, 0)$ içindedir, ama $(-1.2, 0)$ içinde değildir.
:::

::: answer chk:hahn-separation
1. Açık birim dairede $2 x + y < \sqrt5$'tir ve $\sqrt5$ supremumdur. $(2, 1)$ noktasında değer $5$'tir. Demek ki doğru, $\sqrt5 \le c \le 5$ için ayırır.
2. $\mathbb{R}$'nin boş olmayan kapalı dışbükey alt kümeleri kapalı aralıklardır. $A$ ve $B$ ayrık ise biri ötekinin solundadır; $\alpha = \sup A$ ve $\beta = \inf B$ olmak üzere, diyelim ki $A \subseteq (-\infty, \alpha]$ ve $B \subseteq [\beta, \infty)$ olsun. O zaman $\alpha \in A$ ve $\beta \in B$, dolayısıyla $\alpha < \beta$ olur ve $c = \frac12 (\alpha + \beta)$ kesin olarak ayırır. $\mathbb{R}^2$ içinde, @fig:hahn-strict içindeki sağ resmin iki kümesi, yani $x y \ge 1$ ve $x > 0$ olan küme ile $y \le 0$ yarı düzlemi, kesin olarak ayrılamaz.
3. $B$ üzerinde $A$'ya uzaklığın bir $2 \delta > 0$ minimumunu bulmak için. Kompaktlık olmadan infimum, @fig:hahn-strict içindeki sağ resimdeki gibi, $0$ olabilir.
:::

::: answer chk:hahn-banach-limit
1. $n$ terimlik bir pencerenin $2^i < 2^{i+1} < \dots < 2^{i+m-1}$ kuvvetlerini içerdiğini varsayın. O zaman $2^i (2^{m-1} - 1) \le n - 1$, dolayısıyla $2^{m-1} \le n$ ve $m \le 1 + \log_2 n$ olur. @ex:hahn-squares örneğindeki gibi, her $n$ için $0 \le L(x) \le (1 + \log_2 n)/n$, dolayısıyla $L(x) = 0$ olur.
2. Hayır. $x$, @ex:hahn-squares örneğindeki dizi ve $y = -x$ olsun. O zaman $\limsup x_k = 1$ olur; $y \le 0$ ve tam kare olmayan her $k$ için $y_k = 0$ olduğundan $\limsup y_k = 0$ olur. Ama $x + y = 0$, dolayısıyla $\limsup (x_k + y_k) = 0 \ne 1$'dir.
3. $x - y$'nin yalnızca sonlu sayıda $\ne 0$ terimi vardır, dolayısıyla $c_0$ içindedir ve @thm:hahn-banach-limit-exists gereğince $L(x - y) = 0$ olur.
:::

::: answer chk:hahn-link-c4
1. $K = \{ A x : x \ge 0 \}$ konisi kapalı ve dışbükeydir ve $b \notin K$'dir. @cor:hahn-closed-convex, $\sup_{z \in K} \langle y, z \rangle < \langle y, b \rangle$ olan bir $y$ verir. $K$, $0$'ı içeren bir koni olduğundan supremum $0$'dır. Demek ki her $x \ge 0$ için $\langle A^T y, x \rangle \le 0$, yani $A^T y \le 0$ ve $\langle y, b \rangle > 0$ olur. $-y$ vektörü, Farkas lemmasının öteki sistemini çözer.
2. $T$'nin görüntü kümesi, yalnızca sonlu sayıda $\ne 0$ terimi olan her diziyi içerir, dolayısıyla $\ell^2$ içinde yoğundur. Ama $T x = b$, $x = \mathbf{1}$ olmasını zorunlu kıldığından $b = (1/k)_k$ dizisini içermez. Demek ki görüntü kümesi kapalı değildir.
3. $\mathbb{R}^n$ içinde hayır. Boş olmayan dışbükey bir kümenin, afin germesine göre iç noktaları vardır ve C4, boş olmayan, ayrık ve dışbükey herhangi iki kümeyi ayırır (@prop:cvxs-disjoint-separation). Sonsuz boyutta, @ex:hahn-dense-subspace örneğinin gösterdiği gibi, bu koşul gereklidir.
:::

## Alıştırmalar

::: solution exr:hahn-extensions-r3
$\lVert \cdot \rVert_1$ için $\lVert (t, t, 0) \rVert_1 = 2 |t|$, dolayısıyla $\lVert f \rVert = \frac12$ olur. Bir $F = (\alpha, \beta, \gamma)$ genişlemesi için $\alpha + \beta = 1$'dir ve norm $\max(|\alpha|, |\beta|, |\gamma|) \ge \frac12 (\alpha + \beta) = \frac12$'dir. Eşitlik, ancak ve ancak $\alpha = \beta = \frac12$ ve $|\gamma| \le \frac12$ ise sağlanır. $p = \frac12 \lVert \cdot \rVert_1$ ve $x_0 = (0, 0, 1)$ ile @prop:hahn-one-step, $b = \inf_t (|t| + \frac12 - t) = \frac12$ ve $a = \sup_t (t - |t| - \frac12) = -\frac12$ verir. Demek ki $[-\frac12, \frac12]$ aralığı, izin verilen $c = F(x_0) = \gamma$ değerlerinin kümesidir.

$\lVert \cdot \rVert_2$ için $\lVert f \rVert = 1/\sqrt2$'dir. Bir $F = (\alpha, \beta, \gamma)$ genişlemesi için $\alpha + \beta = 1$ ve $\alpha^2 + \beta^2 + \gamma^2 \ge \frac12 (\alpha + \beta)^2 = \frac12$ olur ve eşitlik yalnızca $\alpha = \beta = \frac12$ ve $\gamma = 0$ için sağlanır. Demek ki $(\frac12, \frac12, 0)$ genişlemesi tektir.
:::

::: solution exr:hahn-gauge-square
Kare, $\lVert \cdot \rVert_\infty$ normunun kapalı birim yuvarıdır, dolayısıyla @prop:hahn-gauge önermesinin 5. maddesi gereğince ölçeri $\lVert \cdot \rVert_\infty$'dur. Kutu için $t C$, $-t \le x \le 2 t$ ve $-3 t \le y \le t$ ile verilir. Demek ki $p_C(x, y) = \max(-x, x/2, -y/3, y)$ olur. Değerler $p_C(4, 0) = 2$, $p_C(-1, -1) = 1$ ve $p_C(1, 2) = 2$'dir. $p_C(-4, 0) = 4 \ne p_C(4, 0)$ olduğundan bir yarı norm değildir.
:::

::: solution exr:hahn-banach-limit-alternating
$x + S^* x = \mathbf{1}$, dolayısıyla $L(x) + L(S^* x) = 1$ olur ve $L(S^* x) = L(x)$, $L(x) = \frac12$ verir. $y$ için $S^* y = -y$, dolayısıyla $L(y) = L(S^* y) = -L(y)$ ve $L(y) = 0$ olur.
:::

::: solution exr:hahn-sublinear-check
1. Alt doğrusaldır: $\sup_k (x_k + y_k) \le \sup_k x_k + \sup_k y_k$ ve $t \ge 0$ için $\sup_k t x_k = t \sup_k x_k$ olur.
2. Alt doğrusal değildir. $x = (0, 1, 1, 1, \ldots)$ ve $y = (1, 0, 1, 1, \ldots)$ için $p(x) = p(y) = 0$, ama $p(x + y) = 1$ olur.
3. $\limsup_k |x_k|$ yarı normu ile $x_1$ doğrusal dönüşümünün toplamı olduğundan alt doğrusaldır.
4. Alt doğrusal değildir. Her alt doğrusal $p$ için $p(x) + p(-x) \ge p(0) = 0$ olur, ama burada $p(e_2) + p(-e_2) = -2$'dir.
5. Bir yarı norm olduğundan alt doğrusaldır. En çok $\lVert x \rVert_\infty$ olduğundan sonludur.
:::

::: solution exr:hahn-complex-real
1. $(2 + i)(x + i y) = (2x - y) + i (x + 2y)$, dolayısıyla $u(x, y) = 2x - y$ olur. $i z = -y + i x$ olduğundan $u(i z) = -2y - x$ ve $u(z) - i u(i z) = (2x - y) + i (x + 2y) = f(z)$ olur.
2. $|u(x)| \le |f(x)|$, $\lVert u \rVert \le \lVert f \rVert$ verir. $f(x) = |f(x)| e^{i \theta}$ yazın. @thm:hahn-complex teoreminin ispatındaki gibi $|f(x)| = f(e^{-i \theta} x) = u(e^{-i \theta} x) \le \lVert u \rVert \lVert x \rVert$ olur. Demek ki $\lVert f \rVert \le \lVert u \rVert$'dur. 1\. maddede $\lVert f \rVert = |2 + i| = \sqrt5$'tir ve Öklid normlu $\mathbb{R}^2$ üzerinde $u$'nun normu $\lVert (2, -1) \rVert_2 = \sqrt5$'tir.
3. $X$ karmaşık bir normlu uzay olsun. $M$ bir alt uzay ve $f \in M^*$ ise @thm:hahn-complex teoremini $p(x) = \lVert f \rVert \lVert x \rVert$ yarı normuyla uygulayın. Teorem, $|F| \le p$, dolayısıyla $\lVert F \rVert = \lVert f \rVert$ olan bir $F$ verir. $x_0 \ne 0$ için $\mathbb{C} x_0$ üzerinde $g(\lambda x_0) = \lambda \lVert x_0 \rVert$ olsun. O zaman $|g(\lambda x_0)| = \lVert \lambda x_0 \rVert$, dolayısıyla $\lVert g \rVert = 1$ olur ve $f$ genişlemesi için $\lVert f \rVert = 1$ ve $f(x_0) = \lVert x_0 \rVert$ olur.
:::

::: solution exr:hahn-dual-separable-apps
1. $(\ell^\infty)^*$ ayrılabilir olsaydı @prop:hahn-dual-separable gereğince $\ell^\infty$ ayrılabilir olurdu. Bu, @prop:bsp-ellinfty-nonseparable önermesiyle çelişir.
2. $|u(s) - u(t)| \le 2 \lVert u \rVert_\infty$, dolayısıyla $\lVert \delta_s - \delta_t \rVert \le 2$ olur. $\lVert u \rVert_\infty = 1$, $u(s) = 1$ ve $u(t) = -1$ olan sürekli bir $u$ eşitliği verir. $\delta_t$ merkezli ve $1$ yarıçaplı açık yuvarlar ayrıktır ve bunlardan sayılamaz çoklukta vardır. $C[0, 1]^*$'ın yoğun bir alt kümesi her yuvarla kesişir, dolayısıyla sayılamazdır. Ama $C[0, 1]$, rasyonel katsayılı polinomlar yoluyla, ayrılabilirdir. Demek ki @prop:hahn-dual-separable önermesinin karşıtı yine bozulur.
3. İzometrik olarak $(\ell^1)^* = \ell^\infty$'dur, dolayısıyla $(\ell^1)^{**}$, 1. madde gereğince ayrılabilir olmayan $(\ell^\infty)^*$'a izometriktir. $J(\ell^1)$ görüntüsü $\ell^1$'e izometriktir, dolayısıyla ayrılabilirdir. Buradan $J(\ell^1) \ne (\ell^1)^{**}$ çıkar.
:::

::: solution exr:hahn-distance-plane
1. $M = \ker f$ olsun ve $f(x_1) = 1$ olan bir $x_1$ seçin. $g \in M^0$ ve $x \in X$ için $x - f(x) x_1 \in M$, dolayısıyla $g(x) = g(x_1) f(x)$ olur. Demek ki $M^0 = \{ \lambda f \}$'dir ve $\lVert \lambda f \rVert \le 1$, $|\lambda| \le 1/\lVert f \rVert$ demektir. @prop:hahn-distance gereğince $\operatorname{dist}(x_0, M) = \max \lambda f(x_0) = |f(x_0)|/\lVert f \rVert$ olur.
2. $f(x_0) = 5$'tir. $\lVert \cdot \rVert_1$, $\lVert \cdot \rVert_2$ ve $\lVert \cdot \rVert_\infty$ için $f = (1, 2)$'nin dual normları $\lVert (1, 2) \rVert_\infty = 2$, $\lVert (1, 2) \rVert_2 = \sqrt5$ ve $\lVert (1, 2) \rVert_1 = 3$'tür. Demek ki uzaklıklar $\frac52$, $\sqrt5$ ve $\frac53$'tür.
3. $\lVert \cdot \rVert_1$ için: $x_0 - (3, -\frac32) = (0, \frac52)$ olduğundan $(3, -\frac32)$. $\lVert \cdot \rVert_2$ için: $x_0 - (2, -1) = (1, 2)$'nin uzunluğu $\sqrt5$ olduğundan $(2, -1)$. $\lVert \cdot \rVert_\infty$ için: $x_0 - (\frac43, -\frac23) = (\frac53, \frac53)$ olduğundan $(\frac43, -\frac23)$. Üç noktanın her biri doğrunun üzerindedir.
:::

::: solution exr:hahn-banach-limit-periodic
1. Her $0, 1, 2$ bloğu döndüğünden $x + S^* x + (S^*)^2 x = 3 \cdot \mathbf{1}$ olur. Demek ki $3 L(x) = 3$ ve $L(x) = 1$'dir.
2. $\sum_{j < n} (S^*)^j x = (x_1 + \dots + x_n) \mathbf{1}$, dolayısıyla $n L(x) = x_1 + \dots + x_n$ olur.
3. $x = (1, 0, 1, 0, \ldots)$ ve $y = S^* x = (0, 1, 0, 1, \ldots)$ olsun. O zaman $x y = 0$, dolayısıyla $L(x y) = 0$ olur, oysa 2. madde gereğince $L(x) L(y) = \frac14$'tür.
:::

::: solution exr:hahn-unique-strictly-convex
1. $f$, bir $M$ alt uzayı üzerinde sınırlı bir fonksiyonel olsun. $f = 0$ ise normu $0$ olan tek genişleme $0$'dır. Değilse $\lVert f \rVert = 1$ varsayabiliriz. $F_1 \ne F_2$, normu $1$ olan genişlemeler olsun. O zaman $G = \frac12 (F_1 + F_2)$, $f$'yi genişletir, dolayısıyla $\lVert G \rVert \ge 1$ olur. Ama $X^*$ kesin dışbükeydir, dolayısıyla $\lVert G \rVert < 1$ olur. Bu bir çelişkidir.
2. $(\ell^p)^*$, $1 < q < \infty$ olmak üzere $\ell^q$'ya izometriktir (@thm:bop-dual-ellp). @prop:bsp-clarkson gereğince $\ell^q$ düzgün dışbükeydir, dolayısıyla kesin dışbükeydir. 1\. madde uygulanır.
3. $\lVert \varphi_b \rVert = \lVert b \rVert_\infty$ olduğundan (@thm:bop-dual-ell1) genişlemeler, $b \in \ell^\infty$, $b_1 = 1$ ve $k \ge 2$ için $|b_k| \le 1$ olan $\varphi_b$'lerdir. Bunlardan sonsuz çoklukta vardır.
:::

::: solution exr:hahn-projection-norm
1. $f$, $x_0$ için bir normlayan fonksiyonel (@thm:hahn-norming) ve $P x = f(x) x_0/\lVert x_0 \rVert$ olsun. O zaman $P x_0 = x_0$, dolayısıyla görüntü kümesi $\mathbb{R} x_0$ olmak üzere $P^2 = P$ olur. Ayrıca $\lVert P x \rVert = |f(x)| \le \lVert x \rVert$ ve $\lVert P x_0 \rVert = \lVert x_0 \rVert$'dır. Demek ki $\lVert P \rVert = 1$ olur.
2. $\lVert x_0 \rVert_\infty = 1$'dir ve $\delta_1(u) = u(1)$ için $\lVert \delta_1 \rVert = 1$ ve $\delta_1(x_0) = 1$'dir. Demek ki $P u = u(1) \, t$, normu $1$ olan bir izdüşümdür.
3. $g(u) = 2 \int_0^1 u$ için $g(x_0) = 1$, dolayısıyla görüntü kümesi $\mathbb{R} x_0$ olmak üzere $P^2 = P$ olur. O zaman $\lVert P u \rVert_\infty = 2 |\int_0^1 u| \le 2 \lVert u \rVert_\infty$'dur ve $u = 1$ için eşitlik sağlanır. Demek ki $\lVert P \rVert = 2$ olur.
:::

::: solution exr:hahn-compute
1. `Gauge`, $p_C(3, 3) = 2.25$, $p_C(-2, 0) = 2$, $p_C(1, 1) = 0.75$ ve $p_C(0, -3) = 2$ verdi. $(1, 1)$ noktasında elle: beş kenar $(a_i, b_i) = ((2, 1), 4)$, $((-1, 2), 3)$, $((-2, 0), 2)$, $((-1, -2), 3)$ ve $((2, -1), 4)$ verir. $(1, 1)$ noktasındaki oranlar $\frac34$, $\frac13$, $-1$, $-1$ ve $\frac14$'tür ve en büyüğü $\frac34$'tür.
2. Altı $\pm e_i$ vektörüyle `OneStep`, $x_0 = e_3$ için $[0, 0]$, $x_0 = e_1$ için $[0, 1]$ aralığını verdi. Normu $1$ olan bir $F = (a, b, c)$ genişlemesi için $a + b = 1$ ve $|a| + |b| + |c| = 1$'dir. Demek ki $c = 0$ ve $a, b \ge 0$'dır: genişlemeler, $0 \le a \le 1$ olmak üzere $(a, 1 - a, 0)$'dır ve bu iki aralıkla da uyuşur.
3. `Separate`, $z = (-2, -1)$ ve $c = -8.5$ verdi. Demek ki $f(x, y) = -2x - y$ ve doğru $2x + y = 8.5$'tir. $P$ üzerinde $2x + y$'nin değerleri en çok $6$, $Q$ üzerinde en az $11$'dir. Örtüler arasındaki uzaklık $\lvert z \rvert = \sqrt5 = 5/\lVert (2, 1) \rVert_2$'dir. $Q$'ya $(2, 1)$ eklendikten sonra program örtülerin kesiştiğini bildirir. Gerçekten, $(2, 1) = \frac13 (3, 0) + \frac12 (2, 2) + \frac16 (0, 0)$, $P$'nin örtüsündedir.
:::

::: solution exr:hahn-lean
Mathlib'de `exists_dual_vector`, @thm:hahn-norming teoreminin 2. maddesidir. İspatı, aynı normlu genişleme olan `exists_extension_norm_eq`'i kullanır. İki nokta için onu `x - y`'ye uygulayın.

```lean
import Mathlib.Analysis.Normed.Module.HahnBanach

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]

example (x : E) (hx : x ≠ 0) : ∃ g : StrongDual ℝ E, ‖g‖ = 1 ∧ g x = ‖x‖ :=
  exists_dual_vector ℝ x (norm_ne_zero_iff.mpr hx)

example (x y : E) (h : x ≠ y) : ∃ g : StrongDual ℝ E, g x ≠ g y := by
  obtain ⟨g, -, hg⟩ := exists_dual_vector ℝ (x - y) (norm_ne_zero_iff.mpr (sub_ne_zero.mpr h))
  refine ⟨g, fun hxy => ?_⟩
  have h0 : g (x - y) = 0 := by rw [map_sub, hxy, sub_self]
  rw [hg] at h0
  exact h (sub_eq_zero.mp (norm_eq_zero.mp h0))
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

::: solution exr:hahn-minimal-sublinear
1. $f(m) \ge -p(-m)$ ve $p(-m) \le p(-x) + p(x - m)$ eşitsizliklerinden $p(x - m) + f(m) \ge -p(-x)$ elde ederiz, dolayısıyla $p'$ gerçektir. $s > 0$ için $m = s m'$ yerine koyması $p'(s x) = s \, p'(x)$ verir ve $p'(0) = 0$'dır. $m_1, m_2 \in M$ için şu geçerlidir:
$$ p(x + y - m_1 - m_2) + f(m_1 + m_2) \le \big( p(x - m_1) + f(m_1) \big) + \big( p(y - m_2) + f(m_2) \big) , $$
ve infimum $p'(x + y) \le p'(x) + p'(y)$ verir. $m = 0$ seçimi $p' \le p$ verir. $m' \in M$ için $p(m' - m) + f(m) \ge f(m' - m) + f(m) = f(m')$ olur ve $m = m'$, $f(m')$ değerini verir. Demek ki $M$ üzerinde $p' = f$ olur. $F \le p'$ olan doğrusal bir $F$ için $M$ üzerinde $F \le f$ olur ve $F(-m) \le f(-m)$, $F \ge f$ verir. Demek ki $M$ üzerinde $F = f$ olur.
2. $\mathcal{C}$, $q \le p'$ olan alt doğrusal $q$'lardan oluşan bir zincir ve $q_0 = \inf_{\mathcal{C}} q$ olsun. Her $q$ için $q(x) \ge -q(-x) \ge -p'(-x)$'tir, dolayısıyla $q_0$ gerçektir. Pozitif homojendir. $x, y$ ve $\varepsilon > 0$ için $q_1(x) < q_0(x) + \varepsilon$ ve $q_2(y) < q_0(y) + \varepsilon$ olan $q_1, q_2 \in \mathcal{C}$ seçin ve $q$ ikisinin küçüğü olsun. O zaman $q_0(x + y) \le q(x) + q(y) < q_0(x) + q_0(y) + 2 \varepsilon$ olur. Demek ki $q_0$ ailenin içinde bir alt sınırdır ve Zorn lemması minimal bir $q$ verir.
3. $q(y + t x_0) \ge t q(x_0) - q(-y)$ olduğundan $q_1$ gerçektir. Pozitif homojenlik $t = s t'$ ile çıkar. $y, z$ ve $t, u \ge 0$ için şu geçerlidir:
$$ q(y + z + (t + u) x_0) - (t + u) q(x_0) \le \big( q(y + t x_0) - t q(x_0) \big) + \big( q(z + u x_0) - u q(x_0) \big) , $$
dolayısıyla $q_1$ alt toplamsaldır. $t = 0$ seçimi $q_1 \le q$ verir. Minimallik gereğince $q_1 = q$ olur. $t = 1$ seçimi $q(-x_0) = q_1(-x_0) \le q(0) - q(x_0) = -q(x_0)$ verir. $q(x_0) + q(-x_0) \ge q(0) = 0$ ile birlikte eşitlik sağlanır.
4. 3\. madde gereğince her $x$ için $q(-x) = -q(x)$'tir. Demek ki $q(x + y) = -q(-x - y) \ge -q(-x) - q(-y) = q(x) + q(y)$ olur ve $q$ toplamsaldır. $t \ge 0$ için $q(t x) = t q(x)$ ve $q(-x) = -q(x)$ ile birlikte $q$ doğrusaldır. O zaman $F = q$, $F \le p' \le p$ olan doğrusal bir fonksiyoneldir ve 1. madde gereğince $f$'yi genişletir.
:::

::: solution exr:hahn-hilbert-strict
1. $B$ ve $A$ dışbükey olduğundan $K$ dışbükeydir. $b_n - a_n \to k$ olsun. $B$ kompakt olduğundan $(b_n)$'nin bir alt dizisi bir $b \in B$'ye yakınsar. Bu alt dizi boyunca $a_n \to b - k$ olur ve $A$ kapalı olduğundan $b - k \in A$'dır. Demek ki $k = b - (b - k) \in K$ olur. $A \cap B = \emptyset$ olduğundan $0 \notin K$'dir.
2. $k \in K$ ve $0 < \lambda \le 1$ için $z + \lambda (k - z)$ noktası $K$ içindedir. Demek ki $\lVert z + \lambda (k - z) \rVert^2 \ge \lVert z \rVert^2$, yani $2 \lambda \langle z, k - z \rangle + \lambda^2 \lVert k - z \rVert^2 \ge 0$ olur. $\lambda$'ya bölüp $\lambda \to 0$ alarak $\langle z, k \rangle \ge \lVert z \rVert^2$ elde edin.
3. $a \in A$ ve $b \in B$ için $f(b) - f(a) = \langle z, b - a \rangle \ge \lVert z \rVert^2 > 0$ olur. Demek ki $\inf_B f - \sup_A f \ge \lVert z \rVert^2$'dir. $z = b_0 - a_0$ ise $f(b_0) - f(a_0) = \lVert z \rVert^2$, dolayısıyla eşitlik sağlanır. İspat, $H$'nin tamlığını @thm:bsp-nearest-point yoluyla kullanır ve Hahn-Banach teoremini kullanmaz.
:::

::: solution exr:hahn-ellinfty-annihilator
1. $c_0$ kapalıdır ve @ex:hahn-dist-c0 gereğince $\operatorname{dist}(\mathbf{1}, c_0) = 1$'dir. @prop:hahn-distance gereğince $\lVert g \rVert \le 1$ ve $g(\mathbf{1}) = 1$ olan bir $g \in c_0^0$ vardır. O zaman $\lVert g \rVert \ge g(\mathbf{1})/\lVert \mathbf{1} \rVert_\infty = 1$ olur.
2. Her $k$ için $g(e_k) = 0$'dır. $g = \varphi_b$ ise her $k$ için $b_k = 0$, dolayısıyla $g = 0$ olur ve bu $g(\mathbf{1}) = 1$ ile çelişir.
3. Her $n$ için, $b_1, \dots, b_n$'nin işaretlerinden oluşan ve sıfırlarla devam eden $x$ dizisinde $\lVert x \rVert_\infty \le 1$ ve $f(x) = \sum_{k \le n} |b_k|$ olur. Demek ki $\sum_{k \le n} |b_k| \le \lVert f \rVert$ ve $b \in \ell^1$'dir. $h = f - \varphi_b$ fonksiyoneli her $e_k$'de, dolayısıyla $c_{00}$ üzerinde ve dolayısıyla kapanışı olan $c_0$ üzerinde $0$'dır. $\varphi_b + h = \varphi_{b'} + h'$ ise $e_k$'lerdeki değerler $b = b'$ verir ve o zaman $h = h'$ olur.
:::

::: solution exr:hahn-separable-dominated
1. $p(x) \le p(y) + p(x - y) \le p(y) + C \lVert x - y \rVert$ olur ve $x$ ile $y$'nin yerleri değiştirildiğinde de aynısı geçerlidir.
2. $(x_n)$ yoğun olsun ve @prop:hahn-separable-case önermesinin ispatındaki gibi, her adımda $c = b$ ile, $f$'yi adım adım $M_n = M_{n-1} + \mathbb{R} x_n$'ye genişletin. $D$ birleşimi, üzerinde doğrusal bir $F_0 \le p$ bulunan yoğun bir alt uzaydır. O zaman $|F_0(x)| \le \max(p(x), p(-x)) \le C \lVert x \rVert$ olur, dolayısıyla Kısım 4.1 gereğince $F_0$'ın $X$'e sınırlı bir $F$ genişlemesi vardır. $x \in X$ için $d_j \to x$ olan $d_j \in D$ seçin. O zaman $F(d_j) \le p(d_j)$'dir ve 1. madde gereğince iki taraf da süreklidir. Demek ki $F(x) \le p(x)$ olur.
3. Yanıt, her $k$ için $a_k \ge 0$ ve $\sum_k a_k \le 1$ olan $\varphi_a$'ların kümesidir. Gerçekten, $F = \varphi_a \le p$, $x = -e_k$ ile $-a_k \le 0$ ve $x = e_1 + \dots + e_n$ ile $\sum_{k \le n} a_k \le 1$ verir. Tersine, $x_k \to 0$ olduğundan her $x \in c_0$ için $\sup_k x_k \ge 0$'dır. Demek ki $\sum_k a_k x_k \le (\sum_k a_k) \sup_k x_k \le \sup_k x_k$ olur.
:::

::: solution exr:hahn-moments-1927
1. $|\sum_i a_i c_i| = |f(\sum_i a_i x_i)| \le K \lVert \sum_i a_i x_i \rVert$.
2. $N$, $x_i$'lerin germesi ve $g(\sum_i a_i x_i) = \sum_i a_i c_i$ olsun. $\sum_i a_i x_i = \sum_i a'_i x_i$ ise $a_i - a'_i$ ile koşul $\sum_i a_i c_i = \sum_i a'_i c_i$ verir. Demek ki $g$ iyi tanımlıdır. Doğrusaldır ve $|g(y)| \le K \lVert y \rVert$ olur. @thm:hahn-norming gereğince bunun, $\lVert f \rVert \le K$ olan bir $f \in X^*$ genişlemesi vardır ve $f(x_i) = c_i$ olur.
3. Koşul, bütün $a$ ve $b$ için $|a + b c| \le \max_t |a + b t| = \max(|a|, |a + b|)$ olduğunu söyler. $(a, b) = (0, 1)$ durumu $|c| \le 1$, $(1, -1)$ durumu $|1 - c| \le 1$ verir. Demek ki $0 \le c \le 1$'dir. Tersine, $0 \le c \le 1$ için $f = \delta_c$'de $\lVert f \rVert = 1$, $f(1) = 1$ ve $f(t) = c$ olur. Demek ki yanıt $[0, 1]$'dir.
4. $a = (0, 1, -1)$ alın, dolayısıyla $\sum_i a_i x_i = t - t^2$ ve $\lVert t - t^2 \rVert_\infty = \frac14$ olur. Koşul $|\frac12 - 0| \le \frac14$ gerektirir ve bu yanlıştır. 1\. madde gereğince böyle bir $f$ yoktur.
:::

::: solution exr:hahn-invariant-mean-1923
1. Her ortalama en az $\inf f$'dir, dolayısıyla $p(f)$ gerçektir ve $n = 1$, $a_1 = 0$, $p(f) \le \sup f$ verir. $t \ge 0$ için homojenlik açıktır. $\varepsilon > 0$ olsun; $f$ için $a_1, \dots, a_n$'yi ve $g$ için $b_1, \dots, b_m$'yi, $p(f)$ ve $p(g)$'ye $\varepsilon$'dan yakın değerler verecek biçimde seçin. $F(y) = \frac1n \sum_i f(y + a_i)$ ve $G(y) = \frac1m \sum_j g(y + b_j)$ olsun. O zaman şu geçerlidir:
$$ \frac{1}{n m} \sum_{i, j} (f + g)(x + a_i + b_j) = \frac1m \sum_j F(x + b_j) + \frac1n \sum_i G(x + a_i) \le \sup F + \sup G . $$
Demek ki $p(f + g) < p(f) + p(g) + 2 \varepsilon$ olur.
2. $i = 1, \dots, n$ için $a_i = i a$ ile, $f(x + i a) - f(x + (i + 1) a)$'nın ortalaması teleskopik olarak $(f(x + a) - f(x + (n + 1) a))/n \le 2 \lVert f \rVert_\infty/n$'ye iner. Demek ki $p(f - \tau_a f) \le 0$ olur.
3. $M = \{0\}$ ile @thm:hahn-dominated, doğrusal bir $L \le p$ verir. O zaman $L(f) \le \sup f$ ve $L(f) = -L(-f) \ge \inf f$ olur. 2\. madde gereğince $L(f - \tau_a f) \le 0$'dır. Ayrıca $g = \tau_a f$ ile $\tau_a f - f = g - \tau_{-a} g$, dolayısıyla $L(\tau_a f - f) \le 0$ olur. Buradan $L(\tau_a f) = L(f)$ çıkar.
4. Ayrık $A, B$ için $1_{A \cup B} = 1_A + 1_B$'dir, dolayısıyla $\mu$ sonlu toplamsaldır. $A$'nın $a$ kadar dönmesinin gösterge fonksiyonu $\tau_{-a} 1_A$'dır, dolayısıyla $\mu$ değişmezdir. $n$ tane $[j/n, (j + 1)/n)$ yayı, $[0, 1/n)$'nin dönmeleridir ve $[0, 1)$'in bir bölüntüsünü oluşturur, dolayısıyla $n \, \mu([0, 1/n)) = L(\mathbf{1}) = 1$ olur. $[0, r/n)$ yayı bunların $r$ tanesinin birleşimidir, dolayısıyla ölçüsü $r/n$'dir.
:::
