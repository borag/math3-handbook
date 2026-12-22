---
title: Çözümler
source: content/D12-algorithms/02-sorting-selection/solutions.md
source_hash: "bdaf580a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:srt-problem
1. 8 inversiyon vardır: $(3, 1)$ iki kez, $(3, 2)$, $(4, 1)$, $(4, 2)$, $(5, 2)$, $(9, 2)$ ve $(9, 6)$. İki tane 1 anahtarı inversiyon oluşturmaz, çünkü eşittirler.
2. Kararlı bir sıralama $(1, b), (1, d), (2, a), (2, c)$ sonucunu verir. Kararlı olmayan bir sıralama $(1, d)$'yi $(1, b)$'den önce ya da $(2, c)$'yi $(2, a)$'dan önce de koyabilir, bu yüzden $1, 1, 2, 2$ anahtarlı dört sıranın hepsi mümkündür.
3. Tam $\binom{n}{2} = n(n-1)/2$. Her konum çifti, iki diziden tam olarak birinde yanlış sıradadır.
:::

::: answer chk:srt-heapsort
1. Evet. Ebeveynler 0'dan 3'e kadar olan konumlardır ve $9 \ge 7, 8$, $7 \ge 3, 7$, $8 \ge 8, 1$ ve $3 \ge 2$ sağlanır. Eşit anahtarlar kuralı bozmaz.
2. 2\. konumdaki aşağı kaydırma 4 ile 8'in yerini değiştirir ve 1 karşılaştırma yapar. 1. konumdaki aşağı kaydırma 2 karşılaştırma yapar ve yer değiştirme yapmaz. Kökteki aşağı kaydırma 2'nin yerini önce 9 ile, sonra 7 ile değiştirir ve 4 karşılaştırma yapar. Yığın 7 karşılaştırmadan sonra $9, 7, 8, 2, 5, 4$ olur.
3. Yalnızca bir yaprakta, yani $i \ge \lfloor n/2 \rfloor$ olan bir konumda. Çocuğu olan bir anahtar, o çocuktan büyüktür.
:::

::: answer chk:srt-quicksort
1. 5'ten büyük olmayan anahtarlar sıraları korunarak öne alınır: $4, 1, 3, 2, 5, 7, 6, 8$, ve $q = 4$.
2. $n = 2$ için: $2 \cdot 3 \cdot \frac32 - 8 = 1$ ve her zaman bir karşılaştırma yapılır. $n = 3$ için: $2 \cdot 4 \cdot \frac{11}{6} - 12 = \frac83$. İlk bölüntüleme 2 karşılaştırma yapar. $\frac23$ olasılıkla pivot en küçük ya da en büyük anahtardır ve bir karşılaştırma daha gelir. Böylece ortalama $2 + \frac23 = \frac83$ olur.
3. $2/n$, $i = 1$ ve $j = n$ için $2/(j - i + 1)$ formülüyle. Yalnızca ikisinden biri, bütün $n$ anahtar arasında ilk pivot ise karşılaştırılırlar.
:::

::: answer chk:srt-lower-bound
1. $6! = 720$ ve $2^9 = 512 < 720 \le 1024 = 2^{10}$, yani cevap 10. $7! = 5040$ ve $2^{12} = 4096 < 5040 \le 8192$, yani cevap 13.
2. $2, 2, 2, 3, 3$ derinlikleri 12 verir ve 5 yapraklı hiçbir ağaç bundan iyisini yapamaz. Bu, $5 \log_2 5 \approx 11.61$ değerinden büyüktür, çünkü 5, 2'nin kuvveti değildir.
3. Rakip, $a_1 < b_1 < a_2 < b_2$ imiş gibi cevap verir. Bu yüzden yöntem $a_1$ ile $b_1$'i, $b_1$ ile $a_2$'yi ve $a_2$ ile $b_2$'yi karşılaştırmak zorundadır ve bu $2n - 1 = 3$ karşılaştırma eder.
:::

::: answer chk:srt-linear
1. 0, 1, 2 ve 3 anahtarlarının sayıları 2, 1, 3 ve 1'dir. 3. satırdan sonra $c_0, \dots, c_4 = 0, 2, 3, 6, 7$. Çıktı $0, 0, 1, 2, 2, 2, 3$'tür.
2. Son basamak üzerindeki geçişten sonra: $40, 12, 42, 47, 17$. İlk basamak üzerindeki geçişten sonra: $12, 17, 40, 42, 47$.
3. 12 ile 11'i alın. İlk geçiş $11, 12$ verir. İki anahtarın da ilk basamağı 1'dir ve kararlı olmayan bir ikinci geçiş $12, 11$ döndürebilir.
:::

::: answer chk:srt-selection
1. $3 : 8$, sonra $1 : 9$, $1 : 3$ ve $9 : 8$, sonra $4 : 7$, $4 : 1$ ve $7 : 9$ karşılaştırmalarını yapar. En küçük 1, en büyük 9'dur ve $7 = \lceil 18/2 \rceil - 2$ karşılaştırma yapılmıştır.
2. Pivot 3 ile dizi $1, 2, 3, 5, 4$ olur ve $m = 3 > k$ olduğundan arama $1, 2$ ile sürer. Pivot 2 ile $m = 2 = k$ olur ve cevap 2'dir. $4 + 1 = 5$ karşılaştırma yapılır.
3. 5 grup vardır ve bunların 3'ünün ortancası $x$'ten büyük değildir. Bunların her birinde $x$'ten büyük olmayan 3 anahtar vardır, yani $x$ dâhil 9 anahtar. İspat kısa grupları kapsamak için iki grubu dışarıda bırakır ve yalnızca 3 verir.
:::

## Alıştırmalar

::: solution exr:srt-heapsort-hand
Kurma $25, 14, 21, 7, 9, 18, 3, 6, 2$ verir ve 14 karşılaştırma yapar. Çıkarmalar sırasıyla şu yığınları verir: $21, 14, 18, 7, 9, 2, 3, 6$, sonra $18, 14, 6, 7, 9, 2, 3$, sonra $14, 9, 6, 7, 3, 2$, sonra $9, 7, 6, 2, 3$, sonra $7, 3, 6, 2$, sonra $6, 3, 2$, sonra $3, 2$ ve $2$. Karşılaştırma sayıları $4, 4, 4, 4, 3, 2, 1, 0$'dır. Toplam 36'dır.
:::

::: solution exr:srt-partition-hand
10 etrafındaki bölüntüleme $7, 4, 2, 9, 10, 13, 11, 15$ verir, $q = 4$ ve 7 karşılaştırma yapılır. Sol parça $7, 4, 2, 9$ için 3, sonra $7, 4, 2$ için 2, sonra $4, 7$ için 1 karşılaştırma gerekir. Sağ parça $13, 11, 15$ için 2, sonra $13, 11$ için 1 karşılaştırma gerekir. Toplam $7 + 3 + 2 + 1 + 2 + 1 = 16$'dır.
:::

::: solution exr:srt-count-inversions
İnversiyonlar $(4, 2)$, $(4, 1)$, $(7, 2)$, $(7, 1)$, $(7, 5)$, $(2, 1)$, $(9, 1)$ ve $(9, 5)$'tir, yani 8. Eklemeli sıralama 2'yi 4 ve 7'nin önüne, 1'i dört anahtarın önüne, 5'i 7 ve 9'un önüne kaydırır, yani $2 + 4 + 2 = 8$ kaydırma yapar. Bir $\pi$ permütasyonu için, $i < j$ ve $\pi(i) > \pi(j)$ olan $(i, j)$ çifti, ancak ve ancak $(\pi(j), \pi(i))$ çifti $\pi^{-1}$'in bir inversiyonu ise inversiyondur. Bu bir birebir eşlemedir.
:::

::: solution exr:srt-stability
Eklemeli sıralama kararlıdır, çünkü bir kaydı yalnızca daha büyük anahtarların önüne kaydırır. Birleştirmeli sıralama, eşitlikte sol listenin kaydını alırsa kararlıdır. Sayarak sıralama @sec:srt-linear gereğince kararlıdır. Yığın sıralaması kararlı değildir: $1_a, 1_b$ üzerinde yığın aynı kalır ve ilk yer değiştirme $1_b, 1_a$ verir. Son anahtarı pivot alan hızlı sıralama kararlı değildir: $2_a, 2_b, 1$ üzerinde $1, 2_b, 2_a$ döndürür.
:::

::: solution exr:srt-inversions-repeated
$i < j$ için $a_i > a_j$ olayının olasılığı $\frac12 (1 - \frac1k)$'dır, çünkü $a_i = a_j$ olasılığı $\frac1k$'dır ve diğer iki olayın olasılığı eşittir. $\binom n2$ çift üzerinde doğrusallık $\binom n2 \cdot \frac{k-1}{2k} = \frac{n(n-1)(k-1)}{4k}$ verir.
:::

::: solution exr:srt-heap-size
$0, \dots, h - 1$ düzeyleri doludur ve $2^h - 1$ anahtar içerir, $h$ düzeyinde ise 1 ile $2^h$ arasında anahtar vardır. Böylece $2^h \le n \le 2^{h+1} - 1$, yani $h \le \log_2 n < h + 1$.
:::

::: solution exr:srt-sorted-input
1. Pivot en büyük anahtardır, bu yüzden parçalar $n - 1$ ve 0 anahtar içerir ve sayı $(n-1) + (n-2) + \dots + 1$ olur.
2. Her anahtar $a_j \le x$ testini geçer, bu yüzden $q = hi$ olur ve her düzeyde aynı bölünme gerçekleşir. @alg:amz-dutch-flag içindeki gibi üç parçalı bir bölüntüleme, pivota eşit bütün anahtarları ortaya koyar ve tek geçişten sonra biter.
3. @thm:srt-quicksort-expected ispatı yalnızca pivotların ranklarını kullanır ve girdi ne olursa olsun bunlar düzgün dağılır.
:::

::: solution exr:srt-min-max
Çift $n$ için: ilk çift için 1, diğer $(n - 2)/2$ çiftin her biri için 3 karşılaştırma, yani $3n/2 - 2$. Tek $n$ için: ilk anahtar ikisini de başlatır ve $(n-1)/2$ çiftin her biri için 3 karşılaştırma yapılır, yani $(3n - 3)/2 = \lceil 3n/2 \rceil - 2$.
:::

::: solution exr:srt-groups
Üçlü gruplarla, $x$'in her iki yanında en az $2(\lceil m/2 \rceil - 2) \ge n/3 - 4$ anahtar vardır, bu yüzden her parça en çok $2n/3 + 4$ anahtar içerir. O zaman $c(n/3 + 1) + c(2n/3 + 4) + an = cn + 5c + an > cn$ olur ve $\frac13 + \frac23 = 1$ olduğundan tümevarım bozulur. Yedili gruplarla, her yanda en az $4(\lceil m/2 \rceil - 2) \ge 2n/7 - 8$ anahtar vardır, bu yüzden her parça en çok $5n/7 + 8$ anahtar içerir. O zaman $c(n/7 + 1) + c(5n/7 + 8) + an = cn - (c(n/7 - 9) - an)$ olur ve $n \ge 126$ için $n/7 - 9 \ge n/14$ sağlanır. Yani $c \ge 14a$ işe yarar.
:::

::: solution exr:srt-quicksort-recurrence
Pivotun rankı $1/n$ olasılıkla $q$'dur ve parçalar $q - 1$ ve $n - q$ anahtar içerir. Böylece $C(n) = n - 1 + \frac1n \sum_{q=1}^n (C(q-1) + C(n-q))$ olur ve her $C(k)$ iki kez görünür. O zaman $nC(n) - (n-1)C(n-1) = 2(n-1) + 2C(n-1)$ olur, yani
$$
\frac{C(n)}{n+1} = \frac{C(n-1)}{n} + \frac{4}{n+1} - \frac2n .
$$
$C(1) = 0$ ile toplama $\frac{C(n)}{n+1} = 4(H_{n+1} - \frac32) - 2(H_n - 1) = 2H_n + \frac{4}{n+1} - 4$ verir ve böylece $C(n) = 2(n+1)H_n - 4n$ bulunur.
:::

::: solution exr:srt-randomized-lower
$\rho$ rastgele bitlerini sabitleyin. O zaman yöntem bir $T_\rho$ karar ağacıdır ve @thm:srt-average-lower-bound gereğince düzgün rastgele bir girdi üzerindeki ortalaması en az $\log_2 n!$'tir. $\rho$ üzerinden de ortalama alın ve iki ortalamanın sırasını değiştirin. Girdiler üzerinden beklenen maliyetin ortalaması en az $\log_2 n!$'tir, bu yüzden en az bir girdinin beklenen maliyeti en az $\log_2 n!$'tir.
:::

::: solution exr:srt-merge-unequal
Çıktı, ilk listenin $m + n$ konum içindeki $m$ konumunun kümesiyle belirlenir ve $\binom{m+n}{m}$ kümenin her biri ortaya çıkabilir. Bu yüzden karar ağacının o kadar yaprağı vardır ve yüksekliği en az logaritmasıdır. $m = 1$ için ikili arama yeri $n + 1$ boşluk arasında $\lceil \log_2 (n+1) \rceil$ karşılaştırmayla bulur. $m = n$ için $\binom{2n}{n} \le 4^n$ olduğundan sınır en çok $2n$'dir, aslında $2n - O(\log n)$'dir. Rakip sınırı $2n - 1$ daha iyidir.
:::

::: solution exr:srt-quickselect-4n
$T(n)$, en çok $n$ anahtar üzerindeki en büyük ortalama olsun. Pivotun rankı $r$ ise arama en çok $\max(r - 1, n - r)$ anahtarlı bir parçada sürer. Her $k \ge \lfloor n/2 \rfloor$, en çok iki rank için böyle bir maksimumdur ve bu eşitsizliği verir. $k < n$ için $T(k) \le 4k$ ise
$$
T(n) \le n - 1 + \frac8n \sum_{k = \lfloor n/2 \rfloor}^{n-1} k \le n - 1 + \frac8n \cdot \frac{3n^2}{8} < 4n ,
$$
çünkü toplam çift $n$ için $\frac{3n^2}{8} - \frac n4$, tek $n$ için $\frac{3(n^2 - 1)}{8}$'dir.
:::

::: solution exr:srt-k-way-merge
Her listenin ilk anahtarını, listesinin indisiyle birlikte bir yığına koyun. En küçüğü çıkarın, yazın ve kendi listesinin sonraki anahtarını ekleyin. Her anahtar bir kez eklenir ve bir kez çıkarılır, her biri $O(\log k)$ maliyetle, yani toplam $O(n \log k)$ olur. $k$ parçalı birleştirmeli sıralamanın $O(n \log k)$ maliyetli $\lceil \log_k n \rceil$ düzeyi vardır, yani $O(n \log k \cdot \log n / \log k) = O(n \log n)$.
:::

::: solution exr:srt-find
Pivot $r$ olsun. Bir $i$ indisi $r$'den küçük anahtarların önünden sağa, bir $j$ indisi $r$'den büyük anahtarların önünden sola ilerler. Sonra iki anahtarın yeri değiştirilir. Değişmez şudur: $i > j$ olana kadar $i$'nin solundaki anahtarlar en çok $r$, $j$'nin sağındaki anahtarlar en az $r$'dir. Dış döngü, aranan konumun geçerli aralıkta olduğu değişmezini korur. Pivot rastgele seçilirse @thm:srt-randomized-select ispatı geçerlidir, yani ortalama $O(n)$'dir. İki indisli bölüntüleme @alg:srt-partition algoritmasından daha az yer değiştirme yapar ve ikisi de geçiş başına yaklaşık $n$ karşılaştırma yapar.
:::

::: solution exr:srt-group-size
$T(n) = Cn$ koyun: o zaman $C = C\alpha + C\beta + a$ olur. $g = 2r + 1$ ile eklemeli sıralama grup başına en çok $g(g-1)/2$ karşılaştırma, bölme anahtar başına bir karşılaştırma yapar, yani $a = r + 1$. Grupların yarısında $x$'ten büyük olmayan en az $r + 1$ anahtar vardır, bu yüzden $\alpha = 1/g$ ve $\beta = 1 - (r+1)/(2g)$ olur ve $1 - \alpha - \beta = (r - 1)/(2g)$ bulunur. Sabit $2(r+1)(2r+1)/(r-1)$'dir: $g = 5$ için 30, $g = 7$ için 28, $g = 9$ için 30 ve ondan sonra artar. Yani burada en iyisi $g = 7$'dir. Makale daha dikkatli bir yöntemle $5.4305n$'ye ulaşır.
:::

::: solution exr:srt-floyd-heights
@prop:srt-build-heap ispatında, yüksekliği en az $h$ olan düğümlerin sayısı tam $\lfloor n/2^h \rfloor$'dir. Böylece yüksekliklerin toplamı $\sum_{h \ge 1} \lfloor n/2^h \rfloor$ olur. $n = \sum_t b_t 2^t$ yazın (ikilik tabanda). O zaman $\lfloor n/2^h \rfloor = \sum_{t \ge h} b_t 2^{t-h}$ olur ve $h \ge 1$ üzerinden toplam $\sum_t b_t (2^t - 1) = n - \nu(n)$ eder. Yüksekliği $h$ olan bir düğümden aşağı kaydırma en çok $2h$ karşılaştırma yapar.
:::

::: solution exr:srt-quicksort-exact
Kesirler, her $n \le 20$ için formülle uyuşur. Örneğin $C(10) = 30\,791/1260 \approx 24.437$ ve $C(20) = 26\,274\,175/369\,512 \approx 71.105$. Go testi `TestQuicksortExactSmall`, $n \le 8$ için bütün girdileri kontrol eder ve $n = 20$, tohum 1 ile `Quicksort`'un 1000 çalıştırılması 70.987 ortalamasını verdi.
:::
