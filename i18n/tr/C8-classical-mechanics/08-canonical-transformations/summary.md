---
title: "Özet"
source: content/C8-classical-mechanics/08-canonical-transformations/summary.md
source_hash: "28f24a94"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Kanonik bir dönüşüm simplektik formu korur (@def:cano-canonical-transformation). Buna denk olarak, her $H$ için $X_{H \circ \Phi}$'yi $X_H$'ye taşır (@prop:cano-fields). Tek bir $H$ yetmez.
- Dört test uyuşur: $\Phi^*\bar\omega = \omega$, bütün parantezlerin korunması, $D^{\mathsf T}JD = J$ ve $DJD^{\mathsf T} = J$ (@thm:cano-characterization, @prop:cano-linear).
- Parantez $\{f, g\} = \omega(X_f, X_g) = X_gf$'dir (@def:cano-poisson-bracket). Jacobi özdeşliğini sağlar (@thm:cano-jacobi-identity) ve $[X_f, X_g] = -X_{\{f, g\}}$'dir (@prop:cano-bracket-fields).
- Hareket boyunca $f' = \partial f/\partial t + \{f, H\}$'dir (@prop:cano-first-integral). İki integralin parantezi bir integraldir, ama bilinen bir integral olabilir (@thm:cano-poisson-theorem).
- $\{M_1, M_2\} = M_3$ ve döngüsel biçimleri geçerlidir (@prop:cano-angular-brackets). $H < 0$ için $\mathbf{M}$ ve $\mathbf{D}$ Kepler integralleri $\mathfrak{so}(4)$'ün bir kopyasını gerer (@prop:cano-kepler-algebra).
- Hamilton akışları ve kotanjant yükseltmeler kanoniktir (@prop:cano-cotangent-lift). Yükseltilmiş bir simetrinin fonksiyonu $\langle p, \xi_Q \rangle$'dur (@prop:cano-momentum-map).
- Her noktanın yakınında her simplektik form, bir haritada $\sum dq^i \wedge dp_i$'dir (@thm:cano-darboux). Düzlemde haritayı bir integral verir (@prop:cano-darboux-planar).
- Simplektik Euler ve Störmer-Verlet'in adımları kanoniktir (@prop:cano-euler-canonical, @prop:cano-verlet-canonical). Çalıştırmalarımızda enerji hataları uzun süreler boyunca aynı düzeyde kalır, ama konumun hatası büyür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Phi$, $\Phi^*\bar\omega$ | kanonik bir dönüşüm ve bir formun geri çekmesi | @sec:cano-opening |
| $J$, $P$ | formun matrisi ve doğrusal bir kanonik dönüşüm | @sec:cano-opening |
| $K_a$, $L_a$ | bir darbe ve bir sürüklenme | @sec:cano-opening |
| $\{f, g\}$ | Poisson parantezi | @sec:cano-poisson |
| $\mathbf{M}$, $\mathbf{A}$, $\mathbf{D}$ | açısal momentum, Runge-Lenz vektörü ve onun ölçeklenmiş biçimi | @sec:cano-integrals |
| $D$ | bir dönüşümün kısmi türevlerinin matrisi | @sec:cano-tests |
| $\hat{h}$, $M_\xi$ | kotanjant yükseltme ve momentum dönüşümünün bir bileşeni | @sec:cano-tests |
| $S_h$ | Störmer-Verlet'in bir adımı | @sec:cano-integrators |
| $\tilde{H}$, $\tilde{H}_h$ | değiştirilmiş Hamilton fonksiyonu ve onun ilk kısmı | @sec:cano-link-c1 |
