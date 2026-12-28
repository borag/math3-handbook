---
title: Özet
source: content/P7-mathematical-statistics/01-models-sufficiency/summary.md
source_hash: "229a7a9b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Baskın ölçülü bir modelin, dağılımlarının sayılabilir bir karışımı olan ve sıfır kümeleri modelinkilerle aynı olan bir $P^*$ ölçüsü vardır (@lem:smod-halmos-savage).
- $T$ verildiğinde $X$'in dağılımını bütün $\theta$ değerleri için aynı çekirdek veriyorsa $T$ yeterlidir (@def:smod-sufficient). O zaman $T$ ve rastgele bir sayı yeni bir örneklem üretir (@prop:smod-simulate).
- Yoğunluklar için bu, $p_\theta = g_\theta(T) \, h$ demektir (@thm:smod-factorization).
- Yoğunlukların oranları minimal yeterli bir istatistik verir ve $\mathbb{R}^m$'nin bir Borel kümesi üzerindeki baskın ölçülü her modelin böyle bir istatistiği vardır (@thm:smod-minimal-ratio, @prop:smod-minimal-exists).
- Bir üstel ailede $\nabla A(\eta) = E_\eta T$ ve $\nabla^2 A(\eta) = \operatorname{Cov}_\eta T$ olur; tam rankta ortalama dönüşümü $\Xi$'nin iç noktaları üzerinde birebirdir (@thm:smod-cumulants).
- Parametrelerin açık bir kümesi $T$'yi tam yapar (@thm:smod-full-rank-complete). Yoğunluğu olan bütün dağılımlar için sıralanmış örneklem tamdır (@thm:smod-order-complete).
- Yeterli ve sınırlı tam bir istatistik minimaldir (@thm:smod-bahadur) ve her yardımcı istatistikten bağımsızdır (@thm:smod-basu).
- $T$ verildiğinde $U$'nun dağılımının tek bir $\theta$ parametresi vardır ve $\zeta$'yı içermez (@thm:smod-conditional-family).
- En çok olabilirlik kestirimi ancak ve ancak $\bar t$ dışbükey desteğin bir iç noktası ise vardır ve $\nabla A(\eta) = \bar t$ denklemini çözer (@prop:smod-mle).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $P^*$ | $\sum_j 2^{-j} P_{\theta_j}$ karışımı | @sec:smod-models |
| $P_\theta^T$ | $T$'nin $P_\theta$ altındaki dağılımı | @sec:smod-sufficiency |
| $\kappa(t, B)$ | $T = t$ verildiğinde $X$'in dağılımı | @sec:smod-sufficiency |
| $\Xi$ | doğal parametre uzayı; içi $\Xi^\circ$ | @sec:smod-exponential |
| $A(\eta)$ | log-normalleştirici | @sec:smod-exponential |
| $K$ | $T$'nin dışbükey desteği | @sec:smod-computing |
