---
title: Alıştırmalar
source: content/A1-linear-algebra/01-vectors/exercises.md
source_hash: "48b2800f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:vector-arithmetic {level=1}
$\mathbf{u} = (1, 2, -1)$ ve $\mathbf{v} = (3, 0, 2)$ olsun. $\mathbf{u} + \mathbf{v}$, $2\mathbf{u} - 3\mathbf{v}$, $\mathbf{u} \cdot \mathbf{v}$, $\lVert \mathbf{u} \rVert$ ve $\lVert \mathbf{v} \rVert$ değerlerini hesaplayın.
:::

::: exercise exr:angles-given {level=1}
Her çiftteki iki vektör arasındaki açıyı bulun.

1. $(1, 1, 0)$ ve $(0, 1, 1)$.
2. $(1, 2)$ ve $(-2, 1)$.
3. $(2, -1)$ ve $(-4, 2)$.
:::

::: exercise exr:unit-vectors {level=1}
1. $(3, 4, 12)$ yönündeki birim vektörü bulun.
2. $(1, -2, 2)$ vektörünün zıt yönünü gösteren ve uzunluğu 2 olan vektörü bulun.
:::

::: exercise exr:combination-2d {level=1}
$(5, 3)$ ve $(0, 7)$ vektörlerini $(1, 2)$ ve $(3, -1)$ vektörlerinin doğrusal bileşimleri olarak yazın. Her iki bileşimi de ok yolları olarak çizin.
:::

::: exercise exr:line-plane-equations {level=1}
1. $(2, -1, 3)$ ve $(4, 0, 1)$ noktalarından geçen doğrunun bir parametrik denklemini yazın.
2. $(1, 0, 2)$ noktasından geçen ve normal vektörü $(3, -1, 4)$ olan düzlemin normal denklemini yazın.
:::

::: exercise exr:cross-compute {level=1}
$(1, 2, 3) \times (4, 5, 6)$ vektörünü hesaplayın. Sonucun her iki çarpana da ortogonal olduğunu kontrol edin ve $(1, 2, 3)$ ile $(4, 5, 6)$ üzerine kurulan paralelkenarın alanını bulun.
:::

::: exercise exr:plane-through-points {level=2}
$(1, 0, 0)$, $(0, 1, 0)$ ve $(1, 1, 1)$ noktalarından geçen düzlemin normal denklemini bulun. $(2, 3, 4)$ noktası bu düzlemin üzerinde mi?
:::

::: exercise exr:distances {level=2}
1. $(2, 1, 3)$ noktasının $x + y - z = 1$ düzlemine uzaklığını bulun.
2. $x + 2y + 2z = 3$ ve $x + 2y + 2z = 12$ düzlemlerinin normal vektörü aynıdır. İki düzlem arasındaki uzaklığı bulun.
:::

::: exercise exr:span-a-plane {level=2}
$h$ hangi sayı olduğunda $(1, 2, 0)$, $(0, 1, 1)$ ve $(2, h, 1)$ vektörleri orijinden geçen tek bir düzlemde bulunur? Bu $h$ için $(2, h, 1)$ vektörünü diğer iki vektörün doğrusal bileşimi olarak yazın.
:::

::: exercise exr:point-line-distance {level=2}
$\{\, t(1, 2) : t \in \mathbb{R} \,\}$ doğrusu üzerinde $(4, 1)$ noktasına en yakın noktayı ve $(4, 1)$ noktasının doğruya uzaklığını bulun. Resmi çizin.
:::

::: exercise exr:triangle-equality-case {level=2}
$\mathbf{u}$ ve $\mathbf{v}$, $\mathbb{R}^n$ içinde vektörler olsun. $\lVert \mathbf{u} + \mathbf{v} \rVert = \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$ eşitliğinin ancak ve ancak vektörlerden biri ötekinin $c \geq 0$ olmak üzere $c$ katı olduğunda sağlandığını ispatlayın.
:::

::: exercise exr:rhombus-diagonals {level=2}
$\mathbf{u}$ ve $\mathbf{v}$ bir paralelkenarın kenarları olsun, yani köşegenleri $\mathbf{u} + \mathbf{v}$ ve $\mathbf{u} - \mathbf{v}$ olsun. Köşegenlerin ancak ve ancak $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$ olduğunda, yani paralelkenar bir eşkenar dörtgen olduğunda ortogonal olduğunu ispatlayın.
:::

::: exercise exr:cs-discriminant {level=3 lean=true}
@thm:cauchy-schwarz için ikinci bir ispat verin. $\mathbb{R}^n$ içinde $\mathbf{v} \neq \mathbf{0}$ olan $\mathbf{u}$ ve $\mathbf{v}$ vektörleri için, $t$ gerçek sayısının $f(t) = \lVert \mathbf{u} + t\mathbf{v} \rVert^2$ fonksiyonuna bakın. $f(t)$ ifadesini $t$ cinsinden ikinci dereceden bir polinom olarak yazın ve her $t$ için $f(t) \geq 0$ olduğunu kullanın.
:::

::: exercise exr:parallelogram-norms {level=3}
1. $\mathbb{R}^n$ içindeki bütün $\mathbf{u}$, $\mathbf{v}$ için $\mathbf{u} \cdot \mathbf{v} = \tfrac14 \left( \lVert \mathbf{u} + \mathbf{v} \rVert^2 - \lVert \mathbf{u} - \mathbf{v} \rVert^2 \right)$ olduğunu ispatlayın. Demek ki uzunluklar iç çarpımı belirler.
2. $N_1(x, y) = |x| + |y|$ ve $N_\infty(x, y) = \max(|x|, |y|)$ fonksiyonları da $\mathbb{R}^2$ içindeki bir vektörün büyüklüğünü ölçer. Bu ikisinin de @prop:parallelogram-law ile verilen paralelkenar özdeşliğini sağlamadığını gösterin.
3. $N$, $\mathbb{R}^2$ kümesinden $\geq 0$ sayılara giden ve her $\mathbf{u}$, $\mathbf{v}$ için $N(\mathbf{u} + \mathbf{v})^2 + N(\mathbf{u} - \mathbf{v})^2 = 2N(\mathbf{u})^2 + 2N(\mathbf{v})^2$ eşitliğini sağlayan bir fonksiyon olsun. $\langle \mathbf{u}, \mathbf{v} \rangle = \tfrac14 \left( N(\mathbf{u} + \mathbf{v})^2 - N(\mathbf{u} - \mathbf{v})^2 \right)$ tanımını yapın. $N(\mathbf{0}) = 0$, $\langle \mathbf{u}, \mathbf{v} \rangle = \langle \mathbf{v}, \mathbf{u} \rangle$, $\langle \mathbf{u}, \mathbf{u} \rangle = N(\mathbf{u})^2$ ve $\langle \mathbf{u} + \mathbf{w}, \mathbf{v} \rangle + \langle \mathbf{u} - \mathbf{w}, \mathbf{v} \rangle = 2\langle \mathbf{u}, \mathbf{v} \rangle$ olduğunu ispatlayın.
:::

::: exercise exr:lagrange-cs {level=3}
@prop:cross-orthogonal içindeki 2. kısım olan Lagrange özdeşliğini kullanarak, $\mathbb{R}^3$ içindeki vektörler için @thm:cauchy-schwarz teoreminin eşitlik durumuyla birlikte ikinci bir ispatını verin.
:::

::: exercise exr:double-cross {level=3}
$\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$, $\mathbb{R}^3$ içinde vektörler olsun.

1. $\mathbf{u} \times (\mathbf{v} \times \mathbf{w}) = (\mathbf{u} \cdot \mathbf{w})\mathbf{v} - (\mathbf{u} \cdot \mathbf{v})\mathbf{w}$ olduğunu ispatlayın.
2. Buradan $\mathbf{u} \times (\mathbf{v} \times \mathbf{w}) + \mathbf{v} \times (\mathbf{w} \times \mathbf{u}) + \mathbf{w} \times (\mathbf{u} \times \mathbf{v}) = \mathbf{0}$ olduğunu çıkarın.
3. 1\. kısmı kullanarak @sec:cross-product kısmındaki birleşmeli olmama örneğini açıklayın.
:::

::: exercise exr:cube-diagonals {level=4 source=hefferon2020}
$\mathbb{R}^n$ içindeki $[-1, 1]^n$ küpünün $2^n$ köşesi vardır: bütün elemanları $1$ ya da $-1$ olan vektörler. Bir ana köşegen, bir $\mathbf{c}$ köşesini karşı köşe $-\mathbf{c}$ ile birleştirir.

1. İki ana köşegen arasında ortaya çıkan bütün açıları $n$'nin bir fonksiyonu olarak bulun.
2. Birbirine ortogonal iki ana köşegenin ancak ve ancak $n$ çift olduğunda var olduğunu ispatlayın.
3. $n$ büyürken, iki ana köşegen arasındaki sıfırdan farklı en küçük açının ve bir ana köşegenle bir ayrıt arasındaki açının limitini bulun.
:::

::: exercise exr:heron {level=4 source=heath1921}
Bir üçgenin kenar uzunlukları $a$, $b$, $c$ ve alanı $A$'dır. Bir köşeyi orijine, öteki iki köşeyi $\mathbb{R}^3$ içinde $\mathbf{u}$ ve $\mathbf{v}$ noktalarına koyun; $\lVert \mathbf{u} \rVert = a$, $\lVert \mathbf{v} \rVert = b$ ve $\lVert \mathbf{u} - \mathbf{v} \rVert = c$ olsun. @prop:cross-orthogonal kullanarak Heron formülünü ispatlayın:
$$ 16A^2 = (a + b + c)(-a + b + c)(a - b + c)(a + b - c) . $$
:::

## Konuşalım

- $(1, 2)$ ve $(2, 4)$ vektörlerinin düzlemin her noktasına neden ulaşamadığını, $(1, 2)$ ve $(2, 3)$ vektörlerinin ise neden ulaşabildiğini bir arkadaşınıza açıklayın. Bir çizim kullanın, formül kullanmayın.
- Bir arkadaşınızla tartışın: $\mathbb{R}^{100}$ içinde bir açı çizemezsiniz. İki vektör arasındaki açı orada yine de neden anlamlıdır ve bunun için bu bölümün hangi teoremi gerekir?
- İç çarpımı birine kendi sözlerinizle, “bir uzunluk çarpı bir gölge” olarak öğretin. Sonra ondan iki alışveriş listesinin bir fiyat listesiyle iç çarpımını hesaplamasını isteyin ve bu sayının ne anlama geldiğini konuşun.
- Küçük bir proje: aynı uzunlukta iki sayı listesini okuyan ve bunların iç çarpımını, uzunluklarını ve aralarındaki açıyı yazdıran bir program yazın. Programı, günlük adım sayıları ya da iki haftanın notları gibi, önem verdiğiniz bir tablonun iki satırında kullanın ve sonucu başkalarına gösterin.
