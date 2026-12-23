---
title: Alıştırmalar
source: content/N2-multivariable-calculus/13-green/exercises.md
source_hash: "0ea7674b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:green-verify-rectangle {level=1}
$R = [0, 1] \times [0, 2]$ ve $\mathbf{F} = (x^2 y, \ x y^2)$ olsun. $\int_{\partial R} \mathbf{F} \cdot d\mathbf{r}$ integralini kenar kenar hesaplayın, $\iint_R \operatorname{curl} \mathbf{F} \, dA$ integralini hesaplayın ve ikisinin aynı çıktığını kontrol edin.
:::

::: exercise exr:green-compute {level=1}
Eğrisel integralleri hesaplamak için Green teoremini kullanın. Her eğri saat yönünün tersine dolaşılır.

1. $\int_C (x + y) \, dx + (2x - y) \, dy$, burada $C$, köşeleri $(0, 0)$, $(1, 0)$ ve $(0, 1)$ olan üçgenin sınırıdır.
2. $\int_C (3y - e^{\sin x}) \, dx + (7x + \sqrt{y^4 + 1}) \, dy$, burada $C$, $x^2 + y^2 = 4$ çemberidir.
3. $\int_C xy \, dx + (x^2 + y^2) \, dy$, burada $C$, $[0, 2]^2$ karesinin sınırıdır.
:::

::: exercise exr:green-curl-div {level=1}
$\operatorname{curl} \mathbf{F}$ ve $\operatorname{div} \mathbf{F}$ değerlerini hesaplayın.

1. $\mathbf{F} = (x - y, \ x + y)$.
2. $\mathbf{F} = (e^x \cos y, \ -e^x \sin y)$.
3. $f(x, y) = x^2 y - y^3/3$ için $\mathbf{F} = \nabla f$.
:::

::: exercise exr:green-orientation {level=1}
Her bölgenin pozitif yönlendirilmiş sınırını tarif edin: eğrileri ve her birinin yönünü.

1. $[-3, 3]^2$ karesinden, orijin merkezli yarıçapı 1 olan açık diskin çıkarılmasıyla elde edilen bölge.
2. Orijin merkezli yarıçapı 4 olan diskten, $(2, 0)$ ve $(-2, 0)$ merkezli yarıçapı 1 olan açık disklerin çıkarılmasıyla elde edilen bölge.
3. $\{ (x, y) : x^2 + y^2 \le 1, \ y \ge 0 \}$ yarım diski.
:::

::: exercise exr:green-cycloid-area {level=2}
1. @prop:area-line-integral ile verilen formülleri kullanarak $(3\cos t, 2\sin t)$ elipsinin içindeki alanı iki yolla bulun: $\int x \, dy$ ile ve $-\int y \, dx$ ile.
2. Sikloidin bir kemeri, $0 \le t \le 2\pi$ için $(t - \sin t, \ 1 - \cos t)$ eğrisidir. Bu kemerle $x$ ekseni arasında kalan bölgenin alanını bulun. Sınırın yönüne dikkat edin.
:::

::: exercise exr:green-astroid {level=2}
Astroid, $0 \le t \le 2\pi$ için $(\cos^3 t, \ \sin^3 t)$ eğrisidir. İçindeki alanın $3\pi/8$ olduğunu gösterin.
:::

::: exercise exr:green-shoelace-practice {level=2}
1. Köşeleri bu sırayla $(1, 0)$, $(5, 1)$, $(4, 4)$ ve $(0, 3)$ olan dörtgenin alanını ayakkabı bağı formülüyle hesaplayın.
2. Sonucu kontrol edin: dörtgeni bir köşegenle iki üçgene kesin ve alanlarını determinantlarla hesaplayın.
3. Köşeleri $(1, 0)$, $(4, 4)$, $(5, 1)$, $(0, 3)$ sırasıyla alırsanız formül ne verir? Bu çokgeni çizin.
:::

::: exercise exr:green-flux-practice {level=2}
$\mathbf{F} = (x^3, y^3)$ olsun ve $C$, saat yönünün tersine dolaşılan birim çember olsun.

1. $\int_C \mathbf{F} \cdot \mathbf{n} \, ds$ akısını, dışa doğru $\mathbf{n} = (\cos t, \sin t)$ normaliyle doğrudan hesaplayın.
2. Aynı akıyı @prop:green-flux-form ile yeniden hesaplayın.
:::

::: exercise exr:green-annulus-zero {level=2}
$\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ üzerinde $\mathbf{F} = \big( \ln(x^2 + y^2), \ 0 \big)$ olsun ve $A$, $1 \le \lVert \mathbf{x} \rVert \le 2$ dairesel halkası olsun.

1. $\operatorname{curl} \mathbf{F}$ ve $\iint_A \operatorname{curl} \mathbf{F} \, dA$ değerlerini hesaplayın.
2. $\mathbf{F}$ alanının, saat yönünün tersine dolaşılan yarıçapı 1 ve 2 olan iki çember üzerindeki eğrisel integrallerini hesaplayın ve @eq:green-annulus eşitliğini kontrol edin.
:::

::: exercise exr:green-shoelace-compute {level=2 compute=true}
@alg:shoelace için bir program yazın ya da örneklerdeki `Area` fonksiyonunu kullanın.

1. $(2\cos t, \sin t)$ elipsine içten çizilen ve köşeleri $m = 8, 16, 32, 64$ için $t_k = 2\pi k/m$ noktalarında olan çokgenin alanını ve $2\pi$'ye göre hatasını hesaplayın.
2. Bu alanın $m \sin(2\pi/m)$ olduğunu gösterin ve $m$ iki katına çıkınca hatanın neden yaklaşık dörtte birine indiğini açıklayın.
:::

::: exercise exr:green-angle-field {level=3}
$\mathbf{A}$, @eq:green-angle-field ile verilen açı alanı olsun.

1. $C$, saat yönünün tersine dolaşılan $[-1, 1]^2$ karesinin sınırı olmak üzere $\int_C \mathbf{A} \cdot d\mathbf{r}$ integralini doğrudan hesaplayın. Karenin simetrisini kullanın.
2. $\mathbf{A}$ alanının tanımlı olduğu her noktada $\operatorname{curl} \mathbf{A} = 0$ olduğu hâlde, kare için Green teoreminin neden 0 vermediğini açıklayın.
3. $C'$, $[1, 2] \times [-1, 1]$ karesinin sınırı olsun. $\int_{C'} \mathbf{A} \cdot d\mathbf{r}$ değerini hesap yapmadan bulun.
:::

::: exercise exr:green-curl-limit {level=3}
$\mathbf{F}$, $U$ açık kümesi üzerinde $C^1$ sınıfından olsun, $\mathbf{p} \in U$ olsun ve $R_h$, merkezi $\mathbf{p}$ olan, kenarı $h$ olan kare olsun. @eq:green-curl-limit eşitliğini ispatlayın: şunu gösterin:
$$ \Big| \frac{1}{h^2} \int_{\partial R_h} \mathbf{F} \cdot d\mathbf{r} - \operatorname{curl} \mathbf{F}(\mathbf{p}) \Big| \le \max_{\mathbf{q} \in R_h} \big| \operatorname{curl} \mathbf{F}(\mathbf{q}) - \operatorname{curl} \mathbf{F}(\mathbf{p}) \big| $$
ve sağ tarafın $h \to 0$ iken 0'a yakınsadığını gösterin.
:::

::: exercise exr:green-identities {level=3}
$D$, Green teoreminin geçerli olduğu bir bölge olsun ve $\partial D$ üzerinde dışa doğru birim normal $\mathbf{n}$ olsun. $u$ ve $v$, $D$'yi içeren bir açık küme üzerinde $C^2$ sınıfından olsun, $\Delta v = v_{xx} + v_{yy}$ olsun ve $\partial v / \partial n = \nabla v \cdot \mathbf{n}$ olsun.

1. Green'in birinci özdeşliğini ispatlamak için @prop:green-flux-form ile verilen eşitliği $u \nabla v$ alanına uygulayın:
$$ \iint_D \big( u \, \Delta v + \nabla u \cdot \nabla v \big) \, dA = \int_{\partial D} u \, \frac{\partial v}{\partial n} \, ds . $$
2. Buradan Green'in ikinci özdeşliğini çıkarın: $\iint_D (u \, \Delta v - v \, \Delta u) \, dA = \int_{\partial D} \big( u \, \partial v / \partial n - v \, \partial u / \partial n \big) \, ds$.
3. $D$ üzerinde $\Delta u = 0$ ve $\partial D$ üzerinde $u = 0$ olsun. $D$ üzerinde $u = 0$ olduğunu gösterin.
:::

::: exercise exr:green-zero-curl {level=3}
$\mathbf{F} = (P, Q)$, $\mathbb{R}^2$ üzerinde $C^1$ sınıfından olsun ve $\operatorname{curl} \mathbf{F} = 0$ olsun. $f(x, y)$ fonksiyonunu, $\mathbf{F}$ alanının $(0, 0)$ noktasından $(x, 0)$ noktasına, oradan $(x, y)$ noktasına, eksenlere paralel iki doğru parçası boyunca eğrisel integrali olarak tanımlayın.

1. Dikdörtgenler için Green teoremini kullanarak $f(x, y)$ değerinin, $(0, 0)$ noktasından $(0, y)$ noktasına, oradan $(x, y)$ noktasına giden yol boyunca alınan eğrisel integral de olduğunu gösterin.
2. $\nabla f = \mathbf{F}$ olduğunu gösterin.
3. $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ üzerindeki açı alanı için bu akıl yürütme nerede bozulur?
:::

::: exercise exr:green-planimeter {level=3 compute=true}
@sec:green-area kısmındaki gibi doğrusal bir planimetrenin benzetimini yapın ya da örneklerdeki `Planimeter` fonksiyonunu kullanın.

1. İzleyiciyi, kolun uzunluğu $L = 3$ iken $[1, 2] \times [-1, 0]$ karesinin çevresinde bir kez dolaştırın. $L$ ile yuvarlanmanın çarpımının 1'e yakın olduğunu kontrol edin.
2. Aynı kareyi $[1, 2] \times [1, 2]$ konumuna taşıyın ve tekrarlayın. Sonuç karenin konumuna bağlı mı?
3. İzleyiciyi kare çevresinde iki kez, sonra bir kez saat yönünde dolaştırın. Alet ne gösterir ve neden?
:::

::: exercise exr:green-rectangle-lean {level=3 lean=true}
Mathlib, Green teoreminin akı biçimini bir dikdörtgen üzerinde `MeasureTheory.integral2_divergence_prod_of_hasFDerivAt` ile ispatlar [@mathlib2026]. Bu ifadede düzlem `ℝ × ℝ` ve vektör alanı, `f g : ℝ × ℝ → E` fonksiyon çiftidir. Çift katlı integral, `∫ x in a₁..b₁, ∫ y in a₂..b₂, _` ardışık integralidir ve sınır terimi dört kenar üzerindeki dört integralin toplamıdır. Bunu $f = Q$ ve $g = -P$ için uygulayarak, $\mathbb{R}^2$'nin her noktasında türevlenebilir ve türevleri sürekli olan $P$ ve $Q$ gerçek fonksiyonları için @thm:green-rectangle ile verilen ifadeyi Lean'de yazın ve ispatlayın.
:::

::: lean exr:green-rectangle-lean
:::

::: exercise exr:green-pick {level=4 source=pick1899}
Kafes çokgeni, köşelerinin koordinatları tam sayı olan çokgendir. $P$, sınırı basit kapalı bir eğri olan, içinde $I$ ve sınırında $B$ kafes noktası bulunan bir kafes çokgeni olsun. Pick teoremini ispatlayın:
$$ \operatorname{area}(P) = I + \frac{B}{2} - 1 . $$
Önce köşeleri dışında hiçbir kafes noktası içermeyen bir kafes üçgeni için ispatlayın ve böyle bir üçgenin alanının $1/2$ olduğunu gösterin. Sonra genel bir kafes çokgenini böyle üçgenlere kesin ve sayın. Pick, teoremi 1899'da yayımladı [@pick1899].
:::
