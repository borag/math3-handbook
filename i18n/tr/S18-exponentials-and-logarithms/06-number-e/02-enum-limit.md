---
title: e sayısını yakalamak
source: content/S18-exponentials-and-logarithms/06-number-e/02-enum-limit.md
source_hash: "50dca975"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a_n$ tutarları yükselir. Bu tutarlar $2^n$ gibi her sınırın ötesine mi yükselir, yoksa belli bir sayının altında mı kalır? Bunu cevaplamak için yukarıdan inen ikinci bir dizi kuruyoruz.

## Yukarıdan gelen bir dizi

İkinci dizi şudur:
$$ b_n = \left(1 + \frac1n\right)^{n+1} = a_n \cdot \left(1 + \frac1n\right). $$
Yani $b_n$, aynı büyümenin bir adım fazlasıdır ve her $n$ için $b_n > a_n$ olur. İlk değerler $b_1 = 4$, $b_2 = 3.375$, $b_3 \approx 3.160$ ve $b_5 = 1.2^6 \approx 2.986$'dır.

::: proposition prop:enum-fall (Üstteki dizi azalır)
Her $n \ge 2$ doğal sayısı için $b_{n-1} > b_n$ olur.
:::

::: proof
$\frac{b_{n-1}}{b_n} > 1$ olduğunu gösterelim. @prop:enum-rise önermesinin ispatındaki gibi şu eşitlik geçerlidir:
$$ \frac{b_{n-1}}{b_n} = \frac{\left(\frac{n}{n-1}\right)^n}{\left(\frac{n+1}{n}\right)^{n+1}} = \left(\frac{n^2}{n^2 - 1}\right)^n \cdot \frac{n}{n+1} = \left(1 + \frac{1}{n^2 - 1}\right)^n \cdot \frac{n}{n+1}. $$
Bernoulli eşitsizliğine göre $\left(1 + \frac{1}{n^2 - 1}\right)^n \ge 1 + \frac{n}{n^2 - 1}$ olur. $n^2 - 1 < n^2$ olduğu için $\frac{n}{n^2 - 1} > \frac{n}{n^2} = \frac1n$ olur. Böylece şu eşitsizlik elde edilir:
$$ \frac{b_{n-1}}{b_n} > \left(1 + \frac1n\right) \cdot \frac{n}{n+1} = \frac{n+1}{n} \cdot \frac{n}{n+1} = 1. $$
:::

## Birbirine yaklaşan iki dizi

Şimdi yükselen bir dizimiz ve azalan bir dizimiz var. Her $a_n$, karşılık gelen $b_n$'nin altındadır. Daha fazlası doğrudur: her $a$, her $b$'nin altındadır.

::: proposition prop:enum-between (Her a, her b'nin altındadır)
$m, n \ge 1$ olan bütün doğal sayılar için $a_m < b_n$ olur. Özellikle her $m$ için $2 \le a_m < 3$ olur.
:::

::: proof
$k$, $m$ ile $n$ sayılarının büyüğü olsun. $(a_n)$ dizisi yükselir ve $(b_n)$ dizisi azalır, bu yüzden $a_m \le a_k < b_k \le b_n$ olur. İkinci iddia için, $a_1 = 2$ ve dizi yükseldiği için $a_m \ge 2$ olur. $n = 5$ alalım: $a_m < b_5 = 1.2^6 = 2.985\,984 < 3$.
:::

İki dizi arasındaki fark küçülür. $b_n = a_n \left(1 + \frac1n\right)$ olduğundan şu eşitsizlik geçerlidir:
$$ b_n - a_n = \frac{a_n}{n} < \frac3n. $$
$n = 1000$ için fark $0.003$'ten küçüktür, $n = 10^6$ için $0.000\,003$'ten küçüktür.

Böylece $[a_n, b_n]$ aralıkları iç içedir: her biri öncekinden daha yüksekte başlar ve daha alçakta biter. Uzunlukları her pozitif sayının altına iner (@fig:enum-nested). Bu, Bölüm 3'teki sıkıştırma durumudur ve gerçek sayıların tamlığı (@rem:rexp-complete) bütün aralıklarda bulunan tek bir sayı verir.

::: figure fig:enum-nested {fig=s18-enum-nested width=0.9}
$n = 1, 2, 3, 5, 10, 30$ ve 100 için $[a_n, b_n]$ aralıkları; aynı sayı doğrusunun yukarısında alt alta. Her aralık, üstündekinin içinde kalır ve $2.718\ldots$ noktasındaki kesikli doğru hepsinden geçer.
:::

::: definition def:enum-e (e sayısı)
$n = 1, 2, 3, \dots$ için $\left[\left(1 + \frac1n\right)^n, \left(1 + \frac1n\right)^{n+1}\right]$ aralıklarının hepsinde bulunan tek gerçek sayıya **e sayısı** denir. On ondalık basamağa kadar değeri şudur:
$$ e = 2.718\,281\,828\,4\ldots $$
:::

$e$ sayısı, yıllık $\%100$ faizle yatırılan 1 liranın, faiz giderek daha sık eklendiğinde bir yıl sonunda yaklaştığı tutardır (lira cinsinden). Her $n$ için $a_n < e < b_n$ olur, bu yüzden $a_n$ ve $b_n$, $e$ sayısını $\frac3n$'ten küçük bir hatayla verir. @fig:enum-rows, iki dizinin $e$ sayısına yaklaşmasını gösteriyor.

::: figure fig:enum-rows {fig=s18-enum-rows width=0.85}
$n = 1, \dots, 20$ için altta $(n, a_n)$ ve üstte $(n, b_n)$ noktaları. Alttaki dizi yükselir, üstteki dizi azalır. İkisi de $y = e$ kesikli doğrusuna yaklaşır ve hiçbiri onu geçmez.
:::

::: example ex:enum-decimals (n ne kadar büyük olmalı?)
$a_n$ ile $e$ arasındaki farkın 0.005'ten küçük olduğundan emin olmak için $n$ kaç alınabilir?

$e - a_n < 0.005$ istiyoruz. $e - a_n < b_n - a_n < \frac3n$ olduğundan $n = 600$ işe yarar, çünkü $\frac{3}{600} = 0.005$. Gerçekte $a_{600} \approx 2.7160$ ve $b_{600} \approx 2.7205$ olur, yani $e$ bu ikisinin arasındadır: $2.716 < e < 2.721$. Diziler yavaş yaklaşır: her yeni ondalık basamak için parça sayısını yaklaşık 10 katına çıkarmak gerekir. @sec:enum-series çok daha hızlı bir yol verir.
:::

::: pitfall pit:enum-not-fraction
“$e$ yaklaşık $2.718$'dir, öyleyse $e = \frac{2718}{1000}$.” Hiçbir kesir $e$ sayısına eşit değildir. $\sqrt{2}$ ve $\pi$ gibi $e$ sayısı da irrasyoneldir: ondalık açılımı ne sonludur ne de devirlidir. Euler bunu 1737'de ispatladı. $2.718$ gibi bir ondalık gösterim yalnızca bir yaklaşımdır.
:::

::: check chk:enum-limit
1. $b_4 = \left(\frac54\right)^5$ değerini üç ondalık basamağa kadar hesaplayın. Bu değer $e$ hakkında size ne söylüyor?
2. $a_{10} \approx 2.594$ ve $b_{10} \approx 2.853$ değerleri veriliyor. $e$ sayısını içeren, uzunluğu $0.3$'ten küçük bir aralık verin.
3. $e$ neden $2.7$'ye eşit olamaz? Bir $n$ değeri için $a_n$ ve $b_n$ sayılarını kullanın.
4. $a_n$ ile $b_n$ arasındaki farkın $0.0001$'den küçük olduğu bir $n$ bulmak için $b_n - a_n < \frac3n$ eşitsizliğini kullanın.
:::
