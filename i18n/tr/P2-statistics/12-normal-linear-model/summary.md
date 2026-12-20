---
title: Özet
source: content/P2-statistics/12-normal-linear-model/summary.md
source_hash: "565ee7f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Normal doğrusal model $\mathbf{Y} \sim \mathcal{N}_n(X\boldsymbol{\beta}, \sigma^2 I_n)$ modelidir. Bu modelin en çok olabilirlik kestirimleri, en küçük kareler çözümü olan $\hat{\boldsymbol{\beta}}$ ve $\hat{\sigma}^2 = \frac{\operatorname{RSS}}{n}$ değerleridir. $\hat{\sigma}^2$ aşağı yönde yanlıdır (@def:nlm-normal-linear-model, @prop:nlm-mle, @pit:nlm-mle-variance).
- $X^{\mathsf T}\mathbf{c} = \mathbf{a}$ olduğunda $\mathbf{c}^{\mathsf T}\mathbf{Y}$ doğrusal kestiricisi $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ için yansızdır. $\mathbf{a}$, $X$'in satır uzayında olduğunda doğrusal fonksiyon tahmin edilebilirdir (@def:nlm-linear-unbiased, @eq:nlm-unbiased, @prop:nlm-estimable).
- Gauss-Markov: hataların korelasyonsuz ve varyanslarının eşit olduğu durumda $\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$, doğrusal yansız kestiriciler arasında en küçük varyansa sahiptir ve $\operatorname{Cov}\tilde{\boldsymbol{\beta}} - \operatorname{Cov}\hat{\boldsymbol{\beta}}$ pozitif yarı tanımlıdır. Bu sonuç, yanlı ya da doğrusal olmayan kestiriciler hakkında bir şey söylemez (@thm:nlm-gauss-markov, @pit:nlm-best-in-class).
- $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2V$ olduğunda genelleştirilmiş en küçük kareler kestiricisi olan $(X^{\mathsf T}V^{-1}X)^{-1}X^{\mathsf T}V^{-1}\mathbf{Y}$ en iyisidir. Bu, $V^{-1/2}$ ile beyazlatılmış veriye uygulanan en küçük kareler yöntemidir. $V$ köşegen olduğunda ağırlıklı en küçük kareler olur (@def:nlm-gls, @thm:nlm-aitken, @alg:nlm-gls).
- Standart normal $\mathbf{Z}$ ve simetrik $A$ için $\mathbf{Z}^{\mathsf T}A\mathbf{Z}$, ancak ve ancak $A^2 = A$ ise ki-kare dağılımına sahiptir ve serbestlik derecesi $\operatorname{rank}A$ olur. Bu türden iki form, $AB = 0$ olduğunda bağımsızdır (@thm:nlm-idempotent-chi-squared, @prop:nlm-craig).
- Cochran: $A_i$ simetrik olmak üzere $I_n = \sum_i A_i$ ve $\sum_i\operatorname{rank}A_i = n$ ise $\mathbf{Z}^{\mathsf T}A_i\mathbf{Z}$ formları bağımsız ki-kare rastgele değişkenleridir (@thm:nlm-cochran, @eq:nlm-three-pieces).
- Sıfır hipotezinden uzakta formlar merkezî değildir. $\chi^2(r, \lambda)$ için beklenen değer $r + \lambda$'dır. Bir testin gücü $\lambda$ ile artar (@def:nlm-noncentral-chi-squared, @prop:nlm-noncentral-mean).
- $H_0 : C\boldsymbol{\beta} = \mathbf{0}$ için $F$ istatistiği $\frac{(\operatorname{RSS}_0 - \operatorname{RSS})/q}{\operatorname{RSS}/(n - p)}$ ifadesidir. Dağılımı $F(q, n - p, \lambda)$'dır, olabilirlik oranı testidir ve $t$ testi ile tek yönlü varyans analizi onun özel durumlarıdır (@thm:nlm-f-test, @prop:nlm-f-lrt, @cor:nlm-t-test, @cor:nlm-anova-f).
- $\boldsymbol{\beta}$ için güven elipsoidi aynı $F$ dağılımından gelir. Elipsoidin bütün doğrultulardaki gölgeleri Scheffé aralıklarını, regresyon doğrusu üzerindeki gölgesi ise Working-Hotelling bandını verir (@prop:nlm-ellipsoid, @prop:nlm-scheffe-shadows, @prop:nlm-working-hotelling).
- Normallik olmadığında kestirimler beklenen değerlerini ve kovaryanslarını korur. Şapka değerleri küçükse $F$ testi büyük örneklemlerde doğrudur. Varyanslar eşit değilse sandviç kestiricisi tutarlı standart hatalar verir, ancak küçük örneklemlerde bu hatalar fazla küçüktür (@prop:nlm-large-sample, @prop:nlm-sandwich, @pit:nlm-sandwich-small-n).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\hat{\sigma}^2$ | hata varyansının en çok olabilirlik kestiricisi $\operatorname{RSS}/n$ | @sec:nlm-model |
| $\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$ | genelleştirilmiş en küçük kareler kestiricisi | @sec:nlm-gls |
| $s_V^2$ | genelleştirilmiş en küçük kareler artıklarından elde edilen, $\sigma^2$ için yansız kestirici | @sec:nlm-gls |
| $\operatorname{RSS}_0$ | indirgenmiş modelin artık kareler toplamı | @sec:nlm-f-test |
| $P_0$ | indirgenmiş modelin şapka matrisi | @sec:nlm-f-test |
| $\hat V$ | en küçük kareler kestiricisinin kovaryansı için sandviç kestiricisi | @sec:nlm-robustness |
