---
title: "Bir eğrinin altındaki dikdörtgenler"
source: content/S24-precalculus/10-area-rectangles/01-are-rectangles.md
source_hash: "a548b9f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dikdörtgenlerin, üçgenlerin ve yamukların alanlarını, bir de bunlara ayrılabilen her şeklin alanını biliyoruz. Kenarı eğri olan bir bölge böyle parçalara ayrılamaz. Ama ince şeritlere ayrılabilir ve bir eğrinin altındaki ince bir şerit hemen hemen bir dikdörtgene benzer. Bu kısım bu gözlemi, alanı içine alan iki sayıya dönüştürüyor.

## Şeritler ve toplamlar

$f$, $[a, b]$ aralığında $f(x) \ge 0$ olan bir fonksiyon olsun. $f$'nin altındaki bölge, $a \le x \le b$ ve $0 \le y \le f(x)$ koşullarını sağlayan $(x, y)$ noktalarının kümesidir. Bölgeyi üstte grafik, altta $x$ ekseni, yanlarda da $x = a$ ve $x = b$ düşey doğruları sınırlar. Bölgenin bir $A$ alanı olduğunu, S3'teki iki kuralla birlikte kabul ediyoruz. Başka bir bölgenin içindeki bölgenin alanı daha büyük olamaz. Bir bölge parçalara ayrıldığında parçaların alanlarının toplamı bütünün alanına eşittir.

$[a, b]$ aralığını eşit genişlikte $n$ parçaya ayırın:
$$ \Delta x = \frac{b - a}{n}. $$
“delta x” diye okunan $\Delta x$ simgesi bir çarpım değil, tek bir addır: $x$'teki küçük bir değişimi gösterir. Bölme noktaları şunlardır:
$$ x_0 = a, \quad x_1 = a + \Delta x, \quad x_2 = a + 2\Delta x, \quad \dots, \quad x_n = a + n\Delta x = b, $$
yani $x_k = a + k\,\Delta x$ olur. Her $[x_{k-1}, x_k]$ parçasının üzerinde bölgenin bir şeridi durur. Şeridi, genişliği $\Delta x$ olan bir dikdörtgenle değiştiririz. Dikdörtgenin yüksekliği, grafiğin parçanın bir ucundaki yüksekliğidir.

::: definition def:are-sums (Sol ve sağ toplamlar)
$f$'nin $[a, b]$ üzerinde $n$ şeritli **sol toplam**ı, yükseklikleri $f$'nin parçaların sol uçlarındaki değerleri olan dikdörtgenlerin alanlarının toplamıdır:
$$ L_n = f(x_0)\,\Delta x + f(x_1)\,\Delta x + \dots + f(x_{n-1})\,\Delta x = \Delta x \sum_{k=0}^{n-1} f(x_k). $$
**Sağ toplam** ise sağ uçları kullanır:
$$ R_n = f(x_1)\,\Delta x + f(x_2)\,\Delta x + \dots + f(x_n)\,\Delta x = \Delta x \sum_{k=1}^{n} f(x_k). $$
:::

İki toplam $f(x_1)\,\Delta x, \dots, f(x_{n-1})\,\Delta x$ terimlerini ortak kullanır. Her uçta bir terim bakımından ayrılırlar: sol toplamda $f(a)\,\Delta x$ vardır, sağ toplamda onun yerine $f(b)\,\Delta x$ vardır. Bu yüzden şu eşitlik geçerlidir:
$$ R_n - L_n = \big(f(b) - f(a)\big)\,\Delta x, $$
bunu aşağıda kullanacağız.

::: example ex:are-square-four (Parabolün altında dört şerit)
$[0, 1]$ üzerinde $f(x) = x^2$ ve $n = 4$ alın. Böylece $\Delta x = \frac14$ olur ve noktalar $0, \frac14, \frac12, \frac34, 1$ olur. Yükseklikler $0, \frac{1}{16}, \frac{4}{16}, \frac{9}{16}, 1$ olur. Buna göre
$$ L_4 = \frac14\left(0 + \frac{1}{16} + \frac{4}{16} + \frac{9}{16}\right) = \frac{14}{64} = 0.21875, \qquad R_4 = \frac14\left(\frac{1}{16} + \frac{4}{16} + \frac{9}{16} + \frac{16}{16}\right) = \frac{30}{64} = 0.46875. $$
:::

@fig:are-left-right örneğin iki toplamını gösteriyor. Sol dikdörtgenler eğrinin altında kalır, yani bölgenin içine sığar. Sağ dikdörtgenler eğrinin üstüne taşar, yani hep birlikte bölgeyi örter.

::: figure fig:are-left-right {fig=s24-are-left-right width=0.8}
$[0, 1]$ üzerinde $x^2$'nin dört şeritli sol ve sağ toplamı. Her sol dikdörtgen yüksekliğini şeridin sol ucundan alır ve eğrinin altında kalır. Her sağ dikdörtgen yüksekliğini sağ uçtan alır ve eğrinin üstüne taşar.
:::

## Alan toplamların arasındadır

Örnekteki resim her artan fonksiyon için geçerlidir. $f$, bir $[x_{k-1}, x_k]$ parçasında artansa, parçadaki en küçük değerini sol uçta, en büyük değerini sağ uçta alır.

::: proposition prop:are-between (Toplamlar alanı içine alır)
$f \ge 0$, $[a, b]$ üzerinde artan olsun ve $A$, $f$'nin altında $a$'dan $b$'ye kadar kalan alan olsun. O zaman her $n$ için şu eşitsizlik geçerlidir:
$$ L_n \le A \le R_n. $$
$f \ge 0$ azalansa eşitsizlikler tersine döner: $R_n \le A \le L_n$.
:::

::: proof
$f$ artan olsun. $[x_{k-1}, x_k]$ parçasında her $f(x)$ yüksekliği $f(x_{k-1})$ ile $f(x_k)$ arasındadır. Bu yüzden parça üzerindeki yüksekliği $f(x_{k-1})$ olan dikdörtgen bölgenin şeridinin içinde kalır, yüksekliği $f(x_k)$ olan dikdörtgen ise şeridi kapsar. Alanın birinci kuralına göre şeridin alanı $f(x_{k-1})\,\Delta x$ ile $f(x_k)\,\Delta x$ arasındadır. İkinci kurala göre $A$, $n$ şeridin alanlarının toplamıdır. $n$ eşitsizliği toplamak $L_n \le A \le R_n$ verir. Azalan bir $f$ için en büyük değeri sol uç verir ve aynı akıl yürütme $R_n \le A \le L_n$ sonucunu verir.
:::

$[0, 1]$ üzerinde $x^2$ için örnek $0.21875 \le A \le 0.46875$ sonucunu verir. Bu henüz pek fazla bir şey değildir ama daha çok şerit yardımcı olur. Tablo, daha çok şerit için iki toplamı gösteriyor. Değerler, @sec:are-sums kısmında ispatlayacağımız formüllerden gelir.

| $n$ | $L_n$ | $R_n$ | $R_n - L_n$ |
|---:|---:|---:|---:|
| 4 | 0.21875 | 0.46875 | 0.25 |
| 10 | 0.285 | 0.385 | 0.1 |
| 100 | 0.32835 | 0.33835 | 0.01 |
| 1000 | 0.332\,833\,5 | 0.333\,833\,5 | 0.001 |

Toplamlar iki yandan $0.333$'e yakın bir sayıya doğru yaklaşır. Son sütundaki fark $\frac1n$'dir ve bunu bir sonraki önerme açıklar.

## Toplamlar arasındaki fark

::: proposition prop:are-gap (Sol ve sağ toplam arasındaki fark)
$f$, $[a, b]$ üzerinde artan olsun. O zaman şu eşitlik geçerlidir:
$$ R_n - L_n = \frac{\big(f(b) - f(a)\big)(b - a)}{n}. $$
Bu yüzden $L_n$ ve $R_n$ toplamlarının her biri $A$ alanından en fazla bu kadar farklıdır.
:::

::: proof
Yukarıda gördük ki bütün öteki terimler birbirini götürdüğü için $R_n - L_n = \big(f(b) - f(a)\big)\Delta x$ olur. $\Delta x = \frac{b - a}{n}$ ile bu, formülün kendisidir. @prop:are-between uyarınca $A$, $L_n$ ile $R_n$ arasındadır. Bu yüzden $A$'nın iki toplamdan herhangi birine uzaklığı, iki toplam arasındaki uzaklıktan fazla olamaz.
:::

@fig:are-slivers terimlerin birbirini götürmesini gösteriyor. $R_n - L_n$ farkı, her sol dikdörtgenin üstünde birer tane olan ince dilimlerden oluşur. Hepsini sağa, son şeridin içine kaydırın. Boşluk kalmadan üst üste dizilir ve $f(a)$ yüksekliğinden $f(b)$ yüksekliğine kadar, genişliği $\Delta x$ olan tek bir sütun oluştururlar.

::: figure fig:are-slivers {fig=s24-are-slivers width=0.75}
Solda, $[0, 1]$ üzerinde $x^2$'nin altı şeritli sağ toplamının sol toplamı aştığı dilimler. Sağda, aynı dilimler son şeridin içine kaydırılmış. Genişliği $\frac16$, yüksekliği $f(1) - f(0) = 1$ olan tek bir sütunu doldururlar.
:::

Fark $\frac1n$ gibi küçülür: on kat daha çok şerit, on kat daha küçük bir fark verir. $[0, 1]$ üzerinde $x^2$ için fark, tablonun gösterdiği gibi $\frac1n$'dir. Bu toplamlardan alanı $0.001$ içinde bulmak için $n \ge 1000$ gerekir. Bir hesap tablosu bin sayıyı bir anda toplar ama elle bu yavaştır. @sec:are-midpoint-trapezoid çok daha iyi sonuç veren toplamlar bulur.

::: pitfall pit:are-left-lower (Sol toplam her zaman küçük olan değildir)
Artan bir fonksiyon için sol toplam alandan küçük, sağ toplam alandan büyük kalır. Azalan bir fonksiyon için tersi olur: sol dikdörtgenler eğrinin üstüne taşar. Yukarı aşağı giden bir fonksiyon için, örneğin $[0, \pi]$ üzerinde $\sin x$ için, genel olarak hiçbir toplam bir sınır değildir. O zaman aralığı grafiğin tepesinde ya da dibinde bölün ve fonksiyonun artan ya da azalan olduğu her parçayı ayrı ele alın.
:::

::: check chk:are-rectangles
1. $[0, 2]$ üzerinde $f(x) = x$ için $L_4$ ve $R_4$ değerlerini hesaplayın. Bunları doğrunun altındaki üçgenin alanıyla karşılaştırın.
2. $[0, 2]$ üzerinde $f(x) = 1 + x^3$ için $L_2$ ve $R_2$ değerlerini hesaplayın. Hangisi alandan büyüktür?
3. $[0, 2]$ üzerinde $f(x) = x^3$ için $L_n$ ile $R_n$ arasındaki farkı en fazla $0.01$ yapan şerit sayısı kaçtır?
4. $[1, 3]$ üzerinde $f(x) = \frac{1}{x}$ için $n = 2$ iken hangi toplam daha büyüktür? İkisini de hesaplayın.
:::
