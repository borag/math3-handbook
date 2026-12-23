---
title: En çok olabilirlik kestiricileri
source: content/P2-statistics/04-maximum-likelihood/02-mle-estimators.md
source_hash: "5caebe9b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Olabilirlik fonksiyonu, parametrenin değerlerini verileri ne kadar iyi açıkladıklarına göre sıralar. Bu sıralamadaki en iyi değer doğal kestirimdir. R. A. Fisher bu yöntemi 1922'de ortaya koydu [@fisher1922; @aldrich1997] ve yöntem bugün istatistiğin büyük bölümünde varsayılan kestirim yöntemidir.

## Tanım

::: definition def:mle-mle (En çok olabilirlik kestiricisi)
$L_n$, parametre uzayı $\Theta$ olan bir modelin olabilirlik fonksiyonu olsun. Şu koşulu sağlayan bir $\hat\theta \in \Theta$ değerine bir **en çok olabilirlik kestirimi** denir:
$$ L_n(\hat\theta) = \sup_{\theta \in \Theta} L_n(\theta) . $$
Böyle bir değer her olası örneklem için varsa ve sabit bir $\hat\theta = t(x)$ kuralıyla seçiliyorsa, $\hat\theta_n = t(X)$ [[estimator|kestiricisine]] $\theta$'nın bir **en çok olabilirlik kestiricisi** (maximum likelihood estimator) ya da kısaca MLE denir.
:::

::: lean def:mle-mle
:::

Tanım global bir maksimum ister. Maksimumun var olduğunu ya da tek olduğunu söylemez. İkisi de bozulabilir ve @pit:mle-may-not-exist bunun nasıl olduğunu gösterir. $\Theta$ açık bir küme olduğunda, $\ell_n$ türevlenebilir olduğunda ve $\hat\theta$ bir iç maksimum olduğunda, $\ell_n$'nin gradyanı $\hat\theta$'da sıfır olur. Bu, $\nabla \ell_n(\theta) = 0$ olabilirlik denklemlerini verir. Bu denklemlerin bir çözümü bir [[critical-point|kritik nokta]]dır. Yalnızca global bir maksimumsa MLE'dir ve bunu ayrıca kontrol ederiz.

::: example ex:mle-bernoulli
$x_1, \dots, x_n$, $s = \sum x_i$ başarılı ve $0 < s < n$ olan Bernoulli gözlemleri olsun. O zaman $(0, 1)$ üzerinde $\ell_n(p) = s \ln p + (n - s)\ln(1 - p)$ olur ve
$$ \ell_n'(p) = \frac{s}{p} - \frac{n - s}{1 - p} , \qquad \ell_n''(p) = -\frac{s}{p^2} - \frac{n - s}{(1-p)^2} < 0 . $$
Türev $\hat p = \frac sn$ noktasında sıfır olur. İkinci türev her yerde negatiftir, bu yüzden $\ell_n$ kesin içbükeydir ve $\hat p$ onun tek maksimumudur. $s = 0$ olduğunda $L_n(p) = (1-p)^n$ en büyük değerini $p = 0$'da, $s = n$ olduğunda $p = 1$'de alır. Her durumda $\hat p = \bar x$. Tohumlar için $\hat p = \frac{7}{20} = 0.35$.
:::

Aynı adımlar Poisson ve üstel modellerde de MLE'yi verir. Poisson sayımları için $\ell_n(\lambda) = \sum x_i \ln \lambda - n\lambda + c$ olur; burada $c$, $\lambda$'dan bağımsızdır ve $\hat\lambda = \bar x$ olur. @ex:mle-exponential-likelihood içindeki çağrı süreleri için $\ell_5(\lambda) = 5 \ln \lambda - 6.5 \lambda$ ifadesinin türevi $\frac{5}{\lambda} - 6.5$ olur, dolayısıyla $\hat\lambda = \frac{5}{6.5} \approx 0.77$ olur, yani dakikada yaklaşık 0.77 çağrı. Genel olarak bir üstel hızın MLE'si $\frac{1}{\bar t}$'dir.

## İki parametre

::: example ex:mle-normal
Sara, tek bir dükkândan on torba pirinci kilogram cinsinden tartıyor: 12.1, 9.8, 11.4, 10.6, 13.0, 8.9, 11.9, 10.2, 12.6 ve 10.5. Bunları, her iki parametresi de bilinmeyen $\mathcal N(\mu, \sigma^2)$ dağılımından (@def:normal-law) bir örneklem olarak modelleyin. $W = \sum_i (x_i - \bar x)^2$ ve $\sum_i (x_i - \mu)^2 = W + n(\bar x - \mu)^2$ özdeşliğiyle,
$$ \ell_n(\mu, \sigma) = -n \ln \sigma - \frac{W + n(\bar x - \mu)^2}{2\sigma^2} - \frac n2 \ln(2\pi) . $$
Sabit her $\sigma$ için $n(\bar x - \mu)^2$ terimi en küçük değerini $\mu = \bar x$'de alır, yani $\hat\mu = \bar x$. O zaman $-n\ln\sigma - \frac{W}{2\sigma^2}$ ifadesinin türevi $-\frac n\sigma + \frac{W}{\sigma^3}$ olur; bu türev $\sigma^2 < \frac Wn$ için pozitif, sonrasında negatiftir. Böylece
$$ \hat\mu = \bar x , \qquad \hat\sigma^2 = \frac Wn = \frac1n \sum_{i=1}^n (x_i - \bar x)^2 . $$
Sara'nın verileri için $\bar x = 11.1$, $W = 15.54$, $\hat\sigma^2 = 1.554$ ve $\hat\sigma \approx 1.247$.
:::

@fig:mle-normal-surface içindeki resim, log-olabilirliği eş yükselti eğrileriyle gösterir. Varyansın MLE'si, örneklem varyansı $S^2 = \frac{W}{n-1}$ değil, Bölüm 3'teki yanlı kestirici $\hat\sigma_n^2$'dir. MLE'nin yansız olma zorunluluğu yoktur. Maksimumdaki [[hessian-matrix|Hesse matrisi]], $(\mu, \sigma)$ koordinatlarında köşegen elemanları $-\frac{n}{\hat\sigma^2}$ ve $-\frac{2n}{\hat\sigma^2}$ olan köşegen matristir (@exr:mle-normal-hessian). Bu yüzden ikinci türev testi kesin bir yerel maksimumu doğrular (@thm:second-derivative-test-rn).

::: figure fig:mle-normal-surface {fig=p2-mle-normal-surface width=1}
Sara'nın on ağırlığı için normal log-olabilirlik $\ell(\mu, \sigma)$ fonksiyonunun, maksimumun $0.5$, $2$ ve $4.5$ altındaki eş yükselti eğrileri. Maksimum $(\bar x, \hat\sigma) = (11.1, 1.247)$ noktasındadır. Eğriler yukarıda aşağıdan daha geniştir, çünkü büyük bir $\sigma$ verileri küçük bir $\sigma$'dan daha iyi açıklar.
:::

## Sınırdaki bir maksimum

::: example ex:mle-uniform
Tom, $(0, \theta)$ üzerindeki düzgün dağılımdan (@def:uniform-law) beş sayı çekiyor: 2.1, 4.7, 0.8, 3.9 ve 3.2. Yoğunluk $(0, \theta)$ üzerinde $\frac1\theta$'dır, dolayısıyla
$$ L_5(\theta) = \prod_{i=1}^5 \frac{1}{\theta} \, 1\{x_i < \theta\} = \theta^{-5} \, 1\{\theta > \max_i x_i\} . $$
Olabilirlik $\theta \le 4.7$ için 0'dır, çünkü o zaman 4.7 değeri imkânsızdır; $\theta > 4.7$ için ise azalır. Supremumu, $\theta = 4.7$ noktasındaki limittir. Yoğunluğu $[0, \theta]$ kapalı aralığı üzerinde alırsak supremuma ulaşılır ve $\hat\theta = \max_i x_i = 4.7$ olur.
:::

@fig:mle-uniform içindeki resim, türev hesabının burada neden işe yaramadığını gösterir. $L_5$'in türevi hiçbir yerde 0 değildir ve maksimum, $L_5$'in sıçradığı noktadadır. MLE olan $\max_i X_i$ aşağı yönde yanlıdır, çünkü hiçbir zaman $\theta$'yı aşamaz. Bölüm 3 onu $\frac{n+1}{n} \max_i X_i$ olarak düzeltti (@prop:pest-uniform-max).

::: figure fig:mle-uniform {fig=p2-mle-uniform width=1}
$(0, \theta)$ üzerindeki düzgün dağılımdan beş çekiliş için $\theta$'nın olabilirliği, $10^3$ ile çarpılmış. Olabilirlik, en büyük gözlem olan 4.7'nin solunda 0'dır, orada sıçrar ve sonra düşer. Maksimum, türevin 0 olmadığı sıçrama noktasındadır.
:::

## Parametrenin fonksiyonları

Çoğu zaman parametrenin bir fonksiyonunu isteriz: örneğin bir Poisson modelinde hiç olay olmama olasılığı $e^{-\lambda}$ ya da varyans yerine standart sapma $\sigma$. MLE bunları ek bir bedel ödemeden halleder. Birebir olmayan bir $g$ dönüşümü için, bir $\gamma$ değerinin türetilmiş olabilirliğini $L^*(\gamma) = \sup\{ L_n(\theta) : g(\theta) = \gamma \}$ olarak tanımlayın ve $L^*$'ı maksimum yapan değere $\gamma = g(\theta)$ için bir MLE deyin.

::: proposition prop:mle-invariance (Değişmezlik)
$\hat\theta$, $\theta$ için bir MLE ise, $\Theta$ üzerindeki her $g$ fonksiyonu için $g(\hat\theta)$, $g(\theta)$ için bir MLE'dir.
:::

::: proof
$\hat\gamma = g(\hat\theta)$ olsun. Herhangi bir $\gamma$ değeri için, $g(\theta) = \gamma$ olan her $\theta$ için $L_n(\theta) \le L_n(\hat\theta)$ olur, dolayısıyla $L^*(\gamma) \le L_n(\hat\theta)$. Ayrıca $\hat\theta$, $g(\theta) = \hat\gamma$ olan $\theta$ değerlerinden biridir, dolayısıyla $L^*(\hat\gamma) \ge L_n(\hat\theta)$. Böylece her $\gamma$ için $L^*(\hat\gamma) = L_n(\hat\theta) \ge L^*(\gamma)$ olur.
:::

::: lean prop:mle-invariance
:::

Dolayısıyla @ex:mle-normal içindeki $\sigma$'nın MLE'si $\sqrt{\hat\sigma^2} \approx 1.247$'dir. @ex:mle-exponential-likelihood içinde bir dakikada hiç çağrı olmama olasılığının MLE'si ise $e^{-\hat\lambda} = e^{-0.77} \approx 0.46$'dır. Yansız kestiricilerin böyle bir kuralı yoktur; Bölüm 3 bunu $S$ ve $\sigma$ için gösterdi (@pit:pest-bias-not-invariant).

## Üstel aileler

Bir [[exponential-family|üstel aile]]de olabilirlik denklemi basit bir biçim alır.

::: proposition prop:mle-expfam (Üstel ailede MLE)
$f(x; \eta) = h(x) \exp(\eta \, T(x) - A(\eta))$, doğal biçimde tek parametreli bir aile olsun (@def:pest-exponential-family) ve doğal parametre uzayı açık bir $N$ aralığı olsun. Bir $x_1, \dots, x_n$ örneklemi için log-olabilirlik $\ell_n$, $N$ üzerinde içbükeydir. Bir $\hat\eta \in N$ noktası ancak ve ancak şu eşitlik sağlanıyorsa bir MLE'dir:
$$ A'(\hat\eta) = \frac1n \sum_{i=1}^n T(x_i) , $$
yani $\hat\eta$ altında $T$'nin ortalaması $T$'nin örneklem ortalamasına eşitse.
:::

::: proof
Bir sabit farkıyla $\ell_n(\eta) = \eta \sum_i T(x_i) - n A(\eta)$ olur. @prop:pest-expfam-moments ile $A''(\eta) = \operatorname{Var}_\eta T \ge 0$, dolayısıyla $\ell_n'' = -nA'' \le 0$ ve $\ell_n$ içbükeydir. Açık bir aralıkta türevlenebilir içbükey bir fonksiyon, maksimum değerini $\hat\eta$'da ancak ve ancak türevi orada 0 ise alır ve $\ell_n'(\eta) = \sum_i T(x_i) - nA'(\eta)$. Yine @prop:pest-expfam-moments ile $A'(\eta) = E_\eta T$.
:::

::: lean prop:mle-expfam
:::

$E_{\hat\eta} T = \bar T$ denklemi, $T$ istatistiği için [[method-of-moments|momentler yöntemi]]nin denklemidir. Yani bir üstel ailede MLE ile $T$'ye dayanan moment kestiricisi aynıdır. Poisson dağılımı için $T(x) = x$ ve denklem $\lambda = \bar x$ olur. Denklemin çözümü olmayabilir; bunu sıradaki Dikkat kutusu gösterir.

::: pitfall pit:mle-may-not-exist (Maksimum var olmayabilir)
Bernoulli modelini $\mathbb R$ içindeki $\eta = \ln \frac{p}{1-p}$ doğal parametresiyle yazın. $n$ denemenin hepsi başarısız olursa $L_n = (1 + e^\eta)^{-n}$, $\eta \to -\infty$ iken artar ve $\mathbb R$ içinde maksimumu yoktur. $A'(\eta) = \frac{e^\eta}{1 + e^\eta} > 0$ olduğu için $A'(\eta) = 0$ denkleminin çözümü yoktur. Küçük örneklemlerde ve nadir olaylarda bu sık olur. Daha kötü bir durum, varyansları bilinmeyen iki normal dağılımın karışımıdır: bileşenlerden birini $x_1$ noktasında merkezleyin ve standart sapmasını 0'a götürün. Olabilirlik $\infty$'a gider, dolayısıyla MLE yoktur. Bir maksimum bildiren bir programa güvenmeden önce maksimumun var olduğunu kontrol edin.
:::

::: check chk:mle-estimators
1. Kenji'nin 2, 0, 3, 1 sayımları için $\lambda$'nın MLE'sini ve araba geçmeyen bir dakikanın olasılığı $e^{-\lambda}$'nın MLE'sini bulun.
2. Ortalaması 0 olarak bilinen bir normal örneklem için $\sigma^2$'nin MLE'sini bulun.
3. Tom'un beş sayısının $(\theta, 2\theta)$ üzerinde düzgün dağıldığı söyleniyor. Olabilirliği yazın ve MLE'yi bulun.
:::
