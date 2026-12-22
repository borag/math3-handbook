---
title: Daha büyük basamaklar
source: content/S4-big-numbers/03-rounding-big-numbers/03-rnd4-big.md
source_hash: "a8836f12"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonraki rakam kuralı her basamakta işe yarar. En yakın on binliğe yuvarlamak için binler basamağındaki rakama bakın. En yakın yüz binliğe yuvarlamak için on binler basamağındaki rakama bakın. En yakın milyona yuvarlamak için yüz binler basamağındaki rakama bakın.

## Bir sayı, birçok cevap

Cevap, yuvarladığınız basamağa göre değişir. @fig:s4-rnd4-places, $24\,873$'ü dört basamağa yuvarlıyor. Her satırda boyalı rakam, bakılacak rakamdır.

::: figure fig:s4-rnd4-places {fig=s4-rnd4-places width=1}
$24\,873$ en yakın onluğa, yüzlüğe, binliğe ve on binliğe yuvarlanmış. Boyalı rakam, yuvarlanan basamaktan sonraki rakamdır.
:::

En yakın onluğa yuvarlamak için birler basamağındaki 3'e bakın: aşağı yuvarlayın, $24\,870$. En yakın yüzlüğe yuvarlamak için onlar basamağındaki 7'ye bakın: yukarı yuvarlayın, $24\,900$. En yakın binliğe yuvarlamak için yüzler basamağındaki 8'e bakın: yukarı yuvarlayın, $25\,000$. En yakın on binliğe yuvarlamak için binler basamağındaki 4'e bakın: aşağı yuvarlayın, $20\,000$.

Basamak büyüdükçe yuvarlanmış sayı daha sade olur ve kesin sayıdan daha uzak olabilir. $24\,870$, $24\,873$'ten yalnızca 3 uzaktadır, ama $20\,000$ 4873 uzaktadır.

## Sayı doğrusunda

@fig:s4-rnd4-big, üç sayıyı daha büyük adımlı sayı doğrularında gösteriyor. Yalnızca uçlardaki sayılar öncekilerden büyüktür.

::: figure fig:s4-rnd4-big {fig=s4-rnd4-big width=1}
(a) $24\,873$, $20\,000$ ile $30\,000$ arasındadır ve $20\,000$'e daha yakındır. (b) $658\,300$, $600\,000$ ile $700\,000$ arasındadır ve $700\,000$'e daha yakındır. (c) $3\,040\,500$, $3\,000\,000$ ile $4\,000\,000$ arasındadır ve $3\,000\,000$'e daha yakındır.
:::

\(a) resminde $24\,873$ ortadaki $25\,000$'den öncedir. Bu yüzden en yakın on binliğe yuvarlanınca $20\,000$ olur. (b) resminde $658\,300$ ortadaki $650\,000$'i geçmiştir. On binler basamağındaki rakam 5'tir, bu yüzden en yakın yüz binliğe yukarı yuvarlanıp $700\,000$ olur. (c) resminde $3\,040\,500$'ün yüz binler basamağındaki rakam 0'dır, bu yüzden en yakın milyona aşağı yuvarlanıp $3\,000\,000$ olur.

::: example ex:rnd4-city (Bir şehir)
Bir şehirde $3\,040\,500$ kişi yaşıyor. Bu sayıyı en yakın yüz binliğe ve en yakın on binliğe yuvarlayın.

*Cevap.* En yakın yüz binliğe yuvarlamak için on binler basamağındaki rakama bakın. Rakam 4'tür, bu yüzden aşağı yuvarlayın: $3\,000\,000$. En yakın on binliğe yuvarlamak için binler basamağındaki rakama bakın. Rakam 0'dır, bu yüzden aşağı yuvarlayın: $3\,040\,000$.
:::

Yuvarlanmış sayıda çok sıfır olduğunda son bölüğü çoğu zaman sözcükle yazarız: $3\,000\,000$, 3 milyondur. $25\,000$ da 25 bindir.

::: pitfall pit:rnd4-wrong-digit (Doğru rakamı bulun)
Kim, $648\,300$'ü en yakın yüz binliğe yuvarlıyor. Büyük 8 rakamını görüyor ve yukarı yuvarlayıp $700\,000$ buluyor. Ama bakılacak rakam, yuvarlanan basamaktan hemen sonra gelen rakamdır: on binler basamağındaki 4. Bu yüzden aşağı yuvarlayın: $600\,000$.
:::

::: check chk:rnd4-big
1. $46\,512$'yi en yakın on binliğe yuvarlayın.
2. $350\,000$'i ve $349\,999$'u en yakın yüz binliğe yuvarlayın.
3. $5\,505\,000$'i en yakın milyona yuvarlayın.
:::
