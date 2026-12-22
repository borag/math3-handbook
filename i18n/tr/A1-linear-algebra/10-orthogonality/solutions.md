---
title: Çözümler
source: content/A1-linear-algebra/10-orthogonality/solutions.md
source_hash: "6aac0fa7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:inner-products
1. Hayır. Çarpım $(u_1 + u_2)(v_1 + v_2)$'dir ve $\mathbf{u} = \mathbf{v} = (1, -1)$ için $1 - 1 - 1 + 1 = 0$ verir, oysa $\mathbf{u} \neq \mathbf{0}$'dır. Pozitiflik sağlanmaz.
2. $\lVert x^2 \rVert^2 = \int_0^1 x^4 \, dx = \tfrac15$, bu yüzden $\lVert x^2 \rVert = 1/\sqrt5$.
3. $(3, -2)$, çünkü $2 \cdot 1 \cdot 3 + 3 \cdot 1 \cdot (-2) = 0$. Bu vektörün sıfırdan farklı her katı da uygundur.
:::

::: answer chk:orthonormal-bases
1. Her vektörün uzunluğu $\sqrt{1 + 4 + 4}/3 = 1$'dir ve standart iç çarpımlar $(2 + 2 - 4)/9$, $(2 - 4 + 2)/9$ ve $(4 - 2 - 2)/9$'dur, hepsi 0. @thm:orthogonal-independent gereğince $\mathbb{R}^3$ içindeki üç ortonormal vektör bir taban oluşturur. $(3, 0, 3)$ vektörünün koordinatları $(3 + 0 + 6)/3 = 3$, $(6 + 0 - 6)/3 = 0$ ve $(6 + 0 + 3)/3 = 3$'tür.
2. $(a, b) = (\tfrac45, -\tfrac35)$ ya da $(a, b) = (-\tfrac45, \tfrac35)$.
3. $\lVert Q\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T}Q^{\mathsf T}Q\mathbf{x} = \lVert \mathbf{x} \rVert^2$, bu yüzden $\lVert Q\mathbf{x} \rVert = 5$.
:::

::: answer chk:complements
1. $W^{\perp}$, $(1, 0, 1)$ ve $(0, 1, 1)$ vektörlerine ortogonal olan vektörlerin doğrusudur, yani $x + z = 0$ ve $y + z = 0$ denklemlerinin çözümleridir. Bu, $(1, 1, -1)$ noktasından geçen doğrudur.
2. $C(A^{\mathsf T})^{\perp} = N(A)$ uzayının boyutu $5 - 2 = 3$, $C(A)^{\perp} = N(A^{\mathsf T})$ uzayının boyutu $3 - 2 = 1$'dir.
3. Hayır. @thm:complement gereğince $\mathbb{R}^3$ içindeki bir doğrunun tümleyeni bir düzlemdir. $(1, 1, 1)$ vektörü, $(1, -1, 0)$ noktasından geçen doğrunun tümleyeninde yer alır, ama $(0, 0, 1)$ vektörü de orada yer alır ve bu vektör $(1, 1, 1)$ noktasından geçen doğru üzerinde değildir.
:::

::: answer chk:projections
1. $\mathbf{a} \cdot \mathbf{b} = 6$ ve $\mathbf{a} \cdot \mathbf{a} = 3$, bu yüzden $\mathbf{p} = 2\mathbf{a} = (2, 2, 2)$ ve $\mathbf{e} = (-1, 0, 1)$; $\mathbf{e} \cdot \mathbf{a} = 0$.
2. $P = \tfrac15\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ ve $P^2 = \tfrac{1}{25}\begin{bmatrix} 5 & 10 \\ 10 & 20 \end{bmatrix} = P$.
3. $\mathbf{0}$. $\mathbf{p} = \mathbf{0}$ vektörü $W$ içindedir ve $\mathbf{b} - \mathbf{0} = \mathbf{b}$ vektörü $W^{\perp}$ içindedir.
:::

::: answer chk:gram-schmidt
1. $\mathbf{q}_1 = (\tfrac35, \tfrac45)$. Sonra $(1, 0) \cdot \mathbf{q}_1 = \tfrac35$ ve $\mathbf{v}_2 = (1, 0) - \tfrac35\mathbf{q}_1 = (\tfrac{16}{25}, -\tfrac{12}{25})$, uzunluğu $\tfrac45$, bu yüzden $\mathbf{q}_2 = (\tfrac45, -\tfrac35)$.
2. $\lVert 1 \rVert = 1$, bu yüzden $q_1 = 1$. Sonra $\langle x, 1 \rangle = \tfrac12$ ve $v_2 = x - \tfrac12$, $\lVert v_2 \rVert^2 = \int_0^1 (x - \tfrac12)^2 \, dx = \tfrac{1}{12}$. Böylece $q_2 = 2\sqrt3\,(x - \tfrac12)$.
3. $Q = A$ ve $R = I$. Bu, @thm:qr içindeki türden bir ayrışımdır ve yalnızca bir tanedir.
:::

::: answer chk:orthogonal-matrices
1. İlk satır, $(\tfrac35, \tfrac45)$ vektörüne ortogonal bir birim vektör olmalıdır, bu yüzden $(a, b) = (\tfrac45, -\tfrac35)$ ya da $(-\tfrac45, \tfrac35)$. O zaman satırlar ortonormaldir, yani $QQ^{\mathsf T} = I$ ve @prop:orthogonal-matrix gereğince $Q$ ortogonaldir.
2. Üçü de $\det Q$'ya eşittir ve bu değer $1$ ya da $-1$'dir: $\det Q^{\mathsf T} = \det Q$, $\det Q^{-1} = 1/\det Q = \det Q$ ve $\det Q^3 = (\det Q)^3 = \det Q$.
3. $\lVert \mathbf{x} \rVert = \lVert Q\mathbf{x} \rVert = \sqrt{9 + 16 + 144} = 13$.
:::

::: answer chk:householder
1. @prop:orth-householder-target gereğince $\mathbf{v} = (0, 1) - (1, 0) = (-1, 1)$ ve $H = I - \begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$. Ayna, $y = x$ doğrusudur.
2. $x_1 = -3 < 0$ olduğundan $\alpha = 5$ ve $\mathbf{v} = (-3 - 5, 4) = (-8, 4)$. Yansıma $\mathbf{x}$ vektörünü $(5, 0)$ vektörüne götürür.
3. İkinci yansımanın normalinde 1. yerde 0 vardır. Bu yüzden $H_2$ 1. satırı korur ve her sütunda yalnızca $2, \dots, m$ elemanlarını doğrusal bir dönüşümle değiştirir. 1. sütunda bu elemanlar 0'dır ve doğrusal bir dönüşüm $\mathbf{0}$ vektörünü $\mathbf{0}$ vektörüne götürür.
:::

## Alıştırmalar

::: solution exr:orth-check-inner
1. Evet. Bu, ağırlıkları 2 ve 1 olan @eq:orth-weighted ağırlıklı çarpımıdır.
2. Hayır. Doğrusal değildir: $\langle \mathbf{0}, \mathbf{0} \rangle = 1$, oysa doğrusallık $\langle 0\mathbf{x}, \mathbf{y} \rangle = 0$ verir. Pozitiflik de sağlanmaz.
3. Hayır. $\langle \mathbf{e}_1, \mathbf{e}_1 \rangle = 0$ ve $\langle (1, -1), (1, -1) \rangle = -2$.
4. Evet. Her terim $\mathbf{x}$'in bir elemanı ile $\mathbf{y}$'nin bir elemanının çarpımı olduğundan simetri ve doğrusallık sağlanır; ortadaki iki terim de simetriktir. Pozitiflik için $\langle \mathbf{x}, \mathbf{x} \rangle = x_1^2 + 2x_1x_2 + 2x_2^2 = (x_1 + x_2)^2 + x_2^2$ ifadesi yalnızca $x_2 = 0$ ve $x_1 + x_2 = 0$ olduğunda, yani $\mathbf{x} = \mathbf{0}$ olduğunda 0'dır.
:::

::: solution exr:orth-project-lines
1. $\mathbf{a} \cdot \mathbf{b} = 7$ ve $\mathbf{a} \cdot \mathbf{a} = 25$, bu yüzden $\mathbf{p} = \tfrac{7}{25}(3, 4) = (\tfrac{21}{25}, \tfrac{28}{25})$ ve $\mathbf{e} = (\tfrac{4}{25}, -\tfrac{3}{25})$. Kontrol: $\tfrac{12 - 12}{25} = 0$.
2. $\mathbf{a} \cdot \mathbf{b} = 3$ ve $\mathbf{a} \cdot \mathbf{a} = 2$, bu yüzden $\mathbf{p} = (\tfrac32, 0, \tfrac32)$ ve $\mathbf{e} = (-\tfrac12, 2, \tfrac12)$. Kontrol: $-\tfrac12 + \tfrac12 = 0$.
3. $\mathbf{a} \cdot \mathbf{b} = 1$ ve $\mathbf{a} \cdot \mathbf{a} = 4$, bu yüzden $\mathbf{p} = (\tfrac14, \tfrac14, \tfrac14, \tfrac14)$ ve $\mathbf{e} = (\tfrac34, -\tfrac14, -\tfrac14, -\tfrac14)$. Kontrol: $\tfrac34 - \tfrac34 = 0$.
:::

::: solution exr:orth-check-orthonormal
1. Her vektörün dört elemanı $\pm\tfrac12$'dir, bu yüzden uzunluğu $\sqrt{4/4} = 1$'dir. İki farklı vektör tam iki yerde aynı işaretli, iki yerde farklı işaretlidir; bu yüzden standart iç çarpımları $\tfrac14(1 + 1 - 1 - 1) = 0$'dır. @thm:orthogonal-independent gereğince $\mathbb{R}^4$ içindeki dört ortonormal vektör bir taban oluşturur.
2. $\mathbf{v} \cdot \mathbf{q}_1 = \tfrac{10}{2} = 5$, $\mathbf{v} \cdot \mathbf{q}_2 = \tfrac{1 + 2 - 3 - 4}{2} = -2$, $\mathbf{v} \cdot \mathbf{q}_3 = \tfrac{1 - 2 + 3 - 4}{2} = -1$ ve $\mathbf{v} \cdot \mathbf{q}_4 = \tfrac{1 - 2 - 3 + 4}{2} = 0$. Böylece $\mathbf{v} = 5\mathbf{q}_1 - 2\mathbf{q}_2 - \mathbf{q}_3$ ve $25 + 4 + 1 + 0 = 30 = 1 + 4 + 9 + 16$.
:::

::: solution exr:orth-gs-hand
$r_{11} = \lVert \mathbf{a}_1 \rVert = 2$ ve $\mathbf{q}_1 = \tfrac12(1, 1, 1, 1)$. Sonra $r_{12} = \mathbf{a}_2 \cdot \mathbf{q}_1 = 5$ ve $\mathbf{v}_2 = (1, 2, 3, 4) - \tfrac52(1, 1, 1, 1) = (-\tfrac32, -\tfrac12, \tfrac12, \tfrac32)$, $r_{22} = \lVert \mathbf{v}_2 \rVert = \sqrt{5}$. Böylece $\mathbf{q}_2 = (-3, -1, 1, 3)/(2\sqrt5)$ ve
$$ \begin{bmatrix} 1 & 1 \\ 1 & 2 \\ 1 & 3 \\ 1 & 4 \end{bmatrix} = \begin{bmatrix} 1/2 & -3/(2\sqrt5) \\ 1/2 & -1/(2\sqrt5) \\ 1/2 & 1/(2\sqrt5) \\ 1/2 & 3/(2\sqrt5) \end{bmatrix} \begin{bmatrix} 2 & 5 \\ 0 & \sqrt5 \end{bmatrix} . $$
:::

::: solution exr:orth-angle-functions
1. $\lVert x \rVert^2 = \tfrac13$, $\lVert x^2 \rVert^2 = \tfrac15$ ve $\langle x, x^2 \rangle = \int_0^1 x^3 \, dx = \tfrac14$. Böylece $\lVert x \rVert = 1/\sqrt3$, $\lVert x^2 \rVert = 1/\sqrt5$ ve $\cos\theta = \tfrac14\sqrt{15} \approx 0.968$, yani $\theta \approx 14.5^\circ$. İki fonksiyon neredeyse aynı yönü gösterir.
2. $\langle x^2 - cx, x \rangle = \tfrac14 - \tfrac{c}{3} = 0$ denkleminden $c = \tfrac34$.
:::

::: solution exr:orth-complement-compute
1. $x + 2y + 3z = 0$ denkleminin çözümleri; taban $(-2, 1, 0)$, $(-3, 0, 1)$.
2. $x_1 + x_3 = 0$ ve $x_2 + x_4 = 0$ denklemlerinin çözümleri; taban $(-1, 0, 1, 0)$, $(0, -1, 0, 1)$.
3. Düzlem $\{(1, 1, 1)\}^{\perp}$'dir, doğrusu $(1, 1, 1)$ noktasından geçen $L$'dir ve $W = L^{\perp}$. @thm:complement gereğince $W^{\perp} = (L^{\perp})^{\perp} = L$; taban $(1, 1, 1)$.
:::

::: solution exr:orth-projection-matrix
1. $A$, sütunları $(1, 0, 1)$ ve $(1, 1, 0)$ olan matris olsun. $A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ ve $(A^{\mathsf T}A)^{-1} = \tfrac13\begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}$. Sonra
$$ P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T} = \frac13\begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & -1 \\ 1 & -1 & 2 \end{bmatrix} . $$
Bu matris simetriktir ve doğrudan çarpım $P^2 = \tfrac19\begin{bmatrix} 6 & 3 & 3 \\ 3 & 6 & -3 \\ 3 & -3 & 6 \end{bmatrix} = P$ verir.
2. $\mathbf{n} = (1, -1, -1)$ her iki sütuna da ortogonaldir. Sonra $I - P = \tfrac13\begin{bmatrix} 1 & -1 & -1 \\ -1 & 1 & 1 \\ -1 & 1 & 1 \end{bmatrix} = \mathbf{n}\mathbf{n}^{\mathsf T}/3$.
3. $P\mathbf{b}$ vektörü $C(P)$ içindedir. $C(P)$ içindeki her $P\mathbf{y}$ vektörü için $(\mathbf{b} - P\mathbf{b}) \cdot P\mathbf{y} = (P^{\mathsf T}(\mathbf{b} - P\mathbf{b})) \cdot \mathbf{y} = (P\mathbf{b} - P^2\mathbf{b}) \cdot \mathbf{y} = 0$ olur, @eq:transpose-dot gereğince. Böylece $P\mathbf{b}$, $\mathbf{b}$ vektörünün $C(P)$ üzerindeki ortogonal izdüşümüdür.
:::

::: solution exr:orth-qr-small
$\mathbf{q}_1 = \tfrac12(1, 1, 1, 1)$ ve $r_{11} = 2$, $r_{12} = (3 + 1 + 1 + 3)/2 = 4$, $\mathbf{v}_2 = (3, 1, 1, 3) - 2(1, 1, 1, 1) = (1, -1, -1, 1)$, $r_{22} = 2$ ve $\mathbf{q}_2 = \tfrac12(1, -1, -1, 1)$. Böylece
$$ Q = \frac12\begin{bmatrix} 1 & 1 \\ 1 & -1 \\ 1 & -1 \\ 1 & 1 \end{bmatrix}, \qquad R = \begin{bmatrix} 2 & 4 \\ 0 & 2 \end{bmatrix} . $$
Sonra $Q^{\mathsf T}\mathbf{b} = (5, 0)$ ve $R\hat{\mathbf{x}} = (5, 0)$ denkleminden $\hat x_2 = 0$ ve $\hat x_1 = \tfrac52$ bulunur. İzdüşüm $A\hat{\mathbf{x}} = (\tfrac52, \tfrac52, \tfrac52, \tfrac52)$'dir ve $(-\tfrac32, -\tfrac12, \tfrac12, \tfrac32)$ hatası her iki sütuna da ortogonaldir.
:::

::: solution exr:orth-four-subspaces
$R_2 \to R_2 - 2R_1$ satır işlemi $(1, 2, 0)$ ve $(0, 0, 1)$ satırlarını verir, bu yüzden $\operatorname{rank} A = 2$. Satır uzayının tabanı $(1, 2, 0)$, $(0, 0, 1)$'dir ve sıfır uzayının tabanı $(-2, 1, 0)$'dır; her iki satır da $(-2, 1, 0)$ vektörüne ortogonaldir ve $2 + 1 = 3$. Sütun uzayı tüm $\mathbb{R}^2$'dir, tabanı $(1, 2)$, $(0, 1)$'dir; sol sıfır uzayı $\{\mathbf{0}\}$'dır, tabanı boştur; $2 + 0 = 2$. Ayrıştırma için $\mathbf{x}_n$, $\mathbf{x}$ vektörünün sıfır uzayı üzerindeki izdüşümüdür: $\tfrac{-2 + 1}{5}(-2, 1, 0) = (\tfrac25, -\tfrac15, 0)$ ve $\mathbf{x}_r = \mathbf{x} - \mathbf{x}_n = (\tfrac35, \tfrac65, 1) = \tfrac35(1, 2, 0) + (0, 0, 1)$. Sonra $A\mathbf{x} = (3, 7)$ ve $A\mathbf{x}_r = (\tfrac35 + \tfrac{12}{5}, \tfrac65 + \tfrac{24}{5} + 1) = (3, 7)$.
:::

::: solution exr:orth-parallelogram
1. @prop:orth-pythagoras gereğince $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\langle \mathbf{u}, \mathbf{v} \rangle + \lVert \mathbf{v} \rVert^2$ ve $\mathbf{v}$ yerine $-\mathbf{v}$ alınırsa $\lVert \mathbf{u} - \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 - 2\langle \mathbf{u}, \mathbf{v} \rangle + \lVert \mathbf{v} \rVert^2$. İkisini toplayın. Kenarları $\mathbf{u}$ ve $\mathbf{v}$ olan bir paralelkenarda iki köşegenin karelerinin toplamı, dört kenarın karelerinin toplamına eşittir.
2. $\mathbf{u} = (1, 0)$ ve $\mathbf{v} = (0, 1)$ için $\lVert \mathbf{u} + \mathbf{v} \rVert_{\max} = \lVert \mathbf{u} - \mathbf{v} \rVert_{\max} = 1$, bu yüzden özdeşliğin sol tarafı 2'dir, sağ tarafı ise $2 + 2 = 4$'tür. Özdeşlik her iç çarpım için geçerli olduğundan, bu uzunlukları veren bir iç çarpım yoktur.
:::

::: solution exr:orth-reflector-three
1. $\lVert \mathbf{x} \rVert = 3$ ve $x_1 > 0$, bu yüzden $\alpha = -3$ ve $\mathbf{v} = (1 + 3, 2, 2) = (4, 2, 2)$, $\mathbf{v}^{\mathsf T}\mathbf{v} = 24$. Sonra
$$ H = I - \frac{1}{12}\begin{bmatrix} 16 & 8 & 8 \\ 8 & 4 & 4 \\ 8 & 4 & 4 \end{bmatrix} = \frac13\begin{bmatrix} -1 & -2 & -2 \\ -2 & 2 & -1 \\ -2 & -1 & 2 \end{bmatrix} . $$
2. $H\mathbf{x} = \tfrac13(-1 - 4 - 4, -2 + 4 - 2, -2 - 2 + 4) = (-3, 0, 0)$. $H$ biçimi gereği simetriktir. $H$'nin sütunlarının uzunluğu $\sqrt{1 + 4 + 4}/3 = 1$'dir ve standart iç çarpımları $(2 - 4 + 2)/9 = 0$, $(2 + 2 - 4)/9 = 0$ ve $(4 - 2 - 2)/9 = 0$'dır, bu yüzden $H^{\mathsf T}H = H^2 = I$.
3. $H(0, 3, 0) = (-2, 2, -1)$, yani $H$'nin ikinci sütununun 3 katı ve uzunluğu $\sqrt{4 + 4 + 1} = 3$'tür.
:::

::: solution exr:orth-nearest-line
Normal denklemler $\langle 1, 1 \rangle a + \langle x, 1 \rangle b = \langle x^2, 1 \rangle$ ve $\langle 1, x \rangle a + \langle x, x \rangle b = \langle x^2, x \rangle$'tir, yani $a + \tfrac12 b = \tfrac13$ ve $\tfrac12 a + \tfrac13 b = \tfrac14$. Bunlar $b = 1$ ve $a = -\tfrac16$ verir, bu yüzden en yakın polinom $x - \tfrac16$'dır. $e = x^2 - x + \tfrac16$ hatası için $\langle e, 1 \rangle = \tfrac13 - \tfrac12 + \tfrac16 = 0$ ve $\langle e, x \rangle = \tfrac14 - \tfrac13 + \tfrac{1}{12} = 0$. $e$, $x - \tfrac16$ polinomuna ortogonal olduğundan $\lVert e \rVert^2 = \langle e, x^2 \rangle = \tfrac15 - \tfrac14 + \tfrac{1}{18} = \tfrac{1}{180}$ ve uzaklık $1/\sqrt{180} = 1/(6\sqrt5) \approx 0.075$'tir.
:::

::: hint exr:orth-complement-proof
1. @eq:orth-coordinates ile $\mathbf{v} = \sum_i \langle \mathbf{v}, \mathbf{q}_i \rangle \mathbf{q}_i$ yazın. $\mathbf{v}$ vektörü, ancak ve ancak $i \le k$ için $\langle \mathbf{v}, \mathbf{q}_i \rangle = 0$ olduğunda $W^{\perp}$ içindedir. O zaman $\dim W^{\perp} = n - k$ olur ve tabanın iki parçasının rolleri değiştirilerek aynı argüman $(W^{\perp})^{\perp} = W$ sonucunu verir.
2. Birincisi için, bir vektör her $\mathbf{u} + \mathbf{w}$ vektörüne ancak ve ancak her $\mathbf{u}$ ve her $\mathbf{w}$ vektörüne ortogonal olduğunda ortogonaldir. İkincisi için birincisini $U^{\perp}$ ve $W^{\perp}$ için uygulayın ve $(X^{\perp})^{\perp} = X$ ile tümleyenleri alın.
:::

::: hint exr:orth-group
1. @prop:orth-matrix-group sonucunu izleyin.
2. $Q$ üst üçgen ise $Q^{-1}$ de üst üçgendir: geriye doğru yerine koyma, $Q\mathbf{x} = \mathbf{e}_j$ denklemini $i > j$ için $x_i = 0$ olacak biçimde çözer ve bu $\mathbf{x}$, $Q^{-1}$'in $j$. sütunudur. Ama $Q^{-1} = Q^{\mathsf T}$ alt üçgendir. İkisi birden olan matris köşegendir ve köşegen elemanları $d$ için $d^2 = 1$ olur.
3. $Q_2^{\mathsf T}Q_1$ ortogonaldir ve $R_2R_1^{-1}$ köşegeni pozitif bir üst üçgen matristir, bu yüzden ikisi de $I$'dır.
:::

::: hint exr:orth-legendre
1. $\langle x^k, x^l \rangle = \int_{-1}^1 x^{k+l} \, dx$ değeri $k + l$ çift olduğunda $2/(k + l + 1)$, tek olduğunda 0'dır. $x^3$ için yalnızca $x$ üzerindeki izdüşümüne ihtiyacınız vardır: $\langle x^3, x \rangle / \langle x, x \rangle = \tfrac{2/5}{2/3} = \tfrac35$.
2. $P_0 = 1$, $P_1 = x$, $P_2 = \tfrac12(3x^2 - 1)$, $P_3 = \tfrac12(5x^3 - 3x)$.
3. Üssü tek sayı olan bir kuvvet ile üssü çift sayı olan bir kuvvetin çarpımı, tek fonksiyon olur.
:::

::: hint exr:orth-reorthogonalize
İkinci geçiş, yuvarlama hatasının ilk geçişte geri koyduğu $\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$ yönündeki parçayı kaldırır. Çift duyarlıkta iki geçişle kayıp dört mertebe için de $10^{-15}$ civarında kalır, bir geçişli klasik yöntem ise 8. mertebeden itibaren yaklaşık 1'e ulaşır. İkinci geçiş işlem sayısını iki katına çıkarır.
:::

::: hint exr:orth-householder-count
1. $k$. aşamada blok $m - k + 1$ satır ve $n - k + 1$ sütun içerir. Her sütun $\mathbf{v}$ ile bir standart iç çarpım ve bir güncelleme ister, yaklaşık $4(m - k + 1)$ işlem. $4(m - k + 1)(n - k + 1)$ ifadesini $k = 1, \dots, n$ üzerinden toplayın; $\sum j \approx n^2/2$ ve $\sum j^2 \approx n^3/3$ kullanın.
2. @alg:gram-schmidt algoritmasının $j$. adımı $j - 1$ standart iç çarpım ve uzunluğu $m$ olan $j - 1$ güncelleme hesaplar, yaklaşık $4m(j - 1)$ işlem; toplamda yaklaşık $2mn^2$.
3. En içteki döngülerde her çarpmayı ve her toplamayı bir sayın.
:::

::: hint exr:orth-cartan-dieudonne
$n$ üzerinde tümevarım kullanın. $n = 1$ için $Q = \pm 1$ ve $-1$ bir yansımadır. $n > 1$ için, $Q\mathbf{e}_1 \neq \mathbf{e}_1$ ise $H$, @prop:orth-householder-target içindeki ve $Q\mathbf{e}_1$ vektörünü $\mathbf{e}_1$ vektörüne götüren yansıma olsun; değilse $H = I$ olsun. O zaman $HQ$ ortogonaldir ve $\mathbf{e}_1$ vektörünü sabit tutar, bu yüzden $\mathbf{e}_1^{\perp}$ uzayını kendisine götürür ve $HQ = \begin{bmatrix} 1 & 0 \\ 0 & Q' \end{bmatrix}$ olur; burada $Q'$ boyutu $n - 1$ olan ortogonal bir matristir. Normali $\mathbf{v}'$ olan $\mathbb{R}^{n-1}$ yansıması, normali $(0, \mathbf{v}')$ olan $\mathbb{R}^n$ yansımasının bloğudur. Determinant için, @prop:orth-householder ve $\mathbf{v}$ ile $\mathbf{v}^{\perp}$ tabanı gereğince her yansıma için $\det H = -1$'dir.
:::
