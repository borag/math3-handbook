---
title: Özet
source: content/P1-probability/09-generating-functions-and-transforms/summary.md
source_hash: "003ea276"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $X$ sayımının olasılık üreten fonksiyonu $G_X(s) = \mathbb{E}[s^X] = \sum_k \mathbb{P}(X = k) s^k$ biçimindedir (@def:pgf). Fonksiyon $|s| \le 1$ için yakınsar, katsayıları olasılıklardır ve dağılımı belirler. Beklenen değer $G'(1)$'dir ve $\operatorname{Var}(X) = G''(1) + G'(1) - G'(1)^2$ olur (@prop:gf-pgf-moments).
- Bağımsız sayımların toplamının olasılık üreten fonksiyonu, olasılık üreten fonksiyonların çarpımıdır (@thm:pgf-sum-independent). Rastgele sayıda, yani $N$ tane terimi olan bir toplamın olasılık üreten fonksiyonu $G_N \circ G_X$'tir (@prop:gf-random-sum).
- Bir dallanma sürecinde $n$'inci kuşağın olasılık üreten fonksiyonu $G_n$'dir. Bu, yavru dağılımının olasılık üreten fonksiyonunun $n$'inci yinelemesidir (@def:branching-process). Tükenme olasılığı, $G$'nin $[0, 1]$ içindeki en küçük sabit noktasıdır. $p_1 < 1$ ise bu olasılık, ancak ve ancak $\mu \le 1$ olduğunda 1'dir (@thm:extinction-probability).
- Bir rastgele değişkenin moment üreten fonksiyonu $M_X(t) = \mathbb{E}[e^{tX}]$ biçimindedir (@def:mgf). Normal dağılım için bu fonksiyon $e^{\mu t + \sigma^2 t^2/2}$'dir (@prop:mgf-normal).
- Moment üreten fonksiyon 0'ın yakınında sonluysa $\sum_n \mathbb{E}[X^n] t^n / n!$ serisine eşittir ve $M_X^{(n)}(0) = \mathbb{E}[X^n]$ olur (@thm:mgf-moments).
- Bağımsız değişkenlerin toplamının moment üreten fonksiyonu, moment üreten fonksiyonların çarpımıdır (@thm:mgf-sum-independent). 0'ın yakınında sonlu olan bir moment üreten fonksiyon dağılımı belirler (@thm:mgf-uniqueness, P3'te ispatlanır). Momentler her zaman bir dağılımı belirlemez (@ex:gf-lognormal).
- Moment üreten fonksiyon kuyrukları sınırlar: $t > 0$ için $\mathbb{P}(X \ge a) \le e^{-ta} M_X(t)$ olur (@sec:gf-forward).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $G_X(s)$ | bir $X$ sayımının olasılık üreten fonksiyonu | @sec:gf-pgf |
| $M_X(t)$ | $X$'in moment üreten fonksiyonu | @sec:gf-mgf |
