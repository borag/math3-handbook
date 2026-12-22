---
title: Çözümler
source: content/P3-probability-theory/07-lindeberg-feller/solutions.md
source_hash: "74d5c498"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lind-arrays
1. Üreten fonksiyon $x(x + 1)(x + 2)/6 = (2x + 3x^2 + x^3)/6$'dır, bu yüzden $\mathbb{P}(K_3 = 1) = \frac13$, $\mathbb{P}(K_3 = 2) = \frac12$ ve $\mathbb{P}(K_3 = 3) = \frac16$ olur. $6$ permütasyondan iki $3$-devirin birer devri, üç transpozisyonun ikişer devri, birim permütasyonun üç devri vardır.
2. $k = 1, 2, 3$ için $X_{3,k} = (I_k - 1/k)/s_3$ ve $s_3^2 = 0 + \frac14 + \frac29 = \frac{17}{36}$ olur. $I_1 = 1$ her zaman olduğundan $X_{3,1}$ terimi $0$'dır.
3. $\operatorname{Var} Y_k = \mathbb{E} Y_k^2 = k^2 \cdot \frac{1}{k^2} = 1$. Birleşim sınırı gereğince olasılık en çok $\sum_{k > m} 1/k^2 \le \int_m^\infty x^{-2} \, dx = 1/m$ kadardır.
:::

::: answer chk:lind-condition
1. Her $n$ için $L_n(\varepsilon) = \mathbb{E}[Z^2 \mathbf{1}\{\lvert Z \rvert > \varepsilon\}] > 0$ olduğundan Lindeberg koşulu sağlanmaz. Ama her $n$ için $S_n = Z$ normaldir, dolayısıyla $S_n \Rightarrow Z$ olur. Tek payın $1$ olması nedeniyle Feller koşulu da sağlanmaz.
2. $s_n \ge 2$ olduğunda $\lvert X_{n,k} \rvert = \lvert I_k - 1/k \rvert / s_n \le 1/s_n \le \frac12$ olur ve toplam yalnızca $0.5$'in üstündeki değerleri sayar. $s_n \ge 2$ olan en küçük $n$, $158$'dir. Hatta $k \ge 2$ için $\lvert I_k - 1/k \rvert \le 1 - 1/k$ olduğundan $n = 150$'den itibaren $L_n(0.5) = 0$ olur.
3. $\lvert X_{n,k} \rvert \le 1/s_n$ olduğundan $\sum_k \mathbb{E} X_{n,k}^4 \le s_n^{-2} \sum_k \mathbb{E} X_{n,k}^2 = 1/s_n^2 \to 0$.
:::

::: answer chk:lind-theorem
1. Lindeberg koşulu, @eq:lind-sum-bound eşitsizliğindeki $t^2 L_n(\varepsilon)$ terimini $0$'a götürür. Feller koşulu $m_n \to 0$, $x_k$ değerlerini $[0, 1]$ içine koyar ve $\sum_k x_k^2 / 2 \to 0$ olmasını sağlar. Bu ek bir varsayım değildir, çünkü @prop:lind-lyapunov-implies önermesinin 2. maddesi onu Lindeberg koşulundan türetir.
2. $m = 1$ ve $\sigma_1 = 1$ ile sınır $\lVert f''' \rVert (\varepsilon/6 + 0.27) + \lVert f'' \rVert \, \mathbb{E}[Z^2 \mathbf{1}\{\lvert Z \rvert > \varepsilon\}]$ olur ve bu pozitiftir. Sol taraf $0$'dır. Sınır yalnızca bütün $\sigma_k$ değerleri küçükken işe yarar.
3. $g$ fonksiyonu $[0, 1]$ dışında sabittir, bu yüzden $g'''$ var ve sürekli olsun diye $g'$, $g''$ ve $g'''$ değerlerinin $0$ ve $1$ noktalarında sıfır olması gerekir. $g' = -140 v^3 (1 - v)^3$ ile $v^3$ çarpanı $g'$, $g''$ ve $g'''$ değerlerini $0$'da sıfırlar, $(1 - v)^3$ çarpanı da aynısını $1$'de yapar. Kuvvet $1$ olursa $g' = -6v(1 - v)$ ve sağdan $g''(0) = -6$ olur, ama solda $g'' = 0$ olduğundan $g''$, $0$'da sıçrar.
:::

::: answer chk:lind-examples
1. Burada $a_k^2 = 1/k$, yani $s_n^2 = H_n \to \infty$ ve $\max_k a_k^2 / s_n^2 = 1/H_n \to 0$. Bu, @ex:lind-weighted-signs örneğinin $b = -\frac12$ durumudur, dolayısıyla $S_n / s_n \Rightarrow Z$.
2. Karışım simetriktir, bu yüzden $\mathbb{P}(S > 0) = \frac12$ olur ve $Z$ için de aynıdır. Her simetrik dağılım burada $\frac12$ verir, bu nedenle bu olasılık karışımı normal dağılımdan ayırt edemez.
3. $\prod_{k \ge 2} (1 - 1/k^2) = \prod_{k \ge 2} \frac{(k - 1)(k + 1)}{k^2} = \lim_n \frac{1}{2} \cdot \frac{n + 1}{n} = \frac12$.
:::

::: answer chk:lind-multivariate
1. @prop:lind-gaussian-linear önermesinin 2. maddesi ve $B = (1, -1)$ ile $X_1 - X_2 \sim N(0, 1 - 1.6 + 1) = N(0, 0.4)$ olur. $(X_1, X_2 - cX_1)$ çifti, $\operatorname{Cov}(X_1, X_2 - cX_1) = 0.8 - c$ kovaryanslı bir Gauss vektörüdür. $c = 0.8$ için bu $0$'dır ve @prop:lind-uncorrelated-independent bağımsızlığı verir.
2. $q = (1, \ldots, 1)/\sqrt{6}$ ve $P = I - \frac16 J$'dir; $J$'nin bütün elemanları $1$'dir. O zaman $Pq = q - q \langle q, q \rangle = 0$.
3. Evet. $X_j \sim N(\mu_j, \sigma_j^2)$ bağımsızsa $\varphi_X(t) = \prod_j e^{i t_j \mu_j - \sigma_j^2 t_j^2/2}$ olur. Bu, $\sigma_j^2$ değerlerinin köşegen matrisiyle @eq:lind-gaussian-chf eşitliğidir.
:::

::: answer chk:lind-berry-esseen
1. $3/\sqrt{n} \le 0.01$ için $n \ge 90\,000$ gerekir. $0.4748/\sqrt{n} \le 0.01$ için $n \ge 2255$ gerekir.
2. O zaman $T = \infty$ olur ve @prop:chf-density önermesindeki ters çevirme formülü $\varphi$'nin integrallenebilir olmasını isterdi. Kafes dağılımı için bu doğru değildir ve dağılımın hiç yoğunluğu yoktur. Düzleştirme, $X + Y$ için $[-T, T]$ dışında sıfır olan bir karakteristik fonksiyon verir.
3. @thm:lind-berry-esseen teoreminin sınırı $3 \cdot 2.7333 / 10 = 0.820$'dir, gerçek değerin on katı. @prop:berry-esseen önermesinin sınırı $0.4748 \cdot 0.27333 = 0.1298$'dir, gerçek değerin yaklaşık $1.6$ katı.
:::

::: answer chk:lind-stable
1. @thm:lind-stable ve @exr:lind-cauchy-limit gereğince $S_n / n$, karakteristik fonksiyonu $e^{-\pi \lvert t \rvert / 2}$ olan dağılıma, yani ölçeği $\pi/2$ olan Cauchy dağılımına yakınsar. Hemen hemen kesin yakınsamaz. Her $k$ için $\limsup_n S_n / n$ değeri $X_1, \ldots, X_k$'ya bağlı değildir, bu yüzden @thm:indep-kolmogorov-01 gereğince hemen hemen kesin sabittir. Hemen hemen kesin bir limit bu durumda bir $c$ sabiti olurdu ve $S_n / n \Rightarrow \delta_c$ olurdu; bu bir Cauchy dağılımı değildir.
2. @prop:chf-sum gereğince toplamın karakteristik fonksiyonu $e^{-c_1 \lvert t \rvert^\alpha} e^{-c_2 \lvert t \rvert^\alpha} = e^{-(c_1 + c_2) \lvert t \rvert^\alpha}$ olur ve @prop:chf-vector-uniqueness önermesi $1$ boyutta dağılımı belirler.
3. Evet. $1/(1 - it) = \big( (1 - it)^{-1/n} \big)^n$ ve $(1 - it)^{-1/n}$, şekli $1/n$ ve hızı $1$ olan gama dağılımının karakteristik fonksiyonudur. @exr:chf-gamma alıştırmasındaki hesap her gerçek $a > 0$ şekli için geçerlidir: integral altında türev almak $\varphi'(t) = ia \varphi(t)/(1 - it)$ verir, yani $\varphi(t) = (1 - it)^{-a}$.
:::

## Alıştırmalar

::: solution exr:lind-growing-uniform
1. $\operatorname{Var} Y_k = \frac{1}{2k} \int_{-k}^{k} y^2 \, dy = k^2/3$ ve $\sum_{k \le n} k^2 / 3 = n(n + 1)(2n + 1)/18$.
2. $s_n^2 \ge 2n^3/18 = n^3/9$, bu yüzden bütün $k \le n$ için $\lvert Y_k \rvert / s_n \le n / s_n \le 3/\sqrt{n} \to 0$. @prop:lind-lyapunov-implies önermesinin 4. maddesi gereğince Lindeberg koşulu sağlanır ve @thm:lind-lindeberg-feller teoremi $S_n / s_n \Rightarrow Z$ verir.
3. Hayır. O zaman $\operatorname{Var} Y_k = 4^k/3$ olur ve son terimin payı $4^n / \sum_{k \le n} 4^k \to \frac34$ olur, yani Feller koşulu sağlanmaz. @exr:lind-binary-signs alıştırmasındaki gibi $V_j$'ler $[-1, 1]$ üzerinde düzgün dağılımlı olmak üzere $S_n / 2^n$, $\sum_{j=0}^{n-1} 2^{-j} V_j$ toplamının dağılımına sahiptir ve bu, $W = \sum_{j \ge 0} 2^{-j} V_j$ dağılımına yakınsar. $\lvert W \rvert \le 2$ olduğundan $S_n / s_n$ değişkeninin limiti sınırlıdır ve normal değildir.
:::

::: solution exr:lind-cycle-moments
1. $\mathbb{E} I_k = 1/k$ ve $\operatorname{Var} I_k = 1/k - 1/k^2$ olur ve bağımsızlık nedeniyle varyanslar toplanır. $n = 10$ için $H_{10} = 7381/2520 = 2.9290$ ve $\sum_{k \le 10} 1/k^2 = 1.5498$, yani varyans $1.3792$'dir.
2. $k \le x \le k + 1$ için $1/x \le 1/k$, bu yüzden $H_n \ge \int_1^{n+1} dx/x = \log(n + 1)$. $k - 1 \le x \le k$ için $1/x \ge 1/k$, bu yüzden $H_n - 1 \le \int_1^n dx/x = \log n$. $H_n - \operatorname{Var} K_n = \sum_{k \le n} 1/k^2 < 2$ olduğundan $\operatorname{Var} K_n / \log n \to 1$.
:::

::: solution exr:lind-gaussian-linear
1. $B = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$ ile $(U, V) = BX$. O zaman $B \Sigma B^{\mathsf T} = \begin{pmatrix} 3.6 & 0 \\ 0 & 0.4 \end{pmatrix}$, yani $(U, V) \sim N(0, B \Sigma B^{\mathsf T})$.
2. Matris köşegendir, bu yüzden $U$ ve $V$, @prop:lind-uncorrelated-independent gereğince bağımsızdır. Her biri $0$ etrafında simetriktir, yani $\mathbb{P}(U > 0, V > 0) = \frac12 \cdot \frac12 = \frac14$.
:::

::: solution exr:lind-records
1. @ex:clt-records örneğine göre $R_n$, $\mathbb{P}(I_k = 1) = 1/k$ olan bağımsız gösterge değişkenlerinin toplamıdır, yani $\mathbb{E} R_n = H_n$ ve $\operatorname{Var} R_n = s_n^2 \le H_n$. $\varepsilon > 0$ için Chebyshev eşitsizliği (@thm:chebyshev-inequality) $\mathbb{P}(\lvert R_n - H_n \rvert > \varepsilon \log n) \le H_n / (\varepsilon^2 (\log n)^2) \to 0$ verir, çünkü $H_n \le 1 + \log n$. Böylece $(R_n - H_n)/\log n$ olasılıkta $0$'a yakınsar ve $H_n / \log n \to 1$ olur.
2. $H_{1000} = 7.4855$ ve $s_{1000} = 2.4169$ ile: $1 - \Phi((11.5 - H_n)/s_n) = 0.0484$ ve $1 - \Phi((12 - H_n)/s_n) = 0.0309$. $\log 1000 = 6.9078$ ile: $1 - \Phi((12 - 6.9078)/2.6283) = 0.0263$.
3. Birincisi en iyisidir ve yine de kesin değerden $\%14$ küçüktür. $R_n$'nin dağılımı bir Poisson dağılımına yakındır ve normal dağılımdan daha uzun bir sağ kuyruğu vardır. Kesin değer, @alg:lind-cycles algoritmasının $1000$ Bernoulli dağılımının evrişimiyle kurduğu dağılımdan gelen $\sum_{k \ge 12} \mathbb{P}(K_{1000} = k)$ değeridir.
:::

::: solution exr:lind-cycles-lyapunov
1. $\lvert I_k - 1/k \rvert \le 1$ olduğundan $\mathbb{E} \lvert I_k - 1/k \rvert^3 \le \mathbb{E}(I_k - 1/k)^2 = v_k$ ve $\rho_n \le s_n^2 / s_n^3 = 1/s_n \to 0$.
2. $p = 1/k$ ve $q = 1 - p$ ile $\mathbb{E} \lvert I_k - p \rvert^3 = p q^3 + q p^3 = pq(1 - 2pq) = v_k - 2 v_k^2$. Böylece $\rho_n s_n = 1 - 2 \sum_k v_k^2 / s_n^2 \to 1$, çünkü $\sum_k v_k^2 \le \sum_k 1/k^2 < 2$. $n = 10$ için $1/s_n = 0.8515$ iken $\rho_n = 0.5592$, $n = 10^5$ için $1/s_n = 0.3094$ iken $\rho_n = 0.2903$. $\rho_n s_n$ çarpımları $0.657$ ve $0.938$'dir.
:::

::: solution exr:lind-binary-signs
1. $s_n^2 = (4^{n+1} - 4)/3$, yani son pay $4^n / s_n^2 = 3 \cdot 4^n / (4^{n+1} - 4) \to \frac34$.
2. $j = n - k$ ile $S_n / 2^n = \sum_{j=0}^{n-1} 2^{-j} \varepsilon_{n-j}$ olur ve $\varepsilon_{n-j}$ işaretleri bağımsız hilesiz işaretlerdir. Karakteristik fonksiyon $\prod_{j=0}^{n-1} \cos(t/2^j)$'dir. $\sin 2u = 2 \sin u \cos u$ eşitliğini $n$ kez uygulamak $\sin 2t = 2^n \sin(t/2^{n-1}) \prod_{j=0}^{n-1} \cos(t/2^j)$ verir. $n \to \infty$ iken $2^n \sin(t/2^{n-1}) \to 2t$, bu yüzden çarpım $\sin(2t)/(2t)$'ye, yani $[-2, 2]$ üzerindeki düzgün dağılımın karakteristik fonksiyonuna yakınsar (@prop:chf-table ve @prop:chf-basic). @thm:chf-levy-continuity gereğince $S_n / 2^n$ bu dağılıma dağılımda yakınsar.
3. $s_n / 2^n \to \sqrt{4/3} = 2/\sqrt{3}$. $U$, $[-2, 2]$ üzerinde düzgün dağılımlı olmak üzere @prop:clt-affine gereğince $S_n / s_n$, $(\sqrt{3}/2) U$ değişkeninin dağılımına yakınsar; bu dağılım $[-\sqrt{3}, \sqrt{3}]$ üzerinde düzgündür. Varyansı olması gerektiği gibi $1$'dir.
:::

::: solution exr:lind-chi-squared
1. $y = \sqrt{1 - 2s} \, z$ değişken değiştirmesiyle $\mathbb{E} e^{s Z_1^2} = \frac{1}{\sqrt{2\pi}} \int e^{-(1 - 2s) z^2/2} \, dz = (1 - 2s)^{-1/2}$.
2. @thm:mgf-sum-independent gereğince $s < \frac12$ için $\lvert Z \rvert^2$'nin moment üreten fonksiyonu $(1 - 2s)^{-k/2}$'dir. $\operatorname{Gamma}(\frac{k}{2}, \frac12)$ dağılımı için gama integralinde $y = (\frac12 - s) x$ değişken değiştirmesiyle $\int_0^\infty e^{sx} f(x) \, dx = (\frac12)^{k/2} / (\frac12 - s)^{k/2} = (1 - 2s)^{-k/2}$ bulunur. İkisi de $0$ civarında sonludur, bu yüzden @thm:mgf-uniqueness teoremi $\lvert Z \rvert^2 \sim \chi^2(k)$ verir.
3. $\lvert QZ \rvert^2 = \langle Z, Q^{\mathsf T} Q Z \rangle = \lvert Z \rvert^2$. Ayrıca @prop:lind-gaussian-linear gereğince $QZ \sim N(0, Q Q^{\mathsf T}) = N(0, I)$, yani $QZ$ ile $Z$'nin dağılımı aynıdır ve $\lvert QZ \rvert^2$ ile $\lvert Z \rvert^2$'nin dağılımı aynıdır.
:::

::: solution exr:lind-sqrt-array
1. $\operatorname{Var} Y_k = k \cdot \frac1k = 1$, yani $s_n^2 = n$ ve her pay $1/n$'dir. $Y_k / \sqrt{n}$ teriminin mutlak değeri ancak ve ancak terim $0$ değilse ve $k > \varepsilon^2 n$ ise $\varepsilon$'u aşar; bu durumda terim bütün varyansını, yani $1/n$'i toplama katar. Böylece $L_n(\varepsilon) = \#\{k \le n : k > \varepsilon^2 n\}/n \to 1 - \varepsilon^2$.
2. Feller koşulu sağlanır, Lindeberg koşulu sağlanmaz. @thm:lind-lindeberg-feller teoreminin 2. maddesi gereğince $S_n / \sqrt{n}$, $N(0, 1)$'e yakınsamaz.
3. $z_k = -\frac1k (1 - \cos(t\sqrt{k/n}))$ olsun, böylece $\varphi_{Y_k/\sqrt{n}}(t) = 1 + z_k$. $1 - \cos x \le x^2/2$ olduğundan $\lvert z_k \rvert \le t^2/(2n)$. @thm:lind-lindeberg-feller ispatının 2. maddesindeki gibi $\lvert \prod_k (1 + z_k) - e^{\sum_k z_k} \rvert \le \sum_k \lvert z_k \rvert^2 \le t^4/(4n) \to 0$. $-\sum_k z_k = \frac1n \sum_k \frac{n}{k} (1 - \cos(t \sqrt{k/n}))$ toplamı, $(0, 1]$ üzerinde sınırlı sürekli $(1 - \cos t\sqrt{u})/u$ fonksiyonunun bir Riemann toplamıdır, bu yüzden integrale yakınsar. $u = v^2/t^2$ ile integral $2 \int_0^t (1 - \cos v)/v \, dv$ olur. Sayısal olarak limit, $t = 1$ için $e^{-0.4796} = 0.6190$, $t = 2$ için $e^{-1.6948} = 0.1836$'dır; normal dağılım için bunlar $0.6065$ ve $0.1353$'tür.
:::

::: solution exr:lind-vector-lindeberg
1. $v_n = \sum_k \langle a, C_{n,k} a \rangle$ olsun; bu, $\langle a, \sum_k X_{n,k} \rangle$ değişkeninin varyansıdır. O zaman $v_n \to v = \langle a, \Sigma a \rangle > 0$. $\lvert \langle a, x \rangle \rvert \le \lvert a \rvert \lvert x \rvert$ olduğundan
$$ \frac{1}{v_n} \sum_k \mathbb{E}\big[ \langle a, X_{n,k} \rangle^2 \mathbf{1}\{\lvert \langle a, X_{n,k} \rangle \rvert > \varepsilon \sqrt{v_n}\} \big] \le \frac{\lvert a \rvert^2}{v_n} \sum_k \mathbb{E}\big[ \lvert X_{n,k} \rvert^2 \mathbf{1}\{\lvert X_{n,k} \rvert > \varepsilon \sqrt{v_n} / \lvert a \rvert\} \big] , $$
ve bu $0$'a yakınsar, çünkü büyük $n$ için $\varepsilon \sqrt{v_n}/\lvert a \rvert$ sabit bir pozitif sayının üstünde kalır.
2. Madde 1 ve @thm:lind-lindeberg-feller gereğince $\langle a, S_n \rangle / \sqrt{v_n} \Rightarrow Z$ ve @prop:clt-affine gereğince $\langle a, S_n \rangle \Rightarrow N(0, v)$. $v = 0$ ise $\mathbb{E} \langle a, S_n \rangle^2 = v_n \to 0$ olur ve Chebyshev eşitsizliği $\langle a, S_n \rangle \to 0$ olasılıkta, dolayısıyla dağılımda yakınsamayı verir. İki durumda da $W \sim N(0, \Sigma)$ için $\langle a, S_n \rangle \Rightarrow \langle a, W \rangle$ olur ve @thm:chf-cramer-wold teoremi $S_n \Rightarrow W$ verir.
:::

::: solution exr:lind-gaussian-density
1. $Z$'nin yoğunluğu $(2\pi)^{-d/2} e^{-\lvert z \rvert^2/2}$'dir. $z \mapsto \mu + Az$ dönüşümü tersinirdir ve Jacobi determinantının mutlak değeri $\lvert \det A \rvert = \sqrt{\det \Sigma}$'dır. @thm:linear-change-volume gereğince $X$'in yoğunluğu $(2\pi)^{-d/2} e^{-\lvert A^{-1}(x - \mu) \rvert^2 / 2} / \sqrt{\det \Sigma}$'dır ve $\lvert A^{-1} y \rvert^2 = \langle y, (A A^{\mathsf T})^{-1} y \rangle = \langle y, \Sigma^{-1} y \rangle$.
2. $\Sigma = \begin{pmatrix} \sigma_1^2 & \rho \sigma_1 \sigma_2 \\ \rho \sigma_1 \sigma_2 & \sigma_2^2 \end{pmatrix}$ için $\det \Sigma = \sigma_1^2 \sigma_2^2 (1 - \rho^2)$ ve $\langle y, \Sigma^{-1} y \rangle = \frac{1}{1 - \rho^2} \big( \frac{y_1^2}{\sigma_1^2} - \frac{2\rho y_1 y_2}{\sigma_1 \sigma_2} + \frac{y_2^2}{\sigma_2^2} \big)$; bu, @def:bivariate-normal tanımındaki yoğunluğu verir.
3. $\Sigma = Q \Lambda Q^{\mathsf T}$ ve $w = Q^{\mathsf T} y$ ile $\langle y, \Sigma^{-1} y \rangle = \sum_j w_j^2 / \lambda_j$, yani seviye kümeleri eksenleri özvektörler boyunca olan ve yarı eksenleri $\sqrt{c \lambda_j}$ olan elipslerdir. Örnekte özvektörler $(1, 1)/\sqrt{2}$ ve $(1, -1)/\sqrt{2}$, özdeğerler $1.8$ ve $0.2$'dir. Uzun eksen kısa eksenin $3$ katıdır.
:::

::: solution exr:lind-sample-mean
1. @chk:lind-multivariate yanıtına göre $(X_1, \ldots, X_n) \sim N(\mu \mathbf{1}, \sigma^2 I)$ ve sorudaki vektör bunun doğrusal bir dönüşüm altındaki görüntüsüdür. @prop:lind-gaussian-linear önermesinin 2. maddesi uygulanır.
2. $\operatorname{Cov}(\bar X, X_i) = \sigma^2/n$ ve $\operatorname{Var} \bar X = \sigma^2/n$, yani $\operatorname{Cov}(\bar X, X_i - \bar X) = 0$. @prop:lind-uncorrelated-independent önermesinin iki gruplu biçimi gereğince $\bar X$, $(X_i - \bar X)_i$ vektöründen ve bu vektörün bir fonksiyonu olan örneklem varyansından bağımsızdır.
3. $Z_i = (X_i - \mu)/\sigma$ olsun, yani $Z \sim N(0, I)$, ve $q = (1, \ldots, 1)/\sqrt{n}$ olsun. O zaman $(X_i - \bar X)/\sigma$, $P = I - q q^{\mathsf T}$ ile $PZ$'nin koordinatlarıdır ve @prop:lind-pearson ispatının son paragrafı gereğince $\sum_i (X_i - \bar X)^2 / \sigma^2 = \lvert PZ \rvert^2 \sim \chi^2(n - 1)$.
:::

::: solution exr:lind-berry-esseen-bounded
1. $\rho = \mathbb{E} \lvert X - \mu \rvert^3 \le M \, \mathbb{E}(X - \mu)^2 = M \sigma^2$, yani $\rho/\sigma^3 \le M/\sigma$.
2. Burada $\rho/\sigma^3 = 0.82/0.3 = 2.7333$, yani $3\rho/\sigma^3 = 8.2$. $8.2/\sqrt{n} \le 0.01$ sınırı için $n \ge 820^2 = 672\,400$ gerekir. $0.4748 \cdot 2.7333/\sqrt{n} = 1.2978/\sqrt{n} \le 0.01$ sınırı için $n \ge 16\,843$ gerekir.
3. $n \ge 84.2^2$ için $0.842/\sqrt{n} \le 0.01$, yani yaklaşık $n = 7100$.
:::

::: solution exr:lind-one-sided-pareto
1. $m = \mathbb{E} X$ ve $s = t/n^{1/\alpha}$ olsun. O zaman $\psi(s) - 1 = e^{-ism} \big( \mathbb{E} e^{isX} - 1 - ism \big) + \big( e^{-ism}(1 + ism) - 1 \big)$. Son parantezin mutlak değeri en çok $C s^2$'dir ve $n s^2 = t^2 n^{1 - 2/\alpha} \to 0$. Birincisi için $\mathbb{E} e^{isX} - 1 - ism = \int_1^\infty (e^{isx} - 1 - isx) \alpha x^{-\alpha - 1} \, dx$ ve $x = n^{1/\alpha} y$ değişken değiştirmesi $n(\mathbb{E} e^{isX} - 1 - ism) = \int_{n^{-1/\alpha}}^\infty (e^{ity} - 1 - ity) \alpha y^{-\alpha - 1} \, dy$ verir. Bu, $(0, \infty)$ üzerindeki integrale yakınsar ve bu integral yakınsaktır: $0$ yakınında integrali alınan fonksiyon en çok $\alpha t^2 y^{1 - \alpha}/2$, $\infty$ yakınında en çok $\alpha (2 + \lvert t \rvert y) y^{-\alpha - 1}$'dir ve $1 < \alpha < 2$. Ayrıca $e^{-ism} \to 1$.
2. $\Gamma(-\frac32) = \frac{4}{3}\sqrt{\pi}$, yani $\alpha \Gamma(-\alpha) = 2\sqrt{\pi}$. $\cos(3\pi/4) = -\sqrt{2}/2$ ve $\sin(3\pi/4) = \sqrt{2}/2$ ile integral $2\sqrt{\pi} \cdot \frac{\sqrt{2}}{2} \lvert t \rvert^{3/2} (-1 - i \operatorname{sgn} t) = -\sqrt{2\pi} \lvert t \rvert^{3/2} (1 + i \operatorname{sgn} t)$ olur.
3. $z = \psi(s) - 1$ ve $L$, $nz$'nin limiti olsun. O zaman $\operatorname{Re} z \le 0$, yani $\lvert e^z \rvert \le 1$ ve küçük $\lvert z \rvert$ için $\lvert e^z - 1 - z \rvert \le \lvert z \rvert^2$. @lem:chf-power-gap gereğince $\lvert \psi(s)^n - e^{nz} \rvert \le n \lvert z \rvert^2 = (n \lvert z \rvert)^2 / n \to 0$ ve $e^{nz} \to e^L$. $e^L$ limiti $0$'da süreklidir, bu yüzden @thm:chf-levy-continuity teoremi dağılımda yakınsamayı verir. $L$'nin gerçek kısmı $\alpha \Gamma(-\alpha) \cos(\pi\alpha/2) \lvert t \rvert^\alpha = -\Gamma(1 - \alpha) \cos(\pi\alpha/2) \lvert t \rvert^\alpha = -c_\alpha \lvert t \rvert^\alpha$'dır, çünkü $\Gamma(1 - \alpha) = -\alpha \Gamma(-\alpha)$. $\alpha = 3/2$ için bu, 2. maddedeki gibi $-\sqrt{2\pi} \lvert t \rvert^{3/2}$'dir.
:::

::: solution exr:lind-cauchy-limit
1. $[\delta, T]$ üzerinde kısmi integrasyon $\int_\delta^T \frac{1 - \cos u}{u^2} \, du = \Big[ -\frac{1 - \cos u}{u} \Big]_\delta^T + \int_\delta^T \frac{\sin u}{u} \, du$ verir. Köşeli parantez $\delta \to 0$ ve $T \to \infty$ iken $0$'a yakınsar, son integral de @lem:chf-sine-integral gereğince $\pi/2$'ye yakınsar.
2. @thm:lind-stable gereğince $S_n / n$, karakteristik fonksiyonu $e^{-\pi \lvert t \rvert / 2}$ olan dağılıma yakınsar. @prop:chf-table ve @prop:chf-basic önermesinin 4. maddesi gereğince bu, $C$ standart Cauchy olmak üzere $\frac{\pi}{2} C$ dağılımıdır. $\mathbb{P}(C \le 1) = \frac12 + \frac{1}{\pi} \arctan 1 = \frac34$ olduğundan $C$'nin çeyrekleri $\pm 1$'dir. Dolayısıyla limitin çeyrekleri $\pm \pi/2 = \pm 1.5708$'dir.
3. Limit değeri $e^{-\pi/2} = 0.2079$'dur. Simülasyondaki $0.2058$ değeri $0.002$ kadar farklıdır; bu, simülasyonun hatasından küçüktür.
:::

::: solution exr:lind-lindeberg-1922
Lindeberg, toplamın dağılım fonksiyonunu normal olanla pürüzsüz bir fonksiyon üzerinden karşılaştırır, @cor:lind-replacement-clt sonucundaki gibi, ve terimleri birer birer normal değişkenlerle değiştirir. Tek bir değiştirme için sınırı, @thm:lind-replacement ispatındaki gibi, terimin büyüklüğünde üçüncü mertebedendir. Değiştirilen terimle normal terimin ilk iki momenti aynı olduğu için üç türev gerekir. Kalanın terimin varyansına göre küçük olması için Taylor açılımı üçüncü mertebeye kadar gitmelidir ve $\varepsilon$ düzeyinde kesme, üçüncü momenti $\varepsilon$ çarpı varyansa çevirir.
:::

::: solution exr:lind-feller-1936
Feller, her terimin satırda düzgün olarak olasılıkta küçük olmasını ve normal limiti ister ve bu durumda Lindeberg koşulunun sağlandığını ispatlar. @thm:lind-lindeberg-feller teoreminin ispatı bunu karakteristik fonksiyonlarla yapar. Normal limit $\sum_k \mathbb{E}[1 - \cos tX_{n,k}] \to t^2/2$ verir. $X_{n,k}$'nin en çok $\varepsilon$ olan değerlerinde $1 - \cos y \le y^2/2$ olur ve $\varepsilon$'un üstündeki değerler Chebyshev eşitsizliği gereğince toplamda en çok $2/\varepsilon^2$ katkı yapar. Bu, $\limsup_n L_n(\varepsilon) \le 4/(t^2 \varepsilon^2)$ olmasını zorlar. Büyük bir $t$ ispatı bitirir. Gerçek kısımlar kullanılır, çünkü $1 - \cos$ en az $0$'dır ve bu yüzden hiçbir sadeleşme büyük bir terimi gizleyemez.
:::

::: solution exr:lind-cycle-distance
1. @ex:lind-cycles-clt örneğindeki program $n = 10, 10^2, 10^3, 10^4$ için $d_n = 0.18195$, $0.13141$, $0.10574$ ve $0.08946$ verir.
2. $d_n \sqrt{n}$ değerleri $0.575$, $1.314$, $3.344$ ve $8.946$'dır ve sınırsız büyür. $d_n s_n$ değerleri $0.2137$, $0.2477$, $0.2556$ ve $0.2553$'tür ve $0.26$ civarında kalır. Böylece $d_n$, $1/s_n$ gibi, yani $1/\sqrt{\log n}$ gibi azalır. Hızı terim sayısı $n$ değil, toplamın yayılımı $s_n$ belirler.
3. $d_n / \rho_n$ değerleri $0.3254$, $0.3007$, $0.2873$ ve $0.2773$'tür ve $3$'ün çok altındadır. Farklı dağılımlarla teorem daha büyük bir sabit ister, ama oran binom dağılımı için bulunan $0.31$ değerine yakındır.
:::

::: solution exr:lind-lean
İkinci moment $1$'dir, çünkü her noktada $X_0^2 = 1$:

```lean
open MeasureTheory ProbabilityTheory Filter
open scoped Real Topology

example {Ω Ω' : Type*} {mΩ : MeasurableSpace Ω} {mΩ' : MeasurableSpace Ω'}
    {P : Measure Ω} [IsProbabilityMeasure P] {P' : Measure Ω'} [IsProbabilityMeasure P']
    {X : ℕ → Ω → ℝ} {Y : Ω' → ℝ} (hY : HasLaw Y (gaussianReal 0 1) P')
    (hsign : ∀ i ω, X i ω = 1 ∨ X i ω = -1) (h0 : P[X 0] = 0)
    (hindep : iIndepFun X P) (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    TendstoInDistribution (fun (n : ℕ) ω ↦ (√n)⁻¹ * ∑ k ∈ Finset.range n, X k ω) atTop Y
      (fun _ ↦ P) P' := by
  have h1 : P[X 0 ^ 2] = 1 := by
    have h : X 0 ^ 2 = fun _ ↦ (1 : ℝ) := by
      funext ω
      rcases hsign 0 ω with h | h <;> simp [h]
    rw [h]
    simp
  exact tendstoInDistribution_inv_sqrt_mul_sum hY h0 h1 hindep hident
```
:::
