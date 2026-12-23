---
title: "AIC ve BIC"
source: content/C5-data-analysis/06-model-selection/04-msel-criteria.md
source_hash: "c9f97eba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cp, doğrusal bir düzleştirici ve karesel kayıp gerektirir. En çok olabilirlikle uydurulan bir model için eğitim hatasının yerini log-olabilirlik, izin yerini parametrelerin sayısı alır. İki ceza, amaçları farklı iki ölçüt verir.

## İki ölçüt

$p$ serbest parametreli bir modelin $n$ gözlem üzerindeki en çok olabilirlik kestirimi $\hat\theta$ olsun ve $\ell(\hat\theta)$, bu noktadaki log-olabilirlik olsun.

::: definition def:msel-aic (AIC)
Modelin **Akaike bilgi ölçütü** (Akaike information criterion) şudur:
$$ \operatorname{AIC} = -2\ell(\hat\theta) + 2p . $$
:::

::: lean def:msel-aic
:::

::: definition def:msel-bic (BIC)
Modelin **Bayes bilgi ölçütü** (Bayesian information criterion) şudur:
$$ \operatorname{BIC} = -2\ell(\hat\theta) + p \log n . $$
:::

::: lean def:msel-bic
:::

Birkaç model arasından her ölçüt, değeri en küçük olan modeli seçer. $n \ge 8$ için $\log n > 2$'dir; bu yüzden BIC her parametreyi AIC'den daha ağır cezalandırır ve daha küçük modeller seçer.

$q$ katsayılı ve varyansı bilinmeyen normal doğrusal model için $p = q + 1$'dir ve maksimumda
$$ -2\ell(\hat\theta) = n \log \frac{2\pi \operatorname{RSS}}{n} + n . $$ {#eq:msel-gauss-loglik}
$\sigma^2$ bilinseydi $-2\ell$, $\operatorname{RSS}/\sigma^2$ artı bir sabit, AIC ise $C_p$'nin $n/\sigma^2$ katı artı bir sabit olurdu. Demek ki AIC ve Cp, iki ortamda aynı düzeltmedir.

## AIC neyi kestirir

$Y_1, \dots, Y_n$ verisi bağımsız ve yoğunluğu $g$ olsun, model de $f_\theta$ ailesi olsun. İyi bir model, @def:mle-kl içindeki $D(g \,\|\, f_{\hat\theta})$ Kullback-Leibler ıraksamasını küçük yapar. Modele bağlı olmayan bir terim farkıyla $2n D(g \,\|\, f_{\hat\theta})$ şuna eşittir:
$$ T(\hat\theta) = -2 n \, E_{Z}\big[\log f_{\hat\theta}(Z)\big] , $$
burada $Z$, $g$'den gelen ve veriden bağımsız olan yeni bir çekiliştir. $-2\ell(\hat\theta)$ değeri $T(\hat\theta)$'yı, $\hat\theta$'yı seçmiş olan aynı veriyle kestirir; bu yüzden, eğitim hatasında olduğu gibi, fazla küçüktür.

::: theorem thm:msel-aic (AIC beklenen ıraksamayı kestirir) {lean="none: Mathlib has no asymptotic normality of maximum likelihood estimators and no convergence in law of the likelihood ratio, which the expansion of AIC needs"}
$p$ boyutlu bir parametre kümesinin bir $\theta_0$ iç noktası için $g = f_{\theta_0}$ olsun ve @thm:mle-asymptotic-normal teoreminin @sec:mle-asymptotic kısmındaki çok parametreli biçiminin koşulları sağlansın. Ayrıca $2\ell(\hat\theta) - 2\ell(\theta_0)$ ile $T(\hat\theta) - T(\theta_0)$'ın beklenen değerlerinin sonlu olduğunu ve bu beklenen değerlerin limit dağılımlarının beklenen değerlerine yakınsadığını varsayın. O zaman
$$ E\,T(\hat\theta) - E\big[-2\ell(\hat\theta)\big] \to 2p \qquad (n \to \infty) . $$
:::

Bir taslak veriyoruz; ayrıntıları @exr:msel-aic ister. $I$, bir gözlemin Fisher bilgisi olsun (@def:mle-fisher-information). $\ell$'nin $\hat\theta$ çevresindeki Taylor açılımı $-2\ell(\theta_0) \approx -2\ell(\hat\theta) + n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$ verir. $T$'nin, en küçük olduğu $\theta_0$ çevresindeki Taylor açılımı $T(\hat\theta) \approx T(\theta_0) + n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$ verir. @thm:mle-asymptotic-normal teoreminin çok parametreli biçimi gereğince kuadratik form, beklenen değeri $p$ olan $\chi^2_p$'ye dağılımda yakınsar; dolayısıyla iki farkın da limit dağılımı budur. Ayrıca $E[-2\ell(\theta_0)] = T(\theta_0)$'dır. Beklenen değerler üzerine varsayım gereğince her fark $p$ katkı yapar ve ikisi birlikte $2p$ verir.

Dağılımda yakınsama beklenen değerleri denetlemez, bu yüzden varsayım gereklidir. Bernoulli verisi için $\hat\theta = 0$'ın olasılığı $(1 - \theta_0)^n > 0$'dır ve o zaman $T(\hat\theta)$ ile beklenen değeri sonsuzdur.

## BIC neye yaklaşır

Bayesçi bir bakışta her $M$ modelinin parametreleri üzerinde bir $\pi$ önseli vardır ve $m(y) = \int L(\theta)\pi(\theta)\,d\theta$ marjinal olabilirliği, modelin veriyi ne kadar iyi öngördüğünü ölçer. İntegralin $\hat\theta$ çevresindeki Laplace yaklaşımı şunu verir:
$$ -2 \log m(y) = -2\ell(\hat\theta) + p \log n + O(1) . $$
Demek ki BIC, sınırlı bir terim farkıyla, log marjinal olabilirliğin eksi iki katıdır ve eşit önsel ağırlıklarla, BIC'si en küçük olan modelin sonsal olasılığı yaklaşık olarak en büyüktür.

::: theorem thm:msel-bic-consistent (BIC gerçek modeli bulur) {lean="none: Mathlib has no asymptotics of the likelihood ratio of nested models, the Wilks theorem on which the limits for BIC and AIC rest"}
$M_1 \subset M_2 \subset \cdots \subset M_K$, parametre sayıları $p_1 < \cdots < p_K$ olan iç içe modeller olsun ve her biri @thm:mle-asymptotic-normal teoreminin çok parametreli biçiminin koşullarını sağlasın. Veri, $M_{d}$ içinde olan ama $M_{d-1}$ içinde olmayan bir dağılımdan bağımsız çekilişler olsun. O zaman $n \to \infty$ iken BIC'nin $M_d$'yi seçme olasılığı 1'e yakınsar. $d < K$ ise AIC'nin $M_d$'den büyük bir model seçme olasılığı pozitif bir limite yakınsar.
:::

BIC ile ilgili yarıyı Hastie, Tibshirani ve Friedman ifade eder [@hastie2009]. Daha küçük bir model için $-2\ell$, $n$'nin bir katı kadar büyür ve iki ceza da bunu dengelemeye yetmeyecek kadar küçüktür. Daha büyük bir model için $-2\ell$, limit dağılımı $\chi^2$ olan ve olasılıkta sınırlı kalan bir terim kadar düşer; BIC'nin ek cezası ise $\log n$ gibi büyür. AIC'nin ek cezası sabit kalır. Bir ek parametre için AIC büyük modeli $\chi^2_1 > 2$ olduğunda yeğler; bunun olasılığı 0.157'dir.

AIC ve BIC farklı soruları yanıtlar. BIC listedeki gerçek modeli arar. AIC en iyi öngören modeli arar ve biraz fazla büyük bir model çoğu zaman iyi öngörür.

## Otomobiller üzerinde iki ölçüt

392 otomobilin hepsine $d = 1, \dots, 10$ dereceli polinomları $p = d + 2$ parametreyle uydururuz: $d + 1$ katsayı ve varyans.

::: algorithm alg:msel-criteria (Polinom uyumlarının AIC'si ve BIC'si)
Girdi: $(x_i, y_i)$, $i = 1, \dots, n$ verisi ve en büyük $D$ derecesi.
1. $d = 1, \dots, D$ için:
2. | $d$ dereceli polinomu en küçük karelerle uydurun ve RSS'sini hesaplayın
3. | $m \leftarrow n \log(2\pi \operatorname{RSS}/n) + n$ ve $p \leftarrow d + 2$
4. | $\operatorname{AIC}_d \leftarrow m + 2p$ ve $\operatorname{BIC}_d \leftarrow m + p \log n$
5. $\operatorname{AIC}_d$'si en küçük olan ve $\operatorname{BIC}_d$'si en küçük olan dereceleri döndürün
:::

`examples/C5/selection/selection.go` içindeki `Criteria` fonksiyonu 3. ve 4. satırları yapar. @fig:msel-criteria sonucu gösterir.

::: figure fig:msel-criteria {fig=c5-msel-criteria width=0.85}
392 otomobilin hepsine 1 ile 10 arası dereceli polinom uyumlarının AIC'si ve BIC'si. İkisi de 1. dereceden 2. dereceye dik biçimde düşer. BIC 2. derecede en küçüktür ve sonra yükselir. AIC'nin düz bir vadisi vardır ve 7. derecede en küçüktür.
:::

RSS, 1. derecedeki 9385.9'dan 2. derecedeki 7442.0'a, sonra yavaşça 7. derecedeki 7086.6'ya düşer. BIC 2. derecede en küçüktür ve 2290.2'dir. AIC 7. derecede en küçüktür ve 2. derecedeki 2274.4'e karşı 2265.2'dir. Demek ki RSS'nin 2. dereceden 7. dereceye $\%4.8$ düşmesi, AIC için beş parametre daha eklemeye değer, BIC için değmez. @sec:msel-opening kısmındaki test kümesi de 2. dereceyi seçti, ama o, 50 otomobile yapılan uyumları ölçtü; orada büyük bir modelin varyansının bedeli çok daha yüksektir.

::: check chk:msel-criteria
1. $n = 100$ satır üzerinde iç içe iki normal doğrusal model bir katsayı farklıdır. AIC'nin büyük olanı yeğlemesi için $-2\ell$ ne kadar düşmelidir? BIC için ne kadar düşmelidir?
2. @eq:msel-gauss-loglik neden ölçütlerin RSS'ye yalnızca $\log \operatorname{RSS}$ üzerinden bağlı olmasını sağlar?
3. Otomobiller üzerindeki bir modelin AIC'si, $\log \text{mpg}$ için bir modelin AIC'siyle karşılaştırılabilir mi?
:::
