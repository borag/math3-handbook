---
title: Çözümler
source: content/P2-statistics/06-hypothesis-tests/solutions.md
source_hash: "a740d6d9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hyt-logic
1. $P_0(T \ge 3) = \frac{17}{70} = 0.243$. Yalnızca büyüklüğü $\frac{1}{70} = 0.014$ olan $\{4\}$ bölgesi 0.05'in altındadır.
2. $\sqrt{25} \cdot \frac12 = 2.5$, bu yüzden güç $\Phi(2.5 - 1.645) = \Phi(0.855) = 0.804$'tür.
3. $n \ge \bigl(\frac{2.326 + 1.282}{0.5}\bigr)^2 = 52.1$, bu yüzden 53 gözlem gerekir.
:::

::: answer chk:hyt-p-values
1. $p = \sum_{k=9}^{30} \binom{30}{k} (\frac16)^k (\frac56)^{30-k} = 0.0506$. Üst kuyruğu kullanır.
2. $p(2.1) = 1 - \Phi(2.1) = 0.0179$. $z_u = \Phi^{-1}(1 - u)$ alınırsa, $0 < u < 1$ için $P(p(T) \le u) = P(T \ge z_u) = 1 - \Phi(z_u - 1) = \Phi(1 - z_u)$ olur.
3. p-değerleri bağımsız ve düzgündür, bu yüzden olasılık $1 - 0.95^{10} = 0.401$'dir.
:::

::: answer chk:hyt-neyman-pearson
1. $L(x) = 2x$ artandır, bu yüzden en iyi test $x > 0.95$ olduğunda reddeder ve gücü $1 - 0.95^2 = 0.0975$'tir.
2. Büyüklük $P_{1/2}(X \ge 9) = 0.0107$, güç $P_{0.8}(X \ge 9) = 0.3758$'dir.
3. Son adım $k\,(\alpha - E_0 \phi)$ ifadesini alttan 0 ile sınırlar. $\alpha - E_0 \phi \ge 0$ eşitsizliğini kullanır ve $k \ge 0$ olmasını gerektirir.
:::

::: answer chk:hyt-ump
1. $\lambda < \lambda'$ için oran $(\frac{\lambda'}{\lambda})^n e^{(\lambda' - \lambda) T}$ olur ve $T$ ile artar. $\lambda = 1$ altında $2\sum_i X_i \sim \chi^2(2n)$ olduğundan, düzgün en güçlü test $\sum_i x_i < \frac12 \chi^2_{2n, 1 - \alpha}$ olduğunda reddeder.
2. Hayır. $\frac{1 + x^2}{1 + (x - 1)^2}$ oranı $x = 0$'da $\frac12$, $x = 1$'de 2'dir ve $x \to \infty$ iken 1'e yaklaşır.
3. $P_{0.8}(T \ge 15) = 0.0173$ olur, bu yüzden $\%5$ düzeyinde reddeder.
:::

::: answer chk:hyt-t-tests
1. $t = \frac{\sqrt 9 (996 - 1000)}{6} = -2$ ve $|t| < 2.306$. Test $\mu = 1000$ hipotezini reddetmez.
2. Eşleştirilmiş testte $10 - 1 = 9$, birleştirilmiş testte $10 + 10 - 2 = 18$ serbestlik derecesi vardır.
3. $d$ noktasındaki güç $P(|Z + \delta| > c\sqrt{V/k})$'dir. $-Z$ da $Z$ ile aynı dağılıma sahip olduğundan $|Z - \delta| = |-Z + \delta|$ aynı dağılıma sahiptir.
:::

::: answer chk:hyt-likelihood-ratio
1. $-2 \ln \Lambda = 2\Bigl(x \ln \frac{x}{n p_0} + (n - x) \ln \frac{n - x}{n (1 - p_0)}\Bigr)$, burada $0 \ln 0 = 0$ alınır.
2. Sıfır hipotezi üç kısıt getirir, bu yüzden $r = 3$.
3. $\Lambda_n^{1/5} = \bigl(1 + \frac{2.262^2}{9}\bigr)^{-1} = 0.638$, bu yüzden $\Lambda_n = 0.638^5 = 0.105$.
:::

::: answer chk:hyt-chi-squared
1. $6 - 1 - 2 = 3$.
2. $\sum_j E_{ij} = \frac{R_i}{n} \sum_j C_j = \frac{R_i}{n} \cdot n = R_i$.
3. Madde 2'ye göre $O_{ij} - E_{ij}$ değerlerinin her satırının ve her sütununun toplamı 0'dır, bu yüzden $O_{11} - E_{11} = -(O_{12} - E_{12}) = -(O_{21} - E_{21}) = O_{22} - E_{22}$.
:::

::: answer chk:hyt-duality
1. $\mu_0 < 2.1$ ve $\mu_0 > 3.4$ olan her değeri reddeder.
2. Eşikler 0.0125, 0.0167, 0.025 ve 0.05'tir. Holm ilk üçünü reddeder, Bonferroni düzeltmesi ise birini reddeder.
3. Birleşim sınırı her olay için geçerlidir ve yalnızca her p-değerinin dağılımını kullanır.
:::

## Alıştırmalar

::: solution exr:hyt-t-data
$t = \frac{\sqrt{10}\,(17.58 - 18)}{\sqrt{1.753}} = -1.003$ ve $|t| < 2.262$, bu yüzden test reddetmez. $|t| < t_{9, 0.10} = 1.383$ olduğundan iki yönlü p-değeri 0.2'nin üstündedir; değeri 0.342'dir. Bu, ortalamanın 18 olduğunu göstermez (@pit:hyt-accept).
:::

::: solution exr:hyt-binomial-p
$p = P_{1/2}(X \le 8) = \sum_{k=0}^{8} \binom{20}{k} 2^{-20} = 0.252$. İki yönlü p-değeri $2 \cdot 0.252 = 0.503$'tür. Veri $p = \frac12$ ile uyumludur.
:::

::: solution exr:hyt-size-region
1. $P(X = 5) = \frac1{32} = 0.031$ ve $P(X \ge 4) = \frac{6}{32} = 0.1875$.
2. $0.8^5 = 0.328$ ve $0.8^5 + 5 \cdot 0.8^4 \cdot 0.2 = 0.737$.
3. $P(X \ge c)$ büyüklükleri $1, \frac{31}{32}, \frac{26}{32}, \frac{16}{32}, \frac{6}{32}, \frac{1}{32}$ ve 0'dır. Büyüklüğü 0.05 olan böyle bir test yoktur.
:::

::: solution exr:hyt-exponential-np
1. $s = \sum_i x_i$ olsun. $L = \frac{2^5 e^{-2s}}{e^{-s}} = 32 e^{-s}$ olur ve $s$'de azalandır. En iyi test $s < c$ olduğunda reddeder. $\lambda = 1$ altında $2S \sim \chi^2(10)$ olduğundan $P(2S < 3.940) = 0.05$ ve $c = 1.970$'tir.
2. $\lambda = 2$ altında $4S \sim \chi^2(10)$ olduğundan güç $P(\chi^2(10) < 7.880) = 0.359$'dur.
3. Test $\lambda = 2$ alternatifine bağlı değildir ve aile $-S$'ye göre monoton olabilirlik oranına sahiptir. @thm:hyt-karlin-rubin uygulanır.
:::

::: solution exr:hyt-z-power
1. $n \ge \bigl(\frac{1.645 + 0.842}{0.3}\bigr)^2 = 68.7$, bu yüzden 69.
2. $n \ge \bigl(\frac{1.960 + 0.842}{0.3}\bigr)^2 = 87.2$, bu yüzden 88.
3. $\beta(d) = \Phi\bigl(\sqrt n\,(d - \frac{z_\alpha}{\sqrt n})\bigr)$, $\mathcal N(\frac{z_\alpha}{\sqrt n}, \frac1n)$ dağılımının dağılım fonksiyonudur. Ortancası $\frac{z_\alpha}{\sqrt n}$'dir ve güç orada $\frac12$'dir.
:::

::: solution exr:hyt-die
Her $E_i = 10$, bu yüzden $X^2 = \frac{25 + 4 + 1 + 4 + 0 + 100}{10} = 13.4 > 11.070$. Test, zarın hilesiz olduğu hipotezini reddeder; p-değeri 0.020'dir. 6 yüzü 13.4'ün 10'unu verir.
:::

::: solution exr:hyt-two-by-two
1. $E_{11} = \frac{(a + b)(a + c)}{n}$ ile $a - E_{11} = \frac{a(a + b + c + d) - (a + b)(a + c)}{n} = \frac{ad - bc}{n}$ olur. @chk:hyt-chi-squared sonucuna göre dört farkın mutlak değeri de $\frac{|ad - bc|}{n}$'dir. Böylece $X^2 = \frac{(ad - bc)^2}{n^2} \sum_{ij} \frac{1}{E_{ij}}$ olur. $\sum_i \frac{1}{R_i} = \frac{n}{R_1 R_2}$ ve sütunlar için de aynısı geçerli olduğundan, dört $\frac{n}{R_i C_j}$ teriminin toplamı $\frac{n \cdot n \cdot n}{(a + b)(c + d)(a + c)(b + d)}$ eder.
2. $a = 30$, $b = 20$, $c = 15$, $d = 35$: $ad - bc = 750$ ve $X^2 = \frac{100 \cdot 750^2}{50 \cdot 50 \cdot 45 \cdot 55} = 9.09 > 6.635$. Test bağımsızlığı $\%1$ düzeyinde reddeder, $p = 0.0026$.
:::

::: solution exr:hyt-sleep-paired
1. $t = \frac{\sqrt{10}\,(1.58 - 1)}{1.230} = 1.491 < 1.833$. Test reddetmez; tek yönlü p-değeri 0.085'tir. Veri bir artış gösterir ama bu artışın bir saati aştığını göstermez.
2. $t_W = \frac{2.33 - 0.75}{\sqrt{(3.201 + 4.009)/10}} = 1.861$, $\nu = 17.8$ ve $p = 0.079$; eşleştirilmiş testte ise 0.0028'dir. İki sütun güçlü biçimde ilişkilidir, çünkü bir ilaçla iyi uyuyan hasta öbür ilaçla da iyi uyur. Welch testi hastalar arasındaki değişimi gürültü sayar, eşleştirme ise onu ortadan kaldırır.
:::

::: solution exr:hyt-t-power-compute
1. `TPower` gücü $n = 32$ için 0.782, $n = 33$ için 0.795 ve $n = 34$ için 0.808 verir, bu yüzden $n = 34$. z formülü $\bigl(\frac{1.960 + 0.842}{0.5}\bigr)^2 = 31.4$ verir, yani 32: $\sigma$'yı kestirmenin bedelini hesaba katmaz.
2. Simülasyonla bulunan gücün standart hatası $\sqrt{0.8 \cdot 0.2 / 20000} = 0.0028$'dir, bu yüzden iki sayı arasındaki fark yaklaşık 0.006'yı aşmamalıdır.
3. $d = 0.2$ için $n = 199$; $d = 0.8$ için $n = 15$. Logaritmik ölçeklerde noktalar eğimi $-2$ olan bir doğruya yakındır: $n$, z formülü olan $\frac{7.85}{d^2}$'nin biraz üstündedir ve fark en çok büyük $d$ için önemlidir.
:::

::: solution exr:hyt-prove-np
1. $\phi \equiv \alpha$ testinin büyüklüğü $\alpha$, gücü $\alpha$'dır. $\phi^*$ bir en iyi test olduğundan $E_1 \phi^* \ge \alpha$.
2. $E_1 \phi^* = \alpha$ ise $\phi \equiv \alpha$ da bir en iyi testtir. @prop:hyt-no-two-sided-ump önermesinin ispatındaki akıl yürütme, her en iyi testin hemen her yerde $f_1 > k f_0$ iken 1, $f_1 < k f_0$ iken 0 olduğunu gösterir. $\phi \equiv \alpha$ bu iki değerden hiçbirini almadığı için hemen her yerde $f_1 = k f_0$ olur. İntegral alınca $k = 1$ çıkar, bu yüzden hemen her yerde $f_1 = f_0$ olur.
3. Sayılabilir bir örnek uzayda $E_1 \phi^* - E_1 \phi - k(E_0 \phi^* - E_0 \phi) = \sum_x (\phi^*(x) - \phi(x))(f_1(x) - k f_0(x))$ olur ve ispattaki işaret akıl yürütmesine göre her terim en az 0'dır.
:::

::: solution exr:hyt-prove-p-uniform
1. $F$, $T$'nin $H_0$ altındaki dağılım fonksiyonu olsun. $P_0(T = t) = 0$ olduğundan $p = P_0(T \ge t) = 1 - F(t)$ olur. @thm:quantile-transform gereğince $F(T)$, $[0, 1]$ üzerinde düzgündür, bu yüzden $1 - F(T)$ de düzgündür.
2. $U$ düzgün ise $P(-2 \ln U > x) = P(U < e^{-x/2}) = e^{-x/2}$ olur; bu $\chi^2(2)$ dağılımıdır. $k$ bağımsız $\chi^2(2)$ değişkeninin toplamı $\chi^2(2k)$ dağılımına sahiptir (@prop:sdist-chi-squared-additive).
3. $-2(\ln 0.08 + \ln 0.11 + \ln 0.06) = 15.09 > 12.592$, bu yüzden birleşik test reddeder, $p = 0.020$; oysa hiçbir çalışma tek başına reddetmez.
:::

::: solution exr:hyt-t-lrt
$N = m + n$ olsun. Ortalamalar sabitken en iyi $\sigma^2$, sapma karelerinin ortalamasıdır ve olabilirliğin maksimumu $(\hat\sigma^2)^{-N/2}$ ile bir sabitin çarpımıdır. Bütün $\Theta$ üzerinde $N \hat\sigma^2 = \sum_i (x_i - \bar x)^2 + \sum_j (y_j - \bar y)^2 = (N - 2) s_p^2$ olur. $H_0$ altında ortak ortalama $\bar z = \frac{m \bar x + n \bar y}{N}$'dir ve şu olur:
$$ N \hat\sigma_0^2 = (N - 2) s_p^2 + m(\bar x - \bar z)^2 + n(\bar y - \bar z)^2 = (N - 2) s_p^2 + \frac{mn}{N}(\bar x - \bar y)^2 . $$
Böylece $\frac{mn}{N} = (\frac1m + \frac1n)^{-1}$ olduğundan $\Lambda^{-2/N} = \frac{\hat\sigma_0^2}{\hat\sigma^2} = 1 + \frac{mn (\bar x - \bar y)^2}{N (N - 2) s_p^2} = 1 + \frac{T^2}{N - 2}$ olur.
:::

::: solution exr:hyt-prove-holm
1. Holm, $H_{(j)}$ hipotezini ancak ve ancak her $i \le j$ için $p_{(i)} \le \frac{\alpha}{m - i + 1}$ olduğunda, yani her $i \le j$ için $(m - i + 1) p_{(i)} \le \alpha$ olduğunda reddeder. $\alpha < 1$ ile bu, $\tilde p_{(j)} \le \alpha$ demektir.
2. $(m - i + 1) p_{(i)}$ çarpımları 0.010, 0.036, 0.048, 0.063, 0.120, 0.205, 0.48, 0.81, 0.96 ve 0.81'dir. Bunların birikimli maksimumları 0.010, 0.036, 0.048, 0.063, 0.120, 0.205, 0.48, 0.81, 0.96 ve 0.96'dır. Üçü en çok 0.05'tir.
3. $j$, doğru sıfır hipotezlerine ait en küçük p-değerinin sıralı listedeki yeri olsun. Doğru bir sıfır hipotezi reddedilirse $H_{(j)}$ reddedilmiştir, yani $(m - j + 1) p_{(j)} \le \alpha$. $m - j + 1 \ge m_0$ olduğundan $p_{(j)} \le \frac{\alpha}{m_0}$ çıkar ve bu olayın olasılığı birleşim sınırıyla en çok $\alpha$'dır.
:::

::: solution exr:hyt-uniform-ump
1. $c = (1 - \alpha)^{1/n}$ olsun. $\theta \ge c$ için $\beta(\theta) = P_\theta(\max_i X_i > c) = 1 - (\frac{c}{\theta})^n$ ve $\theta < c$ için $\beta(\theta) = 0$'dır. Artandır, bu yüzden büyüklük $\beta(1) = 1 - c^n = \alpha$'dır.
2. $\theta_1 > 1$ sabit olsun ve $\psi$ düzeyi $\alpha$ olan bir test olsun. $\{\max_i x_i \le 1\}$ üzerinde $\theta_1$ altındaki yoğunluk $\theta_1^{-n}$, $\theta = 1$ altında ise 1'dir. Böylece $E_{\theta_1}[\psi \mathbf 1\{\max \le 1\}] = \theta_1^{-n} E_1 \psi \le \theta_1^{-n} \alpha$ olur. $\{\max_i x_i > 1\}$ üzerinde $\psi \le 1$ ve bu kümenin olasılığı $1 - \theta_1^{-n}$'dir. Böylece $E_{\theta_1} \psi \le 1 - \theta_1^{-n}(1 - \alpha) = \beta(\theta_1)$.
3. $c = 0.95^{0.1} = 0.99488$ ve $\beta(1.2) = 1 - \frac{0.95}{1.2^{10}} = 0.847$.
:::

::: hint exr:hyt-neyman-pearson-1933
Hatalar makalenin başında birinci ve ikinci tür hatalar olarak görünür ve ana sonuç bölgeyi iki olabilirliğin oranına göre seçer. Onların koşulunu @thm:hyt-neyman-pearson teoreminin 2. maddesiyle karşılaştırın.
:::

::: hint exr:hyt-pearson-1900
Pearson'ın istatistiği, @def:sim-chi-squared tanımındaki $X^2$'dir. Her örnek için hücreleri ve veriden kestirilen parametreleri sayın, sonra $k - 1$ ile $k - 1 - d$'yi karşılaştırın.
:::

::: hint exr:hyt-holm-1979
Holm'un ispatı, @prop:hyt-holm önermesinin ispatı gibi Boole eşitsizliğine dayanır. Ağırlıklı biçim için aynı ispatı izleyin; olay olarak her doğru sıfır hipotezi $i$ için $p_i > \alpha w_i / W_0$ olmasını alın. Burada $W_0$, doğru sıfır hipotezlerinin toplam ağırlığıdır.
:::
