---
title: Özet
source: content/C3-numerical-linear-algebra/02-backward-stability/summary.md
source_hash: "b596903d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kesin aritmetikte aynı sonucu veren iki varyans formülü, kayan noktada çok farklı sonuçlar verir. Welford güncellemesi kararlıdır ve verinin koşul sayısı $\kappa$ problemin ne kadar zor olduğunu söyler (@prop:bks-welford, @alg:bks-variance, @eq:bks-variance-kappa).
- Taşma ya da alttan taşma olmadığında her işlem $\operatorname{fl}(x \operatorname{op} y) = (x \operatorname{op} y)(1 + \delta)$ ve $\lvert \delta \rvert \le u$ bağıntısını sağlar. Bu, çift, tek ve yarım duyarlıkta ve bfloat16 için geçerlidir. FMA ise yalnızca bir kez yuvarlar (@eq:bks-model, @alg:bks-half, @eq:bks-fma). Bu tür çarpanların çarpımları $1 + \theta_n$ biçimindedir ve $\lvert \theta_n \rvert \le \gamma_n$ olur (@eq:bks-gamma, @lem:bks-gamma-rules).
- Herhangi bir sırayla hesaplanan iç çarpımın hatası en çok $\gamma_n \lvert x \rvert^{\mathsf T} \lvert y \rvert$ kadardır. İkişer ikişer toplamada bu sınır $\gamma_{\lceil \log_2 n \rceil + 1}$ olur (@prop:bks-dot-order). Bir matris çarpımı $\lvert C - \hat{C} \rvert \le \gamma_n \lvert A \rvert \, \lvert B \rvert$ eşitsizliğini sağlar (@thm:bks-matmul). Strassen yönteminin yalnızca norm bazında bir sınırı vardır ve bu sınır özyinelemenin derinliğiyle büyür (@prop:bks-strassen).
- İleri kararlı ve karma ileri-geri kararlı olmak, geriye doğru kararlı olmaktan daha zayıf koşullardır (@def:bks-mixed-stable). $\varepsilon$ geri hatası, birinci mertebeden $\kappa \varepsilon$ ileri hatasını verir (@thm:bks-forward-from-backward). Dış çarpım karma kararlıdır ama geriye doğru kararlı değildir (@prop:bks-outer-product).
- Yaklaşık bir çözümün norm bazında geri hatası $\lVert r \rVert / (\lVert E \rVert \, \lVert y \rVert + \lVert f \rVert)$ ifadesidir (@def:bks-normwise-backward-error, @thm:bks-rigal-gaches). Bileşen bazındaki geri hata $\max_i \lvert r_i \rvert / (E \lvert y \rvert + f)_i$ ifadesidir (@def:bks-componentwise-backward-error, @thm:bks-oettli-prager). İkisi de bir artık hesabına mal olur (@alg:bks-backward-error).
- Yerine koymanın bileşen bazında geri hatası $\gamma_n$'dir. Bu yüzden bağıl ileri hatası, $\gamma_n \operatorname{cond}(T) < 1$ olduğunda en çok $\gamma_n \operatorname{cond}(T, x)/(1 - \gamma_n \operatorname{cond}(T))$ kadardır. $\kappa(T)$ çok büyükken bile $\operatorname{cond}(T, x)$ küçük olabilir (@eq:bks-triangular-backward, @prop:bks-triangular-componentwise).
- Yürüyen hata sınırı sonuçla birlikte hesaplanır (@def:bks-running-bound, @prop:bks-running-dot). Yuvarlama hataları rastgele olduğunda $n$ sabiti yaklaşık $\sqrt n$ olur (@prop:bks-probabilistic). Düşük duyarlıkta, en yakına yuvarlamada toplamlar durgunlaşır. Stokastik yuvarlama ise yanlılığı ortadan kaldırır (@fig:bks-stochastic).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\theta_n$ | $n$ tane $(1 + \delta_i)^{\pm 1}$ çarpanının çarpımından 1 çıkarılarak elde edilen ve $\lvert \theta_n \rvert \le \gamma_n$ olan herhangi bir sayı | @sec:bks-model |
| $\eta(y)$ | $Ax = b$ sisteminin yaklaşık bir çözümü $y$ için norm bazında geri hata $\eta_{A, b}(y)$; $E$ ve $f$ toleranslarıyla $\eta_{E, f}(y)$ | @sec:bks-backward-error |
| $\omega(y)$ | yaklaşık bir çözüm $y$ için bileşen bazında geri hata $\omega_{\lvert A \rvert, \lvert b \rvert}(y)$; $E$ ve $f$ toleranslarıyla $\omega_{E, f}(y)$ | @sec:bks-backward-error |
