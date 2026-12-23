---
title: Alıştırmalar
source: content/N2-multivariable-calculus/14-surfaces/exercises.md
source_hash: "6ffa46fe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:surf-normal-compute {level=1}
$\mathbf{N} = \mathbf{r}_u \times \mathbf{r}_v$ normal vektörünü ve uzunluğunu hesaplayın.

1. $\mathbf{r}(u, v) = (u, \ v, \ 2u + 3v)$ düzlemi.
2. $\mathbf{r}(u, v) = (u \cos v, \ u \sin v, \ u^2)$ paraboloidi.
3. $\mathbf{r}(u, v) = (u \cos v, \ u \sin v, \ v)$ helikoidi.
:::

::: exercise exr:surf-cone-area {level=1}
1. @ex:surf-cylinder-cone örneğindeki yamayı kullanarak $z = \sqrt{x^2 + y^2}$, $0 \le z \le h$ konisinin alanını hesaplayın.
2. Koniyi tepe noktasından başlayan bir doğru boyunca kesip düzleştirin. Yarıçapı koninin ana doğrusu $\ell$ olan bir daire dilimi elde edersiniz. Alanının $\pi \rho \ell$ olduğunu gösterin. Burada $\rho$, taban çemberinin yarıçapıdır. Sonucu madde 1 ile karşılaştırın.
3. Dönel yüzeyler için @eq:surf-revolution-area formülüyle yarıçapı $a$ olan kürenin alanını hesaplayın.
:::

::: exercise exr:surf-graph-area {level=1}
Grafiğin alanını hesaplayın.

1. $[0, 1]^2$ karesi üzerinde $z = 1 + 2x + 2y$.
2. Birim disk üzerinde $z = xy$.
3. $[0, 1]^2$ karesi üzerinde $z = \tfrac{2}{3} \big( x^{3/2} + y^{3/2} \big)$.
:::

::: exercise exr:surf-regular {level=1}
Dönüşümün regüler bir yüzey yaması olup olmadığına karar verin. Değilse hangi koşulun nerede bozulduğunu söyleyin.

1. $[0, 1]^2$ üzerinde $\mathbf{r}(u, v) = (u + v, \ u - v, \ uv)$.
2. $[0, 4\pi] \times [0, 1]$ üzerinde $\mathbf{r}(u, v) = (\cos u, \ \sin u, \ v)$.
3. $[-1, 1] \times [0, 1]$ üzerinde $\mathbf{r}(u, v) = (u^2, \ v, \ 0)$.
:::

::: exercise exr:surf-torus-area {level=2}
@eq:surf-torus simidin $-\pi/2 \le v \le \pi/2$ olan bir dış yarısı ve $\pi/2 \le v \le 3\pi/2$ olan bir iç yarısı vardır. Her yarının alanını hesaplayın. Hangi yarı daha büyüktür ve neden? Toplamın $4\pi^2 a R$ olduğunu kontrol edin.
:::

::: exercise exr:surf-radial-flux {level=2}
1. $p$ bir gerçek sayı ve $\mathbf{F}(\mathbf{x}) = \mathbf{x} / \lVert \mathbf{x} \rVert^p$ olsun. $\mathbf{F}$'nin yarıçapı $a$ olan küreden dışarı doğru akısını hesaplayın. Hangi $p$ değerleri için akı $a$'ya bağlı değildir?
2. $\mathbf{F}(x, y, z) = (x, y, z)$ alanının $x^2 + y^2 \le a^2$, $0 \le z \le h$ kapalı silindirinden dışarı doğru akısını hesaplayın: yan yüzey ve iki disk için. Sonucu silindirin hacmiyle karşılaştırın.
:::

::: exercise exr:surf-integral-practice {level=2}
Yüzey integrallerini hesaplayın.

1. $\iint_S (x^2 + y^2) \, dS$, burada $S$ yarıçapı $a$ olan küredir. @ex:surf-sphere örneğindeki yamayı kullanın ve sonucu @chk:surf-integral ile karşılaştırın.
2. $\iint_S z \, dS$, burada $S$, $z = \sqrt{x^2 + y^2}$, $0 \le z \le 1$ konisidir.
3. $\iint_S \sqrt{x^2 + y^2} \, dS$, burada $S$, @exr:surf-normal-compute alıştırmasındaki helikoittir ve $0 \le u \le 1$, $0 \le v \le 2\pi$'dir.
:::

::: exercise exr:surf-flux-graph {level=2}
$S$, $z = 1 - x^2 - y^2$ paraboloidinin $z \ge 0$ olan kısmı olsun ve yukarı doğru yönlendirilsin. $\mathbf{F}(x, y, z) = (x, y, z)$ olsun.

1. @eq:surf-graph-flux ile $\iint_S \mathbf{F} \cdot d\mathbf{S}$ değerini hesaplayın.
2. $\mathbf{F}$'nin $z = 0$ düzlemindeki birim diskten, aşağı doğru yönlendirilmiş olarak, akısını hesaplayın.
3. İki yüzey birlikte bir cismi sınırlar. Toplam dışarı doğru akıyı cismin $\pi/2$ olan hacmiyle karşılaştırın.
:::

::: exercise exr:surf-helicoid-area {level=2}
$0 \le u \le 1$ ve $0 \le v \le 2\pi$ için $\mathbf{r}(u, v) = (u \cos v, \ u \sin v, \ v)$ helikoidinin alanını hesaplayın. Şunu kullanabilirsiniz:
$$ \int \sqrt{1 + u^2} \, du = \tfrac{1}{2} \Big( u \sqrt{1 + u^2} + \ln \big( u + \sqrt{1 + u^2} \big) \Big) . $$
:::

::: exercise exr:surf-area-compute {level=2 compute=true}
Örneklerdeki `Area` fonksiyonunu kullanın ya da kendi orta nokta kuralınızı yazın.

1. $x^2/4 + y^2/4 + z^2 = 1$ elipsoidinin alanını $(2 \sin\varphi \cos\theta, \ 2 \sin\varphi \sin\theta, \ \cos\varphi)$ yamasıyla $m = n = 10, 20, 40, 80$ için hesaplayın. Sonucu $34.6875\ldots$ kesin değeriyle karşılaştırın ve hatanın $m$'ye nasıl bağlı olduğunu tahmin edin.
2. $\sin x \sin y$ grafiğinin $[0, \pi]^2$ karesi üzerindeki alanını üç ondalık basamağa kadar hesaplayın. Sonucu karenin $\pi^2$ olan alanıyla karşılaştırın.
:::

::: exercise exr:surf-schwarz-lantern {level=3}
$A(m, n)$, @prop:schwarz-lantern önermesindeki Schwarz fenerinin alanı olsun.

1. $A(m, n) \ge 2mn \sin(\pi/m) (1 - \cos(\pi/m))$ olduğunu gösterin ve $m \to \infty$ iken $A(m, m^3) \to \infty$ olduğunu çıkarın.
2. $c > 0$ olsun ve $n_m$, $c m^2$'ye en yakın tam sayı olsun. $A(m, n_m) \to 2\pi \sqrt{1 + c^2 \pi^4/4}$ olduğunu gösterin. $\ge 2\pi$ olan her sayının, üçgenleri istenildiği kadar küçülen bir fener dizisinin alanlarının limiti olduğunu çıkarın.
3. $\alpha_m$, $L(m, m^3)$ içindeki bir üçgenin birim normali ile silindirin, üçgenin tabanının orta noktasındaki normali arasındaki açı olsun. $\alpha_m \to \pi/2$ olduğunu gösterin.
:::

::: exercise exr:surf-pappus {level=3}
$c \le t \le d$ için $(g(t), h(t))$, $xz$-düzleminin $x \ge 0$ yarı düzleminde, uzunluğu $\ell$ olan, $C^1$ sınıfından regüler bir eğri olsun. Eğrinin merkezinin eksene uzaklığı $\bar{g} = \frac{1}{\ell} \int_c^d g(t) \sqrt{g'^2 + h'^2} \, dt$ değeridir.

1. Pappus teoremini ispatlayın: eğrinin dönel yüzeyinin alanı $2\pi \bar{g} \, \ell$'dir.
2. Bunu kullanarak simidin alanını integral almadan bulun.
3. Yarıçapları $\rho_1$ ve $\rho_2$, ana doğrusu $\ell$ olan kesik koninin yan yüzünün alanını bulun.
:::

::: exercise exr:surf-level-set-normal {level=3}
$G$, $\mathbb{R}^3$ içindeki bir açık kümede $C^1$ sınıfından olsun. Bir noktanın yakınında $G(x, y, z) = 0$ düzey kümesi, $C^1$ sınıfından bir $z = f(x, y)$ fonksiyonunun grafiği olsun ve orada $G_z \ne 0$ olsun.

1. $f_x = -G_x/G_z$ ve $f_y = -G_y/G_z$ olduğunu göstermek için $G(x, y, f(x, y)) = 0$ eşitliğinin türevini alın.
2. Grafiğin $(-f_x, -f_y, 1)$ normalinin $\nabla G$'nin bir katı olduğunu ve $dS = \lVert \nabla G \rVert / |G_z| \, dx \, dy$ olduğunu gösterin.
3. Bunu $G = x^2 + y^2 + z^2 - a^2$ için uygulayın ve sonucu @ex:surf-hemisphere-graph ile karşılaştırın.
:::

::: exercise exr:surf-full-twist {level=3}
@eq:surf-mobius Möbius şeridini, doğru parçası tam bir tur dönecek biçimde değiştirin:
$$ \mathbf{r}(u, v) = \big( (2 + v \cos u) \cos u, \ (2 + v \cos u) \sin u, \ v \sin u \big) , \quad (u, v) \in [0, 2\pi] \times \big[ -\tfrac{1}{2}, \tfrac{1}{2} \big] . $$

1. $\mathbf{r}(2\pi, v) = \mathbf{r}(0, v)$ olduğunu gösterin. Böylece uçlar bükülmeden yapıştırılır.
2. Merkez çember üzerinde $\mathbf{N}(u, 0)$ değerini hesaplayın ve $\mathbf{N}(2\pi, 0) = \mathbf{N}(0, 0)$ olduğunu gösterin.
3. Tanım kümesinde $\mathbf{N}(u, v) \ne \mathbf{0}$ olduğunu varsayın. $\mathbf{N}/\lVert \mathbf{N} \rVert$ dönüşümünün bu şeridin bir yönlendirmesi olduğunu gösterin. @prop:mobius-not-orientable önermesinin ispatı bu şerit için nerede bozulur?
:::

::: exercise exr:surf-cross-lean {level=3 lean=true}
Mathlib, `u v : Fin 3 → R` vektörlerinin vektörel çarpımını `crossProduct u v` olarak, `u ⨯₃ v` gösterimiyle; iç çarpımı ise `u ⬝ᵥ v` olarak tanımlar [@mathlib2026]. `cross_anticomm`, `dot_self_cross`, `cross_dot_cross` ve `crossProduct_ne_zero_iff_linearIndependent` teoremlerini kullanarak, gerçek elemanlı vektörler için şunları Lean'de ifade edin ve ispatlayın:

1. $\mathbf{v} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{v})$ ve $\mathbf{u} \cdot (\mathbf{u} \times \mathbf{v}) = 0$;
2. $(\mathbf{u} \times \mathbf{v}) \cdot (\mathbf{u} \times \mathbf{v}) = (\mathbf{u} \cdot \mathbf{u})(\mathbf{v} \cdot \mathbf{v}) - (\mathbf{u} \cdot \mathbf{v})^2$, yani @prop:cross-orthogonal önermesinin arkasındaki özdeşlik;
3. ancak ve ancak $\mathbf{u}$ ile $\mathbf{v}$ doğrusal bağımsız ise $\mathbf{u} \times \mathbf{v} \ne \mathbf{0}$; bu, @def:regular-surface-patch tanımındaki koşuldur.
:::

::: lean exr:surf-cross-lean
:::

::: exercise exr:surf-hat-box {level=4 source=heath1897}
Arşimet, *On the Sphere and Cylinder* adlı eserinde, yarıçapı $a$ olan kürenin alanının, onu saran, yarıçapı $a$ ve yüksekliği $2a$ olan silindirin yan yüzünün alanına eşit olduğunu ispatladı [@heath1897]. Teoremin şapka kutusu teoremi adıyla anılan şu biçimini ispatlayın. $Z$, $x^2 + y^2 = a^2$, $-a \le z \le a$ silindiri olsun. $T$, kürenin kutuplar dışındaki her noktasını $z$ ekseninden yatay olarak uzağa, $Z$ üzerine götürsün:
$$ T(x, y, z) = \Big( \frac{a x}{\sqrt{x^2 + y^2}}, \ \frac{a y}{\sqrt{x^2 + y^2}}, \ z \Big) . $$
$T$'nin alanı koruduğunu gösterin: kürenin her bölgesi, $Z$ üzerindeki görüntüsüyle aynı alana sahiptir. Kürenin $z = c$ ve $z = d$ düzlemleri arasındaki kuşağının alanının $2\pi a (d - c)$ olduğunu çıkarın.
:::
