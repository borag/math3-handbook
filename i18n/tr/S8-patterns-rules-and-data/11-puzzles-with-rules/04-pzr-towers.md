---
title: Hanoi kuleleri
source: content/S8-patterns-rules-and-data/11-puzzles-with-rules/04-pzr-towers.md
source_hash: "59f65a99"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bulmacada A, B ve C adlı 3 çubuk var. A çubuğunda farklı büyüklükte bazı diskler var ve en büyüğü en altta. Bütün diskleri C çubuğuna taşıyın. İki kural var:

1. Her seferinde bir diski, bir çubuktan başka bir çubuğa taşıyın.
2. Büyük bir diski asla küçük bir diskin üstüne koymayın.

1 diskle 1 hamle yeter. 2 diskle @fig:pzr-two içindeki gibi 3 hamle gerekir.

::: figure fig:pzr-two {fig=s8-pzr-two width=0.85}
İki disk A çubuğundan C çubuğuna 3 hamlede taşınır.
:::

3 diskle 2 diskin hamlelerini kullanın. Üstteki 2 diski B çubuğuna taşıyın: 3 hamle. Büyük diski C çubuğuna taşıyın: 1 hamle. Üstteki 2 diski B'den onun üstüne taşıyın: 3 hamle. Bu, @fig:pzr-three içindeki gibi $3 + 1 + 3 = 7$ hamle eder.

::: figure fig:pzr-three {fig=s8-pzr-three width=0.85}
Üç disk: üstteki 2 disk B çubuğuna, büyük disk C çubuğuna gider, sonra üstteki 2 disk onun üstüne taşınır.
:::

Her yeni disk aynı biçimde çalışır. Önce üstündeki diskleri, sonra yeni diski, sonra üstündeki diskleri yeniden taşıyın. Böylece hamle sayısı iki katına çıkar ve 1 artar.

| Disk | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Hamle | 1 | 3 | 7 | 15 | 31 | 63 |

::: proposition prop:pzr-moves (Kulelerin hamleleri)
Kural “1'den başlayın, her seferinde iki katını alın ve 1 ekleyin”dir. Her hamle sayısına 1 ekleyin: 2, 4, 8, 16, 32 ve 64 elde edersiniz ve bunların her biri kendinden öncekinin iki katıdır. Bu yüzden $n$ disk için hamle sayısı, $n$ tane ikinin çarpımı olan $2 \times 2 \times \dots \times 2$ sayısından 1 eksiktir: $2 \times 2 \times \dots \times 2 - 1$.
:::

::: example ex:pzr-ten (On disk)
10 diskle 10 tane ikiyi çarpın: $2 \times 2 \times \dots \times 2 = 1024$. Bulmaca $1024 - 1 = 1023$ hamle sürer.
:::

::: pitfall pit:pzr-add-two (Hamleler aynı sıçramayla artmaz)
Canan 1, 3 sayılarını görüyor ve her seferinde 2 artarak 3 disk için 5 tahmin ediyor. Oysa sıçramalar 2, 4, 8, 16'dır: iki katına çıkar. “2 ekleyin” kuralını değil, “iki katını alın ve 1 ekleyin” kuralını kullanın.
:::

::: check chk:pzr-towers
1. 7 disk kaç hamle ister?
2. 4 diskle en büyük disk kaç kez hareket eder?
3. 3 diskle en küçük disk 1, 3, 5 ve 7. hamlelerde hareket eder. 4 diskle en küçük disk hangi hamlelerde hareket eder?
:::
