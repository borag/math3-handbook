---
title: 4'ün çarpım tablosu
source: content/S3-multiplying-and-dividing/05-more-tables/01-table-of-four.md
source_hash: "83daa45d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$6 \times 4$, 4'lü 6 gruptur. Bunları @fig:mt-fours içindeki gibi 4'lü 6 satır olarak dizin ve her satırı ortadan ikiye bölün. Sol yarı 2'li 6 satırdır, bu da $6 \times 2 = 12$ eder. Sağ yarı da 2'li 6 satırdır. O hâlde $6 \times 4 = 12 + 12 = 24$.

::: figure fig:mt-fours {fig=s3-mt-fours width=0.6}
4'lü 6 satır, 2'li 6 satırdan oluşan iki yarıya bölünmüş.
:::

::: proposition prop:mt-fours (Bir sayının 4 katı, 2 katının iki katıdır)
Bir sayının 4 katı, o sayının 2 katının iki katıdır. Sayının iki katını alın, sonra çıkan sayının da iki katını alın. Örneğin $7 \times 4$: 7'nin iki katı 14'tür, 14'ün iki katı da 28'dir.
:::

::: proof (Neden işe yarar)
4'lü bir grup, iki tane 2'li gruptur. Bu yüzden 4'lü 7 grup, 2'li 7 grup ve 2'li 7 grup daha eder. Bu, $7 \times 2$ ile bir kez daha $7 \times 2$ eder, yani $7 \times 2$'nin iki katıdır.
:::

::: example ex:mt-chairs (Sandalye bacakları)
Bir odada 9 sandalye var ve her sandalyenin 4 bacağı var. $9 \times 2 = 18$ ve 18'in iki katı $18 + 18 = 36$'dır. Demek ki 36 bacak var.
:::

::: pitfall pit:mt-double-twice (İki kez iki katını alın)
Kim şöyle diyor: “$7 \times 4 = 14$.” Kim, 7'nin iki katını almış ve orada durmuş. Ama 14, $7 \times 2$'dir. $7 \times 4$ için 14'ün de iki katını alın: $14 + 14 = 28$.
:::

::: check chk:mt-fours
1. $3 \times 4$, $5 \times 4$ ve $8 \times 4$ işlemlerini iki kez iki katını alarak bulun.
2. Bir arabanın 4 tekerleği var. 6 arabanın kaç tekerleği vardır?
3. 4'ün çarpım tablosunu $1 \times 4$'ten $10 \times 4$'e kadar söyleyin.
:::
