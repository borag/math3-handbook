---
title: Özet
source: content/P1-probability/06-continuous-distributions/summary.md
source_hash: "55fdd991"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\operatorname{Unif}(a, b)$ dağılımının $[a, b]$ üzerindeki yoğunluğu $1/(b - a)$, beklenen değeri $(a + b)/2$ ve varyansı $(b - a)^2/12$'dir (@def:uniform-law, @prop:cl-uniform-facts).
- $\operatorname{Exp}(\lambda)$ dağılımının kuyruğu $e^{-\lambda t}$, beklenen değeri $1/\lambda$ ve varyansı $1/\lambda^2$'dir (@def:exponential-law, @prop:cl-exponential-moments). Bu dağılım, ölçeklenmiş geometrik dağılımların limitidir (@prop:exponential-geometric-limit) ve $[0, \infty)$ üzerinde belleksiz olan tek dağılımdır (@thm:exponential-memoryless, @exr:cl-memoryless-characterization).
- $\mathcal{N}(\mu, \sigma^2)$ dağılımının beklenen değeri $\mu$, varyansı $\sigma^2$'dir. Normal bir rastgele değişkenin afin dönüşümü de normaldir (@def:normal-law, @thm:normal-density-integrates, @thm:normal-affine). Bu yüzden her normal olasılık, $\Phi$'nin bir değeridir (@eq:cl-normal-standardize). $\Phi$'yi Simpson kuralı hesaplar.
- $\operatorname{Gamma}(\alpha, \lambda)$ dağılımının beklenen değeri $\alpha/\lambda$, varyansı $\alpha/\lambda^2$'dir. $\alpha = r$ tam sayı olduğunda bu dağılım, $r$'inci olayı beklemenin dağılımıdır (@def:gamma-law, @thm:gamma-mean-variance). $\operatorname{Beta}(\alpha, \beta)$ dağılımı $[0, 1]$ üzerinde yaşar ve beklenen değeri $\alpha/(\alpha + \beta)$'dır (@def:beta-law, @prop:cl-beta-moments).
- Standart normal bir rastgele değişkenin karesi $\chi^2(1)$'dir ve $\chi^2(k) = \operatorname{Gamma}(\frac k2, \frac12)$ olur (@def:cl-chi-squared). Cauchy dağılımı, düzgün bir $\Theta$ açısı için $x_0 + \gamma \tan\Theta$ değişkeninin dağılımıdır ve beklenen değeri yoktur (@prop:cl-cauchy-tangent).
- Dağılım fonksiyonu $F$ olan bir dağılımdan örnek üretmek için, düzgün bir sayıya $F^{-1}$ uygulayın (@thm:quantile-transform, @sec:cl-sampling).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Unif}(a, b)$ | düzgün dağılım | @sec:cl-uniform |
| $\operatorname{Exp}(\lambda)$ | üstel dağılım | @sec:cl-exponential |
| $\mathcal{N}(\mu, \sigma^2)$ | normal dağılım | @sec:cl-normal |
| $\varphi(x)$ | standart normal yoğunluk | @sec:cl-normal |
| $\Phi(x)$ | standart normal dağılım fonksiyonu | @sec:cl-normal |
| $\operatorname{Gamma}(\alpha, \lambda)$ | gama dağılımı | @sec:cl-gamma-beta |
| $\mathrm{B}(\alpha, \beta)$ | beta fonksiyonu | @sec:cl-gamma-beta |
| $\operatorname{Beta}(\alpha, \beta)$ | beta dağılımı | @sec:cl-gamma-beta |
| $\chi^2(k)$ | ki-kare dağılımı | @sec:cl-normal-functions |
| $\operatorname{Cauchy}(x_0, \gamma)$ | Cauchy dağılımı | @sec:cl-normal-functions |
