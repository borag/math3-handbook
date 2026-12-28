---
title: "Fonksiyon bir makinedir"
source: content/S17-functions-and-graphs/01-function-machine/01-dom-machine.md
source_hash: "2c6a8536"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir makine bir sayı alır, onu iki katına çıkarır ve 3 ekler. 5'i koyarsanız 13 çıkar. $-2$'yi koyarsanız $-1$ çıkar. Makine hiç duraksamaz: içeri giren her sayı için tek bir sayı çıkar. Bu kısımda bu fikri kesin hâle getiriyoruz.

## Girdiler ve çıktılar

Bu türden bir kural birçok yerde karşımıza çıkar. Bir dükkân kalemleri tanesi 20 liradan satar, bu yüzden her kalem sayısının bir fiyatı vardır. Bir pencerenin yanındaki termometre her saatte bir sıcaklık verir. Bir sınıf listesi her öğrenci için bir doğum ayı verir. Her durumda bir girdi kümesi vardır ve her girdinin tek bir çıktısı vardır. Bu türden kurallar **fonksiyon**lardır.

::: definition def:dom-function (Fonksiyon)
$A$ ve $B$ iki küme olsun. $A$'dan $B$'ye bir $f$ fonksiyonu, $A$'nın her $x$ elemanını $B$'nin bir ve yalnız bir elemanıyla eşleyen bir kuraldır. Bu eleman $f$'nin $x$'teki çıktısıdır ve onu $f(x)$ diye yazarız. “$f$, $A$'dan $B$'ye bir fonksiyondur” cümlesini $f \colon A \to B$ diye yazarız.
:::

$A$ kümesi $f$'nin **tanım kümesi**dir: izin verilen girdilerin kümesi. $B$ kümesi $f$'nin **değer kümesi**dir: çıktıların içinde bulunması gereken küme. Çıktıların $B$'yi doldurması gerekmez. Gerçekten ortaya çıkan çıktıların kümesinin ayrı bir adı vardır.

::: definition def:dom-range (Görüntü kümesi)
$f \colon A \to B$ bir fonksiyon olsun. $f$'nin **görüntü kümesi**, $A$'daki $x$ değerleri için bütün $f(x)$ çıktılarının kümesidir. Yani tanım kümesinde en az bir $x$ için $y = f(x)$ oluyorsa $y$ sayısı görüntü kümesindedir.
:::

Her çıktı değer kümesinin içindedir, bu yüzden görüntü kümesi değer kümesinin bir alt kümesidir. Değer kümesinin tamamı da olabilir, daha küçük bir küme de.

::: example ex:dom-temperature
Bir öğrenci bir günün beş saatinde bir termometreyi okuyor.

| saat | 6 | 9 | 12 | 15 | 18 |
|---|---|---|---|---|---|
| sıcaklık (°C) | 14 | 19 | 25 | 24 | 18 |

Tablo bir $T$ fonksiyonudur. Tanım kümesi $\{6, 9, 12, 15, 18\}$ kümesidir ve $T(12) = 25$. Değer kümesi olarak bütün gerçek sayıları alabiliriz, çünkü bir sıcaklık gerçek sayıdır. Görüntü kümesi, tablodaki beş sıcaklığın kümesi olan $\{14, 18, 19, 24, 25\}$ kümesidir. @fig:dom-temperature fonksiyonu beş nokta olarak gösteriyor.
:::

::: figure fig:dom-temperature {fig=s17-dom-temperature width=0.8}
@ex:dom-temperature içindeki $T$ fonksiyonu, (saat, sıcaklık) biçiminde beş nokta olarak. Düşey eksendeki işaretler görüntü kümesini gösterir: ortaya çıkan beş sıcaklık.
:::

Bir fonksiyonun kuralı bir formül, bir tablo, bir grafik ya da bir cümle olabilir. Önemli olan tanımın koşuludur: her girdi için bir çıktı. Kısmın başındaki makine, tanım kümesi ve değer kümesi bütün gerçek sayılar olan ve kuralı $f(x) = 2x + 3$ olan $f$ fonksiyonudur. Yani $f(5) = 13$ ve $f(-2) = -1$.

## Birçok girdi, bir çıktı

Bir fonksiyon iki farklı girdiye aynı çıktıyı verebilir. Tanım bunu yasaklamaz. Tanımın yasakladığı şey, bir girdi için iki çıktı ve çıktısı olmayan bir girdidir.

::: example ex:dom-arrows
$A = \{1, 2, 3, 4\}$ ve $B = \{0, 1, 2, 3\}$ olsun. $A$'daki $x$ için $f(x)$, $x^2$'nin 4'e bölümünden kalan olsun. Kareler 1, 4, 9 ve 16'dır, bu yüzden
$$ f(1) = 1, \quad f(2) = 0, \quad f(3) = 1, \quad f(4) = 0. $$
Her girdinin tek bir çıktısı vardır, bu yüzden $f$ bir fonksiyondur. İki girdi 1'i, iki girdi 0'ı verir. Görüntü kümesi $\{0, 1\}$'dir ve bu, $B$ değer kümesinden daha küçük bir kümedir. @fig:dom-arrows içindeki (a) resmi $f$'yi oklarla gösteriyor.
:::

::: figure fig:dom-arrows {fig=s17-dom-arrows width=1}
$A = \{1, 2, 3, 4\}$ kümesinden $B = \{0, 1, 2, 3\}$ kümesine ok diyagramları. (a) @ex:dom-arrows içindeki fonksiyon: $A$'nın her elemanından bir ok çıkar ve oklar 0'da ve 1'de buluşur. (b) 3 elemanından iki ok çıkar: bu bir fonksiyon değildir. (c) 4 elemanından hiç ok çıkmaz: bu, $A$'dan $B$'ye bir fonksiyon değildir.
:::

Bir ok diyagramında bu sınama kolayca görülür. Kural, ancak ve ancak $A$'nın her elemanından bir ve yalnızca bir ok çıkıyorsa $A$'dan $B$'ye bir fonksiyondur. $B$'nin bir elemanına istenen sayıda ok ulaşabilir, hiç ok ulaşmaması da mümkündür.

::: example ex:dom-not-function
(a) Her $x \ge 0$ sayısını “karesi $x$ olan bir sayı” ile eşleyin. Bu bir fonksiyon değildir. 4 girdisi için böyle iki sayı vardır, $2$ ve $-2$, ve kural hangisinin alınacağını söylemez. Negatif olmayanı alırsak $x \mapsto \sqrt{x}$ fonksiyonunu elde ederiz ve $\sqrt{4} = 2$ olur.

(b) Yılın her ayına “sınıftan o ayda doğmuş bir öğrenci” verin. Bu da bir fonksiyon değildir. Bir ayda böyle bir öğrenci olmayabilir, bir ayda da üç öğrenci olabilir.

(c) Sınıfın her öğrencisine doğum ayını verin. Bu, öğrenciler kümesinden on iki ay kümesine bir fonksiyondur. Birçok öğrenci aynı ayı paylaşabilir.
:::

\(a) içindeki $x \mapsto \sqrt{x}$ oku, bir fonksiyonu kuralıyla adlandırmanın kısa bir yoludur: “$x$, $\sqrt{x}$'e gider”. Yani $f \colon \mathbb{R} \to \mathbb{R}$, $x \mapsto 2x + 3$ baştaki makinedir. Burada $\mathbb{R}$ bütün gerçek sayıların kümesidir.

::: pitfall pit:dom-one-output (Koşul: her girdiye tek çıktı. Tersi gerekmez)
Bazı öğrenciler bir fonksiyonun farklı girdilere farklı çıktılar vermesi gerektiğini düşünür. Gerekmez. $x \mapsto x^2$ kuralı hem 3'e hem $-3$'e 9 çıktısını verir ve bir fonksiyondur. Koşul girdiler üzerindedir: her girdinin tek bir çıktısı vardır. Bölüm 6, farklı girdilere her zaman farklı çıktılar veren fonksiyonları inceler.
:::

## Görüntü kümesi değer kümesinden küçük olabilir

Değer kümesi, fonksiyona ad verirken yaptığımız bir seçimdir. Görüntü kümesi ise fonksiyon hakkında bir gerçektir. Onu bulmamız gerekir.

::: example ex:dom-range-squares
$g$, tam sayılardan tam sayılara giden ve $g(n) = n^2$ olan fonksiyon olsun. Değer kümesi bütün tam sayıların kümesidir. Görüntü kümesi, tam kareler kümesi olan $\{0, 1, 4, 9, 16, \dots\}$ kümesidir. 2 sayısı değer kümesindedir ama görüntü kümesinde değildir, çünkü hiçbir tam sayının karesi 2 değildir.
:::

$f(x) = 2x + 3$ makinesinde görüntü kümesi değer kümesinin tamamıdır.

::: proposition prop:dom-linear-range (Doğrusal bir kuralın görüntü kümesi)
$m \ne 0$ ve $c$ birer sayı olsun ve $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = mx + c$ fonksiyonu olsun. O zaman $f$'nin görüntü kümesi bütün gerçek sayıların kümesi olan $\mathbb{R}$'dir.
:::

::: proof
Görüntü kümesi $\mathbb{R}$ değer kümesinin bir alt kümesidir. Bu yüzden her $y$ gerçek sayısının görüntü kümesinde olduğunu göstermeliyiz. $y$ bir gerçek sayı olsun. $mx + c = y$ olan bir $x$ girdisi arıyoruz. $m \ne 0$ olduğundan $x = \frac{y - c}{m}$ sayısı vardır ve
$$ f(x) = m \cdot \frac{y - c}{m} + c = (y - c) + c = y. $$
Demek ki $y$, $f$'nin bir çıktısıdır ve $y$ görüntü kümesindedir.
:::

İspat, bu bölümün tamamında kullandığımız bir yöntemi gösteriyor. $y$'nin görüntü kümesinde olup olmadığına karar vermek için $f(x) = y$ denklemini $x$ için çözün. Bir çözüm tanım kümesindeyse $y$ görüntü kümesindedir. Kısım 5 bu yöntemi daha zor kurallar için kullanır.

::: pitfall pit:dom-range-codomain (Görüntü kümesi ve değer kümesi)
Değer kümesini görüntü kümesi sanmayın. Tam sayılar üzerinde $g(n) = n^2$ için hem $2$ hem $-1$ değer kümesindedir ve hiçbiri bir çıktı değildir. Görüntü kümesi, ortaya çıkan çıktıların kümesidir.
:::

## İki fonksiyon ne zaman eşittir?

İki makine farklı biçimlerde yapılmış olsa da aynı işi yapabilir.

::: definition def:dom-equal (Eşit fonksiyonlar)
$f$ ve $g$ fonksiyonlarının tanım kümeleri aynıysa, değer kümeleri aynıysa ve tanım kümesindeki her $x$ için $f(x) = g(x)$ ise bu iki fonksiyon eşittir.
:::

::: example ex:dom-equal
(a) $f(x) = (x + 1)^2 - x^2$ ve $g(x) = 2x + 1$ olsun, ikisi de $\mathbb{R}$'den $\mathbb{R}$'ye. Kurallar farklı görünüyor. Ama her $x$ için $(x + 1)^2 - x^2 = x^2 + 2x + 1 - x^2 = 2x + 1$ olur. Demek ki $f = g$.

(b) Her gerçek $x$ için $f(x) = x$ olsun ve $x \ge 0$ olan gerçek sayılar için $h(x) = x$ olsun. Kurallar aynıdır ama tanım kümeleri aynı değildir. Bu yüzden $f$ ve $h$ farklı fonksiyonlardır. Örneğin $f(-1) = -1$ iken $h(-1)$ yoktur.
:::

Yani bir fonksiyon, formülünden daha fazlasıdır. Fonksiyon, formül ile tanım kümesinin birlikte oluşturduğu bütündür. Bu, bazı formüllerin yalnızca bazı girdilere izin verdiği Kısım 4'te ve bir tanım kümesini bilerek daralttığımız Bölüm 6'da önem taşır.

::: check chk:dom-machine
1. Bir makine bir sayı alır, 4 çıkarır ve sonucu 3 ile çarpar. Kuralını bir formül olarak yazın. 0 ve $-1$ için çıktıları ve 0'ı veren girdiyi bulun.
2. $A = \{1, 2, 3\}$ kümesinden $B = \{1, 2\}$ kümesine giden ok diyagramlarından hangileri fonksiyon gösterir? (a) $1 \to 1$, $2 \to 1$, $3 \to 1$ (b) $1 \to 1$, $1 \to 2$, $2 \to 2$, $3 \to 1$ (c) $1 \to 2$, $3 \to 1$.
3. $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = 5 - 2x$ için çıktısı 11 olan girdiyi bulun. Her gerçek sayı neden görüntü kümesindedir?
4. İkisi de $\mathbb{R}$'den $\mathbb{R}$'ye olan $f(x) = (x - 1)(x + 1) + 1$ ve $g(x) = x^2$ eşit fonksiyonlar mıdır?
:::
