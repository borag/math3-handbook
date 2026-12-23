---
title: Alıştırmalar
source: content/N2-multivariable-calculus/01-rn/exercises.md
source_hash: "5c2c657a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rn-norms-practice {level=1}
$\mathbb{R}^4$ içinde $\mathbf{x} = (1, -2, 0, 2)$ ve $\mathbf{y} = (3, 0, -1, 1)$ olsun.

1. $\lVert \mathbf{x} \rVert$, $\lVert \mathbf{x} \rVert_1$ ve $\lVert \mathbf{x} \rVert_\infty$ değerlerini hesaplayın. Aynısını $\mathbf{y}$ için de yapın.
2. $d(\mathbf{x}, \mathbf{y})$ uzaklığını ve $\mathbf{x}$ ile $\mathbf{y}$ arasındaki uzaklığı 1-normunda ve maksimum normunda hesaplayın.
3. $\mathbf{x} \cdot \mathbf{y}$ değerini ve $\mathbf{x}$ ile $\mathbf{y}$ arasındaki açıyı hesaplayın.
:::

::: exercise exr:rn-cauchy-schwarz-practice {level=1}
1. $\mathbf{x} = (2, 1, -2)$ ve $\mathbf{y} = (1, 3, 1)$ için Cauchy-Schwarz eşitsizliğini kontrol edin.
2. $x^2 + y^2 + z^2 = 1$ küresi üzerinde $x + 2y + 2z$ ifadesinin en büyük değerini ve bu değere ulaşıldığı noktayı bulun.
3. Her $a$, $b$ ve $c$ gerçek sayısı için $(a + b + c)^2 \le 3(a^2 + b^2 + c^2)$ olduğunu gösterin.
:::

::: exercise exr:rn-lines-planes {level=1}
1. $(1, 2, 3)$ ve $(2, 0, 4)$ noktalarından geçen doğrunun bir parametrik denklemini yazın. Bu doğrunun $x + y + z = 3$ düzlemiyle ve $2x + y + z = 3$ düzlemiyle kesişip kesişmediğine karar verin ve kesiştiği noktaları bulun.
2. $(1, 1, 0)$, $(0, 1, 1)$ ve $(1, 0, 1)$ noktalarından geçen düzlemin bir normal denklemini bulun.
3. Orijinden $\mathbb{R}^5$ içindeki $x_1 - x_2 + 2x_3 - 3x_4 + x_5 = 8$ hiperdüzlemine olan uzaklığı ve dikmenin ayak noktasını bulun.
:::

::: exercise exr:rn-unit-spheres {level=1}
1. Düzlemde $\lVert \mathbf{x} \rVert_1 = 2$, $\lVert \mathbf{x} \rVert = 2$ ve $\lVert \mathbf{x} \rVert_\infty = 2$ kümelerini tek bir resimde çizin.
2. Düzlemde, maksimum normuna göre $(1, 1)$ noktasına uzaklığı en çok $\tfrac12$ olan noktaların kümesini çizin.
3. $\mathbb{R}^2$ içinde hangi noktalar için $\lVert \mathbf{x} \rVert_\infty = \lVert \mathbf{x} \rVert$ olur?
:::

::: exercise exr:rn-operator-practice {level=1}
Her matris için operatör normuna ait @eq:rn-entry-bounds sınırlarını hesaplayın, sonra normu hesaplayın.

1. $\begin{bmatrix} 0 & 2 \\ -3 & 0 \end{bmatrix}$. $\mathbf{e}_1$ ve $\mathbf{e}_2$ vektörlerini nereye götürdüğünü bulun.
2. $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$.
3. $1 \times 3$ boyutlu $\begin{bmatrix} 1 & 2 & 2 \end{bmatrix}$ matrisi.
:::

::: exercise exr:rn-reverse-triangle {level=2}
$\nu$, $\mathbb{R}^n$ üzerinde bir norm olsun.

1. Her $\mathbf{x}$ ve $\mathbf{y}$ için $|\nu(\mathbf{x}) - \nu(\mathbf{y})| \le \nu(\mathbf{x} - \mathbf{y})$ ters üçgen eşitsizliğini ispatlayın.
2. $\nu(\mathbf{x}_k - \mathbf{a}) \to 0$ ise $\nu(\mathbf{x}_k) \to \nu(\mathbf{a})$ olduğunu çıkarın.
3. Öklid normu için madde 1'deki eşitsizliğin eşitlik olduğu bütün $\mathbf{x}$ ve $\mathbf{y}$ vektörlerini bulun.
:::

::: exercise exr:rn-diagonal-norm {level=2}
1. $D$, köşegen elemanları $d_1, \dots, d_n$ olan köşegen $n \times n$ matrisi olsun. Tekil değerleri kullanmadan $\lVert D \rVert = \max_i |d_i|$ olduğunu ispatlayın.
2. Her ortogonal $Q$ matrisi için $\lVert Q \rVert = 1$ olduğunu ve her $n \times m$ boyutlu $A$ matrisi için $\lVert QA \rVert = \lVert A \rVert$ olduğunu ispatlayın.
3. Ortogonal bir $Q$ ve köşegen bir $D$ için $Q D$ matrisinin operatör normunu çıkarın.
:::

::: exercise exr:rn-is-it-a-norm {level=2}
$\mathbb{R}^2$ üzerindeki şu fonksiyonlardan hangilerinin norm olduğuna karar verin. Norm kurallarını ispatlayın ya da bozulan bir kuralı gösterin.

1. $\nu(x, y) = 2|x| + 3|y|$.
2. $\nu(x, y) = \sqrt{x^2 + 4y^2}$.
3. $\nu(x, y) = |x - y|$.
4. $\nu(x, y) = \big(\sqrt{|x|} + \sqrt{|y|}\big)^2$.
5. $\nu(x, y) = \max(|x|, |x + y|)$.
:::

::: exercise exr:rn-norm-constants {level=2}
1. Düzlemin $\nu(x, y) = \sqrt{x^2 + 4y^2}$ normu için $c \lVert \mathbf{x} \rVert \le \nu(\mathbf{x}) \le C \lVert \mathbf{x} \rVert$ eşitsizliğini sağlayan en iyi $c$ ve $C$ sabitlerini bulun. İki birim yuvarı çizin.
2. $\mathbb{R}^n$ içindeki her $\mathbf{x}$ için $\lVert \mathbf{x} \rVert_1 \le n \lVert \mathbf{x} \rVert_\infty$ olduğunu ve $n$ sabitinin daha küçük yapılamayacağını gösterin.
3. $\mathbb{R}^n$ içindeki hangi $\mathbf{x}$ için $\lVert \mathbf{x} \rVert_1 = \sqrt n \, \lVert \mathbf{x} \rVert$ olur?
:::

::: exercise exr:rn-distance-sets {level=2}
1. $\mathbf{p}$ ve $\mathbf{q}$, $\mathbb{R}^n$ içinde iki farklı nokta olsun. $d(\mathbf{x}, \mathbf{p}) = d(\mathbf{x}, \mathbf{q})$ olan $\mathbf{x}$ noktalarının bir hiperdüzlem oluşturduğunu ispatlayın ve bu hiperdüzlemin normal vektörünü ve bir noktasını verin.
2. $\mathbf{a} \cdot \mathbf{x} = b_1$ ve $\mathbf{a} \cdot \mathbf{x} = b_2$ paralel hiperdüzlemleri arasındaki uzaklığı, yani birincinin bir noktası ile ikincinin bir noktası arasındaki en küçük uzaklığı bulun.
:::

::: exercise exr:rn-operator-compute {level=2 compute=true}
$A = \begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix}$ matrisinin operatör normunu tahmin eden bir program yazın. $k = 0, 1, \dots, m - 1$ için $\mathbf{u}_k = (\cos(\pi k/m), \sin(\pi k/m))$ birim vektörlerinde $\lVert A\mathbf{u}_k \rVert$ değerlerini hesaplayın ve en büyüğünü alın.

1. $m = 4, 16, 64, 256$ için tahmini yazdırın ve $A$'nın özdeğerlerinden bulunan kesin değerle karşılaştırın.
2. Neden 0'dan $2\pi$'ye kadar değil de 0'dan $\pi$'ye kadar olan açılar yeterlidir?
3. Tahminin hatasının $1/m$ gibi değil, $1/m^2$ gibi azaldığını gösterin. $\lVert A\mathbf{u} \rVert^2$ ifadesini açının bir fonksiyonu olarak yazın ve en büyük değerinin yakınına bakın.
:::

::: exercise exr:rn-max-row-sum {level=3}
$\mathbb{R}^n$ üzerinde bir $\nu$ normu ve $\mathbb{R}^m$ üzerinde bir $\mu$ normu, $m \times n$ boyutlu bir matrisin $\lVert A \rVert_{\nu, \mu} = \sup \{ \mu(A\mathbf{x}) : \nu(\mathbf{x}) \le 1 \}$ operatör normunu verir.

1. İki tarafta da maksimum normu için operatör normunun en büyük satır toplamı olduğunu ispatlayın: $\lVert A \rVert_{\infty, \infty} = \max_i \sum_j |a_{ij}|$.
2. İki tarafta da 1-normu için operatör normunun en büyük sütun toplamı olduğunu ispatlayın: $\lVert A \rVert_{1, 1} = \max_j \sum_i |a_{ij}|$.
3. İkisini de @ex:rn-shear-norm içindeki $S$ kayması için hesaplayın ve $\lVert S \rVert$ ile karşılaştırın.
:::

::: exercise exr:rn-two-by-two {level=3}
$A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$ olsun, $s = a^2 + b^2 + c^2 + d^2$ alın ve $\Delta = ad - bc$ olsun.

1. Şunu ispatlayın:
$$ \lVert A \rVert^2 = \frac{s + \sqrt{s^2 - 4\Delta^2}}{2} . $$
$A^{\mathsf T} A$ matrisinin özdeğerlerini, izini ve determinantını kullanın.
2. Formülü @ex:rn-shear-norm içindeki $S$ kayması üzerinde kontrol edin.
3. Ancak ve ancak $A$ bir ortogonal matrisin katı ise $\lVert A \rVert = \lVert A \rVert_F / \sqrt 2$ olduğunu çıkarın.
:::

::: exercise exr:rn-norms-compact {level=3}
@thm:norms-equivalent içindeki alt sınır için ikinci bir ispat verin. $\mathbb{R}^n$'nin kapalı ve sınırlı bir kümesi üzerinde sürekli bir fonksiyonun minimumu olduğunu (Bölüm 2'deki @thm:extreme-value-rn) birim küre $\{\mathbf{x} : \lVert \mathbf{x} \rVert = 1\}$ üzerinde kullanın. Önce her $\nu$ normunun sürekli olduğunu gösterin: $|\nu(\mathbf{x}) - \nu(\mathbf{y})| \le C \lVert \mathbf{x} - \mathbf{y} \rVert$.
:::

::: exercise exr:rn-equality-triangle {level=3}
1. Öklid normu için $\lVert \mathbf{x} + \mathbf{y} \rVert = \lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert$ eşitliğinin yalnızca vektörlerden biri ötekinin negatif olmayan bir katı olduğunda geçerli olduğunu ispatlayın.
2. Bunun maksimum normu ve 1-normu için bozulduğunu gösterin: düzlemde birbirinin katı olmayan ve üçgen eşitsizliğinde eşitlik veren $\mathbf{x}$ ve $\mathbf{y}$ vektörleri verin.
3. $\mathbb{R}^2$ içindeki her $\mathbf{x}$ için $\lVert B\mathbf{x} \rVert = \lVert \mathbf{x} \rVert_\infty$ eşitliğini sağlayan tersinir bir $2 \times 2$ boyutlu $B$ matrisinin olmadığını çıkarın. Demek ki maksimum normu, denk olmalarına rağmen, başka koordinatlarda yazılmış Öklid normu değildir.
:::

::: exercise exr:rn-triangle-lean {level=2 lean=true}
Mathlib'de kitaptaki $\mathbb{R}^3$ uzayı `EuclideanSpace ℝ (Fin 3)` ile, $\lVert \mathbf{x} \rVert$ normu ise `‖x‖` ile yazılır. Bu uzaydaki $\mathbf{x}$ ve $\mathbf{y}$ için $\lVert \mathbf{x} + \mathbf{y} \rVert \le \lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert$ üçgen eşitsizliğini ispatlayın. Sonra @exr:rn-reverse-triangle içindeki ters üçgen eşitsizliğini orada ispatlayın.
:::

::: lean exr:rn-triangle-lean
:::

::: exercise exr:rn-minkowski {level=4 source=minkowski1896}
$K$, $\mathbb{R}^n$'nin bir alt kümesi olsun. Ancak ve ancak $K$ şu beş özelliği taşıyorsa $K$'nin bir $\nu$ normunun $\{\nu \le 1\}$ birim yuvarı olduğunu ispatlayın:

1. $K$ sınırlıdır;
2. $K$, $r > 0$ olmak üzere bir $\lVert \mathbf{x} \rVert \le r$ yuvarını içerir;
3. $K$ simetriktir: her $\mathbf{x} \in K$ için $-\mathbf{x} \in K$;
4. $K$ dışbükeydir: herhangi iki noktası arasındaki doğru parçasını içerir;
5. $K$, her $0 < t < 1$ için $t\mathbf{x} \in K$ olan her $\mathbf{x}$ noktasını içerir.

Karşıtı için $K$'nin ölçer fonksiyonu olan $\nu(\mathbf{x}) = \inf \{ t > 0 : \mathbf{x} / t \in K \}$ fonksiyonunu alın.
:::
