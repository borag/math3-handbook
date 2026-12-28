---
title: "Domino ilkesi"
source: content/S20-sequences-and-series/08-proof-by-induction/02-dmn-principle.md
source_hash: "811c67ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dominoları uzun bir sıra hâlinde dizin. Hangi koşulda bütün dominolar devrilir? İki şey yeter. Birincisi, ilk domino devrilir. İkincisi, dominolar birbirine o kadar yakın durur ki devrilen her domino bir sonrakini devirir. O zaman birinci ikinciyi, ikinci üçüncüyü devirir ve bu böyle sonsuza kadar sürer. Bu kısmın yöntemi, bu resmi bir ispata dönüştürür.

## İki koşul

@fig:dmn-dominoes iki koşulu ayrı ayrı gösteriyor. (a) durumunda ilk domino devrilir ama sırada bir boşluk vardır ve devrilme boşlukta durur. (b) durumunda boşluk yoktur ama ilk dominoyu kimse itmez ve hiçbir şey devrilmez. Bütün sırayı yalnızca iki koşul birlikte devirir.

::: figure fig:dmn-dominoes {fig=s20-dmn-dominoes width=1}
(a) İlk domino devrilir ama dördüncü dominodan sonraki boşluk devrilmeyi durdurur. (b) Dominolar yakın durur ama kimse ilkini itmez. (c) İlk domino devrilir ve her domino bir sonrakini devirir, bu yüzden hepsi devrilir.
:::

Şimdi $P(n)$, $n$'ye bağlı bir açık önerme olsun, örneğin “$1 + 3 + \dots + (2n - 1) = n^2$”. Her $n$ için bu önerme doğrudur ya da yanlıştır. $P(1), P(2), P(3), \dots$ önermelerini bir domino sırası, “$P(n)$ doğrudur” önermesini de “$n$. domino devrilir” olarak düşünün.

::: theorem thm:dmn-principle (Tümevarım ilkesi)
Her $n \ge 1$ doğal sayısı için $P(n)$ bir açık önerme olsun. Şunların doğru olduğunu varsayın:

1. $P(1)$ doğrudur ve
2. her $n \ge 1$ için, $P(n)$ doğruysa $P(n + 1)$ doğrudur.

O zaman $P(n)$, her $n \ge 1$ doğal sayısı için doğrudur.
:::

::: proof
$P(n)$ önermesinin bir $n \ge 1$ için yanlış olduğunu varsayalım. $P$'nin yanlış olduğu doğal sayılar arasında bir en küçük sayı vardır. Ona $m$ diyelim. Birinci koşula göre $P(1)$ doğrudur, bu yüzden $m \ne 1$ ve $m \ge 2$ olur. O zaman $m - 1 \ge 1$ olur ve $P(m - 1)$ doğrudur, çünkü $m - 1$, yanlış olan en küçük sayıdan küçüktür. İkinci koşulu $n = m - 1$ ile uygularsak $P(m)$ doğru çıkar. Bu, $m$'nin seçimiyle çelişir. Demek ki yanlış olan bir sayı yoktur ve $P(n)$, her $n \ge 1$ için doğrudur.
:::

İspat, doğal sayılar hakkında tek bir temel bilgi kullanır: boş olmayan her doğal sayı kümesinin bir en küçük elemanı vardır. Negatif tam sayılardan ya da kesirlerden oluşan bir kümenin en küçük elemanı olmayabilir ve ispat orada işlemez. F1'de ilke ve bu temel bilgi, doğal sayıların tek bir özelliğinin iki biçimi olarak incelenir.

@fig:dmn-chain ilkeyi bir zincir olarak gösteriyor. Birinci koşul ilk halkayı verir. İkinci koşul her oku verir. $P(100)$'e ulaşmak için $P(1)$'den başlayıp 99 oku izleyin. Teorem, bu 99 adımın ve diğer bütün zincirlerin yerine tek bir akıl yürütme koyar.

::: figure fig:dmn-chain {fig=s20-dmn-chain width=1}
$P(1) \Rightarrow P(2) \Rightarrow P(3) \Rightarrow \cdots$ önermeler zinciri. Başlangıç adımı $P(1)$'i doğru yapar. Tümevarım adımı her oku verir, böylece doğruluk bütün zincir boyunca ilerler.
:::

## Tümevarımla ispatın terimleri

::: definition def:dmn-induction (Tümevarımla ispat)
“Her $n \ge 1$ için $P(n)$” önermesinin **tümevarımla ispat**ı iki parçadan oluşur.

- **Başlangıç adımı**: $P(1)$'in doğru olduğunun ispatı.
- **Tümevarım adımı**: keyfî bir $n \ge 1$ için $P(n)$'nin $P(n + 1)$'i gerektirdiğinin ispatı. Bu ispatta $P(n)$'yi varsayarız. Bu varsayıma **tümevarım hipotezi** denir.

O zaman @thm:dmn-principle, her $n \ge 1$ için $P(n)$'yi verir.
:::

Bu adın bir tarihi vardır. “Tümevarım” sözcüğü, tek tek durumlardan genel bir kurala varmak demektir. Ama tümevarımla ispat, örneklerden yapılan bir tahmin değildir. Tam bir ispattır ve örneklerin onda hiçbir rolü yoktur. Bölümün sonundaki notlar adın nereden geldiğini anlatır.

## Gauss toplamı üçüncü kez

Bölüm 3, $1 + 2 + \dots + n = \frac{n(n + 1)}{2}$ eşitliğini iki satırla ispatladı (@thm:gau-sum). Bölüm 6 ise teleskopik bir toplamla ispatladı. İşte üçüncü bir ispat.

::: theorem thm:dmn-gauss (Tümevarımla Gauss toplamı)
Her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ 1 + 2 + \dots + n = \frac{n(n + 1)}{2}. $$
:::

::: proof
$P(n)$, teoremdeki önerme olsun.

Başlangıç adımı. $n = 1$ için sol taraf 1, sağ taraf $\frac{1 \cdot 2}{2} = 1$'dir. Demek ki $P(1)$ doğrudur.

Tümevarım adımı. $n \ge 1$ olsun ve $P(n)$'yi, yani $1 + 2 + \dots + n = \frac{n(n + 1)}{2}$ eşitliğini varsayalım. $P(n + 1)$'i, yani $1 + 2 + \dots + n + (n + 1) = \frac{(n + 1)(n + 2)}{2}$ eşitliğini göstermeliyiz. $n + 1$'e kadar olan toplam, $n$'ye kadar olan toplam ile son terim $n + 1$'in toplamıdır. Tümevarım hipotezine göre şu eşitlik geçerlidir:
$$ 1 + 2 + \dots + n + (n + 1) = \frac{n(n + 1)}{2} + (n + 1) = \frac{n(n + 1) + 2(n + 1)}{2} = \frac{(n + 1)(n + 2)}{2}. $$
Bu, $P(n + 1)$'dir. @thm:dmn-principle gereğince $P(n)$, her $n \ge 1$ için doğrudur.
:::

@fig:dmn-gauss-step tümevarım adımını karelerle gösteriyor. $1 + 2 + \dots + n$ karelik bir merdivene $n + 1$ karelik bir sütun daha eklenirse $n + 1$ için merdiven elde edilir. Formül de aynı sütun kadar büyümelidir: $\frac{n(n + 1)}{2}$ değerinden $\frac{(n + 1)(n + 2)}{2}$ değerine geçiş, $\frac{(n + 1)(n + 2 - n)}{2} = n + 1$ kadar bir büyümedir.

::: figure fig:dmn-gauss-step {fig=s20-dmn-gauss-step width=0.42}
$n = 5$ için Gauss toplamının tümevarım adımı. $1 + 2 + 3 + 4 + 5 = 15$ karelik merdiven, tümevarım hipotezidir. Koyu renkli $6$ karelik yeni bir sütun, $1 + 2 + \dots + 6 = 21$ karelik merdiveni oluşturur.
:::

## Adım nasıl yazılır

Tümevarım adımı, “A ise B” biçimindeki bir önermenin ispatıdır. Onu şu sırayla yazın.

1. Önermeye ad verin: “$P(n)$ şu önerme olsun ...”.
2. Başlangıç adımı $P(1)$'i hesapla ispatlayın.
3. “Bir $n \ge 1$ için $P(n)$'yi varsayalım” yazın ve $P(n)$'yi eksiksiz kopyalayın.
4. “$P(n + 1)$'i göstermeliyiz” yazın ve $P(n + 1)$'i eksiksiz kopyalayın. Her $n$'nin yerine $n + 1$ koyun.
5. $P(n + 1)$'in bir tarafından başlayın, içinde $P(n)$'yi bulun ve orada tümevarım hipotezini kullanın. Sonra öbür tarafa ulaşana kadar hesaplayın.
6. “Tümevarımla $P(n)$, her $n \ge 1$ için doğrudur” cümlesiyle bitirin.

Öğrencilerin en sık atladığı adım 4'tür. Hedef kâğıda yazılmışsa 5. adımdaki hesabın bir yönü olur. S16'daki iki sütunlu ispatın planı da aynıdır: verilen bilgiler, hedef ve aradaki gerekçeler.

::: pitfall pit:dmn-assume-target (Göstermeniz gerekeni varsaymayın)
Tom, tümevarım adımında “$P(n + 1)$'i varsayalım” yazar ya da $P(n + 1)$ eşitliğinden başlayıp iki tarafı da $0 = 0$ olana kadar değiştirir. Bu, hedefi varsaymaktır. Tümevarım adımı yalnızca $P(n)$'yi varsayar ve $P(n + 1)$ ile biter. $P(n + 1)$'in bir tarafından başlayın ve öbür tarafa gidin.
:::

::: check chk:dmn-principle
1. Tümevarım ilkesinde iki koşul nedir?
2. $P(n)$, “$2 + 4 + \dots + 2n = n(n + 1)$” olsun. $P(1)$, $P(n)$ ve $P(n + 1)$'i eksiksiz yazın.
3. İkinci sorudaki $P(n)$'yi tümevarımla ispatlayın.
4. 1000 dominoluk bir sırada 500. domino ile 501. domino arasında bir boşluk var. İlk domino devriliyor. Hangi dominolar devrilir?
:::
