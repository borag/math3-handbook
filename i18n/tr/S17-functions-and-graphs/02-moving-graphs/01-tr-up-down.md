---
title: "Yukarı ve aşağı"
source: content/S17-functions-and-graphs/02-moving-graphs/01-tr-up-down.md
source_hash: "b2039277"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir top yerden yukarı doğru atılıyor. $t$ saniye sonra yüksekliği $h(t) = 20t - 5t^2$ metredir. Şimdi bir kız aynı topu aynı biçimde yerden 15 m yüksekteki bir balkondan atıyor. Her anda top, öncekinden 15 m daha yüksektedir. Yeni yükseklik $h(t) + 15$ olur. Yeni yüksekliğin grafiği, eski grafiğin 15 birim yukarı ötelenmiş hâlidir. Bu kısımda bunu her fonksiyon için ispatlayacağız.

## Hareket ettirilecek bir şekil

Formüldeki bir değişikliğin ne yaptığını görmek için grafiği belirgin bir şekle sahip bir fonksiyona ihtiyacımız var. Tanım kümesi $[-3, 3]$ olan ve grafiği şu dört noktadan geçen kırık çizgi olan $f$ fonksiyonunu kullanıyoruz:
$$ (-3, 1), \quad (-1, 3), \quad (1, 0), \quad (3, 2). $$
@fig:tr-shape bunu gösteriyor. Ardışık iki nokta arasında grafik bir doğru parçasıdır. Böylece $f(-3) = 1$, $f(-2) = 2$, $f(-1) = 3$, $f(0) = 1.5$, $f(1) = 0$ ve $f(3) = 2$ olur. Görüntü kümesi $[0, 3]$ aralığıdır. Grafiğin hiçbir simetrisi yoktur, bu yüzden her hareketini görebiliriz. Bu $f$ fonksiyonunu bölüm boyunca kullanıyoruz.

::: figure fig:tr-shape {fig=s17-tr-shape width=0.8}
Bu bölümün $f$ fonksiyonu. Grafiği $(-3, 1)$, $(-1, 3)$, $(1, 0)$ ve $(3, 2)$ noktalarından geçen kırık çizgidir. Tanım kümesi $[-3, 3]$, görüntü kümesi $[0, 3]$ aralığıdır. Kesikli kopya, iki birim daha yukarıdaki $y = f(x) + 2$ grafiğidir.
:::

## Çıktıya bir sayı eklemek

$k$ bir sayı olsun ve $f$'nin tanım kümesindeki her $x$ için $g(x) = f(x) + k$ olsun. $g$ makinesi önce $f$ makinesini çalıştırır, sonra çıktıya $k$ ekler.

::: theorem thm:tr-vertical (Düşey öteleme)
$f$ bir fonksiyon, $k$ bir sayı olsun ve $f$'nin tanım kümesinde $g(x) = f(x) + k$ olsun. O zaman $(a, b)$ noktası, ancak ve ancak $(a, b + k)$ noktası $g$'nin grafiği üzerindeyse $f$'nin grafiği üzerindedir. Dolayısıyla $g$'nin grafiği, $k > 0$ ise $f$'nin grafiğinin $k$ birim yukarı, $k < 0$ ise $-k$ birim aşağı ötelenmiş hâlidir.
:::

::: proof
$f$ ve $g$ fonksiyonlarının tanım kümesi aynıdır. $a$ bu kümede olsun. $(a, b)$ noktası, ancak ve ancak $b = f(a)$ ise $f$'nin grafiği üzerindedir. Bu da ancak ve ancak $b + k = f(a) + k = g(a)$ ise, yani $(a, b + k)$ noktası $g$'nin grafiği üzerindeyse doğrudur. $g$'nin grafiğinin bir noktasının birinci koordinatı $a$ tanım kümesindedir, bu yüzden $g$'nin grafiğinin her noktası bu yolla elde edilir.
:::

Bu harekete **düşey öteleme** denir. Her nokta düşey bir doğru boyunca hareket eder ve bütün noktalar aynı $|k|$ uzaklığı kadar kayar. Bu yüzden grafiğin şekli değişmez. Tanım kümesi aynı kalır ve her değer $k$ kadar artar. Böylece $g$'nin görüntü kümesi, $f$'nin görüntü kümesinin her elemanına $k$ eklenmiş hâlidir.

::: example ex:tr-shape-up
@fig:tr-shape içindeki kesikli grafik $y = f(x) + 2$ grafiğidir. $(-1, 3)$ noktası $(-1, 5)$ noktasına, $(1, 0)$ noktası $(1, 2)$ noktasına kayar. Tanım kümesi hâlâ $[-3, 3]$, görüntü kümesi $[2, 5]$ aralığıdır.
:::

::: example ex:tr-up-family
@fig:tr-up, $y = x^2$, $y = x^2 + 3$ ve $y = x^2 - 2$ grafiklerini gösteriyor. $(0, 0)$ tepe noktası $(0, 3)$ ve $(0, -2)$ noktalarına kayar. $[0, \infty)$ görüntü kümesi $[3, \infty)$ ve $[-2, \infty)$ olur. $y = x^2 - 2$ grafiği $x$ ekseniyle $x^2 = 2$ olduğu yerde, yani $x = \pm\sqrt2$ noktalarında kesişir. $y = x^2 + 3$ grafiği ise eksene hiç değmez.
:::

::: figure fig:tr-up {fig=s17-tr-up width=0.8}
$y = x^2$ parabolü (düz çizgi) ve kopyaları $y = x^2 + 3$ ile $y = x^2 - 2$ (kesikli). Her nokta düşey bir doğru boyunca aynı uzaklık kadar kayar, bu yüzden kopyaların şekli aynıdır.
:::

## Kökler kayar

Düşey öteleme tanım kümesini kaydırmaz ama kökleri kaydırır. $g(x) = f(x) + k$ fonksiyonunun kökleri $f(x) = -k$ denkleminin çözümleridir. Bu yüzden düşey öteleme, @ex:tr-up-family içinde olduğu gibi kök oluşturabilir ve kökleri ortadan kaldırabilir. Bir fonksiyonun köklerine fonksiyonun sıfırları da denir.

::: example ex:tr-roots-shift
$k$'nin hangi değerleri için $x^2 - 4x + k = 0$ denkleminin iki farklı gerçek kökü vardır? $x^2 - 4x + k = (x - 2)^2 - 4 + k$ yazın. $y = x^2 - 4x$ grafiğinin tepe noktası $(2, -4)$ noktasıdır. $k$ eklemek tepe noktasını $(2, k - 4)$ noktasına taşır. Parabol yukarı doğru açıldığı için, ancak ve ancak tepe noktası eksenin altındaysa $x$ ekseniyle iki kez kesişir: $k - 4 < 0$, yani $k < 4$. Diskriminant koşulu $16 - 4k > 0$ da aynı cevabı verir.
:::

::: example ex:tr-reciprocal-up
$y = \frac1x + 1$ grafiği, $y = \frac1x$ grafiğinin 1 birim yukarı ötelenmiş hâlidir. $\frac1x$ fonksiyonu hiçbir zaman 0 değerini almaz, bu yüzden $\frac1x + 1$ fonksiyonu da hiçbir zaman 1 değerini almaz. Bu türden eksik bir değer @ex:dom-range-fraction içinde de görülmüştü: orada $\frac{x + 1}{x - 2}$ fonksiyonu 1 değerini almıyordu. Kısım 5, bu fonksiyonun grafiğinin de $y = \frac1x$ grafiğinin ötelenmiş bir kopyası olduğunu gösterir.
:::

::: pitfall pit:tr-add-output (Girdiye değil, çıktıya ekleyin)
$f(x) + 3$ formülü, $f$ makinesi çalıştıktan sonra 3 ekler. $f(x + 3)$ formülü ise önce 3 ekler. Bunlar genellikle farklı fonksiyonlardır. $f(x) = x^2$ ve $x = 1$ için $f(1) + 3 = 4$ ama $f(1 + 3) = 16$ bulunur. $f(x + 3)$ ifadesinin grafiğe ne yaptığını Kısım 2 gösterir.
:::

::: check chk:tr-up-down
1. $f$'nin grafiği $(2, -1)$ noktasından geçiyor. $y = f(x) - 4$ grafiğinin hangi noktası bunun yukarısında ya da altındadır?
2. $y = \sqrt{x} + 2$ grafiğini ötelenmiş bir grafik olarak anlatın. Tanım kümesi ve görüntü kümesi nedir?
3. @fig:tr-shape içindeki $f$ fonksiyonunun görüntü kümesi $[0, 3]$ aralığıdır. $y = f(x) - 3$ fonksiyonunun görüntü kümesini ve köklerinin sayısını bulun.
4. $k$'nin hangi değerleri için $x^2 + 6x + k = 0$ denkleminin gerçek kökü yoktur? Bir düşey öteleme kullanın.
:::
