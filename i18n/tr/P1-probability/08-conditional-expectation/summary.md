---
title: Özet
source: content/P1-probability/08-conditional-expectation/summary.md
source_hash: "f426c85d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kesikli bir $X$ için $p_X(x) > 0$ iken koşullu olasılık kütle fonksiyonu $p_{Y \mid X}(y \mid x) = p_{X,Y}(x, y) / p_X(x)$ ile verilir. Bu, ortak tablonun bir satırının satır toplamına bölünmesidir (@def:conditional-pmf). Bu fonksiyon $y$ cinsinden bir olasılık kütle fonksiyonudur (@prop:ce-conditional-pmf).
- Ortak yoğunluğu olan bir çift için $f_X(x) > 0$ iken koşullu yoğunluk $f_{Y \mid X}(y \mid x) = f_{X,Y}(x, y) / f_X(x)$ ile verilir. Bu, ortak yoğunluğun bir diliminin alanı 1 olacak biçimde yeniden ölçeklenmesidir (@def:conditional-density).
- Koşullu dağılımın ortalaması $\mathbb{E}[Y \mid X = x]$ ile gösterilir (@def:conditional-expectation-value, @def:ce-value-density). $x$'in fonksiyonu olarak bu, regresyon fonksiyonudur ve verilerin kutu ortalamaları onu kestirir.
- $\mathbb{E}[Y \mid X] = g(X)$ koşullu beklenen değeri, $X$'in bir fonksiyonu olan bir rastgele değişkendir (@def:conditional-expectation). Kule kuralı $\mathbb{E}[\mathbb{E}[Y \mid X]] = \mathbb{E}[Y]$ eşitliğini verir. Daha genel olarak $\mathbb{E}[h(X) Y] = \mathbb{E}[h(X) \, \mathbb{E}[Y \mid X]]$ olur (@thm:tower-rule).
- Koşullu varyans $\operatorname{Var}(Y \mid X) = \mathbb{E}[Y^2 \mid X] - \mathbb{E}[Y \mid X]^2$ ile tanımlanır (@def:conditional-variance). Ayrıca $\operatorname{Var}(Y) = \mathbb{E}[\operatorname{Var}(Y \mid X)] + \operatorname{Var}(\mathbb{E}[Y \mid X])$ olur: grupların içindeki yayılım artı aralarındaki yayılım (@thm:total-variance).
- Bütün $h(X)$ fonksiyonları arasında, koşullu beklenen değer en küçük $\mathbb{E}[(Y - h(X))^2]$ hata kareler ortalamasına sahiptir (@thm:best-predictor). Bu, $Y$'nin $X$'in fonksiyonları üzerine ortogonal izdüşümüdür. İki değişkenli normal dağılım için standart birimlerde $\mathbb{E}[Y \mid X = x] = \rho x$ olur. Bu da ortalamaya dönüş olgusudur.
- Genel olarak $\mathbb{E}[Y \mid X]$, her Borel kümesi $B$ için $\mathbb{E}[Y \mathbf{1}_{\{X \in B\}}] = \mathbb{E}[g(X) \mathbf{1}_{\{X \in B\}}]$ eşitliğini sağlayan $g(X)$ fonksiyonudur (@def:ce-general). Bu fonksiyon vardır ve olasılığı 0 olan bir olay farkıyla tektir (@thm:conditional-expectation-exists). Borel ve Kolmogorov paradoksu, olasılığı 0 olan bir olaya koşullamanın gözlediğimiz değişkene bağlı olduğunu gösterir.
- Ortalaması $\mu$, varyansı $\sigma^2$ olan ve $N$'den bağımsız olan, rastgele sayıda $N$ bağımsız terimin toplamı $S$ için $\mathbb{E}[S] = \mathbb{E}[N] \mu$ ve $\operatorname{Var}(S) = \mathbb{E}[N] \sigma^2 + \mu^2 \operatorname{Var}(N)$ olur (@thm:wald-identity). Ortalama formülü, $N$ sonlu ortalamalı bir durma zamanı olduğunda da geçerlidir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $p_{Y \mid X}(y \mid x)$ | $X = x$ verildiğinde $Y$'nin koşullu olasılık kütle fonksiyonu | @sec:ce-discrete |
| $f_{Y \mid X}(y \mid x)$ | $X = x$ verildiğinde $Y$'nin koşullu yoğunluğu | @sec:ce-densities |
| $\mathbb{E}[Y \mid X]$ | $X$ verildiğinde $Y$'nin koşullu beklenen değeri | @sec:ce-tower |
| $\operatorname{Var}(Y \mid X)$ | $X$ verildiğinde $Y$'nin koşullu varyansı | @sec:ce-variance |
