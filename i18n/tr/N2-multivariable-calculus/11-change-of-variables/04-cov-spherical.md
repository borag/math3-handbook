---
title: Silindirik ve küresel koordinatlar
source: content/N2-multivariable-calculus/11-change-of-variables/04-cov-spherical.md
source_hash: "8fc166d8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzayda, simetri ekseni olan cisimler silindirik koordinatlarda basittir. Yuvarlar, koniler ve kabuklar ise küresel koordinatlarda basittir. İkisi de Jacobi determinantını Bölüm 5'ten bildiğimiz değişken değiştirmelerdir.

## Silindirik koordinatlar

$\mathbf{C}(r, \theta, z) = (r\cos\theta, \, r\sin\theta, \, z)$ silindirik dönüşümünün Jacobi determinantı $r$'dir (@eq:chain-cylindrical). @thm:polar-integral ispatı, fazladan bir $z$ değişkeniyle değişmeden işler. $E$, $r \ge 0$ olan $(r, \theta, z)$ noktalarından oluşan kompakt ve Jordan ölçülebilir bir $D$ kümesinin $\mathbf{C}$ altındaki görüntüsü ise ve $\mathbf{C}$, $D$'nin içi üzerinde birebir ise şu eşitlik geçerlidir:
$$ \iiint_E f \, dV = \iiint_D f(r\cos\theta, \, r\sin\theta, \, z) \, r \, dr \, d\theta \, dz . $$ {#eq:cov-cylindrical}
@fig:cov-cylindrical-element, kenarları $\Delta r$, $r \, \Delta\theta$ ve $\Delta z$ olan küçük silindirik kutuyu gösteriyor.

::: figure fig:cov-cylindrical-element {fig=n2-cylindrical-element width=0.6}
Küçük bir silindirik kutu: $r \le \rho \le r + \Delta r$, $\theta \le \phi \le \theta + \Delta\theta$ ve $z \le \zeta \le z + \Delta z$ olan noktalar. Kenarları $\Delta r$, yaklaşık $r \, \Delta\theta$ ve $\Delta z$'dir. Bu yüzden hacmi yaklaşık $r \, \Delta r \, \Delta\theta \, \Delta z$'dir.
:::

::: example ex:cov-cylinder-inertia (Dolu bir silindir)
$E$, sabit yoğunluğu $\rho_0$ ve kütlesi $m = \rho_0 \pi R^2 H$ olan $x^2 + y^2 \le R^2$, $0 \le z \le H$ dolu silindiri olsun. $z$ eksenine göre eylemsizlik momenti (@def:moment-of-inertia) şudur:
$$ I = \iiint_E (x^2 + y^2) \, \rho_0 \, dV = \rho_0 \int_0^H \int_0^{2\pi} \int_0^R r^2 \cdot r \, dr \, d\theta \, dz = \rho_0 \, H \, 2\pi \, \frac{R^4}{4} = \frac12 m R^2 . $$
Kütlesi ve yarıçapı aynı olan ince bir halkanın eylemsizlik momenti $I = mR^2$'dir, çünkü kütlesinin tamamı $R$ uzaklığındadır. Dolu silindirinki bunun yarısıdır, çünkü kütlesinin büyük bölümü eksene yakındır.
:::

## Küresel koordinatlar

::: theorem thm:spherical-integral (Küresel koordinatlarda integraller) {lean="none: Mathlib has no spherical coordinates"}
$0 \le a < b$, $0 \le \varphi_1 < \varphi_2 \le \pi$ ve $\theta_1 < \theta_2 \le \theta_1 + 2\pi$ olsun. $E$, $D = [a, b] \times [\varphi_1, \varphi_2] \times [\theta_1, \theta_2]$ kutusunun $\mathbf{S}$ küresel dönüşümü (@def:spherical-map) altındaki görüntüsü olsun. O zaman $E$ üzerinde sürekli olan her $f$ fonksiyonu için şu eşitlik geçerlidir:
$$ \iiint_E f \, dV = \int_{\theta_1}^{\theta_2} \int_{\varphi_1}^{\varphi_2} \int_a^b f\big( \mathbf{S}(\rho, \varphi, \theta) \big) \, \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta . $$ {#eq:cov-spherical}
:::

::: proof
$\mathbf{S}$ dönüşümü $\mathbb{R}^3$ üzerinde $C^1$ sınıfındandır ve Jacobi determinantı $\rho^2 \sin\varphi$'dir (@prop:chain-spherical-determinant). $D$'nin bir iç noktasında $\rho > 0$ ve $0 < \varphi < \pi$ olduğundan determinant pozitiftir. Dönüşüm orada birebirdir: $\rho$ orijine uzaklıktır, $\varphi$ pozitif $z$ ekseninden ölçülen açıdır ve $(0, \pi)$ içindedir. $\theta$ açısı, noktanın $(x, y)$ düzlemindeki gölgesiyle, $2\pi$'nin bir katı farkıyla belirlenir; bu gölge orijin değildir. Böylece @cor:cov-boundary uygulanır ve $D$ kutusu üzerinde Fubini teoremi (@cor:mult-iterated) ardışık integrali verir.
:::

Aynı ispat, $\rho$, $(\varphi, \theta)$'nın iki sürekli fonksiyonu arasında değiştiğinde de işler. @fig:cov-spherical-element çarpanı gösteriyor: Bölüm 5'te açıklandığı gibi, küçük bir küresel kutunun kenarları $\Delta\rho$, bir meridyen boyunca $\rho \, \Delta\varphi$ ve bir enlem çemberi boyunca $\rho\sin\varphi \, \Delta\theta$'dir.

::: figure fig:cov-spherical-element {fig=n2-spherical-element width=0.6}
Küçük bir küresel kutu: $\rho$, $\varphi$ ve $\theta$ değerleri küçük aralıklarda olan noktaların kümesi. Üç kenarı, orijinden çıkan ışın boyunca $\Delta\rho$, meridyen boyunca $\rho \, \Delta\varphi$ ve yarıçapı $\rho\sin\varphi$ olan enlem çemberi boyunca $\rho \sin\varphi \, \Delta\theta$'dir. Hacmi yaklaşık $\rho^2 \sin\varphi \, \Delta\rho \, \Delta\varphi \, \Delta\theta$'dir.
:::

::: example ex:cov-ball-volume (Bir yuvarın hacmi)
Orijin merkezli $R$ yarıçaplı yuvar, $[0, R] \times [0, \pi] \times [0, 2\pi]$ kutusunun görüntüsüdür. Hacmi şudur:
$$ \int_0^{2\pi} \int_0^\pi \int_0^R \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot 2 \cdot \frac{R^3}{3} = \frac43 \pi R^3 . $$
Ortadaki çarpan $\int_0^\pi \sin\varphi \, d\varphi = 2$'dir.
:::

::: example ex:cov-cone (Bir dondurma külahı)
$E$, birim yuvarın pozitif $z$ ekseni etrafındaki $\varphi \le \pi/6$ konisinin içinde kalan parçası olsun. Hacmi şudur:
$$ \int_0^{2\pi} \int_0^{\pi/6} \int_0^1 \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot \Big( 1 - \frac{\sqrt3}{2} \Big) \cdot \frac13 \approx 0.2806 . $$
Silindirik koordinatlarda aynı cisim için iki parça gerekir, çünkü üstü bir küre, yanı bir konidir.
:::

::: example ex:cov-ball-inertia (Bir yuvarın eylemsizlik momenti)
Yarıçapı $R$, yoğunluğu sabit ve kütlesi $m$ olan dolu bir yuvarın yoğunluğu $\rho_0 = 3m/(4\pi R^3)$'tür. Küresel koordinatlarda $z$ eksenine uzaklığın karesi $x^2 + y^2 = \rho^2 \sin^2\varphi$ olduğundan şunu buluruz:
$$ I = \rho_0 \int_0^{2\pi} \int_0^\pi \int_0^R \rho^2 \sin^2\varphi \cdot \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = \rho_0 \cdot 2\pi \cdot \frac43 \cdot \frac{R^5}{5} = \frac25 m R^2 , $$
çünkü $\int_0^\pi \sin^3\varphi \, d\varphi = \frac43$'tür. Dolu bir yuvar, kütlesi ve yarıçapı aynı olan içi boş bir yuvardan daha hızlı yuvarlanarak iner, çünkü kinetik enerjisinin daha az bir kısmı dönmeye gider.
:::

## Uzayda tekillikler

$\varepsilon \le \rho \le 1$ kabuğu üzerinde $\rho^{-p} = (x^2 + y^2 + z^2)^{-p/2}$ fonksiyonunun integrali şudur:
$$ \int_0^{2\pi} \int_0^\pi \int_\varepsilon^1 \rho^{-p} \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 4\pi \int_\varepsilon^1 \rho^{2 - p} \, d\rho . $$
$\varepsilon \to 0$ iken bunun ancak ve ancak $p < 3$ ise sonlu bir limiti vardır. Bir noktasal kütlenin kütle çekim potansiyeli $1/\rho$ ile, kuvveti $1/\rho^2$ ile orantılıdır. İkisinin de noktanın yakınında sonlu integralleri vardır. Bu yüzden yoğunluğu sınırlı olan bir cismin potansiyeli ve kuvveti, cismin içindeki noktalarda da sonludur.

::: check chk:cov-spherical
1. $x^2 + y^2 \le z \le 1$ cisminin hacmini silindirik koordinatlarla bulun.
2. Birim yuvar $B$ üzerinde $\iiint_B (x^2 + y^2 + z^2) \, dV$ integralini hesaplayın.
3. $0 \le \varphi \le \pi/2$ olan $1 \le \rho \le 2$ kabuğunun hacmini bulun.
:::
