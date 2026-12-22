---
title: "Özet"
source: content/G5-algebraic-topology/12-lefschetz/summary.md
source_hash: "79c3b896"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $L(f) = \sum_k (-1)^k \operatorname{tr} f_*$ Lefschetz sayısı, $f_*$'ın rasyonel homoloji üzerindeki izlerinin alterne toplamıdır. Bir tam sayıdır ve bir homotopi değişmezidir, $L(\mathrm{id}) = \chi$'dir ve $S^n$'nin bir dönüşümü için $L(f) = 1 + (-1)^n \deg f$'dir (@def:lef-number, @prop:lef-homotopy-invariance, @eq:lef-sphere).
- Hopf iz formülü gereğince hücresel bir zincir dönüşümünün izleri, homoloji üzerindeki izlerle aynı alterne toplamı verir. Demek ki $L(f)$ hücrelerden hesaplanabilir (@thm:lef-hopf-trace, @alg:lef-number).
- $f$ için bir $g$ simpleksel yaklaşımı, her $v$ köşesi için $f(\operatorname{St} v) \subseteq \operatorname{St} g(v)$'yi sağlar. $f$'ye homotop ve yakındır; tanım kümesinin yeterince çok barisentrik altbölüntüsünden sonra vardır (@def:lef-simplicial-approximation, @lem:lef-approximation-close, @thm:lef-simplicial-approximation).
- $X$, sonlu bir simpleksel kompleksin bir retraktı ve $L(f) \neq 0$ ise $f$'nin bir sabit noktası vardır. Büzülebilir olan böyle uzayların ve $\mathbb{R}P^{2n}$ ve $\mathbb{C}P^{2n}$ uzaylarının sabit nokta özelliği vardır ve $S^n$'nin, $\deg f \neq (-1)^{n+1}$ olan bir dönüşümünün bir sabit noktası vardır (@thm:lef-lefschetz, @prop:lef-brouwer, @prop:lef-even-projective, @prop:lef-sphere-degree).
- $T^n$ simidinin bir $f_A$ doğrusal dönüşümü için $L(f_A) = \det(I - A)$'dır ve bu $0$ olmadığında tam olarak $|\det(I - A)|$ sabit noktası vardır. Kedi dönüşümünün bir, $f_{A^2}$'nin beş sabit noktası vardır (@thm:lef-torus, @prop:lef-cat-map, @alg:lef-torus).
- $\chi \neq 0$ olan bir uzayın birim dönüşüme homotop olan bir dönüşümünün bir sabit noktası vardır ve böyle bir uzay üzerindeki her akışın bir durağan noktası vardır. Sonlu bir grubun serbest bir etkisi için $g \neq 1$ iken $L(g) = 0$'dır, dolayısıyla $S^{2n}$ üzerinde yalnızca mertebesi en çok $2$ olan gruplar serbest etki eder (@thm:lef-euler, @cor:lef-flow, @prop:lef-free-action).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L(f)$ | bir $f \colon X \to X$ dönüşümünün Lefschetz sayısı | @sec:lef-number |
| $\operatorname{St}$ | bir $v$ köşesinin $\operatorname{St} v$ açık yıldızı | @sec:lef-simplicial-approximation |
| $N(f)$ | $f$'nin Nielsen sayısı | @sec:lef-tori |
