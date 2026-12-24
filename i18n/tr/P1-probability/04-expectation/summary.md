---
title: Özet
source: content/P1-probability/04-expectation/summary.md
source_hash: "b74175ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kesikli bir rastgele değişkenin beklenen değeri, bu seri mutlak yakınsıyorsa $\mathbb{E}[X] = \sum_x x \, p_X(x)$ ile verilir (@def:expectation-discrete). Mutlak yakınsaklık, toplamın değerlerin sırasından bağımsız olmasını sağlar.
- Yoğunluğu olan bir rastgele değişkenin beklenen değeri, $\int |x| f_X(x) \, dx < \infty$ ise $\mathbb{E}[X] = \int x \, f_X(x) \, dx$ ile verilir (@def:expectation-density). Cauchy dağılımının ortalaması yoktur ve birikimli ortalamaları bir değere oturmaz.
- Her rastgele değişken için beklenen değer, değişkenin daha ince ızgaralara doğru aşağı yuvarlanmasıyla elde edilen değişkenlerin ortalamalarının limitidir. $\mathbb{E}[|X|] < \infty$ ise değişken integrallenebilir olur (@def:expectation-general). Bu tanım iki özel durumla uyumludur (@thm:exp-general-agrees).
- Beklenen değer doğrusal ve monotondur ve bağımsızlık koşulu gerektirmez (@thm:linearity-expectation). Gösterge değişkenlerinin toplamları az emekle birçok ortalama verir. $g(X)$'in ortalaması $\sum g(x) p_X(x)$ ya da $\int g(x) f_X(x) \, dx$ ile bulunur (@thm:lotus).
- Varyans $\operatorname{Var}(X) = \mathbb{E}[(X - \mu)^2] = \mathbb{E}[X^2] - \mu^2$ yayılmayı ölçer ve $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$ olur (@prop:variance-formula). Standart sapma varyansın karekökü, momentler ise $\mathbb{E}[X^k]$ ortalamalarıdır.
- Markov: $X \ge 0$ için $\mathbb{P}(X \ge a) \le \mathbb{E}[X]/a$. Chebyshev: $\mathbb{P}(|X - \mu| \ge k\sigma) \le 1/k^2$ (@thm:markov-inequality, @thm:chebyshev-inequality).
- Jensen: dışbükey bir $\varphi$ için $\varphi(\mathbb{E}[X]) \le \mathbb{E}[\varphi(X)]$ (@thm:jensen). İspat, ortalamada bir destek doğrusu kullanır.
- Kuyruk formülü: değerleri $\{0, 1, 2, \ldots\}$ kümesinde olan $N$ için $\mathbb{E}[N] = \sum_{n \ge 1} \mathbb{P}(N \ge n)$ ve $X \ge 0$ için $\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > x) \, dx$ (@prop:tail-formula). St Petersburg oyununun ortalaması sonsuzdur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{E}[X]$ | $X$ rastgele değişkeninin beklenen değeri | @sec:exp-discrete |
| $\operatorname{Var}(X)$ | $X$ rastgele değişkeninin varyansı | @sec:exp-variance |
| $\sigma$ | bir rastgele değişkenin standart sapması, varyansının karekökü | @sec:exp-variance |
