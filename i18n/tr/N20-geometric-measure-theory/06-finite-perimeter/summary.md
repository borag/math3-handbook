---
title: Özet
source: content/N20-geometric-measure-theory/06-finite-perimeter/summary.md
source_hash: "25576b73"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $|Du|(U)$ değişimi, vektör alanları üzerinden alınan bir supremumdur (@def:fper-bv). Bu, bir $Du$ vektör ölçüsünün toplam değişimidir (@prop:fper-derivative). $E$'nin çevresi $1_E$'nin değişimidir (@def:fper-perimeter) ve Lipschitz sınır için bu çevre alana eşittir (@prop:fper-lipschitz).
- Çevre alttan yarı süreklidir (@prop:fper-semicontinuous). Bir limit, piksel kümelerinde olduğu gibi çevre kaybedebilir ama hiç çevre kazanamaz.
- Pürüzsüz fonksiyonlar bir BV fonksiyonuna, değişimler de yakınsayacak şekilde yaklaşır (@thm:fper-approximation). Bir yuvarın içindeki, çevreleri sınırlı kümelerin yakınsak bir alt dizisi vardır (@thm:fper-compactness).
- $u$'nun değişimi, üst düzey kümelerinin çevrelerinin integralidir (@thm:fper-coarea). Bu yüzden pürüzsüz kümeler, ölçüsü ve çevresi sonlu olan her kümeye yaklaşır (@cor:fper-smooth-sets).
- $n \ge 2$ için bir yuvarın küçük parçasının ölçüsü en çok $(C(n) P(E; B))^{n/(n-1)}$ olur (@thm:fper-relative).
- İndirgenmiş sınırın bir noktasında her iki tarafın yoğunluğu pozitiftir (@lem:fper-density) ve büyütmeler bir yarı uzaya yakınsar. İndirgenmiş sınır doğrultulabilirdir ve $|D1_E| = \mathcal{H}^{n-1} \llcorner \partial^*E$ olur (@thm:fper-degiorgi).
- İndirgenmiş sınır, yoğunluğu $\frac12$ olan noktalar ve esas sınır, $\mathcal{H}^{n-1}$ için bir sıfır kümesi farkıyla aynıdır (@thm:fper-federer). Bu, Gauss-Green formülünü verir (@cor:fper-gauss-green).
- Birleşimin ve kesişimin çevrelerinin toplamı en çok $P(E) + P(F)$ toplamı kadardır (@prop:fper-union).
- Sınırlı bir açık kümenin dışında veriler sabit tutulduğunda, çevresi en küçük olan bir küme vardır (@thm:fper-plateau). Bir ızgara üzerinde bu, bir minimum kesimdir (@alg:fper-min-cut).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $Du$ | sınırlı değişimli bir $u$ fonksiyonunun türevi, bir vektör ölçüsü | @sec:fper-definition |
| $\lvert Du \rvert(V)$ | $u$'nun $V$ açık kümesindeki değişimi | @sec:fper-definition |
| $P(E; U)$ | bir $E$ kümesinin $U$ açık kümesindeki çevresi; $U = \mathbb{R}^n$ için $P(E)$ yazılır | @sec:fper-definition |
| $\nu_E$ | bir $E$ kümesinin dış normali | @sec:fper-reduced |
| $\partial^*E$ | bir $E$ kümesinin indirgenmiş sınırı | @sec:fper-reduced |
| $E^{(t)}$ | bir $E$ kümesinin $t$ yoğunluklu noktalarının kümesi | @sec:fper-gauss-green |
| $\partial^eE$ | bir $E$ kümesinin esas sınırı | @sec:fper-gauss-green |
