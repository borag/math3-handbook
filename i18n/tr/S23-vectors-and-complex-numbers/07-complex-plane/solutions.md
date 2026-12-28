---
title: Çözümler
source: content/S23-vectors-and-complex-numbers/07-complex-plane/solutions.md
source_hash: "61609891"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:plane-points
1. $2 - 3i$ noktası 2 sağda ve 3 aşağıdadır, $-1 + i$ ise 1 solda ve 1 yukarıdadır. $-4$ sayısı gerçek eksen üzerinde, $3i$ ise sanal eksen üzerindedir.
2. $z + w = 1 + 4i$, $w - z = -3 + 2i$ ve $3z = 6 + 3i$.
3. Dördüncü köşe $(1 + 2i) + (3 + i) = 4 + 3i$'dir.
:::

::: answer chk:plane-modulus
1. $10$, $7$, $5$ ve $\sqrt{13}$.
2. $|3 - 4i|^3 = 125$ ve $\frac{|1 + i|}{|1 - i|} = \frac{\sqrt{2}}{\sqrt{2}} = 1$.
3. $|(2 - i) - (-1 + 3i)| = |3 - 4i| = 5$.
4. Evet. $(2 - i)(-1 + 2i) = -2 + 4i + i - 2i^2 = 5i$ saf sanaldır. $2 \cdot (-1) + 1 \cdot 2 = 0$ olan iç çarpım da bununla uyuşur.
:::

::: answer chk:plane-circles
1. Merkez $3 - i$ ve yarıçap 4. İkinci denklem $2|z - 2| = 6$, yani $|z - 2| = 3$ olur: merkez 2 ve yarıçap 3.
2. $|(1 + 2i) - (4 + 6i)| = |-3 - 4i| = 5$, bu yüzden nokta çemberin üzerindedir.
3. $-i$ ve $i$ noktalarına aynı uzaklıktaki noktalar: $-i$ ile $i$ arasındaki doğru parçasının orta dikmesi, yani gerçek eksen.
:::

::: answer chk:plane-reflections
1. $\overline{z} = -2 - 5i$, $-z = 2 - 5i$, $iz = -2i + 5i^2 = -5 - 2i$ ve sanal eksene göre simetriği $-\overline{z} = 2 + 5i$'dir.
2. Köşeler $0$, $i$, $-1 + i$ ve $-1$ noktalarına gider. Görüntü, karenin 0 etrafında $90^\circ$ döndürülmüş hâlidir.
3. $2 + i(5 - 2) = 2 + 3i$.
:::

## Alıştırmalar

::: solution exr:plane-draw
$z = 1 + 3i$, $\overline{z} = 1 - 3i$, $-z = -1 - 3i$, $iz = -3 + i$, $2z = 2 + 6i$ ve $z - 4 = -3 + 3i$.
:::

::: solution exr:plane-modulus-compute
(a) $\sqrt{144 + 25} = 13$. (b) $6$. (c) $\sqrt{3 + 1} = 2$. (d) $\sqrt{\frac{9}{25} + \frac{16}{25}} = 1$. (e) $|2 - i|\,|2 + i| = \sqrt{5}\sqrt{5} = 5$; gerçekten de çarpım $5$'tir.
:::

::: solution exr:plane-distance-compute
(a) $|3 + 4i| = 5$. (b) $|5 - 12i| = 13$. (c) $|2i| = 2$.
:::

::: solution exr:plane-sum-draw
$z + w = 5 + i$ ve $z - w = -1 + 3i$. $z - w$ okunun yönü $w$ noktasından $z$ noktasına doğrudur.
:::

::: solution exr:plane-circle-read
(a) Merkez $4i$, yarıçap 3. (b) Merkez $-2 - 5i$, yarıçap 1. (c) $3|z - 2| = 9$, yani merkez 2 ve yarıçap 3. (d) $z - 1 + i = z - (1 - i)$, yani merkez $1 - i$ ve yarıçap $\sqrt{2}$. Bu çember 0'dan geçer.
:::

::: solution exr:plane-reflect
Gerçek eksene göre: $\overline{z} = 4 + 3i$. Sanal eksene göre: $-\overline{z} = -4 - 3i$. Dönüş: $iz = 4i - 3i^2 = 3 + 4i$.
:::

::: solution exr:plane-fourth-corner
$A = 1$, $B = 3 + 2i$ ve $C = -1 + 3i$ olsun. Dördüncü köşe üç noktadan birinin karşısındadır ve iki komşunun toplamından karşıdaki noktanın çıkarılmasıyla bulunur. $C$'nin karşısında: $A + B - C = 5 - i$. $B$'nin karşısında: $A + C - B = -3 + i$. $A$'nın karşısında: $B + C - A = 1 + 5i$.
:::

::: solution exr:plane-modulus-rules
(a) $5^5 = 3125$. (b) $(\sqrt{2})^{10} = 32$. (c) $\frac{(\sqrt{5})^3}{(\sqrt{5})^2} = \sqrt{5}$. (d) $|1 + i\sqrt{3}| = 2$ ve $|1 - i| = \sqrt{2}$, bu yüzden $|z| = \frac{2^4}{(\sqrt{2})^6} = \frac{16}{8} = 2$.
:::

::: solution exr:plane-regions-draw
(a) Merkezi $-2i$ ve yarıçapı 2 olan çemberin iç bölgesi; kenar kesik çizgiyle çizilir. (b) Merkezi 1 ve yarıçapları 2 ile 3 olan çemberler arasındaki halka; iç çember kesik çizgiyle, dış çember düz çizgiyle çizilir. (c) $|z| \le 2$ dairesinin sağ yarısı; kenarları düz çizgiyle çizilir ve $-2i$ ile $2i$ arasındaki doğru parçasını da içerir. (d) $y = -1$ ve $y = 1$ doğruları arasındaki yatay şerit; kenarlar kesik çizgiyle çizilir.
:::

::: solution exr:plane-bisector
$z = x + yi$ için: $(x + 1)^2 + y^2 = x^2 + (y - 3)^2$, bu yüzden $2x + 1 = -6y + 9$ ve $x + 3y = 4$. Bu, $-1$ ile $3i$ arasındaki doğru parçasının orta dikmesidir. Kontrol edin: $-\frac{1}{2} + \frac{3}{2}i$ orta noktası $-\frac{1}{2} + \frac{9}{2} = 4$ denklemini sağlar.
:::

::: solution exr:plane-lattice
Tam sayılarla $a^2 + b^2 = 25$ olmalıdır. 25'e kadar olan kareler $0, 1, 4, 9, 16, 25$'tir ve toplamı 25 olan çiftler $0 + 25$ ile $9 + 16$'dır. Bu yüzden $z$, $\pm 5$, $\pm 5i$, $\pm 3 \pm 4i$ ve $\pm 4 \pm 3i$ sayılarından biridir: 12 sayı.
:::

::: solution exr:plane-sqrt-modulus
$15 + 8i$ için: $x^2 - y^2 = 15$ ve $x^2 + y^2 = |15 + 8i| = 17$, bu yüzden $x^2 = 16$ ve $y^2 = 1$. $2xy = 8 > 0$ olduğundan kökler $\pm(4 + i)$'dir. Kontrol edin: $(4 + i)^2 = 16 + 8i - 1 = 15 + 8i$.

$-3 - 4i$ için: $x^2 - y^2 = -3$ ve $x^2 + y^2 = 5$, bu yüzden $x^2 = 1$ ve $y^2 = 4$. $2xy = -4 < 0$ olduğundan kökler $\pm(1 - 2i)$'dir. Kontrol edin: $(1 - 2i)^2 = 1 - 4i - 4 = -3 - 4i$.
:::

::: solution exr:plane-perpendicular
(a) $\overline{z}w = (3 - 2i)(-2 + 3i) = -6 + 9i + 4i - 6i^2 = 13i$ saf sanaldır: dik. (b) $\overline{z}w = (1 + 2i)(-3 + 6i) = -3 + 6i - 6i + 12i^2 = -15$ gerçektir: paralel. Gerçekten de $w = -3z$. (c) $\overline{z}w = (2 - i)(1 + 3i) = 2 + 6i - i - 3i^2 = 5 + 5i$: ikisi de değil.
:::

::: solution exr:plane-apollonius
$z = x + yi$ için: $(x - 4)^2 + y^2 = 9(x^2 + y^2)$, bu yüzden $8x^2 + 8x + 8y^2 = 16$ ve $x^2 + x + y^2 = 2$. Tam kareye tamamlayın: $\left(x + \frac{1}{2}\right)^2 + y^2 = \frac{9}{4}$. Küme, merkezi $-\frac{1}{2}$ ve yarıçapı $\frac{3}{2}$ olan çemberdir. Kontrol edin: $z = 1$ için $|1 - 4| = 3 = 3|1|$ ve $z = -2$ için $|-6| = 6 = 3|-2|$.
:::

::: hint exr:plane-diagonals
$|z + w|^2$ ve $|z - w|^2$ ifadelerini @thm:plane-triangle teoreminin ispatındaki gibi yazın.
:::

::: solution exr:plane-diagonals
(a) @thm:plane-triangle teoreminin ispatındaki gibi şu eşitlikler geçerlidir:
$$ |z + w|^2 = |z|^2 + |w|^2 + 2\operatorname{Re}(\overline{z}w), \qquad |z - w|^2 = |z|^2 + |w|^2 - 2\operatorname{Re}(\overline{z}w). $$
İki satırı toplayın.

(b) Köşeleri $0$, $z$, $w$ ve $z + w$ olan paralelkenarın iki kenarı $|z|$, iki kenarı $|w|$ uzunluğundadır ve köşegenleri $|z + w|$ ile $|z - w|$'dir. Yani iki köşegenin karelerinin toplamı, dört kenarın karelerinin toplamına eşittir.
:::

::: hint exr:plane-reverse-triangle
$z = (z - w) + w$ yazın ve @thm:plane-triangle teoremini kullanın. Sonra $z$ ile $w$'yi değiştirin.
:::

::: solution exr:plane-reverse-triangle
@thm:plane-triangle teoremi gereğince $|z| = |(z - w) + w| \le |z - w| + |w|$, bu yüzden $|z| - |w| \le |z - w|$. $z$ ile $w$'yi değiştirin: $|w| - |z| \le |w - z| = |z - w|$. $\big||z| - |w|\big|$ sayısı $|z| - |w|$ ve $|w| - |z|$ sayılarından biridir, bu yüzden en çok $|z - w|$ kadardır.

Köşeleri $0$, $z$ ve $w$ olan üçgende kenar uzunlukları $|z|$, $|w|$ ve $|z - w|$'dir. Eşitsizlik, bir kenarın diğer iki kenarın farkından kısa olmadığını söyler.
:::

::: hint exr:plane-apollonius-general
İki tarafın karesini alın, terimleri bir araya getirin ve $1 - k^2 \ne 0$ ile bölün. $m = \frac{k^2}{k^2 - 1}$ deyin ve tam kareye tamamlayın.
:::

::: solution exr:plane-apollonius-general
(a) $z = x + yi$ için: $x^2 + y^2 = k^2\left((x - 1)^2 + y^2\right)$, bu yüzden $(1 - k^2)(x^2 + y^2) + 2k^2 x - k^2 = 0$. $1 - k^2$ ile bölün ve $m = \frac{k^2}{k^2 - 1}$ yazın, şunu bulursunuz:
$$ x^2 + y^2 - 2mx + m = 0, \qquad \text{yani} \qquad (x - m)^2 + y^2 = m^2 - m. $$
Burada $m^2 - m = m(m - 1) = \frac{k^2}{(k^2 - 1)^2} > 0$. Yani küme, merkezi $\frac{k^2}{k^2 - 1}$ ve yarıçapı $\frac{k}{|k^2 - 1|}$ olan çemberdir. $k = 2$ için: merkez $\frac{4}{3}$ ve yarıçap $\frac{2}{3}$. Çember gerçek ekseni $2$ ve $\frac{2}{3}$ noktalarında keser ve gerçekten de $|2| = 2|2 - 1|$ ile $\frac{2}{3} = 2 \cdot \frac{1}{3}$.

(b) $k = 1$ için noktalar 0'a ve 1'e eşit uzaklıktadır. Bunlar orta dikmeyi, yani $\operatorname{Re} z = \frac{1}{2}$ doğrusunu oluşturur.
:::

::: hint exr:plane-unit-circle
\(a) için $|z|^2 = z\overline{z}$ kullanın. (b) için, $\overline{w} = -w$ olan bir $w$ sayısının gerçek kısmı $\frac{w + \overline{w}}{2} = 0$'dır. (c) için, $1$'den $z$'ye ve $-1$'den $z$'ye giden oklar $z - 1$ ve $z + 1$ sayılarının vektörleridir.
:::

::: solution exr:plane-unit-circle
(a) $|z| = 1$ ise $z\overline{z} = 1$ ve $z \ne 0$, bu yüzden $\overline{z} = \frac{1}{z}$. $\overline{z} = \frac{1}{z}$ ise $|z|^2 = z\overline{z} = 1$, bu yüzden $|z| = 1$.

(b) $w = \frac{z + 1}{z - 1}$ olsun. (a) maddesi gereğince şunu buluruz:
$$ \overline{w} = \frac{\overline{z} + 1}{\overline{z} - 1} = \frac{\frac{1}{z} + 1}{\frac{1}{z} - 1} = \frac{1 + z}{1 - z} = -w. $$
Bu yüzden $\operatorname{Re} w = \frac{w + \overline{w}}{2} = 0$. Ayrıca $z \ne -1$ olduğundan $w \ne 0$. Yani $w$ saf sanaldır.

(c) $u = z - 1$ ve $v = z + 1$ olsun. O zaman $\overline{u}v = |u|^2 \frac{v}{u} = |u|^2 w$ saf sanaldır. @rem:plane-dot açıklaması gereğince $1$'den $z$'ye ve $-1$'den $z$'ye giden oklar diktir. Yani köşeleri $-1$, $1$ ve $z$ olan üçgenin $z$ köşesindeki açısı diktir. Bu, yarım çemberdeki açıdır (@thm:dot-thales): $-1$ ile $1$ arasındaki doğru parçası $|z| = 1$ çemberinin bir çapıdır.
:::

::: hint exr:plane-square-turn
\(a) için, birinci köşeden ikinci köşeye giden oku @ex:plane-square örneğindeki gibi her iki yönde $90^\circ$ döndürün. (b) için dörtgenin her kenarını bir sonraki kenarla karşılaştırın.
:::

::: solution exr:plane-square-turn
(a) $A = 2 + i$ ve $B = 5 + 3i$ olsun, yani $B - A = 3 + 2i$. Saat yönünün tersine döndürülünce: $i(3 + 2i) = -2 + 3i$, bu da $B + (-2 + 3i) = 3 + 6i$ ve $A + (-2 + 3i) = 4i$ köşelerini verir. Saat yönünde döndürülünce: $-i(3 + 2i) = 2 - 3i$, bu da $7$ ve $4 - 2i$ köşelerini verir.

(b) $z$'den $iz$'ye giden birinci kenarın oku $iz - z$'dir. İkinci kenarın oku $-z - iz = i(iz - z)$'dir, yani birinci okun $90^\circ$ döndürülmüş hâlidir. Aynı biçimde $-iz + z = i(-z - iz)$ ve $z + iz = i(z - iz)$, bu yüzden her kenar kendinden önceki kenarın $90^\circ$ döndürülmüş hâlidir. Böylece dört kenarın uzunluğu eşittir ve her açı diktir, yani dörtgen bir karedir.

(c) $z = a + bi$ için $i\overline{z} = i(a - bi) = b + ai$. $(a, b)$ noktası $(b, a)$ noktasına gider ve koordinatları değiştirmek, $y = x$ doğrusuna göre yansımadır.
:::

::: hint exr:plane-equilateral
$|z_1 - z_2|^2 = 2 - 2\operatorname{Re}(\overline{z_1}z_2)$ olduğunu gösterin. Sonra $\operatorname{Re}(\overline{z_1}z_2)$'yi bulmak için $|z_1 + z_2| = |-z_3| = 1$ eşitliğini kullanın. Her kenarın uzunluğunun $\sqrt{3}$ çıktığı görülür.
:::
