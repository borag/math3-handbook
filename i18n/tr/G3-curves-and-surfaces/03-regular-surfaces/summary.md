---
title: Özet
source: content/G3-curves-and-surfaces/03-regular-surfaces/summary.md
source_hash: "603a7820"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Regüler yüzey, her noktasının bir koordinat haritası olduğu bir $S \subseteq \mathbb{R}^3$ kümesidir (@def:rsf-regular-surface). Koordinat haritası, düzlemin açık bir kümesinin pürüzsüz bir dönüşümüdür. Bu dönüşüm, $S$'nin açık bir parçası üzerine bir homeomorfizmadır ve birebir bir diferansiyele sahiptir. Kürenin altı grafik haritası, enlem ve boylamla bir haritası ve iki stereografik haritası vardır (@prop:rsf-stereographic).
- Pürüzsüz bir fonksiyonun grafiği ve bir regüler $c$ değerinin $F^{-1}(c)$ seviye kümesi regüler yüzeylerdir (@thm:rsf-graph, @thm:rsf-level-set). Her regüler yüzey, yerel olarak bir koordinat düzlemi üzerinde bir grafiktir (@prop:rsf-local-graph) ve koni tepe noktasında regüler değildir (@prop:rsf-cone).
- İki harita arasındaki parametre değişimi bir difeomorfizmadır (@thm:rsf-change-of-parameters). Bu yüzden yüzeyler üzerindeki pürüzsüz fonksiyonlar ve pürüzsüz dönüşümler, her noktanın çevresinde tek bir haritada test edilebilir (@def:rsf-smooth-function, @def:rsf-smooth-map).
- $T_{\mathbf{p}}S$ teğet düzlemi, $S$ üzerinde $\mathbf{p}$'den geçen eğrilerin hız vektörlerinin kümesidir. Bu küme $d\mathbf{x}$'in görüntüsüdür, $\mathbf{x}_u$ ve $\mathbf{x}_v$ tarafından gerilir ve bir seviye kümesi için $\nabla F(\mathbf{p})^\perp$'dir (@thm:rsf-tangent-plane, @cor:rsf-level-tangent). Pürüzsüz bir dönüşümün teğet düzlemler arasında doğrusal bir diferansiyeli vardır ve diferansiyelin tersinir olduğu yerde dönüşüm bir yerel difeomorfizmadır (@prop:rsf-differential, @thm:rsf-inverse-function).
- Bir yüzey, üzerinde sürekli bir birim normal alan varsa yönlendirilebilirdir. Bu ancak ve ancak yüzeyin, parametre değişimlerinin Jacobi determinantları pozitif olan bir atlası varsa geçerlidir (@thm:rsf-orientable-atlas). Regüler değerlerin seviye kümeleri yönlendirilebilirdir (@prop:rsf-level-orientable), Möbius şeridi ise değildir.
- Dönel yüzeyler regülerdir (@prop:rsf-revolution). $\boldsymbol{\alpha}(t) + v\,\mathbf{w}(t)$ biçimindeki bir regle yüzey, $\boldsymbol{\alpha}' \times \mathbf{w} + v\,\mathbf{w}' \times \mathbf{w} \ne \mathbf{0}$ olan yerlerde regülerdir ve tek kanatlı hiperboloit çift regle yüzeydir (@prop:rsf-hyperboloid-ruled). Bir eğri çevresindeki $r$ yarıçaplı tüp, $r\kappa\cos\theta \ne 1$ olan yerlerde regülerdir (@eq:rsf-tube-normal).
- Bilgisayarda normaller, merkezî farkların vektörel çarpımlarından elde edilir. Bir ızgara testi alan elemanını alttan sınırlar ve bir üçgen ağı alanı $1/n^2$ mertebesinde bir hatayla yaklaştırır (@alg:rsf-surface, @alg:rsf-mesh). Bu testler, Enneper yüzeyinin gösterdiği gibi, regülerliği ya da bir haritanın birebir olduğunu ispatlamaz.
