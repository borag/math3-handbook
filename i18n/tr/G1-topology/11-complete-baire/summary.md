---
title: Özet
source: content/G1-topology/11-complete-baire/summary.md
source_hash: "ed199208"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Tamlık metriğe bağlıdır: $(0, 1)$ ve $\mathbb{R}$ homeomorftur ve yalnızca $\mathbb{R}$ tamdır (@prop:cplt-not-topological). Uyumlu metriklerinden biri tamsa bir uzaya tam metriklenebilir denir (@def:cplt-completely-metrizable); bu durumda uzay bir Baire uzayıdır (@cor:cplt-baire).
- Tam bir metrik uzayın her açık alt kümesi, $d(x, y) + |1/d(x, F) - 1/d(y, F)|$ metriğiyle tam metriklenebilirdir (@thm:cplt-open-subset). Tam metriklenebilir bir uzayın tam metriklenebilir alt uzayları, onun $G_\delta$ kümeleridir (@thm:cplt-alexandrov, @thm:cplt-gdelta-converse). Böylece irrasyonel sayılar tam metriklenebilirdir ve $\mathbb{Q}$ değildir (@thm:cplt-irrationals, @prop:cplt-rationals).
- Polonya uzayı, ayrılabilir ve tam metriklenebilir bir uzaydır (@def:cplt-polish). $\mathcal{N} = \mathbb{N}^{\mathbb{N}}$ uzayının tabanı, hem açık hem kapalı olan $N_s$ silindirleridir (@def:cplt-baire-sequence-space). Sürekli kesirler onu irrasyonel sayılara homeomorf yapar (@thm:cplt-nn-irrationals) ve bu uzaydan boş olmayan her Polonya uzayının üzerine sürekli bir dönüşüm vardır (@thm:cplt-polish-image).
- Yerel kompakt bir Hausdorff uzayı bir Baire uzayıdır (@thm:cplt-baire-lch). Bunun nedeni iç içe geçen kompakt kapanışlardır (@lem:cplt-lch-closures). Bu yüzden boş olmayan, sayılabilir, yerel kompakt bir Hausdorff uzayının bir yalıtılmış noktası vardır (@prop:cplt-countable-lch).
- Düzgün yapı, köşegenin çevresindeki dolaylardan oluşan bir filtredir; bu filtre ters alma altında kapalıdır ve her dolayın bileşke altında bir “yarısı” vardır (@def:cplt-uniform-space, @def:cplt-entourage). Metrikler ve topolojik gruplar düzgün yapılar verir (@prop:cplt-metric-uniform, @prop:cplt-group-uniform). Bir Cauchy filtresinin her dolay için küçük kümeleri vardır. Bir metrik uzayda Cauchy filtreleriyle tamlık, Cauchy dizileriyle tamlıkla aynıdır (@def:cplt-cauchy-filter, @prop:cplt-metric-complete).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{N}$ | dizilerin Baire uzayı, ayrık N uzayının sayılabilir sonsuz sayıda kopyasının çarpımı | @sec:cplt-polish |
| $U[x]$ | (x, y) çiftinin U dolayında olduğu y noktalarının kümesi, U[x] olarak yazılır | @sec:cplt-uniform |
