---
title: Kafes yolları ve oy sayımı problemi
source: content/D1-discrete-mathematics/03-binomial/05-lattice-paths.md
source_hash: "908899e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki aday bir seçimde yarışıyor. $A$ adayı 6, $B$ adayı 4 oy alıyor. Oylar rastgele bir sırayla, birer birer sayılıyor. Sayım boyunca $A$'nın önde olma olasılığı nedir? Bu, J. Bertrand'ın 1887'de ortaya attığı **oy sayımı problemi**dir (ballot problem). Cevabı olan $(6 - 4)/(6 + 4) = 1/5$, bir doğrunun bir tarafında kalan kafes yollarının sayılmasından çıkar.

## Kafes yolları

Bölüm 2, $(0, 0)$ noktasından çıkan kafes yollarını E ve N harflerinden oluşan kelimeleriyle saydı. Burada herhangi bir yerden başlayan yollara ve bu yolların noktalarına ihtiyacımız var.

::: definition def:lattice-path (Kafes yolu)
$(a, b)$ ve $(c, d)$, koordinatları tam sayı olan noktalar olsun ve $a \le c$, $b \le d$ olsun. $(a, b)$ noktasından $(c, d)$ noktasına bir **kafes yolu** (lattice path), $P_0 = (a, b), P_1, \dots, P_r = (c, d)$ noktalarından oluşan bir dizidir. Bu dizide her $P_i - P_{i-1}$ adımı ya $(1, 0)$ olan bir E adımıdır ya da $(0, 1)$ olan bir N adımıdır. Bir $P_i$ noktası $L$ doğrusu üzerindeyse yol $L$ doğrusuna değer.
:::

::: lean def:lattice-path
:::

Her adım bir koordinata 1 eklediği için adım sayısı $r = (c - a) + (d - b)$'dir. $(-a, -b)$ kadar bir kaydırma, $(a, b)$ noktasından $(c, d)$ noktasına giden yolları, $(0, 0)$ noktasından $(c - a, d - b)$ noktasına giden yollara birebir ve örten biçimde gönderir. Bu yüzden @prop:sel-lattice-paths gereğince $(a, b)$ noktasından $(c, d)$ noktasına giden kafes yollarının sayısı şudur:
$$ \binom{(c - a) + (d - b)}{c - a} . $$ {#eq:bin-paths-count}
$c < a$ ya da $d < b$ olduğunda böyle bir yol yoktur ve sayıyı 0 alırız.

## Yansıma ilkesi

Bir $t$ tam sayısı ve denklemi $y = x + t$ olan $L$ doğrusunu sabitleyin. $(x, y)$ noktasının $L$'ye göre ayna görüntüsü $\sigma(x, y) = (y - t, x + t)$'dir. $\sigma$'yı iki kez uygulamak noktayı geri verir ve $\sigma$'nın sabit bıraktığı noktalar tam olarak $L$'nin noktalarıdır. Bir nokta, $y - x > t$ ise $L$'nin üstünde, $y - x < t$ ise altındadır ve $\sigma$ iki tarafı birbiriyle değiştirir. Bir E adımının ayna görüntüsü bir N adımıdır, tersi de doğrudur, dolayısıyla $\sigma$ bir kafes yolunu bir kafes yoluna götürür.

::: theorem thm:reflection-principle (Yansıma ilkesi)
$L$, $y = x + t$ doğrusu olsun; $A$ ve $B$, $L$'nin altında kalan, koordinatları tam sayı olan noktalar olsun. $A' = \sigma(A)$, $A$'nın $L$'ye göre ayna görüntüsü olsun. $A$'dan $B$'ye giden ve $L$'ye değen kafes yollarının sayısı, $A'$ noktasından $B$'ye giden bütün kafes yollarının sayısına eşittir.
:::

::: proof
$P_0, \dots, P_r$, $A$'dan $B$'ye giden ve $L$'ye değen bir yol olsun; $P_j$ de bu yolun $L$ üzerindeki ilk noktası olsun. $P_j$'den önceki parçayı ayna görüntüsüyle değiştirin: yeni yol $\sigma(P_0), \dots, \sigma(P_j), P_{j+1}, \dots, P_r$ olur. $\sigma(P_j) = P_j$ olduğundan ve $\sigma$ adımları adımlara götürdüğünden, bu yol $A'$ noktasından $B$'ye giden bir kafes yoludur. Bu fonksiyonu $\Phi$ ile gösterin.

Şimdi $A'$ noktasından $B$'ye giden herhangi bir $Q_0, \dots, Q_r$ kafes yolu alın. Her adım $y - x$ değerini tam olarak 1 değiştirir. Yol $L$'nin üstünde başlar ve altında biter, bu yüzden $y - x$ yolda $t$ değerinden geçer: yol $L$'ye değer. $Q_j$ bu yolun $L$ üzerindeki ilk noktası olsun ve $Q_j$'den önceki parçayı yansıtın. Bu, $A$'dan $B$'ye giden ve $L$'ye değen bir yol verir. Bu fonksiyonu da $\Psi$ ile gösterin.

İlk değme noktasından önceki noktalar $L$ üzerinde değildir ve $\sigma$ onları $L$ dışında tutar. Dolayısıyla $\Phi(P)$ yolunun $L$'ye ilk değdiği nokta yine $P_j$'dir ve $\sigma$ kendi kendini geri aldığından $\Psi(\Phi(P)) = P$ olur. Aynı biçimde $\Phi(\Psi(Q)) = Q$ olur. Böylece $\Phi$ birebir örtendir ve iki kümenin eleman sayısı aynıdır.
:::

::: lean thm:reflection-principle
:::

@fig:reflection içindeki resim bu birebir örten fonksiyonu gösterir. **Yansıma ilkesi** (reflection principle), bir doğruya değmeyen yollar hakkındaki bir soruyu, bütün yolların sayıldığı iki sayımın farkına çevirir ve bütün yolların sayısı @eq:bin-paths-count ile verilir.

::: figure fig:reflection {fig=d1-reflection width=0.85}
$L$: $y = x + 1$ doğrusuyla yansıma ilkesi. $A = (0, 0)$ noktasından $B = (7, 5)$ noktasına giden bir yol $L$'ye ilk kez $P = (1, 2)$ noktasında değer. Yolun $A$'dan $P$'ye kadar olan parçası düz çizgiyle çizilmiştir. Bu parçanın ayna görüntüsü, kesik çizgiyle çizilmiş olarak, $A' = (-1, 1)$ noktasından $P$'ye gider. Yolun geri kalanı ortaktır.
:::

::: corollary cor:bin-paths-below (Köşegenin altında kalan yollar)
$m \ge n \ge 0$ olsun. $(0, 0)$ noktasından $(m, n)$ noktasına giden ve bütün noktaları $y \le x$ koşulunu sağlayan kafes yollarının sayısı şudur:
$$ \binom{m+n}{n} - \binom{m+n}{n-1} = \frac{m - n + 1}{m + 1} \binom{m+n}{n} . $$
:::

::: proof
Koordinatları tam sayı olan bir noktada ancak ve ancak $y \ge x + 1$ ise $y > x$ olur. Böyle bir noktası olan yol, $L$: $y = x + 1$ doğrusuna değer. Bunun nedeni, $y - x$ değerinin başlangıçtaki 0 değerinden 1'er 1'er değişmesidir. Dolayısıyla istediğimiz yollar, bütün yollardan $L$'ye değenlerin çıkarılmasıyla elde edilir. $(0, 0)$ ve $(m, n)$ noktalarının ikisi de $L$'nin altındadır. @thm:reflection-principle gereğince $L$'ye değen yollar, $\sigma(0, 0) = (-1, 1)$ noktasından $(m, n)$ noktasına giden, $m + 1$ tane E adımı ve $n - 1$ tane N adımı olan yollarla eşleşir ve @eq:bin-paths-count bunları $\binom{m+n}{n-1}$ olarak sayar. İkinci biçim için, @eq:bin-factorial-formula gereğince $\binom{m+n}{n-1} = \frac{n}{m+1}\binom{m+n}{n}$ olur.
:::

::: lean cor:bin-paths-below
:::

$m = n$ için bu sonuç, $(0, 0)$ noktasından $(n, n)$ noktasına giden ve köşegenin üstüne hiç çıkmayan yolları sayar: bunlardan $\frac{1}{n+1}\binom{2n}{n}$ tane vardır. Bunlar $1, 1, 2, 5, 14, 42, \dots$ Catalan sayılarıdır; Bölüm 7 bu sayıları konu alır. @exr:bin-catalan-paths alıştırması $n = 3$ için beş yolu listeler.

## Oy sayımı problemi

::: theorem thm:ballot (Oy sayımı teoremi)
$a > b \ge 0$ tam sayılar olsun. Bir seçimde $A$ adayı $a$ oy, $B$ adayı $b$ oy alıyor. Oyların sayılabileceği $\binom{a+b}{a}$ sıranın tam olarak
$$ \frac{a - b}{a + b} \binom{a + b}{a} $$
tanesinde, her oydan sonra $A$ kesin olarak öndedir.
:::

::: proof
Bir sayım sırası, $a$ tane A ve $b$ tane B harfinden oluşan, uzunluğu $a + b$ olan bir kelimedir. Onu $(0, 0)$ noktasından $(a, b)$ noktasına giden bir kafes yolu olarak okuyun: her A için bir E adımı, her B için bir N adımı. $i$ oydan sonra yol $(x, y)$ noktasındadır; burada $x$ ve $y$, $A$'nın ve $B$'nin o ana kadarki oylarıdır. Demek ki başlangıçtan sonraki bütün noktaları $x > y$ koşulunu sağlayan, yani $L$: $y = x$ doğrusunun altında kalan yolları saymalıyız.

Böyle bir yol E ile, yani $(1, 0)$ noktasına giderek başlamalıdır. Bundan sonrası, $(1, 0)$ noktasından $(a, b)$ noktasına giden ve $L$'ye değmeyen bir yoldur. $b < a$ olduğu için iki nokta da $L$'nin altındadır. $t = 0$ ile @thm:reflection-principle gereğince, $(1, 0)$ noktasından $(a, b)$ noktasına giden ve $L$'ye değen yollar, $\sigma(1, 0) = (0, 1)$ noktasından $(a, b)$ noktasına giden bütün yollarla eşleşir. @eq:bin-paths-count gereğince istediğimiz sayı şudur:
$$ \binom{a + b - 1}{a - 1} - \binom{a + b - 1}{a} = \frac{a}{a+b}\binom{a+b}{a} - \frac{b}{a+b}\binom{a+b}{a} = \frac{a - b}{a + b}\binom{a+b}{a} , $$
burada ortadaki adımda @eq:bin-factorial-formula kullanılır.
:::

::: lean thm:ballot
:::

Bütün sayım sıraları eşit olasılıklı olduğunda, $A$'nın baştan sona önde olma olasılığı $(a - b)/(a + b)$'dir. Baştaki seçimde bu $2/10 = 1/5$ eder ve $\binom{10}{6} = 210$ sıranın 42'sinde $A$ önde kalır. Cevap yalnızca farkın toplam oylar içindeki payına bağlıdır: $\%60$'a karşı $\%40$, seçmen sayısı 10 da olsa on milyon da olsa $1/5$ verir. @fig:ballot-paths içindeki resim $a = 4$ ve $b = 2$ için beş iyi sırayı gösterir; burada $\frac{2}{6} \binom{6}{4} = 5$'tir.

::: figure fig:ballot-paths {fig=d1-ballot-paths width=0.95}
$A$ için 4, $B$ için 2 oyun sayıldığı ve $A$'nın kesin olarak önde kaldığı beş sayım sırası, $(0, 0)$ noktasından $(4, 2)$ noktasına giden kafes yolları olarak. Sağa bir adım $A$ için bir oy, yukarı bir adım $B$ için bir oydur. Başlangıçtan sonra her yol, kesik çizgiyle gösterilen $y = x$ köşegeninin kesin olarak altında kalır. Her yolun altında onun kelimesi yazılıdır.
:::

`examples/D1/binomial` içindeki testler, $a \le 12$ için bütün sıraları listeleyerek @thm:ballot ifadesini kontrol eder; ayrıca @cor:bin-paths-below içinde kullanılan, $y = x + 1$ doğrusuna değen yolların sayısını $m \le 10$ için kontrol eder.

::: check chk:bin-paths
1. $(2, 1)$ noktasından $(5, 4)$ noktasına kaç kafes yolu gider?
2. $(3, 0)$ noktasının $y = x + 2$ doğrusuna göre ayna görüntüsü nedir?
3. $A$ için 5, $B$ için 3 oy olan bir seçimde, kaç sayım sırasında $A$ baştan sona kesin olarak öndedir?
:::
