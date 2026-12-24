---
title: Onluklar çarpı yüzlükler
source: content/S4-big-numbers/04-multiply-by-ten/04-tens4-tens-and-hundreds.md
source_hash: "a6073ef4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S3'te $3 \times 40$'ı buldunuz: $3 \times 4 = 12$ onluk, yani 120. Bu kısımda iki sayı da sıfırla biter, $30 \times 400$'deki gibi.

## Binlik bloklar

@fig:tens4-array içindeki resme bakın. Resim, S3, Bölüm 9'daki gibi 400 uzunluğunda ve 30 yüksekliğinde bir dikdörtgeni gösteriyor. 400'ü 100'lük 4 parçaya, 30'u 10'luk 3 parçaya kesin. 3 satır ve 4 sütun blok elde edersiniz.

::: figure fig:tens4-array {fig=s4-tens4-array width=0.85}
400 uzunluğunda ve 30 yüksekliğinde, 3 satır ve 4 sütun bloka kesilmiş bir dikdörtgen. Her blok 10 çarpı 100 olduğundan 1000'dir. $3 \times 4 = 12$ blok vardır: $12\,000$.
:::

Her blok 10 çarpı 100 olduğundan $10 \times 100 = 1000$ eder. $3 \times 4 = 12$ blok vardır. Yani dikdörtgen 12 tane binliktir: $30 \times 400 = 12\,000$.

::: proposition prop:tens4-multiples (Önce rakamları, sonra onlukları çarpın)
$30 \times 400$ gibi sıfırla biten iki sayıyı çarpmak için sıfırların önündeki sayıları çarpın: $3 \times 4 = 12$. Sonra iki sayının sonundaki her bir 0 için 10 ile çarpın. Burada üç sıfır var: $12 \times 1000 = 12\,000$.
:::

::: proof (Neden işe yarar)
30, 3 onluktur. 400 de 4 yüzlüktür. @fig:tens4-array içindeki resimde 3 onluk dikdörtgeni 3 satıra, 4 yüzlük de 4 sütuna keser. Böylece $3 \times 4$ blok vardır ve her blok $10 \times 100 = 1000$ eder. 10 ve 100'ün üç sıfırı, 30 ve 400'ün üç sıfırıdır.
:::

::: example ex:tens4-multiples (Onluklar çarpı yüzlükler)
\(a) $20 \times 300$'ü, (b) $60 \times 700$'ü ve (c) $200 \times 3000$'i bulun.

*Cevap.* (a) $2 \times 3 = 6$ ve üç sıfır: 6000. (b) $6 \times 7 = 42$ ve üç sıfır: $42\,000$. (c) $2 \times 3 = 6$ ve beş sıfır: $600\,000$.
:::

::: pitfall pit:tens4-table-zero (Tablodan gelen sıfır)
Eren $50 \times 40 = 200$ yazıyor. $5 \times 4 = 20$ buldu ve arkasına bir 0 koydu. Oysa 50 ve 40'ta iki sıfır var, bu yüzden 20'nin arkasına iki sıfır daha gerekir: $50 \times 40 = 2000$. 20'deki 0 çarpım tablosundan gelir ve iki sıfırdan biri değildir.
:::

## Oyun: Sıfır kartları

Oyuncu sayısı: 2 ya da daha fazla. 1'den 9'a kadar rakam kartları gerekir. Her oyuncu için de bir “0” kartı ve bir “00” kartı gerekir. Hedef $10\,000$'dir.

1. Her oyuncu üç rakam kartı alır.
2. Rakam kartlarınızdan ikisini seçin. 0 kartınızı birinin arkasına, 00 kartınızı ötekinin arkasına koyun. 30 ve 400 gibi iki sayı elde edersiniz.
3. İki sayınızı çarpın ve çarpımı söyleyin.
4. Çarpımı $10\,000$'e en yakın olan oyuncu turu kazanır.
5. Rakam kartlarını geri koyun, karıştırın ve yeniden oynayın.

@fig:tens4-game oyunun bir turunu gösteriyor.

::: figure fig:tens4-game {fig=s4-tens4-game width=0.95}
(a) Eren, 3 ve 4 kartlarını seçti: $30 \times 400 = 12\,000$, bu hedeften 2000 fazladır. (b) Kim, 2 ve 5 kartlarını seçti: $20 \times 500 = 10\,000$, tam hedefte.
:::

Bu turda Eren'in kartları 3, 4 ve 7'ydi. 3 ile 4'ü seçti, çünkü $3 \times 4 = 12$, 10'a yakın. Kim'in kartları 2, 5 ve 8'di ve $2 \times 5 = 10$. Bu turu Kim kazanır.

Oyun hakkında konuşun. 00 kartını hangi rakamın arkasına koyduğunuz fark eder mi? $30 \times 400$'ü ve $300 \times 40$'ı deneyin. $10\,000$'e yaklaşmak için hangi iki rakamı seçmelisiniz?

::: check chk:tens4-tens-and-hundreds
1. $40 \times 200$'ü ve $90 \times 300$'ü bulun.
2. $50 \times 60$'ı ve $500 \times 60$'ı bulun.
3. Oyunda Canan'ın kartları 3, 6 ve 9. Hangi iki kartı seçmelidir?
:::
