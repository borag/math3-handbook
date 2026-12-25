---
title: Alıştırmalar
source: content/G4-manifolds/12-lie-groups/exercises.md
source_hash: "72604282"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lgp-so4-dimension {level=1}
$\mathfrak{so}(4)$ için, yani çarpık simetrik $4 \times 4$ matrisler için bir taban yazın ve $\dim SO(4) = 6$ olduğunu sonuç olarak çıkarın. $U(2)$ ve $SL(2, \mathbb{C})$ gruplarının gerçek Lie grupları olarak boyutlarını bulun. Bu üç grubun hangileri kompakttır?
:::

::: exercise exr:lgp-so3-commutator {level=1}
$\mathbf{a} = (1, 2, 0)$ ve $\mathbf{b} = (0, 1, -1)$ olsun. $\hat{\mathbf{a}}\hat{\mathbf{b}} - \hat{\mathbf{b}}\hat{\mathbf{a}}$ ifadesini matris çarpımı olarak hesaplayın ve bunun $\widehat{\mathbf{a} \times \mathbf{b}}$ olduğunu kontrol edin.
:::

::: exercise exr:lgp-rotation-exp {level=1}
$J_2 = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ için $e^{tJ_2}$ ifadesini $J_2^2 = -I$ eşitliğini kullanarak seriden hesaplayın. $t \mapsto e^{tJ_2}$ dönüşümünün, çekirdeği $2\pi\mathbb{Z}$ olan, $SO(2)$'nin tek parametreli bir alt grubu olduğunu gösterin.
:::

::: exercise exr:lgp-gl-bracket {level=2}
$\mathrm{GL}_2(\mathbb{R})$ üzerinde dört elemanı koordinat olarak kullanın. $A = E_{12}$ ve $B = E_{21}$ için $A^L(g) = gA$ ve $B^L(g) = gB$ alanlarını koordinatlarla yazın, $[A^L, B^L]$ ifadesini @prop:vff-bracket-coordinates ile hesaplayın ve bunun $(AB - BA)^L$ olduğunu kontrol edin. Sonra aynısını sağ değişmez $A^R(g) = Ag$ ve $B^R(g) = Bg$ alanları için yapın ve işareti bulun.
:::

::: exercise exr:lgp-log-rotation {level=2}
$R \in SO(3)$, $\operatorname{tr} R \ne -1$ ve $R \ne I$ olsun.

1. $0 < \theta < \pi$ olmak üzere $R = R(\mathbf{n}, \theta)$ olduğunu gösterin; burada $\cos\theta = \frac{1}{2}(\operatorname{tr} R - 1)$ ve $\hat{\mathbf{n}} = (R - R^{\mathsf{T}})/(2\sin\theta)$ olur. @eq:lgp-rodrigues eşitliğini kullanın.
2. Eksenleri $e_1 \mapsto e_2 \mapsto e_3 \mapsto e_1$ biçiminde döngüsel olarak permüte eden matris için $\theta$ ve $\mathbf{n}$ değerlerini bulun.
:::

::: exercise exr:lgp-det-diagonal {level=2}
@eq:lgp-det-exp eşitliğini, $\mathbb{C}$ üzerinde köşegen $D$ ile $A = P D P^{-1}$ biçiminde köşegenleştirilebilir bir $A$ için, @thm:lgp-homomorphism kullanmadan ispatlayın. Sonra köşegenleştirilebilir matrislerin $M(n, \mathbb{C})$ içinde yoğun olduğunu ve iki tarafın da sürekli olduğunu kullanarak bunu bütün $A$ matrislerine genişletin.
:::

::: exercise exr:lgp-unitary-sphere {level=2}
$U(n)$ grubu, $\mathbb{C}^n$ içindeki $S^{2n - 1}$ birim küresi üzerinde $A \cdot z = Az$ ile etki eder.

1. Etkinin geçişli olduğunu ve $e_n$'nin sabitleyeninin $U(n - 1)$'in bir kopyası olduğunu gösterin.
2. $\dim U(n) - \dim U(n - 1) = 2n - 1$ eşitliğini kontrol edin.
3. $n = 2$ için $SU(2)$'nin $S^3$ üzerinde zaten aşikâr sabitleyenlerle geçişli etki ettiğini gösterin ve @eq:lgp-su2 ile karşılaştırın.
:::

::: exercise exr:lgp-section {level=3}
$s \colon V_I \to S^3$, @eq:lgp-section ile verilen dönüşüm olsun.

1. $A = R(e_1, \pi/2)$ dönmesi için $s(A)$ değerini hesaplayın ve @thm:lgp-su2-so3 teoreminin 2. maddesiyle karşılaştırın.
2. $s$ dönüşümünün $SO(3)$'ün açık kümesi $V_I$ üzerinde pürüzsüz olduğunu gösterin.
3. $\rho \circ S = \mathrm{id}$ olacak şekilde sürekli bir $S \colon SO(3) \to S^3$ dönüşümünün bulunmadığını gösterin. $\gamma$ döngüsünü ve @lem:lgp-lifting lemmasını kullanın.
:::

::: exercise exr:lgp-right-invariant {level=3}
@eq:lgp-affine ile verilen afin grupta, $(1, 0)$ noktasında $v_1 = \partial/\partial a$ ve $v_2 = \partial/\partial b$ için $v^R(g) = d(R_g)_e v$ sağ değişmez alanlarını bulun; burada $R_g(h) = hg$. Parantezlerini hesaplayın ve @sec:lgp-lie-algebra kısmındaki $[E_1, E_2] = E_2$ ile karşılaştırın. Sonra herhangi bir Lie grubu için $\iota(g) = g^{-1}$ ters alma dönüşümünün $v^L$ alanını $-v^R$ alanına taşıdığını gösterin ve $[v^R, w^R] = -[v, w]^R$ olduğunu sonuç olarak çıkarın.
:::

::: exercise exr:lgp-gl2-not-onto {level=3}
1. $-I$ matrisinin $\mathrm{GL}_2(\mathbb{R})$ içinde bir üstel olduğunu, ama gerçek özdeğeri olan hiçbir gerçek $2 \times 2$ matrisin üsteli olmadığını gösterin.
2. $g = \begin{pmatrix} -1 & 1 \\ 0 & -1 \end{pmatrix}$ olsun. $e^X = g$ ise $X$'in $g$ ile değişmeli olduğunu ve bu yüzden $X = aI + bE$ olduğunu gösterin; burada $E$, @eq:lgp-sl2-brackets içindeki matristir.
3. $\det g = 1$ olmasına rağmen $g$'nin hiçbir gerçek matrisin üsteli olmadığını sonuç olarak çıkarın.
:::

::: exercise exr:lgp-so4 {level=3}
$\mathbb{R}^4$ uzayını $\mathbb{H}$ ile özdeşleştirin ve $p$ ile $q$ birim kuaterniyonları için $F_{(p, q)}(x) = p x \bar{q}$ olsun.

1. $(p, q) \mapsto F_{(p, q)}$ dönüşümünün $S^3 \times S^3 \to SO(4)$ Lie grubu homomorfizması olduğunu gösterin.
2. Çekirdeğini bulun.
3. $(1, 1)$ noktasındaki türevinin bir $\mathfrak{su}(2) \oplus \mathfrak{su}(2) \to \mathfrak{so}(4)$ izomorfizması olduğunu gösterin. $\dim SO(4) = 6$ eşitliğini kullanın.
:::

::: exercise exr:lgp-closed-real {level=3}
$H$, $(\mathbb{R}, +)$ grubunun kapalı bir alt grubu olsun.

1. @eq:lgp-closed-algebra eşitliğinin düşündürdüğü gibi, $\{ x : tx \in H \text{, şu değerlerin her biri için: } t \}$ kümesinin $\{0\}$ ya da $\mathbb{R}$ olduğunu gösterin.
2. İlk durumda, @thm:lgp-closed-subgroup ispatının 2. adımındaki gibi, bir $\varepsilon > 0$ için $H \cap (-\varepsilon, \varepsilon) = \{0\}$ olduğunu gösterin ve bir $c \ge 0$ için $H = c\mathbb{Z}$ olduğunu sonuç olarak çıkarın.
3. $S^1$ grubunun kapalı alt gruplarının $S^1$ ve sonlu devirli gruplar olduğunu çıkarın.
:::

::: exercise exr:lgp-lie1888 {level=4 source=lie1888}
Lie, dönüşüm gruplarını infinitezimal üreteçleri aracılığıyla inceledi [@lie1888]. $SL(2, \mathbb{R})$ grubu, tanımlı olduğu yerde, doğru üzerinde $x \mapsto \frac{ax + b}{cx + d}$ ile etki etsin.

1. $e^{tE}$, $e^{tH}$ ve $e^{tF}$ tek parametreli alt gruplarının üreteçlerinin $\partial/\partial x$, $2x \, \partial/\partial x$ ve $-x^2 \, \partial/\partial x$ olduğunu gösterin.
2. Parantezlerini hesaplayın ve @eq:lgp-sl2-brackets ile karşılaştırın. İşareti @sec:lgp-actions kısmıyla açıklayın.
3. Lie, doğru üzerindeki alanların sonlu boyutlu bir Lie cebirinin yerel olarak en çok $3$ boyutlu olduğunu ispatladı. $\partial/\partial x$, $x\,\partial/\partial x$, $x^2\,\partial/\partial x$ ve $x^3\,\partial/\partial x$ alanlarının, parantez altında kapalı olmayan bir uzay gerdiğini gösterin.
:::

::: exercise exr:lgp-vonneumann1929 {level=4 source=vonneumann1929}
Von Neumann, matrislerin her kapalı grubunun bir Lie grubu olduğunu gösterdi [@vonneumann1929]. Yönteminin bir adımı, matrislerin sürekli tek parametreli gruplarının üstel olduğudur.

1. $\gamma \colon \mathbb{R} \to \mathrm{GL}_n(\mathbb{R})$ sürekli bir homomorfizma olsun. Küçük $t$ için $\gamma(t)$ matrisinin $\log$ fonksiyonunun tanım kümesinde olduğunu gösterin.
2. Küçük $t$ için $\log\gamma(t/2) = \frac{1}{2}\log\gamma(t)$ olduğunu, sonra $[0, 1]$ aralığındaki dyadik rasyonel $r$ sayıları için $\log\gamma(rt) = r \log\gamma(t)$ olduğunu gösterin.
3. Bir $A$ için $\gamma(t) = e^{tA}$ olduğunu ve bu yüzden $\gamma$ dönüşümünün pürüzsüz olduğunu sonuç olarak çıkarın.
:::

::: exercise exr:lgp-hamilton1844 {level=4 source=hamilton1844}
Hamilton kuaterniyonları 1843'te buldu [@hamilton1844].

1. $q \bar{q} = |q|^2$ olduğunu ve $q \ne 0$ için $q^{-1} = \bar{q}/|q|^2$ olduğunu gösterin; böylece $\mathbb{H}$ bir bölme cebiridir.
2. $|pq| = |p| \, |q|$ eşitliğinden, her biri dört karenin toplamı olan iki sayının çarpımı için Euler özdeşliğini çıkarın.
3. $q^2 = -1$ olan bir $q$ kuaterniyonunun saf birim kuaterniyon olduğunu gösterin; böylece $-1$'in karekökleri bir $S^2$ küresi oluşturur.
:::

::: exercise exr:lgp-rodrigues1840 {level=4 source=rodrigues1840}
Rodrigues, dönmelerin bileşkesini yarım açılar cinsinden buldu [@rodrigues1840]. $|\theta| < \pi$ olan $R(\mathbf{n}, \theta)$ için $\mathbf{r} = \tan\frac{\theta}{2} \, \mathbf{n}$ olsun.

1. $q = \cos\frac{\theta}{2}(1 + \mathbf{r})$ ifadesinin $\rho(q) = R(\mathbf{n}, \theta)$ olan bir birim kuaterniyon olduğunu gösterin.
2. $\mathbf{r}_1$ ve $\mathbf{r}_2$ vektörlerine sahip iki dönme için, @eq:lgp-pure-product ile, $\mathbf{r}_1 \cdot \mathbf{r}_2 \ne 1$ olduğunda $R_2 R_1$ bileşkesinin vektörünün şu olduğunu gösterin:
$$ \mathbf{r} = \frac{\mathbf{r}_1 + \mathbf{r}_2 + \mathbf{r}_2 \times \mathbf{r}_1}{1 - \mathbf{r}_1 \cdot \mathbf{r}_2} , $$
3. Önce $e_1$ etrafında, sonra $e_2$ etrafında $\pi/2$ kadar dönmeleri birleştirin.
:::

::: exercise exr:lgp-compute {level=2 compute=true}
`examples/G4/liegroup` paketinin `Exp`, `Rodrigues`, `RotationOf` ve `Det` fonksiyonlarını kullanın.

1. $\mathbf{w} = (1, 2, 2)$ için $\hat{\mathbf{w}}$'nin `Exp` değerini hesaplayın ve `Rodrigues` ile karşılaştırın. Sonra aynısını $t = 10, 100, 1000$ için $t\mathbf{w}$ ile yapın ve hatanın nasıl büyüdüğünü bildirin.
2. Gerçek $4 \times 4$ matris olarak yazılmış $\begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix} \in \mathfrak{su}(2)$ matrisi için, $t$ katının `Exp` değerini hesaplayın; değerin $-I$ olduğu en küçük $t > 0$ sayısını ve $I$ olduğu en küçük sayıyı bulun.
3. Elemanları $[-2, 2]$ aralığında rastgele bir $5 \times 5$ matris için $\det e^A = e^{\operatorname{tr} A}$ eşitliğini kontrol edin ve `RotationOf` fonksiyonunun $q$ ve $-q$ için aynı matrisi verdiğini kontrol edin.
:::

::: exercise exr:lgp-lean {level=2 lean=true}
Mathlib'de `Circle` birim çemberi bir Lie grubudur; yani `LieGroup (𝓡 1) ω Circle` örneğidir ve buradaki `ω` işlemlerin analitik olmasını ister. Aşağıdaki üç ifadeyi ispatlayın: örneğin kendisini, ters almanın analitik olduğunu ve her sol ötelemenin analitik olduğunu. `contMDiff_inv` ve `ContMDiff.mul` kullanın.

```lean
import Mathlib.Geometry.Manifold.Instances.Sphere
open scoped Manifold ContDiff

example : LieGroup (𝓡 1) ω Circle := by
  sorry

example : ContMDiff (𝓡 1) (𝓡 1) ω (fun z : Circle => z⁻¹) := by
  sorry

example (w : Circle) : ContMDiff (𝓡 1) (𝓡 1) ω (fun z : Circle => w * z) := by
  sorry
```
:::

::: lean exr:lgp-lean
:::
