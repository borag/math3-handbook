---
title: Alıştırmalar
source: content/G3-curves-and-surfaces/04-first-fundamental-form/exercises.md
source_hash: "238de2b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ffm-ellipsoid {level=1}
$a, b, c > 0$ olsun ve $\mathbf{x}(u, v) = (a\cos v\cos u, \ b\cos v\sin u, \ c\sin v)$, @exr:rsf-ellipsoid ile verilen elipsoidin haritası olsun. $E$, $F$ ve $G$'yi bulun. Hangi $a$, $b$, $c$ değerleri için haritanın tamamında $F = 0$ olur?
:::

::: exercise exr:ffm-loxodrome-length {level=1}
$\beta \in (0, \pi/2)$ olsun. @eq:ffm-loxodrome ile verilen loksodromun $\varphi_0 < \varphi_1$ enlemleri arasındaki uzunluğunun $(\varphi_1 - \varphi_0)/\cos\beta$ olduğunu gösterin. Birim küre üzerinde $\beta = 75^\circ$ olan bir loksodromun güney kutbundan kuzey kutbuna uzunluğu nedir ve kutupların etrafında kaç kez dolanır?
:::

::: exercise exr:ffm-band {level=1}
Birim kürenin $\varphi_0 < \varphi_1$ enlemleri arasındaki kuşağının alanının $2\pi(\sin\varphi_1 - \sin\varphi_0)$ olduğunu gösterin. Dünya'nın hangi kesri, $\pm 23.44^\circ$ enlemlerindeki iki dönence arasında kalır?
:::

::: exercise exr:ffm-cone {level=2}
$0 < \alpha < \pi/2$ olsun ve $C$, tepe noktasındaki yarım açısı $\alpha$ olan $\mathbf{x}(r, \theta) = (r\sin\alpha\cos\theta, \ r\sin\alpha\sin\theta, \ r\cos\alpha)$, $r > 0$, konisi olsun.

1. $E$, $F$, $G$'yi bulun.
2. $\bar{\mathbf{x}}(r, \theta) = (r\cos(\theta\sin\alpha), \ r\sin(\theta\sin\alpha), \ 0)$ olsun. $\bar{\mathbf{x}}$'in aynı katsayılara sahip olduğunu gösterin ve $C$'nin düzleme yerel izometrik olduğu sonucunu çıkarın.
3. $C$'den ana doğrularından biri çıkarıldığında elde edilen kümenin bu izometri altındaki görüntüsünü tanımlayın. Kâğıttan bir koniyi bir ana doğrusu boyunca kesip düzleştirirseniz ne elde edersiniz?
:::

::: exercise exr:ffm-meridians {level=2}
1. Birim kürenin $\theta = \theta_1$ ve $\theta = \theta_2$ meridyenleri, $0 < \theta_2 - \theta_1 \le \pi$ olmak üzere, kuzey kutbunda kesişir. Bu meridyenlerin orada $\mathbb{R}^3$ içindeki eğriler olarak hız vektörlerini hesaplayın ve $\theta_2 - \theta_1$ açısıyla kesiştiklerini gösterin.
2. Bu açıyı neden @eq:rsf-spherical haritasında @eq:ffm-angle ile bulamazsınız?
3. @eq:ffm-loxodrome ile verilen loksodrom paralelleri hangi açıyla keser?
:::

::: exercise exr:ffm-revolution-area {level=2}
$S$, birim hızlı ve $f > 0$ olan bir $(f(s), g(s))$, $c \le s \le d$, profil eğrisinin dönel yüzeyi olsun.

1. Alanının $2\pi \int_c^d f(s)\,ds$, yani $2\pi \bar f L$ olduğunu gösterin. Burada $L$ profilin uzunluğu, $\bar f$ profilin eksene ortalama uzaklığıdır.
2. Madde 1'i kullanarak simidin ve kürenin alanını bulun.
:::

::: exercise exr:ffm-mercator-formulas {level=2}
$Y = \psi(\varphi)$, Mercator haritasındaki yükseklik olsun.

1. $\varphi = 2\arctan e^{Y} - \pi/2$ olduğunu gösterin ve $30^\circ$, $60^\circ$ ve $80^\circ$ enlemleri için $Y$'yi bulun.
2. Grönland yaklaşık $72^\circ$ enlemindedir. Harita, aynı büyüklükte ve ekvatorda bulunan bir ülkeye göre alanını kaç katına çıkarır?
3. Bir gemi sabit bir rotayla $\theta = 0$, $\varphi = 0$ noktasından $\theta = 90^\circ$, $\varphi = 60^\circ$ noktasına gidiyor. Rotanın meridyenlerle yaptığı $\beta$ açısını ve yarıçapı $6371$ km olan bir küre üzerinde yolun uzunluğunu bulun.
:::

::: exercise exr:ffm-isometry-revolution {level=3}
$(f(s), g(s))$, $s \in I$, birim hızlı ve $f > 0$ olan bir profil eğrisi olsun ve $I$ üzerinde $c\,\lvert f'(s) \rvert < 1$ olacak şekilde $c > 0$ alın.

1. $\bar f = cf$ ve $\bar g(s) = \int_{s_0}^{s} \sqrt{1 - c^2 f'(t)^2}\,dt$ olsun. $(\bar f, \bar g)$'nin birim hızlı olduğunu gösterin.
2. İki dönel yüzey arasındaki $\mathbf{x}(u, s) \mapsto \bar{\mathbf{x}}(u/c, s)$ dönüşümünün bir yerel izometri olduğunu gösterin.
3. Bunu $c = \frac12$ ve $c = 2$ için birim küreye uygulayın. Her durum kürenin hangi kısımlarını örter ve yeni yüzeyler neye benzer?
:::

::: exercise exr:ffm-angle-linear {level=3}
$L$, iç çarpımlı iki düzlem arasında, $\mathbf{w} \ne \mathbf{0}$ için $L\mathbf{w} \ne \mathbf{0}$ olan bir doğrusal dönüşüm olsun. $\mathbf{w}_1 \perp \mathbf{w}_2$ olduğunda her zaman $L\mathbf{w}_1 \perp L\mathbf{w}_2$ olduğunu varsayın. Bütün $\mathbf{w}_1$, $\mathbf{w}_2$ için $\langle L\mathbf{w}_1, L\mathbf{w}_2 \rangle = \lambda^2 \langle \mathbf{w}_1, \mathbf{w}_2 \rangle$ olacak şekilde bir $\lambda > 0$ bulunduğunu gösterin. Bir ortonormal $\mathbf{e}_1$, $\mathbf{e}_2$ tabanını ve $\mathbf{e}_1 \pm \mathbf{e}_2$ vektörlerini kullanın. Bütün eğrilerin açılarını koruyan bir yerel difeomorfizmanın konform olduğu sonucunu çıkarın.
:::

::: exercise exr:ffm-stereo-circles {level=3}
$S^2$ üzerindeki bir çember, $S^2$ ile $a^2 + b^2 + c^2 > d^2$ olan bir $ax + by + cz = d$ düzleminin kesişimidir.

1. @eq:rsf-stereo-inverse eşitliğini kullanarak $\pi_{\mathbf{n}}$ altındaki görüntüsünün $(c - d)(u^2 + v^2) + 2au + 2bv - (c + d) = 0$ kümesi olduğunu gösterin.
2. Çember $\mathbf{n}$'den geçiyorsa bunun bir doğru, geçmiyorsa yarıçapı $\sqrt{a^2 + b^2 + c^2 - d^2}/\lvert c - d \rvert$ olan bir çember olduğunu gösterin.
3. $S^2$'nin hangi çemberlerinin görüntüleri orijinden geçer?
:::

::: exercise exr:ffm-sphere-plane {level=3}
1. Konform dönüşümlerin bileşkesinin konform olduğunu ve ölçek çarpanlarının çarpıldığını gösterin.
2. Düzlemden, orijini çıkarılmış düzlem üzerine $\boldsymbol{\epsilon}(X, Y) = e^{Y}(\cos X, \sin X)$ dönüşümünün, ölçek çarpanı $e^{Y}$ olan konform bir dönüşüm olduğunu gösterin.
3. $\boldsymbol{\epsilon}$ ile Mercator izdüşümünün bileşkesinin, yarım meridyen $C$ çıkarılmış küre üzerinde $\pi_{\mathbf{n}}$ stereografik izdüşümü olduğunu gösterin. $\pi_{\mathbf{n}}$ dönüşümünün, bir noktası çıkarılmış küreden düzlem üzerine konform bir dönüşüm olduğu ve iki kutbu da çıkarılmış küreyi bir noktası çıkarılmış düzlem üzerine götürdüğü sonucunu çıkarın.
:::

::: exercise exr:ffm-mercator-1569 {level=4}
Gerardus Mercator, 1569'da denizciler için dünya haritasını yayımladı. Paralelleri, loksodromlar birer doğru olacak biçimde aralıkladı. Bunu analiz kullanmadan ve $\psi$ formülü olmadan yaptı. 1599'da Edward Wright, aralığı küçük adımlarla enlemlerin sekantlarını toplayarak hesapladı.

1. $\Delta \sum_{k=1}^{n} \sec(k\Delta)$ toplamının neden $\psi(n\Delta)$ değerine yaklaşık olarak eşit olduğunu ve loksodromların birer doğru olması koşulunun neden $\psi' = \sec\varphi$ olmasını gerektirdiğini açıklayın.
2. Toplamı $\Delta = 1^\circ$ ile $60^\circ$'ye kadar hesaplayın. Bir de $k\Delta$ yerine orta noktalar $(k - \frac12)\Delta$ ile hesaplayın. İkisini de $\psi(60^\circ)$ ile karşılaştırın.
:::

::: exercise exr:ffm-lambert {level=4 source=lambert1772}
Lambert, 1772'de Dünya ve gök haritalarının çizimi üzerine notlarını yayımladı [@lambert1772]. Paragraf 101'de küreyi bir silindire, bütün ülkeler gerçek büyüklük oranlarını koruyacak biçimde izdüşürür. Paragraf 103'te, meridyenlerin kutuptan geçen ve gerçek açılarını koruyan doğrular olduğu ve alanların korunduğu bir harita ister. Kutuptan $\varepsilon$ uzaklıktaki paralelin görüntüsünün $x$ yarıçapı için $x\,dx = \sin\varepsilon\,d\varepsilon$ yazar.

1. Küreden düzlem içine $(\theta, \varphi) \mapsto (\theta, \sin\varphi)$ dönüşümünün alan koruyan olduğunu gösterin ve bunu @thm:ffm-archimedes ile ilişkilendirin.
2. Boylamı $\theta$ ve kuzey kutbundan uzaklığı $\varepsilon$ olan noktanın görüntüsünün kutupsal koordinatları $(\rho(\varepsilon), \theta)$ olsun. Dönüşümün ancak ve ancak $\rho\rho' = \sin\varepsilon$ ise, yani Lambert'in denklemi sağlanırsa alan koruyan olduğunu ve $\rho = 2\sin(\varepsilon/2)$ olduğunu gösterin.
3. Güney kutbu çıkarılmış kürenin yarıçapı $2$ olan açık disk üzerine gittiğini gösterin ve alanı kontrol edin.
:::

::: exercise exr:ffm-gauss1825 {level=4 source=gauss1825}
Gauss, 1822 tarihli ödül yazısında [@gauss1825] bir yüzeyin başka bir yüzeye, en küçük parçalarında benzer olan dönüşümlerini sorar. Madde 3'te görüntünün $E$, $F$, $G$ niceliklerinin yüzeyinkilerle orantılı olması gerektiğini bulur. Madde 5'te uzunluk elemanının karesini sanal birim $i$ ile çarpanlara ayırır.

1. Küre üzerinde $\cos^2\varphi\,d\theta^2 + d\varphi^2 = \cos^2\varphi\,(d\theta + i\,d\psi)(d\theta - i\,d\psi)$ olduğunu gösterin; burada $\psi = \psi(\varphi)$. $(\theta, \psi)$'nin izotermal koordinatlar olduğunu çıkarın.
2. $f = X + iY$, $w = \theta + i\psi$ cinsinden karmaşık katsayılı bir polinom olsun. Bu durumda $X_\theta = Y_\psi$ ve $X_\psi = -Y_\theta$ olur. $(\theta, \psi) \mapsto (X, Y)$ dönüşümünün $X_\theta^2 + Y_\theta^2 \ne 0$ olan yerlerde konform olduğunu gösterin. Bu, Gauss'un $X + iY = f(\theta + i\psi)$ genel çözümünün bir özel hâlidir.
3. Hangi $f$ Mercator izdüşümünü verir? $e^{\psi}(\cos\theta + i\sin\theta) = e^{i(\theta - i\psi)}$ olduğunu gösterin; böylece stereografik izdüşüm, Gauss'un da izin verdiği $f(\theta - i\psi)$ biçimindedir.
:::

::: exercise exr:ffm-mesh-area {level=2 compute=true}
`examples/G3/surface` paketinin `Area` ve `Grid(...).Area()` fonksiyonlarını, $2n \times n$ hücreli birim küre üzerinde $n = 25, 50, 100, 200$ için kullanın.

1. Orta nokta kuralının hatasının $\pi^3/(6n^2)$ değerine, ağın hatasının ise bu hatanın $-5$ katına yakın olduğunu gösterin.

2. $(5A_{\text{mid}} + A_{\text{mesh}})/6$ değerini ve hatasını hesaplayın. Bu hata ne kadar hızlı azalır?
3. Orta nokta kuralı, kaba bir ızgarada simit için neden yuvarlama hatası farkıyla tam çıkar?
:::

::: exercise exr:ffm-lean {level=2 lean=true}
@eq:ffm-gram özdeşliği, $E$, $F$, $G$ matrisinin determinantının $\mathbf{x}_u \times \mathbf{x}_v$ vektörünün uzunluğunun karesi olduğunu söyler. Katenoidin $E$ katsayısı helikoidinkine eşittir (@ex:ffm-catenoid). Her iki olgunun ispatını tamamlayın. `Matrix.det_fin_two_of`, `Fin.sum_univ_three` ve `Real.cosh_sq` lemmaları yardımcı olur.

```lean
open Matrix in
example (a b : Fin 3 → ℝ) (u v : ℝ) :
    !![a ⬝ᵥ a, a ⬝ᵥ b; a ⬝ᵥ b, b ⬝ᵥ b].det
        = (a 1 * b 2 - a 2 * b 1) ^ 2 + (a 2 * b 0 - a 0 * b 2) ^ 2 + (a 0 * b 1 - a 1 * b 0) ^ 2 ∧
      (-(Real.cosh v * Real.sin u)) ^ 2 + (Real.cosh v * Real.cos u) ^ 2
        = (-(Real.sinh v * Real.sin u)) ^ 2 + (Real.sinh v * Real.cos u) ^ 2 + 1 := by
  sorry
```
:::

::: lean exr:ffm-lean
:::
