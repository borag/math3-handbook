---
title: Özet
source: content/G1-topology/07-urysohn-tietze/summary.md
source_hash: "5664805c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir metrik uzayda $d(x, A)/(d(x, A) + d(x, B))$ fonksiyonunun $\{ g < r \}$ kümeleri iç içe açık kümelerdir. $[0, 1]$ aralığının yoğun bir alt kümesiyle indislenen ve $r < s$ için $\overline{U_r} \subseteq U_s$ koşulunu sağlayan her açık küme ailesi sürekli bir fonksiyon tanımlar (@lem:ury-family).
- Urysohn lemması: normal bir uzayın ayrık iki kapalı kümesi için, birinin üzerinde $0$, ötekinin üzerinde $1$ olan sürekli bir $X \to [0, 1]$ fonksiyonu vardır (@thm:ury-urysohn). İspat, normallik yardımıyla dyadik rasyonel sayılar için açık kümeler seçer. Böyle fonksiyonları olan bir $T_1$ uzayı normaldir (@prop:ury-converse).
- Bir piksel ızgarasında dyadik kurulum, kümeler arasındaki boşlukla belirlenen bir derinliğe kadar bir program olarak çalışır (@alg:ury-dyadic).
- Tietze teoremi: normal bir uzayın kapalı bir kümesinden $[-1, 1]$ aralığına giden sürekli bir fonksiyon, aynı sınırlarla bütün uzaya genişletilebilir (@thm:ury-tietze). İspat, sınırları her adımda $\tfrac23$ ile çarpılan Urysohn fonksiyonlarını toplar. $\mathbb{R}$ içine ve $(-1, 1)$ içine giden fonksiyonlar da genişletilebilir (@thm:ury-tietze-unbounded).
- Bir fonksiyonun desteği, fonksiyonun $0$ olmadığı kümenin kapanışıdır (@def:ury-support). Normal bir uzayın sonlu bir açık örtüsü daraltılabilir (@lem:ury-shrinking) ve bu örtüye bağlı bir birimin ayrışımı vardır (@def:ury-partition-of-unity, @thm:ury-partition).
- Topolojik manifold, $\mathbb{R}^n$'nin açık kümeleri üzerine haritaları olan, Hausdorff ve ikinci sayılabilir bir uzaydır (@def:ury-manifold). Kompakt bir manifold, bir $\mathbb{R}^N$ içine gömülür (@thm:ury-manifold-embedding).
- Tam regüler uzay, noktaları kapalı kümelerden fonksiyonlarla ayırır (@def:ury-completely-regular). Normal uzay tam regülerdir, tam regüler uzay da regülerdir. Tam regülerlik alt uzaylara ve çarpımlara geçer (@prop:ury-hierarchy). Tam regüler uzaylar, $[0, 1]^J$ küplerinin alt uzaylarıdır (@thm:ury-cube-embedding).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{supp} f$ | $f$ fonksiyonunun desteği | @sec:ury-partitions |
