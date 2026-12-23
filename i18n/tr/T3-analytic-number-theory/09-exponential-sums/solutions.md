---
title: "Çözümler"
source: content/T3-analytic-number-theory/09-exponential-sums/solutions.md
source_hash: "3beede97"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:anex-opening
1. $i, -1, -i, 1$ terimleri yinelenir ve dörtlük bir bloğun toplamı 0'dır. $N = 100$ için toplam 0'dır. $N = 102$ için toplam $i - 1$'dir ve büyüklüğü $\sqrt2$'dir.
2. Hayır. $|S(\alpha)|^2$'nin ortalaması $N \ge 2$'dir, dolayısıyla bir $\alpha$ için $|S(\alpha)|^2 \ge 2$ olur.
:::

::: answer chk:anex-slow
1. Sınır $\min(1000, \frac{1}{0.02}) = 50$'dir.
2. $\cot \frac{\pi\lambda}{2}$ verir; bu, küçük $\lambda$ için yaklaşık $\frac{2}{\pi\lambda} = \frac{0.64}{\lambda}$'dır. Geometrik toplam $\frac{0.5}{\lambda}$ verir ve bu, $\frac4\pi$ çarpanıyla daha iyidir.
:::

::: answer chk:anex-weyl
1. Parantezin içi yaklaşık $\frac{3}{985}$'tir, dolayısıyla sınır $985 \cdot \sqrt{\frac{3}{985}} = \sqrt{3 \cdot 985} = 54.4$'tür.
2. $N$'nin küçük bir kuvvetine kadar olan küçük $q$'lar için ve $N^k$'ye yakın ya da ondan büyük $q$'lar için.
:::

::: answer chk:anex-van-der-corput
1. Burada $f'' = \lambda = 0.01$ ve $R = 1$'dir. Sınır $3 \cdot 1000 \cdot 0.1 + \frac{6}{0.1} = 360$'tır.
2. Farkların türevlerinin büyüklüğü, $h$ en çok $H$ olmak üzere, $h\lambda$'dır. Sınırı bütün bu $h$'ler için kullanırız ve $h\lambda$ küçük olmayabilir.
:::

::: answer chk:anex-uses
1. Büyüklüğü $t^{2/3}$ olan $N$ için. Orada $t^{1/2} N^{-1/2} = t^{1/6}$ ve ayrıca $N^{1/2} t^{-1/6} = t^{1/6}$ olur.
2. Burada $u = 5.5$, dolayısıyla $k = 7$'dir. Lemma $N^{2^{-7.5}} = N^{0.0055}$ kazandırır.
:::

::: answer chk:anex-vaughan
1. Birinci terim 0'dır. İkincisi, $d = 1$ ve $d = 2$'den, $\log 6 - \log 3 = \log 2$'dir. Üçüncüsü $-\Lambda(2) \mu(1) = -\log 2$'dir. Dördüncüsü 0'dır, çünkü $m > 2$ ve $k > 2$ olan hiçbir $mk = 6$ yoktur. Toplam $0 = \Lambda(6)$'dır.
2. $M + \frac NM$ sayısı $M = \sqrt N$ için en küçüktür.
:::

::: answer chk:anex-primes
1. Yeni bir şey söylemez: sınır $O(N \log^4 N)$'dir ve bu, aşikâr sınırdan daha kötüdür.
2. Adım 3, çünkü @lem:anex-small-q, @thm:ansg-siegel-walfisz teoremini kullanır.
:::

::: answer chk:anex-complete
1. 1, 2, 3, 4'ün tersleri 1, 3, 2, 4'tür. Demek ki toplam $e(\frac25) + 1 + 1 + e(\frac85) = 2 + 2 \cos \frac{4\pi}{5} = 0.382$'dir.
2. $e(\frac{n^2 + hn}{q})$'nun toplamı. Tam kareye tamamlama bunu, bir karesel Gauss toplamı ile mutlak değeri 1 olan bir çarpanın çarpımına dönüştürür. Demek ki büyüklüğü $\sqrt q$'dur.
:::

::: answer chk:anex-computing
1. Hata en çok $10^{16} \cdot 2^{-64} = 5.4 \cdot 10^{-4}$'tür. Bu, fazın üç basamağı için yeter. Daha çok basamak için 128 bitlik bir çarpım gerekir.
2. $U$ ve $V$'nin bütün seçimleri için dört parçanın toplamı doğrudan toplama eşit olmalıdır. Ayrıca her bir $n$'deki parçaların toplamı da ayrı ayrı $\Lambda(n)$ olmalıdır.
:::

## Alıştırmalar

::: solution exr:anex-root-of-unity
@lem:anex-geometric ispatındaki formül $|\frac{e(N/q) - 1}{e(1/q) - 1}| = \frac{|\sin(\pi N/q)|}{\sin(\pi/q)}$ verir. Bu, ancak ve ancak $q \mid N$ ise 0'dır. $q$ çift sayıysa en büyük değer $\frac{1}{\sin(\pi/q)}$'dur ve $N = \frac q2$'de alınır. Demek ki $q = 2$ için lemmanın sınırına ulaşılır.
:::

::: solution exr:anex-distance-period
$an$ sayıları $q$ modülündeki bütün sınıfları dolaşır, dolayısıyla toplam $\sum_{r \bmod q} \lVert \frac rq \rVert$'dur. $q$ tek sayıysa $m = \frac{q - 1}{2}$ koyun. Toplam $2 \sum_{r \le m} \frac rq = \frac{m(m + 1)}{q} = \frac{q^2 - 1}{4q}$'dur. $q$ çift sayıysa $\frac q2$ sınıfı $\frac12$ verir, öbürleri $\frac{1}{q} (\frac q2 - 1) \frac q2 = \frac q4 - \frac12$ verir.
:::

::: solution exr:anex-real
$x \to -x$ değişken değişikliği $\bar x$'i $-\bar x$'e götürür. Terimlerin yerlerini değiştirir ve toplamı karmaşık eşleniğine dönüştürür. $x \to \bar x$ değişken değişikliği $a$ ile $b$'nin yerlerini değiştirir.
:::

::: solution exr:anex-near-half
Burada $\lVert f'(x) \rVert \ge \frac14$'tür. @thm:anex-kusmin-landau gereğince sınır $\cot \frac\pi8 = 1 + \sqrt2$'dir. $f' = \frac12$ için terimler her adımda işaret değiştirir ve toplamın büyüklüğü 0 ya da 1'dir.
:::

::: solution exr:anex-weyl-two
@lem:anex-differencing ispatındaki gibi $|S|^2 = \sum_{|h| < N} S_h$'dir ve $S_h$, sabit bir çarpan farkıyla, $e(2hn\alpha)$'nın bir toplamıdır. Demek ki $|S|^2 \le N + 2 \sum_{h < N} \min(N, \frac{1}{2 \lVert 2h\alpha \rVert})$ olur. $m = 2h$ sayıları birbirinden farklıdır ve en çok $2N$'dir. $M = 2N$ ile @lem:anex-sum-minima (a) gereğince
$$ |S|^2 \le N + 2 \Big( \frac{2N}{q} + 1 \Big) (3N + q \log 8q) = \frac{12 N^2}{q} + 7N + (4N + 2q) \log 8q . $$
$\log 8q > 2$ olduğundan $7N \le 4N \log 8q$'dur ve iddia elde edilir.
:::

::: solution exr:anex-squares-rate
1. Son çözümdeki gibi $|S_k|^2 \le N + 2 \sum_{h < N} \min(N, \frac{1}{2 \lVert 2hk\alpha \rVert})$ olur. $k \le H$ üzerinden toplayın ve $m = 2hk \le 2HN$ koyun. Her $m$ en çok $\tau(m) = O_\varepsilon((HN)^\varepsilon)$ tane $(h, k)$ ikilisinden gelir. @lem:anex-sum-minima (a) gereğince $m$ üzerinden toplam en çok $(\frac{2HN}{q} + 1)(3N + q \log 8q)$'dur. Bu, $O_\varepsilon(q^\varepsilon (\frac{HN^2}{q} + HN + q))$'dur.
2. $\sqrt2$'nin yakınsayanlarının paydaları $1, 2, 5, 12, \dots$'dir ve her biri kendinden öncekinin üç katından küçüktür. Demek ki $N \le q \le 3N$ olan bir payda vardır. 1. madde ve Cauchy-Schwarz eşitsizliği gereğince her $H \ge 1$ için $\sum_{k \le H} |S_k| = O_\varepsilon((HN)^\varepsilon H \sqrt N)$ olur.

$0 \le c < d \le 1$ için, $c \le \{x\} < d$'nin gösterge fonksiyonu $d - c + b(x - d) - b(x - c)$'dir. $[0, 1)$'in üç parçasını kontrol edin. @eq:anex-sawtooth-sum eşitsizliğini $K = N$ ile $n^2 \sqrt2 - d$ ve $n^2 \sqrt2 - c$ sayılarına uygulayın. Kaydırma $|S_k|$'yi değiştirmez. Demek ki hata en çok $2 + 2 \sum_k \min(\frac1k, \frac{N}{k^2}) |S_k|$'dir. $H < k \le 2H$ bloğu $O_\varepsilon((HN)^\varepsilon \sqrt N \min(1, \frac NH))$ verir. $H = 1, 2, 4, \dots$ üzerinden toplayın. Bu, $O_\varepsilon(N^{1/2 + 3\varepsilon})$'dur.
:::

::: solution exr:anex-heilbronn
Sınır $\alpha$'ya bağlı olmayacaktır ve rasyonel bir $\alpha$, irrasyonel sayıların bir limitidir. Bu yüzden $\alpha$ irrasyonel olsun. $\varepsilon < \frac12$ olsun, $N$ büyük olsun, $K = \lfloor N^{1/2 - \varepsilon} \rfloor$ ve $Q = \lfloor N^{3/2} \rfloor$ olsun. @prop:cfr-dirichlet gereğince $q \le Q$ ve $|\alpha - \frac aq| < \frac{1}{qQ}$ olan, sadeleştirilmiş bir $\frac aq$ kesri vardır.

*$q \le N$ durumu.* $n = q$ alın. O zaman $\lVert q^2\alpha \rVert \le q^2 |\alpha - \frac aq| < \frac qQ \le 2 N^{-1/2}$ olur.

*$q > N$ durumu.* Bütün $n \le N$ için $\lVert n^2\alpha \rVert \ge \frac1K$ olduğunu varsayın. $\max(0, 1 - K \lVert x \rVert)$ fonksiyonunun ortalaması $\frac1K$'dir ve $k \neq 0$ için Fourier katsayıları 0 ile $\min(\frac1K, \frac{K}{k^2})$ arasındadır. Bu fonksiyon bütün $n^2\alpha$'larda 0'dır. $n$ üzerinden toplayın:
$$ \frac NK \le 2 \sum_{k \ge 1} \min\Big( \frac1K, \frac{K}{k^2} \Big) |S_k| . $$
$N < q \le N^{3/2}$ ile @exr:anex-squares-rate gereğince, her $\eta > 0$ için $\sum_{k \le H} |S_k| = O_\eta((HN)^\eta (H \sqrt N + \sqrt H \, N^{3/4}))$ olur. $k$ üzerinden toplamı bloklara ayırın. Sağ taraf $O_\eta(N^{3\eta} (\sqrt N + K^{-1/2} N^{3/4})) = O_\eta(N^{1/2 + \varepsilon/2 + 3\eta})$'dur. Ama $\frac NK \ge N^{1/2 + \varepsilon}$'dur. $\eta = \frac{\varepsilon}{12}$ ve büyük $N$ için bu olanaksızdır.
:::

::: solution exr:anex-difference-theorem
$k \neq 0$ bir tam sayı ve $n \le N$ için $z_n = e(k x_n)$ olsun. @lem:anex-van-der-corput gereğince, $N^2$'ye bölerek,
$$ \Big|\frac1N \sum_{n \le N} e(k x_n) \Big|^2 \le \frac{N + H - 1}{HN} \Big( 1 + 2 \sum_{h = 1}^{H - 1} \Big|\frac1N \sum_{n \le N - h} e(k(x_{n + h} - x_n)) \Big| \Big) . $$
Sabit tutulan $H$ için $N \to \infty$ iken içteki ortalamalar @lem:anex-weyl-criterion gereğince 0'a yakınsar. Demek ki sol tarafın üst limiti her $H$ için en çok $\frac1H$'dir. Dolayısıyla bu üst limit 0'dır ve aynı lemma iddiayı verir.
:::

::: solution exr:anex-zeta-block
@thm:anex-second-derivative teoremini $f(u) = \frac{t}{2\pi} \log u$, $R = 4$ ve $\lambda = \frac{t}{8\pi N^2}$ ile kullanın. İki terim $12 N \sqrt\lambda = \frac{12}{\sqrt{8\pi}} \sqrt t \le 2.4 \sqrt t$ ve $\frac{6}{\sqrt\lambda} = 6 \sqrt{8\pi} \, \frac{N}{\sqrt t} \le 30.1 \frac{N}{\sqrt t}$'dir. $N$, $\sqrt t$'nin sabit bir katından büyükse ve $t$ büyükse bu, $N$'den daha iyidir. $N \ge \frac t\pi$ için @ex:anex-log-phase, $\frac{8N}{t}$ verir ve bu çok daha küçüktür.
:::

::: solution exr:anex-mobius-sum
$q > N$ için sınır aşikâr olduğundan $q \le N$ olsun. $\ell = \log 8N$ koyun. @eq:anex-vaughan-mobius içinde ilk iki terim $O(N^{1/3})$ verir.

Üçüncü toplamın katsayıları, $m \le U$ ve $d \le V$ olmak üzere $a_r = \sum_{md = r} \mu(m) \mu(d)$'dir. Demek ki $|a_r| \le \tau(r)$ ve $r \le N^{2/3}$'tür. $r \le D = N^{1/3}$ için @lem:anex-geometric lemmasını ve Cauchy-Schwarz eşitsizliğini kullanın:
$$ \sum_{r \le D} \tau(r) \min\Big( \frac Nr, \frac{1}{2 \lVert r\alpha \rVert} \Big) \le \Big( N \sum_{r \le D} \frac{\tau(r)^2}{r} \Big)^{1/2} \Big( \sum_{r \le D} \min\Big( \frac Nr, \frac{1}{2 \lVert r\alpha \rVert} \Big) \Big)^{1/2} . $$
$\tau(r)^2 \le \tau_4(r)$ olduğundan ilk toplam en çok $(1 + \log D)^4$'tür. @lem:anex-sum-minima (b) gereğince çarpım $O((\frac{N}{\sqrt q} + N^{2/3} + \sqrt{Nq}) \ell^{5/2})$'dir.

$N^{1/3} < r \le N^{2/3}$ olan terimler, katsayıları $a_r$ ve 1 olan bir II. tip toplamdır. Dördüncü toplam, $N^{1/3} \le M \le 2N^{2/3}$ ile II. tiptendir ve katsayıları en çok 1 ve $\tau(k)$'dir. Her iki durumda da kareler toplamlarının çarpımı bir blok için $O(N \ell^3)$'tür. @lem:anex-type-two gereğince bir blok $O((\frac{N}{\sqrt q} + N^{5/6} + \sqrt{Nq}) \ell^2)$'dir. $O(\ell)$ blok vardır.
:::

::: solution exr:anex-last-digit
$\frac{1}{10} \sum_{j = 0}^9 e(\frac{j(p - 3)}{10})$ sayısı, $p$'nin son basamağı 3 ise 1, değilse 0'dır. Demek ki $h \neq 0$ için
$$ \sum_{\substack{p \le N \\ p \equiv 3 \bmod 10}} e(hp\alpha) = \frac{1}{10} \sum_{j = 0}^9 e(-\tfrac{3j}{10}) \sum_{p \le N} e\Big( p \Big( h\alpha + \frac{j}{10} \Big) \Big) . $$
Her $h\alpha + \frac{j}{10}$ sayısı irrasyoneldir. @thm:anex-alpha-p ispatına göre her iç toplam $o(\frac{N}{\log N})$'dir. $q = 10$ ile @thm:ansg-siegel-walfisz gereğince, $N$'ye kadar böyle yaklaşık $\frac{N}{4 \log N}$ asal vardır. Demek ki ortalamalar 0'a yakınsar ve @lem:anex-weyl-criterion uygulanır.
:::

::: solution exr:anex-small-inverses
Her $n \le N$ için yalnız bir $\bar n$ sınıfı vardır ve $p$ modülünde $\bar n \in \{1, \dots, M\}$ olan $n$'leri sayarız. Bu gösterge fonksiyonu, $c_h = \sum_{m \le M} e(-\frac{hm}{p})$ olmak üzere $\frac1p \sum_{h \bmod p} c_h \, e(\frac{h \bar n}{p})$'dir. Demek ki $c_0 = M$ ve $1 \le |h| < \frac p2$ için $|c_h| \le \frac{p}{2|h|}$'dir. $h = 0$ sınıfı $\frac{MN}{p}$ verir. @ex:anex-inverses gereğince öbür her sınıf en çok $\frac{1}{2|h|} \cdot O(p^{3/4} \log p)$ verir. $h$ üzerinden toplayın.

Aynı ispat, $p \nmid b$ olmak üzere $mn \equiv b \pmod p$ için de işler. Demek ki $p^{7/8} \log p$'nin sabit bir katından büyük $M = N$ için, böyle her sınıf, $N$'ye kadar olan iki sayının bir çarpımını içerir.
:::

::: solution exr:anex-zeta-one
$L = \log t$, $v = \log L$ olsun ve $t$ büyük olsun. $x = t$ ile @lem:anzf-approximation gereğince $\zeta(1 + it) = \sum_{n \le t} n^{-1 - it} + O(1)$ olur. $n \le 2 t^{1/v}$ olan terimler en çok $\frac Lv + O(1)$ verir. Öbür $n$'ler, $N = t^{1/u}$ ve $1 \le u \le v$ olan $O(L)$ blokta bulunur. Kısmi toplama ve @lem:anex-dyadic-power gereğince böyle bir blok en çok $52 N^{-2^{-u - 2}} = 52 \exp(-\frac Lu 2^{-u - 2})$'dir. Burada $2^{-u} \ge e^{-0.7 v} = L^{-0.7}$'dir. Demek ki blok en çok $52 \exp(-\frac{L^{0.3}}{4v})$'dir ve bütün bloklar birlikte $O(1)$'dir.
:::

::: solution exr:anex-piltz
$M = \lfloor x^{2/5} \rfloor$ ve $y = \frac xM$ olsun; demek ki $y$'nin büyüklüğü $x^{3/5}$'tir. $u \ge 1$ için $T(u) = \sum_{n \le u} \tau(n) = u (\log u + 2\gamma - 1) + O(u^{1/3} \log 2u)$ olsun. $mk \le x$ olan $(m, k)$ ikililerini $\tau(k)$ ağırlığıyla sayın. Ya $m \le M$'dir ya $k \le y$'dir ya da ikisi birdendir. Demek ki
$$ \sum_{n \le x} \tau_3(n) = \sum_{m \le M} T\Big( \frac xm \Big) + \sum_{k \le y} \tau(k) \Big\lfloor \frac xk \Big\rfloor - M \, T(y) . $$
Bütün hatalar $O(x^{3/5} \log x)$'tir:

- ilk toplamda $x^{1/3} \log x \sum_{m \le M} m^{-1/3} = O(x^{1/3} M^{2/3} \log x)$;
- ikinci toplamda, tam kısmı atarsak, en çok $T(y)$;
- üçüncü terimde $M y^{1/3} \log x$; bunun büyüklüğü birincidekiyle aynıdır.

Ana kısımlar, $\frac1m$ ve $\frac{\log m}{m}$'nin $m \le M$ üzerinden toplamlarıdır. Bunlar, $c_1$ bir sabit olmak üzere, $\log M + \gamma + O(\frac1M)$ ve $\frac12 \log^2 M + c_1 + O(\frac{\log 2M}{M})$'dir. Kısmi toplamayla $\sum_{k \le y} \frac{\tau(k)}{k} = \frac{T(y)}{y} + \int_1^y \frac{T(u)}{u^2} du = \frac12 \log^2 y + 2\gamma \log y + c_2 + O(y^{-2/3} \log 2y)$ olur. $x \log x$, $x$ ve $x$ ile çarpılan hatalar yine $O(x^{3/5} \log x)$'tir.

$\ell = \log x$ ve $\mu = \log M$ olsun; demek ki $\log y = \ell - \mu$'dür. Ana kısımlar, $x$'e bölündükten sonra ve sabitler farkıyla, $(\ell + 2\gamma - 1)(\mu + \gamma) - \frac12 \mu^2$, $\frac12 (\ell - \mu)^2 + 2\gamma (\ell - \mu)$ ve $-(\ell - \mu)$'dür. $\mu$'lü bütün terimler birbirini götürür. Demek ki $P(\ell) = \frac12 \ell^2 + (3\gamma - 1) \ell + c$'dir.
:::

::: solution exr:anex-kloosterman-powers
1. $r \bar r + q \bar q \equiv 1 \pmod{qr}$'dir, çünkü bu, $q$ modülünde ve $r$ modülünde geçerlidir. Demek ki her $u$ tam sayısı için $e(\frac{u}{qr}) = e(\frac{\bar r u}{q}) \, e(\frac{\bar q u}{r})$ olur. $u = ax + b\bar x$ alın. Çin kalan teoremine göre $\gcd(x, qr) = 1$ olan, $qr$ modülündeki $x$ sınıfları, $q$ modülündeki ve $r$ modülündeki böyle sınıfların ikilileridir. Demek ki toplam bu çarpımdır.
2. $x = u + p^m s$ yazın. Burada $u$, $p^m$ modülünde $p \nmid u$ olan sınıfların temsilcilerini, $s$ ise $p^m$ modülünü dolaşır. O zaman, $x$ ile çarpınca görüldüğü gibi, $\bar x \equiv \bar u - \bar u^2 p^m s \pmod{p^{2m}}$ olur. $e(\frac{(a - b \bar u^2) s}{p^m})$'nin $s$ üzerinden toplamı, $a u^2 \equiv b \pmod{p^m}$ ise $p^m$, değilse 0'dır. $p$ tek sayıysa ve $p \nmid ab$ ise bu denkliğin en çok iki $u$ çözümü vardır. Demek ki $|S(a, b; q)| \le 2 p^m$ olur.
:::

::: solution exr:anex-exponent-pairs
1. Üs $\frac{33}{100}$'dür; $\frac13$'ün biraz altındadır.
2. $f(n + h) - f(n)$ farkının, büyüklüğü $\frac{hD}{N}$ olan bir türevi vardır. Demek ki @eq:anex-difference-step, $|S|^2$'yi $\frac{N^2}{H} + N (\frac{HD}{N})^\kappa N^\lambda$'nın sabit bir katıyla sınırlar. İki terim $H^{\kappa + 1} = N^{1 + \kappa - \lambda} D^{-\kappa}$ için eşittir. Bu, $|S| = O(D^{\frac{\kappa}{2\kappa + 2}} N^{\frac{\kappa + \lambda + 1}{2\kappa + 2}})$ verir.
3. İkinci süreç $(0, 1)$'den $(\frac12, \frac12)$ verir. Bu, @thm:anex-second-derivative teoremindeki ilk terimdir. Birinci süreç sonra $(\frac16, \frac23)$'yi, yani @thm:anex-third-derivative teoremindeki ilk terimi verir. $\zeta(\frac12 + it)$ için $D = \frac tN$'dir ve fonksiyonel denklemle yalnız $N \le \sqrt t$ gerekir. $\lambda \ge \kappa + \frac12$ ise üs $\frac{\kappa + \lambda}{2} - \frac14$'tür. Demek ki $(0, 1)$, $\frac14$'ü; $(\frac16, \frac23)$, $\frac16$'yı verir. Daha çok adım daha küçük üsler verir; örneğin $(\frac{11}{82}, \frac{57}{82})$'den $\frac{27}{164} = 0.1646$ elde edilir.
:::

::: solution exr:anex-discrepancy
78498 asal vardır ve $78498^{-1/2} = 0.0036$'dır. $\{p\alpha\}$ sayılarını $y_1 \le \dots \le y_n$ olarak sıralayın. En büyük fark $\frac1n + \max_i(\frac in - y_i) - \min_i(\frac in - y_i)$'dir. `examples/T3/exponential/sums.go` içindeki `PrimePoints` ve `Discrepancy` fonksiyonları üç sayı için 0.0040, 0.0025 ve 0.0030 verir. Demek ki asalların katları, yaklaşık olarak rastgele noktalar kadar iyi dağılmıştır.
:::

::: solution exr:anex-lean
Lean'de `1 / 0` sayısı 0'dır. Bu yüzden ikinci sınırı bir çarpım olarak ifade ederiz: $2 \lVert \alpha \rVert \cdot |S| \le 1$. Bu, bir $\alpha$ tam sayısı için de doğrudur. $e(n\alpha)$ terimleri $z = e(\alpha)$'nın kuvvetleridir. `h1`, `h2` ve `h3` adımları; $|z - 1|$ için formül, sinüs için sınır ve $|z^N - 1|$ için sınırdır.

```lean
import Mathlib

open Finset

/-- The geometric sum with the phase `n * α`. The number `|α - round α|` is `‖α‖`. -/
theorem geometric_sum_bound (α : ℝ) (N : ℕ) :
    ‖∑ n ∈ range N, Complex.exp (Complex.I * (2 * Real.pi * α : ℝ)) ^ n‖ ≤ N ∧
    2 * |α - round α| *
      ‖∑ n ∈ range N, Complex.exp (Complex.I * (2 * Real.pi * α : ℝ)) ^ n‖ ≤ 1 := by
  set z := Complex.exp (Complex.I * (2 * Real.pi * α : ℝ)) with hz
  have hz1 : ‖z‖ = 1 := Complex.norm_exp_I_mul_ofReal _
  constructor
  · calc _ ≤ ∑ n ∈ range N, ‖z ^ n‖ := norm_sum_le _ _
      _ = N := by simp [hz1]
  · -- the distance from `z` to 1
    have h1 : ‖z - 1‖ = 2 * |Real.sin (Real.pi * (α - round α))| := by
      rw [hz, Complex.norm_exp_I_mul_ofReal_sub_one, mul_sub, mul_comm Real.pi (round α : ℝ),
        Real.sin_sub_int_mul_pi, abs_mul, abs_neg_one_zpow, one_mul]
      rw [show 2 * Real.pi * α / 2 = Real.pi * α by ring]
      simp
    have h2 : 2 * |α - round α| ≤ |Real.sin (Real.pi * (α - round α))| := by
      have hr : |Real.pi * (α - round α)| ≤ Real.pi / 2 := by
        rw [abs_mul, abs_of_pos Real.pi_pos]
        nlinarith [abs_sub_round α, Real.pi_pos]
      have := Real.mul_abs_le_abs_sin hr
      rwa [abs_mul, abs_of_pos Real.pi_pos, ← mul_assoc,
        div_mul_cancel₀ _ Real.pi_ne_zero] at this
    have h3 : ‖∑ n ∈ range N, z ^ n‖ * ‖z - 1‖ ≤ 2 := by
      rw [← norm_mul, geom_sum_mul]
      calc ‖z ^ N - 1‖ ≤ ‖z ^ N‖ + ‖(1 : ℂ)‖ := norm_sub_le _ _
        _ = 2 := by simp [hz1]; norm_num
    rw [h1] at h3
    nlinarith [norm_nonneg (∑ n ∈ range N, z ^ n)]
```
:::
