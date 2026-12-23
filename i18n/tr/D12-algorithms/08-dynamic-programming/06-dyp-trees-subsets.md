---
title: Ağaçlar ve alt kümeler
source: content/D12-algorithms/08-dynamic-programming/06-dyp-trees-subsets.md
source_hash: "be32881d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Ağaçlarda bağımsız kümeler

Bir çizgenin bağımsız kümesi, hiçbir iki köşesi arasında ayrıt bulunmayan bir köşe kümesidir (@def:col-clique-independent). En büyük bir bağımsız kümeyi bulmak genel çizgeler için zordur: Bölüm 12 bu problemin NP-tam olduğunu ispatlar. Bir ağaçta ise $O(n)$ adım yeter, çünkü alt problemler alt ağaçlardır.

Ağacı bir $r$ köşesinden köklendirin. Her $v$ köşesi için $T_v$, $v$ köşesinin ve soyundan gelen köşelerin alt ağacı olsun. $T_v$'nin en iyi bir bağımsız kümesi ya $v$ köşesini içerir ya da içermez. Bu iki durum çocuklardan farklı şeyler ister. $\operatorname{in}(v)$, $T_v$'nin $v$ köşesini içeren bir bağımsız kümesinin alabileceği en büyük eleman sayısı olsun. $\operatorname{out}(v)$ ise $v$ köşesini içermeyen bir bağımsız kümenin alabileceği en büyük eleman sayısı olsun.

::: proposition prop:dyp-tree-independent (Bir ağacın bağımsız kümeleri) {lean="none: the statement uses rooted trees with their subtrees, which this library has not stated yet"}
Çocukları $u_1, \dots, u_k$ olan bir $v$ köşesi için şunlar geçerlidir:
$$
\operatorname{in}(v) = 1 + \sum_{t=1}^{k} \operatorname{out}(u_t), \qquad \operatorname{out}(v) = \sum_{t=1}^{k} \max\bigl(\operatorname{in}(u_t), \operatorname{out}(u_t)\bigr),
$$
burada bir yaprak için $\operatorname{in}(v) = 1$ ve $\operatorname{out}(v) = 0$'dır. Ağacın en büyük bir bağımsız kümesinin eleman sayısı $\max(\operatorname{in}(r), \operatorname{out}(r))$'dir ve bütün değerler $O(n)$ adımda hesaplanır.
:::

::: proof
$T_v$ ağacının ayrıtları, $v$ köşesinden çocuklarına giden ayrıtlar ile $T_{u_t}$ alt ağaçlarının içindeki ayrıtlardır. Bu yüzden bir $I \subseteq T_v$ kümesi ancak ve ancak her $I \cap T_{u_t}$ parçası bağımsızsa ve $v \in I$ olduğunda hiçbir $u_t$ çocuğu $I$ içinde değilse bağımsızdır. $v \in I$ ise parçalar, $T_{u_t}$ ağaçlarının $u_t$ köşesini içermeyen bağımsız kümeleridir ve birbirinden ayrı seçilebilir. Bu durumda en büyük eleman sayısı $1 + \sum \operatorname{out}(u_t)$ olur. $v \notin I$ ise her parça, $T_{u_t}$ ağacının herhangi bir bağımsız kümesidir ve eleman sayısı en çok $\max(\operatorname{in}(u_t), \operatorname{out}(u_t))$ olur. En iyi parçalar bir araya geldiğinde de bağımsızdır. $n$ köşeli bir ağacın $n - 1$ ayrıtı vardır, bu yüzden bütün $v$ köşeleri üzerindeki toplamlar birlikte $n - 1$ terim içerir.
:::

Değerler yapraklardan yukarı doğru hesaplanmalıdır, böylece çocuklar ebeveynlerinden önce gelir. Go fonksiyonu önce köşeleri kökten başlayan bir aramanın sırasıyla listeler, sonra listeyi tersten tarar. Kümenin kendisini bulmak için kökten aşağı inin: $\operatorname{in}(r) \ge \operatorname{out}(r)$ ise $r$ köşesini alın. Kümedeki bir köşenin her çocuğunu atlayın. Kümede olmayan bir köşenin her çocuğunda aynı karşılaştırmayı yeniden yapın.

```go file=examples/D12/dynprog/tree.go region=tree-independent
for k := n - 1; k >= 0; k-- { // children before parents
    v := order[k]
    in[v] = 1
    for _, u := range adj[v] {
        if u != parent[v] {
            in[v] += out[u]
            out[v] += max(in[u], out[u])
        }
    }
}
```

@fig:dyp-tree-independent, 12 köşeli bir ağaç için değerleri gösteriyor. Köşe başına aynı iki değer, sayının yerine ağırlıklar toplamı konulduğunda köşe ağırlıkları için de işe yarar. Her köşe için birkaç değer daha tutulursa, en küçük köşe örtüsü ve en küçük baskın küme gibi ağaçlardaki birçok başka problem için de işe yarar (@exr:dyp-path-independent).

::: figure fig:dyp-tree-independent {fig=d12-dyp-tree-independent width=0.85}
12 köşeli bir ağaç ve her köşede $\operatorname{in}(v)/\operatorname{out}(v)$ çifti. Kökte iki değer de 7'dir. Kökten aşağı inilerek bulunan en büyük bağımsız küme $\{a, e, g, h, i, j, k\}$ vurgu renginde gösterilmiştir.
:::

## Gezgin satıcı problemi

Aşağıdaki probleme **gezgin satıcı problemi** (travelling salesman problem) denir. Girdi, $0, 1, \dots, n - 1$ numaralı $n$ şehir ve her sıralı çift için bir $d(i, j) \ge 0$ uzaklığıdır. Bir tur her şehri bir kez ziyaret eder ve başlangıca döner, yani tam çizgenin bir Hamilton döngüsüdür (@def:hamiltonian-cycle). Amaç, toplam uzunluğu en küçük olan bir tur bulmaktır. Bir tur 0 numaralı şehirden başlayabilir, bu yüzden denenecek $(n - 1)!$ tur vardır. $n = 20$ için bu sayı $10^{17}$'den büyüktür.

Bellman ile Held ve Karp'ın alt problemleri, ziyaret edilen şehirler kümesini ve yolun şu anda bulunduğu şehri hatırlar ama ziyaretlerin sırasını hatırlamaz [@bellman1962; @held1962]. Bir $S \subseteq \{1, \dots, n - 1\}$ kümesi ve bir $j \in S$ şehri için $C(S, j)$, 0'dan başlayan, $S$ içindeki şehirleri birer kez ziyaret eden ve $j$ şehrinde biten bir yolun en küçük uzunluğu olsun.

::: theorem thm:dyp-held-karp (Bellman-Held-Karp algoritması) {lean="none: this library has not stated the travelling salesman problem and its table over the subsets yet"}
$C(\{j\}, j) = d(0, j)$'dir ve $|S| \ge 2$ ile $j \in S$ için şu eşitlik geçerlidir:
$$
C(S, j) = \min_{i \in S \setminus \{j\}} \bigl(C(S \setminus \{j\}, i) + d(i, j)\bigr).
$$
Bir turun en küçük uzunluğu $\min_{j} \bigl(C(\{1, \dots, n-1\}, j) + d(j, 0)\bigr)$'dır. @alg:dyp-held-karp bunu $O(2^n n^2)$ adımda ve $O(2^n n)$ bellekle hesaplar.
:::

::: proof
$|S| \ge 2$ olmak üzere, 0'dan $S$ içinden geçip $j$ şehrinde biten bir yolda, $j$ şehrinden hemen önce gelen bir $i \in S \setminus \{j\}$ şehri vardır. Yolun $i$ şehrine kadar olan parçası, 0'dan $S \setminus \{j\}$ içinden geçip $i$ şehrinde biten bir yoldur. Böyle her yol, $i$ şehrinden $j$ şehrine giden yay ile uzatılabilir. Bu yüzden en küçük uzunluk, $i$ üzerinden $i$ şehrine giden en iyi yolun uzunluğu artı $d(i, j)$ değerlerinin minimumudur. Bir tur, $\{1, \dots, n-1\}$ kümesinin tamamından geçip bir $j$ şehrinde biten bir yol ve ardından $j$ şehrinden 0'a dönen yaydır. $(S, j)$ çiftlerinin sayısı $2^{n-1} n$'den azdır ve her biri $n$'den az şehir üzerinden bir minimum alır.
:::

::: algorithm alg:dyp-held-karp (Bellman-Held-Karp)
Girdi: $n \ge 2$ olmak üzere $0 \le i, j < n$ için $d(i, j)$ uzaklıkları.

1. $j = 1, \dots, n - 1$ için: $C(\{j\}, j) = d(0, j)$ olsun
2. $s = 2, \dots, n - 1$ için, $|S| = s$ olan her $S \subseteq \{1, \dots, n-1\}$ için, her $j \in S$ için:
3. $\quad$ $C(S, j)$ değerini @thm:dyp-held-karp ile hesaplayın
4. $\min_j \bigl(C(\{1, \dots, n-1\}, j) + d(j, 0)\bigr)$ değerini döndürün
:::

Go fonksiyonu bir kümeyi bit maskesi olarak saklar. Burada $j - 1$ numaralı bit $j$ şehrini temsil eder. $S$ kümesinin bir alt kümesinin maskesi $S$ kümesinin maskesinden küçüktür. Bu yüzden maskeler üzerinde artan sırayla dönen bir döngü, her $C(S \setminus \{j\}, i)$ değerini gerekmeden önce bulur.

```go file=examples/D12/dynprog/heldkarp.go region=held-karp
c := make([][]int, full) // c[S][j]: the shortest path from 0 through S that ends at j in S
for s := range c {
    c[s] = make([]int, n)
    for j := range c[s] {
        c[s][j] = inf
    }
}
for j := 1; j < n; j++ {
    c[1<<(j-1)][j] = d[0][j]
}
for s := 1; s < full; s++ { // subsets in increasing order, so subsets come first
    if bits.OnesCount(uint(s)) < 2 {
        continue
    }
    for j := 1; j < n; j++ {
        if s&(1<<(j-1)) == 0 {
            continue
        }
        r := s &^ (1 << (j - 1)) // S without j
        for i := 1; i < n; i++ {
            if r&(1<<(i-1)) != 0 && c[r][i]+d[i][j] < c[s][j] {
                c[s][j] = c[r][i] + d[i][j]
            }
        }
    }
}
```

@fig:dyp-held-karp, beş şehir için alt kümeleri bir kafes olarak gösteriyor. Tabloda 32 durum vardır, buna karşılık $4! = 24$ tur vardır. Küçük $n$ için turlar daha azdır. Ama $n = 20$ için tabloda $19 \cdot 2^{18}$, yani yaklaşık $5 \cdot 10^6$ durum vardır ve yaklaşık $10^8$ adım gerekir. Buna karşılık tur sayısı $10^{17}$'den fazladır. $O(2^n n^2)$ süresi yine de üsteldir. Bölüm 12, gezgin satıcı probleminin NP-zor olduğunu gösterir. Genel uzaklıklar için, $c < 2$ bir sabit olmak üzere $O(c^n)$ adımda çalışan bir algoritma bilinmemektedir.

::: figure fig:dyp-held-karp {fig=d12-dyp-held-karp width=0.9}
Beş şehirli bir problem için $\{1, 2, 3, 4\}$ şehirlerinin 16 alt kümesi, eleman sayısına göre ve her birinin $(S, j)$ durum sayısıyla. Vurgu renginde gösterilen $\{3\}$, $\{3, 4\}$, $\{2, 3, 4\}$, $\{1, 2, 3, 4\}$ zinciri, uzunluğu 21 olan en iyi tur $0, 3, 4, 2, 1, 0$ için $C = 5, 9, 14, 18$ değerlerini taşır.
:::

::: check chk:dyp-trees-subsets
1. Bir ucundan köklendirilmiş beş köşeli bir yol için $\operatorname{in}$ ve $\operatorname{out}$ değerlerini bulun.
2. $n$ şehir için @thm:dyp-held-karp tablosunda kaç tane $(S, j)$ durumu vardır?
3. $(S, j)$ durumu neden yalnızca $S$ kümesini değil, son $j$ şehrini de gerektirir?
:::
