---
title: Kaç el sıkışma olur?
source: content/S8-patterns-rules-and-data/11-puzzles-with-rules/02-pzr-handshakes.md
source_hash: "c04086bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Beş arkadaş buluşuyor. Her arkadaş diğerlerinin her biriyle bir kez el sıkışıyor. Kaç el sıkışma olur?

Önce küçük sayılarla deneyin. @fig:pzr-hands içindeki gibi her kişiyi bir nokta, her el sıkışmayı iki nokta arasındaki bir çizgi olarak çizin. Sonra sonuçları bir tabloya yazın.

::: figure fig:pzr-hands {fig=s8-pzr-hands width=0.9}
Her el sıkışma için bir çizgi. 2 kişi 1, 3 kişi 3, 4 kişi 6 ve 5 kişi 10 el sıkışma yapar.
:::

| Kişi | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- |
| El sıkışma | 1 | 3 | 6 | 10 | 15 |

El sıkışmalar, @sec:grw-square-triangle kısmındaki üçgensel sayılardır. Gruba katılan yeni bir kişi, orada bulunan herkesle el sıkışır. Böylece 6. kişi 5 el sıkışma ekler ve $10 + 5 = 15$ olur. Büyük bir grup için harfli bir kural daha hızlıdır.

::: proposition prop:pzr-hands (El sıkışma kuralı)
$n$ kişi diğerlerinin her biriyle bir kez el sıkıştığında $n \times (n - 1) \div 2$ el sıkışma olur.
:::

::: proof
$n$ kişinin her biri $n - 1$ el sıkar. Bu, $n \times (n - 1)$ el sıkma eder. Ama her el sıkışmada iki el vardır, bu yüzden her el sıkışmayı iki kez saymış olduk. Sonucu ikiye bölün.
:::

::: example ex:pzr-class (30 kişilik bir sınıf)
30 çocuklu bir sınıfta $30 \times 29 \div 2 = 435$ el sıkışma olur. Kuralı 5 kişiyle kontrol edin: $5 \times 4 \div 2 = 10$, tıpkı @fig:pzr-hands içinde olduğu gibi.
:::

::: pitfall pit:pzr-twice (Her el sıkışma iki kez sayılır)
Eren şöyle diyor: “5 kişinin her biri 4 el sıkıyor, yani 20 el sıkışma olur.” Ama Kim Canan'la el sıkıştığında bu tek bir el sıkışmadır. Eren onu bir kez Kim için, bir kez de Canan için saydı. 10 bulmak için 20'yi ikiye bölün.
:::

::: check chk:pzr-handshakes
1. 10 kişi kaç el sıkışma yapar?
2. 8 takımlı bir futbol liginde her takım diğer takımların her biriyle bir kez oynuyor. Kaç maç olur?
3. Bir grup 21 el sıkışma yaptı. Grupta kaç kişi vardı?
:::
