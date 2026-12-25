---
title: Özet
source: content/F9-forcing/07-chain-conditions/summary.md
source_hash: "8649501a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathbb{P}$, $\theta$-cc'ye sahipse ve $\theta$ düzenliyse, her yeni fonksiyonun $M$ içinde, büyüklüğü $\theta$'dan küçük kümelerden oluşan bir örtüsü vardır (@lem:pcar-approximation). Böylece $\theta$'dan başlayarak kardinaller ve kofinaliteler korunur (@thm:pcar-cc).
- Bütün $\alpha < \theta$ için $|\alpha|^{<\kappa} < \theta$ olsun; burada $\theta > \kappa$ düzenlidir. O zaman büyüklüğü $\kappa$'dan küçük olan $\theta$ tane küme, büyüklüğü $\theta$ olan bir Δ-sistemi içerir (@thm:pcar-delta-system). Böylece $\operatorname{Fn}(I, J, \kappa)$, $(|J|^{<\kappa})^+$-cc'ye sahiptir (@cor:pcar-fn).
- $\kappa$-kapalı bir kısmi sıralı küme, $\kappa$'nın altındaki ordinaller üzerinde yeni fonksiyon eklemez ve $\kappa$'ya kadar, $\kappa$ dahil, kardinalleri korur (@thm:pcar-closed). Bunun için kısmi sıralı kümenin $\kappa$-dağılmalı olması yeterlidir (@prop:pcar-distributive).
- $2^{<\kappa} = \kappa$ ve $\lambda^\kappa = \lambda$ ise $\operatorname{Fn}(\lambda \times \kappa, 2, \kappa)$, $2^\kappa = \lambda$ eşitliğini sağlatır ve bütün kardinalleri korur (@thm:pcar-add-subsets).
- $\mathbb{P} \times \mathbb{Q}$ ile zorlamak, hangi sırayla olursa olsun, önce $M$ üzerinde $\mathbb{P}$ ile, sonra $M[G]$ üzerinde $\mathbb{Q}$ ile zorlamakla aynıdır (@thm:pcar-product).
- Knaster özelliği sonlu çarpımlar altında korunur (@prop:pcar-knaster). Sayılabilir zincir koşulu ise korunmaz: normal bir Suslin ağacının karesi bu koşulu sağlamaz (@prop:pcar-suslin-square).
- GCH altında $\lambda$'nın $\kappa$'ya çökertilmesi, $\kappa$'nın üstündeki, $\lambda$'ya ya da $\lambda^+$'ya kadar olan kardinalleri (bu uç dahil) ortadan kaldırır (@prop:pcar-collapse). Lévy çökertmesi, erişilemez bir $\theta$'yı $\kappa$'nın ardılı yapar (@thm:pcar-levy-collapse).
- Sayılabilir alt modeller için ana koşullar varsa bir kısmi sıralı küme hastır (@def:pcar-proper). Sayılabilir zincir koşulunu sağlayan kısmi sıralı kümeler ve $\sigma$-kapalı kısmi sıralı kümeler hastır; has kısmi sıralı kümeler de $\omega_1$'i ve $\omega_1$'in durağan alt kümelerini korur (@thm:pcar-proper).
- Durağan bir $S \subseteq \omega_1$ için $\mathbb{C}_S$ kısmi sıralı kümesi, $S$'nin içinde bir club ekler ve yeni gerçek sayı eklemez (@thm:pcar-club-shooting).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\theta$-cc | her antizincirin büyüklüğü $\theta$'dan küçüktür | @sec:pcar-chain-condition |
| $\lambda^{<\kappa}$ | $\mu < \kappa$ kardinalleri için $\lambda^\mu$ değerlerinin en küçük üst sınırı | @sec:pcar-delta-system |
| $\mathbb{P} \times \mathbb{Q}$ | iki kısmi sıralı kümenin çarpımı | @sec:pcar-product |
| $G \times H$ | bir çarpım üzerinde, iki parçasıyla verilen jenerik filtre | @sec:pcar-product |
| $\mathbb{P}_T$ | kısmi sıralı küme olarak bir $T$ ağacı; daha yüksekteki düğümler daha güçlüdür | @sec:pcar-knaster |
| $\operatorname{Col}(\kappa, {<}\theta)$ | $\theta$'nın altındaki bütün ordinallerin $\kappa$'ya Lévy çökertmesi | @sec:pcar-collapse |
| $\delta_X$ | sayılabilir bir elemanter alt model $X$ için $X \cap \omega_1$ ordinali | @sec:pcar-proper |
| $\mathbb{C}_S$ | $S$'nin, maksimumu olan sayılabilir kapalı alt kümelerinin kısmi sıralı kümesi | @sec:pcar-proper |
