---
title: Bir kez yuvarlayın ve 9'ların üzerinden yuvarlayın
source: content/S4-big-numbers/03-rounding-big-numbers/04-rnd4-once.md
source_hash: "e2288049"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yuvarlarken iki şey yanlış gidebilir: iki kez yuvarlamak ve 9'lar.

## Yalnızca bir kez yuvarlayın

Eren'in 4349'u en yakın yüzlüğe yuvarlaması gerekiyor. Şöyle düşünüyor: “En yakın onluğa 4349, 4350 olur. 4350 de 4400'e yuvarlanır.” Neyin yanlış gittiğini görmek için @fig:s4-rnd4-twice içindeki resme bakın.

::: figure fig:s4-rnd4-twice {fig=s4-rnd4-twice width=1}
4349, 4300'e 49, 4400'e 51 uzaklıktadır. Ortadan öncedir, bu yüzden 4300'e yuvarlanır. Doğrunun üstündeki kesikli yol iki kez yuvarlar: önce 4350'ye, sonra 4400'e gider ve yanlış yüzlükte biter.
:::

4349, 4300'e 49, 4400'e 51 uzaklıktadır. Yani 4300 daha yakındır ve 4349, 4300'e yuvarlanır. Eren önce 4350'ye yuvarlayınca sayıyı tam ortaya taşıdı. Sonra ortadaki sayının kuralı onu yukarı taşıdı. İkinci adım 4349'dan değil, 4350'den başladı.

::: pitfall pit:rnd4-twice (İki kez yuvarlamayın)
Bir basamağa yuvarlamak için sayının kendisini yalnızca bir kez yuvarlayın. Yalnızca yuvarlanan basamaktan hemen sonraki rakama bakın. 4349'da bu rakam onlar basamağındaki 4'tür, bu yüzden aşağı yuvarlayın: 4300. Birler basamağındaki 9'un önemi yoktur.
:::

::: example ex:rnd4-once (Yalnızca sonraki rakam)
$27\,489$'u en yakın binliğe yuvarlayın.

*Cevap.* Binler basamağındaki rakam 7, sonraki rakam 4'tür. Bu yüzden aşağı yuvarlayın: $27\,000$. Sağdaki 8'in ve 9'un önemi yoktur. Sağdan başlayarak adım adım yuvarlarsanız önce $27\,490$, sonra $27\,500$, sonra $28\,000$ bulursunuz ve bu yanlıştır.
:::

## Yuvarlanan basamakta 9 varsa

9960'ı en yakın yüzlüğe yuvarlayın. Yüzler basamağındaki rakam 9'dur. Sonraki rakam, yani onlar basamağındaki rakam 6'dır. Bu yüzden yukarı yuvarlayın: bir yüzlük ekleyin. Ama yüzler basamağındaki rakam zaten 9. @fig:s4-rnd4-nine ne olduğunu gösteriyor.

::: figure fig:s4-rnd4-nine {fig=s4-rnd4-nine width=1}
Üstte: 9960, 9900'e 60, $10\,000$'e 40 uzaklıktadır, bu yüzden $10\,000$'e yuvarlanır. Altta: 99 yüzlük ve bir yüzlük daha 100 yüzlük eder, bu yüzden 9'lar 0 olur ve solda yeni bir basamakta 1 belirir.
:::

9960, 99 yüzlük ve 60'tır. Bir yüzlük daha eklenince 100 yüzlük olur ve 100 yüzlük $10\,000$ eder. Sayı doğrusunda 9960, 9900 ile $10\,000$ arasındadır ve $10\,000$'e daha yakındır. Bu yüzden 9960, $10\,000$'e yuvarlanır. Yuvarlanmış sayının beş basamağı vardır, 9960'tan bir fazla.

Bu, bir eklediğinizde 9'ların elde vermesiyle aynıdır: $99 + 1 = 100$. Her 9, 0 olur ve 1 soldaki sonraki basamağa geçer.

::: example ex:rnd4-nines (Yuvarlanan basamakta 9 varsa)
$39\,700$'ü en yakın binliğe, $996\,000$'i en yakın on binliğe yuvarlayın.

*Cevap.* $39\,700$'de binler basamağındaki rakam 9, sonraki rakam 7'dir, bu yüzden yukarı yuvarlayın. 39 tane binlik ve bir binlik daha 40 tane binlik eder: $40\,000$. $996\,000$'de on binler basamağındaki rakam 9, sonraki rakam 6'dır, bu yüzden yukarı yuvarlayın. 99 tane on binlik ve bir on binlik daha 100 tane on binlik eder: $1\,000\,000$.
:::

::: check chk:rnd4-once
1. 2449'u en yakın yüzlüğe yuvarlayın.
2. 6951'i en yakın yüzlüğe ve en yakın onluğa yuvarlayın.
3. $199\,800$'ü en yakın binliğe yuvarlayın.
:::
