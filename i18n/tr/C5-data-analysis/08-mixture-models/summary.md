---
title: "Özet"
source: content/C5-data-analysis/08-mixture-models/summary.md
source_hash: "3088bbff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sonlu bir karışım, örtük bir etiketi olan iki aşamalı bir deneyin dağılımıdır (@def:gmm-mixture). Bir Gauss karışımının $d = (k - 1) + kp + kp(p+1)/2$ serbest parametresi vardır (@def:gmm-gaussian-mixture, @eq:gmm-params).
- Olabilirlik, bileşenlerin $k!$ sıralamasının hepsi için aynıdır (@prop:gmm-label-switching). Sınırsızdır ve özdeğerlere konan bir $\varepsilon$ alt eşiği onu sınırlar (@thm:gmm-unbounded).
- EM her adımda tam veri log-olabilirliğinin beklenen değeri olan $Q(\theta \mid \theta_t)$'yi maksimize eder (@def:gmm-complete-likelihood, @def:gmm-em). Gibbs eşitsizliği gereğince her adım $\ell$'yi en az $Q$'daki kazanç kadar yükseltir (@thm:gmm-em-ascent).
- EM, $F(q, \theta) \le \ell(\theta)$ ELBO'su üzerinde koordinat çıkışıdır (@def:gmm-elbo, @prop:gmm-elbo, @prop:gmm-coordinate-ascent).
- Bir Gauss karışımı için M adımı, her bileşen için ağırlıklı bir ortalama ve kovaryanstır (@thm:gmm-m-step, @alg:gmm-em).
- Eşit ağırlıklar ve $\sigma^2 I$ kovaryanslarıyla EM, $\sigma \to 0$ iken Lloyd algoritmasına yakınsar (@thm:gmm-hard-limit). Sorumluluklar kuşkuyu ölçer.
- EM'nin yığılma noktaları, Wu'nun koşulları altında kritik noktalardır (@thm:gmm-wu). Yakınsama doğrusaldır. BIC, alt eşiğin tuttuğu uyumları attıktan sonra $k$'yi seçer (@eq:gmm-bic, @alg:gmm-bic).
- Rastgele eksik değerleri olan normal bir ikili için EM, en çok olabilirlik kestirimine yakınsar. Doldurmaları tam gözlemlerin regresyon doğrusu üzerindedir (@thm:gmm-missing-normal, @alg:gmm-em-missing).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\pi_j$ | bir karışımın $j$ bileşeninin ağırlığı | @sec:gmm-mixtures |
| $f(x; \mu, \Sigma)$ | normal yoğunluk | @sec:gmm-mixtures |
| $f(x; \theta)$ | bir karışımın yoğunluğu | @sec:gmm-mixtures |
| $\ell(\theta)$ | gözlenen verinin log-olabilirliği | @sec:gmm-mixtures |
| $\gamma_{ij}$ | $j$ bileşeninin $i$ noktası için sorumluluğu | @sec:gmm-mixtures |
| $N_j$ | $j$ bileşeninin yumuşak sayımı | @sec:gmm-mixtures |
| $\varepsilon$ | varyans alt eşiği | @sec:gmm-mixtures |
| $\ell_c(\theta; z)$ | tam veri log-olabilirliği | @sec:gmm-em |
| $Q(\theta \mid \theta')$ | tam veri log-olabilirliğinin beklenen değeri | @sec:gmm-em |
| $F(q, \theta)$ | kanıt alt sınırı | @sec:gmm-em |
| $J$ | EM dönüşümünün limitindeki türevi | @sec:gmm-convergence |
| $\tau^2$ | $x$ verildiğinde $y$'nin koşullu varyansı | @sec:gmm-missing |
