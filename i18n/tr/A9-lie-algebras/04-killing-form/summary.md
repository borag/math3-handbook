---
title: "Özet"
source: content/A9-lie-algebras/04-killing-form/summary.md
source_hash: "ff55f330"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $L$'nin bir $V$ modülü $\beta_V(x, y) = \operatorname{tr}(x_Vy_V)$ iz formunu, adjoint modül de $\kappa$ Killing formunu verir (@def:kill-trace-form, @def:kill-killing-form). İz formları simetrik ve değişmezdir (@prop:kill-invariant). Demek ki bir idealin ortogonal uzayı bir idealdir (@prop:kill-perp-ideal) ve $\kappa_I$, $\kappa_L$'nin bir $I$ idealine kısıtlamasıdır (@prop:kill-ideal-restriction).
- $\kappa$, $\mathfrak{sl}_n$ üzerinde $2n\operatorname{tr}(xy)$, $\mathfrak{so}_n$ üzerinde $(n - 2)\operatorname{tr}(xy)$ ve $\mathfrak{sp}_{2n}$ üzerinde $(2n + 2)\operatorname{tr}(xy)$'dir (@prop:kill-sl-n, @prop:kill-classical).
- Karakteristik $0$'da $L$, ancak ve ancak $\kappa([L, L], L) = 0$ ise çözülebilirdir (@cor:kill-solvable-killing, @prop:kill-solvable-converse). İspat, iz lemmasını (@lem:kill-trace-lemma) ve Engel teoremini kullanır.
- Karakteristik $0$'da $L \neq 0$, ancak ve ancak $\kappa$ dejenere değilse yarı basittir (@thm:kill-cartan-semisimple).
- Yarı basit bir cebir, basit ideallerinin direkt toplamıdır (@thm:kill-simple-ideals). İdealleri bunların toplamlarıdır ve $L = [L, L]$'dir (@cor:kill-ideals).
- Yarı basit bir cebirin her türetmesi iç türetmedir (@thm:kill-derivations-inner).
- $\mathbb{R}$ üzerinde $\kappa$'nın imzası bir değişmezdir (@prop:kill-iso). İmza, $\mathfrak{sl}_2(\mathbb{R})$'yi $\mathfrak{so}_3$'ten ayırır (@cor:kill-real-forms).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\beta_V$ | bir Lie cebirinin bir $V$ modülünün iz formu, $\operatorname{tr}(x_V y_V)$ | @sec:kill-trace-forms |
| $\kappa$ | bir Lie cebirinin Killing formu, $\operatorname{tr}(\operatorname{ad} x \operatorname{ad} y)$ | @sec:kill-trace-forms |
| $U^{\perp}$ | bir Lie cebirinin bir $U$ alt uzayının, simetrik değişmez bir form altındaki ortogonal uzayı | @sec:kill-trace-forms |
| $\operatorname{rad} \kappa$ | Killing formunun radikali, yani Lie cebirinin tamamına ortogonal olan elemanlar | @sec:kill-trace-forms |
