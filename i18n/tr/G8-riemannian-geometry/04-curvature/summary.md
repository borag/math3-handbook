---
title: "Özet"
source: content/G8-riemannian-geometry/04-curvature/summary.md
source_hash: "95553702"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $g$'nin bir noktadaki ikinci türevlerinden, hiçbir koordinatın yok etmediği $\frac{1}{12} n^2(n^2-1)$ sayı kalır. Bunlar, @prop:rcur-symmetries içindeki simetrileri taşıyan $R$'nin bileşenleridir (@prop:rcur-dimension).
- $R = 0$ ancak ve ancak $M$, $\mathbb{R}^n$'ye yerel olarak izometrik ise geçerlidir (@thm:rcur-flat).
- Kesit eğrilikleri $R$'yi belirler (@prop:rcur-sectional-determines). $S^n$, $\mathbb{R}^n$ ve $\mathbb{H}^n$ uzayları için sırasıyla $K = 1$, $0$ ve $-1$'dir (@ex:rcur-models).
- $\operatorname{Ric}$ ve $\operatorname{scal}$, $R$'nin izleridir ve $\operatorname{div} \operatorname{Ric} = \frac{1}{2} d \operatorname{scal}$'dir (@thm:rcur-bianchi). $n \ge 3$ için yalnızca noktaya bağlı olan eğrilik sabittir (@thm:rcur-schur). $R = P \odot g + W$'dir (@prop:rcur-decomposition).
- Normal koordinatlarda $g_{ij} = \delta_{ij} - \frac{1}{3} R_{iklj} x^k x^l + O(|x|^3)$'tür (@thm:rcur-normal-expansion). Küçük yuvarların hacim oranı $1 - \frac{\operatorname{scal}}{6(n+2)} r^2 + O(r^4)$'tür (@cor:rcur-small-balls).
- $K_M = K_N + \langle \mathrm{II}(u, u), \mathrm{II}(v, v) \rangle - |\mathrm{II}(u, v)|^2$'dir (@thm:rcur-gauss-codazzi). $K(\sigma)$, $\exp_p(\sigma)$'nın $p$'deki Gauss eğriliğidir (@cor:rcur-riemann-meaning).
- $\Omega = d\omega + \omega \wedge \omega$, $K$'yi bir çatıda hesaplar (@thm:rcur-cartan-second), örneğin $dr^2 + f^2 g_N$ için (@prop:rcur-warped). $e^{2u} g$ için bkz. @prop:rcur-conformal.
- İki yanlı değişmez metrikler için $K = \frac{1}{4} |[X, Y]|^2$'dir (@prop:rcur-biinvariant). Bir Riemann batırması yatay düzlemlerin eğriliğini düşürmez (@thm:rcur-oneill). $\mathbb{C}P^n$ için $K$, $1$'den $4$'e kadardır (@cor:rcur-cpn).
- Kompakt bir yüzey üzerindeki her metrik için $\int_M K \, dA = 2\pi \chi(M)$'dir (@thm:rcur-gauss-bonnet).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $R(X, Y, Z, W)$ | bir $4$-doğrusal form olarak eğrilik tensörü | @sec:rcur-tensor |
| $R_{ijkl}$ | onun bir haritadaki bileşenleri | @sec:rcur-tensor |
| $K(\sigma)$ | $\sigma$ düzleminin kesit eğriliği | @sec:rcur-sectional |
| $\operatorname{Ric}$ | Ricci eğriliği | @sec:rcur-ricci |
| $\operatorname{scal}$ | skaler eğrilik | @sec:rcur-ricci |
| $h \odot k$ | iki simetrik formdan @eq:rcur-odot ile verilen form | @sec:rcur-ricci |
| $W$ | Weyl eğrilik tensörü | @sec:rcur-ricci |
| $\mathrm{II}(X, Y)$ | ikinci temel form | @sec:rcur-submanifolds |
| $\vec{H}$ | ortalama eğrilik vektörü | @sec:rcur-submanifolds |
