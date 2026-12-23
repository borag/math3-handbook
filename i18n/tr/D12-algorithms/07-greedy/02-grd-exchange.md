---
title: Değiştirme argümanları
source: content/D12-algorithms/07-greedy/02-grd-exchange.md
source_hash: "fd3fdea9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Aralık bölüntüleme

Şimdi salonun birçok odası var ve her isteğe bir oda verilmelidir. Aynı odadaki iki istek uyumlu olmalıdır. Kaç oda gerekir? Bir aralık kümesinin derinliği, zamanın aynı noktasını içeren aralıkların en büyük sayısıdır. $d$ aralık $t$ zamanını içeriyorsa bu aralıklar $d$ farklı oda ister, yani en az derinlik kadar oda gerekir. @fig:grd-opening içindeki aralıkların derinliği 4'tür: $3, 5, 6, 7$ numaralı aralıkların hepsi $6.5$ zamanını içerir. Açgözlü bir kural bu sınıra ulaşır.

::: algorithm alg:grd-interval-partitioning (Aralık bölüntüleme)
Girdi: $[s_1, f_1), \dots, [s_n, f_n)$ aralıkları.

1. aralıkları $s_1 \le s_2 \le \dots \le s_n$ olacak biçimde sıralayın; $H$, odalardan oluşan ve bir odanın anahtarı odadaki son aralığın bitiş zamanı olan boş bir en küçük yığın olsun
2. $i = 1, \dots, n$ için:
3. $\quad$ $H$ boş değilse ve en küçük anahtarı en çok $s_i$ ise: bu odayı $H$'den çıkarın, $i$'yi ona koyun ve $f_i$ anahtarıyla yeniden ekleyin
4. $\quad$ değilse: yeni bir oda açın, $i$'yi ona koyun ve $f_i$ anahtarıyla $H$'ye ekleyin
5. odaları döndürün
:::

::: proposition prop:grd-interval-partitioning (Oda sayısı derinliğe eşittir) {lean="none: the proof follows the greedy assignment of rooms in the order of the start times, and it is long"}
@alg:grd-interval-partitioning algoritması her aralığa, her odadaki aralıklar ikişer ikişer uyumlu olacak biçimde bir oda verir. Oda sayısı, olabilecek en küçük sayı olan $d$ derinliğine eşittir. Algoritma $O(n \log n)$ adımda çalışır.
:::

::: proof
Bir odanın anahtarı, son aralığının bitişidir. 3. satırda yeni aralık bu bitişte ya da ondan sonra başlar, bu yüzden odanın son aralığıyla uyumludur. Oda aralıklarını başlangıç zamanının artan sırasıyla aldığı için, odanın önceki aralıkları daha da erken biter. Böylece her oda uyumlu aralıklar içerir.

$i$ aralığı için 4. satırın $k + 1$ numaralı odayı açtığını varsayın. O zaman $k$ odanın hepsinin anahtarı $s_i$'den büyüktür. Başlangıçların sırasına göre her odanın son aralığı $s_i$'de ya da daha önce başlamıştır ve $s_i$'den sonra biter. Yani bu $k$ aralığın ve $i$ aralığının hepsi $s_i$ zamanını içerir ve $k + 1 \le d$ olur. Böylece algoritma en çok $d$ oda açar. Her oda uyumlu aralıklar içerdiği için, derinliği $d$ olan bir noktayı içeren $d$ aralıktan en çok birini barındırır. Demek ki en az $d$ oda vardır. Sıralama $O(n \log n)$ adım alır ve döngünün her adımı, her biri $O(\log n)$ adım süren $O(1)$ yığın işlemi yapar (@prop:dst-heap-ops).
:::

@fig:grd-rooms içindeki resim, @fig:grd-opening içindeki aralıklar için dört odayı gösterir. Go dilindeki `Partition` fonksiyonunda yığın, bir bitiş zamanı ile bir oda numarasından oluşan ikilileri tutar.

::: figure fig:grd-rooms {fig=d12-grd-rooms width=0.95}
@alg:grd-interval-partitioning algoritmasının @fig:grd-opening içindeki on iki aralığa verdiği odalar, her oda için bir satır. $6.5$ zamanındaki kesik çizgi dört aralıkla kesişir, yani derinlik 4'tür ve algoritma dört oda açar.
:::

```go file=examples/D12/greedy/intervals.go region=partition
assign := make([]int, len(iv))
h := &rooms{}
for _, i := range idx { // the intervals by increasing start time
    if h.Len() > 0 && (*h)[0].free <= iv[i].S { // the room that frees first is free
        r := heap.Pop(h).(room)
        assign[i] = r.id
        heap.Push(h, room{iv[i].F, r.id})
    } else { // open a new room
        assign[i] = h.Len()
        heap.Push(h, room{iv[i].F, h.Len()})
    }
}
```

Aralık bölüntüleme, bir aralık çizgesinin boyanmasıdır: köşeler aralıklardır ve iki köşe, aralıklar çakıştığında komşudur. Algoritma, başlangıçların sırasında yapılan açgözlü boyamadır (@alg:greedy-coloring) ve derinlik, en büyük kliğin büyüklüğüdür. Yani aralık çizgeleri yalnızca en büyük klikleri kadar renk ister.

## Gecikme

Bir makine $n$ işi, tek tek ve ara vermeden çalıştırmalıdır. $j$ işi $p_j > 0$ süre ister ve son teslim zamanı $d_j$'dir. Bir çizelge, işlerin bir sırasıdır. Çizelge 0 zamanında başlar ve $j$ işi, $j$ dahil ona kadar olan işlerin sürelerinin toplamı olan $C_j$ zamanında biter.

::: definition def:grd-lateness (Gecikme)
Bir çizelgede $j$ işinin gecikmesi $L_j = \max(0, C_j - d_j)$'dir. Çizelgenin en büyük gecikmesi $L_{\max} = \max_j L_j$'dir. $i$ işi $j$ işinden önce çalışıyor ama $d_i > d_j$ ise bu iş çifti bir inversiyondur.
:::

::: lean def:grd-lateness
:::

Önce en erken son teslim zamanı (EDF) kuralı, işleri son teslim zamanının artan sırasıyla çalıştırır ve $p_j$ sürelerini yok sayar. Sıralama için $O(n \log n)$ adım alır.

::: algorithm alg:grd-edf (Önce en erken son teslim zamanı)
Girdi: $p_j$ süreli ve $d_j$ son teslim zamanlı işler.

1. işleri $d_1 \le d_2 \le \dots \le d_n$ olacak biçimde sıralayın
2. işleri bu sırayla, 0 zamanından başlayarak ve ara vermeden çalıştırın
:::

```go file=examples/D12/greedy/lateness.go region=edf
order := make([]int, len(jobs))
for i := range order {
    order[i] = i
}
slices.SortStableFunc(order, func(a, b int) int { return jobs[a].D - jobs[b].D })
```

EDF'nin optimal olduğunun ispatı yeni bir yöntem kullanır. Herhangi bir optimal çizelge alın. Onu adım adım açgözlü çizelgeye dönüştürün. Her adım iki işin yerini değiştirir ve hiçbir adım çizelgeyi kötüleştirmez. Sonunda açgözlü çizelge optimal olan kadar iyidir. Bu biçimdeki bir ispata **değiştirme argümanı** (exchange argument) denir.

::: theorem thm:grd-lateness (Önce en erken son teslim zamanı kuralı optimaldir) {lean="none: this library has lateness and inversions, but not the exchange argument that removes the inversions"}
Bütün çizelgeler arasında, @alg:grd-edf algoritmasının çizelgesinden daha küçük bir en büyük gecikmesi olan çizelge yoktur.
:::

::: proof
İki olguya ihtiyacımız var. Birincisi, inversiyonu olmayan bütün çizelgelerin en büyük gecikmesi aynıdır. Bu tür çizelgeler yalnızca son teslim zamanları eşit olan işlerin sırasında farklılaşır. Aynı $d$ son teslim zamanına sahip işler tek blok olarak çalışır ve blok her sıralamada aynı zamanda biter. Bloktaki en büyük gecikme, son işinin gecikmesidir; bu, bloğun $C$ bitişi için $\max(0, C - d)$'dir. Yani $L_{\max}$ aynıdır.

İkincisi, bir çizelgede inversiyon varsa, birbirine bitişik iki işten oluşan bir inversiyon vardır. Gerçekten, $i$ ile $j$ arasında hiçbir adımda son teslim zamanları azalmıyorsa $d_i \le d_j$ olur. $i$ işi $j$ işinden hemen önce çalışsın ve $d_i > d_j$ olsun; ikisinin yerini değiştirin. Diğer işlerin bitiş zamanları değişmez. $j$ işi artık daha erken biter, bu yüzden gecikmesi artmaz. $i$ işi artık eski $C_j$ zamanında biter, yani yeni gecikmesi $\max(0, C_j - d_i) \le \max(0, C_j - d_j)$'dir ve bu, $j$'nin eski gecikmesidir. Böylece $L_{\max}$ artmaz ve inversiyon sayısı bir azalır.

Şimdi optimal bir çizelgeyle başlayın ve hiç kalmayana kadar bitişik inversiyonların yerini değiştirin. Bu en çok $\binom{n}{2}$ yer değiştirme alır ve sonuç hâlâ optimaldir. Sonuçta inversiyon yoktur, EDF çizelgesinde de yoktur. Birinci olguya göre ikisinin en büyük gecikmesi aynıdır.
:::

@fig:grd-lateness içindeki resim bir yer değiştirmeyi gösterir. Son teslim zamanı 6 olan $x$ işi, son teslim zamanı 4 olan $y$ işinden önce çalışıyor. Yer değiştirmeden sonra $y$ zamanında biter ve $x$, $y$'nin eski bitişinde biter; bu da son teslim zamanının içindedir.

::: figure fig:grd-lateness {fig=d12-grd-lateness width=0.95}
$a$, $x$ ve $y$ işlerinin süreleri $1, 3, 2$ ve son teslim zamanları $2, 6, 4$'tür; bunlar her satırın üstünde işaretlenmiştir. $a, x, y$ sırasında $x, y$ çifti bir inversiyondur ve $y$ 2 gecikir. Yer değiştirmeden sonra sıra $a, y, x$ olur ve hiçbir iş gecikmez.
:::

## Smith kuralı

Şimdi her işin bir $w_j > 0$ ağırlığı var ve amaç, bitiş zamanlarının ağırlıklı toplamı $\sum_j w_j C_j$'yi en küçük yapmaktır. Bütün ağırlıklar 1 ise bu, bir işin sonucunu beklediği ortalama süredir ve en kısa iş önce çalışmalıdır. Genel durumda $p_j / w_j$ oranı belirleyicidir.

::: proposition prop:grd-smith (Smith kuralı) {lean="none: the proof needs an exchange argument on schedules with weights, which this library has not stated yet"}
Bir çizelgenin $\sum_j w_j C_j$ ağırlıklı toplamı ancak ve ancak çizelge işleri $p_j / w_j$ oranının artan sırasıyla çalıştırıyorsa en küçüktür; oranı eşit olan işler kendi aralarında herhangi bir sırada olabilir.
:::

::: proof
Bir çizelgede $i$ işi $j$ işinden hemen önce çalışsın ve ikisinin yerini değiştirin. Çiftten önceki ve sonraki işlerin bitiş zamanları değişmez. $i$'nin bitişi $p_j$ kadar artar, $j$'nin bitişi $p_i$ kadar azalır. Böylece toplam $w_i p_j - w_j p_i$ kadar değişir. Bu değişim ancak ve ancak $p_i / w_i > p_j / w_j$ ise negatiftir.

Yani optimal bir çizelgede $p_i / w_i > p_j / w_j$ olan bitişik bir çift yoktur ve bu yüzden çizelge işleri oranın artan sırasıyla çalıştırır. Bu sıradaki iki çizelge yalnızca eşit oranlı blokların içinde farklılaşır. Oranı eşit olan iki bitişik işin yerini değiştirmek toplamı değiştirmez ve bu tür yer değiştirmeler bir bloğun bir sırasını herhangi bir diğerine dönüştürür. Böylece bu sıradaki bütün çizelgelerin toplamı aynıdır ve bu toplam en küçüktür.
:::

Go dilindeki `SmithOrder` fonksiyonu $p_a w_b$ ile $p_b w_a$'yı karşılaştırır, bu yüzden bölme gerekmez. EDF ve Smith kuralı, ikisi de bitişik çiftler üzerinde değiştirme argümanlarıdır ama iki kural farklı verilere bakar. EDF süreleri yok sayar, Smith kuralı son teslim zamanlarını yok sayar. @exr:grd-smith-exchange alıştırması aynı yer değiştirmeyi başka amaçlara uygular.

::: check chk:grd-exchange
1. $[0, 4)$, $[1, 3)$, $[2, 5)$, $[3, 6)$, $[5, 7)$ aralıklarının derinliğini ve @alg:grd-interval-partitioning algoritmasının verdiği odaları bulun.
2. Üç işin süreleri $2, 1, 3$ ve son teslim zamanları $4, 2, 3$'tür. EDF çizelgesini ve en büyük gecikmesini bulun.
3. İki işin değerleri $p = 3, w = 1$ ve $p = 1, w = 2$'dir. Smith kuralına göre hangisi önce çalışır ve ağırlıklı toplam kaçtır?
:::
