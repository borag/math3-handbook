---
title: "Kısıtlar ve çarpanlar"
source: content/C8-classical-mechanics/03-variational-principles/05-varp-constraints.md
source_hash: "4b36fe2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzunluğu verilmiş bir ip bir duvarın üst tarafında durur. Hangi biçim duvarla birlikte en büyük alanı çevreler? Burada bir fonksiyonel en büyük olmalı, başka bir fonksiyonel ise değerini korumalıdır. $\mathbb{R}^n$ üzerindeki fonksiyonlar için yöntem bir Lagrange çarpanıdır (N2, @thm:lagrange-one-constraint). Bu yöntem fonksiyoneller için de işe yarar [@gelfandfomin1963, Bölüm 2].

## Çarpan kuralı

$S$ ve $G$, aynı $W$ kümesi üzerindeki iki $C^2$ Lagranjiyenin, $L$ ve $K$'nin fonksiyonelleri olsun. Kabul edilebilir bir $q$ $C^2$ eğrisi için, uçları sabit olan ve bütün $s$'ler için $G(q_s) = G(q)$ olan $q_s$ varyasyonlarını ele alalım. Bu varyasyonların her biri için $S(q_s)$'nin $s = 0$'daki türevi $0$ ise $q$'ya kısıt altında $S$ için durağan deriz.

::: proposition prop:varp-isoperimetric (Çarpan kuralı)
$q$, $G$ için durağan olmayan, kabul edilebilir bir $C^2$ eğrisi olsun. O zaman $q$, ancak ve ancak $L - \lambda K$'nin Euler-Lagrange denklemini çözdüğü bir $\lambda$ sayısı varsa kısıt altında $S$ için durağandır. $\lambda$ sayısı biriciktir.
:::

::: proof
$q$ denklemi çözerse, uçlarda sıfır olan bütün $h$'ler için $\delta S(q)[h] = \lambda \, \delta G(q)[h]$'dir. $G(q_s)$'nin sabit olduğu bir varyasyon için $\delta G(q)[h] = 0$'dır. Demek ki $\delta S(q)[h] = 0$'dır.

Tersine, $q$, $G$ için durağan değildir. Demek ki uçlarda sıfır olan ve $\delta G(q)[h_1] = 1$ olan bir $h_1$ $C^1$ alanı vardır. $h$, uçlarda sıfır olan başka bir $C^1$ alanı olsun ve $(0, 0)$ yakınında
$$ \Phi(s, u) = G(q + sh + uh_1) - G(q) $$ {#eq:varp-two-parameters}
koyalım. @lem:li-differentiate-under gereğince $\Phi$, $C^1$ sınıfındandır. $\Phi(0, 0) = 0$ ve $\partial_u\Phi(0, 0) = \delta G(q)[h_1] = 1$'dir. @thm:implicit-function-two-variables gereğince $u(0) = 0$, $\Phi(s, u(s)) = 0$ ve $u'(0) = -\delta G(q)[h]$ olan bir $u(s)$ $C^1$ fonksiyonu vardır. $q_s = q + sh + u(s)h_1$ ailesi, uçları sabit olan ve $G(q_s) = G(q)$ olan bir varyasyondur. Alanı $h - \delta G(q)[h]\,h_1$'dir. Varsayım gereğince
$$ 0 = \delta S(q)[h] - \delta G(q)[h] \, \delta S(q)[h_1] . $$
$\lambda = \delta S(q)[h_1]$ ile bu, $q$'nun, $L - \lambda K$'nin fonksiyoneli olan $S - \lambda G$ için durağan olduğunu söyler. Şimdi @thm:varp-euler-lagrange teoremini kullanın. $\lambda'$ da işe yarıyorsa $(\lambda' - \lambda) \, \delta G(q)[h_1] = 0$'dır, dolayısıyla $\lambda' = \lambda$'dır.
:::

::: lean prop:varp-isoperimetric
:::

::: pitfall pit:varp-abnormal (Kendisi de durağan olan bir kısıt)
$G$ uzunluk olsun ve değeri uçların uzaklığı olsun. Kısıtı, parametresi farkıyla, yalnızca doğru parçası sağlar. Demek ki doğru parçası, parametreye bağlı olmayan her $S$ için kısıt altında durağandır. Ama $L - \lambda K$ için bir denklemi çözmek zorunda değildir. Doğru parçası $G$ için durağandır ve önerme uygulanamaz.
:::

## Bir doğrunun üstündeki en büyük alan

Bir eğri $(0, 0)$'dan $x$ ekseninin bir noktasına gider ve uzunluğu $\ell$'dir. Eğri ile eksen arasındaki, işaretiyle sayılan alan $\int y \, dx$'tir. Eğri nerede bitmeli ve hangi biçimde olmalıdır?

::: proposition prop:varp-semicircle (Yarım çember) {lean="none: the proof needs the arc length of a regular curve as a new parameter, which Mathlib does not have"}
$(x, y) \colon [0, \pi] \to \mathbb{R}^2$, uzunluğu $\ell$ olan ve $y(0) = y(\pi) = 0$ olan regüler bir $C^1$ eğrisi olsun. O zaman
$$ \int_0^\pi y\,x' \, dt \le \frac{\ell^2}{2\pi} . $$ {#eq:varp-semicircle}
Eşitlik, ancak ve ancak eğri, uçları eksen üzerinde olan ve saat yönünde katedilen bir yarım çemberse sağlanır.
:::

::: proof
Tarafların hiçbiri parametreye bağlı değildir. @thm:arc-length-parametrization gereğince hızı sabit ve $c = \ell/\pi$'ye eşit alabiliriz. O zaman $x'^2 = c^2 - y'^2$ ve $2yx' \le y^2 + x'^2$'dir. Demek ki
$$ 2\int_0^\pi y\,x' \, dt \le \int_0^\pi (y^2 - y'^2) \, dt + \pi c^2 \le \pi c^2 = \frac{\ell^2}{\pi} , $$ {#eq:varp-semicircle-steps}
burada ikinci adım, $h = y$ ile @prop:varp-short-minimum önermesinin 2. maddesidir. Eşitlik için $y = R\sin t$ ve $x' = y$ gerekir. O zaman $x = x(0) + R - R\cos t$ ve $\lvert R \rvert = c$'dir. $R > 0$ ise bu, eksenin üstünde soldan sağa giden yarım çemberdir. $R < 0$ ise eksenin altında sağdan sola giden yarım çemberdir. Her ikisi de saat yönünde gider. Her ikisi için de @eq:varp-semicircle-steps eşitlik işaretleriyle sağlanır.
:::

::: example ex:varp-semicircle-multiplier (Yarım çemberin çarpanı)
$0 < d < \ell$ olmak üzere $(0, 0)$ ve $(d, 0)$ uçları sabit olsun. $L = y\,v_x$ ve $K = \lvert v \rvert$ için $L - \lambda K$ Lagranjiyeni şu denklemleri verir:
$$ \frac{d}{dt}\Big( y - \lambda\frac{x'}{\lvert v \rvert} \Big) = 0 , \qquad -\lambda\frac{d}{dt}\frac{y'}{\lvert v \rvert} = x' . $$ {#eq:varp-dido}
Demek ki $y - \lambda x'/\lvert v \rvert = y_0$ ve $x + \lambda y'/\lvert v \rvert = x_0$ sabittir ve $(x - x_0)^2 + (y - y_0)^2 = \lambda^2$'dir. Her durağan eğri bir çember yayıdır ve $\lvert\lambda\rvert$ onun yarıçapıdır. Uç eksen boyunca hareket de edebiliyorsa, $d = 2\ell/\pi$ yarım çemberi verir; bu, @prop:varp-semicircle gereğince en iyi yaydır.
:::

$\ell = \pi$ için yarım çemberin alanı $\pi/2 = 1.570796$'dır. Yüksekliği $\pi/4$ ve tabanı $\pi/2$ olan bir dikdörtgen aynı uzunlukta ip gerektirir ve alanı $\pi^2/8 = 1.233701$'dir. @exr:varp-isoperimetric-circle duvardan kapalı eğriye geçer; orada çember kazanır.

::: check chk:varp-constraints
1. $y(0) = y(1) = 0$ ve $\int_0^1 y \, dx = 1$ ile $\int_0^1 y'^2 \, dx$'in durağan eğrilerini bulun.
2. @ex:varp-semicircle-multiplier örneğinde $\lambda$, uçlar eksen üzerinde serbestken, en büyük $A(\ell)$ alanının çarpanı olsun. $\lambda$'yı $A'(\ell)$ ile karşılaştırın.
3. @prop:varp-isoperimetric neden $\delta G(q) \ne 0$ gerektirir? İspattaki adımı gösterin.
:::
