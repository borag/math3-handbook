---
title: Çözümler
source: content/P7-mathematical-statistics/03-unbiased-estimation/solutions.md
source_hash: "dcf79b86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:unbi-opening
1. Oran $\frac{2}{10} = 0.2$'dir. Ötekiler $e^{-2} = 0.1353$ ve $0.9^{20} = 0.1216$'dır.
2. @eq:unbi-silent-mean içindeki gibi $a^S$'nin ortalaması $e^{-10\lambda(1 - a)}$'dır. Bu, her $\lambda$ için ancak ve ancak $a = 0.8$ ise $e^{-2\lambda}$'dır. $0.8^S$ kestirimi, sonraki iki saniyede hiç parçacık olmama olasılığı için işe yarar.
3. $x = \frac{\lambda}{10}$ ile iddia $x < e^x - 1$'dir ve bu her $x > 0$ için doğrudur.
:::

::: answer chk:unbi-umvu
1. $\theta_0 \in \Theta$ ve $U$, sıfırın $\theta_0$ noktasındaki varyansı sonlu olan bir yansız kestiricisi olsun. O zaman $E_{\theta_0}((\delta_1 + \delta_2) U) = 0 + 0$ olur. $\delta_1 + \delta_2$'nin varyansı sonludur, bu yüzden @thm:unbi-zero-covariance uygulanır.
2. $p(2 - p) = 1 - (1 - p)^2$ olduğundan $a = 1$ ve $b - a = -1$ gerekir. Demek ki $j \ne 0$ için $\delta(j) = 1$ ve $\delta(0) = 0$'dır. Bu, $\{X \ne 0\}$ olayının göstergesidir.
3. $E_\theta X^2 = \theta^2 + 1$'dir, bu yüzden $X^2 - 1$ yansızdır. @thm:smod-full-rank-complete gereğince $X$ istatistiği tam ve yeterlidir ve $X^2$'nin varyansı sonludur. Demek ki @thm:unbi-convex-loss gereğince $X^2 - 1$ en iyisidir. $\lvert X \rvert < 1$ için bir karenin negatif bir kestirimidir.
:::

::: answer chk:unbi-methods
1. @ex:unbi-bernoulli gereğince $\binom72 / \binom{10}{2} = \frac{21}{45} = 0.4667$'dir. Bu, $0.7^2 = 0.49$'dan küçüktür. Oranın karesi ortalamada $\frac{p(1 - p)}{10}$ kadar fazla büyüktür.
2. Kestirim $4 \cdot \frac54 - 1 = 4$'tür. $N = n = 4$ için varyans $0$'dır, çünkü örneklem bütün sayıları içerir.
3. $a^S$'nin ortalaması $e^{-10\lambda(1 - a)}$'dır, bu yüzden $a = 0.7$ olur. $0.7^S$ kestiriminin değerleri $(0, 1]$ içindedir ve $S$ ile azalır. Tek bir sayımdan elde edilenin aksine işe yarar.
:::

::: answer chk:unbi-information
1. Tek bir atış $x \in \{0, 1\}$'in skoru $\frac{x}{p} - \frac{1 - x}{1 - p} = \frac{x - p}{p(1 - p)}$'dir. Demek ki $n$ atışın $p$ hakkındaki bilgisi $\frac{n}{p(1 - p)}$'dir. $\eta = \ln \frac{p}{1 - p}$ için $\frac{dp}{d\eta} = p(1 - p)$'dir. @eq:unbi-reparametrize gereğince $\eta$ hakkındaki bilgi $n p(1 - p)$, yani turaların sayısının varyansıdır.
2. $(0, \theta)$ üzerinde yoğunluk $\frac1\theta$, logaritmasının türevi $-\frac1\theta$'dır. Ortalama $0$ değil, $-\frac1\theta$'dır; demek ki madde 4 geçerli olmaz.
3. $\theta = 0$ noktasında skor $X$'tir. İşareti verildiğinde $X$'in koşullu ortalaması $\pm \sqrt{2/\pi}$'dir ve bu, $T$'nin skorudur. Demek ki $I_T(0) = \frac2\pi = 0.637$'dir. İşaret, bilginin yaklaşık üçte ikisini korur.
:::

::: answer chk:unbi-cramer-rao
1. Bilinen bir $\theta_2$ için $\frac{1}{I_{11}} = \frac12$'dir. Ters matris $\begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix}$'dir, bu yüzden bilinmeyen bir $\theta_2$ için $1$'dir. Gerçekten $I_{11 \cdot 2} = 2 - 1 = 1$ olur.
2. Burada $\dot\psi = (1, -1)$'dir ve alt sınır $1 + 2 + 2 = 5$'tir.
3. $cX$ istatistiğinin ortalaması $\psi(\theta) = c\theta$'dır, bu yüzden $\theta$'nın bir yansız kestiricisi değildir. Onun için alt sınır $c \cdot 1 \cdot c = c^2$'dir ve bu, varyansına eşittir.
:::

::: answer chk:unbi-hcr
1. Burada $L = e^{h(X - \theta) - h^2/2}$'dir. $L^2$'nin ortalaması $e^{2h^2 - h^2} = e^{h^2}$, dolayısıyla $\chi^2 = e^{h^2} - 1$'dir. Sınır $\frac{h^2}{e^{h^2} - 1}$'dir. Her $h \ne 0$ için $1$'in altındadır ve $h \to 0$ iken $1$'e yakınsar. Demek ki supremum $1$'dir, yani Cramér-Rao alt sınırıdır.
2. $n = 1$ için $\frac{1}{1 - u} - 1 = \frac{u}{1 - u}$'dur ve fonksiyon $u(1 - u)$'dur. Sınır, $u = \frac12$ için, $\frac{\theta^2}{4}$'tür. En iyi yansız kestirici $2X$'in varyansı $\frac{\theta^2}{3}$'tür.
3. Şimdi $h$ bir tam sayıdır. $\frac{h^2}{e^{h^2} - 1}$ fonksiyonu $\lvert h \rvert$ ile azalır, bu yüzden en iyi sınır $h = \pm 1$ içindir. Bu, $\frac{1}{e - 1} = 0.582$'dir.
:::

::: answer chk:unbi-van-trees
1. Veri olmadan en iyi $T$ bir sabittir ve en küçük sol taraf önselin varyansıdır. Demek ki yoğunluğu $w$ olan bir $\theta$ değişkeni için $\operatorname{Var} \theta \ge \frac{1}{J(w)}$ olur.
2. Bu yoğunluk uçlarda $0$ değildir. Bu yüzden @eq:unbi-parts içindeki türevin integralinden $\pm m$ noktalarındaki terimler kalır.
3. $n$ bilgisiyle sınır $\frac{1}{n + \pi^2/m^2}$'dir. Bu ancak ve ancak $\frac{\pi^2}{m^2} \le \frac n9$, yani $m \ge \frac{3\pi}{\sqrt n} = \frac{9.42}{\sqrt n}$ ise en az $\frac{0.9}{n}$'dir.
:::

::: answer chk:unbi-u-statistics
1. $2 \sum_{i < j} X_i X_j = n^2 \bar X^2 - \sum_i X_i^2 = n(n - 1) \bar X^2 - (n - 1) S^2$'dir. Demek ki U-istatistiği $\bar X^2 - \frac{S^2}{n}$'dir. $\mu^2$'yi kestirir. Burada $h_1(x) = \mu x$ ve $\zeta_1 = \mu^2 \sigma^2$'dir. Dağılım bir nokta kütlesi değilse bu ancak ve ancak $\mu = 0$ ise $0$'dır.
2. $r = 1$ ile $h(x) = \mathbf{1}\{x \le t\}$ çekirdeği, $t$'yi aşmayan değerlerin oranını verir. Varyansı $\frac{\zeta_1}{n} = \frac{F(t)(1 - F(t))}{n}$'dir.
3. $1, 2, 4$ mutlak değerlerinin rankları $1, 2, 3$'tür ve pozitif değerlerin rankları $2$ ve $3$'tür. Demek ki $W^+ = 5$'tir. Toplamı pozitif olan $i \le j$ çiftleri $(2, 2)$, $(4, 4)$, $(-1, 2)$, $(-1, 4)$ ve $(2, 4)$'tür; bunlar da beş tanedir.
:::

::: answer chk:unbi-random-effects
1. Parti ortalamaları $2$ ve $6$, bütün değerlerin ortalaması $4$'tür. Demek ki $M_B = S_B = 2 \cdot (4 + 4) = 16$, $S_W = 2 + 8 = 10$ ve $M_W = 5$'tir. Kestirimler $\hat\sigma^2 = 5$ ve $\hat\sigma_A^2 = \frac{16 - 5}{2} = 5.5$'tir.
2. $\bar X$'in varyansı $\frac{\tau^2}{30}$'dur ve $M_B$, $\tau^2$'yi kestirir. Demek ki standart sapma yaklaşık $\sqrt{11271.5/30} = 19.4$'tür. Varyansı $M_W$ olan otuz bağımsız değer $\sqrt{2451.25/30} = 9.0$ verirdi. Bir partinin değerleri bağımsız değildir.
3. Yaklaşık $\frac12$. İki kareler ortalamasının da ortalaması $\sigma^2$'dir ve büyük $k$ için $M_B - M_W$'nin dağılımı, ortalaması $0$ olan neredeyse normal bir dağılımdır.
:::

::: answer chk:unbi-computing
1. $f(t) = a + bt + ct^2$ olsun. O zaman $\frac{f(t + \varepsilon) - f(t - \varepsilon)}{2\varepsilon} = b + 2ct = f'(t)$ olur. Bu, yoğunluğun logaritmasının $-\frac12 (x - \theta)^2$ artı bir sabit olduğu $N(\theta, 1)$ için geçerlidir.
2. $b$'ye göre skor $-\frac ab$ terimini kaybeder, bu yüzden ortalaması $0$ değil, $\frac{ab}{b^2} = 2$ olur. $a$'ya göre skor $-\ln b$ terimini kaybeder; bu terim $b = 1$ için $0$'dır, bu yüzden ortalaması $0$ kalır. Program yaklaşık $(0, 2)$ ve büyük bir $z$ bildirir.
3. Burada $\bar X^2 = 4$'tür ve ikisinden biri olmadan elde edilen değerler $9$ ve $1$'dir. Demek ki $\hat\psi_J = 2 \cdot 4 - \frac12 (9 + 1) = 3 = X_1 X_2$ olur. Bu, $xy$ çekirdekli U-istatistiğidir.
:::

## Alıştırmalar

::: solution exr:unbi-poisson-square
$S$ toplamı yeterli ve tamdır ve dağılımı, ortalaması $n\lambda$ olan Poisson dağılımıdır. Demek ki $E_\lambda S(S - 1) = \sum_{s \ge 2} e^{-n\lambda} \frac{(n\lambda)^s}{(s - 2)!} = n^2 \lambda^2$ olur. En iyi yansız kestirici $\frac{S(S - 1)}{n^2}$'dir. $S$'nin bütün momentleri sonludur.
:::

::: solution exr:unbi-exponential-information
Tek bir değerin $\beta$'ya göre skoru $-\frac1\beta + \frac{x}{\beta^2}$, bunun varyansı $\frac{\beta^2}{\beta^4} = \frac{1}{\beta^2}$'dir. Demek ki $\beta$ hakkındaki bilgi $\frac{n}{\beta^2}$'dir. $\beta = \frac1\rho$ ve $\frac{d\beta}{d\rho} = -\frac{1}{\rho^2}$ ile $\rho$ hızı hakkındaki bilgi $n \rho^2 \cdot \frac{1}{\rho^4} = \frac{n}{\rho^2}$'dir.

$\bar X$ ortalaması $\beta$ için yansızdır ve varyansı $\frac{\beta^2}{n}$'dir, bu yüzden alt sınıra ulaşır.

$\rho$'nun, her $\rho$ noktasında alt sınıra ulaşan bir $T$ kestiricisi, @thm:unbi-cramer-rao gereğince hemen hemen kesin olarak $T = \rho + \frac{\rho^2}{n} ( \frac n\rho - n \bar X ) = 2\rho - \rho^2 \bar X$ eşitliğini sağlar. (Varyansı $\frac{\rho^2}{n}$'dir, bu yüzden $E_\rho T^2$ her $\rho$ yakınında sınırlıdır.) İki farklı hız için bu, $\bar X$'in iki farklı fonksiyonunu verir ve bunların hemen hemen kesin olarak eşit olması gerekirdi. O zaman $\bar X$ sabit olurdu. Demek ki hızın hiçbir yansız kestiricisi alt sınıra her $\rho$ noktasında ulaşmaz.
:::

::: solution exr:unbi-normal-information
$Z = \frac{X - \mu}{\sigma}$ olsun. $\mu$ ve $\sigma$'ya göre skorlar $\frac Z\sigma$ ve $\frac{Z^2 - 1}{\sigma}$'dır. $E Z^2 = 1$, $E(Z^3 - Z) = 0$ ve $E(Z^2 - 1)^2 = 3 - 2 + 1 = 2$ olduğundan matris $\operatorname{diag}(\frac{1}{\sigma^2}, \frac{2}{\sigma^2})$'dir.

$v = \sigma^2$ için $\frac{d\sigma}{dv} = \frac{1}{2\sigma}$'dır. @eq:unbi-reparametrize gereğince $(\mu, \sigma^2)$'ye göre matris $\operatorname{diag}(\frac{1}{\sigma^2}, \frac{1}{2\sigma^4})$'tür. Demek ki $n$ değerden $\sigma^2$ için alt sınır $\frac{2\sigma^4}{n}$'dir.

@eq:unbi-variance-of-variance gereğince $S^2$'nin varyansı $\frac{2\sigma^4}{n - 1}$'dir. Hiçbir $n$ için alt sınıra ulaşmaz. Yine de $S^2$ en iyi yansız kestiricidir, çünkü $(\bar X, S^2)$ yeterli ve tamdır.
:::

::: solution exr:unbi-root
@ex:unbi-bernoulli gereğince her istatistiğin ortalaması bir $g(p)$ polinomudur. Bir polinomun türevi $(0, 1)$ üzerinde sınırlıdır. $\sqrt p$'nin türevi $\frac{1}{2\sqrt p}$ ise sınırlı değildir. Demek ki $\sqrt p$ böyle bir fonksiyon değildir.
:::

::: solution exr:unbi-exponential-of-mean
$\bar X$ ortalaması yeterli ve tamdır ve dağılımı $N(\theta, \frac1n)$'dir. $E_\theta e^{t \bar X} = e^{t\theta + t^2/(2n)}$ olduğundan en iyi yansız kestirici $\delta = e^{\bar X - 1/(2n)}$'dir. İkinci momenti $e^{-1/n} e^{2\theta + 2/n} = e^{2\theta + 1/n}$'dir. Demek ki varyansı $e^{2\theta}(e^{1/n} - 1)$'dir.

Bilgi $n$'dir ve $e^\theta$'nın türevi $e^\theta$'dır. Demek ki Cramér-Rao alt sınırı $\frac1n e^{2\theta}$'dır. Bu daha küçüktür, çünkü $x > 0$ için $e^x - 1 > x$ olur.

@thm:unbi-hcr içinde $\theta' = \theta + h$ alın. O zaman $L = e^{nh(\bar X - \theta) - nh^2/2}$ ve $\chi^2 = e^{nh^2} - 1$ olur. $h = \frac1n$ için sınır $\frac{e^{2\theta}(e^{1/n} - 1)^2}{e^{1/n} - 1}$'dir. Bu, $\delta$'nın varyansına tam olarak eşittir. Bunun nedeni, bu $h$ için $L$'nin $e^{\bar X}$'in bir katı olmasıdır.
:::

::: solution exr:unbi-groups
$q = 1 - p$ olsun. @chk:unbi-information içindeki birinci soruya göre kusurlu ürünlerin sayısının bilgisi $\frac{10}{pq}$'dur. Test $g(p) = 1 - q^{10}$ olasılıkla pozitiftir. Bu, olasılığı $g(p)$ olan tek bir atıştır, bu yüzden @eq:unbi-reparametrize gereğince bilgisi şudur:
$$ \frac{g'(p)^2}{g(p)(1 - g(p))} = \frac{(10 q^9)^2}{(1 - q^{10}) \, q^{10}} = \frac{100 q^8}{1 - q^{10}} . $$
Kalan oran $\frac{10 p q^9}{1 - q^{10}}$'dur. $p = 0.01$ için $0.955$, $p = 0.2$ için $0.301$'dir. Kusurlar seyrekse grubun tek bir testi neredeyse on ayrı test kadar bilgi verir.
:::

::: solution exr:unbi-product
$(\alpha, \beta)$ için bilgi matrisi birim matristir ve $\psi = \alpha\beta$ için $\dot\psi = (\beta, \alpha)$'dır. Demek ki alt sınır $\alpha^2 + \beta^2$'dir.

$XY$ çarpımı yansızdır. $(X, Y)$ çifti @thm:smod-full-rank-complete gereğince yeterli ve tamdır, bu yüzden $XY$ en iyi yansız kestiricidir. Varyansı $(\alpha^2 + 1)(\beta^2 + 1) - \alpha^2 \beta^2 = \alpha^2 + \beta^2 + 1$'dir.
:::

::: solution exr:unbi-equality-family
$\psi(\theta) = E_\theta T$ olsun. @thm:unbi-cramer-rao gereğince $\psi$ sürekli türevlenebilirdir ve her $\theta$ için
$$ T = \psi(\theta) + \frac{\dot\psi(\theta)}{I(\theta)} \, s_\theta \quad P_\theta\text{ altında hemen hemen kesin olarak}. $$
Bir $\theta$ için $\dot\psi(\theta) = 0$ ise $T$, $P_\theta$ altında hemen hemen kesin olarak sabittir. Sıfır kümeleri bütün parametreler için aynıdır, bu yüzden bu durum olamaz. Buradan, sürekli $c = I/\dot\psi$ fonksiyonuyla, hemen hemen kesin olarak $s_\theta = c(\theta)(T - \psi(\theta))$ olur.

İstisna kümesi $\theta$'ya bağlıdır. Rasyonel $\theta \in \Theta$'lar için bu kümelerin birleşimi $N$'yi alın. $N$ bütün $P_\theta$'lar için bir sıfır kümesidir, bu yüzden $N \cap \mathcal{X}_0$, $\mu$'nün bir sıfır kümesidir. $x \in \mathcal{X}_0 \setminus N$ için iki taraf da $\theta$'ya göre süreklidir ve rasyonel $\theta$'lar için eşittir. Demek ki bütün $\theta$'lar için eşittir. $\theta_0$'dan $\theta$'ya integral alın:
$$ \begin{aligned} \ln p_\theta(x) - \ln p_{\theta_0}(x) &= a(\theta) T(x) - b(\theta) , \\ a(\theta) &= \int_{\theta_0}^\theta c(t) \, dt , \quad b(\theta) = \int_{\theta_0}^\theta c(t) \psi(t) \, dt . \end{aligned} $$
$x \notin \mathcal{X}_0$ için iki yoğunluk da $0$'dır.
:::

::: solution exr:unbi-location
1\. koşul $\mathcal{X}_0 = \mathbb{R}$ ile sağlanır, 2. koşul ise $f$ sürekli türevlenebilir olduğu için sağlanır. Skor $s_\theta(x) = -\frac{f'(x - \theta)}{f(x - \theta)}$'dır. Demek ki
$$ I(\theta) = \int \frac{f'(x - \theta)^2}{f(x - \theta)} \, dx = J , $$
ve bu sonlu ve sabit, dolayısıyla süreklidir. Bu, 3. koşuldur.

Lojistik dağılım için $f = F' = F(1 - F)$ ve $f' = f \, (1 - 2F)$'dir. Demek ki $J$, $(1 - 2F(X))^2$'nin ortalamasıdır. $F(X)$ değişkeni $(0, 1)$ üzerinde düzgün dağılımlıdır ve $J = \int_0^1 (1 - 2u)^2 \, du = \frac13$ olur.
:::

::: solution exr:unbi-gini
$x = \frac12 + t$ yazın. O zaman $h_1(x) = \int_0^1 \lvert x - y \rvert \, dy = \frac{x^2 + (1 - x)^2}{2} = \frac14 + t^2$ olur. Düzgün dağılım için $E t^2 = \frac{1}{12}$ ve $E t^4 = \frac{1}{80}$'dir. Demek ki istatistik $\frac14 + \frac{1}{12} = \frac13$'i kestirir ve $\zeta_1 = \frac{1}{80} - \frac{1}{144} = \frac{1}{180}$'dir.

Ayrıca $E(X_1 - X_2)^2 = 2 \cdot \frac{1}{12} = \frac16$'dır, bu yüzden $\zeta_2 = \frac16 - \frac19 = \frac{1}{18}$'dir. @eq:unbi-u-variance gereğince
$$ \operatorname{Var} U_n = \frac{2}{n(n - 1)} \Big( \frac{2(n - 2)}{180} + \frac{1}{18} \Big) = \frac{n + 3}{45 \, n (n - 1)} . $$
:::

::: solution exr:unbi-same-information
*Madde 1.* $\theta_0$'ı sabitleyin. @thm:unbi-information-loss teoreminin 3. maddesi gereğince her $\theta$ için $P_\theta$ altında hemen hemen kesin olarak $s_\theta = v_\theta(T)$ olur. İstisna kümesi modelin bütün dağılımları için bir sıfır kümesidir.

$\theta \in \Theta$ olsun. $\Theta$ kümesi açık ve bağlantılıdır, bu yüzden $\theta_0$'dan $\theta$'ya giden, sonlu sayıda doğru parçasından oluşan bir $\gamma \colon [0, 1] \to \Theta$ yolu vardır. $x \in \mathcal{X}_0$ için $t \mapsto \ln p_{\gamma(t)}(x)$ fonksiyonu süreklidir ve her doğru parçası üzerinde sürekli bir türevi vardır. Buradan
$$ \ln p_\theta(x) - \ln p_{\theta_0}(x) = \int_0^1 \dot\gamma(t)^{\mathsf T} s_{\gamma(t)}(x) \, dt = \lim_{N \to \infty} \frac1N \sum_{j=1}^N \dot\gamma(\tfrac jN)^{\mathsf T} s_{\gamma(j/N)}(x) . $$
Sonlu sayıdaki köşede $\dot\gamma = 0$ alın. $\frac jN$ noktaları sayılabilir çokluktadır. Demek ki tek bir sıfır kümesinin dışında her $s_{\gamma(j/N)}(x)$ yerine $v_{\gamma(j/N)}(T(x))$ koyabiliriz. O zaman toplamlar $T(x)$'in ölçülebilir fonksiyonlarıdır. $G_\theta(T(x))$, limitleri varsa bu limit, başka yerlerde $0$ olsun. O zaman $\mu$'ye göre hemen her $x$ için $p_\theta(x) = e^{G_\theta(T(x))} p_{\theta_0}(x)$ olur. @thm:smod-factorization gereğince $T$ yeterlidir.

*Madde 2.* $X = (Y, Z)$ olsun; $Y$ ve $Z$ bağımsız ve $\{0, 1\}$ değerli olsun. $P_\theta(Y = 1) = \frac{1 + \theta}{4}$ olsun. $P_\theta(Z = 1)$, $\theta < 1$ için $\frac14$, $\theta > 2$ için $\frac34$ olsun. Dört olasılığın hepsi pozitiftir ve $\Theta$ üzerinde sürekli türevleri vardır, bu yüzden bilgi koşulları sağlanır. $Z$'nin olasılığı her $\theta$ yakınında sabittir, bu yüzden skor yalnızca $Y$'ye bağlıdır. $T = Y$ için $I_T = I$ elde ederiz. Ama $Y$ verildiğinde $Z$'nin dağılımı iki aralıkta aynı değildir, bu yüzden $T$ yeterli değildir.
:::

::: solution exr:unbi-van-trees-vector
*$M$ matrisi.* $v \ne 0$ ve $v^{\mathsf T} M v = 0$ olsun. $M$'nin iki parçası da pozitif yarı tanımlıdır, bu yüzden $\int (v^{\mathsf T} \nabla u)^2 \, d\theta = 0$ olur. $\nabla u$ sürekli olduğundan $u$, $v$ yönündeki her doğru üzerinde sabittir. Doğrunun uzak noktalarında $0$'dır, bu yüzden $u = 0$ olur. Bu, $\int u^2 \, d\theta = 1$ ile çelişir. Demek ki $M$ pozitif tanımlıdır.

*Özdeşlik.* Sol taraf sonlu olsun. $u = 0$ olan yerde $u \ge 0$ fonksiyonu minimum alır, bu yüzden orada $\nabla u = 0$'dır. $D_\theta(x) = s_\theta(x) + \frac{2 \nabla u(\theta)}{u(\theta)}$ olsun; burada $u(\theta) = 0$ ise bölüm $0$ sayılır. O zaman $x \in \mathcal{X}_0$ için $\nabla_\theta (p_\theta(x) w(\theta)) = D_\theta(x) \, p_\theta(x) \, w(\theta)$ olur. $(T(x) - \psi(\theta)) \, p_\theta(x) \, w(\theta)$ fonksiyonu $\theta$'ya göre sürekli türevlenebilirdir ve $\Theta$'nın kompakt bir alt kümesinin dışında $0$'dır. Demek ki her kısmi türevinin $\mathbb{R}^k$ üzerindeki integrali $0$'dır: önce o koordinat üzerinden integral alın. Buradan
$$ \int (T(x) - \psi(\theta)) \, D_\theta(x) \, p_\theta(x) \, w(\theta) \, d\theta = \int \nabla\psi(\theta) \, p_\theta(x) \, w(\theta) \, d\theta . $$

*Eşitsizlik.* $Q$, $(\theta, X)$'in $p_\theta(x) w(\theta)$ yoğunluklu dağılımı olsun. $E_\theta s_\theta = 0$ olduğundan karışık terimler sıfır olur ve
$$ \int D D^{\mathsf T} \, dQ = \int I w \, d\theta + 4 \int \nabla u \, \nabla u^{\mathsf T} \, d\theta = M . $$
Demek ki $(T - \psi) D$, $Q$ altında integrallenebilirdir. $\psi$'nin gradyanı $w > 0$ olan yerde sınırlıdır. @thm:fub-fubini gereğince özdeşliğin $x$ üzerinden integrali $\int (T - \psi) D \, dQ = a$ verir. $c = M^{-1} a$ için Cauchy-Schwarz eşitsizliği şunu verir:
$$ \begin{aligned} (a^{\mathsf T} M^{-1} a)^2 &= \Big( \int (T - \psi) \, c^{\mathsf T} D \, dQ \Big)^2 \\ &\le \int (T - \psi)^2 \, dQ \cdot c^{\mathsf T} M c = \int (T - \psi)^2 \, dQ \cdot a^{\mathsf T} M^{-1} a . \end{aligned} $$
$a \ne 0$ için $a^{\mathsf T} M^{-1} a > 0$'a bölün. $a = 0$ için ispatlanacak bir şey yoktur.
:::

::: solution exr:unbi-hcr-constant
$x = nu$ koyun. O zaman $n^2 B_n$, $\frac{x^2}{(1 - x/n)^{-n} - 1}$'in $0 < x < n$ üzerindeki supremumudur. $g(x) = \frac{x^2}{e^x - 1}$ olsun.

*Üst sınır.* $-\ln(1 - t) \ge t$ eşitsizliğinden $(1 - \frac xn)^{-n} \ge e^x$ elde ederiz. Demek ki her $n$ için $n^2 B_n \le \sup_{x > 0} g(x)$ olur.

*Alt sınır.* Sabit bir $x > 0$ ve $n > x$ için $n^2 B_n \ge \frac{x^2}{(1 - x/n)^{-n} - 1} \to g(x)$ olur. Demek ki $n^2 B_n$'nin alt limiti en az $\sup g$'dir. İkisi birlikte $n^2 B_n \to \sup_{x > 0} g(x)$ verir.

*Maksimum.* $g$ fonksiyonu pozitiftir ve $x \to 0$ ve $x \to \infty$ iken $0$'a yakınsar. Demek ki bir maksimumu vardır ve orada $g'(x) = 0$'dır. Bu, $2x(e^x - 1) = x^2 e^x$, yani $x = 2(1 - e^{-x})$ demektir. $x - 2(1 - e^{-x})$ fonksiyonu $0$'da $0$'dır, orada eğimi $-1$'dir, kesin dışbükeydir ve sonsuza gider. Demek ki tam olarak bir pozitif sıfırı vardır: $x = 1.5936$, ve $g(1.5936) = 0.6476$'dır. En iyi uzaklık $u \approx \frac{1.59}{n}$'dir.
:::

::: solution exr:unbi-negative-chance
`NegativeChance(6, 5, ratio)` ve `NegativeChance(15, 2, ratio)` şunları verir:

| $\sigma_A^2/\sigma^2$ oranı | $0$ | $0.1$ | $0.2$ | $0.5$ | $1$ | $2$ |
| --- | --- | --- | --- | --- | --- | --- |
| beşer değerlik altı parti | $0.561$ | $0.348$ | $0.227$ | $0.084$ | $0.028$ | $0.007$ |
| ikişer değerlik on beş parti | $0.502$ | $0.369$ | $0.267$ | $0.102$ | $0.023$ | $0.002$ |

Olasılık altı parti için yaklaşık $0.71$'in, on beş parti için yaklaşık $0.73$'ün üstündeki oranlarda $0.05$'in altındadır. $0.1$, $0.2$ ve $0.5$ oranları için beşer değerlik altı partinin, $1$ ve $2$ oranları için ikişer değerlik on beş partinin olasılığı daha küçüktür.
:::

::: solution exr:unbi-lean
Pisagor teoremi gereğince $\lVert d + u \rVert^2 = \lVert d \rVert^2 + \lVert u \rVert^2$ olur.

```lean
example {H : Type*} [NormedAddCommGroup H] [InnerProductSpace ℝ H] (Z : Submodule ℝ H)
    (d : H) (hd : ∀ u ∈ Z, inner ℝ d u = 0) (u : H) (hu : u ∈ Z) :
    ‖d‖ ≤ ‖d + u‖ := by
  have h : ‖d + u‖ ^ 2 = ‖d‖ ^ 2 + ‖u‖ ^ 2 := by
    rw [norm_add_sq_real, hd u hu]
    ring
  have h' : ‖d‖ ^ 2 ≤ ‖d + u‖ ^ 2 := by
    rw [h]
    exact le_add_of_nonneg_right (sq_nonneg ‖u‖)
  exact (sq_le_sq₀ (norm_nonneg d) (norm_nonneg (d + u))).mp h'
```
:::
