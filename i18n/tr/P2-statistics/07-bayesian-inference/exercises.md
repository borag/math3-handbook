---
title: "Alıştırmalar"
source: content/P2-statistics/07-bayesian-inference/exercises.md
source_hash: "04e75a0f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:conj-beta-data {level=1}
Canan yeni bir ilacı kullanan 25 hastayı izliyor ve bunlardan 7'si baş ağrısı bildiriyor. $p$ oranı için önseli $\operatorname{Beta}(1, 4)$'tür. Sonsalı, sonsalın ortalamasını ve modunu bulun, sonra bunları en çok olabilirlik kestirimiyle karşılaştırın.
:::

::: exercise exr:conj-weights {level=1}
$\operatorname{Beta}(6, 4)$ önseli, 40 denemede 30 başarıyla karşılaşıyor. Sonsal ortalamayı, önsel ortalamanın ve $\frac kn$ değerinin ağırlıklı ortalaması olarak yazın. Verinin ağırlığını 0.95 yapan deneme sayısı kaçtır?
:::

::: exercise exr:conj-gamma-rate {level=1}
Tom beş saat içinde gelen e-postaları sayıyor: 3, 5, 2, 4 ve 6. Sayıları saatte $\lambda$ hızlı Poisson olarak modelliyor ve önsel olarak $\operatorname{Gamma}(4, 1)$ alıyor. Sonsalı, sonsalın ortalamasını ve standart sapmasını bulun.
:::

::: exercise exr:conj-bus-more {level=1}
@ex:conj-bus örneğindeki Canan 5 aralığı daha ölçüyor ve toplam 30 dakika buluyor. Onun $\operatorname{Gamma}(12, 105)$ sonsalını güncelleyin ve $\lambda$ için yeni sonsal ortalamayı ve standart sapmayı verin. Sonucun, $\operatorname{Gamma}(2, 20)$ önselinden 15 aralığın tamamıyla yapılan tek bir güncellemeyle aynı olduğunu kontrol edin.
:::

::: exercise exr:conj-normal-posterior {level=2}
Sara bir örneği, standart sapması 2 mg olan normal hatalı bir teraziyle tartıyor. Gerçek ağırlık için önseli $\operatorname{N}(20, 1)$ mg'dır. Dört okumanın ortalaması 22.5 mg'dır.

1. Sonsalı ve $\%95$'lik bir inanılır aralığı bulun.
2. Okumalar ne olursa olsun, sonsal standart sapmayı en çok 0.2 mg yapan okuma sayısı kaçtır?
:::

::: exercise exr:conj-equal-tailed {level=2}
1. $p \sim \operatorname{Beta}(a, b)$ olsun. $\frac{b\,p}{a(1 - p)}$ değişkeninin dağılımının $F(2a, 2b)$ olduğunu gösterin. ($p = \frac{U}{U + V}$ yazın; burada $U \sim \operatorname{Gamma}(a, 1)$ ve $V \sim \operatorname{Gamma}(b, 1)$ bağımsızdır.)
2. Kenji düzgün önselle 10 denemede 4 başarı görüyor. 1. maddeyi ve $F_{10, 14, 0.025} = 3.147$ ile $F_{14, 10, 0.025} = 3.550$ noktalarını kullanarak $\%95$'lik eşit kuyruklu aralığı bulun.
:::

::: exercise exr:conj-predictive-prob {level=2}
@pit:conj-succession-zero uyarısında 30 hastada yan etki görülmedi ve sonsal $\operatorname{Beta}(1, 31)$'dir. Sonraki 10 hastada da yan etki görülmeme öngörü olasılığını bulun. Bunu $\hat p = 0$ değerinden gelen yerine koyma cevabıyla karşılaştırın.
:::

::: exercise exr:conj-odds {level=2}
$p$'nin sonsalı $b > 1$ olmak üzere $\operatorname{Beta}(a, b)$'dir.

1. $E\big(\frac{p}{1-p} \bigm| x\big) = \frac{a}{b - 1}$ olduğunu gösterin.
2. Minh'in $\operatorname{Beta}(16, 8)$ sonsalı için, bahis oranının bu sonsal ortalamasını, sonsal ortalamanın bahis oranı olan $\frac{E(p \mid x)}{1 - E(p \mid x)}$ ile karşılaştırın.
3. @ex:conj-odds örneğindeki aralıktan yola çıkarak $\ln\frac{p}{1-p}$ log bahis oranı için $\%95$'lik eşit kuyruklu aralığı verin.
:::

::: exercise exr:conj-median {level=2}
@prop:conj-posterior-median önermesini ispatlayın. ($a < c$ için $|\theta - c| - |\theta - a|$ ifadesini $\theta \le a$, $a < \theta < c$ ve $\theta \ge c$ olan üç parçada $c - a$ ile karşılaştırın.)
:::

::: exercise exr:conj-jeffreys-poisson {level=2}
Poisson modeli için $I(\lambda) = \frac1\lambda$'dır. Jeffreys önselini ve toplamı $s$ olan $x_1, \dots, x_n$ sayılarından sonraki sonsalı bulun. Sonsalın, @pit:conj-improper-posterior uyarısındaki sonsaldan farklı olarak her $s$ için uygun olduğunu gösterin.
:::

::: exercise exr:conj-bus-predictive {level=2}
Bekleme süreleri $\operatorname{Exp}(\lambda)$ olsun ve $\lambda$'nın sonsalı, @ex:conj-bus örneğindeki gibi $\operatorname{Gamma}(a, b)$ olsun.

1. Sonraki bekleme süresinin öngörü yoğunluğunun $t > 0$ için $\frac{a b^a}{(b + t)^{a+1}}$ olduğunu gösterin.
2. Ortalamasının $a > 1$ için $\frac{b}{a - 1}$ olduğunu gösterin.
3. Canan'ın $\operatorname{Gamma}(12, 105)$ sonsalı için bu ortalamayı $\frac{1}{E(\lambda \mid x)}$ ile ve 8.5 dakikalık örneklem ortalama aralığıyla karşılaştırın.
:::

::: exercise exr:conj-expfam {level=3}
1. @thm:conj-expfam-conjugate teoremini ispatlayın.
2. $\eta = \ln\frac{p}{1-p}$ ve $A(\eta) = \ln(1 + e^\eta)$ olan Bernoulli modeli için, $\pi(\eta \mid \nu, n_0)$ önselinde değişkeni $\eta$'dan $p$'ye değiştirin ve $p \sim \operatorname{Beta}(\nu, n_0 - \nu)$ olduğunu gösterin. Hangi $(\nu, n_0)$ için uygundur?
:::

::: exercise exr:conj-normal-gamma-proof {level=3}
@thm:conj-normal-gamma teoreminin 1. maddesini ispatlayın. ($\kappa_0(\mu - \mu_0)^2 + n(\mu - \bar x)^2 = \kappa_n(\mu - \mu_n)^2 + \frac{\kappa_0 n}{\kappa_n}(\bar x - \mu_0)^2$ eşitliğini kullanın.)
:::

::: exercise exr:conj-concentration {level=3}
@prop:conj-concentration önermesinin Poisson($\lambda_0$) verisi ve $\operatorname{Gamma}(a, b)$ önseli için benzerini ifade edin ve ispatlayın.
:::

::: exercise exr:conj-flat-logit {level=3}
1. $p \sim \operatorname{Unif}(0, 1)$ olsun. $\eta = \ln\frac{p}{1-p}$ değişkeninin $\mathbb{R}$ üzerinde $\frac{e^\eta}{(1 + e^\eta)^2}$ yoğunluğuna sahip olduğunu gösterin. Bu önsel düz müdür?
2. $p \sim \operatorname{Beta}(\frac12, \frac12)$ olsun. $\eta$'nın yoğunluğunu bulun ve @prop:conj-jeffreys-invariant önermesini $I(\eta) = \frac{e^\eta}{(1 + e^\eta)^2}$ ile kontrol edin.
:::

::: exercise exr:conj-unbiased-bayes {level=3}
$E\theta^2 < \infty$ olmak üzere $\delta(X) = E(\theta \mid X)$ olsun ve $\delta$'nın yansız olduğunu varsayın: $E(\delta(X) \mid \theta) = \theta$. $E(\delta(X)\theta)$ değerini, $X$ üzerine ve $\theta$ üzerine koşullayan kule kuralıyla iki yoldan hesaplayın ve Bayes riski $E(\delta(X) - \theta)^2$ değerinin 0 olduğunu gösterin.
:::

::: exercise exr:conj-bayes-essay {level=4 source=bayes1763}
Bayes'in denemesinde düz bir masaya $W$ topu atılıyor ve bir kenar boyunca konumu $p$, $[0, 1]$ üzerinde düzgündür. Sonra ikinci bir top $n$ kez atılıyor ve her atış birbirinden bağımsız olarak $p$ olasılıkla $W$'nin soluna düşüyor.

1. $K$ soldaki atışların sayısı olsun. $k = 0, \dots, n$ için $P(K = k) = \frac{1}{n+1}$ olduğunu gösterin.
2. $K = k$ verildiğinde $p$ konumunun dağılımının $\operatorname{Beta}(k + 1, n - k + 1)$ olduğunu gösterin.
3. Bayes ters yönde düşündü: herhangi bir atıştan önce her $k$ eşit olasılıklıysa, doğru önsel düzgün olandır. Her $n$ ve $k$ için $P(K = k) = \frac{1}{n+1}$ olan bir önselin bütün momentlerinin düzgün dağılımın momentlerine eşit olduğunu gösterin ve bu önselin düzgün olduğu sonucuna varın.
:::

::: exercise exr:conj-jeffreys-essay {level=4 source=jeffreys1946}
Jeffreys'in makalesi kuralı, $\pi(\theta) \propto \sqrt{\det I(\theta)}$ ile birkaç parametreye genişletir.

1. İki parametresi de bilinmeyen $\operatorname{N}(\mu, \sigma^2)$ için $\det I(\mu, \sigma) = \frac{2}{\sigma^4}$ olduğunu gösterin; böylece kural $\pi(\mu, \sigma) \propto \frac{1}{\sigma^2}$ verir.
2. Bu önselin, $q = \sum_i(x_i - \bar x)^2$ olmak üzere $\frac{\mu - \bar x}{\sqrt{q}/n} \sim t(n)$ verdiğini gösterin. Aralığı, $\frac1\sigma$ önselinin @cor:conj-flat-t sonucunda verdiği $t$ aralığıyla karşılaştırın.
:::

::: exercise exr:conj-lindley {level=4 source=lindley1957}
@ex:conj-lindley örneğindeki düzende, sabit bir $z$ için $k = \frac n2 + \frac z2 \sqrt n$ olsun.

1. $\binom nk 2^{-n}$ binom olasılığının normal yaklaşımını kullanarak $B_{01} \approx \sqrt{\frac{2n}{\pi}} e^{-z^2/2}$ olduğunu gösterin.
2. $z = 1.96$ için $B_{01} \approx 1$ olduğu $n$ değerini bulun. Sabit bir p-değerinin daha büyük bir örneklemde daha az kanıt anlamına geldiği savını açıklayın.
:::

::: exercise exr:conj-compute-hpd {level=3 compute=true}
(Hesaplama)

1. $\pi$ sürekli bir yoğunluk olsun ve $C = \{\theta : \pi(\theta) \ge c\}$ kümesinin olasılığı $1 - \alpha$ olsun. $P(\theta \in D) \ge 1 - \alpha$ olan her $D$ kümesinin uzunluğunun en az $C$'ninki kadar olduğunu gösterin. ($\pi$'yi $C \setminus D$ üzerinde ve $D \setminus C$ üzerinde karşılaştırın.)
2. @alg:conj-hpd algoritmasını programlayın. $\operatorname{Beta}(3, 11)$ ve $\operatorname{Gamma}(124, 202)$ için $\%90$'lık ve $\%95$'lik HPD aralıklarını bulun ve bunları eşit kuyruklu aralıklarla karşılaştırın. İki uçtaki yoğunlukların eşit olduğunu kontrol edin.
:::

## Konuşalım

- Farklı önsellere sahip iki doktor aynı denemeyi görüyor. Sonsalları ne zaman uyuşmalı ve uyuşmadıklarında ne bildirmeliler?
- Uyku verisi için bir inanılır aralık ile bir güven aralığı aynı sayıları veriyor. Bir makalenin hangi yorumu kullandığı önemli midir?
- Bir düzenleyici kurum, bilgi veren bir önselle çözümlenen bir ilaç denemesini kabul etmeli midir?
