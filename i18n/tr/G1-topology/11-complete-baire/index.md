---
title: Tam metrik uzaylar ve Baire kategori teoremi
source: content/G1-topology/11-complete-baire/index.md
source_hash: "afc0deef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N3, tam metrik uzaylar için Baire kategori teoremini ispatladı. Tamlık bir metriğin özelliğidir ve bir topolojik uzayın uyumlu birçok metriği vardır. Bu bölüm iki soru soruyor: hangi uzayların tam bir uyumlu metriği vardır ve hangi topolojik uzaylarda Baire teoreminin sonucu geçerlidir. Cevaplar bizi Polonya uzaylarına, yani betimleyici küme teorisinin uzaylarına götürür. Bunların modeli, bütün doğal sayı dizilerinin uzayıdır. Bu uzay, her noktasının sonsuz bir dal olduğu bir ağaçtır (@fig:cplt-opening).

::: figure fig:cplt-opening {fig=g1-cplt-opening width=0.9}
Doğal sayıların sonlu dizilerinin ağacı. Her $s$ düğümünün $s0, s1, s2, \dots$ çocukları vardır ve resim bunlardan yalnızca bazılarını gösterir. Kökten başlayan sonsuz bir yol, örneğin kalın çizilen $1, 0, 2, \dots$ yolu, $\mathbb{N}^{\mathbb{N}}$ uzayının bir $x$ noktasıdır. Yolları $s = (1, 0)$ düğümünden geçen noktalar bir $N_s$ açık kümesi oluşturur.
:::

Kısım 1 tamlığın topolojik bir özellik olmadığını gösterir ve tam metriklenebilir uzaylara ad verir. Kısım 2 bunları tam bir uzayın alt uzayları arasında bulur: bunlar $G_\delta$ kümeleridir. Kısım 3 Polonya uzaylarını tanıtır ve her birinin $\mathbb{N}^{\mathbb{N}}$ uzayının sürekli bir görüntüsü olduğunu gösterir. Kısım 4 Baire teoremini, metriklenebilir olması gerekmeyen yerel kompakt Hausdorff uzayları için ispatlar. Kısım 5, Cauchy dizilerinin metrik olmadan anlam kazandığı yapıyı, yani düzgün uzayı verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- homeomorf iki metrik uzayın tamlık bakımından farklı olabileceğini göstermek ve bir uzayın tam metriklenebilir olup olmadığına karar vermek;
- tam bir metrik uzayın tam metriklenebilir alt uzaylarının onun $G_\delta$ kümeleri olduğunu ispatlamak;
- $\mathbb{N}^{\mathbb{N}}$ uzayı, silindirleri ve ağacıyla çalışmak ve onu her Polonya uzayının üzerine bir dönüşümle göndermek;
- Baire kategori teoremini yerel kompakt Hausdorff uzayları için ispatlamak ve metrik uzaylar dışında kullanmak;
- düzgün uzayları, dolayları ve Cauchy filtrelerini tanımlamak ve bir metrik uzayın ve bir topolojik grubun düzgün yapısını bulmak.

## Ön koşullar

N3'ten tam metrik uzayları, Cantor kesişim teoremini ve Baire kategori teoremini bilmeniz gerekir (@def:cmpl-complete, @thm:cmpl-cantor-intersection, @thm:baire-category, @def:baire-space, @def:baire-g-delta, @prop:baire-rationals). Bölüm 5, 6 ve 10'dan yerel kompaktlığı, tek nokta kompaktlaştırmasını, regülerliği ve metriklenebilirliği bilmeniz gerekir (@def:tcpt-locally-compact, @thm:tcpt-one-point, @thm:sax-compact-normal, @def:metz-metrizable, @thm:metz-countable-product). Kısım 5, Bölüm 8'deki filtreleri ve Bölüm 3'teki topolojik grupları kullanır (@def:fil-filter-limit, @def:spq-topological-group).
