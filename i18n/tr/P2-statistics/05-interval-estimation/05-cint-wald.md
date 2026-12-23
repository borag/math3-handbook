---
title: Olabilirlikten büyük örneklem aralıkları
source: content/P2-statistics/05-interval-estimation/05-cint-wald.md
source_hash: "47872993"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kesin bir dağılıma sahip pivotlar nadirdir. Bölüm 4, her düzenli modelde yaklaşık bir pivot verir: [[maximum-likelihood-estimator|en çok olabilirlik kestiricisi]] $\hat\theta_n$ yaklaşık olarak normaldir ve varyansı $\frac{1}{n I(\theta)}$'dir (@thm:mle-asymptotic-normal). Bu kısım bu olguyu aralıklara dönüştürür ve parametre değişiminin aralıkları nasıl iyileştirebileceğini gösterir.

::: theorem thm:cint-wald-asymptotic (Wald aralığı) {lean="none: rests on thm:mle-asymptotic-normal"}
@thm:mle-asymptotic-normal içindeki koşulların geçerli olduğunu varsayın ve [[fisher-information|Fisher bilgisi]] $I$, $\Theta$ üzerinde sürekli ve pozitif olsun. O zaman her $\theta \in \Theta$ için,
$$ P_\theta\Bigl( \hat\theta_n - \frac{z_{\alpha/2}}{\sqrt{n I(\hat\theta_n)}} \le \theta \le \hat\theta_n + \frac{z_{\alpha/2}}{\sqrt{n I(\hat\theta_n)}} \Bigr) \to 1 - \alpha \quad (n \to \infty) . $$
Olasılıkta $\frac{J_n(\hat\theta_n)}{n} \to I(\theta)$ ise, $n I(\hat\theta_n)$ yerine gözlenen bilgi $J_n(\hat\theta_n)$ konduğunda da aynı sonuç geçerlidir.
:::

::: proof
@thm:mle-asymptotic-normal gereğince $\sqrt{n I(\theta)}(\hat\theta_n - \theta)$ dağılımda $\mathcal N(0, 1)$'e yakınsar. Kestirici tutarlıdır ve $I$ sürekli ve pozitiftir, bu yüzden olasılıkta $\sqrt{I(\hat\theta_n) / I(\theta)} \to 1$ olur. Slutsky teoremi (@thm:sdist-slutsky) gereğince $Z_n = \sqrt{n I(\hat\theta_n)} (\hat\theta_n - \theta)$ çarpımı dağılımda $\mathcal N(0, 1)$'e yakınsar. Teoremdeki olay $\{|Z_n| \le z_{\alpha/2}\}$'dir. Normal dağılım fonksiyonu süreklidir, bu yüzden bu olayın olasılığı @def:convergence-in-distribution gereğince $\Phi(z_{\alpha/2}) - \Phi(-z_{\alpha/2}) = 1 - \alpha$'ya yakınsar. $J_n$ ile ispat aynıdır.
:::

Bilgiden elde edilen bir standart hata ile kurulan $\hat\theta_n \pm z_{\alpha/2} \operatorname{se}$ aralığı, genel bir modelin Wald aralığıdır. Binom modelinde $I(p) = \frac{1}{p(1-p)}$ olur ve bu, @sec:cint-proportion içindeki aralıktır. Teorem düzeyi yalnızca limitte vaat eder ve o kısım, limitin ne kadar yavaş olabileceğini gösterdi.

::: example ex:cint-horse-kicks (At tekmeleri)
Bortkiewicz'in 200 kolordu-yılın ortalaması $\bar x = 0.61$ ölümdür (@ex:desc-horse-kicks). Poisson modelinde $\hat\lambda = \bar x$ ve $I(\lambda) = \frac1\lambda$ olur, dolayısıyla standart hata $\sqrt{\frac{0.61}{200}} = 0.0552$'dir. $\%95$'lik Wald aralığı, kolordu-yıl başına $0.61 \pm 0.108 = [0.502, 0.718]$ ölümdür.
:::

## Parametrenin fonksiyonları

$g'(\theta) \ne 0$ olan türevlenebilir bir $g$ için $g(\theta)$'yı kestirmek üzere [[delta-method|delta yöntemini]] (@prop:sdist-delta-method) kullanın. $g(\theta)$'nın en çok olabilirlik kestiricisi, değişmezlik gereğince $g(\hat\theta_n)$'dir ve standart hatası $\lvert g'(\hat\theta_n) \rvert \operatorname{se}$'dir. Şu aralığı ele alın:
$$ g(\hat\theta_n) \pm z_{\alpha/2} \lvert g'(\hat\theta_n) \rvert \operatorname{se} $$
@thm:cint-wald-asymptotic içindeki argüman gereğince bu aralığın asimptotik düzeyi $1 - \alpha$'dır.

::: example ex:cint-no-death (Ölüm olmayan bir yıl)
At tekmeleri için, ölümün olmadığı bir kolordu-yılın olasılığı $g(\lambda) = e^{-\lambda}$'dır. Kestirimi $e^{-0.61} = 0.543$ ve standart hatası $e^{-0.61} \cdot 0.0552 = 0.0300$'dür. $\%95$'lik aralık $[0.485, 0.602]$'dir. Gözlenen oran, 200 içinde 109, yani 0.545'tir ve modelin değerine yakındır.
:::

## Varyans dengeleyici dönüşümler

Wald aralığında standart hata kestirilir ve varyansın $\theta$ ile hızlı değiştiği yerde bu kestirim zayıftır. Parametreyi değiştirmek varyansı sabit yapabilir; böylece hiçbir şey kestirilmez.

::: proposition prop:cint-variance-stabilizing (Varyansı dengelemek)
Her $\theta$ için dağılımda $\sqrt n(\hat\theta_n - \theta) \to \mathcal N(0, v(\theta))$ olsun; $v$ sürekli ve pozitif olsun. $g$, $g'(\theta) = \frac{1}{\sqrt{v(\theta)}}$ koşulunu sağlasın. O zaman $\sqrt n\bigl(g(\hat\theta_n) - g(\theta)\bigr) \to \mathcal N(0, 1)$ olur ve şu küme, asimptotik düzeyi $1 - \alpha$ olan bir güven kümesidir:
$$ \Bigl\{ \theta : \lvert g(\hat\theta_n) - g(\theta) \rvert \le \frac{z_{\alpha/2}}{\sqrt n} \Bigr\} $$
:::

::: proof
Delta yöntemine göre limit dağılım $\mathcal N(0, g'(\theta)^2 v(\theta)) = \mathcal N(0, 1)$'dir. O zaman $\sqrt n\bigl(g(\hat\theta_n) - g(\theta)\bigr)$ değişkeni yaklaşık bir pivottur ve olayın olasılığı, @thm:cint-wald-asymptotic içindeki gibi $1 - \alpha$'ya yakınsar. $g$ kesin artan olduğundan, küme, uçları $g^{-1}\bigl(g(\hat\theta_n) \pm \frac{z_{\alpha/2}}{\sqrt n}\bigr)$ olan ve $g$'nin görüntü kümesine kırpılmış aralıktır.
:::

::: lean prop:cint-variance-stabilizing
:::

Bu özelliğe sahip bir $g$ dönüşümüne **varyans dengeleyici dönüşüm** (variance-stabilizing transformation) denir. İki durum klasiktir.

- Bir Poisson ortalaması için $v(\lambda) = \lambda$ ve $g(\lambda) = 2\sqrt\lambda$'dır. Aralık $\bigl(\sqrt{\bar X} \pm \frac{z_{\alpha/2}}{2\sqrt n}\bigr)^2$'dir. At tekmeleri için $(0.781 \pm 0.069)^2 = [0.507, 0.723]$ olur; bu aralık Wald aralığına göre biraz sağa kaymıştır.
- Bir oran için $v(p) = p(1 - p)$ ve $g(p) = \arcsin\sqrt p$'dir, çünkü $\frac{d}{dp} \arcsin\sqrt p = \frac{1}{2\sqrt{p(1-p)}}$; $\frac12$ sabit çarpanı yalnızca ölçeği değiştirir. $\arcsin\sqrt p$ için aralık $\arcsin\sqrt{\hat p} \pm \frac{z_{\alpha/2}}{2\sqrt n}$'dir. Minh'in tohumları için $p \in [0.162, 0.567]$ aralığını verir ve $[0, 1]$ aralığından hiç çıkmaz.

@fig:cint-stabilize, $n = 30$ için binom dağılımı üzerindeki etkiyi gösteriyor. $\hat p$'nin standart sapması 0 ile 0.091 arasında değişirken, $\arcsin\sqrt{\hat p}$'nin standart sapması çoğu $p$ için $\frac{1}{2\sqrt{30}} = 0.091$ civarında kalır.

::: figure fig:cint-stabilize {fig=p2-cint-stabilize width=1}
$n = 30$ için $\hat p$'nin (soluk) ve $\arcsin\sqrt{\hat p}$'nin (vurgu rengi) kesin standart sapmaları, $p$'ye karşı. İlki $\sqrt{p(1-p)/30}$'dur ve $p = \frac12$'de en büyüktür. İkincisi, uçlara yakın yerler dışında kesikli $\frac{1}{2\sqrt{30}} = 0.091$ çizgisine yakın kalır.
:::

::: check chk:cint-wald
1. 50 üstel bekleme süresinden oluşan bir örneklemin ortalaması 2.4 dakikadır. $I(\lambda) = \frac{1}{\lambda^2}$ olmak üzere, $\lambda$ hızı için $\%95$'lik Wald aralığını verin.
2. Üstel hız için varyans dengeleyici dönüşümü bulun.
3. Aynı verilerden $\lambda$ için $\%95$'lik bir aralık vermek üzere bu dönüşümü kullanın.
:::
