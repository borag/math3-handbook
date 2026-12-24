---
title: Yığınlar ve yığın sıralaması
source: content/D12-algorithms/02-sorting-selection/02-srt-heapsort.md
source_hash: "c894e800"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Seçmeli sıralama en büyük anahtarı bulur, onu sona koyar ve aynı işlemi kalan anahtarlar için tekrarlar. En büyük anahtarı her arayışın maliyeti en çok $n - 1$ karşılaştırmadır, bu yüzden yöntem $\Theta(n^2)$ karşılaştırma yapar. Yığın sıralaması aynı adımları tekrarlar ama anahtarları, en büyük anahtarın kökte durduğu bir ağaçta tutar. O zaman her adımın maliyeti yalnızca $O(\log n)$ karşılaştırmadır. Ağaç için işaretçilere gerek yoktur: ağaç dizinin kendisinde saklanır.

## Yığın

Her düğümün en çok iki çocuğu olan bir [[rooted-tree|köklü ağacın]] konumlarını, kökte 0 olacak şekilde, düzey düzey ve soldan sağa numaralayın. Son düzey dışında düzeylerin hepsi doluysa ve son düzey soldan doldurulmuşsa, $i$ konumunun çocukları $2i + 1$ ve $2i + 2$ konumlarıdır. Böylece $a_0, \dots, a_{n-1}$ dizisi böyle bir ağaçtır: $i \ge 1$ konumunun ebeveyni $\lfloor (i - 1)/2 \rfloor$ konumudur ve $i$'nin ancak ve ancak $2i + 1 < n$ ise bir çocuğu vardır.

::: definition def:srt-heap (İkili yığın)
Yukarıdaki ağaç olarak görülen ve her anahtarın en az çocuklarının anahtarları kadar büyük olduğu bir $a_0, \dots, a_{n-1}$ anahtar dizisine **ikili yığın** (binary heap) denir:
$$
a_{\lfloor (i-1)/2 \rfloor} \ge a_i \quad \text{şu değerler için: } 1 \le i < n .
$$
Bir [düğümün yüksekliği]{.idx}, ondan aşağıya bir yaprağa giden en uzun yoldaki ayrıt sayısıdır. Yığının yüksekliği de kökünün yüksekliğidir.
:::

::: lean def:srt-heap
:::

Bu bir en büyük yığındır. En küçük yığında sıra tersidir ve aşağıdaki her şey sıra tersine çevrilerek onun için de geçerlidir. @fig:srt-heap on anahtarlı bir yığını hem ağaç hem dizi olarak gösteriyor. Kökten aşağıya giden her yol boyunca anahtarlar azalır ya da eşit kalır, bu yüzden $a_0$ kökü en büyük anahtarı tutar. Bunun dışında sıra gevşektir: 90, 2. konumdadır, 85, 6. konumdadır, 80 ise 1. konumdadır.

::: figure fig:srt-heap {fig=d12-srt-heap width=0.8}
On anahtarlı bir ikili yığın. Ağaçta her anahtar en az çocukları kadar büyüktür ve bir düğümün altındaki küçük sayı onun aşağıdaki dizideki indisidir. İndisi 1 olan düğümün, yani 80 anahtarının çocukları $2 \cdot 1 + 1 = 3$ ve $2 \cdot 1 + 2 = 4$ konumlarındadır: 40 ve 75 anahtarları.
:::

$i$'nin sol çocuğu $2i + 1 = 2(i + 1) - 1$ konumudur ve tümevarımla $i$'nin $h$ düzey aşağısındaki en soldaki torunu $2^h(i + 1) - 1$ konumudur. Ağacın son düzeyi soldan doldurulduğu için $i$'nin $h$ düzey aşağıda ancak ve ancak $2^h(i + 1) \le n$ ise bir torunu vardır. Böylece $i$ düğümünün yüksekliği, $2^h(i + 1) \le n$ koşulunu sağlayan en büyük $h$'dir ve yığının yüksekliği $\lfloor \log_2 n \rfloor$'dir.

## Aşağı kaydırma

$i$ düğümünün altındaki iki alt ağacın yığın olduğunu ama $a_i$ anahtarının fazla küçük olabileceğini varsayın. Aşağı kaydırma bunu onarır: $a_i$ anahtarının yerini, anahtar en az çocukları kadar büyük oluncaya ya da bir yaprağa varıncaya kadar, çocuklarından büyük olanla değiştirir.

::: algorithm alg:srt-sift-down (Aşağı kaydırma)
1. $m \le n$ yığın büyüklüğü ve çocukları $a_0, \dots, a_{m-1}$ içinde yığınların kökü olan bir $i < m$ konumu verilsin
2. döngü
3. | $b = i$ olsun
4. | $2i + 1 < m$ ve $a_{2i+1} > a_b$ ise $b = 2i + 1$ olsun
5. | $2i + 2 < m$ ve $a_{2i+2} > a_b$ ise $b = 2i + 2$ olsun
6. | $b = i$ ise durun
7. | $a_i$ ile $a_b$ anahtarlarının yerini değiştirin ve $i = b$ olsun
:::

Çağrının başladığı konuma $i_0$ deyin. [[loop-invariant|Döngü değişmezi]] iki parçalıdır. $i_0$'ın alt ağacında, o anki $i$ dışındaki her düğüm en az çocukları kadar büyüktür. $i \ne i_0$ ise $i$'nin ebeveyni $p$, en az $i$'nin çocukları kadar büyüktür. Başlangıçta birinci parça geçerlidir, çünkü çocukların alt ağaçları yığındır ve ikinci parça boştur.

7\. satırın $a_i$ anahtarının yerini daha büyük çocuk $a_b$ ile değiştirdiğini varsayın. $i$ konumundaki yeni anahtar eski $a_b$'dir. Bu anahtar eski $a_i$'den büyüktür ve en az öbür çocuk kadar büyüktür, bu yüzden $i$ artık düzenlidir. Ebeveyni $p$ de hâlâ düzenlidir, çünkü ikinci parçaya göre $a_p$ en az eski $a_b$ kadar büyüktür. Eski $a_i$ anahtarı fazla küçük olabileceği $b$ konumuna gider. Ama yeni ebeveyni $i$, eski $a_b$ anahtarını tutar ve $b$'nin alt ağacı yığın olduğu için bu anahtar en az $b$'nin çocukları kadar büyüktür. Böylece yeni $i$ olarak $b$ ile iki parça yeniden geçerli olur. Döngü 6. satırda durduğunda $a_i$ en az çocukları kadar büyüktür ve $i_0$'ın alt ağacı bir yığındır. Her geçiş $i$'yi bir düzey aşağı taşır, bu yüzden döngü durur ve her düzeyde en çok 2 karşılaştırma yapar. Yüksekliği $h$ olan bir düğümdeki çağrı en çok $2h$ karşılaştırma yapar.

`examples/D12/sorting` içindeki `SiftDown` adlı Go fonksiyonu algoritmayı izler ve karşılaştırma sayısını döndürür:

```go file=examples/D12/sorting/sorting.go region=sift-down
func SiftDown(a []int, i, n int) int {
    c := 0
    for {
        l, r, big := 2*i+1, 2*i+2, i
        if l < n {
            c++
            if a[l] > a[big] {
                big = l
            }
        }
        if r < n {
            c++
            if a[r] > a[big] {
                big = r
            }
        }
        if big == i {
            return c
        }
        a[i], a[big] = a[big], a[i]
        i = big
    }
}
```

## Yığın kurmak

Bir yaprak kendi başına bir yığındır ve $\lfloor n/2 \rfloor, \dots, n - 1$ konumları yapraktır, çünkü orada $2i + 1 \ge n$'dir. $\lfloor n/2 \rfloor - 1, \dots, 1, 0$ konumlarında bu sırayla aşağı kaydırma yapmak her diziyi bir yığına çevirir. $i$ konumundaki çağrıdan önce, $i$'den büyük bütün konumların alt ağaçları yığındır ve bunlar $i$'nin çocuklarını da içerir. 0 konumundaki çağrıdan sonra bütün dizi bir yığındır. Alttan yukarıya doğru bu yöntem Floyd'a [@floyd1964] aittir ve büyüyen bir yığına $n$ ekleme yapmaktan daha hızlıdır.

::: proposition prop:srt-build-heap (Doğrusal zamanda yığın kurmak) {lean="none: this library has heaps as a property of an array, but not the program that builds a heap with a count of its comparisons"}
Alttan yukarıya kurma, $n$ anahtarlı bir diziyi en çok $2(n - 1)$ karşılaştırmayla bir ikili yığına çevirir.
:::

::: proof
Yukarıdaki sınıra göre maliyet en çok $2 \sum_i h(i)$'dir; burada $h(i)$, $i$ düğümünün yüksekliğidir. Düğümleri yüksekliğe göre sayarız. $i$ düğümünün yüksekliği ancak ve ancak $2^h(i + 1) \le n$, yani $i \le \lfloor n/2^h \rfloor - 1$ ise en az $h$'dir. Böylece yüksekliği en az $h$ olan düğümlerin sayısı tam olarak $\lfloor n/2^h \rfloor$'dir. Yüksekliği $h$ olan bir düğüm $1, \dots, h$ değerlerinin her biri için bir kez sayılır, bu yüzden
$$
\sum_{i=0}^{n-1} h(i) = \sum_{h \ge 1} \left\lfloor \frac{n}{2^h} \right\rfloor < n \left( \frac12 + \frac14 + \frac18 + \cdots \right) = n .
$$
Sol taraf $n$'den küçük bir tam sayıdır, bu yüzden en çok $n - 1$'dir ve maliyet en çok $2(n - 1)$'dir.
:::

İspat, düğümlerin çoğunun ağacın alt kısmında olduğunu söyler. Yaklaşık $n/2$ düğüm yapraktır, yaklaşık $n/4$ düğümün yüksekliği 1'dir ve genel olarak yaklaşık $n/2^{h+1}$ düğümün yüksekliği $h$'dir. Yüksekliği $h$ olan bir düğümden aşağı kaydırmanın maliyeti $O(h)$'dır, bu yüzden toplam yaklaşık $\sum_h h \cdot n/2^{h+1} = \frac{n}{2} \sum_h h/2^h = n$'dir; burada $\sum_{h \ge 1} h/2^h = 2$ toplamı kullanılır. @fig:srt-build-heap sayımı $n = 20$ için gösteriyor. $n$ ekleme ile yukarıdan aşağıya kurmanın en kötü durumdaki maliyeti $\Theta(n \log n)$'dir, çünkü o zaman düğümlerin çoğu, her eklemenin başladığı kökten uzaktadır.

::: figure fig:srt-build-heap {fig=d12-srt-build-heap width=1.0}
$n = 20$ düğümlü bir yığın; her düğüm yüksekliğiyle işaretlenmiştir. On düğüm yapraktır, beş düğümün yüksekliği 1, üçünün 2, birinin 3'tür ve kökün yüksekliği 4'tür. Yüksekliklerin toplamı 18'dir. Tablo, alttan yukarıya kurmanın karşılaştırmalarını her düğüm için $2h$ ile sınırlar, toplam 36 eder ve bu sayı en çok $2(n - 1) = 38$'dir.
:::

## Yığın sıralaması

Dizi bir yığın olunca en büyük anahtar $a_0$'dır. Onun yerini son anahtar $a_{n-1}$ ile değiştirin; bu son konum, onun sıralı çıktıdaki yeridir. $a_0, \dots, a_{n-2}$ dizisi artık kök dışında bir yığındır ve bir aşağı kaydırma onu onarır.

::: algorithm alg:srt-heapsort (Yığın sıralaması)
1. $i = \lfloor n/2 \rfloor - 1$ değerinden 0'a kadar inerek her $i$ için $n$ büyüklüğündeki yığında $i$ konumunu aşağı kaydırın
2. $m = n - 1$ değerinden 1'e kadar inerek her $m$ için
3. | $a_0$ ile $a_m$ anahtarlarının yerini değiştirin
4. | $m$ büyüklüğündeki yığında 0 konumunu aşağı kaydırın
:::

```go file=examples/D12/sorting/sorting.go region=heapsort
func BuildHeap(a []int) int {
    c := 0
    for i := len(a)/2 - 1; i >= 0; i-- {
        c += SiftDown(a, i, len(a))
    }
    return c
}

// Heapsort sorts a in place: it builds a heap, then moves the maximum
// to the end of the heap and shrinks the heap by one, n - 1 times.
func Heapsort(a []int) int {
    c := BuildHeap(a)
    for n := len(a) - 1; n > 0; n-- {
        a[0], a[n] = a[n], a[0]
        c += SiftDown(a, 0, n)
    }
    return c
}
```

::: theorem thm:srt-heapsort (Yığın sıralaması) {lean="none: this library has not stated heapsort as a program with a count of its comparisons"}
Yığın sıralaması $n$ anahtarı yerinde, en çok $2(n - 1)(\lfloor \log_2 n \rfloor + 1)$ karşılaştırmayla sıralar. Yani en kötü durumda $O(n \log n)$ adımda çalışır.
:::

::: proof
1\. satırdan sonra dizi bir yığındır; bu, @prop:srt-build-heap ile ondan önceki tartışmadan çıkar. 2. satırdaki döngünün değişmezi şudur: $a_{m+1}, \dots, a_{n-1}$ en büyük $n - 1 - m$ anahtarı sıralı biçimde tutar ve $a_0, \dots, a_m$ öbür anahtarların bir yığınıdır. Değişmez ilk geçişten önce $m = n - 1$ ile geçerlidir. Bir geçişte $a_0$, $a_0, \dots, a_m$ anahtarlarının en büyüğüdür, bu yüzden 3. satır sıradaki en büyük anahtarı $m$ konumuna koyar. Kökün çocukları hâlâ $a_0, \dots, a_{m-1}$ içinde yığınların köküdür, bu yüzden 4. satır $a_0, \dots, a_{m-1}$ dizisini bir yığın yapar. Döngü $m = 0$ ile bittiğinde dizi sıralıdır.

1\. satır en çok $2(n - 1)$ karşılaştırma yapar. 4. satırın $n - 1$ çağrısının her biri, $m < n$ anahtarlı bir yığının kökünden başlar. Bu yığının yüksekliği $\lfloor \log_2 m \rfloor \le \lfloor \log_2 n \rfloor$'dir, bu yüzden her çağrı en çok $2 \lfloor \log_2 n \rfloor$ karşılaştırma yapar. Toplam en çok $2(n - 1) + 2(n - 1)\lfloor \log_2 n \rfloor$'dir. Yöntem diziyi ve sabit sayıda ek kelime kullanır, bu yüzden yerindedir.
:::

@fig:srt-opening içinde yığın sıralaması $n = 2000$ için yaklaşık $1.7 \, n \log_2 n$ karşılaştırma yapar; bu, $2 n \log_2 n$ sınırına yakındır. Kökten yapılan bir aşağı kaydırma genellikle en alta kadar iner, çünkü 3. satırın dizinin sonundan yukarı getirdiği anahtar küçüktür. Yığın sıralaması kararlı değildir. $1, 1'$ sırasındaki iki eşit anahtar $1$ ve $1'$ bir yığın oluşturur ve 3. satır bunların yerini değiştirir, bu yüzden çıktı $1', 1$ olur.

Bu yöntemin **yığın sıralaması** (heapsort) adı da ikili yığın adı da Williams'tan [@williams1964] gelir; Williams yığını ikinci bir amaç için de kullandı. Yığın iki işlemi $O(\log n)$ adımda destekler. Bir anahtar eklemek için onu sona ekleyin ve ebeveyninden büyük olduğu sürece yukarı taşıyın. En büyük anahtarı çıkarmak için 3. ve 4. satırları kullanın. Bu işlemleri olan bir yapıya [öncelik kuyruğu]{.idx} denir. Bölüm 4, yığını bir anahtarı küçülten bir işlemle genişletir; Dijkstra algoritması bu işleme ihtiyaç duyar.

::: check chk:srt-heapsort
1. $9, 7, 8, 3, 7, 8, 1, 2$ dizisi bir yığın mıdır? Değilse hangi konumlar kuralı bozuyor?
2. $2, 9, 4, 7, 5, 8$ dizisinden alttan yukarıya yöntemiyle bir yığın kurun. Karşılaştırmaları sayın.
3. $n$ farklı anahtarlı bir yığının en küçük anahtarı nerede olabilir?
:::
