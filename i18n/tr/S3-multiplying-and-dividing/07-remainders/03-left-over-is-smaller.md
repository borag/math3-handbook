---
title: Kalan küçüktür
source: content/S3-multiplying-and-dividing/07-remainders/03-left-over-is-smaller.md
source_hash: "67b9a635"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan 17 sayma pulunu 5'erli gruplara ayırıyor. 2 grup yapıyor ve “7 kaldı” diyor. @fig:rem-smaller ile gösterilen resme bakın. (a) kısmında, kalan 7 pulun içinde 5'li bir grup daha var. (b) kısmında Canan 3 grup yapıyor ve 2 pul kalıyor. Şimdi kalan pullarla 5'li bir grup yapılamıyor.

::: figure fig:rem-smaller {fig=s3-rem-smaller width=0.9}
5'erli gruplara ayrılan 17 pul: (a) 2 grup ve 7 kalan, işlem bitmemiştir; (b) 3 grup ve 2 kalan.
:::

::: proposition prop:rem-smaller (Kalan daha küçüktür)
Bir bölmede kalan, her zaman böldüğünüz sayıdan küçüktür. Örneğin 5'e böldüğünüzde kalan 0, 1, 2, 3 ya da 4 olur.
:::

::: proof (Neden işe yarar)
Geriye 5 ya da daha fazla pul kalsaydı, bir 5'li grup daha yapabilirdiniz. Bu yüzden ancak 5'ten az pul kalınca durursunuz.
:::

::: example ex:rem-divide-by-two (2'ye bölmede kalanlar)
2'ye böldüğünüzde kalan 0 ya da 1 olur. $8 \div 2 = 4 \text{ kalan } 0$ olduğundan 8 pulun hepsi ikişer ikişer eşleşir. $9 \div 2 = 4 \text{ kalan } 1$ olduğundan bir pulun eşi olmaz.
:::

::: pitfall pit:rem-too-big (Fazla büyük bir kalan)
Eren $20 \div 6 = 2 \text{ kalan } 8$ yazıyor. Ama 8, 6'dan büyüktür, bu yüzden bir 6'lı grup daha yapılabilir. $3 \times 6 = 18$ ve 2 kalır: $20 \div 6 = 3 \text{ kalan } 2$.
:::

::: check chk:rem-smaller
1. 3'e böldüğünüzde hangi kalanları bulabilirsiniz?
2. $19 \div 4 = 3 \text{ kalan } 7$ doğru mu? Değilse düzeltin.
3. $11 \div 2$ ve $12 \div 2$ işlemlerini bulun.
:::
