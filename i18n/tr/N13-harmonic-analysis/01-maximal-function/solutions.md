---
title: "Çözümler"
source: content/N13-harmonic-analysis/01-maximal-function/solutions.md
source_hash: "dc1542de"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:hmx-opening
1. $Mf(5) = \frac{1}{2 \cdot 5} = \frac{1}{10}$ ve $\widetilde{M}f(5) = \frac15$'tir.
2. Tam olarak $0 < x < 1$ için. $x = 0$ ve $x = 1$'de $f = 1$ ve $Mf = \frac12$'dir. $[0, 1]$'in dışında $f = 0 < Mf$'dir.
3. $y \mapsto ry$ değişken değiştirmesi, $|g|$'nin $B_s(x)$ üzerindeki ortalamasını $|f|$'nin $B_{rs}(rx)$ üzerindeki ortalamasına çevirir, dolayısıyla $Mg(x) = Mf(rx)$'tir. Demek ki $|\{Mg > \alpha\}| = r^{-n} |\{Mf > \alpha\}|$ ve $\lVert g \rVert_1 = r^{-n} \lVert f \rVert_1$'dir. $g$ için sınır, aynı sabitle $f$ için sınırdır.
:::

::: answer chk:hmx-dyadic
1. $[\frac14, \frac12)$, $[0, \frac12)$, $[0, 1)$ ve $[0, 2)$.
2. $[0, \frac12)$, $0$'daki kütleyi içerir ve $\frac12$'deki kütleyi içermez, dolayısıyla $M_d^\mu f(0) = 1$'dir. $\frac12$'yi ve $0$'ı içeren bir aralık iki kütleyi de içerir, dolayısıyla $M_d^\mu f(\frac12) = \frac{1}{1 + 3} = \frac14$'tür.
3. İçteki $\int_0^{g_A} \alpha^{p-2} \, d\alpha$ integrali yalnızca $p > 1$ için sonludur. $\lVert g_A \rVert_p$'nin sonlu olduğunun ispatı aynı integrali kullanır.
:::

::: answer chk:hmx-weak-spaces
1. $e^{-x} > \alpha$, $x < \log \frac1\alpha$ demektir. Demek ki $0 < \alpha < 1$ için $d_f(\alpha) = \log \frac1\alpha$ ve $\alpha \ge 1$ için $d_f(\alpha) = 0$'dır. $\int_0^1 \log \frac1\alpha \, d\alpha$ ve $\int_0^\infty e^{-x} \, dx$'in ikisi de $1$'dir.
2. İkisi de $c \, \mu(E)^{1/p}$'dir, çünkü $\alpha < c$ için $d_f(\alpha) = \mu(E)$ ve $\alpha \ge c$ için $d_f(\alpha) = 0$'dır.
3. $(0, \frac12)$ üzerinde $|\log x| \ge \log 2$'dir, dolayısıyla fonksiyon en çok $\frac{1}{x \log 2}$'dir ve zayıf $L^1$'dedir. $L^1$'de değildir, çünkü $-\log |\log x|$ bir ters türevdir ve $x \to 0$ için $-\infty$'a gider.
:::

::: answer chk:hmx-comparison
1. $k \ge 1$ için $M_d f$, $[2^{k-1}, 2^k)$ üzerinde $2^{-k}$'dir. Demek ki $\{M_d f > \frac18\} = [0, 4)$'tür ve uzunluğu $4$'tür. Doğru üzerinde $M_c = M$'dir ve $\{Mf > \frac12\} = (0, 1)$'dir, uzunluğu $1$'dir. Önerme $2 \cdot 4 = 8$'e izin verir.
2. $4$'üncü kuşağın uç noktaları $\frac{j}{16} + \frac{1}{48} = \frac{3j + 1}{48}$'dir. $[\frac{46}{48}, \frac{49}{48})$ aralığı $[0.99, 1.01]$'i içerir ve $\frac{1}{16} = 0.0625$ olan uzunluğu en çok $0.12$'dir.
3. $x < 0$ için en iyi aralık $1$'de biter ve $M_+ f(x) = \frac{1}{1 - x}$'tir. $[0, 1)$ üzerinde değer $1$'dir, $x \ge 1$ için ise $0$'dır. Demek ki $\{M_+ f > \alpha\} = (1 - \frac1\alpha, 1)$'in uzunluğu $\frac1\alpha$'dır ve $f$'nin onun üzerindeki integrali $1 = \alpha \cdot \frac1\alpha$'dır.
:::

::: answer chk:hmx-besicovitch
1. Çemberin $x_1$'den en çok $60°$ açıda olan noktaları $x_1$ ve onun iki komşusudur. $0$'daki kütleyle birlikte dört kütle vardır.
2. En büyük bir yuvar olmayabilir: $r$'nin $A_k$ üzerindeki supremumu $r$'nin bir değeri olmayabilir. $\frac34$ çarpanı $r_k < \frac43 r_i$ verir ve sayım bu sınırı kullanır.
3. İddia $\mu$-hemen her $x$ içindir ve bu, $x = 0$'dır. Lebesgue ayrışımında $f(0) = 0$ ve $\nu_s = \nu$'dür. Formül $\frac{2r}{1} \to 0$ der ve bu doğrudur.
:::

::: answer chk:hmx-endpoint
1. Evet. Burada $[-1, 1]$ üzerinde $|f| \log^+ |f| = \frac12 |x|^{-1/2} \log \frac{1}{|x|}$'dir ve bu integrallenebilirdir.
2. $Mw = 1$'dir. O zaman @eq:hmx-weighted-weak, başka bir sabitle N6'nın zayıf sınırı, @eq:hmx-weighted-strong ise $L^p$'deki sınırdır.
3. $Q_j$'ler ayrıktır, dolayısıyla üzerlerindeki integrallerin toplamı en çok $\mathbb{R}^n$ üzerindeki integraldir. $\{Mf > \alpha\}$ kümesini $Q_j$'ler değil, $2Q_j$ küpleri örter. Ağırlık $Q_j$ üzerinde $0$ ve $2Q_j$'nin geri kalanında büyük olabilir.
:::

::: answer chk:hmx-strong
1. $M_s 1_{[0, 1]^2}(4, \frac12) = m(4) \, m(\frac12) = \frac14$'tür. Kenarı $\ell > 6$ olan merkezli bir kare, birim kareyle $\min(\frac\ell2 - 3, 1)$ alanında kesişir. Ortalama $\ell = 8$ için en büyüktür ve $\frac{1}{64}$'tür.
2. Orada $M_s = \frac25 \cdot \frac13 = \frac{2}{15} = 0.133\ldots$'tür. Bu, $\frac18$'in üstündedir ve $\frac14$'ün üstünde değildir. Demek ki nokta birinci kümededir, ikincide değildir.
3. Her adım $M^{(i)}$'nin $L^p$ üzerindeki sınırını kullanır ve bu, $p > 1$ gerektirir. $p = 1$'de ilk adım $L^1$'in dışına götürür ve ikinci adımın bir girdisi yoktur.
:::

::: answer chk:hmx-kernels
1. $c_2 = \frac{\Gamma(3/2)}{\pi^{3/2}} = \frac{1}{2\pi}$'dir, dolayısıyla $P_t(x) = \frac{t}{2\pi (t^2 + |x|^2)^{3/2}}$'dir.
2. $k$, integrali $\pi$ olan kendi radyal majorantıdır. Demek ki $\sup_t |f * k_t| \le \pi Mf$'dir.
3. $u(x, t) = \frac12 + \frac1\pi \arctan \frac{x}{t}$'dir, dolayısıyla her $t$ için $u(st, t) = \frac12 + \frac1\pi \arctan s$'dir. Limit $s$'ye bağlıdır, dolayısıyla $0$'da teğetsel olmayan bir limit yoktur. Bu, teoremle uyuşur, çünkü $0$, $f$'nin bir Lebesgue noktası değildir.
:::

::: answer chk:hmx-computing
1. Çiftler üzerindeki ortalamalar $1$ ve $3$, bütünün üzerindeki ortalama $2$'dir. Sonuç $2, 2, 3, 6$'dır.
2. $F_0 = 0$, $F_1 = 2$'dir, dolayısıyla başlangıçta $T = 2$'dir. $3 - 1$ eğimi pozitiftir, dolayısıyla $(0, 1)$ basamağının tümü kümededir ve $T$, $2$ kalır. Soldaki parça $(-2, 0)$'dır. $(-2, 1)$ kümesinin uzunluğu $3$'tür ve $1 \cdot 3 = \int f$'dir.
3. 3\. adımda, her biri bir ikiye bölmeyle birlikte $N - 1$ toplama vardır. 4. adımda $2N - 2$ karşılaştırma vardır.
:::

## Çözümler

::: solution exr:hmx-two-blocks
*Merkezli.* $(\frac74 - r, \frac74 + r)$ üzerindeki ortalama $r \le \frac14$ için $0$'dır. $\frac14 \le r \le \frac34$ için yalnızca sağdaki blok sayılır ve $\frac{r - 1/4}{2r}$ ortalaması $\frac13$'e büyür. $\frac34 \le r \le \frac54$ için iki blok da sayılır ve $\frac{2r - 1}{2r} = 1 - \frac{1}{2r}$ ortalaması $\frac35$'e büyür. $\frac54 \le r \le \frac74$ için ortalama $\frac{r + 1/4}{2r} = \frac12 + \frac{1}{8r}$, $r \ge \frac74$ için ise $\frac1r$'dir. İkisi de düşer. Demek ki en büyük ortalama $r = \frac54$'te $\frac35$'tir.

*Merkezsiz.* @eq:hmx-uncentred-line gereğince iki tek yanlı değerin büyüğü gerekir. Sağa doğru, $(\frac74, \frac74 + h)$ üzerindeki ortalama $\frac14 \le h \le \frac54$ için $1 - \frac{1}{4h}$, ondan sonra $\frac1h$'dir. Demek ki $M_+ f(\frac74) = \frac45$'tir. Sola doğru, $(\frac74 - h, \frac74)$ üzerindeki ortalama $\frac34 \le h \le \frac74$ için $1 - \frac{3}{4h}$, ondan sonra $\frac1h$'dir. Demek ki $M_- f(\frac74) = \frac47$'dir. Büyük olan $\frac45$'tir.
:::

::: solution exr:hmx-root
$|x|^{-1/2} > \alpha$, $0 < |x| < \alpha^{-2}$ demektir, dolayısıyla $d_f(\alpha) = 2 \alpha^{-2}$'dir. O zaman her $\alpha$ için $\alpha \, d_f(\alpha)^{1/2} = \sqrt2$ ve $\lVert f \rVert_{2,\infty} = \sqrt2$'dir. $f$ hiçbir sonlu $p$ için $L^p(\mathbb{R})$'de değildir: $|x|^{-p/2}$'nin integrali $p \ge 2$ için $0$'ın yakınında, $p \le 2$ için $0$'dan uzakta sonsuzdur. Ayrıca $f$ sınırlı değildir.
:::

::: solution exr:hmx-dyadic-block
$x < 0$ için hiçbir dyadik aralık hem $x$'i içerip hem de blokla kesişmez, dolayısıyla $M_d f(x) = 0$'dır. $[0, \frac18)$ üzerinde değer $1$'dir. $k \ge -2$ ile $2^{k-1} \le x < 2^k$ için, $x$'i içeren ve blokla kesişen en küçük dyadik aralık $[0, 2^k)$'dır, dolayısıyla $M_d f(x) = 2^{-3-k}$'dir. Değerler $[\frac18, \frac14)$ üzerinde $\frac12$, $[\frac14, \frac12)$ üzerinde $\frac14$'tür ve böyle sürer.

Demek ki $\{M_d f > \frac14\} = [0, \frac14)$'tür ve uzunluğu $\frac14$'tür. Ortalaması $\frac14$'ün üstünde olan en büyük dyadik aralık, ortalaması $\frac12$ olan $[0, \frac14)$'tür. Biricik durma küpü odur ve ortalaması @eq:hmx-stopping eşitsizliğinin izin verdiği en büyük değerdir. Zayıf sınır $4 \lVert f \rVert_1 = \frac12$, yani uzunluğun iki katıdır.
:::

::: solution exr:hmx-half-line
$0$ sayısı her kuşağın bir uç noktasıdır. Demek ki hiçbir dyadik aralık, $(-\infty, 0)$ ve $[0, \infty)$ yarı doğrularının ikisinden de nokta içermez. $x < 0$ için $x$'i içeren her dyadik aralık, $f = 0$ olan $(-\infty, 0)$'ın içindedir. Demek ki $M_d f(x) = 0$'dır.

$\mathbb{R}^n$'de bir dyadik küp dyadik aralıkların bir çarpımıdır. $x$'in bir koordinatı negatifse $x$'i içeren hiçbir dyadik küp, bütün koordinatların $\ge 0$ olduğu kümeyle kesişmez. $x$'in bütün koordinatları $\ge 0$ ise $x$'i içeren her dyadik küp bu kümenin içindedir. Demek ki dyadik ızgara $\mathbb{R}^n$'yi, birbirini görmeyen $2^n$ parçaya keser.
:::

::: solution exr:hmx-holder
$r > 0$ ve $z \in B_r(0)$ için $|f(x + z)| \le |f(y + z)| + L |x - y|^\gamma$'dır. $z \in B_r(0)$ üzerinden ortalama alın. $|f|$'nin $B_r(x)$ üzerindeki ortalaması en çok $B_r(y)$ üzerindeki ortalama artı $L |x - y|^\gamma$'dır, dolayısıyla en çok $Mf(y) + L |x - y|^\gamma$'dır. $r$ üzerinden supremum $Mf(x) \le Mf(y) + L|x - y|^\gamma$ verir. $f$ sınırlı olduğundan $Mf$ sonludur ve $Mf(y)$'yi çıkarabiliriz. Öteki işaret için $x$ ile $y$'nin yerlerini değiştirin.
:::

::: solution exr:hmx-kolmogorov
$K = \lVert f \rVert_{p,\infty}$ yazın. $\mu(E) = 0$ ya da $K = 0$ ise iki taraf da $0$'dır. Değilse $A = K \mu(E)^{-1/p}$ olsun. $E \cap \{|f| > \alpha\}$'nın ölçüsü en çok $\mu(E)$ ve en çok $K^p \alpha^{-p}$'dir. @eq:hmx-power eşitliğini, $E$ sonlu ölçü uzayı üzerinde $f$ için, $A$'nın altında birinci, $A$'nın üstünde ikinci sınırla kullanırız:
$$ \begin{aligned} \int_E |f|^q \, d\mu &\le q \int_0^A \alpha^{q-1} \mu(E) \, d\alpha + q \int_A^\infty \alpha^{q-1-p} K^p \, d\alpha \\ &= A^q \mu(E) + \frac{q}{p - q} A^{q-p} K^p = \Big( 1 + \frac{q}{p - q} \Big) K^q \mu(E)^{1 - q/p} . \end{aligned} $$
İkinci integral $q < p$ olduğundan sonludur. Çarpan $\frac{p}{p - q}$'dur.
:::

::: solution exr:hmx-weak-complete
$K(f) = \lVert f \rVert_{p,\infty}$ yazın.

*İki eşitsizlik.* $q = 1$ ile @prop:hmx-kolmogorov, $\int_E |f| \, d\mu \le p' \mu(E)^{1/p'} K(f)$ der, dolayısıyla $N(f) \le p' K(f)$'dir. Öteki için $\alpha > 0$ olsun ve $E \subseteq \{|f| > \alpha\}$'nın ölçüsü sonlu olsun. $\mu(E) > 0$ ise $\alpha \mu(E) \le \int_E |f| \, d\mu \le N(f) \mu(E)^{1/p'}$'dür, dolayısıyla $\alpha \mu(E)^{1/p} \le N(f)$'dir. $\mu$ σ-sonlu olduğundan böyle $E$ kümeleri $\{|f| > \alpha\}$'ya büyür. Demek ki $K(f) \le N(f)$'dir. İspatın bu parçası $N(f) < \infty$ olan her ölçülebilir $f$ için işler, dolayısıyla böyle bir $f$, $L^{p,\infty}$'dadır.

*Norm.* Sabit tutulan $E$ için $\int_E |f| \, d\mu$ sayısı üçgen eşitsizliğini sağlar ve bir $c$ çarpanı $|c|$ olarak dışarı çıkar. İki olgu da supremuma taşınır. $N(f) = 0$ ise $K(f) = 0$'dır ve hemen her yerde $f = 0$'dır.

*Tamlık.* $(f_i)$, $N$ için bir Cauchy dizisi olsun. $X_1 \subseteq X_2 \subseteq \dots$, birleşimi $X$ olan sonlu ölçülü kümeler olsun. $X_m$ üzerinde $\int_{X_m} |f_i - f_j| \, d\mu \le \mu(X_m)^{1/p'} N(f_i - f_j)$'dir. Demek ki $(f_i)$, $L^1(X_m)$'de bir Cauchy dizisidir ve orada yakınsar (@thm:lsp-riesz-fischer). Farklı $m$'ler için limitler hemen her yerde uyuşur ve $X$ üzerinde tek bir $f$ fonksiyonu verir. Bir alt dizi $X_1$ üzerinde, onun bir alt dizisi $X_2$ üzerinde hemen her yerde $f$'ye yakınsar ve böyle sürer. $(f_{i_l})$ köşegen dizisi $X$ üzerinde hemen her yerde $f$'ye yakınsar.

$\varepsilon > 0$ olsun ve $i_0$, $i, j \ge i_0$ için $N(f_i - f_j) \le \varepsilon$ olacak biçimde olsun. $i \ge i_0$ ve $0 < \mu(E) < \infty$ olan her $E$ için Fatou lemması şunu verir:
$$ \mu(E)^{-1/p'} \int_E |f_i - f| \, d\mu \le \liminf_{l \to \infty} \mu(E)^{-1/p'} \int_E |f_i - f_{i_l}| \, d\mu \le \varepsilon . $$
Demek ki $N(f_i - f) \le \varepsilon$'dur. Buna göre $f_i - f$, $L^{p,\infty}$'dadır, dolayısıyla $f$ de oradadır ve $N(f_i - f) \to 0$'dır.
:::

::: solution exr:hmx-log
*$f$ fonksiyonu.* $r > 1 + |x|$ olsun ve $(x - r, x + r)$'ye bakın. $|y| < \sqrt r$ olan $y$ noktalarının ölçüsü en çok $2\sqrt r$'dir. Öteki noktalarda $|f(y)| \ge \frac12 \log r$'dir. Demek ki ortalama en az $\big( 1 - \frac{1}{\sqrt r} \big) \frac12 \log r$'dir ve bu, $r$ ile $\infty$'a gider.

*$g$ fonksiyonu.* $\lVert g \rVert_1 = 2 \int_0^1 |\log y| \, dy = 2$'dir. $x \ne 0$ olsun. $r \le \frac{|x|}{2}$ için $(x - r, x + r)$'nin bütün $y$ noktalarında $|y| \ge \frac{|x|}{2}$'dir, dolayısıyla $|g(y)| \le \log^+ \frac{2}{|x|}$'dir ve ortalama en çok bu sayıdır. $r > \frac{|x|}{2}$ için ortalama en çok $\frac{2}{2r} < \frac{2}{|x|}$'dir. Demek ki $Mg(x) < \infty$'dur. $x = 0$'da ve $r < 1$ için ortalama $\frac1r \int_0^r |\log y| \, dy = 1 + \log \frac1r$'dir ve bu, $r \to 0$ için $\infty$'a gider. Bu, zayıf sınırla uyuşur: $Mg$ hemen her yerde sonludur ve $f \notin L^1$ için sınır hiçbir şey söylemez.
:::

::: solution exr:hmx-two-shifts
1. $I$, $x \in I$ olan sınırlı bir açık aralık olsun. @lem:hmx-shifted-grids gereğince $\mathcal{D}$'nin ya da $\mathcal{D}^{1/3}$'ün, $|I'| \le 6|I|$ olan bir $I' \supseteq I$ aralığı vardır. Demek ki
$$ \frac{1}{|I|} \int_I |f| \, dy \le \frac{6}{|I'|} \int_{I'} |f| \, dy \le 6 \max(M_d f(x), M^{1/3} f(x)) . $$
$I$ üzerinden supremum alın.

2. İki ızgarada da, $0$'ıncı kuşağın bir $a$ uç noktası, her $k \ge 0$ kuşağının bir uç noktasıdır. $\mathcal{D}$ için $a = 0$, $\mathcal{D}^{1/3}$ için $a = \frac13$ alın. $(a - \varepsilon, a + \varepsilon)$ aralığı $a$'yı içinde içerir, dolayısıyla $k \ge 0$ kuşağından hiçbir aralık onun tümünü içermez. Izgaranın onu içeren bir aralığının uzunluğu en az $2$'dir. $\varepsilon \to 0$ için uzunlukların $\frac{2}{2\varepsilon}$ oranı sınırlı değildir.
:::

::: solution exr:hmx-dyadic-constant
$M_d f$, $[0, 1)$ üzerinde $1$, $k \ge 1$ için $[2^{k-1}, 2^k)$ üzerinde $2^{-k}$ ve $(-\infty, 0)$ üzerinde $0$'dır. Demek ki
$$ \lVert M_d f \rVert_p^p = 1 + \sum_{k=1}^\infty 2^{k-1} 2^{-kp} = 1 + \frac12 \sum_{k=1}^\infty 2^{-k(p-1)} = 1 + \frac{1}{2(2^{p-1} - 1)} . $$
$\lVert f \rVert_p = 1$ olduğundan bu sayı en çok $C^p$'dir. $t = p - 1$ koyun, dolayısıyla $0 < t \le 1$'dir. $2^t - 1$ fonksiyonu dışbükeydir ve $t = 0$ ve $t = 1$'de $t$'ye eşittir, dolayısıyla $2^t - 1 \le t$'dir. Demek ki $C^p \ge 1 + \frac{1}{2t} = \frac{1 + 2t}{2t}$'dir. Bunu $(3t)^{-p}$ ile karşılaştırırız:
$$ (3t)^{1 + t} \cdot \frac{1 + 2t}{2t} = \frac{3^{1+t} (1 + 2t)}{2} \, t^t \ge \frac32 \, t^t \ge \frac32 e^{-1/e} > 1.03 . $$
Burada $t^t = e^{t \log t}$'dir ve $t \log t$'nin en küçük değeri $-\frac1e$'dir. Demek ki $C^p \ge (3t)^{-p}$ ve $C \ge \frac{1}{3(p - 1)}$'dir.
:::

::: solution exr:hmx-rising-sun
$x \in E$ olması, ancak ve ancak $F(y) > F(x)$ olan bir $y > x$ varsa geçerlidir. $F$ fonksiyonu süreklidir. Demek ki $y$, $x$ için işe yarıyorsa $x$'e yakın bütün noktalar için de işe yarar ve $E$ açıktır. Buna göre $E$, ayrık açık aralıkların, yani bileşenlerinin sayılabilir bir birleşimidir. $f \in L^1$ olduğundan $x \to \infty$ için $F(x) \to -\infty$ ve $x \to -\infty$ için $F(x) \to \infty$'dur. $(a, b)$ bir bileşen olsun.

*$b$ sonludur.* $b = \infty$ olduğunu varsayın ve $x \in (a, \infty)$ olsun. $F \to -\infty$ olduğundan $F$ fonksiyonunun $[x, \infty)$ üzerinde, bir $c$ noktasında, bir en büyük değeri vardır. Daha sonraki hiçbir nokta daha yüksekte değildir, dolayısıyla $c \notin E$'dir. Ama $c \ge x > a$'dır; bu bir çelişkidir.

*$a < x < b$ için $F(x) \le F(b)$'dir.* $c$, $[x, b]$'nin, $F$'nin $[x, b]$ üzerinde en büyük olduğu son noktası olsun. $c < b$ olduğunu varsayın. O zaman $c \in E$'dir, dolayısıyla $F(y) > F(c)$ olan bir $y > c$ vardır. Bu $y$, $[x, b]$'de değildir, dolayısıyla $y > b$ ve $F(y) > F(c) \ge F(b)$'dir. O zaman $b \in E$'dir ve bu, bir bileşenin uç noktası için yanlıştır. Demek ki $c = b$'dir.

*$a$ sonludur.* Olmasaydı $(-\infty, b)$ üzerinde $F \le F(b)$ olurdu; bu, $x \to -\infty$ için $F(x) \to \infty$ olmasına aykırıdır.

*Eşitlik.* Süreklilik gereğince $F(a) \le F(b)$'dir. $a \notin E$ ve $b > a$ olduğundan ayrıca $F(b) \le F(a)$'dır. Demek ki $F(a) = F(b)$'dir ve bu, $\int_a^b |f| \, dy = \alpha (b - a)$'dır. Bütün bileşenler üzerinden toplam @eq:hmx-rising-sun eşitliğidir. Onun sağ tarafı en çok $\lVert f \rVert_1$'dir, dolayısıyla $E$'nin ölçüsü sonludur.
:::

::: solution exr:hmx-line-constant
1. Birleşimi aynı olan alt aileler arasından en az aralığı olan birini seçin. Bir $x$ noktasının onun aralıklarının üçünün içinde olduğunu varsayın. Sol uç noktası en küçük olanı ve sağ uç noktası en büyük olanı alın. İkisi de $x$'i içerir, dolayısıyla birleşimleri bir aralıktır ve üçüncüyü içerir. Üçüncü aralığı atıp birleşimi koruyabiliriz. Bu, seçimle çelişir.

2. $E = \{\widetilde{M}_\mu f > \alpha\}$ olsun. $E$, $\int_I |f| \, d\mu > \alpha \mu(I) > 0$ olan sınırlı $I$ açık aralıklarının birleşimidir, dolayısıyla açıktır. $K \subseteq E$ kompakt olsun. Bu aralıklardan sonlu sayıda aralık $K$'yı örter. 1. madde gereğince hiçbir noktanın bunların üçünün içinde olmadığını varsayabiliriz. Demek ki gösterge fonksiyonlarının toplamı en çok $2$'dir ve
$$ \mu(K) \le \sum_I \mu(I) \le \frac1\alpha \sum_I \int_I |f| \, d\mu = \frac1\alpha \int |f| \sum_I 1_I \, d\mu \le \frac2\alpha \lVert f \rVert_{L^1(\mu)} . $$
$E$ açık kümesi, büyüyen bir kompakt kümeler dizisinin birleşimidir. Demek ki aynı sınır $\mu(E)$ için de geçerlidir. İspat doğrunun sıralamasını kullanır ve Kısım 1.5'in örneği, düzlemde buna benzer hiçbir şeyin doğru olmadığını gösterir.
:::

::: solution exr:hmx-plane-measure
Kısım 1.5'in örneğinin, gittikçe daha çok noktalı kopyalarını birbirinden uzağa koyarız. $m \ge 1$ için $c_m = (4m, 0)$ olsun ve $S_m$, merkezi $c_m$ ve yarıçapı $1$ olan çember üzerinde eşit aralıklı $2^m$ noktanın kümesi olsun. $\mu$'nün, bütün $m$'ler için, $c_m$'de ve $S_m$'nin her noktasında $4^{-m}$ kütlesi olsun. O zaman $\mu(\mathbb{R}^2) = \sum_m 4^{-m}(1 + 2^m) < \infty$'dur.

$x \in S_m$ olsun. Örnekteki gibi, çapı $c_m$'den $x$'e giden kapalı diskten biraz daha büyük bir disk $c_m$ ve $x$'teki kütleleri içerir, başka hiçbirini içermez. Öteki çemberler fazla uzaktadır. Demek ki bir $f \ge 0$ fonksiyonu $S_m \cup \{c_m\}$ üzerinde $\widetilde{M}_\mu f \ge \frac12 f(c_m)$'yi sağlar.

*Sabit yoktur.* $f = 1_{\{c_m\}}$ için norm $4^{-m}$'dir. $\alpha < \frac12$ için $\{\widetilde{M}_\mu f > \alpha\}$ kümesinin ölçüsü en az $4^{-m}(1 + 2^m)$'dir. Zayıf bir sınır, her $m$ için $C \ge \alpha (1 + 2^m)$ verir.

*Tek bir fonksiyon.* Her $m$ için $f(c_m) = \frac{4^m}{m^2}$ ve başka yerlerde $f = 0$ olsun. O zaman $\lVert f \rVert_{L^1(\mu)} = \sum_m \frac{1}{m^2} < \infty$'dur. $\alpha = \frac{4^m}{4m^2}$ için $\{\widetilde{M}_\mu f > \alpha\}$ kümesi $S_m \cup \{c_m\}$'yi içerir. Demek ki $\alpha \, \mu\{\widetilde{M}_\mu f > \alpha\} \ge \frac{1 + 2^m}{4m^2}$'dir ve bu, $m$ ile $\infty$'a gider.
:::

::: solution exr:hmx-llogl-converse
1. $Q_1, Q_2, \dots$, $f$'nin $\alpha$ yüksekliğindeki durma küpleri olsun. Birleşimleri $\{M_d f > \alpha\}$'dır. @eq:hmx-stopping-outside gereğince $|f| > \alpha$ olan hemen her nokta bunların birinin içindedir. @eq:hmx-stopping gereğince $|f|$'nin $Q_j$ üzerindeki integrali en çok $2^n \alpha |Q_j|$'dir. Demek ki
$$ \int_{\{|f| > \alpha\}} |f| \, dx \le \sum_j \int_{Q_j} |f| \, dx \le 2^n \alpha \sum_j |Q_j| = 2^n \alpha \, |\{M_d f > \alpha\}| . $$

2. $\alpha \ge 1$ ve $x \notin Q$ olsun. $x$'i içeren ve $Q$ ile kesişen bir dyadik küp $Q$'dan büyüktür, dolayısıyla ölçüsü en az $2^n$'dir. $|f|$'nin onun üzerindeki ortalaması en çok $2^{-n} < \alpha$'dır. Demek ki $\alpha \ge 1$ için $\{M_d f > \alpha\} \subseteq Q$'dur. Tonelli teoremi, 1. madde ve @prop:fub-layer-cake gereğince
$$ \int_Q |f| \log^+ |f| \, dx = \int_1^\infty \frac1\alpha \int_{\{|f| > \alpha\}} |f| \, dx \, d\alpha \le 2^n \int_1^\infty |\{M_d f > \alpha\}| \, d\alpha \le 2^n \int_Q M_d f \, dx . $$
:::

::: solution exr:hmx-melas
*Yukarıdan.* $Mf \le \widetilde{M}f$'dir, dolayısıyla @eq:hmx-uncentred-line gereğince $C \le 2$'dir.

*Aşağıdan.* $N \ge 2$ ve $0 < \varepsilon < \frac18$ olsun. $j = 0, \dots, N - 1$ için $(j - \varepsilon, j + \varepsilon)$ aralıkları üzerinde $f = \frac{1}{2\varepsilon}$, başka yerlerde $f = 0$ olsun. Her bloğun integrali $1$'dir, dolayısıyla $\lVert f \rVert_1 = N$'dir.

$x \in [0, N - 1]$ olsun ve $s \le \frac12$, $x$'in en yakın tam sayıya uzaklığı olsun. Merkezi $x$ ve yarıçapı $s + \varepsilon$ olan aralık en az bir blok içerir. Yarıçapı $1 - s + \varepsilon$ olan aralık, $x$'in yanındaki iki bloğu içerir. $x$ bir tam sayıysa bu aralık yine en az iki blok içerir. Demek ki
$$ Mf(x) \ge \max\Big( \frac{1}{2(s + \varepsilon)} , \; \frac{1}{1 - s + \varepsilon} \Big) . $$
Birinci sayı $s$ ile düşer, ikincisi büyür. $s = \frac{1 - \varepsilon}{3}$ için, $\alpha_\varepsilon = \frac{3}{2(1 + 2\varepsilon)}$ değeriyle, eşittirler. Demek ki $[0, N - 1]$ üzerinde $Mf \ge \alpha_\varepsilon$'dur. $0 < s < \frac{1 - \varepsilon}{3}$ için birinci sınır $x = -s$'de ve $x = N - 1 + s$'de de geçerlidir ve orada $\alpha_\varepsilon$'un üstündedir. Demek ki her $\alpha < \alpha_\varepsilon$ için $\{Mf > \alpha\}$ kümesinin uzunluğu en az $N - 1 + \frac23 (1 - \varepsilon)$'dur ve
$$ C \ge \frac{\alpha}{N} \Big( N - \frac13 - \frac{2\varepsilon}{3} \Big) . $$
$\alpha \to \alpha_\varepsilon$, sonra $\varepsilon \to 0$ olsun. Bu, her $N$ için $C \ge \frac32 \big( 1 - \frac{1}{3N} \big) = \frac32 - \frac{1}{2N}$ verir, dolayısıyla $C \ge \frac32$'dir.

*Kaynaktan aldığımız.* Melas, $C$'nin $12 C^2 - 22 C + 5 = 0$'ın büyük kökü, yani $\frac{11 + \sqrt{61}}{12}$ olduğunu ispatladı [@melas2003]. Onun yukarıdan sınır için ispatı uzundur ve onu vermiyoruz.
:::

::: solution exr:hmx-dimension
$p = \infty$ için $1$ sabiti işe yarar. $p < \infty$ olsun. $f \ge 0$'ın bir Borel fonksiyonu olduğunu varsayabiliriz. $\frac{m}{m-1} < p$ olan bir $m \ge 3$ tam sayısını sabit tutalım. $m$ sayısı yalnızca $p$'ye bağlıdır. $n < m$ için N6'nın sınırları sonlu sayıda sabit verir ve en büyüğünü alırız. $n \ge m$ olsun.

*Düzlemlerin bir ortalaması olarak yuvar.* $\sigma_k$, $\mathbb{R}^k$'deki birim kürenin yüzey ölçüsü ve $|\sigma_k|$ onun toplam kütlesi olsun. $O(n)$ ortogonal grubu kompakttır, dolayısıyla toplam kütlesi $1$ olan bir $d\rho$ Haar ölçüsü vardır (@thm:rmk-haar); bu önce bir sol Haar ölçüsüdür. Aynı zamanda bir sağ Haar ölçüsüdür: onu sağdan kaydırmak, kütlesi $1$ olan bir sol Haar ölçüsü verir ve bu aynı ölçüdür. $\mathbb{R}^m$'yi $\mathbb{R}^n$'ye $(y, 0)$ noktalarının kümesi olarak gömeriz. $|y| = s$ olan $y \in \mathbb{R}^n$ için $\int f(x - \rho y) \, d\rho$ integrali yalnızca $s$'ye bağlıdır. Çünkü $|y'| = s$ ise bir $\rho_0 \in O(n)$ için $y' = \rho_0 y$'dir ve ölçü değişmezdir. Şimdi $\mathbb{R}^n$'de $s$ yarıçaplı kürenin bütün $y$ noktaları üzerinden de integralleriz ve iki integralin yerlerini değiştiririz. $\sigma_n$ ölçüsü dönmeler altında değişmezdir (@thm:cvar-polar). Demek ki sayı, $f$'nin $\mathbb{R}^n$'de merkezi $x$ ve yarıçapı $s$ olan küre üzerindeki $A_s f(x)$ ortalamasıdır. $\mathbb{R}^m$'de ve $\mathbb{R}^n$'de kutupsal koordinatlarla
$$ \int_{O(n)} \int_{\{|y| < r\}} f(x - \rho y) \, |y|^{n-m} \, dy \, d\rho = |\sigma_m| \int_0^r A_s f(x) \, s^{n-1} \, ds = \frac{|\sigma_m|}{|\sigma_n|} \int_{B_r(x)} f \, dz . $$
Burada $y$, $\mathbb{R}^m$'yi dolaşır. $|y|^{n-m}$ ağırlığı, $\mathbb{R}^n$'nin hacminin $\mathbb{R}^m$'ninkine göre fazlasıdır. $f = 1$ için aynı özdeşliğe bölün. Demek ki $f$'nin $B_r(x)$ üzerindeki ortalaması $\int_{O(n)} T_\rho^r f(x) \, d\rho$'dur; burada $T_\rho^r f(x)$, $f(x - \rho y)$'nin $\mathbb{R}^m$'de $|y| < r$ üzerinde $|y|^{n-m}$ ağırlığıyla ortalamasıdır.

*Tek bir düzlem.* $T_\rho f = \sup_{r > 0} T_\rho^r f$ olsun. İntegraller $r$'ye göre soldan süreklidir, dolayısıyla rasyonel $r$'ler yeter ve $T_\rho f(x)$, $(\rho, x)$'in bir Borel fonksiyonudur. $\mathbb{R}^m$'nin kutupsal koordinatlarında $T_\rho^r f(x)$, $f(x - \rho y)$'nin $\mathbb{R}^m$'nin $|y| = s$ küreleri üzerindeki ortalamalarının $s < r$ üzerinden bir ortalamasıdır. Demek ki en çok bu ortalamaların $s$ üzerinden supremumudur. $v \in \mathbb{R}^m$ ve $w \in \mathbb{R}^{n-m}$ ile $x = \rho(v, w)$ yazın. O zaman $f(x - \rho y) = (f \circ \rho)(v - y, w)$'dir. Sabit tutulan $w$ için bu supremum, $v \mapsto (f \circ \rho)(v, w)$'nin $\mathbb{R}^m$ üzerindeki küresel maksimal fonksiyonudur. $C$, $m$ ve $p$ için Stein teoreminin sabiti olsun. $p$'inci kuvvetleri $v$ üzerinden, sonra $w$ üzerinden integralleyin. Dönmeler Lebesgue ölçüsünü korur (@prop:cvar-rotation), dolayısıyla her $\rho$ için $\lVert T_\rho f \rVert_p \le C \lVert f \rVert_p$'dir.

*Bütün düzlemler.* $Mf \le \int_{O(n)} T_\rho f \, d\rho$'dur. Kütlesi $1$ olan $d\rho$ ölçüsü için Hölder eşitsizliği gereğince $(Mf)^p \le \int_{O(n)} (T_\rho f)^p \, d\rho$'dur. $x$ üzerinden integralleyin ve Tonelli teoremini kullanın. Bu, $\lVert Mf \rVert_p \le C \lVert f \rVert_p$ verir ve $C$ yalnızca $m$ ve $p$'ye, dolayısıyla yalnızca $p$'ye bağlıdır.

*Kaynaktan aldığımız.* Küresel maksimal teorem Stein'ındır [@stein1976] ve Bölüm 10 onu ispatlar. Boyutu sabit olan bir düzlemi döndürme fikri [@stein1982] kaynağındandır.
:::

::: solution exr:hmx-compute
$[-R, R]$'nin dışında $f = 0$ olsun. Her $x$ için merkezi $x$ ve yarıçapı $|x| + R$ olan aralık $(-R, R)$'yi içerir, dolayısıyla $Mf(x) \ge \frac{\lVert f \rVert_1}{2(|x| + R)}$'dir. Bu, $|x| < \frac{\lVert f \rVert_1}{2\alpha} - R$ için $\alpha$'nın üstündedir. Demek ki küçük $\alpha$ için $\alpha \, |\{Mf > \alpha\}| \ge \lVert f \rVert_1 - 2R\alpha$'dır ve $\alpha \to 0$, $c(f) \ge 1$ verir. Merkezsiz durumda, $|x| > R$ için uzunluğu $|x| + R$'ye yakın bir aralık, $|x| \le R$ için uzunluğu $2R$'ye yakın bir aralık yeter. Demek ki küçük $\alpha$ için kümenin uzunluğu en az $\frac{2 \lVert f \rVert_1}{\alpha} - 2R$'dir ve $\tilde{c}(f) \ge 2$'dir. @eq:hmx-uncentred-line gereğince bu sayı $2$'dir.

Paketin `WeakCentered` fonksiyonu $c(f)$'yi, $Mf$'nin ince bir ızgara üzerindeki değerlerinden hesaplar. $[0, 1]$'de düzgün dağılmış $16$ sayılı $200$ rastgele tablo için en büyük değer $1.00$'dır; uzunluğu $64$ olan ve yaklaşık sekiz hücreden biri $0$ olmayan $200$ tablo için $1.19$'dur. Demek ki rastgele tablolar en iyi sabite yaklaşmaz. $m$ eşit hücreli tablolar daha iyidir:

| $m$ | 2 | 5 | 10 | 20 | 40 |
| --- | --- | --- | --- | --- | --- |
| hesaplanan $c(f)$ | 1.24 | 1.39 | 1.44 | 1.46 | 1.47 |
| $\frac32 - \frac{1}{2m}$ | 1.25 | 1.40 | 1.45 | 1.475 | 1.4875 |

İkinci satır, nokta kütleler için @exr:hmx-melas alıştırmasındaki sınırdır. Hücrelerin genişliği aralarındaki uzaklığın $\frac{1}{100}$'idir, dolayısıyla onun biraz altında kalırlar. $\frac32$'ye yaklaşırlar, Melas'ın $1.5675$ sabitine yaklaşmazlar.
:::

::: solution exr:hmx-lean
Lean, $2^{-i}$'yi tam sayı üslü bir kuvvet olarak yazar. Önce $i \le j$'yi ele alırız. O zaman bir $m$ doğal sayısıyla $j = i + m$'dir ve $i$'inci kuşağın uç noktaları, $j$'inci kuşağın ölçeğinde $2^m$'nin katlarıdır. $k 2^m \le l$ ve $l + 1 \le (k + 1) 2^m$ ise küçük aralık büyüğünün içindedir. Değilse ortak bir nokta $k 2^m < l + 1$ ve $l < (k + 1) 2^m$ verirdi ve tam sayılar için bunlar, geçerli olmayan iki eşitsizliktir.

```lean
import Mathlib.Algebra.Order.Archimedean.Real.Basic
import Mathlib.Algebra.Order.Field.Power
import Mathlib.Data.Int.Lemmas
import Mathlib.Order.Interval.Set.Basic
import Mathlib.Tactic

/-- The dyadic interval `[k 2^(-i), (k + 1) 2^(-i))` of generation `i`. -/
noncomputable def dy (i k : ℤ) : Set ℝ := Set.Ico (k * (2 : ℝ) ^ (-i)) ((k + 1) * (2 : ℝ) ^ (-i))

theorem dy_nested {i j : ℤ} (hij : i ≤ j) (k l : ℤ) :
    dy j l ⊆ dy i k ∨ Disjoint (dy j l) (dy i k) := by
  obtain ⟨m, rfl⟩ := Int.le.dest hij
  have hp : (0 : ℝ) < 2 ^ (-(i + m) : ℤ) := by positivity
  have h2 : (2 : ℝ) ^ (-i) = 2 ^ m * 2 ^ (-(i + m) : ℤ) := by
    rw [← zpow_natCast, ← zpow_add₀ two_ne_zero]; congr 1; ring
  by_cases h : k * 2 ^ m ≤ l ∧ l + 1 ≤ (k + 1) * 2 ^ m
  · left
    have h1 : (k : ℝ) * 2 ^ m ≤ l := by exact_mod_cast h.1
    have h3 : (l : ℝ) + 1 ≤ (k + 1) * 2 ^ m := by exact_mod_cast h.2
    apply Set.Ico_subset_Ico <;> rw [h2, ← mul_assoc] <;> gcongr
  · right
    rw [Set.disjoint_left]
    rintro x ⟨hx1, hx2⟩ ⟨hy1, hy2⟩
    rw [h2, ← mul_assoc] at hy1 hy2
    have h1 : (k : ℝ) * 2 ^ m < l + 1 := lt_of_mul_lt_mul_right (hy1.trans_lt hx2) hp.le
    have h3 : (l : ℝ) < (k + 1) * 2 ^ m := lt_of_mul_lt_mul_right (hx1.trans_lt hy2) hp.le
    exact h ⟨Int.lt_add_one_iff.mp (by exact_mod_cast h1), by exact_mod_cast h3⟩

theorem dy_nested_or_disjoint (i j k l : ℤ) :
    dy i k ⊆ dy j l ∨ dy j l ⊆ dy i k ∨ Disjoint (dy i k) (dy j l) := by
  rcases le_total i j with h | h
  · exact Or.inr ((dy_nested h k l).imp_right fun d => d.symm)
  · exact (dy_nested h l k).imp_right Or.inr
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
