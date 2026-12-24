---
title: Noktadan sonraki rakamları sayın
source: content/S6-decimals-and-percent/05-multiplying-decimals/04-dmul-count-places.md
source_hash: "15f99f22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Küçük kareler çizmek zaman alır. Bir kural, iki ondalık gösterimin çarpımını kısa sürede verir ve alan modeli kuralın neden işe yaradığını gösterir.

## Çarpın, sonra sayın

Şu çarpımlara bakın. Her satırda rakamlar $23 \times 14 = 322$ çarpımının rakamlarıdır. Yalnızca noktanın yeri değişir.

| Çarpma | Çarpanlarda noktadan sonraki rakamlar | Çarpım | Çarpımda noktadan sonraki rakamlar |
|---|---|---|---|
| $23 \times 14$ | $0 + 0$ | 322 | 0 |
| $2.3 \times 14$ | $1 + 0$ | 32.2 | 1 |
| $2.3 \times 1.4$ | $1 + 1$ | 3.22 | 2 |
| $0.23 \times 1.4$ | $2 + 1$ | 0.322 | 3 |

Bir çarpandaki noktadan sonraki her rakam çarpımı 10 kat küçültür. Bu yüzden çarpımın noktadan sonra bir rakamı daha olur.

::: proposition prop:dmul-count-places (Noktadan sonraki rakamları sayın)
İki ondalık gösterimi çarpmak için onları nokta olmadan, doğal sayılar gibi çarpın. Sonra iki çarpanda noktadan sonraki rakamları birlikte sayın. Çarpımın noktadan sonra o kadar rakamı olur.
:::

::: proof (Neden işe yarar)
2.3, 23 tane onda birdir. 1.4 ise 14 tane onda birdir. Onda birin onda biri yüzde birdir. @fig:dmul-area-tenths içindeki küçük kareler bunu gösterir. Böylece $2.3 \times 1.4$, $23 \times 14 = 322$ tane yüzde bir eder, bu da 3.22'dir. Aynı biçimde, yüzde birler çarpı onda birler binde birler verir. Bir çarpandaki noktadan sonraki her rakam, çarpımda noktadan sonra bir rakam daha verir.
:::

Bu çarpımı bir alan modeliyle kontrol edebilirsiniz. @fig:dmul-split içinde 2.3'e 1.4'lük bir dikdörtgen dört parçaya bölünmüştür: 2'ye 1, 0.3'e 1, 2'ye 0.4 ve 0.3'e 0.4.

::: figure fig:dmul-split {fig=s6-dmul-split width=0.7}
2.3'e 1.4'lük bir dikdörtgen. Genişliği 2 ve 0.3'e, yüksekliği 1 ve 0.4'e bölünmüştür. Dört parça 2, 0.3, 0.8 ve 0.12'dir.
:::

Dört parçanın toplamı $2 + 0.3 + 0.8 + 0.12 = 3.22$'dir. Kuralın verdiği çarpım da budur.

## Çarpımdaki sıfırlar

Bazen doğal sayı çarpımının rakamları yetmez. O zaman noktayı koymadan önce çarpımın soluna sıfırlar yazın.

@fig:dmul-zeros, $0.2 \times 0.4$ çarpımını yüzlük karenin üzerinde gösteriyor. Dikdörtgende $2 \times 4 = 8$ küçük kare vardır. Bu 8 tane yüzde birdir, yani 0.08.

::: figure fig:dmul-zeros {fig=s6-dmul-zeros width=0.4}
Bir yüzlük kare. İlk 2 sütun renklidir, alttaki 4 satır taralıdır. İkisinde de olan 8 küçük kare boyanmıştır: $0.2 \times 0.4 = 0.08$.
:::

::: example ex:dmul-zeros (Sıfırlarla doldurun)
$0.2 \times 0.4$ çarpımını kuralla bulun. Doğal sayılar olarak $2 \times 4 = 8$. Çarpımın noktadan sonra $1 + 1 = 2$ rakamı olmalı ama 8'in yalnızca bir rakamı var. 8'i 08 diye yazın ve noktayı koyun: 0.08. Aynı biçimde $0.05 \times 0.3$ için: $5 \times 3 = 15$ ve çarpımın noktadan sonra $2 + 1 = 3$ rakamı olmalı, bu yüzden çarpım 0.015'tir.
:::

::: example ex:dmul-end-zero (Sıfırı atmadan önce sayın)
$2.5 \times 0.4$ çarpımını bulun. Doğal sayılar olarak $25 \times 4 = 100$. Çarpımın noktadan sonra 2 rakamı olmalı, bu yüzden 1.00'dır. Şimdi sondaki sıfırları atın: $2.5 \times 0.4 = 1$. Önce 100'ün sıfırlarını atarsanız yanlış cevap bulursunuz.
:::

::: pitfall pit:dmul-addition-rule (Toplamanın kuralı çarpmanın kuralı değildir)
Toplamada toplamın noktadan sonraki rakam sayısı, daha uzun olan sayınınki kadardır: $0.2 + 0.4 = 0.6$. Çarpmada ise iki çarpandaki rakam sayılarını toplarsınız: $0.2 \times 0.4 = 0.08$. Bazı öğrenciler $0.2 \times 0.4 = 0.8$ yazar. Ama 0.8, 0.4'ün 2 katıdır ve 0.2, 2'den çok daha küçüktür.
:::

::: check chk:dmul-count-places
1. $36 \times 7 = 252$ olduğunu biliyorsunuz. $3.6 \times 0.7$ ve $0.36 \times 0.7$ çarpımlarını bulun.
2. $0.3 \times 0.3$ ve $0.04 \times 0.2$ çarpımlarını bulun.
3. $1.5 \times 0.6$ çarpımını bulun. Çarpımı sondaki sıfırlar olmadan yazın.
:::
