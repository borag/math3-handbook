---
title: Özet
source: content/P5-information-theory/01-entropy-chain-rule/summary.md
source_hash: "c23b2a3b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $H(X) = \sum p(x) \log(1/p(x))$ entropisi, bit cinsinden ortalama sürprizdir. Yalnızca olasılıklara bağlıdır (@def:entr-entropy).
- Gibbs eşitsizliği: $\sum p \log(1/p) \le \sum p \log(1/q)$, eğer $q \ge 0$ ise ve toplamı en çok 1 ise; sol taraf sonluysa eşitlik yalnızca $q = p$ için geçerlidir (@lem:entr-gibbs).
- Sonlu bir alfabe üzerinde $0 \le H(X) \le \log |\mathcal{X}|$ olur. Sınırlar kesin dağılımlara ve düzgün dağılımlara aittir (@thm:entr-bounds). Sayılabilir bir alfabe üzerinde $H$ değeri $\infty$ olabilir.
- Zincir kuralı: $H(X, Y) = H(X) + H(Y \mid X)$; bu kural $n$ değişken için ve bir koşul altında da geçerlidir (@thm:entr-chain-rule).
- $H(X \mid Y) \le H(X)$ olur; eşitlik ancak ve ancak değişkenler bağımsız ise geçerlidir (@thm:entr-conditioning). $Y$'nin bir değeri tek başına yine de entropiyi artırabilir.
- $H(X_1, \ldots, X_n) \le \sum H(X_i)$ (@cor:entr-subadditivity) ve $H(f(X)) \le H(X)$ (@prop:entr-functions).
- Adlar, süreklilik, daha çok seçenek ve gruplama kuralı, formülü bir $c > 0$ çarpanı farkıyla belirler (@thm:entr-uniqueness).
- Bir karışımın entropisi en az entropilerin ortalaması kadardır (@thm:entr-concave) ve bu ortalamadan en çok $h(\lambda)$ kadar fazladır (@prop:entr-mixing).
- $H(p)$ sonluysa, dağılımı $p$ olan bir harf üreten hilesiz para atışlarının en küçük ortalama sayısı $[H(p), H(p) + 2)$ aralığındadır (@thm:entr-coins).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{X}$ | bir alfabe, harflerden oluşan boş olmayan sonlu bir küme | @sec:entr-variables |
| $p(x)$, $p(y \mid x)$ | $X$'in dağılımı ve $X = x$ verildiğinde $Y$'nin koşullu dağılımı | @sec:entr-variables |
| $x^n$, $x_i^j$ | $x_1 \ldots x_n$ kelimesi ve bu kelimenin $i$ yerinden $j$ yerine kadar olan parçası | @sec:entr-variables |
| $H(X)$, $H(p)$ | bir değişkenin ya da bir dağılımın bit cinsinden entropisi | @sec:entr-entropy |
| $h(p)$ | $[0, 1]$ aralığındaki bir $p$ sayısının ikili entropi fonksiyonu | @sec:entr-entropy |
| $H(X, Y)$ | ortak entropi | @sec:entr-chain-rule |
| $H(Y \mid X)$ | $X$ verildiğinde $Y$'nin koşullu entropisi | @sec:entr-chain-rule |
