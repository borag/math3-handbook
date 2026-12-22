---
title: Özet
source: content/G2-classical-geometry/03-space-isometries/summary.md
source_hash: "df6ec4bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Uzayın izometrisi, $A$ matrisi $O(3)$ içinde olan $x \mapsto Ax + b$ dönüşümüdür (@def:isp-orthogonal, @prop:isp-affine). En çok dört düzlem yansımasının çarpımıdır (@thm:isp-four-reflections).
- $SO(3)$ içindeki her eleman bir eksen etrafında bir dönmedir (@thm:isp-euler, @def:isp-axis). Dönmenin açısı $\operatorname{tr} A = 1 + 2\cos\theta$ eşitliğinden, ekseni $A - A^{\mathsf{T}}$ matrisinden bulunur (@prop:isp-trace-angle). Rodrigues formülü, eksenden ve açıdan matrisi verir (@thm:isp-rodrigues).
- İki düzlem yansıması bir dönme ya da bir öteleme verir (@prop:isp-two-reflections). Yön koruyan her izometri birim dönüşüm, öteleme, dönme ya da vida hareketidir. Yön değiştiren her izometri ise yansıma, kayan yansıma ya da dönel yansımadır (@def:isp-screw, @def:isp-rotary-reflection, @thm:isp-classification).
- Bir düzgün çokyüzlü $\{p, q\}$ için $1/p + 1/q = 1/2 + 1/E$ olur (@def:isp-regular-polyhedron, @def:isp-schlafli, @prop:isp-schlafli-inequality). Tam olarak beş tane vardır: $\{3, 3\}$, $\{4, 3\}$, $\{3, 4\}$, $\{5, 3\}$ ve $\{3, 5\}$ (@thm:isp-five-solids). $\{p, q\}$ çokyüzlüsünün dual çokyüzlüsü $\{q, p\}$'dir ve dönme grubu aynıdır (@def:isp-dual, @prop:isp-dual-group).
- Herhangi bir yönlü ayrıtı herhangi başka bir yönlü ayrıta götüren bir dönme grubunun $2E$ elemanı vardır (@prop:isp-order). Cisimlerin dönme grupları $\mathcal{T} \cong A_4$, $\mathcal{O} \cong S_4$ ve $\mathcal{I} \cong A_5$ olup mertebeleri $12$, $24$ ve $60$'tır (@thm:isp-tetrahedral, @thm:isp-octahedral, @thm:isp-icosahedral).
- Sonlu bir dönme grubunun kutupları $2(1 - 1/N) = \sum (1 - 1/n_i)$ eşitliğini sağlar (@def:isp-pole, @prop:isp-pole-counting). Bu yüzden $SO(3)$'ün her sonlu alt grubu $C_n$, $D_n$, $\mathcal{T}$, $\mathcal{O}$ ya da $\mathcal{I}$'dır (@thm:isp-finite-so3).
- $O(3)$'ün sonlu bir alt grubu, bir $H$ dönme grubudur ya da $H \times \{\pm I\}$ grubudur ya da bir $M(K, H)$ karma grubudur (@lem:isp-index-two, @thm:isp-finite-o3).
- $\mathbb{Q}(\sqrt{5})$ içindeki kesin aritmetik, ekseni ve açıyı bulur (@alg:isp-axis-angle) ve grupları üreteçlerinden üretir (@alg:isp-closure).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $O(3)$, $SO(3)$ | $3 \times 3$ matrislerin ortogonal ve özel ortogonal grupları | @sec:isp-space |
| $E(3)$ | uzayın izometrilerinin grubu | @sec:isp-space |
| $\sigma_\Pi$ | $\Pi$ düzlemine göre yansıma | @sec:isp-space |
| $R_{\mathbf{u}, \theta}$ | $\mathbf{u}$ birim vektörü etrafında $\theta$ kadar dönme | @sec:isp-space |
| $\left\{p, q\right\}$ | bir düzgün çokyüzlünün Schläfli simgesi | @sec:isp-platonic |
| $\operatorname{Rot}(P)$ | $P$ çokyüzlüsünün dönme grubu | @sec:isp-solid-groups |
| $\mathcal{T}$ | dörtyüzlü grubu, düzgün bir dörtyüzlünün dönme grubu | @sec:isp-solid-groups |
| $\mathcal{O}$ | sekizyüzlü grubu, bir küpün dönme grubu | @sec:isp-solid-groups |
| $\mathcal{I}$ | yirmiyüzlü grubu, düzgün bir yirmiyüzlünün dönme grubu | @sec:isp-solid-groups |
| $C_n$ | bir eksen etrafında $2\pi/n$'nin katları kadar dönmelerin devirli grubu | @sec:isp-finite-subgroups |
| $D_n$ | mertebesi $2n$ olan dihedral grup, uzayda düzgün bir $n$-genin dönme grubu | @sec:isp-finite-subgroups |
| $M(K, H)$ | $K$ içinde $H$ ile kurulan karma grup | @sec:isp-finite-o3 |
