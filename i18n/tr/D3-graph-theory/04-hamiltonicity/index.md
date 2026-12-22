---
title: "Dirac'ın ötesinde Hamilton döngüleri"
source: content/D3-graph-theory/04-hamiltonicity/index.md
source_hash: "a1493b12"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1857'de Hamilton bir bulmaca sattı: ikosiyen oyunu. Bir on iki yüzlünün ayrıtları boyunca, her köşeye bir kez uğrayan bir tur bulmak gerekiyordu. @fig:ham-opening içindeki sol çizge bir çözüm gösteriyor. Sağdaki çizge de dokuz yüzlü bir cisimden gelir ama böyle bir tur yoktur. Bu çizgenin her ayrıtı dolu bir noktayı içi boş bir noktaya bağlar, bu yüzden bir tur iki türün arasında sırayla gidip gelmek zorundadır. Beş dolu ve altı içi boş nokta vardır, bu yüzden tur kapanamaz.

::: figure fig:ham-opening {fig=d3-ham-opening width=0.8}
(a) Bir Hamilton döngüsüyle on iki yüzlü. (b) 11 köşesi ve 18 ayrıtı olan Herschel çizgesi. Her ayrıt, 5 dolu köşeden birini 6 içi boş köşeden birine bağlar, bu yüzden çizgenin Hamilton döngüsü yoktur.
:::

D1'de Dirac teoremi ispatlandı: $n \ge 3$ köşeli bir çizgenin bütün dereceleri en az $n/2$ ise çizge bir Hamilton çizgesidir. Bu bölüm iki yönde daha ileri gider. Önce, yine bir Hamilton döngüsü veren daha zayıf koşullar buluruz. Bunlar derece çiftleri üzerine Ore koşulu, Bondy ve Chvátal'ın kapanışı, derece dizisi üzerine Chvátal koşulu ve Chvátal ile Erdős'ün teoremidir. Sonra, bir çizgenin Hamilton döngüsü olmadığını göstermenin yollarını buluruz: bileşen sayımları, dayanıklılık, Petersen çizgesi için eksiksiz bir durum incelemesi ve düzlem çizgeleri için Grinberg formülü. Sonunda Hamilton döngülerini hesaplarız: kesin olarak bir dinamik programla, hızlı olarak bir sezgisel yöntemle.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Ore, Chvátal ve Chvátal-Erdős koşullarıyla ve kapanışıyla bir çizgenin Hamilton çizgesi olduğunu ispatlamak;
- Hamilton döngüleri hakkındaki bir önermeyi Hamilton yolları hakkındaki bir önermeye, ikincisini de birincisine çevirmek;
- bir çizgenin Hamilton döngüsü olmadığını dayanıklılıkla, iki parçalı bir sayımla, bir durum incelemesiyle ya da Grinberg formülüyle göstermek;
- 20 köşeli bir çizgenin Hamilton döngüsünü $2^n n^2$ zamanda kesin olarak, büyük bir rastgele çizgenin Hamilton döngüsünü ise döndürmelerle bulmak.

## Ön koşullar

D1'den [[hamiltonian-cycle|Hamilton döngüleri]], Dirac teoremi (@thm:dirac) ve @fig:dirac-rotation içindeki resmi, @prop:conn-hamilton-components, [[independent-set|bağımsız kümeler]] ve yüzleriyle ve Euler formülüyle birlikte [[plane-graph|düzlem çizgeleri]] gerekir. Bölüm 1'den [[k-connected-graph|bağlantılılık]] $\kappa(G)$, yelpaze lemması (@lem:kcon-fan) ve döngüler üzerine Dirac teoremi (@prop:kcon-dirac-cycle) gerekir.
