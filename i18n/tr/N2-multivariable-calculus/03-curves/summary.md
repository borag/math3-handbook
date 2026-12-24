---
title: Özet
source: content/N2-multivariable-calculus/03-curves/summary.md
source_hash: "e2d0e29c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Parametrize eğri, bir aralıktan $\mathbb{R}^n$'ye giden sürekli bir $\boldsymbol{\gamma}$ dönüşümüdür. $\boldsymbol{\gamma}'$ hız vektörü koordinat koordinat alınan türevdir, hızı da $\lVert \boldsymbol{\gamma}' \rVert$'dir (@def:parametrized-curve, @def:cur-velocity). $C^1$ sınıfından bir eğri, hız vektörü hiçbir zaman $\mathbf{0}$ olmuyorsa regülerdir (@def:regular-curve).
- $L(\boldsymbol{\gamma})$ yay uzunluğu, eğriye içten çizilen çokgenlerin uzunluklarının supremumudur (@def:arc-length). İnceltme bir çokgeni uzatır ve komşu aralıklar üzerindeki uzunluklar toplanır (@prop:cur-length-additive).
- $C^1$ sınıfından bir eğrinin uzunluğu $\int_a^b \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$'dir (@thm:arc-length-integral). İspat, $\lVert \int \mathbf{f} \rVert \le \int \lVert \mathbf{f} \rVert$ eşitsizliğini (@lem:cur-integral-norm) ve $\boldsymbol{\gamma}'$ türevinin düzgün sürekliliğini kullanır. $(t, t\sin(1/t))$ gibi sürekli bir eğrinin uzunluğu sonsuz olabilir (@ex:cur-non-rectifiable).
- $m$ eşit adımlı, içten çizilmiş çokgenlerin hatası $h^2$ mertebesindedir; hıza uygulanan Simpson kuralının hatası ise $h^4$ mertebesindedir (@alg:arc-length).
- Yeniden parametrizasyon uzunluğu değiştirmez (@prop:cur-length-invariant). Her regüler eğrinin yay uzunluğuyla, birim hızlı bir yeniden parametrizasyonu vardır (@thm:arc-length-parametrization).
- Birim hızlı bir eğrinin eğriliği $\kappa = \lVert \mathbf{T}' \rVert$'dir (@def:curvature). Herhangi bir parametre için $\kappa = \lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert / \lVert \boldsymbol{\gamma}' \rVert^3$, düzlemde de $\kappa = |x'y'' - y'x''| / (x'^2 + y'^2)^{3/2}$'dir (@prop:curvature-plane-formula). Yarıçapı $r$ olan bir çemberin eğriliği $1/r$'dir.
- Oskülatör çemberin yarıçapı $1/\kappa$'dır ve merkezi normal üzerinde, eğrinin büküldüğü taraftadır (@def:osculating-circle).
- $\kappa > 0$ olan bir uzay eğrisinin $\mathbf{T}, \mathbf{N}, \mathbf{B}$ Frenet çatısı (@def:frenet-frame) ve $\mathbf{B}' = -\tau\mathbf{N}$ koşulunu sağlayan $\tau$ burulması vardır (@def:torsion). Frenet denklemleri $\mathbf{T}' = \kappa\mathbf{N}$, $\mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B}$ ve $\mathbf{B}' = -\tau\mathbf{N}$'dir (@thm:frenet-equations). Bir helisin eğriliği ve burulması sabittir; $\tau = 0$ olan bir eğri bir düzlemde yer alır (@prop:cur-torsion-zero-planar).
- $(\cos t, \sin t)$ noktası birim hızla hareket eder. Bu yüzden $(1, 0)$ noktasından $(\cos\theta, \sin\theta)$ noktasına giden yayın uzunluğu $\theta$'dır ve birim çemberin çevresi $2\pi$'dir (@prop:circle-arc-length).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\ell(\boldsymbol{\gamma}, P)$ | köşeleri bir $P$ bölüntüsünün noktalarında olan, eğriye içten çizilmiş çokgenin uzunluğu | @sec:cur-arc-length |
| $L(\boldsymbol{\gamma})$ | bir eğrinin yay uzunluğu, içten çizilmiş çokgenlerinin uzunluklarının supremumu | @sec:cur-arc-length |
| $\kappa(s)$ | bir eğrinin $s$ parametresindeki eğriliği | @sec:cur-curvature |
| $\mathbf{T}(s)$ | regüler bir eğrinin birim teğet vektörü | @sec:cur-frenet |
| $\mathbf{N}(s)$ | eğriliği pozitif olan bir eğrinin asal normal vektörü | @sec:cur-frenet |
| $\mathbf{B}(s)$ | bir uzay eğrisinin binormal vektörü, $\mathbf{T}$ ile $\mathbf{N}$'nin vektörel çarpımı | @sec:cur-frenet |
| $\tau(s)$ | bir uzay eğrisinin $s$ parametresindeki burulması | @sec:cur-frenet |
