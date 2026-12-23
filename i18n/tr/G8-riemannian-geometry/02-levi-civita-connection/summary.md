---
title: "Özet"
source: content/G8-riemannian-geometry/02-levi-civita-connection/summary.md
source_hash: "ad73cb97"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir koneksiyon $X$'i ve bir $s$ kesitini $\nabla_X s$'ye gönderir. $X$'e göre fonksiyonlar üzerinde doğrusaldır ve $s$'ye göre çarpım kuralına uyar (@def:lcc-connection). İki koneksiyonun farkı bir tensördür ve her demetin bir koneksiyonu vardır (@prop:lcc-affine).
- Bir çatıda $\nabla_X s_j = \omega^i_j(X) s_i$ ve $\nabla s = dy + \omega y$'dir. Bir çatı değişiminde $\omega' = a^{-1} da + a^{-1} \omega a$'dır (@prop:lcc-connection-matrix).
- Bir eğri boyunca tek bir $D_t$ türevi vardır (@thm:lcc-along-curve). $D_t s = 0$ denklemi lifler arasında $P_c$ doğrusal izomorfizmalarını verir (@thm:lcc-parallel-transport) ve bunlar $\nabla$'yı belirler (@prop:lcc-from-transport).
- Koneksiyonlar toplamlara, duallere, tensör çarpımlarına, homomorfizmalara ve geri çekmelere geçer (@prop:lcc-induced). Bir koneksiyon, ancak ve ancak taşıma iç çarpımları koruyorsa metriktir (@prop:lcc-metric).
- Eğrilik formları $\Omega = d\omega + \omega \wedge \omega$'dır (@thm:lcc-structure). Eğrilik, ancak ve ancak her noktanın yakınında paralel çatılar varsa sıfırdır (@thm:lcc-flat).
- Eğrilik, işaret farkıyla, yatay yükseltmelerin parantezlerinin düşey bileşenidir (@prop:lcc-horizontal). Düz demetler, eşlenik olma farkıyla, $\pi_1(M, p) \to \mathrm{GL}(r)$ homomorfizmalarına karşılık gelir (@thm:lcc-flat-bundles). $\operatorname{tr} \Omega$ formu kapalıdır ve sınıfı yalnızca demete bağlıdır (@prop:lcc-bianchi).
- Bir Riemann manifoldunun burulmasız tek bir metrik koneksiyonu vardır (@thm:lcc-levi-civita). Onu @eq:lcc-koszul ve @eq:lcc-christoffel formülleri hesaplar. Bir altmanifold üzerinde teğet bileşendir (@prop:lcc-submanifold).
- Bir ortonormal çatıda, çarpık simetrik $\omega$ ile $d\theta^i = -\omega^i_j \wedge \theta^j$ onu belirler (@thm:lcc-cartan-first). İki yanlı değişmez bir metrik ve sol değişmez alanlar için $\nabla_X Y = \frac{1}{2} [X, Y]$'dir (@prop:lcc-biinvariant).
- $\operatorname{Hess} f$ gradyanın türevidir (@def:lcc-hessian), $\operatorname{div} X$ ise $\nabla X$'in izidir (@prop:lcc-divergence). $X$, ancak ve ancak $\nabla X$ çarpık simetrik ise bir Killing alanıdır (@prop:lcc-killing).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $\nabla_X s$ | $s$ kesitinin $X$ boyunca kovaryant türevi | @sec:lcc-connections |
| $\omega^i_j$ | bir çatıdaki koneksiyon formları | @sec:lcc-connections |
| $\Gamma^k_{ij}$ | bir haritadaki Christoffel sembolleri | @sec:lcc-connections |
| $P_c$ | $c$ eğrisi boyunca paralel taşıma | @sec:lcc-curves |
| $R(X, Y)$ | $\nabla$'nın eğriliği | @sec:lcc-curvature |
| $\Omega^i_j$ | bir çatıdaki eğrilik formları | @sec:lcc-curvature |
| $\operatorname{Hol}_p(\nabla)$ | $p$'deki holonomi grubu | @sec:lcc-holonomy |
| $T(X, Y)$ | $\nabla$'nın burulması | @sec:lcc-levi-civita |
| $\operatorname{Hess} f$ | $f$'nin Hesse formu | @sec:lcc-frames |
