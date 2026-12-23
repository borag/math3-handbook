---
title: Jacobi matrisi
source: content/N2-multivariable-calculus/04-total-derivative/04-tot-jacobian.md
source_hash: "7c403cb9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$D\mathbf{f}(\mathbf{a})$ tam türevi, $\mathbb{R}^n$'den $\mathbb{R}^m$'ye giden bir doğrusal dönüşümdür. @thm:matrix-of-map gereğince bu dönüşümün $m \times n$ boyutlu bir matrisi vardır ve bu matrisin sütunları, standart taban vektörlerinin $D\mathbf{f}(\mathbf{a})\mathbf{e}_j$ görüntüleridir. @prop:tot-directional-linear gereğince bu sütunlar $\partial_j \mathbf{f}(\mathbf{a})$ kısmi türevleridir. Yani kısmi türevler, türevin matrisini verir.

::: definition def:jacobian-matrix (Jacobi matrisi)
$\mathbf{f} = (f_1, \dots, f_m) \colon U \to \mathbb{R}^m$ dönüşümünün $\mathbf{a} \in U$ noktasında bütün kısmi türevleri var olsun. $\mathbf{f}$ dönüşümünün $\mathbf{a}$ noktasındaki **Jacobi matrisi** (Jacobian matrix), şu $m \times n$ matristir:
$$ J_{\mathbf{f}}(\mathbf{a}) = \begin{pmatrix} \partial_1 f_1(\mathbf{a}) & \cdots & \partial_n f_1(\mathbf{a}) \\ \vdots & & \vdots \\ \partial_1 f_m(\mathbf{a}) & \cdots & \partial_n f_m(\mathbf{a}) \end{pmatrix} . $$ {#eq:tot-jacobian}
:::

::: lean def:jacobian-matrix
:::

Matrisin $i$. satırı ile $j$. sütunundaki eleman $\partial_j f_i(\mathbf{a})$ sayısıdır. $i$. satırda $f_i$ koordinatının kısmi türevleri bulunur, $j$. sütun ise $\partial_j \mathbf{f}(\mathbf{a})$ vektörüdür. $m = n$ için $J_{\mathbf{f}}(\mathbf{a})$ matrisinin determinantı Jacobi determinantıdır. Bu determinant, $\mathbf{f}$ dönüşümünün $\mathbf{a}$ yakınında alanları ve hacimleri nasıl değiştirdiğini ölçer. Bölüm 11 bunu integrallerde değişken değiştirmek için kullanır.

::: theorem thm:jacobian-represents-derivative (Jacobi matrisi türevi temsil eder)
$\mathbf{f} \colon U \to \mathbb{R}^m$ dönüşümü $\mathbf{a}$ noktasında türevlenebilir olsun. O zaman $\mathbf{f}$ dönüşümünün bütün kısmi türevleri $\mathbf{a}$ noktasında vardır ve şu eşitlik geçerlidir:
$$ D\mathbf{f}(\mathbf{a})\mathbf{h} = J_{\mathbf{f}}(\mathbf{a})\mathbf{h} \qquad \text{şu değerlerin her biri için: } \mathbf{h} \in \mathbb{R}^n . $$ {#eq:tot-jacobian-derivative}
:::

::: proof
@prop:tot-directional-linear gereğince $\partial_j \mathbf{f}(\mathbf{a})$ kısmi türevi vardır ve $D\mathbf{f}(\mathbf{a})\mathbf{e}_j$ değerine eşittir. Koordinatları $\partial_j f_i(\mathbf{a})$ sayılarıdır, yani $J_{\mathbf{f}}(\mathbf{a})$ matrisinin $j$. sütunudur. @thm:matrix-of-map gereğince, sütunları $D\mathbf{f}(\mathbf{a})\mathbf{e}_j$ olan matris, $D\mathbf{f}(\mathbf{a})$ dönüşümünün matrisidir.
:::

::: lean thm:jacobian-represents-derivative
:::

Demek ki türevlenebilir bir dönüşüm için türevi, tek değişkenli türevler olan kısmi türevlerle hesaplarız. Koordinatlarda @eq:tot-jacobian-derivative şunu söyler:
$$ \mathbf{f}(\mathbf{a} + \mathbf{h}) \approx \mathbf{f}(\mathbf{a}) + J_{\mathbf{f}}(\mathbf{a})\mathbf{h} , \qquad f_i(\mathbf{a} + \mathbf{h}) \approx f_i(\mathbf{a}) + \sum_{j=1}^n \partial_j f_i(\mathbf{a}) \, h_j , $$
ve hata, $\lVert \mathbf{h} \rVert$ ile karşılaştırıldığında küçüktür.

::: pitfall pit:tot-jacobian-exists (Bir Jacobi matrisinin var olması dönüşümü türevlenebilir yapmaz)
@thm:jacobian-represents-derivative yalnızca tek yönde geçerlidir. @ex:tot-bad-function örneğindeki $f$ fonksiyonunun orijinde $(0 \;\; 0)$ Jacobi matrisi vardır ve fonksiyon orada türevlenebilir değildir. $J_{\mathbf{f}}(\mathbf{a})$ matrisini türev olarak kullanmadan önce $\mathbf{f}$ dönüşümünün $\mathbf{a}$ noktasında türevlenebilir olduğunu kontrol edin. @sec:tot-c1 kısmı bunu kontrol etmenin olağan yolunu verir.
:::

::: example ex:tot-jacobian-examples (Jacobi matrisleri)
1. $\mathbf{f}(x, y, z) = (xyz, \; x^2 + z)$ için $2 \times 3$ boyutlu şu matrisi buluruz:
$$ J_{\mathbf{f}}(x, y, z) = \begin{pmatrix} yz & xz & xy \\ 2x & 0 & 1 \end{pmatrix} . $$
2. $f \colon U \to \mathbb{R}$ fonksiyonu için Jacobi matrisi bir satırdır: $J_f(\mathbf{a}) = \big(\partial_1 f(\mathbf{a}) \;\; \cdots \;\; \partial_n f(\mathbf{a})\big)$. $f(x, y) = xy$ için bu matris $(y \;\; x)$ olur ve @ex:tot-derivative-examples örneğiyle uyuşur.
3. $\boldsymbol{\gamma} \colon I \to \mathbb{R}^m$ eğrisi için $n = 1$ olur ve Jacobi matrisi, Bölüm 3'teki $\boldsymbol{\gamma}'(t)$ sütunudur. $n = m = 1$ için bu matris, N1'deki $1 \times 1$ boyutlu $(f'(a))$ matrisidir.
4. $\mathbf{f}(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$ dönüşümünün Jacobi matrisi her noktada $A$'dır.
:::

::: example ex:tot-polar-jacobian (Kutupsal koordinatlar)
$\mathbf{P}(r, \theta) = (r\cos\theta, \; r\sin\theta)$ dönüşümü, kutupsal koordinatları düzlemin noktasına götürür. Jacobi matrisi şudur:
$$ J_{\mathbf{P}}(r, \theta) = \begin{pmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{pmatrix} , \qquad \det J_{\mathbf{P}}(r, \theta) = r . $$
İlk sütun, orijinden uzağa doğru bakan birim vektördür. İkinci sütun ise saat yönünün tersine dönen birim vektörün $r$ katıdır. @thm:c1-implies-differentiable teoremi $\mathbf{P}$ dönüşümünün türevlenebilir olduğunu gösterir, bu yüzden $D\mathbf{P}(r, \theta)$ bu matristir.

@fig:tot-jacobian-grid içindeki resim bunun ne anlama geldiğini gösteriyor. $(r, \theta)$ düzlemindeki küçük bir $[r, r + \delta] \times [\theta, \theta + \delta]$ karesi, bir dairesel halkanın bir parçasına gider. Bu parça, $J_{\mathbf{P}}(r, \theta)$ matrisinin kareden elde ettiği paralelkenara yakındır ve alanı $r\delta^2$ değerine yakındır.
:::

::: figure fig:tot-jacobian-grid {fig=n2-jacobian-grid width=0.9}
(a) $(r, \theta)$ düzleminde kenarı $\delta = 0.15$ olan karelerden oluşan bir ızgara. $(r, \theta) = (1, 0.6)$ noktasındaki kare işaretlenmiştir. (b) Izgara doğrularının $\mathbf{P}$ altındaki görüntüleri; bunlar çemberler ve ışınlardır. İşaretli kare, bir dairesel halkanın boyalı parçasına gider. Kesikli paralelkenar $\mathbf{P}(1, 0.6) + J_{\mathbf{P}}(1, 0.6)\,[0, \delta]^2$ kümesidir. Parçanın alanı $0.0242$, paralelkenarın alanı ise $r\delta^2 = 0.0225$'tir.
:::

::: check chk:tot-jacobian
$\mathbf{f}(x, y) = (x + y, \; xy, \; e^x)$ dönüşümünün $(0, 1)$ noktasındaki Jacobi matrisini bulun.
:::
