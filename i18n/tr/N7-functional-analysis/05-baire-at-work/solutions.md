---
title: "Çözümler"
source: content/N7-functional-analysis/05-baire-at-work/solutions.md
source_hash: "2057f47e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:omap-examples
1. $|\delta_k f| = |f(1/k)| \le \lVert f \rVert_\infty$ olur ve $f = 1$ için eşitlik sağlanır. Demek ki $\lVert \delta_k \rVert = 1$'dir ve aile hem her noktada hem de normda sınırlıdır.
2. $T_k f = k \cdot \frac1k \sin k = \sin k$ olur ve bu $1$ ile sınırlıdır. Yakınsamaz. $\sin k \to L$ ise $2 \sin 1 \cos k = \sin(k + 1) - \sin(k - 1) \to 0$, dolayısıyla $\cos k \to 0$ olur. O zaman $\cos(k + 1) = \cos k \cos 1 - \sin k \sin 1 \to -L \sin 1$ limiti $0$ olmalıdır, dolayısıyla $L = 0$ olur ve bu $\sin^2 k + \cos^2 k = 1$ ile çelişir. Demek ki sınırlı fark bölümleri yakınsamak zorunda değildir ve $f$'nin $0$'da türevi yoktur.
3. 2\. madde $C[0, 1]$ üzerinde bozulur: $f = \sqrt{x}$ için $T_k f = \sqrt{k}$ sayıları sınırlı değildir. O zaman düzgün sınırlılık ilkesi bir çelişki vermez.
:::

::: answer chk:omap-banach-steinhaus
1. $\lVert T_n x \rVert = |x_n| \to 0$, dolayısıyla kuvvetli olarak $T_n \to 0$ olur. $T_n e_n = e_1$ olduğundan $\lVert T_n \rVert = 1$'dir ve normda yakınsama yoktur.
2. Evet. @prop:omap-quadrature önermesinin 1. koşulu $3$ sınırıyla sağlanır. Derecesi $d$ olan bir $p$ polinomu için her $n \ge d$'de $Q_n p = \int_0^1 p$ olur, dolayısıyla 2. koşul sağlanır.
3. Hayır. Elemanlarının $n$ normlarının bir sınırı yoktur, dolayısıyla @prop:omap-weakly-bounded, kümenin zayıf sınırlı olmadığını gösterir. Doğrudan, $y_n = n^{-3/4}$, $\langle y, n e_n \rangle = n^{1/4}$ olan bir $y \in \ell^2$ tanımlar.
:::

::: answer chk:omap-open-mapping
1. Hayır. $x y = 1$ kümesi kapalıdır ve görüntüsü olan $\mathbb{R} \setminus \{0\}$ kapalı değildir.
2. $\lVert x \rVert \le \sum_k \lVert x_k \rVert$ olur ve her terim $2^{1-k}$'den küçük olduğundan toplam $\sum_k 2^{1-k} = 2$'den küçüktür.
3. $T(B_X)$, $a^2 + (b/0.5)^2 < 1$ açık elipsidir. $B(0, 0.5)$'i içerir ve daha büyük bir yuvar içermez, dolayısıyla $\delta = 0.5$ ve $c = 4/\delta = 8$'dir. Her $y$'nin tek bir $T^{-1} y$ ters görüntüsü vardır ve $\lVert T^{-1} \rVert = 2$'dir. Demek ki en küçük $c$, $2$'dir ve ispat $4$ çarpanı yitirir.
:::

::: answer chk:omap-bounded-inverse
1. $V$, $L^2[0, 1]$ üzerine örten değildir ve $R$ görüntü kümesi kapalı değildir (@prop:bop-volterra-range). Demek ki teoremin hiçbir maddesi uygulanmaz.
2. $x = e_1 + \dots + e_n$ için $\lVert x \rVert_\infty = 1$ ve $\lVert x \rVert_1 = n$'dir. $\lVert \cdot \rVert_1$ normu $\ell^1$ üzerinde tamdır, dolayısıyla @prop:omap-equivalent-norms gereğince $(\ell^1, \lVert \cdot \rVert_\infty)$ uzayı tam değildir.
3. $D x = 0$, $x = 0$ verir. $D (k y_k) = y$ olduğundan görüntü kümesi $c_{00}$'ı içerir, dolayısıyla yoğundur. Örten değildir: örten olsaydı $D^{-1} x = (k x_k)$, @thm:omap-bounded-inverse gereğince sınırlı olurdu, ama $\lVert D^{-1} e_k \rVert = k$'dir.
:::

::: answer chk:omap-closed-graph
1. $x_n \in \ker T$ ve $x_n \to x$ olsun. O zaman $T x_n = 0 \to 0$, dolayısıyla $x \in \operatorname{dom} T$ ve $T x = 0$ olur. Karşıtı yanlıştır. $f$, $\ell^2$ üzerinde sınırsız bir fonksiyonel olsun (@exr:bop-unbounded-functional) ve $f(e_1) = 0$ olsun diye onun yerine $f - f(e_1) \langle e_1, \cdot \rangle$ alın. $T x = x + f(x) e_1$ olsun. $T x = 0$ ise $x = c e_1$ ve $f(x) = 0$, dolayısıyla $x = 0$ olur. Ama $T$, $\ell^2$'nin tamamında tanımlıdır ve sınırlı değildir, dolayısıyla @thm:omap-closed-graph gereğince kapalı değildir.
2. $\ell^2$ içinde $x^{(n)} \to x$ ve $M x^{(n)} \to y$ olsun. Her koordinatta $k x^{(n)}_k \to k x_k$ ve $k x^{(n)}_k \to y_k$ olur. Demek ki $y = (k x_k) \in \ell^2$'dir, $x$ tanım kümesindedir ve $M x = y$ olur. $M e_k = k e_k$ olduğundan $M$ sınırlı değildir.
3. $T$'yi iç çarpımın öteki yuvasına taşımak için her $y \in H$'de $T y$ gerekir ve @thm:omap-closed-graph, tanım kümesinin $H$'nin tamamı olmasını gerektirir.
:::

::: answer chk:omap-complemented
1. $(x, y) = (x - y/2, 0) + (y/2, y)$, dolayısıyla $P(x, y) = (x - y/2, 0)$ olur. $|x|, |y| \le 1$ için $|x - y/2| \le \frac32$'dir ve $(1, -1)$ noktasında eşitlik sağlanır. Demek ki $\lVert P \rVert = \frac32$'dir.
2. $(I - P)^2 = I - 2P + P^2 = I - P$ olur ve $I - P$ sınırlıdır. $P (I - P) = P - P^2 = 0$, dolayısıyla görüntü kümesi $P$'nin çekirdeği içindedir. $P x = 0$ ise $x = (I - P) x$ görüntü kümesindedir.
3. Yalnızca, $P$'nin grafiğinin bir Banach uzayı olmasını gerektiren @thm:omap-closed-graph yoluyla. Cebir ve grafiğin kapalılığı her normlu uzayda geçerlidir.
:::

::: answer chk:omap-inverse-function
1. $G(a + h) - G(a) = h + V(3 a^2 h + 3 a h^2 + h^3)$, dolayısıyla $D G(a) h = h + 3 V(a^2 h)$ olur.
2. $A(x) = c x$, dolayısıyla $w(x) = c \int_0^x e^{-2c(x - t)} k(t) \, dt$ ve $h(x) = k(x) - 2c \int_0^x e^{-2c(x - t)} k(t) \, dt$ olur.
3. $D f(a) \colon X \to Y$'ye uygulanan @thm:omap-bounded-inverse teoreminde.
:::

::: solution exr:omap-difference-norm
$\lVert T_k \rVert \le 2k$ sınırı @prop:omap-polynomials önermesindeki gibi sağlanır. $g(0) = -1$ olsun, $g$, $[0, 1/k]$ üzerinde doğrusal olsun ve $[1/k, 1]$ üzerinde $g = 1$ olsun. O zaman $\lVert g \rVert_\infty = 1$ ve $T_k g = k (1 + 1) = 2k$ olur. Demek ki $C[0, 1]$ üzerinde $\lVert T_k \rVert = 2k$'dir. Polinomlar üzerinde $\varepsilon > 0$ olsun ve $\lVert p - g \rVert_\infty < \varepsilon$ olan bir $p$ polinomu seçin (@thm:sw-weierstrass). O zaman $\lVert p \rVert_\infty < 1 + \varepsilon$ ve $T_k p \ge T_k g - 2k \varepsilon = 2k (1 - \varepsilon)$ olur. Demek ki her $\varepsilon$ için $\lVert T_k \rVert \ge 2k (1 - \varepsilon)/(1 + \varepsilon)$, dolayısıyla $\lVert T_k \rVert = 2k$ olur.
:::

::: solution exr:omap-projection-norms
$(x, y) = (x - y, 0) + (y, y)$, dolayısıyla $P(x, y) = (x - y, 0)$ olur ve her normda $\lVert P(x, y) \rVert = |x - y|$'dir.

- $\lVert \cdot \rVert_2$: Cauchy-Schwarz eşitsizliği gereğince $|x - y| \le \sqrt2 \, \lVert (x, y) \rVert_2$ olur ve $(1, -1)/\sqrt2$ noktasında eşitlik sağlanır. Demek ki $\lVert P \rVert = \sqrt2$'dir.
- $\lVert \cdot \rVert_\infty$: $|x|, |y| \le 1$ için $|x - y| \le 2$ olur ve $(1, -1)$ noktasında eşitlik sağlanır. Demek ki $\lVert P \rVert = 2$'dir.
- $\lVert \cdot \rVert_1$: $|x - y| \le |x| + |y|$ olur ve $(1, 0)$ noktasında eşitlik sağlanır. Demek ki $\lVert P \rVert = 1$'dir.

Norm yalnızca görüntü kümesine değil, çekirdeğe de bağlıdır. $\lVert \cdot \rVert_2$ için, @exr:hahn-projection-norm alıştırmasının öngördüğü gibi, eksen üzerine ortogonal izdüşümün normu $1$'dir, ama onun çekirdeği ikinci eksendir.
:::

::: solution exr:omap-c1-norms
$|f(0)| \le \lVert f \rVert_\infty$, $\lVert f \rVert_b \le \lVert f \rVert_a$ verir. $f(x) = f(0) + \int_0^x f'$ eşitliğinden $\lVert f \rVert_\infty \le |f(0)| + \lVert f' \rVert_\infty = \lVert f \rVert_b$, dolayısıyla $\lVert f \rVert_a \le \lVert f \rVert_b + \lVert f' \rVert_\infty \le 2 \lVert f \rVert_b$ elde ederiz. İki norm da tam olduğundan, denkliği $\lVert f \rVert_b \le \lVert f \rVert_a$ eşitsizliğinden @prop:omap-equivalent-norms verir.
:::

::: solution exr:omap-trapezoid
1. Ağırlıklar pozitiftir ve toplamları $1$'dir, dolayısıyla @prop:omap-quadrature önermesinin 1. koşulu sağlanır. Kural, $n$ aralıklı sol ve sağ Riemann toplamlarının ortalamasıdır, dolayısıyla her polinom için $Q_n p \to \int_0^1 p$ olur ve 2. koşul sağlanır.
2. Uzunluğu $\frac1n$ olan bir $I$ aralığında $9$ noktalı kuralın ağırlıkları $\frac1n w_j$'dir ve mutlak değerlerinin toplamı $\frac1n \cdot 1.4512$'dir. Demek ki her $n$ için $\sum_j |w_{n, j}| \le 1.4512$ olur. 2\. koşul için $p$ bir polinom, $c \in I$ ve $\omega$, $p$'nin süreklilik modülü olsun. Kural, $I$ üzerinde $p(c)$ sabitinin integralini kesin olarak alır, dolayısıyla $I$ üzerindeki hatası en çok $(1.4512 + 1) \frac1n \, \omega(\frac1n)$'dir. $n$ aralık üzerinden toplam en çok $2.4512 \, \omega(\frac1n) \to 0$'dır. Aynı kestirim her sürekli $f$ için geçerlidir.
:::

::: solution exr:omap-derivative-closed
$x \in [0, 1]$ olsun. O zaman $f_n(x) = f_n(0) + \int_0^x f_n'$ ve $\big| \int_0^x f_n' - \int_0^x g \big| \le \lVert f_n' - g \rVert_\infty \to 0$ olur. Limitte $f(x) = f(0) + \int_0^x g$ olur. $g$ sürekli olduğundan analizin temel teoremi $f \in C^1[0, 1]$ ve $f' = g$ verir. Demek ki $D$'nin grafiği kapalıdır.
:::

::: solution exr:omap-weakly-bounded
Her $J x$, @prop:bop-dual-complete gereğince bir Banach uzayı olan $X^*$ duali üzerinde sınırlı bir fonksiyoneldir. Her $f \in X^*$ için $\sup_{x \in A} |(J x)(f)| = \sup_{x \in A} |f(x)| < \infty$'dur. Demek ki $X^*$ üzerinde @thm:baire-uniform-boundedness, $\sup_{x \in A} \lVert J x \rVert < \infty$ verir. @prop:hahn-bidual-isometry gereğince $\lVert J x \rVert = \lVert x \rVert$, dolayısıyla $A$ sınırlıdır. İspat, $\mathbb{R}$ tam olduğundan sağlanan $X^*$'ın tamlığını gerektirir. Baire akıl yürütmesi $X^*$ içinde yapılır, dolayısıyla $X$ tam olmak zorunda değildir. @thm:hahn-norming teoreminin normlayan fonksiyonelleri, $\lVert J x \rVert = \lVert x \rVert$ eşitliği yoluyla işe karışır.
:::

::: solution exr:omap-inverse-closed
1. $T^{-1}$'in grafiği $\{ (T x, x) : x \in X \}$'tir, yani $\Gamma_T$'nin, $X \times Y$'den $Y \times X$ üzerine $(x, y) \mapsto (y, x)$ izometrisi altındaki görüntüsüdür. $T$ sınırlı olduğundan $\Gamma_T$ kapalıdır, dolayısıyla $T^{-1}$'in grafiği de kapalıdır.
2. $V$ sınırlı ve birebirdir ve @prop:bop-volterra-range gereğince $R$ üzerinde $V^{-1} F = F'$ olur. Demek ki 1. madde gereğince $D$ kapalıdır. $f_n(x) = \sqrt2 \cos(n \pi x)$ için $F_n = V f_n$'de $\lVert F_n \rVert = 1/(n \pi)$ ve $\lVert D F_n \rVert = 1$ olur, dolayısıyla $D$ sınırlı değildir.
:::

::: solution exr:omap-c0-multipliers
1. $f_N$, $c_0$ üzerinde $|f_N(x)| \le \sum_{n \le N} |a_n| \, \lVert x \rVert_\infty$ olan sınırlı bir fonksiyoneldir ve $x = (\operatorname{sign} a_1, \dots, \operatorname{sign} a_N, 0, \ldots)$ için eşitlik sağlanır. Demek ki $\lVert f_N \rVert = \sum_{n \le N} |a_n|$'dir. Varsayım gereğince $f_N(x)$ her $x$ için yakınsar, dolayısıyla @thm:omap-banach-steinhaus, $\sup_N \sum_{n \le N} |a_n| < \infty$ verir ve $a \in \ell^1$ olur.
2. $\ell^1$ üzerinde $\lVert f_N \rVert = \max_{n \le N} |a_n|$'dir ve eşitlik, en büyük $|a_n|$'nin $e_n$ birim vektöründe sağlanır. Aynı akıl yürütme $\sup_n |a_n| < \infty$ verir.
:::

::: solution exr:omap-hamel-graph
Grafik kapalı olsaydı @thm:omap-closed-graph, $f$'yi sınırlı yapardı. Grafik, $X \times \mathbb{R}$ üzerinde doğrusal bir fonksiyonel olan $\varphi(x, t) = f(x) - t$'nin çekirdeğidir ve $f(x) = \varphi(x, 0)$ olduğundan $\varphi$ sınırlı değildir. $K$ çekirdeğinin kapanışı, $K$'yi içeren bir alt uzaydır. $K$'nin koboyutu $1$ olduğundan kapanış ya $K$'dir ya da $X \times \mathbb{R}$'nin tamamıdır. Kapanış $K$ olsaydı $K$ kapalı olurdu. $\varphi(z) = 1$ olan bir $z$ seçin ve $d > 0$, $z$'nin $K$'ye uzaklığı olsun. $\varphi(w) \ne 0$ olan her $w$ için $z - w/\varphi(w) \in K$, dolayısıyla $\lVert w \rVert / |\varphi(w)| \ge d$ olur ve $\varphi$ sınırlı olurdu. Demek ki grafik yoğundur.
:::

::: solution exr:omap-bilinear-c00
$k > N$ için $y_k = 0$ olan sabit bir $y \in c_{00}$ için $|b(x, y)| \le \big( \sum_{k \le N} k |y_k| \big) \lVert x \rVert_\infty$ olur ve sabit bir $x$ için de aynı biçimdedir. Demek ki $b$ her değişkende sınırlıdır. Ama $u_k = e_k / \sqrt{k}$ için $\lVert u_k \rVert_\infty \to 0$ ve $b(u_k, u_k) = 1$ olur, dolayısıyla $b$, $(0, 0)$'da sürekli değildir. $c_{00}$ uzayı tam değildir, dolayısıyla @prop:omap-bilinear uygulanmaz.
:::

::: solution exr:omap-partial-sums
1. $\lVert E_n x - x \rVert^2 = \sum_{k > n} x_k^2 \to 0$. Ayrıca $\lVert (I - E_n) x \rVert \le \lVert x \rVert$ ve $(I - E_n) e_{n+1} = e_{n+1}$, dolayısıyla $\lVert I - E_n \rVert = 1$ olur.
2. $c_0$ içinde $\lVert E_n x - x \rVert_\infty = \sup_{k > n} |x_k| \to 0$, dolayısıyla evet. $\ell^\infty$ içinde $x = (1, 1, \ldots)$ için her $n$'de $\lVert E_n x - x \rVert_\infty = 1$, dolayısıyla hayır.
:::

::: solution exr:omap-l1-incomplete
$\lVert \cdot \rVert_1$ tam olsaydı $\lVert f \rVert_1 \le \lVert f \rVert_\infty$ ve @prop:omap-equivalent-norms normları denk yapardı. $x^n$ fonksiyonları için $\lVert x^n \rVert_\infty = 1$ ve $\lVert x^n \rVert_1 = 1/(n + 1)$'dir, dolayısıyla denk değildirler. Açık bir dizi için, $n \ge 3$ iken, $[0, \frac12 - \frac1n]$ üzerinde $f_n = 0$, $[\frac12, 1]$ üzerinde $f_n = 1$ ve arada $f_n$ doğrusal olsun. O zaman $\lVert f_n - f_m \rVert_1 \le 1/\min(m, n)$, dolayısıyla dizi bir Cauchy dizisidir. $L^1[0, 1]$ içindeki limiti $[\frac12, 1]$'in gösterge fonksiyonudur. Sürekli bir $f$ limiti hemen her yerde bu fonksiyona eşit olurdu, dolayısıyla $[0, \frac12)$ üzerinde $f = 0$ ve $(\frac12, 1]$ üzerinde $f = 1$ olurdu ve bu olanaksızdır.
:::

::: solution exr:omap-lebesgue-compute
1. $D_1(t) = 1 + 2 \cos t$'nin $[0, \pi]$ içindeki sıfırı $\frac{2\pi}{3}$'tür. Demek ki $\pi L_1 = \big[ t + 2 \sin t \big]_0^{2\pi/3} - \big[ t + 2 \sin t \big]_{2\pi/3}^{\pi} = \frac{\pi}{3} + 2\sqrt3$ ve $L_1 = \frac13 + \frac{2 \sqrt3}{\pi} = 1.435991$ olur. Program aynı değeri verir.
2. $L_{10} = 2.223357$, $L_{100} = 3.138780$ ve $L_{1000} = 4.070164$'tür. $L_n - \frac{4}{\pi^2} \log n$ farkları $1.2902$, $1.2724$ ve $1.2706$'dır. $1/n$ gibi azalarak $1.2703$ yakınındaki bir limite inerler.
3. $n = 1000$ için program, $m = 16$ ile $4.070187$, $m = 32$ ile $4.070165$ ve $m = 64$ ile $4.070164$ verir. Demek ki $m = 32$ altı doğru basamak verir. $m$ iki katına çıktığında hata, Simpson kuralında olduğu gibi, $16$'ya yakın bir çarpanla azalır.
:::

::: solution exr:omap-lean
```lean
import Mathlib.Analysis.Normed.Operator.Banach

variable {E F : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] [CompleteSpace E]
  [NormedAddCommGroup F] [NormedSpace ℝ F] [CompleteSpace F]

example (T : E →L[ℝ] F) (h : Function.Surjective T) : IsOpenMap T :=
  T.isOpenMap h

example (T : E →L[ℝ] F) (hinj : Function.Injective T) (hsurj : Function.Surjective T) :
    ∃ S : F →L[ℝ] E, ∀ y, T (S y) = y :=
  ⟨(ContinuousLinearEquiv.ofBijective T (LinearMap.ker_eq_bot.mpr hinj)
      (LinearMap.range_eq_top.mpr hsurj)).symm.toContinuousLinearMap,
    fun y => ContinuousLinearEquiv.ofBijective_apply_symm_apply T _ _ y⟩
```

`ContinuousLinearMap.isOpenMap` açık dönüşüm teoremidir ve `ContinuousLinearEquiv.ofBijective`, sınırlı ve birebir örten bir dönüşümü, tersi sınırlı olan bir izomorfizmaya dönüştürür.
:::

::: solution exr:omap-open-from-inverse
1. $T$, $M$ üzerinde $0$ olduğundan $\tilde T$ iyi tanımlıdır ve doğrusaldır. $T$ örten olduğundan örtendir ve çekirdeği $\pi(M) = \{0\}$ olduğundan birebirdir. Sınırlıdır: her $m \in M$ için $\lVert T x \rVert = \lVert T(x - m) \rVert \le \lVert T \rVert \lVert x - m \rVert$, dolayısıyla $\lVert \tilde T [x] \rVert \le \lVert T \rVert \lVert [x] \rVert$ olur. @thm:bsp-quotient-banach gereğince $X/M$ bir Banach uzayıdır.
2. $\lVert [x] \rVert \le \lVert x \rVert$, dolayısıyla $\pi$, $B_X$'i $X/M$'nin açık birim yuvarının içine gönderir. $\lVert [x] \rVert < 1$ ise bir $m \in M$ için $\lVert x - m \rVert < 1$ ve $\pi(x - m) = [x]$ olur. Demek ki $\pi(B_X)$ açık birim yuvardır. $U$ açık ve $x + \varepsilon B_X \subseteq U$ ise $\pi(U)$, $[x]$ merkezli ve $\varepsilon$ yarıçaplı yuvarı içerir. Demek ki $\pi$ açıktır.
3. @thm:omap-bounded-inverse teoreminin 1. maddesi gereğince $\tilde T^{-1}$ sınırlıdır. Demek ki $\tilde T$ açık kümeleri açık kümelere gönderir ve her açık $U$ için $T(U) = \tilde T(\pi(U))$ açıktır.
:::

::: solution exr:omap-hellinger-ubp
$|f_x(y)| = |\langle x, T y \rangle| \le \lVert x \rVert \lVert T y \rVert \le \lVert T y \rVert$. Her $f_x$ sınırlı bir fonksiyoneldir ve Cauchy-Schwarz eşitsizliği ile $y = T x$ seçimi gereğince $\lVert f_x \rVert = \lVert T x \rVert$ olur. $(f_x)_{\lVert x \rVert \le 1}$ ailesi, $H$ Banach uzayının her $y$ noktasında sınırlıdır, dolayısıyla @thm:baire-uniform-boundedness, $\sup_{\lVert x \rVert \le 1} \lVert T x \rVert < \infty$ verir.
:::

::: solution exr:omap-fourier-injective
1. $G$ integrallenebilir bir fonksiyonun integralidir, dolayısıyla mutlak süreklidir ve hemen her yerde $G' = f$ olur (@thm:ldiff-lebesgue-differentiation). $G(-\pi) = 0$ ve $G(\pi) = \int f = \pi a_0(f) = 0$'dır. $k \ge 1$ için kısmi integrasyon şunu verir:
$$ a_k(G) = \frac{1}{\pi} \Big[ G(t) \frac{\sin k t}{k} \Big]_{-\pi}^{\pi} - \frac{1}{k \pi} \int_{-\pi}^{\pi} f(t) \sin k t \, dt = -\frac{b_k(f)}{k} = 0 , $$
ve $G(\pm \pi) = 0$ ile sınır terimleri sıfır olduğundan, aynı biçimde $b_k(G) = a_k(f)/k = 0$ olur.
2. $n \ge 1$ için $\int (G - c) e^{i n x} \, dx = \pi \big( a_n(G) + i b_n(G) \big) = 0$ olur ve $n \le -1$ durumu bunun karmaşık eşleniğidir. Ayrıca $\int (G - c) = \pi a_0 - 2 \pi c = 0$'dır. @thm:hilb-trig-complete gereğince $L^2$ içinde $G - c = 0$ olur ve $G$ sürekli olduğundan her yerde $G = c$ olur. O zaman $c = G(-\pi) = 0$'dır.
3. Hemen her yerde $f = G' = 0$.
:::

::: solution exr:omap-quotient-isometric
1. İspat, $T(B_{\ell^1})$'in kapanışının $B_X$'i içerdiğini gösterdi. $T$ doğrusal olduğundan $t$ ile çarpın.
2. 1\. madde gereğince $\lVert b_1 \rVert_1 < 1$ ve $\lVert y - T b_1 \rVert < \eta$ olan bir $b_1$ vardır. Sonra $\lVert b_2 \rVert_1 < \eta$ ve $\lVert y - T b_1 - T b_2 \rVert < \eta/2$ olan bir $b_2$ ve tümevarımla, $k \ge 2$ için $\lVert b_k \rVert_1 < \eta \, 2^{2-k}$ olan ve hatası $\eta \, 2^{1-k}$'den küçük olan $b_k$'ler vardır. $b = \sum_k b_k$ toplamı $\ell^1$ içinde yakınsar, $T b = y$ ve $\lVert b \rVert_1 < 1 + 2 \eta$ olur.
3. $y = T a \ne 0$ ve $s > \lVert y \rVert$ olsun. $y/s$ için 2. madde, $T(s b) = y$ ve $\lVert s b \rVert_1 < s (1 + 2\eta)$ olan bir $b$ verir. O zaman $s b - a \in M$, dolayısıyla $\lVert [a] \rVert \le \lVert s b \rVert_1$ olur. $s \to \lVert y \rVert$ ve $\eta \to 0$ ile $\lVert [a] \rVert \le \lVert T a \rVert$ olur. İspat $\lVert T a \rVert \le \lVert [a] \rVert$ vermişti, dolayısıyla $\lVert \tilde T [a] \rVert = \lVert [a] \rVert$ olur.
:::

::: solution exr:omap-condensation-1927
1. Her $m$ için @thm:baire-uniform-boundedness teoreminin 2. maddesi, $\sup_n \lVert T_{m, n} x \rVert = \infty$ olan $x$'lerin $R_m$ kümesinin rezidüel olduğunu gösterir. $\bigcap_m R_m$'nin tümleyeni, $R_m$'lerin tümleyenlerinin birleşimi, yani birinci kategoriden kümelerin sayılabilir bir birleşimidir, dolayısıyla birinci kategoridendir. Demek ki $\bigcap_m R_m$ rezidüeldir ve @cor:baire-category gereğince yoğundur.
2. $r_1, r_2, \ldots$, $\pi$'nin $[-\pi, \pi]$ içindeki rasyonel katlarının listesi ve $X = C_{2\pi}$ üzerinde $T_{m, n} f = S_n f(r_m)$ olsun. $2\pi$ periyoduyla alınan $f \mapsto f(\cdot + r_m)$ ötelemesi $C_{2\pi}$'nin bir izometrisidir ve $S_n f(r_m)$, ötelenmiş fonksiyonun kısmi toplamının $0$'daki değeridir. Demek ki @prop:baire-lebesgue-constants gereğince $\lVert T_{m, n} \rVert = L_n$ ve $\sup_n L_n = \infty$ olur. 1\. madde, kısmi toplamları her $r_m$'de sınırsız olan fonksiyonlardan oluşan rezidüel, özel olarak boş olmayan bir küme verir.
:::

::: solution exr:omap-polya-1933
1. $\ell_j$'nin derecesi $n - 1$'dir, dolayısıyla $\ell_j^2$'nin derecesi $2n - 2 < 2n$'dir ve kural onun için kesindir. $i = j$ için $\ell_j(x_i) = 1$, öteki durumlarda $0$ olduğundan $\int_0^1 \ell_j^2 = \sum_i w_i \ell_j(x_i)^2 = w_j$ olur. $\ell_j^2$ fonksiyonu süreklidir, en az $0$'dır ve $0$ fonksiyonu değildir, dolayısıyla $w_j > 0$ olur. Kural $1$ için kesindir, dolayısıyla $\sum_j |w_j| = \sum_j w_j = 1$ olur ve @prop:omap-quadrature önermesinin 1. koşulu sağlanır. Derecesi $d$ olan bir polinomun integrali, $2n > d$ olduğu andan başlayarak kesin alınır, dolayısıyla 2. koşul sağlanır ve Gauss kuralları yakınsar.
2. $|f| \le C$ olsun. Riemann integralinin tanımı gereğince $\int_0^1 (S - s) < \varepsilon/2$ olan $s \le f \le S$ basamak fonksiyonları vardır. $s$'nin sonlu sayıdaki sıçramasının her birinin yakınında, uzunluğu $\eta$ olan bir aralıkta $s$'nin yerine, $-C$'ye inip geri çıkan parçalı doğrusal bir parça koyun. Bu, küçük $\eta$ için $\int (s - g) < \varepsilon/4$ olan sürekli bir $g \le s$ verir. Aynı biçimde $\int (h - S) < \varepsilon/4$ olan sürekli bir $h \ge S$ vardır. Ağırlıklar pozitiftir, dolayısıyla $Q_n g \le Q_n f \le Q_n h$ olur. $n \to \infty$ iken $Q_n g \to \int g > \int f - \varepsilon$ ve $Q_n h \to \int h < \int f + \varepsilon$ olur. Demek ki $Q_n f$'nin bütün yığılma noktalarının $\int_0^1 f$'ye uzaklığı, her $\varepsilon > 0$ için, $\varepsilon$'u aşmaz.
:::
