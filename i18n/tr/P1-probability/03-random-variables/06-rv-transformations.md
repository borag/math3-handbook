---
title: Rastgele değişkenin fonksiyonları
source: content/P1-probability/03-random-variables/06-rv-transformations.md
source_hash: "a7317723"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dükkân bir parçanın $X$ uzunluğunu santimetre olarak ölçüyor ve rapor bunu milimetre olarak, $10X$ biçiminde veriyor. Bir fizikçi bir parçacığın $V$ hızını biliyor ve enerjisini, yani $\frac12 m V^2$ değerini istiyor. Her iki durumda da eski bir rastgele değişkenden yeni bir $Y = g(X)$ rastgele değişkeni çıkıyor ve biz $Y$'nin dağılımını $X$'in dağılımından bulmak istiyoruz.

## Yeni değişken bir rastgele değişkendir

İlk soru, $g(X)$'in gerçekten bir rastgele değişken olup olmadığıdır. $Y = g(X)$ için $\{Y \le y\}$ olayı, $B = g^{-1}((-\infty, y])$ olmak üzere $\{X \in B\}$ olayıdır. Burada $B$, bir yarı doğrunun [[preimage|ters görüntüsüdür]]. Bu yüzden böyle her $B$ kümesinin, $\mathbb{P}(X \in B)$ olasılığının anlamlı olduğu bir küme olması yeterlidir.

::: proposition prop:rv-function-of-rv (Rastgele değişkenin fonksiyonları)
$X$ bir rastgele değişken ve $g : \mathbb{R} \to \mathbb{R}$ olsun. $g$ sürekli ya da monoton ise $g(X)$ bir rastgele değişkendir.
:::

::: proof
$g \circ X$ [[composition|bileşkesi]], $\Omega$ üzerinde bir fonksiyondur. @prop:rv-halflines gereğince, her $y$ için $\{g(X) \le y\}$ kümesinin bir olay olduğunu göstermek yeterlidir. $B = g^{-1}((-\infty, y])$ olsun; böylece $\{g(X) \le y\} = X^{-1}(B)$ olur. $X$ bir rastgele değişken olduğundan, $B$'nin bir Borel kümesi olduğu her durumda $X^{-1}(B)$ bir olaydır.

$g$ azalmayan bir fonksiyon ve $x \in B$ ise, her $x' < x$ için $g(x') \le g(x) \le y$ olur, yani $x' \in B$ olur. Dolayısıyla $B$, solda sınırsız bir aralık, ya da $\emptyset$, ya da $\mathbb{R}$'dir. Artmayan bir $g$ için aynı akıl yürütme sağda sınırsız bir aralık verir. Aralıklar Borel kümeleridir.

$g$ sürekli ise, $B$'nin tümleyeni olan $U = g^{-1}((y, \infty))$ açık bir kümedir ve $\mathbb{R}$'nin her açık alt kümesi, uçları rasyonel olan açık aralıkların sayılabilir bir birleşimidir. Böylece $U$ bir Borel kümesidir, $B$ de öyledir.
:::

::: lean prop:rv-function-of-rv
:::

Tam kısım $\lfloor x \rfloor$ gibi, sonlu sayıda nokta dışında sürekli olan bir fonksiyon da bir rastgele değişken verir: $\mathbb{R}$'yi sonlu sayıda aralığa bölün ve her birinde aynı akıl yürütmeyi kullanın.

## Önce dağılım fonksiyonları

Güvenli yöntem, $F_Y$'yi tanımdan bulur: $\{Y \le y\}$ kümesini $X$ ile ilgili bir olay olarak yazın ve olasılığını hesaplayın. En basit durum doğrusal bir dönüşümdür.

::: example ex:rv-linear (Ölçeğin doğrusal değişimi)
$a > 0$ olmak üzere $Y = aX + b$ olsun. O zaman $\{Y \le y\} = \{X \le \frac{y - b}{a}\}$ olur, dolayısıyla şu eşitlik geçerlidir:
$$ F_Y(y) = F_X\left(\frac{y - b}{a}\right) . $$
$X$'in sürekli bir $f_X$ yoğunluğu varsa, [[derivative|türev]] için zincir kuralından $f_Y(y) = \frac{1}{a} f_X\left(\frac{y - b}{a}\right)$ bulunur. Santimetre ile ölçülen parça için $Y = 10X$ değişkeninin yoğunluğu $\frac{1}{10} f_X(\frac{y}{10})$ olur: grafiğin genişliği on katına çıkar, yüksekliği onda birine iner, böylece alan 1 kalır.
:::

$a < 0$ için eşitsizlik yön değiştirir: $\{Y \le y\} = \{X \ge \frac{y - b}{a}\}$ olur. @exr:rv-linear-density bu durumda $F_Y$ ve $f_Y$'yi ister.

::: example ex:rv-square (Düzgün bir noktanın karesi)
$X$, $[-1, 1]$ üzerinde düzgün olsun ve orada yoğunluğu $\frac12$ olsun; $Y = X^2$ alalım. $0 < y \le 1$ için şu bulunur:
$$ F_Y(y) = \mathbb{P}(-\sqrt{y} \le X \le \sqrt{y}) = \frac{2\sqrt{y}}{2} = \sqrt{y} . $$
Yani $F_Y = 0$ ($(-\infty, 0]$ üzerinde), $F_Y(y) = \sqrt{y}$ ($[0, 1]$ üzerinde) ve $F_Y = 1$ ($[1, \infty)$ üzerinde) olur. Bu fonksiyon süreklidir ve türevi 0 ile 1 dışında süreklidir, bu yüzden @prop:rv-density-facts gereğince şu bulunur:
$$ f_Y(y) = \frac{1}{2\sqrt{y}} \qquad \text{şu değerler için: } 0 < y < 1 , $$
ve başka yerlerde $f_Y = 0$ olur. @fig:rv-density-transform nedenini gösteriyor: $x$ ekseninin iki parçası $y$ ekseninin her parçasına gider ve $y = 0$ yakınında dönüşüm uzun bir parçayı kısa bir parçaya sıkıştırır.
:::

::: figure fig:rv-density-transform {fig=p1-density-transform width=1.0}
$[-1, 1]$ üzerinde düzgün bir $X$ noktasının karesi $Y = X^2$. (a) $[-1, 1]$ üzerinde $f_X = \frac12$ yoğunluğu; $\{X^2 \le \frac14\} = \{-\frac12 \le X \le \frac12\}$ kümesi boyalıdır. (b) $x \mapsto x^2$ dönüşümü boyalı iki yarıyı da $[0, \frac14]$ aralığına gönderir. (c) $f_Y(y) = \frac{1}{2\sqrt y}$ yoğunluğu; $[0, \frac14]$ üzerinde aynı $\frac12$ olasılığı boyalıdır.
:::

## Değişken değiştirme formülü

$g$ kesin monoton ve pürüzsüz olduğunda, dağılım fonksiyonu yöntemi bütün durumlar için tek bir formül verir.

::: theorem thm:density-transform (Monoton bir fonksiyonun yoğunluğu)
$X$'in, açık bir $I$ aralığının dışında 0 olan ve $I$ üzerinde sürekli olan bir $f_X$ yoğunluğu olsun. $g : I \to \mathbb{R}$ sürekli türevli olsun ve her $x \in I$ için $g'(x) \neq 0$ olsun. $J = g(I)$ olsun ve $h : J \to I$, $g$'nin [[inverse-function|ters fonksiyonu]] olsun. O zaman $Y = g(X)$ değişkeninin yoğunluğu şudur:
$$ f_Y(y) = f_X(h(y)) \, \lvert h'(y) \rvert \qquad \text{şu değerler için: } y \in J , $$
ayrıca $y \notin J$ için $f_Y(y) = 0$ olur.
:::

::: proof
$g'$, $I$ aralığında sürekli ve hiçbir yerde 0 olmadığından, ara değer teoremi gereğince (N1, Bölüm 5) tek bir işarete sahiptir. Dolayısıyla $g$ kesin monotondur ve [[injective|birebirdir]], $J$ açık bir aralıktır ve $h$'nin sürekli türevi $h'(y) = 1 / g'(h(y))$ olur (N1, Bölüm 7).

$g$ artan olsun; $y \in J$ ve bir $c \in I$ noktasını sabitleyin. O zaman $\{Y \le y\} = \{X \le h(y)\}$ olur, dolayısıyla $x = h(s)$ değişken değiştirmesiyle (N1, Bölüm 12) şu bulunur:
$$ F_Y(y) = \mathbb{P}(X \le c) + \int_c^{h(y)} f_X(x) \, dx = \mathbb{P}(X \le c) + \int_{g(c)}^{y} f_X(h(s)) \, h'(s) \, ds , $$
ve integrand $J$ üzerinde sürekli olduğundan analizin temel teoremi gereğince $F_Y$'nin $J$ üzerinde türevi $f_X(h(y)) h'(y)$ olur. $J$'nin altında $F_Y = 0$, $J$'nin üstünde $F_Y = 1$ olur.

$g$ azalan ise $\{Y \le y\} = \{X \ge h(y)\}$ olur ve aynı adımlar, $h' < 0$ olmak üzere, $-f_X(h(y)) h'(y)$ türevini verir. Her iki durumda da türev $f_X(h(y)) \lvert h'(y) \rvert$ olur.

$F_Y$ fonksiyonu $\mathbb{R}$ üzerinde süreklidir: $J$ içinde türevlenebilirdir, $J$'nin bir uç noktasında ise olasılığın sürekliliği gereğince 0'a ya da 1'e yakınsar. $J$'nin en çok iki uç noktası dışında sürekli bir türevi vardır, bu yüzden @prop:rv-density-facts önermesindeki karşıt ifade gereğince bu türev $Y$'nin bir yoğunluğudur.
:::

::: lean thm:density-transform
:::

$\lvert h'(y) \rvert$ çarpanı, dönüşümün uzatma çarpanıdır. $g$ uzun bir aralığı kısa bir aralığa sıkıştırdığı yerde aynı olasılık daha kısa bir uzunluğa oturur, bu yüzden yoğunluk artar. Bir sonucu kontrol etmenin iyi bir yolu, integralinin 1 olduğuna bakmaktır.

::: example ex:rv-exponential-from-uniform (Çözümlü bir örnek: düzgünden üstel)
$U$, $(0, 1)$ üzerinde düzgün olsun, $\lambda > 0$ olsun ve $Y = -\frac{1}{\lambda} \ln U$ olsun. $Y$'nin dağılımını bulun.

Burada $I = (0, 1)$ ve $g(u) = -\frac{1}{\lambda} \ln u$ için $g'(u) = -\frac{1}{\lambda u} < 0$ olur. $g$, $I$'yı $J = (0, \infty)$ üzerine gönderir; tersi $h(y) = e^{-\lambda y}$ ve $h'(y) = -\lambda e^{-\lambda y}$ olur. @thm:density-transform gereğince $y > 0$ için şu bulunur:
$$ f_Y(y) = 1 \cdot \lvert -\lambda e^{-\lambda y} \rvert = \lambda e^{-\lambda y} , $$
ve $y \le 0$ için $f_Y = 0$ olur. Yani $Y$, $\lambda$ hızlı üstel dağılıma sahiptir. Düzgün sayılar üreten bir bilgisayar bu yüzden üstel sayılar da üretebilir ve @sec:rv-quantiles bu fikri genel bir yönteme dönüştürür.
:::

## Kesikli rastgele değişkenler

Kesikli bir $X$ için hesaplanacak bir türev yoktur ve yöntem daha kısadır. $X$, $x_1, x_2, \ldots$ değerlerini alıyorsa, $Y = g(X)$ değişkeni $g(x_k)$ değerlerini alır ve şu eşitlik geçerlidir:
$$ p_Y(y) = \sum_{k \,:\, g(x_k) = y} p_X(x_k) . $$
Örneğin $X$, $\{-2, -1, 0, 1, 2\}$ üzerinde düzgün ise $X^2$ için $p(0) = \frac15$, $p(1) = \frac25$ ve $p(4) = \frac25$ olur. $X$'in aynı görüntüye sahip değerleri olasılıklarını birleştirir.

::: pitfall pit:rv-transform-branches (Uzatmayı ya da ikinci kolu atlamak)
Yukarıdaki $Y = X^2$ için sık görülen yanlış cevap $f_Y(y) = f_X(\sqrt y) = \frac12$ cevabıdır. Bu cevap iki şeyi dışarıda bırakır. $\lvert h'(y) \rvert = \frac{1}{2\sqrt{y}}$ çarpanı eksiktir ve $x = -\sqrt{y}$ kolu da eksiktir. @thm:density-transform yalnızca birebir olan bir $g$ için geçerlidir. Başka her $g$ için $F_Y$'ye dönün ya da tanım kümesini $g$'nin monoton olduğu parçalara bölün ve sonuçları toplayın.
:::

::: check chk:rv-transformations
1. $X$, $[0, 1]$ üzerinde düzgün olsun. $Y = 3X + 2$ değişkeninin yoğunluğunu bulun.
2. $X$, hızı 1 olan üstel dağılıma sahip olsun. $\sqrt{X}$ değişkeninin dağılım fonksiyonunu bulun.
3. $X$, $-1, 0, 1, 2$ değerlerini $0.1, 0.2, 0.3, 0.4$ olasılıklarıyla alsın. $\lvert X \rvert$ değişkeninin olasılık kütle fonksiyonunu bulun.
:::
