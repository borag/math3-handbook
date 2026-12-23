---
title: Yönlü çizgelerde derinlik öncelikli arama
source: content/D12-algorithms/06-graph-algorithms/02-gra-dfs.md
source_hash: "122a795c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Derinlik öncelikli arama (@alg:dfs) kullanılmamış yayları gidebildiği kadar izler ve yalnızca tıkandığında geri döner. Yönlü bir çizgede $s$'den başlayan tek bir arama yalnızca $s$'nin ulaştığı köşeleri bulur. Bu yüzden tam arama, daha önceki hiçbir aramanın bulmadığı her köşede yeniden başlar ve her köşede iki zaman kaydeder.

## Keşif ve bitiş zamanları

::: algorithm alg:gra-dfs-times (Zamanlı derinlik öncelikli arama)
Girdi: çıkış komşu listeleri olan yönlü bir çizge.

1. her köşeyi beyaza boyayın ve $t = 0$ yapın
2. $0, 1, \dots, n - 1$ sırasıyla her $u$ köşesi için: $u$ beyazsa $\mathrm{parent}(u) = \mathrm{none}$ yapın ve $\mathrm{visit}(u)$ çağrısını yapın
3. burada $\mathrm{visit}(u)$ şunu yapar:
4. $\quad$ $t = t + 1$ ve $d(u) = t$ yapın, $u$'yu griye boyayın
5. $\quad$ $u$'nun her $v$ çıkış komşusu için: $v$ beyazsa $\mathrm{parent}(v) = u$ yapın ve $\mathrm{visit}(v)$ çağrısını yapın
6. $\quad$ $t = t + 1$ ve $f(u) = t$ yapın, $u$'yu siyaha boyayın
:::

::: definition def:gra-dfs-times (Keşif ve bitiş zamanları) {lean="none: this library has no depth-first search yet"}
@alg:gra-dfs-times algoritmasının bir çalışmasında keşif zamanı $d(u)$ ve bitiş zamanı $f(u)$, satır 4 ve 6'da atanan değerlerdir. $u$'nun aralığı $[d(u), f(u)]$ aralığıdır. Ebeveyn bağlantıları arama ormanını oluşturur ve bu ormanın kökleri satır 2'deki köşelerdir. $v$'den ebeveyn bağlantılarıyla giden yol $u$'dan geçiyorsa $v$ köşesi $u$'nun torunudur ve bu durumda $u$, $v$'nin atasıdır. Her köşe kendisinin de torunudur.
:::

$u$ köşesi $d(u)$'dan önce beyaz, $d(u)$ ile $f(u)$ arasında gri, $f(u)$'dan sonra siyahtır. Herhangi bir anda gri olan köşeler, visit çağrıları başlamış ama bitmemiş köşelerdir. Bunlar, ormanda bir kökten o anki köşeye giden yolu oluşturur. Her köşe bir kez ziyaret edilir ve $\mathrm{visit}(u)$ çağrısı listesini bir kez okur, bu yüzden arama $O(n + m)$ adım sürer. $2n$ zaman, her biri bir kez kullanılan $1, \dots, 2n$ sayılarıdır.

```go file=examples/D12/graphs/dfs.go region=dfs-times
func (g *Digraph) DFS() Search {
    n := g.N()
    s := Search{D: make([]int, n), F: make([]int, n), Parent: make([]int, n)}
    time := 0
    var visit func(u int)
    visit = func(u int) {
        time++
        s.D[u] = time // u turns grey
        for _, a := range g.Out[u] {
            if s.D[a.To] == 0 { // a.To is white
                s.Parent[a.To] = u
                visit(a.To)
            }
        }
        time++
        s.F[u] = time // u turns black
        s.Order = append(s.Order, u)
    }
    for u := range n {
        if s.D[u] == 0 {
            s.Parent[u] = -1
            visit(u)
        }
    }
    slices.Reverse(s.Order)
    return s
}
```

`Order` listesi köşeleri bittikleri sırayla toplar ve sonunda ters çevrilir, böylece köşeleri $f$ değerinin azalan sırasıyla tutar. @sec:gra-topological ve @sec:gra-strong bu sırayı kullanır.

Bu kısmın ve @sec:gra-strong kısmının süregelen örneğinde köşeler $a, \dots, h$ ve yaylar
$$
ab, \; ac, \; bc, \; bd, \; ca, \; de, \; ef, \; fd, \; gh, \; hg, \; he,
$$
şeklindedir. Burada $ab$, $(a, b)$ yayıdır. Listeler alfabetik sıradadır ve arama $a$'da başlar. Arama $a, b, c$ köşelerini ziyaret eder ve gri $a$ köşesine giden $ca$ yayını bulur. Sonra $c$ biter, $b$ ise $d, e, f$ köşelerine devam eder ve böyle sürer. @fig:gra-dfs-intervals zamanları gösteriyor. $a$ köşesinin aralığı $[1, 12]$'dir ve bu aralık $b, c, d, e, f$ köşelerinin aralıklarını içerir. Yeni bir ağaç $g$'de $[13, 16]$ ile başlar.

::: figure fig:gra-dfs-intervals {fig=d12-gra-dfs-intervals width=0.9}
Süregelen örneğin derinlik öncelikli aramasındaki $[d(v), f(v)]$ aralıkları, 1'den 16'ya bir zaman ekseninde. Her köşenin aralığı ebeveyninin aralığının içinde kalır ve iki aralık ya iç içedir ya da kesişmez. Arama ormanının iki ağacının kökleri $a$ ve $g$'dir.
:::

::: lemma lem:gra-parenthesis (Parantez lemması) {lean="none: the statement uses the discovery and finish times of a depth-first search, which this library has not stated yet"}
Bir derinlik öncelikli aramada herhangi iki $[d(u), f(u)]$ ve $[d(v), f(v)]$ aralığı ya kesişmez ya da biri öbürünü içerir. $v$'nin aralığı ancak ve ancak $v$, $u$'nun torunu ise $u$'nun aralığının içinde kalır.
:::

::: proof
$d(u) < d(v)$ olsun. $d(v) < f(u)$ ise $v$, $u$ griyken, yani $\mathrm{visit}(u)$ çağrısı sürerken keşfedilmiştir. Bu yüzden $\mathrm{visit}(v)$ çağrısı onun içinde yapılmıştır ve $v$, $u$'nun torunudur. Bu iç çağrı önce biter, dolayısıyla $f(v) < f(u)$ olur ve $v$'nin aralığı $u$'nun aralığının içinde kalır. $d(v) > f(u)$ ise iki aralık kesişmez. Tersine, $u$'nun bir torunu $v$, $\mathrm{visit}(u)$ çağrısının içinde keşfedilir, bu yüzden aralığı $u$'nun aralığının içinde kalır.
:::

Ad, $d(u)$ anında “$(u$”, $f(u)$ anında “$u)$” yazmaktan gelir: sonuçta düzgün biçimli bir parantez ifadesi çıkar. Sonraki teorem, $d(u)$ anındaki renklere bakarak hangi köşelerin $u$'nun altında kalacağını söyler.

::: theorem thm:gra-white-path (Beyaz yol teoremi) {lean="none: the statement uses the discovery and finish times of a depth-first search, which this library has not stated yet"}
Yönlü bir çizgenin derinlik öncelikli aramasını düşünün. $v$ köşesi ancak ve ancak $d(u)$ anında $u$'dan $v$'ye giden ve $u$ dışındaki bütün köşeleri beyaz olan bir yol varsa $u$'nun torunudur.
:::

::: proof
$v$, $u$'nun torunu olsun. Ormanda $u$'dan $v$'ye giden yoldaki her $w$ köşesi $u$'nun torunudur. Bu yüzden @lem:gra-parenthesis gereğince $w \ne u$ için $d(u) < d(w)$ olur ve $w$, $d(u)$ anında beyazdır.

Tersine, $u = w_0, w_1, \dots, w_k = v$, $w_1, \dots, w_k$ köşeleri $d(u)$ anında beyaz olan bir yol olsun. Bir $w_i$ köşesinin $u$'nun torunu olmadığını varsayın ve böyle en küçük $i$'yi alın. O zaman $i \ge 1$'dir ve $w_{i-1}$, $u$'nun torunudur, dolayısıyla $f(w_{i-1}) \le f(u)$ olur. $\mathrm{visit}(w_{i-1})$ çağrısı bitmeden önce $(w_{i-1}, w_i)$ yayını okur. O anda $w_i$ ya önceden keşfedilmiştir ya da şimdi keşfedilir, bu yüzden $d(w_i) < f(w_{i-1}) \le f(u)$ olur. Ayrıca $w_i$, $d(u)$ anında beyaz olduğundan $d(u) < d(w_i)$ olur. Böylece $w_i$'nin aralığı $u$'nun aralığıyla kesişir ve daha sonra başlar. @lem:gra-parenthesis gereğince içinde kalır ve $w_i$, $u$'nun torunu olur. Bu bir çelişkidir.
:::

## Dört tür yay

Bir derinlik öncelikli arama, çizgenin her yayını dört sınıftan birine koyar. Sonraki kısımların ana aracı olan bu ayrıma **yayların sınıflandırması** (classification of arcs) denir. $(u, v)$ bir yay olsun.

- $v$ bu yay boyunca keşfedildiyse, yani $\mathrm{parent}(v) = u$ ise, yay bir [ağaç yayı]{.idx}dır.
- $v$, $u$'nun atasıysa, yay bir [geri yay]{.idx}dır.
- $v$, $u$'nun torunuysa ve yay bir ağaç yayı değilse, yay bir [ileri yay]{.idx}dır.
- $u$ ve $v$'den hiçbiri öbürünün torunu değilse, yay bir [çapraz yay]{.idx}dır.

$\mathrm{visit}(u)$ yayı okuduğu anda $v$'nin rengi sınıfı söyler. $v$ beyazsa yay bir ağaç yayıdır. $v$ griyse, $v$ bir kökten $u$'ya giden gri köşeler yolu üzerindedir, yani $u$'nun atasıdır ve yay bir geri yaydır. $v$ siyahsa, $v$ bu andan önce bitmiştir, dolayısıyla $f(v) < f(u)$ olur. $d(u) < d(v)$ iken $v$'nin aralığı $u$'nun aralığının içinde kalır ve yay bir ileri yaydır. $d(v) < d(u)$ iken iki aralık kesişmez, yani $f(v) < d(u)$ olur ve yay bir çapraz yaydır. Çapraz yaylar her zaman daha önce bitmiş bir köşeye gider.

Süregelen örnekte ağaç yayları $ab, bc, bd, de, ef, gh$, geri yaylar $ca, fd, hg$'dir. $ac$ yayı bir ileri yay, $he$ ise bir çapraz yaydır. @fig:gra-arc-classes bunları çiziyor. Go paketindeki `Class` yöntemi, bir yayın sınıfını $d(u), f(u), d(v), f(v)$ dört zamanından ve $v$'nin ebeveyninden verir.

::: figure fig:gra-arc-classes {fig=d12-gra-arc-classes width=0.85}
Süregelen örneğin iki ağaçlı arama ormanı. Ağaç yayları düz ve siyahtır. $ca$, $fd$ ve $hg$ geri yayları kesikli ve vurgu renklidir, $ac$ ileri yayı noktalıdır, $he$ çapraz yayı gridir. Her köşe $d/f$ aralığını taşır.
:::

::: proposition prop:gra-back-arc (Döngüler ve geri yaylar) {lean="none: the statement uses the back arcs of a depth-first search, which this library has not stated yet"}
Yönlü bir çizgede ancak ve ancak çizgenin bir derinlik öncelikli araması bir geri yay bulursa bir döngü vardır. Bu, köşelerin ve listelerin her sırası için geçerlidir.
:::

::: proof
Bir $(u, v)$ geri yayı $u$'dan atası $v$'ye gider ve ilmek olmadığı için $v \ne u$ olur. Ormanda $v$'den $u$'ya giden yol ile $(u, v)$ yayı bir döngü oluşturur.

Tersine, $C$ bir döngü, $v$ aramanın $C$ üzerinde ilk keşfettiği köşe, $u$ da $C$ üzerinde $v$'den önceki köşe olsun. $d(v)$ anında $C$ boyunca $v$'den $u$'ya giden yolun $v$ dışındaki bütün köşeleri beyazdır. @thm:gra-white-path gereğince $u$, $v$'nin torunudur. Böylece $(u, v)$ yayı $u$'nun bir atasına gider ve bir geri yaydır.
:::

`HasCycle` yöntemi tek bir arama yapar ve $O(n + m)$ adımda bir geri yay arar. Yönsüz bir çizgede derinlik öncelikli aramanın her ayrıtı bir atayı ve bir torunu birleştirir (@prop:conn-dfs-ancestor). Yönler olunca çapraz yaylar ortaya çıkar. Bunlar yalnızca daha sonraki bir ağaçtan ya da daldan daha önceki birine gider, hiçbir zaman tersine gitmez.

::: pitfall pit:gra-grey-black (Görülmüş olması yetmez)
D1'in araması bir köşeyi yalnızca görülmüş ya da görülmemiş diye işaretler. Döngü bulmak için bir arama, gri köşeleri siyah köşelerden ayırabilmelidir. Siyah bir köşeye giden yay hiçbir döngü kapatmaz. $ab$, $ac$ ve $cb$ yaylarının olduğu çizgede $a$'dan başlayan arama $b$'yi bitirir ve sonra siyah $b$ köşesine giden $cb$ yayını bulur. Ama çizgede döngü yoktur. “Yay görülmüş bir köşeye gidiyor” testi burada bir döngü bildirirdi.
:::

::: check chk:gra-dfs
1. @alg:gra-dfs-times algoritmasını $(1, 2), (1, 3), (2, 4), (3, 4), (4, 1)$ yaylı çizgede, listeler artan sırada olacak biçimde çalıştırın. Her köşenin zamanlarını verin.
2. Bu aramanın beş yayını sınıflandırın.
3. $d(u) < d(v)$ iken $u$'dan $v$'ye giden bir çapraz yay olabilir mi?
:::
