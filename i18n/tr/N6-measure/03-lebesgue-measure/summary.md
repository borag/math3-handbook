---
title: Özet
source: content/N6-measure/03-lebesgue-measure/summary.md
source_hash: "aa4ecbcd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Lebesgue dış ölçüsü $m^*(E)$, $E$ kümesinin açık aralıklarla yapılan sayılabilir örtülerinin toplam uzunluklarının infimumudur (@def:omeas-lebesgue-outer). Sayılabilir alt toplamsaldır (@prop:omeas-outer-properties), sayılabilir kümelerde $0$ değerini alır (@prop:omeas-countable-null) ve bir aralığa uzunluğunu verir (@thm:omeas-interval), ama toplamsal değildir.
- Bir dış ölçü (@def:omeas-outer-measure), her test kümesini toplamsal olarak bölen kümeleri tutar, @eq:omeas-caratheodory. Bu kümeler bir $\sigma$-cebir oluşturur ve dış ölçü bu $\sigma$-cebir üzerinde bir ölçüdür. Sıfır ölçülü kümeler bu testi geçer (@thm:omeas-caratheodory, @prop:omeas-null-measurable).
- Lebesgue ölçüsü $m$, ölçülebilir kümelerinin $\sigma$-cebiri $\mathcal{L}$ üzerinde $m^*$ ile aynıdır (@def:omeas-lebesgue-measure). $\mathcal{L}$, Borel kümelerini içerir (@prop:omeas-borel-measurable), öteleme ve genişletme altında değişmezdir (@prop:omeas-translate-line) ve ölçüsü $0$ olan Cantor kümesinin bütün alt kümelerini içerir (@prop:omeas-cantor).
- Her ölçülebilir küme, ölçüsü neredeyse aynı olan bir kapalı küme ile bir açık küme arasında yer alır ve sıfır ölçülü bir küme farkıyla bir Borel kümesidir (@thm:omeas-regularity, @cor:omeas-borel-modulo-null).
- Bir ön ölçü bir ölçüye genişler. Ön ölçü $\sigma$-sonlu ise bu genişleme tektir (@thm:omeas-extension). Dolayısıyla $m$, aralıklara uzunluklarını veren Borel kümeleri üzerindeki tek ölçüdür (@cor:omeas-length-unique).
- Artan ve sağdan sürekli her $F$ için $\mu_F((a, b]) = F(b) - F(a)$ koşulunu sağlayan tek bir Borel ölçüsü $\mu_F$ vardır (@thm:omeas-stieltjes). $F$'nin sıçramaları atomlar verir. Cantor fonksiyonu ise atomu olmayan ve sıfır ölçülü bir küme üzerinde yaşayan bir ölçü verir (@prop:omeas-cantor-measure).
- $\mathbb{R}^n$ içinde kutularla yapılan örtüler, her kutu için $m_n(B) = \operatorname{vol}(B)$ olan Lebesgue ölçüsü $m_n$'yi verir (@prop:omeas-box). Bu ölçü Jordan içeriğiyle uyuşur (@prop:omeas-jordan), genişletmeler altında $|r|^n$ ile ölçeklenir (@prop:omeas-dilation) ve $m_n([0, 1]^n) = 1$ olan, öteleme altında değişmez tek Borel ölçüsüdür (@thm:omeas-translation-unique).
- $[0, 1]$ üzerinde düzgün olasılık vardır ve tektir. Her dağılım fonksiyonu $\mathbb{R}$ üzerinde tek bir olasılığa aittir (@cor:omeas-cdf-exists). Kantil fonksiyonu da $(0, 1)$ üzerindeki Lebesgue ölçüsünü bu olasılığa taşır (@prop:omeas-quantile).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $m^*(E)$ | gerçek sayılardan oluşan bir $E$ kümesinin Lebesgue dış ölçüsü | @sec:omeas-outer |
| $\mu^*(E)$ | bir $E$ kümesinin bir dış ölçüsü | @sec:omeas-caratheodory |
| $\mathcal{M}_{\mu^*}$ | $\mu^*$ için Carathéodory ölçülebilir kümelerin $\sigma$-cebiri | @sec:omeas-caratheodory |
| $\mathcal{L}$ | doğrunun Lebesgue ölçülebilir kümelerinin $\sigma$-cebiri | @sec:omeas-lebesgue |
| $\mu_F$ | artan ve sağdan sürekli bir $F$ için Lebesgue-Stieltjes ölçüsü | @sec:omeas-stieltjes |
| $m_n(E)$ | $\mathbb{R}^n$ içindeki bir $E$ kümesinin Lebesgue ölçüsü | @sec:omeas-rn |
