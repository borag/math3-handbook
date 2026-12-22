---
title: Alıştırmalar
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/exercises.md
source_hash: "19c9ca06"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lgb-three-right-angles {level=1}
1. Birim küre üzerinde üç dik açılı bir jeodezik üçgen bulun ve onun için @thm:lgb-girard teoremini kontrol edin.
2. $r$ yarıçaplı küre üzerinde üç dik açılı her jeodezik üçgenin alanının $\pi r^2/2$, yani kürenin sekizde biri olduğunu gösterin.
3. Düzlemde ya da $K \le 0$ olan bir yüzeyde üç dik açılı bir jeodezik üçgen olabilir mi?
:::

::: exercise exr:lgb-disc {level=1}
Sınırı saat yönünün tersine dolanılan aşağıdaki basit bölgeler için düzlemde @thm:lgb-gauss-bonnet teoremini kontrol edin.

1. Kenarı $c$ olan bir kare.
2. $x^2 + y^2 \le r^2$, $y \ge 0$ yarım dairesi.
:::

::: exercise exr:lgb-cap-holonomy {level=1}
$r$ yarıçaplı küre üzerinde $C_\rho$, kuzey kutbuna küre boyunca $\rho$ uzaklıktaki noktaların çemberi olsun; $0 < \rho < \pi r$.

1. Kuzey kutbunu çevreleyen kalot solunda kalacak biçimde dolanılan $C_\rho$ için @thm:lgb-holonomy teoremini kullanarak holonomi açısını bulun.
2. Holonomi açısının kalotun alanına oranını bulun ve sonucu @prop:lgb-small-loop ile karşılaştırın.
3. Hangi $\rho$ değerleri için holonomi açısı $2\pi$'nin katıdır?
:::

::: exercise exr:lgb-spherical-area {level=2}
1. $(1, 1, 1)/\sqrt3$, $(1, -1, -1)/\sqrt3$, $(-1, 1, -1)/\sqrt3$ ve $(-1, -1, 1)/\sqrt3$ noktaları bir düzgün dörtyüzlünün köşeleridir. Bu noktaların çiftlerinden geçen büyük çemberler birim küreyi dört eş jeodezik üçgene böler. @thm:lgb-girard teoremini kullanarak bu üçgenlerin açılarını bulun.
2. @thm:lgb-girard teoreminin ispatındaki gibi, iki kenarın teğetlerinden bir köşedeki açıyı bularak 1. maddenin sonucunu kontrol edin.
3. Bir küpün komşu köşe çiftlerinden geçen büyük çemberler birim küreyi altı eş jeodezik dörtgene böler. @thm:lgb-angle-sum teoremini kullanarak bunların açılarını bulun ve sonucu küpün bir köşesinde kontrol edin.
:::

::: exercise exr:lgb-pseudosphere-triangle {level=2}
Bu alıştırma, yarı düzlemde $A = (0, 1.5)$, $B = (0, 4)$ ve $C = (1.5, 2.5)$ alınarak @ex:lgb-pseudosphere-triangle örneğindeki sayıları kontrol eder.

1. Merkezleri $u$ ekseni üzerinde olan, $A$ ile $C$'den ve $B$ ile $C$'den geçen yarım çemberlerin merkezlerini ve yarıçaplarını bulun.
2. Üçgenin açılarının $A$'da $\arctan\frac{18}{25}$, $B$'de $\arctan\frac85$ ve $C$'de iki yarım çemberin yarıçapları arasındaki açı olduğunu gösterin. Bunları derece cinsinden bulun.
3. $\int du/\sqrt{R^2 - (u - c)^2} = \arcsin\big((u - c)/R\big)$ eşitliğini kullanarak üçgenin $\iint dv\,du/v^2$ alanını kapalı biçimde bulun. Bunun $\pi$ eksi açılar toplamı olduğunu kontrol edin.
:::

::: exercise exr:lgb-latitude-region {level=2}
$-\pi/2 < v_0 < \pi/2$ olsun ve dış normalli birim küre üzerinde @ex:lgb-latitude örneğindeki haritayı ve sonuçları kullanın.

1. Doğuya doğru dolanılan $v = v_0$ enleminin, $z \ge \sin v_0$ kalotunun pozitif yönlendirilmiş sınırı olduğunu gösterin. Kalot için @thm:lgb-gauss-bonnet teoremini kontrol edin.
2. Enlemi batıya doğru dolanın. Jeodezik eğriliğinin $-\tan v_0$ olduğunu gösterin ve $z \le \sin v_0$ kalotu için @thm:lgb-gauss-bonnet teoremini kontrol edin.
3. $z \ge \sin v_0$ kalotu, haritanın kaçırdığı kuzey kutbunu içerir. Kalotun basit bölge olduğu bir harita söyleyin.
:::

::: exercise exr:lgb-paris {level=2}
@sec:lgb-holonomy kısmındaki modeli, $23.93$ saatlik yıldız günüyle kullanın.

1. Paris $48.85^\circ$ kuzey enlemindedir. Paris'teki bir Foucault sarkacının salınım düzleminin bir yıldız gününde ve bir saatte döndüğü açıyı ve bir tam dönüş için gereken süreyi bulun.
2. $L = 67$ m uzunluğunda telli bir sarkaç $2\pi\sqrt{L/g}$ periyoduyla salınır; burada $g = 9.81\ \mathrm{m/s^2}$. Periyodu ve Paris'te bir salınım sırasında düzlemin dönüşünü bulun.
3. Düzlemin bir yıldız gününde $90^\circ$ döndüğü enlemleri bulun.
:::

::: exercise exr:lgb-angle-derivative {level=3}
@thm:lgb-angle-derivative teoremini harita kullanmadan ispatlayın. $\mathbf{u} = \mathbf{N} \times \mathbf{v}$ alın; böylece $\mathbf{w} = \cos\varphi\,\mathbf{v} + \sin\varphi\,\mathbf{u}$ ve $\mathbf{N} \times \mathbf{w} = \cos\varphi\,\mathbf{u} - \sin\varphi\,\mathbf{v}$ olur. $\mathbf{w}' \cdot (\mathbf{N} \times \mathbf{w})$ ifadesini hesaplayın ve $\mathbf{u}$, $\mathbf{v}$ ile bunların türevleri arasındaki bağıntıları kullanın.
:::

::: exercise exr:lgb-cylinder-geodesics {level=3}
$\mathbf{x}(u, v) = (\cos u, \sin u, v)$ silindirinde $\boldsymbol{\gamma}_1(t) = \mathbf{x}(0, t)$ ve $c > 0$ için $\boldsymbol{\gamma}_2(t) = \mathbf{x}(t, ct)$ olsun.

1. $\boldsymbol{\gamma}_1$ ve $\boldsymbol{\gamma}_2$'nin $\mathbf{x}(0, 0)$ noktasından geçen ve $\mathbf{x}(0, 2\pi c)$ noktasında yeniden buluşan jeodezikler olduğunu gösterin ve aralarındaki açıları bu iki noktada bulun.
2. Bu noktalar arasındaki iki yayın bir basit bölgeyi sınırladığını varsayın. @thm:lgb-gauss-bonnet teoremi ne söylerdi? Bunun yanlış olduğunu gösterin.
3. @prop:lgb-no-digon ile neden bir çelişki olmadığını açıklayın.
:::

::: exercise exr:lgb-annulus {level=3}
1. $-\pi/2 < v_1 < v_2 < \pi/2$ olsun ve $Z$, birim kürenin $\sin v_1 \le z \le \sin v_2$ kuşağı olsun. Alt çemberini doğuya, üst çemberini batıya doğru dolanın; böylece $Z$ ikisinin de solunda kalır. Şunu gösterin:
$$ \oint_{\partial Z} \kappa_g\,ds + \iint_Z K\,dA = 0 . $$
2. $Z$, iki yayın iki basit bölgeye, $R_1$ ve $R_2$'ye ayırdığı bir yüzey bölgesi olsun; her yay, $Z$'nin dış sınırını iç sınırına bağlasın. @thm:lgb-gauss-bonnet teoremini $R_1$ ve $R_2$'ye uygulayın ve toplayın. Sınır eğrileri pürüzsüzse, $Z$'nin iki sınır eğrisi üzerindeki $\oint \kappa_g\,ds$ integrallerinin ve $\iint_Z K\,dA$ integralinin toplamının $0$ olduğunu gösterin.
:::

::: exercise exr:lgb-holonomy-per-area {level=3}
$\mathbf{x}(u, v) = ((2 + \cos v)\cos u, \ (2 + \cos v)\sin u, \ \sin v)$ simidini ve haritasındaki $Q = [u_0, u_1] \times [v_0, v_1]$ dikdörtgenini kullanın; $v_1 - v_0 < 2\pi$ olsun.

1. @eq:lgb-parallel denklemini $Q$'nun sınırının dört kenarı boyunca integre edin ve holonomi açısının $(u_1 - u_0)(\sin v_1 - \sin v_0)$ olduğunu gösterin. Bu, @sec:lgb-holonomy kısmındaki tablodaki değerdir.
2. $Q$'nun görüntüsünün alanına bölün ve $u_1 \to u_0$, $v_1 \to v_0$ iken limiti bulun. Bunu $K$ ile karşılaştırın.
3. Hemen her noktasında $K \ne 0$ olduğu hâlde sınırının holonomi açısı $0$ olan, $v_0 < v_1$ koşulunu sağlayan bir dikdörtgen bulun.
:::

::: exercise exr:lgb-gauss1827 {level=4 source=gauss1827}
Gauss, 1827 tarihli Disquisitiones adlı eserinin 20. maddesinde [@gauss1827], eğri bir yüzey üzerinde en kısa çizgilerle oluşturulan bir üçgeni inceler. Açılar toplamının iki dik açıyı aşan kısmının, üçgenin integral eğriliğine eşit olduğunu ispatlar. Onun bir bölgenin integral eğriliği, bölgenin Gauss dönüşümü altında yardımcı küre üzerindeki görüntüsünün işaretli alanıdır.

1. @thm:gcv-area-ratio gereğince onun integral eğriliğinin $\iint K\,dA$ olduğunu gösterin.
2. Onun teoremini @thm:lgb-angle-sum teoreminin terimleriyle ifade edin.
3. Gauss, 26. ile 29. maddeler arasında küçük bir jeodezik üçgeni, kenarları aynı olan düzlem üçgenle karşılaştırır; @thm:lgb-legendre teoreminde olduğu gibi. $r$ yarıçaplı küre üzerinde, kenar uzunlukları yaklaşık $\ell$ olan bir üçgenin açı fazlalığının $\ell^2/r^2$ mertebesinde olduğunu gösterin. $6371$ km yarıçaplı bir küre üzerinde üç kenarı $100$ km olan bir üçgenin açı fazlalığını bulun.
:::

::: exercise exr:lgb-bonnet1848 {level=4 source=bonnet1848}
Bonnet, 1848 tarihli makalesinde [@bonnet1848] bir yüzey üzerindeki eğrinin jeodezik eğriliğini tanımlar. Geometrisi bir daire gibi olan, köşesiz kapalı bir eğriyle sınırlanmış bir yüzey parçası alın. Bonnet, sınır boyunca jeodezik eğriliğin integrali ile parçanın integral eğriliğinin toplamının $2\pi$ olduğunu ispatlar.

1. Bunun, pürüzsüz sınırlı bir basit bölge için @thm:lgb-gauss-bonnet teoremi olduğunu gösterin.
2. Jeodezik üçgen için teoremin (@thm:lgb-angle-sum) Bonnet'nin ifadesinden çıktığını gösterin. Üçgenin köşelerini bir haritadaki küçük çember yaylarıyla yuvarlatın ve yayları köşelere doğru küçültün.
3. Bonnet'nin ifadesinin neden parçanın geometrisine ilişkin koşula ihtiyaç duyduğunu, @exr:lgb-annulus alıştırmasındaki küre kuşağı örneğiyle açıklayın.
:::

::: exercise exr:lgb-foucault1851 {level=4 source=foucault1851}
Foucault, 1851 tarihli notunda [@foucault1851] uzun telli ve ağır toplu bir sarkacı anlatır. Bir kutupta salınım düzleminin uzayda sabit kaldığını, Dünya onun altında dönerken düzlemin yere göre bir yıldız gününde bir kez döndüğünü savunur. $v_0$ enleminde ise yere göre dönüşün, Dünya'nın dönüşü çarpı enlemin sinüsü olduğunu belirtir.

1. Onun kutuptaki ifadesinin, $v_0 = \pi/2$ için @prop:lgb-foucault önermesi olduğunu gösterin.
2. Onun $v_0$ enlemindeki ifadesini @prop:lgb-foucault önermesinden türetin.
3. Başka bir argüman, Dünya'nın açısal hızını sarkacın bulunduğu yerde düşey ve yatay bir parçaya ayırır. Düşey parçayı bulun ve salınım düzlemini yere göre yalnızca bu parçanın neden döndürdüğünü açıklayın.
:::

::: exercise exr:lgb-torus-holonomy-compute {level=2 compute=true}
@sec:lgb-holonomy kısmındaki simit ile `examples/G3/holonomy` paketinin `Holonomy`, `Rectangle` ve `Circle` fonksiyonlarını kullanın.

1. $v_0 = 0.5$, $1$, $2$ ve $3$ için $v = v_0$ paralelinin holonomi açısını bulun. Paraleli tek bir `Piece` olarak yazın: $t \mapsto (2\pi t, v_0)$. Sonucu $-2\pi\sin v_0$ ile karşılaştırın ve değeri, $[0, 2\pi] \times [v_0, \pi]$ dikdörtgeni için @exr:lgb-holonomy-per-area alıştırmasındaki hesapla açıklayın.
2. $u = 0$ meridyeninin ve $v = 0$, $v = \pi$ dış ve iç ekvatorlarının holonomi açısını bulun.
3. $(u, v)$ düzleminde $(0, 0.6)$ merkezli $\rho = 0.4$, $0.2$, $0.1$ yarıçaplı çemberler için holonomi açısını görüntünün alanına bölün ve $K = \cos 0.6/(2 + \cos 0.6)$ değerine göre hatayı bulun.
:::

::: exercise exr:lgb-lean {level=2 lean=true}
Düzlemde bir üçgenin dış açıları toplamı $2\pi$'dir; bu, bir üçgen için @eq:lgb-turning denklemidir. İspatı tamamlayın. `EuclideanGeometry.angle_add_angle_add_angle_eq_pi` lemması yardımcı olur.

```lean
open EuclideanGeometry in
example (A B C : EuclideanSpace ℝ (Fin 2)) (hAB : A ≠ B) (hBC : B ≠ C) (hCA : C ≠ A) :
    (Real.pi - ∠ C A B) + (Real.pi - ∠ A B C) + (Real.pi - ∠ B C A) = 2 * Real.pi := by
  sorry
```
:::

::: lean exr:lgb-lean
:::
