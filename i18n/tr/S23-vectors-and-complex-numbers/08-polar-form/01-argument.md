---
title: Argüman
source: content/S23-vectors-and-complex-numbers/08-polar-form/01-argument.md
source_hash: "c95c06cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemin bir noktasının iki koordinatı vardır. Aynı noktayı orijine uzaklığından ve orijinden gördüğümüz yönden de bulabiliriz. $z = a + bi$ karmaşık sayısı için $0$'a olan uzaklık, Bölüm 7'deki [[modulus|modül]], yani $|z| = \sqrt{a^2 + b^2}$ sayısıdır. Bu kısımda yönü ölçeceğiz.

Bir açıyı pozitif gerçek eksenden başlayarak, saat yönünün tersine ve radyan cinsinden ölçeriz. Negatif bir açı saat yönünde döner. $\theta$ açısı, birim çember üzerindeki $\cos\theta + i\sin\theta$ noktasını verir. $z \ne 0$ iken $z/|z|$ sayısının modülü $1$'dir, yani o da birim çember üzerindedir. Bu sayı, $0$'dan çıkıp $z$'den geçen ışının çemberle kesiştiği noktadır.

::: definition def:polar-argument (Argüman)
$z = a + bi$, $z \ne 0$ olan bir karmaşık sayı olsun. $z$'nin bir **argüman**ı, şu koşulu sağlayan bir $\theta$ gerçek sayısıdır:
$$ \cos\theta = \frac{a}{|z|} \quad\text{ve}\quad \sin\theta = \frac{b}{|z|}. $$
:::

::: lean def:polar-argument
:::

Yani $0$'dan $\theta$ açısıyla çıkan ışın $z$'den geçiyorsa, $\theta$ sayısı $z$'nin bir argümanıdır. Her $z \ne 0$ için bir argüman vardır, çünkü $z/|z|$ birim çemberin bir noktasıdır ve birim çemberin her noktası bir $\theta$ açısı için $\cos\theta + i\sin\theta$ biçimindedir. $0$ sayısının argümanı yoktur: bir yönü yoktur.

Argüman tek değildir. Açıya $2\pi$ eklediğimizde sinüs ve kosinüs değişmez. Bu yüzden $\theta$ ile birlikte $\theta + 2\pi$, $\theta - 2\pi$, $\theta + 4\pi$ ve benzerleri de argümandır (@fig:polar-argument). Tersine, sinüsleri ve kosinüsleri aynı olan iki açı birim çemberde aynı noktayı verir, yani aralarındaki fark tam sayıda tam dönüştür. Böylece $z$'nin argümanları tam olarak $\theta + 2\pi k$ sayılarıdır, burada $k$ bir tam sayıdır.

::: figure fig:polar-argument {fig=s23-polar-argument width=0.95}
$z = -1 + \sqrt{3}\,i$ sayısının üç argümanı. (a) $2\pi/3$ kadar dönüş. (b) Bir tam dönüş daha, $2\pi/3 + 2\pi$. (c) Saat yönündeki $-4\pi/3$ dönüşü. Üç dönüş de aynı ışın üzerinde biter.
:::

## Esas argüman

Her $z$ için tek bir sayı elde etmek üzere bir argüman seçeriz.

::: definition def:polar-principal-argument (Esas argüman)
$z \ne 0$ olsun. $z$'nin $\arg z$ ile gösterilen **esas argüman**ı, $z$'nin $-\pi < \theta \le \pi$ koşulunu sağlayan $\theta$ argümanıdır. Bazı kitaplar esas argümanı $[0, 2\pi)$ aralığında seçer. O kitaplarda $-i$ sayısının esas argümanı $\frac{3\pi}{2}$ olur, burada ise $-\frac{\pi}{2}$'dir.
:::

::: lean def:polar-principal-argument
:::

Böyle tek bir argüman vardır. $z$'nin argümanları birbirinden $2\pi$ aralıklıdır, $(-\pi, \pi]$ aralığının uzunluğu $2\pi$'dir ve aralık iki ucundan yalnızca birini içerir. Üst yarı düzlem $0$ ile $\pi$ arasındaki esas argümanları, alt yarı düzlem $-\pi$ ile $0$ arasındakileri verir. Negatif gerçek eksen üzerinde esas argüman $-\pi$ değil, $\pi$'dir.

::: example ex:polar-four-quadrants
Eksenler üzerindeki dört sayı için $\arg 1 = 0$, $\arg i = \pi/2$, $\arg(-1) = \pi$ ve $\arg(-i) = -\pi/2$ olur.

$\pm 2 \pm 2i$ sayılarının modülü $2\sqrt{2}$'dir ve her biri eksenler arasındaki açıortaylardan biri üzerindedir (@fig:polar-quadrants). Bu yüzden $\arg(2 + 2i) = \pi/4$ ve $\arg(-2 + 2i) = 3\pi/4$ olur. Alt yarı düzlemde saat yönünde döneriz: $\arg(-2 - 2i) = -3\pi/4$ ve $\arg(2 - 2i) = -\pi/4$.
:::

::: figure fig:polar-quadrants {fig=s23-polar-quadrants width=0.55}
$\pm 2 \pm 2i$ sayılarının esas argümanları. Gerçek eksenin üstünde pozitif, altında negatiftir. Renkli çizilen negatif gerçek eksen üzerinde esas argüman $\pi$'dir.
:::

## Esas argümanı hesaplamak

$a \ne 0$ olan $z = a + bi$ için bir $\theta$ argümanı $\tan\theta = \sin\theta / \cos\theta = b/a$ koşulunu sağlar. Arktanjant, bu tanjanta sahip ve $-\pi/2$ ile $\pi/2$ arasında kalan bir açı verir. Bu açı, yalnızca $z$ sanal eksenin sağında olduğunda doğru açıdır.

::: proposition prop:polar-arg-formula (Arktanjanttan esas argüman)
$z = a + bi$ ve $z \ne 0$ olsun. O zaman şu eşitlik geçerlidir:
$$ \arg z = \begin{cases} \arctan(b/a) & \text{eğer } a > 0, \\ \arctan(b/a) + \pi & \text{eğer } a < 0 \text{ ve } b \ge 0, \\ \arctan(b/a) - \pi & \text{eğer } a < 0 \text{ ve } b < 0, \\ \pi/2 & \text{eğer } a = 0 \text{ ve } b > 0, \\ -\pi/2 & \text{eğer } a = 0 \text{ ve } b < 0. \end{cases} $$ {#eq:polar-arg-formula}
:::

::: lean prop:polar-arg-formula
:::

İspatın planı: önce $a > 0$ durumunu $1 + \tan^2\theta = 1/\cos^2\theta$ özdeşliğiyle gösterin. Sonra $a < 0$ durumunu, sağda kalan $-z$ sayısından elde edin.

::: proof
$a > 0$ ve $\theta = \arctan(b/a)$ olsun. O zaman $-\pi/2 < \theta < \pi/2$ olur, yani $\cos\theta > 0$ olur ve şu eşitlik geçerlidir:
$$ \cos\theta = \frac{1}{\sqrt{1 + \tan^2\theta}} = \frac{1}{\sqrt{1 + b^2/a^2}} = \frac{a}{\sqrt{a^2 + b^2}} = \frac{a}{|z|}. $$
Ayrıca $\sin\theta = \tan\theta\cos\theta = (b/a)(a/|z|) = b/|z|$. Demek ki $\theta$, $z$'nin bir argümanıdır ve $(-\pi, \pi]$ içindedir.

$a < 0$ olsun. $-z = -a - bi$ sayısının gerçek kısmı pozitif olan $-a$'dır ve $(-b)/(-a) = b/a$. İlk duruma göre $\theta = \arctan(b/a)$ sayısı $-z$'nin bir argümanıdır. $\cos(\theta \pm \pi) = -\cos\theta$ ve $\sin(\theta \pm \pi) = -\sin\theta$ olduğundan hem $\theta + \pi$ hem de $\theta - \pi$, $z$'nin argümanlarıdır. $b \ge 0$ ise $b/a \le 0$ olur, yani $-\pi/2 < \theta \le 0$ ve $\theta + \pi$ sayısı $(\pi/2, \pi]$ içinde kalır. $b < 0$ ise $b/a > 0$ olur, yani $0 < \theta < \pi/2$ ve $\theta - \pi$ sayısı $(-\pi, -\pi/2)$ içinde kalır.

$a = 0$ olsun. O zaman $z = bi$ olur ve $\cos\theta = 0$ ile $\sin\theta = b/|b|$ koşulları, $b > 0$ için $\theta = \pi/2$, $b < 0$ için $\theta = -\pi/2$ verir.
:::

::: example ex:polar-arg-compute
$z = -3 + 4i$ için $a < 0$ ve $b \ge 0$ olduğundan $\arg z = \arctan(-4/3) + \pi \approx -0.927 + 3.142 = 2.214$ olur, bu da yaklaşık $126.9^\circ$ eder. $z = -3 - 4i$ için $a < 0$ ve $b < 0$ olduğundan $\arg z = \arctan(4/3) - \pi \approx 0.927 - 3.142 = -2.214$ olur.
:::

::: pitfall pit:polar-arg-range (Argümanın aralığı)
$(-\pi, \pi]$ aralığından üç hata doğar.

1. Bazı kitaplar ve hesap makineleri bunun yerine $[0, 2\pi)$ aralığını kullanır. Orada $\arg(-i) = 3\pi/2$ olur, bu kitapta ise $\arg(-i) = -\pi/2$ olur. İki açı da aynı ışını verir. Hangi aralığı kullandığınızı her zaman söyleyin.
2. Arktanjant yalnızca $-\pi/2$ ile $\pi/2$ arasındaki açıları verir. $-1 - i$ için $b/a = 1$ ve $\arctan 1 = \pi/4$ olur, ama $-1 - i$ üçüncü bölgededir ve $\arg(-1 - i) = -3\pi/4$ olur (@fig:polar-arctan). Önce bölgeyi bulun, sonra @eq:polar-arg-formula eşitliğini kullanın.
3. $\arg z + \arg w$ toplamı aralığın dışına çıkabilir. O zaman bu toplam $zw$'nin bir argümanıdır ama $\arg(zw)$ değildir. Kısım 3'teki @rem:polar-arg-product açıklaması bir örnek ve doğru kuralı verir.
:::

::: figure fig:polar-arctan {fig=s23-polar-arctan width=0.5}
$1 + i$ ve $-1 - i$ sayıları $0$'dan geçen tek bir doğru üzerindedir, bu yüzden ikisi için de $b/a = 1$ olur. Arktanjant ikisi için de $\pi/4$ verir, ama $\arg(-1 - i) = -3\pi/4$'tür.
:::

::: check chk:polar-argument
1. $\arg(3i)$, $\arg(-5)$ ve $\arg(1 - i)$ değerlerini bulun.
2. $\arg(-1 + \sqrt{3}\,i)$ değerini bulun.
3. Bir arkadaşınız $\arg(-2) = -\pi$ yazıyor. Bu doğru mu?
4. $i$ sayısının birbirinden farklı üç argümanını verin.
:::
