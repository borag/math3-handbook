---
title: Yönlü çizgeler ve saklanmaları
source: content/D12-algorithms/06-graph-algorithms/01-gra-digraphs.md
source_hash: "65c0dc81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tek yönlü bir sokağın, bir web sayfasından ötekine giden bir bağlantının ve bir işin başka bir işi beklemesi gerektiği kuralının, hepsinin bir yönü vardır. Ayrıtlarının yönü olan çizgeye yönlü çizge denir. D3, yönlü çizgeleri derinlemesine ele alır. Bu bölüme yalnızca sonraki tanımın kelimeleri gerekir.

::: definition def:gra-digraph (Yönlü çizge)
Bir $G = (V, E)$ yönlü çizgesi, köşelerin sonlu bir $V$ kümesi ile farklı köşelerin sıralı $(u, v)$ ikililerinden, yani yaylardan oluşan bir $E$ kümesidir. $(u, v)$ yayı kuyruğu olan $u$'dan çıkar ve başı olan $v$'ye girer. O zaman $v$, $u$'nun bir çıkış komşusudur ve $u$, $v$'nin bir giriş komşusudur. Çıkış derecesi $d^+(u)$, $u$'dan çıkan yayların sayısıdır. Giriş derecesi $d^-(v)$ ise $v$'ye giren yayların sayısıdır.

$u$'dan $v$'ye bir yönlü yürüyüş, her $(v_{i-1}, v_i)$ ikilisinin bir yay olduğu bir $u = v_0, v_1, \dots, v_k = v$ köşe dizisidir. Uzunluğu $k$'dır ve $k = 0$ olabilir. Köşeleri farklıysa bir yönlü yoldur. $k \ge 2$, $v_k = v_0$ ise ve $v_0, \dots, v_{k-1}$ köşeleri farklıysa bir yönlü döngüdür. $u$'dan $v$'ye bir yönlü yürüyüş varsa $v$ köşesine $u$'dan ulaşılabilir denir.
:::

::: lean def:gra-digraph
:::

$n = |V|$ ve $m = |E|$ yazarız ve bu bölümde “yol” ve “döngü” her zaman yönlü olanları anlatır. Her yay bir köşeden çıkar ve bir köşeye girer, bu yüzden $\sum_u d^+(u) = \sum_v d^-(v) = m$ olur. $(u, v)$ ve $(v, u)$ yayları farklıdır ve ikisi birden bulunabilir, bu yüzden $m \le n(n - 1)$ olur. $u$'dan $v$'ye bir yürüyüş, $u$'dan $v$'ye bir yol içerir: @prop:walk-contains-path içindeki gibi, hiçbir köşe tekrar etmeyene kadar aynı köşenin iki ziyareti arasındaki parçayı kesip çıkarın.

## Yay listeleri ve tablo

Bir program yönlü bir çizgeyi iki yoldan biriyle saklar. Köşeler $0, \dots, n - 1$'dir. [[adjacency-list|Komşuluk listeleri]], her $u$ köşesi için $u$'dan çıkan yayların $\mathrm{Out}(u)$ listesini tutar. Bunlar $O(n + m)$ kelime yer kaplar ve program $u$'nun çıkış komşularını $O(1 + d^+(u))$ adımda dolaşır. $n \times n$ tabloda, $(u, v)$ bir yay olduğunda $u$ satırı ile $v$ sütunundaki eleman 1'dir, aksi hâlde 0'dır. Tablo $n^2$ eleman tutar ve “$(u, v)$ bir yay mı?” sorusunu $O(1)$ adımda yanıtlar. $u$'nun çıkış komşularını taramak ise bütün satırı $n$ adımda okur.

Uygulamadaki çizgelerin çoğunda yay sayısı $n^2$'den çok daha azdır, bu yüzden bu bölümün algoritmaları listeleri kullanır. Her listeyi bir kez dolaşırlar ve çalışma sürelerinde $n + m$ terimi bulunur. Tablo, @sec:gra-all-pairs kısmındaki bütün çiftler yöntemleri için doğal biçimdir, çünkü bu yöntemler zaten $n^2$ elemanlı bir tablo doldurur.

Ters çizge $G^R$'nin köşeleri $G$'ninkilerle aynıdır ve $G$'nin her $(u, v)$ yayı için bir $(v, u)$ yayı vardır. $G$'nin listeleri üzerinden tek bir geçiş, $G^R$'nin listelerini $O(n + m)$ adımda kurar. $G^R$'de $v$ köşesi $u$'ya ancak ve ancak $G$'de $u$ köşesi $v$'ye ulaşıyorsa ulaşır, çünkü tersine çevrilmiş bir yürüyüş ters çizgenin bir yürüyüşüdür.

Bu bölümün Go tipi ağırlıklı yayların listelerini tutar. Ağırlıklar @sec:gra-bellman-ford kısmından itibaren kullanılır ve aramalar onları yok sayar.

```go file=examples/D12/graphs/digraph.go region=digraph-type
// Arc is an arc to the vertex To with the weight W.
type Arc struct {
    To int
    W  int
}

// Digraph is a directed graph on the vertices 0, ..., n-1. Out[u] lists the arcs
// that leave u, in the order in which they were added. The algorithms of the
// package do not need loops or parallel arcs, but the type allows them.
type Digraph struct {
    Out [][]Arc
}
```

`N`, `M`, `Reverse` ve `InDegrees` yöntemleri sırasıyla $n$'yi, $m$'yi, ters çizgeyi ve giriş derecelerinin listesini verir ve her biri $O(n + m)$ adım sürer.

## Genişlik öncelikli arama ve ulaşılabilirlik

Genişlik öncelikli arama (@alg:bfs) yönlü bir çizge için değişiklik gerektirmez. Satır 4, “her komşu” yerine “$u$'nun her $v$ çıkış komşusu” olur. @thm:bfs-distance ispatı yalnızca aramanın ayrıtlar boyunca $u$'dan $v$'ye ilerlediğini kullanır, bu yüzden yaylarla kelimesi kelimesine geçerlidir. $s$'den başlayan arama durduğunda, tam olarak $s$'nin ulaştığı köşeleri bulmuştur ve $\mathrm{dist}(v)$, $s$'den $v$'ye giden bir yolun en küçük uzunluğudur. Her köşe kuyruğa en çok bir kez girer ve her liste en çok bir kez okunur, bu yüzden arama $O(n + m)$ adım sürer.

Böylece tek bir arama, “$s$ hangi köşelere ulaşır?” sorusunu doğrusal sürede yanıtlar. “Hangi köşeler $t$'ye ulaşır?” sorusu ise ters çizgede $t$'den başlayan tek bir aramadır. Bütün çiftlerin ulaşılabilirliğini bilmek için $n$ arama $O(n(n + m))$ adım sürer. @sec:gra-all-pairs, yazması kısa olan ve $O(n^3)$ adım süren bir yöntem verir.

Yönlü bir çizgede ulaşılabilirlik simetrik değildir. Tek yayı $(u, v)$ olan çizgede $u$, $v$'ye ulaşır ama $v$, $u$'ya ulaşmaz. Bu yüzden ulaşılabilirlik, köşeleri D1'deki bağlantılı bileşenlerin yaptığı gibi sınıflara ayırmaz (@def:connected-component). @sec:gra-strong, “her biri ötekine ulaşır” simetrik bağıntısının sınıflarını bulur.

::: check chk:gra-digraphs
1. Yönlü bir çizgenin köşeleri $1, 2, 3, 4$ ve yayları $(1, 2), (2, 3), (3, 1), (3, 4)$'tür. Giriş ve çıkış derecelerini ve 4'ün ulaştığı köşeleri verin.
2. Ters çizgenin listelerini yazın.
3. Hangi köşeler 4'e ulaşır? Tek bir arama kullanın.
:::
