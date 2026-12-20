---
title: Özet
source: content/P3-probability-theory/04-strong-law/summary.md
source_hash: "93d57be1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bağımsız terimlerden oluşan bir rastgele seri $\sum_n X_n$, $0$ ya da $1$ olasılıkla yakınsar. Güçlü yasa böyle bir seriye indirgenir: $\sum_k (X_k - \mu)/k$ yakınsarsa, Kronecker lemması (@lem:slaw-kronecker) gereğince $S_n / n \to \mu$ olur. $\sum_k \varepsilon_k / k$ serisi yakınsar ve toplamının varyansı $\pi^2/6$'dır.
- Kolmogorov maksimal eşitsizliği, kısmi toplamlardan oluşan bir yolun bir bandı terk etme olasılığını $\operatorname{Var}(S_n) / \lambda^2$ ile sınırlar (@thm:slaw-maximal). İspat, bir durma zamanı olan ilk çıkış zamanı $\tau$'yu kullanır. Lévy eşitsizliği, simetrik terimler için maksimumu son toplamla karşılaştırır (@prop:slaw-levy-inequality). Sınırlı terimlerde $\operatorname{Var}(S_n)$, $(\lambda + c)^2$'ye göre büyükse yol bandı yüksek olasılıkla terk eder (@lem:slaw-lower-maximal).
- Bağımsız ve merkezlenmiş terimler için $\sum_n \operatorname{Var}(X_n) < \infty$ ise $\sum_n X_n$ hemen hemen kesin yakınsar (@thm:slaw-variance-series). $\sum_n \varepsilon_n a_n$ serisi ancak ve ancak $\sum_n a_n^2 < \infty$ ise yakınsar (@prop:slaw-rademacher).
- Kolmogorov üç seri teoremi, bağımsız terimlerden oluşan her serinin yakınsaklığına karar verir: $Y_n = X_n \mathbf{1}\{\lvert X_n \rvert \le c\}$ olsun. Seri, ancak ve ancak $\sum_n \mathbb{P}(\lvert X_n \rvert > c)$, $\sum_n \mathbb{E}[Y_n]$ ve $\sum_n \operatorname{Var}(Y_n)$ yakınsıyorsa hemen hemen kesin yakınsar (@thm:slaw-three-series). Gerekliliğin ispatı simetrileştirmeyi ve alt maksimal eşitsizliği kullanır.
- Kolmogorov güçlü yasası: $\sum_n \operatorname{Var}(X_n) / n^2 < \infty$ ise hemen hemen kesin olarak $(S_n - \mathbb{E}[S_n]) / n \to 0$ olur (@thm:slaw-kolmogorov). $n$ düzeyinde kesme ile bu yasa, ortalaması sonlu olan bağımsız ve aynı dağılımlı değişkenler için güçlü yasayı ispatlar (@prop:slaw-iid-truncation).
- Sonlu ortalama koşulu atılamaz: $\mathbb{E}[\lvert X_1 \rvert] = \infty$ ise $\limsup_n \lvert S_n \rvert / n = \infty$ olur (@thm:slaw-converse) ve Cauchy değişkenlerinin hareketli ortalamaları hiçbir zaman yerleşmez. Ortalaması sonsuz olan negatif olmayan değişkenlerde $S_n / n \to \infty$ olur (@prop:slaw-infinite-mean).
- Uygulamalar: yenileme sayımlarında $N_t / t \to 1/\mu$ olur (@prop:slaw-renewal). Ampirik dağılım fonksiyonu düzgün yakınsar (@prop:slaw-glivenko-cantelli). Bir kaynağın sembol başına bilgisi entropisine yakınsar. Bu entropi, $p = 0.2$ olan yanlı bir bit için $0.7219$ bittir.
- Yinelenmiş logaritma yasası salınımların kesin büyüklüğünü verir: $\limsup_n S_n / \sqrt{2 \sigma^2 n \log \log n} = 1$ (@prop:slaw-lil). Bu yasa burada yalnızca ifade edilir, ispatı P4'tedir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S_n$ | $X_1 + \cdots + X_n$ kısmi toplamı | @sec:slaw-random-series |
| $Y_n$ | $X_n \mathbf{1}\{\lvert X_n \rvert \le c\}$ kesilmiş değişkeni | @sec:slaw-three-series |
| $\varepsilon_n$ | her biri $\frac12$ olasılıkla $1$ ya da $-1$ olan bağımsız rastgele işaretler | @sec:slaw-random-series |
| $N_t$ | $t$ anına kadarki yenileme sayısı | @sec:slaw-uses |
| $F_n(x)$ | $X_1, \ldots, X_n$ değişkenlerinin ampirik dağılım fonksiyonu | @sec:slaw-uses |
