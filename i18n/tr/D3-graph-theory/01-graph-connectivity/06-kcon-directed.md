---
title: Yönlü çizgeler ve artırıcı yollar
source: content/D3-graph-theory/01-graph-connectivity/06-kcon-directed.md
source_hash: "7e3ea67f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Göring'in Menger teoreminin ispatı kısadır ama yolların nasıl bulunacağını söylemez. D1, iki parçalı bir çizgenin en büyük eşlemesini [[augmenting-path|artırıcı yollarla]] buldu (@alg:bipartite-matching). Aynı fikir ayrık yolları da bulur ve en iyi biçimde yönlü çizgelerde çalışır.

## Yönlü çizgeler

::: definition def:kcon-directed-graph (Yönlü çizge)
Köşelerden oluşan sonlu bir $V(D)$ kümesi ile, her biri farklı iki köşenin $uv$ diye yazılan sıralı bir $(u, v)$ ikilisi olan [yay]{.idx}ların bir $A(D)$ kümesinden oluşan $D$ yapısına **yönlü çizge** (directed graph) denir. $uv$ yayı, [kuyruk]{.idx} denen $u$ köşesinden [baş]{.idx} denen $v$ köşesine gider. Bir $v$ köşesinin **çıkış derecesi** (out-degree) $\deg^{+}(v)$, kuyruğu $v$ olan yayların sayısıdır; başı $v$ olan yayların sayısına da $v$'nin **giriş derecesi** (in-degree) denir ve $\deg^{-}(v)$ ile gösterilir.
:::

::: lean def:kcon-directed-graph
:::

Her yayın bir kuyruğu ve bir başı vardır, bu yüzden şu eşitlik geçerlidir:
$$ \sum_{v} \deg^{+}(v) = \sum_{v} \deg^{-}(v) = \lvert A(D) \rvert , $$ {#eq:kcon-directed-handshake}
Bu, el sıkışma lemmasının (@thm:handshake) yönlü biçimidir. $s$'den $t$'ye bir [yönlü yol]{.idx}, her $v_{i-1}v_i$'nin bir yay olduğu, farklı köşelerden oluşan $s = v_0, v_1, \dots, v_k = t$ dizisidir. Hiçbir yay iki yolun üzerinde birden bulunmuyorsa bu yönlü yollara [yay ayrık]{.idx} denir.

::: theorem thm:kcon-menger-directed (Yönlü çizgeler için Menger teoremi) {lean="none: needs directed paths and flows, and the Digraph library of Mathlib has no walks"}
$s \ne t$, $D$ yönlü çizgesinin köşeleri olsun. $s$'den $t$'ye yay ayrık yönlü yolların en büyük sayısı, çıkarılınca $s$'den $t$'ye hiçbir yönlü yol bırakmayan yayların en küçük sayısına eşittir. Ayrıca bu en küçük sayıya, $s$'yi içeren ve $t$'yi içermeyen bir $X$ kümesi için, $X$'ten $V(D) \setminus X$'e giden bütün yayların kümesiyle ulaşılır.
:::

Bir eşitsizlik Kısım 5'teki gibidir, öbürü bir algoritmadan gelir.

## Birim akışlar ve artık çizge

Algoritma çalışırken bir yol bir yayını başka bir yola bırakabilir, bu yüzden algoritma yalnızca kullanılan yayların kümesini tutar. $s$'den $t$'ye bir [birim akış]{.idx}, $s$ ve $t$ dışındaki her köşede köşeye giren $F$ yaylarının sayısı ile köşeden çıkan $F$ yaylarının sayısı eşit olacak biçimde seçilmiş bir $F$ yay kümesidir. Akışın [değer]{.idx}i, $s$'den çıkan $F$ yaylarının sayısından $s$'ye giren $F$ yaylarının sayısının çıkarılmasıyla bulunur. $s$'den $t$'ye $k$ tane yay ayrık yolun birleşimi, değeri $k$ olan bir birim akıştır ve bunun karşıtı da doğrudur.

::: lemma lem:kcon-flow-paths (Birim akış kendi yollarını içerir) {lean="none: needs network flows and their split into directed paths, which Mathlib does not have"}
Değeri $k$ olan bir birim akış, $s$'den $t$'ye yay ayrık $k$ yönlü yol içerir.
:::

::: proof
$k$ üzerinden tümevarım kullanın. $k \ge 1$ olsun ve $s$'den başlayıp $F$'nin yaylarından yürüyün, hiçbir yayı iki kez kullanmayın. Bir $v \notin \{s, t\}$ köşesinde yürüyüşün $v$'ye girerken kullandığı yay sayısı, $v$'den çıkarken kullandığı yay sayısından bir fazladır, bu yüzden $F$'nin kullanılmamış bir yayı $v$'den çıkar. $s$'de de kullanılmamış bir yay çıkar, çünkü $s$'den çıkan $F$ yayları girenlerden fazladır. Böylece yürüyüş $t$'de durur ve $s$'den $t$'ye bir $P$ yönlü yolu içerir. $P$ üzerinde olmayan $F$ yayları, değeri $k - 1$ olan bir birim akış oluşturur.
:::

::: definition def:kcon-residual-graph (Artık çizge)
$F$, $D$'de bir birim akış olsun. $D_F$ **artık çizge**sinin (residual graph) köşeleri $D$'nin köşeleridir ve $D$'nin her $uv$ yayı için bir yayı vardır: $uv \notin F$ ise $uv$ yayı, $uv \in F$ ise ters çevrilmiş $vu$ yayı. $F$ için bir [artırıcı yol]{.idx}, $D_F$'de $s$'den $t$'ye bir yönlü yoldur.
:::

::: lean def:kcon-residual-graph
:::

$D_F$'nin her yayı, geldiği $D$ yayını saklar. Bir artırıcı yoldaki ters çevrilmiş yay, $F$'nin bir yolunun $uv$ yayını bıraktığı ve başka bir güzergâha geçtiği anlamına gelir.

::: algorithm alg:kcon-augment (Artırıcı yollarla ayrık yollar)
1. $F = \varnothing$ olsun
2. şunu tekrarlayın:
3. $\quad$ $D_F$'de $s$'den genişlik öncelikli arama yapın
4. $\quad$ arama $t$'ye ulaşmazsa: durun, $F$'yi ve ulaşılan köşelerin $X$ kümesini döndürün
5. $\quad$ $t$'ye bulunan yolun her yayı için: bir $a \notin F$ yayından geliyorsa $a$'yı $F$'ye ekleyin; değilse $a$'yı $F$'den çıkarın
:::

Sonraki ispat algoritmanın doğru olduğunu gösterir, dolayısıyla @thm:kcon-menger-directed teoremini de ispatlar.

::: proof
Her adımdan sonra $F$ bir birim akıştır ve değeri bir artar. Gerçekten de yolun bir $uv$ yayını alın. $uv$'yi $F$'ye eklemek ya da $vu$'yu $F$'den çıkarmak, $u$'daki çıkan yay eksi giren yay dengesine bir ekler, $v$'deki dengeden bir alır. Yani denge yalnızca $s$ ve $t$'de değişir.

Şimdi arama $X$ kümesiyle durmuş olsun, yani $s \in X$ ve $t \notin X$. $u \in X$ ve $v \notin X$ olan bir $uv$ yayı $F$'dedir, çünkü aksi hâlde $D_F$'de $uv$ yayı vardır ve arama $v$'ye ulaşır. $v \notin X$ ve $u \in X$ olan bir $vu$ yayı aynı nedenle $F$'de değildir; bu kez $D_F$'de $uv$ yayı bulunurdu. Dengeyi $X$ üzerinde toplayın: yalnızca $s$ sayılır ve $X$'in içindeki yaylar birbirini götürür. Yani $F$'nin değeri olan $k$, $D$'nin $X$'ten dışarıya giden yaylarının sayısıdır. Bu yaylar $s$'den $t$'ye giden her yönlü yolla kesişir ve @lem:kcon-flow-paths gereğince $F$, yay ayrık $k$ yol içerir.
:::

Her adım bir yolu $n + m$ ile orantılı sürede bulur ve en çok $\deg^{+}(s)$ adım vardır, çünkü her yol $s$'den kendi yayıyla çıkar. Yani algoritma $\deg^{+}(s)(n + m)$ ile orantılı sürede çalışır. @fig:kcon-augment iki adımlı bir çalışmayı gösteriyor.

::: figure fig:kcon-augment {fig=d3-kcon-augment width=1.0}
Solda: ilk artırıcı yol $s\,a\,b\,t$. Ortada: yolun yaylarının ters çevrildiği artık çizge. İkinci artırıcı yol $s\,c\,b\,a\,d\,t$, $b$'den $a$'ya giden ters çevrilmiş yayı kullanır. Sağda: sonuç, yay ayrık iki yol $s\,a\,d\,t$ ve $s\,c\,b\,t$.
:::

::: example
@fig:kcon-augment içinde yaylar $sa$, $sc$, $ab$, $ad$, $cb$, $bt$ ve $dt$'dir. Arama önce $s\,a\,b\,t$ yolunu bulur ve $D$'de bu yolun yaylarından kaçınan hiçbir yol yoktur, bu yüzden açgözlü bir yöntem tek yolla durur. İkinci adım $D_F$'nin $ba$ yayını kullanır, böylece $ab$ yayı $F$'den çıkar ve $F$ sağ paneldeki iki yolu tutar. Üçüncü arama yalnızca $s$'ye ulaşır, yani $X = \{s\}$ olur ve ondan $sa$ ve $sc$ yayları çıkar.
:::

`examples/D3/flow` içindeki `MaxPaths` fonksiyonu @alg:kcon-augment algoritmasını uygular. $D$'nin her $a$ yayını, tersi olan $a \oplus 1$ yayıyla yan yana saklar. Her birinin kalan bir kapasitesi vardır: kullanılmamış bir yay için 1 ve 0, kullanılmış bir yay için 0 ve 1. $D_F$'nin yayları, kapasitesi 1 olanlardır.

```go file=examples/D3/flow/flow.go region=augment
for flow < limit {
    via := make([]int, n) // via[v] is the arc along which the search reached v
    for v := range via {
        via[v] = -1
    }
    seen := make([]bool, n)
    seen[s] = true
    queue := []int{s}
    for len(queue) > 0 && !seen[t] { // breadth-first search in the residual graph
        u := queue[0]
        queue = queue[1:]
        for _, a := range d.out[u] {
            if v := d.head[a]; d.cap[a] > 0 && !seen[v] {
                seen[v], via[v] = true, a
                queue = append(queue, v)
            }
        }
    }
    if !seen[t] {
        break // no augmenting path: the vertices in seen give a cut of size flow
    }
    for v := t; v != s; v = d.head[via[v]^1] { // go back from t along the path
        d.cap[via[v]]--   // use the arc
        d.cap[via[v]^1]++ // and let a later path send the unit back
    }
    flow++
}
```

## Bağlantılılığı hesaplamak

Yönlü teorem, yönsüz biçimlerin ikisini de verir. @thm:kcon-menger-edge için $G$'nin her $uv$ ayrıtını $uv$ ve $vu$ yaylarıyla değiştirin. $G$'de ayrıt ayrık yollar, yay ayrık yönlü yollar verir. Tersine, algoritmanın $F$ birim akışını alın. $F$ hem $uv$'yi hem $vu$'yu kullanıyorsa ikisini de çıkarın. Bu, aynı değerde bir birim akışı korur. O zaman @lem:kcon-flow-paths yolları $G$'nin her ayrıtını en çok bir kez kullanır. $X$'ten dışarıya giden yaylar, $G$'nin $x$'i $y$'den ayıran ve $k$ ayrıtlı $[X, \overline{X}]$ ayrıt kesiminin ayrıtlarına karşılık gelir. Bu, @thm:kcon-menger-edge teoremini ispatlar.

İç ayrık yollar için $G$'nin her $v$ köşesini bir $v^{-}$ girişine ve bir $v^{+}$ çıkışına bölün, ikisini $v^{-}v^{+}$ yayıyla bağlayın ve her $uv$ ayrıtını $u^{+}v^{-}$ ve $v^{+}u^{-}$ yaylarıyla değiştirin. $x^{+}$'dan $y^{-}$'ye giden bir yönlü yol, öteki her $v$ köşesinden $v^{-}v^{+}$ yayıyla geçer, bu yüzden bu çizgenin yay ayrık yolları, $G$'nin iç ayrık yollarıdır. `Local` fonksiyonu, $v^{-} = 2v$ ve $v^{+} = 2v + 1$ alarak bu çizgeyi kurar ve `MaxPaths`'i çalıştırır.

- $G$ tam ise $\kappa(G) = n - 1$ olur. Değilse en küçük ayırıcı küme, komşu olmayan iki $x$ ve $y$ köşesini ayırır, bu yüzden $\kappa(G)$, böyle bütün çiftler üzerinde yerel sayıların en küçüğüdür. `Kappa` fonksiyonu bu en küçük sayıyı en çok $n^2/2$ `Local` çalıştırmasıyla alır.
- En küçük ayrıt kesimi $[X, \overline{X}]$'nin bir tarafında $0$ köşesi, öbür tarafında bir $t$ köşesi vardır. Yani $\kappa'(G)$, $t$'nin $n - 1$ seçeneği üzerinde $0$'dan $t$'ye ayrıt ayrık yolların en küçük sayısıdır ve `EdgeKappa` bunu hesaplar.

`Kappa`, $n^3(n + m)$ ile orantılı sürede, `EdgeKappa` ise $n\,m(n + m)$ ile orantılı sürede çalışır. Testler bunları 600 rastgele çizge üzerinde bütün kümeler üzerinden yapılan bir aramayla karşılaştırır.

Her $a$ yayı en çok $c(a)$ birim taşıyabiliyorsa aynı artırıcı yollar en büyük akışı bulur ve $X$'ten çıkan yaylar aynı kapasitede bir kesim verir. Bu, Ford ve Fulkerson'ın en büyük akış en küçük kesim teoremidir ve D12 Algoritmalar cildinde ispatlanır (@thm:flw-max-flow-min-cut).

::: check chk:kcon-directed
1. $C_4$'ün ayrıtlarını, her köşede $\deg^{+}(v) = \deg^{-}(v) = 1$ olacak biçimde yönlendirin ve @eq:kcon-directed-handshake eşitliğini kontrol edin.
2. @fig:kcon-augment içindeki çizgeden $dt$ yayını çıkarın. @alg:kcon-augment algoritmasını çalıştırın ve döndürdüğü $X$ kümesini verin.
3. `EdgeKappa` neden yalnızca $(0, t)$ çiftlerine ihtiyaç duyar da `Kappa` komşu olmayan bütün çiftlere ihtiyaç duyar?
:::
