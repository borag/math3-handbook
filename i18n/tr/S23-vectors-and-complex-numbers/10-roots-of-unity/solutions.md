---
title: Çözümler
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/solutions.md
source_hash: "ffa7d377"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:uni-roots
1. $1$, $i$, $-1$, $-i$ ve $\pm\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$ (işaretlerin dört seçiminin hepsiyle).
2. $\omega^{12} = \omega^{10}\,\omega^2 = \omega^2$, $\omega^{-1} = \omega^4$ ve $\overline{\omega^2} = \omega^3$.
3. $(-i)^6 = ((-i)^2)^3 = (-1)^3 = -1$, bu yüzden $-i$ bir altıncı dereceden birim kök değildir. $(-i)^{12} = ((-i)^6)^2 = 1$, bu yüzden on ikinci dereceden bir birim köktür.
:::

::: answer chk:uni-nth-roots
1. $-8$ sayısının modülü $8$, argümanı $\pi$'dir. Köklerin modülü $2$, açıları $\frac{\pi}{3}$, $\pi$, $\frac{5\pi}{3}$'tür: kökler $1 + \sqrt{3}\,i$, $-2$ ve $1 - \sqrt{3}\,i$'dir.
2. $a^2 - b^2 = -5$, $2ab = 12$ ve $a^2 + b^2 = 13$. Buradan $a^2 = 4$ olur ve kökler $2 + 3i$ ile $-2 - 3i$'dir.
3. Örneğin $(1 + i)\,\omega^3 = -1 - i$ ve $\omega = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$ için $(1 + i)\,\omega = \frac{1 - \sqrt{3}}{2} + \frac{1 + \sqrt{3}}{2}\,i$.
:::

::: answer chk:uni-sums
1. 100 terim, dörderli 25 grup oluşturur: $i^{4j}(1 + i + i^2 + i^3)$. Her grup, $n = 4$ için @thm:uni-sum-zero gereğince $0$'dır. Toplam $0$'dır.
2. $k = 1, 3, 5, 7$ için $\omega^k$: $\pm\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$, işaretlerin dört seçimiyle.
3. $1 \cdot \omega \cdot \omega^2 = \omega^3 = 1$ ve @prop:uni-product önermesi $(-1)^2 = 1$ verir.
:::

::: answer chk:uni-polygons
1. $(1 + 2i)\,i^k$: $1 + 2i$, $-2 + i$, $-1 - 2i$, $2 - i$.
2. $2\omega = -1 + \sqrt{3}\,i$ ve $\omega^2(1 + \sqrt{3}\,i) = 1 - \sqrt{3}\,i$. $0 + 2\omega + \omega^2(1 + \sqrt{3}\,i)$ toplamı $0$'dır, bu yüzden üçgen eşkenardır.
3. $2i$, $2i\,\omega = -\sqrt{3} - i$ ve $2i\,\omega^2 = \sqrt{3} - i$.
:::

## Alıştırmalar

::: solution exr:uni-list
(a) $\pm 1$ ve $\pm\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$. (b) $\pm 1$, $\pm i$ ve $\pm\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$. (c) $1$, $\frac{\sqrt{3}}{2} + \frac{1}{2}\,i$, $\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$ ve $i$; açıları $0^\circ$, $30^\circ$, $60^\circ$, $90^\circ$'dir. Çizimler düzgün bir altıgen, düzgün bir sekizgen ve düzgün bir on ikigenin dörtte biridir.
:::

::: solution exr:uni-powers
(a) $15 = 2 \cdot 7 + 1$, bu yüzden $\omega^{15} = \omega$. (b) $\omega^{-3} = \omega^{-3}\,\omega^7 = \omega^4$. (c) $50 = 7 \cdot 7 + 1$, bu yüzden $\omega^{50} = \omega$. (d) @prop:uni-powers gereğince $\overline{\omega^5} = \omega^2$. (e) $\omega^4\,\omega^6 = \omega^{10} = \omega^3$.
:::

::: solution exr:uni-cube-roots
(a) $3$, $3\omega = -\frac{3}{2} + \frac{3\sqrt{3}}{2}\,i$ ve $3\omega^2 = -\frac{3}{2} - \frac{3\sqrt{3}}{2}\,i$.

(b) $-i$ sayısının modülü $1$, açısı $\frac{3\pi}{2}$'dir. Köklerin açıları $\frac{\pi}{2}$, $\frac{7\pi}{6}$, $\frac{11\pi}{6}$'dır: kökler $i$, $-\frac{\sqrt{3}}{2} - \frac{1}{2}\,i$ ve $\frac{\sqrt{3}}{2} - \frac{1}{2}\,i$'dir. Kontrol: $i^3 = -i$.

(c) $1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$. Kökler $2^{1/6}\left(\cos\theta + i\sin\theta\right)$ biçimindedir ve $\theta = \frac{\pi}{12}$, $\frac{3\pi}{4}$, $\frac{17\pi}{12}$'dir.
:::

::: solution exr:uni-square-roots
(a) $a^2 - b^2 = -3$, $2ab = -4$, $a^2 + b^2 = 5$. Buradan $a^2 = 1$ olur ve kökler $1 - 2i$ ile $-1 + 2i$'dir.

(b) $a^2 - b^2 = 8$, $2ab = -6$, $a^2 + b^2 = 10$. Buradan $a^2 = 9$ olur ve kökler $3 - i$ ile $-3 + i$'dir.

(c) $a^2 - b^2 = 0$, $2ab = 2$, $a^2 + b^2 = 2$. Buradan $a^2 = 1$ olur ve kökler $1 + i$ ile $-1 - i$'dir.
:::

::: solution exr:uni-is-root
Bir birim kökün modülü $1$'dir, bu yüzden (d) ve (f) birim kök değildir: modülleri $\sqrt{2}$ ve $\frac{\sqrt{2}}{2}$'dir. Diğerleri birim köktür: (a) $n = 2$; (b) $n = 4$; (c) açı $\frac{\pi}{4}$'tür, bu yüzden $n = 8$; (e) bu, $n = 3$ için $\omega$'dır, bu yüzden $n = 3$.
:::

::: solution exr:uni-quadratic
(a) $D = (3 + i)^2 - 4(2 + 2i) = -2i$ ve $(1 - i)^2 = -2i$. Buradan $z = \frac{3 + i \pm (1 - i)}{2}$, yani $z = 2$ ya da $z = 1 + i$. Kontrol: $4 - 2(3 + i) + 2 + 2i = 0$.

(b) $D = i^2 - 8 = -9$ ve $(3i)^2 = -9$. Buradan $z = \frac{-i \pm 3i}{2}$, yani $z = i$ ya da $z = -2i$. Kontrol: $i^2 + i \cdot i + 2 = 0$.
:::

::: solution exr:uni-z6
$u = z^3$ ile: $u^2 + 7u - 8 = (u - 1)(u + 8) = 0$, bu yüzden $z^3 = 1$ ya da $z^3 = -8$. Birincisi $1$ ve $-\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$ verir. İkincisi bunların $-2$ katını verir: $-2$ ve $1 \pm \sqrt{3}\,i$.
:::

::: solution exr:uni-sum-cos7
@eq:uni-sum-zero eşitliğinin $n = 7$ için gerçek kısmını alın: $\sum_{k = 0}^{6} \cos\frac{2\pi k}{7} = 0$. $\cos\frac{2\pi (7 - k)}{7} = \cos\left(2\pi - \frac{2\pi k}{7}\right) = \cos\frac{2\pi k}{7}$ olduğundan $k$ ve $7 - k$ için terimler eşittir. Böylece $1 + 2\left(\cos\frac{2\pi}{7} + \cos\frac{4\pi}{7} + \cos\frac{6\pi}{7}\right) = 0$.
:::

::: solution exr:uni-power-sums
(a) $\omega^2$, $n = 3$ için $\omega$'dır, bu yüzden toplam üçüncü dereceden birim köklerin toplamıdır, yani $0$. (b) Bu, (a) toplamının $\omega$ katıdır, bu yüzden $0$'dır. (c) $n = 6$ ve $m = 3$ ile @prop:uni-power-sums gereğince toplam $0$'dır; gerçekten de $\omega^3 = -1$ ve terimler $1, -1, 1, -1, 1, -1$'dir. (d) $\omega^5 = \overline{\omega}$, bu yüzden çarpım $|1 + \omega|^2 = \left(\frac{3}{2}\right)^2 + \left(\frac{\sqrt{3}}{2}\right)^2 = 3$.
:::

::: solution exr:uni-primitive-list
@prop:uni-primitive gereğince $k$ ile $n$'nin $1$'den büyük ortak böleni olmamalıdır. $n = 6$ için: $k = 1, 5$, iki kök. $n = 8$ için: $k = 1, 3, 5, 7$, dört kök. $n = 10$ için: $k = 1, 3, 7, 9$, dört kök. İlkel altıncı dereceden birim kökler $\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$'dir.
:::

::: solution exr:uni-hexagon
$c = 2 + i$, $v - c = 2$ ve $\omega = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$ ile @eq:uni-polygon gereğince köşeler $c + 2\omega^k$ sayılarıdır:
$$ 4 + i, \quad 3 + (1 + \sqrt{3})\,i, \quad 1 + (1 + \sqrt{3})\,i, \quad i, \quad 1 + (1 - \sqrt{3})\,i, \quad 3 + (1 - \sqrt{3})\,i. $$
:::

::: solution exr:uni-third-vertex
Burada $b - a = 3 + i$. $a$'dan $b$'ye giden okun solundaki üçgen için, $\omega = -\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$ olmak üzere $c = b + \omega(b - a)$ olur:
$$ c = \frac{5 - \sqrt{3}}{2} + \frac{3 + 3\sqrt{3}}{2}\,i. $$
Öbürü için $c' = b + \overline{\omega}(b - a) = \frac{5 + \sqrt{3}}{2} + \frac{3 - 3\sqrt{3}}{2}\,i$ (@pit:uni-orientation).
:::

::: solution exr:uni-z4-real
(a) $-4$ sayısının modülü $4$, argümanı $\pi$'dir. Bir dördüncü dereceden kök $\sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right) = 1 + i$'dir. $1, i, -1, -i$ ile çarpın: çözümler $1 + i$, $-1 + i$, $-1 - i$ ve $1 - i$'dir.

(b) $(z - 1 - i)(z - 1 + i) = (z - 1)^2 - i^2 = z^2 - 2z + 2$ ve $(z + 1 - i)(z + 1 + i) = (z + 1)^2 + 1 = z^2 + 2z + 2$. Çarpımları $(z^2 + 2)^2 - (2z)^2 = z^4 + 4z^2 + 4 - 4z^2 = z^4 + 4$'tür.
:::

::: hint exr:uni-cos-sum-alpha
@eq:uni-sum-zero eşitliğini $\cos\alpha + i\sin\alpha$ ile çarpın.
:::

::: solution exr:uni-cos-sum-alpha
Kutupsal biçimde çarpım kuralıyla $(\cos\alpha + i\sin\alpha)\,\omega^k = \cos\left(\alpha + \frac{2\pi k}{n}\right) + i\sin\left(\alpha + \frac{2\pi k}{n}\right)$. Bu sayıların $k = 0, \dots, n - 1$ üzerinden toplamı, @eq:uni-sum-zero toplamının $(\cos\alpha + i\sin\alpha)$ katıdır, bu yüzden $0$'dır. Gerçek kısmı kosinüslerin toplamı, sanal kısmı sinüslerin toplamıdır.
:::

::: hint exr:uni-golden
$1 - \omega^2 = (1 - \omega)(1 + \omega)$. $|1 + \omega|^2 = (1 + \omega)(1 + \overline{\omega})$ değerini @eq:uni-cos72 ile hesaplayın.
:::

::: solution exr:uni-golden
(a) $|1 - \omega^2| = |1 - \omega|\,|1 + \omega|$, bu yüzden köşegenin kenara oranı $|1 + \omega|$'dır. Şimdi şu eşitlik geçerlidir:
$$ |1 + \omega|^2 = 2 + \omega + \overline{\omega} = 2 + 2\cos 72^\circ = 2 + \frac{\sqrt{5} - 1}{2} = \frac{3 + \sqrt{5}}{2} = \left(\frac{1 + \sqrt{5}}{2}\right)^2. $$
Böylece $|1 + \omega| = \frac{1 + \sqrt{5}}{2}$.

(b) İki kat açı formülüyle $2 + 2\cos 72^\circ = 2 + 2(2\cos^2 36^\circ - 1) = 4\cos^2 36^\circ$. Böylece $|1 + \omega| = 2\cos 36^\circ$ ve $\cos 36^\circ = \frac{1 + \sqrt{5}}{4}$.
:::

::: hint exr:uni-order-divides
$n$ sayısını $d$'ye kalanlı bölün: $0 \le r < d$ olmak üzere $n = qd + r$. $\zeta^r = 1$ olduğunu gösterin.
:::

::: solution exr:uni-order-divides
İpucuyla $\zeta^r = \zeta^n\,(\zeta^d)^{-q} = 1 \cdot 1 = 1$. $0 \le r < d$ olduğundan ve $d$, $\zeta^d = 1$ eşitliğini sağlayan en küçük pozitif tam sayı olduğundan $r = 0$. Yani $d$, $n$'yi böler. $\zeta$ sayısı bir $d$. dereceden birim köktür ve $1 \le m < d$ olan hiçbir daha küçük $\zeta^m$ kuvveti $1$ değildir, bu yüzden $\zeta$ ilkel bir $d$. dereceden birim köktür.

$n = 12$ için: $d = 1$ için $1$; $d = 2$ için $\omega^6 = -1$; $d = 3$ için $\omega^4, \omega^8$; $d = 4$ için $\omega^3, \omega^9$; $d = 6$ için $\omega^2, \omega^{10}$; $d = 12$ için $\omega, \omega^5, \omega^7, \omega^{11}$. Toplam $1 + 1 + 2 + 2 + 2 + 4 = 12$.
:::

::: hint exr:uni-circle-triangle
Karmaşık sayılar için de, vektörlerde olduğu gibi, $|u + v|^2 + |u - v|^2 = 2|u|^2 + 2|v|^2$. Bunu $u = a$ ve $v = b$ ile kullanın.
:::

::: solution exr:uni-circle-triangle
$a + b = -c$ olduğundan $|a + b| = |c| = 1$. İpucundaki kuralla $|a - b|^2 = 2 + 2 - 1 = 3$, yani $|a - b| = \sqrt{3}$. Aynı biçimde $|b - c| = |c - a| = \sqrt{3}$. Üç kenar da eşittir.
:::

::: hint exr:uni-sum-squares
$|z - \omega^k|^2 = (z - \omega^k)(\overline{z} - \overline{\omega^k})$ yazın ve $|z| = |\omega^k| = 1$ olduğunu kullanın.
:::

::: solution exr:uni-sum-squares
İpucuyla $|z - \omega^k|^2 = 2 - z\,\overline{\omega^k} - \overline{z}\,\omega^k$. $k = 0, \dots, n - 1$ üzerinden toplayın. $\omega^k$ sayılarının toplamı @thm:uni-sum-zero gereğince $0$'dır, eşleniklerinin toplamı da öyle. Toplam $2n$'dir.
:::

::: hint exr:uni-binomial
$\omega$, $n = 3$ için @eq:uni-omega eşitliğindeki gibi olsun. $(1 + 1)^n + (1 + \omega)^n + (1 + \omega^2)^n$ ifadesini binom teoremiyle açın ve @prop:uni-power-sums önermesini kullanın. Sonra $1 + \omega = \cos\frac{\pi}{3} + i\sin\frac{\pi}{3}$ olduğunu görün.
:::

::: solution exr:uni-binomial
Binom teoremine göre ipucundaki toplam $\sum_{k} \binom{n}{k}(1 + \omega^k + \omega^{2k})$'dır. @prop:uni-power-sums gereğince parantez, 3 sayısı $k$'yı bölüyorsa $3$, bölmüyorsa $0$'dır. Yani toplam, alıştırmanın sol tarafının $3$ katıdır. Şimdi $1 + \omega = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i = \cos\frac{\pi}{3} + i\sin\frac{\pi}{3}$ ve $1 + \omega^2$ bunun eşleniğidir. De Moivre formülüyle $(1 + \omega)^n + (1 + \omega^2)^n = 2\cos\frac{n\pi}{3}$. Böylece toplam $2^n + 2\cos\frac{n\pi}{3}$'tür.
:::

::: hint exr:uni-napoleon
$a$, $b$, $c$ saat yönünün tersi sırasında olsun ve $\omega$, @prop:uni-equilateral önermesindeki gibi olsun. $bc$ kenarı üzerindeki üçgen, saat yönünün tersi sırasıyla $c$, $b$, $p$'dir, bu yüzden $c + \omega b + \omega^2 p = 0$. $p$'yi ve $g_1 = \frac{b + c + p}{3}$ merkezini bulun. Aynısını öbür kenarlar için yapın ve $g_1 + \omega g_2 + \omega^2 g_3$ ifadesini test edin.
:::

::: solution exr:uni-napoleon
İpucundan $p = -\omega c - \omega^2 b$ ve $g_1 = \frac{1}{3}\left((1 - \omega^2)\,b + (1 - \omega)\,c\right)$. Aynı biçimde, $a, c, q$ ve $b, a, r$ üçgenleriyle merkezler $g_2 = \frac{1}{3}\left((1 - \omega^2)\,c + (1 - \omega)\,a\right)$ ve $g_3 = \frac{1}{3}\left((1 - \omega^2)\,a + (1 - \omega)\,b\right)$'dir. $3(g_1 + \omega g_2 + \omega^2 g_3)$ ifadesinde $a$'nın çarpanı $\omega(1 - \omega) + \omega^2(1 - \omega^2) = \omega - \omega^4 = 0$'dır. $b$'nin çarpanı $(1 - \omega^2) + \omega^2(1 - \omega) = 1 - \omega^3 = 0$ ve $c$'nin çarpanı $(1 - \omega) + \omega(1 - \omega^2) = 1 - \omega^3 = 0$'dır. Yani $g_1 + \omega g_2 + \omega^2 g_3 = 0$. Merkezlerin hepsi tek bir noktada değildir. Gerçekten, $g_1 + g_2 + g_3 = \frac{1}{3}(2 - \omega - \omega^2)(a + b + c) = a + b + c$, bu yüzden ortak bir nokta $abc$ üçgeninin ağırlık merkezi olurdu ve bu nokta üçgenin içindedir, oysa $g_1$ dışındadır. İki merkez eşit olsaydı denklem üçüncüyü de onlara eşit yapardı. @prop:uni-equilateral gereğince $g_1$, $g_2$, $g_3$ bir eşkenar üçgendir.
:::
