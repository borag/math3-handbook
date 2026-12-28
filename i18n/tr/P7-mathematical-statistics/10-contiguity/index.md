---
title: Bitişiklik ve yerel asimptotik normallik
source: content/P7-mathematical-statistics/10-contiguity/index.md
source_hash: "a36a6395"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilesiz para hipotezinin bir testinin gücü, hem $100$ atış için $p = 0.6$'da hem de $400$ atış için $p = 0.55$'te $0.64$'tür (@fig:cgla-coin). Bu bölüm bunun nedenini ve bir hipotezin yakınında hangi gücün mümkün olduğunu gösterir.

::: figure fig:cgla-coin {fig=p7-cgla-coin width=0.98 panels=2}
Hilesiz para hipotezinin $0.05$ büyüklüğündeki en iyi testinin $n = 25$ (noktalı), $100$ (kesikli) ve $400$ (düz) atış için gücü. (a) $p$ tura olasılığına karşı. (b) $p = \frac12 + h/\sqrt n$ olmak üzere $h$'ye karşı. Kalın soluk eğri $\Phi(2h - 1.645)$ limitidir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- olabilirlik oranının limit dağılımından, iki dağılım dizisinin bitişik olup olmadığına karar vermek;
- bir istatistiğin yakın bir alternatif altındaki limit dağılımını, hipotez altındaki bir limit dağılımından bulmak;
- bir modelin yerel asimptotik normalliği olduğunu göstermek ve bunu kullanmak;
- testleri eğimleriyle karşılaştırmak ve eğimlerden örneklem büyüklüklerini bulmak;
- $\theta_0$ yakınında düzeyi koruyan bir testin hangi limit gücü aşamayacağını söylemek.

## Ön koşullar

Bölüm 1-6: @lem:smod-regular-vector, @def:unbi-regular, @lem:unbi-interchange, @thm:unbi-u-variance, @def:umpt-hellinger, @prop:umpt-error-sum, @prop:umpt-affinity-bounds, @eq:dlth-pythagoras, @eq:dlth-wilcoxon, @thm:dlth-hajek-projection, @thm:dlth-rank, @thm:dlth-wilks. P2: @thm:hyt-neyman-pearson, @prop:sdist-quantile-asymptotic, @def:perm-are, @prop:perm-are-sign, @eq:perm-are-wilcoxon, @lem:perm-walsh, @thm:perm-hodges-lehmann-bound, @def:nlm-noncentral-chi-squared. P3: @thm:wconv-prokhorov, @thm:wconv-portmanteau, @thm:wconv-mapping, @thm:wconv-slutsky, @prop:wconv-ui-means, @thm:lind-multivariate, @thm:lind-lindeberg-feller, @prop:slaw-iid-truncation, @thm:cexp-disintegration.

Bu bölümde $\varphi_0$ ve $\Phi$, $N(0, 1)$'in yoğunluğu ve dağılım fonksiyonudur ve $z_\alpha = \Phi^{-1}(1 - \alpha)$'dır. $h$ harfi yerel parametredir. $H$ harfi bir Hellinger uzaklığı ya da bir parametre kümesidir.

Programlar `examples/P7/local/` klasöründedir.
