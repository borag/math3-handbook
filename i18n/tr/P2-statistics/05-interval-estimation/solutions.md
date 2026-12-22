---
title: Çözümler
source: content/P2-statistics/05-interval-estimation/solutions.md
source_hash: "779bf1ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cint-meaning
1. On olay bağımsızdır, bu yüzden olasılık $0.9^{10} \approx 0.349$ olur.
2. $\alpha^{1/5} = 0.01^{0.2} = 0.398$, bu yüzden aralık $[4.7, \frac{4.7}{0.398}] = [4.7, 11.81]$ olur. Daha yüksek düzey daha uzun bir aralık verir.
3. Güven katsayısı $\inf_\theta \gamma(\theta) = 0.93$ olur. Aralık $\%95$'lik bir aralık değildir, çünkü $\theta \ge 1$ için kapsaması 0.95'in altındadır.
:::

::: answer chk:cint-pivots
1. $t_{15, 0.025} = 2.131$ ve $\frac{s}{\sqrt n} = 0.6$, bu yüzden aralık $20.3 \pm 1.279 = [19.02, 21.58]$ olur.
2. $\frac{\bar X_n - \mu}{S_n} = \frac{1}{\sqrt n} \cdot \frac{\bar X_n - \mu}{S_n / \sqrt n}$ ifadesi, $T \sim t(n-1)$ olmak üzere $\frac{T}{\sqrt n}$ dağılımına sahiptir. Bu dağılım $\mu$'ye ya da $\sigma$'ya bağlı değildir. $\bar X_n - \mu$'nün dağılımı ise $\mathcal N(0, \frac{\sigma^2}{n})$'dir ve $\sigma$'ya bağlıdır.
3. $s^2 = 1.513$, bu yüzden sınır $\frac{9 \cdot 1.513}{4.168} = 3.267$ olur.
:::

::: answer chk:cint-two-samples
1. $s_p^2 = \frac{4 \cdot 4 + 6 \cdot 6}{10} = 5.2$ ve serbestlik derecesi $5 + 7 - 2 = 10$'dur.
2. $w_1 = 0.8$ ve $w_2 = 0.857$, bu yüzden $\nu = \frac{1.657^2}{0.8^2/4 + 0.857^2/6} = 9.72$ olur.
3. Eşleştirilmiş aralık, farkların varyansını kullanır: $\sigma_1^2 + \sigma_2^2 - 2\sigma_{12}$. Bir çiftin iki değerinin kovaryansı pozitifse bu varyans $\sigma_1^2 + \sigma_2^2$'den çok daha küçüktür ve kazanç, serbestlik derecesindeki kayıptan büyüktür.
:::

::: answer chk:cint-proportion
1. $\hat p = 0.3$ ve $\sqrt{\hat p(1 - \hat p)/50} = 0.0648$. Wald aralığı $0.3 \pm 0.127 = [0.173, 0.427]$ olur. Wilson için $c = 0.314$ ve $h = 0.123$, bu yüzden aralık $[0.191, 0.438]$ olur.
2. $c = \frac{n}{n + z^2} \hat p + \frac{z^2}{n + z^2} \cdot \frac12$ ifadesi, $\hat p$ ile $\frac12$'nin pozitif ağırlıklı bir ortalamasıdır, bu yüzden ikisinin arasında kalır.
3. Üst sınır, $P_p(X \le 0) = (1 - p)^n = \frac\alpha2$ denkleminin çözümüdür. $n = 20$ için $p = 1 - 0.025^{1/20} = 0.1684$ olur.
:::

::: answer chk:cint-wald
1. $\hat\lambda = \frac{1}{2.4} = 0.4167$ ve standart hata $\frac{\hat\lambda}{\sqrt{50}} = 0.0589$'dur. Aralık $0.4167 \pm 0.1155 = [0.301, 0.532]$ olur.
2. $g'(\lambda) = \sqrt{I(\lambda)} = \frac1\lambda$ ifadesi $g(\lambda) = \ln\lambda$ verir ve dağılımda $\sqrt n (\ln\hat\lambda - \ln\lambda) \to \mathcal N(0, 1)$ olur.
3. $\ln\hat\lambda \pm \frac{1.96}{\sqrt{50}} = -0.876 \pm 0.277$ olur ve üstel dönüşüm $[0.316, 0.550]$ verir. Aralık $\hat\lambda$ etrafında simetrik değildir.
:::

::: answer chk:cint-likelihood
1. $\ell(p) = 7 \ln p + 13 \ln(1 - p)$ ve $\hat p = 0.35$ iken aralık, $2\bigl(\ell(0.35) - \ell(p)\bigr) \le 3.841$ koşulunu sağlayan $p$ değerlerinin kümesidir.
2. Log-olabilirlik, $\mu = \frac1\lambda$ değişkeninin fonksiyonu olarak $-n\ln\mu - \frac{s}{\mu}$ olur. Bu, $\mu$'de $\ell$'nin $\lambda = \frac1\mu$'de aldığı değerle aynı değeri alır. En büyük değer aynıdır, bu yüzden tanımdaki iki küme $x \mapsto \frac1x$ altında birbirine karşılık gelir.
3. Toplam sayı $t$ pozitifse $\lambda \to 0$ iken $\ell(\lambda) = t \ln\lambda - n\lambda \to -\infty$ olur, bu yüzden eşitsizlik 0 yakınında sağlanmaz.
:::

::: answer chk:cint-prediction
1. Güven aralığı $50 \pm 2.064 \cdot 0.8 = [48.35, 51.65]$ olur. Öngörü aralığı $50 \pm 2.064 \cdot 4\sqrt{1.04} = 50 \pm 8.42 = [41.58, 58.42]$ olur ve genişliği güven aralığınınkinin yaklaşık beş katıdır.
2. $n \ge \frac{1.96^2}{4 \cdot 0.01^2} = 9604$.
3. $n$ yalnızca $\frac{\sigma}{E}$'ye bağlıdır, bu yüzden değişmez.
:::

::: answer chk:cint-simultaneous
1. $0.95^{12} \approx 0.540$.
2. Her aralık için düzey $1 - \frac{0.05}{12} = 0.9958$ gerekir. İki yönlü bir normal aralık bu durumda $z_{0.05/24} = 2.865$ kullanır.
3. $\varepsilon = \sqrt{\frac{\ln(2/0.1)}{800}} = 0.0612$, bu yüzden $2\varepsilon = 0.122$.
:::

## Alıştırmalar

::: solution exr:cint-t-data
B markası için $\bar y = 17.58$, $s_2 = 1.324$ ve standart hata 0.419'dur. $t_{9, 0.025} = 2.262$ ile aralık $[16.63, 18.53]$ olur. A markası için $s_1 = 1.986$, standart hata 0.702 ve $t_{7, 0.025} = 2.365$'tir, bu yüzden aralık $[18.16, 21.49]$ olur. İki aralık 18.16 ile 18.53 arasında çakışır. Ama @thm:cint-two-sample-t içindeki birleştirilmiş aralık $\mu_1 - \mu_2$ için $[0.59, 3.90]$'dır ve 0'ı dışarıda bırakır. İki aralığın çakışması ortalamaların eşit olabileceğini göstermez, çünkü bir farkın standart hatası, iki standart hatanın toplamından küçüktür.
:::

::: solution exr:cint-variance
$7 s_1^2 = 27.615$, bu yüzden $\sigma^2$ için aralık $[\frac{27.615}{14.067}, \frac{27.615}{2.167}] = [1.963, 12.74]$ ve $\sigma$ için aralık $[1.401, 3.570]$ olur.
:::

::: solution exr:cint-wilson-eight
$\hat p = 0.4$ ve standart hata 0.1095'tir, bu yüzden Wald aralığı $0.4 \pm 0.215 = [0.185, 0.615]$ olur. Wilson için $c = \frac{0.4 + 0.096}{1.192} = 0.416$ ve $h = 0.197$, bu yüzden aralık $[0.219, 0.613]$ olur. Wilson merkezi 0.4'ten $\frac12$'ye doğru kaymıştır ve aralık daha kısadır.
:::

::: solution exr:cint-sleep-99
Standart hata $\frac{1.230}{\sqrt{10}} = 0.389$'dur. $\%99$'luk aralık $1.58 \pm 3.250 \cdot 0.389 = [0.316, 2.844]$ olur. Alt sınır $1.58 - 2.821 \cdot 0.389 = 0.483$'tür. İkisi de 0'ı dışarıda bırakır, bu yüzden sonuç $\%99$ düzeyinde de geçerli kalır.
:::

::: solution exr:cint-pooled
1. $s_p^2 = \frac{11 \cdot 0.64 + 14 \cdot 0.81}{25} = 0.735$ ve standart hata $\sqrt{0.735 (\frac1{12} + \frac1{15})} = 0.332$'dir. $t_{25, 0.025} = 2.060$ ile aralık $0.6 \pm 0.684 = [-0.084, 1.284]$ olur.
2. $w_1 = 0.0533$ ve $w_2 = 0.054$, bu yüzden standart hata 0.328 ve $\nu = 24.7$ olur. $t_{24.7, 0.025} \approx 2.061$ ile aralık $[-0.075, 1.275]$ olur. İki aralık neredeyse aynıdır, çünkü varyanslar ve örneklem büyüklükleri birbirine yakındır. İkisi de 0'ı içerir.
:::

::: solution exr:cint-welch-df
$a = w_1$ ve $b = w_2$ yazalım, böylece $\nu = \frac{(a + b)^2}{a^2/(m-1) + b^2/(n-1)}$ olur. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ (a + b)^2 \le \Bigl(\frac{a^2}{m-1} + \frac{b^2}{n-1}\Bigr)\bigl((m - 1) + (n - 1)\bigr), $$
bu yüzden $\nu \le m + n - 2$ olur ve eşitlik $\frac{a}{m-1} = \frac{b}{n-1}$ iken sağlanır. $k = \min(m, n) - 1$ ile payda en çok $\frac{a^2 + b^2}{k} \le \frac{(a+b)^2}{k}$ olur, bu yüzden $\nu \ge k$.
:::

::: solution exr:cint-plan
1. $n \ge \frac{1.96^2}{4 \cdot 0.02^2} = 2401$. $\%99$ için $n \ge \frac{2.576^2}{4 \cdot 0.02^2} = 4147.4$ olur, yani 4148.
2. $n \ge \bigl(\frac{1.96 \cdot 15}{2}\bigr)^2 = 216.1$, yani 217 torba.
:::

::: solution exr:cint-zero
$\hat p = 0$, bu yüzden Wald aralığı tek noktalı $\{0\}$ kümesidir. Wilson aralığı $[0, 0.278]$ ve Clopper-Pearson aralığı $[0, 1 - 0.025^{1/10}] = [0, 0.3085]$ olur. Wilson ya da Clopper-Pearson aralığını bildirin. Wald aralığı, on parçanın veremeyeceği bir kesinlik iddia eder.
:::

::: solution exr:cint-exponential-mean
Hız aralığı $[\frac{\chi^2_{10, 0.975}}{13}, \frac{\chi^2_{10, 0.025}}{13}]$ olur ve $x \mapsto \frac1x$ azalandır. Bu yüzden $\frac1\lambda$ için aralık $[\frac{13}{20.483}, \frac{13}{3.247}] = [0.635, 4.004]$ dakikadır. Alt sınır $\frac{13}{18.307} = 0.710$ dakikadır.
:::

::: solution exr:cint-coverage-curves
1. Eğriler @fig:cint-coverage içindekilerdir. $p \in [0.01, 0.99]$ üzerinde ortalama kapsama Wald için 0.889, Wilson için 0.953 ve Clopper-Pearson için 0.973'tür.
2. $n = 100$ için ızgara üzerindeki Wald kapsamasının en küçük değeri 0.633, $n = 1000$ için 0.914'tür ve ikisi de uçlara yakındır. Wald eğrisi her sabit $p$ için 0.95'e yaklaşır, ama $p$'ye göre düzgün biçimde yaklaşmaz.
3. Agresti ve Coull için bir `Method`, $\tilde p = \frac{k+2}{n+4}$ değerini hesaplar ve $\tilde p \pm z\sqrt{\tilde p(1 - \tilde p)/(n+4)}$ döndürür. $n = 30$ için ortalama kapsaması 0.959, en küçük kapsaması 0.934'tür. Wilson için bu değerler 0.953 ve 0.899'dur. Bu aralık Wilson aralığından biraz daha tutucudur.
:::

::: solution exr:cint-one-sided-exact
1. $F_p(x) = P_p(X \le x)$, $x < n$ için $p$'ye göre azalır. Bu yüzden $p > p_U^1(x)$ ancak ve ancak $F_p(x) < \alpha$ iken geçerlidir. $x^*$, $F_p(x) < \alpha$ olan en büyük $x$ olsun. O zaman $P_p(p > p_U^1(X)) = P_p(X \le x^*) = F_p(x^*) < \alpha$ olur. Böyle bir $x$ yoksa olasılık 0'dır.
2. $P_p(X \le 0) = (1 - p)^n = \alpha$ denkleminden $p_U^1(0) = 1 - \alpha^{1/n}$ çıkar. $\alpha^{1/n} = e^{(\ln\alpha)/n} \approx 1 + \frac{\ln\alpha}{n}$ olduğundan $p_U^1(0) \approx \frac{-\ln 0.05}{n} = \frac{2.996}{n}$ olur. $n = 10$ için kesin sınır 0.259, $n = 100$ için 0.0295'tir.
:::

::: solution exr:cint-arcsine
1. $\sqrt n(\hat p - p) \to \mathcal N(0, p(1-p))$ sonucuna $g(p) = \arcsin\sqrt p$ ile delta yöntemini (@prop:sdist-delta-method) uygulayın. O zaman $g'(p) = \frac{1}{2\sqrt{p(1-p)}}$ ve $g'(p)^2 p(1 - p) = \frac14$ olur.
2. $\arcsin\sqrt{0.4} = 0.6847$ ve yarı genişlik $\frac{1.96}{2\sqrt{20}} = 0.219$'dur. $[0.466, 0.904]$ aralığı $u \mapsto \sin^2 u$ altında geri taşınınca $[0.202, 0.617]$ olur. Bu, Wilson aralığı $[0.219, 0.613]$'e yakındır.
:::

::: solution exr:cint-wald-low
$X = 0$ ise $\hat p = 0$ olur ve Wald aralığı $\{0\}$'dır; bu aralık her $p > 0$ değerini ıskalar. Bu yüzden $p$'deki kapsama en çok $1 - (1 - p)^n$ olur. $0 < p < 1 - 0.05^{1/n}$ için $(1 - p)^n > 0.05$ olur ve kapsama 0.95'in altındadır.
:::

::: solution exr:cint-predict-exponential
1. $2\lambda X_{n+1} \sim \chi^2(2)$ ve $2\lambda n\bar X_n \sim \chi^2(2n)$ olur ve bunlar bağımsızdır. Bu yüzden $\frac{X_{n+1}}{\bar X_n} = \frac{2\lambda X_{n+1}/2}{2\lambda n\bar X_n/(2n)}$ ifadesi $F(2, 2n)$ dağılımına sahiptir ve bu dağılım $\lambda$'ya bağlı değildir.
2. @thm:cint-pivot-interval gereğince $[\bar X_n F_{2, 2n, 1-\alpha/2}, \bar X_n F_{2, 2n, \alpha/2}]$ aralığı $X_{n+1}$'i $1 - \alpha$ olasılıkla içerir.
3. $[1.3 \cdot 0.0254, 1.3 \cdot 5.456] = [0.033, 7.09]$ dakika. Aralık, üstel dağılım gibi $\bar x$ etrafında hiç simetrik değildir.
:::

::: hint exr:cint-neyman
Örneklemin iki fonksiyonunu arayın: bir alt sınır ve bir üst sınır. “Alt sınır $\le \theta \le$ üst sınır” olayının olasılığının her $\theta$ değeri için aynı sayıya eşit olduğu koşulu arayın. Sonra örneklem bilindiğinde bu olasılığın neye işaret ettiğini sorun.
:::

::: hint exr:cint-brown
$p = 0.2$ için $n = 10$ ile $n = 100$ arasındaki en düşük kapsama $n = 15$'te 0.815'tir ve kapsama $n = 30$'da 0.946, $n = 40$'ta ise 0.905'tir. $n$ büyüdükçe aralığı $p$'yi kapsayan $k$ değerlerinin kümesi birer birer değişir ve bu kümenin uç değerlerindeki binom kütlesi artıp azalır.
:::

::: hint exr:cint-wilson-1927
Wilson, $|\hat p - p| \le z\sqrt{p(1-p)/n}$ olayını yazar, karesini alır ve @prop:cint-wilson-solves ispatındaki gibi $p$ cinsinden ikinci dereceden denklemi çözer. $c$ merkezini Laplace kuralı $\frac{x+1}{n+2}$ ile karşılaştırın.
:::
