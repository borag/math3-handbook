---
title: "Bölünebilirlik ve eşitsizlikler"
source: content/S20-sequences-and-series/08-proof-by-induction/04-dmn-divisibility.md
source_hash: "16c5c56e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tümevarım yalnızca toplamlar için değildir. Bütün doğal sayılar hakkındaki her önerme, her durum bir sonrakine götürüyorsa, bir domino sırası olabilir. Bu kısımda bölünebilme özelliklerini ve kuvvetler arasındaki eşitsizlikleri ispatlayacağız.

## Bölünebilirlik

Adım için $n + 1$ için yazılan ifadeyi, $n$ için yazılan ifade ile aynı sayıya [[divisible]] olan bir parçanın toplamı olarak yazın.

::: proposition prop:dmn-three (3'ün katı)
$n \ge 1$ olan her doğal sayı $n$ için $n^3 + 2n$ sayısı 3'e bölünebilir.
:::

::: proof
Başlangıç adımı. $n = 1$ için $n^3 + 2n = 3$ olur ve bu sayı 3'e bölünebilir.

Tümevarım adımı. Bir $n \ge 1$ için $n^3 + 2n$ sayısının 3'e bölünebildiğini varsayalım. $(n + 1)^3 + 2(n + 1)$ sayısının 3'e bölünebildiğini göstermeliyiz. Açalım:
$$ (n + 1)^3 + 2(n + 1) = n^3 + 3n^2 + 3n + 1 + 2n + 2 = (n^3 + 2n) + 3(n^2 + n + 1). $$
Birinci parça tümevarım hipotezine göre 3'e bölünebilir, ikinci parça ise bir doğal sayının 3 katıdır. Bu yüzden toplam 3'e bölünebilir.

Tümevarımla, önerme her $n \ge 1$ için doğrudur.
:::

::: proposition prop:dmn-five (5'in kuvvetleri)
$n \ge 1$ olan her doğal sayı $n$ için $5^n - 1$ sayısı 4'e bölünebilir.
:::

::: proof
Başlangıç adımı. $5^1 - 1 = 4$.

Tümevarım adımı. Bir $n \ge 1$ için $5^n - 1$ sayısının 4'e bölünebildiğini varsayalım. O zaman şu eşitlik geçerlidir:
$$ 5^{n + 1} - 1 = 5 \cdot 5^n - 5 + 4 = 5(5^n - 1) + 4. $$
İki parça da 4'e bölünebilir, bu yüzden $5^{n + 1} - 1$ sayısı 4'e bölünebilir. Tümevarımla, önerme her $n \ge 1$ için doğrudur.
:::

İkinci bir ispat [[geometric-sum|geometrik seriyi]] kullanır: $5^n - 1 = (5 - 1)(5^{n - 1} + \dots + 5 + 1)$ ve ilk çarpan 4'tür.

## Daha geç başlayan bir sıra

Bazı önermeler küçük $n$ değerleri için yanlıştır ve belli bir noktadan sonra doğrudur. O zaman domino sırası daha sonraki bir dominodan başlar.

::: theorem thm:dmn-from-m (Bir başlangıç değerinden tümevarım)
$m$ bir doğal sayı olsun ve $n \ge m$ olan her doğal sayı $n$ için $P(n)$ bir açık önerme olsun. $P(m)$ doğruysa ve her $n \ge m$ için $P(n)$ önermesi $P(n + 1)$ önermesini gerektiriyorsa, $P(n)$ her $n \ge m$ için doğrudur.
:::

::: proof
$k \ge 1$ için $Q(k)$, $P(m + k - 1)$ önermesi olsun. O zaman $Q(1)$, $P(m)$ olur ve bu doğrudur. $Q(k)$ doğruysa $P(m + k - 1)$ doğrudur, dolayısıyla $P(m + k)$ doğrudur ve bu $Q(k + 1)$ önermesidir. @thm:dmn-principle uyarınca $Q(k)$ her $k \ge 1$ için doğrudur, bu yüzden $P(n)$ her $n \ge m$ için doğrudur.
:::

Başlangıç değeri 0 olabilir. S18'deki Bernoulli eşitsizliği, yani $r \ge -1$ için $(1 + r)^n \ge 1 + nr$, bu yöntemle $n = 0$'dan başlayarak ispatlandı (@prop:dbl-bernoulli). O ispata yeniden bakın: bir başlangıç adımı, bir tümevarım hipotezi ve bir tümevarım adımı vardır.

## Kuvvetlere karşı kareler

$2^n$ ve $n^2$ sayılarından hangisi daha büyüktür? @fig:dmn-race ilk değerleri gösteriyor.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| $2^n$ | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 |
| $n^2$ | 1 | 4 | 9 | 16 | 25 | 36 | 49 | 64 |

Kuvvet $n = 1$'de kazanır, $n = 2$'de berabere kalır, $n = 3$'te kaybeder, $n = 4$'te berabere kalır, sonra tablodaki her $n$ için kazanır. Tablo bize $n = 1000$ hakkında bir şey söyleyemez ama $m = 5$'ten başlayan tümevarım söyleyebilir.

::: figure fig:dmn-race {fig=s20-dmn-race width=0.55}
$n = 1$ ile $8$ arasında $2^n$ değerleri (noktalar) ve $n^2$ değerleri (halkalar). $n = 5$'ten itibaren noktalar halkaların yukarısındadır ve aradaki fark büyür.
:::

::: proposition prop:dmn-race (2'nin kuvvetleri kareleri geçer)
$n \ge 5$ olan her doğal sayı $n$ için $2^n > n^2$.
:::

::: proof
Başlangıç adımı. $n = 5$ için $2^5 = 32 > 25 = 5^2$.

Tümevarım adımı. Bir $n \ge 5$ için $2^n > n^2$ olduğunu varsayalım. $2^{n + 1} > (n + 1)^2$ olduğunu göstermeliyiz. Tümevarım hipotezine göre $2^{n + 1} = 2 \cdot 2^n > 2n^2$ olur. $2n^2 \ge (n + 1)^2$ olduğunu, yani $n^2 \ge 2n + 1$ olduğunu göstermek yeterlidir. $n \ge 5$ için $n^2 = n \cdot n \ge 5n = 2n + 3n > 2n + 1$ olur. Böylece $2^{n + 1} > 2n^2 > (n + 1)^2$ olur.

@thm:dmn-from-m uyarınca $2^n > n^2$ her $n \ge 5$ için doğrudur.
:::

Adım $n \ge 3$ için işler ama önerme $n = 3$ ve $n = 4$ için yanlıştır. Doğru bir başlangıç adımı olmayan bir adım hiçbir şey ispatlamaz. Başlangıç adımı başlangıç değerinde kontrol edilmelidir ve adım oradan sonra işlemelidir.

## Çarpımlara karşı kuvvetler

$q_n = 1 \cdot 2 \cdot 3 \cdots n$, ilk $n$ doğal sayının çarpımı olsun. İlk değerler $1, 2, 6, 24, 120$'dir. $2^n$ kuvvetleri ise $2, 4, 8, 16, 32$'dir.

::: proposition prop:dmn-product (Çarpımlar 2'nin kuvvetlerini geçer)
$n \ge 4$ olan her doğal sayı $n$ için $1 \cdot 2 \cdots n > 2^n$.
:::

::: proof
Başlangıç adımı. $n = 4$ için $1 \cdot 2 \cdot 3 \cdot 4 = 24 > 16 = 2^4$.

Tümevarım adımı. Bir $n \ge 4$ için $q_n > 2^n$ olduğunu varsayalım. O zaman $q_{n + 1} = q_n \cdot (n + 1) > 2^n (n + 1) > 2^n \cdot 2 = 2^{n + 1}$ olur, çünkü $n + 1 \ge 5 > 2$.

@thm:dmn-from-m uyarınca $q_n > 2^n$ her $n \ge 4$ için doğrudur.
:::

$2^n$ için adımda her yeni çarpan 2'dir. $q_n$ için adımda her yeni çarpan $n + 1$'dir ve bu büyür. Çarpımın kazanmasının nedeni budur.

::: check chk:dmn-divisibility
1. Her $n \ge 1$ için $3^n - 1$ sayısının çift olduğunu tümevarımla ispatlayın.
2. $(n + 1)^3 - (n + 1)$ ifadesini $(n^3 - n)$ ile ikinci bir parçanın toplamı olarak yazın. İkinci parçayı hangi sayı böler?
3. 1 ile 6 arasındaki hangi $n$ değerleri için $3^n > n^3 + 1$ doğrudur? Tümevarımla bir ispat hangi başlangıç değerini gerektirir?
4. $1 \cdot 2 \cdots m > 3^m$ olan en küçük doğal sayı $m$'yi bulun.
:::
