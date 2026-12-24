---
title: Çözümler
source: content/N2-multivariable-calculus/12-line-integrals/solutions.md
source_hash: "e6a42de4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:li-fields
1. Oklar yataydır. $x$ ekseninin üstünde sağa, altında sola bakarlar ve eksen üzerinde $\mathbf{0}$ olurlar. Uzunlukları $|y|$'dir. Akış çizgileri $x' = y$ ve $y' = 0$ denklemlerini çözer, yani $y = y_0$ ve $x = x_0 + y_0 t$ olur. Her yatay doğru $|y_0|$ hızıyla izlenir ve $x$ ekseninin her noktası sabit bir akış çizgisidir.
2. $\boldsymbol{\gamma}(t)$ noktasında $\boldsymbol{\gamma}'(t) = (e^t, 2e^{2t}) = (x, 2y)$ olur. $e^{2t} = (e^t)^2$ olduğundan iz $y = x^2$ parabolü üzerindedir ve $x > 0$ olan yarısıdır.
3. $(1, \frac12)$ sabit alanı $x + \frac{y}{2}$ fonksiyonunun gradyanıdır, radyal alan ise $\frac12(x^2 + y^2)$ fonksiyonunun gradyanıdır. $(x, -y)$ alanı $\frac12(x^2 - y^2)$ fonksiyonunun gradyanıdır. Dönme alanı bir gradyan değildir (@ex:li-test).
:::

::: answer chk:li-integrals
1. $0 \le t \le 1$ için $\boldsymbol{\gamma}(t) = (3t, 4t)$ eğrisinin hızı 5'tir, bu yüzden integral $\int_0^1 3t \cdot 5 \, dt = \frac{15}{2}$ olur.
2. $(\cos t, \sin t)$ ile integrand $\sin t \cdot (-\sin t) - \cos t \cdot \cos t = -1$ olur, bu yüzden integral $-2\pi$'dir.
3. $\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = (\cos t, \sin t, t) \cdot (-\sin t, \cos t, 1) = t$ olur, bu yüzden iş $\int_0^{2\pi} t \, dt = 2\pi^2$'dir.
:::

::: answer chk:li-reparametrization
1. $(1, 1)$ noktasından $(0, 0)$ noktasına giden doğru parçası ters eğridir, bu yüzden integral $-\frac56$'dır.
2. Evet. Yay uzunluğuna göre bir eğrisel integral yöne bağlı değildir (@thm:line-integral-reparametrization teoreminin 3. maddesi). İkisi de $\int_0^1 (1 - t)^2 \sqrt2 \, dt = \frac{\sqrt2}{3}$'tür.
3. $\boldsymbol{\gamma}$, $[a, b]$ üzerinde tanımlı olsun ve $\boldsymbol{\gamma}(c)$ noktasından yeniden başlasın. Yeni eğri önce $[c, b]$ üzerinde, sonra $[a, c]$ üzerinde $\boldsymbol{\gamma}$ boyunca gider. @prop:li-rules gereğince integrali, aynı iki parçanın ters sırayla toplamıdır.
:::

::: answer chk:li-gradient
1. $y \, dx + x \, dy$, $\nabla(xy) \cdot d\mathbf{r}$'dir, bu yüzden integral $3 \cdot 4 - 1 \cdot 2 = 10$ olur.
2. Çember kapalıdır, bu yüzden iş 0'dır.
3. $\partial P / \partial y = c$ ve $\partial Q / \partial x = 1$ olur, bu yüzden bir gradyan alanı için $c = 1$ gerekir. $c = 1$ için $\frac{x^3}{3} + xy$ fonksiyonu bir potansiyeldir.
:::

::: answer chk:li-conservative
1. $\partial P / \partial y = e^y = \partial Q / \partial x$, bu yüzden alan kapalıdır. Düzlem yıldız biçimlidir, bu yüzden alan @thm:poincare-lemma gereğince korunumludur. $e^y$'nin $x$'e göre integrali alınınca $x e^y + g(y)$ bulunur, $\partial / \partial y$'yi $x e^y + 1$ ile karşılaştırınca $g' = 1$ olur. Yani $f(x, y) = x e^y + y$.
2. Hayır. $\partial P / \partial y = x^2$ ile $\partial Q / \partial x = y^2$ farklıdır, bu yüzden alan kapalı değildir ve @prop:li-conservative-closed gereğince korunumlu değildir.
3. Küme dışbükeydir, bu yüzden yıldız biçimlidir. $y_1 > x_1^2$, $y_2 > x_2^2$ ve $0 \le t \le 1$ ise $(1 - t)y_1 + t y_2 > (1 - t)x_1^2 + t x_2^2 \ge \big( (1 - t)x_1 + t x_2 \big)^2$ olur, çünkü $x^2$ dışbükey bir fonksiyondur.
:::

::: answer chk:li-winding
1. $\mathbf{A}(\boldsymbol{\gamma}(t)) = (\sin 3t, \cos 3t)$ ve $\boldsymbol{\gamma}'(t) = (-3\sin 3t, -3\cos 3t)$ olur, bu yüzden integrand $-3$'tür ve dolanım sayısı $\frac{-6\pi}{2\pi} = -3$'tür. Eğri orijinin etrafında saat yönünde üç kez döner.
2. 0'dır, @prop:li-winding-rules önermesinin 2. maddesi gereğince: kare, orijini içermeyen $x > \frac12$ yarı düzleminde yer alır.
3. Evet. Sağ yarı düzlem dışbükeydir ve orijini içermez, bu yüzden @thm:poincare-lemma uygulanır. Bir potansiyel $\arctan(y / x)$'tir, bu orada $\theta$ açısıdır.
:::

## Alıştırmalar

::: solution exr:li-scalar-practice
1. $\boldsymbol{\gamma}(t) = (1 - t, t)$ eğrisinin hızı $\sqrt2$'dir ve üzerinde $x + y = 1$'dir. İntegral $\sqrt2$'dir.
2. Hız $\lVert (-\sin t, \cos t, 1) \rVert = \sqrt2$'dir, bu yüzden integral $\int_0^{2\pi} t \sqrt2 \, dt = 2\sqrt2\,\pi^2$ olur.
3. $\boldsymbol{\gamma}(t) = (t, t^2)$ eğrisinin hızı $\sqrt{1 + 4t^2}$'dir, bu yüzden integral $\int_0^1 t\sqrt{1 + 4t^2} \, dt = \Big[ \frac{1}{12} (1 + 4t^2)^{3/2} \Big]_0^1 = \frac{5\sqrt5 - 1}{12} \approx 0.85$ olur.
:::

::: solution exr:li-vector-practice
1. $(t, t)$ üzerinde integrand $t^2 + t^2$'dir ve integral $\frac23$'tür.
2. $(t, t^2)$ üzerinde $dx = dt$ ve $dy = 2t \, dt$ olur, bu yüzden integrand $t^2 + t^3 \cdot 2t$'dir ve integral $\frac13 + \frac25 = \frac{11}{15}$'tir.
3. $x$ ekseni üzerinde, $(t, 0)$ için integrand $t^2$'dir ve $\frac13$ verir. Düşey kenarda, $(1, t)$ için $xy \cdot 1 = t$ olur ve $\frac12$ verir. Toplam $\frac56$'dır.

Üç değer farklıdır, bu yüzden alan korunumlu değildir. Test de aynı sonucu verir: $\partial P / \partial y = 0$ ama $\partial Q / \partial x = y$.
:::

::: solution exr:li-work-helix
$\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = (-\sin t, \cos t, t) \cdot (-\sin t, \cos t, 1) = 1 + t$ olur, bu yüzden iş $2\pi + 2\pi^2$'dir. Ters yönde dolaşılan helis boyunca @thm:line-integral-reparametrization gereğince iş $-(2\pi + 2\pi^2)$'dir.
:::

::: solution exr:li-closed-practice
1. Kapalı, çünkü $\partial P / \partial y = 1 = \partial Q / \partial x$. Bir potansiyel $x^2 + xy + y^2$'dir.
2. Kapalı, çünkü iki türev de $2y$'dir. Bir potansiyel $xy^2 + y$'dir.
3. Kapalı değil: $\partial P / \partial y = x$ ve $\partial Q / \partial x = y$.
4. Kapalı, çünkü iki türev de $-e^x \sin y$'dir. Bir potansiyel $e^x \cos y$'dir.

Alanın kapalı olduğu her durumda düzlem yıldız biçimlidir, bu yüzden @thm:poincare-lemma gereğince bir potansiyel vardır.
:::

::: solution exr:li-potential-space
1. $\partial P / \partial y = 1 = \partial Q / \partial x$, $\partial P / \partial z = 2x = \partial R / \partial x$ ve $\partial Q / \partial z = 0 = \partial R / \partial y$. $P$'nin $x$'e göre integralini alın: $f = x^2 z + xy + g(y, z)$. Sonra $\partial f / \partial y = x + \partial g / \partial y = x$ olur, bu yüzden $g = k(z)$'dir. Sonra $\partial f / \partial z = x^2 + k'(z) = x^2 + 1$ olur, bu yüzden $k(z) = z$'dir. Bir potansiyel $f(x, y, z) = x^2 z + xy + z$'dir.
2. $\mathbf{F}(t\mathbf{x}) \cdot \mathbf{x} = (2t^2 xz + ty)x + tx \cdot y + (t^2 x^2 + 1)z = 3t^2 x^2 z + 2t xy + z$. $0 \le t \le 1$ üzerindeki integral $x^2 z + xy + z$'dir, yani aynı potansiyel.
3. Eğri $(0, 0, 0)$ noktasından $(1, 2, 3)$ noktasına gider, bu yüzden iş $f(1, 2, 3) - f(0, 0, 0) = 3 + 2 + 3 = 8$'dir.
:::

::: solution exr:li-central-work
1. Burada $g(r) = 1/r^2$ ve ters türevi $h(r) = -1/r$'dir. Yani $f(\mathbf{x}) = -1/\lVert \mathbf{x} \rVert$ bir potansiyeldir.
2. $\lVert (0, 3, 4) \rVert = 5$, bu yüzden iş $-\frac15 - (-1) = \frac45$'tir.
3. İş $1 - \frac1R$'dir ve limiti 1'dir. İtme yükü uzağa iter ve sonsuz bir yolda bile ona sonlu bir enerji verir.
:::

::: solution exr:li-ellipse-circulation
1. $\oint x \, dy = \int_0^{2\pi} a\cos t \cdot b\cos t \, dt = \pi ab$ ve $\oint -y \, dx = \int_0^{2\pi} (-b\sin t)(-a\sin t) \, dt = \pi ab$.
2. $\frac12 (\pi ab + \pi ab) = \pi ab$, bu elipsin alanıdır. Bölüm 13, $\frac12 \oint x \, dy - y \, dx$ ifadesinin bu türden her kapalı eğrinin içindeki bölgenin alanı olduğunu gösterir.
3. $x \, dx = \nabla \big( \frac{x^2}{2} \big) \cdot d\mathbf{r}$ ve eğri kapalıdır, bu yüzden integral 0'dır.
:::

::: solution exr:li-estimate
1. $\lVert \mathbf{F} \rVert^2 = \sin^2(xy) + \cos^2(x + y) \le 2$, bu yüzden $M = \sqrt2$ ve çemberin uzunluğu $2\pi$'dir.
2. $(1, 0)$ sabit alanı ve $(0, 0)$ noktasından $(1, 0)$ noktasına giden doğru parçası: integral 1'dir, $M = 1$ ve $L = 1$. Genel olarak, eğrinin her noktasında $\mathbf{F}$'nin uzunluğu $M$ ise ve $\mathbf{F}$, $\boldsymbol{\gamma}'$ yönünü gösteriyorsa eşitlik vardır.
3. $\mathbf{F}$, $\mathbf{p}$ merkezli kapalı bir diskte süreklidir, bu yüzden orada @thm:extreme-value-rn gereğince bir $M$ ile sınırlıdır. Büyük $n$ için çember bu diskin içindedir ve sınır $|\oint_{\boldsymbol{\gamma}_n} \mathbf{F} \cdot d\mathbf{r}| \le M \cdot 2\pi / n \to 0$ verir. Açı alanı $\mathbf{0}$'da tanımlı değildir ve $1/n$ yarıçaplı çember üzerinde uzunluğu $n$'dir. O zaman sınır $n \cdot 2\pi/n = 2\pi$ olur ve integral her $n$ için $2\pi$'dir.
:::

::: solution exr:li-wire-helix
1. $\mathbf{B}(\boldsymbol{\gamma}(t)) = (-\sin t, \cos t, 0)$ ve $\boldsymbol{\gamma}'(t) = (-\sin t, \cos t, 1)$, bu yüzden integrand 1'dir ve integral $4\pi$'dir.
2. $(x, y, z)$ noktası ancak ve ancak $(x, y)$ noktası @prop:li-angle-potential önermesindeki $U$ kümesindeyse $V$ içindedir. Yani $V$ açıktır ve $f(x, y, z) = \theta(x, y)$, $V$ üzerinde $C^1$ sınıfındadır ve $\nabla f = (\partial\theta / \partial x, \partial\theta / \partial y, 0) = \mathbf{B}$'dir.
3. Helis, yarı düzlemle $t = \pi$ ve $t = 3\pi$ için $(-1, 0, \pi)$ ve $(-1, 0, 3\pi)$ noktalarında kesişir. Yani $V$ içinde bir eğri değildir ve teorem uygulanmaz. Helis boyunca açı $4\pi$ artar, ama helis yarı düzlemi her kestiğinde $\theta$ değeri $2\pi$ kadar geri sıçrar.
:::

::: solution exr:li-compute
`examples/N2/lineint/lineint_test.go` dosyası üç maddeyi de yapar:

```go file=examples/N2/lineint/lineint_test.go region=samples
rot := func(p Vec) Vec { return Vec{-p.Y, p.X} }
for _, m := range []int{10, 100, 1000} {
    s := Polyline(rot, circle(m))
    fmt.Printf("m=%-5d estimate %.8f  error %.1e\n", m, s, s-2*math.Pi)
}
// The limacon r = 1/2 + cos t and three points.
m := 2000
p := make([]Vec, m+1)
for k := range p {
    t := 2 * math.Pi * float64(k) / float64(m)
    r := 0.5 + math.Cos(t)
    p[k] = Vec{r * math.Cos(t), r * math.Sin(t)}
}
for _, c := range []Vec{{0.25, 0}, {1, 0}, {-0.6, 0}} {
    w := Winding(p, c)
    fmt.Printf("around (%5.2f, %4.2f): estimate %+.6f  rounded %d\n", c.X, c.Y, w, int(math.Round(w)))
}
```
Çıktısı:
```text
m=10    estimate 5.87785252  error -4.1e-01
m=100   estimate 6.27905195  error -4.1e-03
m=1000  estimate 6.28314397  error -4.1e-05
around ( 0.25, 0.00): estimate +2.000007  rounded 2
around ( 1.00, 0.00): estimate +1.000002  rounded 1
around (-0.60, 0.00): estimate -0.000000  rounded 0
```
1. Orta noktası $\mathbf{m}$ olan, $\mathbf{p}_k$ noktasından $\mathbf{p}_{k+1}$ noktasına giden bir kiriş için terim $(-m_2, m_1) \cdot (\mathbf{p}_{k+1} - \mathbf{p}_k) = \det(\mathbf{m}, \mathbf{p}_{k+1} - \mathbf{p}_k)$'dir. $\mathbf{m} = \frac12(\mathbf{p}_k + \mathbf{p}_{k+1})$ ile bu $\det(\mathbf{p}_k, \mathbf{p}_{k+1}) = \sin(2\pi/m)$ olur ve her kiriş için aynıdır. Yani toplam $m \sin(2\pi/m)$'dir. $h = 2\pi/m$ ve $\sin h = h - h^3/6 + \dots$ ile bu $2\pi - (2\pi)^3/(6m^2) + \dots$ olur ve $(2\pi)^3/600 \approx 0.41$'dir, çıktıdaki gibi.
2. Yuvarlanmış 2, 1 ve 0 değerleri @fig:li-winding-number içindeki dolanım sayılarıdır.
3. Bir orta nokta tam olarak $\mathbf{p}$ ise `Angle` 0'ı 0'a böler ve bu, NaN (sayı değil) kayan nokta değerini verir. Go bunda durmaz ve toplam NaN olur. $\mathbf{p}$ eğri üzerinde ama bir orta nokta değilse program bir sayı döndürür. @pit:li-winding-on-curve gereğince bu sayı bir şey ifade etmez, çünkü dolanım sayısı eğri üzerindeki noktalar için tanımlı değildir.
:::

::: solution exr:li-flow-no-cycle
1. Zincir kuralı gereğince $\frac{d}{dt} f(\boldsymbol{\gamma}(t)) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$ ve $\boldsymbol{\gamma}'(t) = \nabla f(\boldsymbol{\gamma}(t))$'dir.
2. $\boldsymbol{\gamma}' = \nabla f(\boldsymbol{\gamma})$ sürekli olduğundan eğri $C^1$ sınıfındadır. Kapalı eğri için @thm:gradient-theorem ve 1. madde gereğince şu bulunur:
$$ 0 = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) = \int_a^b \lVert \nabla f(\boldsymbol{\gamma}(t)) \rVert^2 \, dt . $$
İntegrand sürekli ve negatif olmayandır, bu yüzden her $t \in [a, b]$ için 0'dır: bir noktada pozitif olsaydı küçük bir aralıkta pozitif olurdu ve integral pozitif olurdu. Yani her $t \in [a, b]$ için $\boldsymbol{\gamma}'(t) = \mathbf{0}$'dır ve her koordinata uygulanan ortalama değer teoremi gereğince $\boldsymbol{\gamma}$, $[a, b]$ üzerinde sabittir.
3. Çemberler sabit olmayan kapalı akış çizgileridir. Yani dönme alanı, böyle bir çemberi içeren hiçbir açık kümede bir gradyan değildir. Bu, @ex:li-test ile uyumludur.
:::

::: solution exr:li-winding-constant
1. Normun karesini açın:
$$ \Big\lVert \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert^2} - \frac{\mathbf{v}}{\lVert \mathbf{v} \rVert^2} \Big\rVert^2 = \frac{1}{\lVert \mathbf{u} \rVert^2} - \frac{2 \, \mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2} + \frac{1}{\lVert \mathbf{v} \rVert^2} = \frac{\lVert \mathbf{v} \rVert^2 - 2\,\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{u} \rVert^2}{\lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2} = \frac{\lVert \mathbf{u} - \mathbf{v} \rVert^2}{\lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2} . $$
Açı alanı, uzunlukları koruyan $J(x, y) = (-y, x)$ dönmesi ile $\mathbf{A}(\mathbf{u}) = J(\mathbf{u} / \lVert \mathbf{u} \rVert^2)$'dir. Yani aynı sınır $\mathbf{A}$ için de geçerlidir.
2. $K$ izi, $[a, b]$ aralığının sürekli bir dönüşüm altındaki görüntüsü olarak kapalı ve sınırlıdır. $\mathbf{p}_0$'a uzaklık süreklidir, bu yüzden $K$ üzerinde @thm:extreme-value-rn gereğince bir $d$ minimumu vardır ve $\mathbf{p}_0 \notin K$ olduğundan $d > 0$'dır. $\mathbf{x} \in K$ ve $\lVert \mathbf{p} - \mathbf{p}_0 \rVert < d/2$ için $\lVert \mathbf{x} - \mathbf{p}_0 \rVert \ge d$ ve $\lVert \mathbf{x} - \mathbf{p} \rVert > d/2$ olur. 1. madde gereğince, $\mathbf{u} = \mathbf{x} - \mathbf{p}$ ve $\mathbf{v} = \mathbf{x} - \mathbf{p}_0$ ile şu bulunur:
$$ \lVert \mathbf{A}_{\mathbf{p}}(\mathbf{x}) - \mathbf{A}_{\mathbf{p}_0}(\mathbf{x}) \rVert \le \frac{\lVert \mathbf{p} - \mathbf{p}_0 \rVert}{(d/2) \, d} . $$
@prop:li-rules önermesinin 1. ve 3. maddeleri gereğince $2\pi |w(\boldsymbol{\gamma}, \mathbf{p}) - w(\boldsymbol{\gamma}, \mathbf{p}_0)| \le 2 L \lVert \mathbf{p} - \mathbf{p}_0 \rVert / d^2$. $2\pi$'ye bölün.
3. $\mathbf{p}$ ve $\mathbf{q}$ böyle bir $S$ kümesinin noktaları ve $\boldsymbol{\sigma} \colon [0, 1] \to S$, $\mathbf{p}$'den $\mathbf{q}$'ya bir yol olsun. 2. madde gereğince $s \mapsto w(\boldsymbol{\gamma}, \boldsymbol{\sigma}(s))$ fonksiyonu süreklidir ve @thm:winding-integer gereğince değerleri tam sayıdır. İki farklı değer alsaydı, ara değer teoremi (@thm:intermediate-value) gereğince bunların arasındaki her sayıyı alırdı ve bunlardan bazıları tam sayı değildir. Yani sabittir ve $w(\boldsymbol{\gamma}, \mathbf{p}) = w(\boldsymbol{\gamma}, \mathbf{q})$.
4. $\mathbf{q}$, $K$'nin dışından bir yolla $\mathbf{p}$'ye bağlanan, diskin dışındaki bir nokta olsun. @prop:li-winding-rules önermesinin 3. maddesi gereğince $w(\boldsymbol{\gamma}, \mathbf{q}) = 0$'dır. Yolun izi yol bağlantılıdır ve $K$ ile kesişmez, bu yüzden 3. madde gereğince $w(\boldsymbol{\gamma}, \mathbf{p}) = w(\boldsymbol{\gamma}, \mathbf{q}) = 0$'dır.
:::

::: solution exr:li-dog-leash
$0 \le s \le 1$ için $\boldsymbol{\gamma}_s = \boldsymbol{\delta} + s(\boldsymbol{\gamma} - \boldsymbol{\delta})$ olsun. Her $\boldsymbol{\gamma}_s$, aynı bölüntüye sahip kapalı ve parçalı pürüzsüz bir eğridir ve orijinden geçmez:
$$ \lVert \boldsymbol{\gamma}_s(t) \rVert \ge \lVert \boldsymbol{\delta}(t) \rVert - s \lVert \boldsymbol{\gamma}(t) - \boldsymbol{\delta}(t) \rVert > 0 . $$
$W(s) = w(\boldsymbol{\gamma}_s, \mathbf{0})$ olsun. Her $[t_{i-1}, t_i]$ parçası üzerinde şu integrand, kapalı ve sınırlı $[0, 1] \times [t_{i-1}, t_i]$ kümesinde süreklidir:
$$ \phi(s, t) = \mathbf{A}\big( \boldsymbol{\delta}(t) + s(\boldsymbol{\gamma}(t) - \boldsymbol{\delta}(t)) \big) \cdot \big( \boldsymbol{\delta}'(t) + s(\boldsymbol{\gamma}'(t) - \boldsymbol{\delta}'(t)) \big) $$
Bu yüzden integrand orada @thm:uniform-continuity-rn gereğince düzgün süreklidir. $\varepsilon > 0$ için, $|s - s_0| < \eta$ olduğunda her $t$ için $|\phi(s, t) - \phi(s_0, t)| < \varepsilon$ olacak şekilde bir $\eta > 0$ vardır. O zaman parça üzerindeki integraller en çok $\varepsilon (t_i - t_{i-1})$ kadar farklıdır. Yani $W$, $[0, 1]$ üzerinde süreklidir. Değerleri @thm:winding-integer gereğince tam sayıdır, bu yüzden @exr:li-winding-constant alıştırmasının 3. maddesindeki akıl yürütmeyle $W$ sabittir. Böylece $w(\boldsymbol{\delta}, \mathbf{0}) = W(0) = W(1) = w(\boldsymbol{\gamma}, \mathbf{0})$.
:::

::: solution exr:li-punctured-plane
$\mathbf{G} = \mathbf{F} - c\mathbf{A}$ olsun. Kapalı alanların toplamı olarak kapalıdır ve @eq:li-angle-circle gereğince $\oint_C \mathbf{G} \cdot d\mathbf{r} = 2\pi c - c \cdot 2\pi = 0$'dır.

$U_1$ düzlemden $\{(x, 0) : x \le 0\}$ yarı doğrusunun çıkarılmasıyla, $U_2$ ise $\{(x, 0) : x \ge 0\}$ çıkarılmasıyla elde edilen küme olsun. İkisi de açıktır ve sırasıyla $(1, 0)$ ve $(-1, 0)$ noktalarına göre yıldız biçimlidir, bu yüzden @thm:poincare-lemma gereğince $U_1$ üzerinde $\mathbf{G}$'nin bir $g_1$ potansiyeli ve $U_2$ üzerinde bir $g_2$ potansiyeli vardır. Kesişimleri, açık üst yarı düzlem $H_+$ ile açık alt yarı düzlem $H_-$'nin birleşimidir. Orada $\nabla(g_1 - g_2) = \mathbf{0}$'dır. Her yarı düzlem dışbükeydir, bu yüzden doğru parçaları boyunca @thm:gradient-theorem gereğince $g_1 - g_2$, $H_+$ üzerinde bir $k_+$ sabiti ve $H_-$ üzerinde bir $k_-$ sabitidir.

Birim çemberi, @chk:li-reparametrization cevabındaki gibi $(0, -1)$ noktasından başlatın. $(0, -1)$ noktasından $(1, 0)$ üzerinden $(0, 1)$ noktasına giden sağ yarı $C_r$, $U_1$ içindedir. $(0, 1)$ noktasından $(-1, 0)$ üzerinden $(0, -1)$ noktasına giden sol yarı $C_l$, $U_2$ içindedir. Böylece şu bulunur:
$$ 0 = \oint_C \mathbf{G} \cdot d\mathbf{r} = \big( g_1(0, 1) - g_1(0, -1) \big) + \big( g_2(0, -1) - g_2(0, 1) \big) = k_+ - k_- . $$
Şimdi $U_1$ üzerinde $g = g_1$ ve $U_2$ üzerinde $g = g_2 + k_+$ olsun. Kesişimde iki formül uyuşur, çünkü $k_+ = k_-$'dır. $U_1$ ile $U_2$'nin birleşimi $\mathbb{R}^2 \setminus \{\mathbf{0}\}$'dır. Her noktanın yakınında $g$, $g_1$'e ya da $g_2 + k_+$'ya eşittir, bu yüzden $C^1$ sınıfındadır ve $\nabla g = \mathbf{G}$'dir.
:::

::: solution exr:li-gradient-lean
İspat, @thm:gradient-theorem teoreminin ispatıdır. `HasFDerivAt.comp_hasDerivAt` zincir kuralı $t \mapsto f(\boldsymbol{\gamma}(t))$ fonksiyonunun türevini verir ve `integral_eq_sub_of_hasDerivAt` ikinci temel teoremdir. Ayrıca integrandın integrallenebilir olması gerekir ve bu, sürekliliğinden gelir. Mathlib'in bu sürümünde `ContDiff.differentiable` ve `ContDiff.continuous_fderiv`, `1 ≠ 0` olgusunu argüman olarak alır. Bu dosya Mathlib ile derlenir:
```lean
import Mathlib.Analysis.Calculus.FDeriv.Comp
import Mathlib.Analysis.Calculus.ContDiff.Deriv
import Mathlib.MeasureTheory.Integral.IntervalIntegral.FundThmCalculus

open intervalIntegral

/-- The gradient theorem: the line integral of the derivative of `f` along `γ`
is the change of `f` between the ends of the curve. -/
theorem gradient_theorem (f : ℝ × ℝ → ℝ) (γ : ℝ → ℝ × ℝ) (hf : ContDiff ℝ 1 f)
    (hγ : ContDiff ℝ 1 γ) (a b : ℝ) :
    ∫ t in a..b, fderiv ℝ f (γ t) (deriv γ t) = f (γ b) - f (γ a) := by
  apply integral_eq_sub_of_hasDerivAt
  · intro t _
    have h1 : HasFDerivAt f (fderiv ℝ f (γ t)) (γ t) :=
      (hf.differentiable one_ne_zero (γ t)).hasFDerivAt
    have h2 : HasDerivAt γ (deriv γ t) t := (hγ.differentiable one_ne_zero t).hasDerivAt
    exact h1.comp_hasDerivAt t h2
  · apply Continuous.intervalIntegrable
    have h1 : Continuous fun t => fderiv ℝ f (γ t) :=
      (hf.continuous_fderiv one_ne_zero).comp hγ.continuous
    have h2 : Continuous fun t => deriv γ t := hγ.continuous_deriv_one
    exact h1.clm_apply h2
```
:::

::: solution exr:li-fta
1. Her $t$ için $\boldsymbol{\gamma}_0(t) = p(0) = a_0$'dır. Hız vektörü $\mathbf{0}$'dır, bu yüzden eğrisel integrali 0'dır.
2. $R > 0$ olsun. $(\rho, t) \mapsto \mathbf{A}(p(\rho e^{it})) \cdot \frac{\partial}{\partial t} p(\rho e^{it})$ fonksiyonu $[0, R] \times [0, 2\pi]$ üzerinde süreklidir. Burada $p$'nin kökü olmadığından $\mathbf{A}$ tanımlıdır ve $\frac{\partial}{\partial t} p(\rho e^{it}) = p'(\rho e^{it}) \, i\rho e^{it}$ süreklidir. @exr:li-dog-leash çözümündeki gibi, düzgün süreklilik $\rho \mapsto w(\boldsymbol{\gamma}_\rho, \mathbf{0})$ fonksiyonunun $[0, R]$ üzerinde sürekli olduğunu gösterir. Değerleri tam sayıdır, bu yüzden her $R$ için $[0, R]$ üzerinde, dolayısıyla $[0, \infty)$ üzerinde sabittir.
3. $z = \rho e^{it}$ ve $S = |a_0| + \dots + |a_{n-1}|$ olsun. $\rho > 1$ olduğundan $k \le n - 1$ için $\rho^k \le \rho^{n-1}$'dir ve şu bulunur:
$$ |p(z) - z^n| \le |a_{n-1}| \rho^{n-1} + \dots + |a_0| \le S \rho^{n-1} < \rho \cdot \rho^{n-1} = \rho^n = |z^n| . $$
Yani $\boldsymbol{\gamma}_\rho$ ve $\boldsymbol{\delta}(t) = z^n = \rho^n e^{int}$, @exr:li-dog-leash alıştırmasının koşulunu sağlar. $\boldsymbol{\delta}(t) = (\rho^n \cos nt, \rho^n \sin nt)$ eğrisi, $\rho^n$ yarıçaplı çemberin etrafında saat yönünün tersine $n$ kez döner: $\mathbf{A}(\boldsymbol{\delta}) \cdot \boldsymbol{\delta}'$ integrandı $n$'dir ve $w(\boldsymbol{\delta}, \mathbf{0}) = n$'dir. Yani $w(\boldsymbol{\gamma}_\rho, \mathbf{0}) = n$.
4. 1\. ve 2. maddeler gereğince dolanım sayısı her $\rho$ için 0'dır ve 3. madde gereğince büyük $\rho$ için $n \ge 1$'dir. Bu çelişki, $p$'nin bir kökü olduğunu gösterir.
:::

::: hint exr:li-flow-no-cycle
İkinci maddede kapalı eğri için @thm:gradient-theorem teoremini ve negatif olmayan, integrali 0 olan sürekli bir fonksiyonun 0 olduğu olgusunu kullanın.
:::

::: hint exr:li-winding-constant
İkinci maddede $\mathbf{p}$'den $K$'nin noktalarına olan uzaklığı bulun ve @prop:li-rules önermesindeki $ML$ sınırını kullanın. 3. maddede, bir aralık üzerinde tam sayı değerli sürekli bir fonksiyon sabittir.
:::

::: hint exr:li-dog-leash
Köpeği tasma boyunca adama doğru taşıyın: $0 \le s \le 1$ için $\boldsymbol{\delta} + s(\boldsymbol{\gamma} - \boldsymbol{\delta})$ eğrilerine bakın. Hiçbiri ağacın bulunduğu noktadan geçmez ve dolanım sayıları $s$'ye sürekli olarak bağlıdır.
:::

::: hint exr:li-punctured-plane
$\mathbf{F} - c\mathbf{A}$ alanının, negatif $x$ ekseni çıkarılmış düzlemde ve pozitif $x$ ekseni çıkarılmış düzlemde potansiyelleri vardır. Bunları üst ve alt yarı düzlemde karşılaştırın ve çember etrafındaki integrali kullanın.
:::

::: hint exr:li-gradient-lean
`intervalIntegral.integral_eq_sub_of_hasDerivAt` kullanın. Türev için $f$'nin `HasFDerivAt` özelliğini $\boldsymbol{\gamma}$'nın `HasDerivAt` özelliğiyle birleştirin. İntegrallenebilirlik için `continuous_fderiv` ve `continuous_deriv_one` ile integrandın sürekli olduğunu gösterin.
:::

::: hint exr:li-fta
Büyük $\rho$ için $p(\rho e^{it})$ eğrisini $\rho^n e^{int}$ eğrisiyle @exr:li-dog-leash yardımıyla karşılaştırın. $\rho$'ya göre süreklilik için integrandın $[0, R] \times [0, 2\pi]$ üzerindeki düzgün sürekliliğini kullanın.
:::
