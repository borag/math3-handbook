---
title: "Özet"
source: content/G8-riemannian-geometry/12-bochner-method/summary.md
source_hash: "77cc96e6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\delta\omega = -\sum i_{e_i}\nabla_{e_i}\omega$, yönlendirme olmadan da, $d$'nin eşleniğidir (@prop:boch-adjoint). $\Delta_H = d\delta + \delta d$'dir ve fonksiyonlar üzerinde $\Delta_H f = -\Delta f$'dir.
- Kompakt bir $M$ üzerinde bir form, ancak ve ancak kapalı ve kokapalıysa harmoniktir (@prop:boch-closed-coclosed). Harmonik form, sınıfının biricik en kısa formudur (@prop:boch-shortest). Her sınıfın bir harmonik formu vardır (@thm:boch-hodge, varlık ispatsız ifade edilmiştir).
- $1$-formlar için $\Delta_H\omega = \nabla^*\nabla\omega + \operatorname{Ric}(\omega)$'dır (@thm:boch-weitzenbock). Demek ki $\frac12 \Delta|\omega|^2 = |\nabla\omega|^2 - \langle \Delta_H\omega, \omega \rangle + \operatorname{Ric}(\omega^\sharp, \omega^\sharp)$'tır (@cor:boch-formula).
- $M$, $\operatorname{Ric} \ge 0$ olan kompakt ve bağlantılı bir manifold olsun. O zaman harmonik $1$-formlar paraleldir ve $b_1 \le n$'dir; eşitlik yalnızca düz simitler için vardır. Bir noktada $\operatorname{Ric} > 0$ ise $b_1 = 0$'dır (@thm:boch-bochner). @ex:boch-nil örneğindeki nilmanifoldun $\operatorname{Ric} \ge 0$ olan hiçbir metriği yoktur.
- $M$, $\operatorname{Ric} \le 0$ olan kompakt ve bağlantılı bir manifold olsun. O zaman Killing alanları paraleldir. Bir noktada $\operatorname{Ric} < 0$ ise $\operatorname{Iso}(M)$ sonludur (@thm:boch-killing).
- $M$, boyutu $n \ge 2$ olan, $\operatorname{Ric} \ge (n-1)k > 0$ olan kompakt ve bağlantılı bir manifoldsa $-\Delta$'nın her $\lambda > 0$ özdeğeri için $\lambda \ge nk$'dir (@thm:boch-lichnerowicz); eşitlik yalnızca $1/\sqrt{k}$ yarıçaplı küre için vardır (@thm:boch-obata).
- $k$-formlar için eğrilik terimi $\sum \lambda_\alpha |\Xi_\alpha\omega|^2$'dir (@prop:boch-forms). $M$ kompakt ve bağlantılıysa, eğrilik operatörü de her yerde negatif olmayan ve bir noktada pozitif olan bir operatörse $0 < k < n$ için $b_k = 0$'dır (@thm:boch-meyer). $n \ge 2$ olan $\mathbb{C}P^n$ için $K > 0$'dır ve paralel bir $2$-form vardır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\delta$ | kodiferansiyel | @sec:boch-opening |
| $(\alpha, \beta)$, $\lVert\alpha\rVert$ | $L^2$'deki iç çarpım ve norm | @sec:boch-opening |
| $\Delta_H$ | $d\delta + \delta d$ Hodge Laplasyeni | @sec:boch-opening |
| $\mathcal{H}^k(M)$ | harmonik $k$-formlar | @sec:boch-harmonic |
| $\nabla^2_{X,Y}$ | ikinci kovaryant türev | @sec:boch-weitzenbock |
| $\nabla^*\nabla$ | kaba Laplasyen | @sec:boch-weitzenbock |
| $\lambda_1$ | $-\Delta$'nın en küçük pozitif özdeğeri | @sec:boch-eigenvalue |
| $\mathcal{R}(\omega)$ | $k$-formlar için eğrilik terimi | @sec:boch-forms |
| $\Xi\omega$ | $\Xi \in \Lambda^2 T_pM$'nin formlar üzerindeki etkisi | @sec:boch-forms |
