---
title: Özet
source: content/F9-forcing/10-measurable-cardinals/summary.md
source_hash: "612e18a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sayılamaz bir $\kappa$ kardinali üzerinde, $\kappa$'dan az sayıda kümenin kesişimi altında kapalı olan ve temel olmayan bir ultrafiltre varsa, $\kappa$ ölçülebilirdir (@def:msbl-measurable). Üzerinde sayılabilir tam böyle bir ultrafiltre bulunan en küçük kardinal ölçülebilirdir (@prop:msbl-least).
- Her ölçülebilir kardinal erişilemezdir (@thm:msbl-inaccessible) ve altında $\kappa$ tane erişilemez kardinal vardır (@prop:msbl-many-inaccessibles).
- Her ölçülebilir kardinalin bir normal ultrafiltresi vardır (@thm:msbl-normal). Normal bir $U$ için, $\kappa$'nın sonlu alt kümelerinin $\kappa$'dan az sayıda renkle her boyaması, $U$'daki bir küme üzerinde homojendir (@thm:msbl-rowbottom).
- Bir formül $\operatorname{Ult}(\mathbf{V}, U)$ içinde ancak ve ancak büyük bir kümenin noktalarında doğru ise doğrudur (@thm:msbl-los). Ultrakuvvet ancak ve ancak $U$ sayılabilir tam ise iyi temellidir (@thm:msbl-ultrapower-wf).
- Ölçülebilir bir kardinal ile bir $j : \mathbf{V} \to M$ elemanter gömmesinin kritik noktası aynı şeydir (@thm:msbl-embedding). $M$ sınıfı, kendi elemanlarının $\kappa$ uzunluğundaki bütün dizilerini içerir ama $U$'yu içermez (@prop:msbl-closure).
- Ölçülebilir bir kardinal varsa $\mathbf{V} \ne \mathbf{L}$ olur (@thm:msbl-scott), yalnızca sayılabilir çoklukta gerçek sayı $\mathbf{L}$'dedir (@thm:msbl-reals-of-l) ve $\omega_1$, $\mathbf{L}$ içinde erişilemezdir (@cor:msbl-omega-one).
- $\kappa$'dan az sayıda koşulla zorlama, $\kappa$'nın ölçülebilir olmasını korur (@thm:msbl-levy-solovay). Bu yüzden ölçülebilir kardinaller CH'yi karara bağlamaz (@cor:msbl-ch).
- Güçlü kardinaller, Woodin kardinalleri ve süperkompakt kardinaller, $M$'nin $\mathbf{V}$'ye daha yakın olmasını ister (@def:msbl-large). En iyi durum olan $M = \mathbf{V}$ olanaksızdır (@thm:msbl-kunen).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f <_U g$ | $U$'daki bir küme üzerinde $f(\xi) < g(\xi)$ | @sec:msbl-normal |
| $[A]^n$ | $A$'nın $n$ elemanlı alt kümelerinin kümesi | @sec:msbl-normal |
| $[A]^{<\omega}$ | $A$'nın sonlu alt kümelerinin kümesi | @sec:msbl-normal |
| $[f]$ | ultrakuvvetin $f$ ile temsil edilen elemanı | @sec:msbl-ultrapower |
| $\operatorname{Ult}(\mathbf{V}, U)$ | evrenin $U$ ile ultrakuvveti | @sec:msbl-ultrapower |
| $c_x$ | değeri $x$ olan sabit fonksiyon | @sec:msbl-ultrapower |
| $j$ | $\mathbf{V}$'den bir $M$ sınıfına bir elemanter gömme | @sec:msbl-embedding |
| $\operatorname{crit}(j)$ | $j$'nin kritik noktası, $j$'nin yerinden oynattığı en küçük ordinal | @sec:msbl-embedding |
| $U_j$ | $\{X \subseteq \kappa : \kappa \in j(X)\}$ ultrafiltresi | @sec:msbl-embedding |
| $0^\#$ | sıfır diyez, $\mathbf{L}$ için $\omega$ tane ayırt edilemezin teorisi | @sec:msbl-reals-of-l |
