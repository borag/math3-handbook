---
title: Özet
source: content/P8-high-dimensional-probability/05-entropy-method/summary.md
source_hash: "586c0810"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bağımsız değişkenlerin bir fonksiyonu için $\operatorname{Var} Z \le \sum \mathbb{E} \operatorname{Var}^{(i)} Z$ olur (@thm:lsi-efron-stein). Gauss uzayında bu, $\operatorname{Var} f(g) \le \mathbb{E} \lvert \nabla f(g) \rvert^2$ hâlini alır (@thm:lsi-poincare).
- $\operatorname{Ent}(Y) = \mathbb{E}[Y \log Y] - \mathbb{E}Y \log \mathbb{E}Y$ entropisinin bir dual formülü vardır (@thm:lsi-entropy-dual) ve entropi ayrıca en çok koordinatlar üzerindeki toplam kadardır (@thm:lsi-tensorization).
- Göreli entropi toplam varyasyonu denetler: $d_{TV}(\nu, \mu)^2 \le \frac12 D(\nu \Vert \mu)$ (@thm:lsi-pinsker).
- $\operatorname{Ent}(f(g)^2) \le 2 \, \mathbb{E}\lvert \nabla f(g) \rvert^2$ (@thm:lsi-gauss); bunun küp için de bir biçimi vardır (@thm:lsi-cube).
- Gauss uzayında $L$-Lipschitz bir $f$ için her bir kuyruk en çok $e^{-t^2/(2L^2)}$ olur (@thm:lsi-herbst). $c_i$ ile sınırlı farklar için sınır $e^{-2t^2/\sum c_i^2}$ olur (@thm:lsi-bounded-differences).
- Ortalaması $m$ olan kendini sınırlayan bir fonksiyon, ortalaması $m$ olan bir Poisson değişkeninin kuyruk sınırlarını sağlar (@thm:lsi-self-bounding).
- Bütün $\nu$ için geçerli bir $W_1(\nu, \mu)^2 \le 2v D(\nu \Vert \mu)$ sınırı, $1$-Lipschitz fonksiyonlar için $e^{-t^2/(2v)}$ kuyruklarını verir (@prop:lsi-transport-concentration). Bu sınır, çarpımlar ve ağırlıklı Hamming uzaklıkları için geçerlidir (@thm:lsi-marton).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{E}^{(i)}$, $\operatorname{Var}^{(i)}$, $\operatorname{Ent}^{(i)}$ | $X_i$ koordinatı üzerinden ortalama, varyans ve entropi | @sec:lsi-opening |
| $\varepsilon^{(i)}$ | $i$-inci işareti ters çevrilmiş $\varepsilon$ | @sec:lsi-poincare |
| $\operatorname{Ent}(Y)$, $\operatorname{Ent}_\mu(h)$ | entropi fonksiyoneli | @sec:lsi-entropy |
| $D(\nu \Vert \mu)$ | $\nu$'nün $\mu$'ye göre Kullback-Leibler ıraksaması ya da göreli entropi | @sec:lsi-relative |
| $h(u)$ | $u \ge -1$ için $(1 + u)\log(1 + u) - u$ | @sec:lsi-self-bounding |
| $W_1$, $W_2$ | uzaklık ve uzaklığın karesi için en küçük maliyetler | @sec:lsi-transport |
