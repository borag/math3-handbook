---
title: "Özet"
source: content/G6-riemann-surfaces/09-uniformization/summary.md
source_hash: "867ea062"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathbb{P}^1$, $\mathbb{C}$ ve $\mathbb{D}$ modelleri basit bağlantılıdır ve birbirine biholomorf değildir. $\mathbb{P}^1$'in her otomorfizmasının bir sabit noktası vardır; $\mathbb{C}$'nin sabit noktası olmayan otomorfizmaları ötelemelerdir (@prop:unfm-models).
- Bir alt harmonik fonksiyon, bir diskin sınırında aynı değerleri alan harmonik fonksiyonun altında kalır. Ortalama değer eşitsizliğini küçük çemberler üzerinde test etmek yeter. Alt harmonik fonksiyonlar bir maksimum ilkesini sağlar; maksimumları ve Poisson modifikasyonları alt harmoniktir (@def:unfm-subharmonic, @prop:unfm-maximum, @prop:unfm-max-subharmonic, @prop:unfm-poisson-modification).
- Bir Perron ailesinin zarfı harmoniktir ya da her yerde $\infty$'dur (@def:unfm-perron-family, @thm:unfm-perron). Bu, sınırı iyi olan bir bölgede bir diskin potansiyelini verir (@lem:unfm-domains, @lem:unfm-potential). Bir ızgara üzerinde yöntem, yakınsak bir yinelemedir (@alg:unfm-discrete-perron).
- $X$'in bir Green fonksiyonu ancak ve ancak küçük kesme fonksiyonları yoksa vardır. Küçük kesme fonksiyonları olan bir yüzey üzerinde sınırlı holomorf fonksiyonlar sabittir. Kompakt yüzeylerin, sonlu sayıda noktaları çıkarılınca da, küçük kesme fonksiyonları vardır (@def:unfm-green, @prop:unfm-green-disc, @prop:unfm-compact-no-green, @lem:unfm-liouville, @thm:unfm-green).
- Basit bağlantılı her Riemann yüzeyi $\mathbb{P}^1$, $\mathbb{C}$ ve $\mathbb{D}$'den tam olarak birine biholomorftur. Dönüşüm, varsa Green fonksiyonlarından, yoksa dipol fonksiyonlarından gelir (@thm:unfm-uniformization, @prop:unfm-dipole).
- Her Riemann yüzeyi, bir $M$ modeliyle ve $\Gamma \cong \pi_1(X)$ ile $M/\Gamma$'dır. $\mathbb{P}^1$, $\mathbb{C}$, $\mathbb{C} \setminus \{ 0 \}$ ve simitler dışında model $\mathbb{D}$'dir (@lem:unfm-cover, @thm:unfm-quotients, @def:unfm-hyperbolic-surface, @prop:unfm-list).
- $\lambda \, |dz|$'nin eğriliği $- \Delta \log \lambda / \lambda^2$'dir. Diskin ve yarı düzlemin, bütün otomorfizmaların koruduğu ve hiçbir $\mathbb{D} \to \mathbb{D}$ holomorf dönüşümünün büyütmediği, $K = -1$ olan bir metriği vardır (@def:unfm-conformal-metric, @def:unfm-curvature, @prop:unfm-hyperbolic-metric, @prop:unfm-area, @alg:unfm-hyperbolic-distance). Her Riemann yüzeyinin, sabit eğriliği $1$, $0$ ya da $-1$ olan bir konform metriği vardır (@thm:unfm-curvature-metric).
- İki değeri almayan bir tam fonksiyon sabittir (@thm:unfm-picard).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $H$ | üst yarı düzlem | @sec:unfm-models |
| $u_B$ | $u$'nun $B$ kapalı koordinat diskindeki Poisson modifikasyonu | @sec:unfm-subharmonic |
| $\omega_\Omega$ | bir $D$ diskinin $\Omega$'daki potansiyeli; $\partial D$ üzerindeki değeri $1$, $\partial \Omega$ üzerindeki değeri $0$'dır | @sec:unfm-perron |
| $G_p$ | $p$ kutuplu Green fonksiyonu | @sec:unfm-green |
| $\mathcal{F}_p$ | zarfı $G_p$ olan Perron ailesi | @sec:unfm-green |
| $f_p$ | basit bağlantılı bir yüzeyin, $f_p(p) = 0$ olan ya da $p$'de basit kutbu olan dönüşümü | @sec:unfm-theorem |
| $m_{\mathbb{D}}$ | diskin hiperbolik metriği | @sec:unfm-metrics |
