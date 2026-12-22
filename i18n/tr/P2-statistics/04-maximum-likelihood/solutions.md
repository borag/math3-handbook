---
title: Çözümler
source: content/P2-statistics/04-maximum-likelihood/solutions.md
source_hash: "fead2c44"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mle-likelihood
1. $L_4(\lambda) = \prod_i e^{-\lambda} \frac{\lambda^{x_i}}{x_i!} \propto \lambda^6 e^{-4\lambda}$, çünkü sayımların toplamı 6'dır.
2. $L_2(3) = 0$, çünkü $\theta = 3$ iken 5 değeri imkânsızdır. $L_2(6) = \frac{1}{6^2} = \frac{1}{36}$.
3. $\frac{L(0.2)}{L(0.5)} = 0.4^7 \cdot 1.6^{13} \approx 0.74$, bu yüzden $p = 0.5$ değerinin olabilirliği daha büyüktür: $p = 0.2$ değerininkinin yaklaşık 1.36 katıdır.
:::

::: answer chk:mle-estimators
1. $\hat\lambda = \bar x = 1.5$ ve @prop:mle-invariance gereğince $e^{-\lambda}$ için en çok olabilirlik kestiricisi $e^{-1.5} \approx 0.22$'dir.
2. $\ell_n(v) = -\frac n2 \ln v - \frac{1}{2v} \sum x_i^2$ fonksiyonunun maksimumu $\hat v = \frac1n \sum_i x_i^2$ noktasındadır.
3. $L_5(\theta) = \theta^{-5}$ ifadesi, $\theta < \min_i x_i = 0.8$ ve $2\theta > \max_i x_i = 4.7$ olduğunda geçerlidir, aksi hâlde 0'dır. Hiçbir $\theta$ ikisini birlikte sağlamaz, bu yüzden $L_5$ her yerde 0'dır: veri modelle çelişir ve en çok olabilirlik kestiricisi yoktur.
:::

::: answer chk:mle-information
1. $\ln f = \ln\lambda - \lambda x$, bu yüzden $S(\lambda; x) = \frac1\lambda - x$ ve $I(\lambda) = \operatorname{Var} X = \frac{1}{\lambda^2}$.
2. $E\big(\frac X\lambda - 1\big)^2 = \frac{\operatorname{Var} X}{\lambda^2} = \frac{1}{\lambda}$, örnekteki gibi.
3. @prop:mle-information-additive gereğince $I_{40}(0.1) = \frac{40}{0.1 \cdot 0.9} \approx 444$.
:::

::: answer chk:mle-cramer-rao
1. Alt sınır $\frac{p(1-p)}{n}$'dir ve $\bar X$ ona ulaşır.
2. $\frac{\sigma^2}{n} = \frac{4}{25} = 0.16$.
3. Hayır. $\operatorname{Var} X_1 = \lambda$, yani $\frac\lambda5$ alt sınırının beş katıdır.
:::

::: answer chk:mle-consistency
1. $D = \frac12 \ln 2 + \frac12 \ln\frac23 \approx 0.144$. Ters sırada $\frac14 \ln\frac12 + \frac34 \ln\frac32 \approx 0.131$.
2. $f_{\theta_j} = f_{\theta_0}$ ise her örneklem için $\ell_n(\theta_j) = \ell_n(\theta_0)$ olur ve olabilirlik bu iki değeri ayıramaz.
3. Evet: $\ell_n(\mu) = -\frac12 \sum_i (x_i - \mu)^2 + c$ için $\ell_n'' = -n < 0$.
:::

::: answer chk:mle-asymptotic
1. $\frac{1}{I(p)} = p(1-p)$. $g(p) = \ln\frac{p}{1-p}$ için $g'(p) = \frac{1}{p(1-p)}$ olur, bu yüzden asimptotik varyans $\frac{g'(p)^2}{I(p)} = \frac{1}{p(1-p)}$'dir.
2. $g(\lambda) = e^{-\lambda}$ ve $I = \frac1\lambda$ ile limit $\mathcal N(0, \lambda e^{-2\lambda})$'dir.
3. Destek $(0, \theta)$, $\theta$'ya bağlıdır, bu yüzden düzenlilik koşulları sağlanmaz. En çok olabilirlik kestiricisi $\frac{1}{\sqrt n}$ hızıyla değil, $\frac1n$ hızıyla yakınsar.
:::

::: answer chk:mle-computing
1. $S_n = \frac T\lambda - n$ ve $\ell_n'' = -\frac{T}{\lambda^2}$, bu yüzden Newton yöntemi $\lambda_1 = 2\lambda_0 - \frac{n\lambda_0^2}{T}$ verir ve bu yalnızca $\lambda_0 = \bar x$ ise $\bar x$ olur. $I_n = \frac n\lambda$ ile skorlama ise her başlangıç noktasından $\lambda_1 = \frac Tn = \bar x$ verir.
2. Tepeler arasında $\ell$ dışbükeydir, $\ell'' > 0$ olur ve Newton adımı $-\frac{S}{\ell''}$ aşağı, bir minimuma doğru yönelir. Skorlama adımı $\frac{S}{I_n}$, $S$ ile aynı işarete sahiptir, bu yüzden yukarı yönelir.
3. Her $r_i$ 1'e yakındır, bu yüzden $w_k$ ne olursa olsun $w_{k+1}$ 1'e yakındır.
:::

::: answer chk:mle-standard-errors
1. $I_4(\hat\lambda) = \frac{4}{1.5}$ ve $J_4(\hat\lambda) = \frac{T}{\hat\lambda^2} = \frac{6}{2.25} = \frac{4}{1.5}$, bu yüzden ikisi de $\operatorname{se} = \sqrt{0.375} \approx 0.61$ verir.
2. $I^{-1} = \begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix}$, bu yüzden asimptotik varyans 1'dir. $\theta_2$ bilindiğinde $\frac{1}{2}$ olur.
3. Büyük $\sigma$ için $-10\ln\sigma$ terimi yavaş düşer. Küçük $\sigma$ için $-\frac{W}{2\sigma^2}$ terimi hızlı düşer. Eğri solda daha diktir.
:::

## Alıştırmalar

::: solution exr:mle-three-models
1. $\hat p = \frac{7}{20} = 0.35$ ve @ex:mle-bernoulli içindeki gibi $\ell'' < 0$.
2. $\ell_8(\lambda) = 16 \ln\lambda - 8\lambda + c$, bu yüzden $\hat\lambda = 2$ ve $\ell_8'' = -\frac{16}{\lambda^2} < 0$.
3. Toplam 15'tir, bu yüzden $\ell_4(\lambda) = 4\ln\lambda - 15\lambda$ ve $\hat\lambda = \frac{4}{15} \approx 0.267$ (yılda) olur; $\ell_4'' = -\frac{4}{\lambda^2} < 0$.
:::

::: solution exr:mle-uniform-max
1. $M \le t$ ancak ve ancak her $X_i \le t$ ise sağlanır, bu yüzden $P(M \le t) = (\frac t\theta)^n$. Yoğunluk $\frac{n t^{n-1}}{\theta^n}$'dir ve $E M = \int_0^\theta \frac{n t^n}{\theta^n} \, dt = \frac{n}{n+1}\theta$.
2. Değişmezlik gereğince $\frac\theta2$ için en çok olabilirlik kestiricisi $\frac{4.7}{2} = 2.35$'tir. Örneklem ortalaması $2.94$'tür ve bu, $\frac\theta2$ için moment kestirimidir.
3. Yanlıdır, çünkü $E M < \theta$. Tutarlıdır: $P(M \le \theta - \varepsilon) = (1 - \frac\varepsilon\theta)^n \to 0$.
:::

::: solution exr:mle-bernoulli-information
1. @ex:mle-information-examples örneğine bakın.
2. $p(1-p)$, $p = \frac12$ noktasında en büyüktür, bu yüzden bilgi orada en küçüktür ve değeri 4'tür.
3. Standart hata $\sqrt{\frac{p(1-p)}{n}} \le \frac{1}{2\sqrt n}$'dir ve bu, $n \ge 625$ iken en çok $0.02$'dir.
:::

::: solution exr:mle-normal-hessian
1. $\ell_n = -\frac n2 \ln v - \frac{1}{2v}\sum_i (x_i - \mu)^2 + c$. $\frac1v \sum_i (x_i - \mu) = 0$ ve $-\frac{n}{2v} + \frac{1}{2v^2} \sum_i (x_i - \mu)^2 = 0$ denklemleri $\hat\mu = \bar x$ ve $\hat v = \frac Wn$ sonucunu verir.
2. İkinci türevler $-\frac nv$, $-\frac{1}{v^2}\sum_i(x_i - \mu)$ ve $\frac{n}{2v^2} - \frac{1}{v^3}\sum_i (x_i - \mu)^2$'dir. En çok olabilirlik kestiricisinde bunlar $-\frac{n}{\hat v}$, $0$ ve $-\frac{n}{2\hat v^2}$ olur. Köşegen elemanları negatif olan köşegen bir matris negatif tanımlıdır.
3. $(\mu, \sigma)$ koordinatlarında en çok olabilirlik kestiricisindeki Hesse matrisi köşegendir ve elemanları $-\frac{n}{\hat\sigma^2}$ ile $-\frac{2n}{\hat\sigma^2}$'dir. İkisi de negatiftir, @ex:mle-normal içindeki gibi.
:::

::: solution exr:mle-function
1. $\hat\lambda = \frac{4}{15}$, bu yüzden ortancanın en çok olabilirlik kestiricisi $3.75 \ln 2 \approx 2.60$ yıldır.
2. $P(X > 5) = e^{-5\lambda}$ ve en çok olabilirlik kestiricisi $e^{-5 \cdot 4/15} = e^{-4/3} \approx 0.264$'tür.
3. $g(\lambda) = e^{-5\lambda}$, $g'(\lambda) = -5e^{-5\lambda}$ ve $I(\lambda) = \frac{1}{\lambda^2}$ ile $\sqrt n(g(\hat\lambda) - g(\lambda))$ için asimptotik varyans $25\lambda^2 e^{-10\lambda}$'dir. $n = 4$ için yerine koyarak bulunan standart hata yaklaşık $0.18$'dir.
:::

::: solution exr:mle-normal-information
1. $\ln f$'nin $\mu$'ye göre ikinci türevi $-\frac{1}{\sigma^2}$'dir, bu yüzden $I = \frac{1}{\sigma^2}$ olur ve $\operatorname{Var}\bar X = \frac{\sigma^2}{n}$ alt sınırdır.
2. $\ln f = -\frac12 \ln v - \frac{x^2}{2v} + c$ ifadesinin ikinci türevi $\frac{1}{2v^2} - \frac{x^2}{v^3}$'tür ve ortalaması $-\frac{1}{2v^2}$'dir. Bu yüzden $I(v) = \frac{1}{2v^2}$. En çok olabilirlik kestiricisi $\hat v = \frac1n \sum_i X_i^2$'dir, yansızdır ve varyansı $\frac{2v^2}{n}$'dir; bu da alt sınırdır. Etkindir.
3. $v = \sigma^2$ ile $\frac{dv}{d\sigma} = 2\sigma$, bu yüzden $I(\sigma) = \frac{4\sigma^2}{2\sigma^4} = \frac{2}{\sigma^2}$.
:::

::: solution exr:mle-poisson-cr
1. $\lambda$ için $\frac\lambda n$ ve $e^{-\lambda}$ için $\frac{\lambda e^{-2\lambda}}{n}$.
2. $E(1 - \frac1n)^T = e^{n\lambda(-1/n)} = e^{-\lambda}$.
3. $E(1 - \frac1n)^{2T} = e^{n\lambda((1 - 1/n)^2 - 1)} = e^{-2\lambda + \lambda/n}$, bu yüzden varyans $e^{-2\lambda}(e^{\lambda/n} - 1)$'dir. $u > 0$ için $e^u - 1 > u$ olduğundan bu değer $e^{-2\lambda}\frac\lambda n$'nin üstündedir.
:::

::: solution exr:mle-kl-normal
1. $\ln\frac{f_1}{f_2} = \ln\frac{\sigma_2}{\sigma_1} - \frac{(x - \mu_1)^2}{2\sigma_1^2} + \frac{(x - \mu_2)^2}{2\sigma_2^2}$. $f_1$ altında $E(X - \mu_1)^2 = \sigma_1^2$ ve $E(X - \mu_2)^2 = \sigma_1^2 + (\mu_1 - \mu_2)^2$'dir. Ortalamayı alın.
2. $\frac{(\mu_1 - \mu_2)^2}{2\sigma^2}$.
3. $D(\mathcal N(0, 1) \,\|\, \mathcal N(0, 4)) = \ln 2 + \frac18 - \frac12 \approx 0.318$ ve ters sırada $-\ln 2 + 2 - \frac12 \approx 0.807$.
:::

::: solution exr:mle-hardy-weinberg
1. $\ell = (2n_1 + n_2)\ln\theta + (n_2 + 2n_3)\ln(1 - \theta) + c$, yani $2n$ denemede $2n_1 + n_2$ başarının log-olabilirliğidir. Bu yüzden $\hat\theta = \frac{2n_1 + n_2}{2n}$.
2. Bir kişi için skor $\frac{Y}{\theta} - \frac{2 - Y}{1 - \theta}$'dır; burada A genlerinin sayısı $Y$, $\operatorname{Bin}(2, \theta)$ dağılımına sahiptir. Varyansı $\frac{2}{\theta(1 - \theta)}$'dir.
3. $\hat\theta = \frac{596 + 489}{2000} = 0.5425$ ve $\operatorname{se} = \sqrt{\frac{0.5425 \cdot 0.4575}{2000}} \approx 0.011$.
:::

::: solution exr:mle-gamma-compute
1. `GammaProfile` üzerinde Newton yöntemi ile $\psi'(a) - \frac1a$ bilgisiyle skorlama aynı adımları atar, çünkü profilin eğriliği $a$ dışında veriye bağlı değildir. Moment başlangıcından birkaç adım $10^{-10}$ toleransına ulaşır.
2. $\psi'(2.5) \approx 0.490$ ile formül $n = 100$ için $0.111$ varyansını verir; standart sapma $0.33$'tür. Simülasyonla bulunan varyans buna yakın ve biraz daha büyük olmalıdır, çünkü $\hat a$'nın $\frac1n$ mertebesinde bir yanlılığı vardır.
3. Formül, moment kestiricisi için $\frac{2 \cdot 2.5 \cdot 3.5}{100} = 0.175$ verir. $\frac{0.111}{0.175} \approx 0.63$ oranı, moment kestiricisinin asimptotik etkinliğidir: aynı kesinlik için en çok olabilirlik kestiricisinin yaklaşık $1.6$ katı gözleme ihtiyaç duyar.
:::

::: solution exr:mle-biased-bound
1. @thm:mle-cramer-rao ispatında $g'(\theta)$ yerine $\frac{d}{d\theta} E_\theta T = g'(\theta) + b'(\theta)$, $T - g(\theta)$ yerine de $T - E_\theta T$ yazın.
2. $T$'nin yanlılığı $-\frac{\lambda}{n+1}$'dir, bu yüzden $g' + b' = \frac{n}{n+1}$ ve alt sınır $\frac{n\lambda}{(n+1)^2}$'dir. $T$'nin varyansı $\frac{n^2}{(n+1)^2} \cdot \frac\lambda n$'dir, yani aynıdır. İkisi de $\frac\lambda n$'nin altındadır.
3. Hata kareler ortalaması $\frac{n\lambda + \lambda^2}{(n+1)^2}$'dir ve bu, $n^2 + n\lambda < (n+1)^2$ iken, yani $\lambda < 2 + \frac1n$ iken $\frac\lambda n$'nin altındadır. $\frac\lambda n$ alt sınırı yalnızca yansız kestiriciler için geçerlidir.
:::

::: hint exr:mle-gibbs-discrete
1. $\ln u \le u - 1$ eşitsizliğini $u = \frac{g(x)}{f(x)}$ için uygulayın, $f(x)$ ile çarpın ve $f(x) > 0$ olan $x$ değerleri üzerinden toplayın. 2. $p$'yi sabitleyin ve $h(q) = D - 2(p - q)^2$ olsun. O zaman $h(p) = 0$ ve $h'(q) = (q - p)\big(\frac{1}{q(1-q)} - 4\big)$ olur; $q(1 - q) \le \frac14$ olduğundan bu türev $q - p$ ile aynı işarete sahiptir.
:::

::: solution exr:mle-exponential-asymptotic
1. $\sqrt n(\bar X_n - \frac1\lambda) \to \mathcal N(0, \frac{1}{\lambda^2})$ ve $g(u) = \frac1u$ için $g'(\frac1\lambda)^2 = \lambda^4$'tür, bu yüzden limit $\mathcal N(0, \lambda^2)$'dir. Teorem $\frac{1}{I(\lambda)} = \lambda^2$ verir, yani aynıdır.
2. $G \sim \operatorname{Gamma}(n, \lambda)$ için gama integralinden $E G^{-1} = \frac{\lambda}{n-1}$ ve $E G^{-2} = \frac{\lambda^2}{(n-1)(n-2)}$ bulunur. Bunları $n$ ve $n^2$ ile çarpın ve ortalamanın karesini çıkarın.
3. $E\frac{n-1}{G} = \lambda$ ve $\operatorname{Var}\frac{n-1}{G} = \frac{\lambda^2}{n-2}$'dir, yani $\frac{\lambda^2}{n}$ alt sınırının üstündedir. Bu yüzden etkin değildir, ama varyansının $n$ katı $\lambda^2$'ye yakınsar, bu yüzden asimptotik olarak etkindir.
:::

::: solution exr:mle-cauchy-two
1. Skor $\frac{2(-a - \theta)}{1 + (a + \theta)^2} + \frac{2(a - \theta)}{1 + (a - \theta)^2}$'dir. Bunu 0'a eşitleyip açmak $2\theta(a^2 - 1 - \theta^2) = 0$ verir.
2. Olabilirlik 0'a göre simetriktir, bu yüzden $\pm\sqrt{a^2 - 1}$ aynı değere sahiptir. $\theta = 0$ noktasında $\ell$'nin ikinci türevi $\frac{4(a^2 - 1)}{(1 + a^2)^2} > 0$'dır, yani yerel bir minimumdur. $|\theta| \to \infty$ iken olabilirlik 0'a gider, bu yüzden diğer iki kök global maksimumlardır.
3. $a \le 1$ için tek kök 0'dır ve en çok olabilirlik kestiricisi tektir.
:::

::: solution exr:mle-laplace-median
1. $\ell_n(\theta) = -\sum_i |x_i - \theta| + c$. $\sum_i |x_i - \theta|$ ifadesinin eğimi, $\theta$'nın altındaki $x_i$ sayısı eksi üstündeki $x_i$ sayısıdır, bu yüzden toplam bir ortancada en küçüktür. $n$ tek sayı olduğunda ortanca yalnızca bir noktadır.
2. $E\operatorname{sign}(X - \theta) = P(X > \theta) - P(X < \theta) = 0$ ve olasılık 1 ile $\operatorname{sign}^2 = 1$'dir, bu yüzden $I = 1$.
3. $f(\theta) = \frac12$ için $\frac{1}{4f(\theta)^2} = 1 = \frac{1}{I}$ olur. Teorem uygulanamaz, çünkü $\ln f$'nin $x = \theta$ noktasında türevi yoktur.
:::

::: solution exr:mle-fisher-likelihood
1. $\int_0^1 p^7(1-p)^{13} \, dp = \frac{7! \, 13!}{21!}$ ve $\binom{20}{7}\frac{7! \, 13!}{21!} = \frac{20!}{21!} = \frac{1}{21}$.
2. Sonsal yoğunluk, olabilirliğin bir sabitle çarpımıdır, bu yüzden modu $\hat p = 0.35$'tir.
3. Değişmezlik gereğince $\phi$ için en çok olabilirlik kestiricisi $\ln\frac{0.35}{0.65} \approx -0.619$'dur. $p = \frac{e^\phi}{1 + e^\phi}$ ve $\frac{dp}{d\phi} = p(1-p)$ ile $\phi$'nin yoğunluğu $p^8(1-p)^{14}$ ile orantılıdır. Modu $p = \frac{8}{22}$ noktasındadır, yani $\phi = \ln\frac{8}{14} \approx -0.560$. Bir yoğunluk parametreyle birlikte değişir, bir olabilirlik değişmez.
:::

::: solution exr:mle-rao-cramer
1. $\operatorname{Cov}(T, S_{n,j}) = \frac{\partial}{\partial\theta_j} E_\theta T = u_j$, tek parametreli ispattaki gibi. Doğrusal bileşimi alın.
2. Cauchy-Schwarz eşitsizliği $(c \cdot u)^2 \le \operatorname{Var} T \operatorname{Var}(c \cdot S_n) = \operatorname{Var} T \; c^\top I_n c$ verir. $c = I_n^{-1} u$ seçin: o zaman $c \cdot u = c^\top I_n c = u^\top I_n^{-1} u$.
3. $I_n = n \operatorname{diag}(\frac{1}{\sigma^2}, \frac{1}{2\sigma^4})$, bu yüzden alt sınırlar $\mu$ için $\frac{\sigma^2}{n}$ ve $\sigma^2$ için $\frac{2\sigma^4}{n}$'dir. $\bar X$ kendi alt sınırına ulaşır. $S^2$'nin varyansı $\frac{2\sigma^4}{n-1}$'dir ve en küçük varyanslı yansız kestirici olduğu hâlde alt sınırına ulaşamaz.
:::
