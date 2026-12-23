---
title: Homojen fonksiyonlar ve Euler özdeşliği
source: content/N2-multivariable-calculus/05-chain-rule/05-chain-homogeneous.md
source_hash: "45be78d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f(x, y) = x^3 - 3xy^2$ fonksiyonunu alın ve iki değişkeni de iki katına çıkarın. Her terimin derecesi 3 olduğu için $f(2x, 2y) = 8 f(x, y)$ olur ve her $t > 0$ için $f(tx, ty) = t^3 f(x, y)$ elde ederiz. Şimdi $x \, \partial f / \partial x + y \, \partial f / \partial y$ ifadesini hesaplayın:
$$ x(3x^2 - 3y^2) + y(-6xy) = 3x^3 - 9xy^2 = 3 f(x, y) . $$
3 çarpanı yine derecedir. Bu kısım, bu iki olgunun zincir kuralı açısından bakıldığında tek bir olgu olduğunu gösterir.

Her $\mathbf{x} \in C$ ve her $t > 0$ için $t\mathbf{x} \in C$ ise $C \subseteq \mathbb{R}^n$ kümesine koni denir. Açık koni örnekleri $\mathbb{R}^n$, $\mathbb{R}^n \setminus \{\mathbf{0}\}$ ve $\{x > 0, \ y > 0\}$ açık birinci bölgesidir.

::: definition def:homogeneous-function (Homojen fonksiyon)
$C \subseteq \mathbb{R}^n$ bir koni ve $k$ bir gerçek sayı olsun. Bir $f \colon C \to \mathbb{R}$ fonksiyonu şu koşulu sağlıyorsa bu fonksiyona $k$ dereceli **homojen** (homogeneous) denir:
$$ f(t\mathbf{x}) = t^k f(\mathbf{x}) \quad \text{şu değerlerin her biri için: } \mathbf{x} \in C \text{ ve } t > 0 . $$
:::

::: lean def:homogeneous-function
:::

Her $\{t\mathbf{x} : t > 0\}$ ışını üzerinde $k$ dereceli bir homojen fonksiyon, $t^k$'nin bir katıdır. Bu yüzden birim küre üzerindeki değerleri onu her yerde belirler: $\mathbf{x} \ne \mathbf{0}$ için $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^k f(\mathbf{x} / \lVert \mathbf{x} \rVert)$ olur.

::: example ex:chain-homogeneous-examples (Homojen fonksiyonlar)
1. Bütün terimlerinin derecesi $k$ olan bir polinom, örneğin $x^2 y + y^3$ ya da $x^3 - 3xy^2$, $\mathbb{R}^n$ üzerinde $k$ dereceli homojendir. Böyle bir polinom $k$ dereceli bir formdur. A1'deki kuadratik formlar $k = 2$ durumudur (@def:quadratic-form).
2. $\lVert \mathbf{x} \rVert$ normu 1 dereceli homojendir. Bir nokta kütlenin potansiyeli olan $1 / \lVert \mathbf{x} \rVert$ ise $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ üzerinde $-1$ dereceli homojendir.
3. $y > 0$ yarı düzlemi üzerinde $x/y$ fonksiyonu 0 dereceli homojendir; orijinden çıkan her ışın üzerinde sabittir.
4. Ekonomide, sermayesi $K > 0$ ve iş gücü $L > 0$ olan bir firmanın çıktısı çoğu zaman $0 < \alpha < 1$ olmak üzere $F(K, L) = K^{\alpha} L^{1 - \alpha}$ ile modellenir; bu bir Cobb-Douglas fonksiyonudur. Bu fonksiyon 1 dereceli homojendir: iki kat sermaye ve iki kat iş gücü, iki kat çıktı verir.
:::

::: proposition prop:euler-homogeneous (Euler özdeşliği)
$C \subseteq \mathbb{R}^n$ açık bir koni ve $f \colon C \to \mathbb{R}$ türevlenebilir bir fonksiyon olsun. O zaman $f$, ancak ve ancak şu eşitlik sağlanıyorsa $k$ dereceli homojendir:
$$ \mathbf{x} \cdot \nabla f(\mathbf{x}) = \sum_{i=1}^{n} x_i \frac{\partial f}{\partial x_i}(\mathbf{x}) = k f(\mathbf{x}) \quad \text{şu değerlerin her biri için: } \mathbf{x} \in C . $$ {#eq:chain-euler}
:::

::: proof
Bir $\mathbf{x} \in C$ sabitleyin. $t > 0$ için $t \mapsto t\mathbf{x}$ eğrisinin hız vektörü $\mathbf{x}$'tir, bu yüzden @eq:chain-along-curve gereğince şu eşitlik geçerlidir:
$$ \frac{d}{dt} f(t\mathbf{x}) = \nabla f(t\mathbf{x}) \cdot \mathbf{x} . $$
Önce $f$'nin $k$ dereceli homojen olduğunu varsayalım. O zaman $f(t\mathbf{x}) = t^k f(\mathbf{x})$ olur ve bunun $t$'ye göre türevi $k t^{k-1} f(\mathbf{x})$'tir. $t = 1$ noktasında iki türevin eşitliği @eq:chain-euler eşitliğini verir.

Tersine, @eq:chain-euler eşitliğinin geçerli olduğunu varsayalım. $t > 0$ için $\psi(t) = t^{-k} f(t\mathbf{x})$ olsun. Çarpım kuralı ve @eq:chain-euler eşitliğinin $t\mathbf{x}$ noktasındaki hâliyle şunu buluruz:
$$ \psi'(t) = -k t^{-k-1} f(t\mathbf{x}) + t^{-k} \, \nabla f(t\mathbf{x}) \cdot \mathbf{x} = t^{-k-1} \big( (t\mathbf{x}) \cdot \nabla f(t\mathbf{x}) - k f(t\mathbf{x}) \big) = 0 . $$
@prop:zero-derivative-constant gereğince $\psi$, $(0, \infty)$ üzerinde sabittir; bu yüzden $\psi(t) = \psi(1) = f(\mathbf{x})$, yani $f(t\mathbf{x}) = t^k f(\mathbf{x})$ olur.
:::

::: lean prop:euler-homogeneous
:::

::: example ex:chain-cobb-douglas (Ekonomide Euler özdeşliği)
1 dereceli $F(K, L) = K^{\alpha} L^{1 - \alpha}$ için @eq:chain-euler şöyle yazılır:
$$ K \frac{\partial F}{\partial K} + L \frac{\partial F}{\partial L} = F(K, L) . $$
Kısmi türevler marjinal ürünlerdir: bir birim daha sermayeden ya da bir birim daha iş gücünden elde edilen ek çıktı. Her birim sermaye marjinal ürününü, her birim iş gücü de kendi marjinal ürününü kazanırsa, ödemelerin toplamı bütün çıktıya eşit olur. $\alpha = 0.3$ ile sermaye $K \cdot 0.3 F / K = 0.3 F$, iş gücü $0.7 F$ alır.
:::

Homojen bir fonksiyonun kısmi türevleri de homojendir ve dereceleri bir eksiktir. $f(t\mathbf{x}) = t^k f(\mathbf{x})$ eşitliğinin $t$ sabitken $x_i$'ye göre türevini alın. Zincir kuralı solda bir $t$ çarpanı verir, bu yüzden $t \, \frac{\partial f}{\partial x_i}(t\mathbf{x}) = t^k \frac{\partial f}{\partial x_i}(\mathbf{x})$ olur ve buradan şu eşitlik çıkar:
$$ \frac{\partial f}{\partial x_i}(t\mathbf{x}) = t^{k-1} \frac{\partial f}{\partial x_i}(\mathbf{x}) . $$
1 dereceli $f = \lVert \mathbf{x} \rVert$ için $\mathbf{x} / \lVert \mathbf{x} \rVert$ gradyanının derecesi 0'dır: bu gradyan her ışın boyunca aynı birim vektördür.

::: check chk:chain-homogeneous
1. $f(x, y) = \sqrt{x^4 + y^4}$ fonksiyonu kaçıncı dereceden homojendir? Bunun için @eq:chain-euler eşitliğini $(1, 1)$ noktasında kontrol edin.
2. $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde 0 dereceli bir fonksiyon her ışın üzerinde sabittir. @eq:chain-euler eşitliği neden onun gradyanının $\mathbf{x}$'e ortogonal olduğunu söyler?
:::
