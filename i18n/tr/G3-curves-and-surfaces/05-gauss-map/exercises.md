---
title: Alıştırmalar
source: content/G3-curves-and-surfaces/05-gauss-map/exercises.md
source_hash: "11358ca8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:gmap-cylinder {level=1}
$C$, $x^2 + y^2 = r^2$ silindiri olsun ve dışa doğru normal alınsın.

1. Gauss dönüşümünün $\mathbf{N}(x, y, z) = (x/r, y/r, 0)$ olduğunu ve görüntüsünün $S^2$'nin ekvatoru olduğunu gösterin.
2. $d\mathbf{N}_{\mathbf{p}}$ dönüşümünü $T_{\mathbf{p}}C$ içindeki $(-y, x, 0)/r$ ve $(0, 0, 1)$ vektörleri üzerinde bulun ve rankının $1$ olduğunu gösterin.
3. Asli eğrilikleri ve doğrultuları bulun. Ayrıca paralelle $\theta$ açısı yapan doğrultudaki normal eğriliği bulun.
:::

::: exercise exr:gmap-graph {level=1}
$h$, $\mathbb{R}^2$'nin bir açık kümesinde pürüzsüz bir fonksiyon olsun ve $\mathbf{x}(u, v) = (u, v, h(u, v))$, $w = \sqrt{1 + h_u^2 + h_v^2}$ olsun.

1. Haritanın normalinin $\mathbf{N} = (-h_u, -h_v, 1)/w$ olduğunu ve $e = h_{uu}/w$, $f = h_{uv}/w$, $g = h_{vv}/w$ olduğunu gösterin.
2. @eq:gmap-det-trace bağıntısını kullanarak $k_1 k_2 = (h_{uu}h_{vv} - h_{uv}^2)/w^4$ olduğunu gösterin.
3. $\nabla h = \mathbf{0}$ olan bir noktada $B$ matrisinin, @prop:gmap-height içindeki gibi, $h$'nin [[hessian-matrix|Hesse matrisi]] olduğunu gösterin.
:::

::: exercise exr:gmap-sphere-radius {level=1}
$S$, $\mathbf{c}$ merkezli ve $r$ yarıçaplı küre olsun ve dışa doğru normal alınsın.

1. $\mathbf{N}(\mathbf{p}) = (\mathbf{p} - \mathbf{c})/r$ ve $W_{\mathbf{p}} = -\frac{1}{r}\,\mathrm{id}$ olduğunu, ayrıca her noktanın $k_1 = k_2 = -1/r$ olan bir göbek noktası olduğunu gösterin.
2. $S$ üzerindeki her eğrinin eğriliğinin her noktada $\kappa \ge 1/r$ olduğunu gösterin. $S$ üzerindeki hangi çemberlerde $\kappa = 1/r$ olur?
:::

::: exercise exr:gmap-torus-meridian {level=2}
$T$, @eq:gmap-torus ile verilen simit olsun ve dışa doğru normal alınsın.

1. $u = u_0$ meridyeni $R$ yarıçaplı bir çemberdir. Asal normalini $\mathbf{n}$ ve $\mathbf{n}$ ile $\mathbf{N}$ arasındaki $\theta$ açısını bulun, normal eğriliğinin $-1/R$ olduğunu gösterin.
2. $v = v_0$ paraleli, yarıçapı $A + R\cos v_0$ olan bir çemberdir. @eq:gmap-kn bağıntısını kullanarak normal eğriliğinin $-\cos v_0/(A + R\cos v_0)$ olduğunu gösterin ve sonucu @eq:gmap-torus ile karşılaştırın.
3. Hangi paraleller asimptotik eğridir?
:::

::: exercise exr:gmap-hyperbolic-paraboloid {level=2}
$S$, $z = x^2 - y^2$ hiperbolik paraboloidi olsun.

1. Orijindeki asli eğrilikleri ve asimptotik doğrultuları bulun.
2. @eq:gmap-asymptotic-equation bağıntısını kullanarak $S$'nin asimptotik eğrilerinin, üzerlerinde $x - y$ ya da $x + y$ sabit olan eğriler olduğunu gösterin.
3. Bu eğrilerin doğru olduğunu gösterin. $S$'nin her noktasından $S$ üzerinde yatan iki doğru geçer.
:::

::: exercise exr:gmap-all-parabolic {level=2}
1. $h$, $h'' \ne 0$ olan tek değişkenli pürüzsüz bir fonksiyon olsun. $\mathbf{x}(u, v) = (u, v, h(u))$ yüzeyinin bütün noktalarının parabolik olduğunu gösterin.
2. $C$, $\mathbf{x}(u, v) = v\,(\cos u, \sin u, 1)$, $v > 0$ konisi olsun. $\mathbf{N} = (\cos u, \sin u, -1)/\sqrt{2}$, $e = -v/\sqrt2$ ve $f = g = 0$ olduğunu, ayrıca $C$'nin bütün noktalarının parabolik olduğunu gösterin.
3. Her iki yüzeyde de asimptotik eğrileri bulun.
:::

::: exercise exr:gmap-meusnier-circle {level=2}
$S$, dışa doğru normalli birim küre olsun, $\mathbf{p} \in S$ olsun ve $\mathbf{T}$, $\mathbf{p}$'de birim bir teğet vektör olsun.

1. $\mathbf{p} + t\mathbf{T}$ doğrusundan geçen ve $\mathbf{N}(\mathbf{p})$ ile $\theta < \pi/2$ açısı yapan bir düzlem alın. Meusnier teoremini kullanarak bu düzlemin $S$'yi $\cos\theta$ yarıçaplı bir çember boyunca kestiğini gösterin.
2. Sonucu, $S$'nin merkezinin düzleme olan uzaklığıyla kontrol edin.
3. $\varphi$ enlem çemberi için $\kappa$, $\mathbf{n}$ ve $\theta$ değerlerini bulun ve $\kappa\cos\theta = -1$ olduğunu kontrol edin.
:::

::: exercise exr:gmap-revolution-lines {level=2}
$S$, @ex:gmap-revolution içindeki dönel yüzey olsun.

1. Meridyenlerin ve paralellerin eğrilik çizgisi olduğunu gösterin.
2. Bir paralelin ancak ve ancak profilin teğeti yatay olduğu, yani $\psi' = 0$ olduğu yerde asimptotik eğri olduğunu gösterin.
3. Bir meridyenin bir aralıkta ancak ve ancak profil orada bir doğru parçasıysa asimptotik eğri olduğunu gösterin.
:::

::: exercise exr:gmap-umbilical-proof {level=3}
@thm:gmap-umbilical teoremini şu adımlarla ispatlayın.

1. $\mathbf{x}$, bağlantılı bir $U$ tanım kümesinde bir harita olsun. $U$ üzerinde bir $\lambda$ pürüzsüz fonksiyonu için $\mathbf{N}_u = -\lambda\,\mathbf{x}_u$ ve $\mathbf{N}_v = -\lambda\,\mathbf{x}_v$ olduğunu gösterin.
2. Birinci denklemin $v$'ye, ikincinin $u$'ya göre türevini alın ve $\lambda_v\,\mathbf{x}_u = \lambda_u\,\mathbf{x}_v$ eşitliğini çıkarın. $\lambda$'nın $U$ üzerinde sabit olduğu sonucuna varın.
3. $\lambda = 0$ ise $\mathbf{x}(U)$'nun bir düzlemde, $\lambda \ne 0$ ise $\mathbf{x} + \mathbf{N}/\lambda$ sabit noktası etrafındaki $1/\lvert\lambda\rvert$ yarıçaplı bir kürede yattığını gösterin.
4. $\lvert k_1 \rvert$ değerinin $S$'nin tamamında sabit olduğunu gösterin. Bu değer $0$ değilse, $\mathbf{p} + \mathbf{N}(\mathbf{p})/k_1(\mathbf{p})$ merkezinin bütün noktalarda aynı olduğunu gösterin ve ispatı bitirin.
:::

::: exercise exr:gmap-rodrigues-proof {level=3}
1. @thm:gmap-rodrigues teoremini ispatlayın.
2. $\boldsymbol{\alpha}$, üzerinde asli eğrilik $k$'nin sabit ve $k \ne 0$ olduğu bir eğrilik çizgisi olsun. $\boldsymbol{\alpha}$'nın $1/\lvert k \rvert$ yarıçaplı bir küre üzerinde yattığını gösterin.
3. $\boldsymbol{\alpha}$, $S$ üzerinde $(\mathbf{N} \circ \boldsymbol{\alpha})' \ne \mathbf{0}$ olan regüler bir eğri olsun. $\boldsymbol{\alpha}'(t) + s\,(\mathbf{N} \circ \boldsymbol{\alpha})'(t) = \mathbf{0}$ olacak şekilde bir $s$ sayısının ancak ve ancak $\boldsymbol{\alpha}'(t)$ bir asli doğrultuysa var olduğunu gösterin. Bu durumda $\boldsymbol{\alpha}(t + h) + s\,\mathbf{N}(\boldsymbol{\alpha}(t + h))$ ve $\boldsymbol{\alpha}(t) + s\,\mathbf{N}(\boldsymbol{\alpha}(t))$ noktalarının farkının $O(h^2)$ olduğunu, yani yakın noktalardaki normal doğruların birinci mertebeden kesiştiğini çıkarın.
:::

::: exercise exr:gmap-joachimsthal {level=3}
$S_1$ ve $S_2$, regüler bir $\boldsymbol{\alpha}$ eğrisi boyunca kesişen yönlendirilmiş yüzeyler olsun ve $\boldsymbol{\alpha}$'nın her noktasında $\mathbf{N}_1$ ve $\mathbf{N}_2$ normalleri doğrusal bağımsız olsun.

1. $\boldsymbol{\alpha}$'nın $S_1$'in bir eğrilik çizgisi olduğunu varsayın. $\boldsymbol{\alpha}$'nın ancak ve ancak $\langle \mathbf{N}_1, \mathbf{N}_2 \rangle$ değeri $\boldsymbol{\alpha}$ boyunca sabitse $S_2$'nin bir eğrilik çizgisi olduğunu gösterin. Bu, Joachimsthal teoremidir.
2. Bir yüzeyin bir düzlemle ya da bir küreyle sabit açıyla kesiştiği eğrinin, yüzeyin bir eğrilik çizgisi olduğunu çıkarın.
3. Madde 2'yi kullanarak bir dönel yüzeyin paralellerinin eğrilik çizgisi olduğunun ikinci bir ispatını verin.
:::

::: exercise exr:gmap-ellipsoid-umbilics {level=3}
$S$, $a > b > c > 0$ için $F(x, y, z) = x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$ elipsoidi olsun ve dışa doğru normal $\mathbf{N} = \nabla F/\lVert \nabla F \rVert$ olsun.

1. $\boldsymbol{\alpha}$, $S$ üzerinde $\boldsymbol{\alpha}(0) = \mathbf{p}$ ve $\boldsymbol{\alpha}'(0) = \mathbf{w}$ olan bir eğri olsun. $F(\boldsymbol{\alpha}(t)) = 1$ eşitliğinin iki kez türevini alın ve $Q(\mathbf{w}) = w_1^2/a^2 + w_2^2/b^2 + w_3^2/c^2$ için $II_{\mathbf{p}}(\mathbf{w}) = -2Q(\mathbf{w})/\lVert \nabla F(\mathbf{p}) \rVert$ olduğunu gösterin.
2. $\mathbf{p}$'nin ancak ve ancak bir $\mu$ sayısı için $T_{\mathbf{p}}S$ üzerinde $Q = \mu\,\lVert \mathbf{w} \rVert^2$ ise göbek noktası olduğunu gösterin. Rayleigh bölümünü kullanarak bu durumda $\mu = 1/b^2$ olduğunu gösterin.
3. $Q(\mathbf{w}) - \lVert \mathbf{w} \rVert^2/b^2$ ifadesinin sıfır olduğu noktaların kümesinin $y$ ekseninden geçen iki düzlemin birleşimi olduğunu gösterin. $S$'nin göbek noktalarının şu dört nokta olduğunu çıkarın:
$$ \Big( \pm a\sqrt{\frac{a^2 - b^2}{a^2 - c^2}}, \ 0, \ \pm c\sqrt{\frac{b^2 - c^2}{a^2 - c^2}} \Big) . $$
:::

::: exercise exr:gmap-euler1767 {level=4 source=euler1767b}
Euler, Berlin Akademisi'nin 1760 yılı bildirilerinde yer alan ve 1767'de basılan “Recherches sur la courbure des surfaces” adlı incelemesinde [@euler1767b] bir yüzeyi, bir noktadaki normalinden geçen düzlemlerle keser. §23'te, $\phi$ açısındaki kesitin $r$ yarıçapının $1/r = L + M\cos 2\phi + N\sin 2\phi$ biçiminde olduğunu bulur. §25'te üç kesitin bütün öbürlerini belirlediğini gözlemler. Üçüncü Réflexion'da en büyük ve en küçük eğrilikli kesitlerin dik olduğunu söyler. Altıncıda, $f$ en büyük ve $g$ en küçük yarıçap olmak üzere $r = 2fg/(f + g + (f - g)\cos 2\phi)$ yazar.

1. $\mathbf{u}_1$, $\mathbf{u}_2$, $T_{\mathbf{p}}S$'nin, $II$'nin matrisinin $\begin{pmatrix} \ell & m \\ m & n \end{pmatrix}$ olduğu bir ortonormal tabanı olsun. $k_n(\cos\phi\,\mathbf{u}_1 + \sin\phi\,\mathbf{u}_2) = L + M\cos 2\phi + N\sin 2\phi$ olduğunu gösterin ve $L$, $M$, $N$'yi bulun.
2. $(M, N) \ne (0, 0)$ olduğunda en büyük ve en küçük değerlerin birbirine dik iki doğrultuda olduğunu gösterin. Altıncı Réflexion'daki Euler formülünün, $k_1 > k_2 > 0$ için $f = 1/k_2$ ve $g = 1/k_1$ ile @eq:gmap-euler olduğunu gösterin.
3. $0^\circ$, $60^\circ$, $120^\circ$ açılarındaki üç normal kesitin eğrilikleri $c_0$, $c_1$, $c_2$ olsun. $L$, $M$ ve $N$'yi bunlar cinsinden bulun.
:::

::: exercise exr:gmap-meusnier1785 {level=4 source=meusnier1785}
Meusnier, “Mémoire sur la courbure des surfaces” adlı incelemesini Şubat 1776'da Paris Akademisi'nde okudu ve inceleme 1785'te basıldı [@meusnier1785]. 18. maddede bir yüzeyin eğik bir düzlemle kesitini, aynı teğetten geçen normal kesitle karşılaştırır. $R = R'\sin\omega$ bulur. Burada $R$ ve $R'$ iki kesitin eğrilik yarıçapları, $\omega$ ise eğik düzlemle teğet düzlem arasındaki açıdır.

1. $\sin\omega = \lvert\cos\theta\rvert$ olduğunu gösterin; burada $\theta$, $\mathbf{n}$ ile $\mathbf{N}$ arasındaki açıdır. Meusnier'in formülünü @thm:gmap-meusnier teoreminden çıkarın.
2. $x^2 + y^2 = r^2$ silindirinin bir paralelinin teğetinden geçen bir düzlem, teğet düzlemle $\omega$ açısı yapsın. Bu düzlemin silindiri yarı eksenleri $r$ ve $r/\sin\omega$ olan bir elips boyunca kestiğini gösterin. Bir elipsin büyük ekseninin ucundaki eğriliğini kullanarak Meusnier'in formülünü kontrol edin.
3. Meusnier ayrıca, iki asli yarıçapı her noktada eşit olan tek yüzeyin küre olduğunu gösterir. Bu, bu bölümdeki hangi sonuçtur ve ifade hangi durumu dışarıda bırakır?
:::

::: exercise exr:gmap-dupin1813 {level=4 source=dupin1813}
Dupin, 1813 tarihli Développements de géométrie adlı eserinde [@dupin1813] göstergeyi tanıtır. Bir normal kesitin eğrilik yarıçapının, göstergenin o doğrultudaki çapının karesiyle orantılı olduğunu gözlemler. İki teğet, göstergenin eşlenik çapları boyunca uzanıyorsa onlara eşlenik der. İki eşlenik teğet boyunca eğrilik yarıçaplarının toplamının her zaman aynı olduğunu bulur. Bu alıştırmada $\langle W\mathbf{w}_1, \mathbf{w}_2 \rangle = 0$ ise $\mathbf{w}_1, \mathbf{w}_2 \in T_{\mathbf{p}}S$ vektörleri eşleniktir.

1. @prop:gmap-dupin önermesini kullanarak $1/\lvert k_n(\mathbf{T}) \rvert$ eğrilik yarıçapının, $\mathbf{0}$'dan göstergeye $\mathbf{T}$ doğrultusundaki uzaklığın karesi olduğunu gösterin.
2. Asli doğrultuların eşlenik olduğunu ve hiperbolik bir noktada her asimptotik doğrultunun kendisine eşlenik olduğunu gösterin.
3. $\mathbf{p}$, $k_1, k_2 > 0$ olan eliptik bir nokta olsun ve $\mathbf{w}_1$, $\mathbf{w}_2$ eşlenik birim vektörler olsun. $1/k_n(\mathbf{w}_1) + 1/k_n(\mathbf{w}_2) = 1/k_1 + 1/k_2$ olduğunu gösterin.
:::

::: exercise exr:gmap-ellipsoid-compute {level=2 compute=true}
Yarı eksenleri $a = 3$, $b = 2$, $c = 1$ olan elipsoit için `examples/G3/surface` paketinin `Ellipsoid` ve `Principal` fonksiyonlarını kullanın. $(0, 2\pi) \times (-\pi/2, \pi/2)$ üzerindeki bir ızgaranın $400 \times 200$ orta noktasını ve $h = 10^{-4}$ adımını alın.

1. $k_1 k_2$ değerini, bütün ızgara noktalarında $K = 1/\big(a^2b^2c^2\,(x^2/a^4 + y^2/b^4 + z^2/c^4)^2\big)$ ile karşılaştırın. Bu formülü Bölüm 6 ispatlar.
2. $k_1 - k_2$ değerinin en küçük olduğu ızgara noktasını bulun ve onu @exr:gmap-ellipsoid-umbilics içindeki göbek noktalarıyla karşılaştırın.
3. Izgarada $k_2$'nin en küçük ve $k_1$'in en büyük değerini bulun. Bu limit değerleri, eksenlerin uçlarındaki normal kesitlerle açıklayın.
:::

::: exercise exr:gmap-lean {level=2 lean=true}
Asli eğrilikler gerçektir, çünkü simetrik bir $2 \times 2$ matrisin diskriminantı negatif değildir. Euler formülü gereğince iki dik doğrultudaki normal eğrilikler toplamı $k_1 + k_2$ eder. Her iki olgunun ispatını tamamlayın. `Matrix.trace_fin_two_of`, `Matrix.det_fin_two_of`, `Real.cos_add_pi_div_two` ve `Real.sin_add_pi_div_two` lemmaları yardımcı olur.

```lean
example (a b c k₁ k₂ θ : ℝ) :
    0 ≤ (Matrix.trace !![a, b; b, c]) ^ 2 - 4 * Matrix.det !![a, b; b, c] ∧
      (k₁ * Real.cos θ ^ 2 + k₂ * Real.sin θ ^ 2)
        + (k₁ * Real.cos (θ + Real.pi / 2) ^ 2 + k₂ * Real.sin (θ + Real.pi / 2) ^ 2) = k₁ + k₂ := by
  sorry
```
:::

::: lean exr:gmap-lean
:::
