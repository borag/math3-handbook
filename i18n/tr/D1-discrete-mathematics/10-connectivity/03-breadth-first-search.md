---
title: Uzaklık ve genişlik öncelikli arama
source: content/D1-discrete-mathematics/10-connectivity/03-breadth-first-search.md
source_hash: "8f796caf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kasabadan ötekine en kısa yolculuk kaç tren aktarması ister? Bir çizgede bu soru, bir yürüyüşün en az kaç adımdan oluştuğunu sorar. Bu kısımda iki köşe arasındaki uzaklığı tanımlıyoruz ve bir köşeden bütün uzaklıkları hesaplayan algoritmayı veriyoruz.

## Uzaklık

::: definition def:graph-distance (Uzaklık)
$u$ ve $v$, bir $G$ çizgesinin köşeleri olsun. $u$'dan $v$'ye giden bir yürüyüşün en küçük uzunluğuna **uzaklık** (distance) denir ve $d(u, v)$ ile gösterilir. $v$ köşesine $u$'dan erişilemiyorsa $d(u, v) = \infty$ alırız.
:::

::: lean def:graph-distance
:::

@prop:walk-contains-path gereğince en kısa yürüyüş bir yoldur, bu yüzden $d(u, v)$ aynı zamanda $u$'dan $v$'ye giden bir yolun en küçük uzunluğudur. Uzaklık, geometrideki uzaklığın özelliklerine sahiptir: ancak ve ancak $u = v$ ise $d(u, v) = 0$ olur, $d(u, v) = d(v, u)$ olur ve şu eşitsizlik geçerlidir:
$$ d(u, w) \le d(u, v) + d(v, w) , $$ {#eq:conn-triangle}
çünkü $u$'dan $v$'ye giden en kısa yürüyüşün ardından $v$'den $w$'ye giden en kısa yürüyüş, $u$'dan $w$'ye giden bir yürüyüştür. Bağlantılı bir çizgenin [çap]{.idx}ı, köşelerinden ikisi arasındaki en büyük uzaklıktır. $C_n$ içinde çap $\lfloor n/2 \rfloor$'dir. $Q_d$ hiperküpünde çap $d$'dir, çünkü iki kelime arasındaki uzaklık, farklı oldukları yerlerin sayısıdır.

## Arama

Bir başlangıç köşesi $s$ seçin. Uzaklığı 1 olan köşeler $s$'nin komşularıdır. Uzaklığı 2 olan köşeler, bunların daha önce görülmemiş komşularıdır ve böyle sürer. Bu fikri izleyen aramaya **genişlik öncelikli arama** (breadth-first search) denir. Bulduğu ama henüz incelemediği köşeleri bir [kuyruk]{.idx}ta tutar. Yeni elemanlar kuyruğun sonuna gider, işlenecek sonraki eleman ise kuyruğun başından gelir.

::: algorithm alg:bfs (s köşesinden genişlik öncelikli arama)
1. $\mathrm{dist}(s) = 0$ yapın, diğer her $v$ köşesi için $\mathrm{dist}(v) = -1$ yapın; $s$'yi kuyruğa koyun
2. kuyruk boş değilken:
3. $\quad$ kuyruğun başındaki $u$ köşesini alın
4. $\quad$ $u$'nun $\mathrm{dist}(v) = -1$ olan her $v$ komşusu için:
5. $\quad\quad$ $\mathrm{dist}(v) = \mathrm{dist}(u) + 1$ ve $\mathrm{parent}(v) = u$ yapın, $v$'yi kuyruğun sonuna koyun
:::

::: lean alg:bfs
:::

$-1$ değeri, aramanın henüz bulmadığı bir köşeyi işaretler. `examples/D1/bfs` içindeki `Search` fonksiyonu bu adımları Bölüm 9'daki çizge tipi üzerinde yapar:

```go file=examples/D1/bfs/bfs.go region=bfs
dist[s] = 0
queue := []int{s}
for len(queue) > 0 {
    u := queue[0] // take the vertex at the front of the queue
    queue = queue[1:]
    for _, v := range g.Neighbors(u) {
        if dist[v] == -1 { // v is new: it goes into the next layer
            dist[v] = dist[u] + 1
            parent[v] = u
            queue = append(queue, v)
        }
    }
}
```

Her köşe kuyruğa en çok bir kez girer, çünkü girdiği anda işareti $-1$'den değişir. $u$ kuyruktan çıktığında arama onun $\deg(u)$ komşusuna bakar. Bu yüzden süre, @thm:handshake gereğince $n + \sum_u \deg(u) = n + 2m$ ile orantılıdır: arama her komşuluk listesini bir kez okur. Her $v \ne s$ köşesinden ebeveynine giden ayrıtlar [arama ağacı]{.idx}nı oluşturur; bu ağaç @fig:bfs-layers içinde renkli çizilmiştir.

::: figure fig:bfs-layers {fig=d1-bfs-layers width=0.85}
$s$ köşesinden genişlik öncelikli arama. Her köşe, $s$'ye uzaklığının sütununda durur ve uzaklık altına yazılmıştır. Renkli ayrıtlar her köşeyi ebeveynine bağlar; gri ayrıtlar çizgenin diğer ayrıtlarıdır. Hiçbir ayrıt bir sütunu atlamaz.
:::

## Aramanın neden doğru olduğu

Arama köşeleri $s$'ye uzaklık sırasıyla bulur. İspat bu fikri izler.

::: theorem thm:bfs-distance (Genişlik öncelikli arama uzaklıkları bulur)
@alg:bfs durduğunda, $s$'den erişilebilen her $v$ köşesi için $\mathrm{dist}(v) = d(s, v)$ olur, diğer köşeler için $\mathrm{dist}(v) = -1$ olur. $\mathrm{dist}(v) \ge 0$ olan her $v \ne s$ için ebeveynler boyunca geri yürüyüş, $(v, \mathrm{parent}(v), \mathrm{parent}(\mathrm{parent}(v)), \dots, s)$, $v$'den $s$'ye giden en kısa bir yoldur.
:::

::: proof
Önce, bulunan her $v$ köşesi için $\mathrm{dist}(v) \ge d(s, v)$ olduğunu gösterelim. Gerçekten, ebeveynler $v$'den $s$'ye uzunluğu $\mathrm{dist}(v)$ olan bir yürüyüş verir; çünkü her köşe ebeveynine komşudur ve değeri ebeveyninin değerinden bir fazladır.

İkinci olarak, kuyruktaki değerler hiç azalmaz ve her an en çok iki ardışık değer, $t$ ve $t + 1$ değerlerini alır. Bu, kuyruğun yalnızca $s$'yi tuttuğu başlangıçta doğrudur. Bir adım, en küçük $t$ değerine sahip bir $u$ köşesini baştan alır ve $t + 1$ değerli köşeleri sona koyar. Böylece iki özellik doğru kalır. Buradan, köşelerin $\mathrm{dist}$ değerinin azalmadığı bir sırayla kuyruktan çıktığı sonucu çıkar.

Üçüncü olarak, $\mathrm{dist}(v) \le d(s, v)$ olur. Olmadığını varsayalım ve bunun sağlanmadığı erişilebilir köşeler arasından $d(s, v) = k$ değeri en küçük olan $v$'yi seçelim. O zaman $v \ne s$, yani $k \ge 1$. $u$, $s$'den $v$'ye giden bir en kısa yolda $v$'den önceki köşe olsun. O zaman $d(s, u) = k - 1$ olur, dolayısıyla $v$'nin seçimi gereğince $\mathrm{dist}(u) = k - 1$ olur ve $u$ bir aşamada kuyruktan çıkar. O anda ya $v$ zaten bulunmuştur ya da $u$ onu bulur. $u$ onu bulursa $\mathrm{dist}(v) = k$ olur. $v$ daha önce bulunmuşsa, onu $u$'dan önce kuyruktan çıkan bir $w$ köşesi bulmuştur, bu yüzden $\mathrm{dist}(v) = \mathrm{dist}(w) + 1 \le \mathrm{dist}(u) + 1 = k$ olur. Her iki durumda da $\mathrm{dist}(v) \le k$ olur ve bu bir çelişkidir. Özel olarak erişilebilir her köşe bulunur.

Erişilemeyen bir köşe hiç bulunmaz, çünkü arama yalnızca ayrıtlar boyunca ilerler. Böylece erişilebilir köşeler için $\mathrm{dist}(v) = d(s, v)$ olur ve ebeveynler boyunca yürüyüşün uzunluğu $d(s, v)$'dir; dolayısıyla bu en kısa bir yürüyüştür ve bu yüzden bir yoldur.
:::

::: lean thm:bfs-distance
:::

Teoremi bir resimde görebiliriz: @fig:bfs-layers içinde hiçbir ayrıt, yan yana olmayan iki sütunu bağlamaz. $uv$ ayrıtı, @eq:conn-triangle gereğince $d(s, v) \le d(s, u) + 1$ verir ve ters yönde de aynısı geçerlidir, bu yüzden iki uzaklık en çok 1 farklıdır.

## Aramanın verdikleri

`examples/D1/bfs` içindeki `Path` fonksiyonu, ebeveynler boyunca yürüyüşü $s$'den $t$'ye doğru sırayla döndürür; bu bir en kısa yoldur. `Components` fonksiyonu, daha önceki hiçbir aramanın bulmadığı her köşeden aramayı çalıştırır ve her köşeye bileşeninin numarasını verir. Süresi yine $n + m$ ile orantılıdır, çünkü her köşeyi tek bir arama bulur.

::: example ex:conn-bfs-run (Elle bir arama)
Köşeleri sırayla $0, \dots, 5$ olan $C_6$ döngü çizgesini alın ve $14$ ayrıtını ekleyin. $s = 0$ köşesinden başlayın, komşuları artan sırayla alın. Kuyruk önce $(0)$, sonra $(1, 5)$ olur; 1 köşesi 2 ve 4'ü bulunca $(5, 2, 4)$ olur; 5 yeni bir şey bulmadığı için $(2, 4)$ olur; sonra $(4, 3)$ ve $(3)$ olur. $0, \dots, 5$ köşelerinin uzaklıkları $0, 1, 2, 3, 2, 1$'dir ve 3'e ebeveynler boyunca giden yol $(0, 1, 2, 3)$'tür.
:::

::: pitfall pit:conn-mark-early (Bir köşeyi kuyruğa girerken işaretleyin)
Arama $\mathrm{dist}(v)$ değerini $v$ kuyruğa girerken atar, kuyruktan çıkarken değil. Bekleseydi, aynı katmanda iki komşusu olan bir köşe kuyruğa iki kez girerdi ve yoğun bir çizgede kuyruk $m$ mertebesinde elemana kadar büyüyebilirdi.
:::

::: check chk:conn-bfs
1. Petersen çizgesinin bir köşesinden diğer bütün köşelere olan uzaklıkları bulun. Petersen çizgesinin çapı kaçtır?
2. @ex:conn-bfs-run örneğinde arama komşuları azalan sırayla alırsa ne değişir?
3. Sonraki elemanın sondan geldiği bir yığıt kullanan arama neden uzaklıkları bulmaz?
:::
