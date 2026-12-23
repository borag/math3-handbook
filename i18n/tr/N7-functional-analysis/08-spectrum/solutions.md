---
title: "Çözümler"
source: content/N7-functional-analysis/08-spectrum/solutions.md
source_hash: "f3e91df1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sptr-examples
1. $(z - A)^{-1}$, elemanları $1/(z - 1)$ ve $1/(z + 1)$ olan köşegen matristir, dolayısıyla normu $1/|z - 1|$ ile $1/|z + 1|$'in büyüğüdür. $z = 0$'da norm $1$'dir. $z = 2i$'de iki uzaklık da $\sqrt5$'tir ve norm $1/\sqrt5$'tir.
2. $(z - M) f = 0$ ise hemen her $x$ için $(z - x) f(x) = 0$'dır ve en çok bir noktada $z - x = 0$ olur, dolayısıyla hemen her yerde $f = 0$'dır. $2 - M$'nin tersi $1/(2 - x)$ ile çarpmadır; bu fonksiyon $[0, 1]$ üzerinde $[\frac12, 1]$ içinde değerler alır. Normu en çok $1$'dir ve $\sqrt{n} \, \mathbb{1}_{[1 - 1/n, 1]}$ fonksiyonları normun $1$ olduğunu gösterir.
3. $S$'nin görüntü kümesi $\{ y : y_1 = 0 \}$'dır. Böyle $y$'ler için $\lVert e_1 - y \rVert^2 = 1 + \sum_{k \ge 2} |y_k|^2 \ge 1$ olur ve $y = 0$'da eşitlik vardır. Demek ki $e_1$'in görüntü kümesine uzaklığı $1$'dir.
:::

::: answer chk:sptr-adjoint
1. @thm:sptr-adjoint teoreminin 3. maddesi gereğince $(i S)^* = - i S^*$'dır; $(S^2)^* = (S^*)^2$ ise $(y_1, y_2, \ldots) \mapsto (y_3, y_4, \ldots)$ dönüşümüdür.
2. $V^* 1 (y) = \int_y^1 1 \, dx = 1 - y$'dir. $V 1 (x) = x$ olduğundan $V^* V 1 (y) = \int_y^1 x \, dx = (1 - y^2)/2$ olur.
3. Evet. @prop:sptr-kernel-range gereğince $T^*$'ın görüntü kümesinin kapanışı $(\ker T)^\perp = \{0\}^\perp = H_1$'dir.
:::

::: answer chk:sptr-spectrum
1. $E$, $P$'nin görüntü kümesi olsun. $E$'nin $0$'dan farklı bir vektörü $1$ için, $E^\perp$'in $0$'dan farklı bir vektörü $0$ için bir özvektördür. $z \ne 0, 1$ için $Q = \frac1z (I - P) + \frac{1}{z - 1} P$ olsun. $P^2 = P$ olduğundan $(z - P)(I - P) = z (I - P)$ ve $(z - P) P = (z - 1) P$ olur. Demek ki $(z - P) Q = (I - P) + P = I$ ve aynı biçimde $Q (z - P) = I$'dır. Böylece $\sigma(P) = \{0, 1\}$ ve $R(z) = Q$ olur.
2. $z - 2 S = 2 (\frac{z}{2} - S)$'dir, dolayısıyla ancak ve ancak $\frac{z}{2} \in \sigma(S)$ ise $z \in \sigma(2 S)$ olur ve aynısı her parça için geçerlidir. @prop:sptr-shift gereğince $\sigma(2 S)$, $2$ yarıçaplı kapalı disktir; artık spektrum $2$ yarıçaplı açık disk, sürekli spektrum $2$ yarıçaplı çemberdir ve nokta spektrumu boştur.
3. $|z| > \lVert T \rVert$ olsun. O zaman $\lVert (z - T) x \rVert \ge |z| \lVert x \rVert - \lVert T x \rVert \ge (|z| - \lVert T \rVert) \lVert x \rVert$ olur, dolayısıyla $x_n$ birim vektörleri için $\lVert (z - T) x_n \rVert$, $0$'a yakınsayamaz.
:::

::: answer chk:sptr-nonempty
1. $T = 0$ için, $z \ne 0$ olmak üzere $R(z) = \frac1z I$'dır. O zaman $R(z) - R(w) = \big( \frac1z - \frac1w \big) I = \frac{w - z}{z w} I = (w - z) R(z) R(w)$ olur.
2. Burada $g(z) = \frac{1}{z - 1}$'dir. $a = 1$ ile @ex:sptr-means-diagonal örneğinin serileri gereğince $0 < r < 1$ için $m(r) = -1$ ve $r > 1$ için $m(r) = 0$ olur.
3. Son adımda, $T^{-1} x \ne 0$ olan bir $x$ bulmak için kullanılır. $X = \{0\}$ üzerinde tek operatör $0$'dır ve her $z$ için $z - 0$, $\{0\}$'ın, sınırlı tersi $0$ olan birebir örten bir dönüşümüdür. Demek ki orada $\sigma(0) = \emptyset$'dir.
:::

::: answer chk:sptr-radius
1. $p(z) = z^2 + z$ ile @prop:sptr-polynomial-mapping, $\sigma(S^2 + S) = \{ z^2 + z : |z| \le 1 \}$ verir. $p$, $[0, 1]$ üzerinde $0$'dan $2$'ye arttığından $\sigma(M^2 + M) = p([0, 1]) = [0, 2]$ olur.
2. $\{ z^m : z \in \sigma(T) \} = \sigma(T^m) = \sigma(0) = \{0\}$'dır, dolayısıyla $\sigma(T) \subseteq \{0\}$ olur. @thm:sptr-nonempty gereğince boş değildir, dolayısıyla $\sigma(T) = \{0\}$'dır.
3. $(S^*)^n e_{n+1} = e_1$ ve $\lVert S^* \rVert = 1$ olduğundan $\lVert (S^*)^n \rVert = 1$'dir. Demek ki $\lVert (2 S^*)^n \rVert^{1/n} = 2$ ve $r(2 S^*) = 2$ olur; bu, $2 \overline{\mathbb{D}}$ içindeki en büyük modüldür. $M^n$, $x^n$ ile çarpmadır ve normu $1$'dir, dolayısıyla $r(M) = 1$ olur; bu, $[0, 1]$'in en büyük noktasıdır.
:::

::: answer chk:sptr-self-adjoint
1. $|x_1|^2 + |x_2|^2 = 1$ ile $\langle x, T x \rangle = |x_1|^2 + i |x_2|^2$'dir. Demek ki $W(T)$, $1$'den $i$'ye doğru parçasıdır.
2. $(S + S^*)^* = S^* + S^{**} = S^* + S$'dir. @thm:sptr-self-adjoint gereğince $\sigma(T)$ gerçektir ve $\lVert T \rVert \le 2$ yarıçaplı diskin içindedir. Demek ki $\sigma(T) \subseteq [-2, 2]$ olur.
3. $\lVert f \rVert = 1$ için $\langle f, M^2 f \rangle = \int_0^1 x^2 |f(x)|^2 \, dx$, $[0, 1]$ içindedir. $\sqrt{n} \, \mathbb{1}_{[0, 1/n]}$ ve $\sqrt{n} \, \mathbb{1}_{[1 - 1/n, 1]}$ fonksiyonları $0$'a ve $1$'e yakınsayan değerler verir. Demek ki $a = 0$ ve $b = 1$'dir.
:::

::: answer chk:sptr-link-n5
1. $F_x(z) = \sum_{k \ge 2} 2^{2-k} z^{k-1} = z/(1 - \frac{z}{2})$'dir. Birinci yol: $S^* x = (1, \frac12, \frac14, \ldots)$'dir ve fonksiyonu $1/(1 - \frac{z}{2})$'dir. İkinci yol: $(F_x(z) - F_x(0))/z = 1/(1 - \frac{z}{2})$'dir.
2. $E = \{ F_x : x_1 = x_2 = 0 \}$, sınırlı iki fonksiyonelin ortak çekirdeğidir, dolayısıyla kapalıdır. Kaydırma $x_1 = x_2 = 0$ koşulunu korur. $u = z^2$ bir iç fonksiyondur ve $z^2 H^2 = \{ F_x : x_1 = x_2 = 0 \} = E$ olur.
3. Sıfırlar, mertebesi $1$ olan $0$ ile $\frac12$'dir. Demek ki $B(z) = z \, \frac{\frac12 - z}{1 - \frac{z}{2}}$ ve $u = h/B = -(1 - \frac{z}{2}) = \frac{z}{2} - 1$ olur; $u$'nun $\mathbb{D}$ içinde sıfırı yoktur. Çember üzerinde $|h| = |z - \frac12|$'dir ve en büyük değeri $z = -1$'de $\frac32$'dir, dolayısıyla @cor:cif-maximum-boundary gereğince $c = \frac32$'dir. Ayrıca $\sup_{\mathbb{D}} |u| = \frac32$'dir.
:::

## Alıştırmalar

::: solution exr:sptr-integral-adjoint
1. $|k|$ sınırlı ve $\lVert g \rVert_1 \lVert f \rVert_1 \le \lVert g \rVert \lVert f \rVert$ olduğundan $\overline{g(x)} k(x, y) f(y)$ fonksiyonu $[0, 1]^2$ üzerinde integrallenebilirdir. Fubini teoremi gereğince şu geçerlidir:
$$ \langle g, T_k f \rangle = \int_0^1 \overline{ \Big( \int_0^1 \overline{k(x, y)} \, g(x) \, dx \Big) } f(y) \, dy . $$
Demek ki $(T_k^* g)(y) = \int_0^1 \overline{k(x, y)} \, g(x) \, dx$, yani çekirdeği $(y, x) \mapsto \overline{k(x, y)}$ olan integral operatörüdür. Değişkenler yeniden adlandırılınca $T_k^*$'ın çekirdeğinin $(x, y)$'deki değeri $\overline{k(y, x)}$'tir.
2. @ex:sptr-volterra-adjoint gereğince $(V f)(x) + (V^* f)(x) = \int_0^x f + \int_x^1 f = \int_0^1 f = \langle 1, f \rangle$ olur.
3. $\langle f, (V + V^*) f \rangle = \langle f, \langle 1, f \rangle 1 \rangle = \langle 1, f \rangle \langle f, 1 \rangle = |\langle 1, f \rangle|^2$'dir. Ayrıca $\langle f, V^* f \rangle = \langle V f, f \rangle$, $\langle f, V f \rangle$'nin karmaşık eşleniğidir. Demek ki sol yan $2 \operatorname{Re} \langle f, V f \rangle$'dir ve her $w \in W(V)$ için $\operatorname{Re} w \ge 0$ olur.
:::

::: solution exr:sptr-diagonal
1. $D e_k = d_k e_k$'dir, dolayısıyla her $d_k$ bir özdeğerdir. $x \ne 0$ ile $(z - D) x = 0$ ise her $k$ için $(z - d_k) x_k = 0$ ve bir $k$ için $x_k \ne 0$ olur, dolayısıyla $z = d_k$'dir.
2. $\sigma(D)$ kapalıdır ve her $d_k$'yi içerir, dolayısıyla $\{ d_k \}$'nin $C$ kapanışını içerir. $z \notin C$ ise $\delta = \inf_k |z - d_k| > 0$ olur ve $(z - D)^{-1} x = \big( x_k/(z - d_k) \big)_k$ sınırlıdır, normu en çok $1/\delta$'dır. Demek ki $\sigma(D) = C$ olur.
3. $C = \{ 1/k : k \ge 1 \} \cup \{0\}$ ve $\sigma_p(D) = \{ 1/k \}$'dir. $d_k \ne 0$ olduğundan $D$ birebirdir. $d_k$'ler gerçek olduğundan $D$ öz-eşleniktir, dolayısıyla @prop:sptr-kernel-range gereğince görüntü kümesi yoğundur. Böylece $\sigma_c(D) = \{0\}$ ve $\sigma_r(D) = \emptyset$ olur.
:::

::: solution exr:sptr-isometry
1. A2'nin kutuplama özdeşliği gereğince $\langle T x, T y \rangle$, $k = 0, 1, 2, 3$ için $\lVert T (x + i^k y) \rVert^2 = \lVert x + i^k y \rVert^2$ sayılarının bir bileşimidir. Demek ki $\langle T x, T y \rangle = \langle x, y \rangle$, yani her $x$ için $\langle x, T^* T y \rangle = \langle x, y \rangle$ olur ve $T^* T = I$'dır.
2. $P = T T^*$ olsun. O zaman $P^* = P$ ve $P^2 = T (T^* T) T^* = P$ olur. Demek ki $\langle P u, y - P y \rangle = \langle u, P y - P^2 y \rangle = 0$'dır ve $P$ kendi görüntü kümesi üzerine ortogonal izdüşümdür. Görüntü kümesi $T(H)$'nin içindedir ve $P T x = T (T^* T) x = T x$'tir, dolayısıyla görüntü kümesi $T(H)$'dir. $T$ uzaklıkları koruduğundan ve $H$ tam olduğundan bu küme kapalıdır.
3. Üniter bir $T$ örtendir. Tersine, $T(H) = H$ ise 2. madde gereğince $T T^* = I$ ve 1. madde gereğince $T^* T = I$ olur.
4. $S^* S = I$'dır, dolayısıyla $\sigma(S^* S) = \{1\}$ olur. $S S^*$, ne $\{0\}$ ne de $\ell^2$ olan $\{ x : x_1 = 0 \}$ üzerine izdüşümdür. Kısım 8.3'ün ilk “Kendinizi sınayın” sorusu gereğince $\sigma(S S^*) = \{0, 1\}$'dir.
:::

::: solution exr:sptr-shift-other-spaces
1. $L x = z x$ denklemi $x_{k+1} = z x_k$ demektir, dolayısıyla $x = x_1 (1, z, z^2, \ldots)$ olur. Bu dizi, ancak ve ancak $|z| < 1$ ve $x_1 \ne 0$ ise $\ell^1$ içindedir ve $x \ne 0$'dır. Demek ki $\sigma_p(L) = \mathbb{D}$'dir. $\lVert L \rVert \le 1$ ve spektrum kapalı olduğundan $\sigma(L) = \overline{\mathbb{D}}$'dir.
2. Aynı dizi, ancak ve ancak $|z| \le 1$ ise sınırlıdır. $\lVert L \rVert \le 1$ olduğundan $|z| > 1$ için özdeğer yoktur. Demek ki $\sigma_p(L) = \overline{\mathbb{D}}$'dir.
3. $S x = z x$, $0 = z x_1$ ve $x_k = z x_{k+1}$ verir ve @ex:sptr-shift-no-eigenvalue örneğindeki gibi $x = 0$ olur. $|z| \le 1$ ve $b = (1, z, z^2, \ldots) \in \ell^\infty$ olsun; $\ell^1$ üzerindeki fonksiyoneli $g(x) = \sum_k b_k x_k$ olsun. O zaman $g((z - S) x) = ((z - S)' g)(x)$'tir ve $(z - S)' g$'ye $z b - L b = 0$ dizisi karşılık gelir. Demek ki $g \ne 0$, $z - S$'nin görüntü kümesi üzerinde sıfırdır. Çekirdeği, $\ell^1$'den farklı olan ve görüntü kümesini içeren kapalı bir alt uzaydır, dolayısıyla görüntü kümesi yoğun değildir.
:::

::: solution exr:sptr-dual-spectrum
$A = z - T$ olsun; o zaman $A' = z - T'$ olur. $A$'nın sınırlı tersi $B$ ise $B' A' = (A B)' = I$ ve $A' B' = (B A)' = I$ olur, dolayısıyla $z \notin \sigma(T')$'dür.

Tersine, $A'$'nün sınırlı bir tersi olsun. $x \ne 0$ olan $x \in X$ için @thm:hahn-norming teoreminin 2. maddesi, karmaşık biçimiyle (@exr:hahn-complex-real), $\lVert h \rVert = 1$ ve $h(x) = \lVert x \rVert$ olan bir $h \in X^*$ verir. $g = (A')^{-1} h$ olsun. O zaman $\lVert x \rVert = g(A x) \le \lVert (A')^{-1} \rVert \lVert A x \rVert$ olur. Demek ki $A$ alttan sınırlıdır ve @thm:bop-closed-range gereğince görüntü kümesi kapalıdır. $N$ görüntü kümesinin $X$'in tamamı olmadığını varsayın ve $x_0 \notin N$ alın. $N$ kapalı olduğundan $\operatorname{dist}(x_0, N) > 0$'dır ve @prop:hahn-distance önermesinin karmaşık biçimi (@exr:hahn-complex-real), $g(x_0) \ne 0$ olan bir $g \in N^0$ verir. O zaman $A' g = g \circ A = 0$ olur; bu, $A'$'nün birebir olmasıyla çelişir. Demek ki $A$ örtendir ve @thm:bop-closed-range gereğince tersi sınırlıdır. Böylece $z \notin \sigma(T)$ olur.
:::

::: solution exr:sptr-multiplication-continuous
1. $\langle h, g f \rangle = \int_0^1 \overline{h} g f = \langle \overline{g} h, f \rangle$'dir, dolayısıyla $M_g^* = M_{\overline{g}}$ olur. $g([0, 1])$ kümesi kompakttır. $z$ bu kümede değilse $1/(z - g)$ süreklidir ve onunla çarpma $z - M_g$'nin sınırlı bir tersidir. $z = g(x_0)$ ise, uzunluğu $1/n$ olan ve $x_0$'ı içeren $I_n \subseteq [0, 1]$ aralıklarını ve süreklilik gereğince $0$'a yakınsayan $\varepsilon_n = \max_{I_n} |z - g|$ sayılarını alın. O zaman $f_n = \sqrt{n} \, \mathbb{1}_{I_n}$ için $\lVert (z - M_g) f_n \rVert \le \varepsilon_n$ olur. Demek ki $z$ bir yaklaşık özdeğerdir ve $\sigma(M_g) = g([0, 1])$ olur.
2. Hemen her yerde $(z - g) f = 0$ olması, kapalı $\{ g = z \}$ kümesinin dışında hemen her yerde $f = 0$ demektir. Bu kümenin uzunluğu pozitif ise gösterge fonksiyonu bir özvektördür. Uzunluğu $0$ ise hemen her yerde $f = 0$ olur.
3. $g([0, 1]) = [0, 1]$'dir. $\{ g = 1 \} = [\frac12, 1]$ kümesinin uzunluğu pozitiftir ve $0 \le z < 1$ için $\{ g = z \} = \{ z/2 \}$'dir. Demek ki $\sigma_p(M_g) = \{1\}$'dir. $g$ gerçek olduğundan $M_g$ öz-eşleniktir ve gerçek $z$ için, $z - M_g$ birebir iken $z - M_g$'nin görüntü kümesi yoğundur. Demek ki $\sigma_c(M_g) = [0, 1)$ ve $\sigma_r(M_g) = \emptyset$ olur.
:::

::: solution exr:sptr-weighted-shift
$n \ge 1$ için, $c_j = a_j a_{j+1} \cdots a_{j+n-1}$ ile $Z^n e_j = c_j e_{j+n}$'dir. Farklı $j$'ler farklı birim vektörlere gider, dolayısıyla $\lVert Z^n x \rVert^2 = \sum_j c_j^2 |x_j|^2$ ve $\lVert Z^n \rVert = \sup_j c_j$ olur.

1. Burada $c_j = 1/(j (j+1) \cdots (j + n - 1)) \le 1/n!$'dir ve $j = 1$'de eşitlik vardır. Demek ki $\lVert Z^n \rVert = 1/n!$ ve @thm:sptr-gelfand gereğince $r(Z) = \lim (1/n!)^{1/n} = 0$ olur. @thm:sptr-nonempty ile $\sigma(Z) = \{0\}$'dır. $Z x = 0$ ise her $k$ için $x_k / k = 0$'dır, dolayısıyla $0$ bir özdeğer değildir. $\sigma(Z) = \{0\}$ olduğundan $Z$'nin özdeğeri yoktur. Görüntü kümesi, yoğun olmayan $\{ y : y_1 = 0 \}$'ın içindedir, dolayısıyla $0 \in \sigma_r(Z)$ olur.
2. $2, 1, 2, 1, \ldots$'nin ardışık $n$ ağırlığı arasında, ilki $2$ ise $\lceil n/2 \rceil$ tane, değilse $\lfloor n/2 \rfloor$ tane iki vardır. Demek ki $\lVert Z^n \rVert = 2^{\lceil n/2 \rceil}$ ve $r(Z) = \lim 2^{\lceil n/2 \rceil / n} = \sqrt2$ olur.
:::

::: solution exr:sptr-bilateral-shift
1. $\lVert U x \rVert^2 = \sum_k |x_{k-1}|^2 = \lVert x \rVert^2$'dir ve $(L x)_k = x_{k+1}$ kaydırması $U L = L U = I$ eşitliğini sağlar. Demek ki $U$, normu koruyan birebir örten bir dönüşümdür. Her $x$ ve $y$ için $\langle y, U x \rangle = \sum_k \overline{y_k} \, x_{k-1} = \sum_k \overline{y_{k+1}} \, x_k = \langle L y, x \rangle$ olur. Demek ki $U^* = L = U^{-1}$'dir ve $U$ üniterdir.
2. $\lVert U \rVert = 1$ olduğundan @thm:sptr-closed-bounded, $\sigma(U)$'nun kapalı birim diskin içinde olduğunu verir. $|z| < 1$ olsun. O zaman $- U (I - z U^*) = z U U^* - U = z - U$ olur. $\lVert z U^* \rVert = |z| < 1$ olduğundan @prop:cmap-neumann gereğince $I - z U^*$ çarpanı tersinirdir ve $U$ tersinirdir. Demek ki $z \notin \sigma(U)$ olur.
3. $U x = z x$ olsun. O zaman her $k$ için $x_{k-1} = z x_k$'dir. $z = 0$ ise $x = 0$'dır. Değilse $x_k = z^{-k} x_0$, dolayısıyla $|x_k| = |z|^{-k} |x_0|$ olur. $x_0 = 0$ olmadıkça, bu modüller $k \to \infty$ iken ya da $k \to -\infty$ iken $0$'a yakınsamaz. Demek ki $x = 0$'dır.
4. $((z - U) x)_k = z x_k - x_{k-1}$'dir. $2 \le k \le n$ için bu, $(z^{1-k} - z^{1-k})/\sqrt{n} = 0$'dır. $k = 1$'de $1/\sqrt{n}$, $k = n + 1$'de $- z^{-n}/\sqrt{n}$ ve öteki yerlerde $0$'dır. Demek ki $\lVert (z - U) x \rVert = \sqrt{2/n}$, oysa $\lVert x \rVert = 1$'dir. Böylece çember üzerindeki her $z$ bir yaklaşık özdeğerdir ve 2. madde gereğince $\sigma(U)$ çemberdir. Üniter bir operatör normaldir, dolayısıyla @thm:sptr-normal-radius gereğince $U$'nun artık spektrumu yoktur. 3\. madde ile $\sigma(U) = \sigma_c(U)$ olur. $\ell^2$ üzerindeki $S$ sağa kaydırmasının spektrumu kapalı diskin tamamıdır ve açık disk onun artık spektrumudur. $\ell^2(\mathbb{Z})$ üzerinde kaydırma örtendir ve açık disk spektrumdan çıkar.
:::

::: solution exr:sptr-jordan-three
1. $D = \operatorname{diag}(1, e^{it}, e^{2it})$ olsun. $D^* J D$'nin $0$ olmayan elemanları yalnızca $(j, j+1)$ yerlerindeki $e^{-i(j-1)t} \, e^{ijt} = e^{it}$'dir, dolayısıyla $D^* J D = e^{it} J$ olur. $\langle x, D^* J D x \rangle = \langle D x, J D x \rangle$ olduğundan ve $D$ birim küreyi kendi üzerine gönderdiğinden $W(e^{it} J) = W(J)$, yani $e^{it} W(J) = W(J)$ olur. $W(J)$ kümesi, birim kürenin sürekli görüntüsü olarak kompakttır, @exr:cip-numerical-range gereğince dışbükeydir ve $0 = \langle e_1, J e_1 \rangle$'i içerir. $s$ onun en büyük modülü olsun. O zaman $s$ yarıçaplı çemberi içerir ve $s$ yarıçaplı diskin her noktası o çemberin bir kirişi üzerindedir. Demek ki $W(J)$, $s$ yarıçaplı kapalı disktir.
2. Dönme gereğince $s$, $\operatorname{Re} \langle x, J x \rangle = \langle x, \frac12 (J + J^*) x \rangle$'in birim vektörler üzerindeki en büyük değeridir; bu, Rayleigh bölümü gereğince $G = \frac12 (J + J^*)$'ın en büyük özdeğeridir. $G$ matrisinin köşegene komşu elemanları $\frac12$, ötekiler $0$'dır ve $\det(\lambda - G) = \lambda^3 - \frac12 \lambda$ olur. Demek ki $s = 1/\sqrt2 = \frac{\sqrt2}{2}$'dir.
:::

::: solution exr:sptr-products
1. $(I - A C) E = I$ olduğundan $E - A C E = I$'dır ve şu geçerlidir:
$$ (I - C A)(I + C E A) = I - C A + C (E - A C E) A = I - C A + C A = I . $$
Aynı biçimde $E (I - A C) = I$, $(I + C E A)(I - C A) = I - C A + C (E - E A C) A = I$ verir.
2. $z \ne 0$ için $z - A C = z \big( I - (A/z) C \big)$ ve $z - C A = z \big( I - C (A/z) \big)$'dir. $A/z$ ile $C$'ye ve ayrıca $C$ ile $A/z$'ye uygulanan 1. madde gereğince, birinin ancak ve ancak ötekinin sınırlı bir tersi varsa sınırlı bir tersi vardır. Demek ki iki spektrum $0$ dışında aynıdır.
3. $A C - C A = I$ olduğunu varsayın. O zaman $z - A C = (z - 1) - C A$'dır, dolayısıyla $\Lambda = \sigma(C A)$ ile $\sigma(A C) = \Lambda + 1$ olur. 2\. madde gereğince $\Lambda \cup \{0\} = (\Lambda + 1) \cup \{0\}$'dır ve $\Lambda$ kompakttır, @thm:sptr-nonempty gereğince de boş değildir. $z \in \Lambda$'nın gerçek kısmı en büyük olsun ve bu gerçek kısım $s$ olsun. O zaman $z + 1 \in \Lambda \cup \{0\}$ ve $z + 1 \notin \Lambda$'dır, dolayısıyla $z + 1 = 0$ ve $s = -1$ olur. Şimdi $w \in \Lambda$'nın gerçek kısmı en küçük olsun ve bu gerçek kısım $q \le -1$ olsun. O zaman $w \ne 0$'dır, dolayısıyla $v \in \Lambda$ ile $w = v + 1$ olur ve $\operatorname{Re} v = q - 1 < q$'dur. Bu, $w$'nin seçimiyle çelişir.
:::

::: solution exr:sptr-radius-rules
1. $(A C)^n = A (C A)^{n-1} C$'dir, dolayısıyla $\lVert (A C)^n \rVert^{1/n} \le (\lVert A \rVert \lVert C \rVert)^{1/n} \big( \lVert (C A)^{n-1} \rVert^{1/(n-1)} \big)^{(n-1)/n}$ olur. $A = 0$ ya da $C = 0$ ise iki yarıçap da $0$'dır. Değilse sağ yan $r(C A)$'ya yakınsar, dolayısıyla $r(A C) \le r(C A)$ olur ve öteki eşitsizlik simetriden çıkar.
2. $A C = C A$ olduğundan $(A C)^n = A^n C^n$ ve $\lVert (A C)^n \rVert^{1/n} \le \lVert A^n \rVert^{1/n} \lVert C^n \rVert^{1/n} \to r(A) r(C)$ olur. Toplam için $a > r(A)$ ve $c > r(C)$ olsun. @thm:sptr-gelfand gereğince öyle bir $m$ vardır ki her $k \ge 0$ için $\lVert A^k \rVert \le m a^k$ ve $\lVert C^k \rVert \le m c^k$ olur. Binom teoremi, birbiriyle değişmeli operatörler için geçerlidir, dolayısıyla şu geçerlidir:
$$ \lVert (A + C)^n \rVert \le \sum_{k=0}^{n} \binom{n}{k} \lVert A^k \rVert \lVert C^{n-k} \rVert \le m^2 (a + c)^n . $$
Demek ki $r(A + C) \le a + c$ ve $r(A + C) \le r(A) + r(C)$ olur.
3. $A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ ve $C = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$ için $A^2 = C^2 = 0$, dolayısıyla $r(A) = r(C) = 0$'dır. Toplamın özdeğerleri $\pm 1$'dir ve $A C = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$'dır, dolayısıyla $r(A + C) = r(A C) = 1$ olur.
:::

::: solution exr:sptr-self-adjoint
1. $\langle x, (z - T) x \rangle = z \lVert x \rVert^2 - \langle x, T x \rangle$'dir ve $\langle x, T x \rangle$ gerçektir. Demek ki sanal kısım $t \lVert x \rVert^2$'dir ve Cauchy-Schwarz eşitsizliği gereğince $|t| \lVert x \rVert^2 \le \lVert x \rVert \lVert (z - T) x \rVert$ olur.
2. Bir $x$ birim vektörü için $c = \langle x, T x \rangle \in [a, b]$ ve $\lVert (z - T) x \rVert \ge |\langle x, (z - T) x \rangle| = |z - c| \ge \operatorname{dist}(z, [a, b])$ olur. Ölçekleyerek her $x$'e geçin.
3. $d = \operatorname{dist}(z, [a, b]) > 0$ olsun. 2\. madde gereğince $z - T$ birebirdir ve @thm:bop-closed-range gereğince görüntü kümesi kapalıdır. Eşleniği $\overline{z} - T$'dir ve $\operatorname{dist}(\overline{z}, [a, b]) = d$'dir, dolayısıyla eşlenik birebirdir ve @prop:sptr-kernel-range gereğince $z - T$'nin görüntü kümesi yoğundur. Demek ki $z - T$ örtendir ve tersinin normu en çok $1/d$'dir.
4. $[x, y] = \langle x, P y \rangle$ formu $x$'te eşlenik doğrusal ve $y$'de doğrusaldır; $P^* = P$ olduğundan $[y, x] = \overline{[x, y]}$'dir ve $[x, x] \ge 0$'dır. $|\gamma| = 1$ ve $\gamma [x, y] = |[x, y]|$ olan bir $\gamma$ seçin. Gerçek $\tau$ için şu geçerlidir:
$$ 0 \le [x + \tau \gamma y, x + \tau \gamma y] = [x, x] + 2 \tau \, |[x, y]| + \tau^2 [y, y] . $$
$[y, y] > 0$ ise bu ikinci dereceden ifadenin diskriminantı en çok $0$'dır. $[y, y] = 0$ ise $\tau$'nun doğrusal fonksiyonu işaret değiştiremez, dolayısıyla $[x, y] = 0$'dır. İki durumda da $|[y, x]|^2 \le [x, x] [y, y]$ olur. $\langle x_n, T x_n \rangle \to b$, dolayısıyla $[x_n, x_n] \to 0$ olan $x_n$ birim vektörlerini ve $y = P x_n$'yi alın:
$$ \lVert P x_n \rVert^4 = |[P x_n, x_n]|^2 \le [x_n, x_n] \, \langle P x_n, P^2 x_n \rangle \le [x_n, x_n] \, \lVert P \rVert^3 \to 0 . $$
Demek ki $(b - T) x_n \to 0$ olur, $b$ bir yaklaşık özdeğerdir ve $b \in \sigma(T)$'dir. $a$ için bunu, en büyük değeri $-a$ olan $-T$'ye uygulayın.
:::

::: solution exr:sptr-boundary
1. $\sigma(T)$ kapalı olduğundan $z \in \sigma(T)$ ve $\operatorname{dist}(z_n, \sigma(T)) \le |z_n - z|$ olur. @eq:sptr-distance gereğince $\lVert R(z_n) \rVert \ge 1/|z_n - z| \to \infty$ olur.
2. Böyle $y_n$'ler normun tanımı gereğince vardır. $(z_n - T) x_n = y_n / \lVert R(z_n) y_n \rVert$ olmak üzere $(z - T) x_n = (z - z_n) x_n + (z_n - T) x_n$ yazın. Demek ki $\lVert (z - T) x_n \rVert \le |z - z_n| + 2/\lVert R(z_n) \rVert \to 0$ olur.
3. $\lVert (z - S) x \rVert \ge \big| \lVert S x \rVert - |z| \lVert x \rVert \big| = |1 - |z|| \, \lVert x \rVert$'tir. Demek ki $S$'nin her yaklaşık özdeğeri çember üzerindedir ve @prop:sptr-boundary gereğince $\sigma(S)$'nin her sınır noktası da öyledir. Böylece $\sigma(S) \cap \mathbb{D}$ açıktır ve $\mathbb{D}$ içinde kapalıdır. $S$ örten olmadığından $0$'ı içerir. $\mathbb{D}$ diski bağlantılıdır, dolayısıyla $\mathbb{D} \subseteq \sigma(S)$ olur. $\sigma(S)$ kapalı ve $\lVert S \rVert = 1$ olduğundan $\sigma(S) = \overline{\mathbb{D}}$'dir.
:::

::: solution exr:sptr-numerical-range-operators
1. $\lVert f \rVert = 1$ olsun. O zaman $\langle f, M f \rangle = \int_0^1 x |f(x)|^2 \, dx$ ve $1 - \langle f, M f \rangle = \int_0^1 (1 - x) |f(x)|^2 \, dx$ olur. $0 < x < 1$ için $x > 0$ ve $1 - x > 0$ olduğundan her integral yalnızca hemen her yerde $f = 0$ ise $0$'dır. Demek ki iki integral de pozitiftir ve $W(M) \subseteq (0, 1)$ olur. $0 < t < 1$ olsun ve $I = [t - \frac{1}{2n}, t + \frac{1}{2n}] \subseteq [0, 1]$ olan bir $n$ alın. $f = \sqrt{n} \, \mathbb{1}_I$ için $\lVert f \rVert = 1$ ve $\langle f, M f \rangle = n \int_I x \, dx = t$ olur. Demek ki $W(M) = (0, 1)$'dir ve bu küme kapalı değildir. Kapanışı $[0, 1] = \sigma(M)$'dir ve @thm:sptr-self-adjoint teoreminin $a = 0$ ve $b = 1$ değerlerine ulaşılmaz.
2. $x_0 = 0$ ile $(S x)_k = x_{k-1}$ ve $(S^* x)_k = x_{k+1}$ olduğundan
$$ \langle x, T x \rangle = \sum_{k \ge 2} \overline{x_k} \, x_{k-1} + \sum_{k \ge 1} \overline{x_k} \, x_{k+1} = \sum_{k \ge 1} \overline{x_{k+1}} \, x_k + \overline{\sum_{k \ge 1} \overline{x_{k+1}} \, x_k} , $$
yani $2 \operatorname{Re} \sum_{k \ge 1} \overline{x_{k+1}} \, x_k$ elde edilir. $2 p q \le p^2 + q^2$ gereğince şu geçerlidir:
$$ |\langle x, T x \rangle| \le \sum_{k \ge 1} 2 |x_k| |x_{k+1}| \le \sum_{k \ge 1} \big( |x_k|^2 + |x_{k+1}|^2 \big) \le 2 \lVert x \rVert^2 . $$
$|\langle x, T x \rangle| = 2 \lVert x \rVert^2$ ise ortadaki eşitsizlik bir eşitliktir, dolayısıyla her $k$ için $|x_k| = |x_{k+1}|$ olur. O zaman $|x_k|$ sabittir ve $x \in \ell^2$ olduğundan $0$'dır. Demek ki bir $x$ birim vektörü için $|\langle x, T x \rangle| < 2$'dir.
3. 2\. madde gereğince $\langle u, T u \rangle = 2 \sum_{k=1}^{n-1} \frac1n = \frac{2 (n - 1)}{n}$'dir. $v$ için, $(-1)^{k+1} (-1)^k = -1$ olduğundan her terim işaret değiştirir, dolayısıyla $\langle v, T v \rangle = - \frac{2 (n - 1)}{n}$ olur. $n \ge 2$ olsun. O zaman $u$ ve $v$ doğrusal bağımsızdır, dolayısıyla $0 \le s \le 1$ için $x_s = ((1 - s) u + s v)/\lVert (1 - s) u + s v \rVert$ bir birim vektördür ve $s$'ye sürekli olarak bağlıdır. $s \mapsto \langle x_s, T x_s \rangle$ fonksiyonu süreklidir ve $T$ öz-eşlenik olduğundan gerçektir. Ara değer teoremi gereğince $- \frac{2(n - 1)}{n}$ ile $\frac{2(n - 1)}{n}$ arasındaki her değeri alır. $n \to \infty$ alın. 2\. madde ile $W(T) = (-2, 2)$ olur.
4. 3\. madde gereğince @thm:sptr-self-adjoint teoremindeki $a$ ve $b$ sayıları $-2$ ve $2$'dir, dolayısıyla ikisi de $\sigma(T)$ içindedir. $\pm 2$ için birim bir $x$ özvektörü $\langle x, T x \rangle = \pm 2$ verirdi; bu, 2. madde ile çelişir. Demek ki $\pm 2$ özdeğer değildir. @thm:sptr-normal-radius gereğince $T$'nin artık spektrumu yoktur, dolayısıyla $\pm 2$, $\sigma_c(T)$ içindedir.
:::

::: solution exr:sptr-toeplitz-hausdorff
1. $\alpha = \langle u, T u \rangle$ ve $\beta = \langle v, T v \rangle$ olsun. $v = c u$ ise $|c| = 1$ ve $\beta = \alpha$'dır. Değilse $E$'nin boyutu $2$'dir. $x \in E$ için $\langle x, P T x \rangle = \langle P x, T x \rangle = \langle x, T x \rangle$ olur. Demek ki $P T$'nin $E$ üzerindeki sayısal değer kümesi $W(T)$'nin içindedir ve $\alpha$ ile $\beta$'yı içerir. @exr:cip-numerical-range gereğince dışbükeydir, dolayısıyla $\alpha$'dan $\beta$'ya doğru parçasını içerir.
2. Bir $x$ birim vektörü için $|\langle x, (z - T) x \rangle| = |z - \langle x, T x \rangle| \ge d$'dir ve Cauchy-Schwarz eşitsizliği $\lVert (z - T) x \rVert \ge d$ verir. $\langle x, T^* x \rangle = \langle T x, x \rangle$, $\langle x, T x \rangle$'in karmaşık eşleniği olduğundan, $W(T^*)$, $W(T)$'nin karmaşık eşleniğidir ve $\overline{z}$'nin onun kapanışına uzaklığı $d$'dir. Aynı akıl yürütme uygulanır.
3. 2\. madde ve @thm:bop-closed-range gereğince $z - T$ birebirdir ve görüntü kümesi kapalıdır. $\overline{z} - T^*$ eşleniği birebirdir, dolayısıyla @prop:sptr-kernel-range gereğince görüntü kümesi yoğundur. Demek ki $z - T$ tersinirdir ve $z \notin \sigma(T)$ olur.
4. Bir $x$ birim vektörü için $|\langle x, S x \rangle| \le \lVert x \rVert \lVert S x \rVert = 1$'dir ve eşitlik yalnızca $S x$, $x$'in bir katı ise vardır; bunu @ex:sptr-shift-no-eigenvalue dışlar. Demek ki $W(S) \subseteq \mathbb{D}$ ve 3. madde gereğince $\overline{\mathbb{D}} = \sigma(S) \subseteq \overline{W(S)} \subseteq \overline{\mathbb{D}}$ olur. Üniter $U = \operatorname{diag}(e^{ikt})$ operatörü $U^* S U = e^{-it} S$ verir, dolayısıyla $W(S)$, @exr:sptr-jordan-three alıştırmasındaki gibi dönmeler altında değişmez. $w \in \mathbb{D}$ olsun. $\overline{W(S)} = \overline{\mathbb{D}}$ olduğundan bir $p \in W(S)$ için $|p| > |w|$'dir. $|p|$ yarıçaplı çember $W(S)$'nin içindedir ve $w$ o çemberin bir kirişi üzerindedir. 1\. madde gereğince $w \in W(S)$ olur. Demek ki $W(S) = \mathbb{D}$'dir.
:::

::: solution exr:sptr-gelfand-ring
1. $\lVert 1 - b \rVert < 1$ ise $\lVert (1 - b)^n \rVert \le \lVert 1 - b \rVert^n$ olduğundan $\sum_n (1 - b)^n$ Neumann serisi $A$ içinde yakınsar ve toplamı $b$'nin bir tersidir. @thm:sptr-closed-bounded teoreminin ispatı bundan sonra $z - T$ yerine $z 1 - a$ ile kelimesi kelimesine işler.
2. Rezolvent özdeşliği ve @lem:sptr-cauchy-riemann, $f \in A^*$ için $g(z) = f(R(z))$ ile, aynı ispatlarla geçerlidir. $\sigma(a)$ boş ise ortalamalar her $f$ için $f(a^{-1}) = 0$ verir, dolayısıyla normlayan fonksiyoneller gereğince $a^{-1} = 0$ olur; bu, $a^{-1} a = 1 \ne 0$ ile çelişir. Formül için, @prop:sptr-polynomial-mapping önermesindeki çarpanlara ayırma, $z \in \sigma(a)$ için $z^n \in \sigma(a^n)$ verir, dolayısıyla $|z|^n \le \lVert a^n \rVert$ olur. @thm:sptr-gelfand teoreminin $h(z) = z^{n+1} f(R(z))$ ile ispatı, $\rho > r(a)$ için $|f(a^n)| \le C_\rho \rho^{n+1} \lVert f \rVert$, dolayısıyla $\lVert a^n \rVert \le C_\rho \rho^{n+1}$ verir.
3. $z$ fonksiyonu için $\zeta$ yazın. $A$ içinde $w - \zeta$'nın, ancak ve ancak çember üzerinde sıfırı yoksa, yani $|w| \ne 1$ ise tersi vardır. Demek ki $A$ içindeki spektrum çemberdir. $B$ içinde, $|w| > 1$ için $\sum_n \zeta^n w^{-n-1}$ serisi çember üzerinde $1/(w - \zeta)$'ya düzgün yakınsar, dolayısıyla bu $w$'ler spektrumda değildir. $B$ içindeki bir ters $A$ içinde de bir terstir, dolayısıyla çember $B$ içindeki spektrumdadır. $|w| < 1$ olsun ve $c \in B$'nin $w - \zeta$'nın bir tersi olduğunu varsayın. Çember üzerinde düzgün olarak $p_n \to c$ olan $p_n$ polinomlarını alın. $q_n(z) = (w - z) p_n(z) - 1$ polinomları çember üzerinde düzgün olarak $0$'a yakınsar. Maksimum modül ilkesi (@cor:cif-maximum-boundary) gereğince $\overline{\mathbb{D}}$ üzerinde $0$'a yakınsarlar. Ama her $n$ için $q_n(w) = -1$'dir. Demek ki $B$ içindeki spektrum $\overline{\mathbb{D}}$'dir.
:::

::: solution exr:sptr-volterra-compute
Tablo, $N = 800$ için yuvarlanmış değerleri veriyor.

| $n$ | $\lVert V_N^n \rVert$ | $1/n!$ | $\lVert V_N^n \rVert^{1/n}$ | $(1/n!)^{1/n}$ | $n! \, \lVert V_N^n \rVert$ |
| --- | --- | --- | --- | --- | --- |
| $1$ | $0.63662$ | $1$ | $0.6366$ | $1$ | $0.6366$ |
| $2$ | $0.28441$ | $0.5$ | $0.5333$ | $0.7071$ | $0.5688$ |
| $3$ | $0.090812$ | $0.16667$ | $0.4495$ | $0.5503$ | $0.5449$ |
| $5$ | $4.3852 \cdot 10^{-3}$ | $8.3333 \cdot 10^{-3}$ | $0.3376$ | $0.3839$ | $0.5262$ |
| $10$ | $1.4133 \cdot 10^{-7}$ | $2.7557 \cdot 10^{-7}$ | $0.2065$ | $0.2208$ | $0.5129$ |
| $15$ | $3.8897 \cdot 10^{-13}$ | $7.6472 \cdot 10^{-13}$ | $0.1488$ | $0.1557$ | $0.5087$ |
| $20$ | $2.0830 \cdot 10^{-19}$ | $4.1103 \cdot 10^{-19}$ | $0.1164$ | $0.1204$ | $0.5068$ |

1. İlk değer, @ex:bop-volterra-norm örneğindeki gibi, beş basamağa kadar $\lVert V \rVert = 2/\pi$'dir. Her değer $1/n!$ sınırının altındadır; büyük $n$ için yaklaşık $2$ çarpanı kadar.
2. Kestirimler, @prop:sptr-volterra önermesinin söylediği gibi $0$'a azalır, ama yavaşça. Stirling formülü gereğince $(1/n!)^{1/n}$, $e/n$ gibi davranır ve kestirimler bu sınırı yakından izler.
3. Çarpımlar azalır ve $\frac12$ yakınında durulur gibi görünür. Bu, tablodan bir gözlemdir ve bölüm onu ispatlamaz.
:::

::: solution exr:sptr-lean
Madde 1 için bir çözüm şudur:

```lean
example {A : Type*} [NormedRing A] [NormedAlgebra ℂ A] [CompleteSpace A] [Nontrivial A]
    (a : A) : ∃ z : ℂ, ¬ IsUnit (algebraMap ℂ A z - a) := by
  obtain ⟨z, hz⟩ := spectrum.nonempty a
  exact ⟨z, hz⟩
```
`z ∈ spectrum ℂ a` üyeliği, tanım gereğince `¬ IsUnit (algebraMap ℂ A z - a)` önermesidir, dolayısıyla `hz` gereken türdedir.

Madde 2 için `[Nontrivial A]`, $A$'nın iki farklı elemanı olduğunu, dolayısıyla $1 \ne 0$ olduğunu söyler; $A = B(X)$ için bu, ancak ve ancak $X \ne \{0\}$ ise geçerlidir. `[CompleteSpace A]`, $X$'in tamlığına karşılık gelir, çünkü $X$ tam iken $B(X)$ de tamdır. $A = B(X)$ ve $a = T$ ile $z \in$ `spectrum ℂ T`, $z - T$'nin $B(X)$ içinde tersi olmadığını söyler; bu, $z \in \sigma(T)$ demektir.
:::
