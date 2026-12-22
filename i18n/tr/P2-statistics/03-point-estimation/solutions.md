---
title: Çözümler
source: content/P2-statistics/03-point-estimation/solutions.md
source_hash: "6d38c3ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pest-models
1. Veri, tura sayısı $X$'tir ve $\mathcal{X} = \{0, 1, \dots, 20\}$'dir. Model $\{\operatorname{Bin}(20, p) : p \in [0, 1]\}$'dir, yani $\theta = p$ ve $\Theta = [0, 1]$.
2. Hayır: $\theta$ ve $-\theta$ aynı $\mathcal{N}(\theta^2, 1)$ dağılımını verir. $[0, \infty)$ üzerinde $\theta \mapsto \theta^2$ dönüşümü birebirdir, bu yüzden model tanımlanabilirdir.
3. $\frac{nM}{k} = \frac{600}{7} \approx 85.7$ bir tam sayı değildir, bu yüzden olasılık en büyük değerini tam kısım olan $N = 85$'te alır.
:::

::: answer chk:pest-estimators
1. $E \frac{X_1 + 3X_2}{4} = \frac{\mu + 3\mu}{4} = \mu$, yani yansızdır. Varyansı $\frac{1 + 9}{16}\sigma^2 = 0.625\,\sigma^2$'dir ve $\bar X_2$'nin varyansı olan $0.5\,\sigma^2$'den büyüktür.
2. @thm:pest-bias-variance gereğince $0.2^2 + 0.3^2 = 0.13$.
3. $M = 41$ ve $n = 3$ için $\frac43 \cdot 41 - 1 \approx 53.7$ bulunur. Ortalama $\frac{73}{3}$'tür, bu yüzden $2\bar X - 1 \approx 47.7$.
:::

::: answer chk:pest-consistency
1. $X_1$ sabit değilse hayır. $P(|X_1 - \mu| > \varepsilon)$ olasılığı $n$'ye bağlı değildir, bu yüzden 0'a yakınsamaz.
2. Zayıf yasa gereğince olasılıkta $\bar X_n \to p$ olur ve $h(u) = u(1 - u)$ süreklidir, bu yüzden @lem:pest-continuous-map gereğince $\bar X_n(1 - \bar X_n) \to p(1 - p)$ olur.
3. Yanlılık $-\frac{3\mu}{n+3} + \frac5n \to 0$ ve varyans $\frac{n^2}{(n+3)^2} \cdot \frac{\sigma^2}{n} \to 0$'dır. @prop:pest-mse-consistent uygulanır.
:::

::: answer chk:pest-moments
1. $\frac{1}{\hat p} = \bar X_n$, yani $\hat p = \frac{1}{\bar X_n}$.
2. $\frac{\hat\alpha}{\hat\alpha + 1} = \bar X_n$ eşitliğinden $\hat\alpha = \frac{\bar X_n}{1 - \bar X_n}$ bulunur.
3. $\hat\alpha = \frac{9}{4.5} = 2$ ve $\hat\beta = \frac{3}{4.5} \approx 0.67$ (milimetre başına).
:::

::: answer chk:pest-sufficiency
1. $P_p(X = (1, 0) \mid X_1 = 1) = P_p(X_2 = 0) = 1 - p$ ve bu $p$'ye bağlıdır. Yani $X_1$ yeterli değildir.
2. $\prod_i (1 - p)^{x_i - 1} p = p^n (1 - p)^{\sum_i x_i - n}$, bu yüzden $\sum_i X_i$ yeterlidir.
3. Ortak yoğunluk $(2\pi\sigma^2)^{-n/2} \exp\big( -\frac{1}{2\sigma^2} \sum_i (x_i - \mu)^2 \big)$'dir, bu yüzden $\sum_i (X_i - \mu)^2$ yeterlidir.
:::

::: answer chk:pest-exponential-families
1. $(1 - p)^{k-1} p = \exp\big( k \ln(1 - p) + \ln\frac{p}{1-p} \big)$. Yani $\{1, 2, \dots\}$ üzerinde $T(k) = k$, $h = 1$, $\eta = \ln(1 - p) < 0$ ve $A(\eta) = \ln\frac{1-p}{p} = \eta - \ln(1 - e^\eta)$.
2. $A'(\eta) = \frac{e^\eta}{1 + e^\eta} = p$ ve $A''(\eta) = \frac{e^\eta}{(1 + e^\eta)^2} = p(1 - p)$.
3. Evet. Yoğunluk $\frac{1}{\sqrt{2\pi}} \exp\big( \frac x\theta - \frac{x^2}{2\theta^2} - \frac12 - \ln\theta \big)$'dir; $T(x) = (x, x^2)$ ve $\eta = (\frac1\theta, -\frac{1}{2\theta^2})$. Doğal parametre $\mathbb{R}^2$'nin açık bir kümesini değil, bir eğriyi tarar.
:::

::: answer chk:pest-rao-blackwell
1. Simetri gereği $E(X_i \mid T)$ her $i$ için aynıdır ve $n$ değerin toplamı $E(T \mid T) = T$ eder. Yani $E(X_1 \mid T) = \frac Tn = \bar X_n$.
2. $E_p T(T - 1) = \operatorname{Var} T + (E T)^2 - E T = np(1 - p) + n^2 p^2 - np = n(n - 1)p^2$. Üstel aileler için elde edilen sonuca göre $T$ tam ve yeterli bir istatistiktir, bu yüzden @thm:pest-lehmann-scheffe uygulanır.
3. $0.9^4 \approx 0.656$ ve $e^{-0.4} \approx 0.670$.
:::

::: answer chk:pest-comparison
1. $0.81 + 0.01\,\theta^2 < 1$ eşitsizliği ancak ve ancak $|\theta| < \sqrt{19} \approx 4.36$ ise geçerlidir.
2. Yaklaşık $101 \cdot \frac2\pi \approx 64$ gözlem.
3. $f(0) = \frac14$, bu yüzden etkinlik $4 \cdot \frac{1}{16} \cdot \frac{\pi^2}{3} = \frac{\pi^2}{12} \approx 0.82$ olur.
:::

## Alıştırmalar

::: solution exr:pest-three-biases
1. $T_1$ ve $T_2$ yansızdır ve varyansları $\sigma^2$ ile $\frac{\sigma^2}{2}$'dir. $T_3 = \frac{n}{n+1}\bar X_n$'nin ortalaması $\frac{n}{n+1}\mu$'dür, yani yanlılığı $-\frac{\mu}{n+1}$ ve varyansı $\frac{n\sigma^2}{(n+1)^2}$'dir.
2. Hata kareler ortalamaları $\sigma^2$, $\frac{\sigma^2}{2}$, $\frac{n\sigma^2 + \mu^2}{(n+1)^2}$ ve $\bar X_n$ için $\frac{\sigma^2}{n}$'dir.
3. $n = 9$ ve $\sigma = 1$ ile $T_3$'ün hatası $\frac{9 + \mu^2}{100}$, $\bar X_9$'un hatası $\frac19$'dur. Birincisi, $\mu^2 < \frac{100}{9} - 9 = \frac{19}{9}$ iken, yani $|\mu| < 1.45$ iken daha küçüktür.
:::

::: solution exr:pest-mse-mean
1. $\bar X_n$ yansızdır, bu yüzden hatası varyansına eşittir: $\frac{p(1 - p)}{n}$.
2. $p(1 - p)$ en büyük değerini $p = \frac12$'de alır, bu yüzden en büyük hata $\frac{1}{4n}$'dir.
3. $n \ge 250$ iken $\frac{1}{4n} \le 0.001$.
:::

::: solution exr:pest-poisson-moments
1. Toplam 16'dır, bu yüzden $\hat\lambda = \bar X = 2$.
2. Kareler toplamı 44'tür, bu yüzden $\hat m_2 = 5.5$ ve $\hat\sigma_n^2 = 5.5 - 4 = 1.5$. Varyansı eşleştirmek 2 değil, $\hat\lambda = 1.5$ verir. Momentler yöntemi, momentlerin seçimine bağlıdır.
3. $e^{-2} \approx 0.135$.
:::

::: solution exr:pest-s2-normal-mse
1. Burada $\sigma^4 = 81$, $E W = 81$ ve $\operatorname{Var} W = 2 \cdot 9 \cdot 81 = 1458$. $\frac W9$ için: yanlılık 0, varyans 18, hata 18. $\frac{W}{10}$ için: yanlılık $-0.9$, varyans 14.58, hata 15.39. $\frac{W}{11}$ için: yanlılık $\frac{81}{11} - 9 \approx -1.64$, varyans $\frac{1458}{121} \approx 12.05$, hata $\frac{162}{11} \approx 14.73$.
2. $1 - \frac{14.73}{18} \approx \%18$.
3. @prop:pest-s2-mse gereğince hatalar $\frac{2\sigma^4}{n+1}$ ve $\frac{2\sigma^4}{n-1}$'dir ve oranları $\frac{n-1}{n+1}$'dir.
:::

::: solution exr:pest-uniform-multiple
1. $E(cM_n - \theta)^2 = c^2 \frac{n}{n+2}\theta^2 - 2c \frac{n}{n+1}\theta^2 + \theta^2$. $c$ cinsinden bu ikinci dereceden ifade, $c = \frac{n+2}{n+1}$ iken en küçük değerini alır ve bu değer $\theta^2 \big( 1 - \frac{n(n+2)}{(n+1)^2} \big) = \frac{\theta^2}{(n+1)^2}$'dir. $(n + 1)^2 > n(n + 2)$ olduğundan bu değer $\frac{\theta^2}{n(n+2)}$'nin biraz altındadır.
2. $\operatorname{Var} M = E M(M+1) - E M - (E M)^2 = \frac{n(N+1)(N+2)}{n+2} - \frac{n(N+1)}{n+1} - \frac{n^2(N+1)^2}{(n+1)^2}$. $\frac{n(N+1)}{(n+1)^2(n+2)}$ ortak çarpanını dışarı alın. Geriye $(N + 2)(n + 1)^2 - (n + 1)(n + 2) - n(n + 2)(N + 1) = N - n$ kalır. Böylece $\operatorname{Var}\big( (1 + \frac1n)M - 1 \big) = \frac{(n+1)^2}{n^2} \operatorname{Var} M = \frac{(N+1)(N-n)}{n(n+2)}$.
:::

::: solution exr:pest-factorization-four
1. $\prod_i \varphi(x_i - \mu) = (2\pi)^{-n/2} e^{-\sum_i x_i^2/2} \cdot e^{\mu \sum_i x_i - n\mu^2/2}$, bu yüzden $\sum_i X_i$ yeterlidir.
2. $(2\pi\sigma^2)^{-n/2} e^{-\sum_i x_i^2/(2\sigma^2)}$, bu yüzden $\sum_i X_i^2$ yeterlidir.
3. $\prod_i \frac{\beta^\alpha}{\Gamma(\alpha)} x_i^{\alpha-1} e^{-\beta x_i} = \frac{\prod_i x_i^{\alpha - 1}}{\Gamma(\alpha)^n} \cdot \beta^{n\alpha} e^{-\beta \sum_i x_i}$, bu yüzden $\sum_i X_i$ yeterlidir.
4. Ortak yoğunluk $1\{\theta < \min_i x_i\} \, 1\{\max_i x_i < \theta + 1\}$'dir. Bu, $\theta$'nın ve $(\min_i X_i, \max_i X_i)$ ikilisinin bir fonksiyonudur; dolayısıyla bu ikili yeterlidir.
:::

::: solution exr:pest-beta-family
1. $(0, 1)$ üzerinde $f(x) = \frac{1}{x(1 - x)} \exp\big( \alpha \ln x + \beta \ln(1 - x) - \ln B(\alpha, \beta) \big)$. Yani $h(x) = \frac{1}{x(1-x)}$, $T(x) = (\ln x, \ln(1 - x))$, $\eta = (\alpha, \beta)$ ve $B(\theta) = \ln B(\alpha, \beta)$.
2. @prop:pest-expfam-sufficient gereğince $\big( \sum_i \ln X_i, \sum_i \ln(1 - X_i) \big)$.
3. $\beta = 1$ iken $f(x) = \alpha x^{\alpha - 1} = \frac1x \exp(\alpha \ln x + \ln\alpha)$, yani $A(\eta) = -\ln\eta$. O hâlde $E \ln X = A'(\alpha) = -\frac1\alpha$.
:::

::: solution exr:pest-s2-consistent
1. $S_n^2$ yansızdır ve varyansı 0'a yakınsar, bu yüzden hatası 0'a yakınsar ve @prop:pest-mse-consistent uygulanır.
2. $\mu_4 = 3\sigma^4$ ile parantez $\big( 3 - \frac{n-3}{n-1} \big)\sigma^4 = \frac{2n}{n-1}\sigma^4$ olur ve varyans, @prop:pest-s2-mse içindeki gibi $\frac{2\sigma^4}{n-1}$'dir.
:::

::: solution exr:pest-compute
$2\bar X_n$ kestiricisi `func(x []float64) float64 { return 2 * estimate.Mean(x) }` fonksiyonudur; $M_n$'nin katları da aynı biçimde `estimate.Max` kullanır. Her kestirici `MonteCarlo` fonksiyonuna `Uniform(1)`, $n = 10$ ve $\theta = 1$ ile verilir.

1. $n = 10$ için kesin değerler: $2\bar X_n$'nin yanlılığı 0, hatası $\frac{1}{30} \approx 0.0333$'tür. $M_n$'nin yanlılığı $-\frac{1}{11} \approx -0.091$, varyansı $\frac{10}{121 \cdot 12} \approx 0.0069$ ve hatası $\frac{2}{132} \approx 0.0152$'dir. $\frac{11}{10}M_n$'nin yanlılığı 0, hatası $\frac{1}{120} \approx 0.00833$'tür. $\frac{12}{11}M_n$'nin yanlılığı $-\frac{1}{121}$, hatası $\frac{1}{121} \approx 0.00826$'dır. 4 standart hatadan büyük bir fark, kodda bir hata olduğunu gösterir.
2. $n = 100$ için $2\bar X_n$'nin hatası $\frac{1}{300}$'dir, yani öncekinin yaklaşık onda biridir. $M_n$'nin katlarının hataları yaklaşık $\frac{1}{n^2}$'dir, yani öncekilerin yaklaşık yüzde biridir.
3. $\bar X_{11}$ ile ortancanın varyans oranı, kesin değer olan $0.66$'ya yakın, yani $0.64$ limitinin biraz üstünde çıkmalıdır.
:::

::: hint exr:pest-rb-convex
Madde 1 için koşullu Jensen eşitsizliğini $Y = \delta - g(\theta)$ üzerine uygulayın ve ortalamayı kule kuralıyla alın. Madde 2 için $L(u) = u^2$ alın. Madde 3 için $n = 2$, $\delta = X_1$, $\delta^* = \frac{X_1 + X_2}{2}$, $c = 0.4$ ve $p = 0.95$ alın: $P(|\delta - p| > c)$ ile $P(|\delta^* - p| > c)$ olasılıklarını hesaplayın.
:::

::: hint exr:pest-order-sufficient
$\prod_i f(x_i; \theta)$ ortak kütle fonksiyonu $x_i$ değerleri permüte edildiğinde değişmez, bu yüzden sıralanmış değerlerin bir fonksiyonudur. Birbirinden farklı sıralanmış değerler verildiğinde, $n!$ dizilişin her birinin koşullu olasılığı $\frac{1}{n!}$'dir. Tekrarlar varsa, farklı dizilişleri multinom katsayısıyla sayın.
:::

::: hint exr:pest-mvu-poisson-one
$T = t$ verildiğinde $X_1$'in dağılımı, @ex:pest-poisson-rao-blackwell içindeki gibi $\operatorname{Bin}(t, \frac1n)$'dir. $T$ tamdır (@ex:pest-complete-cases). Madde 3 için $E s^T = e^{n\lambda(s - 1)}$ eşitliğinin $s$'ye göre türevini alıp $E\, T s^{T-1}$'i bulun ve $s = 1 - \frac1n$ koyun.
:::

::: hint exr:pest-gamma-consistency
Moment dönüşümünün @sec:pest-moments kısmında bulunan $U$ görüntüsüyle birlikte @thm:pest-moments-consistent teoremini kullanın; gama dağılımının her mertebeden momenti vardır. Madde 2 için $\sum_i X_i$, şekli $n$ ve hızı $\lambda$ olan gama dağılımına sahiptir ve $\int_0^\infty \frac1s \frac{\lambda^n s^{n-1}}{(n-1)!} e^{-\lambda s} \, ds = \frac{\lambda}{n-1}$ olur. Madde 3 için, üstel ailede toplam tam ve yeterlidir.
:::

::: hint exr:pest-pearson-crabs
$Y$'nin varyansı $\lambda(1 - \lambda)d^2$'dir ve $Y$'nin üçüncü merkezî momenti, bir Bernoulli değişkeninin üçüncü merkezî momentinin $d^3$ katıdır. $u = 2\lambda - 1$ ile iki denklem $\frac{u^2}{1 - u^2} = \frac{k_3^2}{4(v - 1)^3}$ verir ve $u$'nun işareti $k_3$'ün işaretidir. Böylece $\mu < \nu$ koşulu tek bir çözüm bırakır. Madde 4 için: örneklemin altıncı momenti de kendi hatası olan bir kestirimdir.
:::

::: hint exr:pest-tanks
Madde 1 için $M = 140$ iken $\frac54 \cdot 140 - 1 = 174$ bulunur, $88.75$ ortalaması ise $176.5$ verir. Kestirimleri @prop:pest-uniform-max içindeki varyanslara yerleştirin. Madde 2 için ortak kütle fonksiyonu, maksimumu en çok $N$ olan kümeler üzerinde $1/\binom Nn$'dir. Madde 3 için $E_n \phi(M) = \phi(n)$ olur, çünkü $N = n$ iken $M = n$'dir; $P_N(M = N) > 0$ olduğunu kullanarak yukarı doğru devam edin.
:::
