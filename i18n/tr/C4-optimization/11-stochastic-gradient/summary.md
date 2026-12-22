---
title: "Özet"
source: content/C4-optimization/11-stochastic-gradient/summary.md
source_hash: "82d2892d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sonlu bir $f = \frac1n \sum_i f_i$ toplamının gradyanı $n$ terim gradyanına mal olur. Düzgün dağılımla çekilen rastgele bir terimin gradyanı yansızdır ve $\sigma^2(x)$ varyansı genelde $x^*$'da pozitiftir. En küçük kareler ve lojistik regresyon sonlu toplamlardır (@def:sgd-finite-sum, @def:sgd-stochastic-gradient, @prop:sgd-unbiased, @def:sgd-logistic-loss, @prop:sgd-logistic-gradient, @prop:sgd-logistic-convex).
- SGD, rastgele bir terimin gradyanı boyunca adım atar. $n$ sayının ortalamasında $1/(k + 1)$ adımları $\sigma^2/k$ hatasını verir, sabit bir $\alpha$ adımı ise doğrusal olarak $\alpha\sigma^2/(2 - \alpha)$ tabanına düşer. Robbins-Monro koşullarını sağlayan adımlar başlangıcı ve gürültüyü unutur (@def:sgd-method, @alg:sgd-basic, @prop:sgd-mean-example, @def:sgd-robbins-monro).
- Ortalamada bir adım, alt gradyan yönteminin eşitsizliğini sağlar. Bu, dışbükey bir $f$ için $RG/\sqrt{K}$, kuvvetli dışbükey bir $f$ için $1/k$ hızını ve sabit bir adım için $\alpha G^2/(2\mu)$ tabanına kadar doğrusal bir hız verir (@prop:sgd-one-step, @thm:sgd-convex-rate, @thm:sgd-strong-rate, @thm:sgd-constant-step).
- Büyüklüğü $b$ olan bir mini yığın varyansı $b$'ye, iadesiz seçimde biraz daha fazlasına böler. Sabit bir adımın yinelemelerinin ortalamasını almak, ortalama örneğinde $\sigma^2/k$ hatasına ulaşır (@def:sgd-minibatch, @prop:sgd-minibatch-variance, @def:sgd-average).
- SVRG, stokastik gradyanı bir anlık görüntü ve onun tam gradyanıyla düzeltir. Gürültüsü $x^*$'da yok olur, bu yüzden sabit bir adım doğrusal yakınsar; maliyeti $O((n + \kappa) \log(1/\varepsilon))$'dur, gradyan inişininki ise $O(n\kappa \log(1/\varepsilon))$'dur (@def:sgd-svrg, @alg:sgd-svrg, @prop:sgd-svrg-variance, @thm:sgd-svrg-rate, @cor:sgd-total-cost).
- AdaGrad, her koordinatın adımını o koordinatın gradyanlarının kareleri toplamının kareköküne böler. Adam, gradyanların ve karelerinin üstel ağırlıklı ortalamalarını kullanır ve dışbükey problemlerde başarısız olabilir (@def:sgd-adagrad, @thm:sgd-adagrad-rate, @def:sgd-adam, @alg:sgd-adam).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f_i$ | sonlu bir $f = \frac1n \sum_i f_i$ toplamının $f_i$ terimi | @sec:sgd-finite-sums |
| $\sigma^2(x)$ | stokastik gradyanın $x$ noktasındaki varyansı; $\sigma^2$ ortalama örneğindeki sayıların varyansıdır | @sec:sgd-finite-sums |
| $\bar a$ | ortalama örneğindeki $a_1, \dots, a_n$ sayılarının ortalaması | @sec:sgd-finite-sums |
| $\ell(m)$ | $m$ marjininin $\log(1 + e^{-m})$ lojistik kaybı | @sec:sgd-finite-sums |
| $L_{\max}$ | sonlu bir toplamın bütün $f_i$ terimlerinin pürüzsüzlük sabiti | @sec:sgd-finite-sums |
| $i_k$ | SGD'nin $k$ numaralı adımdaki rastgele indisi | @sec:sgd-method |
| $\alpha_k$ | SGD'nin $k$ numaralı adımdaki adım uzunluğu | @sec:sgd-method |
| $e_0$ | ortalama örneğinde SGD'nin $(x_0 - \bar a)^2$ başlangıç hatası | @sec:sgd-method |
| $F$ | ortalama örneğinde sabit bir adımın $\alpha\sigma^2/(2 - \alpha)$ tabanı | @sec:sgd-method |
| $G$ | stokastik gradyanların normlarının karelerinin ortalamasının karekökü üzerinde bir sınır | @sec:sgd-rates |
| $b$ | bir mini yığının büyüklüğü | @sec:sgd-minibatch |
| $\bar x_k$ | $x_1, \dots, x_k$ yinelemelerinin ortalaması | @sec:sgd-minibatch |
| $\tilde x$ | SVRG'nin anlık görüntüsü | @sec:sgd-variance-reduction |
| $\eta$ | SVRG'nin ve AdaGrad'ın adımı | @sec:sgd-variance-reduction |
| $\rho$ | SVRG'nin bir dönem için çarpanı | @sec:sgd-variance-reduction |
| $\kappa$ | terimlerin $L$ sabitiyle $L/\mu$ oranı | @sec:sgd-variance-reduction |
| $G_{k,j}$ | AdaGrad'da ilk $k + 1$ stokastik gradyanın $j$ elemanlarının kareleri toplamı | @sec:sgd-adaptive |
| $m_k$, $v_k$ | Adam'da gradyanların ve karelerinin üstel ağırlıklı ortalamaları | @sec:sgd-adaptive |
| $\beta_1$, $\beta_2$ | Adam'ın ortalamalarının ağırlıkları | @sec:sgd-adaptive |
