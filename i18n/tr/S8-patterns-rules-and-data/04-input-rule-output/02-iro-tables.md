---
title: Girdi ve çıktı tabloları
source: content/S8-patterns-rules-and-data/04-input-rule-output/02-iro-tables.md
source_hash: "6b16f31a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir makineye birçok sayı koyduğunuzda bir tablo, sayıları karıştırmamanıza yardım eder. Girdilerin bir satırda, çıktılarının onun altındaki satırda yer aldığı tabloya **girdi-çıktı tablosu** denir. @fig:iro-table, “$\times 3$, sonra $+ 1$” makinesini tablosuyla gösteriyor.

::: figure fig:iro-table {fig=s8-iro-table width=1}
“$\times 3$, sonra $+ 1$” makinesi ve girdi-çıktı tablosu. Üst satırdaki her girdinin çıktısı onun altındadır.
:::

4, 7, 10, 13, 16 çıktıları, Bölüm 2'deki kare sıralarının çöp sayılarıdır. Girdi adım numarasıdır, çıktı da çöp sayısıdır. Yani büyüyen bir örüntünün tablosu, bir makinenin tablosudur.

::: example ex:iro-fill (Bir tabloyu doldurun)
“$\times 5$” makinesinin tablosu şöyledir:

| girdi | 1 | 2 | 3 | 4 | 9 |
|---|---|---|---|---|---|
| çıktı | 5 | 10 | 15 | 20 | 45 |

Girdilerin sıralı olması gerekmez ve birer artması da gerekmez. 9 girdisi için çıktı $9 \times 5 = 45$'tir.
:::

::: example ex:iro-shop (Dükkânda bir tablo)
Bir kurşun kalemin fiyatı 2 lira. Makine “$\times 2$”dir: girdi kalem sayısı, çıktı ödenecek paradır. 3 girdisi 6 çıktısını, 8 girdisi 16 çıktısını verir.
:::

::: pitfall pit:iro-rows (Satırları karıştırmak)
Eren, “$\times 3$, sonra $+ 1$” makinesine 4'ü koyuyor ve üst satıra 13 yazıyor. Üst satır girdiler içindir. 13 çıktısı alt satıra, 4 girdisinin altına yazılır.
:::

::: check chk:iro-tables
1. “$\times 2$, sonra $+ 5$” makinesinin tablosunu 1, 2, 3, 4 ve 10 girdileri için doldurun.
2. Bir tabloda girdiler 1, 2, 3 ve çıktılar 10, 20, 30. Uyan bir kural nedir?
3. Bir otobüs biletinin fiyatı 3 lira. 1'den 5'e kadar bilet için bir tablo yapın.
:::
