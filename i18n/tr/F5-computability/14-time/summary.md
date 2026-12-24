---
title: Özet
source: content/F5-computability/14-time/summary.md
source_hash: "caf86a08"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $t_M(n)$ en kötü durumdur. Yazmaç programlarında birim maliyet ve logaritmik maliyet vardır (@def:pnp-time).
- P sınıfı modele bağlı değildir ama $\mathrm{mul}$ ile birim maliyet polinom değildir (@thm:pnp-multitape, @thm:pnp-register-cost, @prop:pnp-unit-cost).
- Sınırlı durma problemi birli gösterimde P sınıfındadır, ikili gösterimde değildir. Presburger aritmetiği ise çift üstel zaman ister (@prop:pnp-bounded-halting-decidable, @thm:pnp-fischer-rabin).
- NP sınıfı, polinomla sınırlı $\Sigma_1$ kümelerinin sınıfıdır (@prop:pnp-np-sigma-one).
- $T$ adımlık bir çalışma, $O(T^2)$ tümceli bir CNF formülüdür. Bu, Cook-Levin teoremini ispatlar (@thm:pnp-bounded-tableau).
- Köşegen yöntemi göreceleşir. P-NP sorusunun her iki yanı için de kâhinler vardır (@thm:pnp-baker-gill-solovay).

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $t_M(n)$ | $M$'nin uzunluğu $n$ olan bir girdide attığı en çok adım sayısı | @sec:pnp-time |
| $\ell(x)$ | $x$'in ikili basamak sayısı | @sec:pnp-time |
| $\mathrm{TIME}(t)$ | tek şeritte $O(t(n))$ zamanında karara bağlanan kümeler | @sec:pnp-invariance |
| $\mathrm{BH}$, $\mathrm{BH}_2$ | sınırlı durma problemi; sınır birli ve ikili gösterimde | @sec:pnp-feasible |
| $z_{t, x, \sigma}$ | $t$ adım sonra $x$ hücresinde $\sigma$ vardır | @sec:pnp-cook-levin |
| $\mathrm{P}^A$, $\mathrm{NP}^A$ | $A$ kâhiniyle $\mathrm{P}$ ve $\mathrm{NP}$ | @sec:pnp-relativize |
