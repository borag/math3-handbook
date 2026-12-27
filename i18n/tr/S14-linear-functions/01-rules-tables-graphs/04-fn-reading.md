---
title: Bir grafiği okumak
source: content/S14-linear-functions/01-rules-tables-graphs/04-fn-reading.md
source_hash: "11963bbb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir grafik, hesap yapmadan soruları cevaplar. @fig:fn-read içindeki bisiklet kiralama grafiğinde saat ekseninde 5'ten başlayın, doğruya kadar yukarı çıkın, sonra ücret eksenine doğru yatay gidin. Ücreti 26 lira olarak okursunuz. Bölümün başındaki Mai'nin sorusunun, yani 7 saatlik ücretin cevabı da aynı türdendir. Leo'nun sorusu ters yöndedir. Ücret ekseninde 30'dan başlayın, doğruya kadar yatay gidin, sonra saat eksenine inin. 6 saat okursunuz.

::: figure fig:fn-read {fig=s14-fn-read width=0.7}
$c = 4h + 6$ grafiğini iki yönde okumak. Renkli çizgi: 5 girdisinden doğruya kadar yukarı, oradan 26 çıktısına yatay. Siyah çizgi: 30 çıktısından doğruya kadar yatay, oradan 6 girdisine aşağı.
:::

## İki okuma yönü

İlk okuma bir girdiden onun çıktısına gider. $4 \times 5 + 6 = 26$ hesabıyla aynıdır. İkinci okuma bir çıktıdan bir girdiye geri döner. $4h + 6 = 30$ [[equation|denkleminin]] çözümüyle aynıdır. S11'de bunu $4h = 24$ ve $h = 6$ diye çözmüştünüz. Bir grafik denklemi gözle çözer.

Bir grafikten okunan değer çoğu zaman yaklaşık bir değerdir. Kareli kâğıtta yaklaşık yarım kareye kadar okuyabilirsiniz. Bu yüzden grafiği hızlı bir cevap ya da bir tahmin için, formülü ise tam cevap için kullanırız. İkisi uyuşmuyorsa grafikte ya da hesapta bir hata vardır.

::: example ex:fn-read (Su deposundan okumalar)
@fig:fn-dots-or-line içindeki depoda $t$ dakika sonra $y = 4t + 10$ litre su vardır ve depo 34 litrede dolar.

1. 3 dakika sonra: grafik yaklaşık 22 litre verir, formül de $4 \times 3 + 10 = 22$ litre verir.
2. Depoda 30 litre su ne zaman olur? Grafik 5 dakika verir. $4t + 10 = 30$ denklemi $4t = 20$ verir, yani $t = 5$.
3. Depo ne zaman dolar? $4t + 10 = 34$ denklemi $t = 6$ dakika verir. Bundan sonra kural geçerli değildir, çünkü su taşar.
:::

## Yukarı ya da aşağı

@fig:fn-up-down iki doğru gösteriyor. Soldan sağa doğru ilerlerken $y = 2x - 1$ doğrusu yukarı, $y = -x + 3$ doğrusu aşağı gider. Yönü $m$'nin işareti belirler.

::: figure fig:fn-up-down {fig=s14-fn-up-down width=0.6}
$y = 2x - 1$ grafiği (düz çizgi) soldan sağa yukarı gider, çünkü $m = 2$ pozitiftir. $y = -x + 3$ grafiği (kesikli çizgi) aşağı gider, çünkü $m = -1$ negatiftir. Noktalar 1 ve 2 girdilerine ait noktalardır.
:::

::: proposition prop:fn-up-down ($m$'nin işareti)
$y = mx + b$ doğrusal bir fonksiyon olsun ve $x_1 < x_2$, çıktıları $y_1$ ve $y_2$ olan iki girdi olsun.

1. $m > 0$ ise $y_1 < y_2$: daha büyük girdi daha büyük çıktı verir.
2. $m < 0$ ise $y_1 > y_2$: daha büyük girdi daha küçük çıktı verir.
3. $m = 0$ ise $y_1 = y_2$: bütün çıktılar eşittir.
:::

::: proof
$h = x_2 - x_1$ olsun. $x_1 < x_2$ olduğu için $h$ pozitiftir. @prop:fn-equal-steps gereğince $y_2 - y_1 = m \times h$ olur. $m > 0$ ise $m \times h$ iki pozitif sayının çarpımıdır, dolayısıyla pozitiftir ve $y_2 > y_1$ olur. $m < 0$ ise $m \times h$ negatif bir sayı ile pozitif bir sayının çarpımıdır, dolayısıyla negatiftir ve $y_2 < y_1$ olur. $m = 0$ ise $m \times h = 0$ olur ve $y_2 = y_1$ olur.
:::

$m = 0$ olan $y = b$ grafiği, $b$ yüksekliğindeki yatay bir doğrudur. Her girdinin çıktısı aynıdır. Her yaş için 9 lira olan sinema bileti bunun bir örneğidir.

::: example ex:fn-up-down (Yukarı, aşağı ya da yatay)
1. $y = 7x - 100$ yukarı gider, çünkü $m = 7 > 0$. Küçük girdiler için çıktıları negatiftir ama yine de büyürler.
2. $y = 50 - 3x$ aşağı gider, çünkü $m = -3 < 0$.
3. $y = -4$ yataydır, çünkü $m = 0$. Grafiği, $x$ ekseninin 4 birim altındaki yatay doğrudur.
4. $y = 20 - 2t$ mumu aşağı gider. Yanan bir mum kısalır.
:::

::: example ex:fn-up-then-down (Örnek olmayan bir durum)
Leo bir bahar günü sıcaklığı her 3 saatte bir kaydediyor: saat 0, 3, 6, 9, 12, 15, 18 ve 21'de 8, 6, 9, 15, 17, 14, 10 ve 8 °C. Noktalar önce aşağı, sonra yukarı, sonra yine aşağı gidiyor. @prop:fn-up-down gereğince doğrusal bir fonksiyon her yerde yukarı gider, her yerde aşağı gider ya da her yerde yatay kalır. Demek ki bu günün sıcaklığı zamanın doğrusal bir fonksiyonu değildir. Bu bir kuraldır ama grafiği bir doğru değildir.
:::

## Grafikten formüle

Doğrusal bir fonksiyonun grafiği ızgara noktalarından geçiyorsa formülünü grafikten okuyabiliriz. $b$'ye, yani 0 girdisinin çıktısına ve $m$'ye, yani girdideki her 1 birimlik adım için çıktının değişimine ihtiyacımız var.

::: example ex:fn-method-read-formula (Bir doğrunun formülünü okumak)
Bir doğru $(0, -2)$ ve $(1, 1)$ noktalarından ve $(2, 4)$ noktasından geçiyor. Formülünü bulun.

Adım 1. 0 girdisinin çıktısını okuyun. Doğru $y$ eksenini $(0, -2)$ noktasında keser, yani $b = -2$.

Adım 2. Bir adım yatay gidildiğinde değişimi okuyun. $(0, -2)$ noktasından $(1, 1)$ noktasına doğru 1 birim yatay ve 3 birim yukarı gider, yani $m = 3$.

Adım 3. Formülü yazın: $y = 3x - 2$.

Adım 4. Üçüncü bir noktayla kontrol edin. $x = 2$ için $3 \times 2 - 2 = 4$ ve doğru $(2, 4)$ noktasından geçer.
:::

Bölüm 2, $m$'yi yalnızca bir adım arayla duran iki noktadan değil, doğrunun herhangi iki noktasından bulmanın bir yolunu verir. Bölüm 3, grafiğin $m$ ve $b$ sayılarını ayrıntılı biçimde inceler.

::: pitfall pit:fn-wrong-axis (Yanlış eksenden başlamak)
Mai, @fig:fn-read içindeki grafikte 4 saatin ücretini bulmak istiyor. Ücret ekseninde 4'ü bulup yatay gidiyor. Yolu doğruya rastlamıyor, çünkü doğru 6 liralık ücretten başlıyor. Mai şaşırıyor. Yanlış eksenden başlamış. Girdi her zaman yatay eksene yazılır. Bir çıktıyı bulmak için yatay eksenden başlayıp yukarı çıkın. Bir girdiyi bulmak için düşey eksenden başlayıp yatay gidin. Başlamadan önce her eksenin adını söyleyin: “saat yatayda, ücret düşeyde”.
:::

::: check chk:fn-reading
1. @fig:fn-read içindeki grafikte 2 saatin ücretini okuyun. $c = 4h + 6$ formülüyle kontrol edin.
2. Formülü kullanarak 38 liralık ücret için saat sayısını bulun.
3. $y = -\tfrac{1}{2}x + 4$ grafiği soldan sağa yukarı mı gider, aşağı mı? Nedenini söyleyin.
4. Bir doğru $(0, 5)$ ve $(1, 3)$ noktalarından geçiyor. Formülünü bulun.
:::
