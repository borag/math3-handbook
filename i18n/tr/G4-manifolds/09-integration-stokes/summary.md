---
title: Özet
source: content/G4-manifolds/09-integration-stokes/summary.md
source_hash: "4a30f377"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir manifoldun yönlendirmesi, her teğet uzayın yönlendirmesinin sürekli seçimidir (@def:stk-orientation). Yönlendirilmiş bir atlasın geçişlerinin Jacobi determinantları pozitiftir (@def:stk-oriented-atlas). Küreler ve simitler yönlendirilebilirdir, ama açık Möbius şeridi yönlendirilebilir değildir (@prop:stk-mobius) ve $\mathbb{R}P^n$ ancak ve ancak $n$ tek sayı ise yönlendirilebilirdir (@prop:stk-projective).
- Bir manifold ancak ve ancak bir hacim formu varsa yönlendirilebilirdir. Hacim formu hiçbir yerde $0$ olmayan bir $n$-formdur (@thm:stk-volume-form-orientable). Her manifoldun yönlendirilebilir olan bir yönlendirme çift örtüsü $\widetilde{M}$ vardır (@prop:stk-double-cover). $\mathbb{R}P^2$ için bu örtü $S^2$'dir. Yönlendirilmiş bir manifoldun sınırı, dışa doğru vektör başta olacak biçimde bir yönlendirme alır (@def:stk-boundary-orientation).
- Sürekli bir birim normali olan bir hiperyüzey yönlendirilebilirdir, her regüler seviye kümesi de öyledir (@prop:stk-level-set-orientable). $\mathbb{R}^n$ içindeki her kompakt hiperyüzey yönlendirilebilirdir (@thm:stk-compact-hypersurface), bu yüzden $\mathbb{R}P^2$ ve Klein şişesi $\mathbb{R}^3$ içinde hiperyüzey değildir. @eq:stk-winding eşitliğindeki $W(x)$ sayımı, Jordan-Brouwer ayırma teoremini ispatlar (@thm:stk-jordan-brouwer).
- Yönlendirilmiş bir $n$-manifold üzerinde kompakt destekli bir $n$-formun integrali, birimin ayrışımı ile alınan harita integrallerinin toplamıdır (@def:stk-integral). Seçimlere bağlı değildir ve yönlendirme değişince işaret değiştirir (@thm:stk-integral-well-defined). Sıfır ölçülü bir kümeyi dışarıda bırakan tek bir harita yeterlidir (@lem:stk-null-sets). Kürenin alanı $4\pi$, simidin alanı $4\pi^2 Rr$'dir.
- Stokes teoremi: sınırı olan yönlendirilmiş bir manifold üzerinde kompakt destekli bir $(n-1)$-form için $\int_M d\omega = \int_{\partial M} \omega$ eşitliği geçerlidir (@thm:stk-stokes). Tam bir formun, sınırı olmayan kompakt bir manifold üzerindeki integrali $0$'dır (@prop:stk-exact-zero) ve kompakt bir manifoldun kendi sınırı üzerine pürüzsüz bir retraksiyonu yoktur (@prop:stk-no-retraction).
- $\mathbb{R}^2$ ve $\mathbb{R}^3$ içinde Stokes teoremi, Green teoremini, diverjans teoremini ve klasik Stokes teoremini verir (@prop:stk-green, @prop:stk-gauss, @prop:stk-classical-stokes).
- Yönlendirilmiş bir Riemann manifoldunun @eq:stk-volume-chart eşitliğindeki hacim formu $dV_g$'dir. Bir vektör alanının diverjansı $\mathcal{L}_X dV_g = (\operatorname{div} X) \, dV_g$ ile tanımlanır (@def:stk-divergence) ve diverjans teoremi geçerlidir (@thm:stk-divergence). Green özdeşlikleri de vardır (@prop:stk-green-identities). $SO(3)$ grubunun iki yanlı değişmez metriğe göre hacmi $16\sqrt{2}\pi^2$'dir.
- Bir yüzey üzerinde bir çatının koneksiyon formu için $d\theta = -K \, dA$ geçerlidir (@eq:stk-connection-curvature). Stokes teoremiyle birlikte bu, G3'teki yerel Gauss-Bonnet teoremini verir.
- Bilgisayarla formların integralleri, Gauss-Legendre kuralları kullanılarak alınan harita integrallerinin toplamıdır (@alg:stk-integrate) ve Stokes teoreminin iki tarafı karşılaştırılabilir (@alg:stk-stokes-check).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\widetilde{M}$ | bir $M$ manifoldunun yönlendirme çift örtüsü | @sec:stk-volume-forms |
| $\int_M \omega$ | yönlendirilmiş bir $n$-manifold üzerinde kompakt destekli bir $n$-formun integrali | @sec:stk-integration |
| $dV_g$ | yönlendirilmiş bir Riemann manifoldunun Riemann hacim formu | @sec:stk-riemannian |
| $\operatorname{div} X$ | bir Riemann manifoldu üzerinde bir vektör alanının diverjansı | @sec:stk-riemannian |
