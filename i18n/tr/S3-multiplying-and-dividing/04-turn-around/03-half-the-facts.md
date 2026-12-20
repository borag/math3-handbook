---
title: İşlemlerin yarısı
source: content/S3-multiplying-and-dividing/04-turn-around/03-half-the-facts.md
source_hash: "06b6ca29"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1'den 10'a kadar çarpım tablosunda 100 işlem vardır. Bu, öğrenmek için çok işlemdir. Yer değiştirme kuralı yardımcı olur. @fig:trn-square bütün işlemleri bir karede gösteriyor. Her işlemin köşegenin öbür yanında bir ikizi vardır: $3 \times 7$ ve $7 \times 3$ aynadaki gibi karşılıklı yerlerdedir.

::: figure fig:trn-square {fig=s3-trn-square width=0.85}
$1 \times 1$ ile $10 \times 10$ arasındaki çarpma karesi. 2, 5 ve 10'un tablolarındaki işlemler ve ikizleri koyu renklidir. Köşegenin çevresi çizilmiştir.
:::

::: proposition prop:trn-half (Yarısını öğrenin, hepsini bilin)
$3 \times 7$ işlemini biliyorsanız $7 \times 3$ işlemini de bilirsiniz. Bu yüzden yalnızca köşegenin bir yanındaki işlemleri ve köşegen üzerindeki işlemleri öğrenmeniz yeter: 100 işlem yerine 55 işlem.
:::

::: proof (Neden işe yarar)
$7 \times 3$ gibi köşegenin altındaki bir işlemin ikizi, üstünde $3 \times 7$ olarak durur ve @prop:trn-any-order gereği çarpımları aynıdır. Köşegen üzerinde iki çarpan aynıdır, örneğin $4 \times 4$: böyle bir işlem kendi ikizidir. Köşegende 10 işlem, her yanında 45 işlem vardır. Böylece $10 + 45 = 55$ işlem, 100 işlemin hepsini verir.
:::

Birçok işlemi zaten biliyorsunuz. 2, 5 ve 10'un tabloları karedeki koyu satırları verir. Bunların ikizleri koyu sütunları verir. Geriye kalan işlemler açık renkli karelerdedir ve Bölüm 5 onları öğretir.

::: example ex:trn-know-already (Zaten biliyorsunuz)
$5 \times 7$ kaçtır? Bu, 5 tane yedidir ve 7'nin tablosunu henüz bilmiyorsunuz. Yerlerini değiştirin: $7 \times 5$, 5'in tablosundan 7 tane beştir ve 35 eder. Demek ki $5 \times 7 = 35$.
:::

::: pitfall pit:trn-diagonal (Köşegenin ikizi yoktur)
Kim, her işlemin farklı bir ikizi olduğunu düşünüyor. Ama $6 \times 6$ işleminin yeri değişince yine $6 \times 6$ olur. Köşegendeki işlemler kendi ikizleridir, bu yüzden her biri ayrıca öğrenilmelidir.
:::

::: check chk:trn-half
1. $8 \times 2$ işleminin ikizi nedir? Çarpımı kaçtır?
2. Kendi ikizi olan bir işlemin adını söyleyin.
3. $10 \times 9 = 90$ olduğunu biliyorsunuz. $9 \times 10$ kaçtır?
:::
