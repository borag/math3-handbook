---
title: Örüntü ve özyineleme ağacı
source: content/D12-algorithms/03-divide-conquer/01-dac-pattern.md
source_hash: "ebee2307"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir böl ve yönet algoritmasının üç adımı vardır. Girdiyi daha küçük parçalara böler, her parçayı kendine yaptığı bir çağrıyla çözer ve parçaların cevaplarını girdinin cevabında birleştirir. Küçük girdiler doğrudan çözülür. Birleştirmeli sıralama (@alg:merge-sort) bir diziyi iki yarıya böler, her yarıyı sıralar ve sıralı iki yarıyı birleştirir. Bu kısımda böyle bir algoritmanın çağrılarını bir ağaç olarak çizeriz, [[running-time|çalışma süresini]] ağaçtan okuruz ve birleştirmeli sıralamayla inversiyonları sayarız.

## Özyineleme ağacı

Bir algoritma, $n$ büyüklüğünde bir girdide büyüklükleri $n_1, \dots, n_a$ olan girdiler üzerinde çağrılar yapsın ve bölmek ile birleştirmek için $f(n)$ adım daha atsın. Bu durumda en kötü durum maliyeti şu bağıntıyı sağlar:
$$
T(n) = T(n_1) + \dots + T(n_a) + f(n) ,
$$
küçük büyüklükler için $T(n) = \Theta(1)$ olur. Bir ağaç, bağıntının maliyetinin nereden geldiğini gösterir.

::: definition def:dac-recursion-tree (Özyineleme ağacı)
Düğümleri büyüklüklerle etiketlenmiş ve aşağıdaki gibi kurulan köklü ağaca, yukarıdaki bağıntının $n$ büyüklüğü için **özyineleme ağacı** (recursion tree) denir. Kökün büyüklüğü $n$'dir. Küçük olmayan $m$ büyüklüğünde bir düğümün, $m$ üzerindeki çağrıların her $m_1, \dots, m_a$ büyüklüğü için bir çocuğu vardır. Küçük büyüklükte bir düğüm ise yapraktır. $m$ büyüklüğünde bir düğümün maliyeti $f(m)$, bir yaprağın maliyeti $T(m)$'dir.
:::

::: lean def:dac-recursion-tree
:::

$n$ üzerinde [[strong-induction|güçlü tümevarım]] ile $T(n)$, ağacın bütün düğümlerinin maliyetlerinin toplamıdır. Kökün ağacı, kök ile onun altındaki çocuklarının ağaçlarından oluşur ve maliyetler bağıntıdaki gibi toplanır. Toplamı düzey düzey almak en iyisidir. $j$ düzeyi, $j$ derinliğindeki düğümleri içerir ve düzey toplamı bu düğümlerin maliyetlerinin toplamıdır.

$T(n) = aT(n/b) + f(n)$ ve $n = b^k$ için, $j < k$ olmak üzere $j$ düzeyinde $n/b^j$ büyüklüğünde $a^j$ düğüm vardır ve $k$ düzeyinde $a^k$ yaprak vardır. Düzey toplamları $a^j f(n/b^j)$ ve $a^k T(1)$'dir. @fig:dac-opening içindeki $T(n) = 3T(n/2) + n$ bağıntısı için düzey toplamı $3^j \cdot n/2^j = (\frac32)^j n$'dir. Düzey toplamları, oranı $\frac32$ olan bir [[geometric-series|geometrik toplam]] oluşturur. Bu yüzden son düzey baskındır ve $T(n) = \Theta(3^k) = \Theta(n^{\log_2 3})$ olur.

D1'in ana teoremi (@thm:master-theorem), $T(n) = aT(n/b) + cn^d$ bağıntısını bu yolla çözer. Düzey toplamı, @eq:asy-master-sum içindeki gibi $r = a/b^d$ olmak üzere $c n^d r^j$'dir. $r < 1$ ise toplamlar geometrik olarak azalır ve kök baskındır: $T(n) = \Theta(n^d)$. $r = 1$ ise $\log_b n$ düzeyin hepsi aynı işi yapar: $T(n) = \Theta(n^d \log n)$. $r > 1$ ise toplamlar geometrik olarak artar ve yapraklar baskındır: $T(n) = \Theta(n^{\log_b a})$. Hiçbir teoremin uygulanamadığı durumlarda ağaç işe yarar. Bir tahmin verir ve tümevarımla ispat bu tahmini doğrular.

## İnversiyonları saymak

$a_1, \dots, a_n$ dizisinin bir inversiyonu, $a_i > a_j$ olan bir $i < j$ ikilisidir (@def:srt-inversion). İki tercih listesi, örneğin aynı filmlerin iki sıralaması, bir sıralamanın öbürünün sırasına göre inversiyon sayısıyla karşılaştırılabilir. Bütün ikililer üzerinden yapılan bir sayım $\Theta(n^2)$ adım alır. Birleştirmeli sıralama bunları $O(n \log n)$ adımda sayar.

Diziyi bir sol yarı $L$ ve bir sağ yarı $R$ olarak bölün. Her inversiyonun iki elemanı da $L$'de, ikisi de $R$'de ya da biri $L$'de biri $R$'dedir. Çağrılar ilk iki türü sayar. Üçüncü tür birleştirmede sayılır. Birleştirme $R$'nin bir $y$ elemanını çıktıya aktardığında, $L$'de hâlâ bekleyen elemanlar tam da $L$'nin $y$'den büyük elemanlarıdır. Dolayısıyla $y$, bunların her biriyle bir inversiyon oluşturur.

::: algorithm alg:dac-count-inversions (İnversiyonları say)
1. bir $a_1, \dots, a_n$ dizisi verilsin; algoritma onu sıralar ve inversiyon sayısını döndürür
2. $n \le 1$ ise 0 döndürün
3. $m = \lfloor n/2 \rfloor$, $L = a_1, \dots, a_m$ ve $R = a_{m+1}, \dots, a_n$ olsun
4. $c$, $L$ ve $R$ için bulunan sayıların toplamı olsun; bu çağrılar ikisini de sıralar
5. $L$ ile $R$'yi $a$ içinde birleştirin ve iki eleman eşitse $L$'nin elemanını alın
6. | $L$'nin $t$ elemanı beklerken $R$'nin bir elemanı her aktarıldığında $c$'ye $t$ ekleyin
7. $c$ değerini döndürün
:::

```go file=examples/D12/divide/inversions.go region=count-inversions
func CountInversions(a []int) int {
    if len(a) < 2 {
        return 0
    }
    m := len(a) / 2
    left, right := slices.Clone(a[:m]), slices.Clone(a[m:])
    c := CountInversions(left) + CountInversions(right)
    i, j := 0, 0
    for k := range a {
        if j == len(right) || (i < len(left) && left[i] <= right[j]) {
            a[k] = left[i]
            i++
        } else {
            // right[j] is less than the len(left)-i keys left[i:]
            a[k] = right[j]
            j++
            c += len(left) - i
        }
    }
    return c
}
```

::: proposition prop:dac-inversions (Birleştirmeli sıralamayla inversiyonlar) {lean="none: this library has not stated merge sort with a count of the inversions as a program with a count of its steps"}
@alg:dac-count-inversions girdisinin inversiyon sayısını döndürür ve girdiyi $O(n \log n)$ adımda sıralar.
:::

::: proof
$n$ üzerinde güçlü tümevarım kullanın. $n \le 1$ için inversiyon yoktur. Aksi hâlde çağrılar, tümevarım gereğince $L$ içindeki ve $R$ içindeki inversiyonları döndürür ve iki yarıyı da sıralı bırakır. $L$'de $x$, $R$'de $y$ olan bir ikili, ancak ve ancak $x > y$ ise inversiyondur. 5. satır $x \le y$ ise $x$'i $y$'den önce alır. Bu yüzden $y$ aktarılırken $x$ ancak ve ancak $x > y$ ise hâlâ bekler. Böylece 6. satır böyle her ikiliyi bir kez ekler ve sıralama, yarılar arasındaki ikilileri değiştirmez. Adımlar, birleştirmeli sıralamada olduğu gibi $T(n) = T(\lfloor n/2 \rfloor) + T(\lceil n/2 \rceil) + \Theta(n)$ bağıntısını sağlar. Dolayısıyla @prop:asy-merge-cost gereğince $T(n) = O(n \log n)$ olur.
:::

$2, 4, 1, 3, 5$ için yarılar $2, 4$ ve $1, 3, 5$'tir ve bunların içinde inversiyon yoktur. Birleştirme, 2 ve 4 beklerken 1'i, 4 beklerken 3'ü aktarır. Bu yüzden sayı 3'tür: $(2, 1)$, $(4, 1)$ ve $(4, 3)$ ikilileri.

::: check chk:dac-pattern
1. $n = 2^k$ için $T(n) = 2T(n/2) + n^2$ bağıntısının düzey toplamlarını yazın. Hangi düzey baskındır?
2. $n = 2^k$ için $T(n) = 4T(n/2) + n$ bağıntısının özyineleme ağacının kaç yaprağı vardır?
3. @alg:dac-count-inversions algoritmasını $3, 1, 2$ üzerinde çalıştırın. $R$'nin her elemanı aktarılırken hangi elemanlar bekler?
:::
