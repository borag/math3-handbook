---
title: "n. terim"
source: content/S20-sequences-and-series/02-arithmetic-sequences/02-ari-nth-term.md
source_hash: "9ea5b685"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tiyatronun 30. sırasını bulmak için sıraları tek tek yürümedik. 1. sıradan 30. sıraya kadar olan adımları sayıp hepsini bir kerede ekledik. Bu fikir, bir aritmetik dizinin her terimi için bir formül verir.

## Formül

::: proposition prop:ari-nth (Genel terim)
$a_1, a_2, \dots$, ortak farkı $d$ olan bir aritmetik dizi olsun. O zaman her $n \ge 1$ için
$$ a_n = a_1 + (n - 1)d. $$
:::

::: proof
$a_n - a_1$ farkını, ardışık terimlerin farklarının toplamı olarak yazın:
$$ a_n - a_1 = (a_2 - a_1) + (a_3 - a_2) + \dots + (a_n - a_{n-1}). $$
Sağ tarafta $a_1$ ve $a_n$ dışındaki her terim bir kez artı işaretiyle, bir kez eksi işaretiyle gelir, bu yüzden birbirini götürür. Sağ tarafta $n - 1$ fark vardır ve her biri $d$'dir. Böylece $a_n - a_1 = (n - 1)d$ olur. $n = 1$ için toplam boştur ve iki taraf da 0'dır.
:::

Çarpan $n$ değil, $n - 1$'dir: ilk terimden $n$. terime kadar $n - 1$ adım vardır. @fig:ari-staircase bunu çubuklarla gösteriyor.

::: figure fig:ari-staircase {fig=s20-ari-staircase width=0.75}
$a_1 = 3$ ve $d = 2$ olan $3, 5, 7, 9, 11, 13$ terimleri. Her çubuk, ilk terimin üstüne $d$ yüksekliğinde $n - 1$ blok konarak oluşur. Altıncı çubukta 5 blok vardır, bu yüzden $a_6 = 3 + 5 \cdot 2 = 13$.
:::

Tiyatroda $a_1 = 20$ ve $d = 2$ olduğundan $n$. sırada $a_n = 20 + 2(n - 1) = 2n + 18$ koltuk vardır. @ex:ari-houses içindeki evler için $a_n = 6 + 5(n - 1) = 5n + 1$ olur. $a_1 + (n - 1)d$ ifadesini açarsak $dn + (a_1 - d)$ buluruz. Bu, dizinin S8 anlamındaki genel kuralıdır.

## Bu sayı bir terim mi?

$x$ sayısı, bir $n \ge 1$ doğal sayısı için $a_1 + (n - 1)d = x$ oluyorsa dizinin bir terimidir. Bu birinci dereceden denklemi $n$ için çözer ve sonuca bakarız.

::: example ex:ari-is-term (50 ve 51 koltuklu sıralar)
Tiyatronun $n$. sırasında $2n + 18$ koltuk vardır. $2n + 18 = 50$ denkleminden $n = 16$ buluruz, yani 16. sırada 50 koltuk vardır. $2n + 18 = 51$ denkleminden $n = 16.5$ buluruz. Hiçbir sıranın numarası 16.5 değildir, bu yüzden hiçbir sırada 51 koltuk yoktur. Bütün sıralarda koltuk sayısı çifttir.
:::

::: example ex:ari-term-403
403 sayısı, $7, 11, 15, \dots$ dizisinin bir terimi midir? 500 bir terim mi?

Burada $a_n = 7 + 4(n - 1) = 4n + 3$ olur. $4n + 3 = 403$ denkleminden $n = 100$ buluruz, yani 403 dizinin 100. terimidir. $4n + 3 = 500$ denkleminden $n = 124.25$ buluruz ve bu bir doğal sayı değildir. Demek ki 500 bir terim değildir. Bunu kalanlardan da görebilirsiniz: her terim 4'e bölündüğünde 3 kalanını verir, 500 ise 0 kalanını verir.
:::

## İki terim diziyi belirler

Çoğu zaman $a_1$ ve $d$ bilinmez ama iki terim bilinir. @prop:ari-nth içindeki akıl yürütmenin aynısı, $m$. terimden $n$. terime kadar olan adımlarla, şu sonucu verir.

::: proposition prop:ari-two-terms (İki terimden)
Ortak farkı $d$ olan bir aritmetik dizide, her $m, n \ge 1$ için
$$ a_n = a_m + (n - m)d. $$
Dolayısıyla $m \ne n$ ise $d = \dfrac{a_n - a_m}{n - m}$ olur.
:::

::: proof
@prop:ari-nth gereğince $a_n - a_m = \left(a_1 + (n - 1)d\right) - \left(a_1 + (m - 1)d\right) = (n - m)d$ olur. $m \ne n$ ise $n - m$'ye böleriz.
:::

::: example ex:ari-two-terms (Diziyi bulun)
Bir aritmetik dizinin 4. terimi 17, 10. terimi 35'tir. $a_1$, $d$ ve $a_n$ değerlerini bulun.

4\. terimden 10. terime 6 adım vardır, bu yüzden $d = \frac{35 - 17}{10 - 4} = \frac{18}{6} = 3$ olur. $a_4$'ten 3 adım geriye gidersek, @fig:ari-two-terms içindeki gibi, $a_1 = 17 - 3 \cdot 3 = 8$ buluruz. Böylece $a_n = 8 + 3(n - 1) = 3n + 5$ olur. Kontrol edin: $a_{10} = 35$.
:::

::: figure fig:ari-two-terms {fig=s20-ari-two-terms width=1}
Verilen $a_4 = 17$ ve $a_{10} = 35$ terimleri (içi dolu noktalar). Aralarındaki 6 eşit sıçramanın her biri 3'tür ve $a_4$'ten 3 sıçrama geriye gitmek $a_1 = 8$ verir.
:::

## Kaç terim var?

$13, 17, 21, \dots, 405$ listesinde kaç sayı vardır? Böyle bir liste sonlu bir aritmetik dizidir. $p$ ile başlar, $d$ kadar ilerler ve $q$'da durur.

::: proposition prop:ari-count (Terimleri saymak)
$d \ne 0$ olsun. $p, p + d, p + 2d, \dots, q$ listesi $p$ ile başlayıp $q$ ile biten bir aritmetik dizi ise listede
$$ \frac{q - p}{d} + 1 \text{ terim vardır.} $$
:::

::: proof
Listede $k$ terim olsun. Son terim $k$. terimdir, bu yüzden @prop:ari-nth gereğince $q = p + (k - 1)d$ olur. O zaman $k - 1 = \frac{q - p}{d}$ ve $k = \frac{q - p}{d} + 1$ bulunur.
:::

$13, 17, \dots, 405$ için $\frac{405 - 13}{4} + 1 = 98 + 1 = 99$ terim buluruz. $\frac{q - p}{d}$ sayısı terimler arasındaki aralıkları sayar ve terim sayısı aralık sayısından bir fazladır. @fig:ari-fence aynı gerçeği bir çitle gösteriyor.

::: figure fig:ari-fence {fig=s20-ari-fence width=0.85}
Başından sonuna kadar her 10 m'de bir direği olan 50 m'lik bir çit. Direkler $0, 10, 20, 30, 40, 50$ noktalarında durur: 5 aralık ama 6 direk.
:::

::: pitfall pit:ari-off-by-one (Bir birimlik hata)
Bir kitabın 23. sayfasından 57. sayfasına kadar, iki sayfa da dahil, kaç sayfa vardır? $57 - 23 = 34$ cevabı yanlıştır. Bu, sayfalar arasındaki aralıkları sayar. Sayfalar $23, 24, \dots, 57$ olur ve @prop:ari-count ile $\frac{57 - 23}{1} + 1 = 35$ bulunur. @fig:ari-fence içindeki resimden dolayı buna çit direği hatası deriz.
:::

::: example ex:ari-multiples-of-7 (7'nin katları)
Üç basamaklı kaç sayı 7'nin katıdır?

En küçüğü $105 = 7 \cdot 15$, en büyüğü $994 = 7 \cdot 142$'dir. Katlar, $d = 7$ olan $105, 112, \dots, 994$ listesini oluşturur. Bu listede $\frac{994 - 105}{7} + 1 = 127 + 1 = 128$ terim vardır. Aynı sayıyı çarpanlardan da buluruz: $15, 16, \dots, 142$ listesinde $142 - 15 + 1 = 128$ sayı vardır.
:::

::: check chk:ari-nth-term
1. $-6, -1, 4, 9, \dots$ aritmetik dizisi için $a_{25}$ değerini bulun.
2. Bir aritmetik dizide $a_3 = 10$ ve $a_7 = 30$. $a_1$, $d$ ve $a_{20}$ değerlerini bulun.
3. 200 sayısı, $2, 9, 16, 23, \dots$ dizisinin bir terimi midir? 205 bir terim midir?
4. $100, 97, 94, \dots, 1$ listesinde kaç terim vardır?
:::
