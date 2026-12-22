---
title: İzotermal koordinatlar
source: content/G3-curves-and-surfaces/11-minimal-surfaces/03-msf-isothermal.md
source_hash: "161310ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İzotermal koordinatlarda ortalama eğrilik bir Laplace operatörüdür. Bu kısım, izotermal koordinatlarda verilen bir yüzeyin, ancak ve ancak üç koordinat fonksiyonu harmonik olduğunda minimal olduğunu ispatlar. Her minimal yüzeyin izotermal koordinatları olduğunu da ispatlar. Bu, @thm:ffm-isothermal-existence teoreminin Bölüm 4'te açık bırakılan durumudur. Ayrıca hiçbir kompakt yüzeyin minimal olmadığı sonucunu çıkarır.

## Haritanın Laplace operatörü

$\mathbf{x}$ izotermal koordinatlara sahip olsun (@def:ffm-isothermal), yani $E = G = \lambda^2$ ve $F = 0$ olsun, burada $\lambda > 0$. $\mathbb{R}^3$'e giden bir $\mathbf{x}$ dönüşümü için $\Delta\mathbf{x} = \mathbf{x}_{uu} + \mathbf{x}_{vv}$ yazarız. Bu, her koordinatın [[laplacian|Laplace operatörü]]dür.

::: theorem thm:msf-harmonic (Minimal yüzeyler ve harmonik fonksiyonlar)
$\mathbf{x} \colon U \to \mathbb{R}^3$ izotermal koordinatlara sahip bir parametrizasyon olsun, $E = G = \lambda^2$ ve $F = 0$ olsun. O zaman
$$ \mathbf{x}_{uu} + \mathbf{x}_{vv} = 2\lambda^2 H N . $$ {#eq:msf-laplace}
Dolayısıyla $\mathbf{x}$, ancak ve ancak üç koordinat fonksiyonu [[harmonic-function|harmonik]] olduğunda minimaldir.
:::

::: proof
$\langle \mathbf{x}_u, \mathbf{x}_u \rangle = \langle \mathbf{x}_v, \mathbf{x}_v \rangle$ eşitliğinin $u$'ya göre, $\langle \mathbf{x}_u, \mathbf{x}_v \rangle = 0$ eşitliğinin $v$'ye göre türevini alın:
$$ \langle \mathbf{x}_{uu}, \mathbf{x}_u \rangle = \langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle , \qquad \langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle + \langle \mathbf{x}_u, \mathbf{x}_{vv} \rangle = 0 . $$
Bu ikisi birlikte $\langle \mathbf{x}_{uu} + \mathbf{x}_{vv}, \mathbf{x}_u \rangle = 0$ verir. Aynı biçimde $\langle \mathbf{x}_{uu} + \mathbf{x}_{vv}, \mathbf{x}_v \rangle = 0$ olur. Yani $\Delta\mathbf{x}$, $N$'nin bir katıdır ve bu kat $\langle \Delta\mathbf{x}, N \rangle = e + g$ değeridir. $E = G = \lambda^2$ ve $F = 0$ olduğunda @eq:msf-mean, $H = (e + g)/(2\lambda^2)$ olduğunu söyler. Bu da @eq:msf-laplace eşitliğini verir. $\lambda \ne 0$ olduğundan $H = 0$ ancak ve ancak $\Delta\mathbf{x} = \mathbf{0}$ ise geçerlidir.
:::

::: lean thm:msf-harmonic
:::

Teorem, Enneper yüzeyinin minimal olduğunun ikinci bir ispatını verir: koordinatları $u - u^3/3 + uv^2$, $v - v^3/3 + vu^2$ ve $u^2 - v^2$ harmoniktir. Ayrıca @prop:ffm-helicoid-catenoid önermesindeki hikâyenin ikinci kısmını da verir.

::: example ex:msf-family (Katenoit ve helikoit ailesi)
@eq:ffm-family ile verilen $\mathbf{x}_t = \cos t \, \mathbf{c} + \sin t \, \mathbf{h}$ yüzeyleri için $E = G = \cosh^2 v$ ve $F = 0$ olur, yani bu yüzeyler izotermaldir. Helikoidin koordinatları harmoniktir:
$$ \Delta(\sinh v\sin u) = -\sinh v\sin u + \sinh v\sin u = 0 , \qquad \Delta(-\sinh v\cos u) = 0 , \qquad \Delta u = 0 . $$
$\mathbf{c}$ katenoidinin koordinatları da harmoniktir (@exr:msf-catenoid-harmonic), çünkü katenoit minimaldir. Böylece her $\mathbf{x}_t$ yüzeyinin koordinatları harmoniktir ve @thm:msf-harmonic gereğince ailenin her yüzeyi minimaldir. Ailenin kökeni @sec:msf-weierstrass kısmında açıklanır.
:::

## Minimal bir yüzeyde izotermal koordinatlar

Bölüm 4, @thm:ffm-isothermal-existence teoremini ispatsız verdi. Minimal bir yüzey için ispat açık biçimde yapılabilir: yeni koordinatlar, minimal yüzey denkleminin kapalı yaptığı iki alanın iki potansiyelinden gelir.

::: theorem thm:msf-isothermal (Minimal yüzeylerde izotermal koordinatlar)
Minimal bir yüzeyin her noktası, izotermal koordinatlara sahip bir parametrizasyonun görüntüsü içinde yer alır.
:::

::: proof
**Adım 1: bir grafik.** $\mathbf{p} \in S$ olsun. $\mathbb{R}^3$'ün bir dönmesi $H$'yi ve izotermal koordinatları korur. Bu yüzden @prop:rsf-local-graph gereğince $\mathbf{p}$'nin $S$ içindeki bir komşuluğunu, açık bir $B$ diski üzerinde tanımlı pürüzsüz bir $h$ fonksiyonunun grafiği olarak alabiliriz. $p = h_x$, $q = h_y$, $W = \sqrt{1 + p^2 + q^2}$ yazın ve $M$, @eq:msf-minimal-equation denkleminin sol tarafı olsun. @prop:msf-minimal-equation gereğince $B$ üzerinde $M = 0$ olur.

**Adım 2: iki kapalı alan.** $r = h_{xx}$, $s = h_{xy}$ ve $t = h_{yy}$ ile zincir kuralı şunu verir:
$$ \frac{\partial}{\partial y} \frac{1 + p^2}{W} - \frac{\partial}{\partial x} \frac{pq}{W} = \frac{ps - qr}{W} - \frac{(1 + p^2)(ps + qt) - pq(pr + qs)}{W^3} = -\frac{qM}{W^3} . $$ {#eq:msf-closed}
İkinci eşitlik için $(ps - qr)(1 + p^2 + q^2)$ çarpımını açın ve terimleri toplayın. Aynı biçimde
$$ \frac{\partial}{\partial y} \frac{pq}{W} - \frac{\partial}{\partial x} \frac{1 + q^2}{W} = \frac{pM}{W^3} . $$
$M = 0$ olduğundan $\big( (1 + p^2)/W, \, pq/W \big)$ ve $\big( pq/W, \, (1 + q^2)/W \big)$ alanları $B$ diski üzerinde kapalıdır. @thm:poincare-lemma gereğince bunların $F_1$ ve $F_2$ potansiyelleri vardır:
$$ \nabla F_1 = \Big( \frac{1 + p^2}{W}, \ \frac{pq}{W} \Big) , \qquad \nabla F_2 = \Big( \frac{pq}{W}, \ \frac{1 + q^2}{W} \Big) . $$

**Adım 3: yeni koordinatlar.** $\boldsymbol{\psi}(x, y) = (x + F_1, \ y + F_2)$ olsun. $\mathbf{y}(x, y) = (x, y, h)$ grafik haritasının birinci temel form matrisi şudur:
$$ g = \begin{pmatrix} 1 + p^2 & pq \\ pq & 1 + q^2 \end{pmatrix} , \qquad \det g = W^2 , \qquad \operatorname{tr} g = 2 + p^2 + q^2 , $$
Adım 2 ise $D\boldsymbol{\psi} = I + g/W$ olduğunu söyler. Determinantı $2 + (2 + p^2 + q^2)/W > 0$ olur. @thm:inverse-function gereğince $\boldsymbol{\psi}$, $\mathbf{p}$'nin altındaki noktanın bir $B'$ komşuluğunu açık bir $V$ kümesi üzerine birebir dönüştürür ve tersi pürüzsüzdür.

**Adım 4: birinci temel form.** $V$ üzerindeki $\mathbf{z} = \mathbf{y} \circ \boldsymbol{\psi}^{-1}$ haritasının matrisi, @eq:ffm-change gereğince $P = (D\boldsymbol{\psi})^{-1}$ ile $P^{\mathsf T} g P$ olur. $g$ ve $D\boldsymbol{\psi} = (W I + g)/W$ matrisleri simetriktir ve değişmelidir, bu yüzden bu matris $W^2 g \, (WI + g)^{-2}$ olur. Cayley ve Hamilton teoremi gereğince $g^2 = (\operatorname{tr} g) \, g - W^2 I$ olduğundan
$$ (WI + g)^2 = W^2 I + 2Wg + g^2 = (2W + \operatorname{tr} g) \, g . $$
Dolayısıyla $W^2 g \, (WI + g)^{-2} = \dfrac{W^2}{2W + \operatorname{tr} g} \, I$ olur. Yani $\mathbf{z}$ için $E = G = W^2/(2W + 2 + p^2 + q^2)$ ve $F = 0$ olur.
:::

Katenoit ve helikoit için izotermal haritalar açık biçimde bilinir. İspat, Scherk yüzeyi gibi grafik olarak verilen yüzeyler için ve bir sonraki teorem için önemlidir.

## Kompakt minimal yüzey yoktur

::: theorem thm:msf-no-compact (Kompakt minimal yüzey yoktur)
$\mathbb{R}^3$ içinde kompakt bir minimal yüzey yoktur.
:::

::: proof
$S$ kompakt ve minimal olsun. $S$ üzerindeki sürekli $\lVert \mathbf{p} \rVert^2$ fonksiyonu en büyük değerini bir $\mathbf{p}_0$ noktasında alır. @thm:msf-isothermal gereğince $\mathbf{x}(w_0) = \mathbf{p}_0$ olacak biçimde izotermal bir $\mathbf{x} \colon V \to S$ haritası vardır. $V$ üzerindeki $\ell = \langle \mathbf{x}, \mathbf{x} \rangle$ fonksiyonunun $w_0$ noktasında yerel maksimumu vardır. @thm:msf-harmonic gereğince $\Delta\mathbf{x} = \mathbf{0}$ olduğundan
$$ \Delta \ell = 2\lVert \mathbf{x}_u \rVert^2 + 2\lVert \mathbf{x}_v \rVert^2 + 2\langle \mathbf{x}, \Delta\mathbf{x} \rangle = 4\lambda^2 > 0 . $$
Bu, @prop:hder-no-interior-max ile çelişir.
:::

Bölüm 6 farklı bir ispat verdi (@cor:gcv-no-compact-minimal): kompakt bir yüzeyin $K > 0$ olan eliptik bir noktası vardır, oysa minimal bir yüzeyde $K \le 0$ olur (@prop:msf-nonpositive). Yukarıdaki ispat daha fazlasını gösterir. Minimal bir yüzeyin bir parçası bir küreye içeriden değemez, bu yüzden sınır eğrisi olan kompakt bir parça, sınırını içeren ve orijin merkezli en küçük yuvarın içinde kalır.

::: check chk:msf-isothermal
1. @eq:rsf-stereo-inverse ile verilen küre haritası için $\Delta\mathbf{x}$ değerini bulun ve @eq:msf-laplace ile karşılaştırın.
2. @thm:msf-isothermal teoreminin ispatındaki Adım 3'te $h$ sabit olduğunda $\boldsymbol{\psi}$ dönüşümünü bulun.
3. @thm:msf-no-compact ispatı küre için neden başarısız olur?
:::
