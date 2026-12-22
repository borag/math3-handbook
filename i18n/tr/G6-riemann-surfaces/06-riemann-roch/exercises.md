---
title: "Alıştırmalar"
source: content/G6-riemann-surfaces/06-riemann-roch/exercises.md
source_hash: "fb7c5683"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Metindeki gibi, $X$, cinsi $g$ olan kompakt bir Riemann yüzeyi ve $K$, $X$ üzerinde bir kanonik bölendir.

::: exercise exr:rroc-sphere-spaces {level=1}
@thm:rroc-riemann-roch teoremini kullanarak $\mathbb{P}^1$ üzerindeki her $D$ böleni için $l(D) = \max(0, \deg D + 1)$ olduğunu gösterin.
:::

::: exercise exr:rroc-torus-terms {level=1}
$X = \mathbb{C}/\Lambda$ olsun. $l(K)$, $h^1(0)$, $h^1([0])$ ve $h^1(-[0])$'ı bulun.
:::

::: exercise exr:rroc-sphere-gaps {level=1}
$a \in \mathbb{C}$ olsun. $n \geq 0$ için $\mathbb{P}^1$ üzerinde $L(n [a])$'nın bir tabanını bulun. @def:rroc-gap tanımından, $[a]$'da boşluk olmadığını çıkarın.
:::

::: exercise exr:rroc-h1-sphere {level=1}
1. $\mathbb{P}^1$ üzerinde her $n$ tam sayısı için $h^1(n \infty)$'u bulun.
2. $\mathbb{P}^1$ üzerinde $D = -3 [0]$ olsun. $\Omega(D)$'nin bir tabanını ve $\mathcal{R}$'de $H^1(D)$'nin dual tabanını temsil eden aileler bulun.
:::

::: exercise exr:rroc-base-points {level=2}
1. @thm:rroc-riemann-roch teoreminden $\deg D > 2g - 2$ için $l(D) = \deg D + 1 - g$ olduğunu çıkarın.
2. $\deg D = 2g - 1$ ve $p \in X$ olsun. $p$'nin ancak ve ancak $D \sim K + p$ ise $|D|$'nin bir taban noktası olduğunu gösterin. $g \geq 1$ olduğunu varsayın.
3. @prop:rroc-large-degree önermesinin 2. maddesindeki $2g$ sınırının $g \geq 1$ için düşürülemeyeceğini çıkarın.
:::

::: exercise exr:rroc-genus-one-degree-two {level=2}
$g = 1$ ve $p, q \in X$ olsun.

1. $X$'in, derecesi $2$ olan ve kutupları $p$ ile $q$ olan ya da $p = q$ ise $p$'de çift katlı bir kutbu olan bir meromorf fonksiyonu olduğunu gösterin.
2. Böyle bir fonksiyonun kaç dallanma noktası vardır?
:::

::: exercise exr:rroc-degree-one {level=2}
$f$, $X$ üzerinde, mertebesi $1$ olan yalnız bir $p$ kutbu olan bir meromorf fonksiyon olsun. Büyük $n$ için $l(np)$'yi $\deg (np) + 1 - g$ ile karşılaştırarak $g = 0$ olduğunu gösterin. @cor:brc-simple-pole sonucunu kullanmayın.
:::

::: exercise exr:rroc-gaps-seven {level=2}
$X$, $y^2 = x^7 - 1$ yüzeyi olsun.

1. $\infty$'daki boşlukları ve ağırlığı $x$ ve $y$'nin kutup mertebelerinden bulun.
2. $\infty$'daki her $n$ boşluğu için, $\infty$'daki mertebesi $n - 1$ olan bir holomorf diferansiyel bulun.
3. $(1, 0)$'daki boşlukları ve $(0, i)$'deki boşlukları bulun.
:::

::: exercise exr:rroc-genus-two-pairs {level=2}
$g = 2$ ve $p, q \in X$ olsun.

1. $p + q$ bir kanonik bölense $l(p + q) = 2$, aksi hâlde $l(p + q) = 1$ olduğunu gösterin.
2. $y^2 = x^5 - 1$ için birinci türden bütün $p, q$ ikililerini betimleyin.
:::

::: exercise exr:rroc-torus-principal-parts {level=2}
$a_1, \dots, a_k$, $\mathbb{C}/\Lambda$'nın farklı noktaları ve $c_1, \dots, c_k \in \mathbb{C}$ olsun.

1. Esas kısımları $c_i/(z - a_i)$ olan ve başka kutbu olmayan bir eliptik fonksiyonun ancak ve ancak $c_1 + \dots + c_k = 0$ ise var olduğunu gösterin.
2. $a \in \mathbb{C}$ ve $2a \notin \Lambda$ olsun. Şu fonksiyonun kutuplarını ve esas kısımlarını bulun:
$$ \frac{\wp'(z) + \wp'(a)}{\wp(z) - \wp(a)} . $$
:::

::: exercise exr:rroc-exact-sequence {level=3}
$D \leq E$, $X$ üzerinde bölenler olsun.

1. Şu dizideki doğal dönüşümlerin
$$ 0 \to L(D) \to L(E) \to \mathcal{R}(E)/\mathcal{R}(D) \to H^1(D) \to H^1(E) \to 0 $$
iyi tanımlı olduğunu ve dizinin tam olduğunu, yani her dönüşümün görüntüsünün bir sonrakinin çekirdeği olduğunu gösterin.
2. Bu diziden ve $h^1(0) = g$'den @thm:rroc-first-form teoremini çıkarın.
:::

::: exercise exr:rroc-period-proof {level=3}
Bu, @thm:rroc-riemann-roch teoreminin efektif bir $D$ böleni için ikinci bir ispatıdır. $H^1(D)$'yi kullanmaz. $\tilde\sigma$ ve $W(D)$ Kısım 6.2'deki gibi olsun.

1. $\theta_1, \theta_2 \in \Omega(X)$ ile $\beta = \theta_1 + \bar\theta_2$ olsun ve bütün $\sigma \in W(D)$ için $\int_X \tilde\sigma \wedge \beta = 0$ olduğunu varsayın. $\theta_2 = 0$ olduğunu gösterin.
2. $\theta \in \Omega(X)$ ve $p_i$ noktalarının yakınındaki ilkelleri $G_i$ olan $\sigma \in W(D)$ için $\int_X \tilde\sigma \wedge \theta = 2 \pi i \sum_i \operatorname{Res}_{p_i} (G_i \theta)$ olduğunu gösterin.
3. $W(D)$'nin $H^1(X; \mathbb{C})$'deki görüntüsünün koboyutunun $\dim \Omega(D)$ olduğunu çıkarın ve teoremi ispatlayın.
:::

::: exercise exr:rroc-genus-two-equation {level=3}
$g = 2$ olsun ve $p$, $X$'in bir Weierstrass noktası olsun.

1. Kutuplarının mertebeleri $2$ ve $5$ olan $x \in L(2p)$ ve $y \in L(5p)$ fonksiyonlarının, derecesi $5$ olan bir $h$ polinomu için $y^2 = h(x)$ olacak biçimde var olduğunu gösterin. $L(10p)$'deki fonksiyonları sayın.
2. $h$'nin köklerinin birbirinden farklı olduğunu gösterin.
3. $X$'in kompakt $y^2 = h(x)$ yüzeyine biholomorf olduğunu gösterin.
:::

::: exercise exr:rroc-clifford-cases {level=3}
$g \geq 2$ olsun.

1. $0 \leq \deg D \leq 2g - 2$ olan her $D$ için, $l(K - D) = 0$ olduğunda da, $l(D) \leq \frac{1}{2} \deg D + 1$ olduğunu gösterin.
2. $p$, derecesi $2$ olan bir $X \to \mathbb{P}^1$ holomorf dönüşümünün bir dallanma noktası olsun. $0 \leq k \leq g - 1$ için $l(2kp) = k + 1$ olduğunu gösterin.
3. $X$'in ancak ve ancak $X$ üzerinde $\deg D = 2$ ve $l(D) = 2$ olan bir $D$ böleni varsa hipereliptik olduğunu gösterin.
4. Pürüzsüz bir düzlem kuartiğinin hipereliptik olmadığını gösterin. Ağırlıkları karşılaştırın.
:::

::: exercise exr:rroc-weil {level=4 source=weil1938}
Weil teoremi integraller ve rezidüler olmadan ispatladı. Bu alıştırmada @thm:rroc-first-form teoremini kullanın, ama @lem:rroc-functionals dışında Kısım 6.4'ü kullanmayın. $\mathcal{W}$, $\mathcal{M}(X)$ üzerinde ve $\varphi$'ye bağlı olabilen bir $D$ böleni için $\mathcal{R}(D)$ üzerinde $0$ olan $\varphi \colon \mathcal{R} \to \mathbb{C}$ doğrusal dönüşümlerinin kümesi olsun.

1. $\mathcal{W}$'nin, $(f \varphi)(r) = \varphi(f r)$ ile, $\mathcal{M}(X)$ cismi üzerinde $1$ boyutlu bir vektör uzayı olduğunu gösterin.
2. $\varphi \in \mathcal{W}$ sıfırdan farklı olsun ve $\mathcal{R}(D)$ üzerinde $\varphi = 0$ olduğunu varsayın. $l(D) \leq g$ olduğunu gösterin ve $\deg D \leq 2g - 1$ olduğunu çıkarın.
3. Bu $D$'ler arasında bir en büyüğünün bulunduğunu gösterin. Ona $\operatorname{div} \varphi$ deyin ve $f \neq 0$ için $\operatorname{div}(f \varphi) = \operatorname{div} f + \operatorname{div} \varphi$ olduğunu gösterin.
4. $W = \operatorname{div} \varphi$ olsun. Her $D$ böleni için $h^1(D) = l(W - D)$ olduğunu ve $l(W) = g$ ile $\deg W = 2g - 2$ olduğunu gösterin.
:::

::: exercise exr:rroc-brill-noether {level=4 source=brillnoether1874}
Brill ve Noether, bir düzlem eğrisi üzerinde başka eğrilerin kestiği nokta gruplarını inceledi. $D = p_1 + \dots + p_d$, farklı noktalarla, olsun; $\omega_1, \dots, \omega_g$, $g \geq 1$ ile, $\Omega(X)$'in bir tabanı olsun; $p_i$ yakınında $\omega_j = h_{ij} \, dz_i$ olsun ve $B$, $h_{ij}(p_i)$ sayılarının matrisi olsun.

1. $l(D) = d + 1 - \operatorname{rank} B$ olduğunu, dolayısıyla @exr:divl-brill-noether alıştırmasındaki sınırın bir eşitlik olduğunu gösterin.
2. $D + D' \sim K$ olsun. $l(D) - l(D') = \frac{1}{2} (\deg D - \deg D')$ karşılıklılığını ispatlayın.
3. $C$ pürüzsüz bir düzlem kuartiği olsun. $C$'nin bir doğru üzerinde bulunan farklı üç noktası için, bir doğru üzerinde bulunmayan üç noktası için ve $C$'ye teğet olmayan bir doğrunun dört noktası için $l(D)$'yi bulun.
:::

::: exercise exr:rroc-compute {level=2 compute=true}
Go paketi `riemannroch`'u ya da @alg:rroc-table algoritmasına göre yazdığınız kendi programınızı kullanın.

1. $1 \leq g \leq 4$ ve $0 \leq n \leq 4g$ için $y^2 = x^{2g + 1} - 1$ üzerinde $l(n \infty)$'un tablosunu yapın ve teoremi her satırda kontrol edin.
2. Boşlukları okuyun ve onları $1, 3, \dots, 2g - 1$ ile karşılaştırın.
3. $g = 4$ için $l(n \infty) - (n + 1 - g)$'nin en büyük değerini ve bunun $0$ olduğu ilk $n$'yi bulun.
:::

::: exercise exr:rroc-lean-count {level=2 lean=true}
$y^2 = x^5 - 1$ üzerinde, $j \leq 1$ ve $2i + 5j \leq 10$ olan $x^i y^j$ tek terimlileri $L(10 \infty)$'un bir tabanını oluşturur. Bunlardan $9 = 10 + 1 - 2$ tane olduğunu Lean'de ispatlayın.

```lean
import Mathlib.Data.Finset.Prod

example : ((Finset.range 6 ×ˢ Finset.range 2).filter
    (fun p => 2 * p.1 + 5 * p.2 ≤ 10)).card = 9 := by
  sorry
```
:::
