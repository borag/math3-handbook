---
title: "Daha iyi toplamlar: orta nokta ve yamuk"
source: content/S24-precalculus/10-area-rectangles/03-are-midpoint-trapezoid.md
source_hash: "e5b144ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sol ve sağ toplamların hatası $\frac1n$ büyüklüğündedir. Üç doğru ondalık basamak için yaklaşık bin şerit gerekir. İki küçük değişiklik çok daha iyi sonuç verir. Her dikdörtgenin yüksekliğini şeridin ortasından alın ya da her dikdörtgeni bir kirişin altındaki yamukla değiştirin.

## İki yeni toplam

@sec:are-rectangles kısmındaki gösterimi koruyun: genişliği $\Delta x = \frac{b - a}{n}$ olan $n$ şerit ve $x_k = a + k\,\Delta x$ noktaları. $k$. parça $[x_{k-1}, x_k]$ için orta nokta $m_k = \frac{x_{k-1} + x_k}{2}$'dir.

::: definition def:are-better-sums (Orta nokta ve yamuk toplamları)
$f$ fonksiyonunun $[a, b]$ aralığında $n$ şeritle **orta nokta toplamı** şudur:
$$ M_n = \Delta x \big(f(m_1) + f(m_2) + \dots + f(m_n)\big) = \Delta x \sum_{k=1}^{n} f(m_k). $$
**Yamuk toplamı** her şeridi, $(x_{k-1}, f(x_{k-1}))$ noktasından $(x_k, f(x_k))$ noktasına giden kirişin altındaki yamukla değiştirir:
$$ T_n = \sum_{k=1}^{n} \frac{f(x_{k-1}) + f(x_k)}{2}\,\Delta x. $$
:::

@fig:are-midpoint orta nokta toplamını, @fig:are-trapezoid yamuk toplamını gösterir. Orta nokta toplamında, ortanın bir yanında dışarı taşan parça, öbür yandaki boşluğu hemen hemen doldurur. Yamuk toplamında kirişler eğriye, dikdörtgenlerin düz üst kenarlarından çok daha yakın durur.

::: figure fig:are-midpoint {fig=s24-are-midpoint width=0.42}
$x^2$ fonksiyonunun $[0, 1]$ aralığında dört şeritle orta nokta toplamı. Her dikdörtgenin yüksekliği, eğrinin şeridin ortasındaki noktadaki yüksekliğidir. Her noktanın solunda dikdörtgen eğrinin üstüne taşar, sağında ise bir boşluk bırakır.
:::

::: figure fig:are-trapezoid {fig=s24-are-trapezoid width=0.42}
$x^2$ fonksiyonunun $[0, 1]$ aralığında dört şeritle yamuk toplamı. Kirişler eğrinin $0, \frac14, \frac12, \frac34, 1$ noktalarındaki noktalarını birleştirir ve kirişlerin altındaki bölge dört yamuğa ayrılır.
:::

Bir yamuğun alanı, paralel kenarlarının ortalaması çarpı genişliğidir. $T_n$ toplamının terimleri de böyle bulunur. $0 < k < n$ için her uç değeri $f(x_k)$ iki komşu yamuğa aittir. $f(a)$ ve $f(b)$ ise birer yamuğa aittir. Terimleri toplarsak şunu buluruz:
$$ T_n = \Delta x\left(\tfrac12 f(x_0) + f(x_1) + f(x_2) + \dots + f(x_{n-1}) + \tfrac12 f(x_n)\right) = \frac{L_n + R_n}{2}. $$
Son biçim, yamuk toplamının sol ve sağ toplamların ortalaması olduğunu söyler. $L_n$ ve $R_n$ elimizde varsa $T_n$'yi hiç emek harcamadan elde ederiz.

::: pitfall pit:are-trapezoid-ends (Uçlar yarım sayılır)
Yamuk toplamında $f(a)$ ve $f(b)$ uç değerlerinin ağırlığı $\frac12$, diğerlerinin ağırlığı 1'dir. Uçlarda da 1 ağırlığı kullanırsanız toplam $\frac{f(a) + f(b)}{2}\,\Delta x$ kadar büyük çıkar. Ayrıca $M_n$, $L_n$ ile $R_n$'nin ortalaması değildir: ikisinin de kullanmadığı orta noktalardaki değerleri kullanır.
:::

::: example ex:are-four-sums (Parabol için dört toplam)
$x^2$ fonksiyonu için $[0, 1]$ aralığında $n = 4$ alırsak orta noktalar $\frac18, \frac38, \frac58, \frac78$ olur, dolayısıyla şu değerler bulunur:
$$ M_4 = \frac14 \cdot \frac{1 + 9 + 25 + 49}{64} = \frac{84}{256} = \frac{21}{64} = 0.328\,125, \qquad T_4 = \frac{L_4 + R_4}{2} = \frac{22}{64} = 0.343\,75. $$
Alan $\frac13 = 0.333\,33\ldots$ değerindedir. Hatalar $L_4$ için $0.115$, $R_4$ için $0.135$, $T_4$ için $0.0104$ ve $M_4$ için $0.0052$'dir. Yeni toplamlar, eskiler gibi fonksiyonun dört değerini kullanır ve on kattan fazla daha doğrudur.
:::

## Parabol için tam hatalar

$[0, 1]$ aralığında $x^2$ için iki yeni toplamı her $n$ için hesaplayabilir ve hataların nasıl küçüldüğünü görebiliriz.

::: proposition prop:are-parabola-errors (Parabol için hatalar)
$[0, 1]$ aralığında $f(x) = x^2$ ve her $n$ için şu eşitlikler geçerlidir:
$$ T_n = \frac13 + \frac{1}{6n^2} \qquad \text{ve} \qquad M_n = \frac13 - \frac{1}{12n^2}. $$
:::

::: proof
@thm:are-powers ispatında $b = 1$ alırsak $L_n = \frac{(n - 1)(2n - 1)}{6n^2}$ ve $R_n = \frac{(n + 1)(2n + 1)}{6n^2}$ olur. Buradan şu bulunur:
$$ T_n = \frac{L_n + R_n}{2} = \frac{(2n^2 - 3n + 1) + (2n^2 + 3n + 1)}{12n^2} = \frac{4n^2 + 2}{12n^2} = \frac13 + \frac{1}{6n^2}. $$
Orta noktalar $m_k = \frac{2k - 1}{2n}$ olduğundan $M_n = \frac{1}{n} \sum_{k=1}^{n} \frac{(2k - 1)^2}{4n^2}$ olur. İlk $n$ tek sayının karelerinin toplamı, $(2n)^2$'ye kadar bütün karelerin toplamından çift karelerin, yani $4 \cdot 1^2, 4 \cdot 2^2, \dots, 4n^2$ terimlerinin çıkarılmasıyla bulunur. @thm:sqc-squares gereğince şu eşitlik geçerlidir:
$$ \sum_{k=1}^{n} (2k - 1)^2 = \frac{2n(2n + 1)(4n + 1)}{6} - 4 \cdot \frac{n(n + 1)(2n + 1)}{6} = \frac{2n(2n + 1)(2n - 1)}{6} = \frac{4n^3 - n}{3}. $$
Böylece $M_n = \frac{4n^3 - n}{12n^3} = \frac13 - \frac{1}{12n^2}$ bulunur.
:::

Yeni toplamların hataları $\frac1n$ gibi değil, $\frac{1}{n^2}$ gibi küçülür. Şerit sayısını iki katına çıkarırsanız hata dörtte bire düşer. On katına çıkarırsanız hata yüzde birine iner. $0.001$'den küçük bir hata için yamuk toplamı $\frac{1}{6n^2} < 0.001$ ister, yani $n \ge 13$ gerekir. Orta nokta toplamı için $n \ge 10$ gerekir. Sol toplam için hata sınırı $n = 1000$ istiyordu; gerçekte $n = 500$ yeter.

Formüllerde daha fazlası var. Yamuk hatası, orta nokta hatasının iki katıdır ve işareti terstir. Bu yüzden $\frac{2M_n + T_n}{3}$ karışımının hatası $\frac{2}{3}\left(-\frac{1}{12n^2}\right) + \frac13 \cdot \frac{1}{6n^2} = 0$ olur: her $n$ için tam olarak $\frac13$ verir. Bu karışıma *Simpson kuralı* denir ve @exr:are-simpson onun her üçüncü dereceden polinom için tam sonuç verdiğini gösterir.

## Düz doğrular ve eğri grafikler

Yeni toplamlar neden bu kadar iyidir? Grafiğin düz bir parçasında hiç hata yapmazlar.

::: proposition prop:are-lines (Düz doğru için hata yoktur)
$f(x) = px + q$ olsun ve $[a, b]$ aralığında $f \ge 0$ olsun. O zaman her $n$ için $M_n = T_n = A$ olur.
:::

::: proof
Düz bir doğrunun altında her şerit bir yamuktur, dolayısıyla alanı $T_n$ toplamının $\frac{f(x_{k-1}) + f(x_k)}{2}\,\Delta x$ terimidir. Toplarsak $T_n = A$ bulunur. Düz bir doğru için ortadaki yükseklik, uçlardaki yüksekliklerin ortalamasıdır: $f(m_k) = p \cdot \frac{x_{k-1} + x_k}{2} + q = \frac{f(x_{k-1}) + f(x_k)}{2}$. Böylece $M_n$ toplamının her terimi $T_n$ toplamının terimine eşittir ve $M_n = T_n$ olur.
:::

Düzgün bir grafik kısa bir parçada neredeyse düz görünür, bu yüzden yeni toplamlar her şeritte yalnızca küçük bir hata yapar. Sol ve sağ toplamlar ise düz bir doğruda bile hata yapar. Her şeritte hataları, tabanı $\Delta x$ ve yüksekliği $f(x_k) - f(x_{k-1})$ olan bir üçgendir ve bu yüksekliklerin toplamı $f(b) - f(a)$ eder. Toplam hata yaklaşık $\frac12\big(f(b) - f(a)\big)\Delta x$ olur ve $\frac1n$ gibi küçülür. $M_n$ ve $T_n$ hataları yalnızca grafiğin eğriliğinden gelir ve bir $\Delta x$ çarpanı kadar daha küçüktür.

Eğrilik, hatanın işaretini de belirler. $x^2$ ve $\frac1x$ grafikleri bir kâse gibi yukarı doğru eğrilir. O zaman kirişler grafiğin üstünde kalır ve $T_n$ fazla çıkar. $M_n$ ise eksik çıkar: orta nokta dikdörtgeninin alanı, grafiğe ortada değen doğrunun altındaki yamuğun alanına eşittir ve bu doğru bir kâsenin altında kalır. Bu yüzden böyle grafikler için $M_n \le A \le T_n$ olur. $\sqrt x$ gibi aşağı doğru eğrilen bir grafikte sıra tersine döner.

::: example ex:are-ln-errors ($\ln 2$ için daha iyi toplamlar)
$[1, 2]$ aralığında $\frac1x$ için $n = 4$ alırsak hatalar sol toplam için $0.066$, yamuk toplamı için $0.0039$ ve orta nokta toplamı için $0.0019$'dur. $n = 8$ için bunlar $0.032$, $0.000\,98$ ve $0.000\,49$ olur. Sol hata yarıya iner, öbür ikisi dörtte bire düşer. $M_{10} = 0.692\,835$ toplamı $\ln 2$ değerini üç ondalık basamağa kadar verir. Sol toplam ancak $n = 709$'dan itibaren 0.693 verir.
:::

@fig:are-errors, $n = 1, \dots, 12$ için üç hatayı çizer. Sol toplamlar eksene çok yavaş yaklaşır, öbür ikisi birkaç adımda eksene ulaşır.

::: figure fig:are-errors {fig=s24-are-errors width=0.8}
$\frac1x$ eğrisinin altında 1'den 2'ye kadar kalan $\ln 2$ alanı için sol, yamuk ve orta nokta toplamlarının hataları, şerit sayısı $n$'ye karşı. Sol hatalar $\frac{1}{4n}$ gibi, öbür ikisi $\frac{1}{16n^2}$ ve $\frac{1}{32n^2}$ gibi küçülür.
:::

::: check chk:are-midpoint-trapezoid
1. $[0, 2]$ aralığında $f(x) = x^3$ için $M_2$ ve $T_2$ değerlerini hesaplayın ve 4 olan alanla karşılaştırın.
2. Bir tablo $f(0) = 3$, $f(1) = 5$, $f(2) = 6$, $f(3) = 6$, $f(4) = 4$ değerlerini veriyor. $[0, 4]$ aralığında $T_4$ değerini hesaplayın.
3. @prop:are-parabola-errors sonucunu kullanarak, $[0, 1]$ aralığında $x^2$ için $M_n$ değerinin $\frac13$'ten farkının en fazla $10^{-6}$ olduğu en küçük $n$ sayısını bulun.
4. $[0, 5]$ aralığında $f(x) = 2x + 1$ için bir şeritli orta nokta toplamı neden zaten alanın tam değeridir? Hesaplayın.
:::
