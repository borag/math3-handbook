---
title: "Mutlak değerin grafiği"
source: content/S17-functions-and-graphs/04-absolute-value-functions/02-abs-graphs.md
source_hash: "f6be5c8f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her girdi için tek bir çıktı veren kurala fonksiyon denir ve mutlak değer de böyle bir kuraldır. Bu kısımda önce mutlak değerin grafiğini çizeceğiz, sonra grafiği Bölüm 2'deki araçlarla hareket ettireceğiz, sonunda da başka grafikleri onunla katlayacağız.

## V biçimi

::: definition def:abs-function (Mutlak değer fonksiyonu)
Tanım kümesi $\mathbb{R}$ olan $x \mapsto |x|$ fonksiyonuna **mutlak değer fonksiyonu** denir.
:::

@prop:abs-cases uyarınca $y = |x|$ grafiği iki parçadan oluşur. $x \ge 0$ için $y = x$ doğrusu, $x < 0$ için $y = -x$ doğrusudur. @fig:abs-v iki yarım doğruyu gösteriyor. Bunlar orijinde kesişir ve sivri bir köşesi olan bir V oluşturur.

::: figure fig:abs-v {fig=s17-abs-v width=0.6}
$y = |x|$ grafiği (düz çizgi): $x \ge 0$ için $y = x$ doğrusunun yarısı ve $x < 0$ için $y = -x$ doğrusunun yarısı. Noktalı çizgiler, iki doğrunun öbür yarılarıdır.
:::

Formülden üç özellik okuyoruz ve bunları resimde görüyoruz.

1. Görüntü kümesi $[0, \infty)$ aralığıdır. Her çıktı pozitif ya da 0'dır ve her $c \ge 0$ sayısı $x = c$ girdisinin çıktısıdır.
2. Fonksiyon çifttir, çünkü $|-x| = |x|$ (@def:eo-even). Grafik $y$ eksenine göre simetriktir.
3. En alçak nokta $(0, 0)$ köşesidir. İki yarının eğimleri 1 ve $-1$'dir.

## V'nin hareket ettirilmiş kopyaları

Bölüm 2'de grafikleri @thm:tr-combined ile hareket ettirmiştik. $y = a f(x - h) + k$ grafiği, $y = f(x)$ grafiğinden düşey yönde $a$ oranında uzatma, $h$ birim sağa ve $k$ birim yukarı öteleme ile elde edilir. Bunu $f(x) = |x|$ için kullanırız.

::: proposition prop:abs-v-shape ($a|x - h| + k$ grafiği)
$a \ne 0$, $h$ ve $k$ gerçek sayılar olsun. $y = a|x - h| + k$ grafiği, eğimleri $a$ ve $-a$ olan ve $(h, k)$ köşesinde kesişen iki yarım doğrudan oluşur. Grafik $x = h$ doğrusuna göre simetriktir. $a > 0$ için V yukarı doğru açılır ve $k$ en küçük değerdir. $a < 0$ için V aşağı doğru açılır ve $k$ en büyük değerdir.
:::

::: proof
@prop:abs-cases uyarınca $x \ge h$ için $y = a(x - h) + k$ olur. Bu, $(h, k)$ noktasından geçen ve eğimi $a$ olan bir doğrudur. $x < h$ için $y = -a(x - h) + k$ olur. Bu da $(h, k)$ noktasından geçen ve eğimi $-a$ olan bir doğrudur. Demek ki grafik, $(h, k)$ noktasından başlayan iki yarım doğrudan oluşur.

$g(t) = a|t| + k$ fonksiyonu çifttir, bu yüzden $y = g(x - h)$ grafiği $x = h$ doğrusuna göre simetriktir (@thm:eo-line). $a > 0$ olsun. O zaman $a|x - h| \ge 0$ olur, dolayısıyla $y \ge k$ ve eşitlik $x = h$ noktasında sağlanır. $a < 0$ için $a|x - h| \le 0$ olur, dolayısıyla $y \le k$ ve eşitlik yine $x = h$ noktasında sağlanır.
:::

::: example ex:abs-two-vs (Hareket ettirilmiş iki kopya)
$y = |x - 3| + 1$ grafiğinin köşesi $(3, 1)$ noktasındadır, yukarı doğru açılır ve eğimleri 1 ile $-1$'dir. $y \ge 1$ olduğu için kökü yoktur.

$y = -2|x + 1| + 4$ grafiğinin köşesi $(-1, 4)$ noktasındadır, çünkü $x + 1 = x - (-1)$ olduğundan $h = -1$ çıkar. Grafik aşağı doğru açılır ve eğimleri $-2$ ile 2'dir. Kökleri $2|x + 1| = 4$ denkleminin, yani $|x + 1| = 2$ denkleminin çözümleridir. Buradan @ex:abs-distance-read uyarınca $x = 1$ ya da $x = -3$ bulunur. @fig:abs-family iki grafiği de gösteriyor.
:::

::: figure fig:abs-family {fig=s17-abs-family width=0.7}
$y = |x|$ grafiği (düz çizgi), köşesi $(3, 1)$ olan $y = |x - 3| + 1$ grafiği (kesik çizgi) ve köşesi $(-1, 4)$, kökleri $-3$ ile 1 olan $y = -2|x + 1| + 4$ grafiği (noktalı çizgi).
:::

Mutlak değerin içindeki bir çarpan @prop:abs-product ile dışarı çıkar. Örneğin $|2x - 6| = 2|x - 3|$ olur, bu yüzden $y = |2x - 6|$ grafiği köşesi $(3, 0)$ ve eğimleri $\pm 2$ olan bir V'dir. Köşe, mutlak değerin içindeki ifadenin köküne denk gelir.

## Bir grafiği katlamak

Mutlak değer, başka bir fonksiyondan sonra ya da önce uygulanabilir. İki sıra iki farklı katlama verir.

::: proposition prop:abs-fold (İki katlama)
$f$ bir fonksiyon olsun.

1. $y = |f(x)|$ grafiği, $f(x) \ge 0$ olan yerlerde $f$ grafiğiyle aynıdır. $f(x) < 0$ olan yerlerde, $f$ grafiğinin $x$ eksenine göre yansımasıdır.
2. $f$'nin tanım kümesi, içindeki her $x$ için $-x$ değerini de içersin. $y = f(|x|)$ grafiği, $x \ge 0$ için $f$ grafiğiyle aynıdır. $x < 0$ için, $x > 0$ olan kısmın $y$ eksenine göre yansımasıdır.
:::

::: proof
1. @prop:abs-cases uyarınca $f(x) \ge 0$ olan yerlerde $|f(x)| = f(x)$, $f(x) < 0$ olan yerlerde $|f(x)| = -f(x)$ olur. $x$ eksenine göre yansıma $(p, q)$ noktasını $(p, -q)$ noktasına götürür (@thm:tr-mirror-x).
2. $x \ge 0$ için $|x| = x$ olduğundan $f(|x|) = f(x)$ olur. $x \mapsto f(|x|)$ fonksiyonu çifttir, çünkü $f(|-x|) = f(|x|)$. Bu yüzden grafiği $y$ eksenine göre simetriktir (@thm:eo-even-graph) ve $x < 0$ olan kısım, $x > 0$ olan kısmın yansımasıdır.
:::

Sözle söylersek: $|f(x)|$, $x$ ekseninin altındaki kısımları yukarı katlar. $f(|x|)$ ise sol yarıyı atar ve yerine sağ yarının bir kopyasını koyar.

::: example ex:abs-folds (Bir parabolü katlama)
$f(x) = x^2 - 4x + 3 = (x - 1)(x - 3)$ olsun. 1 ve 3 kökleri arasında negatiftir ve en küçük değeri $f(2) = -1$'dir.

$y = |x^2 - 4x + 3|$ grafiği, 1 ile 3 arasındaki yayı yukarı doğru katlar. Yeni grafiğin $(2, 1)$ noktasında bir yerel tepesi, $(1, 0)$ ve $(3, 0)$ noktalarında köşeleri vardır.

$|x|^2 = x^2$ olduğu için $f(|x|)$ fonksiyonu $x^2 - 4|x| + 3$ olur. Grafiği, $x \ge 0$ olan kısmı korur ve onu sol yarıya yansıtır. Dört kökü vardır: $\pm 1$ ve $\pm 3$. İki en alçak noktası $(\pm 2, -1)$'dir. @fig:abs-fold iki grafiği de gösteriyor.
:::

::: figure fig:abs-fold {fig=s17-abs-fold width=1}
(a) $y = |x^2 - 4x + 3|$ grafiği (düz çizgi). Kesik yay, parabolün katlamadan önce $x$ ekseninin altında kalan kısmıdır. (b) $y$ eksenine göre simetrik olan $y = x^2 - 4|x| + 3$ grafiği.
:::

::: pitfall pit:abs-corner-sign ($|x + h|$ ifadesinin köşesi)
$y = |x + 2|$ grafiğinin köşesi $x = 2$ noktasında değil, $x = -2$ noktasındadır. Köşe, mutlak değerin içindeki ifadenin 0 olduğu yerdedir. Bölüm 2'deki hata burada da gizlidir: $x + 2 = x - (-2)$ sola ötelemedir.
:::

::: check chk:abs-graphs
1. $y = 3|x + 2| - 6$ grafiğinin köşesini, açılma yönünü ve eğimlerini verin. Köklerini bulun.
2. $y = |4 - 2x| + 1$ ifadesini $a > 0$ olacak şekilde $a|x - h| + k$ biçiminde yazın.
3. $y = |x^2 - 1|$ ve $y = x^2 - 2|x|$ grafiklerini çizin. Köklerini verin.
4. V biçimli bir grafiğin köşesi $(2, 5)$ ve grafik $(4, 1)$ noktasından geçiyor. Denklemini bulun.
:::
