---
title: Onluk ve birliklere ayırın
source: content/S3-multiplying-and-dividing/08-big-times-small/02-split-tens-and-ones.md
source_hash: "a8cb0322"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her otobüste 32 koltuk var: 3 onluk ve 2 birlik. @fig:bts-split 3 otobüsü, onluk taban blokları ile 3 satır olarak gösteriyor. 3 satırın çubukları $3 \times 30 = 90$ eder. 3 satırın birlikleri $3 \times 2 = 6$ eder. Yani $3 \times 32 = 90 + 6 = 96$.

::: figure fig:bts-split {fig=s3-bts-split width=0.75}
$3 \times 32$: her biri 3 çubuk ve 2 birlik içeren 3 satır. Çubuklar 90, birlikler 6 eder.
:::

::: proposition prop:bts-split (Her parçayı çarpın)
Onluk ve birlikten oluşan bir sayıyı küçük bir sayıyla çarpmak için onlukları çarpın, birlikleri çarpın ve iki çarpımı toplayın. Örneğin $3 \times 32 = 3 \times 30 + 3 \times 2 = 90 + 6 = 96$.
:::

::: proof (Neden işe yarar)
32'lik her grup, 30'luk bir grup ve 2'lik bir gruptur. Yani 32'lik 3 grup, 30'luk 3 grup ve 2'lik 3 gruptur. Önce bütün çubukları, sonra bütün birlikleri sayın ve toplayın.
:::

::: example ex:bts-legs-of-ants (Karıncaların bacakları)
Bir karıncanın 6 bacağı var. 14 karıncanın kaç bacağı var? Çarpanların yerini değiştirin: $6 \times 14 = 6 \times 10 + 6 \times 4 = 60 + 24 = 84$. Yani 14 karıncanın 84 bacağı var.
:::

::: pitfall pit:bts-only-tens (Birlikleri de çarpın)
Eren $3 \times 32 = 90 + 2 = 92$ yazıyor. Onlukları çarpmış ama birlikleri çarpmamış. Her otobüste 2 koltuk daha var, bu yüzden 3 otobüste 2 değil, $3 \times 2 = 6$ koltuk daha vardır.
:::

::: check chk:bts-split
1. 34'ü onluk ve birliklere ayırarak $2 \times 34$ işlemini bulun.
2. $4 \times 21$ ve $3 \times 13$ işlemlerini bulun.
3. Bir haftada 7 gün var. 12 haftada kaç gün vardır?
:::
