---
title: "Özet"
source: content/G6-riemann-surfaces/10-fuchsian-groups/summary.md
source_hash: "6d9b94fe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $n$ köşeli bir jeodezik çokgenin alanı, $(n - 2) \pi$'den açılarının toplamı çıkarılarak bulunur (@prop:fuch-triangle-area, @cor:fuch-polygon-area).
- $\operatorname{PSL}(2, \mathbb{R})$'nin bir elemanının eliptik mi, parabolik mi, hiperbolik mi olduğuna iz karar verir. Bir grup ancak ve ancak $H$ üzerinde has süreksiz etki ediyorsa Fuchs grubudur, yani ayrıktır. O zaman sabitleyenleri sonlu devirli gruplardır (@prop:fuch-trace-types, @def:fuch-fuchsian, @thm:fuch-discrete).
- Bir Dirichlet bölgesi dışbükey bir temel bölgedir. Kenar eşleştirmeleri grubu üretir (@def:fuch-dirichlet-domain, @lem:fuch-bisector, @thm:fuch-dirichlet, @def:fuch-side-pairing, @prop:fuch-pairings-generate). Modüler grup için bu, modüler bölgedir ve $S$ ile $T$'yi kullanan bir algoritma her noktayı onun içine taşır (@prop:fuch-modular-domain, @alg:fuch-reduce).
- Kenar eşleştirmesi olan kompakt bir çokgen, her köşe devrinin açı toplamı $\frac{2 \pi}{m}$ biçimindeyse bir temel bölgedir. Bağıntılar devirlerden gelir (@thm:fuch-poincare-polygon). Demek ki her $g \geq 2$ cinsi için yüzeyler ve üçgen grupları vardır (@prop:fuch-triangle-groups).
- $(g; m_1, \dots, m_r; s)$ imzası için alan $2 \pi (2g - 2 + s + \sum (1 - \frac{1}{m_i}))$'dir (@def:fuch-cusp, @def:fuch-signature, @thm:fuch-area). En küçük alan, $(0; 2, 3, 7)$ için $\frac{\pi}{21}$'dir (@prop:fuch-least-area). Demek ki cinsi $g \geq 2$ olan kompakt bir yüzeyin en çok $84(g - 1)$ otomorfizması vardır (@prop:fuch-hurwitz-area).
- $H/\Gamma$ bir Riemann yüzeyidir ve $\Gamma$'nın modüler gruptaki indeksi sonluysa, sivri uçlar eklenince kompakttır (@thm:fuch-quotient, @def:fuch-modular-curve). $X(1)$, $j$ ile $\mathbb{P}^1$'dir (@prop:fuch-j-invariant). $X(\Gamma)$'nın cinsi indeksten, eliptik noktalardan ve sivri uçlardan çıkar (@thm:fuch-genus-formula, @alg:fuch-genus). $X_0(11)$'in cinsi $1$'dir (@prop:fuch-x011).
- Biholomorf dönüşümler farkıyla simitler, $H/\operatorname{PSL}(2, \mathbb{Z})$'nin noktalarıdır (@prop:fuch-moduli-tori). $g \geq 2$ için $3g - 3$ tane bağımsız holomorf kuadratik diferansiyel vardır (@prop:fuch-moduli-count).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Gamma_p$ | $p$'nin $\Gamma$'daki sabitleyeni | @sec:fuch-groups |
| $\Gamma(N)$, $\Gamma_0(N)$ | $N$ düzeyindeki kongrüans grupları | @sec:fuch-groups |
| $D_p$ | $p$ merkezli Dirichlet bölgesi | @sec:fuch-dirichlet |
| $S$, $T$ | $-1/z$ ve $z + 1$ dönüşümleri | @sec:fuch-dirichlet |
| $\Delta(p, q, r)$ | açıları $\frac{\pi}{p}$, $\frac{\pi}{q}$, $\frac{\pi}{r}$ olan üçgen grubu | @sec:fuch-polygon |
| $X(\Gamma)$, $X_0(N)$, $X(N)$ | $\Gamma$, $\Gamma_0(N)$, $\Gamma(N)$ gruplarının modüler eğrileri | @sec:fuch-quotients |
| $\mathcal{M}_g$ | cinsi $g$ olan kompakt Riemann yüzeylerinin modül uzayı | @sec:fuch-moduli |
| $\mathcal{T}_g$ | $g$ cinsinin Teichmüller uzayı | @sec:fuch-moduli |
