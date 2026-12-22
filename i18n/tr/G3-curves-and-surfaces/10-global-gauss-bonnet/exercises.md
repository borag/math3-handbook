---
title: Alıştırmalar
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/exercises.md
source_hash: "5bc449df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ggb-polyhedra-chi {level=1}
Aşağıdakiler için $V$, $E$ ve $F$ sayılarını sayın ve $V - E + F$ değerini bulun:

1. bir küp;
2. bir düzgün sekizyüzlü;
3. bir üçgen üzerine kurulu prizma ve $n$ kenarlı bir çokgen üzerine kurulu prizma.

Sonra küpün her yüzünü bir köşegenle iki üçgene bölün ve $V - E + F$ değerini yeniden bulun.
:::

::: exercise exr:ggb-ellipsoid {level=1}
$S$, $x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$ elipsoidi olsun.

1. $\iint_S K\,dA$ değerini bulun.
2. $\boldsymbol{\gamma}$, $S$'nin koordinat düzlemlerinden biriyle, örneğin $z = 0$ ile kesiştiği bir eğri olsun. $S$'nin normalinin $\boldsymbol{\gamma}$ boyunca bu düzlemde kaldığını gösterin ve $\boldsymbol{\gamma}$'nın bir jeodezik olduğunu çıkarın.
3. $S$'nin $z \ge 0$ yarısı üzerinde ve $S$'nin $x, y, z \ge 0$ sekizde birlik bölgesindeki kısmı üzerinde $\iint K\,dA$ değerini bulun.
:::

::: exercise exr:ggb-saddle-index {level=1}
1. $(x, -y)$ düzlem alanının $\mathbf{0}$ noktasındaki indeksini doğrudan @def:winding-number ile bulun.
2. $h(x, y) = x^2 - y^2$ fonksiyonunun gradyanının ve $h(x, y) = xy$ fonksiyonunun gradyanının $\mathbf{0}$ noktasındaki indeksini bulun.
3. $h(x, y) = x^2 + y^2$ fonksiyonunun gradyanının ve $h(x, y) = -x^2 - y^2$ fonksiyonunun gradyanının $\mathbf{0}$ noktasındaki indeksini bulun.
:::

::: exercise exr:ggb-torus-grid {level=2}
$[0, 2\pi]^2$ karesini $m \times n$ küçük kareye bölün ve bunları @sec:ggb-triangulations kısmındaki haritayla dönel simide gönderin.

1. Simit üzerindeki köşeleri, ayrıtları ve kareleri sayın ve $V - E + F$ değerini bulun.
2. Her kareyi bir köşegenle iki üçgene bölün. $V$, $E$ ve $F$ değerlerini yeniden bulun.
3. $m = n = 2$ için üçgenlerin @def:ggb-triangulation anlamında bir üçgenleme oluşturmadığını, $m, n \ge 3$ için oluşturduğunu gösterin.
:::

::: exercise exr:ggb-genus-two-total {level=2}
$S$, cinsi $2$ olan kompakt bir yüzey olsun.

1. $\iint_S K\,dA$ değerini bulun.
2. $A$, $K$'nin $K > 0$ olan küme üzerindeki integrali, $B$ ise $K < 0$ olan küme üzerindeki integrali olsun. $A > 0$ ve $B = -4\pi - A$ olduğunu gösterin.
3. Her kompakt yüzey için $A \ge 4\pi$ olduğunu kabul edin; bu, @exr:gcv-total-at-least gibi ispatlanan bir olgudur. $B \le -8\pi$ olduğunu gösterin. Cinsi $g \ge 1$ olan bir yüzey için sınır nedir?
:::

::: exercise exr:ggb-hemisphere-geodesic {level=2}
Birim küre üzerinde @thm:ggb-gauss-bonnet-region kullanın.

1. Sınırı ekvator olan üst yarım küre için teoremi kontrol edin.
2. Üç çeyrek büyük çember, kürenin $x, y, z \ge 0$ sekizde birlik bölgesindeki kısmını sınırlar. Bu kısmın açılarını ve alanını bulun.
3. Kutuplarda $\varphi$ açısıyla buluşan iki meridyen bir küresel ikigeni sınırlar. Bu ikigenin alanını bulun.
4. Küre üzerinde açıları $\frac{\pi}{2}$, $\frac{\pi}{3}$ ve $\frac{\pi}{3}$ olan bir jeodezik üçgenin alanını bulun.
:::

::: exercise exr:ggb-euler-from-descartes {level=2}
Dışbükey bir $P$ çokyüzlüsü için Descartes teoremini (@thm:ggb-descartes) bildiğimizi, Euler formülünü bilmediğimizi varsayın.

1. $P$'nin bütün yüz açılarının toplamının $2\pi(E - F)$ olduğunu gösterin.
2. $V - E + F = 2$ olduğunu çıkarın.
3. Küp ve düzgün sekizyüzlü için her açı eksikliğini bularak Descartes teoremini kontrol edin.
:::

::: exercise exr:ggb-negative-genus {level=2}
1. Cinsi $g \ge 1$ olan kompakt bir yüzeyin $K < 0$ olan bir noktası olduğunu gösterin.
2. Her yerde $K \ge 0$ olan kompakt ve bağlantılı bir yüzeyin küreye difeomorf olduğunu gösterin.
3. Yarıçapları $a > r > 0$ olan dönel simit üzerinde $K < 0$ olan kümeyi ve bu kümenin alanını bulun.
:::

::: exercise exr:ggb-refinement {level=3}
$\mathcal{T}$, bir regüler bölgenin $V$ köşeli, $E$ ayrıtlı ve $F$ üçgenli bir üçgenlemesi olsun.

1. $\mathcal{T}$'nin barisentrik altbölüntüsü her ayrıtın ve her üçgenin içine bir köşe ekler ve her üçgeni altıya böler. $V'$, $E'$ ve $F'$ değerlerini bulun ve $\chi$'nin değişmediğini gösterin.
2. Orta nokta altbölüntüsü her ayrıtın içine bir köşe ekler ve kenarları üzerindeki yeni köşeleri birleştirerek her üçgeni dörde böler. Aynısını yapın.
3. Barisentrik altbölüntünün @thm:ggb-refinement teoremindeki hareketlerin bir sonucu olduğunu gösterin. Orta nokta altbölüntüsü de böyle bir sonuç müdür?
:::

::: exercise exr:ggb-closed-geodesics-sharp {level=3}
@prop:ggb-closed-geodesics-meet, $K > 0$ varsayar. Bu alıştırma, varsayımın gerekli olduğunu ve önermenin bir şey söylediğini gösterir.

1. $S$, profil eğrisinin ortasında düşey bir doğru parçası bulunan ve başka yerlerde dışbükey olan bir dönel yüzey olsun, böylece her yerde $K \ge 0$ olsun. Doğru parçasının üzerindeki kısımda yer alan iki paralelin kesişmeyen kapalı jeodezikler olduğunu gösterin.
2. Üç eksenin de farklı olduğu elipsoit üzerinde @exr:ggb-ellipsoid alıştırmasındaki üç eğri kapalı jeodeziklerdir. Önermenin söylediği gibi bunlardan herhangi ikisinin kesiştiğini gösterin.
3. Dönel simit üzerinde kesişmeyen iki kapalı jeodezik bulun ve ispatın hangi adımının orada başarısız olduğunu açıklayın.
:::

::: exercise exr:ggb-index-power {level=3}
Düzlemi karmaşık sayılarla, $z = x + iy$, bir alanı da karmaşık bir fonksiyonla özdeşleştirin.

1. $n \ge 1$ için $z^n$ alanının $0$ noktasında indeksinin $n$ olduğunu, $\bar{z}^n$ alanının indeksinin $-n$ olduğunu gösterin.
2. $f$, kökleri farklı olan $n$ dereceli bir polinom olsun. $f(z)$ alanının her kökte indeksinin $1$ olduğunu ve büyük bir çember boyunca dolanım sayısının $n$ olduğunu gösterin.
3. $n \ge 1$ dereceli bir polinomun bir kökü olduğunu çıkarın ve @thm:ggb-poincare-hopf ile karşılaştırın.
:::

::: exercise exr:ggb-genus-from-gb {level=3}
@lem:ggb-gluing kullanın.

1. $T_k$, $k$ ayrık küçük kalotun içleri çıkarılmış dönel simit olsun. $\chi(T_k) = -k$ olduğunu gösterin.
2. Cinsi $g \ge 2$ olan bir yüzey, sınır çemberleri boyunca bir sıra hâlinde yapıştırılmış $T_1$'in iki kopyasının ve $T_2$'nin $g - 2$ kopyasının birleşimidir. @def:ggb-genus kullanmadan $\chi = 2 - 2g$ olduğunu çıkarın.
3. Böyle bir yüzeyin toplam eğriliğini çıkarın.
:::

::: exercise exr:ggb-bonnet1848 {level=4 source=bonnet1848}
Bonnet, yüzeylerin genel teorisi üzerine 1848 tarihli makalesinde [@bonnet1848] Gauss'un jeodezik üçgenler üzerindeki teoremini, bir yüzey üzerindeki herhangi bir kapalı eğriyle sınırlanan bir bölgeye genişletir. Sınırın jeodezik eğriliğini, yani eğrinin teğet düzlemde görülen eğriliğini kullanır. Bu eğriliğin sınır boyunca integrali ile bölgenin integral eğriliğinin toplamının, disk tipindeki bir bölge için $2\pi$ olduğunu bulur.

1. Bonnet'nin ifadesini @thm:lgb-gauss-bonnet teoremindeki gösterimle yazın. Köşelerin bu ifadedeki rolü nedir?
2. Bundan Gauss'un, bir jeodezik üçgenin açılarının toplamının $\pi$ artı integral eğrilik olduğunu söyleyen teoremini çıkarın.
3. Bonnet disk tipindeki bölgeleri ele alır. İki kapalı eğri arasındaki bir şerit için ve kompakt bir yüzey için hangi terim eklenmelidir? @thm:ggb-gauss-bonnet-region ile karşılaştırın.
:::

::: exercise exr:ggb-poincare1885 {level=4 source=poincare1885}
Poincaré, diferansiyel denklemlerle tanımlanan eğriler üzerine makalesinin üçüncü kısmında [@poincare1885] cinsi $p$ olan kapalı bir yüzey üzerindeki bir vektör alanının akış çizgilerini inceler. Bir sıfıra düğüm (nœud), odak (foyer) ya da eyer (col) der ve $N + F - C = 2 - 2p$ olduğunu ispatlar; burada $N$, $F$ ve $C$ düğümlerin, odakların ve eyerlerin sayılarıdır.

1. $(x, y)$, $(-x, -y)$ ve $(x - y, x + y)$ düzlem alanlarının indeksinin $1$, $(x, -y)$ alanının indeksinin $-1$ olduğunu gösterin. Bunlardan hangileri düğüm, odak ve eyerdir?
2. Sıfırları bu üç türden olan alanlar için Poincaré formülünü @thm:ggb-poincare-hopf ve @prop:ggb-genus-chi ile çıkarın.
3. Dönel simidi yan yatırın ve $\mathbf{w}$ yüksekliğin gradyanı olsun. Sıfırlarını ve türlerini bulun ve formülü kontrol edin.
:::

::: exercise exr:ggb-hopf1927 {level=4 source=hopf1927}
Hopf, “Vektorfelder in n-dimensionalen Mannigfaltigkeiten” adlı makalesinde [@hopf1927] herhangi bir boyuttaki kapalı bir manifold üzerinde, yalıtılmış sıfırları olan bir vektör alanının indekslerinin toplamının Euler karakteristiği olduğunu ispatlar. Bu sayı, $V - E + F$ ile aynı biçimde bir hücre ayrışımıyla tanımlanır.

1. $\mathbb{R}^4$ içindeki $x_1^2 + x_2^2 + x_3^2 + x_4^2 = 1$ küresi üzerinde $\mathbf{w}(\mathbf{x}) = (-x_2, x_1, -x_4, x_3)$ alanının teğet olduğunu ve sıfırı olmadığını gösterin. Hopf teoremi bu kürenin Euler karakteristiği hakkında ne söyler?
2. $x_1^2 + x_2^2 = 1$ çemberi üzerinde sıfırı olmayan bir alan bulun ve aynı fikrin $S^2$ üzerinde neden başarısız olduğunu açıklayın.
3. $n$ boyutlu kürenin Euler karakteristiğinin $1 + (-1)^n$ olduğunu bilerek, tüylü top teoreminin boyutu çift sayı olan kürelerde neden geçerli, boyutu tek sayı olan kürelerde neden geçersiz olduğunu açıklayın.
:::

::: exercise exr:ggb-rado1925 {level=4 source=rado1925}
Radó 1925'te her yüzeyin bir üçgenlemesi olduğunu ispatladı [@rado1925]. Bu alıştırma, kompakt bir yüzeyin üçgenlemesinin en az kaç köşesi olabileceğini sorar.

1. Bir üçgenlemede her köşe çifti en çok bir ayrıtla birleştirilir. $E \le V(V - 1)/2$ olduğunu gösterin.
2. Kompakt bir yüzey için $3F = 2E$'dir. $E = 3(V - \chi)$ olduğunu gösterin.
3. Kürenin bir üçgenlemesinde $V \ge 4$, simidin bir üçgenlemesinde $V \ge 7$ olduğunu çıkarın. @sec:ggb-triangulations kısmındaki hangi üçgenlemeler bu sınırlara ulaşır?
:::

::: exercise exr:ggb-mesh-compute {level=2 compute=true}
`examples/G3/mesh` paketinin `Slab`, `EulerCharacteristic` ve `DefectSum` fonksiyonlarını kullanın.

1. @sec:ggb-discrete kısmındaki tabloyu yeniden üretin.
2. `Slab(2)` ağının her köşesini uzunluğu en çok $0.1$ olan rastgele bir vektörle kaydırın. Her açı eksikliğinin değiştiğini ama toplamın yuvarlama hatası farkıyla $-4\pi$ kaldığını gösterin.
3. `Slab(0)` ağından bir üçgeni çıkarın. Yeni ağın $V - E + F$ değerini ve eksikliklerinin toplamını bulun ve $2\pi\chi$ ile arasındaki farkı açıklayın.
:::

::: exercise exr:ggb-lean {level=2 lean=true}
Simidin bir üçgenlemesinde $3F = 2E$ ve $V - E + F = 0$ vardır ve her köşe çifti en çok bir ayrıtla birleştirilir. $E = 3V$ ve $V \ge 7$ olduğunun ispatını tamamlayın. `omega` ve `nlinarith` taktikleri yardımcı olur.

```lean
example (V E F : ℤ) (hV : 0 < V) (hF : 3 * F = 2 * E) (hχ : V - E + F = 0)
    (hK : 2 * E ≤ V * (V - 1)) : E = 3 * V ∧ 7 ≤ V := by
  sorry
```
:::

::: lean exr:ggb-lean
:::
