---
title: "Özet"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/summary.md
source_hash: "02dd61da"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir jeodezik, $D_t \gamma' = 0$ olan bir eğridir (@def:rgeo-geodesic). Bir haritada bu, @eq:rgeo-geodesic denklemidir. Hızı sabittir ve izometriler jeodezikleri jeodeziklere götürür.
- Her $v \in TM$ için en geniş bir aralık üzerinde tek bir $\gamma_v$ jeodeziği vardır. $\gamma_v'$ eğrileri, $TM$ üzerindeki pürüzsüz bir alanın akışıdır. Kompakt bir manifold üzerinde bütün zamanlar için tanımlıdırlar (@thm:rgeo-geodesic-flow).
- $\mathbb{R}^n$'nin, $S^n$'nin ve $\mathbb{H}^n$'nin jeodeziklerini @eq:rgeo-models verir.
- $\exp_p(v) = \gamma_v(1)$, $0$'ın yakınında bir difeomorfizmadır ve $0$'daki türevi $1$'dir (@prop:rgeo-exp-local). Her noktanın yakınında tek bir yarıçap bütün merkezler için işe yarar (@lem:rgeo-uniformly-normal).
- Normal koordinatlarda merkezde $g_{ij} = \delta_{ij}$ ve $\Gamma^k_{ij} = 0$'dır (@prop:rgeo-normal-coordinates).
- Bağlantılı bir manifoldun bir yerel izometrisini, tek bir noktadaki değeri ve türevi belirler (@thm:rgeo-isometry-rigidity). Bir izometrinin sabit noktalarının bileşenleri tamamen jeodeziktir (@prop:rgeo-fixed-set).
- $p$'den çıkan ışınlar jeodezik kürelere ortogonal kalır (@thm:rgeo-gauss-lemma). Dolayısıyla bir normal yuvarda radyal jeodezikler en kısa eğrilerdir ve $d(p, \exp_p v) = |v|$'dir (@thm:rgeo-locally-shortest).
- Jeodeziklerin kısa parçaları en kısadır ve sabit hızlı en kısa eğriler jeodeziktir (@cor:rgeo-shortest-is-geodesic). Kompakt bir manifold üzerinde $\operatorname{inj}(M) > 0$'dır (@prop:rgeo-injectivity-compact).
- @eq:rgeo-first-variation birinci varyasyonu, enerjinin kritik eğrilerinin jeodezikler olduğunu gösterir (@cor:rgeo-critical). Altmanifoldlar arasındaki en kısa eğriler onlara ortogonaldir (@cor:rgeo-perpendicular).
- Küçük yuvarlar kuvvetli dışbükeydir (@thm:rgeo-convex). Dolayısıyla her manifoldun bir iyi örtüsü vardır (@cor:rgeo-good-cover).
- Bir $X$ Killing alanı $\langle X, \gamma' \rangle$ sabitini verir (@prop:rgeo-killing-clairaut). İki yanlı değişmez bir metrik için jeodezikler $g \exp(tX)$'tir (@prop:rgeo-lie-group).
- Bir anda yatay olan bir jeodezik her zaman yataydır ve izdüşümü bir jeodeziktir (@prop:rgeo-horizontal). $\mathbb{CP}^n$'nin bütün jeodezikleri kapalıdır ve uzunlukları $\pi$'dir (@ex:rgeo-cpn).
- Mertebesi $4$ olan adımlar bir jeodeziği izler (@alg:rgeo-flow), Newton adımları ise iki nokta arasında bir jeodezik bulur (@alg:rgeo-shooting).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\gamma_v$ | $0$ anındaki hız vektörü $v$ olan jeodezik | @sec:rgeo-geodesics |
| $UM$ | $M$'nin birim teğet demeti | @sec:rgeo-geodesics |
| $\exp_p$ | $p$'deki üstel dönüşüm | @sec:rgeo-exp |
| $B_\rho(p)$ | $d$ uzaklığının açık yuvarı | @sec:rgeo-gauss |
| $\operatorname{inj}(p)$ | $p$'deki injektiflik yarıçapı | @sec:rgeo-gauss |
| $L(c)$ | $c$ eğrisinin uzunluğu | @sec:rgeo-first-variation |
| $E(c)$ | $c$ eğrisinin enerjisi | @sec:rgeo-first-variation |
