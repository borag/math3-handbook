---
title: Alıştırmalar
source: content/G3-curves-and-surfaces/06-gauss-curvature/exercises.md
source_hash: "02cd8966"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:gcv-ellipsoid-vertices {level=1}
$S$, dışa doğru normalli $x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$ elipsoidi olsun.

1. $(0, 0, c)$ yakınında $S$, $h(x, y) = c\sqrt{1 - x^2/a^2 - y^2/b^2}$ fonksiyonunun grafiğidir. $h$'nin orijindeki Hesse matrisini bulun.
2. @prop:gcv-graph ile $(0, 0, c)$ noktasında, sonra da diğer beş tepe noktasında $K$ ve $H$ değerlerini bulun.
:::

::: exercise exr:gcv-hyperbolic-paraboloid {level=1}
$S$, $z = xy$ hiperbolik paraboloidi olsun.

1. Yukarı doğru normal için $K = -1/(1 + x^2 + y^2)^2$ ve $H = -xy/(1 + x^2 + y^2)^{3/2}$ olduğunu gösterin.
2. $S$ üzerinde $\lvert K \rvert$ nerede en büyüktür? Orijinden uzakta $K \to 0$ olduğunu gösterin.
:::

::: exercise exr:gcv-cylinder-mean {level=1}
1. $\mathbf{x}(u, v) = (r\cos u, r\sin u, v)$ haritasını ve @thm:gcv-formulas teoremini kullanarak yarıçapı $r$ olan silindirin $K$ ve $H$ değerlerini bulun.
2. Eliptik silindir $\mathbf{x}(u, v) = (a\cos u, b\sin u, v)$ için $K = 0$'dır. $H = -ab/\big(2(a^2\sin^2 u + b^2\cos^2 u)^{3/2}\big)$ olduğunu gösterin ve $H$'yi elipsin eğriliğiyle ilişkilendirin.
:::

::: exercise exr:gcv-catenoid-helicoid {level=2}
$\mathbf{x}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$ katenoit, $\mathbf{y}(u, w) = (w\cos u, w\sin u, u)$ helikoit olsun.

1. Katenoitte $K = -1/\cosh^4 v$ ve $H = 0$ olduğunu gösterin.
2. Helikoitte $K = -1/(1 + w^2)^2$ ve $H = 0$ olduğunu gösterin.
3. @ex:ffm-catenoid örneğinde $\mathbf{x}(u, v)$ ve $\mathbf{y}(u, \sinh v)$ haritalarının $E$, $F$, $G$ katsayıları aynıdır. $K$'nin $\mathbf{x}(u, v)$ ve $\mathbf{y}(u, \sinh v)$ noktalarında aynı olduğunu gösterin. Bölüm 7 bunu açıklar.
:::

::: exercise exr:gcv-level-set {level=2}
$S$, $S$ üzerinde $\nabla F \ne \mathbf{0}$ olan pürüzsüz bir fonksiyonun $F(x, y, z) = c$ seviye kümesi olsun, @thm:rsf-level-set içindeki gibi. $\operatorname{adj} D^2F$, $F$'nin Hesse matrisinin ek matrisi, yani kofaktör matrisinin devriği olsun.

1. Eksenleri, $F_z > 0$ olmak üzere $\nabla F(\mathbf{p}) = (0, 0, F_z)$ olacak biçimde döndürün. $\mathbf{p}$ yakınında $S$, bir $z = h(x, y)$ grafiğidir. Orada $h_x = h_y = 0$ olduğunu ve $h_{xx} = -F_{xx}/F_z$, $h_{xy} = -F_{xy}/F_z$, $h_{yy} = -F_{yy}/F_z$ olduğunu gösterin.
2. Şunu çıkarın:
$$ K = \frac{\nabla F^{\mathsf T}\,(\operatorname{adj} D^2F)\,\nabla F}{\lVert \nabla F \rVert^4} , $$
ve iki tarafın da eksenlerin dönmesiyle değişmediğini açıklayın. Gauss bu formülü [@gauss1827] eserinin 9. maddesinde bulmuştur.
3. Formülü $F = x^2/a^2 + y^2/b^2 + z^2/c^2$ elipsoidine uygulayın ve @exr:gmap-ellipsoid-compute içindeki $K = 1/\big(a^2b^2c^2\,(x^2/a^4 + y^2/b^4 + z^2/c^4)^2\big)$ formülünü ispatlayın.
:::

::: exercise exr:gcv-torus-regions {level=2}
$T$, $A > R > 0$ için @eq:gmap-torus ile verilen simit olsun.

1. $T$ üzerinde $K$'nin en büyük ve en küçük değerini ve bu değerlerin alındığı noktaları bulun.
2. $T$'nin ancak ve ancak $A \le 2R$ ise $H = 0$ olan bir noktası bulunduğunu gösterin ve bu noktaları bulun.
3. $T$'nin $0 \le v \le \pi/2$ bölgesinin, her $A$ ve $R$ için toplam eğriliğinin $2\pi$ olduğunu gösterin.
:::

::: exercise exr:gcv-revolution-flat {level=2}
@prop:gcv-revolution önermesini kullanın.

1. Her noktada $K = 0$ olan bütün dönel yüzeyleri bulun. Her birinin bir düzlemin, bir silindirin ya da bir koninin parçası olduğunu gösterin.
2. Bir koninin her noktada $H \ne 0$ olduğunu gösterin.
3. @eq:gcv-revolution-total ile bir koninin her $a \le v \le b$ parçasının toplam eğriliğinin $0$ olduğunu gösterin.
:::

::: exercise exr:gcv-polyhedron-corners {level=2}
1. Bir küpün her köşesinin açı eksikliğinin $\pi/2$, düzgün bir dörtyüzlünün her köşesinin açı eksikliğinin $\pi$ olduğunu gösterin.
2. Bir üçgen prizmanın yüzleri iki eşkenar üçgen ve üç karedir. Altı köşesinin açı eksikliklerini bulun.
3. Üç durumun hepsinde, bütün köşelerdeki açı eksikliklerinin toplamını bulun.
:::

::: exercise exr:gcv-area-ratio-proof {level=3}
Bu alıştırma @thm:gcv-area-ratio teoremini tamamlar.

1. @thm:gmap-weingarten ile $\mathbf{N}_u$ ve $\mathbf{N}_v$ vektörlerini $\mathbf{x}_u$, $\mathbf{x}_v$ tabanında yazın ve $\mathbf{N}_u \times \mathbf{N}_v$ vektörünü hesaplayın. Bu, @lem:gcv-normal-cross için ikinci bir ispat verir.
2. $S^2$ üzerindeki bir bölgenin alanına, $\mathbf{N}$ yönlendirmeyi koruyorsa $+$, tersine çeviriyorsa $-$ işareti verin. İşaretli alanların oranının $K(\mathbf{p})$'ye yakınsadığını gösterin.
3. $K(\mathbf{p}) = 0$ olsun. $\frac{1}{A(R_n)}\iint_{Q_n} \lVert \mathbf{N}_u \times \mathbf{N}_v \rVert\,du\,dv \to 0$ olduğunu gösterin.
:::

::: exercise exr:gcv-local-shape-proof {level=3}
Bu alıştırma, $S$'yi bir grafik yapmadan @thm:gcv-local-shape teoremini ispatlar. $\mathbf{x}$, $\mathbf{x}(u_0, v_0) = \mathbf{p}$ olan bir harita olsun ve $f(u, v) = \langle \mathbf{x}(u, v) - \mathbf{p}, \mathbf{N}(\mathbf{p}) \rangle$, teğet düzlemin üzerindeki yükseklik olsun.

1. $(u_0, v_0)$ noktasının $f$'nin bir kritik noktası olduğunu ve $f$'nin orada Hesse matrisinin @eq:gmap-matrix içindeki $B$ matrisi olduğunu gösterin.
2. $\det B = K(\mathbf{p})\,(EG - F^2)$ olduğunu ve $K(\mathbf{p}) > 0$ iken $e$'nin işaretinin $H(\mathbf{p})$'nin işareti olduğunu gösterin.
3. @thm:gcv-local-shape teoremini @thm:second-derivative-test-rn teoreminden çıkarın.
:::

::: exercise exr:gcv-total-at-least {level=3}
$S$, her noktada $K > 0$ olan kompakt, bağlantılı ve yönlendirilmiş bir yüzey olsun.

1. Gauss dönüşümünün her noktada yerel difeomorfizma olduğunu gösterin.
2. $\mathbf{N}(S)$ kümesinin $S^2$ içinde hem açık hem kapalı olduğunu gösterin ve $\mathbf{N}(S) = S^2$ olduğunu çıkarın.
3. $S$'yi, her birinde $\mathbf{N}$'nin birebir olduğu sonlu sayıda parçaya kesin. $\iint_S K\,dA \ge 4\pi$ olduğunu çıkarın.
4. $z = x^2 + y^2$ paraboloidinin her noktada $K > 0$ olduğunu ve toplam eğriliğinin $2\pi$ olduğunu gösterin. İspatın hangi adımı bu yüzey için bozulur?
:::

::: exercise exr:gcv-steiner-polyhedron {level=3}
$P$, hacmi $V$ ve yüzey alanı $A$ olan dışbükey bir çokyüzlü olsun ve $P_t$, $P$'ye uzaklığı en çok $t$ olan noktalar kümesi olsun.

1. $P_t$'nin, $P$ ile üç türden parçanın birleşimi olduğunu gösterin. Bunlar, her yüzde yüksekliği $t$ olan bir prizma, her ayrıtta bir silindir kaması ve her köşede bir yuvar parçasıdır.
2. $e$ ayrıtının uzunluğu $\ell_e$, iki yüzlü açısı $\beta_e$ olsun. $e$ üzerindeki kamanın hacminin $\frac12 \ell_e(\pi - \beta_e)\,t^2$ olduğunu gösterin.
3. Köşelerdeki yuvar parçalarının birleşip tek bir yuvar oluşturduğunu gösterin. Şunu çıkarın:
$$ \operatorname{vol}(P_t) = V + At + \frac{t^2}{2}\sum_e \ell_e(\pi - \beta_e) + \frac{4\pi}{3}t^3 . $$
4. Birim küp için $\operatorname{vol}(P_t)$ değerini bulun ve katsayıları @eq:gcv-steiner-volume ile karşılaştırın.
:::

::: exercise exr:gcv-gauss1827 {level=4 source=gauss1827}
Gauss, 1827 tarihli Disquisitiones'inin [@gauss1827] 6. maddesinde, bir bölgenin integral eğriliğini küre üzerindeki karşılık gelen şeklin alanı olarak tanımlar. Bir noktadaki eğrilik ölçüsü, karşılık gelen küçük elemanların alanlarının oranıdır. Küre üzerindeki şeklin konumu benzerse pozitif, ters ise negatiftir. 7. maddede, $z = z(x, y)$ yüzeyi için $k = (TV - U^2)/(1 + t^2 + u^2)^2$ bulur; burada $t = \partial z/\partial x$, $u = \partial z/\partial y$, $T$, $U$, $V$ ise $z$'nin ikinci türevleridir. 8. maddede eksenleri, $\Omega$ ikinciden yüksek dereceli olmak üzere $z = \frac12 Tx^2 + \frac12 Vy^2 + \Omega$ olacak biçimde döndürür.

1. Gauss'un 7. maddedeki $k$ değerinin @prop:gcv-graph içindeki $K$ olduğunu gösterin.
2. 6\. maddedeki işaret kuralının, @lem:gcv-normal-cross sonrasındaki işaret kuralı olduğunu gösterin. İşaret, normalin yüzeyin hangi tarafından çizildiğine neden bağlı değildir?
3. 8\. maddedeki eksenlerde, $1/T$ ve $1/V$ değerlerinin $xz$ ve $yz$ düzlemlerindeki normal kesitlerin yarıçapları olduğunu gösterin. $k = TV$ değerinin asli eğriliklerin çarpımı olduğunu gösterin.
:::

::: exercise exr:gcv-steiner1840 {level=4 source=steiner1840}
Steiner, 14 Mayıs 1840'ta Berlin Akademisi'nde okunan “Über parallele Flächen” yazısında [@steiner1840], yarıçapı $h$ olan bir topu $A$ dışbükey çokyüzlüsü üzerinde yuvarlar. Topun merkezi, düzlem yüzeylerden, ayrıtlar boyunca silindir parçalarından ve köşelerde küre parçalarından oluşan $B$ paralel yüzeyini çizer. $B = A + hk + h^2e$ bulur. Burada $k$, ayrıtların kendi dış açılarıyla çarpımlarının toplamı, $e$ ise köşe eğriliklerinin toplamıdır. Asli yarıçapları $r$ ve $r_1$ olan pürüzsüz bir yüzey için $B$'nin alan elemanını $a\,(1 + h/r)(1 + h/r_1)$ biçiminde yazar. Burada $a$, $A$'nın alan elemanıdır.

1. Steiner'in alan elemanının, $k_1 = -1/r$ ve $k_2 = -1/r_1$ olmak üzere, dışa doğru normalli dışbükey bir yüzey için @eq:gcv-parallel-area olduğunu gösterin.
2. Birim küp için $k$ ve $e$ değerlerini bulun ve $B = A + hk + h^2e$ eşitliğini @exr:gcv-steiner-polyhedron içindeki hacmin türeviyle kontrol edin.
3. Steiner, Gauss'un toplam eğrilik adını yalnızca $\iint a/(rr_1)$ için, yani köşe kısmı $e$ için verdiğini gözlemler. Minimal bir yüzeyde $r_1 = -r$ olduğundan $k = 0$'dır. O zaman $B = A + h^2\iint K\,dA \le A$ olduğunu ve $h$ ile $-h$ uzaklıklarındaki paralel yüzeylerin alanlarının eşit olduğunu gösterin.
:::

::: exercise exr:gcv-meyer2003 {level=4 source=meyer2003}
Meyer, Desbrun, Schröder ve Barr [@meyer2003], kotanjant formülünü bir köşe çevresindeki üçgenlerin alanının gradyanı olarak türetir. Ayrık Gauss eğriliğini, $2\pi$ ile köşedeki açıların toplamının farkının bir alana bölümü olarak tanımlarlar. Geniş açısı olmayan bir üçgen için, $PQR$ üçgeninde $P$ köşesinin Voronoi hücresinin alanını alırlar. Bu alan $\frac18\big( \lVert PR \rVert^2\cot\angle Q + \lVert PQ \rVert^2\cot\angle R \big)$ değerindedir.

1. Geniş açısı olmayan bir üçgenin üç köşesinin Voronoi hücrelerinin üçgeni doldurduğunu gösterin. Bunun için, $\alpha$, $\beta$, $\gamma$ açılarının karşısındaki kenarları $a$, $b$, $c$ olan bir üçgen için $a^2\cot\alpha + b^2\cot\beta + c^2\cot\gamma = 4\,\mathrm{alan}$ olduğunu ispatlayın.
2. Eşkenar bir üçgende bir köşenin Voronoi alanının, @alg:gcv-discrete içindeki gibi üçgen alanının üçte biri olduğunu gösterin.
3. Düzgün bir yirmiyüzlü birim küreye içten çizilmiştir. Bir köşedeki açı eksikliğini ve $D_i/A_i$ değerini bulun ve $K = 1$ ile karşılaştırın. Açı eksikliklerinin toplamını bulun.
:::

::: exercise exr:gcv-torus-mesh-compute {level=2 compute=true}
`examples/G3/mesh` paketinin `Torus` ve `Curvatures` fonksiyonlarını $A = 2$, $R = 0.8$ ve $n \times n/2$ noktalı ızgaralarla kullanın.

1. Düzenli ağlar için @sec:gcv-discrete içindeki tabloyu yeniden üretin ve simidin hangi çemberinde $K$ hatasının en büyük olduğunu bulun.
2. Köşegenlerinin yönü değişen ağlarda, dört üçgenli köşelerde ve sekiz üçgenli köşelerde $K$'deki en büyük hatayı bulun.
3. Köşegenlerinin yönü değişen ağlarda $D_i/A_i$ yerine $(D_i + D_j)/(A_i + A_j)$ kullanın. Burada $j$, $u$ yönündeki sonraki köşedir. $n = 32$, $64$, $128$ için en büyük hatayı bulun ve sonucu açıklayın.
:::

::: exercise exr:gcv-lean {level=2 lean=true}
@eq:gcv-parallel-area içindeki çarpan $I - tW$ matrisinin determinantıdır ve asli eğrilikler $H \pm \sqrt{H^2 - K}$ değerleridir. Matris özdeşliğinin ve iki kökün çarpımının ispatını tamamlayın. `Matrix.det_fin_two`, `Matrix.trace_fin_two`, `Matrix.det_fin_two_of` ve `Real.sq_sqrt` lemmaları yardımcı olur.

```lean
example (a b c d t H K : ℝ) (hK : K ≤ H ^ 2) :
    Matrix.det (1 - t • !![a, b; c, d])
        = 1 - t * Matrix.trace !![a, b; c, d] + t ^ 2 * Matrix.det !![a, b; c, d] ∧
      (H + Real.sqrt (H ^ 2 - K)) * (H - Real.sqrt (H ^ 2 - K)) = K := by
  sorry
```
:::

::: lean exr:gcv-lean
:::
