---
title: Çözümler
source: content/S24-precalculus/06-parametric-curves/solutions.md
source_hash: "8de1d56d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pmc-motion
1. Noktalar $(-3, 4)$, $(-2, 1)$, $(-1, 0)$, $(0, 1)$ ve $(1, 4)$'tür. $t = x + 1$ olduğu için eğri, tepe noktası $(-1, 0)$ olan $y = (x + 1)^2$ parabolüdür ve soldan sağa doğru çizilir.
2. $t = 3$ için nokta $(9, 27 - 9) = (9, 18)$'dir.
3. $t^2 = 4$ denkleminden $t = \pm 2$ bulunur. Yalnızca $t = -2$ için $y = -8 + 6 = -2$ olur, bu yüzden nokta $(4, -2)$'den bir kez, $t = -2$ anında geçer.
4. $0 \le t < 2\pi$ için $x = 2\cos t$, $y = -2\sin t$.
:::

::: answer chk:pmc-eliminate
1. $t = \frac{x - 1}{2}$, bu yüzden $y = 2(x - 1) - 3 = 2x - 5$. Doğrunun tamamı çizilir.
2. $x \ge 0$ ile $t = x^2$, bu yüzden $x \ge 0$ için $y = x^2 + 1$: parabolün sağ yarısı, tepe noktası $(0, 1)$.
3. $(x - 2)^2 + (y + 1)^2 = 9$: merkezi $(2, -1)$ ve yarıçapı 3 olan çember.
4. $0 \le t \le 1$ için $x = 1 + 3t$, $y = 2 + 6t$. $t = \frac{1}{3}$ için nokta $(2, 4)$'tür.
:::

::: answer chk:pmc-cycloid
1. $\left(2\left(\frac{\pi}{2} - 1\right), 2\right) = (\pi - 2, 2) \approx (1.14, 2)$.
2. $y = r(1 - \cos t) = 0$ olması için $\cos t = 1$ gerekir, yani bir $k$ tam sayısı için $t = 2\pi k$. O zaman nokta $(2\pi kr, 0)$'dadır.
3. Reflektör en üst noktaya $t = \pi$ anında ulaşır. Bu sırada tekerlek $\pi r = 0.3\pi \approx 0.94$ metre ilerlemiştir.
4. $r(1 - \cos t) = r$ olması için $\cos t = 0$ gerekir, yani $t = \frac{\pi}{2} + k\pi$.
:::

::: answer chk:pmc-lissajous
1. $\sin\left(t + \frac{\pi}{2}\right) = \cos t$, bu yüzden eğri birim çemberdir.
2. $\frac{a}{b} = \frac{4}{6} = \frac{2}{3}$, bu yüzden $p = 2$ ve $T = \frac{2\pi \cdot 2}{4} = \pi$.
3. Burada $p = 2$ ve $q = 5$: sağ kenara 2 kez, üst kenara 5 kez değer.
4. $\frac{a}{b} = \frac{4}{3}$, bu yüzden $b = 200 \cdot \frac{3}{4} = 150$ hertz.
:::

::: answer chk:pmc-speed
1. $\left(\frac{6 - 2}{2}, \frac{9 - 1}{2}\right) = (2, 4)$.
2. Ortalama hız vektörü $\left(2, \frac{(t + h)^2 - t^2}{h}\right) = (2, 2t + h)$'dir ve $(2, 2t)$'ye yaklaşır. $t = 1$ için hız $\sqrt{4 + 4} = 2\sqrt{2} \approx 2.83$ olur.
3. $R = \frac{900\sin 60^\circ}{9.8} \approx 79.5$ metre.
4. Merkezle aynı yükseklikte olmak $t = \frac{\pi}{2}$ ya da $\frac{3\pi}{2}$ demektir. Hız $2r\left|\sin\frac{t}{2}\right| = \sqrt{2}\,r$ olur. Bu, merkezin hızı olan $r$'nin $\sqrt{2}$ katıdır: saniyede $5\sqrt{2} \approx 7.07$ metre.
:::

## Alıştırmalar

::: solution exr:pmc-table
Noktalar soldan sağa doğru $(-1, 3)$, $(0, 0)$, $(1, -1)$, $(2, 0)$ ve $(3, 3)$'tür. $t = x - 1$ olduğu için eğri, tepe noktası $(1, -1)$ olan $y = (x - 1)^2 - 1$ parabolüdür.
:::

::: solution exr:pmc-eliminate
(a) $t = y - 4$, bu yüzden $x = 3(y - 4) - 2$ ya da $x - 3y + 14 = 0$: doğrunun tamamı. (b) $t = \frac{1}{x}$, bu yüzden $y = \frac{1}{x^2}$, yalnızca $x > 0$ için. (c) $x^2 + y^2 = 16$: yarıçapı 4 olan çemberin tamamı.
:::

::: solution exr:pmc-write
(a) $0 \le t \le 1$ için $x = -1 + 4t$, $y = 2 - 2t$. (b) $0 \le t < 2\pi$ için $x = 2 + 5\cos t$, $y = -3 + 5\sin t$. (c) $0 \le t < 2\pi$ için $x = 4\cos t$, $y = -3\sin t$.
:::

::: solution exr:pmc-cycloid-points
$t = \frac{\pi}{3}$ için: $\left(0.5\left(\frac{\pi}{3} - \frac{\sqrt{3}}{2}\right), 0.5 \cdot \frac{1}{2}\right) \approx (0.09, 0.25)$. $t = \pi$ için: $\left(\frac{\pi}{2}, 1\right) \approx (1.57, 1.00)$. $t = \frac{3\pi}{2}$ için: $\left(0.5\left(\frac{3\pi}{2} + 1\right), 0.5\right) \approx (2.86, 0.50)$.
:::

::: solution exr:pmc-lissajous-count
$\frac{a}{b} = \frac{2}{3}$, bu yüzden $p = 2$, $q = 3$ ve $T = \frac{2\pi \cdot 2}{2} = 2\pi$. Bir periyotta eğri sol ve sağ kenara 2'şer kez, üst ve alt kenara 3'er kez değer.
:::

::: solution exr:pmc-range
$\frac{225\sin 2\alpha}{9.8} = 20$ olmalıdır, bu yüzden $\sin 2\alpha = \frac{196}{225} \approx 0.871$. O zaman $2\alpha \approx 60.6^\circ$ ya da $2\alpha \approx 180^\circ - 60.6^\circ = 119.4^\circ$, yani $\alpha \approx 30.3^\circ$ ya da $\alpha \approx 59.7^\circ$.
:::

::: solution exr:pmc-same-path
Üçünün de izi birim çemberdir. (a) $(1, 0)$'dan başlar ve 1 hızıyla saat yönünün tersine gider. (b) $(0, 1)$'den başlar ve 1 hızıyla saat yönünde gider, çünkü başta $x = \sin t$ artar ve $y = \cos t$ azalır. (c) $(1, 0)$'dan başlar ve $t^2$ açısıyla saat yönünün tersine gider. $t$ anından $t + h$ anına kadar açı $2th + h^2$ kadar artar, bu yüzden hız $2t$'ye yaklaşır: nokta durgun başlar ve gitgide hızlanır.
:::

::: solution exr:pmc-ranges
(a) $y = (2^t)^2 = x^2$, ama $x = 2^t > 0$: parabolün sağ yarısı, orijin hariç. (b) $-1 \le x \le 1$ için $y = 1 - 2\sin^2 t = 1 - 2x^2$: bir parabol yayı, ileri geri çizilir. (c) $-1 \le x \le 1$ için $y = x^2$, ileri geri çizilir.
:::

::: solution exr:pmc-line-circle
$(1 + t)^2 + 4t^2 = 1$ denkleminden $5t^2 + 2t = 0$ bulunur, bu yüzden $t = 0$ ya da $t = -\frac{2}{5}$. Noktalar $(1, 0)$ ve $\left(\frac{3}{5}, -\frac{4}{5}\right)$ noktalarıdır.
:::

::: solution exr:pmc-cusp
Ortalama hız vektörü $\left(3t^2 + 3th + h^2,\ 2t + h\right)$'dir ve $(3t^2, 2t)$'ye yaklaşır. $t = 0$ için hız vektörü $(0, 0)$'dır: nokta bir an durur. $t$ yok edilince $y^3 = x^2$, yani $y = |x|^{2/3}$ bulunur. Orijinin yakınında iki yarı da dik bir biçimde sivri bir noktaya, bir sivri uca iner. Bu, sikloidin sivri uçlarına benzer.
:::

::: solution exr:pmc-ellipse-speed
@prop:pmc-circle ispatına göre hız vektörü $(-3\sin t, 2\cos t)$'dir. Hız $\sqrt{9\sin^2 t + 4\cos^2 t} = \sqrt{4 + 5\sin^2 t}$ olur. En büyük değeri olan 3'e $t = \frac{\pi}{2}$ ve $\frac{3\pi}{2}$ anlarında, yedek eksenin uçları $(0, \pm 2)$'de ulaşır. En küçük değeri olan 2'ye tepe noktaları $(\pm 3, 0)$'da ulaşır.
:::

::: hint exr:pmc-backward
@thm:pmc-wheel ispatını izleyin, ama dönen kısımda $r$ yerine $d$ alın. Hız vektörünün birinci koordinatı negatif olduğunda nokta geriye doğru hareket eder.
:::

::: solution exr:pmc-backward
@thm:pmc-wheel teoremindeki gibi hız vektörü $(r - d\cos t, d\sin t)$'dir. Nokta, $r - d\cos t < 0$ olduğunda, yani $\cos t > \frac{r}{d} = 0.9$ olduğunda geriye doğru hareket eder. Bir dönüşte, $-\pi < t \le \pi$ için, bu $|t| < \arccos 0.9 \approx 0.451$ iken olur. Kesir $\frac{2 \cdot 0.451}{2\pi} \approx 0.14$'tür: her dönüşün yaklaşık yedide biri.
:::

::: hint exr:pmc-arch-symmetric
$\sin(2\pi - t) = -\sin t$ ve $\cos(2\pi - t) = \cos t$ özelliklerini kullanın. $(x, y)$ noktasının $x = \pi r$ doğrusuna göre yansıması $(2\pi r - x, y)$'dir.
:::

::: solution exr:pmc-arch-symmetric
$2\pi - t$ anında nokta $\big(r(2\pi - t + \sin t), r(1 - \cos t)\big) = \big(2\pi r - r(t - \sin t), r(1 - \cos t)\big)$'dir. Bu, $(2\pi r - x(t), y(t))$ noktasıdır, yani $P(t)$'nin $x = \pi r$ doğrusuna göre yansımasıdır.
:::

::: hint exr:pmc-eight
$\sin 2t = 2\sin t\cos t$. $y = \sin 2t$ için hız vektörünü bulmak üzere @prop:pmc-circle önermesini $\omega = 2$ ile kullanın.
:::

::: solution exr:pmc-eight
$y^2 = 4\sin^2 t\cos^2 t = 4x^2(1 - x^2)$. Nokta, $\sin t = 0$ olduğunda orijindedir; bir periyotta bu $t = 0$ ve $t = \pi$ anlarında olur. Hız vektörü $(\cos t, 2\cos 2t)$'dir: $t = 0$ için $(1, 2)$, $t = \pi$ için $(-1, 2)$'dir. Aralarındaki $\theta$ açısı için $\cos\theta = \frac{-1 + 4}{5} = \frac{3}{5}$, yani $\theta \approx 53.1^\circ$.
:::

::: hint exr:pmc-never-closes
Orijinde $\sin t = 0$ ve $\sin\sqrt{2}\,t = 0$ olur. Bu, $t$ ve $\sqrt{2}\,t$ için ne söyler?
:::

::: solution exr:pmc-never-closes
$x = \sin t = 0$ ise bir $m$ tam sayısı için $t = m\pi$ olur. $y = \sin\sqrt{2}\,t = 0$ ise bir $n$ tam sayısı için $\sqrt{2}\,t = n\pi$ olur. $t \ne 0$ ise $m \ne 0$ olur ve bölmek $\sqrt{2} = \frac{n}{m}$ verir. $\sqrt{2}$ irrasyonel olduğu için bu imkânsızdır. Demek ki $t = 0$. Eğri orijinden ayrılır ve ona bir daha dönmez, bu yüzden kendini tekrar etmez.
:::

::: hint exr:pmc-ladder
Üstten $k$ uzaklıktaki nokta, @prop:pmc-standard önermesindeki gibi, üst nokta artı $k$ çarpı üstten ayağa giden birim vektördür.
:::

::: solution exr:pmc-ladder
Üstten ayağa giden vektör $(\cos t, -\sin t)$'dir ve uzunluğu 1'dir. Bu yüzden üstten $k$ uzaklıktaki nokta $(0, \sin t) + k(\cos t, -\sin t) = \big(k\cos t, (1 - k)\sin t\big)$'dir. @prop:pmc-standard gereğince nokta, yarı eksenleri $k$ ve $1 - k$ olan $\frac{x^2}{k^2} + \frac{y^2}{(1 - k)^2} = 1$ elipsi üzerinde hareket eder. Orta nokta için $k = \frac{1}{2}$ olur ve bu, orijin merkezli, yarıçapı $\frac{1}{2}$ olan çemberdir.
:::

::: hint exr:pmc-tangent-top
$(a, b)$ ve $(c, d)$ vektörleri $ad - bc = 0$ olduğunda paraleldir. Hız vektörünü, $P(t)$'den üst noktaya giden vektörle karşılaştırın.
:::

::: solution exr:pmc-tangent-top
$P(t)$'den üst nokta $(rt, 2r)$'ye giden vektör $\big(r\sin t, r(1 + \cos t)\big)$'dir ve hız vektörü $\big(r(1 - \cos t), r\sin t\big)$'dir. O zaman
$$ r\sin t \cdot r\sin t - r(1 + \cos t) \cdot r(1 - \cos t) = r^2\left(\sin^2 t - 1 + \cos^2 t\right) = 0, $$
yani iki vektör paraleldir ve hız vektörü doğrultusundaki doğru üst noktadan geçer. Bu, @thm:pmc-wheel teoreminden de çıkar: üst nokta ile $T$ bir çapın uçlarıdır, bu yüzden bu köşelerle kurulan üçgenin $P$'deki açısı, Tales teoremine göre dik açıdır.
:::

::: hint exr:pmc-cardioid
Yuvarlanan tekerleğin merkezi $C = (2\cos t, 2\sin t)$'dir. İki tekerlekte birbirine değmiş yayların uzunlukları eşittir. $CP$ yarıçapı başlangıçta $(-1, 0)$ doğrultusundadır.
:::

::: solution exr:pmc-cardioid
Temas noktası artık $Q = (\cos t, \sin t)$'dir. Yuvarlanan tekerlekte $Q$'dan $P$'ye giden yayın uzunluğu $t$'dir. Tekerlek kaymadığı için bu, sabit tekerlekte $(1, 0)$'dan $Q$'ya giden yayın uzunluğuna eşittir. $CQ$ yarıçapının doğrultusu $(-\cos t, -\sin t)$'dir, yani açısı $t + \pi$'dir. $CP$ yarıçapı ise $t$ yayı kadar ileridedir, yani açısı $2t + \pi$'dir. Başlangıçta $CP$ yarıçapının açısı $\pi$ idi, bu yüzden yuvarlanan tekerlek $2t$ kadar dönmüştür. Buradan $P = C + (\cos(2t + \pi), \sin(2t + \pi)) = (2\cos t - \cos 2t, 2\sin t - \sin 2t)$ bulunur.

$\cos 2t = 2\cos^2 t - 1$ ve $\sin 2t = 2\sin t\cos t$ ile,
$$ x - 1 = 2\cos t - 2\cos^2 t = 2(1 - \cos t)\cos t, \qquad y = 2\sin t - 2\sin t\cos t = 2(1 - \cos t)\sin t. $$
Yani $P - (1, 0) = 2(1 - \cos t)(\cos t, \sin t)$. $2(1 - \cos t) \ge 0$ olduğu için $(1, 0)$'dan $P$'ye uzaklık $2(1 - \cos t)$'dir ve $t \ne 2\pi k$ için $(1, 0)$'dan $P$'ye giden ışının doğrultusu $(\cos t, \sin t)$'dir, yani $x$ ekseniyle $t$ açısı yapar. Eğri bir kardiyoiddir ve Bölüm 7 ona yeniden değinir.
:::
