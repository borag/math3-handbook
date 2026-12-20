---
title: Alıştırmalar
source: content/D12-algorithms/02-sorting-selection/exercises.md
source_hash: "2b59aa01"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:srt-heapsort-hand {level=1}
$6, 14, 3, 25, 9, 18, 21, 7, 2$ dizisi üzerinde yığın sıralamasını (@alg:srt-heapsort) çalıştırın. Yığını kurduktan sonraki durumu ve en büyük anahtarın her çıkarılmasından sonraki diziyi yazın, karşılaştırmaları sayın.
:::

::: exercise exr:srt-partition-hand {level=1}
$7, 15, 4, 11, 2, 13, 9, 10$ dizisini @alg:srt-partition ile bölüntüleyin, sonra her parçada son anahtarı pivot alarak hızlı sıralamayı bitirin. Karşılaştırmaları sayın.
:::

::: exercise exr:srt-count-inversions {level=1}
$4, 7, 2, 9, 1, 5$ dizisinin inversiyonlarını listeleyin ve eklemeli sıralamanın tam bu sayıda kaydırma yaptığını kontrol edin. Sonra bir permütasyonun ve tersinin inversiyon sayılarının aynı olduğunu gösterin.
:::

::: exercise exr:srt-stability {level=1}
Eklemeli sıralama, birleştirmeli sıralama, yığın sıralaması, hızlı sıralama ve sayarak sıralamadan hangileri kararlıdır? Kararlı olmayan her biri için, iki eşit anahtar içeren ve onların sırasını değiştiren bir girdi verin.
:::

::: exercise exr:srt-inversions-repeated {level=2}
$a_1, \dots, a_n$ değerleri $\{1, \dots, k\}$ kümesinde bağımsız ve düzgün olsun. $\mathbb{E}[\operatorname{inv}(a)] = n(n-1)(k-1)/(4k)$ olduğunu gösterin.
:::

::: exercise exr:srt-heap-size {level=2}
Yüksekliği $h$ olan bir yığının $2^h$ ile $2^{h+1} - 1$ arasında anahtarı olduğunu gösterin; dolayısıyla $n$ anahtarlı bir yığının yüksekliği $\lfloor \log_2 n \rfloor$'dir.
:::

::: exercise exr:srt-sorted-input {level=2}
1. Son anahtarı pivot alan hızlı sıralamanın, sıralı bir girdide $n(n-1)/2$ karşılaştırma yaptığını gösterin.
2. Bütün anahtarlar eşitken rastgele hızlı sıralamanın $n(n-1)/2$ karşılaştırma yaptığını gösterin. Üç parçalı bölüntüleme bunu nasıl düzeltir?
3. Anahtarlar farklıysa rastgele hızlı sıralamanın ortalamasının girdiye bağlı olmadığını gösterin.
:::

::: exercise exr:srt-min-max {level=2}
@prop:srt-min-max içindeki çift yönteminin her $n \ge 2$ için tam $\lceil 3n/2 \rceil - 2$ karşılaştırma yaptığını gösterin.
:::

::: exercise exr:srt-groups {level=2}
@thm:srt-linear-select ispatını üçlü gruplarla ve yedili gruplarla yeniden yapın. Tümevarımın üçlü gruplarda bozulduğunu, yedili gruplarda işlediğini gösterin.
:::

::: exercise exr:srt-quicksort-recurrence {level=3}
$C(n)$, $n$ farklı anahtar üzerinde rastgele hızlı sıralamanın ortalama karşılaştırma sayısı olsun. $C(n) = n - 1 + \frac2n \sum_{k=0}^{n-1} C(k)$ olduğunu gösterin. İndirgeme bağıntısını çözün ve böylece @thm:srt-quicksort-expected teoremini yeniden ispatlayın. ($n$ ve $n - 1$ için denklemleri sırasıyla $n$ ve $n - 1$ ile çarptıktan sonra birbirinden çıkarın.)
:::

::: exercise exr:srt-randomized-lower {level=3}
Rastgele bir karşılaştırmalı sıralama, karşılaştırmalarını seçmek için rastgele bitler kullanır. $n$ farklı anahtarlı bazı girdiler için beklenen karşılaştırma sayısının en az $\log_2 n!$ olduğunu gösterin. (Rastgele bitleri sabitleyin ve @thm:srt-average-lower-bound teoremini kullanın.)
:::

::: exercise exr:srt-merge-unequal {level=3}
Uzunlukları $m$ ve $n$ olan sıralı listeleri birleştiren her karşılaştırma yönteminin en kötü durumda en az $\lceil \log_2 \binom{m+n}{m} \rceil$ karşılaştırma yaptığını gösterin. İkili aramanın $m = 1$ için bu sınırı sağladığını gösterin. Sınırı $m = n$ için @prop:srt-merge-lower-bound ile karşılaştırın.
:::

::: exercise exr:srt-quickselect-4n {level=3}
$T(n)$, @alg:srt-randomized-select algoritmasının $n$ anahtar üzerinde, bütün girdiler ve rank değerleri için en büyük ortalama karşılaştırma sayısı olsun. $T(n) \le n - 1 + \frac2n \sum_{k = \lfloor n/2 \rfloor}^{n-1} T(k)$ olduğunu gösterin ve tümevarımla $T(n) \le 4n$ sonucunu çıkarın.
:::

::: exercise exr:srt-k-way-merge {level=3}
Toplam $n$ anahtarlı $k$ sıralı listeyi, $k$ anahtarlı bir yığınla $O(n \log k)$ adımda birleştiren bir algoritma verin. Bunu kullanarak, her adımda $k$ parçalı birleştirmeli sıralamanın yine $O(n \log n)$ karşılaştırma yaptığını gösterin.
:::

::: exercise exr:srt-find {level=4 source=hoare1961}
Hoare'ın 65 numaralı Find algoritması [@hoare1961], birbirine doğru ilerleyen iki indeksle bölüntüleme yapar ve yalnızca aranan rankı içeren parçayı tutar. Algoritmayı Go ile yazın, döngülerinin değişmezlerini belirtin ve karşılaştırma sayısını rastgele girdilerde @alg:srt-randomized-select ile karşılaştırın.
:::

::: exercise exr:srt-group-size {level=4 source=blum1973}
$\alpha + \beta < 1$ için $T(n) = an/(1 - \alpha - \beta)$ ifadesinin $T(n) = T(\alpha n) + T(\beta n) + an$ denklemini çözdüğünü gösterin. $g = 2r + 1$ büyüklüğündeki grupları kullanın, onları eklemeli sıralamayla sıralayın ve yuvarlamayı yok sayın. Her $g$ için doğrusal sınırın sabitini ve en iyi $g$ değerini bulun. Sonra sonucu [@blum1973] içindeki $5.4305n$ sınırıyla karşılaştırın.
:::

::: exercise exr:srt-floyd-heights {level=4 source=floyd1964}
Floyd'un Treesort 3 algoritması [@floyd1964], yığını @prop:srt-build-heap içindeki gibi kurar. $n$ anahtarlı bir yığının düğüm yüksekliklerinin toplamının $n - \nu(n)$ olduğunu gösterin. Burada $\nu(n)$, $n$ sayısının ikili yazılışındaki birlerin sayısıdır. Böylece kurma işlemi en çok $2(n - \nu(n))$ karşılaştırma yapar.
:::

::: exercise exr:srt-quicksort-exact {level=2 compute=true}
$n \le 20$ için kesin ortalama $C(n)$ değerini @exr:srt-quicksort-recurrence içindeki indirgeme bağıntısı ve kesin kesirlerle hesaplayın ve $2(n+1)H_n - 4n$ ile karşılaştırın. Sonra examples/D12/sorting içindeki `Quicksort` programının ortalamasını $n = 20$ için 1000 çalıştırmada ölçün.
:::
