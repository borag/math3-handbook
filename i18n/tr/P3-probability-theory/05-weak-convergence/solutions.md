---
title: Çözümler
source: content/P3-probability-theory/05-weak-convergence/solutions.md
source_hash: "904f8bf2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:wconv-histograms
1. Evet. Normal dağılım fonksiyonu $\Phi$, $0$'da süreklidir, dolayısıyla $\mathbb{P}(X_n \le 0) \to \Phi(0) = \frac12$. Ayrıca $\mathbb{P}(X_n < 0) = \mathbb{P}(X_n \le 0) - \mathbb{P}(X_n = 0)$'dır ve $0$'daki atomun kütlesi, ortadaki binom teriminin kütlesidir, yaklaşık $0.7979/\sqrt{n}$. Dolayısıyla $\mathbb{P}(X_n < 0) \to \frac12$ de olur.
2. $\mu_n \Rightarrow \delta_0$, çünkü $\int f \, d\mu_n$, $f$'nin $[0, 1/n]$ üzerindeki ortalamasıdır ve sürekli $f$ için $f(0)$'a yakınsar. Burada her $n$ için $\mu_n(\{0\}) = 0$, oysa $\delta_0(\{0\}) = 1$'dir.
3. $F_n(x_i) \to F(x_i)$ yakınsaması yalnızca $D$'nin noktalarında biliniyor. $F$'nin bir süreksizlik noktasında bozulabilir; $\delta_{1/n}$ bunu $0$'da gösterir.
:::

::: answer chk:wconv-portmanteau
1. $F = \{0\}$. Her $\mu_s$'nin bir yoğunluğu vardır, dolayısıyla $\mu_s(\{0\}) = 0$, oysa $\delta_0(\{0\}) = 1$'dir.
2. Poisson dağılımı her $k \ge 0$ tam sayısına pozitif kütle verir, başka hiçbir yere kütle vermez. Dolayısıyla $(a, b]$ ancak ve ancak ne $a$ ne de $b$ bir $k \ge 0$ tam sayısı ise bir süreklilik kümesidir.
3. @eq:wconv-fk içindeki $f_k$ fonksiyonları yalnızca kapalı $F$ için azalarak $\mathbf{1}_F$'ye yakınsar. $\overline{F} \setminus F$'nin bir $x$ noktası için $d(x, F) = 0$ ve her $k$ için $f_k(x) = 1$'dir, dolayısıyla limit $\mathbf{1}_{\overline{F}}$'dir.
:::

::: answer chk:wconv-mapping
1. Evet. $0$'da hangi değeri alırsa alsın $h(x) = 1/x$ fonksiyonu $D_h = \{0\}$ dışında süreklidir ve $\mathbb{P}(Z = 0) = 0$'dır. Dolayısıyla $1/X_n \Rightarrow 1/Z$.
2. Hayır. $\lfloor x \rfloor$ fonksiyonu tam sayılarda sürekli değildir ve $X$ bütün kütlesini $0$ ile $1$'e koyar. Sonuç bozulabilir: $X_n = X - 1/n$ için her $n$ için $\lfloor X_n \rfloor = X - 1$'dir ve bu, dağılımda $\lfloor X \rfloor = X$'e yakınsamaz.
3. $h(x) = \max(x, 0)$ fonksiyonu $\mathbb{R}$ üzerinde süreklidir, dolayısıyla @thm:wconv-mapping teoremi $D_h = \emptyset$ ile uygulanır.
:::

::: answer chk:wconv-helly
1. $|x| \le n$ için $F_n(x) = (x + n)/(2n)$'dir, dolayısıyla her $x$ için $F_n(x) \to \frac12$ ve $G = \frac12$'dir. O zaman $G(\infty) - G(-\infty) = 0$: bütün kütle kaçar, yarısı bir yana, yarısı öbür yana.
2. Çift $n$'ler boyunca $\mu_n = \delta_n$ ve her $x$ için $F_n(x) \to 0$. Tek $n$'ler boyunca $\mu_n = \delta_{-n}$ ve $F_n(x) \to 1$. İki limit de eksiktir; kütlenin tamamı birinde sağa, öbüründe sola kaybolur.
3. Adım 3'te alt sınır için: $G(y) > G(x) - \varepsilon$ olan bir $y < x$ noktası, $G$ fonksiyonu $x$'te soldan sürekli olduğu için vardır. Üst sınır yalnızca her yerde geçerli olan sağdan sürekliliği kullanır.
:::

::: answer chk:wconv-prokhorov
1. $\lambda \le 5$ için evet: Markov eşitsizliği gereğince, ortalaması $\lambda$ olan bir $N$ Poisson değişkeni için $\mathbb{P}(N > a) \le \lambda / a \le 5/a$. Bütün $\lambda$'lar için hayır: Chebyshev eşitsizliği gereğince $\lambda > a$ için $\mathbb{P}(N \le a) \le \mathbb{P}(|N - \lambda| \ge \lambda - a) \le \lambda / (\lambda - a)^2$ olur ve bu $\lambda \to \infty$ iken $0$'a yakınsar. Dolayısıyla hiçbir $[-a, a]$ aralığı bütün dağılımların kütlesinin çoğunu taşımaz.
2. Chebyshev eşitsizliği gereğince $C = \sup_n \mathbb{E}[X_n^2]$ ile $\mathbb{P}(|X_n| > a) \le \mathbb{E}[X_n^2]/a^2 \le C/a^2$ olur ve bu $a \to \infty$ iken $n$'ye göre düzgün olarak $0$'a yakınsar.
3. Portmanteau teoreminin kapalı küme biçimi kompakt $Q$ uzayında kullanılır, dolayısıyla $\iota(F \cap K_m)$ kümesi $Q$'da kapalı olmalıdır. Kompakt bir kümenin görüntüsü kompakttır, dolayısıyla kapalıdır. $\iota(F \cap S_0)$ görüntüsü ise yalnızca $\iota(S_0)$ içinde kapalıdır ve $\iota(S_0)$'ın $Q$'da kapalı olması gerekmez.
:::

::: answer chk:wconv-skorokhod
1. Her $u \in (0, 1)$ için $F_n^{-1}(u) = 1/n$ ve $F^{-1}(u) = 0$'dır. Yani $X_n$ sabit $1/n$, $X$ sabit $0$'dır ve her yerde $X_n \to X$.
2. $F_n^{-1}(u) = \lceil nu \rceil / n$, yani $k/n \ge u$ olan en küçük $k/n$ noktasıdır. Dolayısıyla her $u$ için $0 \le F_n^{-1}(u) - u < 1/n$.
3. Hayır. @ex:wconv-mean-abs örneğindeki gibi $X_n$, $1/n$ olasılıkla $n$, aksi hâlde $0$ olsun. O zaman her $n$ için $\mathbb{E}|X_n| = 1$ ve $X_n \Rightarrow 0$, ama $\mathbb{E}[X_n] = 1$ değeri $0$'a yakınsamaz. Birinci momentler üzerindeki bir sınır düzgün integrallenebilirlik vermez.
:::

::: answer chk:wconv-slutsky
1. $Y_n \to 1$ ile @thm:wconv-slutsky gereğince $X_n Y_n + Y_n \Rightarrow Z + 1$, yani limit $N(1, 1)$ normal dağılımıdır.
2. Kolmogorov uzaklığı $1$'dir; bu değer her $x \in [0, 0.3)$ noktasında alınır. Lévy uzaklığı $0.3$'tür; bu, @def:wconv-levy-distance tanımından sonra hesaplanmıştı.
3. $\delta_c$ dağılımı tek bir noktada toplanmıştır ve bir sabite dağılımda yakınsaklık, @thm:pexp-modes teoreminin 6. maddesi gereğince olasılıkta yakınsaklığı gerektirir. @thm:wconv-portmanteau teoreminin (4) biçimiyle: $\liminf_n \mathbb{P}(|Y_n - c| < \varepsilon) \ge \delta_c((c - \varepsilon, c + \varepsilon)) = 1$.
:::

## Alıştırmalar

::: solution exr:wconv-uniform-grid
1. $0 \le x \le 1$ için $F_n(x) = \lfloor nx \rfloor / n$, $x < 0$ için $F_n(x) = 0$ ve $x > 1$ için $F_n(x) = 1$'dir. $nx - 1 < \lfloor nx \rfloor \le nx$ olduğundan $x - 1/n < F_n(x) \le x$ buluruz.
2. $U$'nun dağılım fonksiyonu süreklidir ve her $x$ için $F_n(x) \to F(x)$, dolayısıyla @prop:wconv-cdf gereğince $X_n \Rightarrow U$. Ama $\mathbb{P}(X_n \in \mathbb{Q}) = 1$ ve $\mathbb{P}(U \in \mathbb{Q}) = 0$'dır. Çelişki yoktur: $\mathbb{Q}$'nun kapanışı $\mathbb{R}$ ve içi boştur, dolayısıyla $\partial \mathbb{Q} = \mathbb{R}$'nin kütlesi $1$'dir ve $\mathbb{Q}$, düzgün dağılımın bir süreklilik kümesi değildir.
:::

::: solution exr:wconv-dirac
$\delta_{x_n} \Rightarrow \delta_x$ ve $\varepsilon > 0$ olsun. $f(y) = \max(0, 1 - d(y, x)/\varepsilon)$ fonksiyonu sınırlı ve süreklidir; $f(x) = 1$'dir ve $d(y, x) \ge \varepsilon$ iken $f(y) = 0$'dır. O zaman $f(x_n) = \int f \, d\delta_{x_n} \to \int f \, d\delta_x = 1$. Dolayısıyla yeterince büyük her $n$ için $f(x_n) > 0$'dır, bu da $d(x_n, x) < \varepsilon$ demektir. Böylece $x_n \to x$.
:::

::: solution exr:wconv-normal-tight
Ailenin bir dağılımını, $Z$ standart normal olmak üzere $m + sZ$'nin dağılımı olarak yazın. $a > M$ için
$$ \mathbb{P}(|m + sZ| > a) \le \mathbb{P}(s |Z| > a - M) \le \mathbb{P}\big(|Z| > (a - M)/s_0\big) . $$
$\mathbb{P}(|Z| > 2.5758) = 0.01$ olduğundan $a = M + 2.5758 \, s_0$ ile $[-a, a]$ aralığı her dağılımın en az $0.99$'unu taşır. $s > 0$ için $N(0, s^2)$ ailesi sıkı değildir: her $a$ için $s \to \infty$ iken $N(0, s^2)([-a, a]) = 2\Phi(a/s) - 1 \to 0$.
:::

::: solution exr:wconv-closed-open
1. $V$, $(0, 1)$ üzerinde düzgün olsun. O zaman $\mu_n$, $V/n$'nin dağılımıdır ve $f \in C_b(\mathbb{R})$ için baskın yakınsaklık teoremi (@thm:mct-dominated) gereğince $\mathbb{E}[f(V/n)] \to f(0)$.
2. $F = \{0\}$ kapalıdır ve $\mu_n(F) = 0 < 1 = \delta_0(F)$. $G = (0, 1)$ açıktır ve her $n$ için $\mu_n(G) = 1 > 0 = \delta_0(G)$.
3. Sınırlar $\{-1, 1\}$, $\{0, 1\}$, $\{0, 2\}$ ve $\{1/2\}$'dir. Dolayısıyla $(-1, 1)$ ve $\{1/2\}$, $\delta_0$'ın süreklilik kümeleridir; $[0, 1]$ ve $(0, 2)$ değildir. $(-1, 1)$ ve $\{1/2\}$ için kütleler $1$'e ve $0$'a yakınsar. $[0, 1]$ için de yakınsarlar, $1 \to 1$, ama bu küme bir süreklilik kümesi değildir. $(0, 2)$ için yakınsamazlar: $\mu_n((0, 2)) = 1$ ve $\delta_0((0, 2)) = 0$.
:::

::: solution exr:wconv-discontinuity-set
1. $x \in D_h$ olsun. Bir $\varepsilon > 0$ ve $d'(h(y_j), h(x)) \ge \varepsilon$ olan $y_j \to x$ noktaları vardır. $1/k \le \varepsilon$ olan bir $k$ alın. Her $\delta > 0$ için, büyük bir $j$ ile $y = y_j$ ve $z = x$ noktaları $x \in A_k$ olduğunu gösterir. Tersine, $h$, $x$'te sürekli ve $k \ge 1$ olsun. $d(y, x) < \delta$ iken $d'(h(y), h(x)) < 1/(2k)$ olan bir $\delta$ seçin. O zaman $x$ merkezli ve $\delta$ yarıçaplı yuvardaki her $y, z$ için $d'(h(y), h(z)) < 1/k$ olur, dolayısıyla $x \notin A_k$.
2. $x \notin A_k$ olsun. $d(x, y) < \delta$ ve $d(x, z) < \delta$ olan her $y, z$ için $d'(h(y), h(z)) < 1/k$ olan bir $\delta > 0$ vardır. $d(x', x) < \delta/2$ olsun. $x'$ merkezli ve $\delta/2$ yarıçaplı yuvar, $x$ merkezli ve $\delta$ yarıçaplı yuvarın içindedir, dolayısıyla $x' \notin A_k$. $A_k$'nın tümleyeni açıktır. Dolayısıyla $D_h$ sayılabilir sayıda kapalı kümenin birleşimidir ve bir Borel kümesidir. Bu akıl yürütme $h$'nin hiçbir ölçülebilirlik özelliğini kullanmadı.
:::

::: solution exr:wconv-shrinking-family
1. $Z$ standart normal olmak üzere $N(0, 1/n)([-a, a])^c$ kütlesi $\mathbb{P}(|Z| > a\sqrt{n}) \le \mathbb{P}(|Z| > a)$'dır ve bu $a \to \infty$ iken $n$'ye göre düzgün olarak $0$'a yakınsar.
2. $\mu_j = N(0, 1/n_j)$, ailenin bir $\nu$ dağılımına zayıf yakınsayan bir dizisi olsun. $n_j \to \infty$ ise, @ex:wconv-shrinking-normal örneğindeki gibi $\nu = \delta_0$'dır. Aksi hâlde bir $m$ değeri sonsuz sayıda $j$ için $n_j$ olarak görünür ve bu $j$'ler boyunca dağılım $N(0, 1/m)$'dir, dolayısıyla limitin tekliği gereğince $\nu = N(0, 1/m)$. Yani limitler, ailenin dağılımları ve $\delta_0$'dır. $\delta_0$ dağılımı ailede değildir, çünkü ailenin her dağılımının bir yoğunluğu vardır ve $\delta_0(\{0\}) = 1$'dir.
3. Aile sıkıdır, dolayısıyla @thm:wconv-prokhorov gereğince göreli kompakttır. Kapalı değildir, çünkü $\delta_0$ ailenin dağılımlarının bir limitidir ve ailede değildir.
:::

::: solution exr:wconv-wald
1. Zayıf yasa (@thm:weak-law) gereğince $\hat p_n$ olasılıkta $p$'ye yakınsar. $g(t) = \sqrt{t(1-t)}$ fonksiyonu $p$'de süreklidir: $\varepsilon > 0$ verildiğinde, $|t - p| < \delta$ iken $|g(t) - g(p)| < \varepsilon$ olan bir $\delta > 0$ seçin. O zaman $\mathbb{P}(|g(\hat p_n) - g(p)| \ge \varepsilon) \le \mathbb{P}(|\hat p_n - p| \ge \delta) \to 0$.
2. @thm:de-moivre-laplace gereğince $X_n = \sqrt{n} \, (\hat p_n - p) \Rightarrow \sqrt{p(1-p)} \, Z$. $Y_n = \sqrt{\hat p_n (1 - \hat p_n)}$ olasılıkta $c = \sqrt{p(1-p)} \ne 0$'a yakınsadığından @thm:wconv-slutsky teoremi $X_n / Y_n \Rightarrow \sqrt{p(1-p)} \, Z / c = Z$ verir. Oranın $\{Y_n = 0\}$ üzerindeki değeri önemli değildir, çünkü $\{y = 0\}$ doğrusunun $(X, c)$'nin dağılımına göre kütlesi $0$'dır.
3. Merkezî limit teoremi gereğince $Y_n \Rightarrow N(0, \frac14)$. $Y_n' = -Y_n$ olsun. $N(0, \frac14)$ simetrik olduğundan $Y_n' \Rightarrow N(0, \frac14)$ de olur. Ama $Y_n \ne 0$ olan her yerde $Y_n / Y_n' = -1$'dir ve $\mathbb{P}(Y_n = 0) \to 0$, dolayısıyla $Y_n / Y_n' \Rightarrow \delta_{-1}$. @thm:wconv-slutsky, paydanın olasılıkta bir sabite yakınsamasını ister. Burada payda dağılımda nokta kütlesi olmayan bir dağılıma yakınsar ve ikilinin ortak dağılımı iki limit tarafından belirlenmez.
:::

::: solution exr:wconv-delta-method
1. $\hat\theta_n - \theta = n^{-1/2} \cdot \sqrt{n} \, (\hat\theta_n - \theta)$ yazın. $n^{-1/2} \to 0$ sabitleriyle @thm:wconv-slutsky gereğince çarpım dağılımda $0$'a yakınsar. Bir sabite dağılımda yakınsaklık olasılıkta yakınsaklıktır (@thm:pexp-modes, 6. madde).
2. $t \ne \theta$ için $r(t) = (g(t) - g(\theta))/(t - \theta) - g'(\theta)$ ve $r(\theta) = 0$ olsun. O zaman türevin tanımı gereğince $r$, $\theta$'da süreklidir. @exr:wconv-wald alıştırmasının 1. maddesindeki gibi $r(\hat\theta_n)$ olasılıkta $0$'a yakınsar.
3. $\sqrt{n} \, (g(\hat\theta_n) - g(\theta)) = \big(g'(\theta) + r(\hat\theta_n)\big) \cdot \sqrt{n} \, (\hat\theta_n - \theta)$. Birinci çarpan olasılıkta $g'(\theta)$'ya, ikincisi dağılımda $N(0, \sigma^2)$'ye yakınsar. @thm:wconv-slutsky gereğince çarpım dağılımda, $W \sim N(0, \sigma^2)$ olmak üzere $g'(\theta) \, W$'ya, yani $N(0, g'(\theta)^2 \sigma^2)$'ye yakınsar.
4. Ortalaması $\theta$ olan üstel dağılımın varyansı $\theta^2$'dir, dolayısıyla @thm:clt gereğince $\sqrt{n} \, (\bar X_n - \theta) \Rightarrow N(0, \theta^2)$. $g(t) = 1/t$ ve $g'(\theta) = -1/\theta^2$ ile limit $N(0, \theta^2/\theta^4) = N(0, 1/\theta^2)$'dir.
:::

::: solution exr:wconv-quantile-gap
Burada $F_n^{-1}(u) = \lceil nu \rceil / n$ ve $F^{-1}(u) = u$'dur. Her $((k-1)/n, k/n]$ aralığında fark $k/n - u$'dur ve integrali $\int_0^{1/n} v \, dv = 1/(2n^2)$'dir. $n$ aralık $\mathbb{E}|X_n - X| = 1/(2n)$ verir. Öbür tarafta, $[0, 1]$ üzerinde $F(x) - F_n(x) = x - \lfloor nx \rfloor / n$, dışında $0$'dır ve aynı hesap $\int |F_n(x) - F(x)| \, dx = 1/(2n)$ verir.
:::

::: solution exr:wconv-wasserstein
$R_1 = \{(x, u) \in \mathbb{R} \times (0, 1) : G(x) < u \le F(x)\}$ olsun. Değiştirme kuralı gereğince $u \le F(x)$ ancak ve ancak $F^{-1}(u) \le x$ ise, $G(x) < u$ da ancak ve ancak $x < G^{-1}(u)$ ise. Dolayısıyla
$$ R_1 = \{(x, u) : F^{-1}(u) \le x < G^{-1}(u)\} . $$
Aynı biçimde $R_2 = \{F(x) < u \le G(x)\} = \{G^{-1}(u) \le x < F^{-1}(u)\}$. $R_1$ ve $R_2$ ayrık Borel kümeleridir. Sabit bir $x$ için $R_1 \cup R_2$'nin kesiti uzunluğu $|F(x) - G(x)|$ olan bir aralıktır. Sabit bir $u$ için uzunluğu $|F^{-1}(u) - G^{-1}(u)|$ olan bir aralıktır. Tonelli teoremi (@thm:fub-tonelli) gereğince iki integral de $R_1 \cup R_2$'nin alanına eşittir. Ortalamaların sonlu olması alanı sonlu yapar, ama eşitlik her durumda $[0, \infty]$ içinde geçerlidir.
:::

::: solution exr:wconv-semicontinuous
1. Bir sabit eklemek iki tarafı da aynı miktarda değiştirir, dolayısıyla $f \ge 0$ alalım. @prop:fub-tail-formula gereğince $\int f \, d\mu_n = \int_0^\infty \mu_n(f > t) \, dt$. Her $\{f > t\}$ kümesi açıktır, dolayısıyla @thm:wconv-portmanteau teoreminin (4) biçimi gereğince $\liminf_n \mu_n(f > t) \ge \mu(f > t)$. $t$ üzerindeki integral için Fatou lemması (@thm:mct-fatou) gereğince
$$ \liminf_n \int f \, d\mu_n \ge \int_0^\infty \liminf_n \mu_n(f > t) \, dt \ge \int_0^\infty \mu(f > t) \, dt = \int f \, d\mu . $$
2. Kapalı bir $F$ kümesi için $-\mathbf{1}_F$ fonksiyonu alttan yarı süreklidir: $\{-\mathbf{1}_F > t\}$ kümesi $S$, $S \setminus F$ ya da $\emptyset$'dir. Bu fonksiyon alttan sınırlıdır ve 1. madde $\liminf_n (-\mu_n(F)) \ge -\mu(F)$ verir; bu, (3) biçimidir. $|x|$ fonksiyonu sürekli ve negatif olmayandır, dolayısıyla 1. madde $\liminf_n \mathbb{E}|X_n| \ge \mathbb{E}|X|$ verir; bu da @eq:wconv-fatou eşitsizliğidir.
:::

::: solution exr:wconv-helly-compact
1. $\pm\infty \mapsto \pm\pi/2$ ile birlikte $x \mapsto \arctan x$ dönüşümü $\bar{\mathbb{R}}$'den $[-\pi/2, \pi/2]$ üzerine bir izometridir, dolayısıyla $\bar{\mathbb{R}}$ kompakt bir metrik uzaydır. Üzerindeki her dağılım ailesi $K = \bar{\mathbb{R}}$ ile sıkıdır, dolayısıyla @thm:wconv-prokhorov teoreminin 1. maddesi gereğince göreli kompakttır.
2. $F_n$'nin $\mu_n$ dağılımını $\bar{\mathbb{R}}$ üzerinde, $\pm\infty$'da kütlesi olmayan bir dağılım olarak görün. 1. madde gereğince bir alt dizi $\bar{\mathbb{R}}$ üzerinde bir $\nu$ dağılımına zayıf yakınsar. $x \in \mathbb{R}$ için $G(x) = \nu([-\infty, x])$ olsun. $G$ azalmayan ve sağdan süreklidir, dolayısıyla bir eksik dağılım fonksiyonudur. $G$, $x$'te sürekliyse $\nu(\{x\}) = 0$'dır ve $[-\infty, x]$, sınırı $\{x\}$ olan, $\nu$'nün bir süreklilik kümesidir. @thm:wconv-portmanteau teoreminin (5) biçimi gereğince $F_{n_k}(x) = \mu_{n_k}([-\infty, x]) \to G(x)$. $G$'nin ölçüsü $\mathbb{R}$ üzerinde $\nu$'dür ve kaybolan kütle $1 - \nu(\mathbb{R}) = \nu(\{-\infty, \infty\})$'dir.
:::

::: solution exr:wconv-prokhorov-real
$\mu_{n_k} \Rightarrow \mu$ olsun. $m$'yi sabitleyin. $n_k \ge m$ için $(-m, m) \subseteq [-n_k, n_k]$'dir, dolayısıyla $\mu_{n_k}((-m, m)) \le 1 - \varepsilon$. $(-m, m)$ kümesi açıktır, dolayısıyla @thm:wconv-portmanteau teoreminin (4) biçimi gereğince
$$ \mu((-m, m)) \le \liminf_k \mu_{n_k}((-m, m)) \le 1 - \varepsilon . $$
$m \to \infty$ alın. O zaman $\mu(\mathbb{R}) \le 1 - \varepsilon < 1$ olur; bu bir dağılım için imkânsızdır. Dolayısıyla $\mathcal{F}$ sıkıdır.
:::

::: solution exr:wconv-levy-metric
1. @eq:wconv-levy koşulu $\varepsilon$ büyüdükçe yalnızca zayıflar, dolayısıyla her $\varepsilon > L(F, G)$ için sağlanır. Simetri @def:wconv-levy-distance tanımından sonra gösterildi. $L(F, G) = 0$ ise her $\varepsilon > 0$ için $G(x) \le F(x + \varepsilon) + \varepsilon$'dur ve sağdan süreklilik $G(x) \le F(x)$ verir. Simetri gereğince $F(x) \le G(x)$, dolayısıyla $F = G$. Üçgen eşitsizliği için koşul $(F, G)$ için $\varepsilon_1$ ile, $(G, H)$ için $\varepsilon_2$ ile sağlansın. O zaman
$$ H(x) \le G(x + \varepsilon_2) + \varepsilon_2 \le F(x + \varepsilon_1 + \varepsilon_2) + \varepsilon_1 + \varepsilon_2 , $$
ve aynı biçimde $H(x) \ge F(x - \varepsilon_1 - \varepsilon_2) - \varepsilon_1 - \varepsilon_2$. Böylece $L(F, H) \le \varepsilon_1 + \varepsilon_2$ olur ve $\varepsilon_1 \downarrow L(F, G)$, $\varepsilon_2 \downarrow L(G, H)$ alınca $L(F, H) \le L(F, G) + L(G, H)$ elde edilir.
2. $F$'nin süreklilik noktaları yoğundur, dolayısıyla $x_i$ noktaları vardır. @prop:wconv-cdf gereğince her $i$ ve her $n \ge N$ için $|F_n(x_i) - F(x_i)| < \varepsilon$ olan bir $N$ seçin. $n \ge N$ olsun. $x_{i-1} \le x \le x_i$ için $x_i < x + \varepsilon$ ve $x_{i-1} > x - \varepsilon$'dur, dolayısıyla
$$ F(x - \varepsilon) - \varepsilon \le F(x_{i-1}) - \varepsilon < F_n(x_{i-1}) \le F_n(x) \le F_n(x_i) < F(x_i) + \varepsilon \le F(x + \varepsilon) + \varepsilon . $$
$x < x_0$ için $F_n(x) \le F_n(x_0) < F(x_0) + \varepsilon < 2\varepsilon$ ve $F(x - \varepsilon) - \varepsilon < 0$. $x > x_k$ için $F_n(x) \ge F_n(x_k) > F(x_k) - \varepsilon > 1 - 2\varepsilon$ ve $F(x + \varepsilon) + \varepsilon > 1$. Her durumda @eq:wconv-levy koşulu $2\varepsilon$ ile sağlanır, dolayısıyla $L(F_n, F) \le 2\varepsilon$.
:::

::: solution exr:wconv-prokhorov-1956
Prokhorov tam ve ayrılabilir bir metrik uzay üzerindeki dağılımlarla çalışır ve @def:wconv-levy-prokhorov tanımındaki metriği tanıtır; bu metrikle bu dağılımlar yine tam ve ayrılabilir bir metrik uzay oluşturur. Bir ailenin göreli kompakt olması için ölçütü @def:wconv-tight tanımındaki koşuldur: her $\varepsilon$ için her dağılımın $\varepsilon$ kadarı dışında tüm kütlesini taşıyan bir kompakt küme. @thm:wconv-prokhorov teoremindeki gibi iki yönü de ispatlar. Bu bölüm, metriğin dağılımlar uzayını tam ve ayrılabilir yaptığını (@prop:wconv-metric, 3. madde) ispatlamadı. Makale daha sonra ölçütü $C[0, 1]$ ve $D[0, 1]$ uzaylarındaki rastgele süreçlere uygular; P4 bunu Donsker teoremiyle ele alır.
:::

::: solution exr:wconv-skorokhod-1956
Skorokhod şunu söyler: tam ve ayrılabilir bir metrik uzay üzerindeki dağılımlar zayıf yakınsıyorsa, birim aralık üzerinde dağılımları bunlar olan ve hemen hemen kesin yakınsayan rastgele elemanlar vardır; bu @thm:wconv-skorokhod teoremindeki gibidir. Süreçlerinin yolları, bir Poisson sürecinin yolları gibi sıçramalıdır. Yakın $t$ ve $t + h$ zamanlarında sıçrayan böyle iki yolun düzgün uzaklığı, $h$ ne kadar küçük olursa olsun sıçramanın yüksekliğine eşittir. Yani düzgün uzaklıkla birbirine benzeyen yollar birbirinden uzaktır ve uzay ayrılabilir değildir. Skorokhod, yolları karşılaştırmadan önce zaman ekseninde küçük bir deformasyona izin verir; böylece iki sıçrama eşleştirilebilir. Bu, $D[0, 1]$ üzerinde onun adını taşıyan topolojiye götürür.
:::

::: solution exr:wconv-distance-compute
`examples/P3/weakconv` içindeki `TestDistances` Go testi şunu yazdırır:

| $n$ | $10$ | $100$ | $1000$ | $10^4$ |
| --- | --- | --- | --- | --- |
| $K_n$, $p = 0.1$ | $0.23610$ | $0.08316$ | $0.02660$ | $0.00842$ |
| $L_n$, $p = 0.1$ | $0.16900$ | $0.05945$ | $0.01901$ | $0.00602$ |

$n = 10^4$ için çarpımlar $\sqrt{n} \, K_n = 0.8421$ ve $\sqrt{n} \, L_n = 0.6020$'dir. $p = 0.1$ için $\rho = pq(p^2 + q^2) = 0.0738$ ve $\sigma^3 = (0.09)^{3/2} = 0.027$'dir, dolayısıyla Berry-Esseen sınırı $0.4748 \cdot 2.733 / \sqrt{n} = 1.298/\sqrt{n}$'dir. Gerçek uzaklık sınırın yaklaşık $\%65$'idir.

$p = 0.5$, $0.3$ ve $0.1$ için çarpımlar $0.3989$, $0.4933$ ve $0.8421$'dir. $p$, $\frac12$'den uzaklaştıkça büyürler, çünkü büyüklüğü yaklaşık $\phi(0)/\sqrt{npq}$ olan sıçramalar büyür ve dağılım daha çarpık olur. Üçü de $0.0001$ duyarlıkla $\phi(0) (3 + q - p) / (6\sqrt{pq})$ ile uyuşur; burada $\phi(0) = 1/\sqrt{2\pi}$, standart normal yoğunluğun $0$'daki değeridir. $\phi(0)/(2\sqrt{pq})$ kısmı merkezdeki sıçramanın yarısıdır, $\phi(0)(q - p)/(6\sqrt{pq})$ kısmı ise çarpıklıktan gelir. $L_n / K_n$ oranı üç durumda da $0.715$'e yakındır.
:::

::: solution exr:wconv-lean
Önerme lemmanın kendisidir, dolayısıyla tek bir satır ispatı bitirir:

```lean
open MeasureTheory Filter Topology

example {Ω : Type*} [MeasurableSpace Ω] [TopologicalSpace Ω] [OpensMeasurableSpace Ω]
    [HasOuterApproxClosed Ω] {μ : ProbabilityMeasure Ω} {μs : ℕ → ProbabilityMeasure Ω}
    (hμ : Tendsto μs atTop (𝓝 μ)) {F : Set Ω} (hF : IsClosed F) :
    limsup (fun n ↦ (μs n : Measure Ω) F) atTop ≤ (μ : Measure Ω) F :=
  ProbabilityMeasure.limsup_measure_closed_le_of_tendsto hμ hF
```

Açık küme biçimi (4), `hG : IsOpen G` olan açık bir `G` kümesi için `ProbabilityMeasure.le_liminf_measure_open_of_tendsto hμ hG`'dir. Mathlib kapalı küme biçimini @thm:wconv-portmanteau teoremindeki gibi ispatlar: $\mathbf{1}_F$'ye yukarıdan sınırlı sürekli fonksiyonlarla yaklaşır; bunu `HasOuterApproxClosed` sınıfı sağlar. Her metrik uzay bu sınıftadır.
:::
