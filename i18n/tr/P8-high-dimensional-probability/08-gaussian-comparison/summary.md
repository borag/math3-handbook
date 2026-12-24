---
title: Özet
source: content/P8-high-dimensional-probability/08-gaussian-comparison/summary.md
source_hash: "f45f2755"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Merkezlenmiş bir Gauss vektörü bir $\langle g, t_i \rangle$ ailesidir ve maksimumunun beklenen değeri yalnızca $d(s, t) = \lVert X_s - X_t \rVert_{L^2}$ kanonik metriğine bağlıdır (@def:gcp-canonical-metric).
- $Z_u = \sqrt u \, X + \sqrt{1-u} \; Y$ yolu boyunca $\mathbb{E} f(Z_u)$ ifadesinin türevi $\frac12 \sum_{i,j} (\Sigma^X_{ij} - \Sigma^Y_{ij}) \, \mathbb{E} \, \partial_i \partial_j f(Z_u)$ olur (@lem:gcp-interpolation).
- Daha küçük uzaklıklar daha küçük bir maksimum verir: varyanslar aynıysa dağılım anlamında (@thm:gcp-slepian), beklenen değer anlamında ise her zaman (@thm:gcp-sudakov-fernique).
- Maksimumların minimumları için bir satırın içindeki uzaklıklar ile iki satır arasındaki uzaklıklar zıt yönlerde etki eder (@thm:gcp-gordon).
- $m \ge n$ için $\sqrt m - \sqrt n \le \mathbb{E} s_n(G) \le \mathbb{E} s_1(G) \le \sqrt m + \sqrt n$ olur ve kuyruklar $e^{-\tau^2/2}$ biçimindedir (@thm:gcp-gaussian-matrix).
- Her $\varepsilon > 0$ için $\mathbb{E} \sup_t X_t \ge c \, \varepsilon \sqrt{\log N(T, d, \varepsilon)}$ olur (@thm:gcp-sudakov).
- $V$ tepe noktası olan ve çapı en çok $1$ olan bir politop için her boyutta $N(K, \varepsilon) \le V^{\lceil 1/\varepsilon^2 \rceil}$ olur (@lem:gcp-maurey).
- $w(T) < a_m$ ise $m \times n$ boyutlu bir Gauss matrisinin çekirdeği, $e^{-(a_m - w(T))^2/2}$ kadar bir olasılık dışında, küre üzerindeki kapalı bir $T$ kümesiyle kesişmez (@thm:gcp-escape).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $d(s, t)$ | bir sürecin kanonik metriği, $X$ süreci için $d_X$ | @sec:gcp-opening |
| $Z_u$ | $Y$'den $X$'e giden yol, $0 \le u \le 1$ | @sec:gcp-interpolation |
| $F_\beta$ | pürüzsüz maksimum, $\frac1\beta \log \sum_i e^{\beta x_i}$ | @sec:gcp-sudakov-fernique |
| $a_k$ | $\mathbb{R}^k$ içindeki standart bir Gauss vektörünün ortalama uzunluğu | @sec:gcp-matrices |
| $w(T)$ | $T$'nin Gauss genişliği | @sec:gcp-width |
