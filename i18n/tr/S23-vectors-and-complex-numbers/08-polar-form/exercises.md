---
title: Alıştırmalar
source: content/S23-vectors-and-complex-numbers/08-polar-form/exercises.md
source_hash: "012905fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:polar-args-basic {level=1}
Esas argümanı bulun. Önce her sayıyı çizin.

(a) $4$ (b) $-4i$ (c) $-3 + 3i$ (d) $\sqrt{3} - i$ (e) $-1 - \sqrt{3}\,i$
:::

::: exercise exr:polar-to-cartesian {level=1}
$a + bi$ biçiminde yazın.

(a) $2\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$ (b) $3(\cos\pi + i\sin\pi)$ (c) $4\left(\cos\left(-\frac{\pi}{6}\right) + i\sin\left(-\frac{\pi}{6}\right)\right)$ (d) $\cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3}$
:::

::: exercise exr:polar-to-polar {level=1}
Esas argümanı kullanarak kutupsal biçimde yazın.

(a) $5i$ (b) $-2$ (c) $1 - i$ (d) $-1 + \sqrt{3}\,i$ (e) $-3\sqrt{3} - 3i$
:::

::: exercise exr:polar-multiply-basic {level=1}
$z = 2\left(\cos\frac{\pi}{12} + i\sin\frac{\pi}{12}\right)$ ve $w = 4\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$ olsun. $zw$ ve $w/z$ değerlerini önce kutupsal biçimde, sonra $a + bi$ biçiminde hesaplayın.
:::

::: exercise exr:polar-times-i-basic {level=1}
$z = 2 + 5i$ olsun. $iz$, $-z$ ve $-iz$ değerlerini hesaplayın ve dört sayıyı çizin. Her çarpmayı bir dönüş olarak anlatın.
:::

::: exercise exr:polar-arg-traps {level=2}
Bu alıştırma, @pit:polar-arg-range uyarısındaki hatalar üzerinedir.

(a) $\arg(-i)$ ve $\arg(-1 - i)$ değerlerini bu kitaba göre ve $[0, 2\pi)$ aralığını kullanan bir kitaba göre verin.

(b) Sam, $\arg(-2 - 2\sqrt{3}\,i) = \arctan\sqrt{3} = \pi/3$ hesabını yapıyor. Hatayı Sam'e açıklayın ve doğru değeri bulun.

(c) $z = w = -\sqrt{3} + i$ olsun. $\arg z + \arg w$ değerini, $zw$ çarpımını ve $\arg(zw)$ değerini hesaplayın. İki açıyı $2\pi$'nin hangi katı ayırıyor?

(d) Hangi $z \ne 0$ için $\arg \overline{z} \ne -\arg z$ olur?
:::

::: exercise exr:polar-not-polar {level=2}
Aşağıdaki ifadelerin hiçbiri kutupsal biçimde değildir. Her birini esas argümanla kutupsal biçime yeniden yazın.

(a) $-3\left(\cos\frac{\pi}{5} + i\sin\frac{\pi}{5}\right)$ (b) $2\left(\cos\frac{\pi}{7} - i\sin\frac{\pi}{7}\right)$ (c) $4\left(\sin\frac{\pi}{3} + i\cos\frac{\pi}{3}\right)$
:::

::: exercise exr:polar-exact-cos {level=2}
$(\sqrt{3} + i)(1 + i)$ çarpımını iki yolla hesaplayın: çarpımı açarak ve kutupsal biçimde. Buradan $\cos\frac{5\pi}{12}$ ve $\sin\frac{5\pi}{12}$ tam değerlerini çıkarın.
:::

::: exercise exr:polar-modulus-product {level=2}
Çarpmayı açmadan şunu hesaplayın:
$$ \left| \frac{(1 + 2i)^3 (3 - 4i)}{(2 - i)^2} \right|. $$
:::

::: exercise exr:polar-rotate-point {level=2}
$z = 4 + i$ sayısını $c = 1 + 2i$ etrafında (a) $\pi/2$, (b) $\pi$, (c) $\pi/3$ kadar döndürün. Her cevabı kontrol edin: $c$'ye olan uzaklık $\sqrt{10}$ olarak kalmalıdır.
:::

::: exercise exr:polar-square {level=2}
$a = 1 + i$ ve $b = 4 + 2i$ noktaları bir karenin komşu köşeleridir. Kenarı $ab$ olan iki karenin de diğer iki köşesini bulun. Bunları çizin.
:::

::: exercise exr:polar-region {level=2}
Karmaşık düzlemde $z$ noktalarının kümesini taramayla gösterin.

(a) $\arg z = \pi/3$ (b) $\pi/4 \le \arg z \le 3\pi/4$ ve $1 \le |z| \le 2$ (c) $\arg z > \pi/2$

\(a) maddesinde kümenin neden bütün bir doğru değil de bir ışın olduğunu açıklayın.
:::

::: exercise exr:polar-arg-sum-rule {level=3}
$\operatorname{Re} z > 0$ ve $\operatorname{Re} w > 0$ olsun. $\arg(zw) = \arg z + \arg w$ olduğunu ispatlayın. $\operatorname{Re} z > 0$ ve $\operatorname{Re} w < 0$ iken kuralın geçerli olmadığı bir örnek bulun.
:::

::: exercise exr:polar-two-rotations {level=3}
Önce düzlemi $0$ etrafında $\pi/2$ kadar, sonra $1$ etrafında $\pi/2$ kadar döndürün.

(a) İki dönüşün birlikte $z$'yi $-z + (1 - i)$ sayısına gönderdiğini gösterin.

(b) Bunun bir noktaya göre yarım dönüş olduğunu gösterin ve noktayı bulun.
:::

::: exercise exr:polar-equilateral-test {level=3}
$z$ ve $w$, $0$ olmayan karmaşık sayılar olsun. Köşeleri $0$, $z$, $w$ olan üçgenin ancak ve ancak $z^2 - zw + w^2 = 0$ ise eşkenar olduğunu ispatlayın.
:::

::: exercise exr:polar-cosine-rule {level=3}
$z = r(\cos\alpha + i\sin\alpha)$ ve $w = s(\cos\beta + i\sin\beta)$ olsun. Şunu ispatlayın:
$$ |z + w|^2 = r^2 + s^2 + 2rs\cos(\alpha - \beta). $$
Bu, Bölüm 3'teki hangi sonuçtur?
:::

::: exercise exr:polar-arctan-sum {level=3}
$(2 + i)(3 + i)$ çarpımını hesaplayın ve @thm:polar-product kullanarak şunu ispatlayın:
$$ \arctan\frac{1}{2} + \arctan\frac{1}{3} = \frac{\pi}{4}. $$
:::

::: exercise exr:polar-napoleon {level=4 source=coxeter1967}
Bir üçgenin her kenarına dışarıya doğru bir eşkenar üçgen çizin. Bu üç eşkenar üçgenin merkezlerinin bir eşkenar üçgenin köşeleri olduğunu ispatlayın. Bu, Napolyon teoremidir.
:::

## Konuşalım

1. Hesap makineniz açıları $(-180^\circ, 180^\circ]$ aralığında, bir arkadaşınızın hesap makinesi ise $[0^\circ, 360^\circ)$ aralığında veriyor. İki cevabın ne zaman farklı olduğunu ve birinin ötekine nasıl dönüştürüleceğini tartışın.
2. $0$ sayısının neden argümanı olmadığını ve $\arg z$ ile ilgili her ifadede neden $z \ne 0$ yazmamız gerektiğini açıklayın.
3. $i$ ile çarpmanın neden çeyrek dönüş olduğunu bir arkadaşınıza açıklayın. Bir gerekçeyi kutupsal biçimle, bir gerekçeyi de $i(a + bi) = -b + ai$ bileşenleriyle verin.
4. Proje: kareli kâğıda bir üçgen çizin, köşelerini $1 + 2i$ ile çarpın ve görüntüsünü çizin. Dönüşün açısını ve uzatmanın çarpanını ölçün, sonra bunları $\arg(1 + 2i)$ ve $|1 + 2i|$ ile karşılaştırın.
