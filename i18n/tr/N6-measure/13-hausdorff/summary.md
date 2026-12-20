---
title: Özet
source: content/N6-measure/13-hausdorff/summary.md
source_hash: "9b2a27b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir metrik uzay üzerindeki dış ölçü, pozitif uzaklıktaki kümeler üzerinde toplamsal ise metriktir (@def:haus-metric-outer). O zaman her Borel kümesi Carathéodory testini geçer (@thm:haus-metric-borel).
- $\mathcal{H}^s(E)$ Hausdorff ölçüsü, $E$ kümesinin δ-örtüleri üzerindeki en küçük $\sum_j (\operatorname{diam} U_j)^s$ toplamlarının $\delta \to 0$ iken limitidir (@def:haus-measure). Bu bir metrik dış ölçüdür, dolayısıyla Borel kümeleri üzerinde bir ölçüdür (@thm:haus-properties). $\mathcal{H}^0$ sayma ölçüsüdür (@prop:haus-counting).
- $L$ sabitli bir Lipschitz dönüşümü $\mathcal{H}^s$ değerini en çok $L^s$ ile çarpar, bir izometri onu korur ve oranı $r$ olan bir benzerlik onu $r^s$ ile çarpar (@prop:haus-lipschitz, @prop:haus-scaling). $\mathbb{R}$ üzerinde $\mathcal{H}^1 = m^*$ olur. Öklid $\mathbb{R}^n$ uzayında $1 \le \kappa_n \le n^{n/2}$ olmak üzere $\mathcal{H}^n = \kappa_n m_n$ olur (@prop:haus-lebesgue-line). Aslında $\kappa_n = 2^n/\alpha_n$ olur, bunu ispatsız veriyoruz. $d_\infty$ uzaklığıyla $\mathcal{H}^n = m_n$ olur.
- $\mathcal{H}^s(E)$, $s$'nin tek bir değerinde $\infty$'dan $0$'a sıçrar. Bu değere Hausdorff boyutu denir (@thm:haus-jump, @def:haus-dimension). Hausdorff boyutu monotondur, sayılabilir birleşimler altında kararlıdır ve Lipschitz dönüşümleriyle artmaz (@prop:haus-countable-stability). Sayılabilir kümelerin boyutu $0$'dır, $\mathbb{R}^n$ içindeki boş olmayan açık kümelerin boyutu $n$'dir. Türevi hiçbir yerde sıfır olmayan $C^1$ sınıfı eğrilerin boyutu $1$'dir (@ex:haus-dimension-examples).
- $r_i$ oranlarının benzerlik boyutu, $\sum_i r_i^s = 1$ denkleminin $s$ kökündür (@def:haus-similarity-dimension, @alg:haus-similarity). Benzerliklerin çekicisi $F$ için $\mathcal{H}^s(F) \le (\operatorname{diam} F)^s$ olur. Açık küme koşulu altında $\dim_H F = s$ olur, bunu ispatsız veriyoruz (@thm:haus-self-similar).
- Kütle dağılımı ilkesi alt sınırlar verir (@thm:haus-mass-distribution). Cantor ölçüsüyle birlikte $s = \log 2/\log 3$ için $\frac12 \le \mathcal{H}^s(C) \le 1$ sonucunu verir (@prop:haus-cantor).
- Kutu sayma boyutu, kenarı $\delta$ olan tek bir ızgaranın bir kümeyle kesişen küplerini sayar (@def:haus-box-dimension) ve $\dim_H \le \underline{\dim}_B \le \overline{\dim}_B$ olur (@thm:haus-box-compare). $[0, 1]$ içindeki rasyonel sayıların kutu sayma boyutu $1$, Hausdorff boyutu $0$'dır. Oranları eşit olan ve açık küme koşulunu sağlayan kendine benzer bir küme için ikisi eşittir ve log-log doğrusunun eğimi onları tahmin eder (@alg:haus-box-count).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{diam} A$, $\operatorname{dist}(A, B)$ | bir kümenin çapı ve iki küme arasındaki uzaklık | @sec:haus-metric-outer |
| $\mathcal{H}^s_\delta$, $\mathcal{H}^s$ | çapı en çok $\delta$ olan örtülerle Hausdorff toplamları ve $s$ boyutlu Hausdorff ölçüsü | @sec:haus-measure |
| $\alpha_n$, $\kappa_n$ | $\mathbb{R}^n$ birim yuvarının hacmi ve $\mathcal{H}^n = \kappa_n m_n$ eşitliğindeki sabit | @sec:haus-measure |
| $m_n(E)$ | $E \subseteq \mathbb{R}^n$ kümesinin Lebesgue ölçüsü, Bölüm 3'ten | @sec:haus-measure |
| $\dim_H E$ | $E$ kümesinin Hausdorff boyutu | @sec:haus-dimension |
| $\varphi(s)$ | oranların kuvvetlerinin $\sum_i r_i^s$ toplamı | @sec:haus-self-similar |
| $\mu_c$ | dağılım fonksiyonu Cantor fonksiyonu $c$ olan Cantor ölçüsü | @sec:haus-self-similar |
| $N_\delta(E)$ | $E$ ile kesişen, kenarı $\delta$ olan ızgara küplerinin sayısı | @sec:haus-box |
| $\underline{\dim}_B E$, $\overline{\dim}_B E$, $\dim_B E$ | alt, üst ve sade kutu sayma boyutları | @sec:haus-box |
