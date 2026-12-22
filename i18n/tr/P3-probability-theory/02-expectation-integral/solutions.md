---
title: Çözümler
source: content/P3-probability-theory/02-expectation-integral/solutions.md
source_hash: "1c689da1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pexp-two-ways
1. $\Omega$ üzerinde: $\int_0^1 \omega^2 \, d\omega = \frac13$. $V$'nin dağılımına göre: $\int_0^1 v \cdot \frac{1}{2\sqrt{v}} \, dv = \int_0^1 \frac{\sqrt{v}}{2} \, dv = \frac13$.
2. Basit fonksiyonlardan ölçülebilir bir $g \ge 0$ fonksiyonuna geçmek için, $\mathbb{E}[g_k(X)]$ ve $\int g_k \, d\mu_X$ ifadelerinde limite geçmeye yarayan monoton yakınsaklık teoremi gerekir. Basit fonksiyonlar negatif olmayan seçilir, çünkü ancak böyle $g$'ye doğru artabilir ve teorem uygulanabilir. İşaretli fonksiyonlarda $\infty - \infty$ biçiminde bir ortalama ortaya çıkabilir.
3. Hayır. $\mathbb{E}[X^2] = \int \frac{x^2 \, dx}{\pi (1 + x^2)} = \infty$, çünkü integrand $\frac1\pi$'ye yakınsar.
:::

::: answer chk:pexp-inequalities
1. $\mathbb{P}(X \ge 3) = e^{-3} \approx 0.0498$ ve Markov $\frac13$ verir. Chebyshev, $\mathbb{P}(|X - 1| \ge 2) \le \frac{1}{4}$ verir. $X \ge 0$ olduğundan kesin değer $\mathbb{P}(X \ge 3) \approx 0.0498$'dir.
2. @prop:pexp-lyapunov önermesinde $p = 1$ ve $q = 2$ alın.
3. $\mathbb{P}(X > 0) + \mathbb{P}(X > 1) + \mathbb{P}(X > 2) = 1 + \frac23 + \frac13 = 2$ ve bu $\mathbb{E}[X]$'tir.
:::

::: answer chk:pexp-limits
1. Hemen hemen kesin olarak $X_n \to 0$ olur ve $\mathbb{E}[X_n] = n \to \infty$. Bütün $X_n$'lerin üstünde integrallenebilir bir değişken olmadığından baskın yakınsaklık geçerli değildir. Fatou lemması geçerlidir ve $0 \le \infty$ der.
2. $\mathbb{E}[N] \cdot \frac12 = 4 \cdot \frac12 = 2$.
3. $n > K$ için $X_n \mathbf{1}\{X_n > K\} = X_n$ olur, bu yüzden kuyruk ortalaması $1$'dir. $n \le K$ için $X_n \le K$ olur, bu yüzden kuyruk ortalaması $0$'dır.
:::

::: answer chk:pexp-ui
1. Evet. $\mathbb{E}[X_n^2] = (\log n)^2 / n$ sınırlıdır (en büyük değeri $n = 7$ civarında, yaklaşık $0.54$'tür), bu yüzden @prop:pexp-bounded-lp-ui önermesinin madde 3'ü $p = 2$ ile uygulanır.
2. $\mathbb{E}[X_n^2] = \sigma_n^2 \le 4$, bu yüzden @prop:pexp-bounded-lp-ui önermesinin madde 3'ü $p = 2$ ile uygulanır.
3. $\mathbb{E}[|X| \mathbf{1}_A] \le 3 \, \mathbb{P}(A)$, bu yüzden $\delta = \varepsilon / 3$ işe yarar.
:::

::: answer chk:pexp-vitali
1. $\bar X_n$ olasılıkta $\frac12$'ye yakınsar, dolayısıyla $\bar X_n^2$ olasılıkta $\frac14$'e yakınsar. Değişkenler $[0, 1]$ içinde kaldığından düzgün integrallenebilirdir ve $\mathbb{E}[\bar X_n^2] \to \frac14$. Gerçekten $\mathbb{E}[\bar X_n^2] = \frac14 + \frac{1}{4n}$.
2. @thm:pexp-vitali gereğince $\mathbb{E}|X_n - 0| \to 0$ ve $\mathbb{E}[X_n] = \mathbb{E}|X_n|$.
3. Toplam varyasyon uzaklığı $\frac12 \cdot \frac{2}{n + 1} = \frac{1}{n + 1} = \frac{1}{10}$'dur.
:::

::: answer chk:pexp-modes
1. $n > 1/U$ olur olmaz $X_n = 0$ olur, bu yüzden $X_n$ hemen hemen kesin olarak, dolayısıyla olasılıkta ve dağılımda $0$'a yakınsar. $\mathbb{E}|X_n| = 1/\sqrt{n} \to 0$, bu yüzden $L^1$'de yakınsar. $\mathbb{E}[X_n^2] = 1$, bu yüzden $L^2$'de yakınsamaz.
2. $\omega = 0$ noktasında her $k$ için $X_{2^k}(0) = 1$, bu yüzden bu alt dizi orada yakınsamaz. $n_k = 2^{k + 1} - 1$ alt dizisi $[1 - 2^{-k}, 1)$ aralığının gösterge fonksiyonudur ve her $\omega \in [0, 1)$ noktasında $0$'a yakınsar.
3. $\min(X_n, 1) = \mathbf{1}\{U < 1/n\}$, bu yüzden $d(X_n, 0) = 1/n$.
:::

::: answer chk:pexp-change-measure
1. $\mathbb{Q}(\{6\}) = \frac16 \cdot \frac{6}{3.5} = \frac27$ ve $\mathbb{E}_\mathbb{Q}[X] = \sum_k k \cdot \frac{k}{21} = \frac{91}{21} = \frac{13}{3}$.
2. $\mathbb{Q}$ altındaki dağılımın yoğunluğu $e^{\theta x - \theta^2/2} \cdot \frac{e^{-x^2/2}}{\sqrt{2\pi}} = \frac{e^{-(x - \theta)^2/2}}{\sqrt{2\pi}}$'dir. Bu, ortalaması $\theta$ ve varyansı $1$ olan normal dağılımdır.
3. $\mathbb{Q}(\Omega) = \mathbb{E}[Z]$ ve bir olasılık ölçüsü $\Omega$'ya $1$ değerini vermelidir.
:::

## Alıştırmalar

::: solution exr:pexp-two-ways-exp
$\Omega$ üzerinde: $e^{X/2} = (1 - \omega)^{-1/2}$ ve $\int_0^1 (1 - \omega)^{-1/2} \, d\omega = 2$. Dağılıma göre: $\int_0^\infty e^{x/2} e^{-x} \, dx = 2$. Genel olarak $\mathbb{E}[e^{\theta X}] = \int_0^\infty e^{-(1 - \theta) x} \, dx$ olur. Bu, $\theta < 1$ için $\frac{1}{1 - \theta}$, $\theta \ge 1$ için sonsuzdur.
:::

::: solution exr:pexp-markov-poisson
Markov: $\mathbb{P}(X \ge 6) \le \frac{2}{6} = \frac13$. Chebyshev: $\mathbb{P}(X \ge 6) \le \mathbb{P}(|X - 2| \ge 4) \le \frac{2}{16} = 0.125$. Chernoff: $\mathbb{E}[e^{\theta X}] = e^{2(e^\theta - 1)}$ ve $-6\theta + 2(e^\theta - 1)$ ifadesi $e^\theta = 3$ iken en küçüktür, bu da $e^{4} / 3^6 \approx 0.0749$ verir. Kesin değer $1 - e^{-2} \sum_{k=0}^{5} 2^k / k! \approx 0.0166$'dır. Her sınır bir öncekinden daha fazla bilgi kullanır ve her biri daha iyidir.
:::

::: solution exr:pexp-geometric-tail
$q = 1 - p$ alalım: $\mathbb{E}[N] = \sum_{k \ge 0} q^k = \frac1p$ ve $\mathbb{E}[N^2] = \sum_{k \ge 0} (2k + 1) q^k = \frac{2q}{p^2} + \frac1p = \frac{2 - p}{p^2}$. Böylece $\operatorname{Var}(N) = \frac{2 - p}{p^2} - \frac{1}{p^2} = \frac{1 - p}{p^2}$. Formül için $\mathbb{E}[N^2] = \int_0^\infty 2t \, \mathbb{P}(N > t) \, dt$ ifadesinde $p = 2$ alın. $N$ tam sayı değerli olduğundan $[k, k + 1)$ üzerinde $\mathbb{P}(N > t)$, $\mathbb{P}(N > k)$'ya eşittir ve $\int_k^{k+1} 2t \, dt = 2k + 1$.
:::

::: solution exr:pexp-l2-l1
1. Lyapunov eşitsizliği gereğince $\mathbb{E}|X_n - X| \le (\mathbb{E}|X_n - X|^2)^{1/2} \to 0$ ve $|\mathbb{E}[X_n] - \mathbb{E}[X]| \le \mathbb{E}|X_n - X|$.
2. $\|Y\|_2 = (\mathbb{E}[Y^2])^{1/2}$ yazın. Üçgen eşitsizliği $\big|\|X_n\|_2 - \|X\|_2\big| \le \|X_n - X\|_2 \to 0$ verir, bu yüzden $\mathbb{E}[X_n^2] \to \mathbb{E}[X^2]$. Madde 1 ile birlikte $\operatorname{Var}(X_n) = \mathbb{E}[X_n^2] - \mathbb{E}[X_n]^2 \to \operatorname{Var}(X)$.
3. $X_n = \sqrt{n} \, \mathbf{1}\{U < 1/n\}$ için $\mathbb{E}|X_n| = 1/\sqrt{n} \to 0$ ve $\mathbb{E}[X_n^2] = 1$.
:::

::: solution exr:pexp-ui-sums
1. @prop:pexp-ui-forms kullanın. $\mathbb{E}|X_i + Y_i| \le \mathbb{E}|X_i| + \mathbb{E}|Y_i|$ sınırlıdır. $\varepsilon$ verilsin. Her iki aile için $\varepsilon/2$ ile işe yarayan $\delta$ alın. O zaman $\mathbb{P}(A) < \delta$ iken $\mathbb{E}[|X_i + Y_i| \mathbf{1}_A] < \varepsilon$ olur.
2. $\mathbb{E}|\bar X_n| \le \mathbb{E}|X_1|$. Her $K$ ve her $i$ için $\mathbb{E}[|X_i| \mathbf{1}_A] \le K \, \mathbb{P}(A) + \mathbb{E}[|X_i| \mathbf{1}\{|X_i| > K\}]$ ve son terim yalnızca dağılıma bağlıdır, bu yüzden $t(K) = \mathbb{E}[|X_1| \mathbf{1}\{|X_1| > K\}]$'ya eşittir. Dolayısıyla $\mathbb{E}[|\bar X_n| \mathbf{1}_A] \le \frac1n \sum_i \mathbb{E}[|X_i| \mathbf{1}_A] \le K \, \mathbb{P}(A) + t(K)$. $t(K) < \varepsilon/2$ olacak şekilde $K$ seçin ve $\delta = \varepsilon/(2K)$ alın.
3. Madde 2 ve @thm:pexp-vitali gereğince; limit, $\mathbb{E}[X_1]$ sabitidir.
:::

::: solution exr:pexp-typewriter
1. $2^k \le n < 2^{k + 1}$ için $|X_n|^p = X_n$, uzunluğu $2^{-k}$ olan bir aralığın gösterge fonksiyonudur, bu yüzden $\mathbb{E}|X_n|^p = 2^{-k} \to 0$.
2. Her blok $[0, 1)$ aralığını örter, bu yüzden her nokta her bloktaki tek bir aralıkta yer alır ve $\sup_n X_n = 1$. Baskın yakınsaklık teoremi hemen hemen kesin yakınsamayı varsayar ve ortalamaların yakınsadığı sonucunu verir. Hemen hemen kesin yakınsamayı hiçbir zaman ispatlamaz.
3. $n_k = 2^{k + 1} - 1 = 2^k + (2^k - 1)$, $[1 - 2^{-k}, 1)$ aralığının gösterge fonksiyonudur. $\omega < 1$ için $2^{-k} < 1 - \omega$ olur olmaz bu aralık $\omega$'yı içermez.
:::

::: solution exr:pexp-scheffe-normal
1. $f_\mu(x) / f_0(x) = e^{\mu x - \mu^2/2}$ ve bu ifade ancak ve ancak $x > \mu/2$ ise $1$'den büyüktür.
2. @prop:pexp-scheffe ispatına göre $\int |f_\mu - f_0| = 2 \int (f_\mu - f_0)^+ = 2\big(P_\mu(X > \frac\mu2) - P_0(X > \frac\mu2)\big) = 2\big(\Phi(\frac\mu2) - (1 - \Phi(\frac\mu2))\big)$ ve bu $2(2\Phi(\mu/2) - 1)$'dir. En büyük fark $A = (\mu/2, \infty)$ kümesindedir.
3. $n = 1$ için $\Phi(0.5) \approx 0.691462$ değeri $0.765850$ verir. $n = 16$ için $\Phi(1/32) \approx 0.512465$ değeri $0.049860$ verir.
:::

::: solution exr:pexp-wald-stopping
1. Ancak ve ancak $X_1 + \cdots + X_n \le 1$ ise $N > n$ olur ve bunun olasılığı, $\{x_i \ge 0, \sum x_i \le 1\}$ simpleksinin hacmi olan $1/n!$'dir. Kuyruk formülüne göre $\mathbb{E}[N] = \sum_{n \ge 0} 1/n! = e$.
2. $\{N \ge i\} = \{X_1 + \cdots + X_{i - 1} \le 1\}$ yalnızca $X_1, \ldots, X_{i-1}$'e bağlıdır, bu yüzden $X_i$'den bağımsızdır. O zaman $\mathbb{E}[X_1 + \cdots + X_N] = \frac12 e \approx 1.359$.
3. $S_n = X_1 + \cdots + X_n$ olsun. $\{N = n + 1\}$ üzerinde $S_{N-1} = S_n$ olur ve $N = n + 1$ olması $S_n \le 1 < S_n + X_{n+1}$ demektir. Bunun $S_n \le 1$ verildiğinde olasılığı $S_n$'dir. Böylece $\mathbb{E}[S_{N - 1}] = \sum_{n \ge 1} \mathbb{E}[S_n^2 \mathbf{1}\{S_n \le 1\}] = \sum_{n \ge 1} \int_0^1 \frac{s^{n+1}}{(n-1)!} \, ds = \sum_{m \ge 0} \frac{1}{(m + 3) \, m!}$. Bu, $\int_0^1 x^2 e^x \, dx = e - 2$'dir. Dolayısıyla $\mathbb{E}[X_N] = \frac{e}{2} - (e - 2) = 2 - \frac{e}{2} \approx 0.641$. Son terim düzgün dağılmaz: $1$ düzeyini aşan terim büyük olma eğilimindedir.
:::

::: solution exr:pexp-tilt-laws
1. $M(\theta) = e^{\sigma^2 \theta^2/2}$ ve $e^{\theta x} e^{-x^2/(2\sigma^2)} \propto e^{-(x - \sigma^2 \theta)^2/(2\sigma^2)}$: ortalaması $\sigma^2 \theta$ ve varyansı $\sigma^2$ olan normal dağılım. $M'/M = \sigma^2 \theta$.
2. $M(\theta) = \frac{\lambda}{\lambda - \theta}$ ve eğilmiş yoğunluk $(\lambda - \theta) e^{-(\lambda - \theta) x}$'tir: hızı $\lambda - \theta$ ve ortalaması $\frac{1}{\lambda - \theta} = M'/M$ olan üstel dağılım.
3. $M(\theta) = e^{\lambda(e^\theta - 1)}$ ve eğilmiş ağırlıklar $(\lambda e^\theta)^k / k!$ ile orantılıdır: ortalaması $\lambda e^\theta = M'/M$ olan Poisson dağılımı.
:::

::: solution exr:pexp-vitali-converse
$\mathbb{E}|X_n| \le \mathbb{E}|X| + \mathbb{E}|X_n - X|$ sınırlıdır. $\varepsilon > 0$ sabitleyin ve $n > n_0$ için $\mathbb{E}|X_n - X| < \varepsilon$ olacak şekilde $n_0$ seçin. Sonlu $X_1, \ldots, X_{n_0}, X$ ailesi düzgün integrallenebilirdir, bu yüzden @prop:pexp-ui-forms gereğince $\mathbb{P}(A) < \delta$ iken ailedeki her $Y$ için $\mathbb{E}[|Y| \mathbf{1}_A] < \varepsilon$ olacak şekilde bir $\delta$ vardır. $n > n_0$ için $\mathbb{E}[|X_n| \mathbf{1}_A] \le \mathbb{E}[|X| \mathbf{1}_A] + \mathbb{E}|X_n - X| < 2\varepsilon$. Böylece @prop:pexp-ui-forms önermesinin iki maddesi de geçerlidir.
:::

::: solution exr:pexp-vallee-poussin-converse
1. Her $j$ için düzgün integrallenebilirlik, $\sup_i \mathbb{E}[|X_i| \mathbf{1}\{|X_i| > K\}] \le 2^{-j}$ olacak şekilde bir $K$ verir ve o zaman $\sup_i \mathbb{E}[(|X_i| - K)^+] \le 2^{-j}$ olur. $K_j > K_{j-1}$ ve $K_j \ge j$ olacak şekilde böyle $K_j$ seçin.
2. Her $(x - K_j)^+$ dışbükey ve azalmayandır. Sabit bir $x$ için yalnızca $K_j < x$ olan sonlu sayıda $j$ katkı yapar, bu yüzden $G$ sonlu, dışbükey ve azalmayandır. $x \ge 2K_j$ için ilk $j$ terimin her biri en az $x/2$'dir, bu yüzden $G(x) \ge jx/2$ ve $G(x)/x \ge j/2$.
3. Seriler için monoton yakınsaklığa göre $\mathbb{E}[G(|X_i|)] = \sum_j \mathbb{E}[(|X_i| - K_j)^+] \le \sum_j 2^{-j} = 1$.
:::

::: solution exr:pexp-density-machine
$g = \mathbf{1}_B$ için: varsayım gereğince $\mathbb{E}[\mathbf{1}_B(X)] = \mu_X(B) = \int \mathbf{1}_B f \, dx$. Basit $g \ge 0$ için: iki tarafın da doğrusallığı. Ölçülebilir $g \ge 0$ için: basit $0 \le g_k \uparrow g$ alın (N6, @thm:mfn-simple-approx), o zaman $g_k(X) \uparrow g(X)$ ve $g_k f \uparrow g f$ olur ve iki tarafa da monoton yakınsaklık (N6, @thm:mct-monotone) uygulanır. $\int |g| f \, dx < \infty$ için: $g \ge 0$ durumu $|g|$'ye uygulanınca $g(X)$'in integrallenebilir olduğunu gösterir ve $g^+$ ile $g^-$ kısımları formülü verir. $g(x) = x$ ile bu, $\mathbb{E}[X] = \int x f(x) \, dx$ olur. $g(x) = (x - m)^2$ ile $\operatorname{Var}(X) = \int (x - m)^2 f(x) \, dx$ olur. Bunlar P1'deki formüllerdir.
:::

::: solution exr:pexp-metric-probability
1. Sabit $X = 1$ için: $d(2X, 0) = \min(2, 1) = 1$ ama $2 \, d(X, 0) = 2$.
2. $m \ge n_k$ için $d(X_m, X_{n_k}) < 4^{-k}$ olacak şekilde $n_k$ seçin. @prop:pexp-metric-probability ispatındaki sol eşitsizlikle ve $\varepsilon = 2^{-k}$ için $\mathbb{P}(|X_{n_{k+1}} - X_{n_k}| > 2^{-k}) < 2^{-k}$ olur. Borel ve Cantelli lemmasına göre hemen hemen kesin olarak yeterince büyük her $k$ için $|X_{n_{k+1}} - X_{n_k}| \le 2^{-k}$ olur, bu yüzden $\sum_k |X_{n_{k+1}} - X_{n_k}| < \infty$ ve $X_{n_k}$ hemen hemen kesin olarak bir $X$ limitine yakınsar. O zaman baskın yakınsaklıkla $d(X_{n_k}, X) \to 0$ olur ve $d(X_m, X) \le d(X_m, X_{n_k}) + d(X_{n_k}, X)$ büyük $m$ için küçüktür.
3. $\rho$'nun var olduğunu varsayın. Daktilo dizisi $X_n$ olasılıkta $0$'a yakınsar, bu yüzden @prop:pexp-subsequence önermesinin madde 2'si gereğince her alt dizinin, hemen hemen kesin olarak, yani $\rho$ anlamında $0$'a yakınsayan bir alt dizisi vardır. Bir metrik uzayda bu, $\rho(X_n, 0) \to 0$ demektir. Aksi hâlde bir alt dizi $0$'dan hep $\ge \eta > 0$ uzaklıkta kalır ve hiçbir alt dizisi $0$'a yakınsayamaz. O zaman daktilo dizisi hemen hemen kesin yakınsardı, ama yakınsamaz.
:::

::: solution exr:pexp-escape-ui
$x \ge 0$ için $(x - K)^+ \le x \mathbf{1}\{x > K\} \le 2 (x - K/2)^+$ olduğundan, @prop:pexp-escape önermesindeki kaçış ancak ve ancak $\lim_K \limsup_n \mathbb{E}[X_n \mathbf{1}\{X_n > K\}] = 0$ ise $0$'dır. $\mathbb{E}[X_n] \to \mathbb{E}[X]$ olsun. O zaman $n \ge n_0$ için $\mathbb{E}[X_n] < \infty$. $\varepsilon$ verilsin. $n \ge n_1$ için $\mathbb{E}[X_n \mathbf{1}\{X_n > K\}] < \varepsilon$ olacak şekilde $K$ ve $n_1$ seçin. $n_0 \le n < n_1$ olan sonlu sayıdaki integrallenebilir $X_n$'in kuyruk ortalamaları, daha büyük bir $K'$ için $\varepsilon$'un altındadır. Böylece $(X_n)_{n \ge n_0}$ düzgün integrallenebilirdir. Karşıt yön aynı eşitsizlikten ve @prop:pexp-escape önermesinden çıkar. $n_0$ indisine ihtiyaç vardır, çünkü sonlu sayıda $X_n$ limiti etkilemeden $\infty$ ortalamasına sahip olabilir ve düzgün integrallenebilir bir aile integrallenebilirdir. Her $X_n$ integrallenebilir ise $n_0 = 1$ işe yarar.
:::

::: solution exr:pexp-vallee-poussin-1915
De la Vallée Poussin, $\int_A |f_n|$ integrallerinin küçük ölçülü $A$ kümelerinde düzgün biçimde küçük olmasını istedi. Bu, @prop:pexp-ui-forms önermesinin madde 2'sindeki düzgün mutlak sürekliliktir. Sonlu ölçülü bir kümede bunun, $G(x)/x \to \infty$ olan bir $\sup_n \int G(|f_n|) < \infty$ sınırına denk olduğunu gösterdi. Bu, @thm:pexp-vallee-poussin teoremidir. $x \log^+ x$ ile sınır için: $G(x) = x \log^+ x$ fonksiyonu $\ge 0$'dır ve $G(x)/x = \log^+ x \to \infty$, bu yüzden teoremin, koşulun yeterli olduğunu söyleyen yönü uygulanır; bu yönün ispatı dışbükeyliği kullanmadı. Düzgün integrallenebilir olup sınırı sağlamayan bir aile, $[e, \infty)$ üzerinde $c / (x^2 \log^2 x)$ yoğunluklu tek bir $X \ge e$ değişkenidir. $\int_e^\infty \frac{dx}{x \log^2 x} < \infty$ olduğundan integrallenebilirdir ve $\mathbb{E}[X \log X] = c\int_e^\infty \frac{dx}{x \log x} = \infty$.
:::

::: solution exr:pexp-scheffe-1947
Scheffé teoremi şunu söyler: $f_n$ olasılık yoğunlukları hemen hemen her yerde bir $f$ olasılık yoğunluğuna yakınsıyorsa $\int |f_n - f| \to 0$ olur ve böylece bütün $A$ Borel kümeleri üzerinde düzgün olarak $P_n(A) \to P(A)$ olur.

1. Her $x$ için $|F_n(x) - F(x)| = |P_n((-\infty, x]) - P((-\infty, x])| \le \frac12 \int |f_n - f| \to 0$.
2. $x \in [0, 1]$ için $F_n(x) = x + \frac{1 - \cos(2\pi n x)}{2\pi n} \to x$, bu yüzden $P_n$ dağılımda düzgün dağılıma yakınsar. Ama $\int_0^1 |\sin(2\pi n x)| \, dx = \frac{2}{\pi}$.
3. @eq:pexp-total-variation gereğince her $n$ için $P_n(A_n) - P(A_n) = \frac1\pi$ olan $A_n$ olayları vardır, örneğin $\sin(2\pi n x) > 0$ olan küme. Dağılımda yakınsama, bütün olayları aynı anda değil, her sabit aralığı kontrol eder.
:::

::: solution exr:pexp-ui-compute
$200\,000$ çekilişle program @ex:pexp-ui-three-families örneğindeki değerleri yazdırır. Bunlar, sivri uçlar için her $K$'de yaklaşık $1.019$, daha küçük sivri uçlar için $0.706$, $0.176$, $0.045$, $0$ ve Pareto ailesi için $16.2$ ile $12.1$ arasındadır. Pareto ailesinin kesin değerleri $1020$'nin üstündedir. $m$ büyüklüğündeki bir örneklemde en büyük değerler $m$ civarındadır, bu yüzden büyük $n$ için $\mathbb{E}[X_n \mathbf{1}\{X_n > K\}]$ kestirimi, gürültü dışında yaklaşık $(n + 1)(K^{-1/n} - m^{-1/n}) \approx \log(m/K)$ olur. On kat fazla çekiliş yalnızca yaklaşık $\log 10 \approx 2.3$ ekler. $1025$ kesin değerine ulaşmak için örneklemin yaklaşık $e^{1000}$ çekilişe ihtiyacı olurdu. Ailenin düzgün integrallenebilir olmadığını simülasyon değil, teori gösterir.
:::

::: solution exr:pexp-lean
İlk örnek `MeasureTheory.integral_map` teoremidir. $X$'in hemen hemen her yerde ölçülebilir, $g$'nin ise görüntü ölçüsüne göre hemen hemen her yerde güçlü ölçülebilir olmasını ister. İkinci örnek `MeasureTheory.mul_meas_ge_le_integral_of_nonneg` teoremidir, yani Bochner integrali için Markov eşitsizliği.

```lean
open MeasureTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) {X : Ω → ℝ} (hX : Measurable X)
    {g : ℝ → ℝ} (hg : Measurable g) :
    ∫ x, g x ∂(P.map X) = ∫ ω, g (X ω) ∂P := by
  exact integral_map hX.aemeasurable hg.aestronglyMeasurable

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) {X : Ω → ℝ}
    (hX0 : 0 ≤ᵐ[P] X) (hXi : Integrable X P) (a : ℝ) :
    a * P.real {ω | a ≤ X ω} ≤ ∫ ω, X ω ∂P := by
  exact mul_meas_ge_le_integral_of_nonneg hX0 hXi a
```

İki ifade de `P`'nin bir olasılık ölçüsü olmasını gerektirmez. Birincisinde Mathlib, $g$'nin integrallenebilir olmadığı durumu da ele alır: Bochner integralinin kuralına göre bu durumda iki taraf da $0$'dır.
:::

::: hint exr:pexp-geometric-tail
Her $[k, k + 1)$ aralığında $t \mapsto \mathbb{P}(N > t)$ fonksiyonu sabittir.
:::

::: hint exr:pexp-escape-ui
$(x - K)^+$ ile $x \mathbf{1}\{x > K\}$ ifadelerini iki yönden karşılaştırın.
:::

::: hint exr:pexp-wald-stopping
Madde 1 için $\{x \in [0, 1]^n : x_1 + \cdots + x_n \le 1\}$ kümesinin hacmi $1/n!$'dir.
:::
