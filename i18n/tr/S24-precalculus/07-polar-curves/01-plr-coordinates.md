---
title: "Uzaklık ve yön"
source: content/S24-precalculus/07-polar-curves/01-plr-coordinates.md
source_hash: "06e8127c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir limandaki radar ekranı, doğudan $20^\circ$ kuzeye doğru yönde 5 km uzakta bir gemi gösteriyor. Ekran gemi için iki Kartezyen koordinat vermez. Bir uzaklık ve bir yön verir, çünkü dönen bir radar ışınının ölçtüğü şey budur. S19, böyle bir noktanın Kartezyen koordinatlarını @prop:uci-point ile buldu. S23 ise bir karmaşık sayıyı modülü ve argümanıyla anlattı. Bu kısım, uzaklığı ve yönü kendi başına bir koordinat sistemine dönüştürür.

## Kutupsal koordinatlar

::: definition def:plr-coordinates (Kutupsal koordinatlar)
$O$ orijinini, yani kutbu, ve pozitif $x$ eksenini, yani kutup eksenini sabitleyin. $r = OP$ ise ve $\theta$, bitim kenarı $OP$ ışını olan, radyan cinsinden bir açıysa $P \neq O$ noktasının **kutupsal koordinatlar**ı $(r, \theta)$ olur. Kutbun kutupsal koordinatları her $\theta$ için $(0, \theta)$ olur.
:::

Açı, S19'daki gibi kutup ekseninden başlayarak saat yönünün tersine ölçülür. Negatif bir açı saat yönünde döner. Kâğıt üzerinde kare ağ yerine kutupsal bir ağ çizeriz: $r$ değerleri için $O$ merkezli çemberler, $\theta$ değerleri için $O$'dan çıkan ışınlar. @fig:plr-grid üç noktalı bir örnek gösteriyor.

::: figure fig:plr-grid {fig=s24-plr-grid width=0.45}
Kutupsal bir ağ: $O$ kutbu merkezli, yarıçapı 1'den 5'e kadar olan çemberler ve $\frac{\pi}{6}$'nin katlarındaki ışınlar. $A$ noktasının kutupsal koordinatları $\left(4, \frac{2\pi}{3}\right)$ olur, $B = (-3, 4)$ noktası için $r = 5$ ve $\theta \approx 2.21$'dir, $C = (0, -2)$ noktası için $r = 2$ ve $\theta = -\frac{\pi}{2}$'dir.
:::

İki tür koordinat sinüs ve kosinüsle birbirine bağlanır.

::: proposition prop:plr-convert (Kutupsaldan Kartezyene ve geri dönüş)
$P$ noktasının kutupsal koordinatları $(r, \theta)$ ise Kartezyen koordinatları şunlardır:
$$ x = r\cos\theta, \qquad y = r\sin\theta. $$
Tersine, $P = (x, y) \neq O$ ise $r = \sqrt{x^2 + y^2}$ olur ve $\theta$, $\cos\theta = \frac{x}{r}$ ve $\sin\theta = \frac{y}{r}$ koşullarını sağlayan herhangi bir sayıdır. Böyle sayılardan biri, $x + iy$ karmaşık sayısının esas argümanıdır.
:::

::: proof
$P \neq O$ için ilk ifade @prop:uci-point önermesidir. $P = O$ için $r = 0$ olur ve her $\theta$ için iki taraf da 0'dır. Karşıtı için @prop:uci-point, $r = \sqrt{x^2 + y^2}$ eşitliğini ve $\theta$ üzerindeki iki koşulu verir. @def:polar-argument uyarınca, $\cos\theta = \frac{x}{r}$ ve $\sin\theta = \frac{y}{r}$ koşullarını sağlayan $\theta$ sayıları, $|z| = r$ olduğundan, tam olarak $z = x + iy$ sayısının argümanlarıdır. Esas argüman bunlardan biridir.
:::

Yani $P$ noktasının kutupsal koordinatları, $x + iy$ sayısının modülü ve bir argümanıdır. $\theta$'yı bulmak için @prop:polar-arg-formula önermesini kullanın: önce bölgeyi, sonra arktanjantı bulun.

::: example ex:plr-convert (Üç dönüşüm)
(a) $r = 4$ ve $\theta = \frac{2\pi}{3}$ olan $A$ noktası için
$$ x = 4\cos\frac{2\pi}{3} = 4 \cdot \left(-\frac{1}{2}\right) = -2, \qquad y = 4\sin\frac{2\pi}{3} = 4 \cdot \frac{\sqrt{3}}{2} = 2\sqrt{3}. $$
(b) $B = (-3, 4)$ noktası için $r = \sqrt{9 + 16} = 5$ olur. Nokta ikinci bölgededir, bu yüzden $\theta = \arctan\left(-\frac{4}{3}\right) + \pi \approx -0.927 + 3.142 = 2.214$ olur, bu da yaklaşık $126.9^\circ$'dir.

(c) $C = (0, -2)$ noktası negatif $y$ ekseni üzerindedir, bu yüzden $r = 2$ ve $\theta = -\frac{\pi}{2}$ olur. $\frac{3\pi}{2}$ açısı da aynı işi görür.
:::

::: pitfall pit:plr-arctan (Arktanjant yanlış yarıyı verir)
Arktanjant yalnızca $-\frac{\pi}{2}$ ile $\frac{\pi}{2}$ arasındaki açıları verir, bu yüzden $\theta = \arctan\frac{y}{x}$ yalnızca $y$ ekseninin sağındaki noktalar için doğrudur. $B = (-3, 4)$ için $\theta \approx -0.927$ verir ve $r = 5$, $\theta = -0.927$ olan nokta $(3, -4)$'tür. Bu nokta, $B$'nin $O$'ya göre karşısındaki noktadır. Önce her zaman noktayı çizin ve bölgesini bulun.
:::

## Uzaklıklar

İki noktanın orta noktası için $r$ ve $\theta$ cinsinden basit bir formül yoktur ama uzaklıkları için vardır.

::: proposition prop:plr-distance (Kutupsal koordinatlarda uzaklık)
Kutupsal koordinatları $(r_1, \theta_1)$ ve $(r_2, \theta_2)$ olan $P_1$ ve $P_2$ noktaları arasındaki $d$ uzaklığı şu eşitliği sağlar:
$$ d^2 = r_1^2 + r_2^2 - 2r_1r_2\cos(\theta_1 - \theta_2). $$
:::

::: proof
@prop:plr-convert ve uzaklık formülü ile şunu buluruz:
$$ d^2 = (r_1\cos\theta_1 - r_2\cos\theta_2)^2 + (r_1\sin\theta_1 - r_2\sin\theta_2)^2. $$
Parantezleri açın. Kareler $r_1^2(\cos^2\theta_1 + \sin^2\theta_1) = r_1^2$ verir, $r_2^2$ de aynı biçimde bulunur. Diğer terimler $-2r_1r_2(\cos\theta_1\cos\theta_2 + \sin\theta_1\sin\theta_2)$ verir ve parantez içi, toplam formülü uyarınca $\cos(\theta_1 - \theta_2)$'dir.
:::

$O$, $P_1$ ve $P_2$ bir üçgen oluşturduğunda bu, o üçgen için [[law-of-cosines|kosinüs teoremi]]dir.

::: example ex:plr-radar (Radarda iki gemi)
Bir radar, bir gemiyi $r = 5$ km, $\theta = \frac{\pi}{9}$ (yani $20^\circ$) konumunda, bir diğerini $r = 3$ km, $\theta = \frac{4\pi}{9}$ konumunda gösteriyor. İki yön arasındaki açı $\frac{3\pi}{9} = \frac{\pi}{3}$'tür, bu yüzden
$$ d^2 = 25 + 9 - 2 \cdot 5 \cdot 3 \cdot \cos\frac{\pi}{3} = 34 - 15 = 19, $$
ve gemiler arasındaki uzaklık $\sqrt{19} \approx 4.36$ km'dir.
:::

::: check chk:plr-coordinates
1. Kutupsal koordinatları $\left(2, \frac{\pi}{6}\right)$, $(3, \pi)$ ve $\left(\sqrt{2}, -\frac{3\pi}{4}\right)$ olan noktaların Kartezyen koordinatlarını bulun.
2. $(1, -1)$, $(-\sqrt{3}, 1)$ ve $(0, 5)$ noktalarının, $-\pi < \theta \le \pi$ olacak biçimde kutupsal koordinatlarını bulun.
3. Kutupsal koordinatları $\left(2, \frac{\pi}{6}\right)$ ve $\left(2, \frac{5\pi}{6}\right)$ olan noktalar arasındaki uzaklığı bulun.
:::
