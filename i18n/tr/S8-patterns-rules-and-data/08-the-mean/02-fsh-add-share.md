---
title: Önce toplayın, sonra paylaştırın
source: content/S8-patterns-rules-and-data/08-the-mean/02-fsh-add-share.md
source_hash: "df5e2f7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kuleler uzunken eşitlemek yavaştır. Daha hızlı bir yol var. Eren bir küp taşıdığında küplerin toplam sayısı değişmez. O hâlde bütün küpleri bir araya koyun ve eşit olarak paylaştırın. Elmalar için: $7 + 3 + 6 + 4 = 20$ ve $20 \div 4 = 5$.

::: proposition prop:fsh-mean (Önce toplayın, sonra paylaştırın)
Bir sayı listesinin aritmetik ortalamasını bulmak için sayıları toplayın ve toplamı sayıların adedine bölün:
$$\text{ortalama} = \text{toplam} \div \text{sayıların adedi}.$$
Yani toplam, ortalama ile sayıların adedinin çarpımıdır.
:::

::: proof (Neden işe yarar)
Kuleleri eşitlerken her hamlede bir kuleden bir küp alınır ve başka bir kuleye konur. Küplerin toplam sayısı aynı kalır. Sonunda bütün kulelerin yüksekliği aynıdır ve kuleler birlikte toplamın tamamını taşır. Bu yüzden her biri toplamın kule sayısına bölümü kadar küp taşır. Bu yükseklik, aritmetik ortalamadır.
:::

::: example ex:fsh-spelling (Yazım sınavları)
Eren'in beş yazım sınavındaki puanları 8, 6, 9, 7 ve 10'dur. Toplam $8 + 6 + 9 + 7 + 10 = 40$ eder. 5 puan var, bu yüzden aritmetik ortalama $40 \div 5 = 8$ olur.
:::

::: example ex:fsh-decimal (Doğal sayı olmayan bir ortalama)
Beş ailenin 1, 2, 2, 0 ve 3 çocuğu var. Toplam 8'dir ve 5 aile var, bu yüzden aritmetik ortalama $8 \div 5 = 1.6$ çocuktur. Hiçbir ailenin 1.6 çocuğu yoktur ama ortalama yine de eşit bir paydır: 8 çocuk 5 aile arasında paylaştırılmıştır.
:::

@fig:fsh-goals içindeki resimde Eren'in takımının beş maçta attığı gollere bakın. 2. maçta takım gol atmadı, bu yüzden kulesinde küp yok.

::: figure fig:fsh-goals {fig=s8-fsh-goals width=0.66}
Beş maçtaki goller: 2, 0, 3, 1 ve 4. Aritmetik ortalama 2'dir ve kesikli çizgiyle gösterilir. 2. maçın kulesi yoktur ama o maç yine de sayılır.
:::

::: pitfall pit:fsh-zero (Sıfırı dışarıda bırakmak)
Kim golleri toplar: $2 + 0 + 3 + 1 + 4 = 10$. Sonra yalnızca görebildiği 4 kuleyi sayar ve $10 \div 4 = 2.5$ bulur. Oysa 5 maç vardı. 0 gollü bir maç yine de bir maçtır. Aritmetik ortalama $10 \div 5 = 2$ gol olur.
:::

::: check chk:fsh-add-share
1. 12, 15, 9 ve 16 sayılarının aritmetik ortalamasını bulun.
2. Kim beş gün boyunca 20, 35, 0, 25 ve 30 dakika kitap okuyor. Günlük ortalama süre kaç dakikadır?
3. 3, 4 ve 4 sayılarının aritmetik ortalamasını bulun. Bu bir doğal sayı mıdır?
:::
