---
title: C5'in varyans vekili
source: content/P8-high-dimensional-probability/01-sub-gaussian/10-sgv-link.md
source_hash: "de1b02d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki parametreli tek sınıf {#sec:sgv-c5-link link=C5}

C5 Bölüm 10, rastgele izdüşümler için [[sub-gaussian-random-variable|alt Gauss değişkenler]] kullanır. Oradaki tanım, sabit için başka bir harfle yazılmış (4) önermesidir (@def:jll-subgaussian): bütün $\lambda \in \mathbb{R}$ için $\mathbb{E}[e^{\lambda X}] \le e^{\sigma^2\lambda^2/2}$ ise $X \in \operatorname{subG}(\sigma^2)$ olur. $\sigma^2$ sayısına [[variance-proxy|varyans vekili]] denir. İki parametre, @thm:sgv-equivalence gereğince, $K^2 = \frac{\sigma^2}{2}$ alınarak birbirine şöyle çevrilir:

| buradan | buraya |
| --- | --- |
| $X \in \operatorname{subG}(\sigma^2)$ | $\lVert X \rVert_{\psi_2} \le \sqrt{8/3}\,\sigma$ |
| $\mathbb{E}[X] = 0$ ve $\lVert X \rVert_{\psi_2} \le K$ | $X \in \operatorname{subG}(2K^2)$ |

Bağımsız değişkenlerin vekilleri ek bir çarpan olmadan toplanır (@thm:jll-subgaussian-sum); bu da @eq:sgv-sum-mgf ile verilen eşitsizliktir. Norm ise üçgen eşitsizliğini bağımsızlık olmadan sağlar.
