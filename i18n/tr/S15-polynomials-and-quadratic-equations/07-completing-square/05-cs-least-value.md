---
title: Tam kareye tamamlanmış biçimden ne okunur?
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/05-cs-least-value.md
source_hash: "0e0be361"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tam kareye tamamlanmış biçim yalnızca denklem çözmekle kalmaz. İkinci dereceden bir polinomun ne kadar küçük ya da ne kadar büyük olabileceğini ve bunun nerede olduğunu hemen gösterir.

## En küçük değer

$p(x) = x^2 - 6x + 11$ [[quadratic-polynomial|ikinci dereceden polinomunu]] alın. Tam kareye tamamlayın:
$$ p(x) = (x - 3)^2 + 2. $$
Bir kare hiçbir zaman negatif olmaz, bu yüzden $(x - 3)^2 \ge 0$ ve her $x$ için $p(x) \ge 2$ olur. $x = 3$ için kare 0'dır ve $p(3) = 2$ olur. Diğer her $x$ için kare pozitiftir ve $p(x) > 2$ olur. Yani 2, $p$'nin en küçük değeridir ve $p$ bu değeri yalnızca $x = 3$ için alır (@fig:cs-lowest).

::: figure fig:cs-lowest {fig=s15-cs-lowest width=0.75}
$y = x^2 - 6x + 11 = (x - 3)^2 + 2$ fonksiyonunun grafiği. En alçak nokta $(3, 2)$ noktasıdır. 3'e aynı uzaklıktaki noktaların yüksekliği aynıdır: $p(2) = p(4) = 3$ ve $p(1) = p(5) = 6$.
:::

Başta verilen $x^2 - 6x + 11$ biçimi bunu göstermez. Bir değer tablosu bunu sezdirir ama tabloda yalnızca birkaç değer vardır. Tam kareye tamamlanmış biçim bunu bütün $x$ değerleri için aynı anda ispatlar. Grafiğin en alçak noktası $(3, 2)$ noktasıdır.

::: proposition prop:cs-least (En küçük ve en büyük değerler)
$a \ne 0$ olsun ve $p(x) = a(x - h)^2 + k$ olsun.

1. $a > 0$ ise her $x$ için $p(x) \ge k$ olur ve eşitlik ancak ve ancak $x = h$ ise sağlanır.
2. $a < 0$ ise her $x$ için $p(x) \le k$ olur ve eşitlik ancak ve ancak $x = h$ ise sağlanır.
:::

::: proof
Her $x$ için $(x - h)^2 \ge 0$ olur ve eşitlik ancak ve ancak $x = h$ ise sağlanır (bir kare yalnızca tabanı 0 iken 0'dır).

$a > 0$ ise $a$ ile çarpın: $a(x - h)^2 \ge 0$ ve eşitlik ancak ve ancak $x = h$ ise sağlanır. $k$ ekleyin: $p(x) \ge k$ ve eşitlik ancak ve ancak $x = h$ ise sağlanır.

$a < 0$ ise $a$ ile çarpmak eşitsizliğin yönünü çevirir: $a(x - h)^2 \le 0$ ve eşitlik ancak ve ancak $x = h$ ise sağlanır. $k$ ekleyin: $p(x) \le k$ ve eşitlik ancak ve ancak $x = h$ ise sağlanır.
:::

@prop:cs-general-form ile, ikinci dereceden her $ax^2 + bx + c$ polinomunun $h = -\frac{b}{2a}$ ve $k = c - \frac{b^2}{4a}$ olan bir tam kareye tamamlanmış biçimi vardır. Bu yüzden $a > 0$ iken polinomun $x = h$ noktasında alınan bir en küçük değeri $k$ vardır. $a < 0$ iken yine $x = h$ noktasında alınan bir en büyük değeri $k$ vardır. Bölüm 10 bu değerleri ve kullanımlarını ayrıntılı inceler. Burada birkaç ilk örneğe bakıyoruz.

::: example ex:cs-least
(a) $x^2 + 8x + 20 = (x + 4)^2 + 4$. En küçük değer 4'tür ve $x = -4$ için alınır.

(b) $2x^2 - 4x + 7 = 2(x - 1)^2 + 5$. En küçük değer 5'tir ve $x = 1$ için alınır.

(c) $-x^2 + 6x - 4 = -(x - 3)^2 + 5$. Burada $a = -1 < 0$ olduğu için en büyük değer 5'tir ve $x = 3$ için alınır. En küçük değer yoktur: $x$ büyüdükçe değerler, söyleyeceğimiz her sayının altına düşer.

(d) $x^2 - 3x + 1 = \left(x - \frac{3}{2}\right)^2 - \frac{5}{4}$. En küçük değer $-\frac{5}{4}$'tür ve $x = \frac{3}{2}$ için alınır.
:::

::: pitfall pit:cs-sign-h
$(x - 3)^2 + 2$ ifadesinde en küçük değer, parantezin 0 olduğu $x = 3$ için alınır. $x = -3$ için alınmaz: orada $(-6)^2 + 2 = 38$ olur. $(x + 4)^2 + 4$ ifadesinde parantez $x = -4$ için 0'dır. Parantezin nerede 0 olduğunu sorun ve işareti parantezden okumayın.
:::

## Hep pozitif

Pozitif bir en küçük değeri olan polinom her $x$ için pozitiftir. Bu yüzden tam kareye tamamlanmış biçim eşitsizlikleri ispatlar.

::: example ex:cs-positive
Her $x$ sayısı için $x^2 + 4x + 7 > 0$ olduğunu gösterin.

$x^2 + 4x + 7 = (x + 2)^2 + 3 \ge 3 > 0$.
:::

Aynı gerekçe $x^2 + 4x + 7 = 0$ denkleminin çözümü olmadığını gösterir. Aynı biçimde, her $x$ için $x^2 + x + 1 = \left(x + \frac{1}{2}\right)^2 + \frac{3}{4} > 0$ olur. Bölüm 5 bu polinomun tam sayılarla çarpanlarına ayrılmadığını ispatlamıştı. Tam kareye tamamlanmış biçim daha fazlasını gösterir. Polinom hiçbir zaman 0 olmaz, bu yüzden hiçbir $r$ sayısı için $x - r$ çarpanı yoktur: böyle bir çarpan polinomun değerini $x = r$ için 0 yapardı.

## Simetri

$p(x) = (x - 3)^2 + 2$ polinomunun, 3'e aynı $t$ uzaklığındaki iki noktadaki değerlerine bakın:
$$ p(3 + t) = t^2 + 2 \quad\text{ve}\quad p(3 - t) = (-t)^2 + 2 = t^2 + 2. $$
Bunlar eşittir. Yani $p$'nin değerleri 3'ün iki yanında simetrik olarak tekrar eder: $p(2) = p(4) = 3$ ve $p(1) = p(5) = 6$ (@fig:cs-lowest). Genel olarak, $p(x) = a(x - h)^2 + k$ ise her $t$ için $p(h + t) = p(h - t)$ olur. Grafik, $x = h$ düşey doğrusuna göre simetriktir. Bölüm 9 bu doğruya simetri ekseni der.

Simetri, $h$'yi bulmanın hızlı bir yolunu verir. $p$ polinomu iki sayıda aynı değeri alıyorsa $h$ bu iki sayının aritmetik ortalamasıdır. Örneğin $x^2 - 4x - 12$ polinomu, kökleri olan $6$ ve $-2$ sayılarının ikisinde de 0 değerini alır, bu yüzden $h = \frac{6 + (-2)}{2} = 2$ olur. Gerçekten de $x^2 - 4x - 12 = (x - 2)^2 - 16$.

## Toplamı verilen iki sayı

Toplamı 10 olan hangi iki sayının çarpımı en büyüktür? Bunlara $x$ ve $10 - x$ deyin. Çarpımları
$$ x(10 - x) = -x^2 + 10x = -\left(x^2 - 10x\right) = -\left[(x - 5)^2 - 25\right] = 25 - (x - 5)^2. $$
Yani çarpım en fazla 25'tir ve ancak ve ancak $x = 5$ ise 25 olur. En iyi seçim $5$ ve $5$'tir.

Dikdörtgenlerle söylersek: çevre uzunluğu 20 m olan bütün dikdörtgenler arasında, kenarı 5 m olan kare en büyük alana sahiptir (@fig:cs-product). $x$ ve $10 - x$ kenarlarının toplamı 10'dur ve alan $25 - (x - 5)^2$ olur. $x$ kenarı 5'ten uzaklaştıkça alan küçülür.

::: figure fig:cs-product {fig=s15-cs-product width=0.9}
Çevre uzunluğu 20 m olan üç dikdörtgen. (a) $2 \times 8$, alan 16. (b) $4 \times 6$, alan 24. (c) $5 \times 5$, alan 25. Alan $25 - (x - 5)^2$ olur; burada $x$ bir kenardır.
:::

Bölüm 4 aynı sonucun başka bir ispatını vermişti: $a^2 + b^2 \ge 2ab$ (@prop:sp-square-nonneg-sum). İki ispat da aynı bilgiye dayanır: bir kare hiçbir zaman negatif olmaz.

## İki harfle tam kareye tamamlama

Yöntem iki harfle de işe yarar. $x$ için ve $y$ için ayrı ayrı tam kareye tamamlayın.

::: example ex:cs-two-letters
$q = x^2 + y^2 - 2x + 4y + 7$ ifadesinin en küçük değerini ve $q$'nun bu değeri aldığı $x$ ve $y$ sayılarını bulun.

Terimleri gruplayın: $q = \left(x^2 - 2x\right) + \left(y^2 + 4y\right) + 7$. Her kareyi tamamlayın:
$$ q = (x - 1)^2 - 1 + (y + 2)^2 - 4 + 7 = (x - 1)^2 + (y + 2)^2 + 2. $$
İki kare de en az 0'dır, bu yüzden $q \ge 2$ olur. Eşitlik için iki karenin de 0 olması gerekir, yani $x = 1$ ve $y = -2$. En küçük değer 2'dir.
:::

Kareler toplamı yalnızca her kare 0 iken 0'dır. Bu yüzden $(x - 1)^2 + (y + 2)^2 = 0$ olan $x^2 + y^2 - 2x + 4y + 5 = 0$ denkleminin tek bir çözümü vardır: $x = 1$, $y = -2$. İki bilinmeyenli bir denklemin genellikle çok sayıda çözümü olur. Bunun yalnızca bir tane vardır.

::: check chk:cs-least-value
1. $x^2 - 10x + 30$ ifadesinin en küçük değerini ve bu değerin alındığı $x$'i bulun.
2. $-2x^2 + 8x + 1$ ifadesinin en büyük değerini bulun.
3. Her $x$ için $x^2 - 6x + 10 > 0$ olduğunu gösterin.
4. $p(x) = x^2 + bx + c$ polinomu için $p(1) = p(9)$ olsun. $b$'yi bulun.
:::
