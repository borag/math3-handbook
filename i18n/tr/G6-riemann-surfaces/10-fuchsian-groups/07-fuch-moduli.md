---
title: "Modül uzayları"
source: content/G6-riemann-surfaces/10-fuchsian-groups/07-fuch-moduli.md
source_hash: "9d2fab76"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cinsi $g \geq 1$ olan kompakt bir yüzey $g$ ile belirlenmez. Bu kısım, cinsi $g$ olan kaç yüzey olduğunu sorar. $g = 1$ için tam bir yanıtımız vardır.

## Simitler

::: proposition prop:fuch-moduli-tori (Simitlerin uzayı) {lean="none: the proof lifts a biholomorphic map between tori to an affine map of the plane, and Mathlib has no such lifting"}
$\tau \mapsto \mathbb{C}/\Lambda_\tau$ dönüşümü, $H/\operatorname{PSL}(2, \mathbb{Z})$'den, biholomorf dönüşümler farkıyla simitlerin kümesi üzerine birebir örten bir dönüşüm verir. Demek ki $j$, bu kümeden $\mathbb{C}$ üzerine birebir örten bir dönüşüm verir.
:::

::: proof
Her kafes, $\tau \in H$ olan bir $\Lambda_\tau$'ya benzerdir ve benzer kafesler biholomorf simitler verir. Tersine, $f \colon \mathbb{C}/\Lambda \to \mathbb{C}/\Lambda'$ biholomorf olsun. $\mathbb{C} \to \mathbb{C}/\Lambda$ ile bileşkesi bir $\tilde{f} \colon \mathbb{C} \to \mathbb{C}$ dönüşümüne yükselir ve $f^{-1}$'in bir yükseltmesi, bir öteleme farkıyla, bir ters verir. Demek ki $\tilde{f}(z) = az + b$'dir. $\omega \in \Lambda$ için $\tilde{f}(z + \omega) - \tilde{f}(z) = a \omega$ farkı $\Lambda'$'dadır. Demek ki $a \Lambda \subset \Lambda'$'dır ve $f^{-1}$ için aynısı $a \Lambda = \Lambda'$ verir. @prop:ell-similar-lattices gereğince $\Lambda_\tau$ ve $\Lambda_{\tau'}$ kafesleri ancak ve ancak $\tau$ ile $\tau'$ aynı yörüngede ise benzerdir. Son iddia @prop:fuch-j-invariant önermesidir.
:::

Demek ki simitler tek bir karmaşık parametreye bağlıdır. Kare simit ve altıgen simit, iki eliptik nokta olan $i$ ve $\rho$'dur. Bunlar, $0$'ı sabit bırakan ek otomorfizmaları olan simitlerdir.

## Cinsi en az iki olan yüzeyler

$\mathcal{M}_g$, biholomorf dönüşümler farkıyla, cinsi $g$ olan kompakt Riemann yüzeylerinin kümesi, yani cinsi $g$ olan **Riemann yüzeylerinin modül uzayı** (moduli space of Riemann surfaces) olsun. Riemann, cinsi $g \geq 2$ olan bir yüzeyin $3g - 3$ karmaşık parametreye bağlı olduğunu buldu. Bu sayı Riemann-Roch'tan da gelir. Bir *holomorf kuadratik diferansiyel* yerel olarak, $f$ holomorf olmak üzere, $f(z) \, dz^2$'dir. Bunlar, $K = (\omega)$ olan bir $\omega \neq 0$ holomorf diferansiyeli için, $\omega^2$'ye bölündükten sonra $L(2K)$'deki fonksiyonlardır.

::: proposition prop:fuch-moduli-count (Kuadratik diferansiyeller) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
Cinsi $g \geq 2$ olan kompakt bir Riemann yüzeyi üzerinde holomorf kuadratik diferansiyeller, boyutu $l(2K) = 3g - 3$ olan bir vektör uzayı oluşturur.
:::

::: proof
@prop:rroc-canonical gereğince $\deg 2K = 4g - 4$'tür; bu, $2g - 2$'den büyüktür. Demek ki @prop:rroc-large-degree gereğince $l(2K) = 4g - 4 + 1 - g = 3g - 3$'tür.
:::

$g = 1$ için $K = 0$ ve $l(2K) = 1$'dir; bu yine parametrelerin sayısıdır. Aşağıdaki olguları ispatsız ifade ediyoruz. $X$'in kuadratik diferansiyelleri, $X$'in karmaşık yapısının küçük değişimlerini betimler [@teichmuller1940] ve $\mathcal{M}_g$, karmaşık boyutu $3g - 3$ olan bir uzaydır. $H/\operatorname{PSL}(2, \mathbb{Z})$'nin $i$ ve $\rho$'da özel noktaları olduğu gibi, bu uzayın da otomorfizmaları olan bazı yüzeylerde tekil noktaları vardır. Bunlar işaretlemeyle giderilir. $X$'in bir *işaretlemesi*, yönü koruyan bir $M_g \to X$ homeomorfizmasıdır; homotopi farkıyla alınır. $\mathcal{T}_g$ **Teichmüller uzayı** (Teichmüller space), işaretlemelere uyan biholomorf dönüşümler farkıyla işaretli yüzeylerin kümesidir. $g \geq 2$ için $\mathbb{R}^{6g - 6}$'ya homeomorftur ve $\mathcal{M}_g$ onun ayrık bir gruba göre bölüm uzayıdır. $g = 1$ için $\mathcal{T}_1$ uzayı $H$, grup ise $\operatorname{PSL}(2, \mathbb{Z})$'dir.

Fenchel ve Nielsen'in koordinatları [@fenchelnielsen2003] $6g - 6$ sayısını görünür kılar. Bunları da ispatsız ifade ediyoruz. Hiperbolik metriğiyle alınan, cinsi $g$ olan bir yüzey, ikişer ikişer ayrık $3g - 3$ kapalı jeodezik boyunca $2g - 2$ *pantolona*, yani üç delikli kürelere kesilebilir (@fig:fuch-pants). Her birinin üç sınır eğrisi vardır ve $\frac{1}{2} \cdot 3 (2g - 2) = 3g - 3$'tür. Üç uzunluk bir pantolonu belirler ve bütün uzunluklar olanaklıdır. Her eğride bir sayı daha vardır: burulma. Hepsi birlikte $3g - 3$ uzunluk ve $3g - 3$ burulmadır. Alanlar @thm:fuch-area ile uyuşur. Bir pantolon, açıları dik olan iki altıgenden oluşur. @cor:fuch-polygon-area gereğince her birinin alanı $4 \pi - 3 \pi = \pi$'dir, dolayısıyla yüzeyin alanı $2 \pi (2g - 2)$'dir.

::: figure fig:fuch-pants {fig=g6-fuch-pants width=0.95}
(a) Cinsi $2$ olan bir yüzey üzerinde üç kapalı jeodezik. (b) Bunlar yüzeyi iki pantolona keser. $\ell_1, \ell_2, \ell_3$ uzunlukları ve üç burulma (oklar), yüzeyi işaretlemesiyle birlikte belirler. Burulmalar, tam turları da sayan gerçek sayılardır.
:::

::: check chk:fuch-moduli
1. $\mathbb{C}/(\mathbb{Z} + 2i \mathbb{Z})$ ile $\mathbb{C}/(\mathbb{Z} + \frac{i}{2} \mathbb{Z})$ biholomorf mudur?
2. Cinsi $3$ olan yüzeylerin kaç gerçek parametresi vardır? Böyle bir yüzeyi kaç jeodezik pantolonlara keser ve kaç pantolon vardır?
:::
