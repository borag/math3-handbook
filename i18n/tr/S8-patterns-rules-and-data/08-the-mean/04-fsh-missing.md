---
title: Eksik bir sayıyı bulun
source: content/S8-patterns-rules-and-data/08-the-mean/04-fsh-missing.md
source_hash: "138ccd8c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim bu dönem dört sınava girdi. İlk üç sınavda 6, 8 ve 5 aldı, dördüncü sınavın kâğıdını ise kaybetti. Öğretmeni, “Ortalaman 7.” diyor. Kim 4. sınavdan kaç aldı? @fig:fsh-missing problemi gösteriyor.

::: figure fig:fsh-missing {fig=s8-fsh-missing width=0.62}
Kim'in 6, 8 ve 5 puanları ve kayıp puan için kesik çizgili bir kule. Dört puanın aritmetik ortalaması 7'dir.
:::

@prop:fsh-mean kuralını tersinden kullanın. Toplam, aritmetik ortalama ile puan sayısının çarpımıdır: $7 \times 4 = 28$. Bildiği üç puanın toplamı $6 + 8 + 5 = 19$'dur. Bu yüzden kayıp puan $28 - 19 = 9$'dur. Kontrol edin: $6 + 8 + 5 + 9 = 28$ ve $28 \div 4 = 7$.

Bunu, Bölüm 7'deki gibi bir kutulu denklem olarak yazabilirsiniz: $(6 + 8 + 5 + \square) \div 4 = 7$. Parantez, önce toplamanız gerektiğini söyler. “$\div 4$” adımını geri alın: $19 + \square = 28$. O zaman $\square = 9$.

::: example ex:fsh-next (Sıradaki sayı ne olmalı?)
Eren'in 4 maç sonundaki aritmetik ortalaması 3 gol, yani toplam $4 \times 3 = 12$ golü var. 5 maç sonunda ortalamasının 4 gol olmasını istiyor. Bunun için toplam $5 \times 4 = 20$ gol gerekir. Bu yüzden 5. maçta $20 - 12 = 8$ gol atmalıdır.
:::

::: example ex:fsh-add-one (Bir listeye sayı ekleyin)
5, 7 ve 9'un aritmetik ortalaması 7'dir. Listeye 7 sayısını ekleyin. Toplam şimdi 28'dir ve 4 sayı vardır, bu yüzden aritmetik ortalama hâlâ 7'dir. Aritmetik ortalamaya eşit yeni bir sayı onu değiştirmez. Daha büyük bir yeni sayı aritmetik ortalamayı yükseltir, daha küçük bir sayı düşürür.
:::

::: pitfall pit:fsh-guess-missing (Eksik sayıyı aritmetik ortalamaya eşit almak)
Eren, aritmetik ortalama 7 olduğu için Kim'in kayıp puanının 7 olması gerektiğini düşünüyor. Kontrol edin: $6 + 8 + 5 + 7 = 26$ ve $26 \div 4 = 6.5$, yani 7 değil. Eksik sayı diğerlerinin eksiğini tamamlamalıdır. Önce toplamı bulun.
:::

::: check chk:fsh-missing
1. Üç sayının aritmetik ortalaması 10'dur. Bunlardan ikisi 8 ve 13'tür. Üçüncü sayı kaçtır?
2. Beş puanın aritmetik ortalaması 6'dır. Bunlardan dördü 5, 7, 4 ve 8'dir. Beşinci puan kaçtır?
3. Sam'in 3 sınav sonundaki aritmetik ortalaması 7'dir. Ortalamasını 8 yapmak için 4. sınavdan kaç almalıdır?
:::
