---
title: Sonsuz sayıda asal vardır
source: content/F1-proofs/09-primes-congruences/02-infinitely-many-primes.md
source_hash: "e23a1d87"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sayılar büyüdükçe asallar seyrekleşir. 100'e kadar 25 asal vardır, 100 ile 200 arasında 21 asal vardır, 900 ile 1000 arasında ise yalnızca 14 asal vardır. 10 000'e kadar 1229 asal vardır, yani yaklaşık sekiz sayıdan biri asaldır. Asallar bir yerde bitiyor mu, yani bir noktadan sonra her sayı bileşik mi oluyor? Öklid bu soruyu yaklaşık 2300 yıl önce yanıtladı ve onun ispatı bugün de her matematikçinin ilk öğrendiği ispattır.

## Öklid teoremi

“Sonsuz sayıda asal vardır” önermesi sonsuz bir kümeden söz eder. Öklid onu yalnızca sonlu listelerden söz eden bir biçimde yazdı: hiçbir sonlu liste bütün asalları içermez.

::: theorem thm:infinitely-many-primes (Öklid teoremi)
Sonsuz sayıda asal vardır. Daha kesin söylersek, asallardan oluşan her sonlu $p_1, \dots, p_k$ listesi için listede olmayan bir asal vardır.
:::

::: lean thm:infinitely-many-primes
:::

İspattan önce fikri bir listeyle deneyin. 2, 3, 5 listesini alın. Çarpın ve 1 ekleyin: $N = 2 \cdot 3 \cdot 5 + 1 = 31$. 31'i 2'ye, 3'e veya 5'e böldüğünüzde kalan 1 olur, yani bunların hiçbiri onu bölmez. Ama 31'in bir asal böleni vardır, burada 31'in kendisi, ve bu asal listede yoktur.

::: proof
$N = p_1 p_2 \cdots p_k + 1$ olsun. O zaman $N \geq 2$ olduğundan $N$'nin bir $q$ asal böleni vardır (@ex:ind-prime-divisor). $q$'nun listede olduğunu varsayalım, örneğin $q = p_i$. O zaman $q$, $p_1 \cdots p_k$ çarpımını böler ve $N$'yi de böler, dolayısıyla $N - p_1 \cdots p_k = 1$ farkını böler. Hiçbir asal 1'i bölmez. Demek ki $q$ listede değildir.
:::

İspat yapıcıdır: her listeden yeni bir asal kurar. Yeni asalın $N$'nin kendisi olması gerekmez. 2, 3, 5, 7, 11, 13 listesi için $N = 30\,031 = 59 \cdot 509$ sayısı bileşiktir ve ispat yeni asal olarak 59 ile 509'u verir.

::: example ex:pc-factorial-plus-one (İspatın ikinci bir biçimi)
İşte @exr:pc-lean-euclid alıştırmasında Lean'de karşılaşacağınız bir çeşitleme. Her $n$ doğal sayısı için $p > n$ olan bir $p$ asalı vardır. $p$, $n! + 1$ sayısının bir asal böleni olsun. $n! + 1 \geq 2$ olduğundan böyle bir bölen vardır. $p \leq n$ ise $p$, $n! = 1 \cdot 2 \cdots n$ çarpımının çarpanlarından biridir, yani $p \mid n!$ olur ve bu durumda $p \mid (n! + 1) - n! = 1$ çıkar. Bu imkânsızdır, dolayısıyla $p > n$. $n = 4$ için: $4! + 1 = 25 = 5 \cdot 5$ ve $5 > 4$.
:::

## Asallar arasındaki boşluklar

Sonsuz sayıda asal olması, asalların sık geldiği anlamına gelmez. Sonraki önerme sayı doğrusunda hiç asal içermeyen aralıklar bulur.

::: proposition prop:pc-prime-gaps (Uzun boşluklar)
Her $n \geq 2$ için ardışık $n - 1$ sayı olan $n! + 2, n! + 3, \dots, n! + n$ sayılarının hepsi bileşiktir.
:::

::: proof
$2 \leq k \leq n$ olsun. O zaman $k \mid n!$ ve $k \mid k$ olduğundan $k \mid n! + k$ olur. $2 \leq k < n! + k$ olduğundan $n! + k$ sayısı bileşiktir.
:::

::: lean prop:pc-prime-gaps
:::

$n = 5$ için önerme 122, 123, 124 ve 125 bileşik sayılarını verir. Daha kısa bloklar çok daha erken çıkar: 24, 25, 26, 27 ve 28 art arda gelen beş bileşik sayıdır. Önerme her uzunlukta bir blok verir ama ilkini vermez.

$x$'e kadar kaç asal vardır? Gauss tablolara bakarak sayının yaklaşık $x / \ln x$ olduğunu tahmin etti ve bu tahmin, yani asal sayı teoremi, 1896'da ispatlandı. $x = 10\,000$ için formül yaklaşık 1086 verir, gerçek sayı ise 1229'dur. İspat için analiz gerekir ve bu bölümün çok ötesindedir. Bölümün sonundaki notlar bir kaynak verir.

::: pitfall pit:pc-euclid-number-prime
@thm:infinitely-many-primes teoreminin ispatı $p_1 \cdots p_k + 1$ sayısının asal olduğunu söylemez. Bu sayılardan bazıları asaldır: 3, 7, 31, 211 ve 2311 asaldır. Ama $30\,031 = 59 \cdot 509$ asal değildir. İspat yalnızca sayının her asal böleninin yeni olduğunu söyler. “$N$ asaldır, çünkü hiçbir $p_i$ onu bölmez” diyen bir ispat yanlıştır, çünkü $N$'nin listede olmayan asal bölenleri olabilir.
:::

::: check chk:pc-infinite
1. İspatı 2, 7 listesine uygulayın. Hangi yeni asalları verir?
2. İspat $N \geq 2$ olduğunu nerede kullanır?
3. @prop:pc-prime-gaps önermesini kullanarak art arda altı bileşik sayı bulun.
:::
