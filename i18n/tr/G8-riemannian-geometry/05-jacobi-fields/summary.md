---
title: "Özet"
source: content/G8-riemannian-geometry/05-jacobi-fields/summary.md
source_hash: "6e155e0d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Jeodezik ailelerinin varyasyon alanları $J'' + R(J, \gamma')\gamma' = 0$ denklemini sağlar ve her çözüm bir aileden gelir (@thm:jac-equation). Çözümler, boyutu $2n$ olan bir uzay oluşturur. Bunların ikisi için $\langle J', V \rangle - \langle J, V' \rangle$ sabittir (@lem:jac-wronskian).
- $d(\exp_p)_{tv}(tw)$, $J(0) = 0$ ve $J'(0) = w$ olan Jacobi alanıdır (@prop:jac-dexp). Sabit eğrilik için $\mathrm{sn}_k(t) E(t)$'dir (@prop:jac-constant).
- $p$'ye eşlenik noktalar $\exp_p$'nin kritik değerleridir. Katlılık en çok $n - 1$'dir ve kompakt bir jeodezik üzerinde sonlu sayıda eşlenik nokta vardır (@thm:jac-conjugate-critical).
- $|J|^2 = t^2 - \frac{1}{3} K t^4 + O(t^5)$'tir (@prop:jac-taylor). $K \le 0$ ise eşlenik nokta yoktur ve $|J| \ge t|w|$'dir (@prop:jac-nonpositive).
- $U = A'A^{-1}$, $U' + U^2 + R_\gamma = 0$ denklemini sağlar (@prop:jac-radial). Dolayısıyla $\operatorname{Ric} \ge 0$ ise $\theta^{1/(n-1)}$ ilk eşlenik noktaya kadar içbükeydir (@prop:jac-volume-density).
- Işınlar boyunca paralel taşıma $R$'yi $\bar{R}$'ye götürüyorsa $\exp_{\bar{p}} \circ \, L \circ (\exp_p)^{-1}$, normal yuvarların bir izometrisidir (@thm:jac-cartan). Eşit sabit eğrilik yeter (@thm:jac-local-isometry).
- Killing alanları Jacobi alanlarıdır (@prop:jac-killing). $\mathbb{C}P^n$'de eşlenik noktalar, katlılığı $1$ olarak $\frac{\pi}{2}$'de ve katlılığı $2n - 1$ olarak $\pi$'dedir (@ex:jac-cpn).
- $\mathbb{R}^n$'nin bir hiperyüzeyinin odak noktaları onun eğrilik merkezleridir (@ex:jac-centres).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $J$ | bir jeodezik boyunca bir Jacobi alanı | @sec:jac-equation |
| $R_\gamma$ | simetrik $X \mapsto R(X, \gamma')\gamma'$ dönüşümü | @sec:jac-equation |
| $A'A^{-1}$ | radyal eğrilik denkleminin $U$ matrisi | @sec:jac-volume |
| $\theta$ | $\det A$ hacim yoğunluğu | @sec:jac-volume |
