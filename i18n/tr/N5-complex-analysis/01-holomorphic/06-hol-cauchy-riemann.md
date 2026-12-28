---
title: Cauchy-Riemann denklemleri
source: content/N5-complex-analysis/01-holomorphic/06-hol-cauchy-riemann.md
source_hash: "4fc943f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$U \subseteq \mathbb{C}$ açık kümesi üzerindeki bir $f \colon U \to \mathbb{C}$ fonksiyonu, aynı zamanda $\mathbb{R}^2$'nin bir alt kümesinden $\mathbb{R}^2$'ye giden bir dönüşümdür. $z = x + iy$ olmak üzere $f = u + iv$ yazarız. Burada $u = \operatorname{Re} f$ ve $v = \operatorname{Im} f$, $(x, y)$'nin gerçek fonksiyonlarıdır. N2, bu dönüşüme bir [[total-derivative]] (@def:total-derivative) verir. Bu, $\mathbb{R}^2$'nin bir doğrusal dönüşümüdür ve [[jacobian-matrix]] şudur:
$$ J = \begin{pmatrix} u_x & u_y \\ v_x & v_y \end{pmatrix} . $$
Bu kısım, hangi gerçek türevlerin karmaşık türev olduğunu araştırır.

## Denklemler

@sec:hol-polar kısmına göre $c = p + iq$ ile çarpma, $\mathbb{R}^2$'nin, matrisi @eq:hol-rotation-matrix eşitliğindeki matris olan doğrusal dönüşümüdür. Bu matrisin köşegen elemanları eşit, köşegen dışındaki elemanları ise birbirinin ters işaretlisidir. Bir $\mathbb{R}^2 \to \mathbb{R}^2$ doğrusal dönüşümü, ancak ve ancak matrisi bu biçimdeyse bir karmaşık sayıyla çarpmadır.

::: theorem thm:hol-cauchy-riemann (Cauchy-Riemann denklemleri)
$U$ açık kümesi üzerinde $f = u + iv$ olsun ve $a \in U$ olsun. O zaman $f$, ancak ve ancak $a$'da bir tam türevi varsa ve $a$'daki kısmi türevleri şu denklemleri sağlıyorsa $a$'da karmaşık türevlenebilirdir:
$$ u_x = v_y, \qquad u_y = -v_x . $$ {#eq:hol-cauchy-riemann}
Bu durumda $f'(a) = u_x + i v_x = v_y - i u_y$ olur ve $a$'daki Jacobi determinantı $|f'(a)|^2$'dir.
:::

::: proof
$h = s + it$ sayısını $(s, t)$ vektörüyle özdeşleyelim. $f'(a) = c = p + iq$ var olsun. @prop:hol-linear-approximation gereğince $f(a + h) = f(a) + ch + o(|h|)$ olur ve $h \mapsto ch$ doğrusaldır. Demek ki $f$'nin $a$'da $h \mapsto ch$ tam türevi vardır ve matrisi @eq:hol-rotation-matrix eşitliğindeki matristir. @thm:jacobian-represents-derivative gereğince bu matrisin elemanları kısmi türevlerdir: $u_x = p = v_y$ ve $v_x = q = -u_y$.

Tersine, tam türev var olsun ve @eq:hol-cauchy-riemann sağlansın. $p = u_x(a)$ ve $q = v_x(a)$ alalım. O zaman Jacobi matrisi $\begin{pmatrix} p & -q \\ q & p \end{pmatrix}$ olur, dolayısıyla tam türev $c = p + iq$ ile $h \mapsto ch$ dönüşümüdür. Tam türevin tanımı gereğince $|f(a + h) - f(a) - ch| / |h| \to 0$ olur ve bu da @eq:hol-linear-approximation eşitliğidir. Determinant $p^2 + q^2 = |c|^2$'dir.
:::

::: lean thm:hol-cauchy-riemann
:::

@eq:hol-cauchy-riemann denklemlerine **Cauchy-Riemann denklemleri** (Cauchy-Riemann equations) denir. Bu denklemler, gerçek türevin bir dönme ve bir ölçeklemeden oluştuğunu söyler. @fig:hol-small-square, bir $z_0$ noktasının yakınındaki küçük bir kare için bunun ne demek olduğunu gösterir: karenin $z^2$ altındaki görüntüsü, $f'(z_0)$'ın bir argümanı kadar döndürülmüş ve $|f'(z_0)|$ ile ölçeklenmiş bir kareye yakındır.

::: figure fig:hol-small-square {fig=n5-hol-small-square width=0.8}
(a) Köşeleri $z_0 = 1 + 0.5i$, $z_0 + h$, $z_0 + h + ih$ ve $z_0 + ih$ olan kare. Burada $h = 0.3$. (b) Karenin $f(z) = z^2$ altındaki görüntüsü ve kesikli çizgiyle $z \mapsto f(z_0) + f'(z_0)(z - z_0)$ altındaki görüntüsü. Burada $f'(z_0) = 2 + i$ olup modülü $\sqrt 5 = 2.236$, esas argümanı $\arctan \tfrac12 = 0.464$'tür. İki görüntü $(z - z_0)^2$ kadar farklıdır. Bu fark köşelerde en çok $2h^2 = 0.18$ olur.
:::

Tek bir noktada denklemlerin sağlanması karmaşık türev vermez: @thm:hol-cauchy-riemann ayrıca bir tam türev de ister. $f(z) = \sqrt{|xy|}$ fonksiyonu $0$'da @eq:hol-cauchy-riemann denklemlerini sağlar, çünkü dört kısmi türevin hepsi orada sıfırdır. Ama $0$'da karmaşık türevlenebilir değildir (@exr:hol-where-differentiable). Kısmi türevler sürekliyse tam türev, N2 sayesinde kendiliğinden gelir.

::: theorem thm:hol-cr-sufficient (Sürekli kısmi türevler ve denklemler)
$U$ açık kümesi üzerinde $f = u + iv$ olsun. $u_x$, $u_y$, $v_x$ ve $v_y$ var olsun ve $U$ üzerinde sürekli olsun. Ayrıca @eq:hol-cauchy-riemann, $U$'nun her noktasında sağlansın. O zaman $f$, $U$'nun her noktasında karmaşık türevlenebilirdir ve $f' = u_x + i v_x$ süreklidir.
:::

::: proof
Sürekli kısmi türevleri olan bir dönüşümün her noktada bir tam türevi vardır (@thm:c1-implies-differentiable). Her noktada @thm:hol-cauchy-riemann teoremini uygulayın.
:::

::: lean thm:hol-cr-sufficient
:::

::: example ex:hol-exponential-cr (Bölüm 2'nin üstel fonksiyon dediği bir fonksiyon)
$f(x + iy) = e^x \cos y + i e^x \sin y$ olsun. O zaman $u_x = e^x \cos y = v_y$ ve $u_y = -e^x \sin y = -v_x$ olur ve kısmi türevler süreklidir. @thm:hol-cr-sufficient gereğince $f$, $\mathbb{C}$ üzerinde karmaşık türevlenebilirdir ve $f' = u_x + i v_x = f$ olur. $g' = g$ eşitliğini sağlayan gerçek fonksiyonlar yalnızca $e^x$'in katlarıdır. Bu $f$ ise aynı özelliğe sahip ve $f(0) = 1$ olan bir karmaşık fonksiyondur.
:::

## Wirtinger türevleri

Denklemler, $z = x + iy$ ve $\bar z = x - iy$ değişkenlerinde kısa bir biçim alır. $x = (z + \bar z)/2$ ve $y = (z - \bar z)/2i$ olduğundan zincir kuralı aşağıdaki operatörleri akla getirir.

::: definition def:hol-wirtinger (Wirtinger türevleri)
$f_x$ ve $f_y$ kısmi türevleri olan bir $f$ fonksiyonu için **Wirtinger türevleri** (Wirtinger derivatives) şunlardır:
$$ \frac{\partial f}{\partial z} = \frac12 \Big( \frac{\partial f}{\partial x} - i \frac{\partial f}{\partial y} \Big), \qquad \frac{\partial f}{\partial \bar z} = \frac12 \Big( \frac{\partial f}{\partial x} + i \frac{\partial f}{\partial y} \Big) . $$ {#eq:hol-wirtinger}
:::

::: lean def:hol-wirtinger
:::

$f = u + iv$ için $2\,\partial f / \partial \bar z$ ifadesinin gerçek kısmı $u_x - v_y$, sanal kısmı $u_y + v_x$'tir. Demek ki Cauchy-Riemann denklemleri tek bir karmaşık denklemdir:
$$ \frac{\partial f}{\partial \bar z} = 0 , $$
ve bu durumda $\partial f / \partial z = u_x + i v_x = f'$ olur. Bu operatörler doğrusaldır ve çarpım kuralını sağlar. $\partial z / \partial z = 1$, $\partial \bar z / \partial z = 0$, $\partial z / \partial \bar z = 0$ ve $\partial \bar z / \partial \bar z = 1$ eşitliklerini verirler. Bu yüzden $z$ ve $\bar z$ cinsinden bir polinomun türevini, $z$ ve $\bar z$ bağımsız değişkenlermiş gibi alabiliriz. Örneğin $|z|^2 = z \bar z$ için $\partial |z|^2 / \partial \bar z = z$ olur ve bu yalnızca $0$'da sıfırdır. Sürekli ikinci kısmi türevleri olan bir fonksiyon için $\frac{\partial}{\partial z} \frac{\partial}{\partial \bar z} = \frac14 \big( \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} \big)$ olur. Dolayısıyla N2'deki [[laplacian]], $4 \partial^2 / \partial z \partial \bar z$'dir.

::: check chk:hol-cauchy-riemann
1. $u$ ve $v$'yi hesaplayarak $z^3$ için Cauchy-Riemann denklemlerini kontrol edin.
2. $x^2 + a y^2 + i b xy$ fonksiyonunun $\mathbb{C}$ üzerinde denklemleri sağladığı bütün $a, b$ gerçek sayılarını bulun.
3. $z^2 \bar z$ fonksiyonunun $\partial / \partial \bar z$ türevini hesaplayın ve bu fonksiyonun nerede karmaşık türevlenebilir olduğunu bulun.
:::
