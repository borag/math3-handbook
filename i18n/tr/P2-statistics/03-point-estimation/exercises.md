---
title: Alıştırmalar
source: content/P2-statistics/03-point-estimation/exercises.md
source_hash: "bdc98bc0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pest-three-biases {level=1}
$X_1, \dots, X_n$, ortalaması $\mu$ ve varyansı $\sigma^2$ olan, $n \ge 2$ büyüklüğünde bir örneklem olsun. $\mu$ için $T_1 = X_1$, $T_2 = \frac{X_1 + X_2}{2}$ ve $T_3 = \frac{1}{n+1} \sum_{i=1}^n X_i$ kestiricilerini ele alın.

1. Her kestiricinin yanlılığını ve varyansını bulun.
2. Her kestiricinin ve $\bar X_n$'nin hata kareler ortalamasını bulun.
3. $n = 9$ ve $\sigma = 1$ için, hangi $\mu$ değerlerinde $T_3$'ün hata kareler ortalaması $\bar X_n$'ninkinden küçüktür?
:::

::: exercise exr:pest-mse-mean {level=1}
$X_1, \dots, X_n$, parametresi $p$ olan Bernoulli dağılımlı olsun.

1. $\bar X_n$'nin $p$ için bir kestirici olarak hata kareler ortalamasını bulun.
2. Bu değerin $p \in [0, 1]$ üzerindeki en büyük değerini bulun.
3. Hata kareler ortalamasının her $p$ için en çok $0.001$ olması için $n$ ne kadar büyük olmalıdır?
:::

::: exercise exr:pest-poisson-moments {level=1}
Kenji, penceresinin önünden geçen arabaları birer dakikalık 8 süre boyunca sayıyor: 2, 0, 3, 1, 1, 4, 2, 3.

1. Poisson modelini varsayın. Birinci momentten $\lambda$ için momentler yöntemi kestirimini bulun.
2. Poisson dağılımının varyansı da $\lambda$'dır. Varyansın $\hat\sigma_n^2$ kestirimini bulun. İkinci moment $\lambda$ için aynı kestirimi veriyor mu?
3. Madde 1'deki kestirimi $e^{-\lambda}$ içine koyarak hiç araba geçmeyen bir dakikanın olasılığını kestirin.
:::

::: exercise exr:pest-s2-normal-mse {level=2}
$X_1, \dots, X_{10}$, $\sigma^2 = 9$ olan normal bir örneklem ve $W = \sum_i (X_i - \bar X)^2$ olsun.

1. $\frac W9$, $\frac{W}{10}$ ve $\frac{W}{11}$'in $\sigma^2$ için kestirici olarak yanlılığını, varyansını ve hata kareler ortalamasını bulun.
2. $\frac{W}{11}$'in hata kareler ortalaması $S^2$'ninkinden yüzde kaç küçüktür?
3. Her $n \ge 2$ için $\frac{W}{n+1}$ ile $S_n^2$'nin hata kareler ortalamalarının oranının $\frac{n-1}{n+1}$ olduğunu gösterin.
:::

::: exercise exr:pest-uniform-multiple {level=2}
1. $(0, \theta)$ üzerindeki düzgün modelde, $cM_n$'nin hata kareler ortalamasını en küçük yapan $c$ sabitini bulun ve en küçük hatanın $\frac{\theta^2}{(n+1)^2}$ olduğunu gösterin. Bunu yansız katın hatası olan $\frac{\theta^2}{n(n+2)}$ ile karşılaştırın.
2. Seri numarası modelinde, @prop:pest-uniform-max ispatındaki $E_N M(M+1) = \frac{n(N+1)(N+2)}{n+2}$ eşitliğini kullanarak şunu gösterin:
$$ \operatorname{Var}_N M = \frac{n(N + 1)(N - n)}{(n + 1)^2 (n + 2)} , $$
buradan $(1 + \frac1n)M - 1$'in varyansını çıkarın.
:::

::: exercise exr:pest-factorization-four {level=2}
$X_1, \dots, X_n$ örneklemi için, @thm:pest-factorization teoremini kullanarak her modelde bir yeterli istatistik bulun.

1. $\mu$ bilinmeyen $\mathcal{N}(\mu, 1)$.
2. $\sigma^2$ bilinmeyen $\mathcal{N}(0, \sigma^2)$.
3. Şekli $\alpha$ bilinen ve hızı $\beta$ bilinmeyen gama dağılımı.
4. $\theta \in \mathbb{R}$ olmak üzere $(\theta, \theta + 1)$ üzerindeki düzgün dağılım. Burada $\theta$ tek bileşenli olduğu hâlde yeterli istatistiğin iki bileşeni vardır.
:::

::: exercise exr:pest-beta-family {level=2}
1. $(0, 1)$ üzerinde $\frac{x^{\alpha - 1}(1 - x)^{\beta - 1}}{B(\alpha, \beta)}$ yoğunluklu beta dağılımını (@def:beta-law) iki parametreli bir üstel aile olarak yazın. $h$, $T$, $\eta$ ve $B(\theta)$'yı belirtin.
2. $n$ büyüklüğündeki bir örneklem için yeterli bir istatistik bulun.
3. $\beta = 1$ sabit alınırsa, $\eta = \alpha$ doğal parametresi için $A(\eta)$'yı bulun ve @prop:pest-expfam-moments önermesini kullanarak $E \ln X$'i bulun.
:::

::: exercise exr:pest-s2-consistent {level=2}
$X_1, X_2, \dots$, $E X_1^4 < \infty$ olan, varyansı $\sigma^2$ ve dördüncü merkezî momenti $\mu_4$ olan bir örneklem olsun. Şu gösterilebilir:
$$ \operatorname{Var} S_n^2 = \frac1n \Big( \mu_4 - \frac{n - 3}{n - 1} \sigma^4 \Big) . $$

1. Bu formülü ve @prop:pest-mse-consistent önermesini kullanarak $S_n^2$'nin $\sigma^2$ için tutarlı olduğunu ispatlayın.
2. $\mu_4 = 3\sigma^4$ olan normal veri için formülü @prop:pest-s2-mse ile kontrol edin.
:::

::: exercise exr:pest-compute {level=2 compute=true}
`examples/P2/estimate` paketini, `Uniform(1)` örnekleyicisi, $n = 10$ ve $R = 100\,000$ tekrarla kullanarak $\theta = 1$ için dört kestiricinin yanlılığını, varyansını ve hata kareler ortalamasını kestirin: $2\bar X_n$, $M_n$, $\frac{n+1}{n} M_n$ ve $\frac{n+2}{n+1} M_n$. Sonuncuyu ve $2\bar X_n$'yi `Estimator` tipinde küçük fonksiyonlar olarak yazın.

1. Her kestirimi @prop:pest-uniform-max ve @exr:pest-uniform-multiple ile bulunan kesin değerle karşılaştırın. Farklar 3 standart hata içinde mi?
2. $n = 100$ ile tekrarlayın. Hata kareler ortalamaları $n$ ile nasıl ölçeklenir?
3. Aynı programı `Uniform(1)` yerine `Normal(0, 1)` örnekleyicisiyle, $\mu = 0$ için $\bar X_n$ ve `Median` kestiricileriyle, $n = 11$ için çalıştırın. Varyansların oranını $\frac2\pi$ limiti ve @pit:pest-efficiency-asymptotic içindeki kesin değerle karşılaştırın.
:::

::: exercise exr:pest-rb-convex {level=3}
$L$, $\mathbb{R}$ üzerinde dışbükey bir fonksiyon olsun ve $R_\delta(\theta) = E_\theta L\big(\delta - g(\theta)\big)$ riskini tanımlayın. $T$ yeterli ve $\delta^* = E(\delta \mid T)$ olsun.

1. Jensen eşitsizliğinin koşullu biçimini, $L(E(Y \mid T)) \le E(L(Y) \mid T)$, kullanarak her $\theta$ için $R_{\delta^*}(\theta) \le R_\delta(\theta)$ olduğunu ispatlayın.
2. @thm:pest-rao-blackwell içindeki madde 2'yi, bir eşitsizlik olarak, madde 1'den türetin.
3. Dışbükey olmayan ve sonucun bozulduğu bir kayıp fonksiyonu örneği verin. (Bernoulli modelinde $L(u) = 1\{|u| > c\}$ deneyin.)
:::

::: exercise exr:pest-order-sufficient {level=3}
$X_1, \dots, X_n$, sayılabilir bir küme üzerinde her biri aynı $f(x; \theta)$ kütle fonksiyonuna sahip bağımsız değişkenler olsun ve $X_{(1)} \le \dots \le X_{(n)}$ sıralanmış örneklem, yani @def:desc-order-statistics tanımındaki [[sample-order-statistic|sıra istatistikleri]] olsun.

1. @thm:pest-factorization teoremini kullanarak, model ne olursa olsun, sıralanmış örneklemin $\theta$ için yeterli olduğunu gösterin.
2. $n$ değer birbirinden farklı olduğunda, sıralanmış örneklem verilmişken $(X_1, \dots, X_n)$'nin koşullu dağılımını doğrudan hesaplayın. Bazı değerler tekrar ederse ne değişir?
:::

::: exercise exr:pest-mvu-poisson-one {level=3}
$X_1, \dots, X_n$, $n \ge 2$ olan bir Poisson örneklemi ve $T = \sum_i X_i$ olsun. $g(\lambda) = P_\lambda(X_1 = 1) = \lambda e^{-\lambda}$ değerini kestirmek istiyoruz.

1. $\delta = 1\{X_1 = 1\}$ ile başlayın ve $E(\delta \mid T) = \frac Tn \big( 1 - \frac1n \big)^{T - 1}$ olduğunu gösterin.
2. Bunun $\lambda e^{-\lambda}$ için en küçük varyanslı yansız kestirici olduğunu ispatlayın.
3. Yansızlığı, $T$'nin olasılık üreten fonksiyonuyla doğrudan kontrol edin.
:::

::: exercise exr:pest-gamma-consistency {level=3}
1. @ex:pest-gamma-moments içindeki momentler yöntemi kestiricileri $\hat\alpha$ ve $\hat\beta$'nın güçlü tutarlı olduğunu ispatlayın. Gama dağılımının hangi momentlerini kullandığınızı belirtin.
2. Üstel modelde ($\alpha = 1$ bilinen), momentler yöntemi $\hat\lambda = \frac{1}{\bar X_n}$ verir. $\sum_i X_i$'nin gama dağılımını (@thm:gamma-mean-variance ve yoğunluğu) kullanarak, $n \ge 2$ için $E_\lambda \hat\lambda = \frac{n}{n - 1} \lambda$ olduğunu gösterin.
3. $\frac{n - 1}{\sum_i X_i}$'nin $\lambda$ için en küçük varyanslı yansız kestirici olduğunu ve tutarlı olduğunu gösterin.
:::

::: exercise exr:pest-pearson-crabs {level=4 source=pearson1894}
1894'te Karl Pearson, yengeç ölçümlerine iki normal dağılımın karışımını beş momenti eşleyerek uydurdu ve problemi 9. dereceden bir denkleme indirdi. İşte daha küçük bir sürüm. @ex:pest-mixture-labels örneğindeki gibi, bir gözlemin yoğunluğu $\lambda \varphi(x - \mu) + (1 - \lambda) \varphi(x - \nu)$ olsun; varyanslar bilinen ve 1'e eşittir ve $\mu < \nu$'dür.

1. $X = Y + Z$ yazın. Burada $Y$, $\lambda$ olasılıkla $\mu$ değerini, $1 - \lambda$ olasılıkla $\nu$ değerini alır ve $Z \sim \mathcal{N}(0, 1)$, $Y$'den bağımsızdır. $X$'in $m$ ortalamasını, $v$ varyansını ve $k_3$ üçüncü merkezî momentini $\lambda$, $\mu$ ve $d = \nu - \mu$ cinsinden bulun.
2. $v - 1 = \lambda(1 - \lambda) d^2$ ve $k_3 = \lambda(1 - \lambda)(2\lambda - 1) d^3$ olduğunu gösterin. $v > 1$ ve $k_3 \ne 0$ iken $\lambda$, $d$ ve $\mu$ için çözün. Kaç çözüm vardır?
3. Örneklem $\hat v \le 1$ verdiğinde ne ters gider? Bunu @pit:pest-moments-outside ile ilişkilendirin.
4. Varyanslar bilinmiyorsa Pearson'un beş momente ve 9. dereceden denkleme ihtiyacı vardı. Bu denklemin birden fazla kabul edilebilir kökü olabilir [@amendola2016]. Altıncı momentin iki kök arasında neden seçim yapabildiğini ve bu seçimin neden kendisinin de rastgele olduğunu açıklayın.
:::

::: exercise exr:pest-tanks {level=4 source=ruggles1947}
İkinci Dünya Savaşı'nda Londra'daki Amerikan Büyükelçiliği'nde çalışan analistler, ele geçirilen malzemelerin seri numaralarından Almanya'nın lastik, tank ve öbür teçhizat üretimini kestirdi [@ruggles1947]. Savaştan sonra bu kestirimler Alman kayıtlarıyla karşılaştırıldı ve geleneksel istihbaratın kestirimlerinden daha yakın çıktı [@simon2023].

1. Bir aya ait ele geçirilen 4 tankın seri numaralarının, $1, \dots, N$ arasından, 31, 116, 68 ve 140 olduğunu varsayın. @prop:pest-uniform-max içindeki iki yansız kestirimi ve bunların kestirilen standart hatalarını hesaplayın.
2. Seri numarası modelinde $M$ maksimumunun $N$ için yeterli olduğunu gösterin.
3. $M$'nin tam olduğunu ispatlayın.
4. $(1 + \frac1n)M - 1$'in $N$ için en küçük varyanslı yansız kestirici olduğu sonucuna varın. Birkaç fabrika ayrı aralıklar kullanırsa model nasıl değişir?
:::

## Konuşalım

- Yanlılığı 0 ve varyansı büyük bir kestirici kullanabilirsiniz ya da yanlılığı küçük ve varyansı küçük bir kestirici. Bir balıkçılık kotası için bir balık stokunun büyüklüğünü kestirmek istiyorsanız hangisini seçersiniz? Cevap, her iki yöndeki bir hatanın bedelini kimin ödediğine bağlı mıdır?
- Yeterlilik, yazı tura atışlarının sırasının $p$ hakkında bilgi taşımadığını söyler. Bir grupta, sonuçların sırasının önemli olduğu bir durumu ve bunun model hakkında ne söylediğini tartışın.
