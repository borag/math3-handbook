---
title: "Bir rastgele değişkenin ortalama değeri"
source: content/S21-counting-and-probability/11-numbers-from-chance/03-rvr-expected.md
source_hash: "30d5875a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S13, Bölüm 10'da bir oyunun [[expected-value]] değerini bulmuştunuz: her kazancı olasılığıyla çarpın ve çarpımları toplayın. Bir kazanç bir rastgele değişkendir, bu yüzden aynı kural her rastgele değişken için işe yarar.

## Beklenen değer

::: definition def:rvr-expected (Bir rastgele değişkenin beklenen değeri) {lean="none: the school form of the expectation of a random variable with finitely many values, a finite sum of values times probabilities"}
$X$, $x_1, \dots, x_k$ farklı değerlerini alan bir rastgele değişken olsun. $X$'in beklenen değeri şudur:
$$ E(X) = x_1 P(X = x_1) + x_2 P(X = x_2) + \dots + x_k P(X = x_k). $$
:::

Beklenen değere $X$'in ortalaması ya da beklentisi de denir. S13'te olduğu gibi, o, $X$'in deneyin çok kez tekrarlanmasındaki ortalama değeridir: $n$ tekrarda $x_i$ değeri yaklaşık $n P(X = x_i)$ kez gelir, bu yüzden değerlerin toplamı yaklaşık $n E(X)$ olur.

::: example ex:rvr-die-mean (Bir zar, dört para)
Bir zar için 1'den 6'ya kadar her sayının olasılığı $\frac{1}{6}$ olur, bu yüzden $E(X) = \frac{1 + 2 + \dots + 6}{6} = \frac{21}{6} = 3.5$ olur. Dört paradaki tura sayısı $X$ için @sec:rvr-distribution kısmındaki tablo şunu verir:
$$ E(X) = 0 \cdot \frac{1}{16} + 1 \cdot \frac{4}{16} + 2 \cdot \frac{6}{16} + 3 \cdot \frac{4}{16} + 4 \cdot \frac{1}{16} = \frac{32}{16} = 2. $$
:::

## Denge noktası

Sütun grafiğini, ağırlıkları olan ince bir tahta gibi düşünün: $x_i$ yerinde $P(X = x_i)$ kadar bir ağırlık var. Tahta, tam $E(X)$ noktasından desteklenirse dengede kalır. Grafik bir $c$ değerine göre simetrikse, tahta $c$'de dengelenir. Örneğin iki zarın toplamının grafiği 7'ye göre simetriktir, bu yüzden $E(S) = 7$ olur. $c - d$ ve $c + d$ değerlerinin olasılığı aynıdır ve bu olasılıkla çarpımları toplanınca bu olasılığın $2c$ katı çıkar.

::: example ex:rvr-max-mean (Büyük olan sayı)
İki zardaki büyük olan sayı $M$ için @ex:rvr-max, $P(M = m) = \frac{2m - 1}{36}$ değerini verir. Buradan şu sonuç çıkar:
$$ E(M) = \frac{1 \cdot 1 + 2 \cdot 3 + 3 \cdot 5 + 4 \cdot 7 + 5 \cdot 9 + 6 \cdot 11}{36} = \frac{161}{36} \approx 4.47. $$
Sağdaki sütunlar daha uzundur, bu yüzden denge noktası orta değer olan 3.5'in sağındadır. @fig:rvr-balance bunu gösterir.
:::

::: figure fig:rvr-balance {fig=s21-rvr-balance width=0.8}
İki zardaki büyük olan sayı $M$'nin dağılımı, bir tahta üzerindeki ağırlıklar olarak. Tahta, $E(M) = \frac{161}{36} \approx 4.47$ noktasına konan üçgenin üzerinde dengede kalır.
:::

## Çıktılar üzerinden bir toplam

Dağılım tablosu olmadan, çıktılar üzerinden de toplayabiliriz. İspatlarda bu biçimi kullanırız.

::: theorem thm:rvr-outcomes (Çıktılar üzerinden beklenen değer)
Örnek uzayı $\Omega$ ve çıktıların olasılıkları $p(\omega)$ olan bir olasılık modelinde şu eşitlik geçerlidir:
$$ E(X) = \sum_{\omega \in \Omega} X(\omega)\, p(\omega). $$
:::

::: proof
Çıktıları $X$'in değerine göre gruplara ayırın. $X(\omega) = x_i$ olan çıktılar $\{X = x_i\}$ olayını oluşturur. Bunların toplamdaki terimleri $x_i p(\omega)$'dır ve toplamları $x_i P(X = x_i)$ eder. Her çıktı bu gruplardan tek birindedir, bu yüzden bütün çıktılar üzerindeki toplam $x_1 P(X = x_1) + \dots + x_k P(X = x_k) = E(X)$ olur.
:::

İki zarın toplamı için teorem, 36 çift üzerinden $E(S) = \frac{1}{36} \sum (r + b)$ değerini verir. 1'den 6'ya kadar her sayı 6 çiftin birinci sayısı ve 6 çiftin ikinci sayısıdır, bu yüzden toplam $12 \cdot 21 = 252$ olur ve $E(S) = \frac{252}{36} = 7$ bulunur.

::: proposition prop:rvr-linear (Ölçek değişimi)
Her $X$ rastgele değişkeni ve her $a$ ile $b$ sayısı için şu eşitlik geçerlidir:
$$ E(aX + b) = aE(X) + b. $$
:::

::: proof
@thm:rvr-outcomes gereğince $E(aX + b) = \sum (aX(\omega) + b)\, p(\omega) = a \sum X(\omega)\, p(\omega) + b \sum p(\omega) = aE(X) + b$ olur, çünkü $p(\omega)$ sayılarının toplamı 1'dir.
:::

::: example ex:rvr-game-mean (Adil oyun)
@ex:rvr-game örneğinde $W$ kazancı $\frac{6}{36} = \frac{1}{6}$ olasılıkla 10, aksi hâlde 0'dır. Bu yüzden $E(W) = \frac{10}{6} = \frac{5}{3}$ olur ve $G = W - 3$ kârı için $E(G) = \frac{5}{3} - 3 = -\frac{4}{3}$ bulunur. Bir oyuncu ortalama olarak oyun başına yaklaşık 1.33 lira kaybeder ve tezgâh bunu kazanır. Adil fiyat $\frac{5}{3} \approx 1.67$ liradır, yani $E(G) = 0$ yapan fiyattır.
:::

::: pitfall pit:rvr-square (Karenin ortalaması)
Sam şöyle diyor: “Bir zar için $E(X) = 3.5$, o hâlde $E(X^2) = 3.5^2 = 12.25$.” Oysa tanıma göre şu sonuç çıkar:
$$ E(X^2) = \frac{1 + 4 + 9 + 16 + 25 + 36}{6} = \frac{91}{6} \approx 15.17. $$
@prop:rvr-linear yalnızca $aX + b$ için geçerlidir. $X^2$ gibi başka kurallar için yeni rastgele değişkenin değerlerini bulun ve tanımı yeniden kullanın. Ayrıca $E(X)$'in $X$'in bir değeri olması gerekmediğini unutmayın: bir zar hiçbir zaman 3.5 göstermez.
:::

::: check chk:rvr-expected
1. @chk:rvr-distribution kutusunun 1. maddesindeki tablonuzu kullanarak bir zarın iki atışında altı gelme sayısının beklenen değerini bulun.
2. Bir rastgele değişken $-2$, 0 ve 5 değerlerini sırasıyla 0.5, 0.3 ve 0.2 olasılıklarıyla alıyor. $E(X)$ ve $E(4X - 1)$ değerlerini bulun.
3. Bir bilet 2 lira. 0.01 olasılıkla 100 lira, 0.05 olasılıkla 10 lira kazandırıyor, aksi hâlde hiçbir şey kazandırmıyor. Bir biletin beklenen kârını bulun.
4. İki karttaki as sayısı $A$ için (@ex:rvr-aces) $E(A)$ değerini bulun ve kesri sadeleştirin.
:::
