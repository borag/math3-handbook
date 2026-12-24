---
title: Sütunlara göre sayın
source: content/S3-multiplying-and-dividing/02-arrays/02-count-by-columns.md
source_hash: "b7258388"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dizilimin satırları vardır, sütunları da vardır. Aynı dizilimi iki yolla sayabilirsiniz. @fig:arr-count gösterideki sandalyeleri, 3 satır ve her satırda 5 olacak biçimde pullarla gösteriyor. (a) içinde Canan satırlara göre sayıyor: 5, 10, 15. (b) içinde Kim sütunlara göre sayıyor. Her sütunda 3 sandalye var ve 5 sütun var: 3, 6, 9, 12, 15.

::: figure fig:arr-count {fig=s3-arr-count width=1}
Tek dizilim, iki sayma yolu. (a) Satırlara göre: her satırda 5 olan 3 satır. (b) Sütunlara göre: her sütunda 3 olan 5 sütun.
:::

İki kız da 15 sandalye buluyor. İkisi de aynı sandalyeleri sayıyor, bu yüzden aynı sayıyı bulmaları gerekir. Canan $3 \times 5 = 15$ yazıyor. Kim $5 \times 3 = 15$ yazıyor.

::: proposition prop:arr-columns (Satırlar ya da sütunlar)
Her satırında 5 olan 3 satırlı bir dizilimin, her sütununda 3 olan 5 sütunu da vardır. Yani $3 \times 5$ ile $5 \times 3$ aynı şeyleri sayar ve $3 \times 5 = 5 \times 3$ olur.
:::

::: proof (Neden işe yarar)
Her sandalye yalnız bir satırda ve yalnız bir sütundadır. Satırlara göre saydığınızda her sandalyeyi bir kez sayarsınız. Sütunlara göre saydığınızda da her sandalyeyi bir kez sayarsınız. Bu yüzden iki sayım da sandalye sayısını verir.
:::

Bölüm 4 bunun her çarpma için geçerli olduğunu gösterir. Şimdilik bunu daha kolay olan sayımı seçmek için kullanın. Her satırında 10 olan 4 satır için satırlara göre onar onar sayın: 10, 20, 30, 40. Bu, her sütununda 4 olan 10 sütunu saymaktan daha hızlıdır.

::: example ex:arr-muffins (Bir kek kalıbı)
Bir kek kalıbında her satırda 6 göz olan 2 satır var. Altışar sayın, 2 adım: 6, 12. Ya da sütunları sayın: her sütunda 2 olan 6 sütun var, bu yüzden ikişer sayın: 2, 4, 6, 8, 10, 12. İki yol da 12 göz verir.
:::

::: pitfall pit:arr-corner-twice (Her şeyi bir kez sayın)
Eren, 3 satırlı ve her satırı 4 noktalı bir dizilimin üst satırındaki noktaları, sonra birinci sütundaki noktaları sayıyor: $4 + 3 = 7$. Ama köşedeki nokta ikisinde de var, diğer noktalar ise hiçbirinde yok. Ya bütün satırları ya da bütün sütunları sayın.
:::

::: check chk:arr-columns
1. Bir dizilimde, her birinde 2 nesne olan 4 satır var. Kaç sütun var? Her sütunda kaç tane var?
2. Her satırda 10 olan 2 satırlı bir dizilim için iki çarpma yazın. Hepsi kaç tane eder?
3. Her satırda 2 olan 5 satır için hangi sayım daha hızlıdır: satırlara göre mi, sütunlara göre mi?
:::
