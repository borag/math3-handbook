---
title: Çözümler
source: content/S23-vectors-and-complex-numbers/08-polar-form/solutions.md
source_hash: "6887c737"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:polar-argument
1. $\arg(3i) = \pi/2$, $\arg(-5) = \pi$ ve $\arg(1 - i) = -\pi/4$.
2. Burada $a < 0$ ve $b > 0$ olduğundan $\arg z = \arctan(-\sqrt{3}) + \pi = -\pi/3 + \pi = 2\pi/3$.
3. Hayır. $-\pi$ sayısı $-2$'nin bir argümanıdır ama $(-\pi, \pi]$ aralığında değildir. Esas argüman $\arg(-2) = \pi$'dir.
4. Örneğin $\pi/2$, $5\pi/2$ ve $-3\pi/2$.
:::

::: answer chk:polar-form
1. $1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$, $-3 = 3(\cos\pi + i\sin\pi)$ ve $-2i = 2\left(\cos\left(-\frac{\pi}{2}\right) + i\sin\left(-\frac{\pi}{2}\right)\right)$.
2. $6\left(\frac{1}{2} + \frac{\sqrt{3}}{2}\,i\right) = 3 + 3\sqrt{3}\,i$.
3. Hayır, eksi işareti yüzünden. Doğrusu $3\left(\cos\left(-\frac{\pi}{4}\right) + i\sin\left(-\frac{\pi}{4}\right)\right)$'tür.
4. $\overline{z} = 2\left(\cos\left(-\frac{\pi}{5}\right) + i\sin\left(-\frac{\pi}{5}\right)\right)$ ve $-z = 2\left(\cos\frac{6\pi}{5} + i\sin\frac{6\pi}{5}\right)$. Esas argümanla $-z = 2\left(\cos\left(-\frac{4\pi}{5}\right) + i\sin\left(-\frac{4\pi}{5}\right)\right)$.
:::

::: answer chk:polar-product
1. $6\left(\cos\frac{\pi}{2} + i\sin\frac{\pi}{2}\right) = 6i$.
2. $|3 + 4i| \cdot |5 - 12i| = 5 \cdot 13 = 65$.
3. $-2$ ile çarpma, $0$ etrafında bir yarım dönüş ve $2$ katına uzatmadır. $3i$ ile çarpma, saat yönünün tersine çeyrek dönüş ve $3$ katına uzatmadır.
4. $\arg z + \arg w = -\pi/2 - \pi/2 = -\pi$. Ama $zw = (-i)^2 = -1$ olduğundan $\arg(zw) = \pi$. İki açı $2\pi$ kadar farklıdır.
:::

::: answer chk:polar-rotations
1. $3\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right) = \frac{3}{2} + \frac{3\sqrt{3}}{2}\,i$.
2. $1$ etrafındaki yarım dönüş $z$'yi $2 \cdot 1 - z = 2 - (2 + i) = -i$ noktasına gönderir.
3. $a = 0$ ve $b = 2$ ile: $b + i(b - a) = 2 + 2i$ ve $a + i(b - a) = 2i$.
:::

## Alıştırmalar

::: solution exr:polar-args-basic
(a) $0$. (b) $-\pi/2$. (c) İkinci bölge: $\arctan(-1) + \pi = 3\pi/4$. (d) Dördüncü bölge, $a > 0$: $\arctan(-1/\sqrt{3}) = -\pi/6$. (e) Üçüncü bölge: $\arctan\sqrt{3} - \pi = \pi/3 - \pi = -2\pi/3$.
:::

::: solution exr:polar-to-cartesian
(a) $\sqrt{2} + \sqrt{2}\,i$. (b) $-3$. (c) $4\left(\frac{\sqrt{3}}{2} - \frac{1}{2}\,i\right) = 2\sqrt{3} - 2i$. (d) $-\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$.
:::

::: solution exr:polar-to-polar
(a) $5\left(\cos\frac{\pi}{2} + i\sin\frac{\pi}{2}\right)$. (b) $2(\cos\pi + i\sin\pi)$. (c) $\sqrt{2}\left(\cos\left(-\frac{\pi}{4}\right) + i\sin\left(-\frac{\pi}{4}\right)\right)$. (d) $2\left(\cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3}\right)$.

(e) Modül $\sqrt{27 + 9} = 6$'dır. Sayı üçüncü bölgededir, bu yüzden argüman $\arctan\frac{1}{\sqrt{3}} - \pi = \frac{\pi}{6} - \pi = -\frac{5\pi}{6}$'dır. Yani $-3\sqrt{3} - 3i = 6\left(\cos\left(-\frac{5\pi}{6}\right) + i\sin\left(-\frac{5\pi}{6}\right)\right)$.
:::

::: solution exr:polar-multiply-basic
$\frac{\pi}{12} + \frac{\pi}{4} = \frac{\pi}{3}$ olduğundan $zw = 8\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right) = 4 + 4\sqrt{3}\,i$. $\frac{\pi}{4} - \frac{\pi}{12} = \frac{\pi}{6}$ olduğundan $w/z = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right) = \sqrt{3} + i$.
:::

::: solution exr:polar-times-i-basic
$iz = -5 + 2i$, saat yönünün tersine çeyrek dönüş. $-z = -2 - 5i$, yarım dönüş. $-iz = 5 - 2i$, saat yönünde çeyrek dönüş. Dört nokta, merkezi $0$ olan bir karenin köşeleridir.
:::

::: solution exr:polar-arg-traps
(a) Bu kitapta $\arg(-i) = -\pi/2$ ve $\arg(-1 - i) = -3\pi/4$'tür. $[0, 2\pi)$ aralığıyla değerler $3\pi/2$ ve $5\pi/4$ olur.

(b) $-2 - 2\sqrt{3}\,i$ sayısı üçüncü bölgededir ama $\arctan\sqrt{3} = \pi/3$ birinci bölgede bir açıdır. Arktanjant, ters işaretli sayı olan $2 + 2\sqrt{3}\,i$ sayısının yönünü verir. @eq:polar-arg-formula eşitliğine göre doğru değer $\pi/3 - \pi = -2\pi/3$'tür.

(c) @ex:polar-convert örneğinden $\arg z = 5\pi/6$, dolayısıyla $\arg z + \arg w = 5\pi/3$. Çarpım $zw = 3 - 2\sqrt{3}\,i + i^2 = 2 - 2\sqrt{3}\,i$'dir. Dördüncü bölgededir ve $\arg(zw) = \arctan(-\sqrt{3}) = -\pi/3$. İki açı arasındaki fark $5\pi/3 - (-\pi/3) = 2\pi$'dir.

(d) Negatif gerçek sayılar için. Orada $\overline{z} = z$ ve $\arg \overline{z} = \pi$ ama $-\arg z = -\pi$. Diğer her $z \ne 0$ için $-\arg z$, @eq:polar-conjugate eşitliği gereğince $\overline{z}$'nin bir argümanıdır ve $(-\pi, \pi)$ aralığındadır.
:::

::: solution exr:polar-not-polar
(a) Yarım dönüş eksi işaretini kaldırır: $3\left(\cos\frac{6\pi}{5} + i\sin\frac{6\pi}{5}\right)$. Esas argüman $\frac{6\pi}{5} - 2\pi = -\frac{4\pi}{5}$ ile $3\left(\cos\left(-\frac{4\pi}{5}\right) + i\sin\left(-\frac{4\pi}{5}\right)\right)$ olur.

(b) $2\left(\cos\left(-\frac{\pi}{7}\right) + i\sin\left(-\frac{\pi}{7}\right)\right)$.

(c) $\sin\frac{\pi}{3} = \cos\frac{\pi}{6}$ ve $\cos\frac{\pi}{3} = \sin\frac{\pi}{6}$ olduğundan sayı $4\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$'dır.
:::

::: solution exr:polar-exact-cos
Çarpımı açarak: $(\sqrt{3} + i)(1 + i) = \sqrt{3} + \sqrt{3}\,i + i - 1 = (\sqrt{3} - 1) + (\sqrt{3} + 1)i$. Kutupsal biçimde $\sqrt{3} + i = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$ ve $1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$, bu yüzden çarpım $2\sqrt{2}\left(\cos\frac{5\pi}{12} + i\sin\frac{5\pi}{12}\right)$'dir. Gerçek kısımları ve sanal kısımları karşılaştırın:
$$ \cos\frac{5\pi}{12} = \frac{\sqrt{3} - 1}{2\sqrt{2}} = \frac{\sqrt{6} - \sqrt{2}}{4}, \qquad \sin\frac{5\pi}{12} = \frac{\sqrt{3} + 1}{2\sqrt{2}} = \frac{\sqrt{6} + \sqrt{2}}{4}. $$
:::

::: solution exr:polar-modulus-product
Bir çarpımın modülü modüllerin çarpımıdır, bir bölümün modülü de modüllerin bölümüdür. $|1 + 2i| = \sqrt{5}$, $|3 - 4i| = 5$ ve $|2 - i| = \sqrt{5}$ ile sonuç $\dfrac{(\sqrt{5})^3 \cdot 5}{(\sqrt{5})^2} = 5\sqrt{5}$'tir.
:::

::: solution exr:polar-rotate-point
Burada $z - c = 3 - i$ ve modülü $\sqrt{10}$'dur.

(a) $i(3 - i) = 1 + 3i$, yani $z' = 2 + 5i$.

(b) $-(3 - i) = -3 + i$, yani $z' = -2 + 3i$.

(c) $\left(\frac{1}{2} + \frac{\sqrt{3}}{2}\,i\right)(3 - i) = \frac{3 + \sqrt{3}}{2} + \frac{3\sqrt{3} - 1}{2}\,i$, yani $z' = \frac{5 + \sqrt{3}}{2} + \frac{3 + 3\sqrt{3}}{2}\,i$.

Her durumda $z' - c$, $z - c$ ile modülü $1$ olan bir sayının çarpımıdır, bu yüzden $|z' - c| = \sqrt{10}$.
:::

::: solution exr:polar-square
Burada $b - a = 3 + i$ ve $i(b - a) = -1 + 3i$. $a$'dan $b$'ye giden okun solundaki karenin köşeleri $b + i(b - a) = 3 + 5i$ ve $a + i(b - a) = 4i$'dir. Sağındaki karenin köşeleri $b - i(b - a) = 5 - i$ ve $a - i(b - a) = 2 - 2i$'dir.
:::

::: solution exr:polar-region
(a) $0$ noktasından $\pi/3$ açısıyla çıkan ışın, $0$ noktası hariç. Karşı ışının esas argümanı $\pi/3 - \pi = -2\pi/3$'tür, bu yüzden kümenin parçası değildir.

(b) Bir halkanın bir parçası: $0$ merkezli, yarıçapı $1$ ve $2$ olan çemberler arasındaki ve $\pi/4$ ile $3\pi/4$ açılarındaki ışınlar arasındaki noktalar, sınır dahil.

(c) $\pi/2 < \arg z \le \pi$ olan noktalar: sanal eksen hariç ikinci bölge ve negatif gerçek eksen.
:::

::: hint exr:polar-arg-sum-rule
Gerçek kısmı pozitif olan bir sayının esas argümanı $(-\pi/2, \pi/2)$ aralığındadır.
:::

::: solution exr:polar-arg-sum-rule
$\arg z$ ve $\arg w$ ikisi de $(-\pi/2, \pi/2)$ aralığındadır, bu yüzden toplamları $(-\pi, \pi)$ aralığındadır. @cor:polar-mod-arg sonucu gereğince toplam $zw$'nin bir argümanıdır. Esas argüman $(-\pi, \pi]$ aralığındaki tek argümandır, dolayısıyla $\arg(zw) = \arg z + \arg w$.

Örnek için $z = 1 + i$ ve $w = -\sqrt{3} + i$ alın; $\arg z = \pi/4$ ve $\arg w = 5\pi/6$. Toplam $13\pi/12 > \pi$'dir. Çarpım $zw = (-1 - \sqrt{3}) + (1 - \sqrt{3})i$ üçüncü bölgededir ve $\arg(zw) = 13\pi/12 - 2\pi = -11\pi/12$.
:::

::: hint exr:polar-two-rotations
İki dönmeyi de @eq:polar-rotate-about eşitliğiyle yazın ve birincinin sonucunu ikincinin içine koyun. $c$ etrafındaki yarım dönüş $z$'yi $2c - z$ noktasına gönderir.
:::

::: solution exr:polar-two-rotations
(a) Birinci dönme $z$'yi $iz$ noktasına gönderir. İkincisi $p$'yi $1 + i(p - 1)$ noktasına gönderir. Birlikte $z$, $1 + i(iz - 1) = 1 - z - i = -z + (1 - i)$ noktasına gider.

(b) $c$ etrafındaki yarım dönüş $z$'yi $2c - z$ noktasına gönderir. $2c = 1 - i$ olduğunda bu, (a) şıkkındaki dönüşümdür; yani $c = \frac{1}{2} - \frac{1}{2}\,i$. Dönme açıları, $0$ etrafındaki iki dönmede olduğu gibi $\pi/2 + \pi/2 = \pi$ eder ama merkez kayar.
:::

::: hint exr:polar-equilateral-test
Üçgen, ancak ve ancak $w = uz$ ya da $w = \overline{u}z$ ise eşkenardır; burada $u = \cos\frac{\pi}{3} + i\sin\frac{\pi}{3}$. $u$ ve $\overline{u}$'nin $t^2 - t + 1 = 0$ denkleminin iki kökü olduğunu gösterin ve $t = w/z$ koyun.
:::

::: solution exr:polar-equilateral-test
Önce, $0$, $z$, $w$ üçgeni ancak ve ancak $w = uz$ ya da $w = \overline{u}z$ ise eşkenardır. $w = uz$ ise $|w| = |z|$ ve $|w - z| = |u - 1|\,|z| = |z|$'dir, çünkü $u - 1 = -\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$ sayısının modülü $1$'dir. $w = \overline{u}z$ durumu aynıdır. Tersine, eşkenar bir üçgende $0$ noktasındaki açı $\pi/3$ ve $|w| = |z|$'dir, bu yüzden $w$, $z$'nin $0$ etrafında $\pi/3$ ya da $-\pi/3$ kadar döndürülmüş hâlidir.

Sonra, $u + \overline{u} = 2\cos\frac{\pi}{3} = 1$ ve $u\overline{u} = |u|^2 = 1$. Böylece $(t - u)(t - \overline{u}) = t^2 - t + 1$ ve $t^2 - t + 1 = 0$ denkleminin kökleri tam olarak $u$ ve $\overline{u}$'dur. $t = w/z$ koyun ve $z^2 \ne 0$ ile çarpın: ancak ve ancak $w^2 - zw + z^2 = 0$ ise $w = uz$ ya da $w = \overline{u}z$ olur.
:::

::: hint exr:polar-cosine-rule
$|p|^2 = p\,\overline{p}$ eşitliğini ve $q = z\overline{w}$ için $q + \overline{q} = 2\operatorname{Re} q$ eşitliğini kullanın.
:::

::: solution exr:polar-cosine-rule
$|z + w|^2 = (z + w)(\overline{z} + \overline{w}) = z\overline{z} + w\overline{w} + z\overline{w} + \overline{z}w$ olur. Burada $z\overline{z} = r^2$ ve $w\overline{w} = s^2$. $\overline{z}w$ sayısı $z\overline{w}$'nin eşleniğidir, bu yüzden son iki terim toplamı $2\operatorname{Re}(z\overline{w})$ eder. @eq:polar-conjugate ve @thm:polar-product gereğince $z\overline{w} = rs\big(\cos(\alpha - \beta) + i\sin(\alpha - \beta)\big)$, dolayısıyla $\operatorname{Re}(z\overline{w}) = rs\cos(\alpha - \beta)$.

Bu, Bölüm 3'teki @thm:dot-cosine teoremiyle birlikte $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2 + 2\,\mathbf{u} \cdot \mathbf{v}$ eşitliğidir, çünkü $\alpha - \beta$, $z$ ve $w$ oklarının arasındaki bir açıdır.
:::

::: hint exr:polar-arctan-sum
$\operatorname{Re}(2 + i) > 0$ olduğundan $\arg(2 + i) = \arctan\frac{1}{2}$. Sonra @exr:polar-arg-sum-rule alıştırmasındaki kuralı kullanın.
:::

::: solution exr:polar-arctan-sum
$(2 + i)(3 + i) = 6 + 2i + 3i + i^2 = 5 + 5i$, yani $\arg\big((2 + i)(3 + i)\big) = \pi/4$. İki çarpanın da gerçek kısmı pozitiftir; $\arg(2 + i) = \arctan\frac{1}{2}$ ve $\arg(3 + i) = \arctan\frac{1}{3}$. @exr:polar-arg-sum-rule alıştırması gereğince $\arctan\frac{1}{2} + \arctan\frac{1}{3} = \arg(5 + 5i) = \frac{\pi}{4}$.
:::

::: hint exr:polar-napoleon
$a$, $b$, $c$ köşeleri saat yönünün tersine sıralansın ve $v = \cos\left(-\frac{\pi}{3}\right) + i\sin\left(-\frac{\pi}{3}\right)$ olsun. $ab$ kenarı üzerindeki dış üçgenin üçüncü köşesi $a + v(b - a)$'dır ve merkezi üç köşesinin ortalamasıdır. Üç merkezi hesaplayın ve onların oluşturduğu üçgenin iki kenarı için @exr:polar-equilateral-test koşulunu test edin. $v^2 = v - 1$ ve $v^3 = -1$ eşitlikleri işe yarar.
:::
