---
title: Öncelik kuyrukları
source: content/D12-algorithms/04-data-structures/02-dst-priority-queues.md
source_hash: "2e0575ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2'deki ikili yığın, anahtarlardan oluşan bir en büyük yığındır. Bir öncelik kuyruğu için sırayı ters çeviririz ve DecreaseKey işlemini ekleriz. O zaman yığın, @def:dst-priority-queue içindeki her işlemi $O(\log n)$ adımda verir. Binom yığınları Union işlemini ekler, Fibonacci yığınları ise DecreaseKey işlemini daha da ucuz yapar.

## DecreaseKey işlemli ikili yığınlar

Öğeler $0, \dots, N - 1$ sayıları olsun. Bir en küçük yığın, öğeleri @def:srt-heap içindeki gibi, ama sırası ters olacak şekilde, bir $h_0, \dots, h_{n-1}$ dizisinde tutar: her öğenin anahtarı çocuklarının anahtarlarından büyük değildir, bu yüzden $h_0$ en küçük anahtara sahiptir. Bir öğeyi bulmak için yığın ikinci bir dizi tutar: $\mathrm{pos}(v)$, $h_i = v$ olan $i$ yeridir. Yığındaki bir öğenin her taşınması $\mathrm{pos}$ dizisini de günceller.

::: algorithm alg:dst-decrease-key (İkili en küçük yığında DecreaseKey)
Girdi: yığındaki bir $v$ öğesi ve $k \le \kappa(v)$ olan bir $k$ anahtarı.

1. $\kappa(v) = k$ ve $i = \mathrm{pos}(v)$ olsun
2. $p = \lfloor (i - 1)/2 \rfloor$ olmak üzere $i > 0$ ve $\kappa(h_p) > k$ iken:
3. $\quad$ $h_i = h_p$ ve $\mathrm{pos}(h_i) = i$ yapın, sonra $i = p$ yapın
4. $h_i = v$ ve $\mathrm{pos}(v) = i$ yapın
:::

Döngü, $v$'yi anahtarı daha büyük olan her ebeveynin üstüne çıkarır. $v$'yi her düzeyde yazmaz. Ebeveyni boş yere indirir ve $v$'yi sonunda bir kez yazar. Insert($v, k$), $v$'yi $\infty$ anahtarıyla $n$ yerine koyar ve DecreaseKey($v, k$) çağırır. ExtractMin, $h_{n-1}$'i köke taşır ve sırası ters çevrilmiş @alg:srt-sift-down içindeki aşağı itme işlemini çağırır. Bu işlem her yer değiştirmede $\mathrm{pos}$ dizisini günceller.

```go file=examples/D12/dict/heap.go region=decrease-key
func (q *Heap) DecreaseKey(v, k int) {
    q.key[v] = k
    i := q.pos[v]
    for i > 0 {
        p := (i - 1) / 2
        q.Comparisons++
        if q.key[q.h[p]] <= k {
            break
        }
        q.h[i] = q.h[p] // move the parent down
        q.pos[q.h[i]] = i
        i = p
    }
    q.h[i] = v
    q.pos[v] = i
}
```

::: proposition prop:dst-heap-ops (İkili en küçük yığının maliyetleri) {lean="none: this library has not stated the operations of a binary heap as programs with a count of their steps"}
$n$ öğeli bir ikili en küçük yığın, Min işlemini $O(1)$ adımda yapar. Insert ve DecreaseKey işlemlerini en çok $\lfloor \log_2 n \rfloor$ anahtar karşılaştırmasıyla, ExtractMin işlemini ise en çok $2 \lfloor \log_2 n \rfloor$ karşılaştırmayla yapar. Her işlem yığın sırasını ve $\mathrm{pos}$ dizisini doğru tutar.
:::

::: proof
@alg:dst-decrease-key içindeki döngüyü, $v$ sanki $i$ yerindeymiş gibi okuyun. Değişmezin iki parçası vardır. Her ebeveyn ve çocuk çifti sıralıdır, belki yalnızca $i$ ile ebeveyni $p$ çifti hariç. $i > 0$ ise $\kappa(h_p)$, $i$'nin çocuklarının anahtarlarından büyük değildir. Başlangıçta birinci parça geçerlidir, çünkü $v$'deki daha düşük bir anahtar, çocuklarının anahtarlarından hâlâ büyük değildir. İkinci parça geçerlidir, çünkü $h_p$, $v$'nin eski anahtarından büyük değildi ve o da çocuklarının anahtarlarından büyük değildi.

3\. satırın çalıştığını varsayın, yani $\kappa(h_p) > k$. $h_p$ öğesi $i$'ye iner ve ikinci parça gereğince $i$'nin çocuklarıyla sıralıdır. $k$ anahtarı artık $p$'dedir ve $\kappa(h_p)$'den küçüktür. Böylece $p$, iki çocuğuyla da sıralıdır, çünkü $p$'nin öbür çocuğunun anahtarı en az $\kappa(h_p)$'dir. $p$'nin ebeveyni eski $h_p$'den ve $p$'nin öbür çocuğundan büyük değildi, bu yüzden ikinci parça yeni yerde geçerlidir. Döngü durduğunda $i = 0$ ya da $i$'nin ebeveyni $k$'dan büyük değildir ve yığın sıralıdır. Her geçiş bir düzey yukarı çıkar ve yığının yüksekliği $\lfloor \log_2 n \rfloor$ olduğundan en çok $\lfloor \log_2 n \rfloor$ karşılaştırma vardır. Insert bir DecreaseKey yapar. ExtractMin, kökten bir aşağı itme yapar ve @thm:srt-heapsort içindeki gibi her düzeyde en çok 2 karşılaştırma kullanır.
:::

`examples/D12/dict` testi, bir yığın ve bir Go haritası üzerinde yan yana 200 000 rastgele işlem çalıştırır. Her işlemden sonra yığın sırasını, `pos` dizisini ve @prop:dst-heap-ops sınırını kontrol eder.

## Yığınla Dijkstra algoritması

Dijkstra algoritması (@alg:dijkstra), $n$ köşeli, $m$ ayrıtlı ve $w(e) \ge 0$ ağırlıklı bir çizgede bir $s$ köşesinden başlayan en kısa yolları bulur. 3. satır, $F$ dışındaki en küçük $D(u)$ değerli $u$ köşesini seçer ve 5. satır $D(v)$ değerini düşürür. $D(v) < \infty$ olan ve $F$ içinde olmayan $v$ köşelerini $D(v)$ anahtarıyla tutan bir en küçük yığınla, 3. satır tek bir ExtractMin olur. 5. satır, $D(v)$ değeri $\infty$ idiyse tek bir Insert, değilse tek bir DecreaseKey olur. Her köşe en çok bir kez çıkarılır ve her ayrıt en çok iki kez gevşetilir, her uçtan bir kez. Böylece algoritma en çok $n$ ExtractMin çağrısı ve öbür iki işlemin $2m$ çağrısını yapar, her biri $O(\log n)$ adımda. Her köşedeki ayrıtların listeleriyle Dijkstra algoritması $O((n + m) \log n)$ adımda çalışır, her köşeye $s$'den ulaşılabiliyorsa $O(m \log n)$ adımda çalışır. 3. satırda bütün köşeleri taramak ise $O(n)$ adıma mal olur ve toplam $O(n^2)$ olur. $m$, $n^2 / \log n$'den çok küçükse yığın daha hızlıdır. `Dijkstra` adlı Go fonksiyonu bu planı izler ve testi, rastgele çizgelerde uzaklıkları Bellman ve Ford'un yavaş yöntemiyle karşılaştırır.

Bir $d$ çocuklu yığın, her düğüme $d$ çocuk verir, yani $di + 1, \dots, di + d$ yerlerini. Yüksekliği yaklaşık $\log_d n$'dir. DecreaseKey $O(\log_d n)$ adıma, ExtractMin $O(d \log_d n)$ adıma mal olur, çünkü bir aşağı itme her düzeyde $d$ çocuğu karşılaştırır. $m$, $n$'den çok büyükse Dijkstra algoritması ExtractMin'den çok daha fazla DecreaseKey çağırır ve o zaman büyük bir $d$ kazandırır (@exr:dst-d-ary).

## Binom yığınları

İkili bir yığın, iki yığını bütün anahtarlardan yeni bir yığın kurmaktan, yani $O(n)$ adımdan daha hızlı birleştiremez. Vuillemin'e [@vuillemin1978] ait binom yığınları bunu $O(\log n)$ adımda yapar. $B_0$ [binom ağacı]{.idx} tek bir düğümdür. $k \ge 1$ için $B_k$ ağacı, $B_{k-1}$'in iki kopyasıdır ve bir kopyanın kökü, öbür kopyanın kökünün en soldaki çocuğu olur. $k$ üzerinden tümevarımla, $B_k$ ağacının $2^k$ düğümü ve $k$ yüksekliği vardır ve kökünün $k$ çocuğu vardır: bunlar $B_{k-1}, B_{k-2}, \dots, B_0$ kopyalarının kökleridir.

$n$ anahtarlı bir **binom yığını** (binomial heap), her $k$ için en çok bir $B_k$ olan binom ağaçlarının bir listesidir ve her düğümde bir anahtar vardır. Her ağaçta her anahtar çocuklarının anahtarlarından büyük değildir. $B_k$ ağacı ancak ve ancak $n$'nin $2^k$ ağırlıklı biti 1 ise bulunur. Böylece $n \ge 1$ anahtarlı bir binom yığınının en çok $\lfloor \log_2 n \rfloor + 1$ ağacı vardır ve en küçük anahtarı köklerinden biridir.

$B_k$'nin yığın sıralı iki kopyası tek bir karşılaştırmayla bir $B_{k+1}$ olarak bağlanır: anahtarı büyük olan kök, öbür kökün en soldaki çocuğu olur. İki binom yığınının birleşimi, iki sayının 2 tabanında toplanması gibi $k = 0, 1, 2, \dots$ mertebelerinden geçer. $k$ mertebesinde sıfırdan üçe kadar ağaç vardır: her yığından bir ağaç ve $k - 1$ mertebesinden gelen bir elde. İki ya da üç ağaç varsa, ikisi $k + 1$ mertebesi için bir elde olarak bağlanır ve varsa kalan ağaç $k$ mertebesinde kalır.

::: proposition prop:dst-binomial-union (Binom yığınlarının birleşimi) {lean="none: this library has no binomial heaps yet"}
$n_1$ ve $n_2$ anahtarlı iki binom yığınının birleşimi, $n_1 + n_2$ anahtarlı bir binom yığınını $O(\log(n_1 + n_2))$ adımda verir. Böylece bir binom yığını Insert, Min ve ExtractMin işlemlerini $O(\log n)$ adımda yapar.
:::

::: proof
Bir bağlama, büyük kök küçük kökün altına gittiği için yığın sırasını korur ve $B_k$'nin iki kopyasından bir $B_{k+1}$ yapar. Sonunda her mertebeden en çok bir ağaç vardır ve düğüm sayıları $n_1 + n_2$ olarak toplanır. Her mertebe $O(1)$ adıma mal olur ve en büyük mertebe en çok $\log_2(n_1 + n_2)$'dir. Insert, tek anahtarlı bir yığınla birleşimdir. Min, en çok $\lfloor \log_2 n \rfloor + 1$ kökü tarar. ExtractMin, en küçük anahtarlı kökü $B_k$ ağacından çıkarır. Bu kökün çocukları, bir binom yığını oluşturan $B_{k-1}, \dots, B_0$ ağaçlarının kökleridir. Bunların yığının geri kalanıyla birleşimi $O(\log n)$ adıma mal olur.
:::

@fig:dst-binomial-heap bir birleşimi gösteriyor. $H_1$ yığınının $7$ anahtarı ve $B_2, B_1, B_0$ ağaçları vardır, $H_2$ yığınının ise $6$ anahtarı ve $B_2, B_1$ ağaçları vardır. 0 mertebesinde 41 ağacı kalır. 1 mertebesinde kökleri 28 ve 8 olan ağaçlar, kökü 8 olan bir $B_2$ olarak, yani bir elde olarak bağlanır. 2 mertebesinde üç ağaç vardır. Elde kalır ve kökleri 7 ve 3 olan ağaçlar, kökü 3 olan bir $B_3$ olarak bağlanır. Sonuçta $13 = 1101_2$ anahtar ve $B_3, B_2, B_0$ ağaçları vardır.

::: figure fig:dst-binomial-heap {fig=d12-dst-binomial-heap width=0.9}
İki binom yığınının birleşimi. Üstte, anahtarları 12, 7, 25, 15, 28, 33, 41 ve ağaçları $B_2, B_1, B_0$ olan $H_1$ ile anahtarları 18, 3, 37, 10, 8, 29 ve ağaçları $B_2, B_1$ olan $H_2$. Altta, 13 anahtarlı ve $B_3, B_2, B_0$ ağaçlı birleşimleri. Kökler gölgelidir ve en küçük anahtar 3 bir kökte durur.
:::

Bir binom yığınında DecreaseKey, anahtarı @alg:dst-decrease-key içindeki gibi ağacında yukarı taşır ve $O(\log n)$ adım sürer. Fredman ve Tarjan bunu [Fibonacci yığını]{.idx} [@fredman1987] ile daha ucuz yaptı. Insert, Min, Union ve DecreaseKey işlemlerini $O(1)$ amortize adımda, ExtractMin işlemini $O(\log n)$ amortize adımda yapar. Analizi @thm:amz-potential-method içindeki potansiyel yöntemini kullanır ve Fibonacci sayıları ağaçlarının büyüklüklerini sınırlar. Bir Fibonacci yığınıyla Dijkstra algoritması $n$ ExtractMin çağrısı ve en çok $2m$ ucuz çağrı yapar, böylece $O(m + n \log n)$ adımda çalışır [@fredman1987].

::: check chk:dst-priority-queues
1. Bir en küçük yığın $2, 5, 3, 9, 6, 4, 8$ anahtarlarını bu sırayla tutuyor. @alg:dst-decrease-key ile 6 anahtarını 1'e düşürün. Diziyi ve karşılaştırma sayısını verin.
2. 100 anahtarlı bir binom yığınında kaç ağaç vardır ve hangi mertebelerdendir?
3. Dijkstra algoritması, $n = 1000$ köşeli ve $m = 5000$ ayrıtlı bir çizgede ikili yığınla çalışıyor. Her yığın işleminin çağrı sayısını sınırlayın.
:::
