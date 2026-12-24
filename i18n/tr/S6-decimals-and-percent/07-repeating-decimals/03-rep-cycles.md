---
title: Rakamlar neden tekrar eder
source: content/S6-decimals-and-percent/07-repeating-decimals/03-rep-cycles.md
source_hash: "3c554697"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\frac{1}{3}$ için aynı rakam tekrar tekrar gelir. Başka kesirler daha uzun bir rakam dizisini tekrar eder. Kim, 1'i 7'ye bölüyor ve kalanları başka bir renkle yazıyor. @fig:rep-long-seven içindeki işleme bakın.

::: figure fig:rep-long-seven {fig=s6-rep-long-seven width=0.42}
$1 \div 7$ yazılı bölmesi. Kalanlar 3, 2, 6, 4, 5 ve sonra 1'dir. 1 kalanı, Kim'in başladığı sayıdır.
:::

## Kalanları izleyin

Altı adımdan sonra kalan yine 1 olur. Başlangıçta 1 birliği vardı, bu da 10 tane onda birdir. Şimdi 1 milyonda biri var, bu da 10 on milyonda birdir. 10'u yine 7'ye böler, yani adım aynıdır, bu yüzden sonraki rakam yine 1, sonra 4, 2, 8, 5 ve 7 olur. Böylece
$$\frac{1}{7} = 0.142857142857\ldots = 0.\overline{142857}.$$

Kalanları bir çember üzerinde çizebiliriz. @fig:rep-cycle içindeki resme bakın.

::: figure fig:rep-cycle {fig=s6-rep-cycle width=0.42}
$1 \div 7$ işleminin kalanları bir çember üzerinde. Her ok, yazılı bölmenin bir adımıdır. Okun üzerindeki sayı, adımın bölüme yazdığı rakamdır.
:::

Her adım bir kalandan sonrakine gider. 1'den başlayıp çemberde dönün: oklar 1, 4, 2, 8, 5, 7 rakamlarını verir, sonra yine 1'e dönersiniz.

::: proposition prop:rep-repeat (Bir yazılı bölme biter ya da tekrar eder)
Bir doğal sayıyı bir $n$ doğal sayısına yazılı bölmeyle bölün ve noktadan sonra da devam edin. O zaman bölümün rakamları ya biter ya da tekrar eder. Devreden kısımda en çok $n - 1$ rakam vardır.
:::

::: proof (Neden işe yarar)
Sayının bütün rakamlarını kullandıktan sonra her adım, kalanın yanına bir 0 yazar ve $n$'ye böler. Yani her adım yalnızca kendinden önceki kalana bağlıdır. Kalan her zaman $n$'den küçüktür: $0, 1, 2, \ldots, n - 1$ sayılarından biridir. Bir kalan 0 ise bölme biter. Değilse gelebilecek yalnızca $n - 1$ kalan vardır. Bu yüzden en çok $n - 1$ adım sonra bir kalan ikinci kez gelir. Oradan sonra adımlar öncekilerle aynıdır, bu yüzden rakamlar tekrar eder. Arada en çok $n - 1$ adım vardı, bu yüzden devreden kısımda en çok $n - 1$ rakam vardır.
:::

$n = 7$ için devreden kısımda en çok 6 rakam vardır ve $\frac{1}{7}$ altısını da kullanır. $n = 3$ için devreden kısımda en çok 2 rakam vardır ve $\frac{1}{3}$ yalnızca 1 tanesini kullanır.

## Diğer yedide birler

Çember, diğer yedide birleri de verir. $\frac{2}{7}$ için yazılı bölme, ilk adımda 2 kalanıyla başlar. Çemberde 2'den başlayıp dönün.

::: example ex:rep-two-sevenths (Yedide iki)
$\frac{2}{7}$ için @fig:rep-cycle içinde 2'den başlayın. Oklar 2, 8, 5, 7, 1, 4 rakamlarını verir, sonra yine 2'ye dönersiniz. Böylece $\frac{2}{7} = 0.\overline{285714}$ olur. $\frac{1}{7}$ ile aynı altı rakamdan, çemberdeki aynı sırayla oluşur, ama farklı bir yerden başlar.
:::

## Blok daha sonra başladığında

Blok her zaman noktadan hemen sonra başlamaz.

@fig:rep-sixth içindeki 1'in 6'ya yazılı bölmesine bakın.

::: figure fig:rep-sixth {fig=s6-rep-sixth width=0.42}
$1 \div 6$ yazılı bölmesi. İlk kalan 4'tür ve sonra her adımda kalan yine 4 olur.
:::

::: example ex:rep-sixth (Altıda bir)
$\frac{1}{6}$ değerini bulun. 10 tane onda bir bölü 6, 1 tane onda bir eder, kalan 4 tane onda birdir. 40 tane yüzde bir bölü 6, 6 tane yüzde bir eder, kalan 4 tane yüzde birdir. 4 kalanı yine gelir, bu yüzden 6 tekrar eder. Böylece $\frac{1}{6} = 0.1666\ldots = 0.1\overline{6}$ olur. Çizgi yalnızca 6'nın üzerindedir, çünkü 1 tekrar etmez. $0.\overline{16}$ sayısının farklı bir sayı olduğuna dikkat edin: $0.161616\ldots$
:::

::: example ex:rep-eleventh (On birde bir)
$\frac{1}{11}$ değerini bulun. 10 tane onda bir bölü 11, 0 tane onda bir eder, kalan 10 tane onda birdir. 100 tane yüzde bir bölü 11, 9 tane yüzde bir eder, kalan 1 tane yüzde birdir. Kalan 1, yine başlangıçtaki sayıdır. Böylece $\frac{1}{11} = 0.090909\ldots = 0.\overline{09}$ olur. Devreden kısım 09'dur ve iki rakamlıdır.
:::

::: pitfall pit:rep-stop-early (Çok erken durmayın)
Eren, 1'i 7'ye böler ve 0.142 bulur. “Hiçbir rakam tekrar gelmedi, bu yüzden bu ondalık gösterim tekrar etmiyor” der. Ama üç adımdan sonra durmuştur. $\frac{1}{7}$ için devreden kısımda altı rakam vardır. Devreden kısmı bulmak için rakamlara bakmayın. Kalanlara bakın ve bir kalan ikinci kez gelene kadar devam edin.
:::

::: check chk:rep-cycles
1. $\frac{1}{12}$ değerini yazılı bölmeyle bulun. Hangi kalan yine gelir? Ondalık gösterimi devir çizgisiyle yazın.
2. @fig:rep-cycle kullanarak $\frac{5}{7}$ sayısını devirli ondalık gösterim olarak yazın.
3. 9'a böldüğünüzde devreden kısımda en çok kaç rakam olabilir?
:::
