---
title: Doğrusal bir fonksiyonun grafiği bir doğrudur
source: content/S14-linear-functions/02-how-steep/03-slp-graph-line.md
source_hash: "046f37ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de $y = 3x + 1$ fonksiyonunun noktalarını 0, 1, 2, 3 ve 4 girdileri için çizdik. Noktalar eşit adımlı bir merdiven oluşturdu ve bir cetvel hepsinin üzerinden geçti. Ama cetvel bir ispat değildir. Belki noktalar, bir kalemin kalınlığından daha az da olsa, hafifçe bükülüyordur. Peki doğal sayılar arasındaki girdiler, örneğin $\tfrac{1}{3}$ ya da $2.5$, ne olacak? Bu kısımda bir [[linear-function|doğrusal fonksiyonun]] grafiğinin bütün noktalarının tek bir doğru üzerinde olduğunu ve bu doğrunun eğiminin $m$ olduğunu ispatlayacağız.

## Grafiğin iki noktası arasındaki eğim

Cebirle başlıyoruz. $y = mx + b$ fonksiyonunun grafiğinden iki nokta alın ve aralarındaki eğimi bulun.

::: proposition prop:slp-graph-slope (Bir grafiğin iki noktası arasındaki eğim)
$y = mx + b$ doğrusal bir fonksiyon olsun ve $(x_1, y_1)$ ile $(x_2, y_2)$, grafiğinin $x_1 \neq x_2$ olan iki noktası olsun. O zaman aralarındaki eğim $m$'dir.
:::

::: proof
Noktalar grafiğin üzerindedir, bu yüzden $y_1 = mx_1 + b$ ve $y_2 = mx_2 + b$ olur. Düşey değişim şudur:
$$y_2 - y_1 = (mx_2 + b) - (mx_1 + b) = mx_2 - mx_1 = m \times (x_2 - x_1).$$
Yatay değişim $x_2 - x_1$'dir ve 0 değildir. Bu yüzden eğim $\frac{m \times (x_2 - x_1)}{x_2 - x_1} = m$ olur.
:::

Bu, Bölüm 1'deki eşit adım özelliğinin yeni bir biçimidir. Orada girdideki $h$ kadar artış, çıktıda $m \times h$ kadar artış veriyordu. Burada yatay değişim girdinin artışıdır, düşey değişim de çıktının artışıdır.

## Grafik bir doğrudur

Şimdi cebiri ve geometriyi birleştiriyoruz. İspat, önceki kısımdaki bir noktanın doğru üzerinde olup olmadığını sınayan @prop:slp-test sonucunu kullanır.

::: theorem thm:slp-graph-line (Doğrusal bir fonksiyonun grafiği bir doğrudur)
$y = mx + b$ fonksiyonunun grafiği, eğimi $m$ olan bir doğrudur. Bu doğru, $(0, b)$ ve $(1, m + b)$ noktalarından geçen doğrudur.
:::

::: proof
$A = (0, b)$ ve $B = (1, m + b)$ noktaları grafiğin üzerindedir, çünkü $m \times 0 + b = b$ ve $m \times 1 + b = m + b$. $L$, $A$ ve $B$ noktalarından geçen doğru olsun. $A$'dan $B$'ye yatay değişim 1'dir, bu yüzden $L$ düşey değildir ve eğimi $\frac{(m + b) - b}{1} = m$ olur.

Önce grafiğin her noktasının $L$ üzerinde olduğunu gösterelim. $A$ noktası $L$ üzerindedir. $C = (x, mx + b)$, grafiğin $x \neq 0$ olan bir noktası olsun. @prop:slp-graph-slope gereğince $A$'dan $C$'ye eğim $m$'dir. @prop:slp-test gereğince $C$ noktası $L$ üzerindedir.

Sonra $L$'nin her noktasının grafik üzerinde olduğunu gösterelim. $D = (x, y)$, $L$'nin bir noktası olsun. $x = 0$ ise $D$, $L$'nin düşey ekseni kestiği noktadır ve bu nokta $A$'dır. Yani $D$ grafiğin üzerindedir. $x \neq 0$ ise @thm:slp-same gereğince $A$'dan $D$'ye eğim $m$'dir. Böylece $\frac{y - b}{x - 0} = m$ olur, bu da $y - b = mx$ ve $y = mx + b$ verir. Yani $D$ grafiğin üzerindedir.

Demek ki grafikle $L$ doğrusunun noktaları aynıdır.
:::

@fig:slp-graph-line içinde ispat $y = \tfrac{1}{2}x + 1$ için gösteriliyor. Renkli iki üçgen $A = (0, 1)$ noktasından başlar. Her birinin düşey değişimi, yatay değişiminin $\tfrac{1}{2}$ katıdır.

::: figure fig:slp-graph-line {fig=s14-slp-graph-line width=0.65}
$y = \tfrac{1}{2}x + 1$ fonksiyonunun grafiği. $A = (0, 1)$ noktasından $B = (1, \tfrac{3}{2})$ noktasına yatay değişim 1, düşey değişim $\tfrac{1}{2}$'dir. $A$'dan $C = (4, 3)$ noktasına yatay değişim 4, düşey değişim 2'dir. Grafiğin her noktası $A$ ile birlikte $\tfrac{1}{2}$ eğimini verir, bu yüzden $AB$ doğrusu üzerindedir.
:::

Teoremin iki maddesi vardır ve ikisi de önemlidir. İlk madde, grafiğin noktalarının, $\tfrac{1}{3}$ gibi girdilerde bile doğrudan sapmadığını söyler. İkinci madde, doğrunun grafikte olmayan fazladan noktaları bulunmadığını söyler. Bu yüzden grafiğin iki noktasından bir doğru çizdiğimizde doğrunun tamamı grafiktir ve üzerindeki her nokta $y = mx + b$ denklemini sağlar.

Bundan sonra $m$ sayısına $y = mx + b$ doğrusal fonksiyonunun eğimi diyeceğiz ve “$y = mx + b$ doğrusu” diyeceğiz. Bölüm 3 ikinci sayı olan $b$'yi inceler.

::: example ex:slp-draw-graph (İki noktayla grafik çizmek)
$y = -2x + 3$ fonksiyonunun grafiğini çizin.

Adım 1. Çizim daha doğru olsun diye birbirinden uzak iki girdi seçin: $x = -1$ ve $x = 3$.

Adım 2. Çıktıları bulun: $(-2) \times (-1) + 3 = 5$ ve $(-2) \times 3 + 3 = -3$. Noktalar $(-1, 5)$ ve $(3, -3)$'tür.

Adım 3. İki noktadan geçen doğruyu çizin.

Adım 4. Üçüncü bir noktayla kontrol edin. $x = 1$ için çıktı $(-2) \times 1 + 3 = 1$'dir ve doğru $(1, 1)$ noktasından geçer. Doğrunun eğimi $\frac{(-3) - 5}{3 - (-1)} = \frac{-8}{4} = -2$'dir, yani $m$'dir.
:::

## Doğru orantılar

S9'daki $y = kx$ biçimindeki bir [[proportional-relationship|doğru orantı]], $m = k$ ve $b = 0$ olan doğrusal bir fonksiyondur. Bu yüzden teorem, grafiğinin orijinden geçen ve eğimi $k$ olan doğru olduğunu söyler. [[constant-of-proportionality|Orantı sabiti]] eğimdir.

Örneğin elmanın kilogramı 3 lira olsun. $x$ kg'ın fiyatı $y = 3x$'tir. Grafik, $(0, 0)$ ve $(1, 3)$ noktalarından geçen, eğimi 3 olan doğrudur. Eğim, 1 kg'ın fiyatı olan [[unit-rate|birim orandır]]. S9'da bir doğru orantının grafiğinin orijinden geçen bir doğru olduğunu görmüştük. Şimdi bunun ispatı var ve dikliğinin birim oran olduğunu da biliyoruz.

::: example ex:slp-not-line (Örnek olmayan bir durum)
$y = x^{2}$ fonksiyonunun grafiği bir doğru değildir. Grafiğin $(0, 0)$, $(1, 1)$ ve $(2, 4)$ noktalarını alın. $(0, 0)$'dan $(1, 1)$'e eğim 1'dir. $(0, 0)$'dan $(2, 4)$'e eğim $\tfrac{4}{2} = 2$'dir. @thm:slp-same gereğince, aynı doğru üzerindeki iki nokta çifti aynı eğimi verir. Demek ki üç nokta aynı doğru üzerinde değildir. Grafik kıvrılır ve S15 onu çizer.
:::

::: pitfall pit:slp-first-number (Eğim, $x$'in önündeki sayıdır)
Mai, $y = 5 - 2x$ fonksiyonunun eğimini 5 diye okuyor, çünkü 5 formüldeki ilk sayı. Ama eğim, $x$ ile çarpılan sayıdır. Formülü $y = -2x + 5$ diye yazın: eğim $-2$'dir. İki noktayla yapılan bir kontrol bunu doğrular. $x = 0$ ve $x = 1$ için çıktılar 5 ve 3'tür, yani doğru sağa doğru her birim için 2 birim iner.
:::

::: check chk:slp-graph-line
1. Her doğrunun eğimini bulun: $y = 4x - 7$, $y = 6 - x$, $y = \tfrac{2}{3}x$, $y = 8$.
2. $y = 3x - 2$ doğrusunun iki noktasını bulun ve eğiminin 3 olduğunu bu noktalarla kontrol edin.
3. $(5, 13)$ noktası $y = 3x - 2$ doğrusu üzerinde mi? $(-1, -4)$ noktası?
4. Bir araba her 100 km için 6 litre yakıt kullanıyor. $d$ km için litre cinsinden $f$ yakıtının kuralını yazın ve grafiğinin eğimini verin.
:::
