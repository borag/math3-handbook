---
title: Alıştırmalar
source: content/N2-multivariable-calculus/15-stokes-gauss/exercises.md
source_hash: "1ceeffa1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sg-compute {level=1}
Her vektör alanının rotasyonelini ve diverjansını hesaplayın.

1. $\mathbf{F} = (xy, \ yz, \ zx)$.
2. $\mathbf{F} = (e^x \sin y, \ e^x \cos y, \ z)$.
3. $\mathbf{F} = \boldsymbol{\omega} \times \mathbf{x}$, burada $\boldsymbol{\omega} = (\omega_1, \omega_2, \omega_3)$ sabit bir vektördür.
4. $\mathbf{F} = f(\rho) \, \mathbf{x}$, burada $\rho = \lVert \mathbf{x} \rVert$ ve $f$, $(0, \infty)$ üzerinde $C^1$ sınıfındandır. Hangi $f$ için diverjans 0 olur?
:::

::: exercise exr:sg-gauss-flux {level=1}
Dış normalle cisimden dışarı çıkan akıyı Gauss teoremini kullanarak hesaplayın.

1. Birim yuvardan dışarı çıkan $\mathbf{F} = (x^3, \ y^3, \ z^3)$ akısı.
2. $[0, 1] \times [0, 2] \times [0, 3]$ kutusundan dışarı çıkan $\mathbf{F} = (x + y, \ y + z, \ z + x)$ akısı.
3. Herhangi bir temel cisimden dışarı çıkan $\mathbf{F} = (e^y, \ z \sin x, \ x^2)$ akısı.
4. $x^2 + y^2 \le 1$, $0 \le z \le 2$ dolu silindirinden dışarı çıkan $\mathbf{F} = (x, y, z)$ akısı.
:::

::: exercise exr:sg-stokes-plane {level=1}
$T$, köşeleri $\mathbf{e}_1$, $\mathbf{e}_2$ ve $\mathbf{e}_3$ olan üçgen olsun. Kenarı $\mathbf{e}_1$'den $\mathbf{e}_2$'ye, oradan $\mathbf{e}_3$'e ve tekrar $\mathbf{e}_1$'e doğru ilerlesin. $\mathbf{F} = (z, x, y)$ olsun.

1. $T$'nin, bu yönü indüklenmiş yönlendirme yapan birim normalini bulun.
2. $\mathbf{F}$'nin kenar boyunca dolaşımını hesaplamak için Stokes teoremini kullanın.
3. $\mathbf{e}_1$'den $\mathbf{e}_2$'ye giden kenar boyunca eğrisel integrali doğrudan hesaplayın ve madde 2'deki cevabınızı kontrol etmek için $\mathbf{F}$'nin simetrisini kullanın.
:::

::: exercise exr:sg-orientation {level=1}
Yönlendirilmiş her yüzeyin kenarının indüklenmiş yönlendirmesini bulun. Yukarıdan bakıldığında saat yönünde mi, saat yönünün tersine mi olduğunu söyleyin.

1. Birim kürenin alt yarısı, dış normalle.
2. $xy$-düzlemindeki birim disk, $-\mathbf{e}_3$ normaliyle.
3. $xy$-düzlemindeki $1 \le x^2 + y^2 \le 4$ dairesel halkası, $\mathbf{e}_3$ normaliyle.
4. $z = x^2 + y^2$ paraboloidinin $z \le 1$ olan parçası, grafiğin $(-2x, -2y, 1)$ normaliyle.
:::

::: exercise exr:sg-inverse-square {level=2}
$\mathbf{E} = \mathbf{x}/\lVert \mathbf{x} \rVert^3$ ters kare alanı olsun.

1. $(3, 0, 0)$ noktası etrafındaki 1 yarıçaplı küreden dışarı çıkan $\mathbf{E}$ akısını hesaplayın.
2. $[-1, 1]^3$ küpünden dışarı çıkan ve küpün bir yüzünden geçen $\mathbf{E}$ akısını hesaplayın.
3. $z = 1$ yüzünden geçen akıyı $[-1, 1]^2$ üzerinde bir çift katlı integral olarak yazın. Bu integralin değeri nedir?
4. $x^2/4 + y^2 + z^2 = 1$ elipsoidinden dışarı çıkan $\mathbf{E}$ akısını hesaplayın.
:::

::: exercise exr:sg-hemisphere {level=2}
@ex:sg-hemisphere-disc örneğindeki gibi $\mathbf{F} = (yz, \ xz + x, \ xy)$ olsun.

1. $\operatorname{curl} \mathbf{F} = (0, 0, 1)$ alanının dış normalli birim kürenin üst yarısından geçen akısını küresel koordinat yaması ve @eq:surf-sphere-normal ile hesaplayın.
2. $\mathbf{F}$'nin $xy$-düzlemindeki birim çember boyunca saat yönünün tersine dolaşımını eğrisel integralin tanımından hesaplayın.
3. Aynısını dış normalli alt yarım küre için yapın ve iki akının neden toplamda 0 verdiğini açıklayın.
:::

::: exercise exr:sg-product-rules {level=2}
$f$ ve $g$ fonksiyon, $\mathbf{F}$ bir vektör alanı olsun ve hepsi $\mathbb{R}^3$'ün bir açık kümesi üzerinde $C^2$ sınıfından olsun.

1. @eq:sg-product-rules ile verilen iki çarpım kuralını ispatlayın.
2. $\rho = \lVert \mathbf{x} \rVert$ olmak üzere, birinci kuralı kullanarak $\operatorname{div}(\mathbf{x}/\rho^3)$ ifadesini yeniden hesaplayın.
3. $\operatorname{div}(f \nabla g) = \nabla f \cdot \nabla g + f \Delta g$ olduğunu gösterin.
:::

::: exercise exr:sg-volume-flux {level=2}
@eq:sg-volume-flux formülünü kullanın.

1. $E$, $x^2/a^2 + y^2/b^2 + z^2/c^2 \le 1$ dolu elipsoidi olsun ve $[0, \pi] \times [0, 2\pi]$ üzerinde $\mathbf{r}(\varphi, \theta) = (a \sin\varphi \cos\theta, \ b \sin\varphi \sin\theta, \ c \cos\varphi)$ yaması verilsin. $\mathbf{r} \cdot (\mathbf{r}_\varphi \times \mathbf{r}_\theta) = abc \sin\varphi$ olduğunu gösterin ve $\operatorname{vol}(E) = \frac{4}{3} \pi abc$ sonucunu çıkarın.
2. $\sqrt{x^2 + y^2} \le z \le h$ dolu konisinin hacmini aynı yolla, @thm:gauss-general ile hesaplayın. Eğri yan yüzde neden $\mathbf{x} \cdot \mathbf{n} = 0$ olur?
:::

::: exercise exr:sg-box-compute {level=2 compute=true}
Örneklerdeki `FluxOut` ve `DivIntegral` fonksiyonlarını kullanın ya da kendi fonksiyonlarınızı yazın.

1. $[0, 1] \times [0, 2] \times [0, 3]$ kutusunda $\mathbf{F} = (x^3, \ y^3, \ z^2)$ için @thm:gauss-box eşitliğinin iki tarafını da $m = 5, 10, 20, 40$ ile hesaplayın. Her $m$ için taraflardan biri kesin çıkar. Hangisi ve neden? Öbür tarafın hatası $m$'ye nasıl bağlıdır?
2. $[-1, 1] \times [0, 1.5] \times [0.5, 2]$ üzerinde $\mathbf{F} = (\sin(xy) + z, \ e^x \cos(y + z), \ x y z^2)$ ile tekrarlayın.
3. Ters kare alanı için $[-1, 1]^3$ üzerinde, çift bir $m$ ile iki tarafı da hesaplayın. Neden uyuşmadıklarını açıklayın.
:::

::: exercise exr:sg-stokes-graph {level=3}
Bu alıştırma, @thm:stokes-patch ifadesini bir grafik için Hankel'in yoluyla ispatlar. $f$, $R$ dikdörtgeninin yakınında $C^2$ sınıfından olsun, $S$ de $f$'nin $R$ üzerindeki grafiği olsun ve yukarı yönlü normalle yönlendirilsin. $\mathbf{F} = (P, Q, R_3)$, $S$'nin yakınında $C^1$ sınıfından olsun.

1. $S$'nin kenarı boyunca $dz = f_x \, dx + f_y \, dy$ olur. Şunu gösterin:
$$ \oint_{\partial S} P \, dx + Q \, dy + R_3 \, dz = \int_{\partial R} (P + R_3 f_x) \, dx + (Q + R_3 f_y) \, dy , $$
burada $P$, $Q$ ve $R_3$ değerleri $(x, y, f(x, y))$ noktasında alınır.
2. Green teoremini uygulayın ve skaler rotasyonelin açılımını zincir kuralıyla yapın. $f_{xy}$ içeren terimlerin birbirini götürdüğünü gösterin.
3. Sonucu, @eq:surf-graph-flux ile verilen $\operatorname{curl} \mathbf{F}$ akısıyla karşılaştırın.
:::

::: exercise exr:sg-gauss-graphs {level=3}
$D$ bir temel bölge olsun, $\varphi \le \psi$ fonksiyonları $D$'nin yakınında $C^1$ sınıfından olsun ve $E$, bunların $D$ üzerindeki grafikleri arasında kalan cisim olsun. $E$'nin $x$ ve $y$ yönlerinde de betimlemeleri olduğunu varsaymayın.

1. $\alpha \le s \le \beta$ için $\boldsymbol{\gamma}(s) = (\gamma_1(s), \gamma_2(s))$, $\partial D$ boyunca ilerlesin. Yan duvarı $(s, z) \mapsto (\gamma_1(s), \gamma_2(s), z)$ ile parametrize edin ve normalinin yatay olduğunu gösterin.
2. @eq:sg-gauss-third eşitliğini $E$ için tam olarak ispatlayın.
3. $E$, $z = x^2 + y^2$ ile $z = 2 - x^2 - y^2$ arasındaki cisim olsun. $R = z$ için @eq:sg-gauss-third eşitliğinin iki tarafını da hesaplayın.
:::

::: exercise exr:sg-green-identities {level=3}
$E$, @thm:gauss-general içindeki gibi bir cisim olsun; $f$ ve $g$, $E$'yi içeren bir açık küme üzerinde $C^2$ sınıfından olsun. Dış normal boyunca türev için $\partial g / \partial n = \nabla g \cdot \mathbf{n}$ yazın.

1. Green'in birinci özdeşliğini ispatlayın: $\iint_{\partial E} f \, \partial g / \partial n \, dS = \iiint_E (\nabla f \cdot \nabla g + f \Delta g) \, dV$.
2. Green'in ikinci özdeşliğini ispatlayın: $\iint_{\partial E} (f \, \partial g / \partial n - g \, \partial f / \partial n) \, dS = \iiint_E (f \Delta g - g \Delta f) \, dV$.
3. $E$ bağlantılı olsun ve $f$, $\partial E$ üzerinde $f = 0$ olan bir harmonik fonksiyon olsun. $E$ üzerinde $f = 0$ olduğunu gösterin. $\partial E$ üzerinde aynı değerleri alan iki harmonik fonksiyonun eşit olduğunu çıkarın.
:::

::: exercise exr:sg-wire {level=3}
$z$ ekseni boyunca uzanan uzun, doğru bir telden elektrik akımı geçiyor. Sabit bir çarpan farkıyla, bu akımın manyetik alanı $z$ ekseni çıkarılmış uzayda $\mathbf{B} = (-y, \ x, \ 0)/(x^2 + y^2)$ olur.

1. $\operatorname{curl} \mathbf{B} = \mathbf{0}$ olduğunu ve $\mathbf{B}$'nin $xy$-düzlemindeki birim çember boyunca saat yönünün tersine dolaşımının $2\pi$ olduğunu gösterin.
2. $C$, $0 \le t \le 2\pi$ için $t \mapsto \big( (2 + \cos 3t) \cos t, \ (2 + \cos 3t) \sin t, \ \sin 3t \big)$ kapalı eğrisi olsun. $[0, 1] \times [0, 2\pi]$ üzerinde, görüntüsü $z$ ekseniyle kesişmeyen, $\mathbf{r}(0, t)$ birim çember üzerinde ve $\mathbf{r}(1, t) = C(t)$ olan bir $\mathbf{r}(s, t)$ dönüşümü bulun.
3. $\mathbf{B}$'nin $C$ boyunca dolaşımının $2\pi$ olduğunu @thm:stokes-patch ile gösterin. Bu, doğru bir tel için Ampère yasasıdır.
:::

::: exercise exr:sg-gauss-lean {level=3 lean=true}
Mathlib, $\mathbb{R}^{n+1}$ içindeki bir kutu üzerinde diverjans teoremini `MeasureTheory.integral_divergence_of_hasFDerivAt_off_countable` ile ispatlar [@mathlib2026]. Bu ifadede uzay `Fin (n + 1) → ℝ`, kutu `Set.Icc a b` ve alan, değerleri `Fin (n + 1) → E` içinde olan tek bir `f` fonksiyonu ile onun `f'` türevidir. Sınır terimi, her `i` koordinatı için `i`'ye ortogonal iki yüz üzerindeki integrallerin farklarının toplamıdır ve `Fin.insertNth` ile `Fin.succAbove` kullanılarak yazılır. Adı üs işaretiyle (prime) biten varyant, her koordinat için bir fonksiyondan oluşan bir aile alır. Varsayımlar, alanın türevinin olmadığı sayılabilir bir noktalar kümesine izin verir. $n = 2$ ve boş kötü nokta kümesiyle teoremi kullanarak, $\mathbb{R}^3$'ün tamamında $C^1$ sınıfından olan bir alan için @thm:gauss-box sonucunu Lean'de ifade edin ve ispatlayın.
:::

::: lean exr:sg-gauss-lean
:::

::: exercise exr:sg-gauss-charge {level=4 source=gauss1813}
1813'te Gauss, dolu bir elipsoidin çekimini sınır yüzeyi üzerindeki integrallerle hesapladı ve bu amaçla diverjans teoreminin özel hâllerini ispatladı [@gauss1813]. Bu alıştırma sürekli bir yük için Gauss yasasını ve onunla birlikte Newton'un, bir yuvarın dış noktaları kütlesi merkezinde toplanmış gibi çektiği teoremini ispatlar.

$\rho$, $\mathbb{R}^3$ üzerinde sürekli ve bir $B$ yuvarının dışında 0 olsun ve
$$ \mathbf{E}(\mathbf{x}) = \iiint_B \rho(\mathbf{y}) \, \frac{\mathbf{x} - \mathbf{y}}{\lVert \mathbf{x} - \mathbf{y} \rVert^3} \, dV(\mathbf{y}) \quad \text{şu noktalar için: } \mathbf{x} \notin B . $$

1. $W$, $B$'yi içinde bulunduran ve $\partial W$ sınırı $B$'nin dışında kalan, @thm:gauss-general içindeki gibi bir cisim olsun. İntegrallerin sırasını değiştirin ve @prop:sg-gauss-law yardımıyla $\iint_{\partial W} \mathbf{E} \cdot \mathbf{n} \, dS = 4\pi \iiint_B \rho \, dV$ olduğunu gösterin.
2. $B$, orijin merkezli $a$ yarıçaplı yuvar olsun ve $\rho$ yalnızca $\lVert \mathbf{y} \rVert$'ye bağlı olsun. Orijin etrafındaki bir $T$ dönmesinin $\mathbf{E}(\mathbf{x})$'i $\mathbf{E}(T\mathbf{x})$'e götürdüğünü gösterin. Bir $g$ fonksiyonu için $\mathbf{E}(\mathbf{x}) = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$ olduğunu çıkarın.
3. $W$, $r > a$ yarıçaplı bir yuvar olmak üzere, madde 1 ve 2'yi kullanarak $\lVert \mathbf{x} \rVert > a$ için $\mathbf{E}(\mathbf{x}) = q \, \mathbf{x}/\lVert \mathbf{x} \rVert^3$ olduğunu gösterin. Burada $q = \iiint_B \rho \, dV$ toplam yüktür.
:::
