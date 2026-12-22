---
title: Algoritmalar
source: content/D3-graph-theory/04-hamiltonicity/06-ham-algorithms.md
source_hash: "6295a637"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Hamilton döngüsü için bilinen verimli bir test yoktur. Problem NP-tamdır; Karp'ın 21 probleminden biridir [@karp1972]. D12 Algoritmalar ve D14 Hesaplama Karmaşıklığı bunun ne anlama geldiğini açıklar. Bu yüzden P = NP olmadıkça bu bölümdeki yeter koşulların, kontrolü kolay bir karşıtı olamaz. Bu kısım, bütün sıralar üzerinden yapılan bir aramadan çok daha hızlı, kesin bir algoritma ve yoğun çizgeler için hızlı bir sezgisel yöntem verir.

## Alt kümeler üzerinde dinamik programlama

Köşelerin bütün sıraları üzerinden yapılan bir arama $n!$ ile orantılı zaman alır. Bellman ve aynı yıl Held ile Karp, kümelere dayanan bir yöntem verdi [@bellman1962; @held1962]. Bir köşeyi $0$ olarak sabitleyin. $0$'ı içeren bir $S$ kümesi ve bir $v \in S$ köşesi için, $0$'dan $v$'ye giden ve köşe kümesi tam olarak $S$ olan bir yol varsa $R(S, v)$ doğru olsun.

::: theorem thm:ham-held-karp (Bellman, Held ve Karp) {lean="none: a statement about the running time of an algorithm"}
$R(\{0\}, 0)$ değeri doğrudur ve $\lvert S \rvert \ge 2$ ile $v \in S - \{0\}$ için,
$$ R(S, v) = \bigvee_{w \in S - \{v\},\ wv \in E} R(S - \{v\}, w) . $$
$n \ge 3$ olan $G$ çizgesi, ancak ve ancak $0$'ın bir $v$ komşusu için $R(V, v)$ doğruysa Hamilton çizgesidir. Test, $2^n n^2$ ile orantılı zaman alır.
:::

::: proof
$0$'dan $v \ne 0$ köşesine giden ve köşe kümesi $S$ olan bir yol, $0$'dan $v$'nin bir $w$ komşusuna giden ve köşe kümesi $S - \{v\}$ olan bir yoldan ve ardından gelen $wv$ ayrıtından oluşur. Bu, indirgeme bağıntısını verir. $0$'dan geçen bir Hamilton döngüsü, $0$'dan $0$'ın bir $v$ komşusuna bütün köşelerden geçen bir yol ile $v0$ ayrıtından oluşur. $S$ kümesi için $2^{n-1}$ seçenek, $v$ için en çok $n$ seçenek vardır ve her değer en çok $n$ adım alır.
:::

Program değerleri ileriye doğru hesaplar. Bit maskesi olarak verilen her $S$ kümesi için, $R(S, v)$ değeri doğru olan $v$ uçlarının kümesini ikinci bir bit maskesi olarak saklar.

::: algorithm alg:ham-held-karp (Held-Karp)
1. $R(\{0\}) = \{0\}$ olsun
2. $0$'ı içeren $S$ kümeleri için, maskelerin artan sırasıyla: her $v \in R(S)$ ve $v$'nin $S$ dışındaki her $w$ komşusu için $w$'yi $R(S \cup \{w\})$ kümesine ekleyin
3. $R(V)$, $0$'ın bir komşusunu içeriyorsa doğru döndürün
:::

```go file=examples/D3/hamilton/hamilton.go region=heldkarp
reach := make([]uint32, 1<<n)
reach[1] = 1 // the path with the vertex 0 only
// the sets s that contain 0, in increasing order
for s := 1; s < 1<<n; s += 2 {
    for v := 0; v < n; v++ {
        if reach[s]>>v&1 == 0 {
            continue
        }
        for _, w := range g.Neighbors(v) {
            if s>>w&1 == 0 {
                reach[s|1<<w] |= 1 << w
            }
        }
    }
}
all := 1<<n - 1
end := -1
for _, v := range g.Neighbors(0) {
    if reach[all]>>v&1 == 1 {
        end = v // a Hamiltonian path from 0 to a neighbour of 0
    }
}
```

Maskelerin sırası doğrudur, çünkü $S \cup \{w\}$, $S$'den büyük bir sayıdır. @fig:ham-held-karp içindeki resim küçük bir çizge için tabloyu gösteriyor. `HeldKarp` fonksiyonu sonra bir döngü elde etmek için tabloda geriye doğru yürür. Test bu fonksiyonu, en çok 11 köşeli rastgele çizgelerde bir geri izleme aramasıyla karşılaştırır. Doğruluk değerleri yerine uzunluklarla kurulan aynı indirgeme bağıntısıyla [gezgin satıcı problemi]{.idx} $2^n n^2$ ile orantılı zamanda çözülür. Bu problem için, $c < 2$ olan bir $c$ sabitiyle $c^n$ zamanında çalışan bir algoritma bilinmemektedir.

::: figure fig:ham-held-karp {fig=d3-ham-held-karp width=0.75}
$13$ ve $24$ kirişleri eklenmiş $0 1 2 3 4$ 5-döngüsü için $R$ tablosu. Bir satır, $0$'ı içeren bir $S$ kümesidir ve $v$ sütunundaki bir nokta, $R(S, v)$'nin doğru olduğu anlamına gelir. Son satır $0$'ın $1$ ve $4$ komşularını içerir, bu yüzden çizge bir Hamilton çizgesidir.
:::

## Pósa döndürmeleri

Büyük yoğun çizgeler için rastgele bir arama iyi çalışır. $P = x_0 x_1 \dots x_k$, ucu $v = x_k$ olan bir yol olsun. $v$'nin $i < k - 1$ olan bir $x_i$ komşusu varsa,
$$ x_0 \dots x_i \, x_k x_{k-1} \dots x_{i+1} $$
aynı köşeler üzerinde, yeni ucu $x_{i+1}$ olan bir yoldur. Bu işleme [döndürme]{.idx} denir; D1'deki Dirac teoremi ispatında da kullanılmıştır (@fig:dirac-rotation). Pósa, yaklaşık $c\, n \log n$ ayrıtlı rastgele çizgelerin hemen hemen kesin olarak Hamilton çizgesi olduğunu göstermek için döndürmeleri kullandı [@posa1976].

::: algorithm alg:ham-posa (Pósa'nın sezgisel yöntemi)
1. rastgele bir köşede bir yola başlayın
2. tekrarlayın: $v$ yolun ucu olsun. Yol $n$ köşenin hepsini içeriyorsa ve $v$ başlangıç köşesine komşuysa döngüyü döndürün
3. $v$'nin rastgele bir $w$ komşusunu seçin. $w$ yolun dışındaysa yolu $w$ ile uzatın. $w$ yolun üzerindeyse ve $v$'den önceki köşe değilse yolu $w$ köşesinde döndürün
4. sabit sayıda adımdan sonra durun
:::

```go file=examples/D3/hamilton/hamilton.go region=posa
path := []int{rng.IntN(n)}
pos := make([]int, n) // pos[v] is the place of v on the path, or -1
for v := range pos {
    pos[v] = -1
}
pos[path[0]] = 0
for ; steps > 0; steps-- {
    v := path[len(path)-1]
    if len(path) == n && g.HasEdge(v, path[0]) {
        return path // the path closes to a Hamiltonian cycle
    }
    nb := g.Neighbors(v)
    if len(nb) == 0 {
        return nil
    }
    w := nb[rng.IntN(len(nb))]
    switch {
    case pos[w] < 0: // extend the path by w
        pos[w] = len(path)
        path = append(path, w)
    case pos[w] < len(path)-2: // rotate: reverse the part after w
        slices.Reverse(path[pos[w]+1:])
        for i := pos[w] + 1; i < len(path); i++ {
            pos[path[i]] = i
        }
    }
}
return nil
```

Sezgisel yöntem başarısız olabilir, bu yüzden nil sonucu hiçbir şey ispatlamaz. Bir döngü döndürdüğünde döngü doğrudur ve test bunu kontrol eder. $n$'nin 20 ile 99 arasında ve ayrıt olasılığının $0.3$ olduğu 200 rastgele çizgede test, $100 n^2$ adım içinde en az 190 döngü bulunmasını ister. Petersen çizgesinde ise @thm:ham-petersen gereğince başarısız olmalıdır.

Döndürmeler neden işe yarar? En uzun bir yolun $x_0$ başlangıcını sabitleyin ve $R$, döndürmelerle ulaşılabilen uçların kümesi olsun. Pósa lemması $\lvert N(R) \rvert \le 2 \lvert R \rvert - 1$ olduğunu söyler (@exr:ham-posa-lemma). Her küçük kümenin çok sayıda komşusu olduğu bir çizgede $R$ büyük olmak zorundadır. O zaman çok sayıdaki uç çiftinden birinin bir ayrıt olması olasıdır ve bu ayrıt yolu bir döngüye kapatır.

::: check chk:ham-algorithms
1. @thm:ham-held-karp, $n = 20$ için kaç tane $R(S, v)$ değeri kullanır? $19!$ ile karşılaştırın.
2. $1 2 3 4 5 6$ yolunu $6 3$ ayrıtında döndürün. Yeni yol nedir?
3. Sezgisel yöntem, $w$'nin $v$'den önceki köşe olduğu durumu neden atlar?
:::
