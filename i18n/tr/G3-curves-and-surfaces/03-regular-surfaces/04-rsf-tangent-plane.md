---
title: Teğet düzlem ve diferansiyel
source: content/G3-curves-and-surfaces/03-regular-surfaces/04-rsf-tangent-plane.md
source_hash: "3059423e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Regüler bir yüzeyin her noktasında teğet vektörlerden oluşan bir düzlem vardır. Bu düzlem, yüzey üzerinde o noktadan geçen eğrilerin hız vektörlerinin kümesidir. Bir haritada bu düzlemi $\mathbf{x}_u$ ve $\mathbf{x}_v$ gerer. Bir seviye kümesinde ise düzlem, gradyana ortogonal olan düzlemdir. Yüzeyler arasındaki pürüzsüz bir dönüşümün bir diferansiyeli vardır. Bu diferansiyel, teğet düzlemler arasında doğrusal bir dönüşümdür ve ters fonksiyon teoremi onun için de geçerlidir.

## Teğet vektörler

Bütün değerleri bir $S$ yüzeyinde olan pürüzsüz bir $\boldsymbol{\alpha} \colon (-\varepsilon, \varepsilon) \to \mathbb{R}^3$ dönüşümüne bir [yüzey üzerinde eğri]{.idx} denir.

::: definition def:rsf-tangent-plane (Teğet düzlem)
$S$ regüler bir yüzey ve $\mathbf{p} \in S$ olsun. $\mathbf{w} \in \mathbb{R}^3$ vektörü, $S$ üzerinde $\boldsymbol{\alpha}(0) = \mathbf{p}$ olan bir $\boldsymbol{\alpha}$ eğrisi için $\mathbf{w} = \boldsymbol{\alpha}'(0)$ ise $S$'nin $\mathbf{p}$ noktasındaki bir [teğet vektör]{.idx}üdür. $\mathbf{p}$ noktasındaki teğet vektörlerin kümesine **teğet düzlem** (tangent plane) denir ve $T_{\mathbf{p}}S$ ile gösterilir.
:::

::: lean def:rsf-tangent-plane
:::

Bu, N2'deki [[tangent-space-level-set|teğet uzay]] (@def:tangent-space-level-set) kavramıdır. Yalnızca $C^1$ sınıfından eğrilerin yerine pürüzsüz eğriler kullanılır. Sıradaki teorem, “düzlem” adının doğru olduğunu gösterir.

::: theorem thm:rsf-tangent-plane (Bir haritada teğet düzlem) {lean="none: this library has only the inclusion of the image of the differential in the tangent plane, not the equality"}
$\mathbf{x} \colon U \to S$ bir parametrizasyon ve $\mathbf{x}(\mathbf{q}) = \mathbf{p}$ olsun. O zaman $T_{\mathbf{p}}S = d\mathbf{x}_{\mathbf{q}}(\mathbb{R}^2)$ olur. Bu, $\mathbf{0}$'dan geçen ve $\mathbf{x}_u(\mathbf{q})$ ile $\mathbf{x}_v(\mathbf{q})$ tarafından gerilen düzlemdir. Düzlem haritaya bağlı değildir.
:::

::: proof
$(a, b) \in \mathbb{R}^2$ olsun. $\boldsymbol{\alpha}(t) = \mathbf{x}(\mathbf{q} + t(a, b))$ eğrisi küçük $t$ için tanımlıdır, $S$ üzerindedir ve zincir kuralına göre $\boldsymbol{\alpha}'(0) = a\,\mathbf{x}_u + b\,\mathbf{x}_v$ olur. Demek ki $d\mathbf{x}_{\mathbf{q}}(\mathbb{R}^2) \subseteq T_{\mathbf{p}}S$.

Tersine, $\boldsymbol{\alpha}$, $S$ üzerinde $\boldsymbol{\alpha}(0) = \mathbf{p}$ olan bir eğri olsun. @lem:rsf-smooth-inverse içindeki $W$ ve $\mathbf{G}$'yi alın. Küçük $t$ için $\boldsymbol{\alpha}(t)$ noktası $W \cap S$ içindedir. Bu yüzden $\boldsymbol{\beta}(t) = \mathbf{G}(\boldsymbol{\alpha}(t))$, $U$ içinde $\mathbf{x}(\boldsymbol{\beta}(t)) = \boldsymbol{\alpha}(t)$ olan pürüzsüz bir eğridir. $\boldsymbol{\beta}(t) = (u(t), v(t))$ ise zincir kuralı şunu verir:
$$ \boldsymbol{\alpha}'(0) = u'(0)\,\mathbf{x}_u(\mathbf{q}) + v'(0)\,\mathbf{x}_v(\mathbf{q}) \in d\mathbf{x}_{\mathbf{q}}(\mathbb{R}^2) . $$ {#eq:rsf-velocity}
$T_{\mathbf{p}}S$ tanımı bir haritadan söz etmez, dolayısıyla düzlem her harita için aynıdır.
:::

@fig:rsf-tangent-plane içindeki resim, bir yüzey üzerindeki bir eğriyi ve onun teğet düzlemdeki hız vektörünü gösterir. İspattaki $\boldsymbol{\beta} = (u(t), v(t))$ eğrisi, $\boldsymbol{\alpha}$ eğrisinin koordinatlardaki hâlidir. @eq:rsf-velocity ise bu eğrinin hız vektörünün, $T_{\mathbf{p}}S$'nin $\mathbf{x}_u$, $\mathbf{x}_v$ tabanındaki koordinatlarının $(u'(0), v'(0))$ olduğunu söyler. $\mathbf{p} + T_{\mathbf{p}}S$ afin düzlemi, $S$'ye $\mathbf{p}$ noktasında değen düzlemdir. Bu, N2'de bir grafiğin [[tangent-plane|teğet düzlemi]] ve bir yama için @def:surf-tangent-plane içindeki düzlemdir.

::: figure fig:rsf-tangent-plane {fig=g3-rsf-tangent-plane width=0.75}
$\mathbf{p}$ noktası yakınında $z = (x^2 - y^2)/2$ eyeri, üzerinde $\mathbf{p}$'den geçen bir $\boldsymbol{\alpha}$ eğrisi, $\boldsymbol{\alpha}'(0)$ hız vektörü ve $\mathbf{x}_u$ ile $\mathbf{x}_v$ vektörleriyle birlikte $\mathbf{p} + T_{\mathbf{p}}S$ teğet düzlemi.
:::

::: corollary cor:rsf-level-tangent (Bir seviye kümesinin teğet düzlemi)
@thm:rsf-level-set içindeki gibi $S = F^{-1}(c)$ olsun. O zaman her $\mathbf{p} \in S$ için $T_{\mathbf{p}}S = \nabla F(\mathbf{p})^{\perp}$ olur.
:::

::: proof
$S$ üzerinde $\mathbf{p}$'den geçen bir $\boldsymbol{\alpha}$ eğrisi için her $t$'de $F(\boldsymbol{\alpha}(t)) = c$ olduğundan $\nabla F(\mathbf{p}) \cdot \boldsymbol{\alpha}'(0) = 0$ olur. Yani $T_{\mathbf{p}}S \subseteq \nabla F(\mathbf{p})^\perp$. $\nabla F(\mathbf{p}) \ne \mathbf{0}$ olduğundan ikisi de düzlemdir, bu yüzden eşittirler. Bu sonuç @prop:tangent-space-kernel önermesinde de vardır.
:::

::: lean cor:rsf-level-tangent
:::

$T_{\mathbf{p}}S$'ye ortogonal bir birim vektöre, $S$'nin $\mathbf{p}$ noktasındaki bir [birim normal]{.idx}i denir. İki tane vardır ve bir haritada şunlardır:
$$ \pm \frac{\mathbf{x}_u \times \mathbf{x}_v}{\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert} . $$ {#eq:rsf-unit-normal}
Bir seviye kümesi için bunlar $\pm \nabla F/\lVert \nabla F \rVert$ olur. $S^2$ küresinde $\mathbf{p}$ noktasındaki birim normaller $\pm\mathbf{p}$'dir, çünkü $\nabla(x^2 + y^2 + z^2) = 2\mathbf{p}$ ve $T_{\mathbf{p}}S^2 = \mathbf{p}^\perp$.

## Pürüzsüz bir dönüşümün diferansiyeli

::: definition def:rsf-differential (Diferansiyel)
$\boldsymbol{\varphi} \colon A \to S_2$, regüler bir $S_1$ yüzeyinin açık bir $A$ kümesi üzerinde pürüzsüz bir dönüşüm ve $\mathbf{p} \in A$ olsun. $S_1$ üzerinde $\boldsymbol{\alpha}(0) = \mathbf{p}$ olan her $\boldsymbol{\alpha}$ eğrisi için
$$ d\boldsymbol{\varphi}_{\mathbf{p}}(\boldsymbol{\alpha}'(0)) = (\boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0) $$
koşulunu sağlayan $d\boldsymbol{\varphi}_{\mathbf{p}} \colon T_{\mathbf{p}}S_1 \to T_{\boldsymbol{\varphi}(\mathbf{p})}S_2$ dönüşümüne $\mathbf{p}$ noktasında **dönüşümün diferansiyeli** (differential of the map) denir.
:::

::: lean def:rsf-differential
:::

::: proposition prop:rsf-differential (Diferansiyel doğrusaldır)
Diferansiyel iyi tanımlıdır ve doğrusaldır. $\mathbf{x}$, $\mathbf{p}$ noktasında bir harita, $\mathbf{y}$ de $\boldsymbol{\varphi}(\mathbf{p})$ noktasında bir harita olsun ve $\boldsymbol{\psi} = \mathbf{y}^{-1} \circ \boldsymbol{\varphi} \circ \mathbf{x}$ alınsın. O zaman $\mathbf{x}_u, \mathbf{x}_v$ ve $\mathbf{y}_u, \mathbf{y}_v$ tabanlarında $d\boldsymbol{\varphi}_{\mathbf{p}}$'nin matrisi, $\mathbf{x}^{-1}(\mathbf{p})$ noktasındaki $D\boldsymbol{\psi}$ Jacobi matrisidir.
:::

::: proof
$t = 0$ yakınında $\boldsymbol{\alpha} = \mathbf{x} \circ \boldsymbol{\beta}$ yazın; $\boldsymbol{\beta}$, @thm:rsf-tangent-plane ispatındaki gibidir. O zaman $\boldsymbol{\varphi} \circ \boldsymbol{\alpha} = \mathbf{y} \circ \boldsymbol{\psi} \circ \boldsymbol{\beta}$ olur ve zincir kuralı şunu verir:
$$ (\boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0) = d\mathbf{y}\big( D\boldsymbol{\psi}\,\boldsymbol{\beta}'(0) \big) . $$
@eq:rsf-velocity eşitliğinden, $\boldsymbol{\beta}'(0)$ vektörü $\boldsymbol{\alpha}'(0)$'ın $\mathbf{x}_u, \mathbf{x}_v$ tabanındaki koordinat vektörüdür. Yani sağ taraf yalnızca $\boldsymbol{\alpha}'(0)$'a bağlıdır ve ona uygulanan, matrisi $D\boldsymbol{\psi}$ olan doğrusal dönüşümdür.
:::

$\boldsymbol{\varphi}$, $\mathbb{R}^3$'ün açık bir kümesi üzerindeki pürüzsüz bir $\boldsymbol{\Phi}$ dönüşümünün kısıtlaması ise $(\boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0) = D\boldsymbol{\Phi}(\mathbf{p})\,\boldsymbol{\alpha}'(0)$ olur. Demek ki $d\boldsymbol{\varphi}_{\mathbf{p}}$, $D\boldsymbol{\Phi}(\mathbf{p})$ matrisinin $T_{\mathbf{p}}S_1$ üzerindeki kısıtlamasıdır. Kürenin bir $R$ dönmesi için $dR_{\mathbf{p}}$, $\mathbf{p}^\perp$ üzerinde $R$'nin kendisidir ve $\mathbf{p}^\perp$'yi $(R\mathbf{p})^\perp$ üzerine taşır. $S$ üzerinde pürüzsüz bir $f$ fonksiyonu, doğruya giden pürüzsüz bir dönüşümdür ve $df_{\mathbf{p}} \colon T_{\mathbf{p}}S \to \mathbb{R}$ bir doğrusal formdur. Bir zincir kuralı geçerlidir: $d(\boldsymbol{\psi} \circ \boldsymbol{\varphi})_{\mathbf{p}} = d\boldsymbol{\psi}_{\boldsymbol{\varphi}(\mathbf{p})} \circ d\boldsymbol{\varphi}_{\mathbf{p}}$, çünkü iki taraf da $\boldsymbol{\alpha}'(0)$'ı $(\boldsymbol{\psi} \circ \boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0)$'a götürür.

::: example ex:rsf-height (Küre üzerinde yükseklik fonksiyonu)
$S^2$ üzerinde $h(x, y, z) = z$ olsun. O zaman $dh_{\mathbf{p}}(\mathbf{w}) = w_3$ olur; bu, $\mathbf{w} \in \mathbf{p}^\perp$ vektörünün üçüncü koordinatıdır. $dh_{\mathbf{p}}$ ancak ve ancak $\mathbf{p}^\perp$ düzlemi $z = 0$ düzlemi ise, yani $\pm\mathbf{n}$ kutuplarında sıfır dönüşümüdür. Bunlar, $h$'nin en büyük ve en küçük değerini aldığı noktalardır. Aynı argüman, bir yüzey üzerinde pürüzsüz bir fonksiyonun yerel ekstremuma sahip olduğu bir noktada $df_{\mathbf{p}} = 0$ olduğunu gösterir.
:::

## Yüzeylerde ters fonksiyon teoremi

Pürüzsüz bir $\boldsymbol{\varphi}$ dönüşümü, $S_1$'in $\mathbf{p}$ noktasını içeren açık bir $A_1$ kümesini $S_2$'nin açık bir kümesi üzerine difeomorf olarak taşıyorsa, $\mathbf{p}$ noktasında bir yerel difeomorfizmadır. Bu, N2'deki [[local-diffeomorphism|yerel difeomorfizmalar]] kavramını $\mathbb{R}^n$'nin açık kümelerinden yüzeylere taşır.

::: theorem thm:rsf-inverse-function (Yüzeylerde ters fonksiyon teoremi)
$\boldsymbol{\varphi} \colon A \to S_2$, $S_1$'in açık bir $A$ kümesi üzerinde pürüzsüz olsun ve $d\boldsymbol{\varphi}_{\mathbf{p}}$ bir izomorfizma olsun. O zaman $\boldsymbol{\varphi}$, $\mathbf{p}$ noktasında bir yerel difeomorfizmadır.
:::

::: proof
$\mathbf{p}$ noktasındaki $\mathbf{x}$ ve $\boldsymbol{\varphi}(\mathbf{p})$ noktasındaki $\mathbf{y}$ haritalarında, yerel gösterim $\boldsymbol{\psi}$'nin $\mathbf{q} = \mathbf{x}^{-1}(\mathbf{p})$ noktasındaki Jacobi matrisi @prop:rsf-differential gereğince tersinirdir. N2'deki ters fonksiyon teoremine göre $\boldsymbol{\psi}$, $\mathbf{q}$ noktasını içeren açık bir $U_1$ kümesini açık bir $V_1$ kümesi üzerine difeomorf olarak taşır. O zaman $\boldsymbol{\varphi} = \mathbf{y} \circ \boldsymbol{\psi} \circ \mathbf{x}^{-1}$, $S_1$'in açık $\mathbf{x}(U_1)$ kümesini $S_2$'nin açık $\mathbf{y}(V_1)$ kümesi üzerine taşır. Tersi olan $\mathbf{x} \circ \boldsymbol{\psi}^{-1} \circ \mathbf{y}^{-1}$ pürüzsüzdür, çünkü yerel gösterimi $\boldsymbol{\psi}^{-1}$'dir.
:::

::: check chk:rsf-tangent-plane
1. $x^2 + y^2 - z^2 = 1$ hiperboloidi için $\mathbf{p} = (1, 1, 1)$ noktasında $T_{\mathbf{p}}S$'yi bulun.
2. $S^2$ üzerinde $\boldsymbol{\varphi}(\mathbf{p}) = -\mathbf{p}$ olsun. $d\boldsymbol{\varphi}_{\mathbf{p}}$ nedir ve $\boldsymbol{\varphi}$ her yerde bir yerel difeomorfizma mıdır?
3. $f$'nin grafiği için $T_{\mathbf{p}}S$'nin $(1, 0, f_x)$ ve $(0, 1, f_y)$ tarafından gerildiğini gösterin.
:::
