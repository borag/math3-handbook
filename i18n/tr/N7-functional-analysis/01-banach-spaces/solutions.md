---
title: Çözümler
source: content/N7-functional-analysis/01-banach-spaces/solutions.md
source_hash: "f19cbac9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bsp-examples
1. $\lVert x \rVert_1 = \sum_{k \ge 1} 2^{-k} = 1$, $\lVert x \rVert_2 = \big( \sum_{k \ge 1} 4^{-k} \big)^{1/2} = 1/\sqrt3$ ve $\lVert x \rVert_\infty = \frac12$.
2. $x_k = 1/k$: $\sum k^{-2}$ yakınsar ve $\sum k^{-1}$ ıraksar.
3. $\lVert f \rVert_\infty = f(0) = 1$ ve $\lVert f \rVert_1$, tabanı $1/n$ ve yüksekliği $1$ olan bir üçgenin alanıdır, yani $1/(2n)$'dir. $n \to \infty$ iken $\lVert \cdot \rVert_1$ normunda $f \to 0$ olur ama $\lVert \cdot \rVert_\infty$ normunda olmaz. İki norm farklı limitler verir.
:::

::: answer chk:bsp-complete
1. $\lVert u_k \rVert_\infty = 1/k!$ ve $\sum 1/k! = e$ olduğundan seri mutlak yakınsaktır. @thm:nsp-absolute-series teoreminin kuyruk sınırı, her terim bir öncekinin en çok yarısı olduğundan, $\lVert e^x - s_n \rVert_\infty \le \sum_{k > n} 1/k! \le 2/(n + 1)!$ verir.
2. Hayır. $\sum_{k > n} 1/k^2 < 1/n$ olduğundan $(1, \frac12, \dots, \frac1N, 0, \ldots)$ dizileri $\lVert \cdot \rVert_2$ için bir Cauchy dizisi oluşturur. Bunların $\ell^2$ içindeki limiti $(1/k)$, $c_{00}$ içinde değildir, $\ell^1$ içinde de değildir. $c_{00}$, Banach uzayı $\ell^2$ içinde yoğun olduğundan tamlama $\ell^2$'dir: $x \in \ell^2$ için $\sum_{k > n} |x_k|^2$ kuyrukları $0$'a yakınsar.
3. Sabit bir $K$ için $k \le K$ üzerindeki toplam sonludur, bu yüzden $L \to \infty$ limitine terim terim geçer ve limitler $y_k - s^N_k$ olur. Sınır her $K$ için sağlanır ve $K \to \infty$ artan bir limittir. Ters sırada, ispatlamak istediğimiz $\ell^p$ içindeki yakınsamaya ihtiyaç duyardık.
:::

::: answer chk:bsp-finite-dim
1. $a = 1$ ve $b = \sqrt n$. $\lVert x \rVert_2 \le \lVert x \rVert_1$ sınırı $x = e_1$ için eşitliktir. Cauchy-Schwarz eşitsizliği $\lVert x \rVert_1 \le \sqrt n \, \lVert x \rVert_2$ verir ve eşitlik $x = (1, \dots, 1)$ için sağlanır.
2. $\lVert (1, 1) - t (2, 1) \rVert_1 = |1 - 2t| + |1 - t|$. Bu ifade $t = \frac12$ ve $t = 1$ köşeleri arasında doğrusaldır ve bu köşelerde değerleri $\frac12$ ve $1$'dir. Dolayısıyla uzaklık $\frac12$'dir ve $(1, \frac12)$ noktasında elde edilir.
3. İspat $c_{00}$'ı $e_1, \dots, e_n$ vektörlerinin germelerinin birleşimi olarak yazar. $\ell^2$ içinde bu germeler bütün uzayı kapsamaz: $(1/k)$ hiçbirinde yer almaz. Yani birim vektörler $\ell^2$'nin bir Hamel tabanı değildir ve Baire teoremi bir çelişki vermez.
:::

::: answer chk:bsp-quotient
1. $\inf_t \big( |2 - t| + |t| \big) = 2$ olur ve bu değer her $t \in [0, 2]$ için alınır. Dolayısıyla norm $2$'dir.
2. $L = \lim x_n$ olsun. $|x_n - L| \le 2 \lVert x \rVert_\infty$ olduğundan $\lVert P \rVert \le 2$ olur. $x = (-1, 1, 1, \ldots)$ için $L = 1$ ve $P x = (-2, 0, 0, \ldots)$ vektörünün normu $2 = 2 \lVert x \rVert_\infty$'dir.
3. $M$ kapalı değilse, $M$'nin kapanışında olup $M$'de olmayan bir $x$ alın. O zaman $\lVert [x] \rVert = 0$ ama $[x] \ne 0$ olur, dolayısıyla bölüm normu yalnızca bir yarı normdur. Bir örnek, $c_0$ içindeki $c_{00}$'dır.
:::

::: answer chk:bsp-convexity
1. $\lVert (\frac34, \frac14) \rVert_4 = ((81 + 1)/256)^{1/4} = (41/128)^{1/4} \approx 0.752$. $\ell^1$ içinde bu noktanın normu, $x$'ten $y$'ye giden doğru parçasının her noktasınınki gibi, $1$'dir.
2. $\ell^2$ içinde $\delta = 1 - \sqrt{1 - \frac1{16}} = 1 - \sqrt{15/16} \approx 0.0318$. $\ell^4$ içinde $\delta = 1 - (1 - (\frac14)^4)^{1/4} = 1 - (255/256)^{1/4} \approx 0.00098$.
3. İspatın 1. adımı $\frac12 (c_m + c_n) \in C$ koşulunu, 3. adımı $\frac12 (c + c') \in C$ koşulunu gerektirir.
:::

::: answer chk:bsp-bases
1. $f(0) = 1$ ve $f(1) - f(0) = 0$. $0$ düzeyinde $a_{0,0} = f(\frac12) - \frac12 (f(0) + f(1)) = -1$. $j \ge 1$ için $f$, bir şapkanın her aralığında doğrusaldır, dolayısıyla $a_{j,k} = 0$. Yani $f = 1 - h_{0,0}$.
2. Bütün birleri ilk $n$ yerde bulunan diziler $2^n$ elemanlı sonlu bir küme oluşturur. Söz konusu küme, bu kümelerin $n$ üzerinden birleşimidir, yani sayılabilirdir. @prop:bsp-ellinfty-nonseparable önermesinin ispatı sıfır ve birlerden oluşan bütün dizileri kullanır ve bunlar sayılamaz bir küme oluşturur.
3. Evet. $s_n = e_1 + \dots + e_n$ olsun. $x \in c_0$ için $a_n = x_n - x_{n+1}$ alın. $\sum_{n \le N} a_n s_n$ toplamının $k$-inci terimi $k \le N$ için $x_k - x_{N+1}$, $k > N$ için $0$'dır. Dolayısıyla bu toplamın $x$'e uzaklığı en çok $\sup_{k > N} |x_k|$ olur ve bu sayı $0$'a yakınsar. $\sum a_n s_n = 0$ ise $k$-inci terim her $k$ için $\sum_{n \ge k} a_n = 0$ verir, dolayısıyla her $a_k = 0$'dır.
:::

::: answer chk:bsp-isomorphism
1. $L = 1$, dolayısıyla $T x = (1, 1, \frac12, \frac13, \ldots)$.
2. $(1, 0, 0, \ldots)$, $c$ uzayının birim yuvarının iki farklı noktası olan $(1, 1, 0, \ldots)$ ve $(1, -1, 0, \ldots)$ noktalarının orta noktasıdır.
3. $X$ tam olmak üzere $T \colon X \to Y$ bir izomorfizma olsun. $(y_n)$, $Y$ içinde bir Cauchy dizisi ise $\lVert T^{-1} y_n - T^{-1} y_m \rVert \le \lVert T^{-1} \rVert \, \lVert y_n - y_m \rVert$ olduğundan $(T^{-1} y_n)$, $X$ içinde bir Cauchy dizisidir. Bu dizi bir $x$ noktasına yakınsar ve $T$ sürekli olduğundan $y_n \to T x$ olur. Yani $Y$ tamdır.
:::

## Alıştırmalar

::: solution exr:bsp-harmonic
Euler toplamı $\sum 1/k^2 = \pi^2/6$ gereğince $\lVert x \rVert_2 = \pi/\sqrt6 \approx 1.283$. En büyük terim $x_1$'dir, dolayısıyla $\lVert x \rVert_\infty = 1$. Harmonik seri $\sum 1/k$ ıraksar, dolayısıyla $x \notin \ell^1$. $\sum k^{-p}$ ancak ve ancak $p > 1$ ise yakınsadığından $1 < p \le \infty$ için $x \in \ell^p$.
:::

::: solution exr:bsp-pnorm-limit
$m = \lVert x \rVert_\infty$ olsun. Algoritma $\lVert x \rVert_p = m \, s^{1/p}$ değerini döndürür ve $1 \le s \le n$ olduğundan $m \le \lVert x \rVert_p \le n^{1/p} m$. $n^{1/p} \to 1$ olduğundan $\lVert x \rVert_p \to m$. $(3, 4)$ için değerler $7$, $5$ ve $337^{1/4} \approx 4.285$'tir ve bu değerler $4$'e yakınsar.
:::

::: solution exr:bsp-faber-parabola
$f(0) = 0$ ve $f(1) - f(0) = 0$. $0$ düzeyinde $a_{0,0} = f(\frac12) = \frac14$. $1$ düzeyinde $a_{1,0} = f(\frac14) - \frac12 (f(0) + f(\frac12)) = \frac3{16} - \frac18 = \frac1{16}$ ve $a_{1,1}$ de $\frac1{16}$'dır. $f = x - x^2$ olduğundan, katsayılar $f$'ye göre doğrusal olduğundan ve $x$'in şapka katsayısı olmadığından @ex:bsp-faber-square, her $j$ ve $k$ için $a_{j,k} = 4^{-j-1}$ verir.
:::

::: solution exr:bsp-quotient-axis
Maksimum normuyla $\inf_t \max(|1 - t|, 2) = 2$ olur ve her $t \in [-1, 3]$ için elde edilir. $\lVert \cdot \rVert_1$ ile $\inf_t (|1 - t| + 2) = 2$ olur ve yalnızca $t = 1$ için elde edilir. İki durumda da $\lVert [x] \rVert = |x_2|$ ve $[x] \mapsto x_2$, $\mathbb{R}^2 / M$ uzayından $\mathbb{R}$ üzerine bir izometrik izomorfizmadır.
:::

::: solution exr:bsp-l1-dense-l2
$x \in \ell^1$ için $\sum |x_k|^2 \le \big( \sup_k |x_k| \big) \sum |x_k| \le \lVert x \rVert_1^2$. Yani $\ell^1 \subseteq \ell^2$ ve $\lVert x \rVert_2 \le \lVert x \rVert_1$. $c_{00} \subseteq \ell^1$ alt uzayı $\ell^2$ içinde yoğundur, çünkü $x \in \ell^2$ için kuyruklar $0$'a yakınsar. $(1/k)$ dizisi $\ell^2$ içindedir ama $\ell^1$ içinde değildir, dolayısıyla $\ell^1$, $\ell^2$ içinde kapalı değildir.

Normlar $\ell^1$ üzerinde denk olsaydı aynı Cauchy dizilerine ve aynı limitlere sahip olurlardı. O zaman $\lVert \cdot \rVert_2$ ile $\ell^1$ tam, dolayısıyla $\ell^2$ içinde kapalı olurdu ki bu yanlıştır. $x = e_1 + \dots + e_n$ için $\lVert x \rVert_1 / \lVert x \rVert_2 = \sqrt n$.
:::

::: solution exr:bsp-c1-norm
1. $N$ iki yarı normun toplamıdır, dolayısıyla üçgen eşitsizliğini ve $N(\lambda f) = |\lambda| N(f)$ eşitliğini sağlar. Ortalama değer teoremi gereğince $|f(x) - f(0)| \le \lVert f' \rVert_\infty$, dolayısıyla $\lVert f \rVert_\infty \le N(f)$. Yani $N(f) = 0$ ise $f = 0$ olur ve $\lVert f \rVert_{C^1} \le 2 N(f)$. Ayrıca $|f(0)| \le \lVert f \rVert_\infty$ olduğundan $N(f) \le \lVert f \rVert_{C^1}$.
2. $\Phi f = (f(0), f')$ dönüşümü doğrusaldır ve $N$'nin tanımı gereğince normu korur. Dolayısıyla birebirdir. $(a, g)$ için $f(x) = a + \int_0^x g(t) \, dt$ fonksiyonu, analizin temel teoremi gereğince $C^1[0, 1]$ içindedir ve $\Phi f = (a, g)$ olur. Yani $\Phi$ bir izometrik izomorfizmadır. $\mathbb{R} \times C[0, 1]$ içindeki bir Cauchy dizisi her bileşende bir Cauchy dizisidir, dolayısıyla bu uzay tamdır. O zaman $C^1[0, 1]$, $N$ için ve dolayısıyla denk olan $\lVert \cdot \rVert_{C^1}$ normu için tamdır.
:::

::: solution exr:bsp-basis-c
$x \in c$ ve $L = \lim x_n$ olsun. $L \mathbf{1} + \sum_{n \le N} (x_n - L) e_n$ kısmi toplamı $x$'ten $(0, \dots, 0, x_{N+1} - L, x_{N+2} - L, \ldots)$ kadar farklıdır ve bunun normu olan $\sup_{n > N} |x_n - L|$, $0$'a yakınsar. Dolayısıyla katsayılar $L$, $x_1 - L$, $x_2 - L$ ve böyle devam eder.

Teklik için $a \mathbf{1} + \sum b_n e_n = 0$ olsun ve seri normda alınsın. O zaman $\sum b_n e_n = -a \mathbf{1}$. Kısmi toplamlar kapalı olan $c_0$ içindedir, dolayısıyla $-a \mathbf{1} \in c_0$ ve $a = 0$. O zaman $k$-inci terim $b_k = 0$ verir.
:::

::: solution exr:bsp-c-c0-norms
1. $T_a$ doğrusaldır ve $x_n - L \to 0$ olduğundan $T_a x \in c_0$ olur. $|a L| \le a \lVert x \rVert_\infty$ ve $|x_n - L| \le 2 \lVert x \rVert_\infty$ eşitsizliklerinden $\lVert T_a \rVert \le \max(a, 2)$ çıkar. $x = (-1, 1, 1, \ldots)$ dizisinin normu $1$ ve $L = 1$'dir; $T_a x = (a, -2, 0, 0, \ldots)$ vektörünün normu $\max(a, 2)$'dir. Yani $\lVert T_a \rVert = \max(a, 2)$. $y \in c_0$ için $(R y)_n = y_{n+1} + y_1/a$ olsun. O zaman $R y$, $y_1/a$'ya yakınsar ve $T_a R y = (y_1, y_2, \ldots) = y$ olur. $x \in c$ için $T_a x$ dizisinde $y_1 = a L$ ve $y_{n+1} = x_n - L$ olduğundan $R T_a x = x$ olur. Yani $T_a$, $T_a^{-1} = R$ olan bir birebir örten dönüşümdür. Ayrıca $\lVert R y \rVert_\infty \le (1 + 1/a) \lVert y \rVert_\infty$ olur ve $y = (1, 1, 0, 0, \ldots)$ için $(R y)_1 = 1 + 1/a$ çıkar. Yani $\lVert T_a^{-1} \rVert = 1 + 1/a$.
2. Çarpım $\max(a, 2) (1 + 1/a)$'dır. $a \le 2$ için bu $2 + 2/a \ge 3$'tür ve eşitlik $a = 2$'de sağlanır. $a \ge 2$ için $a + 1 \ge 3$'tür. $d$'nin bir infimum olarak tanımı gereğince $d(c, c_0) \le 3$.
3. Her $x$ için $\lVert x \rVert \le \lVert S^{-1} \rVert \, \lVert S x \rVert \le \lVert S^{-1} \rVert \, \lVert S \rVert \, \lVert x \rVert$. $\lVert S \rVert \, \lVert S^{-1} \rVert = 1$ ise ikisi de eşitliktir, dolayısıyla $\lVert S x \rVert = \lVert S \rVert \, \lVert x \rVert$. O zaman $S / \lVert S \rVert$, $c$ uzayından $c_0$ üzerine bir izometrik izomorfizmadır ve @prop:bsp-c-c0 bunu dışlar.
:::

::: solution exr:bsp-dist-c0
$l = \limsup_n |x_n|$ olsun. $y \in c_0$ için $|x_n - y_n| \ge |x_n| - |y_n|$ ve $y_n \to 0$ olduğundan $\lVert x - y \rVert_\infty \ge \limsup_n |x_n| = l$. Tersine, $\varepsilon > 0$ olsun ve $n > N$ için $|x_n| \le l + \varepsilon$ olacak biçimde bir $N$ alın. O zaman $y = (x_1, \dots, x_N, 0, \ldots) \in c_0$ ve $\lVert x - y \rVert_\infty \le l + \varepsilon$. Yani uzaklık $l$'dir. @def:bsp-quotient-norm gereğince bu uzaklık $[x]$'in normudur.
:::

::: solution exr:bsp-quotient-open
$\lVert x \rVert < 1$ ise $\lVert \pi x \rVert \le \lVert x \rVert < 1$. Tersine, $\lVert \xi \rVert < 1$ olacak biçimde $\xi = [x]$ olsun. $\lVert \xi \rVert$ bir infimum olduğundan $\lVert x - m \rVert < 1$ olacak biçimde bir $m \in M$ vardır ve $\pi(x - m) = \xi$. Doğrusallık gereğince $\pi$, açık yuvar $B(x, r)$'yi $\pi x$ merkezli, yarıçapı $r$ olan açık yuvar üzerine gönderir. Dolayısıyla $U$ açıksa ve $x \in U$, $B(x, r) \subseteq U$ ise $\pi(U)$, $\pi x$ merkezli $r$ yarıçaplı yuvarı içerir ve $\pi(U)$ açıktır.
:::

::: solution exr:bsp-completion-proof
1. $(x_n)$ bir Cauchy dizisi ise $|\lVert x_n \rVert - \lVert x_m \rVert| \le \lVert x_n - x_m \rVert$, dolayısıyla $\lim \lVert x_n \rVert$ vardır. $\lVert x_n - x'_n \rVert \to 0$ ise limitler aynıdır. Cauchy dizilerinin toplamları $(x_n + y_n)$ ve katları $(\lambda x_n)$ Cauchy dizileridir ve $\lVert (x_n + y_n) - (x'_n + y'_n) \rVert \le \lVert x_n - x'_n \rVert + \lVert y_n - y'_n \rVert$. Yani denk diziler denk toplamlar verir ve aynı biçimde denk katlar verir.
2. Vektör uzayı kuralları terim terim sağlanır ve $(0, 0, \ldots)$ sınıfı sıfırdır. Üçgen eşitsizliği ve $\lVert \lambda x_n \rVert = |\lambda| \, \lVert x_n \rVert$ eşitliği limite geçer. $\lim \lVert x_n \rVert = 0$ ise $(x_n)$, $0$'a denktir. Bu normun metriği $\lim \lVert x_n - y_n \rVert$'dir, yani @thm:cmpl-completion-exists teoremindeki $\widehat{d}$ metriğidir. Dolayısıyla $\widehat{X}$ tamdır ve $\iota(X)$ onun içinde yoğundur. $x$'i $(x, x, \ldots)$ sınıfına gönderen $\iota$ dönüşümü doğrusaldır ve normu korur.
3. $\widehat{X}$ içinde $z = \lim \iota x_n$ ve $w = \lim \iota y_n$ olsun. $\varphi$ bir izometridir, dolayısıyla süreklidir ve $\varphi \circ \iota = j$ olup $j$ doğrusaldır. Böylece $\varphi(z + w) = \lim \varphi(\iota(x_n + y_n)) = \lim (j x_n + j y_n) = \varphi(z) + \varphi(w)$. Aynı biçimde $\varphi(\lambda z) = \lambda \varphi(z)$.
:::

::: solution exr:bsp-quotient-proof
$\sum \lVert \xi_k \rVert < \infty$ olacak biçimde $\xi_k \in X/M$ alın. $\lVert \xi_k \rVert$, $\xi_k$ elemanlarının normlarının infimumu olduğundan $\lVert x_k \rVert < \lVert \xi_k \rVert + 2^{-k}$ olacak biçimde bir $x_k \in \xi_k$ vardır. O zaman $\sum \lVert x_k \rVert \le \sum \lVert \xi_k \rVert + 1 < \infty$. $X$ tam olduğundan @thm:nsp-absolute-series, $X$ içinde bir $x = \sum x_k$ toplamı verir. $\pi$ doğrusaldır ve $\lVert \pi \rVert \le 1$ olduğundan
$$ \Big\lVert \sum_{k \le n} \xi_k - \pi x \Big\rVert = \Big\lVert \pi \Big( \sum_{k \le n} x_k - x \Big) \Big\rVert \le \Big\lVert \sum_{k \le n} x_k - x \Big\rVert \to 0 . $$
Yani $X/M$ içindeki her mutlak yakınsak seri yakınsar ve @thm:nsp-absolute-series gereğince $X/M$ tamdır.
:::

::: solution exr:bsp-faber-rates
1. $t$, $[l, r]$ aralığının orta noktası olsun ve $t - l = r - t = 2^{-j-1}$ olsun. O zaman $a_{j,k} = \frac12 (f(t) - f(l)) + \frac12 (f(t) - f(r))$, dolayısıyla $|a_{j,k}| \le L 2^{-j-1}$. Genişliği $w = 2^{-n}$ olan bir $[u, v]$ hücresinde
$$ L_n f(x) - f(x) = \frac{(v - x)(f(u) - f(x)) + (x - u)(f(v) - f(x))}{w} , $$
dolayısıyla $|L_n f(x) - f(x)| \le 2 L (x - u)(v - x)/w \le L w / 2 = L 2^{-n-1}$.
2. Bir $[u, v]$ hücresinde $g = L_n f - f$ olsun ve $x \in (u, v)$ sabitleyin. $c = g(x)/((x - u)(v - x))$ olmak üzere $\phi(t) = g(t) - c \, (t - u)(v - t)$ fonksiyonu $u$, $x$ ve $v$ noktalarında sıfır olur. Rolle teoremi iki kez uygulanırsa bir $\xi$ için $\phi''(\xi) = -f''(\xi) + 2c = 0$ olur. Dolayısıyla $g(x) = \frac12 f''(\xi)(x - u)(v - x)$ ve $|g(x)| \le \lVert f'' \rVert_\infty w^2/8 = \lVert f'' \rVert_\infty 4^{-n}/8$. $f = x^2$ için $f'' = 2$ ve sınır $4^{-n-1}$'dir; bu, @ex:bsp-faber-square örneğindeki hatadır.
:::

::: solution exr:bsp-l1-nearest
$(1, 0)$ noktasının $(t, t)$ noktasına uzaklığı $|1 - t| + |t| \ge |(1 - t) + t| = 1$ ve eşitlik tam olarak $0 \le t \le 1$ için sağlanır. Yani $(0, 0)$ noktasından $(1, 1)$ noktasına giden doğru parçasının bütün noktaları en yakındır. $(1, 0)$ merkezli, yarıçapı $1$ olan yuvar bir karedir ve bir kenarı doğru üzerindedir. $\lVert \cdot \rVert_1$ ile düzlem kesin dışbükey değildir (@prop:bsp-not-strictly-convex), dolayısıyla teorem uygulanmaz. $\lVert \cdot \rVert_2$ ile en yakın nokta, $1/\sqrt2$ uzaklıktaki ortogonal izdüşüm $(\frac12, \frac12)$ noktasıdır. $\lVert \cdot \rVert_\infty$ ile $\max(|1 - t|, |t|)$ yalnızca $t = \frac12$ için en küçüktür ve değeri $\frac12$'dir. Demek ki bu nokta ve doğru için tek en yakın noktanın var olması düzgün dışbükeyliği gerektirmez.
:::

::: solution exr:bsp-banach-1922
1. $F(0) = F(0 + 0) = 2 F(0)$, dolayısıyla $F(0) = 0$ ve $F(-x) = -F(x)$. Tümevarımla $n \ge 0$ tam sayıları için $F(n x) = n F(x)$. $q \ge 1$ için $F(x) = F(q \cdot x/q) = q F(x/q)$. Yani bütün $p$ tam sayıları ve $q \ge 1$ için $F(\frac{p}{q} x) = \frac{p}{q} F(x)$.
2. $\lVert x \rVert \le 1/n$ ise $\lVert n x \rVert \le 1$ ve $\lVert F(x) \rVert = \lVert F(n x) \rVert / n \le B/n$. Yani $x_k \to 0$ iken $F(x_k) \to 0$. O zaman $y \to x$ iken $\lVert F(y) - F(x) \rVert = \lVert F(y - x) \rVert \to 0$, dolayısıyla $F$ süreklidir.
3. Gerçek $\lambda$ için $r_n \to \lambda$ olacak biçimde rasyonel sayılar alın. O zaman $r_n x \to \lambda x$ olur ve 1. madde ile $F$'nin sürekliliği gereğince $F(\lambda x) = \lim F(r_n x) = \lim r_n F(x) = \lambda F(x)$. Yani $F$ doğrusaldır. Birim yuvarda sınırlı olan toplamsal bir dönüşüm 2. madde gereğince süreklidir, dolayısıyla doğrusaldır ve sürekli doğrusal bir dönüşüm sınırlıdır (@thm:nsp-bounded-continuous).
:::

::: solution exr:bsp-clarkson-1936
1. $X$ düzgün dışbükey değilse, bir $\varepsilon > 0$ ve birim yuvarda $\lVert x_n - y_n \rVert \ge \varepsilon$ ve $\lVert \frac12 (x_n + y_n) \rVert > 1 - \frac1n$ koşullarını sağlayan $x_n$, $y_n$ vardır. Birim yuvar kompakttır (@cor:nsp-finite-dim), dolayısıyla bir alt dizi için $x_n \to x$ ve $y_n \to y$. O zaman $\lVert x - y \rVert \ge \varepsilon$ ve $1 = \lVert \frac12 (x + y) \rVert \le \frac12 (\lVert x \rVert + \lVert y \rVert) \le 1$. Yani $x \ne y$ iken $\lVert x \rVert = \lVert y \rVert = 1$ olur ve bu kesin dışbükeyliğe aykırıdır.
2. @exr:bsp-l1-dense-l2 gereğince $\lVert x \rVert_2 \le \lVert x \rVert_1$, dolayısıyla $\lVert x \rVert_1 \le N(x) \le 2 \lVert x \rVert_1$. İki normun toplamı olarak $N$ bir normdur. $N(x) = N(y) = N(\frac12 (x + y)) = 1$ olsun. O zaman iki üçgen eşitsizliğinin her biri eşitliktir, özellikle $\lVert x + y \rVert_2 = \lVert x \rVert_2 + \lVert y \rVert_2$. Karesini almak $\langle x, y \rangle = \lVert x \rVert_2 \lVert y \rVert_2$ verir, dolayısıyla Cauchy-Schwarz eşitsizliği gereğince $\lambda > 0$ için $y = \lambda x$. O zaman $N(y) = \lambda N(x)$ eşitliği $\lambda = 1$ ve $x = y$ verir.
3. $\lVert x \rVert_1 = \lVert y \rVert_1 = 1$ ve $\lVert x \rVert_2 = \lVert y \rVert_2 = n^{-1/2}$. $a = 1 + n^{-1/2}$, $u = x/a$ ve $v = y/a$ olsun, böylece $N(u) = N(v) = 1$. O zaman $N(u - v) \ge \lVert u - v \rVert_1 = 2/a \ge 1$. $\frac12 (x + y)$ vektörünün $\frac1{2n}$ değerinde $2n$ terimi vardır, dolayısıyla $N(\frac12 (u + v)) = (1 + (2n)^{-1/2})/(1 + n^{-1/2}) \to 1$. Yani $\varepsilon = 1$ için hiçbir $\delta > 0$ işe yaramaz.
:::

::: solution exr:bsp-compute
$x^2$ için `Faber`, @ex:bsp-faber-square örneğindeki gibi $a_0 = 0$, $a_1 = 1$ ve her düzeyde $a_{j,k} = -4^{-j-1}$ verir. $e^x$ için $a_0 = 1$, $a_1 = e - 1 \approx 1.71828$, $a_{0,0} \approx -0.21042$ ile $a_{1,0} \approx -0.04034$ ve $a_{1,1} \approx -0.06650$ verir. $j$ düzeyinde katsayı, $t$ şapkanın orta noktası olmak üzere, $-e^t 4^{-j}/8$'e yakındır.

$2^{22} + 1$ noktalık ızgarada `SupError` şu hataları verdi.

| $n$ | $e^x$ | oran | $x^2$ |
|---|---|---|---|
| 1 | $6.6617 \cdot 10^{-2}$ | | $6.2500 \cdot 10^{-2}$ |
| 2 | $1.8774 \cdot 10^{-2}$ | $3.548$ | $1.5625 \cdot 10^{-2}$ |
| 4 | $1.2866 \cdot 10^{-3}$ | $3.878$ | $9.7656 \cdot 10^{-4}$ |
| 6 | $8.2310 \cdot 10^{-5}$ | $3.969$ | $6.1035 \cdot 10^{-5}$ |
| 8 | $5.1746 \cdot 10^{-6}$ | $3.992$ | $3.8147 \cdot 10^{-6}$ |
| 10 | $3.2389 \cdot 10^{-7}$ | $3.998$ | $2.3842 \cdot 10^{-7}$ |
| 12 | $2.0250 \cdot 10^{-8}$ | $3.9995$ | $1.4901 \cdot 10^{-8}$ |

Oran, $n - 1$ düzeyindeki hatanın $n$ düzeyindeki hataya oranıdır. $x^2$ için tam olarak $4$'tür ve hatalar $4^{-n-1}$'dir. $e^x$ için $4$'e doğru yükselir. @exr:bsp-faber-rates alıştırmasının 2. maddesi hatayı $e \cdot 4^{-n}/8$ ile sınırlar ve $n = 12$ için hata bu sınıra dört basamağa kadar eşittir. En büyük fark, $e^x$'in en büyük olduğu son hücrededir.
:::

::: solution exr:bsp-lean
Mathlib'de `lp E p`, `f i` değerleri `E i` içinde olan ve normlarının $p$-inci kuvveti toplanabilir olan `f` fonksiyonlarının uzayıdır. `lp.completeSpace` örneği, her `E i` tam ve $1 \le p$ olduğunda uzayı tam yapar.

```lean
import Mathlib.Analysis.Normed.Lp.lpSpace

open scoped ENNReal

example (p : ℝ≥0∞) [Fact (1 ≤ p)] :
    CompleteSpace (lp (fun _ : ℕ => ℝ) p) :=
  inferInstance
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
