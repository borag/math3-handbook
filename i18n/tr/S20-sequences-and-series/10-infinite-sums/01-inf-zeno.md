---
title: "Zenon'un koşucusu"
source: content/S20-sequences-and-series/10-infinite-sums/01-inf-zeno.md
source_hash: "2de6f540"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yaklaşık 2500 yıl önce Elealı Yunan düşünür Zenon, hareket hakkında bugün hâlâ adları anılan sorular sordu. Kitabı kayboldu ve onun sorularını başlıca Aristoteles'ten ve ondan sonraki yazarlardan öğreniyoruz [@huggett2024]. Bu kısım bu sorulardan ikisini anlatır ve onları toplamlarla ilgili sorulara dönüştürür.

## Koşucu ve yarılar

İlk soru Dikotomi'dir; bu ad “ikiye bölme” demektir. Bir koşucu, uzunluğu 1 olan bir pisti geçmek istiyor. Aristoteles savı şöyle aktarır: koşucu “hedefe varmadan önce yarı yola varmak zorundadır” [@huggett2024, Kısım 3.1]. İkinci yarı bitmeden önce koşucu onun yarısını, yani $\frac14$'ü koşmalıdır. Sonra kalanın yarısını, yani $\frac18$'i koşmalıdır ve bu böyle sürer. Yani koşu, sonsuz sayıda parçadan oluşur:
$$ \frac12 + \frac14 + \frac18 + \frac1{16} + \dots $$
Zenon, bir koşucunun sonsuz sayıda işi sonlu bir sürede nasıl tamamlayabileceğini sordu. Ona göre cevap, koşucunun hiç varamayacağı gibi görünüyordu.

Parçaları teker teker toplayalım. $S_n$, ilk $n$ parçanın toplamı olsun. Bölüm 8, @prop:dmn-halves önermesinde şunu ispatlamıştı:
$$ S_n = \frac12 + \frac14 + \dots + \frac1{2^n} = 1 - \frac1{2^n}. $$

| $n$ | 1 | 2 | 3 | 4 | 10 | 20 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| $S_n$ | $0.5$ | $0.75$ | $0.875$ | $0.9375$ | $0.99902\dots$ | $0.99999904\dots$ |
| fark $1 - S_n$ | $\frac12$ | $\frac14$ | $\frac18$ | $\frac1{16}$ | $\frac{1}{1024}$ | $\frac{1}{1\,048\,576}$ |

Hiçbir $S_n$ toplamı 1'e eşit değildir, çünkü $\frac1{2^n}$ farkı asla 0 olmaz. Ama fark her adımda yarıya iner. 10 parçadan sonra binde birden küçüktür, 20 parçadan sonra milyonda birden küçüktür. $S_n$ toplamları, Bölüm 1'deki anlamıyla 1'e yaklaşır: 1'in çevresindeki her şerit için, şerit ne kadar dar olursa olsun, toplamlar şeride girer ve sonra içinde kalır.

## Aşil ve kaplumbağa

İkinci soruda hızlı bir koşucu olan Aşil ve yavaş bir kaplumbağa var. Aşil $10$ m/s hızla koşar, kaplumbağa $1$ m/s hızla ilerler. Kaplumbağa $10$ m önde başlar. Zenon, Aşil'in kaplumbağayı hiçbir zaman yakalayamayacağını savundu. Aşil kaplumbağanın başladığı yere vardığında kaplumbağa ilerlemiştir. Aşil bu yeni yere vardığında kaplumbağa yine ilerlemiştir ve bu böyle sonsuza dek sürer [@huggett2024, Kısım 3.2].

Her aşamanın süresini bulalım. Aşil ilk $10$ m'yi $1$ s'de koşar. Bu bir saniyede kaplumbağa $1$ m gider ve Aşil bu metreyi $0.1$ s'de koşar. Bu sürede kaplumbağa $0.1$ m gider ve Aşil bu yolu $0.01$ s'de koşar. Her aşama, kendinden önceki aşamanın süresinin $\frac1{10}$'i kadar sürer. Toplam süre şudur:
$$ 1 + 0.1 + 0.01 + 0.001 + \dots $$

::: example ex:inf-achilles (Kovalamacanın süresi)
İlk $n$ aşama, $a = 1$ ve $r = \frac1{10}$ olan bir geometrik seri oluşturur. @thm:gsm-sum gereğince bu aşamalar şu kadar sürer:
$$ S_n = 1 \cdot \frac{1 - 0.1^n}{1 - 0.1} = \frac{10}{9}\left(1 - \frac1{10^n}\right) \text{ s}. $$
Yani $S_1 = 1$, $S_2 = 1.1$, $S_3 = 1.11$ ve $S_4 = 1.111$. $\frac{10}{9} - S_n = \frac{10}{9 \cdot 10^n}$ farkı her aşamada 10'a bölünür, bu yüzden toplamlar $\frac{10}{9}$ s'ye yaklaşır.

Cebir aynı süreyi tek satırda verir. $t$ saniye sonra Aşil $10t$ m'de, kaplumbağa $10 + t$ m'dedir. $10t = 10 + t$ olduğunda karşılaşırlar. Yani $t = \frac{10}{9}$ s $\approx 1.11$ s anında, $\frac{100}{9}$ m $\approx 11.1$ m noktasında karşılaşırlar (@fig:inf-achilles).
:::

::: figure fig:inf-achilles {fig=s20-inf-achilles width=0.65}
Aşil'in (eğimi büyük olan doğru) ve kaplumbağanın (eğimi küçük olan doğru) zamana göre konumları. Noktalar, ilk aşamaların bittiği $1$, $1.1$ ve $1.11$ s anlarını işaretler. Noktalar, $t = \frac{10}{9}$ s'deki buluşma noktasına doğru yığılır.
:::

@fig:inf-achilles içindeki resim, Zenon'un savının Aşil'i neden durdurmadığını gösterir. Sonsuz sayıdaki aşamanın hepsi $\frac{10}{9}$ s anından önce gerçekleşir.

## Sonsuz bir toplam ne demektir?

Şimdi iki sonsuz toplamla karşılaştık: $\frac12 + \frac14 + \dots$ ve $1 + 0.1 + 0.01 + \dots$. Bütün terimleri toplayamayız, çünkü son terim yoktur. Ama her $n$ için ilk $n$ terimi toplayabilir ve bu sonlu toplamların listesine bakabiliriz. Her iki örnekte de listedeki sayılar tek bir sayıya istenildiği kadar yaklaşır ve bu sayı, koşunun uzunluğu ya da kovalamacanın süresidir.

Her sonsuz toplam böyle davranmaz. $1 + 1 + 1 + \dots$ toplamı her sayıyı aşacak kadar büyür. $1 - 1 + 1 - 1 + \dots$ toplamı $1, 0, 1, 0, \dots$ sonlu toplamlarını verir ve bunlar hiçbir sayıya yaklaşmaz. Sonraki kısım, “sonlu toplamlar bir sayıya yaklaşır” fikrini bir tanıma çevirir; sonraki kısımlar da hiçbir sayıya yaklaşmadıkları durumları inceler.

::: check chk:inf-zeno
1. $\frac12 + \frac14 + \frac18 + \dots$ toplamı için ilk beş toplamı, yani $S_1, \dots, S_5$ toplamlarını kesir olarak yazın.
2. $1 - S_n$ farkı hangi $n$'den başlayarak $0.0001$'den küçük olur?
3. Bir kaplumbağa, $10$ m/s hızla koşan Minh'in $20$ m önünde başlıyor. Kaplumbağa $1$ m/s hızla ilerliyor. Kovalamacanın ilk üç aşamasının sürelerini yazın ve Minh'in kaplumbağayı yakaladığı anı bulun.
4. $2 - 2 + 2 - 2 + \dots$ toplamının ilk altı sonlu toplamını yazın. Bunlar tek bir sayıya yaklaşıyor mu?
:::
