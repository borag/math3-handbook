---
title: Özet
source: content/C1-numerical-analysis/03-interpolation/summary.md
source_hash: "d6ffcc14"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Birbirinden farklı düğümler için $\mathcal{P}_n$ içinde tek bir interpolasyon polinomu vardır. Vandermonde determinantı $\prod_{i < j} (x_j - x_i)$ çarpımıdır (@def:itp-vandermonde, @prop:itp-vandermonde-det), ama tek terimli taban kötü koşulludur (@fig:itp-vandermonde).
- Barisentrik formül, $w_j = 1/\ell'(x_j)$ ağırlıklarından interpolasyon polinomunu $O(n)$ işlemle hesaplar (@def:itp-node-polynomial, @prop:itp-barycentric). Eşit aralıklı düğümlerde ağırlıklar $(-1)^{j} \binom{n}{j}$, Chebyshev düğümlerinde $(-1)^{j} \delta_j$ olur (@prop:itp-weights-equispaced, @prop:itp-weights-chebyshev).
- Bölünmüş farklar simetriktir ve bir indirgeme bağıntısını sağlar (@prop:itp-divided-symmetric). Bölünmüş farklar Newton biçimini verir (@prop:itp-newton) ve $f[x_0, \dots, x_n] = f^{(n)}(\xi)/n!$ eşitliği geçerlidir (@thm:itp-divided-mean).
- Hata $f^{(n + 1)}(\xi) \ell(x)/(n + 1)!$ ifadesidir (@thm:itp-error). Eşit aralıklı düğümlerde $\lvert \ell \rvert$ değeri uçlara yakın yerlerde ortadakinin yaklaşık $2^{n}$ katıdır.
- İnterpolasyonun hatası, en iyi yaklaşımın hatasının en çok $1 + \Lambda_n$ katıdır (@thm:itp-lebesgue). $\Lambda_n$ eşit aralıklı noktalarda $2^{n}$ gibi büyür ve bu, Runge olayını açıklar. Chebyshev noktalarında ise $\log n$ gibi büyür (@prop:itp-chebyshev-log).
- Değerlerin ve eğimlerin Hermite interpolasyonunun $\mathcal{P}_{2n + 1}$ içinde tek bir çözümü vardır ve hatası $f^{(2n + 2)}(\xi) \ell(x)^2/(2n + 2)!$ ifadesidir (@thm:itp-hermite).
- Doğal kübik spline, köşegen baskın bir üç köşegenli sistemden elde edilir (@prop:itp-spline-system) ve interpolasyon yapan fonksiyonlar arasında en küçük $\int s''^2$ değerine sahiptir (@thm:itp-holladay). Kenetli spline'ın hatası $\frac{5}{384} h^4 \lVert f^{(4)} \rVert_\infty$ olur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\ell(x)$ | interpolasyon noktalarının $(x - x_0)(x - x_1) \cdots (x - x_n)$ düğüm polinomu | @sec:itp-barycentric |
| $f[x_0, \dots, x_k]$ | $f$ fonksiyonunun $x_0, \dots, x_k$ düğümlerindeki bölünmüş farkı | @sec:itp-newton |
| $\Lambda_n$ | $n + 1$ interpolasyon noktasının Lebesgue sabiti | @sec:itp-runge |
