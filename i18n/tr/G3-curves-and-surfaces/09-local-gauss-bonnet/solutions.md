---
title: Çözümler
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/solutions.md
source_hash: "4e7dd155"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lgb-angles
1. $\mathbf{x}_r = (\cos\theta, \sin\theta, 0)$ ve $\mathbf{x}_\theta = (-r\sin\theta, r\cos\theta, 0)$ olduğundan $E = 1$, $F = 0$, $G = r^2$ olur ve haritanın normali $(0, 0, 1)$'dir. O zaman $\mathbf{e}_1 = (\cos\theta, \sin\theta, 0)$ ve $\mathbf{e}_2 = (-\sin\theta, \cos\theta, 0)$ bulunur. $F = 0$ iken @eq:lgb-ab gereğince $a = -E_\theta/(2r) = 0$ ve $b = G_r/(2r) = 1$ elde edilir.
2. Çemberi $r = r_0$, $\theta = s/r_0$ olarak dolaşın. Teğeti $\mathbf{e}_2$'dir, bu yüzden $\varphi = \pi/2$ sabittir ve @eq:lgb-kappa-g gereğince $\kappa_g = 0 + 0 + b\,\frac{d\theta}{ds} = 1/r_0$ bulunur.
3. İki işaret birbirini götürdüğü için $(-\mathbf{w})' \cdot (\mathbf{N} \times (-\mathbf{w})) = \mathbf{w}' \cdot (\mathbf{N} \times \mathbf{w})$ olur.
:::

::: answer chk:lgb-simple-regions
1. Her köşede teğet sağa dik açı kadar döner, bu yüzden her dış açı $-\pi/2$'dir. Kenarlar düzdür, bu yüzden @eq:lgb-turning eşitliğinin sol tarafı $4 \cdot (-\pi/2) = -2\pi$ olur. Saat yönündeki bir eğrinin dönme indeksi $-1$'dir.
2. Ekvator, kuzey ve güney yarım küreyi sınırlar. Her birinde bir kutup vardır ve harita iki kutbu da kaçırır. Bu yüzden hiçbir yarım küre, haritanın tanım kümesindeki bir bölgenin görüntüsü değildir.
3. $\theta_i = \pi - \iota_i$ olduğundan dış açılar $\frac{\pi}{2}$, $\frac{\pi}{2}$ ve $\frac{2\pi}{3}$'tür. Toplamları $\frac{5\pi}{3}$'tür. Geriye kalan $\frac{\pi}{3}$'ü kenarlar, geodezik eğrilikleri ve bölgenin eğriliği ile tamamlamalıdır.
:::

::: answer chk:lgb-theorem
1. $K = 1$ iken @eq:lgb-gauss-bonnet gereğince $\pi + A = 2\pi$ olur, yani $A = \pi$.
2. $\oint \kappa_g\,ds = \frac1r \cdot 2\pi r = 2\pi$ olur, düzlemde $K = 0$'dır ve köşe yoktur. Toplam $2\pi$'dir.
3. $\oint \kappa_g\,ds = 2\pi - \iint_R K\,dA$ ve $\iint_R K\,dA \le 0$'dır.
:::

::: answer chk:lgb-triangles
1. Fazlalık $\frac{\pi}{2} + \frac{\pi}{3} + \frac{\pi}{3} - \pi = \frac{\pi}{6}$'dır ve bu, alandır.
2. Hayır. Üçüncü açı pozitif olduğundan iki dik açı $\pi$'den büyük bir toplam verir. Ama @thm:lgb-angle-sum, $\pi + \iint K\,dA < \pi$ toplamını verir.
3. $n = 4$ için @thm:lgb-angle-sum gereğince $2\pi = 2\pi + \iint K\,dA$ olur, yani toplam eğrilik $0$'dır.
:::

::: answer chk:lgb-holonomy
1. $z \ge \frac12$ kalotu $v_0 = \pi/6$ enleminin kuzeyinde yer alır ve alanı $2\pi(1 - \frac12) = \pi$'dir. Böylece holonomi açısı $\pi$ olur: vektör ters dönmüş olarak geri gelir.
2. Silindirde $K = 0$'dır ve çember boyunca bir paralel alan, geodezik olan çemberle sabit bir açı korur. Bu yüzden vektör dönmez. Çember basit bir bölgeyi sınırlamadığı için @thm:lgb-holonomy uygulanmaz. Yine de burada sonuç $0$'dır.
3. $23.93/\lvert\sin v_0\rvert = 47.86$ ifadesinden $\lvert\sin v_0\rvert = \frac12$ bulunur, yani kuzey ve güney $30^\circ$ enlemlerinde.
:::

::: answer chk:lgb-consequences
1. Hayır. @thm:lgb-angle-sum gereğince toplam $\pi + \iint K\,dA$'dır ve üçgen üzerinde $K < 0$ ve alan pozitif olduğundan integral negatiftir.
2. Bel çemberi hiperboloidi dolanır ve basit bir bölgenin sınırı değildir. Hiperboloit, çemberin içinde bir daire değildir.
3. @prop:lgb-small-loop gereğince $K(\mathbf{p}) \approx -0.003/0.01 = -0.3$ bulunur.
:::

## Alıştırmalar

::: solution exr:lgb-three-right-angles
1. $(0, 0, 1)$, $(1, 0, 0)$ ve $(0, 1, 0)$ köşelerini alın. Kenarlar, dik açıyla kesişen koordinat düzlemlerinde yer alır, bu yüzden üç açı da $\pi/2$'dir. Fazlalık $\pi/2$'dir ve üçgen kürenin sekizde biridir, alanı $4\pi/8 = \pi/2$'dir.
2. @thm:lgb-girard gereğince alan $r^2(\frac{3\pi}{2} - \pi) = \pi r^2/2$'dir ve kürenin alanı $4\pi r^2$'dir.
3. Hayır. @thm:lgb-angle-sum gereğince açıların toplamı $\pi + \iint K\,dA \le \pi$'dir, oysa üç dik açının toplamı $\frac{3\pi}{2}$'dir.
:::

::: solution exr:lgb-disc
1. Kenarlarda $\kappa_g = 0$'dır, her köşenin dış açısı $\pi/2$'dir ve $K = 0$'dır. Toplam $4 \cdot \frac{\pi}{2} = 2\pi$'dir.
2. Çapı $(-r, 0)$ noktasından $(r, 0)$ noktasına, sonra yarım çemberi geri doğru dolaşın. Çapta $\kappa_g = 0$'dır. Yarım çemberde $\kappa_g = 1/r$ ve uzunluk $\pi r$'dir, bu da $\pi$ verir. $(r, 0)$ noktasında teğet $(1, 0)$'dan $(0, 1)$'e, $(-r, 0)$ noktasında $(0, -1)$'den $(1, 0)$'a döner, bu yüzden iki dış açı da $\pi/2$'dir. Toplam $\pi + \pi = 2\pi$'dir.
:::

::: solution exr:lgb-cap-holonomy
1. Kalotun alanı $2\pi r^2(1 - \cos(\rho/r))$ ve $K = 1/r^2$'dir, bu yüzden holonomi açısı $2\pi$ modülünde $2\pi(1 - \cos(\rho/r))$'dir.
2. Her $\rho$ için oran $1/r^2$'dir. Bu, her noktadaki $K$ değeridir; @prop:lgb-small-loop limitte bunu söyler.
3. $0 < 1 - \cos(\rho/r) < 2$ olduğundan açı yalnızca $\cos(\rho/r) = 0$ iken, yani $\rho = \pi r/2$ için $2\pi$'nin katıdır: kalot bir yarım küredir ve sınırı bir büyük çemberdir.
:::

::: solution exr:lgb-spherical-area
1. Her üçgenin alanı $4\pi/4 = \pi$'dir, bu yüzden açı toplamı $2\pi$'dir. Dörtyüzlünün simetrileri bir üçgenin köşelerini her biçimde yer değiştirir, bu yüzden üç açısı eşittir ve her biri $2\pi/3$'tür.
2. $A = (1, 1, 1)/\sqrt3$, $B = (1, -1, -1)/\sqrt3$, $C = (-1, 1, -1)/\sqrt3$ olsun. O zaman $A \cdot B = A \cdot C = B \cdot C = -\frac13$ olur. $A$ noktasındaki teğetler $\mathbf{t}_B = B + \frac13 A$ ve $\mathbf{t}_C = C + \frac13 A$'dır; $\mathbf{t}_B \cdot \mathbf{t}_C = -\frac13 - \frac29 + \frac19 = -\frac49$ ve $\lVert \mathbf{t}_B \rVert^2 = \lVert \mathbf{t}_C \rVert^2 = 1 - \frac29 + \frac19 = \frac89$ olur. Böylece açının kosinüsü $-\frac12$ ve açı $2\pi/3$'tür.
3. Her dörtgenin alanı $4\pi/6 = 2\pi/3$'tür. $n = 4$ için @thm:lgb-angle-sum gereğince açı toplamı $2\pi + 2\pi/3$'tür ve simetriyle her açı $2\pi/3$'tür. Küpün her köşesinde üç yüz buluşur ve $3 \cdot 2\pi/3 = 2\pi$ olur, olması gerektiği gibi.
:::

::: solution exr:lgb-pseudosphere-triangle
1. $A$ ve $C$ noktalarına eşit uzaklıkta bir $(c, 0)$ merkezi $c^2 + 2.25 = (1.5 - c)^2 + 6.25$ denklemini sağlar, bu yüzden $c = 25/12$ ve $R_1^2 = 949/144$, $R_1 \approx 2.5672$. $B$ ve $C$ için $c^2 + 16 = (1.5 - c)^2 + 6.25$ denkleminden $c = -5/2$ ve $R_2^2 = 89/4$, $R_2 \approx 4.7170$ bulunur.
2. Bir yarım çemberin teğeti yarıçapına diktir. $A$ noktasında yarıçap $(-\frac{25}{12}, \frac32)$'dir, bu yüzden $AC$'nin teğeti $(\frac32, \frac{25}{12})$ doğrultusundadır ve $AB$'nin yukarı doğrultusuyla yaptığı açının tanjantı $\frac{3/2}{25/12} = \frac{18}{25}$'tir: $35.75^\circ$. $B$ noktasında yarıçap $(\frac52, 4)$'tür ve $BC$'nin teğeti $(4, -\frac52)$ doğrultusundadır; aşağı doğrultuyla açının tanjantı $\frac85$'tir: $57.99^\circ$. $C$ noktasında çemberler arasındaki açı, $(-\frac{7}{12}, \frac52)$ ve $(4, \frac52)$ yarıçapları arasındaki açıdır; kosinüsü $94/\sqrt{84461} \approx 0.3234$'tür: $71.13^\circ$. Toplam $164.88^\circ$'dir.
3. Altta $v_1(u) = \sqrt{R_1^2 - (u - \frac{25}{12})^2}$, üstte $v_2(u) = \sqrt{R_2^2 - (u + \frac52)^2}$ alınırsa iç integral $1/v_1 - 1/v_2$ olur ve
$$ A = \arcsin\frac{25}{\sqrt{949}} - \arcsin\frac{7}{\sqrt{949}} - \arcsin\frac{8}{\sqrt{89}} + \arcsin\frac{5}{\sqrt{89}} \approx 0.26394 . $$
O zaman $\pi - A \approx 2.87765$ olur, bu da $164.88^\circ$'dir.
:::

::: solution exr:lgb-latitude-region
1. Normal $\mathbf{x}$'tir, teğet $\mathbf{e}_1$'dir (doğu) ve $\mathbf{N} \times \mathbf{e}_1 = \mathbf{e}_2$ kuzeyi, yani kalotun içini gösterir. Böylece kalot solda kalır. Sınırda $\kappa_g = \tan v_0$ ve uzunluk $2\pi\cos v_0$'dır, bu yüzden $\oint \kappa_g\,ds = 2\pi\sin v_0$ olur. Kalotta $K = 1$ ve alan $2\pi(1 - \sin v_0)$'dır. Toplam $2\pi$'dir.
2. Ters çevrilmiş eğri $\boldsymbol{\beta}(s) = \boldsymbol{\alpha}(-s)$ için $\boldsymbol{\beta}' = -\boldsymbol{\alpha}'$ ve $\boldsymbol{\beta}'' = \boldsymbol{\alpha}''$ olur, bu yüzden geodezik eğriliği $\boldsymbol{\beta}'' \cdot (\mathbf{N} \times \boldsymbol{\beta}')$ ifadesi $-\tan v_0$'dır. Güney kalotu onun solunda kalır ve alanı $2\pi(1 + \sin v_0)$'dır. Toplam $-2\pi\sin v_0 + 2\pi(1 + \sin v_0) = 2\pi$'dir.
3. Güney kutbundan alınan stereografik harita (@prop:rsf-stereographic); bu haritada kalot orijin etrafında bir dairedir. Güney kalotu için kuzey kutbundan alınan harita kullanılır.
:::

::: solution exr:lgb-paris
1. $\sin 48.85^\circ \approx 0.7530$. Bir yıldız gününde düzlem $360^\circ \cdot 0.7530 \approx 271.1^\circ$ döner, saat yönünde; bu saatte $11.33^\circ$ eder. Tam bir dönüş $23.93/0.7530 \approx 31.8$ saat sürer.
2. Periyot $2\pi\sqrt{67/9.81} \approx 16.42$ s'dir. Tek bir salınımda düzlem $11.33^\circ \cdot 16.42/3600 \approx 0.052^\circ$ döner, yaklaşık $3$ yay dakikası.
3. $360^\circ \lvert\sin v_0\rvert = 90^\circ$ ifadesinden $\lvert\sin v_0\rvert = \frac14$ bulunur, yani $v_0 \approx \pm 14.48^\circ$.
:::

::: solution exr:lgb-angle-derivative
İpucu. Türev alın: $\mathbf{w}' = \varphi'(-\sin\varphi\,\mathbf{v} + \cos\varphi\,\mathbf{u}) + \cos\varphi\,\mathbf{v}' + \sin\varphi\,\mathbf{u}'$. $\mathbf{v}$ ve $\mathbf{u}$ birim vektör olduğundan $\mathbf{v}' \cdot \mathbf{v} = \mathbf{u}' \cdot \mathbf{u} = 0$ olur ve $\mathbf{u} \cdot \mathbf{v} = 0$ olduğundan $\mathbf{u}' \cdot \mathbf{v} = -\mathbf{v}' \cdot \mathbf{u}$ olur. $\cos\varphi\,\mathbf{u} - \sin\varphi\,\mathbf{v}$ ile iç çarpım o zaman $\varphi' + (\cos^2\varphi + \sin^2\varphi)\,\mathbf{v}' \cdot \mathbf{u}$ olur ve @eq:lgb-algebraic gereğince $\mathbf{v}' \cdot \mathbf{u} = [D\mathbf{v}/dt]$'dir.
:::

::: solution exr:lgb-cylinder-geodesics
İpucu. Harita düzlemden gelen bir yerel izometridir, bu yüzden $u = 0$ ve $v = cu$ doğrularının görüntüleri geodeziktir. $t = 2\pi$ anında helis $\mathbf{x}(2\pi, 2\pi c) = \mathbf{x}(0, 2\pi c)$ noktasındadır. İki noktada da aralarındaki açı, $(0, 1)$ ile $(1, c)$ arasındaki açıdır, yani $\arctan(1/c)$. İki yayla sınırlanan basit bir bölgede $K = 0$, $\kappa_g = 0$ olur ve iki köşe bulunur, bu yüzden @thm:lgb-gauss-bonnet $\theta_1 + \theta_2 = 2\pi$ verirdi. Ama her dış açı $\pi$'den küçüktür. İki yayın oluşturduğu kapalı eğri silindiri bir kez dolanır ve iki tarafı da kompakt bir bölge değildir, bu yüzden böyle basit bir bölge yoktur ve @prop:lgb-no-digon bir şey söylemez.
:::

::: solution exr:lgb-annulus
İpucu. 1. @exr:lgb-latitude-region gereğince $\oint \kappa_g\,ds$, alt çemberde $2\pi\sin v_1$, üst çemberde $-2\pi\sin v_2$'dir. Bölgenin alanı $2\pi(\sin v_2 - \sin v_1)$'dir. Toplam $0$'dır. 2. Her kesim her yönde bir kez dolaşılır, bu yüzden kesimler boyunca $\kappa_g$ integralleri birbirini götürür. Kesimlerin dört ucunun her birinde $R_1$ ve $R_2$'nin iç açıları toplamda $\pi$ eder, bu yüzden dış açıları toplamda $2\pi - \pi = \pi$ eder. İki teoremi toplamak $4\pi = \oint_{\partial Z} \kappa_g\,ds + \iint_Z K\,dA + 4\pi$ verir. Bölüm 10 bunu, daire için teoremle birlikte Euler karakteristiğini içeren tek bir formülde toplar.
:::

::: solution exr:lgb-holonomy-per-area
İpucu. 1. Burada $a = \sin v$ ve $b = 0$'dır, bu yüzden $\psi' = -u'\sin v$ olur. Alt kenarda $u$, $v = v_0$ iken $u_0$'dan $u_1$'e gider ve $-(u_1 - u_0)\sin v_0$ ekler. Üst kenarda $u$, $v = v_1$ iken geri gider ve $(u_1 - u_0)\sin v_1$ ekler. Düşey kenarlarda $u' = 0$'dır. Çatı başta ve sonda aynıdır. 2. Alan $(u_1 - u_0)\big(2(v_1 - v_0) + \sin v_1 - \sin v_0\big)$'dır ve $(\sin v_1 - \sin v_0)/\big(2(v_1 - v_0) + \sin v_1 - \sin v_0\big)$ oranı $\cos v_0/(2 + \cos v_0) = K$ değerine yakınsar. 3. $v_0 = 1$, $v_1 = \pi - 1$: dış kısmın pozitif eğriliği iç kısmın negatif eğriliğini götürür.
:::

::: solution exr:lgb-gauss1827
Kaynak: [@gauss1827] içindeki 20. ve 26. ile 29. maddeler. 1. @thm:gcv-area-ratio gereğince küçük bir bölgenin $\mathbf{N}$ altındaki görüntüsünün işaretli alanı, bölgenin alanının yaklaşık $K$ katıdır ve ince bir bölüntü üzerinde toplamak $\iint K\,dA$ verir. 2. $n = 3$ için @thm:lgb-angle-sum, açı toplamı eksi $\pi$ değerinin $\iint_T K\,dA$ olduğunu söyler; en kısa çizgiler geodezik olduğundan bu, Gauss'un ifadesidir. 3. Kürede fazlalık, alanın $r^2$'ye oranıdır ve kenarları yaklaşık $\ell$ olan bir üçgenin alanı $\ell^2$ mertebesindedir. Kenarları $100$ km olan bir eşkenar üçgenin alanı $\frac{\sqrt3}{4}\,100^2 \approx 4330$ km$^2$'dir, bu yüzden fazlalık $4330/6371^2 \approx 1.067 \cdot 10^{-4}$, yaklaşık $22''$'dir.
:::

::: solution exr:lgb-bonnet1848
Kaynak: [@bonnet1848]. 1. Bir dairenin geometrisine ve pürüzsüz bir sınıra sahip bir parça, köşesiz basit bir bölgedir ve integral eğrilik $\iint K\,dA$'dır. 2. $\theta$ dış açılı bir köşede, köşeyi teğetin $\theta$ kadar döndüğü küçük bir yayla değiştirin. Yay, $\oint \kappa_g\,ds$ değerine yaklaşık $\theta$ ekler ve alandaki değişim $0$'a yakınsar. Limitte Bonnet'nin formülü köşeli @eq:lgb-gauss-bonnet olur ve bir geodezik üçgen için @thm:lgb-angle-sum verir. 3. @exr:lgb-annulus alıştırmasındaki kuşak için toplam $2\pi$ değil, $0$'dır.
:::

::: solution exr:lgb-foucault1851
Kaynak: [@foucault1851]. 1. $v_0 = \pi/2$ ile $\sin v_0 = 1$ olur: düzlem, Dünya'nın her dönüşünde zemine göre $2\pi$ döner. 2. @prop:lgb-foucault gereğince paralel alan, her dönüşte $\mathbf{e}_1$'e göre $2\pi\sin v_0$ döner ve $2\pi$ Dünya'nın dönüşüdür. 3. $\omega$, Dünya'nın ekseni boyunca açısal hızı olsun. $v_0$ enleminde düşey kısım $\omega\sin v_0$, yatay kısım meridyen boyunca $\omega\cos v_0$'dır. Yatay kısım zemini yatay bir eksen etrafında eğer ve düşey eksen etrafında döndürmez. Düşey kısım ise zemini düzlemin altında $\omega\sin v_0$ hızıyla döndürür.
:::

::: solution exr:lgb-torus-holonomy-compute
1. $t \mapsto (2\pi t, v_0)$ parçasıyla açılar $-3.012320$, $0.996067$, $0.569901$ ve $-0.886683$'tür; bunlar $(-\pi, \pi]$ aralığına indirgenmiş $-2\pi\sin v_0$ değerleridir. @exr:lgb-holonomy-per-area alıştırmasındaki gibi, $[0, 2\pi] \times [v_0, \pi]$ dikdörtgeninin sınırı boyunca $\psi' = -u'\sin v$ integralini alın: düşey kenarlar aynı meridyeni zıt yönlerde dolaşır ve $v = \pi$ kenarı $0$ ekler. Sonuç olan $2\pi(\sin\pi - \sin v_0)$, $\cos v$'nin dikdörtgen üzerindeki integralidir, yani $v = v_0$ ile $v = \pi$ arasındaki şeridin toplam eğriliğidir.
2. Üçü de $0$'dır: meridyende $u' = 0$'dır ve iki ekvatorda $\sin v = 0$'dır.
3. Oranlar yaklaşık $0.28799$, $0.29109$ ve $0.29186$'dır ve $K \approx 0.29212$'ye göre hatalar $-4.13 \cdot 10^{-3}$, $-1.03 \cdot 10^{-3}$ ve $-2.6 \cdot 10^{-4}$'tür. $\rho$ her yarıya indiğinde hata $4$'e bölünür.
:::

::: solution exr:lgb-lean
Bir üçgenin iç açılarının toplamı $\pi$'dir ve üç dış açı bunların $\pi$'den farkıdır. $p_3 = C$ ve $B \ne A$ olgusuyla Mathlib'deki `angle_add_angle_add_angle_eq_pi` lemması $\angle A B C + \angle B C A + \angle C A B = \pi$ verir. Bunlar hedefteki üç açıdır, bu yüzden `linarith` hedefi kapatır.

```lean
open EuclideanGeometry in
example (A B C : EuclideanSpace ℝ (Fin 2)) (hAB : A ≠ B) (hBC : B ≠ C) (hCA : C ≠ A) :
    (Real.pi - ∠ C A B) + (Real.pi - ∠ A B C) + (Real.pi - ∠ B C A) = 2 * Real.pi := by
  have h := angle_add_angle_add_angle_eq_pi C hAB.symm
  linarith
```
:::
