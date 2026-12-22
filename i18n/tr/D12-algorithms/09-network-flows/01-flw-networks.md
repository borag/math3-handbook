---
title: Akış ağları
source: content/D12-algorithms/09-network-flows/01-flw-networks.md
source_hash: "fefe0aae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ağda yerler ve bu yerler arasında bağlantılar vardır. Her bağlantı malları tek yönde ve bir sınıra kadar taşır. Bir yer malı üretir, bir başka yer onu tüketir. Diğer bütün yerler malı ileri aktarır ve hiçbir şey saklamaz. Sonraki iki tanım bunu kesin hâle getirir.

::: definition def:flw-network (Akış ağı)
Her $(u, v) \in E$ yayı için bir $c(u, v) \ge 0$ kapasitesi ve iki farklı köşesi, kaynak $s$ ve kuyu $t$ verilmiş bir $(V, E)$ yönlü çizgesine (@def:gra-digraph) **akış ağı** (flow network) denir ve bu ağ $N = (V, E, c, s, t)$ ile gösterilir. Yay olmayan her $(u, v)$ ikilisi için $c(u, v) = 0$ koyarız.
:::

::: lean def:flw-network
:::

Bölüm 6'daki gibi $n = |V|$ ve $m = |E|$ yazarız. $(u, v)$ ve $(v, u)$ yaylarının ikisi de bulunabilir ve her birinin kendi kapasitesi vardır. Kapasiteler gerçek sayılardır ve @sec:flw-mfmc kısmından itibaren çoğu zaman tam sayıdır. İki $A, B \subseteq V$ kümesi ve köşe ikilileri üzerinde tanımlı bir $g$ fonksiyonu için şunu yazarız:
$$g(A, B) = \sum_{u \in A} \sum_{v \in B} g(u, v).$$
Tek bir köşe için $g(\{v\}, B)$ yerine $g(v, B)$ yazarız.

::: definition def:flw-flow (Akış)
$N$ içinde, köşe ikilileri üzerinde tanımlı ve şu iki özelliği taşıyan bir $f$ fonksiyonuna **akış** (flow) denir.

1. Kapasite: Her $u, v$ için $0 \le f(u, v) \le c(u, v)$.
2. Korunum: $s, t$ dışındaki her $v$ köşesi için $f(V, v) = f(v, V)$.

$|f| = f(s, V) - f(V, s)$ sayısına, yani $s$'den çıkan akış eksi $s$'ye giren akışa **akışın değeri** (value of the flow) denir.
:::

::: lean def:flw-flow
:::

Kapasite koşulundan, $(u, v)$ bir yay değilse $f(u, v) = 0$ olur. Yani bir akış, her yay üzerinde bir sayıdır. Korunum, $s$ ve $t$ dışındaki her köşenin aldığı her şeyi ileri aktardığını söyler. Bütün ikililer için $f(u, v) = 0$ olan sıfır akış, değeri 0 olan bir akıştır. Değer, $s$'nin gönderdiğini, $s$'ye geri döneni çıkararak sayar. Bu bölümdeki ağların çoğunda $s$'ye giren yay yoktur ve o zaman $|f| = f(s, V)$ olur.

Değeri kuyu alır. Bunu görmek için bütün köşelerde çıkan akış ile giren akış arasındaki farkı toplayın. Her $(u, v)$ ikilisi bir kez artı işaretiyle, $u$ köşesinde, bir kez de eksi işaretiyle, $v$ köşesinde görünür:
$$\sum_{v \in V} \bigl( f(v, V) - f(V, v) \bigr) = f(V, V) - f(V, V) = 0.$$
$s$ ve $t$ dışındaki köşelerin terimleri 0'dır, bu yüzden $|f| + f(t, V) - f(V, t) = 0$ olur ve $f(V, t) - f(t, V) = |f|$ bulunur.

@fig:flw-opening içindeki akış $sa$ üzerinden 6, $sb$ üzerinden 7 birim gönderir, yani değeri 13'tür. $a$ köşesinde $sa$ ve $ba$ yayları $6 + 1 = 7$ birim getirir, $ac$ ve $ad$ yayları $4 + 3 = 7$ birim götürür. $d$ köşesinde giren akış $3 + 6 = 9$, çıkan akış $3 + 6 = 9$'dur. Diğer köşeler de aynı biçimde kontrol edilir. $t$'ye giren akış, olması gerektiği gibi, değere eşittir: $7 + 6 = 13$.

## Ağlar nereden çıktı

Problemin ilk incelemesi demiryollarından geldi. 1955'te T. E. Harris ve F. S. Ross, Sovyetler Birliği'nden Doğu Avrupa'ya uzanan demiryolu ağı hakkında ABD Hava Kuvvetleri için bir rapor yazdı [@schrijver2002]. Ağın taşıyabileceği en büyük miktarı ve kaybı trafiği kesecek en ucuz hatlar kümesini bilmek istiyorlardı. Bunlar, @sec:flw-mfmc kısmındaki teoremin iki yüzüdür. A. Schrijver bu teoremin hikâyesini anlatır.

## Go'da ağlar

Go paketi ağı, Bölüm 6'daki gibi bir yay listesi olarak tutar, yalnızca tek bir fark vardır. Ağın her yayı, kapasitesi 0 olan bir ters yayla birlikte gelir ve ikisi yan yana saklanır. Ters yay üzerindeki akış her zaman yay üzerindeki akışın eksilisidir. Ters yayların neden işe yaradığını @sec:flw-residual açıklar.

```go file=examples/D12/flow/network.go region=network
// Arc is an arc of the residual network, with its capacity and its flow.
type Arc struct {
    From, To  int
    Cap, Flow int
}

// Network is a flow network on the vertices 0, ..., n-1. The arcs come in pairs: arc 2k
// is an arc of the network, and arc 2k+1 is its reverse, with capacity 0. A push of d
// along one arc of a pair adds -d to the flow of the other, so the flow of arc 2k+1 is
// always minus the flow of arc 2k. The residual capacity of arc i is Cap - Flow.
type Network struct {
    Arcs []Arc
    Out  [][]int // the indices of the arcs that leave each vertex, reverse arcs included
}
```

`AddArc(u, v, c)` yöntemi yayı $2k$ numarasıyla, ters yayı $2k + 1$ numarasıyla ekler. Böylece $i$ numaralı yayın eşi, son biti tersine çevrilmiş indis olan $i \oplus 1$'dir. `push(i, d)` yöntemi $i$ numaralı yayın akışına $d$ ekler ve eşinin akışından $d$ çıkarır. `Value(s)` yöntemi, $s$'den çıkan ve $s$'ye giren yaylardan $|f|$ değerini döndürür.

::: check chk:flw-networks
1. @fig:flw-opening içinde $c$, $e$ ve $f$ köşelerinde korunumu kontrol edin.
2. $sa$ üzerindeki akışı 5 yapın, gerisini bırakın. @def:flw-flow içindeki hangi koşul, nerede bozulur?
3. Bir ağın $n$ köşesi var ve birbirinden farklı iki köşenin her sıralı ikilisi için bir yay var. $m$ kaçtır?
:::
