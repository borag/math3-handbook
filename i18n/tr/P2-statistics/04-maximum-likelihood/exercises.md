---
title: Alıştırmalar
source: content/P2-statistics/04-maximum-likelihood/exercises.md
source_hash: "b5cc5b8a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mle-three-models {level=1}
Her durumda en çok olabilirlik kestiricisini bulun ve ikinci türevle bunun bir maksimum olduğunu kontrol edin.

1. 20 denemede 7 başarılı olan Bernoulli denemeleri.
2. Poisson sayımları 2, 0, 3, 1, 1, 4, 2, 3.
3. Dört pilin ömürleri, yıl cinsinden, $\lambda$ hızlı üstel dağılımla modellenmiştir: 3.1, 5.4, 2.2, 4.3.
:::

::: exercise exr:mle-uniform-max {level=1}
$X_1, \dots, X_n$, $(0, \theta)$ üzerinde düzgün olsun ve $M = \max_i X_i$ olsun.

1. $0 \le t \le \theta$ için $P(M \le t) = (\frac t\theta)^n$ olduğunu ve $E M = \frac{n}{n+1}\theta$ olduğunu gösterin.
2. Tom'un 2.1, 4.7, 0.8, 3.9, 3.2 verileri için dağılımın ortalaması $\frac\theta2$'nin en çok olabilirlik kestiricisini bulun ve $\bar x$ ile karşılaştırın.
3. $\theta$'nın en çok olabilirlik kestiricisi yansız mıdır? Tutarlı mıdır?
:::

::: exercise exr:mle-bernoulli-information {level=1}
1. Bir Bernoulli denemesinin bilgisinin $I(p) = \frac{1}{p(1-p)}$ olduğunu gösterin.
2. Bilgi hangi $p$ için en küçüktür ve orada değeri nedir?
3. Her $p$ için $\hat p$'nın asimptotik standart hatasını en çok $0.02$ yapmak için kaç deneme gerekir?
:::

::: exercise exr:mle-normal-hessian {level=2}
$x_1, \dots, x_n$, $\mathcal N(\mu, v)$ dağılımından bir örneklem olsun ve $v = \sigma^2$ olsun.

1. İki olabilirlik denklemini çözerek $(\mu, v)$'nin en çok olabilirlik kestiricisini bulun.
2. $\ell_n(\mu, v)$'nin Hesse matrisini en çok olabilirlik kestiricisinde hesaplayın ve negatif tanımlı olduğunu gösterin.
3. $(\mu, \sigma)$ koordinatlarında Hesse matrisini en çok olabilirlik kestiricisinde hesaplayın ve @ex:mle-normal ile karşılaştırın.
:::

::: exercise exr:mle-function {level=2}
@exr:mle-three-models içindeki pil ömürlerini üstel modelle kullanın.

1. Ortanca ömür $\frac{\ln 2}{\lambda}$'nın en çok olabilirlik kestiricisini bulun.
2. Bir pilin 5 yıldan uzun dayanma olasılığının en çok olabilirlik kestiricisini bulun.
3. Madde 2'deki kestiricinin asimptotik varyansını bulmak için delta yöntemini kullanın.
:::

::: exercise exr:mle-normal-information {level=2}
1. $\sigma$ bilindiğinde $\mathcal N(\mu, \sigma^2)$ için $I(\mu) = \frac{1}{\sigma^2}$ olduğunu ve $\bar X$'in etkin olduğunu gösterin.
2. $v$ bilinmeyen $\mathcal N(0, v)$ için $I(v)$'yi, en çok olabilirlik kestiricisi $\hat v$'yi ve varyansını bulun. $\hat v$ etkin midir?
3. $\mathcal N(0, \sigma^2)$ için parametre değişimi kuralını kullanarak $\sigma$ hakkındaki bilgiyi bulun.
:::

::: exercise exr:mle-poisson-cr {level=2}
$X_1, \dots, X_n$ ortalaması $\lambda$ olan Poisson olsun ve $T = \sum_i X_i$ olsun.

1. $\lambda$ için ve $g(\lambda) = e^{-\lambda}$ için Cramér-Rao alt sınırını bulun.
2. $E s^T = e^{n\lambda(s - 1)}$ üreten fonksiyonu kullanarak $\big(1 - \frac1n\big)^T$'nin $e^{-\lambda}$ için yansız olduğunu gösterin.
3. Varyansının $e^{-2\lambda}(e^{\lambda/n} - 1)$ olduğunu ve bunun alt sınırın üstünde kaldığını gösterin.
:::

::: exercise exr:mle-kl-normal {level=2}
1. $D\big(\mathcal N(\mu_1, \sigma_1^2) \,\|\, \mathcal N(\mu_2, \sigma_2^2)\big) = \ln\frac{\sigma_2}{\sigma_1} + \frac{\sigma_1^2 + (\mu_1 - \mu_2)^2}{2\sigma_2^2} - \frac12$ olduğunu gösterin.
2. $\sigma_1 = \sigma_2$ olduğunda sadeleştirin.
3. $\mathcal N(0, 1)$ ile $\mathcal N(0, 4)$ arasındaki her iki ıraksamayı da hesaplayın.
:::

::: exercise exr:mle-hardy-weinberg {level=2}
Dengedeki bir toplulukta AA, Aa ve aa genotiplerinin olasılıkları $\theta^2$, $2\theta(1 - \theta)$ ve $(1 - \theta)^2$'dir. $n$ kişilik bir örneklemin sayımları $n_1$, $n_2$ ve $n_3$'tür.

1. En çok olabilirlik kestiricisinin $\hat\theta = \frac{2n_1 + n_2}{2n}$ olduğunu, yani $2n$ gen içinde A'nın oranı olduğunu gösterin.
2. Bir kişinin bilgisinin $\frac{2}{\theta(1 - \theta)}$ olduğunu gösterin.
3. Kurmaca 298, 489 ve 213 sayımları için $\hat\theta$'yı ve standart hatasını hesaplayın.
:::

::: exercise exr:mle-gamma-compute {level=2 compute=true}
`examples/P2/mle` paketini kullanın.

1. Sabit bir çekirdekle `GammaSample` kullanarak şekil parametresi 2.5 ve hızı 1 olan gama dağılımından 100 değer üretin. Bunları `GammaFit` ile uydurun ve `GammaProfile` üzerinde `Newton`'ı bir bilgi fonksiyonuyla ve bilgi fonksiyonu olmadan çalıştırın. İzlenen yolları karşılaştırın.
2. 2000 kez tekrarlayın. $\hat a$'nın varyansını $\frac{a}{n(a\psi'(a) - 1)}$ formülüyle karşılaştırın.
3. Aynı örneklemler üzerinde momentler yöntemi kestiricisi $\frac{m^2}{v}$'yi hesaplayın ve varyansını delta yönteminden gelen $\frac{2a(a+1)}{n}$ formülüyle karşılaştırın. Hangi kestirici daha iyidir ve ne kadar?
:::

::: exercise exr:mle-biased-bound {level=3}
1. $T$'nin ortalaması $g(\theta) + b(\theta)$ olsun. @thm:mle-cramer-rao teoreminin varsayımları altında $\operatorname{Var}_\theta T \ge \frac{(g'(\theta) + b'(\theta))^2}{n I(\theta)}$ olduğunu ispatlayın.
2. Poisson sayımları ve $T = \frac{n}{n+1}\bar X$ için $T$'nin varyansını bu alt sınırla ve $\frac{\lambda}{n}$ ile karşılaştırın.
3. $\lambda < 2 + \frac1n$ olduğunda $T$'nin hata kareler ortalamasının $\frac\lambda n$'nin altında olduğunu gösterin. Bu neden Cramér-Rao alt sınırıyla çelişmez?
:::

::: exercise exr:mle-gibbs-discrete {level=3}
1. @thm:mle-gibbs teoremini kütle fonksiyonları için, Jensen eşitsizliği yerine yalnızca $u = 1$ noktasında eşitlik olan $\ln u \le u - 1$ eşitsizliğiyle ispatlayın.
2. Bernoulli dağılımları için $D(\operatorname{Ber}(p) \,\|\, \operatorname{Ber}(q)) \ge 2(p - q)^2$ olduğunu gösterin.
:::

::: exercise exr:mle-exponential-asymptotic {level=3}
$X_1, \dots, X_n$, $\lambda$ hızlı üstel olsun ve $\hat\lambda_n = \frac{1}{\bar X_n}$ olsun.

1. $\sqrt n(\hat\lambda_n - \lambda)$'nın asimptotik dağılımını merkezî limit teoremi ve delta yönteminden, sonra bir de @thm:mle-asymptotic-normal teoreminden bulun.
2. $G = \sum_i X_i$'nin $\operatorname{Gamma}(n, \lambda)$ dağılımına sahip olduğunu kullanarak $n \ge 3$ için $E \hat\lambda_n = \frac{n\lambda}{n-1}$ ve $\operatorname{Var} \hat\lambda_n = \frac{n^2 \lambda^2}{(n-1)^2(n-2)}$ olduğunu gösterin.
3. $\frac{n-1}{G}$'nin varyansı $\frac{\lambda^2}{n-2}$ olan yansız bir kestirici olduğunu gösterin. Etkin midir? Asimptotik olarak etkin midir?
:::

::: exercise exr:mle-cauchy-two {level=3}
$a > 0$ olmak üzere $-a$ ve $a$ biçimindeki iki gözlem, merkezi $\theta$ ve ölçeği 1 olan Cauchy dağılımından gelmektedir.

1. Skorun yalnızca $\theta = 0$ noktasında ve, $a > 1$ ise, $\theta = \pm\sqrt{a^2 - 1}$ noktalarında 0 olduğunu gösterin.
2. $a > 1$ için en çok olabilirlik kestiricisinin tek olmadığını ve $\theta = 0$'ın bir yerel minimum olduğunu gösterin.
3. $a \le 1$ için ne olur?
:::

::: exercise exr:mle-laplace-median {level=3}
Merkezi $\theta$ olan Laplace dağılımının yoğunluğu $\frac12 e^{-|x - \theta|}$'dır.

1. $\theta$'nın her en çok olabilirlik kestiricisinin bir örneklem ortancası olduğunu ve $n$ tek sayı olduğunda en çok olabilirlik kestiricisinin yalnızca bir tane olduğunu gösterin.
2. Logaritmik yoğunluk $x = \theta$ noktasında türevlenebilir değildir. $\operatorname{sign}(x - \theta)$ skorunun yine de 0 ortalamasına sahip olduğunu ve $I(\theta) = 1$ olduğunu gösterin.
3. Yoğunluğu $f$ ve ortancası $\theta$ olan bir dağılımın örneklem ortancasının asimptotik varyansı $\frac{1}{4f(\theta)^2}$'dir. @thm:mle-asymptotic-normal teoremi uygulanamasa da burada en çok olabilirlik kestiricisinin asimptotik olarak etkin olduğunu gösterin.
:::

::: exercise exr:mle-fisher-likelihood {level=4 source=fisher1922}
Fisher en çok olabilirlik yöntemini 1922'de ortaya koydu [@fisher1922]. Önceki on yılda yöntemi gerekçelendirme biçimi değişti ve $\theta$'yı önsel dağılımı olan rastgele bir nicelik sayan ters olasılıktan vazgeçti [@aldrich1997]. Bu alıştırma, bir olabilirlik fonksiyonunun $\theta$'nın bir yoğunluğundan farklı davrandığını gösterir. 20 denemede 7 başarı alın.

1. $\int_0^1 \binom{20}{7} p^7 (1-p)^{13} \, dp = \frac{1}{21}$ olduğunu gösterin.
2. $p$ üzerinde düzgün önsel dağılımla $p$'nin sonsal yoğunluğu $21 \binom{20}{7} p^7 (1-p)^{13}$'tür. Modunun $\hat p = 0.35$ olduğunu gösterin.
3. $\phi = \ln\frac{p}{1-p}$ olsun. $\phi$'nin en çok olabilirlik kestiricisini bulun. Sonra madde 2'deki sonsal dağılım altında $\phi$'nin yoğunluğunu bulun ve modunun $\phi$'nin en çok olabilirlik kestiricisinde olmadığını gösterin.
:::

::: exercise exr:mle-rao-cramer {level=4 source=rao1945}
C. R. Rao, @thm:mle-cramer-rao teoremindeki alt sınırı 1945'te Cauchy-Schwarz eşitsizliğiyle ispatladı ve Harald Cramér onu 1946 tarihli kitabında bağımsız olarak buldu [@rao1945; @cramer1946; @kannan2021]. Bu alıştırma $\theta \in \mathbb R^k$ parametresi için sürümü ispatlar.

1. $T$, gradyanı $u = \nabla g(\theta)$ olan $g(\theta)$ için yansız olsun ve $I_n$ tersinir olsun. $S_n$ skor vektörü olmak üzere her $c \in \mathbb R^k$ için $\operatorname{Cov}(T, c \cdot S_n) = c \cdot u$ olduğunu gösterin.
2. $(c \cdot u)^2 \le \operatorname{Var} T \; c^\top I_n c$ olduğunu ve $\operatorname{Var} T \ge u^\top I_n^{-1} u$ olduğunu çıkarın.
3. Her iki parametresi de bilinmeyen bir normal örneklem için $\mu$ ve $\sigma^2$ için alt sınırı bulun. $\bar X$ ve $S^2$'den hangisi alt sınırına ulaşır?
:::

## Konuşalım

- Bir varyansın en çok olabilirlik kestiricisi yanlıdır ve yansız $S^2$ en çok olabilirlik kestiricisi değildir. Hangisini bildirirdiniz ve yalnızca bir standart hata istediğinizde cevap değişir mi?
- Bir program bir modeli en çok olabilirlik yöntemiyle uyduruyor ve bir standart hatayla birlikte bir kestirim yazdırıyor. Çıktıya güvenmeden önce soracağınız soruların bir listesini yapın.
- @pit:mle-consistency-model, yanlış bir modelin de en iyi bir uyumu olduğunu söyler. Yanlış bir model içindeki en iyi uyumun ne zaman yararlı olduğunu, ne zaman yanıltıcı olduğunu tartışın.
