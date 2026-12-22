---
title: Alıştırmalar
source: content/G3-curves-and-surfaces/11-minimal-surfaces/exercises.md
source_hash: "9c05c51d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:msf-helicoid {level=1}
$c \ne 0$ olmak üzere $\mathbf{x}(u, v) = (v\cos u, \ v\sin u, \ cu)$, helikoidin regle haritası olsun.

1. $E = v^2 + c^2$, $F = 0$ ve $G = 1$ olduğunu gösterin.
2. Birim normali bulun ve ortak bir işaret farkıyla $e = g = 0$ ve $f = c/\sqrt{v^2 + c^2}$ olduğunu gösterin.
3. $H = 0$ ve $K = -c^2/(v^2 + c^2)^2$ olduğunu gösterin. $\lvert K \rvert$ nerede en büyüktür?
:::

::: exercise exr:msf-catenoid-isothermal {level=1}
$a > 0$ olmak üzere $\mathbf{x}(u, z) = \big( a\cosh(z/a)\cos u, \ a\cosh(z/a)\sin u, \ z \big)$ olsun.

1. $E$, $F$ ve $G$ değerlerini bulun ve haritanın yalnızca $a = 1$ için izotermal olduğunu gösterin.
2. $z = av$ koyun. Yeni haritanın $E = G = a^2\cosh^2 v$ ve $F = 0$ özelliğine sahip olduğunu gösterin.
3. Genel bir dönel yüzeyin @eq:msf-revolution haritası hangi $z = \zeta(v)$ değişimi için izotermaldir? Koşulu $\zeta$ için bir diferansiyel denklem olarak yazın.
:::

::: exercise exr:msf-scherk-graph {level=1}
$h$, $Q = (-\pi/2, \pi/2)^2$ karesi üzerinde Scherk fonksiyonu @eq:msf-scherk olsun.

1. $h(y, x) = -h(x, y)$ ve $h(-x, y) = h(x, -y) = h(x, y)$ olduğunu gösterin.
2. $Q$'nun her iki köşegeni üzerinde $h = 0$ olduğunu, yani grafiğin iki doğru içerdiğini gösterin. Orijindeki teğet düzlemi bulun.
3. $(x, y)$ her kenarın ortasına giderken ve bir köşegen boyunca bir köşeye giderken $h(x, y)$'nin limitlerini bulun.
:::

::: exercise exr:msf-catenoid-harmonic {level=2}
1. $\mathbf{c}(u, v) = (\cosh v\cos u, \ \cosh v\sin u, \ v)$ haritasının üç koordinatının da harmonik olduğunu gösterin.
2. $(\cos u, \sin u, v)$ silindir haritası izotermaldir. $\Delta\mathbf{x}$ ve $H$ değerlerini bulun ve @eq:msf-laplace bağıntısını kontrol edin.
3. $\mathbf{x}$, üçüncü koordinatı $z = \zeta(v)$ olan ve $z$ ekseni etrafındaki bir dönel yüzeyin izotermal haritası olsun. $\mathbf{x}$'in yalnızca $\zeta$ afin ise minimal olduğunu gösterin ve bunu @exr:msf-catenoid-isothermal ile birlikte kullanarak bütün minimal dönel yüzeyleri yeniden bulun.
:::

::: exercise exr:msf-catenoid-data {level=2}
$w = u + iv$ olsun ve $\mathbf{c}$, @exr:msf-catenoid-harmonic alıştırmasındaki katenoit haritası olsun.

1. $\mathbf{c}$ haritasının @eq:msf-phi sayılarının $\phi = (-\sin w, \ \cos w, \ -i)$ olduğunu gösterin. Burada $\sin w$ ve $\cos w$ kuvvet serileriyle verilir.
2. $\phi$, $\phi_1 - i\phi_2 \ne 0$ ile @eq:msf-isotropic koşulunu sağlasın. $f = \phi_1 - i\phi_2$ ve $g = \phi_3/f$ değerlerinin @eq:msf-weierstrass ile $\phi$'yi geri verdiğini gösterin.
3. Katenoidin $f = -ie^{-iw}$ ve $g = e^{iw}$ olduğunu ve @eq:msf-normal bağıntısının $\mathbf{c}$ için bir birim normal verdiğini gösterin.
4. @prop:msf-curvature-data önermesinin ispatı yalnızca $\partial_u g = g'$ ve $\partial_v g = ig'$ eşitliklerini kullanır. Bunlar $g = e^{iw}$ için de geçerlidir. Katenoidin $K$ değerini @eq:msf-curvature ile bulun ve toplam eğriliğini bulun.
:::

::: exercise exr:msf-critical-distance {level=2}
1. $\tau(t) = t/\cosh t$ fonksiyonunun $[0, t^*]$ üzerinde arttığını ve $[t^*, \infty)$ üzerinde azaldığını gösterin. Burada $t^*$, $t\tanh t = 1$ denkleminin pozitif köküdür. $\tau(0)$ değerini ve $\tau$'nun sonsuzdaki limitini bulun.
2. @sec:msf-plateau kısmındaki, $\pm c$ yüksekliklerindeki yarıçapı $1$ olan iki halkadan geçen katenoitlerin sayısı hakkındaki iddiaları çıkarın.
3. Yarıçapı $R$ olan iki halka $\ell$ uzaklığındadır. Bir katenoidin bunları ancak $\ell \le 2c^* R \approx 1.3255 \, R$ ise birleştirebileceğini gösterin.
4. $c = c^*$ için iki katenoit çakışır. $a^* = c^*/t^*$ değerinin $a^* = 1/\cosh t^*$ eşitliğini sağladığını gösterin ve bel yarıçapı $a^*$ değerini bulun.
:::

::: exercise exr:msf-graph-equation {level=2}
$h$, $V$ açık kümesi üzerinde pürüzsüz olsun. $p = h_x$, $q = h_y$, $W = \sqrt{1 + p^2 + q^2}$ olsun ve $M$, @eq:msf-minimal-equation denkleminin sol tarafı olsun.

1. $W^3 \big( \partial_x(p/W) + \partial_y(q/W) \big) = M$ olduğunu gösterin.
2. $D$, $\overline D \subseteq V$ olan bir daire olsun. $\psi$ pürüzsüz olsun ve $D$'nin sınırı yakınında $0$ olsun. $J(s) = \iint_D \sqrt{1 + (h_x + s\psi_x)^2 + (h_y + s\psi_y)^2} \, dx \, dy$ olsun. $J'(0) = -\iint_D \psi \operatorname{div}(\nabla h / W) \, dx \, dy$ olduğunu gösterin.
3. Bu tür bütün $\psi$ için $J'(0) = 0$ olmasının, ancak ve ancak $h$'nin $D$ üzerindeki grafiğinin minimal olmasına denk olduğunu çıkarın. @cor:msf-critical ile karşılaştırın: bu alıştırma hangi varyasyonları kullanıyor?
:::

::: exercise exr:msf-catenoid-proof {level=3}
Bu alıştırma, çözümlerin tekliğini kullanmadan @thm:msf-catenoid teoreminin ana adımını ispatlar.

1. $\rho > 0$, bir aralıkta $\rho\rho'' = 1 + \rho'^2$ denklemini çözsün. $\rho/\sqrt{1 + \rho'^2}$ ifadesinin sabit olduğunu gösterin.
2. Sabite $a$ deyin. $a > 0$ olduğunu ve aralıkta $\rho' = \pm\sqrt{\rho^2 - a^2}/a$ olduğunu gösterin.
3. $\rho = a$ eşitliğinin en çok bir noktada sağlandığını gösterin. Bu noktanın her iki yanında değişkenleri ayırın ve bütün aralıkta $\rho = a\cosh((z - b)/a)$ olduğunu gösterin.
4. $z = 0$ düzleminin ve bir katenoidin, ispatın Adım 2'sini kullanmayan bir akıl yürütmeyle, bağlantılı tek bir minimal dönel yüzey olarak birleştirilemeyeceğini gösterin.
:::

::: exercise exr:msf-no-compact-proof {level=3}
Bu alıştırma, @thm:msf-no-compact teoreminin eğrilik yoluyla ispatını verir.

1. $S$ kompakt olsun ve $\mathbf{p}_0 \in S$ noktası orijine en büyük uzaklık olan $R$ uzaklığında olsun. $\mathbf{p}_0$ noktasındaki teğet düzlemin $\mathbf{p}_0$'a dik olduğunu gösterin.
2. $\alpha$, $S$ içinde birim hızlı ve $\alpha(0) = \mathbf{p}_0$ olan bir eğri olsun. $\lVert \alpha(s) \rVert^2 \le R^2$ eşitsizliğini kullanarak $\langle \alpha''(0), \mathbf{p}_0 \rangle \le -1$ olduğunu gösterin.
3. $\mathbf{p}_0$ noktasındaki $N = -\mathbf{p}_0/R$ normali için bütün normal eğriliklerin en az $1/R$ olduğunu ve $K(\mathbf{p}_0) \ge 1/R^2$ olduğunu çıkarın.
4. @prop:msf-nonpositive ile sonuçlandırın.
:::

::: exercise exr:msf-gauss-map-proof {level=3}
$\mathbf{x}$, $(f, g)$ Weierstrass verisine sahip yüzey olsun ve @sec:msf-gauss-map kısmındaki gibi $N = \boldsymbol{\sigma} \circ g$ olsun. Bu alıştırma, asli eğrilikleri kullanmadan @thm:msf-gauss-map-conformal teoremini bu yüzeyler için ispatlar.

1. $(u, v) \mapsto (\operatorname{Re} g, \operatorname{Im} g)$ dönüşümünün bütün uzunlukları $\lvert g' \rvert$ ile çarptığını ve $g' \ne 0$ olan yerlerde açıları koruduğunu gösterin.
2. $N \circ \mathbf{x}$ dönüşümünün, $(u, v)$'nin bir dönüşümü olarak, $2\lvert g' \rvert/(1 + \lvert g \rvert^2)$ çarpanıyla konform olduğunu ve $\mathbf{x}$'in $\lambda$ çarpanıyla konform olduğunu gösterin.
3. $-K$ iki çarpanın oranının karesi olmak üzere @eq:msf-gauss-conformal eşitliğini çıkarın.
4. $N$'nin yönlendirmeyi tersine çevirdiğini gösterin: teğet düzlemin $dN(\mathbf{x}_u)$, $dN(\mathbf{x}_v)$ tabanı, $N$'ye göre $\mathbf{x}_u$, $\mathbf{x}_v$ tabanının tersi yönlendirmeye sahiptir.
:::

::: exercise exr:msf-associate-isometry {level=3}
$\mathbf{x}$, bir açık daire üzerinde izotermal koordinatlı ve @eq:msf-phi sayıları $\phi$ olan minimal bir harita olsun. $\mathbf{x}_t$, @prop:msf-associate-family önermesindeki gibi onun ilişkili ailesi olsun. $\mathbf{x}$'in ikinci temel formunun katsayılarını $e$, $f$, $g$ ile, $\mathbf{x}_t$'nin katsayılarını $e_t$, $f_t$, $g_t$ ile gösterin.

1. $\langle \partial_u \phi, N \rangle = e - if$ olduğunu ve $g = -e$ olduğunu gösterin.
2. $e_t - if_t = e^{it}(e - if)$ olduğunu çıkarın. Eşlenik yüzey için, yani $t = \pi/2$ için, $e_{\pi/2} = f$ ve $f_{\pi/2} = -e$ olduğunu gösterin.
3. $\mathbf{x}$'in eğrilik çizgilerinin eşlenik yüzeyin asimptotik eğrileri olduğunu ve bunun tersini gösterin.
4. Madde 3'ü @eq:ffm-family eşitliğindeki katenoit ve helikoit için kontrol edin: helikoidin hangi eğrileri katenoidin meridyenlerine ve paralellerine karşılık gelir?
:::

::: exercise exr:msf-lagrange-source {level=4 source=lagrange1760}
Lagrange'ın 1760 tarihli denemesinin, verilen bir sınıra sahip en küçük alanlı yüzey üzerine olan kısmını okuyun [@lagrange1760]. Alanı $p = h_x$, $q = h_y$, $W = \sqrt{1 + p^2 + q^2}$ ile $\iint \sqrt{1 + p^2 + q^2} \, dx \, dy$ biçiminde yazar ve alanın kritik olma koşulunu bir diferansiyel form üzerine bir koşul olarak bulur.

1. @exr:msf-graph-equation alıştırmasındaki $\partial_x (p/W) + \partial_y (q/W) = 0$ diverjans biçiminin, $(q \, dx - p \, dy)/W$ formunun kapalı olduğunu söylediğini gösterin. Lagrange'ın metnindeki koşulla karşılaştırın.
2. Lagrange yalnızca düzlemleri bulur. $x > 0$ yarı düzlemi üzerinde $h(x, y) = \arctan(y/x)$ fonksiyonunun @eq:msf-minimal-equation denklemini çözdüğünü gösterin ve grafiğini tanıyın.
3. $h$'nin, orijin çıkarılmış $\mathbb{R}^2$ üzerinde bir çözüme neden genişlemediğini açıklayın ve @thm:msf-bernstein ile karşılaştırın.
:::

::: exercise exr:msf-meusnier-source {level=4 source=meusnier1785}
Meusnier 1785'te katenoidin ve helikoidin minimal olduğunu gösterdi [@meusnier1785]. Katenoit için akıl yürütmesi, profilin eğrilik yarıçapını kullanır.

1. $r = a\cosh(z/a)$ zincir eğrisi için, bir noktadaki eğrilik yarıçapının, o noktadan eksene kadar normal doğrunun doğru parçasının uzunluğuna eşit olduğunu gösterin.
2. Meusnier teoremiyle, yüzeyin paralel doğrultusundaki normal eğriliğinin bu uzunluğun tersi olduğunu açıklayın ve $k_1 = -k_2$ olduğunu çıkarın.
3. $r = \sqrt{x^2 + y^2}$ olmak üzere $h(x, y) = F(r)$ olsun. Grafiğin ancak ve ancak $(rF'/\sqrt{1 + F'^2})' = 0$ ise minimal olduğunu gösterin ve $r > a$ için $F(r) = a\operatorname{arcosh}(r/a)$ olduğunu bulun.
:::

::: exercise exr:msf-douglas-source {level=4 source=douglas1931}
Douglas 1931'de Plateau problemini, alandan daha basit bir fonksiyoneli minimize ederek çözdü [@douglas1931]. Kapalı daireden $\mathbb{R}^3$'e giden bir $\mathbf{x}$ dönüşümü için $D(\mathbf{x}) = \frac12 \iint (\lVert \mathbf{x}_u \rVert^2 + \lVert \mathbf{x}_v \rVert^2) \, du \, dv$ olsun.

1. $A(\mathbf{x}) \le D(\mathbf{x})$ olduğunu ve eşitliğin ancak ve ancak hemen her yerde $E = G$ ve $F = 0$ ise sağlandığını gösterin.
2. Dairenin her konform difeomorfizması $m$ için $D(\mathbf{x} \circ m) = D(\mathbf{x})$ olduğunu, alanın ise bütün difeomorfizmalar için aynı olduğunu gösterin.
3. Douglas çemberin üç noktasının görüntülerini sabitler. Madde 2'deki değişmezliğin neden böyle bir koşulu gerektirdiğini ve her yüzeyin izotermal koordinatları varsa $D$'nin minimize edenlerinin neden izotermal olduğunu açıklayın.
:::

::: exercise exr:msf-costa-source {level=4 source=costa1984}
Costa'nın 1984 tarihli makalesini [@costa1984] ve Jorge ile Meeks'in formülünü [@jorge1983] okuyun. Sonlu toplam eğrilikli tam bir minimal yüzey, $\gamma$ cinsli kompakt bir $\overline M$ yüzeyinden $r$ noktanın, yani uçlarının, çıkarılmasıyla elde edilir. Her ucun $I_j \ge 1$ katlılığı vardır ve kendi kendini kesmeyen bir uç için $I_j = 1$ olur. Jorge ve Meeks şunu ispatlar:
$$ \iint K \, dA = 2\pi \Big( 2 - 2\gamma - \sum_{j=1}^r (I_j + 1) \Big) . $$

1. Formülü düzlem, katenoit ve ucunun katlılığı $3$ olan Enneper yüzeyi için kontrol edin.
2. Kendi kendini kesmeyen bir yüzeyin toplam eğriliğinin $-4\pi(\gamma + r - 1)$ olduğunu gösterin ve @sec:msf-gauss-map kısmını kullanarak Gauss dönüşümünün derecesini bulun.
3. Costa yüzeyinin cinsi $1$'dir ve kendi kendini kesmeyen üç ucu vardır. Toplam eğriliğini ve Gauss dönüşümünün derecesini bulun.
:::

::: exercise exr:msf-relax-compute {level=3 compute=true}
Çerçeve, $[-1, 1]^2$ karesinin sınırı üzerinde $x^2 - y^2$ fonksiyonunun grafiği olsun.

1. Harmonik $x^2 - y^2$ fonksiyonunun bu sınır değerlerine sahip olduğunu ve @eq:msf-minimal-equation denklemini çözmediğini gösterin.
2. `Relax` programını $n = 16$, $32$ ve $64$ ile, içeride $0$'dan başlayarak ve en büyük değişim $10^{-10}$'un altına inene kadar çalıştırın. Sonuç ile $x^2 - y^2$ arasındaki en büyük farkı ve nerede oluştuğunu bulun.
3. Çerçevenin simetrilerini kullanarak minimal grafiğin $h(0, 0) = 0$ ve $h(y, x) = -h(x, y)$ özelliklerine sahip olduğunu gösterin.
4. Madde 2'deki fark $n$ büyürken yakınsar mı? Sonuç, farkların hatası hakkında ne söylüyor?
:::

::: exercise exr:msf-lean {level=2 lean=true}
@thm:msf-catenoid teoreminin ispatı, zincir eğrisinin $\rho\rho'' = 1 + \rho'^2$ denklemini çözdüğünü $\cosh^2 - \sinh^2 = 1$ özdeşliğiyle kontrol eder. Bu özdeşlik Mathlib'de `Real.cosh_sq_sub_sinh_sq` adıyla bulunur. Özdeşliğin ve $\rho'$ formülünün ispatını tamamlayın.

```lean
example (a z : ℝ) (ha : a ≠ 0) :
    a * Real.cosh (z / a) * (Real.cosh (z / a) / a) = 1 + Real.sinh (z / a) ^ 2 ∧
    deriv (fun t => a * Real.cosh (t / a)) z = Real.sinh (z / a) := by
  sorry
```

Birinci kısım, $\rho'' = \cosh(z/a)/a$ olduğundan, açılmış $\rho\rho''$ ifadesidir. Mathlib'de harmonik fonksiyonlar `InnerProductSpace.HarmonicOnNhd` olarak da bulunur. @thm:msf-harmonic teoreminin Mathlib'deki bir ifadesi bunun dışında neye ihtiyaç duyar?
:::

::: lean exr:msf-lean
:::
