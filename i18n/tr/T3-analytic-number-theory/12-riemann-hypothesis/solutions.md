---
title: "Çözümler"
source: content/T3-analytic-number-theory/12-riemann-hypothesis/solutions.md
source_hash: "484eeef0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:anrh-opening
1. $0.6 - 100i$, $0.4 - 100i$ ve $0.4 + 100i$ noktaları da sıfır olurdu.
2. Doğrunun dışında bir sıfır, aynı yükseklikte ikinci bir sıfırla birlikte gelirdi ve o zaman iki sıfır eksik olurdu. Demek ki eksik sıfır doğrunun üzerindedir ve basittir. $Z$ fonksiyonu orada işaret değiştirir. İşaretleri eşit olan iki komşu arasında sıfırların sayısı çift sayıdır. Demek ki program bir boşluk bırakmıştır, örneğin aralığın bir ucunda.
:::

::: answer chk:anrh-equivalents
1. İntegral en çok $C \int_1^\infty x^{-\sigma - 1/2} \, dx = \frac{C}{\sigma - \frac12}$'dir. $\frac12 + i\gamma$, $m$ mertebeli bir sıfır olsaydı, $s = \sigma + i\gamma$ ve $\sigma \to \frac12$ için sol taraf $(\sigma - \frac12)^{-m}$ gibi büyürdü. Demek ki $m = 1$'dir.
2. Adım 1'in sınırı, sabit bir $A$ ile, yalnızca $\frac{1}{\zeta(s)} = O_\delta(|t|^A)$ verir. O zaman yeni düşey kenar $O(x^{1/2 + \varepsilon + A})$ olurdu.
3. $\sigma(12) = 1 + 2 + 3 + 4 + 6 + 12 = 28$'dir. @eq:anrh-robin eşitsizliğinin sağ tarafı $19.45$'tir, dolayısıyla eşitsizlik bozulur, ama $12$, 5040'tan büyük değildir. $H_{12} = 3.1032$ ile @eq:anrh-lagarias eşitsizliğinin sağ tarafı $28.32$'dir, dolayısıyla bu eşitsizlik geçerlidir.
:::

::: answer chk:anrh-hardy
1. İntegral $22.615 + 8.924 = 31.539$'dur. $Z$'nin integrali $22.615 - 8.924 = 13.691$'dir. $Z$'nin işareti hep aynı olsaydı, iki sayının mutlak değerleri eşit olurdu.
2. Adım 5'te. İşareti hep aynı olan gerçek bir fonksiyon için $\int |Z| = \big| \int Z \big|$'dir ve gerçek sürekli bir fonksiyonun işaret değişimi bir sıfırdır. Karmaşık fonksiyonlar için ikisi de yanlıştır.
3. $F'(t) = \frac12 \log \frac{t}{2\pi} - \log n$, $t = 2\pi n^2$'de $0$'dır. Demek ki bunlar $T \le 2\pi n^2 \le 2T$ olan $n$'lerdir.
:::

::: answer chk:anrh-density
1. $2\pi (0.8 - 0.5) = 1.885$.
2. O zaman $P = 1$ ve $f = \zeta - 1$'dir. @eq:anrh-density-balance içindeki birinci terim $T \log^4 T$'dir ve $T$'nin hiçbir kuvvetini kazanmayız.
3. $3(3 + 5\sigma) = 15(2 - \sigma)$ eşitliği $30\sigma = 21$ verir, dolayısıyla $\sigma = \frac{7}{10}$'dur.
:::

::: answer chk:anrh-short
1. Adım 2'de, integralin $1 - \eta$ üst sınırı için. Yoğunluk kestirimi $\sigma = 1$ yakınında $\log^6 T$ sıfıra izin verir. $\beta_\rho$'su 1'e yeterince yakın olan bir sıfırın katkısı $x^{\beta_\rho - 1} \approx 1$'dir ve bu, $0$'a yakınsamaz.
2. $1 - \frac1A$'dan $\theta > \frac{7}{12}$ ve $\theta > \frac{17}{30}$ elde ederiz.
3. Her $\theta > 1 - \frac{0.1}{6.4} = \frac{63}{64} = 0.984375$.
:::

::: answer chk:anrh-lindelof
1. Dışbükeylik $\mu_\zeta(\frac34) \le \frac{1}{12}$ verir. Demek ki $\mu_\zeta(\frac14) = \frac14 + \mu_\zeta(\frac34) \le \frac13$'tür.
2. Lemma $\sigma \ge \frac12 + 2\delta$ gerektirir ve sabitleri $\delta > 0$'a bağlıdır. $\sigma = \frac12$'de $\log \zeta$ fonksiyonunun tekillikleri vardır. $\mu_\zeta$'nın sürekliliği bu boşluğu kapatır.
:::

::: answer chk:anrh-turing
1. $N(g_n) = 1 + n$.
2. $N(1000)$, 648 ya da 649'dur. İkinci durumda bir sıfır eksiktir. Bu sıfır doğrunun üzerindedir ve basittir, çünkü doğrunun dışındaki sıfırlar aynı yükseklikte çiftler hâlinde gelir. Demek ki listenin tam olduğu ispatlanmamıştır.
3. $2 + \frac15 \log x_m$ sayısı $x_m - x_0$'a bölünür ve bu uzunluktan daha yavaş büyür.
:::

::: answer chk:anrh-consequences
1. En küçük kalan olmayan, $1 < a, b < n$ ile $n = ab$ olsaydı, $a$ ve $b$ kalan olurdu, dolayısıyla $n$ de kalan olurdu.
2. Adım 2'de. $\chi_0$ için $\frac{L'}{L}$ fonksiyonunun $1$'de bir kutbu vardır ve bu, $y$ ana terimini verir. O zaman karşılaştırmanın iki tarafı uyuşur.
3. Riemann hipotezi altında bile hiçbir kısmı. Teorem, $|\alpha| < 1$ için $F(\alpha, T)$ üzerinedir; yoğunluk ise bütün $\alpha$'ları gerektirir.
:::

::: answer chk:anrh-computing
1. $U = 650.0475$ sınırı $N(1000) = 650$'yi dışlamaz.
2. Çiftin üstünde listenin $K \le N(T) - 2$ elemanı vardır. Sınır, bütün $x_j$ noktaları için $U \ge N(T) \ge K + 2$'yi sağlar. Demek ki @alg:anrh-turing içindeki 3. adım hiçbir zaman “tam” döndürmez ve daha küçük bir adımla aramamız gerekir.
:::

## Alıştırmalar

::: solution exr:anrh-four-points
$\rho = \beta + i\gamma$ olsun. @eq:anzf-negative gereğince şeritte gerçek sıfır yoktur, dolayısıyla $\gamma \neq 0$'dır. $\rho$ ve $1 - \bar\rho = 1 - \beta + i\gamma$'nın yükseklikleri $\gamma$, $\bar\rho$ ve $1 - \rho$'nunkiler $-\gamma$'dır. Yüksekliği aynı olan iki sayı ancak ve ancak $\beta = \frac12$ ise eşittir. Demek ki $\beta = \frac12$ için iki, diğer durumlarda dört sayı vardır.
:::

::: solution exr:anrh-modulus
$\rho = \beta + i\gamma$ için $|\rho|^2 - |1 - \rho|^2 = \beta^2 - (1 - \beta)^2 = 2\beta - 1$'dir. Bu, ancak ve ancak $\beta = \frac12$ ise $0$'dır.
:::

::: solution exr:anrh-robin-values
$5040$ için örnek $19\,344 > 19\,237.1$ verir. $10\,080 = 2^5 \cdot 3^2 \cdot 5 \cdot 7$ için $\sigma = 63 \cdot 13 \cdot 6 \cdot 8 = 39\,312$'dir ve sağ taraf $39\,877.5$'tir. Demek ki eşitsizlik $10\,080$ için geçerlidir. $5040$ için bozulur, ama Robin ölçütü yalnızca $n > 5040$'tan söz eder. Sayılardan hiçbiri hipotezi çürütmez.
:::

::: solution exr:anrh-sign-change
$a$ ile $b$ arasında $Z$ fonksiyonunun sonlu sayıda sıfırı vardır. $Z$ bunların her birinde işaretini korusaydı $Z(a) Z(b) > 0$ olurdu. Demek ki $Z$ bir $t$'de işaret değiştirir. Bu $t$'nin yakınında $g(t) \neq 0$ olmak üzere $Z(u) = (u - t)^m g(u)$'dur ve $m$ tek sayıdır. $Z(u) = e^{i\vartheta(u)} \zeta(\frac12 + iu)$ ve $\vartheta$ analitik olduğundan $m$, $\zeta$'nın $\frac12 + it$ sıfırının mertebesidir. Mertebesi çift sayı olan sıfırlar işaret değişimi vermez. Böyle bir sıfır bilinmiyor.
:::

::: solution exr:anrh-lcm
@exr:cheb-lcm gereğince 4. madde, $n \ge 2$ tam sayıları için $\psi(n) = n + O(\sqrt n \log^2 n)$ olduğunu söyler. Bu, $x = n$ için 2. maddedir. Öbür yönde $x \ge 2$ ve $n = \lfloor x \rfloor$ olsun. O zaman $\psi(x) = \psi(n)$ ve $|x - n| < 1$'dir. Demek ki $\psi(x) = x + O(1) + O(\sqrt x \log^2 x)$'tir. Aynı akıl yürütme $O_\varepsilon(n^{1/2 + \varepsilon})$ ile de işler.
:::

::: solution exr:anrh-liouville
$\lambda(n) = \sum_{d^2 \mid n} \mu(\frac{n}{d^2})$ eşitliğinin iki tarafı da çarpımsaldır. $n = p^k$ için toplam $\sum_{2j \le k} \mu(p^{k - 2j})$'dir; bu, çift sayı olan $k$ için $1$, tek sayı olan $k$ için $-1$'dir. $n \le x$ üzerinden toplamak birinci formülü verir. İkincisi için onu yerine koyun:
$$ \sum_{d \le \sqrt x} \mu(d) L\Big( \frac{x}{d^2} \Big) = \sum_{d, e} \mu(d) M\Big( \frac{x}{d^2 e^2} \Big) = \sum_{m \le \sqrt x} M\Big( \frac{x}{m^2} \Big) \sum_{d \mid m} \mu(d) = M(x) . $$
Fonksiyonlardan biri $O_\varepsilon(x^{1/2 + \varepsilon})$ ise öbürü en çok $\sum_{d \ge 1} \big( \frac{x}{d^2} \big)^{1/2 + \varepsilon} = \zeta(1 + 2\varepsilon) \, x^{1/2 + \varepsilon}$'un sabit bir katıdır. Şimdi @thm:anrh-mobius teoremini kullanın.
:::

::: solution exr:anrh-hardy-interval
$H = T^a \le T$ olsun. Adım 1'de ana terim şimdi $H$'dir ve hatalar değişmez: $\int_T^{T+H} |Z| \, dt \ge H - O(T^{1/2})$. Adım 3 ve 4'teki sınırlar $[T, 2T]$'nin her alt aralığı için geçerlidir, dolayısıyla $\int_T^{T+H} Z \, dt = O(T^{7/8})$'dir. $Z$'nin işaret değişimi yoksa $T^a = O(T^{7/8})$'dir. Bu, $a > \frac78$ ve büyük $T$ için yanlıştır. Demek ki $\frac78 < a < 1$ olan her $a$ işler. $[T, 2T]$ aralığı, ortak noktası olmayan en az $\frac12 T^{1 - a}$ tane böyle aralık içerir. Demek ki bir $c_a > 0$ ile $N_0(T) \ge c_a T^{1 - a}$'dır, yani neredeyse $T^{1/8}$'dir.
:::

::: solution exr:anrh-few-zeros
$f = \zeta$, $a = \frac12 + \frac\delta2$, $b = 3$ ve $T_1 = 2$ alın. $T_2$, $[T, T + 1]$ içinde, bir sıfırın yüksekliği olmayan bir sayı olsun. Saydığımız her sıfırın @eq:anrh-littlewood eşitliğinin sol tarafına katkısı en az $2\pi \cdot \frac\delta2$'dir. Sağ tarafta logaritma içbükeydir, dolayısıyla Jensen eşitsizliği ve @thm:anzf-mean-square şunu verir:
$$ \int_2^{T_2} \log |\zeta(a + it)| \, dt \le \frac{T_2 - 2}{2} \log\Big( \frac{1}{T_2 - 2} \int_2^{T_2} |\zeta(a + it)|^2 \, dt \Big) = O_\delta(T) . $$
$\sigma = 3$ üzerinde $\big| \log |\zeta| \big| \le \log \zeta(3)$'tür ve bu $O(T)$ verir. @prop:anxf-s-bound ispatı, $\frac12 \le \sigma \le 3$ için $\arg \zeta(\sigma + iT_2) = O(\log T)$ olduğunu gösterir. Demek ki sağ taraf $O_\delta(T)$'dir ve $N(\frac12 + \delta, T) = O_\delta(T)$'dir. $N(T)$ yaklaşık $\frac{T}{2\pi} \log T$ olduğundan, hemen hemen bütün sıfırlar $\frac12 + \delta$'nın solundadır.
:::

::: solution exr:anrh-density-exponent
$1 - \theta < a < \frac1A \le \frac12$ olan bir $a$ seçin ve $T = x^a$ olsun. @thm:anrh-hoheisel ispatının Adım 1'i değişmez. Adım 2'de $\beta_\rho \le \frac12$ olan sıfırların katkısı $O(x^{a - 1/2} \log x) = o(1)$'dir. $N(\frac12, T) x^{-1/2}$ sayısının sınırı da aynıdır. İntegralde şu geçerlidir:
$$ N(u, T) \, x^{u - 1} = O\big( x^{-(1 - Aa)(1 - u)} \log^B T \big) , \qquad 1 - Aa > 0 . $$
Demek ki ikinci terim $O_a\big( x^{-(1 - Aa)\eta} \log^B T \big)$'dir. Vinogradov-Korobov bölgesinde $\eta \log x$ en az $c'' (\log T)^{1/3} (\log\log T)^{-1/3}$'tür, dolayısıyla $x^{-(1 - Aa)\eta}$, $\frac{1}{\log T}$'nin her kuvvetinden küçüktür. Adım 4 değişmez. $A = \frac{12}{5}$ için her $\theta > \frac{7}{12}$'yi elde ederiz.
:::

::: solution exr:anrh-lindelof-density
*Adım 1: dışbükey bir fonksiyon.* $F$, $\frac12 \le \sigma \le 2$ için holomorf olsun ve $F(s) = O(\frac{1}{1 + t^2})$ olsun. Fourier dönüşümü teorisi, bütün $\sigma$'lar için aynı $g$ fonksiyonuyla $F(\sigma + it) = \int g(u) e^{(\sigma + it)u} \, du$ verir. Demek ki $I(\sigma) = \int |F(\sigma + it)|^2 \, dt = 2\pi \int |g(u)|^2 e^{2\sigma u} \, du$'dur ve Hölder eşitsizliği gereğince $\log I(\sigma)$ dışbükeydir.

*Adım 2: iki kareler ortalaması.* Şunu alın:
$$ F(s) = f(s) \, \frac{s - 1}{s + 1} \, \exp\Big( \Big( \frac{s - \frac32 iT}{T} \Big)^2 \Big) , \qquad f = \zeta P - 1 , \quad X = T . $$
Kesir, $\zeta$'nın kutbunu giderir. Son çarpan $T - 1 \le t \le 2T + 1$ için alttan sınırlıdır ve $|t| \ge 4T$ için hızla azalır. $\sigma = \frac12$ üzerinde Lindelöf hipotezi $\zeta = O_\varepsilon((1 + |t|)^\varepsilon)$ verir ve $P$'nin, uzunluğu $V \ge T$ olan bir aralık üzerinden kareler ortalaması @thm:anls-mean-value gereğince $O(V \log T)$'dir. Demek ki $I(\frac12) = O_\varepsilon(T^{1 + 2\varepsilon})$'dur. $\sigma_2 = 1 + \frac{1}{\log T}$ üzerinde $|c_n| \le \tau(n)$ olmak üzere $f = \sum_{n > T} c_n n^{-s}$'dir. Ortalama değer teoremi şunu verir:
$$ I(\sigma_2) = O\Big( \sum_{n > T} \frac{\tau(n)^2}{n^{2\sigma_2}} (T + n) \Big) = O\big( \zeta(1 + \tfrac{2}{\log T})^4 \big) = O(\log^4 T) . $$

*Adım 3: doğruların arasında.* $\frac12 \le \sigma_0 \le 1$ için dışbükeylik, $\lambda = \frac{\sigma_2 - \sigma_0}{\sigma_2 - \frac12} \le 2(1 - \sigma_0) + \frac{2}{\log T}$ ile $I(\sigma_0) \le I(\frac12)^\lambda I(\sigma_2)^{1 - \lambda}$ verir. Demek ki $\int_{T-1}^{2T+1} |f(\sigma_0 + it)|^2 \, dt = O_\varepsilon(T^{2(1 - \sigma_0) + 3\varepsilon})$'dur.

*Adım 4: sıfırlar.* $\sigma \ge \frac12 + \frac{1}{\log T}$ için $\sigma_0 = \sigma - \frac{1}{\log T}$ koyun. @thm:anrh-density ispatındaki Adım 2, 4 ve 5, $X = T$ ile işler. Orada $\sigma = 3$ doğrusunun katkısı $O(T^{-3} \log^2 T)$'dir. Demek ki her blokta $O_\varepsilon(T^{2(1 - \sigma) + 4\varepsilon})$ sıfır vardır. Daha küçük $\sigma$ için bütün sıfırlar için olan $O(T \log T)$ sınırı yeter. Bu, bütün $\sigma$'lar için yoğunluk hipotezidir. Ingham aynısını $\mu_\zeta(\frac12) \le c$ ile yaptı ve $A = 2 + 4c$'yi buldu [@ingham1937].
:::

::: solution exr:anrh-least-prime
$C \ge 10$ olmak üzere $x = C \varphi(q)^2 \log^4 q$ olsun. $\varphi(q)^2 \ge \frac q2$ ve $\log^4 2 > 0.23$ olduğundan $x \ge q$'dur. $k \ge 2$ olan $p^k \le x$ asal kuvvetlerinin $\psi(x; q, a)$'ya katkısı $O(\sqrt x)$'tir. Buradan şu bulunur:
$$ \sum_{p \le x, \ p \equiv a \, (q)} \log p = C \varphi(q) \log^4 q + O\big( \sqrt C \, \varphi(q) \log^2 q \, \log^2 x \big) . $$
Burada $\log x = O\big( (1 + \log C) \log q \big)$'dur. Demek ki hatanın ana terime oranı $O\big( (1 + \log C)^2 / \sqrt C \big)$'dir. Büyük bir mutlak $C$ için bu oran 1'den küçüktür ve toplam pozitiftir.
:::

::: solution exr:anrh-moments
$0 < \eta \le \min(\sigma - \frac12, \frac12)$ ve $\sigma - \eta \neq 1$ olsun ve $1 \le t \le T$ olsun. Mellin ters dönüşümü gereğince $\operatorname{Re} w = 2$ üzerinde $e^{-u} = \frac{1}{2\pi i} \int \Gamma(w) u^{-w} \, dw$'dir. Buradan şu bulunur:
$$ D(s) = \sum_{n = 1}^\infty \frac{d_k(n)}{n^s} \, e^{-n/N} = \frac{1}{2\pi i} \int_{2 - i\infty}^{2 + i\infty} \Gamma(w) \, \zeta(s + w)^k N^w \, dw . $$
Doğruyu, $\operatorname{Re}(s + w) \ge \frac12$ olan $\operatorname{Re} w = -\eta$'ya kaydırın. $w = 0$'daki kutup $\zeta(s)^k$'yi verir. $\zeta^k$'nin $w = 1 - s$'deki kutbu $O(N e^{-t})$ verir, çünkü $\Gamma$, bir kuvvet çarpanı farkıyla, $e^{-\pi |\operatorname{Im} w|/2}$ gibi azalır. Yeni doğru üzerinde Lindelöf hipotezi ve @prop:anrh-growth-exponent gereğince $\zeta(s + w) = O_\varepsilon((t + |w| + 1)^\varepsilon)$'dur. Demek ki $E(s) = O_\varepsilon(N^{-\eta} T^\varepsilon + N e^{-t})$ olmak üzere $\zeta(s)^k = D(s) + E(s)$'dir.

$N = T^{1/4}$ için $\int_1^T |E|^2 \, dt = O(T^{1 - \eta/2 + 2\varepsilon} + T^{1/2}) = o(T)$ elde ederiz. Şimdi @thm:anls-mean-value şunu verir:
$$ \int_1^T |D(\sigma + it)|^2 \, dt = \sum_{n = 1}^\infty \frac{d_k(n)^2}{n^{2\sigma}} \, e^{-2n/N} (T + O(n)) . $$
$d_k(n) = O_\varepsilon(n^\varepsilon)$ olduğundan $O(n)$'li terimlerin toplamı $O(N^{1 + \varepsilon}) = o(T)$'dir. Seri $2\sigma > 1$ için yakınsadığından öbür kısım $T \big( \sum d_k(n)^2 n^{-2\sigma} + o(1) \big)$'dir. $D \bar E$ için Cauchy-Schwarz eşitsizliği ispatı tamamlar.
:::

::: solution exr:anrh-hardy-theta
1. $\Lambda(s) = \pi^{-s/2} \Gamma(\frac s2) \zeta(s)$ olsun; öyleyse $H(t) = \Lambda(\frac12 + it)$'dir. Bu fonksiyon gerçektir ve çift fonksiyondur. $e^{-u} = \frac{1}{2\pi i} \int \Gamma(w) u^{-w} \, dw$'yi $u = \pi n^2 z$ ve $w = \frac s2$ ile yerine koyarız. $n$ üzerinden toplam şudur:
$$ \omega(z) = \frac{1}{4\pi i} \int_{2 - i\infty}^{2 + i\infty} \Lambda(s) \, z^{-s/2} \, ds \qquad (z > 0) . $$
Doğruyu $\sigma = \frac12$'ye kaydırın. $1$'deki kutbun rezidüsü 1'dir ve $\frac12 z^{-1/2}$ verir. $H(t)$, $t$'nin bir kuvveti çarpanı farkıyla $e^{-\pi |t|/4}$ gibi azaldığından, iki taraf da $\operatorname{Re} z > 0$ için holomorftur. $z = e^{2i\alpha}$ için $z^{-1/4 - it/2} = e^{-i\alpha/2} e^{\alpha t}$'dir ve şu bulunur:
$$ \omega(e^{2i\alpha}) = \tfrac12 e^{-i\alpha} + \frac{e^{-i\alpha/2}}{4\pi} \int_{-\infty}^\infty H(t) \, e^{\alpha t} \, dt . $$
Son integral $2 \int_0^\infty H(t) \cosh(\alpha t) \, dt$'dir. $2\pi e^{i\alpha/2}$ ile çarpın ve $\pi e^{-i\alpha/2} = 2\pi \cos\frac\alpha2 - \pi e^{i\alpha/2}$ eşitliğini kullanın.

2. $\theta = 1 + 2\omega$ olsun. $e^{-\pi i n^2} = (-1)^n$ olduğundan $\omega(i + \delta) = 2\omega(4\delta) - \omega(\delta)$'dır. Demek ki $\frac12 + \omega(i + \delta) = \theta(4\delta) - \frac12 \theta(\delta)$'dır. $\theta(\delta) = \delta^{-1/2} \theta(\frac1\delta)$ gereğince bu, istediğimiz gibi, $\frac12 \delta^{-1/2} \big( \theta(\frac{1}{4\delta}) - \theta(\frac1\delta) \big)$'dır. $\alpha = \frac\pi4 - \kappa$ için, $\delta = 2\kappa + O(\kappa^2)$ olmak üzere $e^{2i\alpha} = i e^{-2i\kappa} = i + \delta$'dır. Demek ki $\operatorname{Re} \frac1\delta \to \infty$'dur, bu büyüme $\frac{1}{2\kappa}$ gibidir ve $\omega(\frac{1}{4\delta})$ üstel olarak küçüktür. Fonksiyon ve $\alpha$'ya göre bütün türevleri $\alpha \to \frac\pi4$ için $0$'a yakınsar.

3. 1\. maddenin $\alpha$'ya göre tam olarak $2n$ kez türevini alın ve $\alpha \to \frac\pi4$ olsun. $H$'nin $t \ge T_0$ için işareti hep aynıysa, monoton yakınsaklık integral altında limite izin verir:
$$ \int_0^\infty H(t) \, t^{2n} \cosh\frac{\pi t}{4} \, dt = (-1)^{n + 1} \, 2\pi \, 4^{-n} \cos\frac\pi8 \qquad (n = 0, 1, 2, \dots) . $$
$t \ge T_0$ için $H \ge 0$ olduğunu varsayın ve $n$'yi çift sayı alın. Sağ taraf negatiftir, dolayısıyla, $K$, $n$'den bağımsız olmak üzere, şu bulunur:
$$ \int_{T_0}^\infty H(t) \, t^{2n} \cosh\frac{\pi t}{4} \, dt \le \int_0^{T_0} |H(t)| \, t^{2n} \cosh\frac{\pi t}{4} \, dt \le K \, T_0^{2n} $$
Ama sol taraf en az $m \, (2T_0)^{2n}$'dir; burada $m > 0$, $H(t) \cosh\frac{\pi t}{4}$'ün $[2T_0, 2T_0 + 1]$ üzerindeki integralidir. Bu, büyük $n$ için yanlıştır. $t \ge T_0$ için $H \le 0$ ise $n$'yi tek sayı alın. Demek ki $H$ sonsuz kez işaret değiştirir ve $Z$ de öyle.
:::

::: solution exr:anrh-log-zeta-sharp
$0 < \varepsilon \le 1 - \sigma$ olsun. @lem:anrh-log-zeta ispatındaki Adım 2'yi, $\frac12(\sigma - \frac12)$'den de küçük olan bir $\delta < \frac\varepsilon4$ ile alın. $\sigma_1 \to \infty$ için $\lambda$ sayısı $2(1 + \delta - \sigma) = 2 - 2\sigma + 2\delta$'ya yakınsar. Demek ki sabit bir $\sigma_1$ için $\lambda \le 2 - 2\sigma + \varepsilon$'dur. O zaman $M_2 \le M_1^{1 - \lambda} M_3^\lambda$, sabit olan $M_1$ ve $M_3 = O_\delta(\log t)$ ile, büyük $t$ için iddiayı verir. Sınırlı bir aralıktaki $t$ için fonksiyon sınırlıdır.
:::

::: solution exr:anrh-argument
$L = \log t$ olsun; öyleyse $y = \sqrt L$ ve $\log y = \frac12 \log\log t$'dir. Sıfırların yüksekliği olmayan büyük $t$'lere bakmak yeter. Hipotez altında şu geçerlidir:
$$ f(\sigma) = \sum_\rho \frac{\sigma - \frac12}{(\sigma - \frac12)^2 + (t - \gamma_\rho)^2} . $$

*Madde 1.* $u > 0$ için $\operatorname{Re} w = 2$ üzerinde $\frac{1}{2\pi i} \int u^w w^{-2} \, dw$ integrali $\max(\log u, 0)$'dır. Demek ki alıştırmadaki integral $\sum_n \Lambda(n) k(n) n^{-s}$ verir; burada $n \le y$ için $k(n) = 1$, $y \le n \le y^2$ için $k(n) = \frac{\log(y^2/n)}{\log y}$ ve $n > y^2$ için $k(n) = 0$'dır. $\frac12 < \sigma \le 2$ olmak üzere doğruyu $\operatorname{Re}(s + w) = -\frac12$'ye kaydırın. $w = 0$'da rezidü $-\frac{\zeta'}{\zeta}(s)$'dir. $\zeta$'nın kutbu $O(\frac{y}{t^2})$ verir. Yeni doğru üzerinde $|y^w| \le \frac1y$ ve $\frac{\zeta'}{\zeta}(s + w) = O(\log(t + |w|))$'dir, dolayısıyla integral $O(\frac Ly)$'dir. Bu yüzden şu geçerlidir:
$$ -\frac{\zeta'}{\zeta}(s) = \sum_{n \le y^2} \frac{\Lambda(n) k(n)}{n^s} + \sum_\rho \frac{y^{2(\rho - s)} - y^{\rho - s}}{(\rho - s)^2 \log y} + O(\sqrt L) . $$

*Madde 2.* $\rho$ üzerinden toplamın her terimi en çok $\frac{2 y^{1/2 - \sigma}}{\log y} \cdot \frac{1}{|\rho - s|^2}$'dir. Demek ki toplam en çok $\frac{2 y^{1/2 - \sigma}}{(\sigma - \frac12) \log y} f(\sigma)$'dır. $\sigma_1$'de bu, $e^{-2} f(\sigma_1)$'dir. $n$ üzerinden toplam $O\big( \sum_{n \le y^2} \Lambda(n) n^{-1/2} \big) = O(y)$'dir. $s_1 = \sigma_1 + it$ ile $\big| \frac{\zeta'}{\zeta}(s_1) \big| \le e^{-2} f(\sigma_1) + O(\sqrt L)$'dir. @eq:anzf-log-derivative eşitliğinin gerçek kısmı ve Stirling formülü şunu verir:
$$ f(\sigma_1) = \tfrac12 L + \operatorname{Re} \frac{\zeta'}{\zeta}(s_1) + O(1) \le \tfrac12 L + e^{-2} f(\sigma_1) + O(\sqrt L) . $$
Demek ki $f(\sigma_1) = O(L)$'dir. $\frac{f(\sigma)}{\sigma - 1/2}$ oranı $\sigma$ büyüdükçe azalır. Dolayısıyla $\sigma_1 \le \sigma \le 2$ için $\rho$ üzerinden toplam en çok $y^{1/2 - \sigma} f(\sigma_1) = O(y^{1/2 - \sigma} L)$'dir.

*Madde 3.* $\pi S(t) = -\int_{1/2}^\infty \operatorname{Im} \frac{\zeta'}{\zeta}(\sigma + it) \, d\sigma$'dır ve $\sigma \ge 2$ kısmı $O(1)$'dir. $\sigma_1 \le \sigma \le 2$ için üç terim şunu verir:
$$ O\Big( \sum_{n \le y^2} \frac{\Lambda(n)}{\sqrt n \, \log n} \Big) + O\Big( \frac{L}{\log y} \Big) + O(\sqrt L) = O\Big( \frac{L}{\log L} \Big) . $$
$a = \sigma_1 - \frac12 = \frac{2}{\log y}$ olsun. $\frac12 < \sigma \le \sigma_1$ için $v = \sigma - \frac12$ koyun ve $s_1$ ile karşılaştırın. @eq:anzf-log-derivative gereğince şu geçerlidir:
$$ \operatorname{Im} \frac{\zeta'}{\zeta}(s) = \operatorname{Im} \frac{\zeta'}{\zeta}(s_1) - \sum_\rho \frac{(t - \gamma_\rho)(a^2 - v^2)}{(v^2 + (t - \gamma_\rho)^2)(a^2 + (t - \gamma_\rho)^2)} + O(1) . $$
Birinci terim $O(L)$'dir ve $a$ uzunluğundaki bir aralık üzerinde integrali $O(\frac{L}{\log L})$'dir. Tek bir sıfır için $\int_0^\infty \frac{|t - \gamma|}{v^2 + (t - \gamma)^2} \, dv = \frac\pi2$'dir. Demek ki toplamın katkısı en çok $\frac\pi2 \sum_\rho \frac{a^2}{a^2 + (t - \gamma_\rho)^2} = \frac\pi2 \, a \, f(\sigma_1) = O(\frac{L}{\log L})$'dir.
:::

::: solution exr:anrh-montgomery
1. $\int_0^\infty e^{-2v} (e^{iuv} + e^{-iuv}) \, dv = \frac{1}{2 - iu} + \frac{1}{2 + iu} = \frac{4}{4 + u^2}$'dir. $u = \gamma - \gamma'$ ile çift toplam şudur:
$$ \int_{-\infty}^\infty e^{-2|v|} \, \Big| \sum_{0 < \gamma \le T} T^{i\alpha\gamma} e^{i\gamma v} \Big|^2 \, dv \ge 0 . $$
$\gamma$ ile $\gamma'$'nün yer değiştirmesi, $\alpha$'nın yerine $-\alpha$ koyar ve toplamı değiştirmez.

2. Bu bir okuma ödevidir. Ana çizgiler şöyledir. $\alpha = 0$ yakınında $F(\alpha, T)$ fonksiyonunun, integrali 1 olan bir tepesi vardır; sabit tutulan bir $\alpha \neq 0$ için limit bunu göstermez. $F$'yi, $0 < \lambda < 1$ olmak üzere $\frac1\lambda \max\big( 0, 1 - \frac{|\alpha|}{\lambda} \big)$ ile çarpın ve integralleyin. Tepe $\frac1\lambda$, $|\alpha|$ ise $\frac\lambda3$ verir. Öbür tarafta, $x = \frac{\lambda}{2} (\gamma - \gamma') \log T$ olmak üzere $\big( \frac{\sin x}{x} \big)^2 \frac{4}{4 + (\gamma - \gamma')^2} \ge 0$ ağırlığıyla sıfır çiftleri üzerinden bir toplam durur. $\gamma = \gamma'$ olan çiftler $\sum_\rho m_\rho$ verir; burada $m_\rho$, $\rho$'nun mertebesidir ve her sıfır mertebesiyle sayılır. Demek ki $\sum_\rho m_\rho \le \big( \frac1\lambda + \frac\lambda3 + o(1) \big) N(T)$'dir. $\lambda \to 1$ için sınır $\frac43 N(T)$'dir. $m_\rho \ge 2$ için $2 - m_\rho \le 0$ olduğundan, basit sıfırların sayısı en az $\sum_\rho (2 - m_\rho) \ge \big( \frac23 - o(1) \big) N(T)$'dir.
:::

::: solution exr:anrh-compute
| $T$ | $T$'ye kadar işaret değişimleri | $x_m$ | $U$ |
| --- | --- | --- | --- |
| 200 | 79 | 210 | 79.8075 |
| 300 | 138 | 315 | 138.6915 |
| 1000 | 649 | 1010 | 649.8188 |

Her satırda $U < K + 1$'dir, dolayısıyla liste tamdır. $T = 1000$ için $x_m = 1005$ noktası 650.0475 verir ve fazla yakındır. `examples/T3/critical` paketi bu programları içerir. Öbür $x_j$ noktaları, $T$'nin üstündeki komşu sıfırların arasındadır.
:::

::: solution exr:anrh-lean
Mathlib'de ifadenin iki istisnası vardır: $s = -2(n + 1)$ aşikâr sıfırları ve $s = 1$ noktası. Birincilerin gerçek kısmı negatiftir, ikincisinin gerçek kısmı 1'dir. Demek ki hiçbiri açık şeritte değildir.

```lean
import Mathlib

theorem re_eq_half (h : RiemannHypothesis) {s : ℂ} (hs : riemannZeta s = 0)
    (h0 : 0 < s.re) (h1 : s.re < 1) : s.re = 1 / 2 := by
  refine h s hs ?_ ?_
  · rintro ⟨n, rfl⟩
    norm_num at h0
    have := n.cast_nonneg (α := ℝ)
    linarith
  · rintro rfl
    simp at h1
```
:::
