---
title: Matrislerle zincir kuralı
source: content/N2-multivariable-calculus/05-chain-rule/02-chain-matrices.md
source_hash: "cfb63cf5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, doğrusal dönüşümlerin bileşkesinin matrisinin bu dönüşümlerin matrislerinin çarpımı olduğunu gösterdi (@thm:composition-matrix). Zincir kuralıyla bu sonuç Jacobi matrisleri için bir kurala dönüşür.

::: theorem thm:jacobian-product (Bileşkenin Jacobi matrisi)
@thm:chain-rule-rn teoreminin varsayımları altında şu eşitlik geçerlidir:
$$ J_{\mathbf{g} \circ \mathbf{f}}(\mathbf{a}) = J_{\mathbf{g}}(\mathbf{f}(\mathbf{a})) \, J_{\mathbf{f}}(\mathbf{a}) . $$
Elemanlarla yazılırsa, $i = 1, \dots, p$ ve $j = 1, \dots, n$ için şu eşitlik geçerlidir:
$$ \frac{\partial (g_i \circ \mathbf{f})}{\partial x_j}(\mathbf{a}) = \sum_{k=1}^{m} \frac{\partial g_i}{\partial y_k}(\mathbf{f}(\mathbf{a})) \, \frac{\partial f_k}{\partial x_j}(\mathbf{a}) . $$ {#eq:chain-entries}
:::

::: proof
@thm:jacobian-represents-derivative gereğince $J_{\mathbf{f}}(\mathbf{a})$, $D\mathbf{f}(\mathbf{a})$ dönüşümünün matrisidir. Aynısı $\mathbf{g}$ için $\mathbf{f}(\mathbf{a})$ noktasında ve $\mathbf{g} \circ \mathbf{f}$ için $\mathbf{a}$ noktasında da geçerlidir. @thm:chain-rule-rn gereğince $D(\mathbf{g} \circ \mathbf{f})(\mathbf{a})$, $D\mathbf{g}(\mathbf{f}(\mathbf{a})) \circ D\mathbf{f}(\mathbf{a})$ bileşkesidir ve @thm:composition-matrix gereğince bunun matrisi iki matrisin çarpımıdır. @eq:chain-entries formülü, bir çarpımın $i$. satır ve $j$. sütundaki elemanı için verilen kuraldır (@def:matrix-product).
:::

::: lean thm:jacobian-product
:::

Boyutlar uyar: $J_{\mathbf{g}}$ matrisi $p \times m$, $J_{\mathbf{f}}$ matrisi $m \times n$ boyutundadır, dolayısıyla çarpım $p \times n$ boyutundadır; bu da $\mathbb{R}^n$'den $\mathbb{R}^p$'ye giden bir dönüşümün Jacobi matrisinin boyutudur. Toplamdaki $k$ indisi aradaki değişkenler üzerinde, yani $\mathbb{R}^m$'nin $m$ koordinatı üzerinde değişir.

::: example ex:chain-matrix-example ($2 \times 3$ ve $3 \times 2$ boyutlu matrislerin çarpımı)
$\mathbb{R}^2$'den $\mathbb{R}^3$'e giden $\mathbf{f}(s, t) = (st, \ s + t, \ t^2)$ dönüşümü ile $\mathbb{R}^3$'ten $\mathbb{R}^2$'ye giden $\mathbf{g}(x, y, z) = (xz, \ x + y^2)$ dönüşümünü alalım. $(s, t) = (1, 2)$ noktasında $\mathbf{f}(1, 2) = (2, 3, 4)$ olur ve şunu buluruz:
$$ J_{\mathbf{g}}(2, 3, 4) J_{\mathbf{f}}(1, 2) = \begin{bmatrix} z & 0 & x \\ 1 & 2y & 0 \end{bmatrix} \begin{bmatrix} t & s \\ 1 & 1 \\ 0 & 2t \end{bmatrix} = \begin{bmatrix} 4 & 0 & 2 \\ 1 & 6 & 0 \end{bmatrix} \begin{bmatrix} 2 & 1 \\ 1 & 1 \\ 0 & 4 \end{bmatrix} = \begin{bmatrix} 8 & 12 \\ 8 & 7 \end{bmatrix} . $$
Kontrol için: $\mathbf{g}(\mathbf{f}(s, t)) = \big( st^3, \ st + (s + t)^2 \big)$ olur. Bunun $(1, 2)$ noktasındaki kısmi türevleri, birinci satırda $t^3 = 8$ ve $3st^2 = 12$, ikinci satırda $t + 2(s + t) = 8$ ve $s + 2(s + t) = 7$ olur.
:::

## Üç özel durum

*Bir eğri boyunca bir fonksiyon.* $\boldsymbol{\gamma} \colon I \to U$, açık bir $I$ aralığı üzerinde türevlenebilir bir eğri ve $f \colon U \to \mathbb{R}$ türevlenebilir olsun. O zaman $J_{\boldsymbol{\gamma}}(t)$, $\boldsymbol{\gamma}'(t)$ sütunudur, yani @def:cur-velocity içindeki hız vektörüdür. $J_f$ ise $\nabla f^{\mathsf T}$ satırıdır. Bunların çarpımı bir sayıdır:
$$ (f \circ \boldsymbol{\gamma})'(t) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = \sum_{k=1}^{n} \frac{\partial f}{\partial x_k}(\boldsymbol{\gamma}(t)) \, \gamma_k'(t) . $$ {#eq:chain-along-curve}
@sec:chain-classical kısmı bu formülün resmini çizer ve formülü düzey kümelerinde kullanır.

*Determinantlar.* $n = m = p$ için Jacobi matrisleri karedir. Bir çarpımın determinantı determinantların çarpımıdır (@thm:det-product), dolayısıyla şu eşitlik geçerlidir:
$$ \det J_{\mathbf{g} \circ \mathbf{f}}(\mathbf{a}) = \det J_{\mathbf{g}}(\mathbf{f}(\mathbf{a})) \, \det J_{\mathbf{f}}(\mathbf{a}) . $$ {#eq:chain-det}
A1, $|\det A|$ değerini $A$'nın alanları ve hacimleri çarptığı çarpan olarak yorumladı (@thm:det-volume). $\mathbf{a}$ yakınında $\mathbf{f}$ dönüşümü $D\mathbf{f}(\mathbf{a})$ doğrusal dönüşümüne yakındır, bu yüzden küçük alanları yaklaşık $|\det J_{\mathbf{f}}(\mathbf{a})|$ ile çarpar. Bu durumda @eq:chain-det, iki dönüşümün çarpanlarının çarpıldığını söyler. @sec:chain-coordinates kısmı, küresel dönüşümün determinantını bulmak için @eq:chain-det eşitliğini kullanır; Bölüm 11 ise bu çarpanı integrallerde değişken değiştirmeye dönüştürür.

*Ters dönüşümler.* $\mathbf{f} \colon U \to V$, $\mathbb{R}^n$'nin açık kümeleri arasında, $\mathbf{a}$ noktasında türevlenebilir, birebir ve örten bir dönüşüm olsun ve tersi olan $\mathbf{f}^{-1}$ dönüşümünün $\mathbf{b} = \mathbf{f}(\mathbf{a})$ noktasında türevlenebilir olduğunu varsayalım. $\mathbf{f}^{-1} \circ \mathbf{f}$ bileşkesi $U$'nun birim dönüşümüdür ve bu dönüşümün Jacobi matrisi $I$ birim matrisidir. Bu yüzden @thm:jacobian-product gereğince şu eşitlik geçerlidir:
$$ J_{\mathbf{f}^{-1}}(\mathbf{b}) \, J_{\mathbf{f}}(\mathbf{a}) = I . $$
Böylece $J_{\mathbf{f}}(\mathbf{a})$ tersinirdir ve $J_{\mathbf{f}^{-1}}(\mathbf{b}) = J_{\mathbf{f}}(\mathbf{a})^{-1}$ olur (@def:inverse-matrix). Tek değişkende bu, $(f^{-1})'(b) = 1/f'(a)$ kuralıdır. Bu akıl yürütme, $\mathbf{f}^{-1}$ dönüşümünün türevlenebilir olduğunu varsayar. Bölüm 8, $\mathbf{f}$ dönüşümü $C^1$ sınıfından ve $\det J_{\mathbf{f}}(\mathbf{a}) \ne 0$ olduğunda bunun $\mathbf{a}$ yakınında geçerli olduğunu ispatlar.

::: example ex:chain-affine (Afin dönüşümler)
$m \times n$ boyutlu bir $A$ matrisiyle $\mathbf{f}(\mathbf{x}) = A\mathbf{x} + \mathbf{c}$ olsun. O zaman $\mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{f}(\mathbf{a}) + A\mathbf{h}$ olur ve kalan $\mathbf{0}$'dır, dolayısıyla her noktada $J_{\mathbf{f}}(\mathbf{a}) = A$ olur. $g \colon \mathbb{R}^m \to \mathbb{R}$ için $g(A\mathbf{x} + \mathbf{c})$ fonksiyonunun gradyanı, $\nabla g^{\mathsf T} A$ satırının devriği olan $A^{\mathsf T} \nabla g(A\mathbf{x} + \mathbf{c})$ vektörüdür. Örneğin $\nabla \big( \sin(2x + 3y) \big) = \cos(2x + 3y) \, (2, 3)$ olur.
:::

::: check chk:chain-matrices
1. $\mathbf{f} \colon \mathbb{R}^3 \to \mathbb{R}^2$ ve $\mathbf{g} \colon \mathbb{R}^2 \to \mathbb{R}^4$ olsun. $J_{\mathbf{f}}$, $J_{\mathbf{g}}$ ve $J_{\mathbf{g} \circ \mathbf{f}}$ matrislerinin boyutları nedir?
2. $\mathbf{f}(x, y) = (x^2 - y^2, \ 2xy)$ olsun. $\det J_{\mathbf{f}}(x, y)$ değerini, sonra da @eq:chain-det ile $\det J_{\mathbf{f} \circ \mathbf{f}}(1, 1)$ değerini bulun.
:::
