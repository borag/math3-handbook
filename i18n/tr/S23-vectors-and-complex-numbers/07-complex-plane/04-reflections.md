---
title: Yansıma olarak eşlenik ve ilk dönme
source: content/S23-vectors-and-complex-numbers/07-complex-plane/04-reflections.md
source_hash: "b6e43b10"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Üç görüntü

$z = a + bi$ sayısının eşleniği $\overline{z} = a - bi$'dir. $(a, b)$ noktası $(a, -b)$ noktasına gider, bu yüzden $\overline{z}$, $z$'nin gerçek eksene göre simetriğidir. Aynı biçimde $-z = -a - bi$ noktası $(-a, -b)$'dir, yani $z$'nin 0 etrafındaki yarım dönüş altındaki görüntüsüdür. $-\overline{z} = -a + bi$ ise $z$'nin sanal eksene göre simetriğidir (@fig:plane-reflections).

::: figure fig:plane-reflections {fig=s23-plane-reflections width=0.62}
$z = 3 + 2i$ sayısı ve onun üç görüntüsü. $\overline{z}$, $z$'nin gerçek eksene göre simetriğidir, $-\overline{z}$ sanal eksene göre simetriğidir, $-z$ ise 0 etrafındaki yarım dönüş altındaki görüntüdür. Dört nokta, merkezi 0 olan bir dikdörtgenin köşeleridir.
:::

Bu resim, Bölüm 6'daki eşlenik kurallarını açıklar. Yansıma uzaklıkları korur, bu yüzden $|\overline{z}| = |z|$ olur. Yansıma altında yerinde kalan noktalar eksenin noktalarıdır: ancak ve ancak $z$ gerçekse $\overline{z} = z$ olur (@prop:cx-conj-rules (d)). Aynı biçimde ancak ve ancak $z$ sanal eksen üzerindeyse $\overline{z} = -z$ olur. $z$ ile $\overline{z}$'nin orta noktası $\frac{z + \overline{z}}{2} = \operatorname{Re} z$'dir ve eksenin bir noktasıdır.

## Eşlenik çiftler

@thm:cx-quadratic gereğince, gerçek katsayılı ve $D < 0$ olan bir ikinci dereceden denklemin iki çözümü birbirinin eşleniğidir. Düzlemde bunlar gerçek eksene göre birbirinin simetriğidir. @fig:plane-root-pairs, $c$ büyürken $z^2 - 2z + c = 0$ denkleminin çözümlerini izler. Çözümlerin toplamı hep 2'dir, bu yüzden orta noktaları hep 1'dir. $c < 1$ için çözümler gerçek eksen üzerinde $1 \pm \sqrt{1 - c}$'dir ve birbirine doğru yaklaşırlar. $c = 1$ için 1'de buluşurlar. $c > 1$ için çözümler $1 \pm i\sqrt{c - 1}$'dir ve gerçek eksene göre simetrik kalarak eksenden yukarı ve aşağı doğru ayrılırlar.

::: figure fig:plane-root-pairs {fig=s23-plane-root-pairs width=0.5}
$c = -3, 0, 1, 2, 5, 10$ için $z^2 - 2z + c = 0$ denkleminin iki çözümü. $c < 1$ için çözümler gerçek eksen üzerindedir. $c = 1$ için 1'de buluşurlar. $c > 1$ için $\operatorname{Re} z = 1$ doğrusu üzerinde eşleniktirler. Etiketler üstteki çözümlerin üzerindedir. Alttaki her çözüm, onun gerçek eksene göre simetriğidir.
:::

## $i$ ile çarpma çeyrek dönüştür

$z = a + bi$ sayısını $i$ ile çarpın, şunu bulursunuz:
$$ iz = ai + bi^2 = -b + ai. $$
$(a, b)$ noktası $(-b, a)$ noktasına gider. Bölüm 3'te $(-b, a)$ vektörünün, $(a, b)$ vektörünün saat yönünün tersine $90^\circ$ döndürülmüş hâli olduğunu görmüştük.

::: proposition prop:plane-i-turn ($i$ ile çarpma)
Her $z$ karmaşık sayısı için $iz$ noktası, $z$ noktasının 0 etrafında saat yönünün tersine $90^\circ$ döndürülmüş hâlidir. $-z$ noktası $z$'nin $180^\circ$ döndürülmüş hâlidir, $-iz$ ise $z$'nin saat yönünde $90^\circ$ döndürülmüş hâlidir.
:::

::: proof
$z = a + bi$ için $iz = -b + ai$ olur, yani $(-b, a)$ noktası. @sec:angle kısmı, $(-b, a)$ noktasının $(a, b)$ noktasının saat yönünün tersine $90^\circ$ döndürülmüş hâli olduğunu gösterir. Sonra $-z = i(iz)$, $z$'nin iki kez $90^\circ$ döndürülmüş hâlidir, yani $180^\circ$ döndürülmüş hâlidir. $-iz = i(-z)$ ise $z$'nin saat yönünün tersine $270^\circ$ döndürülmüş hâlidir, bu da saat yönünde $90^\circ$'dir.
:::

::: lean prop:plane-i-turn
:::

@rem:plane-dot açıklamasıyla kontrol edin: $\overline{z} \cdot iz = i|z|^2$ saf sanaldır, bu yüzden $z$ ve $iz$ okları diktir (@fig:plane-turn (a)) ve $|iz| = |i|\,|z| = |z|$ olur.

::: figure fig:plane-turn {fig=s23-plane-turn width=0.85}
(a) $iz = -b + ai$ oku, $z = a + bi$ okunun 0 etrafında $90^\circ$ döndürülmüş hâlidir. (b) $H$ şeklinin her noktasını $i$ ile çarpın: şekil $90^\circ$ döner. Dört çeyrek dönüş onu başa getirir, çünkü $i^4 = 1$.
:::

Artık $i^2 = -1$ kuralının bir resmi var. $-1$ ile çarpma düzlemin bir yarım dönüşüdür, $i$ ile çarpma ise bir çeyrek dönüştür. İki çeyrek dönüş bir yarım dönüş yapar (@fig:plane-opening). Bölüm 6'daki problem, sayı doğrusu üzerinde karesi $-1$ olan bir sayı aramaktı. Doğru üzerinde böyle bir sayı yoktur ama düzlemde vardır: doğrunun bir adım dışında.

Bir şeklin her noktasını $i$ ile çarparsak şeklin tamamı 0 etrafında $90^\circ$ döner (@fig:plane-turn (b)). Başka bir $c$ noktası etrafındaki dönme de kolaydır: $z$ noktası $c + i(z - c)$ noktasına gider, çünkü $z - c$, $c$'den $z$'ye giden oktur.

::: example ex:plane-square
$A = 1 + i$ ve $B = 4 + 2i$ noktaları, saat yönünün tersi sırayla yazılmış bir $ABCD$ karesinin iki komşu köşesidir. $C$ ve $D$'yi bulun.

$A$'dan $B$'ye giden ok $B - A = 3 + i$'dir. $B$'den $C$'ye giden ok, bu okun saat yönünün tersine $90^\circ$ döndürülmüş hâlidir, yani $i(3 + i) = -1 + 3i$ olur. Buna göre şunları buluruz:
$$ C = B + (-1 + 3i) = 3 + 5i, \qquad D = A + (-1 + 3i) = 4i. $$
Kontrol edin: $|C - B| = |-1 + 3i| = \sqrt{10} = |B - A|$ ve köşegenlerin orta noktaları ikisi de $\frac{A + C}{2} = 2 + 3i = \frac{B + D}{2}$'dir.
:::

Bölüm 8, 0'dan farklı herhangi bir karmaşık sayı ile çarpmanın düzlemi döndürdüğünü ve uzattığını gösterir. Dönmenin açısı sayının [[argument>|argümanıdır]], uzatma ise sayının modülüdür. Bu, bir karmaşık sayının [[polar-form>|kutupsal biçimine]] götürür.

::: check chk:plane-reflections
1. $z = -2 + 5i$ olsun. $\overline{z}$, $-z$, $iz$ ve $z$'nin sanal eksene göre simetriğini yazın.
2. Bir karenin $0$, $1$, $1 + i$ ve $i$ köşelerini $i$ ile çarpın. Kareyi ve görüntüsünü çizin.
3. $5$ noktasını $2$ etrafında saat yönünün tersine $90^\circ$ döndürürseniz hangi noktayı elde edersiniz?
:::
