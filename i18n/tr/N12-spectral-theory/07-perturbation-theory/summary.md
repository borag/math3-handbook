---
title: "Özet"
source: content/N12-spectral-theory/07-perturbation-theory/summary.md
source_hash: "c04cba04"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\lVert B x \rVert \le a \lVert A x \rVert + b \lVert x \rVert$ ise $B$, $A$-sınırlıdır; göreli sınır, $\lVert B (A - i\mu)^{-1} \rVert$'nin limitidir (@prop:krel-relative-resolvent).
- Kato-Rellich: göreli sınırı $1$'den küçük olan simetrik bir pertürbasyon öz-eşlenikliği, tanım kümesini, öz tanım kümelerini ve bir alt sınırı korur (@thm:krel-kato-rellich). Demek ki $V \in L^2(\mathbb{R}^3) + L^\infty(\mathbb{R}^3)$ olan $-\Delta + V$, aralarında hidrojen de olmak üzere, $H^2$ üzerinde öz-eşleniktir (@thm:krel-kato).
- KLMN: $1$'den küçük bir form sınırı, alttan sınırlı öz-eşlenik bir operatör verir (@thm:krel-klmn). Hardy eşitsizliğiyle birlikte, $c < \frac14$ için $-\Delta - c/|x|^2$'yi tanımlar (@thm:krel-hardy); nokta etkileşimi bir form toplamıdır (@prop:krel-delta).
- Riesz izdüşümleri spektrumun bir çemberin içindeki parçasını ayırır (@prop:krel-riesz-projection) ve sonlu katlı yalıtılmış özdeğerler kararlıdır (@thm:krel-stability).
- (A) tipi bir analitik ailede basit yalıtılmış özdeğerler analitiktir (@thm:krel-rellich); Rayleigh-Schrödinger katsayıları @prop:krel-rayleigh-schrodinger, türevi @prop:krel-hellmann-feynman verir. Bağlaşım kesişmeleri önler (@ex:krel-crossing).
- Anharmonik serinin yakınsaklık yarıçapı $0$'dır, ama seri asimptotiktir (@eq:krel-anharmonic-series, @eq:krel-bender-wu).
- Güçlü rezolvent limitleri spektruma bir şey ekleyemez, norm rezolvent limitleri ondan bir şey çıkaramaz da (@thm:krel-spectral-continuity); bir öz tanım kümesi üzerinde yakınsama güçlü rezolvent yakınsaması verir (@eq:krel-core-test, @ex:krel-boxes).
- Hermite tabanı kesin matrisleri ve temel durumları verir; Bender-Wu indirgeme bağıntısı seriyi kesin olarak verir (@alg:krel-hermite-matrix, @alg:krel-bender-wu).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $c(\mu)$ | $B (A - i \mu)^{-1}$'in normu | @sec:krel-relative |
| $H_\alpha$ | $-\frac{d^2}{dx^2} + \alpha \delta$ nokta etkileşimi | @sec:krel-klmn |
| $P_\Gamma$ | bir $\Gamma$ çemberinin Riesz izdüşümü | @sec:krel-riesz |
| $T(\beta)$ | (A) tipi bir analitik aile | @sec:krel-analytic |
| $E_k$ | Rayleigh-Schrödinger serisinin $k$ numaralı katsayısı | @sec:krel-analytic |
| $H_{osc}$ | $-\frac{d^2}{dx^2} + x^2$ salınıcısı | @sec:krel-anharmonic |
| $H(\beta)$ | $-\frac{d^2}{dx^2} + x^2 + \beta x^4$ anharmonik salınıcısı | @sec:krel-anharmonic |
| $H_L$ | $(-L, L)$'nin Dirichlet Laplasyeni ile dışarıdaki $-1$'in toplamı | @sec:krel-convergence |
