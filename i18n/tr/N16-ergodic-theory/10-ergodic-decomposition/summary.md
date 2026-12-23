---
title: "Özet"
source: content/N16-ergodic-theory/10-ergodic-decomposition/summary.md
source_hash: "0f91a960"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Standart bir uzayda, tersinir bir sistemin değişmez σ-cebirleri, sıfır ölçülü kümeler farkıyla, tersinir çarpanlarının σ-cebirleridir. Değişmez bir σ-cebir üzerindeki koşullu beklenen değer $T$ ile değişmelidir.
- Standart bir uzaydaki her $\mathcal{Y}$ σ-cebiri için $\int f \, d\mu_x = \mathbb{E}[f \mid \mathcal{Y}](x)$ olan $\mu_x$ ölçüleri vardır. Bunlar hemen her yerde biriciktir ve $\mathcal{Y}$ değişmez ve $T$ tersinir ise $T_*\mu_x = \mu_{Tx}$'tir.
- $\mathcal{Y} = \mathcal{I}$ için hemen hemen her $\mu_x$ değişmez ve ergodiktir. Demek ki $\mu$, yalnız bir biçimde, ergodik ölçülerin bir ortalamasıdır.
- $\mu \times_{\mathcal{Y}} \mu$ aynı lif üzerinde iki bağımsız nokta seçer. $f(x) \, g(x')$'nün integrali $\int \mathbb{E}[f \mid \mathcal{Y}] \, \mathbb{E}[g \mid \mathcal{Y}] \, d\mu$'dür.
- Birim dönüşüm her ergodik sistemden, ayrık spektrum da zayıf karıştırmadan ayrışıktır.
- $\mathbb{E}[f \overline{g} \mid \mathcal{Y}]$, skalerleri çarpanın fonksiyonları olan bir iç çarpımdır. $H * f$ evrişimi her lif üzerinde bir matristir.

| $\mathcal{Y}$ σ-cebiri | $\mu_x$ koşullu ölçüsü | $\mu \times_{\mathcal{Y}} \mu$ |
| --- | --- | --- |
| $\{\emptyset, X\}$ | $\mu$ | $\mu \times \mu$ |
| pozitif ölçülü $A_i$ kümelerine bir bölüntü | $x \in A_i$ için $\mu(\,\cdot \mid A_i)$ | $\sum_i \mu(A_i) \, \mu(\,\cdot \mid A_i)^2$ |
| simidin birinci koordinatı | $\delta_x \times m$ | $(x, y), (x, y')$'nün dağılımı |
| değişmez kümelerin $\mathcal{I}$ σ-cebiri | $x$'in ergodik parçası | aynı parçada iki nokta |
| $\mathcal{B}$ | $\delta_x$ | $(x, x)$'in dağılımı |

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{Y}$ | $\mathcal{B}$ içinde bir σ-cebir, çoğu zaman $\pi^{-1}\mathcal{C}$ | @sec:edc-factors |
| $\pi$ | $(Y, \mathcal{C}, \nu, S)$ çarpanına çarpan dönüşümü | @sec:edc-factors |
| $\mu_x$, $\mu_y$ | $X$'in ya da $Y$'nin noktasına göre koşullu ölçüler | @sec:edc-disintegration |
| $\mathcal{I}$ | değişmez kümelerin σ-cebiri | @sec:edc-ergodic |
| $\mathcal{M}(X)$, $\mathcal{E}(X, T)$ | olasılık ölçüleri ve bunların ergodik olanları | @sec:edc-unique |
| $\mu \times_{\mathcal{Y}} \mu$ | göreli bağımsız birleştirme | @sec:edc-relative |
| $X \times_Y X$ | aynı lif üzerindeki nokta ikilileri | @sec:edc-relative |
| $H * f$ | çarpan üzerinde evrişim | @sec:edc-module |
