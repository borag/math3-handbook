---
title: Mükemmel sayılar
source: content/T1-elementary-number-theory/05-arithmetic-functions/03-arf-perfect.md
source_hash: "e1f89b7f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yunanlılar bir sayıyı, kendisi dışındaki bölenlerinin, yani öz bölenlerinin toplamına eşit olduğunda ona mükemmel derdi. Yani $6 = 1 + 2 + 3$ ve $28 = 1 + 2 + 4 + 7 + 14$ mükemmeldir. $\sigma$ ile bu koşul $\sigma(n) - n = n$ biçiminde yazılır.

::: definition def:arf-perfect (Mükemmel sayı)
Bir $n$ pozitif tam sayısı, $\sigma(n) = 2n$ ise mükemmeldir. $\sigma(n) > 2n$ ise $n$'ye bol, $\sigma(n) < 2n$ ise eksik denir.
:::

::: lean def:arf-perfect
:::

Böyle bir $n$ sayısına **mükemmel sayı** (perfect number) denir. Her asal sayı eksiktir, çünkü $\sigma(p) = p + 1$'dir. Her asal kuvveti de eksiktir. @fig:arf-sigma-ratio içindeki resim, $n \leq 200$ için $\sigma(n)/n$ oranını gösteriyor. Mükemmel sayıların doğrusu üzerinde yalnızca 6 ve 28 bulunur. Sayıların çoğu bu doğrunun altında kalır; bu aralıkta doğrunun üstündeki bol sayıların hepsi çifttir.

::: figure fig:arf-sigma-ratio {fig=t1-arf-sigma-ratio width=0.95}
$n \leq 200$ için $\sigma(n)/n$ oranı. Mükemmel sayılar 6 ve 28, 2 yüksekliğindeki kesikli doğru üzerindedir. 46 bol sayı (turuncu) bunun üstündedir ve en küçüğü 12'dir. Hepsi çifttir. Asallar $1 + 1/p$ değerinde en alttaki bandı oluşturur.
:::

Tek sayı olan en küçük bol sayı $945 = 3^3 \cdot 5 \cdot 7$'dir ve $\sigma(945) = 40 \cdot 6 \cdot 8 = 1920$ olur. $\sigma(n)/n = \sum_{d \mid n} 1/d$ oranı sınırlı değildir: $n = k!$ için en az $1 + \frac12 + \dots + \frac1k$ olur ve bu toplam sınırsız büyür.

## Öklid ve Euler

Öklid'in M.Ö. 300 dolaylarında yazdığı Öğeler'in IX. kitabındaki son önerme, mükemmel sayılar için bir kural verir [@joyce1996ix36]. Bizim sözlerimizle: $2^p - 1$ asal ise $2^{p-1}(2^p - 1)$ mükemmeldir. Yaklaşık iki bin yıl sonra Euler, her çift mükemmel sayının bu biçimde ortaya çıktığını ispatladı [@euler1849].

::: theorem thm:arf-euclid-euler (Öklid ve Euler)
Bir $n$ çift sayısı, ancak ve ancak $2^p - 1$ asal olmak üzere $n = 2^{p-1}(2^p - 1)$ ise mükemmeldir.
:::

::: proof
$q = 2^p - 1$ asal olsun ve $n = 2^{p-1} q$ alalım. $\sigma$ çarpımsal olduğu ve $q$ tek sayı olduğu için
$$
\sigma(n) = \sigma(2^{p-1}) \sigma(q) = (2^p - 1)(q + 1) = q \cdot 2^p = 2n .
$$
Tersine, $n$ çift bir mükemmel sayı olsun. $n = 2^{k-1} m$ yazalım; burada $k \geq 2$ ve $m$ tek sayıdır. O zaman
$$
2^k m = 2n = \sigma(n) = \sigma(2^{k-1}) \sigma(m) = (2^k - 1) \sigma(m) .
$$
$2^k - 1$ tek sayısı $2^k m$'yi böler ve $2^k$ ile aralarında asaldır, dolayısıyla $m$'yi böler. $m = (2^k - 1) c$ yazalım. O zaman denklem $\sigma(m) = 2^k c = m + c$ verir. $k \geq 2$ olduğundan $c < m$ olur. Yani $m$ ve $c$, toplamı zaten $\sigma(m)$ olan, $m$'nin iki farklı bölenidir. Dolayısıyla $m$'nin başka böleni yoktur. Yalnızca iki böleni olan bir sayı asaldır ve bölenleri 1 ile kendisidir, bu yüzden $c = 1$ ve $m = 2^k - 1$ asaldır. Böylece $n = 2^{k-1}(2^k - 1)$ olur ve bir sonraki önerme gereğince $k$ asaldır.
:::

$2^p - 1$ sayıları, onları inceleyen 17. yüzyıl Fransız rahibi Marin Mersenne'in adını taşır. $M_k = 2^k - 1$ biçimindeki bir sayıya **Mersenne sayısı** (Mersenne number), asal olan bir Mersenne sayısına da **Mersenne asalı** (Mersenne prime) denir.

::: proposition prop:arf-mersenne-prime-exponent (Bir Mersenne asalının üssü)
$2^k - 1$ asal ise $k$ asaldır.
:::

::: proof
$1 < a < k$ olmak üzere $k = ab$ olsun. $x - 1$, $x^b - 1$'i böldüğü için $2^a - 1$ sayısı $(2^a)^b - 1 = 2^k - 1$'i böler. Ayrıca $1 < 2^a - 1 < 2^k - 1$ olduğundan $2^k - 1$ bileşiktir.
:::

::: lean prop:arf-mersenne-prime-exponent
:::

Karşıtı yanlıştır: $2^{11} - 1 = 2047 = 23 \cdot 89$. Böylece çift mükemmel sayılar, Mersenne asallarına birebir karşılık gelir. @fig:arf-perfect-history içindeki resim ilk sekizini listeliyor.

::: figure fig:arf-perfect-history {fig=t1-arf-perfect-history width=0.95}
İlk sekiz Mersenne asalı $2^p - 1$ ve onların mükemmel sayıları $2^{p-1}(2^p - 1)$. İlk dört mükemmel sayı antik çağda biliniyordu. Son sütun, GIMPS listesine göre [@gimps] her Mersenne asalının bulunduğu yılı verir.
:::

Büyük Mersenne sayıları için Lucas ve Lehmer'e ait, hızlı bir asallık testi vardır ve Bölüm 11 bunu ispatlar. 1996'dan beri Great Internet Mersenne Prime Search (GIMPS) bunu birçok bilgisayarda çalıştırıyor. 2024'te bilinen 52. Mersenne asalını, 41 024 320 basamaklı $2^{136279841} - 1$ sayısını buldu [@gimps]. O sırada bilinen en büyük asaldı. Sonsuz sayıda Mersenne asalı olup olmadığını kimse bilmiyor.

## Tek sayı olan mükemmel sayılar ve dost çiftler

Tek sayı olan hiçbir mükemmel sayı bilinmiyor ve böyle bir sayının olmadığını da kimse ispatlamadı. @exr:arf-odd-perfect alıştırması, tek sayı olan her mükemmel sayının en az üç farklı asal çarpanı olduğunu gösterir ve çok daha fazlası bilinir. Bu soru, matematiğin en eski açık problemlerinden biridir.

İlgili bir soru Pisagorculara kadar uzanır. Farklı iki $m$ ve $n$ sayısı, her biri ötekinin öz bölenlerinin toplamıysa, yani $\sigma(m) - m = n$ ve $\sigma(n) - n = m$ ise bir dost çift oluşturur. En küçük çift $(220, 284)$'tür:
$$
220 = 2^2 \cdot 5 \cdot 11, \quad \sigma(220) = 7 \cdot 6 \cdot 12 = 504 = 220 + 284; \qquad 284 = 2^2 \cdot 71, \quad \sigma(284) = 7 \cdot 72 = 504 .
$$
@exr:arf-amicable alıştırması, bu çifti ve başkalarını üreten bir Thābit ibn Qurra kuralı verir. Euler'in makalesi [@euler1849] çok daha fazla çift buldu.

::: check chk:arf-perfect
1. @prop:arf-tau-sigma-formulas ile $496$ ve $8128$'in mükemmel olduğunu kontrol edin.
2. Bilgisayar kullanmadan $2^{15} - 1$ ve $2^{21} - 1$ sayılarının birer çarpanını bulun.
3. $m$ tek sayı ve 3'ün bir kuvveti iken $n = 2^{k-1} m$ mükemmel olur mu? @thm:arf-euclid-euler teoreminin ispatını kullanın.
:::
