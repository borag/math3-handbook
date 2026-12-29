---
title: "Sonlu sayıda parçası olan kümeler"
source: content/F8-model-theory/13-o-minimality/01-omin-opening.md
source_hash: "8ea3112b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek değişkenli bir $p \neq 0$ polinomunun sonlu sayıda gerçek kökü vardır. Ara değer teoremi gereğince iki komşu kök arasında işareti değişmez. Demek ki $p(x) > 0$ olan bütün $x$'lerin kümesi, açık aralıkların sonlu bir birleşimidir. Niceleyici eleme gereğince daha fazlası doğrudur (@cor:rcfm-line): $+$, $\cdot$ ve $<$ içeren bir formülün tanımladığı her gerçek sayı kümesi, noktaların ve açık aralıkların sonlu bir birleşimidir.

Sinüsün sıfırları, aralarında kümeye ait hiçbir aralık bulunmayan sonsuz sayıda noktadır. Demek ki $\mathbb{R}$'nin tamamı üzerindeki sinüsün, $+$, $\cdot$, $<$ ve gerçek sabitlerle bir tanımı yoktur.

## Düzlemdeki çember

Şimdi $2$ boyutuna çıkalım. $x^2 + y^2 = 1$ birim çemberi düzlemi parçalara ayırır. Bir formülün, önce $x$ üzerindeki, sonra $y$ üzerindeki sınırlarla betimlediği parçalar istiyoruz. Birinci koordinatın iki özel değeri vardır: $x = -1$ ve $x = 1$. Bunlar doğruyu iki noktaya ve üç aralığa ayırır. Bu beş kümenin her birinin üzerinde bir sütun durur.

- $(-\infty, -1)$ üzerinde dikey doğrular çemberle kesişmez. Sütun tek parçadır.
- $-1$ noktası üzerinde dikey doğru çemberle bir noktada kesişir. Sütunun üç parçası vardır: nokta, alttaki yarı doğru ve üstteki yarı doğru.
- $(-1, 1)$ üzerinde dikey doğrular çemberle $y = -\sqrt{1 - x^2}$ ve $y = \sqrt{1 - x^2}$ noktalarında, yani iki noktada kesişir. Sütunun beş parçası vardır: iki yay, alttaki kısım, aradaki kısım ve üstteki kısım.
- $1$ noktası $-1$ noktası gibidir, $(1, \infty)$ da $(-\infty, -1)$ gibidir.

@fig:omin-circle resminin gösterdiği gibi bunlar toplam $1 + 3 + 5 + 3 + 1 = 13$ parçadır. Çember bunların dördünün, iki noktanın ve iki yayın birleşimidir. Kapalı disk beş tanesinin birleşimidir: bu dördünün ve yayların arasındaki bölgenin.

::: figure fig:omin-circle {fig=f8-omin-circle width=0.7}
Düzlemin birim çembere ait $13$ parçası. $-1$ ve $1$ üzerindeki dikey doğrular sütunları ayırır, eksenin altındaki sayılar her sütunun parçalarını sayar. Resim, yaylar, çemberin iki noktası ve içerideki bölge dışındaki bütün parçaların sonsuza kadar sürdüğünü göstermez.
:::

Bu parçalara hücre denecektir. Düzlemdeki bir hücre, bir noktanın ya da bir aralığın üzerinde durur. Ya sürekli bir fonksiyonun grafiğidir ya da böyle iki grafik arasındaki bölgedir; burada $-\infty$ ve $\infty$ sınırlarına da izin verilir.

## Bütün boyutlar için bir koşul

$\mathbb{R}^n$ içindeki hangi kümeler sonlu sayıda hücreye ayrılabilir? Bu bölüm yalnızca, $1$ boyutunda tanımlanabilir her kümenin noktaların ve aralıkların sonlu bir birleşimi olduğunu varsayar. O zaman düzlemdeki bir küme de kötü olamaz, çünkü bir formül düzlemdeki kötü davranışı doğru üzerinde kötü bir kümeye çevirir.

::: example ex:omin-oscillation (Kötü bir eğri doğru üzerinde kötü bir küme verir)
$x > 0$ için $f(x) = \sin(1/x)$ olsun. Grafiğinin $x = 0$ yakınında sonsuz sayıda dalgası vardır. “$x > 0$ ve $f(x) = 0$” formülü, $k = 1, 2, 3, \dots$ olmak üzere $1/(k\pi)$ noktalarının kümesini tanımlar. Bu küme sonsuzdur ve hiçbir aralık içermez. Demek ki $\mathbb{R}$ üzerinde, doğrunun tanımlanabilir her alt kümesi noktaların ve aralıkların sonlu bir birleşimi olan hiçbir yapıda $f$ tanımlanabilir değildir.
:::

Bu bölümün ispatları bu yöntemi tekrar tekrar kullanır: kötü davranışı tek serbest değişkenli bir formül olarak yazın ve doğrunun, bu formülün tanımladığı alt kümesine bakın. Bu küme sonludur ya da bir aralık içerir; bir aralık üzerinde ise bir çelişki elde ederiz.

::: check chk:omin-opening

1. $x^4 - 5x^2 + 4 \leq 0$ olan bütün $x$'lerin kümesini, noktaların ve açık aralıkların sonlu bir birleşimi olarak yazın.
2. Düzlemin $13$ parçasından hangileri $x^2 + y^2 \geq 1$ kümesini oluşturur?
3. $x \sin(1/x) > 0$ olan bütün $x > 0$ sayılarının kümesi, aralıkların bir birleşimidir. Noktaların ve aralıkların sonlu bir birleşimi midir?
:::
