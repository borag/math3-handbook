---
title: "Özet"
source: content/G12-lie-groups/05-haar-measure/summary.md
source_hash: "4abd2590"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Her Lie grubunun, bir sol değişmez formla verilen bir sol Haar ölçüsü vardır ve bu ölçü bir çarpan farkıyla biriciktir (@thm:lhaa-haar).
- $\Delta_G(g) = |\det\operatorname{Ad}(g^{-1})|$ sol ile sağı karşılaştırır (@prop:lhaa-modular). Kompakt gruplar, yarı basit gruplar, bağlantılı nilpotent gruplar ve ayrık gruplar unimodülerdir (@prop:lhaa-unimodular).
- Birinci tür koordinatlarda yoğunluk, $\beta(z) = (1 - e^{-z})/z$ olmak üzere $|\det\beta(\operatorname{ad} X)|$'tir (@prop:lhaa-exp-density).
- $G/H$'nin ancak ve ancak $H$ üzerinde $\Delta_G = \Delta_H$ ise değişmez bir ölçüsü vardır. O zaman $\int_G = \int_{G/H}\int_H$'dir (@thm:lhaa-quotient-measure).
- Kompakt bir grubun bir temsilinin değişmez bir iç çarpımı vardır (@thm:lhaa-averaging) ve bu temsil indirgenemez temsillerin bir toplamıdır (@cor:lhaa-complete-reducibility). Kompakt bir matris grubu, ortogonal matrislerden oluşan bir gruba eşleniktir (@prop:lhaa-orthogonal).
- Kompakt grupların cebirleri, değişmez bir iç çarpımı olan cebirlerdir: bir merkez artı Killing formu negatif tanımlı olan bir ideal (@thm:lhaa-compact-algebra).
- Normal elemanlar üzerinde Gram-Schmidt yöntemi $\mu_{O(n)}$'yi verir (@prop:lhaa-qr), bir yansımalar zinciri de aynısını verir (@alg:lhaa-subgroup). $\mathbb{R}^4$'teki normal bir vektör rastgele bir dönme verir (@alg:lhaa-random-rotation).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $R(\mathbf{n}, \theta)$ | $\mathbf{n}$ çevresinde $\theta$ açılı dönme | @sec:lhaa-opening |
| $\lvert\omega\rvert$ | en yüksek dereceli bir $\omega$ formunun ölçüsü | @sec:lhaa-existence |
| $\mu_G$, $dg$ | $G$ üzerinde bir sol Haar ölçüsü | @sec:lhaa-existence |
| $\Delta_G$ | $G$'nin modüler fonksiyonu | @sec:lhaa-modular |
| $j(X)$ | birinci tür koordinatlarda $\mu_G$'nin yoğunluğu | @sec:lhaa-formulas |
| $f^H$ | $f$'nin $gH$ yan kümeleri üzerindeki integrali | @sec:lhaa-quotients |
| $\ell(p, \varphi)$ | $x_1\cos\varphi + x_2\sin\varphi = p$ doğrusu | @sec:lhaa-quotients |
| $V^G$ | $G$'nin bir $V$ temsilinin değişmez vektörleri | @sec:lhaa-averaging |
