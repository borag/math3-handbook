---
title: "Çözümler"
source: content/P2-statistics/07-bayesian-inference/solutions.md
source_hash: "76562459"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:conj-posterior
1. $p$'yi içermez, bu yüzden pay ile $m(x)$ arasında sadeleşir.
2. $\frac{0.01 \cdot 0.9}{0.01 \cdot 0.9 + 0.99 \cdot 0.05} = \frac{0.009}{0.0585} = 0.154$.
:::

::: answer chk:conj-beta-binomial
1. $\operatorname{Beta}(11, 5)$; ortalaması $\frac{11}{16} = 0.6875$ ve $w_{10} = \frac{10}{20} = 0.5$.
2. $p^k(1-p)^{n-k}$ olabilirlik fonksiyonu yalnızca sayılara bağlıdır.
:::

::: answer chk:conj-families
1. $\operatorname{Gamma}(3 + 15, 1 + 5) = \operatorname{Gamma}(18, 6)$; ortalaması saatte 3 çağrıdır.
2. $\operatorname{N}(\bar x, \frac{\sigma^2}{n})$: önsel kesinlik 0'a yakınsar.
:::

::: answer chk:conj-summaries
1. $w(u)$ uzunluğu $u = \frac\alpha2$ etrafında simetriktir ve tek bir minimumu vardır, bu yüzden minimum $\frac\alpha2$'dedir.
2. Her zaman değil. $c$ düzeyi iki tepeyi de keserse küme iki aralığın birleşimidir.
:::

::: answer chk:conj-decision
1. Sonsal varyans.
2. Sonsal ortalama $\frac{124}{202} = 0.614$.
:::

::: answer chk:conj-predictive
1. $\frac{\mathrm{B}(26, 8)}{\mathrm{B}(16, 8)} = \prod_{i=0}^{9} \frac{16 + i}{24 + i} = 0.035$; bu, $0.7^{10} = 0.028$ değerinden biraz büyüktür.
2. Yeni değerin kendi gürültüsü $\sigma^2$ vardır ve $\mu$ belirsizdir; bu da $\tau_n^2$ ekler.
:::

::: answer chk:conj-priors
1. Uygun değildir, çünkü $\int_{\mathbb{R}} 1 \, d\mu = \infty$. Sonsal dağılımı $\operatorname{N}(\bar x, \frac{\sigma^2}{n})$, $n \ge 1$ için uygundur.
2. $\pi_J(\lambda) \propto \frac1\lambda$.
:::

::: answer chk:conj-normal-gamma
1. $\mu_n \to \bar x$ ve $\kappa_n \to n$: önsel ortalama ağırlığını kaybeder.
2. $\tau$ verildiğinde $\mu$ normaldir, ama $\tau$ belirsizdir. Kesinlikleri gama dağılımlı normal dağılımların bir karışımının kuyrukları daha ağırdır.
:::

::: answer chk:conj-large-samples
1. $v_n$ üzerindeki sınır cebirdir. $m_n \to p_0$ limiti için güçlü büyük sayılar yasası gerekir.
2. @prop:cl-beta-function gereğince her $k$ için $\int_0^1 \binom nk p^k(1-p)^{n-k}\,dp = \binom nk \mathrm{B}(k + 1, n - k + 1) = \frac{1}{n+1}$.
:::

## Alıştırmalar

::: solution exr:conj-beta-data
Sonsal dağılım $\operatorname{Beta}(1 + 7, 4 + 18) = \operatorname{Beta}(8, 22)$'dir. Ortalaması $\frac{8}{30} = 0.267$, modu $\frac{7}{28} = 0.25$'tir. En çok olabilirlik kestirimi $\frac{7}{25} = 0.28$'dir. Ortalaması 0.2 olan önsel, iki özeti de aşağı çeker.
:::

::: solution exr:conj-weights
Sonsal dağılım $\operatorname{Beta}(36, 14)$'tür; ortalaması $\frac{36}{50} = 0.72 = 0.8 \cdot 0.75 + 0.2 \cdot 0.6$. Verinin ağırlığı $\frac{n}{n + 10}$'dur ve $n = 190$ için 0.95'e eşittir.
:::

::: solution exr:conj-gamma-rate
Burada $s = 20$ ve $n = 5$'tir, bu yüzden sonsal dağılım $\operatorname{Gamma}(24, 6)$'dır; ortalaması saatte 4 e-posta, standart sapması $\frac{\sqrt{24}}{6} = 0.82$'dir.
:::

::: solution exr:conj-bus-more
@prop:conj-gamma-poisson önermesinin 2. maddesinden yeni sonsal dağılım $\operatorname{Gamma}(12 + 5, 105 + 30) = \operatorname{Gamma}(17, 135)$'tir. Ortalaması dakikada $\frac{17}{135} = 0.126$ otobüs, standart sapması $\frac{\sqrt{17}}{135} = 0.031$'dir. Önselden başlayıp 15 aralığın hepsini kullanırsak toplam $85 + 30 = 115$ olur ve sonsal dağılım $\operatorname{Gamma}(2 + 15, 20 + 115) = \operatorname{Gamma}(17, 135)$'tir; aynı dağılımdır.
:::

::: solution exr:conj-normal-posterior
1. Önsel kesinlik 1, veri kesinliği $\frac{4}{4} = 1$'dir. Böylece $\tau_n^2 = 0.5$ ve $\mu_n = \frac{20 + 22.5}{2} = 21.25$ mg olur. $\%95$'lik aralık $21.25 \pm 1.96 \sqrt{0.5} = [19.86, 22.64]$ mg'dır.
2. Sonsal varyans $\frac{1}{1 + n/4}$ ölçümlere bağlı değildir. $1 + \frac n4 \ge 25$ olduğunda, yani $n \ge 96$ için en çok $0.04$'tür.
:::

::: solution exr:conj-equal-tailed
1. $p = \frac{U}{U+V}$ ile $\frac{p}{1-p} = \frac UV$ olur. $2U \sim \chi^2(2a)$ ve $2V \sim \chi^2(2b)$ olduğundan $\frac{bp}{a(1-p)} = \frac{2U/(2a)}{2V/(2b)}$, $F(2a, 2b)$ dağılımına sahiptir.
2. Sonsal dağılım $\operatorname{Beta}(5, 7)$'dir ve $X = \frac{7p}{5(1-p)} \sim F(10, 14)$'tür. 0.025 kantili $\frac{1}{F_{14, 10, 0.025}} = 0.2817$, 0.975 kantili $3.147$'dir. $p = \frac{5X}{7 + 5X}$, $X$'e göre artan olduğundan aralık $[0.168, 0.692]$'dir.
:::

::: solution exr:conj-predictive-prob
$m = 10$ ve $j = 0$ ile @prop:conj-beta-binomial-predictive gereğince olasılık $\frac{\mathrm{B}(1, 41)}{\mathrm{B}(1, 31)} = \frac{1/41}{1/31} = \frac{31}{41} = 0.756$'dır. Yerine koyma yöntemiyle bulunan cevap 1'dir; bu, $p$ hakkındaki belirsizliği yok sayar.
:::

::: solution exr:conj-odds
1. $\mathrm{B}(a, b) = \frac{\Gamma(a)\Gamma(b)}{\Gamma(a+b)}$ ve $\Gamma(z + 1) = z\Gamma(z)$ ile $E\big(\frac{p}{1-p}\big) = \frac{1}{\mathrm{B}(a, b)} \int_0^1 p^{a}(1-p)^{b-2} \, dp = \frac{\mathrm{B}(a + 1, b - 1)}{\mathrm{B}(a, b)} = \frac{a}{b-1}$. $b - 1 > 0$ olduğundan integral sonludur.
2. $\frac{16}{7} = 2.29$; buna karşılık $\frac{0.667}{0.333} = 2.00$. Dışbükey bir fonksiyonun sonsal ortalaması, sonsal ortalamanın fonksiyonundan büyüktür.
3. Logaritma artan olduğundan aralık $[\ln 0.890, \ln 5.11] = [-0.117, 1.630]$'dur.
:::

::: solution exr:conj-median
$a < c$ olsun ve $g(\theta) = |\theta - c| - |\theta - a|$ alalım. O zaman $\theta \le a$ için $g = c - a$, $a < \theta < c$ için $g \ge -(c - a)$ ve $\theta \ge c$ için $g = -(c - a)$ olur. Böylece $g(\theta) \ge (c - a)\big(\mathbb{1}\{\theta \le a\} - \mathbb{1}\{\theta > a\}\big)$ ve
$$ \rho(c \mid x) - \rho(a \mid x) \ge (c - a)\big(2P(\theta \le a \mid x) - 1\big) . $$
$a$ bir sonsal ortanca ise $P(\theta \le a \mid x) \ge \frac12$ olur ve sağ taraf en az 0'dır. Bu yüzden $c > a$ için $\rho(c) \ge \rho(a)$. $c < a$ durumu, sıra tersine çevrilerek ve $P(\theta \ge a \mid x) \ge \frac12$ kullanılarak aynı biçimde gösterilir.
:::

::: solution exr:conj-jeffreys-poisson
$\pi_J(\lambda) \propto \lambda^{-1/2}$, yani uygun olmayan bir önseldir. Sonsal dağılım $\lambda^{s - 1/2}e^{-n\lambda}$ ile orantılıdır, yani $\operatorname{Gamma}(s + \frac12, n)$ dağılımıdır. Şekil parametresi her $s \ge 0$ için pozitiftir, bu yüzden $s = 0$ için bile uygundur.
:::

::: solution exr:conj-bus-predictive
1. Öngörü yaşam fonksiyonu, @sec:conj-predictive kısmındaki integralden $P(Y > t \mid x) = \big(\frac{b}{b+t}\big)^a$ olur. İşareti değiştirilmiş türevi $\frac{a b^a}{(b+t)^{a+1}}$'dir.
2. $a > 1$ için $E(Y \mid x) = \int_0^\infty P(Y > t \mid x) \, dt = \int_0^\infty \big(\frac{b}{b+t}\big)^a dt = \frac{b}{a - 1}$. Başka bir yol: $E(Y \mid x) = E\big(E(Y \mid \lambda) \mid x\big) = E(\lambda^{-1} \mid x) = \frac{b}{a-1}$.
3. $\frac{105}{11} = 9.55$ dakika; buna karşılık $\frac{105}{12} = 8.75$ ve $8.5$. $\frac1\lambda$ dışbükey olduğundan Jensen eşitsizliği gereğince $E(\lambda^{-1}) > \frac{1}{E\lambda}$ olur ve öngörü ortalaması üçünün en büyüğüdür.
:::

::: solution exr:conj-expfam
1. Olabilirlik $\prod_i h(x_i) \cdot \exp\big(\eta \cdot \sum_i T(x_i) - nA(\eta)\big)$'dir. Önselle çarpıldığında $\eta$'ya göre $\exp\big(\eta \cdot (\nu + \sum_i T(x_i)) - (n_0 + n)A(\eta)\big)$ ile orantılı olur. $m(x) > 0$ olduğundan sonsal dağılım uygundur ve belirtilen biçimdedir.
2. $e^\eta = \frac{p}{1-p}$ ve $1 + e^\eta = \frac{1}{1-p}$ olduğundan $e^{\eta\nu}(1 + e^\eta)^{-n_0} = p^\nu(1-p)^{n_0 - \nu}$ olur. $\frac{d\eta}{dp} = \frac{1}{p(1-p)}$ ile $p$'nin yoğunluğu $p^{\nu - 1}(1-p)^{n_0 - \nu - 1}$ ile orantılıdır. $0 < \nu < n_0$ olduğunda uygundur.
:::

::: solution exr:conj-normal-gamma-proof
Önsel ile olabilirliğin çarpımı şununla orantılıdır:
$$ \tau^{a_0 + n/2 - 1} e^{-b_0\tau} \cdot \tau^{1/2} \exp\Big(-\frac\tau2\big(\kappa_0(\mu - \mu_0)^2 + n(\mu - \bar x)^2 + q\big)\Big) . $$
İpucundaki özdeşlikten büyük parantezin içi $\kappa_n(\mu - \mu_n)^2 + 2(b_n - b_0)$'dır. Böylece ifade $\tau^{a_n - 1}e^{-b_n\tau} \cdot \tau^{1/2}e^{-\kappa_n\tau(\mu - \mu_n)^2/2}$ olur; bu, $\operatorname{NG}(\mu_n, \kappa_n, a_n, b_n)$ biçimidir. Özdeşlik, iki tarafı $\mu$'nün ikinci dereceden polinomları olarak açıp katsayıları karşılaştırarak elde edilir.
:::

::: solution exr:conj-concentration
İddia: $S_n = X_1 + \dots + X_n$ için, olasılık 1 ile $P(|\lambda - \lambda_0| > \varepsilon \mid S_n) \to 0$. $\operatorname{Gamma}(a + S_n, b + n)$ sonsal dağılımının ortalaması güçlü büyük sayılar yasasından $m_n = \frac{a + S_n}{b + n} \to \lambda_0$'dır ve varyansı $v_n = \frac{a + S_n}{(b+n)^2} = \frac{m_n}{b + n} \to 0$'dır. Sonsal dağılım için Chebyshev eşitsizliği $\frac{v_n + (m_n - \lambda_0)^2}{\varepsilon^2} \to 0$ sınırını verir.
:::

::: solution exr:conj-flat-logit
1. $p = \frac{e^\eta}{1 + e^\eta}$ ve $\frac{dp}{d\eta} = p(1-p) = \frac{e^\eta}{(1 + e^\eta)^2}$'dir. Bu, $\eta$'nın yoğunluğudur. 0'da bir tepesi vardır ve iki uçta da 0'a yakınsar, yani düz değildir.
2. Yoğunluk $\frac{p^{-1/2}(1-p)^{-1/2}}{\pi} \, p(1-p) = \frac{\sqrt{p(1-p)}}{\pi} = \frac{1}{\pi}\frac{e^{\eta/2}}{1 + e^\eta}$'dir. Bu, önermenin dediği gibi $\frac1\pi\sqrt{I(\eta)}$'ya eşittir.
:::

::: solution exr:conj-unbiased-bayes
$X$ üzerine koşullarsak: $E(\delta\theta) = E(\delta E(\theta \mid X)) = E\delta^2$. $\theta$ üzerine koşullarsak: $E(\delta\theta) = E(\theta E(\delta \mid \theta)) = E\theta^2$. Böylece $E(\delta - \theta)^2 = E\delta^2 - 2E(\delta\theta) + E\theta^2 = 0$.
:::

::: hint exr:conj-bayes-essay
1. $P(K = k) = \int_0^1 \binom nk p^k(1-p)^{n-k}\,dp = \binom nk \mathrm{B}(k+1, n-k+1)$.
2. $a = b = 1$ ile @thm:conj-beta-binomial teoremini kullanın.
3. Her $n$ için $P(K = n) = E p^n$ olduğundan önselin momentleri $\frac{1}{n+1}$'dir. $[0, 1]$ üzerindeki bir dağılım momentleriyle belirlenir, çünkü polinomlar $[0, 1]$ üzerinde her sürekli fonksiyona düzgün biçimde yaklaşır.
:::

::: hint exr:conj-jeffreys-essay
1. Bilgi matrisi köşegendir ve köşegen elemanları $\frac{1}{\sigma^2}$ ile $\frac{2}{\sigma^2}$'dir.
2. $\tau = \sigma^{-2}$ cinsinden önsel $\tau^{-1/2}$'dir. O zaman @thm:conj-normal-gamma teoreminde $a_n = \frac n2$, $b_n = \frac q2$ ve $\kappa_n = n$ olur. Aralık, $t_{n-1, \alpha/2}\frac{\sqrt q}{\sqrt{n(n-1)}}$ yerine $t_{n, \alpha/2}\frac{\sqrt q}{n}$ kullanır; bu yüzden biraz daha kısadır ve kapsaması belirtilen düzeyin altındadır.
:::

::: hint exr:conj-lindley
1. $\binom nk 2^{-n} \approx \frac{1}{\sqrt{2\pi n/4}}e^{-z^2/2}$ ve $B_{01} = (n+1)\binom nk 2^{-n}$.
2. $\sqrt{\frac{2n}{\pi}} = e^{1.96^2/2} = 6.82$ denkleminden $n \approx 73$ bulunur. Daha büyük $n$ için aynı $z$ değeri $M_0$'ı destekler.
:::

::: hint exr:conj-compute-hpd
1. $C \setminus D$ üzerinde yoğunluk en az $c$, $D \setminus C$ üzerinde $c$'den küçüktür. $P(D) \ge P(C)$ olduğundan $D \setminus C$'nin kütlesi en az $C \setminus D$'ninki kadardır, dolayısıyla uzunluğu da en az onunki kadardır.
2. `bayes` paketinin kantil fonksiyonlarını kullanın. $\%95$ düzeyinde $\operatorname{Beta}(3, 11)$ için $[0.032, 0.421]$ bulmalısınız.
:::
