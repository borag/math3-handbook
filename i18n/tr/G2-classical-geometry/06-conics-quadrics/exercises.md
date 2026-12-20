---
title: Alıştırmalar
source: content/G2-classical-geometry/06-conics-quadrics/exercises.md
source_hash: "06c291b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cnq-type-ellipse {level=1}
$3x^2 + 2xy + 3y^2 = 1$ denkleminin bir elips olduğunu gösterin. Eksenlerini ve yarı eksenlerinin uzunluklarını bulun.
:::

::: exercise exr:cnq-ecc-axes {level=1}
Bir elipsin yarı eksenleri $a = 13$ ve $b = 5$'tir. Dış merkezliğini ve odakları arasındaki uzaklığı bulun. Hangi elipslerde $e = 1/2$ olur?
:::

::: exercise exr:cnq-parabola-matrix {level=1}
$y = x^2 + 2x$ parabolünün $A$ ve $\hat A$ matrislerini yazın. $\det A$ ve $\det \hat A$ değerlerini hesaplayın ve türü @thm:cnq-affine-classification içindeki tabloyla kontrol edin.
:::

::: exercise exr:cnq-degenerate-family {level=1}
$x^2 - y^2 + 2x + t$ koniği hangi $t$ değerleri için dejenere olur? Bu $t$ için doğrularını bulun.
:::

::: exercise exr:cnq-normal-form {level=2}
$x^2 + 4xy + y^2 - 6x - 6y + 8$ koniğinin merkezini, eksenlerini ve Öklid normal biçimini bulun. Cevabınızı @prop:cnq-invariants içindeki değişmezlerle kontrol edin.
:::

::: exercise exr:cnq-five-concrete {level=2}
$(0, 0)$, $(1, 0)$, $(0, 1)$, $(2, 1)$, $(1, 2)$ noktalarından geçen koniği ve türünü bulun.
:::

::: exercise exr:cnq-hyperboloid-lines {level=2}
$x^2 + y^2 - z^2 = 1$ hiperboloidinin $(1, 1, 1)$ noktasından geçen iki doğrusunu, @thm:cnq-rulings ispatındaki $u_\pm$ formülüyle bulun. Her birinin yüzeyin içinde kaldığını kontrol edin.
:::

::: exercise exr:cnq-hyperbola-reflect {level=2}
$P$, odakları $F_1$ ve $F_2$ olan bir hiperbolün bir noktası olsun. $P$ noktasındaki teğetin $F_1 P F_2$ açısını ikiye böldüğünü ispatlayın. @prop:cnq-reflective ispatındaki madde 1'i izleyin.
:::

::: exercise exr:cnq-two-spheres {level=3}
$\Pi$, @thm:cnq-dandelin içindeki gibi $K$ konisinin bir yarısını bir elips boyunca kessin. $\Pi$'nin her iki yanında birer tane olmak üzere, $\Pi$'ye $F_1$ ve $F_2$ noktalarında değen iki Dandelin küresi olduğunu gösterin. Elipsin her $P$ noktası için $|PF_1| + |PF_2|$ toplamının aynı olduğunu ispatlayın: bu, koninin bir doğrusunun iki değme çemberi arasında kalan parçasının uzunluğudur.
:::

::: exercise exr:cnq-invariant-shape {level=3}
$q = 0$ elipsinin alanının şu olduğunu ispatlayın:
$$ \frac{\pi \, |\det \hat A|}{(\det A)^{3/2}} . $$
Önce sağ tarafın $q \mapsto \lambda q$ dönüşümü altında ve bir izometri altında değişmediğini gösterin. Formülü @ex:cnq-euclidean örneğinde kontrol edin.
:::

::: exercise exr:cnq-ruling-meet {level=3}
$x^2 + y^2 - z^2 = 1$ hiperboloidinin aynı doğrular ailesinden iki farklı doğrusunun aykırı olduğunu, farklı ailelerden iki doğrunun ise kesiştiğini ya da paralel olduğunu ispatlayın. Hangi çiftler paraleldir?
:::

::: exercise exr:cnq-no-lines {level=3}
$x^2 + y^2 - z^2 + 1 = 0$ iki kanatlı hiperboloidinin ve $z = x^2 + y^2$ eliptik paraboloidinin hiçbir doğru içermediğini ispatlayın.
:::

::: exercise exr:cnq-compute-five {level=3 compute=true}
Koordinatları $[-10, 10]$ aralığından rastgele seçilen tam sayılar olan beş noktayı on bin kez seçin. Bu noktalardan geçen koniği ve türünü bulmak için examples/G2/conic paketini kullanın. Konikler içinde elips, hiperbol ve parabollerin oranı nedir? Dejenere olmayan her konik için, $P_1$ noktasındaki teğet doğrunun konikle bir kez kesiştiğini `Meets` ile kontrol edin.
:::

::: exercise exr:cnq-cylinder {level=4 source=dandelin1822}
Dandelin yöntemi silindir için de işe yarar. Bir düzlem, $x^2 + y^2 = r^2$ silindirinin ekseniyle $\beta \in (0, \pi/2)$ açısı yapsın. Yarıçapı $r$ olan iki küre kullanarak kesitin bir elips olduğunu ispatlayın. Elipsin odakları değme noktalarındadır, yarı eksenleri $r$ ve $r / \sin\beta$'dır, dış merkezliği ise $\cos\beta$'dır. Bunu koninin $\cos\beta / \cos\alpha$ dış merkezliğiyle karşılaştırın.
:::

::: exercise exr:cnq-apollonius {level=4 source=heath1896}
Orijini bir koniğin tepe noktasına, $x$ eksenini de koniğin eksenine koyun. $y^2 = 2px$ parabolünün $y^2 = \ell x$ biçiminde olduğunu, @sec:cnq-conics içindeki elips ve hiperbolün ise $\ell = 2b^2/a$ ve $d = 2a$ olmak üzere $y^2 = \ell x - (\ell / d) x^2$ ve $y^2 = \ell x + (\ell / d) x^2$ biçimlerinde olduğunu gösterin. Demek ki $y^2$, parabol için kenarları $\ell$ ve $x$ olan dikdörtgenin $\ell x$ alanına eşittir, elips için ondan küçüktür, hiperbol için ondan büyüktür. Apollonius'un üç eğrinin adlarını bundan nasıl aldığını Heath'in baskısında okuyun.
:::

::: exercise exr:cnq-sylvester {level=4 source=sylvester1852}
Sylvester'in başlığı gerçek ortogonal yerine koymalardan söz eder. Bir ortogonal yerine koymanın bir kuadratik formu köşegen yaptığını, ama yalnızca köşegen elemanların işaretlerinin sabit kaldığını gösterin. Tersinir bir doğrusal yerine koymayla birbirine bağlı iki köşegen form $\sum_i d_i y_i^2$ ve $\sum_i e_i z_i^2$ için pozitif ve negatif katsayıların sayılarının aynı olduğunu ispatlayın. İspatınızı Sylvester'inkiyle karşılaştırın.
:::

## Konuşalım

- Yunanlılar konikleri bir koninin kesitleri olarak tanımladı, okul onları odaklarla tanımlar, bu bölüm ise ikinci dereceden denklemlerle tanımlıyor. Her tanım neyi kolaylaştırır, neyi gizler?
- Beş nokta neden bir koniği belirler ama dokuz nokta bir kübik eğriyi belirler? Katsayıları sayın.
- Proje: altı katsayısından bir koniği çizen bir program yazın. Dejenere bir koniğin yakınında ne ters gider?
