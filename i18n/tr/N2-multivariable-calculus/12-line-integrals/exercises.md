---
title: Alıştırmalar
source: content/N2-multivariable-calculus/12-line-integrals/exercises.md
source_hash: "8242070a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:li-scalar-practice {level=1}
Yay uzunluğuna göre eğrisel integralleri hesaplayın.

1. $\int_{\boldsymbol{\gamma}} (x + y) \, ds$, burada $\boldsymbol{\gamma}$, $(1, 0)$ noktasından $(0, 1)$ noktasına giden doğru parçasıdır.
2. $\int_{\boldsymbol{\gamma}} z \, ds$, burada $0 \le t \le 2\pi$ için $\boldsymbol{\gamma}(t) = (\cos t, \sin t, t)$. Bu, yoğunluğu $z$ olan ve helis boyunca uzanan bir telin kütlesidir.
3. $\int_{\boldsymbol{\gamma}} x \, ds$, burada $\boldsymbol{\gamma}$, $y = x^2$ grafiğinin $(0, 0)$ noktasından $(1, 1)$ noktasına kadar olan parçasıdır.
:::

::: exercise exr:li-vector-practice {level=1}
$\int_{\boldsymbol{\gamma}} x^2 \, dx + xy \, dy$ integralini $(0, 0)$ noktasından $(1, 1)$ noktasına, aşağıdaki üç eğri boyunca hesaplayın. $(x^2, xy)$ alanı korunumlu mudur?

1. $(t, t)$ doğru parçası, $0 \le t \le 1$.
2. $(t, t^2)$ parabolü, $0 \le t \le 1$.
3. $x$ ekseni boyunca $(1, 0)$ noktasına, oradan da yukarı doğru $(1, 1)$ noktasına giden yol.
:::

::: exercise exr:li-work-helix {level=1}
$\mathbf{F}(x, y, z) = (-y, x, z)$ kuvvetinin $0 \le t \le 2\pi$ için $(\cos t, \sin t, t)$ helisi boyunca yaptığı işi hesaplayın. Sonra aynı helis boyunca, $t = 2\pi$ değerinden $t = 0$ değerine geri giderek yapılan işi hesaplayın.
:::

::: exercise exr:li-closed-practice {level=1}
$\mathbb{R}^2$ üzerinde hangi alanların kapalı olduğuna karar verin. Kapalı olan her alan için bir potansiyel bulun.

1. $(2x + y, \, x + 2y)$.
2. $(y^2, \, 2xy + 1)$.
3. $(xy, \, xy)$.
4. $(e^x \cos y, \, -e^x \sin y)$.
:::

::: exercise exr:li-potential-space {level=2}
$\mathbf{F}(x, y, z) = (2xz + y, \, x, \, x^2 + 1)$ olsun.

1. $\mathbf{F}$ alanının $\mathbb{R}^3$ üzerinde kapalı olduğunu gösterin ve her seferinde bir koordinata göre integral alarak bir potansiyel bulun.
2. Potansiyeli @eq:li-poincare ve $\mathbf{c} = \mathbf{0}$ ile yeniden bulun.
3. $\mathbf{F}$ alanının $0 \le t \le 1$ için $(t, 2t^2, 3t^3)$ eğrisi boyunca yaptığı işi hesaplayın.
:::

::: exercise exr:li-central-work {level=2}
$\mathbb{R}^3 \setminus \{\mathbf{0}\}$ üzerinde $\mathbf{F}(\mathbf{x}) = \mathbf{x} / \lVert \mathbf{x} \rVert^3$ olsun. Uygun birimlerde bu, aynı işaretli iki elektrik yükü arasındaki itme kuvvetidir.

1. @prop:li-central ile bir potansiyel bulun.
2. $\mathbf{F}$ alanının, orijinden geçmeyen ve $(1, 0, 0)$ noktasından $(0, 3, 4)$ noktasına giden bir eğri boyunca yaptığı işi hesaplayın.
3. Bir yük, orijine uzaklığı 1 olan bir noktadan orijine uzaklığı $R$ olan bir noktaya hareket ediyor. İşi ve $R \to \infty$ iken limitini bulun.
:::

::: exercise exr:li-ellipse-circulation {level=2}
$a, b > 0$ olmak üzere $\boldsymbol{\gamma}(t) = (a\cos t, b\sin t)$, $0 \le t \le 2\pi$, elips etrafında bir kez dolaşılan eğri olsun.

1. $\oint_{\boldsymbol{\gamma}} x \, dy$ ve $\oint_{\boldsymbol{\gamma}} -y \, dx$ integrallerini hesaplayın.
2. $\frac12 \oint_{\boldsymbol{\gamma}} x \, dy - y \, dx$ integralini hesaplayın ve elipsin alanıyla karşılaştırın.
3. $\oint_{\boldsymbol{\gamma}} x \, dx$ nedir? Cevabı @thm:gradient-theorem ile açıklayın.
:::

::: exercise exr:li-estimate {level=2}
1. $\mathbf{F}(x, y) = (\sin(xy), \, \cos(x + y))$ olsun ve $C$ birim çember olsun. @prop:li-rules ile $\big| \oint_C \mathbf{F} \cdot d\mathbf{r} \big| \le 2\sqrt2\,\pi$ olduğunu gösterin.
2. @prop:li-rules içindeki $ML$ sınırının eşitlik olduğu bir alan ve bir eğri verin.
3. $\boldsymbol{\gamma}_n$, bir $\mathbf{p}$ noktası etrafındaki $1/n$ yarıçaplı çember olsun ve $\mathbf{F}$, $\mathbf{p}$ yakınında sürekli olsun. $n \to \infty$ iken $\oint_{\boldsymbol{\gamma}_n} \mathbf{F} \cdot d\mathbf{r} \to 0$ olduğunu gösterin. Bu, açı alanı ve $\mathbf{p} = \mathbf{0}$ için neden geçerli değildir?
:::

::: exercise exr:li-wire-helix {level=2}
$\mathbf{B}$, @rem:li-wire içindeki alan olsun.

1. $\mathbf{B}$ alanının $0 \le t \le 4\pi$ için $(\cos t, \sin t, t)$ helisi boyunca eğrisel integralini hesaplayın.
2. $V$, $\mathbb{R}^3$ içinden $\{(x, 0, z) : x \le 0\}$ yarı düzlemi çıkarılarak elde edilen küme olsun. @prop:li-angle-potential içindeki $\theta(x, y)$ açısının potansiyel olduğunu kullanarak $\mathbf{B}$ alanının $V$ üzerinde korunumlu olduğunu gösterin.
3. 1\. maddedeki helis $(1, 0, 0)$ noktasında başlar ve $(1, 0, 4\pi)$ noktasında biter. $\theta$ her iki noktada da 0 değerini alır. Bu, @thm:gradient-theorem ile neden çelişmez?
:::

::: exercise exr:li-compute {level=2 compute=true}
@eq:li-polyline toplamını hesaplayan `examples/N2/lineint` içindeki `Polyline` fonksiyonunu ve onu $\mathbf{A}_{\mathbf{p}}$ açı alanına uygulayıp $2\pi$'ye bölen `Winding` fonksiyonunu kullanın.

1. $(-y, x)$ dönme alanı ve birim çemberin eşit aralıklı $m$ noktasından geçen kapalı çokgen için, $m = 10, 100, 1000$ değerlerinde tahmini hesaplayın. Toplamın tam değerinin $m \sin(2\pi/m)$ olduğunu ve hatanın $-(2\pi)^3 / (6m^2)$ değerine yakın olduğunu gösterin.
2. @fig:li-winding-number içindeki limaçon üzerinde 2000 nokta alın ve $\mathbf{p}_1 = (0.25, 0)$, $\mathbf{p}_2 = (1, 0)$ ve $\mathbf{p}_3 = (-0.6, 0)$ noktaları etrafındaki dolanım sayılarını hesaplayın.
3. Limaçon orijinden geçer. Bir kirişin orta noktası tam olarak $\mathbf{p}$ noktasıysa program ne döndürür? @pit:li-winding-on-curve bu konuda ne söyler?
:::

::: exercise exr:li-flow-no-cycle {level=3}
$U \subseteq \mathbb{R}^n$ açık olsun, $f \colon U \to \mathbb{R}$ $C^1$ sınıfından olsun ve $\boldsymbol{\gamma} \colon I \to U$, $\nabla f$ alanının bir $I$ açık aralığı üzerindeki bir akış çizgisi olsun.

1. $\frac{d}{dt} f(\boldsymbol{\gamma}(t)) = \lVert \nabla f(\boldsymbol{\gamma}(t)) \rVert^2$ olduğunu gösterin. Yani $f$, gradyanının her akış çizgisi boyunca artar.
2. $I$'nin iki $a < b$ noktası için $\boldsymbol{\gamma}(a) = \boldsymbol{\gamma}(b)$ olsun. $\boldsymbol{\gamma}$ eğrisinin $[a, b]$ üzerinde sabit olduğunu gösterin.
3. Dönme alanının kapalı akış çizgileri vardır: orijin etrafındaki çemberler. 2. madde bu alan hakkında ne söyler?
:::

::: exercise exr:li-winding-constant {level=3}
$\boldsymbol{\gamma}$, $\mathbb{R}^2$ içinde izi $K$ ve uzunluğu $L$ olan kapalı bir parçalı pürüzsüz eğri olsun.

1. Sıfırdan farklı $\mathbf{u}, \mathbf{v} \in \mathbb{R}^2$ için $\lVert \mathbf{u} / \lVert \mathbf{u} \rVert^2 - \mathbf{v} / \lVert \mathbf{v} \rVert^2 \rVert = \lVert \mathbf{u} - \mathbf{v} \rVert / (\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert)$ olduğunu gösterin ve $\lVert \mathbf{A}(\mathbf{u}) - \mathbf{A}(\mathbf{v}) \rVert$ için aynı sınırı çıkarın.
2. $\mathbf{p}_0 \notin K$ olsun ve $d > 0$, $\mathbf{p}_0$ noktasının $K$'ye uzaklığı olsun. $\lVert \mathbf{p} - \mathbf{p}_0 \rVert < d/2$ için $|w(\boldsymbol{\gamma}, \mathbf{p}) - w(\boldsymbol{\gamma}, \mathbf{p}_0)| \le L \lVert \mathbf{p} - \mathbf{p}_0 \rVert / (\pi d^2)$ olduğunu gösterin.
3. $K$ ile kesişmeyen yol bağlantılı bir kümenin bütün $\mathbf{p}$ noktaları için $w(\boldsymbol{\gamma}, \mathbf{p})$ değerinin aynı olduğunu çıkarın.
4. $K$, $B(\mathbf{0}, \rho)$ diskinin içinde olsun. $K$'nin dışında kalan bir yolla diskin dışındaki bir noktaya bağlanabilen her $\mathbf{p}$ noktası için $w(\boldsymbol{\gamma}, \mathbf{p}) = 0$ olduğunu gösterin.
:::

::: exercise exr:li-dog-leash {level=3}
Bir adam, $\boldsymbol{\delta} \colon [a, b] \to \mathbb{R}^2$ kapalı eğrisi boyunca bir ağacın etrafında yürüyor ve köpeği $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^2$ kapalı eğrisi boyunca yürüyor. Ağaç orijindedir ve tasma, adamın ağaca olan uzaklığından kısadır:
$$ \lVert \boldsymbol{\gamma}(t) - \boldsymbol{\delta}(t) \rVert < \lVert \boldsymbol{\delta}(t) \rVert \quad \text{şu değerlerin her biri için: } t . $$
İki eğri de aynı bölüntüyle parçalı pürüzsüzdür. $w(\boldsymbol{\gamma}, \mathbf{0}) = w(\boldsymbol{\delta}, \mathbf{0})$ olduğunu ispatlayın: köpek ağacın etrafında adamla aynı sayıda dolanır.
:::

::: exercise exr:li-punctured-plane {level=3}
$\mathbf{F}$, $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde kapalı bir alan olsun ve $c = \frac{1}{2\pi} \oint_C \mathbf{F} \cdot d\mathbf{r}$ olsun; burada $C$ saat yönünün tersine dolaşılan birim çemberdir. $\mathbf{F} - c\mathbf{A}$ alanının $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde korunumlu olduğunu ispatlayın. Yani bir gradyan farkıyla, bir noktası çıkarılmış düzlemdeki her kapalı alan, açı alanının bir katıdır.
:::

::: exercise exr:li-gradient-lean {level=3 lean=true}
Mathlib'de `fderiv ℝ f x`, $f$ fonksiyonunun $x$ noktasındaki tam türevidir ve doğrusal bir dönüşümdür, `deriv γ t` bir eğrinin hız vektörüdür ve `integral_eq_sub_of_hasDerivAt` ikinci temel teoremdir. @thm:gradient-theorem teoremini Lean'de düzlemde $C^1$ sınıfından bir eğri için ispatlayın:
```lean
theorem gradient_theorem (f : ℝ × ℝ → ℝ) (γ : ℝ → ℝ × ℝ) (hf : ContDiff ℝ 1 f)
    (hγ : ContDiff ℝ 1 γ) (a b : ℝ) :
    ∫ t in a..b, fderiv ℝ f (γ t) (deriv γ t) = f (γ b) - f (γ a)
```
`fderiv ℝ f (γ t) (deriv γ t)` integrandı $\nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$ ifadesidir.
:::

::: lean exr:li-gradient-lean
:::

::: exercise exr:li-fta {level=4 source=gauss1799}
Bu alıştırma cebirin temel teoremini dolanım sayılarıyla ispatlar. Gauss, bu teoremin uzun süre kabul gören ilk ispatını 1799 tarihli doktora tezinde verdi [@gauss1799]. Düzlemde, polinomun gerçek kısmının ve sanal kısmının 0 olduğu iki eğriyi izledi ve bunların kesişmesi gerektiğini gösterdi. Aşağıdaki ispat aynı fikri, yani bir noktanın etrafında dolanan bir eğri fikrini, bu bölümün diliyle kullanır.

$\mathbb{C}$ kümesini $\mathbb{R}^2$ ile özdeşleştirin. $p(z) = z^n + a_{n-1} z^{n-1} + \dots + a_1 z + a_0$ karmaşık katsayılı bir polinom ve $n \ge 1$ olsun ve her $z$ için $p(z) \ne 0$ olduğunu varsayın. $\rho \ge 0$ için $\boldsymbol{\gamma}_\rho(t) = p(\rho e^{it})$, $0 \le t \le 2\pi$, $\mathbf{0}$ noktasından geçmeyen $C^1$ sınıfından kapalı bir eğri olsun.

1. $w(\boldsymbol{\gamma}_0, \mathbf{0}) = 0$ olduğunu gösterin.
2. $\rho \mapsto w(\boldsymbol{\gamma}_\rho, \mathbf{0})$ dönüşümünün $[0, \infty)$ üzerinde sürekli olduğunu ve dolayısıyla sabit olduğunu gösterin.
3. $\rho > 1 + |a_0| + \dots + |a_{n-1}|$ ve $\boldsymbol{\delta}(t) = \rho^n e^{int}$ olsun. $|p(\rho e^{it}) - \rho^n e^{int}| < \rho^n$ olduğunu gösterin ve @exr:li-dog-leash ile $w(\boldsymbol{\gamma}_\rho, \mathbf{0}) = n$ olduğunu gösterin.
4. $p$ polinomunun bir kökü olduğu sonucuna varın.
:::

## Konuşalım

- @ex:li-two-paths içinde uçları aynı olan iki yol farklı eğrisel integraller verir, ama bir gradyan alanında bütün yollar aynı değeri verir. Her iki tür için birer fiziksel örnek üzerinde konuşun; örneğin bir tepeye tırmanmak ve bir kutuyu pürüzlü bir zeminde itmek.
- Bir alan bir küme üzerinde kapalı olup yine de orada korunumlu olmayabilir. Bir arkadaşınızla kümenin hangi özelliğinin bundan sorumlu olduğunu ve bir halkanın ve bir noktası çıkarılmış bir düzlemin bu özelliğe neden sahip olduğunu, bir yıldızın ise neden sahip olmadığını tartışın.
- Dolanım sayısı bir integraldir ama her zaman bir tam sayıdır. Toplam ya da limit olarak tanımlanan ama yalnızca tam sayı değerler alabilen gündelik bir nicelik bulun ve karşılaştırın.
- Gradyan teoremini, @fig:li-gradient-contours içindeki gibi, eş yükselti eğrileri olan bir haritada yürüyen bir yürüyüşçünün resmiyle, analizin temel teoremini bilen birine öğretin.
- Küçük bir proje: bir tablette ya da fareyle elle kapalı bir eğri çizin, noktaları kaydedin ve `Winding` ile birkaç nokta etrafındaki dolanım sayısını hesaplayın. Noktaları, @fig:li-winding-number içindeki gibi, dolanım sayılarıyla işaretleyin.
