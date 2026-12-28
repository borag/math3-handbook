---
title: "Aynı başlangıca uyan pek çok kural"
source: content/S20-sequences-and-series/01-number-patterns/04-npt-many-rules.md
source_hash: "80dcd565"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bulmaca soruyor: $1, 2, 4, \dots$ dizisinin sonraki terimi nedir? Ayşe 8 diyor, çünkü her terim kendinden önceki terimin iki katıdır. Minh 7 diyor, çünkü adımlar $+1$ ve $+2$, bu yüzden sonraki adım $+3$ olur. Hangisinin dediği doğru?

## Bir bulmacaya iki cevap

İki kural da iyi kuraldır. Ayşe'nin kuralı $a_n = 2^{n-1}$ olur. Bu kural $1, 2, 4, 8, 16, 32$ diye sürer. Minh'in kuralı sırayla $1, 2, 3, \dots$ ekler. İkinci farkların hepsi 1 olduğu için @thm:npt-second gereğince formülü ikinci derecedendir ve ilk üç terimden $b_n = \frac{n^2 - n + 2}{2}$ buluruz. Bu kural $1, 2, 4, 7, 11, 16$ diye sürer. İki kural $n = 1, 2, 3$ için aynı değeri verir, sonra ayrılır (@fig:npt-forks).

::: figure fig:npt-forks {fig=s20-npt-forks width=0.62}
İlk üç terimi aynı olan iki kural: $1, 2, 4$. İkiyle çarpma 8, 16 ve 32 ile sürer. $1, 2, 3, \dots$ eklemek 7, 11 ve 16 ile sürer.
:::

Üç terim, Ayşe ile Minh arasında karar vermez. Bulmacanın birden fazla cevabı vardır, hatta istediğimiz kadar cevabı vardır.

## Sonraki terim herhangi bir sayı olabilir

::: proposition prop:npt-any-next (Sonraki terim serbesttir)
$f(n)$ bir formül, $k \ge 1$ bir doğal sayı ve $c$ herhangi bir sayı olsun. $n = 1, 2, \dots, k$ için $g(n) = f(n)$ olan ve $g(k + 1) = c$ olan bir $g(n)$ formülü vardır.
:::

::: proof
$t$, aşağıda seçeceğimiz bir sayı olsun ve $g(n)$ şöyle tanımlansın:
$$ g(n) = f(n) + t\,(n - 1)(n - 2)\cdots(n - k). $$
$n = 1, 2, \dots, k$ için $n - 1, \dots, n - k$ çarpanlarından biri 0'dır. Bu yüzden çarpım 0'dır ve $g(n) = f(n)$ olur.

$n = k + 1$ için çarpanlar $k, k - 1, \dots, 1$ olur ve çarpımları $k! = 1 \cdot 2 \cdots k$ eder. Bu yüzden $g(k + 1) = f(k + 1) + t \cdot k!$ olur. $t = \frac{c - f(k + 1)}{k!}$ seçeriz ve böylece $g(k + 1) = c$ olur.
:::

Eklenen çarpım ilk $k$ konumda 0 olduğu için başlangıcı değiştirmez. Ondan sonra 0 değildir ve terimleri kaydırır. @fig:npt-wiggle bunu $f(n) = 2n$ ve $k = 3$ için gösteriyor.

::: figure fig:npt-wiggle {fig=s20-npt-wiggle width=0.55}
$2n$ ve $2n + (n - 1)(n - 2)(n - 3)$ dizileri. İkisi de $2, 4, 6$ ile başlar. $n = 4$ için birincisi 8, ikincisi 14 verir.
:::

::: example ex:npt-odd-then
İlk dört terimi $1, 3, 5, 7$ olan ve beşinci terimi 100 olan bir formül bulun.

$f(5) = 9$ olan $f(n) = 2n - 1$ ile başlayın. $t \cdot 4! = 100 - 9$ olmalı, yani $t = \frac{91}{24}$ olur. Şu formülü alın:
$$ g(n) = 2n - 1 + \frac{91}{24}(n - 1)(n - 2)(n - 3)(n - 4) $$
Bu formül $1, 3, 5, 7$ verir, sonra da $9 + \frac{91}{24} \cdot 24 = 100$ verir.
:::

S17 ikinci bir ispat verir. $k + 1$ noktayı alın: $(1, a_1), \dots, (k, a_k)$ ve $(k + 1, c)$. @thm:rft-interpolation gereğince bu noktalardan geçen tek bir [[interpolating-polynomial]] vardır ve onun $1, 2, \dots, k + 1$ noktalarındaki değerleri istediğimiz terimlerdir. S17'deki @pit:rft-next-term aynı noktayı 2'nin kuvvetleriyle vurgular.

Yani “sonraki terimi bulun” bulmacasının hiçbir zaman tek bir doğru cevabı yoktur. Bulmaca en sade kuralı ister ve “en sade” bir ispat meselesi değil, bir beğeni meselesidir. İyi bir cevap yalnızca sonraki sayıyı değil, kuralı da verir.

## Bir dairenin bölgeleri

İşte geometriden gelen, kesin görünen ama yanlış çıkan bir örüntü. Bir çember üzerine $n$ nokta koyun ve her nokta çiftini bir doğru parçasıyla, yani bir kirişle birleştirin. Noktaları, çemberin içinde hiçbir üç kiriş aynı noktadan geçmeyecek biçimde yerleştirin. Sonra kirişlerin daireyi böldüğü bölgeleri sayın.

Bir nokta 1 bölge, iki nokta 2 bölge verir. 3, 4 ve 5 nokta için @fig:npt-circles 4, 8 ve 16 bölge gösteriyor. $1, 2, 4, 8, 16$ sayıları 2'nin kuvvetleridir ve çoğu okuyucu altı nokta için 32 tahmin eder. Ama altı nokta 31 bölge verir. “Sayı iki katına çıkar” kuralı yanlıştır ve altı noktalı çember bu kural için bir [[counterexample|karşı örnek]] verir.

::: figure fig:npt-circles {fig=s20-npt-circles width=1}
Bir çember üzerindeki noktalar ve aralarındaki bütün kirişler. Hiçbir üç kiriş aynı noktada kesişmez. 3, 4, 5 ve 6 nokta için 4, 8, 16 ve 31 bölge vardır.
:::

Bölgelerin gerçek sayısını veren bir formül vardır. Her kiriş ve iki kirişin her kesişimi bir bölge ekler ve bu şunu verir:
$$ r_n = \frac{n^4 - 6n^3 + 23n^2 - 18n + 24}{24}. $$
$n = 1, \dots, 6$ için değerleri $1, 2, 4, 8, 16, 31$ olur. Bu, $n$ cinsinden 4. dereceden bir polinomdur ve beş konumda $2^{n-1}$ ile aynı değerleri alır. @thm:rft-interpolation gereğince bu, @pit:rft-next-term içindeki polinomdur ve orada $x$ yerine $n - 1$ vardır. Bölüm 8 bu türden örüntülere geri döner.

::: pitfall pit:npt-few-terms (Bir tablo ispat değildir)
Canan bir kuralı ilk beş terim için kontrol ediyor ve kural her seferinde uyuyor. “Demek ki kural her $n$ için geçerli” diye yazıyor. Bu bir ispat değildir. İlk terimler pek çok kurala uyar ve çember, bir kuralın beş terime uyup altıncıda bozulabileceğini gösterir. Bir ispat, her $n$ için geçerli bir gerekçe ister. @sec:npt-differences kısmındaki satranç tahtası renklerinin karolar için verdiği gerekçe böyledir.
:::

::: check chk:npt-many-rules
1. $2, 4, \dots$ ile başlayan ve üçüncü terimde ayrılan iki kural verin.
2. İlk üç terimi $5, 5, 5$ olan ve dördüncü terimi 11 olan bir formül bulun.
3. Kirişler olmadan, üzerinde 1 nokta bulunan bir çemberin sınırladığı daire kaç bölgeye ayrılır? 2 nokta ve bir kiriş olduğunda daire kaç bölgeye ayrılır?
4. “$1, 2, 4, 8, 16, 31, \dots$ dizisinin her terimi 2'nin bir kuvvetidir” ifadesi doğru mu? Bir gerekçe verin.
:::
