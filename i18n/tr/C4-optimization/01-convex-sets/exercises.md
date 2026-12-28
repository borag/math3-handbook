---
title: Alıştırmalar
source: content/C4-optimization/01-convex-sets/exercises.md
source_hash: "d1292679"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cvxs-hyperbola-region {level=1}
$C = \{ (x, y) \in \mathbb{R}^2 : xy \ge 1 , \ x > 0 \}$ olsun.

1. $C = \{ (x, y) : x > 0 , \ y \ge 1/x \}$ olduğunu ve $C$'nin her noktası için $y > 0$ olduğunu gösterin.
2. $C$'nin dışbükey olduğunu gösterin. $t \mapsto 1/t$ fonksiyonunun $(0, \infty)$ üzerinde dışbükey olduğunu kullanın ya da $(1 - t)(x_1, y_1) + t (x_2, y_2)$ noktasının $xy \ge 1$ koşulunu sağladığını doğrudan gösterin.
3. $\{ (x, y) : xy \ge 1 \}$ kümesi dışbükey midir?
:::

::: exercise exr:cvxs-project-disc {level=1}
1. $(3, 4)$ noktasının birim diske izdüşümünü ve diske uzaklığını bulun.
2. $(3, 4)$ noktasının $[-1, 1]^2$ karesine izdüşümünü bulun ve @eq:cvxs-obtuse ölçütünü $(-1, -1)$ köşesinde kontrol edin.
3. Disk karenin içinde yer alır. Diske izdüşüm, kareye izdüşümün ardından diske izdüşüm müdür? $(3, 0.5)$ noktasını deneyin.
:::

::: exercise exr:cvxs-simplex-example {level=2}
1. $y = (0.5, 1.5, -1)$ noktasının $\Delta_3$ üzerindeki izdüşümünü bulmak için @prop:cvxs-simplex-projection sonucunu kullanın. Sıralanmış listeyi ve $\tau$ değerini gösterin.
2. Cevabı @thm:cvxs-projection ölçütüyle kontrol edin: $\Delta_3$'ün her $z = e_i$ köşesi için $\langle y - p, z - p \rangle \le 0$ olduğunu gösterin ve bunun neden yeterli olduğunu açıklayın.
:::

::: exercise exr:cvxs-hull-five {level=2}
$X$, $(\pm 1, \pm 1)$ noktaları ile $(0, 2)$ noktasından oluşan beş nokta olsun.

1. $\operatorname{conv} X$ kümesini çizin ve uç noktalarını bulun. Onu beş doğrusal eşitsizliğin çözüm kümesi olarak yazın.
2. $(0, 1.5)$ noktasını, @thm:cvxs-caratheodory teoreminin vaat ettiği gibi, $X$'in üç noktasının dışbükey bileşimi olarak yazın.
3. $X$'e $(0, 3)$ noktasını ekleyin. Örtünün şimdi kaç uç noktası var?
:::

::: exercise exr:cvxs-dual-wedge {level=2}
$c > 0$ için $K_c = \{ (x, y) \in \mathbb{R}^2 : |y| \le c x \}$ olsun.

1. $K_c$'nin $(1, c)$ ve $(1, -c)$ tarafından üretilen koni olduğunu gösterin.
2. @eq:cvxs-dual-finite ile $K_c^*$ dual konisini bulun ve $K_c^* = K_{1/c}$ olduğunu gösterin.
3. Hangi $c$ için $K_c$ öz-dual olur? $K_2$ ve $K_2^*$ kümelerini çizin.
:::

::: exercise exr:cvxs-psd-not-polyhedral {level=2}
$\begin{bmatrix} a & b \\ b & c \end{bmatrix}$ simetrik matrisini $(a, b, c) \in \mathbb{R}^3$ noktasıyla özdeşleştirin.

1. Matrisin ancak ve ancak $a \ge 0$, $c \ge 0$ ve $ac \ge b^2$ ise pozitif yarı tanımlı olduğunu ve bu noktaların oluşturduğu $\mathbb{S}^2_+$ kümesinin kapalı bir dışbükey koni olduğunu gösterin.
2. $\mathbb{S}^2_+$ kümesinin $a + c = 2$ düzlemiyle kesitinin, $u^2 + b^2 \le 1$ olan $(1 + u, b, 1 - u)$ noktalarının kümesi, yani bir diskin birebir bir afin dönüşüm altındaki görüntüsü olduğunu gösterin.
3. Çokyüzlü bir koni $\{ z : Gz \le 0 \}$ düzlemle bir çokyüzlüde kesişir. @prop:cvxs-extreme-active sonucunu kullanarak $\mathbb{S}^2_+$ kümesinin çokyüzlü bir koni olmadığını gösterin.
:::

::: exercise exr:cvxs-caratheodory-boundary {level=3}
$X \subseteq \mathbb{R}^n$ olsun.

1. $X$, boyutu $d$ olan bir afin kümenin içinde yer alsın. $\operatorname{conv} X$ kümesinin her noktasının $X$'in en çok $d + 1$ noktasının dışbükey bileşimi olduğunu gösterin. @thm:cvxs-caratheodory teoreminin ispatını izleyin.
2. $x \in \operatorname{conv} X$, $\operatorname{conv} X$ kümesinin iç noktası olmayan bir nokta olsun. $x$'in $X$'in en çok $n$ noktasının dışbükey bileşimi olduğunu gösterin. $x$'ten geçen bir $H$ hiperdüzlemini bulmak için @thm:cvxs-supporting teoremini kullanın, $x$ için bir bileşimde pozitif ağırlığı olan $X$ noktalarının hepsinin $H$ içinde olduğunu gösterin ve madde 1'i uygulayın.
3. $\mathbb{R}^2$ içinde bir örnekle, iç bölgedeki bir noktanın $n + 1 = 3$ noktaya ihtiyaç duyabileceğini gösterin.
:::

::: exercise exr:cvxs-farkas-inequality-form {level=3}
@thm:cvxs-farkas teoreminin şu biçimini doğrudan ayırma teoreminden ispatlayın: $m \times k$ boyutlu bir $A$ matrisi ve $b \in \mathbb{R}^m$ için

1. $Ax \le b$, $x \ge 0$,
2. $y \ge 0$, $A^{\mathsf T} y \ge 0$, $b^{\mathsf T} y < 0$

sistemlerinden tek birinin çözümü vardır. $\{ Ax + s : x \ge 0 , \ s \ge 0 \}$ kümesini, yani $A$ ve $I$ matrislerinin sütunlarının ürettiği koniyi, ayrıca @prop:cvxs-cone-closed ve @thm:cvxs-separation sonuçlarını kullanın.
:::

::: exercise exr:cvxs-farkas-1902 {level=4 source=farkas1902}
Farkas'ın 1902 tarihli basit eşitsizlikler teorisi üzerine makalesini okuyun. Farkas lemmayı şu biçimde ifade eder: “$a_i^{\mathsf T} x \ge 0$, $i = 1, \dots, m$ eşitsizliklerinin her çözümü $c^{\mathsf T} x \ge 0$ koşulunu sağlıyorsa, $\lambda_i \ge 0$ olmak üzere $c = \sum_i \lambda_i a_i$ olur”.

1. Bu biçimin @thm:cvxs-farkas teoremine denk olduğunu gösterin.
2. Farkas'ın ispatını özetleyin ve ispatın limit mi kullandığını yoksa yalnızca sıralı bir cismin cebirini mi kullandığını söyleyin. Onu @sec:cvxs-farkas kısmındaki ispatla karşılaştırın.
:::

::: exercise exr:cvxs-vertices-compute {level=2 compute=true}
$P$, $[0, 1]^3$ küpünün $x + y + z \le 2$ eşitsizliğiyle kesilmiş hâli olsun.

1. $P$'nin köşelerini listelemek için `examples/C4/convex` paketindeki `Vertices` fonksiyonunu kullanın ve her köşede aktif olan kısıtları yazdırın.
2. Bir köşe veren satır üçlülerini sayın: satırlar doğrusal bağımsızdır ve çözüm olurludur. Bu sayı neden köşe sayısından büyüktür?
3. Listeyi örtüyle karşılaştırın. 7 eşitsizliğin her biri için aktif olduğu köşeleri sayın ve her birinin, aynı doğru üzerinde olmayan en az 3 köşesi bulunan bir yüz olduğunu kontrol edin. Bu sayımlardan ayrıt sayısı $E$'yi hesaplayın ve Euler formülünü ($V - E + F = 2$) kontrol edin.
:::

::: exercise exr:cvxs-farkas-compute {level=2 compute=true}
$A$ ve $b$ şöyle olsun:
$$ A = \begin{bmatrix} 1 & -1 & 0 & 2 \\ 2 & 1 & -1 & 0 \\ 0 & 1 & 1 & -1 \end{bmatrix} , \qquad b = \begin{bmatrix} 0 \\ -1 \\ 0 \end{bmatrix} . $$

1. $b$'yi $A$'nın sütunlarının ürettiği koniye izdüşürmek için `examples/C4/convex` paketindeki `NNLS` fonksiyonunu kullanın. $x$'i, $p = Ax$ izdüşümünü ve $\lVert b - p \rVert$ uzaklığını yazdırın.
2. $y$ sertifikasını bulmak için `Farkas` fonksiyonunu kullanın ve $A^{\mathsf T} y \ge 0$ ile $b^{\mathsf T} y < 0$ olduğunu elle kontrol edin. $y$'yi kesin kesirlerle yazın.
3. $p$ içinde hangi sütunlar kullanılıyor ve hangi sütunlar için $(A^{\mathsf T} y)_j = 0$ oluyor? Cevabı @eq:cvxs-nnls koşullarıyla açıklayın.
:::

::: exercise exr:cvxs-lean-inter {level=2 lean=true}
Mathlib, gerçek bir vektör uzayındaki dışbükey bir `s` kümesi için `Convex ℝ s` yazar ve `Convex.inter`, iki dışbükey kümenin kesişiminin dışbükey olduğunu söyler. Bunu ve yarı uzaylarla ilgili `convex_halfSpace_ge` ile `convex_halfSpace_le` olgularını kullanarak $x \ge 0$, $y \ge 0$, $x + y \le 1$ üçgeninin dışbükey olduğunu ispatlayın. Önce üçgeni üç yarı düzlemin kesişimi olarak yazın.

```lean
import Mathlib

theorem triangle_eq :
    {p : ℝ × ℝ | 0 ≤ p.1 ∧ 0 ≤ p.2 ∧ p.1 + p.2 ≤ 1} =
      {p : ℝ × ℝ | 0 ≤ p.1} ∩ {p : ℝ × ℝ | 0 ≤ p.2} ∩ {p : ℝ × ℝ | p.1 + p.2 ≤ 1} := by
  sorry

theorem convex_triangle :
    Convex ℝ {p : ℝ × ℝ | 0 ≤ p.1 ∧ 0 ≤ p.2 ∧ p.1 + p.2 ≤ 1} := by
  sorry
```
:::

::: lean exr:cvxs-lean-inter
:::

## Konuşalım

- Bir arkadaşınız şöyle diyor: “Bir küme, deliği olmadığında dışbükeydir.” Deliği olmayan ama dışbükey olmayan bir küme bulun. Sonra düzlemde, köşesi olmadığını söyleyeceğiniz dışbükey bir küme bulun. Her örnek tanımın hangi parçasını test eder?
- @thm:cvxs-separation teoremi kümenin kapalı olmasını ister. Açık yarı düzlem $y > 0$ ile $(0, 0)$ noktası için ve $\{ (x, y) : y > 0 \} \cup \{ (0, 0) \}$ kümesi ile $(1, 0)$ noktası için neyin ters gittiğini tartışın.
- Farkas lemmasının sertifikası birkaç çarpmayla kontrol edilebilir, oysa onu bulmak zor olabilir. Bunu bölümün açılışındaki diyet probleminin $(1, 1, 0)$ çarpanlarıyla ve bir cevabı kontrol etmenin onu bulmaktan kolay olduğu başka yerlerle karşılaştırın.
