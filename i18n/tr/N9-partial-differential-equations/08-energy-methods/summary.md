---
title: "Özet"
source: content/N9-partial-differential-equations/08-energy-methods/summary.md
source_hash: "ee96369e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Denklemi $u$ ile ya da $u_t$ ile çarpın, kısmi integrasyon yapın ve işareti okuyun (@def:pne-energy-method). İki çözümün farkı için bu, tekliği verir.
- $-\Delta u = f$'nin $\bar U$ üzerinde $C^2$ sınıfından çözümleri Dirichlet ve Robin koşulları için biriciktir, Neumann koşulları için ise her bileşen üzerinde bir sabit farkıyla biriciktir (@prop:pne-elliptic).
- $\bar U$ üzerinde $C^2$ sınıfından bir harmonik fonksiyonun Dirichlet integrali, sınır değerleri onunkiler olan bütün fonksiyonlar arasında en küçüktür (@thm:pne-dirichlet). Ama bütün bu integrallerin sonsuz olduğu sürekli sınır değerleri vardır (@prop:pne-hadamard).
- $V(U)$ enerji uzayında $\frac12 D(v) - \int_U f v \, dx$ enerjisinin, her $f \in L^2(U)$ için, her sınırlı açık küme üzerinde tek bir minimumu vardır. Bu, $-\Delta u = f$'nin zayıf çözümüdür (@thm:pne-weak).
- Kenarı sabitlenmiş ya da serbest olan sınırlı bir küme üzerinde bir dalganın enerjisi sabittir ve çözüm biriciktir (@thm:pne-wave-uniqueness).
- $1$ hızıyla küçülen bir konideki enerji artmaz (@thm:pne-cone). Demek ki dalgaların her boyutta sonlu bir hızı vardır. $\mathbb{R}^3$'te Cauchy problemi iyi konulmuştur (@cor:pne-wave-r3).
- Duvarlar soğukken ısı için $\lVert u \rVert^2$ en az $2\lambda_1$ hızıyla düşer ve $D(u) \le \frac{\lVert g \rVert^2}{2t}$'dir (@prop:pne-heat-decay). $\lVert u \rVert$'nin logaritması dışbükeydir, dolayısıyla geçmiş biriciktir (@thm:pne-backward).
- Sönüm, sınırlı bir küme üzerinde üstel azalma verir ve en iyi sönüm $2\sqrt{\lambda_1}$'dir (@prop:pne-damped). Doğru üzerinde enerjinin iki yarısı eşit olur (@prop:pne-equipartition).
- Crank-Nicolson normu her adım için azaltır (@prop:pne-crank). Sıçramalı şema, $\lambda < 1$ için pozitif olan bir ayrık enerjiyi korur (@prop:pne-leapfrog).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $D(v)$ | $v$'nin Dirichlet integrali | @sec:pne-laplace |
| $D(u, v)$ | $u$ ve $v$'nin gradyanlarının çarpımının integrali | @sec:pne-counterexample |
| $J(v)$ | $v$'nin, kaynağı $f$ olan enerjisi | @sec:pne-counterexample |
| $E(t)$ | bir dalganın $t$ anındaki enerjisi | @sec:pne-waves |
| $e(t)$ | bir koninin $t$ anındaki kesitindeki enerji | @sec:pne-cone |
| $\langle V, W \rangle$ | iki satırın ayrık iç çarpımı | @sec:pne-schemes |
| $E^{k+1/2}$ | sıçramalı şemanın $k$ ve $k + 1$ satırlarının ayrık enerjisi | @sec:pne-schemes |
