---
title: Özet
source: content/P1-probability/07-joint-distributions/summary.md
source_hash: "316b15da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir rastgele vektör $(X, Y)$, tek bir olasılık uzayı üzerindeki bir rastgele değişken ikilisidir. Ortak dağılımı $\mu_{X,Y}$ düzlemin her Borel kümesinin olasılığını verir ve ortak dağılım fonksiyonu $F_{X,Y}(x, y) = \mathbb{P}(X \le x, Y \le y)$ onu belirler (@def:random-vector, @def:joint-cdf, @thm:jd-joint-cdf-determines).
- Kesikli bir ikilinin ortak olasılık kütle fonksiyonu $p_{X,Y}$ vardır ve sürekli bir ikilinin ortak yoğunluğu $f_{X,Y}$ olabilir. Marjinal dağılımlar, bir satır üzerindeki toplamlardan ya da bir doğru üzerindeki integrallerden elde edilir (@def:jd-joint-pmf, @def:joint-density, @prop:jd-marginal-pmf, @prop:jd-marginal-density). Marjinal dağılımlar ortak dağılımı belirlemez (@pit:jd-marginals-not-enough).
- $\{X \in A\}$ ve $\{Y \in B\}$ olayları bağımsız olduğunda $X$ ve $Y$ bağımsızdır. Yoğunluğu olan bir ikilide bu, ancak ve ancak ortak yoğunluk marjinal yoğunlukların çarpımı olduğunda gerçekleşir (@def:independent-random-variables, @thm:independence-product-density). Bağımsız değişkenlerin fonksiyonları da bağımsızdır (@prop:jd-functions-independent).
- Bağımsız değişkenlerin toplamının dağılımı, dağılımlarının evrişimidir (@prop:jd-convolution-pmf, @thm:convolution-density). Bağımsız Poisson değişkenlerinin toplamı Poisson, bağımsız normal değişkenlerin toplamı normaldir (@thm:jd-poisson-sum, @ex:jd-normal-sum).
- Bağımsız değişkenler için $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ olur (@thm:expectation-product-independent). Kovaryans $\operatorname{Cov}(X, Y)$ ortak hareketi ölçer. Bir toplamın varyansı kovaryansların toplamıdır ve korelasyonsuz değişkenlerde varyanslar toplanır (@def:covariance, @thm:variance-of-sum). Bu, $\operatorname{Var} \operatorname{NegBin}(r, p) = r(1-p)/p^2$ sonucunu verir (@ex:jd-negative-binomial-variance).
- Korelasyon $\rho(X, Y)$, Cauchy-Schwarz eşitsizliği gereğince $[-1, 1]$ aralığındadır ve $|\rho| = 1$ ancak ve ancak doğrusal bir bağıntı olduğunda gerçekleşir (@def:correlation, @thm:cauchy-schwarz-expectation, @prop:correlation-bounds). Korelasyonsuz değişkenler birbirine bağlı olabilir (@fig:jd-zero-correlation-dependent).
- Düzlemde bir değişken değişikliği, yoğunluğu bir Jacobi determinantının mutlak değeriyle çarpar. Bertrand'ın rastgele bir kirişe ilişkin üç modeli $\frac13$, $\frac12$ ve $\frac14$ sonuçlarını verir ve simülasyon her biriyle uyuşur (@sec:jd-change-of-variables).
- İki değişkenli normal dağılımın marjinal dağılımları normaldir ve korelasyonu $\rho$'dur. Bu dağılım, iki bağımsız normal değişkenden doğrusal bir dönüşümle elde edilir. Bu dağılımda korelasyonsuz değişkenler bağımsızdır (@def:bivariate-normal, @prop:jd-bivariate-normal, @thm:jd-bivariate-normal-independence). Seviye eğrileri elipslerdir (@fig:jd-bivariate-normal-contours).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $F_{X,Y}(x, y)$ | $(X, Y)$ ikilisinin ortak dağılım fonksiyonu | @sec:jd-random-vectors |
| $\mu_{X,Y}$ | $(X, Y)$ ikilisinin ortak dağılımı | @sec:jd-random-vectors |
| $p_{X,Y}(x, y)$ | kesikli bir ikilinin ortak olasılık kütle fonksiyonu | @sec:jd-joint-densities |
| $f_{X,Y}(x, y)$ | bir ikilinin ortak yoğunluğu | @sec:jd-joint-densities |
| $p * q$, $f * g$ | iki olasılık kütle fonksiyonunun ya da iki yoğunluğun evrişimi | @sec:jd-sums |
| $\operatorname{Cov}(X, Y)$ | $X$ ile $Y$'nin kovaryansı | @sec:jd-covariance |
| $\rho(X, Y)$ | $X$ ile $Y$'nin korelasyon katsayısı | @sec:jd-covariance |
