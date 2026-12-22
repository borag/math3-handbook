---
title: Rijit hareketler
source: content/G3-curves-and-surfaces/01-space-curves/03-scv-rigid-motions.md
source_hash: "8a61076f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eğilmiş bir tel, masanın neresine koyarsak koyalım ve nasıl çevirirsek çevirelim aynı görünür. Bu yüzden telin biçimini anlatan eğrilik ve burulma, eğri hareket ettirildiğinde değişmemelidir. Bu kısım hareketleri kesin olarak tanımlar ve bu iddiayı kontrol eder. Tek bir istisna da bulur: ayna eğriliği korur ama burulmanın işaretini değiştirir, tıpkı aynanın sağ dişli bir vidayı sol dişli bir vidaya çevirmesi gibi.

## Uzayın rijit hareketleri

S12, düzlemin bir dönüşümüne, herhangi iki noktanın uzaklığını koruyorsa rijit hareket demişti (@def:mov-rigid). Aynı tanım uzayda da çalışır: $M : \mathbb{R}^3 \to \mathbb{R}^3$ dönüşümü, her $\mathbf{x}, \mathbf{y}$ için $\lVert M(\mathbf{x}) - M(\mathbf{y}) \rVert = \lVert \mathbf{x} - \mathbf{y} \rVert$ eşitliğini sağlıyorsa bir rijit harekettir. Dönmeler, ötelemeler ve düzlemlere göre yansımalar rijit harekettir. Bunların her bileşkesi de öyledir.

::: proposition prop:scv-rigid-form (Rijit hareketin biçimi)
Bir $M : \mathbb{R}^3 \to \mathbb{R}^3$ dönüşümü, ancak ve ancak bir ortogonal $Q$ matrisi ve bir $\mathbf{b}$ vektörü için $M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$ ise bir rijit harekettir. $Q$ matrisi ve $\mathbf{b}$ vektörü tektir.
:::

::: proof
$M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$ ise $M(\mathbf{x}) - M(\mathbf{y}) = Q(\mathbf{x} - \mathbf{y})$ olur ve @prop:orthogonal-matrix gereğince $Q$ uzunlukları korur.

Tersine, $M$ bir rijit hareket olsun. $\mathbf{b} = M(\mathbf{0})$ ve $F(\mathbf{x}) = M(\mathbf{x}) - \mathbf{b}$ alalım. O zaman $F$ uzaklıkları korur ve $F(\mathbf{0}) = \mathbf{0}$ olur, dolayısıyla $\lVert F(\mathbf{x}) \rVert = \lVert \mathbf{x} \rVert$ bulunur. $\lVert F(\mathbf{x}) - F(\mathbf{y}) \rVert^2 = \lVert \mathbf{x} - \mathbf{y} \rVert^2$ eşitliğini iki yanda açar ve uzunlukların karelerini sadeleştirirsek $F(\mathbf{x}) \cdot F(\mathbf{y}) = \mathbf{x} \cdot \mathbf{y}$ elde ederiz. Böylece standart tabanın $\mathbf{f}_i = F(\mathbf{e}_i)$ vektörleri bir ortonormal taban oluşturur ve sütunları $\mathbf{f}_1, \mathbf{f}_2, \mathbf{f}_3$ olan $Q$ matrisi ortogonaldir. Her $\mathbf{x}$ için $F(\mathbf{x})$'in bu tabandaki koordinatları $F(\mathbf{x}) \cdot \mathbf{f}_i = \mathbf{x} \cdot \mathbf{e}_i = x_i$ olur. Yani $F(\mathbf{x}) = \sum x_i\mathbf{f}_i = Q\mathbf{x}$. Teklik: $\mathbf{b} = M(\mathbf{0})$ ve sonra her $\mathbf{x}$ için $Q\mathbf{x} = M(\mathbf{x}) - \mathbf{b}$ olur.
:::

::: lean prop:scv-rigid-form
:::

@prop:orth-matrix-group gereğince $\det Q = \pm 1$ olur. İşaret, rijit hareketleri iki türe ayırır.

::: definition def:scv-rigid-motion (Yön koruyan ve yön değiştiren rijit hareketler)
$\mathbb{R}^3$'ün bir $M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$ rijit hareketine, $\det Q = 1$ ise **yön koruyan rijit hareket** (proper rigid motion), $\det Q = -1$ ise **yön değiştiren rijit hareket** (improper rigid motion) denir.
:::

::: lean def:scv-rigid-motion
:::

Ötelemeler ve dönmeler yön korur. $x = 0$ düzlemine göre $(x, y, z) \mapsto (-x, y, z)$ yansıması yön değiştirir. $\mathbf{x} \mapsto -\mathbf{x}$ dönüşümü de öyledir, çünkü $\det(-I) = (-1)^3$. İki yön koruyan hareketin ya da iki yön değiştiren hareketin bileşkesi, determinantlar için çarpım kuralı gereğince yön korur. @exr:scv-rigid-matrix alıştırmasında bir çatıyı başka bir çatıya taşıyan rijit hareketi bulacaksınız.

## Ortogonal bir matris altında vektörel çarpım

Bir dönme, iki vektörün vektörel çarpımını görüntülerinin vektörel çarpımına taşır. Bir yansıma ise onu ters çevirir, çünkü vektörel çarpım uzayın yönüne bağlıdır.

::: lemma lem:scv-cross-orthogonal (Vektörel çarpımlar ve ortogonal matrisler)
Ortogonal bir $3 \times 3$ $Q$ matrisi ve $\mathbf{u}, \mathbf{v}$ vektörleri için şu eşitlik geçerlidir:
$$ Q\mathbf{u} \times Q\mathbf{v} = (\det Q)\, Q(\mathbf{u} \times \mathbf{v}) . $$
:::

::: proof
$\mathbf{w}$ herhangi bir vektör olsun. Karma çarpım bir determinanttır (@prop:triple-product), bu yüzden çarpım kuralı gereğince şunu buluruz:
$$ (Q\mathbf{u} \times Q\mathbf{v}) \cdot Q\mathbf{w} = \det(Q\mathbf{u}, Q\mathbf{v}, Q\mathbf{w}) = \det Q \, \det(\mathbf{u}, \mathbf{v}, \mathbf{w}) = (\det Q)\,(\mathbf{u} \times \mathbf{v}) \cdot \mathbf{w} . $$
$Q$ iç çarpımları koruduğu için sağ taraf $(\det Q)\, Q(\mathbf{u} \times \mathbf{v}) \cdot Q\mathbf{w}$ olur. Yani lemmadaki iki vektörün, her $Q\mathbf{w}$ vektörüyle iç çarpımı aynıdır. $\mathbf{w}$ bütün $\mathbb{R}^3$'ü dolaşırken $Q\mathbf{w}$ de dolaşır ve bütün vektörlerle iç çarpımları aynı olan iki vektör eşittir.
:::

::: lean lem:scv-cross-orthogonal
:::

## Eğriliğin ve burulmanın değişmezliği

::: proposition prop:scv-invariance (Rijit hareketler altında eğrilik ve burulma)
$\boldsymbol{\gamma}$, $\kappa > 0$ olan $C^3$ sınıfından regüler bir eğri olsun. $M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$ bir rijit hareket ve $\tilde{\boldsymbol{\gamma}} = M \circ \boldsymbol{\gamma}$ olsun. O zaman $\tilde{\boldsymbol{\gamma}}$'nın hızı ve eğriliği $\boldsymbol{\gamma}$'nınkilerle aynıdır, burulması $\tilde\tau = (\det Q)\,\tau$ olur ve çatısı şudur:
$$ \tilde{\mathbf{T}} = Q\mathbf{T} , \qquad \tilde{\mathbf{N}} = Q\mathbf{N} , \qquad \tilde{\mathbf{B}} = (\det Q)\,Q\mathbf{B} . $$
:::

::: proof
$\mathbf{b}$ sabit olduğu için $k = 1, 2, 3$ için türevler $\tilde{\boldsymbol{\gamma}}^{(k)} = Q\boldsymbol{\gamma}^{(k)}$ olur. Böylece $\lVert \tilde{\boldsymbol{\gamma}}' \rVert = \lVert \boldsymbol{\gamma}' \rVert$ ve @lem:scv-cross-orthogonal gereğince $\tilde{\boldsymbol{\gamma}}' \times \tilde{\boldsymbol{\gamma}}'' = (\det Q)\,Q(\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'')$ olur, bu da aynı uzunlukta bir vektördür. Burulmadaki determinant $\det Q$ çarpanını alır. Şimdi @eq:scv-frame-any ve @eq:scv-kappa-tau-any bütün iddiaları verir ve $\tilde{\mathbf{N}} = \tilde{\mathbf{B}} \times \tilde{\mathbf{T}} = (\det Q)^2\, Q(\mathbf{B} \times \mathbf{T}) = Q\mathbf{N}$ olur.
:::

::: lean prop:scv-invariance
:::

::: example ex:scv-mirror-helix (Bir helisin aynadaki görüntüsü)
$(x, y, z) \mapsto (-x, y, z)$ yansıması, $c > 0$ için $(r\cos t, r\sin t, ct)$ helisini $(-r\cos t, r\sin t, ct)$ eğrisine taşır. @prop:scv-invariance gereğince eğriliği $r/(r^2 + c^2)$, burulması $-c/(r^2 + c^2) < 0$ olur. Yukarıdan bakıldığında yeni helis yükselirken saat yönünde döner: sol dişli bir vidadır. @fig:scv-rigid içindeki resim, bir helisi döndürülmüş bir kopyasıyla ve ayna kopyasıyla birlikte gösterir.
:::

::: figure fig:scv-rigid {fig=g3-scv-rigid width=0.85}
Bir helis (ortada), yön koruyan bir rijit hareket altındaki görüntüsü (sağda) ve bir düzleme göre yansıma altındaki görüntüsü (solda, düzlem kesikli çizgiyle). İlk ikisinin burulması aynıdır. Ayna görüntüsü ters yöne döner ve burulması ters işaretlidir.
:::

Demek ki $\kappa$ eğrinin biçiminin bir özelliğidir, $\tau$ ise biçiminin ve uzayın yönünün birlikte bir özelliğidir. Burulma, eğrinin hangi yönde dolaşıldığına da bağlı değildir. $\tilde{\boldsymbol{\beta}}(s) = \boldsymbol{\beta}(-s)$ ise $\tilde{\mathbf{T}} = -\mathbf{T}$, $\tilde{\mathbf{N}} = \mathbf{N}$ ve $\tilde{\mathbf{B}} = -\mathbf{B}$ olur ve $\tilde{\mathbf{B}}' = \mathbf{B}'(-s) = -\tau\mathbf{N}$ eşitliği $\tilde\tau = \tau$ olduğunu gösterir. Bir helis, tıpkı bir vida gibi, iki uçtan da sağ dişlidir.

::: check chk:scv-rigid-motions
1. $(x, y, z) \mapsto (y, x, z)$ dönüşümü yön koruyan bir rijit hareket midir, yoksa yön değiştiren bir rijit hareket mi? Peki $(x, y, z) \mapsto (-x, -y, z + 1)$?
2. Bir $M$ dönüşümü her $\mathbf{x}$ için $\lVert M(\mathbf{x}) \rVert = \lVert \mathbf{x} \rVert$ sağlıyor. Rijit hareket olmak zorunda mıdır?
3. $(-t, t^2, t^3)$ eğrisinin $t = 0$ noktasındaki burulmasını hesaplamadan bulun.
:::
