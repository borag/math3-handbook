---
title: Regüler yüzeyler altmanifold olarak
source: content/G4-manifolds/03-submersions-immersions/08-sie-link-g3.md
source_hash: "9cc56aec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

G3, $\mathbb{R}^3$ içindeki yüzeyleri parametrizasyonlar yoluyla inceledi ve grafiklerin ile regüler seviye kümelerinin yüzey olduğunu ispatladı. Bu kısım, G3'teki yüzeylerin $\mathbb{R}^3$'ün $2$ boyutlu gömülü altmanifoldları olduğunu ve onun iki ana teoreminin bu bölümdeki teoremlerin özel durumları olduğunu gösterir.

## Regüler yüzeyler gömülü altmanifoldlardır {#sec:sie-link-g3-surfaces link=G3}

$S \subseteq \mathbb{R}^3$ bir [[regular-surface|regüler yüzey]] olsun (@def:rsf-regular-surface). @prop:smf-regular-surface gereğince $S$, haritaları [[surface-parametrization|parametrizasyonlarının]] $\mathbf{x}^{-1}$ terslerinden oluşan pürüzsüz bir $2$-manifolddur. $\mathbf{x}^{-1}$ haritasında ve $\mathbb{R}^3$'ün birim haritasında, $\iota$ içerme dönüşümünün yerel temsilcisi $\mathbf{x}$'tir. Tanımın 3. koşulu gereğince diferansiyeli bire birdir, bu yüzden $\iota$ bir daldırmadır. Koşul 2 gereğince $\mathbf{x}$, $S$'nin $V \cap S$ açık kümesi üzerine, alt uzay topolojisinde bir homeomorfizmadır. Dolayısıyla $S$ manifoldunun topolojisi alt uzay topolojisidir. Böylece $\iota$ pürüzsüz bir gömmedir ve $S$, $\mathbb{R}^3$'ün $2$ boyutlu gömülü altmanifoldudur.

Tersine, $S$, $\mathbb{R}^3$'ün $2$ boyutlu gömülü altmanifoldu ve $(V, \varphi)$ bir dilim haritası olsun. $(u, v, 0) \in \varphi(V)$ olan $(u, v)$ çiftlerinin açık kümesi üzerinde $\mathbf{x}(u, v) = \varphi^{-1}(u, v, 0)$ dönüşümü pürüzsüzdür, $V \cap S$ üzerine bir homeomorfizmadır ve diferansiyeli bire birdir, çünkü $\varphi^{-1}$ bir difeomorfizmadır. Yani $\mathbf{x}$, G3 anlamında bir parametrizasyondur ve $S$ bir regüler yüzeydir. İki kavram uyuşur ve @thm:sie-slice-chart içindeki teklik gereğince pürüzsüz yapılar da uyuşur.

G3'ün teoremleri artık bu bölümden çıkar.

- @thm:rsf-level-set, $W \subseteq \mathbb{R}^3$ açık kümesi üzerindeki bir $F \colon W \to \mathbb{R}$ fonksiyonu için, $m - n = 3 - 1 = 2$ ile @thm:sie-regular-level-set ile aynıdır. @eq:sie-kernel çekirdek formülü, $\mathbf{p}$ noktasındaki teğet düzlemin $\nabla F(\mathbf{p})$'ye ortogonal düzlem olduğunu söyler.
- @thm:rsf-graph, $m = 2$ ve $n = 1$ için @prop:sie-graph ile aynıdır. Onun $(x, y, z) \mapsto (x, y, z - f(x, y))$ dilim haritası grafiği düzleştirir.
- @prop:rsf-local-graph, her regüler yüzeyin yerel olarak bir koordinat düzlemi üzerinde grafik olduğunu söyler. Bu, @prop:sie-graph içindeki dilim haritasının tersten okunuşudur. Rank teoreminden de çıkar: $S$'nin, $d\mathbf{x}$'in rankının $2$ olduğu bir koordinat düzlemine izdüşümü bir yerel difeomorfizmadır.
- @prop:rsf-cone, $x^2 + y^2 = z^2$ konisinin tepe noktasında regüler olmadığını gösterir. @sec:sie-level-sets kısmında teğet vektörlerle ikinci bir ispat verilir: koni üzerindeki doğruların tepe noktasındaki hızları $\mathbb{R}^3$'ü gerer.

Yeni bakış ne katar? Birincisi, ortam uzayı herhangi bir manifold olabilir, bu yüzden matris grupları ile küreler arasındaki dönüşümlerin seviye kümeleri aynı teoremle kapsanır. İkincisi, G3'te kendini kesen bir yüzeye yer yoktu. Diferansiyeli bire bir olan bir parametrize yüzey, örneğin simidin kendini kesme eğrisi içeren bir daldırması, artık ya bir daldırılmış altmanifolddur ya da bire bir olmayan bir daldırmadır. Üçüncüsü, @thm:sie-slice-chart içindeki teklik, bir regüler yüzeyin pürüzsüz yapısının seçilen parametrizasyonlara değil yalnızca kümeye bağlı olduğunu gösterir.

::: check chk:sie-link-g3
1. Yarıçapı $2$ olan küreyi bir regüler seviye kümesi olarak yazın ve $(0, 0, 2)$ noktasındaki teğet düzlemini verin.
2. $z = x^2 - y^2$ yüzeyi bir grafiktir. Onun tamamını kaplayan bir dilim haritası verin.
:::
