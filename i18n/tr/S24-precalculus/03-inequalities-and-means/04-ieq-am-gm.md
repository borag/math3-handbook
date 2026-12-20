---
title: "Ortalamalar eşitsizliği"
source: content/S24-precalculus/03-inequalities-and-means/04-ieq-am-gm.md
source_hash: "ddea8c2b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki sayının iki doğal ortalaması vardır. $\frac{a + b}{2}$ ortalamasına aritmetik ortalama da denir. Bu sayı, iki sayının yerine geçtiğinde aynı toplamı verir: $\frac{a + b}{2} + \frac{a + b}{2} = a + b$. $\sqrt{ab}$ [[geometric-mean|geometrik ortalaması]] ise aynı çarpımı verir: $\sqrt{ab} \cdot \sqrt{ab} = ab$. 4 ile 9 için ortalama 6.5, geometrik ortalama 6'dır. S15, @prop:mm-mean önermesinde ortalamanın hiçbir zaman ikisinden küçük olanı olmadığını ispatladı. Bu kısım, bu olguya bir ad, iki resim ve daha çok sayı için bir sürüm verir.

## İki sayı

::: theorem thm:ieq-mean (İki sayı için ortalamalar eşitsizliği)
$a \ge 0$ ve $b \ge 0$ olsun. O zaman şu eşitsizlik vardır:
$$ \sqrt{ab} \le \frac{a + b}{2}, $$
ve eşitlik ancak ve ancak $a = b$ ise sağlanır.
:::

::: proof
İki tarafın farkı bir karedir:
$$ \frac{a + b}{2} - \sqrt{ab} = \frac{a - 2\sqrt{a}\sqrt{b} + b}{2} = \frac{\left(\sqrt{a} - \sqrt{b}\right)^2}{2} \ge 0. $$
Bu fark ancak ve ancak $\sqrt{a} = \sqrt{b}$, yani $a = b$ ise 0 olur.
:::

Buna **ortalamalar eşitsizliği** diyoruz. Birçok kitap buna AM-GM eşitsizliği der; bu ad aritmetik ortalama ve geometrik ortalamadan gelir. Başka iki biçim çoğu zaman daha kullanışlıdır. 2 ile çarpın: $a + b \ge 2\sqrt{ab}$. Ya da iki tarafın karesini alıp 4 ile çarpın: $(a + b)^2 \ge 4ab$. Bu, $(a + b)^2 - 4ab = (a - b)^2$ olduğu için bütün gerçek $a$ ve $b$ sayıları için geçerlidir.

## İki resim

Yunanlılar ortalamalar eşitsizliğini bir çemberde gördü. Uzunluğu $a + b$ olan bir $AB$ doğru parçası çizin ve üzerinde $AP = a$ ve $PB = b$ olacak şekilde $P$ noktasını işaretleyin. $AB$ üzerine yarım daireyi ve $P$'de $AB$'ye dik olan doğruyu çizin. Bu doğru yarım daireyi $C$'de keser. @fig:ieq-semicircle resmi gösteriyor.

::: figure fig:ieq-semicircle {fig=s24-ieq-semicircle width=0.8}
Uzunluğu $a + b$ olan bir $AB$ çapı üzerinde yarım daire; burada $a = 4$ ve $b = 1$. $P$'deki dikmenin yüksekliği $PC = \sqrt{ab} = 2$, yarıçapın uzunluğu ise $\frac{a + b}{2} = 2.5$'tir. Bir yarım kiriş hiçbir zaman yarıçaptan uzun değildir.
:::

::: proposition prop:ieq-semicircle (Yarım dairedeki yükseklik)
@fig:ieq-semicircle içindeki yarım dairede $PC$ yüksekliği $\sqrt{ab}$'dir.
:::

::: proof
$ACB$ açısı bir çap üzerine oturduğu için dik açıdır. $ACB$ dik üçgeninde $CP$ doğru parçası hipotenüse inen yüksekliktir, bu yüzden $APC$ ve $CPB$ üçgenleri benzerdir. İkisinin de $P$'de bir dik açısı vardır ve $PAC$ açısı $PCB$ açısına eşittir, çünkü her biri $90^\circ$ eksi $PCA$ açısıdır. Böylece $\frac{AP}{PC} = \frac{PC}{PB}$ olur, yani $PC^2 = ab$.
:::

Yarım dairenin yarıçapı $\frac{a + b}{2}$'dir. $PC$ yüksekliği bir yarım kiriştir, bu yüzden en çok yarıçap kadardır ve yarıçaba yalnızca $P$ merkez olduğunda, yani $a = b$ olduğunda eşit olur. Bu, bir çemberden okunan ortalamalar eşitsizliğidir.

İkinci resim alanları kullanır. @fig:ieq-four-rectangles içindeki gibi, kenarları $a$ ve $b$ olan dört dikdörtgeni bir karenin çevresine dizin. Bunlar kenarı $a + b$ olan bir kareye sığar ve kenarı $a - b$ olan bir boşluk bırakır ($a \ge b$ için). Böylece şu eşitsizlik vardır:
$$ (a + b)^2 = 4ab + (a - b)^2 \ge 4ab, $$
ve eşitlik ancak ve ancak boşluk kaybolursa, yani $a = b$ ise sağlanır.

::: figure fig:ieq-four-rectangles {fig=s24-ieq-four-rectangles width=0.45}
Kenarı $a + b$ olan bir karenin içinde, kenarı $a - b$ olan kare bir boşluğun çevresinde $a$ çarpı $b$ boyutunda dört dikdörtgen. Alanlar $(a + b)^2 = 4ab + (a - b)^2$ verir.
:::

## Üç ve dört sayı

$n$ sayının ortalaması ve geometrik ortalaması şunlardır:
$$ \frac{a_1 + a_2 + \cdots + a_n}{n} \qquad \text{ve} \qquad \sqrt[n]{a_1 a_2 \cdots a_n}. $$
Ortalamalar eşitsizliği her terim sayısı için geçerlidir. Önce dört, sonra üç sayı için ispatlıyoruz. Cauchy'ye ait olan üç sayı hilesi her $n$ için işe yarar.

::: proposition prop:ieq-mean-four (Dört sayı)
$a$, $b$, $c$ ve $d$ negatif olmayan sayılar olsun. O zaman şu eşitsizlik vardır:
$$ \sqrt[4]{abcd} \le \frac{a + b + c + d}{4}, $$
ve eşitlik ancak ve ancak $a = b = c = d$ ise sağlanır.
:::

::: proof
@thm:ieq-mean teoremini üç kez kullanın: $a$ ve $b$ için, $c$ ve $d$ için, sonra da bu iki ortalama için.
$$ \frac{a + b + c + d}{4} = \frac{1}{2}\left(\frac{a + b}{2} + \frac{c + d}{2}\right) \ge \frac{1}{2}\left(\sqrt{ab} + \sqrt{cd}\right) \ge \sqrt{\sqrt{ab}\sqrt{cd}} = \sqrt[4]{abcd}. $$
Son adımda eşitlik için $\sqrt{ab} = \sqrt{cd}$ gerekir, ilk adımda eşitlik için de $a = b$ ve $c = d$ gerekir. Bunlar birlikte $a = b = c = d$ verir.
:::

::: theorem thm:ieq-mean-three (Üç sayı için ortalamalar eşitsizliği)
$a$, $b$ ve $c$ negatif olmayan sayılar olsun. O zaman şu eşitsizlik vardır:
$$ \sqrt[3]{abc} \le \frac{a + b + c}{3}, $$
ve eşitlik ancak ve ancak $a = b = c$ ise sağlanır.
:::

::: proof
$m = \frac{a + b + c}{3}$ olsun. $m = 0$ ise $a = b = c = 0$ olur ve iki taraf da 0'dır. $m > 0$ olsun. @prop:ieq-mean-four eşitsizliğini $a$, $b$, $c$ ve $m$ dört sayısına uygulayın. Bunların ortalaması şudur:
$$ \frac{a + b + c + m}{4} = \frac{3m + m}{4} = m, $$
bu yüzden $\sqrt[4]{abcm} \le m$ bulunur. İki tarafın dördüncü kuvvetini alın: $abcm \le m^4$. $m > 0$ ile bölün: $abc \le m^3$ ve küpkökünü alın. Eşitlik ancak ve ancak $a = b = c = m$, yani $a = b = c$ ise sağlanır.
:::

Aynı iki adım, her $n$ terim sayısı için ortalamalar eşitsizliğini ispatlar. Birinci adım, ikiye bölerek eşitsizliği $n = 2, 4, 8, 16, \ldots$ için ispatlar. İkinci adım, @thm:ieq-mean-three ispatındaki gibi ortalamanın kopyalarını ekleyerek aradaki sayılar için ispatlar. @exr:ieq-cauchy-five alıştırması $n = 5$ durumunu ister.

::: example ex:ieq-cube (Bir kutu ve bir küp)
Bir kutunun kenarları $a$, $b$ ve $c$'dir ve üç kenarın toplamı 30 cm'dir. @thm:ieq-mean-three gereğince $abc$ hacmi en çok $\left(\frac{30}{3}\right)^3 = 1000$ cm$^3$ olur ve buna yalnızca kenarı 10 olan küp ulaşır.
:::

## Dört ortalamalık bir zincir

Pozitif $a$ ve $b$ sayılarının, aritmetik ortalama ve geometrik ortalamadan başka, uygulamada iki ortalaması daha görülür. $\frac{2ab}{a + b}$ harmonik ortalaması, bir sonraki örneğin gösterdiği gibi, oranlar için doğru ortalamadır. $\sqrt{\frac{a^2 + b^2}{2}}$ karesel ortalaması ise kareler için ortalamadır.

::: proposition prop:ieq-four-means (Dört ortalama)
Pozitif $a$ ve $b$ sayıları için şu eşitsizlikler vardır:
$$ \frac{2ab}{a + b} \le \sqrt{ab} \le \frac{a + b}{2} \le \sqrt{\frac{a^2 + b^2}{2}}, $$
ve her yerde eşitlik ancak ve ancak $a = b$ ise sağlanır.
:::

::: proof
Ortadaki eşitsizlik @thm:ieq-mean teoremidir. Soldaki için ortadakini $\frac{2\sqrt{ab}}{a + b} > 0$ ile çarpın: $\frac{2ab}{a + b} \le \sqrt{ab}$. Sağdaki için iki taraf da pozitiftir, bu yüzden @prop:ieq-squares gereğince kareleri karşılaştırırız:
$$ \frac{a^2 + b^2}{2} - \frac{(a + b)^2}{4} = \frac{2a^2 + 2b^2 - a^2 - 2ab - b^2}{4} = \frac{(a - b)^2}{4} \ge 0. $$
Her fark ancak ve ancak $a = b$ ise 0 olur.
:::

::: example ex:ieq-round-trip (Gidiş dönüşün ortalama hızı)
Bir araba 120 km uzaklıktaki bir kasabaya 60 km/sa hızla gider ve 40 km/sa hızla geri döner. Gidiş 2 saat, dönüş 3 saat sürer. Böylece 240 km 5 saatte alınır ve ortalama hız 50 değil, 48 km/satir. Genel olarak, her yönde $s$ yolu için $u$ ve $v$ hızlarıyla ortalama hız şudur:
$$ \frac{2s}{\frac{s}{u} + \frac{s}{v}} = \frac{2uv}{u + v}, $$
yani harmonik ortalama. @prop:ieq-four-means gereğince, $u = v$ olmadıkça bu değer $\frac{u + v}{2}$'den küçüktür. Yolculuğun yavaş kısmı daha uzun sürer, bu yüzden daha çok sayılır.
:::

::: pitfall pit:ieq-mean-negative (Yalnızca negatif olmayan sayılar için)
Ortalamalar eşitsizliği negatif olmayan sayılar ister. $a = b = -1$ için $\sqrt{1} = 1$ geometrik ortalaması, $-1$ ortalamasından büyüktür. Aynı şekilde $x + \frac{1}{x} \ge 2$ eşitsizliği $x > 0$ için geçerlidir ama toplamın $-2$ olduğu $x = -1$'de geçersizdir. Eşitsizliği kullanmadan önce işaretleri kontrol edin.
:::

::: check chk:ieq-am-gm
1. 2 ile 18'in ve 3, 9 ile 27'nin ortalamasını ve geometrik ortalamasını bulun.
2. Bütün gerçek $a$ ve $b$ sayıları için $a^2 + b^2 \ge 2ab$ olduğunu ispatlayın.
3. Bir bisikletli bir yokuşu 10 km/sa hızla çıkıyor ve aynı yoldan 30 km/sa hızla iniyor. Ortalama hızı kaçtır?
4. Negatif olmayan üç sayının toplamı 12'dir. Çarpımlarının en büyük değeri kaçtır?
:::
