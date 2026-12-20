---
title: Özet
source: content/N6-measure/05-lebesgue-integral/summary.md
source_hash: "21eb11ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Basit bir $\varphi = \sum a_i \mathbf{1}_{A_i} \ge 0$ fonksiyonunun integrali $\sum a_i \mu(A_i)$ toplamıdır ve burada $0 \cdot \infty = 0$ alınır (@def:lint-simple-integral). Bu değer, fonksiyonun yazılış biçimine bağlı değildir; integral doğrusal ve monotondur (@prop:lint-well-defined, @alg:lint-simple).
- Ölçülebilir bir $f \ge 0$ fonksiyonunun integrali, $0 \le \varphi \le f$ koşulunu sağlayan basit $\varphi$ fonksiyonları üzerinden alınan $\int \varphi \, d\mu$ değerlerinin supremumudur (@def:lint-nonnegative). $f$'ye doğru artan basit fonksiyonların integralleri $\int f \, d\mu$ değerine doğru artar (@thm:lint-simple-increasing). Bu yüzden integral toplamsaldır (@thm:lint-additive).
- $\mu = \sum w_k \delta_{x_k}$ için integral $\sum w_k f(x_k)$ toplamıdır. Yani seriler, sayma ölçüsüne göre alınan integrallerdir (@prop:lint-counting).
- Ölçülebilir bir $f$ fonksiyonu, $\int |f| \, d\mu < \infty$ ise integrallenebilirdir (@def:lint-integrable). Bu durumda $\int f = \int f^+ - \int f^-$ olur (@def:lint-integral). İntegral doğrusal ve monotondur (@thm:lint-linear). Markov eşitsizliği $\mu\{|f| \ge t\}$ değerini sınırlar (@prop:lint-markov). İntegrallenebilir fonksiyonlar hemen her yerde sonludur (@prop:lint-finite-ae). Sıfır ölçülü bir küme üzerindeki değişiklik integrali değiştirmez (@prop:lint-zero-ae).
- Riemann integrallenebilir fonksiyonlar, aynı integral değeriyle Lebesgue integrallenebilirdir (@thm:lint-riemann). N3'teki integral de aynı değeri verir. Has olmayan bir integral, ancak ve ancak mutlak yakınsaksa bir Lebesgue integralidir (@thm:lint-improper). Bu yüzden $\sin x / x$ fonksiyonu $(0, \infty)$ üzerinde integrallenebilir değildir (@prop:lint-sinc). Lebesgue toplamları görüntü kümesini böler (@alg:lint-level-sum).
- Bir küme üzerindeki integral $\int_A f = \int f \mathbf{1}_A$ ile tanımlanır (@def:lint-set-integral). İntegraller dönüşümler boyunca $\int g \, d(T_*\mu) = \int g \circ T \, d\mu$ eşitliğiyle taşınır. Lebesgue ölçüsü, kaydırmalar ve genişletmeler için kuralları verir (@prop:lint-translation). İntegrallenebilir bir fonksiyonun integrali, ölçüsü küçük olan her küme üzerinde küçüktür (@thm:lint-absolute-continuity).
- P1'deki beklenen değer $\int X \, d\mathbb{P}$ integralidir. P1'in bu cilde bıraktığı adım @thm:lint-simple-increasing ile verilir (@sec:lint-link-p1).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\int f \, d\mu$ | $f$'nin $\mu$'ye göre integrali | @sec:lint-nonnegative |
| $\int_A f \, d\mu$ | $f$'nin ölçülebilir bir $A$ kümesi üzerindeki integrali | @sec:lint-functional |
| $f^{+}$ | pozitif kısım $\max(f, 0)$ | @sec:lint-integrable |
| $f^{-}$ | negatif kısım $\max(-f, 0)$ | @sec:lint-integrable |
