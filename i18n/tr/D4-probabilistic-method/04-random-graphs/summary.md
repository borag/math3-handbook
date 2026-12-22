---
title: "Özet"
source: content/D4-probabilistic-method/04-random-graphs/summary.md
source_hash: "a62168ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $G(n, p)$ her ikiliyi, birbirinden bağımsız olarak, $p$ olasılıkla ayrıt yapar; $G(n, m)$ ise $m$ ayrıtlı çizgeler üzerinde düzgün dağılımlıdır. $m$, $pN$'ye yakın olduğunda monoton özellikler için uyuşurlar.
- Her ikili için bir düzgün dağılımlı sayı bütün $G(n, p)$'leri bağlar, dolayısıyla artan $Q$ için $\mathbb{P}_p(Q)$, $p$ ile büyür. Aşikâr olmayan artan her özelliğin bir eşik fonksiyonu vardır.
- Sabit bir $H$ çizgesi $p = n^{-1/m(H)}$'de ortaya çıkar; bu, birinci moment ve varyansla gösterilir.
- $p = (\ln n + c)/n$'de yalıtılmış köşelerin sayısı dağılımda, beklenen değeri $e^{-c}$ olan Poisson dağılımına yakınsar ve $\mathbb{P}(\text{bağlantılı}) \to e^{-e^{-c}}$ olur.
- $c < 1$ ile $p = c/n$'de, yüksek olasılıkla her bileşenin en çok bir döngüsü ve $O(\ln n)$ köşesi vardır. $k$-döngülerin sayısı dağılımda, beklenen değeri $c^k/(2k)$ olan Poisson dağılımına yakınsar.
- $c > 1$ ile $p = c/n$'de, yüksek olasılıkla bir dev bileşenin, $1 - \beta = e^{-c\beta}$ olmak üzere, $(\beta + o(1)) n$ köşesi, ötekilerin $O(\ln n)$ köşesi vardır.
- $G(\mathbb{N}, p)$, 1 olasılıkla Rado çizgesidir. Mükemmel eşlemeler $(\ln n + c)/n$'de, Hamilton döngüleri $(\ln n + \ln \ln n + c)/n$'de ortaya çıkar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $G(n, p)$ | $[n]$ üzerinde, ayrıt olasılığı $p$ olan binom rastgele çizge | @sec:gnp-opening |
| $G(n, m)$ | $[n]$ üzerinde, $m$ ayrıtlı düzgün rastgele çizge | @sec:gnp-opening |
| $\mathbb{P}_p(Q)$ | $G(n, p)$'nin $Q$ özelliğine sahip olması olasılığı | @sec:gnp-monotone |
| $e_H$, $v_H$ | bir $H$ çizgesinin ayrıtlarının ve köşelerinin sayıları | @sec:gnp-subgraphs |
| $d(H)$ | bir $H$ çizgesinin $e_H / v_H$ yoğunluğu | @sec:gnp-subgraphs |
| $m(H)$ | $H$'nin alt çizgelerinin en büyük yoğunluğu | @sec:gnp-subgraphs |
| $X_H$ | $H$'nin $G(n, p)$ içindeki kopyalarının sayısı | @sec:gnp-subgraphs |
| $\beta(c)$ | $c > 1$ için $1 - \beta = e^{-c\beta}$'nın $(0, 1)$ içindeki kökü | @sec:gnp-giant |
| $G(\mathbb{N}, p)$ | $0, 1, 2, \dots$ köşeleri üzerindeki rastgele çizge | @sec:gnp-beyond |
