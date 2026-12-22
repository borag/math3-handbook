---
title: Çözümler
source: content/P3-probability-theory/08-large-deviations/solutions.md
source_hash: "0bf5a7db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ldev-rare
1. $I(0.7) = 0.7 \log 1.4 + 0.3 \log 0.6 = 0.082283$. $k = 70$ için @eq:ldev-coin-bounds şu sonucu verir: $e^{-8.2283}/101 = 2.6435 \times 10^{-6} \le \mathbb{P}(S_{100} \ge 70) \le e^{-8.2283} = 2.6699 \times 10^{-4}$. Kesin değer $3.9251 \times 10^{-5}$'tir.
2. $n - S_n$ ile $S_n$ aynı dağılıma sahiptir, bu yüzden $\mathbb{P}(S_n \le 0.4n) = \mathbb{P}(S_n \ge 0.6n)$ olur ve limit $-I(0.6) = -0.020136$'dır. Genel olarak $I(1 - x) = I(x)$.
3. $e^{-0.020136 n} < 10^{-6}$ için $n > \log(10^6)/0.020136 = 686.1$ gerekir, yani $n \ge 687$.
:::

::: answer chk:ldev-legendre
1. $\Lambda(\theta) = \log \cosh \theta$ ve $\Lambda'(\theta) = \tanh \theta = x$ denkleminden $\lvert x \rvert < 1$ için $\theta = \frac12 \log\frac{1 + x}{1 - x}$ bulunur. Bu durumda $\cosh \theta = 1/\sqrt{1 - x^2}$ ve $I(x) = \theta x - \Lambda(\theta) = \frac x2 \log\frac{1 + x}{1 - x} + \frac12 \log(1 - x^2)$ olur, yani formül elde edilir. $x = 1$ için $\theta - \log\cosh\theta = \log 2 - \log(1 + e^{-2\theta})$ ifadesi $\theta \to \infty$ iken $\log 2$'ye artarak yaklaşır, bu yüzden $I(1) = \log 2$ olur ve bu formülün değeridir. Simetriyle $I(-1) = \log 2$. $\lvert x \rvert > 1$ için $I(x) = \infty$.
2. $\Lambda_Y(\theta) = b\theta + \Lambda_X(a\theta)$. $s = a\theta$ koyun: $I_Y(y) = \sup_s \big( s\frac{y - b}{a} - \Lambda_X(s) \big) = I_X\big(\frac{y - b}{a}\big)$.
3. Hayır. $0 < p < 1$ olan Bernoulli dağılımı için $I(x)$, $[0, 1]$ üzerinde sonludur ve $I(1) = -\log p$'dir. $x > 1$ için $I(x) = \infty$'dur. Yani $I$, $1$'de sıçrar. Sürekli fonksiyonların her supremumu gibi $I$ da alttan yarı süreklidir.
:::

::: answer chk:ldev-upper
1. $N$, ortalaması $1$ olan Poisson değişkenleri için $S_{100}$ ile aynı dağılıma sahiptir. Oran $I(2) = 2\log 2 - 1 = 0.386294$'tür, bu yüzden $\mathbb{P}(N \ge 200) \le e^{-38.6294} = 1.6728 \times 10^{-17}$. Kesin değer $9.3432 \times 10^{-19}$'dur.
2. Ortalama $m = 3.5$'tir. İspat, $F$'nin $m$'nin üstündeki en küçük noktası olan $x_+ = 5$'i ve $F$'nin $m$'nin altındaki en büyük noktası olan $x_- = 2$'yi kullanır.
3. $x < m$ ve $\theta \ge 0$ için Jensen eşitsizliği $\Lambda(\theta) \ge \theta m$ verir, bu yüzden $\theta x - \Lambda(\theta) \le \theta(x - m) \le 0$ olur. O zaman $\theta \ge 0$ ile Chernoff sınırı yalnızca $\mathbb{P}(S_n \ge nx) \le 1$ verir. Daha iyisi mümkün değildir, çünkü zayıf yasaya göre $\mathbb{P}(S_n \ge nx) \to 1$.
:::

::: answer chk:ldev-tilting
1. $\mu_\theta$, $\theta < 1$ için $y > 0$ üzerinde $e^{\theta y} e^{-y} (1 - \theta)$ yoğunluğuna sahiptir. Bu, ortalaması $1/(1 - \theta)$ olan $\operatorname{Exp}(1 - \theta)$ dağılımıdır. $2$ ortalaması için $\theta = \frac12$ gerekir ve eğilmiş dağılım $\operatorname{Exp}(\frac12)$'dir.
2. $\mu_\theta$'nın $\mu$'ye göre yoğunluğu $e^{\theta y}$ ile orantılıdır. Onu $t$ kadar eğmek yoğunluğu $e^{ty}$ ile çarpar ve $e^{(\theta + t)y}$ ile orantılı bir yoğunluk verir. İkisi de dağılım olduğundan sabitler aynıdır ve sonuç $\mu_{\theta + t}$'dir.
3. $\theta = \log 1.5$ supremumu sağladığı için $W = e^{-\theta S_n + n\Lambda(\theta)} = e^{-n(0.6\theta - \Lambda(\theta))} = e^{-nI(0.6)}$. $n = 100$ için bu $e^{-2.0136} = 0.13351$'dir.
:::

::: answer chk:ldev-cramer
1. $x = 1$, $s$ uç noktasıdır. 2. madde $\frac1n \log \mathbb{P}(S_n \ge n) \to -I(1) = -\log 2$ verir. Gerçekten de $\mathbb{P}(S_n \ge n) = \mathbb{P}(S_n = n) = 2^{-n}$ eşitliği kesin olarak geçerlidir.
2. $S_n$, $N(0, n)$ dağılımına sahiptir, bu yüzden $\mathbb{P}(S_n \ge nx) = 1 - \Phi(x\sqrt{n})$. $z > 0$ için $\frac{z}{1 + z^2} \varphi(z) \le 1 - \Phi(z) \le \frac{\varphi(z)}{z}$ ve $\varphi(z) = e^{-z^2/2}/\sqrt{2\pi}$. $z = x\sqrt{n}$ ile iki sınırın logaritması da $-nx^2/2 + O(\log n)$'dir. Yani limit $-x^2/2 = -I(x)$'tir.
3. $x = s$ için $g'(\theta) = s - \Lambda'(\theta) > 0$ her $\theta$ için geçerlidir, çünkü $\Lambda'(\theta)$, $\mu_\theta$'nın ortalamasıdır ve $X_1 = s$ hemen hemen kesin olmadıkça $s$'den küçüktür. Bu yüzden $g$'nin maksimum noktası yoktur ve ortalaması $s$ olan eğilmiş bir dağılım yoktur. Bu durumu 5. adım ele alır.
:::

::: answer chk:ldev-sanov
1. $H(\mu \mid \nu) = 0.5 \log\frac{0.5}{0.4} + 0.5 \log\frac{0.5}{0.6} = 0.020411$, bu $H(\nu \mid \mu) = 0.020136$'dan biraz büyüktür. Göreli entropi simetrik değildir.
2. $\binom{6}{2} = 15$. $\nu_1 = 0$ olan beş tip, $j = 0, \ldots, 4$ için $(0, \frac j4, \frac{4 - j}4)$'tür.
3. $(\frac{2}{15}, \ldots, \frac{2}{15}, \frac13)$ dağılımı. 1'den 5'e kadar olan yüzler aynı role sahiptir, bu yüzden aynı kütleyi almalıdırlar ve $\nu_6$, $\Gamma$'nın izin verdiği kadar küçük olmalıdır. @exr:ldev-sixes bunu $0.082287$ değeriyle ispatlar.
:::

::: answer chk:ldev-uses
1. $e^{-nI(x)}/p - 1 = 3.694$, bu yüzden sınır $\sqrt{3.694/10^6} = 0.0019$'dur.
2. $\mathbb{E}[e^{RY_1}] = e^R$, bu yüzden @eq:ldev-lundberg, $e^R - 1 = 2R$ olarak okunur. İkiye bölme yöntemi $R = 1.256$ verir.
3. $\Lambda$ dışbükeydir ve $\Lambda'(0) = \mathbb{E}_0[X_1] = -H(\mu_0 \mid \mu_1)$, $\Lambda'(1) = \mathbb{E}_1[X_1] = H(\mu_1 \mid \mu_0)$'dır; burada $\mathbb{E}_1$, $\mu_1$ altındaki beklenen değerdir. $0$ ve $1$ noktalarındaki teğetler $\Lambda$'nın altında kalır, bu yüzden $0 \le t \le 1$ için $\Lambda(t) \ge -tH(\mu_0 \mid \mu_1) \ge -H(\mu_0 \mid \mu_1)$ ve $\Lambda(t) \ge -(1 - t) H(\mu_1 \mid \mu_0) \ge -H(\mu_1 \mid \mu_0)$. Dolayısıyla $C = -\min \Lambda$ ikisinden de büyük değildir.
:::

## Alıştırmalar

::: solution exr:ldev-coin-rate
1. $I(0.05) = 0.05 \log\frac{0.05}{0.1} + 0.95 \log\frac{0.95}{0.9} = 0.016707$.
2. $0.05 \le m = 0.1$, bu yüzden $\mathbb{P}(S_{100} \le 5) \le e^{-1.6707} = 0.18812$. Sınır, $0.057577$ olan kesin değerin yaklaşık $3.3$ katıdır. Sınırın düşürdüğü polinom çarpanı $n = 100$ için büyüktür.
:::

::: solution exr:ldev-chernoff-100
1. $\operatorname{Var} S_{100} = 25$, bu yüzden Chebyshev eşitsizliği $\mathbb{P}(S_{100} \ge 60) \le \mathbb{P}(\lvert S_{100} - 50 \rvert \ge 10) \le 25/100 = 0.25$ verir. Chernoff sınırı $e^{-100 I(0.6)} = e^{-2.0136} = 0.13351$'dir. Hoeffding eşitsizliği $e^{-2 \cdot 100 \cdot 0.1^2} = e^{-2} = 0.13534$ verir. Kesin değer $0.028444$'tür, yani yaklaşık olarak Chernoff sınırının $4.7$'de biridir.
2. $a = 0$ ve $b = 1$ ile @eq:ldev-hoeffding-rate gereğince $I(x) \ge 2(x - \frac12)^2$. Dolayısıyla $e^{-nI(x)} \le e^{-2n(x - 1/2)^2}$.
:::

::: solution exr:ldev-poisson-cgf
1. $N$, ortalaması $1$ olan Poisson değişkenleri için $S_{20}$ ile aynı dağılıma sahiptir ve $\{N \le 10\} = \{S_{20} \le 0.5 \cdot 20\}$. Oran $I(0.5) = 0.5 \log 0.5 - 0.5 + 1 = 0.153426$'dır. @thm:ldev-upper teoreminin 2. maddesi $\mathbb{P}(N \le 10) \le e^{-3.0685} = 0.04649$ verir.
2. Sınır, kesin değer olan $0.010812$'nin $4.3$ katıdır.
:::

::: solution exr:ldev-exponential-rate
1. $\theta < 1$ için $\mathbb{E}[e^{\theta X}] = \int_0^\infty e^{(\theta - 1)y} \, dy = 1/(1 - \theta)$, $\theta \ge 1$ için $\infty$'dur. Yani $D_\Lambda = (-\infty, 1)$ üzerinde $\Lambda(\theta) = -\log(1 - \theta)$. $x > 0$ için $\Lambda'(\theta) = 1/(1 - \theta) = x$ denkleminden $\theta = 1 - 1/x$ bulunur ve $I(x) = x - 1 - \log x$. $x \le 0$ için $I(x) = \infty$.
2. $0$, $D_\Lambda$'nın içindedir ve $2 \ge m = 1$, bu yüzden @thm:ldev-upper teoreminin 1. maddesi, $I(2) = 1 - \log 2 = 0.306853$ olmak üzere $\mathbb{P}(S_n \ge 2n) \le e^{-nI(2)}$ verir.
3. $n$. varış, ancak ve ancak $[0, 2n]$ içine en çok $n - 1$ varış düşüyorsa $2n$ zamanından sonra gelir. Dolayısıyla ortalaması $2n$ olan Poisson değişkeni $N$ için $\mathbb{P}(S_n \ge 2n) = \mathbb{P}(N \le n - 1)$. $n = 10$ için bu $0.0049954$'tür, sınır ise $0.04649$'dur. $n = 100$ için $1.8439 \times 10^{-15}$'tir, sınır ise $4.7158 \times 10^{-14}$'tür. $n = 10$ için sınır, @exr:ldev-poisson-cgf alıştırmasındaki sayıyla aynıdır, çünkü $10 I_{\mathrm{Exp}}(2) = 10(1 - \log 2) = 20 I_{\mathrm{Poisson}}(0.5)$. İki olay yalnızca $N \le 9$ mu yoksa $N \le 10$ mu olduğunda farklıdır.
:::

::: solution exr:ldev-poisson-tilt
1. $\mu_\theta(\{k\}) = e^{\theta k} e^{-\lambda} \frac{\lambda^k}{k!} e^{-\lambda(e^\theta - 1)} = e^{-\lambda e^\theta} \frac{(\lambda e^\theta)^k}{k!}$.
2. @prop:ldev-tilted-mean önermesinin 1. maddesine göre $\Lambda'(\theta)$, $\mu_\theta$'nın ortalamasıdır ve bu $\lambda e^\theta$'dır. $x > 0$ için $\lambda e^\theta = x$ denkleminden $\theta = \log(x/\lambda)$ bulunur. Sonra $I(x) = \theta x - \Lambda(\theta) = x \log(x/\lambda) - (x - \lambda)$.
3. $\mu_\theta(\{1\}) = pe^\theta / (1 - p + pe^\theta)$ ve $\mu_\theta(\{0\}) = (1 - p)/(1 - p + pe^\theta)$.
:::

::: solution exr:ldev-rate-zero
1. $\mathbb{E}[X] = c \sum_k k^{-2} = c \pi^2 / 6 = 1.3684$. $\theta > 0$ için $c e^{\theta k} / k^3$ terimleri sonsuza ıraksar, bu yüzden toplamları $\infty$'dur.
2. @eq:ldev-rate içinde yalnızca $\theta \le 0$ sayılır. Bunlar için Jensen eşitsizliği $\Lambda(\theta) \ge \theta m$ verir, bu yüzden $x \ge m$ iken $\theta x - \Lambda(\theta) \le \theta(x - m) \le 0$. $\theta = 0$'daki değer $0$'dır. Yani $I(x) = 0$.
3. Bütün $X_i \ge 1 > 0$, bu yüzden $S_n \ge X_1$ ve $\mathbb{P}(S_n \ge nx) \ge \mathbb{P}(X_1 = \lceil nx \rceil) = c / \lceil nx \rceil^3$. Bu yalnızca $n$'nin bir kuvveti gibi azalır, bu yüzden her $x$ için $\frac1n \log \mathbb{P}(S_n \ge nx) \to 0$. $a > 0$ olan hiçbir $e^{-na}$ sınırı geçerli olamaz. Teorem, $0$'ın $D_\Lambda$'nın iç kısmında olmasını ister; burada ise $D_\Lambda = (-\infty, 0]$. Büyük bir toplama ulaşmanın en ucuz yolu tek bir büyük terimdir.
:::

::: solution exr:ldev-type-count
1. $\binom{10 + 5}{5} = \binom{15}{5} = 3003$.
2. $\mathbb{P}(L_{10} = \nu) = \binom{10}{6} 2^{-10} = 0.20508$. $H(\nu \mid \mu) = I(0.6) = 0.020136$ ile sınırlar $e^{-0.20136}/121 = 0.006757$ ve $e^{-0.20136} = 0.81762$'dir.
3. Bir tip ilk $k - 1$ sayımıyla belirlenir ve bunların her biri $\{0, \ldots, n\}$ içindedir, bu yüzden en çok $(n + 1)^{k - 1}$ tip vardır. @prop:ldev-types-count önermesinin 3. maddesinin ispatında $\mathbb{P}^\nu(L_n = \nu)$, toplamı $1$ olan en çok $(n + 1)^{k - 1}$ sayının en büyüğüdür. Dolayısıyla en az $(n + 1)^{-(k - 1)}$'dir ve alt sınır aynı kuvvete iyileşir.
:::

::: solution exr:ldev-sixes
1. $H(\nu \mid \mu)$ içindeki toplamı $6$ yüzüne ve geri kalanına ayırın. $\nu_a = (1 - s)\nu'_a$ ve $\mu_a = \frac56 \cdot \frac15$ ile
$$ \sum_{a \le 5} \nu_a \log\frac{\nu_a}{1/6} = (1 - s) \sum_{a \le 5} \nu'_a \Big( \log\frac{\nu'_a}{1/5} + \log\frac{6(1 - s)}{5} \Big) , $$
bu da iddiadır.
2. @prop:ldev-gibbs önermesinin 1. maddesine göre son terim en az $0$'dır ve eşitlik $\nu' = \mu'$ iken sağlanır. Yani $J(s) = s\log(6s) + (1 - s)\log\frac{6(1 - s)}{5}$ olmak üzere $\inf_\Gamma H = \inf_{s \ge 1/3} J(s)$. $J$, $p = \frac16$ olan Bernoulli oranıdır ve $[\frac16, 1]$ üzerinde artar, bu yüzden infimum $J(\frac13) = \frac13 \log 2 + \frac23 \log 0.8 = 0.082287$'dir. $\{\nu_6 > \frac13\}$ iç kümesinde infimum aynıdır, çünkü $J$ süreklidir. Dolayısıyla @thm:ldev-sanov teoreminin iki sınırı uyuşur.
3. Gelen altıların sayısı, $p = \frac16$ olan $n$ Bernoulli değişkeninin toplamıdır, bu yüzden Cramér teoremi aynı $-J(\frac13)$ limitini verir. Bu, $a$ yerine $f(a) = \mathbf{1}\{a = 6\}$ alınmış @thm:ldev-contraction teoremidir.
:::

::: solution exr:ldev-hoeffding-weak
1. $I(0.2) = 0.2 \log 2 + 0.8 \log\frac89 = 0.044403$ ve $2(0.1)^2 = 0.02$.
2. Cramér sınırı $e^{-4.4403} = 0.011792$, Hoeffding sınırı $e^{-2} = 0.13534$'tür. Kesin değer $0.0019786$'dır. Cramér sınırı, Hoeffding sınırının $11.5$'te biridir.
3. @sec:ldev-legendre kısmındaki eğrilik formülüne göre $I(p) = I'(p) = 0$ ve $I''(p) = 1/\Lambda''(\theta_p) = 1/(p(1 - p))$. Yani $I(x) = (x - p)^2 / (2p(1 - p)) + O((x - p)^3)$ ve oran $1/(4p(1 - p))$ değerine yakınsar. Bu, $p = 0.1$ için $2.78$'dir ve $1$ yalnızca $p = \frac12$ için olur. Hoeffding sınırı yalnızca $[0, 1]$ aralığını kullanır, bu yüzden bu aralıktaki en büyük varyans olan $\frac14$ için de geçerli olmalıdır.
:::

::: solution exr:ldev-geometric
1. $e^\theta < 2$ için $\mathbb{E}[e^{\theta X}] = \sum_k (e^\theta/2)^k = \frac{e^\theta/2}{1 - e^\theta/2}$, aksi hâlde $\infty$'dur. Yani $D_\Lambda = (-\infty, \log 2)$ üzerinde $\Lambda(\theta) = \theta - \log(2 - e^\theta)$.
2. Eğilmiş dağılım geometriktir: $\mathbb{P}_\theta(X = k) = (1 - q)^{k-1} q$, burada $1 - q = e^\theta/2$ ve ortalaması $1/q$'dur. $4$ ortalaması için $q = \frac14$ gerekir, yani $e^\theta = \frac32$. O zaman $\Lambda(\theta) = \log\frac32 - \log\frac12 = \log 3$ ve $I(4) = 4 \log\frac32 - \log 3 = \log\frac{27}{16} = 0.523248$.
3. $T_n > 4n$, ilk $4n$ atışta $n$'den az tura olduğu anlamına gelir. Para oranı $4 I_{\mathrm{coin}}(\frac14) = 4\big(\frac14 \log\frac12 + \frac34 \log\frac32\big) = \log\frac{27}{16}$ verir, aynı sayı. Para için @thm:ldev-cramer gereğince $\frac1n \log \mathbb{P}(T_n > 4n) \to -4 I_{\mathrm{coin}}(\frac14)$. Geometrik dağılımda $D_\Lambda \ne \mathbb{R}$'dir, ama @thm:ldev-upper yine de $\mathbb{P}(T_n > 4n) \le e^{-nI(4)}$ verir. Dolayısıyla $I(4) \le 4 I_{\mathrm{coin}}(\frac14)$. Ters eşitsizlik @thm:ldev-cramer teoreminin alt sınırından gelir. Onun 4. adımı yalnızca $D_\Lambda$'nın içinde kalan $\theta = \log\frac32$ noktasındaki eğilmiş dağılımı kullanır, bu yüzden geometrik dağılım için $x = 4$ civarında çalışır. Teoremin 2. maddesinde olduğu gibi, $4$'ün üstündeki küçük pencerelere uygulanınca $\liminf_n \frac1n \log \mathbb{P}(T_n > 4n) \ge -I(4)$ verir. $n$ yerine $n - 1$ eşiği hiçbir şeyi değiştirmez: $\mathbb{P}(S_{4n} = n) = \frac{3n + 1}{n} \mathbb{P}(S_{4n} = n - 1)$, yani iki kuyruğun oranı en çok $5$'tir. İki sayı da aynı olasılıkların üssüdür, bu yüzden uyuşmalıdırlar ve $T_n$ için Chernoff sınırının üssü kesindir. $n = 10$ için kesin değer $3.3977 \times 10^{-4}$'tür, $e^{-10 I(4)}$ sınırı ise $0.0053403$'tür.
:::

::: solution exr:ldev-cycles
1. Bağımsızlıktan $\mathbb{E}[e^{\theta K_n}] = \prod_{j \le n} \big(1 + (e^\theta - 1)/j\big) \le \prod_j \exp\big((e^\theta - 1)/j\big)$, çünkü $1 + u \le e^u$.
2. $\theta \ge 0$ için Markov eşitsizliğine göre $\mathbb{P}(K_n \ge aH_n) \le \exp\big(-\theta a H_n + (e^\theta - 1)H_n\big)$. $\theta = \log a \ge 0$ seçimi iddiayı verir. $a \log a - a + 1$ üssü, ortalaması $1$ olan Poisson dağılımının oranıdır, yani $K_n$ en çok ortalaması $H_n$ olan bir Poisson değişkeni gibi sapar.
3. $H_{1000} = 7.48547$ ve $2H_{1000} = 14.97$, bu yüzden olay $K_{1000} \ge 15$'tir. Sınır $e^{-7.48547 \cdot 0.386294} = 0.055488$'dir ve kesin değer olan $0.0046183$'ün yaklaşık $12$ katıdır. $n = 100$ için sınır $0.13481$, $\mathbb{P}(K_{100} \ge 11) = 0.0059137$'dir. Oran $H_n$ ölçeğinde doğrudur, ama $H_n$ o kadar yavaş büyür ki polinom çarpanları baskın çıkar.
:::

::: solution exr:ldev-window
1. $A$ pencere olsun. 4. adımdaki gibi $\mathbb{P}(A) \ge e^{-nI(x) - n\lvert\theta\rvert\delta} \, \mathbb{P}_\theta(A)$. $\mathbb{P}_\theta$ altında $S_n$'nin ortalaması $nx$, varyansı $n\Lambda''(\theta)$'dır, bu yüzden Chebyshev eşitsizliği $\mathbb{P}_\theta(A^c) \le n\Lambda''(\theta)/(n\delta)^2$ verir.
2. $\theta = \log 1.5 = 0.405465$ ve $\Lambda''(\theta) = 0.6 \cdot 0.4 = 0.24$. Sınır $e^{-100(0.020136 + 0.020273)} (1 - 0.96) = 0.00070328$'dir, kesin değer ise $\mathbb{P}(56 \le S_{100} \le 64) = 0.13387$'dir.
3. Pencerenin $S_n = 0.55n$ civarındaki sol kısmı, $0.6n$ civarındaki kısmından çok daha olasıdır, çünkü $I(0.55) = 0.005008$, $I(0.6)$'dan çok küçüktür. Sınır yalnızca $0.6n$ merkezine bakar ve genişlik için $e^{-n\lvert\theta\rvert\delta}$ çarpanını öder. $n = 1000$ için sınır $2.55 \times 10^{-18}$, kesin değer $6.96 \times 10^{-4}$'tür. @thm:ldev-cramer teoreminin ispatında bunun önemi yoktur, çünkü $\delta \to 0$.
:::

::: solution exr:ldev-gibbs-die
1. $H(\nu \mid \mu) = \sum_a \nu_a \log \nu_a + \sum_a \nu_a \log 6 = -h(\nu) + \log 6$.
2. $h$'yi maksimize etmek, $H(\cdot \mid \mu)$'yü minimize etmektir. $x = 4$ ile @thm:ldev-contraction gereğince ortalaması $4$ olan dağılımlar arasındaki minimum, yalnızca $\theta = 0.174629$ olan eğilmiş $\mu_\theta$ dağılımında sağlanır ve değeri $0.043253$'tür. Yani en büyük entropi $\log 6 - 0.043253 = 1.748506$'dır.
3. $\mu$, $A$ üzerinde düzgün olduğunda $h(\nu) = \log\lvert A \rvert - H(\nu \mid \mu)$. $\Lambda(\beta) = \log \sum_a \mu_a e^{\beta f(a)}$ olsun. @thm:ldev-cramer ispatının 4. adımındaki gibi, $f$'nin $\mu$ altındaki dağılımına uygulanınca $\Lambda'(\beta) = c$ olan bir $\beta$ vardır. O zaman @eq:ldev-gibbs, $\sum_a \nu_a f(a) = c$ olan her $\nu$ için $H(\nu \mid \mu) = \beta c - \Lambda(\beta) + H(\nu \mid \mu_\beta)$ verir. Bu, yalnızca kütleleri $e^{\beta f(a)}$ ile orantılı olan $\nu = \mu_\beta$ için en küçüktür ve $h$ en büyüktür. İstatistiksel fizikte $\mu_\beta$, ters sıcaklığı $\beta$ olan Gibbs dağılımıdır.
:::

::: solution exr:ldev-sanov-empty-interior
1. $L_n$ yalnızca rasyonel değerler alır ve $1/\sqrt2$ irrasyoneldir, bu yüzden $\mathbb{P}(L_n \in \Gamma_1) = 0$ ve $\frac1n \log \mathbb{P}(L_n \in \Gamma_1) = -\infty$. $H$'nin $\Gamma_1$ üzerindeki infimumu $I(1/\sqrt2) = 0.088425$'tir ve sonludur. Yani üst sınır geçerlidir ama ulaşılmaz. İç kısım boş olduğundan $-\inf_{\Gamma_1^\circ} H = -\infty$ alt sınırı keskindir.
2. $\mathbb{P}(L_{2m} = (\frac12, \frac12)) = \binom{2m}{m} 4^{-m}$. Bu, toplamı $1$ olan $2m + 1$ binom kütlesinin en büyüğüdür, bu yüzden $1/(2m + 1)$ ile $1$ arasındadır. O zaman bunun $\frac1{2m} \log$ değeri $0$'a yakınsar, bu da $-H(\mu \mid \mu)$'dür.
3. İç kısmı boş bir küme için limit, $\Gamma_2$'de olduğu gibi $-\inf_\Gamma H$ ya da $\Gamma_1$'de olduğu gibi $-\infty$ olabilir. Sanov teoremi ikisi arasında karar vermez ve veremez, çünkü yalnızca infimumu kullanır.
:::

::: solution exr:ldev-cramer1938
Cramér, moment üreten fonksiyonun $0$ civarında sonlu olmasını ve dağılımın yoğunluğu olan bir parçaya sahip olmasını ister. İspatı, sonradan eşlenik dağılım denen eğilmiş dağılımı kullanır. Ana teoremi, $x \to \infty$ ve $x = o(\sqrt n)$ iken $\mathbb{P}(S_n > mn + x\sigma\sqrt n)$ olasılığını normal kuyruk $1 - \Phi(x)$ ile karşılaştırır. Oran $\exp\big(\frac{x^3}{\sqrt n} \lambda(\frac{x}{\sqrt n})\big)\big(1 + O(\frac{x + 1}{\sqrt n})\big)$'dir ve $\lambda$, bugün onun adını taşıyan bir kuvvet serisidir. Yani normal yaklaşım $x^3/\sqrt n \to 0$ iken geçerlidir ve $x$, $n^{1/6}$ mertebesinde ya da daha büyük olduğunda geçersizdir. $n$ mertebesinde bir sapma için aynı yöntem $\frac1n \log \mathbb{P}(S_n \ge na) \to -I(a)$ verir, bu da @thm:ldev-cramer teoreminin limitidir. İspatı, dağılımı $x$ noktasına eğer ve eğilmiş toplama incelmiş bir merkezî limit teoremi uygular; 4. adımdaki gibi.
:::

::: solution exr:ldev-sanov1957
Sanov, gerçek sayılardan oluşan bir örneklemin ampirik dağılım fonksiyonuyla ve dağılım fonksiyonları kümeleriyle çalışır. Oranı $\int \log\frac{dG}{dF} \, dG$'dir, yani @def:ldev-relative-entropy tanımındaki göreli entropidir ve yeterince düzgün kümeler için bir kümenin olasılığının $e^{-n \inf H + o(n)}$ olduğunu ispatlar. Sonlu durum ispatın çekirdeğidir. Ampirik dağılım fonksiyonunun sonlu sayıda noktadaki değerleri çok terimli dağılıma sahiptir ve @prop:ldev-types-count önermesindeki sayım onlara uygulanır. Sonra giderek incelen nokta kümeleri üzerindeki bir limit, genel oranı verir.
:::

::: solution exr:ldev-tilted-sim
1. $10^4$ çalıştırmayla Go programı $n = 500$ için $q = 0.55, 0.6, 0.65, 0.7$ değerlerinde şunları verir: $4.6189 \times 10^{-6}$ (göreli hata $0.093$), $4.5779 \times 10^{-6}$ ($0.022$), $5.0467 \times 10^{-6}$ ($0.084$) ve $3.8146 \times 10^{-8}$ ($0.80$). $n = 1000$ için: $1.5342 \times 10^{-10}$ ($0.38$), $1.3758 \times 10^{-10}$ ($0.026$), $1.9693 \times 10^{-10}$ ($0.35$) ve $8.0791 \times 10^{-20}$ ($0.58$).
2. Her iki $n$ için de en iyisi $q = 0.6$'dır ve avantaj $n$ ile büyür. @prop:ldev-importance sonrasındaki tartışmanın gösterdiği gibi, göreli varyansın üstelden yavaş büyüdüğü tek eğme $q = x$'tir. $q = 0.55$ ile isabetler $0.6n$'ye ulaşan çalıştırmalardır ve ağırlıkları büyük bir yayılıma sahiptir. $q = 0.65$ ile çalıştırmaların çoğu isabet eder, ama $S_n = 0.6n$ noktasındaki $W$ ağırlığı büyüktür ve bu çalıştırmalar seyrektir.
3. $q = 0.7$ ve $n = 500$ ile bir çalıştırma yaklaşık $10^{-5}$ olasılıkla $S_n = 300$ civarına düşer. Bu çalıştırmalar $p$ olasılığının neredeyse tamamını taşır, ama $10^4$ çalıştırmada hiçbiri görülmedi. Kestirim yalnızca $S_n$'nin $350$ civarında olduğu ve ağırlıkları çok küçük olan çalıştırmaları kullanır. Göreli hata aynı çalıştırmalardan kestirilir, bu yüzden aynı seyrek çalıştırmaları kaçırır ve çok küçük çıkar. Bildirilen bir hata ancak çalıştırmalar önemli olayları gördüyse güvenilirdir.
:::

::: solution exr:ldev-lean
Toplamın moment üreten fonksiyonu, bağımsızlık ve eşit dağılımlar nedeniyle kuvvettir. Sonra Mathlib'in Chernoff sınırı ispatı bitirir:

```lean
open MeasureTheory ProbabilityTheory Real Finset

example {Ω : Type*} {mΩ : MeasurableSpace Ω} {μ : Measure Ω} [IsProbabilityMeasure μ]
    {X : ℕ → Ω → ℝ} (hmeas : ∀ i, Measurable (X i)) (hindep : iIndepFun X μ)
    (hident : ∀ i, IdentDistrib (X i) (X 0) μ μ) (n : ℕ) (x t : ℝ) (ht : 0 ≤ t)
    (hint : Integrable (fun ω ↦ exp (t * ∑ i ∈ range n, X i ω)) μ) :
    μ.real {ω | n * x ≤ ∑ i ∈ range n, X i ω} ≤ exp (-t * (n * x)) * mgf (X 0) μ t ^ n := by
  have hsum : mgf (∑ i ∈ range n, X i) μ t = mgf (X 0) μ t ^ n := by
    rw [hindep.mgf_sum hmeas, Finset.prod_congr rfl
      (fun i _ ↦ mgf_congr_of_identDistrib (X i) (X 0) (hident i) t), prod_const, card_range]
  have h := measure_ge_le_exp_mul_mgf (X := ∑ i ∈ range n, X i) (μ := μ) (n * x) ht
    (by simpa only [Finset.sum_apply] using hint)
  rw [hsum] at h
  simpa only [Finset.sum_apply] using h
```
:::
