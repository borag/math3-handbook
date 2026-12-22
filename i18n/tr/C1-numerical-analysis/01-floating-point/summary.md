---
title: Özet
source: content/C1-numerical-analysis/01-floating-point/summary.md
source_hash: "298b2a92"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $F(\beta, p, e_{\min}, e_{\max})$ kayan noktalı sayı sistemi normal ve alt normal sayıları içerir (@def:flp-system). IEEE çift duyarlıkta $\beta = 2$ ve $p = 53$'tür (@ex:flp-ieee). $\operatorname{ulp}(x)$ boşluğu yaklaşık $\varepsilon_{\mathrm{mach}} \lvert x \rvert$ kadardır ve $u = \frac{1}{2} \beta^{1 - p}$'dir (@def:flp-ulp, @def:flp-unit-roundoff).
- Normal aralıkta $\operatorname{fl}(x) = x(1 + \delta)$ ve $\lvert \delta \rvert \le u$ olur (@thm:flp-rounding). Standart model de aynısını her işlemden ister (@def:flp-standard-model). Biri diğerinin en çok iki katı olan iki sayının farkı kesindir (@lem:flp-sterbenz).
- Özyinelemeli, ikişerli ve telafili toplamanın hataları, sırasıyla $\gamma_{n - 1}$, $\gamma_{\lceil \log_2 n \rceil}$ ve $2u + O(nu^2)$ sayılarının $\sum \lvert x_i \rvert$ ile çarpımı kadardır (@thm:flp-recursive-sum, @prop:flp-pairwise, @thm:flp-kahan).
- Çıkarma, önceki bağıl hataları $(\lvert x \rvert + \lvert y \rvert)/\lvert x - y \rvert$ çarpanıyla büyütür (@eq:flp-cancel). Formülü yeniden yazmak çoğu zaman bundan kaçınmayı sağlar (@prop:flp-quadratic-stable).
- Bağıl koşul sayısı $\kappa_f(x) = \lvert x f'(x)/f(x) \rvert$ problemi ölçer (@prop:flp-kappa-derivative), geri hata yöntemi ölçer (@def:flp-forward-backward) ve ileri hata yaklaşık olarak bunların çarpımıdır (@thm:flp-forward-backward).
- Horner algoritması $\gamma_{2n}$ ile geriye doğru kararlıdır (@thm:flp-horner-backward) ve değerle birlikte bir yürüyen hata sınırı da elde edilir (@alg:flp-horner-running).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{fl}(x)$ | $x$ gerçek sayısına en yakın kayan noktalı sayı | @sec:flp-rounding |
| $u$ | birim yuvarlama, $\frac{1}{2} \beta^{1 - p}$; çift duyarlıkta $2^{-53}$ | @sec:flp-numbers |
| $\operatorname{ulp}(x)$ | $x$ sayısının son basamak birimi, $x$'in yanındaki boşluk | @sec:flp-numbers |
| $\gamma_{n}$ | $n$ yuvarlama çarpanının çarpımını sınırlayan $nu/(1 - nu)$ sabiti | @sec:flp-rounding |
| $\kappa_{f}(x)$ | $f$ fonksiyonunun $x$ noktasındaki bağıl koşul sayısı | @sec:flp-conditioning |
