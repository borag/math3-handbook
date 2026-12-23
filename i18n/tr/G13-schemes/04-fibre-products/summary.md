---
title: "Özet"
source: content/G13-schemes/04-fibre-products/summary.md
source_hash: "efdac524"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $X \times_S Y$, değerleri $T$'de olan noktaları $S$ üzerinde uyuşan ikililer olan şemadır (@def:fpr-fibre-product).
- Bütün morfizmalar için vardır. Afin şemalar için $\operatorname{Spec}(A \otimes_R B)$'dir ve genel olarak böyle parçalardan yapıştırılır (@thm:fpr-existence).
- Bir $(x, y)$ ikilisi üzerindeki noktalar, $\operatorname{Spec}(\kappa(x) \otimes_{\kappa(s)} \kappa(y))$'nin noktalarıdır. En az bir tane vardır, çok sayıda olabilir ve halkanın nilpotent elemanları olabilir (@prop:fpr-points).
- $X_s$ lifi, $\operatorname{Spec}\kappa(s)$'ye taban değişimidir ve noktaları $f^{-1}(s)$'nin noktalarıdır (@def:fpr-fibre).
- Taban değişimi, $p$ modülünde indirgemeyi ve cismin genişletilmesini kapsar (@def:fpr-base-change). $S'$ üzerinde $X_{S'}$'ye giden bir morfizma, $S$ üzerinde $X$'e giden bir morfizmadır.
- $\operatorname{Spec} A$'nın kapalı alt şemaları $\operatorname{Spec} A/I$'lardır (@thm:fpr-closed-affine). Daldırmalar bileşke ve taban değişimi altında korunur (@prop:fpr-immersions).
- İki kapalı alt şemanın kesişimi onların lif çarpımıdır ve bir teğeti hatırlar.
- Her kapalı kümenin tek bir indirgenmiş yapısı vardır (@prop:fpr-reduced). Kuazi kompakt bir morfizmanın görüntüsü, görüntünün kapanışı üzerinde bir kapalı alt şemadır (@prop:fpr-image).
- $\overline{k}$ üzerinde indirgenemez, geometrik olarak indirgenemez demektir (@prop:fpr-geometric-test). Mükemmel bir cisim üzerinde indirgenmiş, geometrik olarak indirgenmiş demektir (@prop:fpr-perfect).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Hom}_S(X, Y)$ | $S$ üzerindeki iki şema için, $X$'ten $Y$'ye $S$-morfizmalarının kümesi | @sec:fpr-base |
| $X \times_S Y$ | $S$ üzerinde lif çarpımı | @sec:fpr-base |
| $\Delta_X$ | $X \to X \times_S X$ köşegeni | @sec:fpr-base |
| $\mathbb{A}^n_S$, $\mathbb{P}^n_S$ | bir $S$ şeması üzerinde afin ve projektif uzay | @sec:fpr-existence |
| $X_s$ | $s$ noktası üzerindeki lif | @sec:fpr-points |
| $X_{S'}$, $X_A$ | $S'$'ye ya da $\operatorname{Spec} A$'ya taban değişimi | @sec:fpr-base-change |
| $Z \cap Z'$ | kapalı alt şemaların kesişimi | @sec:fpr-immersions |
| $X_{\mathrm{red}}$ | $X$ üzerindeki indirgenmiş yapı | @sec:fpr-reduced |
| $\overline{k}$ | $k$'nin bir cebirsel kapanışı | @sec:fpr-geometric |
