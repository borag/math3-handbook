---
title: Özet
source: content/S21-counting-and-probability/12-binomial-distribution/summary.md
source_hash: "5e7027c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Bir Bernoulli denemesinin iki sonucu vardır: olasılığı $p$ olan başarı ve olasılığı $q = 1 - p$ olan başarısızlık. Bernoulli denemeleri, sabit bir $n$ için aynı $p$ ile yapılan $n$ bağımsız tekrardır.
2. $n$ Bernoulli denemesinde, $k$ başarı içeren her sonuç dizisinin olasılığı, başarılar nerede olursa olsun, $p^k q^{n-k}$ olur.
3. Başarı sayısı $X$, $\operatorname{Bin}(n, p)$ binom dağılımına sahiptir: $k = 0, \dots, n$ için $P(X = k) = \binom{n}{k} p^k q^{n-k}$. $\binom{n}{k}$ katsayısı, $k$ başarı içeren dizileri sayar.
4. Binom teoremine göre olasılıklar $(q + p)^n = 1$ ifadesinin terimleridir, bu yüzden toplamları 1 eder.
5. Yan yana iki sütunun oranı $\frac{P(X = k + 1)}{P(X = k)} = \frac{n - k}{k + 1} \cdot \frac{p}{q}$ olur. Sütunlar önce yükselir, sonra alçalır. En olası değer $\lfloor (n + 1)p \rfloor$ sayısıdır. $(n + 1)p$ bir doğal sayı olduğunda en olası iki değer vardır.
6. $\operatorname{Bin}(n, \frac{1}{2})$ grafiği simetriktir. $\operatorname{Bin}(n, q)$ grafiği, $\operatorname{Bin}(n, p)$ grafiğinin ayna görüntüsüdür.
7. $n$ bağımsız gösterge değişkeninin toplamı olarak $X$ için $E(X) = np$, $\operatorname{Var}(X) = np(1 - p)$ ve $\sigma = \sqrt{np(1 - p)}$ olur. $\frac{X}{n}$ oranının ortalaması $p$, standart sapması $\sqrt{\frac{p(1 - p)}{n}}$ olur ve bu sapma $n$ büyüdükçe küçülür.
8. “Madenî para adil” gibi bir iddiayı değerlendirmek için, iddia doğruyken, ortalamaya uzaklığı en az gözlenen sonucunki kadar olan bir sonucun olasılığını hesaplayın. Küçük bir olasılık, iddiadan kuşku duymak için bir neden verir. Bu, iddianın doğru olma olasılığı değildir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\binom{.}{.}$ | binom katsayısı, $k$ başarı içeren dizilerin sayısı | @sec:bdi-formula |
| $\operatorname{Bin}(.)$ | $\operatorname{Bin}(n, p)$ binom dağılımı | @sec:bdi-formula |
| $\lfloor . \rfloor$ | bir sayıdan büyük olmayan en büyük tam sayı | @sec:bdi-shape |
| $\operatorname{Var}(.)$ | varyans, burada $np(1 - p)$ | @sec:bdi-mean |
