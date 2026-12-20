---
title: Ritmik saymak
source: content/S1-numbers-to-100/09-a-hundred/03-skip-count.md
source_hash: "b8f41d20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çorapları sayarken onları çiftler hâlinde sayabilirsiniz: 2, 4, 6, 8. Yalnızca her ikinci sayıyı söylersiniz. Böyle saymaya **ritmik saymak** denir. İkişer, beşer ve onar ritmik sayabilirsiniz. @fig:skip-count-line içindeki resme bakın. Doğru üzerindeki her sıçrama, aradaki sayıların üzerinden atlar.

::: figure fig:skip-count-line {fig=s1-skip-count-line width=0.99}
Sayı doğrusunda ritmik saymak: (a) ikişer, (b) beşer, (c) onar.
:::

Ritmik saymak hızlıdır ve büyük bir grubu hiçbir şeyi iki kez saymadan saymanıza yardım eder. Önce nesneleri aynı büyüklükte gruplara ayırın. Sonra her grup için bir sayı söyleyin.

Yüzlük tabloda beşer saydığınızda söylediğiniz sayılar bir örüntü oluşturur. @fig:skip-count-chart içindeki resme bakın. Beşer saydığınızda iki sütunu boyarsınız: 5 ile biten sayıları ve 0 ile biten sayıları. Onar saydığınızda söylediğiniz sayıların hepsi 0 ile biter. Bu sayılar son sütunu oluşturur.

::: figure fig:skip-count-chart {fig=s1-skip-count-chart width=0.47}
Beşer sayın: renkli sayılar. Onar sayın: halkalı sayılar.
:::

::: pitfall pit:skip-first-group (İlk grupla başlayın)
Çiftleri ritmik sayarken ilk çift 1 değil, 2'dir. Her gruptan sonra o âna kadarki nesne sayısını söylersiniz. Yani 3 çift için “2, 4, 6” deyin: 6 nesne vardır.
:::

::: example ex:count-hands (Parmakları sayın)
Dört çocuk iki elini de kaldırıyor ve her el 5 parmak gösteriyor. 8 el var. Her el için bir sayı söyleyerek beşer sayın: 5, 10, 15, 20, 25, 30, 35, 40. 40 parmak var.
:::

::: check chk:skip-count
1. 2'den 20'ye kadar ikişer sayın.
2. 5'ten 50'ye kadar beşer sayın.
3. Hangi sayı eksik: 10, 20, 30, ?, 50?
:::
