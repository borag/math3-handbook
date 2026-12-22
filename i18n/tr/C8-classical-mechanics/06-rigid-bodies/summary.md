---
title: "Özet"
source: content/C8-classical-mechanics/06-rigid-bodies/summary.md
source_hash: "da289518"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sabit noktası olan bir katı cismin konumları $SO(3)$'ü oluşturur (@def:rigb-rigid-body). Euler açıları, iki çemberin dışında koordinatlardır (@prop:rigb-euler-chart).
- $R'$ hızı, iki bileşen takımı olan bir vektördür: cisimde $\boldsymbol{\Omega}$, uzayda $\boldsymbol{\Omega}_s = R\boldsymbol{\Omega}$ (@prop:rigb-angular-velocity).
- Eylemsizlik tensörü $T = \frac12\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega}$ ve $\mathbf{M} = \mathbb{I}\boldsymbol{\Omega}$ verir. Özdeğerleri üçgen eşitsizliklerini sağlar (@prop:rigb-triangle).
- Serbest bir cisim için $\mathbf{M}_s$ uzayda sabittir, dolayısıyla cisimde $\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega}$'dır (@thm:rigb-euler-equations). $E$ ve $\lvert\mathbf{M}\rvert^2$ sabittir (@prop:rigb-integrals).
- Üç moment birbirinden farklıysa, en küçük ya da en büyük momentin ekseni etrafındaki dönmeler cisimde kararlıdır, orta eksen etrafındakiler ise değildir (@thm:rigb-stability). İki takla arasındaki süre bir eliptik integraldir (@prop:rigb-quadrature).
- Eylemsizlik elipsoidi sabit bir düzlem üzerinde kaymadan yuvarlanır (@prop:rigb-poinsot).
- Lagrange topacının üç integrali vardır (@prop:rigb-top-integrals). Ekseni iki çember arasında nütasyon yapar ve presesyon yapar (@prop:rigb-top-reduction).
- Bir topaç, ancak ve ancak $I_3^2\Omega_3^2 \ge 4I_1mgl$ ise uyuyabilir (@prop:rigb-sleeping-top).
- Dönmelerin bir çarpımı $SO(3)$'te kalır, bir toplamı ise genel olarak kalmaz (@alg:rigb-lie-step).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $R$, $\mathbf{b}$, $\mathbf{x} = R\mathbf{b}$ | cismin konumu ile cisimdeki ve uzaydaki bir nokta | @sec:rigb-opening |
| $\varphi, \theta, \psi$ | Euler açıları | @sec:rigb-opening |
| $\boldsymbol{\Omega}$, $\boldsymbol{\Omega}_s$ | cisimdeki ve uzaydaki açısal hız | @sec:rigb-angular-velocity |
| $\mathbb{I}$, $I_1, I_2, I_3$ | eylemsizlik tensörü ve asal momentler | @sec:rigb-inertia |
| $\mathbf{M}$, $\mathbf{M}_s$ | cisimdeki ve uzaydaki açısal momentum | @sec:rigb-inertia |
| $\sigma$ | $\lvert\boldsymbol{\Omega}\rvert = 1$ için orta eksendeki büyüme hızı | @sec:rigb-euler-poinsot |
| $T_f$ | iki takla arasındaki süre | @sec:rigb-quadrature |
| $\boldsymbol{\gamma}$, $l$ | cisimdeki yukarı yön, kütle merkezinin uzaklığı | @sec:rigb-top |
| $M_3$, $M_z$, $E_*$ | Lagrange topacının sabitleri | @sec:rigb-top |
