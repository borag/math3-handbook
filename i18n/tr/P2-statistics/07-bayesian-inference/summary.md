---
title: Özet
source: content/P2-statistics/07-bayesian-inference/summary.md
source_hash: "4b13da71"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $\pi(\theta)$ önseli ve bir $f(x \mid \theta)$ modeli ortak bir dağılım verir. Sonsal dağılım, $\theta$'nın veri verildiğinde koşullu dağılımıdır: $\pi(\theta \mid x) \propto \pi(\theta)L(\theta)$ (@def:conj-prior, @def:conj-posterior). Önsel olasılığı 0 olan bir değer 0'da kalır (@pit:conj-zero-prior).
- Beta önsel ve binom verisi bir beta sonsal verir: $\operatorname{Beta}(a + k, b + n - k)$. Sonsal ortalama, önsel ortalamanın ve $\frac kn$'nin ağırlıklı ortalamasıdır ve verinin ağırlığı 1'e yakınsar (@thm:conj-beta-binomial, @prop:conj-posterior-mean-weights).
- Gözlemleri tek tek işleyerek güncellemek, bütün veriyle güncellemekle aynı sonsal dağılımı verir (@prop:conj-sequential). Düzgün önselle bir sonraki denemenin başarılı olma olasılığı $\frac{k+1}{n+2}$'dir (@prop:conj-rule-of-succession).
- Gama önselleri Poisson ve üstel verisi için, normal önseller ise varyansı bilinen normal verisi için eşleniktir. Normal durumda kesinlikler toplanır. Her üstel ailenin bir eşlenik ailesi vardır (@prop:conj-gamma-poisson, @thm:conj-normal-normal, @thm:conj-expfam-conjugate).
- Bir inanılır aralık, $\theta$'yı belirtilen bir sonsal olasılıkla içerir. HPD aralığı en kısa olandır ve @alg:conj-hpd onu kantillerden bulur. İnanılır aralık bir güven aralığı değildir (@def:conj-credible, @def:conj-hpd, @pit:conj-credible-confidence).
- Sonsal ortalama kare kayıp için, sonsal ortanca ise mutlak kayıp için Bayes riskini en küçük yapar. Bayes kestiricileri yanlıdır ve yanlılığı varyansla takas eder (@thm:conj-posterior-mean-optimal, @prop:conj-posterior-median).
- Öngörü dağılımı, modelin sonsal üzerinden ortalamasıdır. Yerine koyma dağılımından daha geniştir. Binom verisi için bu dağılım beta-binom dağılımıdır (@def:conj-predictive, @prop:conj-beta-binomial-predictive).
- Uygun olmayan bir önsel uygun bir sonsal verebilir, ama bunun kontrol edilmesi gerekir. $\sqrt{I(\theta)}$ biçimindeki Jeffreys önseli parametre seçimine bağlı değildir (@def:conj-improper, @pit:conj-improper-posterior, @prop:conj-jeffreys-invariant).
- İki parametresi de bilinmeyen normal verisi için normal-gama önseli eşleniktir ve $\mu$'nün marjinal sonsalı bir $t$ dağılımıdır. $\frac{1}{\sigma^2}$ önseli $t$ aralığını yeniden üretir (@thm:conj-normal-gamma, @cor:conj-flat-t).
- Sonsal dağılım gerçek değerde yoğunlaşır ve normale yaklaşır. Bayes faktörleri modelleri karşılaştırır ve büyük örneklemlerde p-değerleriyle çelişebilir (@prop:conj-concentration, @def:conj-bayes-factor, @ex:conj-lindley).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\pi(\theta)$ | parametrenin önsel yoğunluğu; $\pi(\theta \mid x)$ sonsal yoğunluktur | @sec:conj-posterior |
| $m(x)$ | verinin marjinal yoğunluğu, olabilirlik fonksiyonunun önsel ortalaması | @sec:conj-posterior |
| $\operatorname{NG}(\mu_0, \kappa_0, a_0, b_0)$ | bir normal ortalamanın ve kesinliğin normal-gama dağılımı | @sec:conj-normal-gamma |
| $L(\theta, a)$ | parametre $\theta$ iken $a$ kestiriminin kaybı | @sec:conj-decision |
| $r(\pi, \delta)$ | $\delta$ kestiricisinin $\pi$ önseli altındaki Bayes riski | @sec:conj-decision |
| $\operatorname{BetaBin}(m, a, b)$ | $m$ denemeli ve $a$, $b$ parametreli beta-binom dağılımı | @sec:conj-predictive |
| $\pi_J$ | Fisher bilgisinin karekökü ile orantılı Jeffreys önseli | @sec:conj-priors |
| $B_{01}$ | $M_0$ modelinin $M_1$ modeline karşı Bayes faktörü | @sec:conj-large-samples |
