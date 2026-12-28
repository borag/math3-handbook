---
title: "Rasyonel fonksiyonların grafiğini kabaca çizmek"
source: content/S17-functions-and-graphs/11-rational-functions/05-rfn-sketch.md
source_hash: "51e27a34"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık bütün parçalar elimizde: tanım kümesi ve boşluklar, yönleriyle birlikte düşey asimptotlar, uzaktaki asimptot ve kökler. Bir sonuç daha bunları birbirine bağlar: bir rasyonel fonksiyon da, bir polinom gibi, komşu özel sayılar arasında işaretini korur.

## Bir rasyonel fonksiyonun işaret tablosu

::: theorem thm:rfn-sign (Bir rasyonel fonksiyonun işareti)
$f = \frac pq$ en sade biçimde olsun. Burada $p$ ve $q$, bir sayının, birinci dereceden çarpanların ve $b^2 - 4d < 0$ olan $x^2 + bx + d$ biçimindeki ikinci dereceden ifadelerin çarpımıdır ve $p \ne 0$'dır. $p$'nin ve $q$'nun gerçek köklerini birlikte artan sırayla listeleyin. O zaman $f$, listedeki komşu sayılar arasındaki her aralıkta, ilk sayının solunda ve son sayının sağında sabit işaretlidir. Listedeki her sayıda, $p$'nin ya da $q$'nun kökü olarak katlılığı tek ise işaret değişir, bu katlılık çift ise işaret aynı kalır.
:::

::: proof
Tanım kümesindeki $x$ için $q(x) \ne 0$ olduğundan $q(x)^2 > 0$'dır ve şu eşitlik vardır:
$$ f(x) = \frac{p(x)}{q(x)} = \frac{p(x)\,q(x)}{q(x)^2}. $$
Yani $f(x)$, $p(x)\,q(x)$ polinomunun işaretini taşır. $p$ ile $q$'nun ortak kökü olmadığından $pq$'nun gerçek kökleri listedeki sayılardır ve her birinin katlılığı, $p$'deki ya da $q$'daki katlılığıdır. $pq$ polinomu @thm:pgr-sign-between içindeki biçimde bir çarpımdır, bu yüzden aralıkların her birinde sabit işaretlidir. @thm:pgr-cross-touch gereğince işareti, katlılığı tek olan bir kökte değişir, katlılığı çift olan bir kökte aynı kalır.
:::

Yani bir rasyonel fonksiyonun işaret tablosu, Bölüm 10'daki gibi yapılır; tabloya payın kökleri ve paydanın kökleri yazılır. Son sayının sağında işaret, baş katsayıların bölümünün işaretidir. Payın tanım kümesindeki köklerinde değer 0'dır; paydanın köklerinde ve boşluk noktalarında ise fonksiyon tanımsızdır.

## Kabaca çizim yöntemi

Bir $f = \frac pq$ rasyonel fonksiyonunun grafiğini kabaca çizmek için:

1. $p$'yi ve $q$'yu çarpanlarına ayırın. Tanım kümesini yazın. Ortak çarpanları sadeleştirin ve boşlukları işaretleyin (@thm:rfn-hole-or-asymptote).
2. 0 tanım kümesindeyse $y$-kesenini, yani $f(0)$'ı bulun. $x$-kesenlerini de bulun: bunlar, yeni payın tanım kümesinde bulunan kökleridir.
3. Yeni paydanın kökleri olan düşey asimptotları çizin. Her iki yandaki yönü bulun (@thm:rfn-vertical).
4. Yatay ya da eğik asimptotu (@thm:rfn-horizontal, @thm:rfn-slant), grafiğin onun hangi yanında kaldığını ve asimptotla kesiştiği noktaları bulun.
5. Bir işaret tablosu yapın (@thm:rfn-sign).
6. Simetri arayın ve birkaç değer hesaplayın. Sonra her kolu, hiçbir düşey asimptotu kesmeden, bu bilgilerden çizin.

::: example ex:rfn-sketch-one (İki asimptot ve bir kesme noktası)
$f(x) = \frac{x - 1}{x^2 - 4}$ fonksiyonunun grafiğini kabaca çizin.

1. $f(x) = \frac{x - 1}{(x - 2)(x + 2)}$. Tanım kümesi $\pm 2$ dışındaki bütün $x$ sayılarıdır. Ortak çarpan yoktur, yani boşluk yoktur.
2. $f(0) = \frac{-1}{-4} = \frac14$. Tek $x$-keseni 1'dir.
3. 2'de: $k = 1$ ve $\frac{p(2)}{s(2)} = \frac14 > 0$ olduğundan grafik $x = 2$'nin sağında yukarı, solunda aşağı gider. $-2$'de: $\frac{p(-2)}{s(-2)} = \frac{-3}{-4} > 0$ olduğundan yine sağda yukarı, solda aşağı gider.
4. Dereceler 1 ve 2 olduğundan yatay asimptot $y = 0$'dır. Grafik onunla $x = 1$'de kesişir.
5. Tablodaki sayılar $-2$, 1 ve 2'dir ve hepsi basittir. Sağda işaret $+$'dır. Sola doğru: $(1, 2)$ üzerinde $-$, $(-2, 1)$ üzerinde $+$, $(-\infty, -2)$ üzerinde $-$.
6. $(-\infty, -2)$ üzerinde grafik $x$ ekseninin altından gelir ve $x = -2$ boyunca aşağı iner. $(-2, 2)$ üzerinde $x = -2$ boyunca yukarıdan iner, $\left(0, \frac14\right)$ ve $(1, 0)$ noktalarından geçer ve $x = 2$ boyunca aşağı gider. $(2, \infty)$ üzerinde yukarıdan gelir ve $x$ eksenine doğru alçalır (@fig:rfn-sketch).
:::

::: figure fig:rfn-sketch {fig=s17-rfn-sketch width=1}
(a) $y = \frac{x - 1}{x^2 - 4}$ grafiği ve noktalı çizilmiş $x = \pm 2$ düşey asimptotları. Orta kol yukarıdan aşağıya iner ve $x$ eksenini 1'de keser. (b) $y = \frac{x^2}{x^2 - 1}$ grafiği ve noktalı çizilmiş $x = \pm 1$ ile $y = 1$ asimptotları. Orta kol, en yüksek noktası olan orijinde $x$ eksenine değer.
:::

::: example ex:rfn-sketch-two (Bir çift fonksiyon)
$f(x) = \frac{x^2}{x^2 - 1}$ fonksiyonunun grafiğini kabaca çizin.

Fonksiyon çifttir, yani grafik $y$ eksenine göre simetriktir. Tanım kümesi $x \ne \pm 1$ olan bütün $x$ sayılarıdır ve boşluk yoktur. Tek kök 0'dır ve iki katlıdır, bu yüzden grafik $x$ eksenine orijinde değer. 1'de $k = 1$ ve $\frac{p(1)}{s(1)} = \frac12 > 0$: sağda yukarı, solda aşağı. Simetri gereği grafik $x = -1$'in solunda yukarı, sağında aşağı gider. Dereceler eşittir, bu yüzden yatay asimptot $y = 1$'dir ve fark şudur:
$$ f(x) - 1 = \frac{1}{x^2 - 1}. $$
Bu ifade $|x| > 1$ için pozitif, $|x| < 1$ için negatiftir. Yani dış kollar $y = 1$ doğrusunun yukarısında, orta kol altında kalır. Tablodaki sayılar $-1$, 0 ve 1 olmak üzere işaret tablosu $+$, $-$, $-$, $+$'dır ve iki katlı kök 0'da işaret değişmez.

Orta kol $x = -1$ boyunca aşağıdan çıkar, orijinde eksene değer ve $x = 1$ boyunca yeniden aşağı gider. $|x| < 1$ için $f(x) \le 0$'dır ve eşitlik yalnızca 0'da sağlanır, bu yüzden orijin orta kolun en yüksek noktasıdır.
:::

::: example ex:rfn-sketch-slant (Eğik asimptot, bir tepe ve bir çukur)
$f(x) = \frac{x^2}{x - 1}$ fonksiyonunun grafiğini kabaca çizin.

Tanım kümesi $x \ne 1$ olan bütün $x$ sayılarıdır. 0 kökü iki katlıdır, bu yüzden grafik $x$ eksenine orijinde değer. 1'de $p(1) = 1 > 0$ ve $k = 1$: sağda yukarı, solda aşağı. Bölme $x^2 = (x - 1)(x + 1) + 1$ verir, yani şu eşitlik vardır:
$$ f(x) = x + 1 + \frac{1}{x - 1}. $$
$y = x + 1$ doğrusu eğik asimptottur. Grafik 1'in sağında bu doğrunun yukarısında, solunda altında kalır. İşaret tablosu: $(-\infty, 0)$ ve $(0, 1)$ üzerinde $-$, $(1, \infty)$ üzerinde $+$.

Sağ koldaki çukuru bulmak için, @ex:rfn-x-plus içindeki gibi, iki katlı bir kök ararız:
$$ f(x) - 4 = \frac{x^2 - 4x + 4}{x - 1} = \frac{(x - 2)^2}{x - 1}. $$
$x > 1$ için bu ifade en az 0'dır ve eşitlik yalnızca $x = 2$'de sağlanır. Yani $(2, 4)$ sağ kolun en alçak noktasıdır. $x < 1$ için $f(x) = \frac{x^2}{x - 1} \le 0$'dır ve eşitlik yalnızca 0'da sağlanır, bu yüzden orijin sol kolun en yüksek noktasıdır. Görüntü kümesi $(-\infty, 0] \cup [4, \infty)$'dur (@fig:rfn-bottom).
:::

::: figure fig:rfn-bottom {fig=s17-rfn-bottom width=0.6}
$y = \frac{x^2}{x - 1}$ grafiği ve noktalı çizilmiş $x = 1$ ile $y = x + 1$ asimptotları. Sol kolun en yüksek noktası orijindedir ve kol orada $x$ eksenine değer. Sağ kolun en alçak noktası $(2, 4)$'tür ve noktalı $y = 4$ doğrusu kola orada değer.
:::

## Tanka dönüş

Tank için $c(t) = 30 - \frac{600}{t + 20}$ fonksiyonu $t \ge 0$ için artandır (@prop:rfn-reciprocal[part 2]). Derişim $t = 40$ dakikada litre başına 20 gram, $t = 80$'de 24 gramdır, bu yüzden ancak ve ancak $t \ge 80$ ise $c(t) \ge 24$ olur.

@fig:rfn-opening içindeki $t < -20$ kolu formüle aittir, tanka ait değildir. Bölüm 12, “$c(t) \ge 24$ ne zaman olur?” gibi soruları eşitsizlikler için genel bir yönteme dönüştürür.

::: pitfall pit:rfn-join (Asimptotun öbür yanına bağlamayın)
$\frac{x - 1}{x^2 - 4}$ fonksiyonunun sağ kolunu orta koluna $x = 2$ üzerinden bağlayan kabaca bir çizim yanlıştır: 2 tanım kümesinde değildir ve 2'nin yakınındaki değerler çok büyüktür. $\frac{x^2 - 1}{x^2 - x - 2}$ grafiğini $\left(-1, \frac23\right)$ noktasından geçirerek çizen kabaca bir çizim de yanlıştır: bu nokta bir boşluktur. Önce asimptotları noktalı doğrular olarak çizin ve boşlukları içi boş bir daireyle işaretleyin.
:::

::: check chk:rfn-sketch
1. $\frac{x + 3}{x - 1}$ fonksiyonunun grafiğini kabaca çizin. Merkezini, eksenleri kestiği noktaları ve görüntü kümesini yazın.
2. $\frac{x}{x^2 - 1}$ için bir işaret tablosu yapın ve grafiğini kabaca çizin. Grafiğin hangi simetrisi vardır?
3. Grafiğinin düşey asimptotları $x = \pm 2$, yatay asimptotu $y = 3$ olan ve grafiği $x$ eksenine orijinde değen bir rasyonel fonksiyon bulun.
:::
