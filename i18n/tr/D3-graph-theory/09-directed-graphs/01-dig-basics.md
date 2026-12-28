---
title: Yönlü çizgeler üzerine anımsatma
source: content/D3-graph-theory/09-directed-graphs/01-dig-basics.md
source_hash: "b8e2059d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, bir yönlü çizge $D$'yi köşeleri ve yaylarıyla tanımladı (@def:kcon-directed-graph). Bir $uv$ yayı, kuyruğu olan $u$'dan başı olan $v$'ye gider ve $D$'de hem $uv$ hem de $vu$ yayları bulunabilir. Çıkış derecesi $\deg^{+}(v)$, $v$'den çıkan yayları sayar. Giriş derecesi $\deg^{-}(v)$ ise $v$'ye giren yayları sayar. Bu kısım yürüyüşleri ve döngüleri ekler, sonra yönlü döngüsü olmayan bir yönlü çizgenin köşelerini sıralar.

## Yürüyüşler, yollar ve döngüler

$v_0$'dan $v_k$'ya bir [yönlü yürüyüş]{.idx}, her $v_{i-1}v_i$'nin bir yay olduğu $v_0, v_1, \dots, v_k$ köşe dizisidir. Uzunluğu yay sayısı olan $k$'dır. Köşeleri birbirinden farklıysa bu bir yönlü yoldur. $k \ge 2$, $v_k = v_0$ ise ve $v_0, \dots, v_{k-1}$ köşeleri birbirinden farklıysa bu bir [yönlü döngü]{.idx}dür. Yani $uv$ ve $vu$ yayları, uzunluğu 2 olan bir yönlü döngü oluşturur. $D$'de $u$'dan $v$'ye bir yönlü yol varsa $u$, $v$'ye [ulaşır]{.idx} deriz. Her köşe kendisine ulaşır.

$u$'dan $v$'ye bir yönlü yürüyüş, $u$'dan $v$'ye bir yönlü yol içerir: aynı köşenin iki ziyareti arasındaki parçayı kesip çıkarın ve bunu yineleyin. Aynı biçimde, uzunluğu pozitif olan kapalı bir yönlü yürüyüş bir yönlü döngü içerir.

Bölüm 1'deki el sıkışma lemmasının (@eq:kcon-directed-handshake) yerel bir biçimi vardır. Bir $X$ köşe kümesi için $a^{+}(X)$, kuyruğu $X$'te ve başı $X$'in dışında olan yayların sayısı olsun. $a^{-}(X)$ ise başı $X$'te ve kuyruğu $X$'in dışında olan yayların sayısı olsun.

::: proposition prop:dig-degree-sum (Derece toplamları)
$D$, $m$ yaylı bir yönlü çizge olsun. O zaman $\sum_{v} \deg^{+}(v) = \sum_{v} \deg^{-}(v) = m$ olur. Ayrıca her $X$ köşe kümesi için
$$ \sum_{v \in X} \bigl(\deg^{+}(v) - \deg^{-}(v)\bigr) = a^{+}(X) - a^{-}(X) . $$ {#eq:dig-degree-sum}
:::

::: proof
Her yay, kuyruğunun çıkış derecesine 1, başının giriş derecesine 1 ekler. Bu yüzden iki toplam da $m$'dir. @eq:dig-degree-sum içinde, iki ucu da $X$'te olan bir yay sol tarafa $1 - 1 = 0$ ekler. $X$'ten çıkan bir yay 1 ekler, $X$'e giren bir yay $-1$ ekler ve hiçbir ucu $X$'te olmayan bir yay hiçbir şey eklemez.
:::

::: lean prop:dig-degree-sum
:::

## Yönlü döngüsüz çizgeler

::: definition def:dig-topological-order (Yönlü döngüsüz çizge ve topolojik sıra)
Yönlü döngüsü olmayan bir yönlü çizgeye **yönlü döngüsüz çizge** (directed acyclic graph) denir. Bir $D$ yönlü çizgesinin köşelerinin, her yayın ileri gittiği bir $v_1, v_2, \dots, v_n$ sıralamasına $D$'nin bir **topolojik sıra**sı (topological order) denir: her $v_i v_j$ yayı için $i < j$ olur.
:::

::: lean def:dig-topological-order
:::

Giriş derecesi 0 olan köşeye [kaynak]{.idx}, çıkış derecesi 0 olan köşeye [kuyu]{.idx} denir. Bir topolojik sırada ilk köşe bir kaynak, son köşe bir kuyudur.

::: theorem thm:dig-topological-order (Topolojik sıralar) {lean="none: this library has only that a graph with a topological order is acyclic, not the converse"}
Bir yönlü çizgenin ancak ve ancak döngüsüz ise bir topolojik sırası vardır.
:::

::: proof
$v_1, \dots, v_n$ bir topolojik sıra olsun. Bir yönlü döngü boyunca köşenin indisi her yayda büyür, bu yüzden başlangıcına geri dönemez. Demek ki $D$ döngüsüzdür.

Tersine, $D$ döngüsüz olsun ve $n \ge 1$ köşesi bulunsun. Önce $D$'nin bir kaynağı olduğunu gösterelim. İlk köşesi $u$ olan en uzun bir yönlü $P$ yolunu alın. $w$ köşesi $P$ üzerindeyse bir $wu$ yayı bir yönlü döngü kapatır. $w$ köşesi $P$ üzerinde değilse bir $wu$ yayı daha uzun bir yol verir. Dolayısıyla $u$'ya giren yay yoktur. Şimdi $n$ üzerinden tümevarım kullanın. $u$ kaynağını başa koyun. $D - u$ döngüsüzdür, bu yüzden tümevarımla bir topolojik sırası vardır ve onu $u$'dan sonra koyarız. $u$'daki her yay $u$'dan çıkar, bu yüzden ileri gider.
:::

İspat bir algoritmadır. Tekrar tekrar bir kaynağı çıkarır ve ancak ve ancak çizgenin bir yönlü döngüsü varsa başarısız olur. A. B. Kahn bunu 1962'de büyük projelerin ağları için verdi [@kahn1962].

::: algorithm alg:dig-topological (Kaynaklarla topolojik sıra)
Girdi: bir $D$ yönlü çizgesi.

1. her $v$ köşesi için $\deg^{-}(v)$ değerini hesaplayın ve $R$, kaynakların kümesi olsun
2. $R$ boş olmadığı sürece: $R$'den bir $v$ köşesi alın ve $v$'yi sıradaki yere koyun. Her $vw$ yayı için $\deg^{-}(w)$ değerini 1 azaltın ve $0$ olursa $w$'yi $R$'ye ekleyin
3. sırada $n$ köşenin hepsi varsa sırayı döndürün, yoksa $D$'nin bir yönlü döngüsü vardır
:::

Her yaya bir kez bakılır, bu yüzden algoritma $n + m$ ile orantılı sürede çalışır. `examples/D3/digraph` içinde `Topological` fonksiyonu $R$'yi bir yığın olarak tutar:

```go file=examples/D3/digraph/digraph.go region=topological
indeg := make([]int, n)
for _, heads := range out {
    for _, w := range heads {
        indeg[w]++
    }
}
var ready []int // the vertices that no arc enters from the vertices not yet in the order
for v := range n {
    if indeg[v] == 0 {
        ready = append(ready, v)
    }
}
for len(ready) > 0 {
    v := ready[len(ready)-1]
    ready = ready[:len(ready)-1]
    order = append(order, v)
    for _, w := range out[v] { // remove v and its arcs
        indeg[w]--
        if indeg[w] == 0 {
            ready = append(ready, w)
        }
    }
}
```

Yönlü döngüsüz çizgeler bağımlılıkları anlatır. Bir derste köşeler konulardır ve bir $uv$ yayı, $v$ konusunun $u$ konusunu kullandığını söyler. Topolojik sıra, konuları öğretmek için bir sıradır. F4'teki gibi biçimsel ispatlardan oluşan bir kütüphane de aynı yapıdadır: her lemma onu kullanan sonuçlara işaret eder ve bir ispat denetleyicisi lemmaları topolojik sırayla okur. @fig:dig-topological bir yönlü döngüsüz çizgeyi katmanlar hâlinde çizer. Bir köşenin katmanı, o köşede biten en uzun yönlü yolun köşe sayısıdır, bu yüzden her yay daha yüksek bir katmana gider.

::: figure fig:dig-topological {fig=d3-dig-topological width=0.75}
Sekiz köşeli bir yönlü döngüsüz çizge, soldan sağa dört katmanda çizilmiştir. Her yay sonraki bir katmana gider, bu yüzden katmanları art arda sıralayan her sıra bir topolojik sıradır. Köşelerin altındaki sayılar böyle bir sırayı verir.
:::

Bir yönlü döngüsüz çizgenin genelde birçok topolojik sırası vardır. Ancak ve ancak bütün köşelerinden geçen bir yönlü yolu varsa tek bir topolojik sırası vardır (@exr:dig-topological-count).

::: check chk:dig-basics
1. Köşeler $1, \dots, 4$ ve yaylar $12$, $13$, $24$ ve $34$'tür. Bütün topolojik sıraları yazın.
2. Her köşesi için $\deg^{+}(v) = \deg^{-}(v)$ olan bir yönlü çizgede, her $X$ kümesinden çıkan yay sayısının o kümeye giren yay sayısına eşit olduğunu göstermek için @eq:dig-degree-sum kullanın.
3. En az bir köşesi olan bir yönlü döngüsüz çizgenin neden bir kuyusu vardır?
:::
