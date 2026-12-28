---
title: "Bernstein-von Mises teoremi"
source: content/P7-mathematical-statistics/11-bernstein-von-mises/index.md
source_hash: "82babadc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu sayıda parametresi olan birçok pürüzsüz model için ve çok sayıda veri için sonsal dağılım, neredeyse en çok olabilirlik kestiricisinin normal dağılımıdır (@fig:brvm-coin). Bu bölüm bunu koşullarıyla birlikte ispatlar ve nerede geçerli olmadığını gösterir.

::: figure fig:brvm-coin {fig=p7-brvm-coin width=0.98 panels=3}
$n$ atışta $\%30$ tura gösteren bir paranın $\theta$ tura olasılığı için yoğunluklar: düzgün önsel için sonsal yoğunluk (düz) ve $N(0.3, 0.21/n)$'nin yoğunluğu (kesikli). (a) $n = 10$. (b) $n = 100$. (c) $n = 1000$. Her panelde $\theta$'nın aralığı bir öncekinden daha kısadır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sonsal dağılımın gerçek parametrenin yakınında yoğunlaştığını ispatlamak;
- sonsal dağılımın normal limitini ispatlamak ve koşullarını kontrol etmek;
- hangi inanılır aralıkların limitte güven aralığı olduğunu ve ne zaman olmadıklarını söylemek;
- bir Bayes faktörüne Laplace yöntemiyle yaklaşmak.

## Ön koşullar

Bölüm 1: @def:smod-exponential, @thm:smod-cumulants. Bölüm 2: @eq:dcsn-posterior. Bölüm 5: @def:mzes-classical, @thm:mzes-asymptotic-normal, @cor:mzes-mle, @thm:mzes-wald, @prop:mzes-roots, @prop:mzes-sandwich-consistent. Bölüm 10: @eq:cgla-dqm, @eq:cgla-new-mass, @prop:cgla-dqm-score, @prop:cgla-dqm-sufficient, @thm:cgla-lan, @eq:cgla-delta, @eq:cgla-lan, @cor:cgla-linear. P1: @thm:hoeffding, @thm:borel-cantelli-first. P2: @thm:conj-beta-binomial, @thm:conj-normal-normal, @pit:conj-zero-prior, @prop:conj-concentration, @prop:conj-jeffreys-invariant, @def:conj-bayes-factor, @ex:conj-lindley, @sec:conj-large-samples. P3: @eq:pexp-total-variation, @prop:pexp-scheffe, @prop:slaw-iid-truncation, @thm:wconv-slutsky, @thm:lind-multivariate, @def:ldev-relative-entropy. N6: @thm:mct-fatou, @thm:mct-dominated, @thm:fub-tonelli.

$\pi$ harfi önsel dağılım ve onun yoğunluğudur; $2\pi$ gibi bir sabitte ise bildiğimiz sayıdır. $P_n f$, $f(X_1), \ldots, f(X_n)$'nin ortalamasıdır ve $G_n f = \sqrt n \, (P_n f - P f)$'dir. $h$ harfi yerel parametredir. Programlar `examples/P7/posterior/` klasöründedir.
