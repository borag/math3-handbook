---
title: Özet
source: content/A2-advanced-linear-algebra/03-duality/summary.md
source_hash: "e47f3c58"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $V$ üzerinde bir doğrusal fonksiyonel, bir $V \to F$ doğrusal dönüşümüdür. Fonksiyoneller $V^{*} = \operatorname{Hom}(V, F)$ dual uzayını oluşturur. $F^n$ üzerinde bir fonksiyonel bir satırdır. Bir noktada değerlendirme, integral ve iz birer fonksiyoneldir. Sıfırdan farklı bir fonksiyonelin çekirdeğinin eş boyutu 1'dir.
- $V$'nin bir $b_1, \dots, b_n$ tabanının, $\varphi_i(b_j) = \delta_{ij}$ olan bir $\varphi_1, \dots, \varphi_n$ dual tabanı vardır. Bu yüzden $\dim V^{*} = \dim V$ olur (@thm:dual-basis). $\varphi_i$ fonksiyonelleri koordinatları okur ve $F^n$ içinde $B^{-1}$'in satırlarıdır (@alg:dual-basis). Her $\varphi_i$ tabanın tamamına bağlıdır.
- İz, bir çarpan farkıyla, matrisler üzerinde $f(XY) = f(YX)$ sağlayan tek fonksiyoneldir (@prop:dual-trace-unique).
- $V$'den $V^{**}$ ikinci dualine giden $E(v) = \operatorname{ev}_v$ değerlendirme dönüşümü her boyutta bire birdir. Bir tabana ihtiyaç duymaz ve sonlu boyutta bir izomorfizmadır (@thm:dual-double-dual). Sonsuz boyutta örten değildir.
- Bir $W$ alt uzayının sıfırlayanı $W^0$, $W$ üzerinde sıfır olan fonksiyonellerin kümesidir. $V/W$'nin dualidir ve $\dim W + \dim W^0 = \dim V$ olur (@thm:dual-annihilator-dimension). $W \mapsto W^0$ eşlemesi $V$'nin alt uzaylarını $V^{*}$'nin alt uzaylarıyla eşleştirir ve içermeyi tersine çevirir.
- $T \colon V \to W$ dönüşümünün dual dönüşümü, $W^{*}$'dan $V^{*}$'ya giden $T'(\psi) = \psi \circ T$ dönüşümüdür. Dual tabanlardaki matrisi devriktir (@thm:dual-map-matrix) ve $(ST)' = T'S'$ olur.
- $\ker T' = (\operatorname{im} T)^0$ ve $\operatorname{im} T' = (\ker T)^0$ olur. Bu yüzden $\operatorname{rank} T' = \operatorname{rank} T$ olur ve bu, satır rankı ile sütun rankının eşitliğidir (@thm:dual-map-rank).
- Eş boyutu 1 olan alt uzaylar, sıfırdan farklı fonksiyonellerin çekirdekleridir. $m$ bağımsız homojen denklemin çözüm kümesinin boyutu $n - m$ olur.
- Farklı $t_0, \dots, t_n$ düğümleri için $\mathcal{P}_n$'nin Lagrange tabanının dual tabanı $\operatorname{ev}_{t_i}$ değerlendirme fonksiyonelleridir (@prop:dual-lagrange). Bu yüzden $p = \sum_i p(t_i) l_i$ olur ve integral gibi her $\Lambda$ fonksiyoneli $\sum_i \Lambda(l_i) \operatorname{ev}_{t_i}$ biçiminde yazılır. Bu, kuadratür kurallarının ağırlıklarını verir; örneğin Simpson kuralı için $\frac16, \frac23, \frac16$.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V^{*}$ | bir vektör uzayının dual uzayı | @sec:dual-functionals |
| $\operatorname{ev}_{t}$ | bir noktada ya da bir vektörde değerlendirme, bir fonksiyonel olarak | @sec:dual-functionals |
| $V^{**}$ | bir vektör uzayının ikinci duali | @sec:dual-double-dual |
| $W^0$ | bir alt uzayın sıfırlayanı | @sec:dual-annihilators |
| $T'$ | bir doğrusal dönüşümün dual dönüşümü | @sec:dual-map |
