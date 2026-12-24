---
title: Özet
source: content/G3-curves-and-surfaces/01-space-curves/summary.md
source_hash: "c1fb4a39"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Herhangi bir parametreyle verilmiş regüler bir eğri için $\mathbf{T} = \boldsymbol{\gamma}'/v$, $\mathbf{B}$ ise $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''$ vektörünün birim vektörüdür, $\kappa = \lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert/v^3$ ve $\tau = \det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''')/\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2$ olur (@thm:scv-any-parameter, @alg:scv-frame).
- Çatı; oskülatör düzlemi, normal düzlemi ve rektifiyan düzlemi gerer (@def:scv-osculating-plane). Bir noktanın yakınında $\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)$ vektörünün koordinatları $O(s^4)$ terimine kadar $s - \kappa^2 s^3/6$, $\kappa s^2/2 + \kappa' s^3/6$ ve $\kappa\tau s^3/6$ olur (@prop:scv-canonical-form). $\tau \ne 0$ olan bir eğri oskülatör düzlemini keser (@prop:scv-osculating-contact).
- Bir rijit hareket, $Q$ ortogonal olmak üzere $\mathbf{x} \mapsto Q\mathbf{x} + \mathbf{b}$ biçimindedir ve $\det Q = 1$ olduğunda yön koruyandır (@prop:scv-rigid-form, @def:scv-rigid-motion). Rijit hareketler eğriliği korur. Yön koruyanlar burulmayı da korur, yön değiştirenler burulmanın işaretini değiştirir (@prop:scv-invariance).
- Katsayıları sürekli olan $X' = A(s)X + \mathbf{c}(s)$ doğrusal sisteminin her başlangıç değeri için bütün aralıkta tek bir çözümü vardır ve Picard yinelemeleri bu çözüme yakınsar (@thm:scv-linear-ode).
- Çarpık simetrik bir sistem bir çatıyı ortonormal tutar (@lem:scv-skew-orthonormal). $C^1$ sınıfından $\kappa > 0$ ve sürekli $\tau$ için eğriliği ve burulması bunlar olan, yön koruyan bir rijit hareket farkıyla tek bir birim hızlı eğri vardır (@thm:scv-fundamental). Sabit $\kappa$ ve $\tau$ dairesel bir helis verir (@cor:scv-helix-unique), periyodik olanlar ise tek bir rijit hareketle kendini tekrar eden bir eğri verir (@cor:scv-periodic).
- $\tau \ne 0$ olan bir eğri, ancak ve ancak $\rho\tau + (\rho'\sigma)' = 0$ olduğunda bir küre üzerinde yer alır (@thm:scv-spherical). Eğri, ancak ve ancak $\tau/\kappa$ sabit olduğunda genel helistir (@thm:scv-lancret). Bertrand eğrileri için $a\kappa + b\tau = 1$ olur (@def:scv-bertrand-curve). Bir düzlem eğrisinin evolütü, eğrilik merkezlerinin eğrisidir ve eğri onun involütüdür (@prop:scv-evolute-centres).
- Nokta ve çatı üzerinde uygulanan Runge-Kutta yöntemi, bir eğriyi $\kappa$ ve $\tau$ değerlerinden $h^4$ mertebesinde bir hatayla yeniden kurar. Onarım yapılmazsa çatı $Lh^5$ gibi sürüklenir (@alg:scv-rebuild).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\kappa(s)$ | bir eğrinin $s$ parametresindeki eğriliği | @sec:scv-any-parameter |
| $\tau(s)$ | bir uzay eğrisinin $s$ parametresindeki burulması | @sec:scv-any-parameter |
| $\mathbf{T}(s)$ | regüler bir eğrinin birim teğet vektörü | @sec:scv-any-parameter |
| $\mathbf{N}(s)$ | eğriliği pozitif olan bir eğrinin asal normal vektörü | @sec:scv-any-parameter |
| $\mathbf{B}(s)$ | bir uzay eğrisinin binormal vektörü, $\mathbf{T}$ ile $\mathbf{N}$'nin vektörel çarpımı | @sec:scv-any-parameter |
