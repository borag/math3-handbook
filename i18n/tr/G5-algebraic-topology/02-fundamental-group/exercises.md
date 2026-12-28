---
title: "Alıştırmalar"
source: content/G5-algebraic-topology/02-fundamental-group/exercises.md
source_hash: "1c15aa49"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fgrp-star-shaped {level=1}
$a \in A$ noktasından $A$'nın her noktasına giden doğru parçası $A$ içindeyse, $A \subseteq \mathbb{R}^n$ kümesine $a$'ya göre yıldız biçimli denir. $A$'nın basit bağlantılı olduğunu gösterin. $a$'daki bir ilmekten sabit ilmeğe giden yol homotopisini yazın. Sonra başka bir $x_0$ noktasındaki bir ilmeği @thm:fgrp-basepoint ile ele alın.
:::

::: exercise exr:fgrp-power-degree {level=1}
$n \ge 1$ olsun. $n$ çarpanla $\omega_n \simeq_p \omega_1 \cdot \omega_1 \cdots \omega_1$ olduğunu, dolayısıyla $[\omega_1]^n = [\omega_n]$ olduğunu gösterin. $n \in \mathbb{Z}$ için $g \colon S^1 \to S^1$, karmaşık gösterimle $g(z) = z^n$ olsun. $g \circ \omega_1 = \omega_n$ olduğunu ve $g_*$'ın $\pi_1(S^1, (1, 0)) \cong \mathbb{Z}$ üzerinde $n$ ile çarpma olduğunu gösterin. Hangi $n$ için $g_*$ bir izomorfizmadır?
:::

::: exercise exr:fgrp-torus-meridian {level=1}
$a$, @ex:fgrp-torus-loops örneğindeki meridyen olsun. Hangi $m$ ve $n$ tam sayıları için $(\omega_m, \omega_n)$ ilmeği $a$'ya yol homotoptur? $s \mapsto (\omega_1(s), \omega_1(2s(1 - s)))$ ilmeğinin $a$'ya yol homotop olduğunu ve önce $a \cdot b$'yi, sonra $\bar{b}$'yi giden ilmeğin de öyle olduğunu gösterin.
:::

::: exercise exr:fgrp-punctured-plane {level=1}
$\gamma(s) = (3 \cos 2\pi s, \sin 2\pi s)$ elipsinin $0$ etrafındaki derecesini ve $\gamma - (5, 0)$ ilmeğinin $0$ etrafındaki derecesini hesaplayın. $\mathbb{R}^2 \setminus \{ 0 \}$'da $(1, 0)$ noktasındaki iki ilmeğin, ancak ve ancak $0$ etrafındaki dereceleri aynıysa yol homotop olduğunu gösterin.
:::

::: exercise exr:fgrp-lean-circle {level=1 lean=true}
Çemberin temel grubunun $\mathbb{Z}$ olduğunu Lean'de ispatlayın. Mathlib'de çember `AddCircle (1 : ℝ)`, yani $1$ modülünde doğrudur ve `x` noktasındaki temel grup `FundamentalGroup (AddCircle (1 : ℝ)) x` ile yazılır. Bu, çarpımsal bir gruptur, bu yüzden $\mathbb{Z}$, `Multiplicative ℤ` olarak görünür.

```lean
import Mathlib.Topology.Covering.FundamentalGroupCircle

example (x : AddCircle (1 : ℝ)) :
    Nonempty (FundamentalGroup (AddCircle (1 : ℝ)) x ≃* Multiplicative ℤ) := by
  sorry
```
:::

::: lean exr:fgrp-lean-circle
:::

::: exercise exr:fgrp-basepoint-iso {level=2}
$h$, $x_0$'dan $x_1$'e ve $k$, $x_1$'den $x_2$'ye bir yol olsun. $\beta_{h \cdot k} = \beta_k \circ \beta_h$ olduğunu ve $h$, $[h] = 1$ olan bir ilmek olduğunda $\beta_h$'nin birim dönüşüm olduğunu gösterin. Buradan $\beta_h$'nin, tersi $\beta_{\bar{h}}$ olan bir izomorfizma olduğu sonucunu bir kez daha çıkarın. Her adımda kullandığınız yol homotopilerini açıkça yazın.
:::

::: exercise exr:fgrp-product-group {level=2}
@prop:fgrp-product ispatını bütün yol homotopileriyle açıkça yazın. Sonra $n$ boyutlu $(S^1)^n$ simidinin, $S^1 \times S^2$'nin, $S^1 \times D^2$'nin ve $S^1 \times I$ silindirinin $\pi_1$'ini hesaplayın. Bu uzaylardan hangileri basit bağlantılıdır?
:::

::: exercise exr:fgrp-abelian-basepoint {level=2}
$X$ yol bağlantılı olsun. $\pi_1(X, x_0)$'ın, ancak ve ancak her $x_1$ noktası için, $x_0$'dan $x_1$'e giden herhangi iki $h$ ve $h'$ yolu için $\beta_h = \beta_{h'}$ ise değişmeli olduğunu gösterin.
:::

::: exercise exr:fgrp-topological-group {level=2}
$G$, birim elemanı $e$ olan bir topolojik grup olsun (@def:spq-topological-group). $e$'deki $f$ ve $g$ ilmekleri için $(f \ast g)(s) = f(s) g(s)$ olsun; çarpım $G$'dedir. $f \cdot g \simeq_p f \ast g \simeq_p g \cdot f$ olduğunu gösterin. $f \cdot g$'yi $(f \cdot c_e) \ast (c_e \cdot g)$ olarak yazın. $\pi_1(G, e)$'nin değişmeli olduğu sonucunu çıkarın ve bunu $S^1 \subseteq \mathbb{C}$ ve simit için kontrol edin.
:::

::: exercise exr:fgrp-simply-connected-paths {level=2}
Yol bağlantılı bir $X$ uzayının, ancak ve ancak $X$'te uçları aynı olan herhangi iki yol yol homotop ise basit bağlantılı olduğunu gösterin.
:::

::: exercise exr:fgrp-mobius-boundary {level=2}
$M$, @ex:htpy-mobius örneğindeki Möbius şeridi, $C$ onun orta çemberi ve $E$ sınırı, yani iki $y = \pm 1$ kenarının görüntüsü olsun. $E$'nin bir çember olduğunu ve $E$ boyunca bir kez dolanan bir ilmeğin, $M$'de, $C$ boyunca iki kez dolanan bir ilmeğe homotop olduğunu gösterin. Buradan $E \to M$ içerme dönüşümünün $\mathbb{Z}$ üzerinde $2$ ile çarpmayı indüklediği ve $M$'nin $E$ üzerine bir retraksiyonu olmadığı sonucunu çıkarın.
:::

::: exercise exr:fgrp-compute-polygons {level=2 compute=true}
`winding` Go paketinin `Steps`, `Crossings` ve `Signs` fonksiyonlarını şu çokgen ilmekler üzerinde kullanın. Birincisi, köşeleri bu sırayla $(-0.8, -1.1)$, $(-0.8, 0.9)$, $(1.2, 0.9)$ ve $(1.2, -1.1)$ olan karedir. Sonra @ex:fgrp-pentagram örneğindeki beş köşeli yıldızı ve bir köşesi $(1, 0)$'da olacak biçimde döndürülmüş aynı yıldızı alın. Sonra $\omega_3$'ün $12$ köşeli çokgenini ve $\omega_{-2}$'nin $9$ köşeli çokgenini alın. Sonuncusu, köşeleri $(2, -1)$, $(2, 1)$, $(3, 1)$ ve $(3, -1)$ olan karedir. Dereceleri, açı toplamlarını ve yukarı ve aşağı doğru kesişmelerin sayılarını verin. Sonra $\omega_n$'nin $m$ köşeli çokgeninin derecesinin neden yalnızca $m > 2|n|$ olduğunda $n$ olduğunu açıklayın.
:::

::: exercise exr:fgrp-homotopy-lifting {level=3}
@prop:fgrp-homotopy-lifting önermesinin varlık kısmı için, ızgara gerektirmeyen bir formülle ikinci bir ispat verin. $|z - z'| < \delta$ olduğunda $|F(z) - F(z')| < 2$ olacak biçimde bir $\delta > 0$ ve bir $N > \sqrt{2} / \delta$ tam sayısı seçin. $z \in I \times I$ için $z_k = (k/N) z$ olsun. Şunu tanımlayın:
$$ \tilde{F}(z) = \tilde{x}_0 + \frac{1}{2\pi} \sum_{k=0}^{N-1} \sigma(F(z_k), F(z_{k+1})) , $$
burada $\sigma$, @eq:fgrp-step içindeki işaretli açıdır. $\tilde{F}$'nin sürekli olduğunu ve $p \circ \tilde{F} = F$ olduğunu gösterin.
:::

::: exercise exr:fgrp-borsuk-ulam {level=3}
1. Her $z$ için $h(-z) = h(z)$ ise bir $h \colon S^1 \to S^1$ dönüşümüne çift dönüşüm denir. @lem:fgrp-odd-degree ispatındaki gibi, çift bir dönüşümün derecesinin çift sayı olduğunu gösterin. Derecesi $2$ olan bir çift dönüşüm verin.
2. @thm:fgrp-borsuk-ulam-two ispatının bir adımını kontrol edin. $(x_1, x_2, x_3) \mapsto (x_1, x_2)$ izdüşümünün kapalı üst yarım küreyi $D^2$ üzerine homeomorf olarak gönderdiğini gösterin ve ispattaki $h$ kısıtlamasının derecesinin $0$ olduğu sonucunu çıkarın.
3. $S^2$, üç kapalı $F_1$, $F_2$, $F_3$ kümesinin birleşimiyse, bunlardan birinin iki antipodal nokta içerdiği sonucunu çıkarın. $x \mapsto (d(x, F_1), d(x, F_2))$ dönüşümünü kullanın.
:::

::: exercise exr:fgrp-sphere {level=3}
@prop:fgrp-sphere önermesini ispatlayın. Önce $n \ge 1$ için $S^n$'nin yol bağlantılı olduğunu gösterin. Sonra önermenin ifadesinden sonraki planı uygulayın. $x \mapsto x / (x \cdot v)$ merkezî izdüşümünün $\{ x : x \cdot v > 0 \}$ açık yarım küresini $\{ y : y \cdot v = 1 \}$ düzlemi üzerine homeomorf olarak gönderdiğini ve büyük çember yaylarını doğru parçalarına götürdüğünü gösterin. $n \ge 2$ olduğunda büyük çemberlerin sonlu bir birleşiminin $S^n$'yi örtmediğini gösterin.
:::

::: exercise exr:fgrp-no-fixed-point {level=3}
$g \colon S^1 \to S^1$, sabit noktası olmayan bir dönüşüm olsun. $g(z)$'yi, $g(z)$'den $-z$'ye giden ve $z$'den kaçınan yay boyunca hareket ettiren bir homotopiyle, $g$'nin $z \mapsto -z$ antipodal dönüşümüne homotop olduğunu gösterin. $\deg g = 1$ sonucunu çıkarın. Derecesi $1$'den farklı bir $S^1 \to S^1$ dönüşümünün bir sabit noktası olduğunu da gösterin.
:::

::: exercise exr:fgrp-poincare {level=4 source=poincare1895}
Poincaré, *Analysis situs*'un 12. kısmında, bir manifoldun noktalarının birden çok değeri olan birkaç fonksiyonunun değerlerini izler. Nokta kapalı bir kontur boyunca dolanıp geri geldiğinde değerler yer değiştirir ya da değişir ve bu değişimler bir grup oluşturur. Bunu $X = \mathbb{C} \setminus \{ 0 \}$ için bu bölümün diliyle yazın. $\log z$'yi, $0$ değerinden başlayarak $1$'deki bir $\gamma$ ilmeği boyunca sürdürün ve $2\pi i \deg \gamma$ değeriyle geri geldiğini gösterin. $\sqrt{z}$'yi aynı biçimde sürdürün ve $(-1)^{\deg \gamma}$ ile çarpılmış olarak geri geldiğini gösterin. Buradan $\pi_1(X, 1)$'den biri $\mathbb{Z}$ üzerine, öteki $\{ \pm 1 \}$ üzerine giden iki homomorfizma elde edin ve böyle bir değişimler grubunun neden her zaman $\pi_1$'in bir bölüm grubu olduğunu açıklayın.
:::

::: exercise exr:fgrp-borsuk-antipodes {level=4 source=borsuk1933}
Borsuk 1933'te, $S^n$ kapalı $n + 1$ kümenin birleşimiyse bunlardan birinin iki antipodal nokta içerdiğini ispatladı. @exr:fgrp-borsuk-ulam alıştırmasının 3. maddesi $n = 2$ durumunu ispatlar. $n = 2$ için $n + 1$ sayısının olabilecek en iyi sayı olduğunu gösterin: merkezi $0$ olan düzgün bir dörtyüzlünün dört yüzünü merkezden $S^2$ üzerine izdüşürün. Bu dört kapalı kümeden hiçbirinin iki antipodal nokta içermediğini gösterin. Sonra $f(-x) = -f(x)$ olan her $S^2 \to \mathbb{R}^2$ dönüşümünün bir sıfırı olduğunu gösterin.
:::
