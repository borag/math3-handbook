---
title: "Değişken uzunluklu kodlar"
source: content/C6-signal-processing/08-image-processing/09-imgp-link-d12.md
source_hash: "520d154c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@alg:imgp-jpeg dosyaya yuvarlanmış sayılar koyar ve bunların çoğu $0$'dır. Son adımı, yani bunların bitlerle kodunu, D12 ile bağlıyoruz.

## JPEG'in son adımı {#sec:imgp-d12-link link=D12}

Bir [[prefix-code|önek kodu]] bir alfabenin her harfine bitlerden oluşan bir kelime verir, öyle ki hiçbir kelime başka bir kelimeyle başlamaz (@def:grd-prefix-code). Demek ki bir okuyucunun kelimeler arasında işaretlere ihtiyacı yoktur. $\ell_1, \dots, \ell_n$ uzunlukları $\sum_i 2^{-\ell_i} \le 1$ eşitsizliğini sağlamalıdır (@prop:grd-kraft).

Huffman algoritması (@alg:grd-huffman), verilen sıklıklar için en iyi uzunlukları bulur (@thm:grd-huffman). Örneğin yuvarlanmış $100$ katsayının değerlerinin ve sıklıklarının şu tablodaki gibi olduğunu varsayalım.

| Değer | $0$ | $1$ | $-1$ | $2$ | $-2$ |
| --- | --- | --- | --- | --- | --- |
| Sıklık | $50$ | $20$ | $20$ | $5$ | $5$ |

Algoritma önce sıklığı $5$ olan iki harfi birleştirir, sonra sıklığı $20$ olan bir harfi, sonra öbürünü, sonra da $0$ harfini katar. Uzunluklar $1, 2, 3, 4, 4$'tür. Maliyet $50 \cdot 1 + 20 \cdot 2 + 20 \cdot 3 + 5 \cdot 4 + 5 \cdot 4 = 190$ bittir. Her değer için üç bit kullanan bir kod $300$ bit gerektirir.

JPEG bunu sayıların sırasıyla iyileştirir [@wallace1992]. Bir bloğu köşegenler boyunca, yavaş kosinüslerden hızlı olanlara doğru okur. Demek ki sıfırlar uzun koşular hâlinde gelir ve tek bir harf, bir sıfır koşusunu sonraki sayının büyüklüğüyle birlikte betimler. Başka bir harf, arkadan yalnızca sıfırların geldiğini söyler. Bir bloğun ilk katsayısı önceki bloğunkine yakındır, dolayısıyla dosya farkı tutar.

::: check chk:imgp-link-d12
1. Örnekteki kod için $\sum_i 2^{-\ell_i}$'yi hesaplayın.
2. Bir alfabenin beş değerinin hepsinin sıklığı aynı, $20$'dir. Huffman algoritması $100$ sayı için kaç bit gerektirir?
3. @alg:imgp-jpeg içindeki ölçek büyür. Kod aynı olduğu hâlde dosyalar neden küçülür?
:::
