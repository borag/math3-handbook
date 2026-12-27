---
title: Bir oyunda ortalama kazanç
source: content/S13-data-and-chance/10-fair-games/02-fair-expected.md
source_hash: "f18295ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sınıf, okul şenliğinde @fig:fair-mean içindeki çarkla bir tezgâh açıyor. Çarkın dört eşit parçası var. Oyuncu bir parçada 6, bir başka parçada 2 kazanır, öbür iki parçada hiçbir şey kazanmaz. Sınıf bir oyun için fiyat seçmeden önce, tezgâhın uzun vadede oyun başına ne kadar ödeme yaptığını bilmelidir.

## Çok sayıda oyun

400 oyun düşünün. Her parça oyunların yaklaşık $\tfrac{1}{4}$'inde gelir, yani yaklaşık 100 kez. Böylece tezgâh toplamda yaklaşık $100 \times 6 + 100 \times 2 + 200 \times 0 = 800$ öder. Oyun başına ortalama kazanç, kazançların toplamının oyun sayısına bölünmesidir: yaklaşık $800 \div 400 = 2$. Aynı sayı olasılıklardan da çıkar: $\tfrac{1}{4} \times 6 + \tfrac{1}{4} \times 2 + \tfrac{1}{2} \times 0 = 2$.

::: definition def:fair-expected (Beklenen değer) {lean="none: the school form of the expectation of a random variable with finitely many values, as a sum of values times probabilities"}
Bir oyunun $w_1, w_2, \ldots, w_k$ farklı kazançlarını sırasıyla $p_1, p_2, \ldots, p_k$ olasılıklarıyla verdiğini varsayın. Burada $p_1 + p_2 + \ldots + p_k = 1$ olsun. Kazancın **beklenen değer**i şudur:
$$E = p_1 \times w_1 + p_2 \times w_2 + \ldots + p_k \times w_k.$$
:::

Her kazanç kendi olasılığıyla çarpılır ve çarpımlar toplanır. Tezgâh için 6, 2 ve 0 kazançlarının olasılıkları $\tfrac{1}{4}$, $\tfrac{1}{4}$ ve $\tfrac{1}{2}$'dir, bu yüzden $E = 2$ olur. Sıradaki önerme, beklenen değeri gerçek oyunların ortalama kazancına bağlar.

::: proposition prop:fair-mean (Ortalama kazanç ve göreli sıklıklar)
Bir oyunu $n$ kez oynayın. $w_1$ kazancı $f_1$ kez, $w_2$ kazancı $f_2$ kez gelsin ve böyle devam ederek $w_k$ kazancı $f_k$ kez gelsin. O zaman oyun başına ortalama kazanç şudur:
$$\tfrac{f_1}{n} \times w_1 + \tfrac{f_2}{n} \times w_2 + \ldots + \tfrac{f_k}{n} \times w_k.$$
:::

::: proof
$w_1$ kazancını veren $f_1$ oyun birlikte $f_1 \times w_1$ öder. Aynı biçimde, $w_2$ kazancını veren oyunlar $f_2 \times w_2$ öder ve böyle devam eder. Bu yüzden bütün kazançların toplamı $f_1 \times w_1 + f_2 \times w_2 + \ldots + f_k \times w_k$ olur. Ortalama kazanç, bu toplamın $n$'ye bölünmesidir. Her terimi $n$'ye bölmek formülü verir.
:::

$\tfrac{f_1}{n}, \ldots, \tfrac{f_k}{n}$ sayıları kazançların göreli sıklıklarıdır. Çok sayıda oyunda her göreli sıklık, kendi kazancının olasılığına yakın bir değere oturur (@sec:frq-settle). Bu yüzden oyun başına ortalama kazanç da beklenen değere yakın bir değere oturur. @fig:fair-mean, tezgâhta 400 oyunluk bir simülasyonu gösteriyor.

::: figure fig:fair-mean {fig=s13-fair-mean width=0.95}
Tezgâhın çarkı ve 400 oyunun her birinden sonraki oyun başına ortalama kazanç. Kesikli bir çizgi 2 olan beklenen değeri işaretler.
:::

10 oyundan sonra ortalama kazanç 3, 50 oyundan sonra 1.36 idi. 400 oyunda 6 kazancı 104 kez, 2 kazancı 92 kez, 0 kazancı 204 kez geldi. Toplam $104 \times 6 + 92 \times 2 = 808$ oldu, bu yüzden ortalama kazanç $808 \div 400 = 2.02$ çıktı. Bu da $E = 2$ değerine yakındır.

::: example ex:fair-die (Bir örnek: zarın üzerindeki sayı)
Bir oyun, zarın üzerindeki sayıyı öder. 1'den 6'ya kadar her kazancın olasılığı $\tfrac{1}{6}$'dir, bu yüzden
$$E = \tfrac{1}{6} \times 1 + \tfrac{1}{6} \times 2 + \ldots + \tfrac{1}{6} \times 6 = \tfrac{21}{6} = 3.5.$$
Çok sayıda oyunda oyuncu oyun başına yaklaşık 3.5 kazanır. Kazançlar burada olduğu gibi eş olasılıklıysa, beklenen değer olası kazançların aritmetik ortalamasıdır.
:::

::: example ex:fair-not-weighted (Örnek olmayan bir durum: olası kazançların aritmetik ortalaması)
Leo tezgâh için olası kazançların aritmetik ortalamasını alıyor: $(6 + 2 + 0) \div 3 = \tfrac{8}{3}$. Bu, beklenen değer değildir, çünkü üç kazanç eş olasılıklı değildir. 0 kazancı, 6 kazancının iki katı sıklıkta gelir, bu yüzden her kazanç kendi olasılığıyla çarpılmalıdır.
:::

## Beklenen değeri bulmak

::: example ex:fair-raffle (Bir çekiliş)
Okul bir çekilişin 100 biletini satıyor. Bir bilet 50, dört bilet onar kazanıyor, öbür biletler hiçbir şey kazanmıyor. Bir biletin kazancının beklenen değerini bulun.

Adım 1. Kazançları ve olasılıklarını sıralayın: 50 için $\tfrac{1}{100}$, 10 için $\tfrac{4}{100}$ ve 0 için $\tfrac{95}{100}$. Kontrol edin: $1 + 4 + 95 = 100$.

Adım 2. Her kazancı kendi olasılığıyla çarpın: $\tfrac{1}{100} \times 50 = 0.5$, $\tfrac{4}{100} \times 10 = 0.4$ ve $\tfrac{95}{100} \times 0 = 0$.

Adım 3. Çarpımları toplayın: $E = 0.5 + 0.4 + 0 = 0.9$.

Ödüllerin değeri birlikte $50 + 40 = 90$ eder ve $90 \div 100 = 0.9$ olur. Beklenen değer, ödülleri biletler arasında eşit olarak paylaştırır.
:::

::: pitfall pit:fair-one-game (Beklenen değer, tek bir oyunun kazancı değildir)
Mai, @ex:fair-die içindeki zarla bir sonraki oyununda 3.5 kazanmayı beklediğini söylüyor. Oysa hiçbir oyun 3.5 ödemez. Çekilişin bir bileti 0, 10 ya da 50 kazanır, hiçbir zaman 0.9 kazanmaz. Beklenen değer bize çok sayıda oyunun ortalama kazancını anlatır, tek bir oyunun kazancını değil.
:::

::: check chk:fair-expected
1. Bir oyun $\tfrac{1}{5}$ olasılıkla 10 öder, aksi hâlde hiçbir şey ödemez. Kazancın beklenen değerini bulun.
2. Bir madenî para atılıyor. Tura 4, yazı 1 öder. Kazancın beklenen değerini bulun.
3. Bir çarkın 3, 6 ve 0 ödeyen üç eşit parçası var. Kazancın beklenen değerini bulun.
4. Leo bir oyunu 50 kez oynuyor ve toplamda 120 kazanıyor. Kazancın beklenen değerini tahmin edin.
:::
