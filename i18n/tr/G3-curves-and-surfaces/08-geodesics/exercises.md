---
title: Alıştırmalar
source: content/G3-curves-and-surfaces/08-geodesics/exercises.md
source_hash: "4593bb9f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:geo-sphere-equations {level=1}
$\mathbf{x}(u, v) = (\cos v\cos u, \cos v\sin u, \sin v)$, @ex:geo-transport-latitude içindeki birim kürenin haritası olsun.

1. @eq:geo-equations denklemini bu haritada yazın.
2. $(t, 0)$ ekvatorunun ve $(u_0, t)$ meridyeninin bu denklemleri sağladığını gösterin.
3. İlk denklemin $(u'\cos^2 v)' = 0$ dediğini gösterin. Bu, @sec:geo-clairaut içindeki hangi bağıntıdır?
:::

::: exercise exr:geo-torus-kg {level=1}
$\mathbf{x}(u, v) = ((A + R\cos v)\cos u, (A + R\cos v)\sin u, R\sin v)$, $A > R > 0$ olmak üzere simidin haritası ve bu haritanın normali olsun.

1. $v = v_0$ paralelinin $\kappa_g$ değerini bulmak için @eq:geo-kg-lines denklemini kullanın.
2. Hangi paraleller jeodeziktir?
3. $v = v_0$ paraleli yarıçapı $A + R\cos v_0$ olan bir çemberdir. Üzerindeki $\lvert k_n \rvert$ değerini bulmak için @eq:geo-split denklemini kullanın ve simidin asli eğrilikleriyle karşılaştırın.
:::

::: exercise exr:geo-cylinder-transport {level=1}
$\mathbf{x}(u, z) = (\cos u, \sin u, z)$ silindirin haritası olsun.

1. Bu haritanın sekiz Christoffel sembolünün hepsinin sıfır olduğunu gösterin.
2. Haritadaki herhangi bir eğri boyunca $a\,\mathbf{x}_u + b\,\mathbf{x}_z$ teğet alanının ancak ve ancak $a$ ile $b$ sabitse paralel olduğunu gösterin. $z = 0$ çemberi boyunca bir tur taşımanın her vektörü kendisine geri getirdiğini sonuçlandırın.
3. $(\cos t, \sin t, t)$ helisi boyunca teğet alanının paralel olduğunu ve $\mathbf{x}_z$ alanının da paralel olduğunu gösterin.
:::

::: exercise exr:geo-helix {level=2}
$x^2 + y^2 = 1$ silindiri üzerinde $\mathbf{p} = (1, 0, 0)$ ve $\mathbf{q} = (1, 0, h)$ olsun, $h > 0$.

1. $\boldsymbol{\gamma}(0) = \mathbf{p}$ ve $\boldsymbol{\gamma}(1) = \mathbf{q}$ olan $\boldsymbol{\gamma} \colon [0, 1] \to S$ jeodeziklerinin, $k \in \mathbb{Z}$ için $\boldsymbol{\gamma}_k(t) = (\cos 2\pi kt, \sin 2\pi kt, ht)$ eğrileri olduğunu göstermek için @prop:geo-cylinder önermesini kullanın. Uzunluklarını bulun.
2. @thm:gpc-lifting gereğince her $(\cos u(t), \sin u(t), z(t))$ eğrisinin sürekli bir $u$ açı fonksiyonu vardır. Bunu kullanarak $\mathbf{p}$ noktasından $\mathbf{q}$ noktasına giden her parçalı pürüzsüz eğrinin uzunluğunun en az $h$ olduğunu gösterin. $\boldsymbol{\gamma}_k$ jeodeziklerinden hangileri en kısa eğrilerdir?
3. $\mathbf{q}' = (-1, 0, h)$ olsun. $\mathbf{p}$ noktasından $\mathbf{q}'$ noktasına $[0, 1]$ üzerindeki jeodezikleri ve bunların en kısasını bulun. $\mathbf{p}$ ile $\mathbf{q}'$ noktalarını kaç tane en kısa eğri birleştirir?
:::

::: exercise exr:geo-holonomy {level=2}
Birim küre üzerinde $\mathbf{n} = (0, 0, 1)$, $\mathbf{a} = (1, 0, 0)$ ve $\mathbf{b} = (0, 1, 0)$ olsun. Bu köşelere sahip $T$ jeodezik üçgeni, her biri $\pi/2$ uzunluğunda üç büyük çember yayına ve üç dik açıya sahiptir.

1. Bir jeodezik boyunca teğet alanı paraleldir. Bir jeodezik boyunca paralel taşımanın vektör ile teğet arasındaki açıyı koruduğunu göstermek için @thm:geo-transport-isometry teoremini kullanın.
2. $\mathbf{n}$ noktasındaki $(1, 0, 0)$ vektörünü önce $\mathbf{n}$ ile $\mathbf{a}$ arasındaki yay boyunca, sonra $\mathbf{a}$ ile $\mathbf{b}$ arasındaki yay boyunca, sonra $\mathbf{b}$ ile $\mathbf{n}$ arasındaki yay boyunca taşıyın. Sonucun $(0, 1, 0)$ olduğunu gösterin.
3. Vektör hangi açıyla dönmüştür? Bunu $T$'nin alanıyla karşılaştırın.
:::

::: exercise exr:geo-cone-clairaut {level=2}
$0 < \alpha < \pi/2$ olsun ve $\mathbf{x}(u, v) = (v\sin\alpha\cos u, v\sin\alpha\sin u, v\cos\alpha)$, $v > 0$, yarı açısı $\alpha$ olan, @exr:ffm-cone içindeki koni olsun.

1. @eq:geo-clairaut-integral denklemini bu koni için yazın. Birim hızlı ve koninin doğrularından biri olmayan bir jeodeziğin $c \ne 0$ olduğunu ve tepe noktasından en az $\lvert c \rvert/\sin\alpha$ uzaklıkta kaldığını gösterin.
2. $\psi = u\sin\alpha$ olsun. Metriğin $dv^2 + v^2\,d\psi^2$ biçimine, yani kutupsal koordinatlardaki düzlem metriğine dönüştüğünü gösterin. Koninin doğrularından biri olmayan her jeodeziğin, $\psi_0$ ve $d > 0$ sabitleri için $v\cos(\psi - \psi_0) = d$ eşitliğini ve $\lvert \psi - \psi_0 \rvert < \pi/2$ koşulunu sağladığını sonuçlandırın.
3. Madde 2'deki jeodeziğin ancak ve ancak $\sin\alpha < 1/2$ ise kendisiyle kesiştiğini gösterin. Kendisiyle kaç kez kesişir?
:::

::: exercise exr:geo-energy-length {level=2}
$\boldsymbol{\alpha} \colon [a, b] \to S$ parçalı pürüzsüz olsun.

1. $L(\boldsymbol{\alpha})^2 \le 2(b - a)\,\mathcal{E}(\boldsymbol{\alpha})$ eşitsizliğini ispatlayın. Eşitlik ancak ve ancak $\boldsymbol{\alpha}$ sabit hızlıysa geçerlidir.
2. $\boldsymbol{\alpha}$, parçaları regüler olan ve $\mathbf{p}$ noktasından $\mathbf{q}$ noktasına giden parçalı pürüzsüz $[a, b] \to S$ eğrileri arasında en küçük enerjiye sahip olsun. Sabit hızlı olduğunu ve bu eğrilerin en kısası olduğunu gösterin. Böyle her eğrinin $[a, b]$ üzerinde sabit hızlı ve regüler parçalı bir yeniden parametrizasyonu olduğunu kullanabilirsiniz.
3. Tersine, $\boldsymbol{\alpha}$, $[a, b]$ üzerinde sabit hızlı ve $\mathbf{p}$ noktasından $\mathbf{q}$ noktasına giden en kısa bir eğri olsun. Madde 2'deki eğriler arasında en küçük enerjiye sahip olduğunu gösterin.
:::

::: exercise exr:geo-half-plane {level=2}
$v > 0$ yarı düzleminde $E = G = 1/v^2$ ve $F = 0$ olsun; bu, @ex:egr-half-plane içindeki soyut yüzeydir. Jeodezikleri, bu metrik için @eq:geo-geodesic denkleminin çözümleridir.

1. @eq:geo-equations denklemini yazmak için @exr:egr-half-plane-symbols alıştırmasındaki sembolleri kullanın. $(u_0, e^t)$ eğrisinin birim hızlı bir jeodezik olduğunu gösterin.
2. $u'/v^2$ ifadesinin her jeodezik boyunca sabit olduğunu gösterin.
3. $a \in \mathbb{R}$ ve $R > 0$ için $(a + R\tanh t, R/\cosh t)$ eğrisinin birim hızlı bir jeodezik olduğunu ve izinin merkezi $u$ ekseni üzerinde olan bir yarım çember olduğunu gösterin. @thm:geo-existence teoremiyle her jeodeziğin dikey bir yarı doğru ya da böyle bir yarım çember üzerinde ilerlediğini sonuçlandırın.
:::

::: exercise exr:geo-area-proof {level=3}
$A(r)$, $\exp_{\mathbf{p}}(B_r(\mathbf{0}))$ jeodezik diskinin alanı olsun; burada $r$, disk $\mathbf{p}$ noktasının bir normal komşuluğunda kalacak kadar küçüktür.

1. $A(r) = \int_0^{2\pi}\!\int_0^r g(\rho, \theta)\,d\rho\,d\theta$ olduğunu gösterin; $g$, @thm:geo-jacobi-polar içindeki gibidir. Kutupsal haritanın dışarıda bıraktığı ışının alanı değiştirmediğini açıklayın.
2. $A(r) = \pi r^2 - \frac{\pi}{12}K(\mathbf{p})\,r^4 + O(r^5)$ olduğunu göstermek için @eq:geo-g-taylor denklemini kullanın. $A'(r)$ ifadesini @eq:geo-circumference ile karşılaştırın.
3. Birim kürede $A(r) = 2\pi(1 - \cos r)$ olur. Madde 2'deki formülü bununla kontrol edin.
:::

::: exercise exr:geo-clairaut-region {level=3}
$\boldsymbol{\gamma}$, @sec:geo-clairaut içindeki gibi bir dönel yüzey üzerinde, Clairaut sabiti $c$ olan birim hızlı bir jeodezik olsun.

1. $\boldsymbol{\gamma}$ boyunca $\varphi \ge \lvert c \rvert$ olduğunu ve $\varphi = \lvert c \rvert$ olan her noktada $\boldsymbol{\gamma}$ eğrisinin paralele teğet olduğunu gösterin.
2. $S$, $\mathbf{x}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$ katenoidi olsun. $G v'^2 = 1 - c^2/\cosh^2 v$ olduğunu gösterin. $\lvert c \rvert < 1$ için $v$'nin monoton olduğunu ve $t \to \pm\infty$ iken $v(t) \to \pm\infty$ olduğunu, ya da bunun tersinin geçerli olduğunu gösterin.
3. $\lvert c \rvert > 1$ için jeodeziğin $v = 0$ boynunu geçmediğini ve $v'$ ifadesinin işaretini tek bir kez değiştirdiğini gösterin. $\lvert c \rvert = 1$ için ne olur?
:::

::: exercise exr:geo-sphere-shortest {level=3}
$\mathbf{p}$ ve $\mathbf{q}$, $\langle \mathbf{p}, \mathbf{q} \rangle = \cos r$, $0 < r < \pi$ olan birim küre noktaları olsun ve $\boldsymbol{\alpha} \colon [a, b] \to S$, $\mathbf{p}$ noktasından $\mathbf{q}$ noktasına giden parçalı pürüzsüz bir eğri olsun. $\psi(t) = \arccos\langle \boldsymbol{\alpha}(t), \mathbf{p} \rangle$ olsun.

1. $0 < \psi < \pi$ olan yerde, $\mathbf{p}$ vektörüne ortogonal bir $\mathbf{e}(t)$ birim vektörüyle $\boldsymbol{\alpha} = \cos\psi\,\mathbf{p} + \sin\psi\,\mathbf{e}$ yazın. $\lVert \boldsymbol{\alpha}' \rVert^2 = \psi'^2 + \sin^2\psi\,\lVert \mathbf{e}' \rVert^2$ olduğunu gösterin.
2. $L(\boldsymbol{\alpha}) \ge r$ olduğunu sonuçlandırın. $\psi = 0$ ya da $\psi = \pi$ olan anlara dikkat edin.
3. $L(\boldsymbol{\alpha}) = r$ eşitliğinin yalnızca $\boldsymbol{\alpha}$ eğrisi $\mathbf{p}$ ve $\mathbf{q}$ noktalarından geçen büyük çemberin kısa yayı boyunca bir kez ilerlediğinde geçerli olduğunu gösterin. $r = \pi$ için ne değişir?
:::

::: exercise exr:geo-clairaut1733 {level=4 source=clairaut1733}
Aralık 1733'te Paris Akademisi'nde okunan bir bildiride [@clairaut1733] Clairaut, Cassini'nin Dünya üzerinde Paris meridyenine dik olarak çizdiği eğriyi inceledi. Ölçmecilerin yönteminin, ardışık kenarları ve önceki kenarın uzantısı her zaman yüzeye dik bir düzlemde bulunan bir eğri çizdiğini gösterdi. Eğrinin, noktaları arasındaki en kısa çizgi olduğu sonucuna vardı. Bu eğride, meridyenle yapılan açıyla birlikte @thm:geo-clairaut bağıntısı ortaya çıkar.

1. Birim hızlı, $\kappa \ne 0$ olan ve oskülatör düzlemleri yüzeyin normalini içeren bir eğrinin jeodezik olduğunu göstermek için @prop:geo-principal-normal önermesini ve @eq:geo-split denklemini kullanın.
2. $\psi$, bir dönel yüzey üzerindeki birim hızlı bir jeodezik ile meridyen arasındaki açı olsun. $0 \le \theta \le \pi/2$ iken @eq:geo-clairaut-integral denkleminin $r\sin\psi = c$ olduğunu gösterin.
3. $S$, $a > b > 0$ olmak üzere $(a\cos v\cos u, a\cos v\sin u, b\sin v)$ sferoidi olsun. $v_0 \in (0, \pi/2)$ enleminde meridyene dik olan çizgi, orada $\mathbf{x}_u$ yönünde başlayan jeodeziktir. $-v_0$ ve $v_0$ enlemleri arasında kaldığını ve ekvatoru, ekvatorla $v_0$ açısı yaparak kestiğini gösterin.
:::

::: exercise exr:geo-gauss1827 {level=4 source=gauss1827}
Gauss, Disquisitiones'in 15. maddesinde [@gauss1827] şunu ispatlar. Eğri bir yüzey üzerinde aynı noktadan eşit uzunlukta sonsuz sayıda en kısa çizgi çizilirse, uçlarını birleştiren çizgi her birine diktir. Hesap içermeyen bir ispat da ekler. $AB$ ve $AB'$, $A$ noktasında küçük bir açı yapan, aynı uzunlukta en kısa çizgiler olsun ve $BB'$ ile $BA$ arasındaki $B$ açısı $\pi/2 - \omega$ olsun, $\omega > 0$. $BA$ üzerinde $BC = BB'/\sin\omega$ olacak şekilde $C$ noktasını alın ve küçük $BB'C$ üçgenini düzlemsel sayın.

1. Gauss'un teoreminin @thm:geo-gauss-lemma teoreminin bir parçası olduğunu gösterin.
2. Bu verilerle bir düzlem $BB'C$ üçgeninde $CB' = BC\cos\omega$ olduğunu gösterin. $A$ noktasından $C$ noktasına ve oradan $B'$ noktasına giden yolun uzunluğunun $AB' - BC(1 - \cos\omega)$ olduğunu, bunun da bir çelişki olduğunu sonuçlandırın. Hangi adım tam değildir ve argüman küçük üçgenler için neden yine de ikna edicidir?
3. Gauss, 19. maddede metriği $dp^2 + m^2\,dq^2$ biçiminde yazar; burada $p$, bir noktadan çıkan en kısa çizgiler boyunca uzunluk, $q$ ise bu çizgilerin o noktadaki açısıdır. $p = 0$ iken $m = 0$ ve $\partial m/\partial p = 1$ olmak üzere eğrilik ölçüsünü $k = -\frac{1}{m}\frac{\partial^2 m}{\partial p^2}$ bulur. Bunu @thm:geo-jacobi-polar ile karşılaştırın ve $\int_0^P k\,m\,dp = 1 - \frac{\partial m}{\partial p}(P, q)$ olduğunu gösterin. Gauss bu integrali 20. maddede bir jeodezik üçgenin eğriliği için kullanır ve Bölüm 9 bunu daha ileri götürür.
:::

::: exercise exr:geo-bertrand1848 {level=4 source=bertrand1848}
1848'de Bertrand, $K$ eğriliğinin içsel olduğunu gösteren kısa bir ispat verdi [@bertrand1848]. Kısa bir ipin bir ucunu yüzeyin bir $O$ noktasına sabitler ve ipi yüzeyde gergin tutarak döndürür. Öbür uç, yüzey bükülürken uzunluğu değişmeyen bir eğri çizer ve bu uzunluğu hesaplar. Diguet [@diguet1848] ve Puiseux [@puiseux1848] aynı ciltte başka ispatlar verdi. $k_1$, $k_2$, $O$ noktasındaki asli eğrilikler olsun, $\omega$, birinci asli doğrultuyla yapılan açı olsun ve $s$ ipin uzunluğu olsun. $s^4$ mertebesindeki terimleri ihmal edin.

1. $\omega$ yönündeki radyal jeodeziğin $O$ noktasındaki eğriliği $\lvert k_n(\omega) \rvert$ olur; Euler formülü @thm:gmap-euler gereğince $k_n(\omega) = k_1\cos^2\omega + k_2\sin^2\omega$ değerindedir. Nedenini açıklayın. Eğrinin $O$ noktasındaki teğet düzleme izdüşümünün kutupsal yarıçapının $\rho(\omega) = s - k_n(\omega)^2 s^3/6$ olduğunu gösterin.
2. Eğri, teğet düzlemin $h(\omega) = k_n(\omega)s^2/2$ yüksekliğinde bulunur. Uzunluğunun $\int_0^{2\pi} \big( \rho + h_\omega^2/(2s) \big)\,d\omega = 2\pi s - \frac{\pi}{3}k_1k_2\,s^3$ olduğunu gösterin.
3. Birim kürede eğri, uzunluğu $2\pi\sin s$ olan bir çemberdir. @eq:geo-circumference denklemindeki $\frac{3}{\pi}(2\pi s - C(s))/s^3$ tahmininin orada $s^2/20 + O(s^4)$ hatasına sahip olduğunu gösterin.
:::

::: exercise exr:geo-shooting-compute {level=2 compute=true}
@sec:geo-numeric içindeki gibi, $A = 2$, $R = 0.8$ simidi ve haritada $\mathbf{p} = (0, 0.3)$ ile $\mathbf{q} = (1.5, 2.0)$ noktalarıyla, `examples/G3/geodesic` paketindeki `TorusSymbols`, `Shoot` ve `Geodesic` fonksiyonlarını kullanın.

1. Haritanın $(1.5, 2.0 - 2\pi)$ ve $(1.5 - 2\pi, 2.0)$ noktaları, simit üzerinde $\mathbf{q}$ ile aynı noktayı verir. $\mathbf{p}$ noktasından her birine, $\mathbf{w}$ tahmini hedef eksi $\mathbf{p}$ olacak şekilde ve $400$ adımla atış yapın. Newton yönteminin adımlarını, $\mathbf{w}$ değerini ve jeodeziğin uzunluğunu bildirin.
2. $\mathbf{q}$ hedefi ve $(1.5, 1.7)$ tahmini için $\mathbf{w}$ değerini $n = 25, 50, 100, 200, 400$ adımla hesaplayın ve $n = 800$ için bulunan değerle karşılaştırın. $n$ iki katına çıkınca hatanın $16$'ya yakın bir çarpanla düştüğünü gösterin. Neden?
3. Testteki jeodezik boyunca başlangıçta @eq:geo-clairaut-integral denklemindeki Clairaut sabitini hesaplayın ve `Geodesic` fonksiyonunun döndürdüğü noktalarda sabit kaldığını kontrol edin.
:::

::: exercise exr:geo-lean {level=2 lean=true}
Paralel bir alanın uzunluğunun sabit olduğunun ispatı $\langle \mathbf{w}, \mathbf{w} \rangle' = 2\langle \mathbf{w}', \mathbf{w} \rangle$ eşitliğini kullanır ve @thm:geo-transport-isometry teoreminin ispatı aynı kuralı iki alan için kullanır. Türevleri bilinen $\mathbb{R}^3$ içindeki eğriler için iki ispatı Lean'de tamamlayın. `HasDerivAt.inner`, `is_const_of_deriv_eq_zero`, `real_inner_self_eq_norm_sq` ve `sq_eq_sq₀` lemmaları yardımcı olur.

```lean
example (v a : ℝ → EuclideanSpace ℝ (Fin 3)) (hv : ∀ t, HasDerivAt v (a t) t)
    (h : ∀ t, inner ℝ (v t) (a t) = 0) (s t : ℝ) : ‖v s‖ = ‖v t‖ := by
  sorry

example (v w a b : ℝ → EuclideanSpace ℝ (Fin 3)) (hv : ∀ t, HasDerivAt v (a t) t)
    (hw : ∀ t, HasDerivAt w (b t) t) (h : ∀ t, inner ℝ (a t) (w t) + inner ℝ (v t) (b t) = 0)
    (s t : ℝ) : inner ℝ (v s) (w s) = inner ℝ (v t) (w t) := by
  sorry
```
:::

::: lean exr:geo-lean
:::
