---
title: Kutupsal biçim
source: content/S23-vectors-and-complex-numbers/08-polar-form/02-the-polar-form.md
source_hash: "fd740ea4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$z = a + bi \ne 0$ olsun, $r = |z|$ olsun ve $\theta$, $z$'nin bir argümanı olsun. @def:polar-argument gereğince $a = r\cos\theta$ ve $b = r\sin\theta$ olur. Böylece $z$'yi yalnızca uzaklığı ve yönüyle yazabiliriz.

::: definition def:polar-form (Kutupsal biçim)
$z \ne 0$, modülü $r = |z|$ ve bir argümanı $\theta$ olan bir karmaşık sayı olsun. Şu ifadeye $z$'nin bir **kutupsal biçim**i denir:
$$ z = r(\cos\theta + i\sin\theta) $$ {#eq:polar-form}
:::

::: lean def:polar-form
:::

$\cos\theta + i\sin\theta$ yerine kısaca $\operatorname{cis}\theta$ da yazılır. $r$ ve $\theta$ sayıları, $z$ noktasının kutupsal koordinatlarıdır. Kutupsal biçimde $r$ çarpanı pozitiftir ve kosinüste ve sinüste aynı $\theta$ açısı görünür. Her $z \ne 0$ sayısının birçok kutupsal biçimi vardır, her argüman için bir tane. $\theta = \arg z$ aldığımızda bunlardan birini elde ederiz ve ona esas argümanlı kutupsal biçim deriz. $0$ sayısının argümanı olmadığı için kutupsal biçimi yoktur.

## Bir biçimden ötekine

Kutupsal biçimden $a + bi$ biçimine geçmek için $a = r\cos\theta$ ve $b = r\sin\theta$ hesaplayın. $a + bi$ biçiminden kutupsal biçime geçmek için $r = \sqrt{a^2 + b^2}$ hesaplayın; argümanı da bölgeden ve @eq:polar-arg-formula eşitliğinden bulun.

::: example ex:polar-convert
$z = -\sqrt{3} + i$ sayısını kutupsal biçimde yazın. Modül $r = \sqrt{3 + 1} = 2$ olur. Sayı ikinci bölgededir, $a < 0$ ve $b > 0$. Böylece $\arg z = \arctan(-1/\sqrt{3}) + \pi = -\pi/6 + \pi = 5\pi/6$ olur (@fig:polar-form-convert). Dolayısıyla şu eşitlik geçerlidir:
$$ -\sqrt{3} + i = 2\left(\cos\frac{5\pi}{6} + i\sin\frac{5\pi}{6}\right). $$

Ters yönde: $4\left(\cos\left(-\frac{2\pi}{3}\right) + i\sin\left(-\frac{2\pi}{3}\right)\right) = 4\left(-\frac{1}{2} - \frac{\sqrt{3}}{2}\,i\right) = -2 - 2\sqrt{3}\,i$.
:::

::: figure fig:polar-form-convert {fig=s23-polar-form-convert width=0.6}
$z = -\sqrt{3} + i$ sayısı. Dik kenarları $\sqrt{3}$ ve $1$ olan dik üçgen, negatif gerçek eksenle $\pi/6$ açısını verir. Bu yüzden $\arg z = \pi - \pi/6 = 5\pi/6$ olur. Modül $r = 2$'dir.
:::

$\pi/6$, $\pi/4$ ve $\pi/3$ açıları ile bunların katları için sinüs ve kosinüs değerleri tam olarak bilinir. Diğer sayılar için bir hesap makinesi ondalık değerler verir: $3 + 4i = 5(\cos\theta + i\sin\theta)$ ve $\theta = \arctan(4/3) \approx 0.927$.

## İki kutupsal biçim ne zaman eşittir?

İki kutupsal biçim farklı görünüp aynı sayıyı verebilir. Sonraki önerme bunun tam olarak ne zaman olduğunu söyler.

::: proposition prop:polar-equal (Eşit kutupsal biçimler)
$r > 0$ ve $s > 0$ olsun. O zaman $r(\cos\alpha + i\sin\alpha) = s(\cos\beta + i\sin\beta)$ eşitliği ancak ve ancak $r = s$ ve bir $k$ tam sayısı için $\alpha - \beta = 2\pi k$ ise sağlanır.
:::

::: proof
$r(\cos\alpha + i\sin\alpha)$ sayısının modülü $\sqrt{r^2\cos^2\alpha + r^2\sin^2\alpha} = r$ olur. Bu yüzden eşit sayılar $r = s$ verir. O zaman $\cos\alpha = \cos\beta$ ve $\sin\alpha = \sin\beta$ olur, yani $\alpha$ ile $\beta$ aynı sayının argümanlarıdır. Kısım 1 gereğince aralarındaki fark $2\pi k$ olur. Tersine, $r = s$ ve $\alpha = \beta + 2\pi k$ ise kosinüsler ve sinüsler eşittir.
:::

::: lean prop:polar-equal
:::

Demek ki bir sayının tek bir modülü vardır ve argümanları $2\pi$'nin katları farkıyla bilinir. Sonraki kısım için bilmemiz gereken bu kadardır.

## Kutupsal biçim olmayan ifadeler

Negatif çarpanlı ya da $i\sin$ önünde eksi işareti olan bir ifade kutupsal biçim değildir. Onu yeniden yazmak için $\cos(\theta + \pi) = -\cos\theta$, $\sin(\theta + \pi) = -\sin\theta$, $\cos(-\theta) = \cos\theta$ ve $\sin(-\theta) = -\sin\theta$ eşitliklerini kullanın.

::: example ex:polar-not-polar
$-2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$ ifadesinin çarpanı negatif olan $-2$'dir. $\pi$ kadar dönüş iki işareti de değiştirir, bu yüzden ifade $2\left(\cos\frac{7\pi}{6} + i\sin\frac{7\pi}{6}\right)$ olur. Esas argümanla $2\left(\cos\left(-\frac{5\pi}{6}\right) + i\sin\left(-\frac{5\pi}{6}\right)\right)$ olur.

$3\left(\cos\frac{\pi}{5} - i\sin\frac{\pi}{5}\right)$ ifadesinde bir eksi işareti vardır. Bu ifade $3\left(\cos\left(-\frac{\pi}{5}\right) + i\sin\left(-\frac{\pi}{5}\right)\right)$ olur.
:::

İkinci örnek bir eşleniktir. $z = r(\cos\theta + i\sin\theta)$ ise şu eşitlik geçerlidir:
$$ \overline{z} = r(\cos\theta - i\sin\theta) = r\big(\cos(-\theta) + i\sin(-\theta)\big). $$ {#eq:polar-conjugate}
Gerçek eksene göre yansıma modülü korur ve argümanın işaretini değiştirir; Bölüm 7'de de böyleydi. Aynı biçimde $-z = r\big(\cos(\theta + \pi) + i\sin(\theta + \pi)\big)$ olur: $-z$ sayısı, $z$'nin 0 etrafında yarım dönüş altındaki görüntüsüdür.

Esas argümanlar için, negatif gerçek sayı olmayan her $z$ için $\arg \overline{z} = -\arg z$ olur. Negatif bir gerçek sayı olan $z$ için $\overline{z} = z$ olur ve $\arg \overline{z} = \pi$ olur, $-\pi$ olmaz.

::: check chk:polar-form
1. $1 + i$, $-3$ ve $-2i$ sayılarını esas argümanla kutupsal biçimde yazın.
2. $6\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right)$ sayısını $a + bi$ biçiminde yazın.
3. $3\left(\cos\frac{\pi}{4} - i\sin\frac{\pi}{4}\right)$ bir kutupsal biçim midir? Değilse yeniden yazın.
4. $z = 2\left(\cos\frac{\pi}{5} + i\sin\frac{\pi}{5}\right)$ olsun. $\overline{z}$ ve $-z$ için kutupsal biçimler verin.
:::
