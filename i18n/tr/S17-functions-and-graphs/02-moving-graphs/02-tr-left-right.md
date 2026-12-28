---
title: "Sola ve sağa"
source: content/S17-functions-and-graphs/02-moving-graphs/02-tr-left-right.md
source_hash: "c8dbab0c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir lamba öğlen saat 12.00'de yanmaya başlıyor ve sıcaklığı bir $T(t)$ fonksiyonunu izliyor. Burada $t$, öğleden bu yana geçen saat sayısıdır. Ertesi gün lamba bunun yerine saat 15.00'te yanmaya başlıyor. Saat 17.00'de lamba 2 saattir yanıyordur, bu yüzden sıcaklığı $T(2)$ olur. Öğleden $t$ saat sonra lamba $t - 3$ saattir yanmıştır ve sıcaklığı $T(t - 3)$ olur. İlk günün her olayı 3 saat sonra gerçekleşir. Zaman ekseninde grafik 3 birim sağa kayar, oysa formül 3 çıkarır. Bu kısım işaretin nedenini açıklıyor.

## Makineden önce girdiyi değiştirmek

$h$ bir sayı olsun ve $g(x) = f(x - h)$ olsun. $g$ makinesi önce girdiden $h$ çıkarır, sonra $f$'yi çalıştırır. Yani $g$, ancak ve ancak $f$ makinesi $x - h$ sayısını kabul ederse $x$'i kabul eder. $g$'nin tanım kümesi, $a$ sayısı $f$'nin tanım kümesinde olmak üzere $a + h$ sayılarının kümesidir.

::: theorem thm:tr-horizontal (Yatay öteleme)
$f$ bir fonksiyon, $h$ bir sayı ve $x - h$, $f$'nin tanım kümesinde olan her $x$ için $g(x) = f(x - h)$ olsun. O zaman $(a, b)$ noktası, ancak ve ancak $(a + h, b)$ noktası $g$'nin grafiği üzerindeyse $f$'nin grafiği üzerindedir. Yani $g$'nin grafiği, $f$'nin grafiğinin $h > 0$ ise sağa $h$ kadar, $h < 0$ ise sola $-h$ kadar ötelenmiş hâlidir.
:::

::: proof
$(a, b)$, $f$'nin grafiği üzerinde olsun. O zaman $a$, $f$'nin tanım kümesindedir ve $b = f(a)$ olur. $x = a + h$ sayısı için $x - h = a$, $f$'nin tanım kümesindedir. Bu yüzden $x$, $g$'nin tanım kümesindedir ve $g(a + h) = f(a + h - h) = f(a) = b$ olur. Yani $(a + h, b)$, $g$'nin grafiği üzerindedir.

Şimdi $(c, b)$, $g$'nin grafiği üzerinde olsun. $a = c - h$ alalım. O zaman $a$, $f$'nin tanım kümesindedir ve $b = g(c) = f(c - h) = f(a)$ olur. Yani $(a, b)$, $f$'nin grafiği üzerindedir ve $(c, b) = (a + h, b)$ olur. $g$'nin grafiğinin her noktası bu yolla ortaya çıkar.
:::

Bu hareket bir **yatay öteleme**dir. Her nokta yatay bir doğru boyunca aynı $|h|$ uzaklığı kadar kayar, bu yüzden şekil değişmez. $g$'nin değerleri, $f$'nin değerleridir, yalnızca başka girdilerde alınır. Bu yüzden görüntü kümesi aynı kalır ve tanım kümesi $h$ kadar kayar.

## İşaret neden yanlış görünüyor

İspat nedeni veriyor. $g$'nin grafiği, $f$'nin $a$ noktasında ulaştığı yüksekliğe $a + h$ noktasında ulaşmalıdır. $f$'nin girdisini $a$ yapmak için $g$'nin girdisi $h$ kadar büyük olmalıdır. Yani $g$, $h$ kadar gecikmiştir ve geciken grafik sağda durur. Tek bir noktaya bakmak iyi bir kontroldür. Şunu sorun: “$g$, $f$'nin 0'da yaptığını nerede yapıyor?” Cevap, $x - h = 0$ olan yerdedir, yani $x = h$ noktasında.

::: example ex:tr-shape-right
@fig:tr-right, @fig:tr-shape içindeki $f$ fonksiyonu için $y = f(x - 2)$ grafiğini gösteriyor. $f$'nin en yüksek noktası olan $(-1, 3)$ noktası, $(1, 3)$ noktasına kayar, çünkü $1 - 2 = -1$. En alçak nokta olan $(1, 0)$ noktası, $(3, 0)$ noktasına kayar. $[-3, 3]$ tanım kümesi $[-1, 5]$ olur: $x$ girdisine, $-3 \le x - 2 \le 3$ olduğunda, yani $-1 \le x \le 5$ olduğunda izin verilir. Görüntü kümesi $[0, 3]$ olarak kalır.
:::

::: figure fig:tr-right {fig=s17-tr-right width=0.8}
$f$'nin grafiği (düz çizgi) ve $y = f(x - 2)$ grafiği (kesikli çizgi). Her nokta 2 birim sağa kayar. $[-3, 3]$ tanım kümesi $[-1, 5]$ olur ve $[0, 3]$ görüntü kümesi değişmez.
:::

::: example ex:tr-sqrt-left
$g(x) = \sqrt{x + 2}$ fonksiyonu, $f(x) = \sqrt x$ ve $h = -2$ için $f(x - h)$'dir, çünkü $x + 2 = x - (-2)$. Yani grafiği, $\sqrt x$ grafiğinin 2 birim sola ötelenmiş hâlidir. Uç nokta $(0, 0)$, $(-2, 0)$ noktasına kayar. $[0, \infty)$ tanım kümesi $[-2, \infty)$ olur ve bu, $x + 2 \ge 0$ koşuluyla uyuşur.
:::

::: example ex:tr-reciprocal-right
$y = \frac{1}{x - 2}$ grafiği, $y = \frac1x$ grafiğinin 2 birim sağa ötelenmiş hâlidir. $\frac1x$ fonksiyonu yalnızca 0'ı reddeder, bu yüzden $\frac{1}{x - 2}$ yalnızca $x = 2$'yi reddeder. $\frac1x$ grafiği $x = 0$ doğrusu olan $y$ eksenine yaklaşır. Ötelenmiş grafik $x = 2$ doğrusuna yaklaşır. Bölüm 11 böyle bir doğruya asimptot der.
:::

## İki öteleme birlikte

S15'teki $y = a(x - h)^2 + k$ tepe noktası biçimi iki ötelemeyi de kullanır. S15, bu grafiğin $y = ax^2$ grafiğinin sağa $h$, yukarı $k$ kadar ötelenmiş hâli olduğunu ispatlamıştı (@prop:par-vertex-form). Bu bölümün iki teoremi şimdi bunu her fonksiyon için ispatlıyor.

::: proposition prop:tr-shifts-commute (İki öteleme)
$g(x) = f(x - h) + k$ olsun. $(a, b)$ noktası, ancak ve ancak $(a + h, b + k)$ noktası $g$'nin grafiği üzerindeyse $f$'nin grafiği üzerindedir. Önce yukarı, sonra sağa ötelesek de önce sağa, sonra yukarı ötelesek de sonuç aynıdır.
:::

::: proof
$u(x) = f(x - h)$ alalım. O zaman $g(x) = u(x) + k$ olur. @thm:tr-horizontal gereğince, $(a, b)$ noktası, ancak ve ancak $(a + h, b)$ noktası $u$'nun grafiği üzerindeyse $f$'nin grafiği üzerindedir. @thm:tr-vertical gereğince bu, ancak ve ancak $(a + h, b + k)$ noktası $g$'nin grafiği üzerindeyse doğrudur. Öbür sırada $w(x) = f(x) + k$ alalım. O zaman $g(x) = w(x - h)$ olur ve aynı iki teorem aynı noktaları verir.
:::

::: example ex:tr-delay
Bir bisikletli saniyede 6 m sabit hızla gidiyor. Öğleden $t$ saniye sonra köprüye göre konumu, metre cinsinden, $d(t) = 6t$ olur; köprünün gerisindeki konumlar negatiftir. Arkadaşı aynı hızla gidiyor ama 3 saniye sonra ve köprünün 10 m gerisinden başlıyor. Arkadaşın $t$ anındaki konumu, $t \ge 3$ için $6(t - 3) - 10 = 6t - 28$ olur. Grafiği, $d$ grafiğinin 3 birim sağa ve 10 birim aşağı ötelenmiş hâlidir. Grafikler paralel olduğu için $t \ge 3$ iken aradaki uzaklık hep $6t - (6t - 28) = 28$ metredir.
:::

::: pitfall pit:tr-inside-outside (İçeride ve dışarıda)
$f(x - 3)$ ve $f(x) - 3$ fonksiyonları genellikle farklıdır. Birincisi grafiği 3 birim sağa, ikincisi 3 birim aşağı öteler. $f(x) = x^2$ ve $x = 0$ için $f(0 - 3) = 9$ ve $f(0) - 3 = -3$ bulunur. Parantezin içindeki bir değişiklik $x$ koordinatına etki eder. Dışındaki bir değişiklik $y$ koordinatına etki eder.
:::

::: pitfall pit:tr-direction (Ötelemenin yönü)
$f(x + 4)$ grafiği, $f$'nin grafiğinin sağında değil, 4 birim solunda durur. $x + 4 = x - (-4)$ yazın, yani $h = -4$. Kontrol etmek için $f$'ye giden yeni girdinin 0 olduğu yeri bulun: $x + 4 = 0$ için $x = -4$.
:::

::: check chk:tr-left-right
1. $(5, 2)$ noktası $f$'nin grafiği üzerinde. $y = f(x + 3)$ grafiği üzerinde hangi nokta, $y = f(x - 1) + 4$ grafiği üzerinde hangi nokta bulunur?
2. $y = (x + 1)^2 - 5$ grafiğini, $y = x^2$ grafiğinin ötelenmiş hâli olarak anlatın. Tepe noktasını ve görüntü kümesini verin.
3. $f$'nin tanım kümesi $[0, 4]$. $g(x) = f(x - 2)$ ve $u(x) = f(x + 5)$ fonksiyonlarının tanım kümesini bulun.
4. $y = \sqrt{x}$ grafiği 3 birim sağa ve 1 birim aşağı ötelendi. Yeni grafiğin formülünü ve tanım kümesini yazın.
:::
