---
title: Yüksek dereceli formlar
source: content/N2-multivariable-calculus/16-differential-forms/03-df-k-forms.md
source_hash: "620c310e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1-form tek bir vektörü ölçer. Derecesi 2 olan bir form, $\mathbf{u}$, $\mathbf{v}$ vektör çiftini ya da onların gerdiği küçük paralelkenarı ölçer. Düzlemde doğal ölçü, A1'deki işaretli alandır:
$$ (dx \wedge dy)(\mathbf{u}, \mathbf{v}) = \det \begin{pmatrix} u_1 & v_1 \\ u_2 & v_2 \end{pmatrix} = u_1 v_2 - u_2 v_1 . $$ {#eq:df-dx-dy}
@thm:det-volume gereğince bunun mutlak değeri paralelkenarın alanıdır. $\mathbf{u}$'dan $\mathbf{v}$'ye dönüş saat yönünün tersindeyse işaret $+$, saat yönündeyse $-$ olur (@fig:df-wedge-area). Yani $(dx \wedge dy)(\mathbf{v}, \mathbf{u}) = -(dx \wedge dy)(\mathbf{u}, \mathbf{v})$ ve $(dx \wedge dy)(\mathbf{u}, \mathbf{u}) = 0$ olur.

::: figure fig:df-wedge-area {fig=n2-wedge-area width=0.85}
(a) $\mathbf{u} = (2, 0.5)$ ve $\mathbf{v} = (0.7, 1.5)$ vektörleri alanı $2.65$ olan bir paralelkenar gerer. $\mathbf{u}$'dan $\mathbf{v}$'ye dönüş saat yönünün tersindedir ve $(dx \wedge dy)(\mathbf{u}, \mathbf{v}) = 2.65$ olur. (b) Ters sırada dönüş saat yönündedir ve $(dx \wedge dy)(\mathbf{v}, \mathbf{u}) = -2.65$ olur.
:::

## k dereceli formlar

$1 \le i_1 < i_2 < \dots < i_k \le n$ olacak biçimde bir $I = (i_1, \dots, i_k)$ indis listesi ve $\mathbb{R}^n$ içinde $\mathbf{v}_1, \dots, \mathbf{v}_k$ vektörleri için $dx_I$ şöyle tanımlansın:
$$ dx_I(\mathbf{v}_1, \dots, \mathbf{v}_k) = \det \begin{pmatrix} (\mathbf{v}_1)_{i_1} & \cdots & (\mathbf{v}_k)_{i_1} \\ \vdots & & \vdots \\ (\mathbf{v}_1)_{i_k} & \cdots & (\mathbf{v}_k)_{i_k} \end{pmatrix} . $$ {#eq:df-dx-list}
Matris, sütunları $\mathbf{v}_1, \dots, \mathbf{v}_k$ olan $n \times k$ matrisin $i_1, \dots, i_k$ satırlarını tutar. Böylece $dx_I$, $\mathbf{v}_1, \dots, \mathbf{v}_k$ üzerine kurulu paralelyüzün gölgesinin işaretli hacmini, $x_{i_1}, \dots, x_{i_k}$ koordinat uzayında ölçer.

::: definition def:k-form (k dereceli diferansiyel form)
$k \ge 1$ olsun. $U$ üzerinde $k$ dereceli bir **diferansiyel form** (differential form), yani bir $k$-form, şu biçimde bir ifadedir:
$$ \omega = \sum_{I} a_I \, dx_I , $$
burada toplam, uzunluğu $k$ olan artan $I$ listeleri üzerinden alınır ve $a_I$ katsayıları $U$ üzerinde fonksiyonlardır. Bir $\mathbf{x}$ noktasında $k$ vektörü $\omega(\mathbf{x})(\mathbf{v}_1, \dots, \mathbf{v}_k) = \sum_I a_I(\mathbf{x}) \, dx_I(\mathbf{v}_1, \dots, \mathbf{v}_k)$ sayısına götürür. Bir $0$-form, $U$ üzerinde bir fonksiyondur.
:::

::: lean def:k-form
:::

Uzunluğu $k$ olan $\binom{n}{k}$ tane artan liste vardır. Bu yüzden $\mathbb{R}^n$ üzerinde bir $k$-formun $\binom{n}{k}$ katsayısı vardır ve $k > n$ için 0'dan başka $k$-form yoktur. Determinant kurallarına (@def:determinant) göre $\omega(\mathbf{x})$ her vektörde doğrusaldır, iki vektör yer değiştirince işareti değişir ve iki vektör eşitse 0 olur. Derecesi $n$ olan $dx_1 \wedge \dots \wedge dx_n$ formu, $n$ vektörün determinantını, yani paralelyüzlerinin işaretli hacmini verir.

## Kama çarpımı

$dx \wedge dy$ içindeki $\wedge$ simgesi formların bir çarpımıdır. Herhangi bir sırada $j_1, \dots, j_k$ indisleri için $dx_{j_1} \wedge \dots \wedge dx_{j_k}$ formu, @eq:df-dx-list ile $j_1, \dots, j_k$ satırları bu sırada alınarak tanımlanır. İki indis eşitse matrisin iki satırı eşittir ve form 0 olur. Değilse satırları artan sıraya dizin. İki satırın her yer değişimi işareti değiştirir. Böylece $dx_{j_1} \wedge \dots \wedge dx_{j_k} = \pm dx_I$ olur. Burada $I$, sıralanmış listedir.

::: definition def:wedge-product (Kama çarpımı) {lean="none: Mathlib has the wedge product only for alternating maps without a topology, not for continuous alternating maps"}
$\alpha = \sum_I a_I \, dx_I$ bir $k$-form ve $\beta = \sum_J b_J \, dx_J$, $U$ üzerinde bir $l$-form olsun. Bunların **kama çarpımı** (wedge product) şu $(k + l)$-formdur:
$$ \alpha \wedge \beta = \sum_{I} \sum_{J} a_I b_J \; dx_{i_1} \wedge \dots \wedge dx_{i_k} \wedge dx_{j_1} \wedge \dots \wedge dx_{j_l} . $$ {#eq:df-wedge}
Bir $f$ fonksiyonu için $f \wedge \beta = f \beta$ olur.
:::

::: proposition prop:df-wedge-rules (Kama çarpımının kuralları) {lean="none: the statement uses the wedge product of forms, which this library has not defined yet"}
$\alpha$ bir $k$-form, $\beta$ bir $l$-form ve $\gamma$ bir $m$-form olsun. Üçü de $U$ üzerindedir.

1. Çarpım her çarpanda doğrusaldır ve $(\alpha \wedge \beta) \wedge \gamma = \alpha \wedge (\beta \wedge \gamma)$ olur.
2. $\beta \wedge \alpha = (-1)^{kl} \, \alpha \wedge \beta$. Özel olarak, 1-formlar için $\beta \wedge \alpha = -\alpha \wedge \beta$ ve $\alpha \wedge \alpha = 0$ olur.
3. 1-formlar $\alpha_1, \dots, \alpha_k$ ve bir noktadaki $\mathbf{v}_1, \dots, \mathbf{v}_k$ vektörleri için $(\alpha_1 \wedge \dots \wedge \alpha_k)(\mathbf{v}_1, \dots, \mathbf{v}_k) = \det \big( \alpha_l(\mathbf{v}_m) \big)_{l, m = 1}^{k}$ olur.
:::

::: proof
1. Doğrusallık @eq:df-wedge ifadesinden çıkar. Birleşme özelliğinin iki tarafı da, $a_I b_J c_K$ terimlerinin, üç $dx$ listesinin tek satırda yazılmış çarpımıyla çarpılmasından oluşan toplamlardır.
2. Doğrusallık nedeniyle $\alpha = dx_I$ ve $\beta = dx_J$ almak yeterlidir. $dx_J$'nin $l$ çarpanını $dx_I$'nin $k$ çarpanının önüne taşımak için her birini $k$ çarpanın yanından geçirin. Bunlar komşuların $kl$ yer değişimidir ve her biri işareti değiştirir. $k = l = 1$ için $\alpha \wedge \alpha = -\alpha \wedge \alpha$ elde ederiz, dolayısıyla $\alpha \wedge \alpha = 0$ olur.
3. İki taraf da her $\alpha_l$'de doğrusaldır: sol taraf madde 1 gereğince, sağ taraf ise determinant her satırda doğrusal olduğu için. Her $\alpha_l$, $dx_1, \dots, dx_n$'nin katlarının toplamıdır. Bu yüzden $\alpha_l = dx_{j_l}$ almak yeterlidir. O zaman $\alpha_l(\mathbf{v}_m) = (\mathbf{v}_m)_{j_l}$ olur ve iki taraf da @eq:df-dx-list içindeki, $j_1, \dots, j_k$ satırlı determinanttır.
:::

## Uzayda formlar

$\mathbb{R}^3$ içinde 2-formları $dy \wedge dz$, $dz \wedge dx$, $dx \wedge dy$ devirli sırasıyla yazarız. $\mathbf{F} = (P, Q, R)$ alanı ve $\mathbf{u}$, $\mathbf{v}$ vektörleri için @eq:df-dx-list şunu verir:
$$ \big( P \, dy \wedge dz + Q \, dz \wedge dx + R \, dx \wedge dy \big)(\mathbf{u}, \mathbf{v}) = \mathbf{F} \cdot (\mathbf{u} \times \mathbf{v}) , $$ {#eq:df-two-form-flux}
çünkü üç $2 \times 2$ determinant, vektörel çarpımın koordinatlarıdır. Dolayısıyla bu 2-form, yani $\mathbf{F}$'nin akı formu, $\mathbf{F}$'nin $\mathbf{u}$ ve $\mathbf{v}$ üzerindeki küçük paralelkenardan geçen akısını ölçer. Aynı biçimde $f \, dx \wedge dy \wedge dz$ ifadesi $f \det(\mathbf{u}, \mathbf{v}, \mathbf{w})$ değerini, yani $f$ çarpı işaretli bir hacmi verir. Uzayda fonksiyonlar 0-formlarla ve 3-formlarla, vektör alanları 1-formlarla ve 2-formlarla eşleşir.

::: example ex:df-wedge-3d (Uzayda kama çarpımları)
$\alpha = a_1 \, dx + a_2 \, dy + a_3 \, dz$ ve $\beta = b_1 \, dx + b_2 \, dy + b_3 \, dz$ sabit katsayılı olsun. @prop:df-wedge-rules kullanarak açın: $dx \wedge dx$, $dy \wedge dy$ ve $dz \wedge dz$ terimleri 0'dır ve $dy \wedge dx = -dx \wedge dy$ olur. O zaman
$$ \alpha \wedge \beta = (a_2 b_3 - a_3 b_2) \, dy \wedge dz + (a_3 b_1 - a_1 b_3) \, dz \wedge dx + (a_1 b_2 - a_2 b_1) \, dx \wedge dy . $$
Katsayılar $\mathbf{a} \times \mathbf{b}$ vektörünün koordinatlarıdır. Bir çarpan daha, $\gamma = c_1 \, dx + c_2 \, dy + c_3 \, dz$, şunu verir: $\alpha \wedge \beta \wedge \gamma = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{c} \; dx \wedge dy \wedge dz = \det(\mathbf{a}, \mathbf{b}, \mathbf{c}) \, dx \wedge dy \wedge dz$.
:::

::: check chk:df-k-forms
1. $\mathbf{u} = (1, 2, 3)$ ve $\mathbf{v} = (0, 1, -1)$ için $(dx \wedge dz)(\mathbf{u}, \mathbf{v})$ değerini hesaplayın.
2. $(dx + 2 \, dy) \wedge (3 \, dx - dy)$ ifadesini $dx \wedge dy$'nin bir katı olarak yazın.
3. $\mathbb{R}^5$ üzerinde bir 3-formun kaç katsayısı vardır?
:::
