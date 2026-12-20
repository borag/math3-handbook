---
title: Mutlak süreklilik
source: content/N6-measure/09-radon-nikodym/04-radn-absolute.md
source_hash: "256929d9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yoğunluklu bir ölçü, $\nu = g \cdot \mu$, $\mu(A) = 0$ olan her $A$ kümesine $0$ değerini verir (@prop:mct-density-measure). Bir sonraki kısım, bu özelliği yoğunluğun varlığı için bir teste dönüştürür.

::: definition def:radn-absolutely-continuous (Mutlak süreklilik)
$\mu$, $\mathcal{A}$ üzerinde bir ölçü olsun ve $\nu$, $\mathcal{A}$ üzerinde bir ölçü ya da işaretli ölçü olsun. $\mu(A) = 0$ olan her $A \in \mathcal{A}$ için $\nu(A) = 0$ ise $\nu$'ye, $\mu$'ye göre **mutlak sürekli** (absolutely continuous) denir. Bunu $\nu \ll \mu$ ile yazarız.
:::

$\mu(A) = 0$ ise $A$'nın her ölçülebilir alt kümesi de $\mu$-sıfır kümesidir. Bu yüzden işaretli bir ölçü için $\nu \ll \mu$, $\mu$-sıfır kümelerinin $\nu$ için de sıfır kümesi olması demektir. Bu, ancak ve ancak $|\nu| \ll \mu$ ise doğrudur; bu da ancak ve ancak $\nu^+ \ll \mu$ ve $\nu^- \ll \mu$ ise doğrudur.

Mutlak süreklilik ile karşılıklı tekillik birbirinin karşıtıdır. $\nu \ll \mu$ ve $\nu \perp \mu$ ise $\mu(E) = 0$ ve $\nu(X \setminus E) = 0$ olacak şekilde bir $E$ alın. O zaman $\nu(E) = 0$ da olur, yani $\nu = 0$ olur. @fig:radn-singular, $[0, 1]$ üzerinde üç ölçüyü gösterir; her biri öbür ikisine göre tekildir.

::: figure fig:radn-singular {fig=n6-radn-singular width=0.95}
$[0, 1]$ üzerindeki üç ölçünün $x \mapsto \lambda([0, x])$ dağılım fonksiyonları. Solda: Lebesgue ölçüsü $m$, yani $y = x$ doğrusu. Ortada: $\delta_{1/2}$ nokta kütlesi, tek bir sıçrama. Sağda: Cantor ölçüsü $\mu_c$, yani Cantor fonksiyonu $c$. Her grafiğin altında kalın bir çizgi ya da bir nokta, ölçünün tamamını taşıyan bir kümeyi gösterir: $m$ için $[0, 1]$, sonra $\{\frac12\}$, sonra Cantor kümesi $C$. $C$ kümesi, yapımının 4. düzeyinde, 16 aralık olarak çizilmiştir. $m(C \cup \{\frac12\}) = 0$ olduğundan $[0, 1] \setminus (C \cup \{\frac12\})$ kümesi de $m$'yi taşır.
:::

::: example ex:radn-lebesgue-dirac-cantor (Üç tekil ölçü)
1. $\delta_{1/2}$, $m$'ye göre mutlak sürekli değildir: $m(\{\frac12\}) = 0$ ama $\delta_{1/2}(\{\frac12\}) = 1$. Dağılım fonksiyonu sıçrar.
2. @prop:omeas-cantor-measure ile verilen Cantor ölçüsü $\mu_c$ için $\mu_c([0, 1] \setminus C) = 0$ ve $m(C) = 0$ olduğundan $\mu_c \perp m$ olur. Dağılım fonksiyonu $c$ süreklidir, bu yüzden $\mu_c$'nin nokta kütlesi yoktur. Dağılım fonksiyonunun sürekli olması mutlak sürekliliği vermez.
3. $\frac12$ noktası orta üçte birlik aralıktadır, yani $C$ içinde değildir. Dolayısıyla $\delta_{1/2} \perp \mu_c$ de olur.
:::

Ad, integralin mutlak sürekliliğinde olduğu gibi (@thm:lint-absolute-continuity) bir $\varepsilon$-$\delta$ koşulundan gelir.

::: theorem thm:radn-epsilon-delta (Mutlak sürekliliğin ε-δ biçimi)
$\mu$ bir ölçü olsun ve $\nu$, $\nu \ll \mu$ olan işaretli bir ölçü olsun. Her $\varepsilon > 0$ için öyle bir $\delta > 0$ vardır ki $\mu(A) < \delta$ olan her $A \in \mathcal{A}$ için $|\nu|(A) < \varepsilon$ olur.
:::

İspatı @exr:radn-epsilon-delta-proof verir. İddia yanlışsa $\mu(A_n) < 2^{-n}$ ve $|\nu|(A_n) \ge \varepsilon$ olan $A_n$ kümeleri vardır. Borel ve Cantelli'nin birinci lemması $\limsup_n A_n$ kümesini $\mu$-sıfır kümesi yapar. Yukarıdan süreklilik ise ona en az $\varepsilon$ kadar $|\nu|$-ölçüsü verir. Bu adım $|\nu|$'nin sonlu olmasını gerektirir. $(0, 1)$ üzerinde $m$'ye göre mutlak sürekli olan $\nu(A) = \int_A \frac{dx}{x}$ sonsuz ölçüsü için teorem geçerli değildir: $(0, \delta)$ aralıklarının uzunluğu küçüktür ama $\nu$-ölçüsü sonsuzdur.

::: check chk:radn-absolute
1. $\mathcal{B}(\mathbb{R})$ üzerinde $m$, $\delta_0$'a göre mutlak sürekli midir? $\mathcal{B}(\mathbb{R})$ üzerindeki sayma ölçüsü $m$'ye göre mutlak sürekli midir?
2. $f \ge 0$ integrallenebilir olmak üzere $\nu = f \cdot m$ olsun. $\nu \ll m$ ve $\nu \perp \mu_c$ olduğunu gösterin.
3. $\mu_c$'yi taşıyan ve Lebesgue ölçüsü $0$ olan bir küme ile $m$'yi taşıyan ve $\mu_c$-ölçüsü $0$ olan bir küme verin.
:::
