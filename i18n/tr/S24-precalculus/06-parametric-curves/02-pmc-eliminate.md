---
title: "Parametrik denklemlerden tek bir denkleme"
source: content/S24-precalculus/06-parametric-curves/02-pmc-eliminate.md
source_hash: "af71c499"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Parametrik denklemler, noktanın her zaman anında nerede olduğunu söyler. Çoğu zaman yolu da tanıdık türden bir eğri olarak, $x$ ve $y$ cinsinden tek bir denklemle vermek isteriz. Bunu bulmak için $t$'yi ortadan kaldırırız.

::: definition def:pmc-eliminate (Parametreyi yok etmek)
$x = f(t)$, $y = g(t)$ ile verilen bir parametrik eğride **parametreyi yok etmek**, eğrinin her noktasının sağladığı, $t$ içermeyen ve $x$ ile $y$ cinsinden yazılmış bir denklem bulmak demektir.
:::

İki yaygın yol vardır. Denklemlerden biri $t$ için çözülebiliyorsa onu öbürünün yerine koyun. $t$ bir sinüsün ve bir kosinüsün içinde görünüyorsa $\cos^2 t + \sin^2 t = 1$ gibi bir özdeşlik kullanın.

## Parametre için çözmek

::: example ex:pmc-line (Bir doğru)
$x = 1 + 2t$, $y = 3 - t$ için ikinci denklem $t = 3 - y$ verir. O zaman $x = 1 + 2(3 - y) = 7 - 2y$ olur, yani
$$ x + 2y = 7. $$
Bu, @sec:pmc-motion kısmındaki doğrudur. Doğrunun her noktasına ulaşılır, çünkü her gerçek $y$ değeri $t = 3 - y$ ile elde edilir.
:::

::: example ex:pmc-sideways (Yan yatmış bir parabol)
$x = t^2$, $y = 2t$ için ikinci denklem $t = \frac{y}{2}$ verir, dolayısıyla
$$ x = \frac{y^2}{4}, \qquad\text{ya da}\qquad y^2 = 4x. $$
Bu, sağa doğru açılan ve tepe noktası orijinde olan bir paraboldür. $x$'in bir fonksiyonunun grafiği değildir ama $y$'nin bir fonksiyonunun grafiğidir. Her noktasına ulaşılır, çünkü her gerçek $y$ değeri, $t = \frac{y}{2}$ için $2t$'ye eşittir.
:::

## Bir özdeşlik kullanmak

$x = 3\cos t$, $y = 2\sin t$ için $\cos t = \frac{x}{3}$ ve $\sin t = \frac{y}{2}$ olur. $\cos^2 t + \sin^2 t = 1$ özdeşliği $t$'yi yok eder ve @sec:pmc-motion kısmındaki gibi $\frac{x^2}{9} + \frac{y^2}{4} = 1$ elipsini verir. Aynı biçimde merkezi ötelemek, eksenleri yatay ve düşey olan her çemberi ve her elipsi verir.

::: proposition prop:pmc-standard (Standart parametrizasyonlar)
(a) $P = (p_1, p_2)$ noktasından $Q = (q_1, q_2)$ noktasına giden doğru parçası şu denklemlerin izlediği yoldur:
$$ x = (1 - t)p_1 + tq_1, \qquad y = (1 - t)p_2 + tq_2, \qquad 0 \le t \le 1. $$
(b) Merkezi $(h, k)$ ve yarıçapı $r$ olan çember, $x = h + r\cos t$, $y = k + r\sin t$, $0 \le t < 2\pi$ denklemlerinin izlediği yoldur.

(c) $\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1$ elipsi, $x = h + a\cos t$, $y = k + b\sin t$, $0 \le t < 2\pi$ denklemlerinin izlediği yoldur.
:::

::: proof
(a) Vektörlerle nokta $(1 - t)\mathbf{p} + t\mathbf{q} = \mathbf{p} + t(\mathbf{q} - \mathbf{p})$ olur. Bu, $P$'den geçen ve doğrultu vektörü $\mathbf{q} - \mathbf{p}$ olan doğrudur. $0 \le t \le 1$ ise $P$'den ($t = 0$ iken) $Q$'ya ($t = 1$ iken) kadar olan parçayı verir.

(c) Nokta $\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = \cos^2 t + \sin^2 t = 1$ eşitliğini sağlar. Tersine, $(x, y)$ elips üzerindeyse $\left(\frac{x - h}{a}, \frac{y - k}{b}\right)$ noktası birim çember üzerindedir. Bu yüzden $0 \le t < 2\pi$ olan tek bir $t$ için $(\cos t, \sin t)$ olur. (b) maddesi, (c) maddesinde $a = b = r$ alınmış hâlidir.
:::

$t = \frac{1}{2}$ için (a) maddesi orta noktayı, yani $\left(\frac{p_1 + q_1}{2}, \frac{p_2 + q_2}{2}\right)$ noktasını verir. $t = \frac{1}{3}$ için ise $P$'den $Q$'ya giden yolun üçte birindeki noktayı verir.

Hiperbol için başka bir özdeşlik gerekir. $\cos^2 t + \sin^2 t = 1$ eşitliğini $\cos^2 t$'ye bölün: $1 + \tan^2 t = \frac{1}{\cos^2 t}$ elde edersiniz. Böylece
$$ x = \frac{1}{\cos t}, \qquad y = \tan t, \qquad -\frac{\pi}{2} < t < \frac{\pi}{2} $$
noktası $x^2 - y^2 = 1$ eşitliğini sağlar. Bu aralıkta $\cos t > 0$ olduğundan $x \ge 1$ olur ve nokta, @sec:con-hyperbola kısmındaki hiperbolün sağ kolu boyunca alttan üste doğru ilerler. @exr:con-hyperbola-param alıştırmasında aynı kol boyunca ilerlemenin başka bir yolu verilmişti.

## Parametreyi yok etmek neyi kaybettirebilir

::: pitfall pit:pmc-lost ($x$ ve $y$'nin aralığını kontrol edin)
$t$'yi yok etmek, eğrinin sağladığı bir denklem verir ama eğri, bu denklemin yolunun yalnızca bir parçasını kaplıyor olabilir. $x = \sin^2 t$, $y = \cos^2 t$ alın. Toplarsak $x + y = 1$ elde ederiz, yani bir doğru. Ama $x = \sin^2 t$ her zaman 0 ile 1 arasındadır, bu yüzden nokta $(0, 1)$ ile $(1, 0)$ arasındaki doğru parçasından hiç çıkmaz. @fig:pmc-lost içinde görüldüğü gibi bu parça üzerinde ileri geri gider. Aynı biçimde $x = t^2$, $y = t^4$ için $y = x^2$ bulunur ama $x = t^2 \ge 0$ olduğundan parabolün yalnızca sağ yarısı çizilir. Parametreyi yok ettikten sonra her zaman $x$ ve $y$'nin alabileceği değerleri bulun.
:::

::: figure fig:pmc-lost {fig=s24-pmc-lost width=0.85}
$t$ yok edilerek bulunan eğrinin (kesikli) yalnızca bir parçasını çizen iki eğri. (a) $x = \sin^2 t$, $y = \cos^2 t$, $x + y = 1$ doğrusunun eksenler arasındaki parçası üzerinde kalır. (b) $x = t^2$, $y = t^4$, $y = x^2$ parabolünün yalnızca sağ yarısını çizer.
:::

İşte @sec:pmc-lissajous kısmında yeniden karşılaşacağımız bir örnek daha.

::: example ex:pmc-double (İki kat açıdan bir parabol)
$x = \cos t$, $y = \cos 2t$ denklemlerinden $t$'yi yok edin. $\cos 2t = 2\cos^2 t - 1$ iki kat açı formülü şunu verir:
$$ y = 2x^2 - 1. $$
$x = \cos t$ değeri $-1$ ile 1 arasında olduğundan eğri, bu parabolün yalnızca $-1 \le x \le 1$ olan yayını çizer. $t$, 0'dan $\pi$'ye giderken nokta $(1, 1)$'den tepe noktası $(0, -1)$'e iner ve $(-1, 1)$'e çıkar. Sonra aynı yoldan geri döner.
:::

::: check chk:pmc-eliminate
1. $x = 2t + 1$, $y = 4t - 3$ denklemlerinden $t$'yi yok edin.
2. $x = \sqrt{t}$, $y = t + 1$ denklemlerinden $t$'yi yok edin ve eğrinin hangi parçasının çizildiğini söyleyin.
3. $x = 2 + 3\cos t$, $y = -1 + 3\sin t$ hangi eğridir?
4. $(1, 2)$ noktasından $(4, 8)$ noktasına giden doğru parçası için parametrik denklemler yazın. Yolun üçte birindeki nokta hangisidir?
:::
