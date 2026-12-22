---
title: İkinci kısmi türevler ve Hesse matrisi
source: content/N2-multivariable-calculus/06-higher-derivatives/01-hder-hessian.md
source_hash: "39c4871c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$U \subseteq \mathbb{R}^n$ açık bir küme ve $f \colon U \to \mathbb{R}$ olsun. $\partial_i f = \partial f / \partial x_i$ kısmi türevi (@def:partial-derivative) $U$ üzerinde varsa, bu türev yine $U$ üzerinde bir fonksiyondur ve kendi kısmi türevleri olabilir. Şunu yazarız:
$$ \partial_j \partial_i f = \frac{\partial^2 f}{\partial x_j \, \partial x_i} = \frac{\partial}{\partial x_j} \Big( \frac{\partial f}{\partial x_i} \Big) $$ {#eq:hder-second-partial}
Bu, $x_i$'ye göre kısmi türevin $x_j$'ye göre kısmi türevidir. Gösterimde sıra önemlidir: $f$'ye en yakın işlem önce uygulanır. İki değişkenli durumda $f_x = \partial f / \partial x$ ve $f_{xy} = (f_x)_y = \partial^2 f / \partial y \, \partial x$ da yazarız. $i \ne j$ olmak üzere $\partial_j \partial_i f$ kısmi türevlerine $f$'nin **karışık kısmi türev**leri (mixed partial derivatives) denir.

::: example ex:hder-first-hessian (İkinci kısmi türevler elle)
$f(x, y) = x^3 y + y^2$ olsun. O zaman $f_x = 3x^2 y$ ve $f_y = x^3 + 2y$ olur. İkinci kısmi türevler şunlardır:
$$ f_{xx} = 6xy, \qquad f_{xy} = 3x^2, \qquad f_{yx} = 3x^2, \qquad f_{yy} = 2 . $$
İki karışık kısmi türev birbirine eşittir. $(1, 2)$ noktasında dört sayı $12$, $3$, $3$ ve $2$'dir.
:::

Bir noktadaki $n^2$ tane ikinci kısmi türev bir kare matrisi doldurur.

::: definition def:hessian (Hesse matrisi)
$U \subseteq \mathbb{R}^n$ açık olsun, $f \colon U \to \mathbb{R}$ olsun ve $\mathbf{a} \in U$ olsun. $\partial_i f$ kısmi türevlerinin $\mathbf{a}$ yakınında var olduğunu ve bütün $\partial_j \partial_i f(\mathbf{a})$ ikinci kısmi türevlerinin var olduğunu varsayın. $f$'nin $\mathbf{a}$ noktasındaki **Hesse matrisi** (Hessian matrix), $n \times n$ boyutlu
$$ H_f(\mathbf{a}) = \begin{bmatrix} \partial_1 \partial_1 f(\mathbf{a}) & \cdots & \partial_n \partial_1 f(\mathbf{a}) \\ \vdots & & \vdots \\ \partial_1 \partial_n f(\mathbf{a}) & \cdots & \partial_n \partial_n f(\mathbf{a}) \end{bmatrix} , $$
matrisidir. Bu matrisin $i$. satır ve $j$. sütunundaki elemanı $\partial_j \partial_i f(\mathbf{a})$'dır.
:::

::: lean def:hessian
:::

$H_f(\mathbf{a})$'nın $i$. satırı $\partial_i f$ fonksiyonunun kısmi türevlerini içerir. Yani bu satır, $\partial_i f$'nin $\mathbf{a}$ noktasındaki gradyanının satır olarak yazılmış hâlidir. Dolayısıyla Hesse matrisi, gradyanın Jacobi matrisidir (@def:jacobian-matrix):
$$ H_f(\mathbf{a}) = J_{\nabla f}(\mathbf{a}) . $$ {#eq:hder-hessian-jacobian}
$\nabla f$, $\mathbf{a}$ noktasında türevlenebilirse türevi, matrisi $H_f(\mathbf{a})$ olan doğrusal dönüşümdür (@thm:jacobian-represents-derivative). Gradyan size $f$'nin nasıl değiştiğini söyler, Hesse matrisi ise gradyanın nasıl değiştiğini söyler.

::: example ex:hder-hessian-three (Üç değişkenli bir Hesse matrisi)
$f(x, y, z) = xyz + x^2$ olsun. O zaman $\nabla f = (yz + 2x, \ xz, \ xy)$ olur ve Hesse matrisi şudur:
$$ H_f(x, y, z) = \begin{bmatrix} 2 & z & y \\ z & 0 & x \\ y & x & 0 \end{bmatrix} . $$
$(1, 1, 1)$ noktasında, köşegeni $2, 0, 0$ olan bu matrisin bütün diğer elemanları 1'dir. Matris simetriktir, tıpkı @ex:hder-first-hessian örneğindeki gibi.
:::

::: example ex:hder-quadratic-hessian (İkinci dereceden bir fonksiyonun Hesse matrisi)
$A$, $n \times n$ boyutlu simetrik bir matris olsun, $\mathbf{b} \in \mathbb{R}^n$ olsun ve $f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x} + \mathbf{b} \cdot \mathbf{x}$ olsun. Koordinatlarda $f(\mathbf{x}) = \tfrac12 \sum_{k, l} a_{kl} x_k x_l + \sum_k b_k x_k$ olur. $a_{kl} x_k x_l$ terimi, $k = i$ olduğunda $\partial_i f$'ye $a_{il} x_l$ katkısını, $l = i$ olduğunda $a_{ki} x_k$ katkısını yapar. $a_{ki} = a_{ik}$ olduğundan bu şunu verir:
$$ \partial_i f(\mathbf{x}) = \sum_{l} a_{il} x_l + b_i , \qquad \nabla f(\mathbf{x}) = A\mathbf{x} + \mathbf{b} , \qquad H_f(\mathbf{x}) = A . $$
Demek ki ikinci dereceden bir fonksiyonun Hesse matrisi sabittir ve kuadratik formun matrisidir (@def:quadratic-form). @fig:hder-hessian-shapes içindeki resmin gösterdiği gibi, ikinci dereceden $\tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x}$ fonksiyonu, $A$'nın özdeğerlerinin işaretlerine göre bir çanak, bir kubbe ya da bir eyerdir. @sec:hder-taylor, $C^2$ sınıfındaki her fonksiyonun bir noktanın yakınında, $A$'nın yerine kendi Hesse matrisi konarak ikinci dereceden bir fonksiyona benzediğini gösterir.
:::

Üç örnekte de Hesse matrisi simetriktir: $\partial_j \partial_i f = \partial_i \partial_j f$. Bu bir rastlantı değildir ve bir sonraki kısım bunu bir süreklilik koşulu altında ispatlar. Bu koşul olmadan eşitlik bozulur.

::: check chk:hder-hessian
1. $f(x, y) = e^{x} \sin y$ fonksiyonunun $(0, \pi/2)$ noktasındaki Hesse matrisini bulun.
2. $f(x, y) = x^2 y^3$ olsun. $f_{xy}$ ve $f_{yx}$ değerlerini hesaplayın ve eşit olduklarını kontrol edin.
:::
