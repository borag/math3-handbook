---
title: "Çözümler"
source: content/N7-functional-analysis/03-bounded-operators/solutions.md
source_hash: "769135f8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bop-examples
1. $V x^2 = x^3/3$ ve $M x^2 = x^3$. $K x^2$ için $u(0) = u(1) = 0$ koşuluyla $-u'' = x^2$ denklemini çözün. O zaman $b = 0$ ve $a = \frac1{12}$ ile $u = -x^4/12 + a x + b$, dolayısıyla $K x^2 = (x - x^4)/12$ olur.
2. $S x = (0, 1, 2, 3, 0, \ldots)$, dolayısıyla $S^* S x = x$. $S^* x = (2, 3, 0, \ldots)$, dolayısıyla $S S^* x = (0, 2, 3, 0, \ldots)$.
3. $y < x$ için $V f(x) - V f(y) = \int_y^x f = \int_0^1 \mathbb{1}_{[y, x]} f$ olur. Cauchy-Schwarz eşitsizliği gereğince bunun mutlak değeri en çok $\lVert \mathbb{1}_{[y, x]} \rVert \, \lVert f \rVert = \sqrt{x - y} \, \lVert f \rVert$'dir. Demek ki $V f$ düzgün süreklidir.
:::

::: answer chk:bop-norm
1. Köşegen matris $(x_1, x_2)$'yi $(3 x_1, -4 x_2)$'ye gönderir, dolayısıyla normu en çok $4$'tür ve $e_2$, $4$ verir. Satır için Cauchy-Schwarz eşitsizliği gereğince $|x_1 + 2 x_2 + 2 x_3| \le 3 \lVert x \rVert_2$ olur ve $x = (1, 2, 2)/3$ noktasında eşitlik sağlanır. Demek ki normu, satırın Öklid normu olan $3$'tür.
2. $[0, 1]$ üzerinde $|2 - x| \le 2$ ve her $c > 0$ için $[0, c)$ üzerinde $|2 - x| > 2 - c$ olur, dolayısıyla $\lVert g \rVert_\infty = 2$'dir. @prop:bop-mult-norm gereğince $\lVert M_g \rVert = 2$ olur. $f \ne 0$ için, $x > 0$ ve $f(x) \ne 0$ olan her yerde, yani pozitif ölçülü bir kümede, $(2 - x)^2 f(x)^2 < 4 f(x)^2$ olur. Demek ki $\lVert M_g f \rVert < 2 \lVert f \rVert$'dir.
3. $\lVert T_y x \rVert = |\varphi(x)| \, \lVert y \rVert$. $\lVert x \rVert \le 1$ üzerinden supremum alın.
:::

::: answer chk:bop-inverse
1. $\lambda = 1$ ve $g = e^x$ ile $f(x) = e^x + \int_0^x e^{x - y} e^y \, dy = (1 + x) e^x$ olur. Kontrol: $V f(x) = \int_0^x (1 + y) e^y \, dy = x e^x$ ve $f - V f = e^x$.
2. Evet. $g(x) = x + 2 \ge 2$ ile $M + 2 I = M_g$'dir. @exr:bop-mult-range gereğince tersi $M_{1/(x + 2)}$'dir ve @prop:bop-mult-norm gereğince tersinin normu $\lVert 1/(x + 2) \rVert_\infty = \frac12$'dir.
3. @ex:bop-volterra-norm gereğince $\lVert \lambda V \rVert = 2 |\lambda|/\pi$'dir ve bu, ancak ve ancak $|\lambda| < \pi/2$ ise $1$'den küçüktür. Daha büyük $|\lambda|$ için $V^n$ kuvvetleri üzerindeki sınır gerekir.
:::

::: answer chk:bop-dual
1. Fonksiyonel, $b = (1, -2, 3, 0, \ldots)$ ile $\varphi_b$'dir. Normu $\ell^1$ üzerinde $\lVert b \rVert_\infty = 3$, $\ell^2$ üzerinde $\lVert b \rVert_2 = \sqrt{14}$ ve $c_0$ üzerinde $\lVert b \rVert_1 = 6$'dır.
2. Burada $b_k = 2^{-k}$'dir. $\ell^1$ üzerinde norm $\lVert b \rVert_\infty = \frac12$'dir ve ona $e_1$'de ulaşılır. $\ell^2$ üzerinde norm $(\sum_k 4^{-k})^{1/2} = 1/\sqrt3$'tür ve ona $x = b/\lVert b \rVert_2$'de ulaşılır. $c_0$ üzerinde norm $\lVert b \rVert_1 = 1$'dir ve ona ulaşılmaz: $|x_k| \le 1$ ile $\sum_k 2^{-k} x_k = 1$ olması her $k$ için $x_k = 1$ olmasını zorunlu kılar.
3. Son adımda: $p < \infty$ için $c_{00}$, $\ell^p$ içinde yoğundur. $\ell^\infty$ içinde $(1, 1, \ldots)$ dizisinin $c_{00}$'a uzaklığı $1$'dir.
:::

::: answer chk:bop-measures
1. Ölçü, toplam değişimi $3$ olan $\delta_0 + \delta_{1/2} + \delta_1$'dir. Demek ki norm $3$'tür ve ona $u = 1$'de ulaşılır.
2. Ölçü $x \, dx - \delta_1$'dir. İki parça karşılıklı tekildir, dolayısıyla norm $\int_0^1 x \, dx + 1 = \frac32$'dir. Norma ulaşılmaz: $|u| \le 1$ olan ve $\frac32$ değerini veren bir $u$ için hemen her yerde $u = 1$ ve $u(1) = -1$ olması gerekir ve bunu hiçbir sürekli $u$ sağlamaz.
3. $-|u| \le u \le |u|$ ve pozitiflikten $|f(u)| \le f(|u|)$ çıkar. $|u| \le \lVert u \rVert_\infty \cdot 1$ eşitsizliğinden $f(|u|) \le \lVert u \rVert_\infty f(1)$ çıkar. Demek ki $\lVert f \rVert \le f(1)$ olur ve $u = 1$ eşitliği verir.
:::

::: answer chk:bop-kernel-range
1. $\ker S^* = \{ t e_1 : t \in \mathbb{R} \}$'dir ve $S^* (S x) = x$ olduğundan görüntü kümesi $\ell^2$'dir. İkisi de kapalıdır.
2. $F = x^{1/2}$ mutlak süreklidir ve $F(0) = 0$'dır, ama $F'(x)^2 = 1/(4x)$ integrallenebilir değildir. Demek ki $F' \notin L^2$ olur ve $x^{1/2}$ görüntü kümesinde değildir. $x^{3/4}$ için $F'(x)^2 = \frac{9}{16} x^{-1/2}$ integrallenebilirdir, dolayısıyla $x^{3/4} = V(\frac34 x^{-1/4})$ görüntü kümesindedir.
3. $M + I = M_{x + 1}$ ve $|x + 1| \ge 1$ olduğundan $c = 1$ ile $\lVert (M + I) f \rVert \ge \lVert f \rVert$ olur. $M - \frac12 I = M_{x - 1/2}$ alttan sınırlı değildir: $f_n = \sqrt{n} \, \mathbb{1}_{[1/2, 1/2 + 1/n]}$ için $\lVert f_n \rVert = 1$ ve $\lVert (M - \frac12 I) f_n \rVert^2 = n \int_0^{1/n} t^2 \, dt = 1/(3 n^2)$ olur.
:::

::: answer chk:bop-isometry
1. $P$ dönüşümü doğrusaldır; yalnızca terimlerin sırasını değiştirir, dolayısıyla normu korur; ayrıca $P^2 = I$ olduğundan örtendir. Kutuplama gereğince iç çarpımları korur. Demek ki $P$ üniterdir.
2. Hayır. $\lVert e_1 \rVert = 1$ iken $S^* e_1 = 0$'dır.
3. $\langle f, u_1 \rangle = \frac12$. $\langle f, u_2 \rangle = \sqrt2 \int_0^{1/2} \cos(2\pi x) \, dx = 0$. $\langle f, u_3 \rangle = \sqrt2 \int_0^{1/2} \sin(2\pi x) \, dx = \sqrt2 \cdot 2/(2\pi) = \sqrt2/\pi$.
:::

## Alıştırmalar

::: solution exr:bop-mult-square
$\lVert g \rVert_\infty = 1$, dolayısıyla @prop:bop-mult-norm gereğince $\lVert M_g \rVert = 1$ olur. $f \ne 0$ için, $0 < x < 1$ ve $f(x) \ne 0$ olan her yerde $x^4 f(x)^2 < f(x)^2$ olur, dolayısıyla $\lVert M_g f \rVert < \lVert f \rVert$'dir. $f = 1$ için $\lVert M_g 1 \rVert^2 = \int_0^1 x^4 \, dx = \frac15$, dolayısıyla oran $1/\sqrt5 \approx 0.447$'dir. $f_n$ için $\lVert f_n \rVert = 1$ ve şu olur:
$$ \lVert M_g f_n \rVert^2 = n \int_{1 - 1/n}^1 x^4 \, dx = \frac{n}{5} \Big( 1 - \big( 1 - \tfrac1n \big)^5 \Big) \ge \big( 1 - \tfrac1n \big)^4 . $$
Demek ki oran en az $(1 - 1/n)^2$'dir ve $1$'e yakınsar.
:::

::: solution exr:bop-volterra-small
$V^2 1 = x^2/2$, $V^3 1 = x^3/6$ ve $V^2 x = V(x^2/2) = x^3/6$ olur. O zaman $\lVert V^3 1 \rVert^2 = \int_0^1 x^6/36 \, dx = \frac1{252}$, dolayısıyla $\lVert V^3 1 \rVert = 1/\sqrt{252} \approx 0.0630$'dur. $\lVert 1 \rVert = 1$ olduğundan bu, $1/3! \approx 0.167$ sınırının altındadır. @prop:bop-volterra-powers önermesinin daha keskin $1/(2! \sqrt{30}) \approx 0.0913$ sınırı daha yakındır.
:::

::: solution exr:bop-functional-norm
$m$ Lebesgue ölçüsü olmak üzere ölçü $\nu = \delta_0 + \delta_1 - 2 m$'dir. Üç parça karşılıklı tekildir, dolayısıyla $\lVert f \rVert = |\nu|([0, 1]) = 1 + 1 + 2 = 4$ olur. Norma ulaşılmaz: $|u| \le 1$ ile $4$ değeri için $u(0) = u(1) = 1$ ve hemen her yerde $u = -1$ olması gerekir ve bunu hiçbir sürekli $u$ sağlamaz. $[\delta, 1 - \delta]$ üzerinde $u = -1$, $u(0) = u(1) = 1$ ve $u$, $[0, \delta]$ ve $[1 - \delta, 1]$ üzerinde doğrusal olsun. İki doğrusal parçanın integrali $0$'dır, dolayısıyla $\int_0^1 u = -(1 - 2\delta)$ ve $f(u) = 2 + 2 (1 - 2\delta) = 4 - 4\delta$ olur. $\delta = 0.02$ için bu $3.92$'dir.
:::

::: solution exr:bop-matrix-norm
$A^{\mathsf{T}} A$'nın satırları $(1, 2)$ ve $(2, 5)$, özdeğerleri $3 \pm 2\sqrt2 = (1 \pm \sqrt2)^2$'dir. Demek ki $\lVert A \rVert = 1 + \sqrt2 \approx 2.414$ olur. Maksimum normuyla $\lVert A x \rVert_\infty \le \max(|x_1| + 2|x_2|, |x_2|) \le 3 \lVert x \rVert_\infty$ olur ve $x = (1, 1)$, $3$ verir: norm, en büyük satır toplamı olan $3$'tür. $\lVert \cdot \rVert_1$ ile $\lVert A x \rVert_1 \le |x_1| + 3 |x_2| \le 3 \lVert x \rVert_1$ olur ve $x = e_2$, $3$ verir: norm, en büyük sütun toplamı olan $3$'tür.
:::

::: solution exr:bop-dual-c
1. $|f_a(x)| \le |a_0| \, |\lim x| + \sum_{k \ge 1} |a_k| |x_k| \le \lVert a \rVert_1 \lVert x \rVert_\infty$ olur. Alt sınır için $n$'yi sabitleyin ve $x = (\operatorname{sgn} a_1, \dots, \operatorname{sgn} a_n, \operatorname{sgn} a_0, \operatorname{sgn} a_0, \ldots)$ olsun. O zaman $\lim x = \operatorname{sgn} a_0$ ve $f_a(x) \ge |a_0| + \sum_{k \le n} |a_k| - \sum_{k > n} |a_k|$ olur; bu alt sınır $\lVert a \rVert_1$'e yakınsar.
2. $f$'nin $c_0$'a kısıtlaması, bir $b \in \ell^1$ için $b_k = f(e_k)$ olan $\varphi_b$'dir (@thm:bop-dual-ell1, @exr:nsp-dual-c0). $k \ge 1$ için $a_k = b_k$ ve $a_0 = f(\mathbf{1}) - \sum_{k \ge 1} b_k$ olsun. $L = \lim x$ olmak üzere $x = L \mathbf{1} + y$ için şu olur:
$$ f(x) = L f(\mathbf{1}) + \sum_{k \ge 1} b_k (x_k - L) = L a_0 + \sum_{k \ge 1} a_k x_k = f_a(x) . $$
$f = f_a$ ise $k \ge 1$ için $a_k = f(e_k)$ ve $a_0 = f(\mathbf{1}) - \sum_{k \ge 1} a_k$ olur, dolayısıyla $a$ tektir.
3. İzometrik izomorf olmayan iki uzayın dualleri izometrik izomorf olabilir. Demek ki dual, uzayı belirlemez.
:::

::: solution exr:bop-resolvent-lambda
@prop:bop-volterra-powers gereğince $\lambda^n V^n$'nin $y < x$ üzerindeki çekirdeği $\lambda^n (x - y)^{n-1}/(n - 1)!$'dir. İntegral operatörlerinin toplamının çekirdeği çekirdeklerin toplamıdır ve $N$ üzerinden tümevarım iddiayı verir. $f - 2 V f = x$ için, $\lambda = 2$ ile @thm:bop-volterra-inverse şunu verir:
$$ f(x) = x + 2 \int_0^x e^{2(x - y)} y \, dy = x + \Big( \frac{e^{2x} - 1}{2} - x \Big) = \frac{e^{2x} - 1}{2} . $$
Kontrol: $F = V f = (e^{2x} - 1)/4 - x/2$ için $F(0) = 0$'dır ve $F' = f$ ile $x + 2 F = (e^{2x} - 1)/2$ birbirine eşittir.
:::

::: solution exr:bop-schur-hilbert-kernel
$1/(x + y)$ çekirdeği pozitif ve simetriktir. Verilen integral gereğince $\int_0^\infty y^{-1/2}/(x + y) \, dy = \pi x^{-1/2}$ olur, dolayısıyla @prop:bop-schur önermesinin iki koşulu da $\alpha = \beta = \pi$ ile sağlanır. Demek ki $\lVert T \rVert \le \pi$ olur. Bu, Hilbert eşitsizliğinin sürekli biçimidir ve $\pi$ yine en iyi sabittir.
:::

::: solution exr:bop-mult-range
1. $|g| \ge c$ ise $1/g \in L^\infty$ ve $M_{1/g} M_g = M_g M_{1/g} = I$ olur. Karşıt olarak $R = M_g^{-1}$ olsun. O zaman $\lVert f \rVert = \lVert R M_g f \rVert \le \lVert R \rVert \, \lVert M_g f \rVert$ olur. $0 < c < 1/\lVert R \rVert$ ve $A = \{ |g| < c \}$ olsun. $m(A) > 0$ ise $f = \mathbb{1}_A$, $\lVert M_g f \rVert \le c \lVert f \rVert < \lVert f \rVert / \lVert R \rVert$ verir; bu ise yanlıştır. Demek ki hemen her yerde $|g| \ge c$ olur.
2. Hemen her yerde $g \ne 0$ ise $g f = 0$ olması hemen her yerde $f = 0$ olmasını zorunlu kılar. $Z = \{ g = 0 \}$ kümesinin ölçüsü pozitif ise $M_g \mathbb{1}_Z = 0$ olur. Yoğunluk için $A_n = \{ |g| \ge 1/n \}$ ve $u \in L^2[0, 1]$ olsun. O zaman $u \mathbb{1}_{A_n} = M_g (u \mathbb{1}_{A_n}/g)$ ve $|u \mathbb{1}_{A_n}/g| \le n |u|$ olur. $A_n$ kümeleri büyüyerek tam ölçülü bir kümeye gider, dolayısıyla monoton yakınsaklık gereğince $\lVert u - u \mathbb{1}_{A_n} \rVert \to 0$ olur.
3. Görüntü kümesi $\{ u : u/(x - \frac12) \in L^2[0, 1] \}$'dir. Madde 2 gereğince yoğundur. $1/(x - \frac12)^2$, $\frac12$ yakınında integrallenebilir olmadığından $1$'i içermez. Bütün uzay olmayan yoğun bir alt uzay kapalı değildir.
:::

::: solution exr:bop-weighted-shift
1. $\lVert T x \rVert_2^2 = \sum_k w_k^2 x_k^2 \le \sup_k w_k^2 \lVert x \rVert_2^2$ olur ve $T e_k = w_k e_{k+1}$, $\lVert T \rVert \ge |w_k|$ verir. Ayrıca $T^n e_k = w_k w_{k+1} \cdots w_{k+n-1} e_{k+n}$'dir. Demek ki $T^n$ yine ağırlıklı bir kaydırmadır; $n$ yer kaydırır ve ağırlıkları bu çarpımlardır; aynı akıl yürütme normunu verir.
2. $w_k = 1/k$ için çarpım $1/(k (k + 1) \cdots (k + n - 1))$'dir; $k = 1$'de en büyüktür ve orada $1/n!$'dir. Demek ki $\sum_n \lVert \lambda^n T^n \rVert \le e^{|\lambda|}$ olur ve @prop:cmap-neumann, $I - \lambda T$'yi tersinir yapar.
3. $(I - \lambda T)^{-1} e_1 = \sum_n \lambda^n T^n e_1 = \sum_{n \ge 0} (\lambda^n/n!) e_{n+1}$, yani $(1, \lambda, \lambda^2/2!, \lambda^3/3!, \ldots)$ dizisidir. Kontrol: $y_{n+1} = \lambda^n/n!$ ise $n \ge 1$ için $\lambda (T y)_{n+1} = \lambda \cdot \frac1n \cdot \lambda^{n-1}/(n - 1)! = y_{n+1}$ olur, dolayısıyla $y - \lambda T y = e_1$'dir.
:::

::: solution exr:bop-unbounded-functional
1. $\lVert x_n \rVert = 1$ iken $|f(x_n)| = n$'dir, dolayısıyla her $x$ için $|f(x)| \le C \lVert x \rVert$ olan bir $C$ yoktur.
2. $z \in X$ ve $v_n = x_n/n$ olsun. O zaman $f(v_n) = 1$ ve $\lVert v_n \rVert = 1/n$ olur. $z - f(z) v_n$ vektörleri $\ker f$ içindedir ve $z$'ye yakınsar. Demek ki $\ker f$ yoğundur. $f(x_1) = 1$ olduğundan $X$'in tamamı değildir, dolayısıyla kapalı değildir.
:::

::: solution exr:bop-k-norm
$u = \sin(\pi x)/\pi^2$ fonksiyonu $u(0) = u(1) = 0$ koşuluyla $-u'' = \sin(\pi x)$ denklemini çözer. Bu problemin iki çözümünün farkı doğrusaldır ve iki uçta $0$'dır, dolayısıyla $0$'dır. $f = \sin(\pi x)$ için problemi $K f$ çözdüğünden (Kısım 3.1) $K \sin(\pi x) = \sin(\pi x)/\pi^2$ olur. $K$'nin çekirdeği pozitif ve simetriktir, dolayısıyla @prop:bop-schur, $p = q = \sin(\pi x)$ ve $\alpha = \beta = 1/\pi^2$ ile uygulanır. Demek ki $\lVert K \rVert \le 1/\pi^2$ olur ve $f = \sin(\pi x)$ eşitliği verir. $1/\sqrt{90} \approx 0.1054$ sınırı $1/\pi^2 \approx 0.1013$'ten $\%4$ fazladır.
:::

::: solution exr:bop-hardy
1. Çekirdek $y < x$ için $1/x$, aksi hâlde $0$'dır. O zaman $\int_0^x x^{-1} y^{-1/2} \, dy = 2 x^{-1/2}$ ve $\int_y^\infty x^{-1} x^{-1/2} \, dx = 2 y^{-1/2}$ olur. Demek ki $\alpha = \beta = 2$ ve $\lVert P \rVert \le 2$'dir.
2. $\lVert f_\varepsilon \rVert^2 = \int_1^\infty x^{-1-2\varepsilon} \, dx = 1/(2\varepsilon)$. $x \ge 1$ için şu olur:
$$ P f_\varepsilon(x) = \frac1x \int_1^x y^{-1/2-\varepsilon} \, dy = \frac{x^{-1/2-\varepsilon} - x^{-1}}{\frac12 - \varepsilon} . $$
$[1, \infty)$ üzerinde $x^{-1}$ fonksiyonunun normu $1$'dir. Üçgen eşitsizliği gereğince $\lVert P f_\varepsilon \rVert \ge (1/\sqrt{2\varepsilon} - 1)/(\frac12 - \varepsilon)$ olur. Demek ki $\lVert P f_\varepsilon \rVert / \lVert f_\varepsilon \rVert \ge (1 - \sqrt{2\varepsilon})/(\frac12 - \varepsilon)$ olur ve bu alt sınır $\varepsilon \to 0$ iken $2$'ye yakınsar. Demek ki $\lVert P \rVert = 2$'dir.
:::

::: solution exr:bop-bounded-below-open
1. $\lVert A x \rVert \ge \lVert T x \rVert - \lVert (T - A) x \rVert \ge (c - \lVert A - T \rVert) \lVert x \rVert$ olur. Demek ki $T$ merkezli, $c$ yarıçaplı yuvar alttan sınırlı operatörlerden oluşur.
2. $\lVert (S - \lambda I) x \rVert \ge \lVert S x \rVert - |\lambda| \, \lVert x \rVert = (1 - |\lambda|) \lVert x \rVert$ olur. $|\lambda| < 1$ olduğundan $v \in \ell^2$ ve $v \ne 0$'dır. $y = (S - \lambda I) x$, dolayısıyla $y_1 = -\lambda x_1$ ve $y_{k + 1} = x_k - \lambda x_{k + 1}$ olsun. $\sum_k y_k \lambda^{k - 1}$ toplamı mutlak yakınsar ve teleskopik olarak $-\lambda x_1 + \sum_{k \ge 1} (x_k \lambda^k - x_{k + 1} \lambda^{k + 1}) = 0$ değerine iner. $v_k = \overline{\lambda}^{k - 1}$ olduğundan bu toplam $y$ ile $v$'nin iç çarpımıdır, dolayısıyla $y$, $v$'ye ortogonaldir. @thm:bop-closed-range gereğince görüntü kümesi kapalıdır. $\langle v, v \rangle \ne 0$ olduğundan $v$'yi içermez.
3. $S - \lambda I = -\lambda (I - S/\lambda)$ ve $\lVert S/\lambda \rVert = 1/|\lambda| < 1$'dir. Demek ki @prop:cmap-neumann onu tersinir yapar.
:::

::: solution exr:bop-dual-c0-attain
1. Yalnızca $a_1, \dots, a_n$ sıfırdan farklı olabiliyorsa, $a_1, \dots, a_n$'nin işaretleri ve ardından gelen sıfırlar $\lVert a \rVert_1$ verir. Karşıt olarak $\lVert x \rVert_\infty \le 1$ ve $\varphi_a(x) = \lVert a \rVert_1$ olsun. O zaman her terimi en az $0$ olan $\sum_k (|a_k| - a_k x_k) = 0$ olur, dolayısıyla $a_k \ne 0$ olan her yerde $|x_k| = 1$'dir. $x_k \to 0$ olduğundan yalnızca sonlu sayıda $a_k$ sıfırdan farklıdır.
2. $|b_k| = \lVert b \rVert_\infty$ ise $x = (\operatorname{sgn} b_k) e_k$'de norma ulaşılır. Karşıt olarak $b \ne 0$, $\lVert x \rVert_1 \le 1$ ve $\varphi_b(x) = \lVert b \rVert_\infty$ olsun. O zaman $\lVert b \rVert_\infty \le \sum_k |b_k| |x_k| \le \lVert b \rVert_\infty \sum_k |x_k| \le \lVert b \rVert_\infty$ olur. Demek ki $x_k \ne 0$ olan her yerde $|b_k| = \lVert b \rVert_\infty$'dur ve bir $x_k \ne 0$ vardır.
3. $b \ne 0$ için $x_k = \operatorname{sgn}(b_k) |b_k|^{q-1}/\lVert b \rVert_q^{q-1}$, yani @thm:bop-dual-ellp teoreminin ispatındaki test vektörü olsun. $(q - 1) p = q$ olduğundan $\lVert x \rVert_p = \lVert b \rVert_q^{q/p - q + 1} = 1$ ve $\varphi_b(x) = \lVert b \rVert_q^q/\lVert b \rVert_q^{q-1} = \lVert b \rVert_q$ olur.
:::

::: solution exr:bop-riesz-1909
1. Bir $\sum_i u(t_i) (\alpha(x_i) - \alpha(x_{i-1}))$ Riemann-Stieltjes toplamında yalnızca bir ucu $\frac12$ olan aralıklar $0$ olmayan terimler verir. $\frac12 = x_j$ ise bu terimlerin toplamı $u(t_j) - u(t_{j+1})$'dir. $t_j$ ve $t_{j+1}$ etiketlerinin $\frac12$'ye uzaklığı en çok incelik kadardır, dolayısıyla $u$'nun sürekliliği gereğince bu $0$'a yakınsar. $\frac12$ bölüntünün bir noktası değilse toplam $0$'dır. Demek ki integral $0$'dır. $0 < \frac12 < 1$ bölüntüsü $2$ değişimini verir ve hiçbir bölüntü daha fazlasını vermez. Demek ki $\alpha$ fonksiyonel tarafından belirlenmez ve $V_a^b(\alpha) = \lVert f \rVert$ eşitliği Kısım 3.5'teki normalleştirmeyi gerektirir.
2. @prop:bv-smooth-integrator gereğince $\int_0^1 u \, d\alpha = \int_0^1 u \, \alpha' = \int_0^1 u w$ olur. @prop:bv-lipschitz gereğince $V_0^1(\alpha) = \int_0^1 |w|$ olur. Fonksiyonelin yoğunluğu $w$'dir, dolayısıyla normu $\int_0^1 |w|$'dir (@prop:radn-density-parts).
3. Doğrusallık gereğince momentler $\Lambda$'yı polinomlar üzerinde belirler. Weierstrass teoremi gereğince (@thm:sw-weierstrass) polinomlar $C[0, 1]$ içinde yoğundur ve $\Lambda$ süreklidir. Demek ki momentleri aynı olan iki fonksiyonel eşittir. $\Lambda(u) = \int_0^1 u - u(\frac12)$ için momentler $\Lambda(x^k) = 1/(k + 1) - 2^{-k}$'dir. $0$ mertebeli moment $0$'dır.
:::

::: solution exr:bop-schur-1911
1. $\lVert a \rVert_2^2 = \sum_k k^{-1-\varepsilon} \le 1 + \int_1^\infty x^{-1-\varepsilon} \, dx = 1 + 1/\varepsilon$.
2. $x \in [i, i + 1]$ ve $y \in [j, j + 1]$ için $x^{-s} \le i^{-s}$, $y^{-s} \le j^{-s}$ ve $x + y \ge i + j - 1$ olur. Demek ki her $a_i a_j/(i + j - 1)$ terimi, en az $x^{-s} y^{-s} (x + y)^{-1}$'in $[i, i + 1] \times [j, j + 1]$ birim karesi üzerindeki integrali kadardır. Bu kareler $[1, \infty)^2$'yi örter.
3. $y = x t$ ile iç integral $x^{-s} \int_{1/x}^\infty t^{-s}/(1 + t) \, dt$'dir. $\int_0^{1/x} t^{-s}/(1 + t) \, dt \le \int_0^{1/x} t^{-s} \, dt = x^{s-1}/(1 - s)$ olduğundan çift integral en az şudur:
$$ I(s) \int_1^\infty x^{-2s} \, dx - \frac{1}{1 - s} \int_1^\infty x^{-1-s} \, dx = \frac{I(s)}{\varepsilon} - \frac{1}{s (1 - s)} . $$
4. Madde 1, 2 ve 3 gereğince şu olur:
$$ \lVert H \rVert \ge \frac{\langle H a, a \rangle}{\lVert a \rVert_2^2} \ge \frac{I(s)/\varepsilon - 1/(s (1 - s))}{1 + 1/\varepsilon} = \frac{I(s) - \varepsilon/(s (1 - s))}{1 + \varepsilon} . $$
$\frac14 \le s \le \frac34$ için $I$'nın integrandı en çok, integrallenebilir olan $(t^{-1/4} + t^{-3/4})/(1 + t)$'dir, dolayısıyla baskın yakınsaklık gereğince $I$, $\frac12$'de süreklidir. $t = r^2$ ile $I(\frac12) = 2 \int_0^\infty dr/(1 + r^2) = \pi$ olur. $s \to \frac12$ iken $\varepsilon \to 0$ olur ve sınır $\pi$'ye yakınsar. @thm:bop-hilbert-inequality ile birlikte $\lVert H \rVert = \pi$ elde edilir.
:::

::: solution exr:bop-compute
`Hilbert` kesitlerinde $\tau = 10^{-12}$ ile `Norm` şu değerleri verdi.

| $n$ | $\lVert H_n \rVert$ | $\pi - \lVert H_n \rVert$ | $(\pi - \lVert H_n \rVert) \log n$ |
|---|---|---|---|
| 10 | $1.7519197$ | $1.38967$ | $3.200$ |
| 100 | $2.1826961$ | $0.95890$ | $4.416$ |
| 1000 | $2.4431516$ | $0.69844$ | $4.825$ |
| 2000 | $2.5013338$ | $0.64026$ | $4.867$ |

Fark, $n$'nin her kuvvetinden daha yavaş azalır. Bu aralıkta $5/\log n$'ye yakındır. Bu eğilim sürseydi $0.1$'lik bir fark için $n$'nin $e^{50}$ dolayında olması gerekirdi. $(\sigma_2/\sigma_1)^2$ oranı $n = 10$'da $0.04$ ve $n = 1000$'de $0.26$ olduğundan kuvvet yöntemi yine de hızlı yakınsar.

@alg:bop-discretize algoritmasının matrisleri için değerler şunlardır.

| $n$ | $V$ | $K$ |
|---|---|---|
| 10 | $0.6353102$ | $0.1021586$ |
| 100 | $0.6366067$ | $0.1013295$ |
| 1000 | $0.6366196$ | $0.1013213$ |
| limit | $2/\pi = 0.6366198$ | $1/\pi^2 = 0.1013212$ |

$V$ için değerler, $\lVert P V P \rVert \le \lVert V \rVert$ sınırının gerektirdiği gibi, $2/\pi$'ye alttan yükselir. $K$ için değerler $1/\pi^2$'ye üstten iner ve hataları $8.4 \cdot 10^{-4}$, $8.3 \cdot 10^{-6}$ ve $8.3 \cdot 10^{-8}$'dir. Her hata bir önceki hatanın yaklaşık $1/100$'üdür, dolayısıyla hata $h^2$ mertebesindedir.
:::

::: solution exr:bop-lean
Mathlib'de `E →L[ℝ] F`, `ContinuousLinearMap.opNorm` operatör normuyla birlikte sınırlı doğrusal dönüşümlerin uzayıdır. `le_opNorm` lemması bu normu tanımlayan sınırdır. Bir `f : StrongDual ℝ E` fonksiyoneli bir `E →L[ℝ] ℝ` dönüşümüdür, dolayısıyla aynı lemma uygulanır.

```lean
import Mathlib.Analysis.Normed.Operator.Basic

variable {E F : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]
  [NormedAddCommGroup F] [NormedSpace ℝ F]

example (T : E →L[ℝ] F) (x : E) : ‖T x‖ ≤ ‖T‖ * ‖x‖ :=
  T.le_opNorm x

example (f : StrongDual ℝ E) (x : E) : ‖f x‖ ≤ ‖f‖ * ‖x‖ :=
  f.le_opNorm x
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
