---
title: "Hareket eden noktalar"
source: content/S24-precalculus/06-parametric-curves/01-pmc-motion.md
source_hash: "6a5dcd2b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Haritadaki bir gemi, havadaki bir top ve bir tekerlekteki reflektör hareket eden noktalardır. Noktanın her anda iki koordinatı vardır ve her koordinat zamanla değişen bir sayıdır. Böylece hareket, biri $x$ için biri $y$ için olmak üzere zamanın iki fonksiyonuyla anlatılır. Bölümün tamamının fikri budur.

## Tanım

::: definition def:pmc-curve (Parametrik eğri)
$I$ bir aralık olsun ve $f$ ile $g$, $I$ üzerinde tanımlı fonksiyonlar olsun. Şu denklemlerle verilen **parametrik eğri**,
$$ x = f(t), \qquad y = g(t), \qquad t \in I, $$
$I$ içindeki her $t$ sayısına $P(t) = \big(f(t), g(t)\big)$ noktasını karşılık getirir. $t$ değişkeni parametredir ve iki denklem eğrinin parametrik denklemleridir. Bütün $P(t)$ noktalarının kümesi eğrinin izidir.
:::

$t$'yi çoğu zaman zaman olarak, $P(t)$'yi de hareket eden bir noktanın $t$ anındaki konumu olarak düşünürüz. O zaman iz, reflektörün fotoğrafındaki gibi, noktanın arkasında bıraktığı çizgidir. $t$ arttıkça nokta iz boyunca belirli bir yönde ilerler ve bu yönü oklarla göstereriz.

İlk örnekle S23'te karşılaştınız. $A$ noktasından geçen ve doğrultu vektörü $\mathbf{d}$ olan doğru, @def:line-vector-equation gereğince $\mathbf{r} = \mathbf{a} + t\mathbf{d}$ noktalarının kümesidir. $A = (1, 3)$ ve $\mathbf{d} = (2, -1)$ için parametrik denklemler şunlardır:
$$ x = 1 + 2t, \qquad y = 3 - t. $$
$t = 0$ anında nokta $A$'dadır ve her zaman birimi onu $(2, -1)$ vektörü kadar kaydırır.

İkinci örnek birim çemberdir. @prop:uci-point gereğince birim çember üzerinde $t$ açısındaki nokta $(\cos t, \sin t)$ noktasıdır. Bu yüzden
$$ x = \cos t, \qquad y = \sin t, \qquad 0 \le t < 2\pi $$
birim çemberin çevresinde, $(1, 0)$ noktasından başlayarak saat yönünün tersine bir kez döner. Burada $t$ hem bir zamandır hem de radyan cinsinden ölçülen bir açıdır. Orijin merkezli $r$ yarıçaplı çember $x = r\cos t$, $y = r\sin t$ ile verilir.

Çemberi uzatırsak elips elde ederiz. $x = 3\cos t$, $y = 2\sin t$ noktası şu eşitliği sağlar:
$$ \frac{x^2}{9} + \frac{y^2}{4} = \cos^2 t + \sin^2 t = 1, $$
yani @sec:con-ellipse kısmındaki yarı eksenleri 3 ve 2 olan elips üzerindedir. @fig:pmc-circle-ellipse iki eğriyi karşılaştırıyor. Elipsin her noktası, yarıçapı 3 olan çemberin bir noktasının tam üstünde ya da altındadır ve onun yüksekliğinin üçte ikisi kadar yüksekliktedir.

::: figure fig:pmc-circle-ellipse {fig=s24-pmc-circle-ellipse width=0.9}
(a) $t = 0, \frac{\pi}{6}, \frac{2\pi}{6}, \dots$ noktalarıyla birim çember $x = \cos t$, $y = \sin t$; ok yönü gösterir. (b) $x = 3\cos t$, $y = 2\sin t$ elipsi. Elipsin her noktası, kesikli çizgiyle çizilmiş yarıçapı 3 olan çemberin $(3\cos t, 3\sin t)$ noktasına kesikli bir düşey doğru parçasıyla bağlıdır.
:::

Her grafik aynı zamanda bir parametrik eğridir. $y = h(x)$ grafiği, $x = t$, $y = h(t)$ eğrisidir: nokta sabit hızla sağa doğru ilerler ve yüksekliğini $h$ verir. Böylece parametrik eğriler önceki bölümlerdeki bütün grafikleri ve çok daha fazlasını kapsar.

## Tablodan çizim

Bilgisayar olmadan parametrik bir eğri çizmek için $t$, $x$ ve $y$ değerlerinden bir tablo yapın, noktaları işaretleyin ve onları $t$ sırasıyla birleştirin.

::: example ex:pmc-table (Kendini kesen bir eğri)
$-2 \le t \le 2$ için $x = t^2$, $y = t^3 - 3t$ eğrisini çizin. Tablo şöyledir:
$$ \begin{array}{c|ccccc} t & -2 & -1 & 0 & 1 & 2 \\ \hline x & 4 & 1 & 0 & 1 & 4 \\ y & -2 & 2 & 0 & -2 & 2 \end{array} $$
Nokta $(4, -2)$'den başlar, yukarı ve sola doğru $(1, 2)$ üzerinden orijine gelir, sonra $(1, -2)$ üzerinden aşağı iner ve yeniden yukarı çıkarak $(4, 2)$'ye ulaşır. @fig:pmc-plot sonucu gösteriyor. $t$ yerine $-t$ yazmak $x$'i korur ve $y$'nin işaretini değiştirir, bu yüzden iz $x$ eksenine göre simetriktir.

İz, $x$ ekseninde kendini keser. Orada $y = t^3 - 3t = t(t^2 - 3) = 0$ olur, yani $t = 0$ ya da $t = \pm\sqrt{3}$. Hem $t = -\sqrt{3}$ hem de $t = \sqrt{3}$ için nokta $(3, 0)$'dır: hareket eden nokta oradan iki farklı anda, iki kez geçer.
:::

::: figure fig:pmc-plot {fig=s24-pmc-plot width=0.5}
Tablodaki noktalarla $x = t^2$, $y = t^3 - 3t$ eğrisi. Oklar $t$ arttıkça yönü gösterir. $(3, 0)$ noktasından iki kez, $t = -\sqrt{3}$ ve $t = \sqrt{3}$ anlarında geçilir.
:::

@ex:pmc-table örneğindeki eğri, $x$'in bir fonksiyonunun grafiği değildir: $x = 1$ üzerinde iki noktası vardır, $(1, 2)$ ve $(1, -2)$. Parametrik denklemler bu tür eğrileri zorlanmadan çizer, çünkü $y$'yi $x$'in fonksiyonu olarak hiç istemezler.

Eğrinin verilen bir noktadan ne zaman geçtiğini bulmak için iki denklemi birlikte çözün. $(1, 2)$ noktası için $t^2 = 1$ denklemi $t = 1$ ya da $t = -1$ verir. Yalnızca $t = -1$ için $y = 2$ de sağlanır, yani nokta oradan bir kez, $t = -1$ anında geçer.

## Bir iz, birçok eğri

Farklı parametrik eğrilerin izi aynı olabilir. Şu iki eğrinin ikisinin de izi birim çemberdir:
$$ x = \cos t,\ y = \sin t \qquad\text{ve}\qquad x = \cos 2t,\ y = \sin 2t \qquad (0 \le t < 2\pi) $$
Birincisi çemberin çevresinde bir kez döner, ikincisi iki katı hızla gittiği için iki kez döner. $x = \cos t$, $y = -\sin t$ eğrisi ters yönde, saat yönünde bir kez döner. $0 \le t \le \pi$ için $x = \cos t$, $y = \sin t$ ise yalnızca üst yarıyı kapsar.

::: pitfall pit:pmc-path (Eğri, izinden fazlasıdır)
İz noktaların kümesidir ve zamanı unutur. İzi aynı olan iki eğri farklı noktalardan başlayabilir, farklı yönlere gidebilir, farklı hızlarla hareket edebilir ya da birkaç kez dönebilir. Bir soru noktanın belirli bir anda nerede olduğunu ya da ne kadar hızlı gittiğini soruyorsa, iz tek başına bunu cevaplayamaz. Parametrik denklemleri saklayın.
:::

::: check chk:pmc-motion
1. $t = -2, -1, 0, 1, 2$ için $x = t - 1$, $y = t^2$ eğrisini çizin. Bu hangi eğridir?
2. @ex:pmc-table örneğindeki nokta $t = 3$ anında nerededir?
3. @ex:pmc-table örneğindeki nokta $(4, -2)$ noktasından hangi $t$ için geçer?
4. Orijin merkezli, yarıçapı 2 olan çemberin, $(2, 0)$ noktasından başlayarak saat yönünde bir kez dönen parametrik denklemlerini yazın.
:::
