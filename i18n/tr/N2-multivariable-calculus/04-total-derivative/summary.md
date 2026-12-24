---
title: Özet
source: content/N2-multivariable-calculus/04-total-derivative/summary.md
source_hash: "9fe7d1fe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\partial_i f(\mathbf{a})$ kısmi türevi, $t \mapsto f(\mathbf{a} + t\mathbf{e}_i)$ fonksiyonunun 0'daki türevidir. $D_{\mathbf{u}} f(\mathbf{a})$ yönlü türevi ise $t \mapsto f(\mathbf{a} + t\mathbf{u})$ fonksiyonunun 0'daki türevidir (@def:partial-derivative, @def:directional-derivative). $\partial f / \partial x$ türevini, öbür değişkenleri sabit tutarak hesaplarsınız.
- Bir fonksiyonun bir noktada bütün kısmi türevleri olabilir ve fonksiyon orada sürekli olmayabilir. Orijinde $xy/(x^2 + y^2)$ fonksiyonu böyledir (@ex:tot-bad-function). Bir fonksiyonun bütün yönlü türevleri de olabilir ve fonksiyon yine sürekli olmayabilir. $x^2y/(x^4 + y^2)$ fonksiyonu böyledir (@ex:tot-all-directions).
- Bir $D\mathbf{f}(\mathbf{a})$ doğrusal dönüşümü, $\boldsymbol{\varepsilon}(\mathbf{h}) \to \mathbf{0}$ olmak üzere $\mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{f}(\mathbf{a}) + D\mathbf{f}(\mathbf{a})\mathbf{h} + \lVert \mathbf{h} \rVert \, \boldsymbol{\varepsilon}(\mathbf{h})$ eşitliğini veriyorsa $\mathbf{f}$ dönüşümü $\mathbf{a}$ noktasında türevlenebilirdir (@def:total-derivative). Bu doğrusal dönüşüm tektir (@thm:total-derivative-unique). Türevlenebilir bir dönüşüm süreklidir (@prop:differentiable-continuous-rn).
- Türevlenebilir bir dönüşümün bütün yönlü türevleri vardır ve $D_{\mathbf{u}} \mathbf{f}(\mathbf{a}) = D\mathbf{f}(\mathbf{a})\mathbf{u}$ ifadesi $\mathbf{u}$'ya göre doğrusaldır (@prop:tot-directional-linear). Bir dönüşüm ancak ve ancak her koordinatı türevlenebilir ise türevlenebilirdir (@prop:tot-coordinates).
- $D\mathbf{f}(\mathbf{a})$ dönüşümünün matrisi, elemanları $\partial_j f_i(\mathbf{a})$ olan $J_{\mathbf{f}}(\mathbf{a})$ Jacobi matrisidir (@def:jacobian-matrix, @thm:jacobian-represents-derivative). Kutupsal koordinatlar için determinantı $r$'dir.
- Bütün kısmi türevler $U$ üzerinde varsa ve sürekliyse dönüşüm $U$ üzerinde türevlenebilirdir (@thm:c1-implies-differentiable). İspat eksenler boyunca ilerler ve her parçada ortalama değer teoremini kullanır. Karşıtı yanlıştır (@pit:tot-c1-not-necessary).
- $\nabla f(\mathbf{a})$ gradyanı, kısmi türevlerin vektörüdür ve $D_{\mathbf{u}} f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{u}$ olur (@def:gradient, @prop:directional-from-gradient). Gradyan en dik artışın yönünü gösterir ve bu yöndeki eğim $\lVert \nabla f(\mathbf{a}) \rVert$'dır (@thm:gradient-steepest). Gradyan düzey eğrilerine ortogonaldir.
- $z = f(x, y)$ grafiğinin $(a, b, f(a, b))$ noktasındaki teğet düzlemi $z = f(a, b) + f_x(a, b)(x - a) + f_y(a, b)(y - b)$ denklemiyle verilir (@def:tangent-plane).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\partial_i f(\mathbf{a})$ | $f$ fonksiyonunun bir noktada $i$. değişkene göre kısmi türevi | @sec:tot-partial |
| $D_{\mathbf{u}} f(\mathbf{a})$ | $f$ fonksiyonunun bir noktada bir $\mathbf{u}$ vektörü boyunca yönlü türevi | @sec:tot-partial |
| $D\mathbf{f}(\mathbf{a})$ | bir dönüşümün bir noktadaki tam türevi, bir doğrusal dönüşüm | @sec:tot-derivative |
| $J_{\mathbf{f}}(\mathbf{a})$ | bir dönüşümün bir noktadaki Jacobi matrisi, kısmi türevlerinin matrisi | @sec:tot-jacobian |
| $\nabla f(\mathbf{a})$ | gerçek değerli bir fonksiyonun bir noktadaki gradyanı, kısmi türevlerinin vektörü | @sec:tot-gradient |
