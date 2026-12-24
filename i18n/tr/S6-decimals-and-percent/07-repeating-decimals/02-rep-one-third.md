---
title: Üçte birin ondalık gösterimi sonlu değildir
source: content/S6-decimals-and-percent/07-repeating-decimals/02-rep-one-third.md
source_hash: "7deff4e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren'in @fig:rep-opening içindeki yazılı bölmesine yeniden bakın. İlk adımda 1 birlik 10 tane onda birdir ve 10 tane onda biri 3'e paylaştırınca herkese 3 tane onda bir düşer, 1 tane onda bir artar. Artan 1 tane onda bir, 10 tane yüzde birdir. Bunları 3'e paylaştırınca herkese 3 tane yüzde bir düşer, 1 tane yüzde bir artar. Her adım 10 ile başlar ve 1 kalanla biter.

## Bir yüzlük kareyi paylaştırın

Bir resim aynı şeyi gösterir. Bir bütünü 100 tane yüzde bire bölün ve bunları 3'e paylaştırın. @fig:rep-hundred-third içindeki resme bakın.

::: figure fig:rep-hundred-third {fig=s6-rep-hundred-third width=0.4}
3'e paylaştırılmış bir yüzlük kare. Her paya 33 tane yüzde bir düşer: bir pay boyalı, bir pay taralı, bir pay beyazdır. Gri renkli bir yüzde bir artar.
:::

Her pay 0.33 ve gri yüzde birin bir parçasıdır. Gri yüzde biri 10 tane binde bire bölersek her paya 3 tane binde bir daha düşer ve 1 tane binde bir artar. O zaman pay 0.333 ve bir binde birin bir parçasıdır. Hep küçük bir parça artar, bu yüzden paylaştırma hiç bitmez.

::: proposition prop:rep-third (Üçte birin ondalık gösterimi sonlu değildir)
Sonlu hiçbir ondalık gösterim, $\frac{1}{3}$'e eşit değildir.
:::

::: proof (Neden işe yarar)
Sonlu bir ondalık gösterim, paydası 10, 100, 1000 gibi olan bir kesirdir. Bir $N$ doğal sayısı için $\frac{1}{3} = \frac{N}{1000}$ olsun. O zaman $3 \times N = 1000$ olur. Ama $1000 = 999 + 1$ ve $999 = 3 \times 333$'tür. Yani 1000'i 3'e bölünce kalan 1'dir ve $3 \times N = 1000$ olacak bir $N$ doğal sayısı yoktur. Aynı neden 10, 100 ve 10'un daha büyük her kuvveti için geçerlidir: her biri yalnızca 9 rakamından oluşan bir sayının 1 fazlasıdır.
:::

## Sayı doğrusunda yakınlaştırın

$\frac{1}{3}$ sayı doğrusunda nerededir? 0.3 ile 0.4 arasındadır. O bölümü yakınlaştırın ve yüzde birlere bölün. @fig:rep-third-zoom içindeki resme bakın.

::: figure fig:rep-third-zoom {fig=s6-rep-third-zoom width=1}
Üç sayı doğrusu. Her doğru, üstündeki doğrunun onda birinin yakınlaştırılmış hâlidir. Her doğruda $\frac{1}{3}$, iki çizgi arasında üçte bir uzaklıktadır ve hiçbir çizginin üzerinde değildir.
:::

İkinci doğruda $\frac{1}{3}$, 0.33 ile 0.34 arasındadır. Üçüncü doğruda 0.333 ile 0.334 arasındadır. Her yakınlaştırma bir 3 rakamı daha verir ve $\frac{1}{3}$ hiçbir çizginin üzerinde olmaz. Bu yüzden şöyle yazarız:
$$\frac{1}{3} = 0.333\ldots$$
Üç nokta, “rakamlar aynı biçimde sonsuza kadar sürer” demektir.

## Devir çizgisi

Rakamları sonsuza kadar süren ve aynı rakamları hep aynı sırayla tekrar eden ondalık gösterime **devirli ondalık gösterim** denir. Tekrar eden rakamlara “devreden kısım” denir. Bunu kısa yazmak için devreden kısmın üzerine bir çizgi çizeriz. Bu çizgiye “devir çizgisi” denir:
$$\frac{1}{3} = 0.\overline{3}, \qquad 0.454545\ldots = 0.\overline{45}, \qquad 0.1666\ldots = 0.1\overline{6}.$$
$0.\overline{45}$ içinde devreden kısım 45'tir. $0.1\overline{6}$ içinde 1 rakamı bir kez gelir, sonra 6 tekrar eder.

::: example ex:rep-two-thirds (Üçte iki)
$\frac{2}{3}$'yi yazılı bölmeyle bulun. 2'yi 2.000 diye yazın. 20 tane onda bir bölü 3, 6 tane onda bir eder, kalan 2 tane onda birdir. 20 tane yüzde bir bölü 3, 6 tane yüzde bir eder, kalan 2 tane yüzde birdir. Kalan hep 2'dir, bu yüzden rakam hep 6'dır. Demek ki $\frac{2}{3} = 0.666\ldots = 0.\overline{6}$.
:::

::: pitfall pit:rep-not-three-tenths (0.3 üçte bir değildir)
Bazı öğrenciler $\frac{1}{3} = 0.3$ yazar. Ama $0.3 = \frac{3}{10}$ ve $3 \times 0.3 = 0.9$'dur, 1 değil. @fig:rep-third-zoom içindeki ilk doğruda 0.3, $\frac{1}{3}$'in bir çizgi solundadır. 0.33 ve 0.333 de $\frac{1}{3}$'den biraz küçüktür. Yalnızca bütün rakamlarıyla $0.\overline{3}$, $\frac{1}{3}$'e eşittir.
:::

::: check chk:rep-third
1. $\frac{1}{9}$'i yazılı bölmeyle bulun. Devir çizgisiyle yazın.
2. En küçükten başlayarak sıralayın: $0.34$, $\frac{1}{3}$, $0.3$, $0.333$.
3. $0.\overline{8}$ ve $0.\overline{27}$ sayılarını noktadan sonra altı rakamla yazın.
:::
