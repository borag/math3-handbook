---
title: 100 ile çarpma ve 1000 ile çarpma
source: content/S4-big-numbers/04-multiply-by-ten/02-tens4-times-hundred.md
source_hash: "5cffdebb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim, 100'lük kalem paketlerini sordu. $36 \times 100$'ü bulmak için 10 ile iki kez çarpabilirsiniz. Bu kısımda 100 ile ve 1000 ile çarpmanın rakamlara ne yaptığını göreceksiniz.

## 10 ile çarpma, sonra yine 10 ile çarpma

Yüz, $10 \times 10$'dur. Bu yüzden 100 ile çarpmak için önce 10 ile, sonra yine 10 ile çarpabilirsiniz. @fig:tens4-machine içindeki (a) resmine bakın. 36, 10 ile çarpan bir makineye girer ve 360 olarak çıkar. Sonra 360, ikinci bir 10 ile çarpan makineye girer ve 3600 olarak çıkar.

::: figure fig:tens4-machine {fig=s4-tens4-machine width=0.75}
(a) 36, 10 ile çarpan iki makineden geçer: 360, sonra 3600. (b) 100 ile çarpan tek bir makine 36'yı doğrudan 3600'e götürür.
:::

Art arda iki makine, 100 ile çarpan tek bir makineyle aynı işi yapar, @fig:tens4-machine içindeki (b) resminde olduğu gibi. Yani $36 \times 100 = 3600$'dür ve 100'lük 36 pakette 3600 kalem vardır.

## İki basamak ve üç basamak

10 ile her çarpma, rakamları bir basamak kaydırır. Bu yüzden 100 ile çarpmak rakamları sola doğru iki basamak kaydırır ve iki sıfır onlar ve birler basamaklarını doldurur. @fig:tens4-chart-more içindeki (a) resmine bakın.

::: figure fig:tens4-chart-more {fig=s4-tens4-chart-more width=0.95}
(a) 100 ile çarpma: 36'nın rakamları sola doğru iki basamak kayar ve iki sıfır boş yerleri doldurur: 3600. (b) 1000 ile çarpma: rakamlar sola doğru üç basamak kayar: $36\,000$.
:::

Bin, $10 \times 10 \times 10$'dur. Bu yüzden 1000 ile çarpmak rakamları sola doğru üç basamak kaydırır, @fig:tens4-chart-more içindeki (b) resminde olduğu gibi. Üç sıfır yüzler, onlar ve birler basamaklarını doldurur: $36 \times 1000 = 36\,000$.

::: proposition prop:tens4-hundred-thousand (100 ile çarpma ve 1000 ile çarpma)
Bir doğal sayıyı 100 ile çarptığınızda her rakam sola doğru iki basamak kayar ve iki sıfır boş yerleri doldurur. 1000 ile çarptığınızda her rakam sola doğru üç basamak kayar ve üç sıfır boş yerleri doldurur.
:::

::: proof (Neden işe yarar)
$100 = 10 \times 10$ olduğu için 100 ile çarpmak, @fig:tens4-machine içindeki gibi 10 ile iki kez çarpmaktır. Her seferinde her rakam sola doğru bir basamak kayar (@prop:tens4-times-ten). İki kezden sonra her rakam iki basamak kaymış olur. Aynı biçimde $1000 = 10 \times 10 \times 10$ olduğu için 1000 ile çarpmak her rakamı üç basamak kaydırır.
:::

Bunu Bölüm 1'de gördünüz. Bin tane bin bir milyondur: $1000 \times 1000 = 1\,000\,000$. 1000'deki 1 sola doğru üç basamak kayar, binler basamağından milyonlar basamağına.

::: example ex:tens4-hundred-times (100 ile çarpma ve 1000 ile çarpma)
\(a) $125 \times 100$'ü, (b) $52 \times 1000$'i ve (c) $100 \times 80$'i bulun.

*Cevap.* (a) Rakamlar sola doğru iki basamak kayar: $12\,500$. (b) Rakamlar sola doğru üç basamak kayar: $52\,000$. (c) $100 \times 80$, $80 \times 100$ ile aynıdır. 8 ve 0 rakamları iki basamak kayar: 8000.
:::

::: pitfall pit:tens4-count-zeros (Sayının sıfırlarını koruyun)
Canan $40 \times 100 = 400$ yazıyor. 4'ün arkasına yalnızca bir 0 yazdı. Oysa 40'ta zaten bir 0 var ve o 0 da kayar. 40'ın rakamları sola doğru iki basamak kayar ve iki yeni sıfır gelir: 4000. Kontrol edin: 40 yüzlük 4 binliktir.
:::

::: check chk:tens4-times-hundred
1. $27 \times 100$'ü ve $27 \times 1000$'i bulun.
2. 100'lük 50 pakette kaç kalem var?
3. Hangisi daha büyük: $45 \times 100$ mü, $450 \times 10$ mu?
:::
