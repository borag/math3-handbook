---
title: Euler yönlü çizgeleri ve de Bruijn dizileri
source: content/D3-graph-theory/09-directed-graphs/06-dig-de-bruijn.md
source_hash: "5ea674cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kapı kilidi, yazılan son dört basamak kod olduğunda açılır. Bütün $10^4$ kodu art arda yazan bir hırsızın $40\,000$ tuş vuruşuna ihtiyacı vardır. Her kodu ardışık dört basamak olarak içeren daha kısa bir dizi var mıdır? Cevap, yönlü çizgeler için Euler teoreminden gelir.

## Euler devreleri

Bu kısımda bir yönlü çizgede [ilmek]{.idx}ler, yani bir köşeden kendisine giden $vv$ yayları olabilir. Bir ilmek, köşesinin çıkış derecesine 1, giriş derecesine de 1 ekler.

::: definition def:dig-eulerian (Euler yönlü çizgesi)
Bir $D$ yönlü çizgesinin [Euler devresi]{.idx}, $D$'nin her yayını tam olarak bir kez kullanan kapalı bir yönlü yürüyüştür. $D$'nin bir Euler devresi varsa $D$'ye bir **Euler yönlü çizgesi** (Eulerian directed graph) denir.
:::

::: lean def:dig-eulerian
:::

$D$'nin [altta yatan çizgesi]{.idx} yayların yönlerini unutur ve ilmekleri atar.

::: theorem thm:dig-euler-directed (Yönlü çizgeler için Euler teoremi) {lean="none: the Digraph library of Mathlib has no walks and no Euler circuits"}
$D$, en az bir yayı olan ve altta yatan çizgesi bağlantılı olan bir yönlü çizge olsun. O zaman $D$'nin ancak ve ancak her $v$ köşesi için $\deg^{+}(v) = \deg^{-}(v)$ ise bir Euler devresi vardır.
:::

::: proof
Bir Euler devresi her köşeye eşit sayıda girer ve çıkar, bu yüzden koşul gereklidir. Karşıtı için @thm:euler-trail ispatını bir değişiklikle izleriz. Yayı olan bir $v$ köşesinden bir yürüyüşe başlayın ve kullanılmamış bir yay olduğu sürece onun üzerinden ilerleyin. Yürüyüş $v$'den farklı bir $w$ köşesine vardığında, $w$'ye giren yaylardan $w$'den çıkanlardan bir tane fazlasını kullanmıştır. $\deg^{+}(w) = \deg^{-}(w)$ olduğundan, $w$'den çıkan kullanılmamış bir yay vardır. Demek ki yürüyüş yalnızca $v$'de durabilir ve kapalı bir $C$ yürüyüşüdür. $C$ üzerinde olmayan yaylar her köşede yine $\deg^{+} = \deg^{-}$ koşulunu sağlar. Geriye kalanın her bileşeninin, yay sayısı üzerinden tümevarımla bir Euler devresi vardır ve altta yatan çizge bağlantılı olduğundan bu bileşen $C$ ile bir köşe paylaşır. Bu devreleri D1'deki gibi $C$'ye ekleyin.
:::

Her yerde $\deg^{+} = \deg^{-}$ olan bağlantılı bir $D$ güçlü bağlantılıdır, çünkü her yay Euler devresi üzerindedir. İspat Hierholzer algoritmasıdır. `examples/D3/digraph` içindeki `EulerCircuit` fonksiyonu onu bir yığınla çalıştırır: kullanılmamış yaylar üzerinde ileri yürür, tıkandığında köşeyi devreye alır ve geri adım atar.

```go file=examples/D3/digraph/digraph.go region=euler
next := make([]int, n) // out[v][next[v]] is the first arc at v not used yet
stack := []int{start}
var circuit []int
for len(stack) > 0 {
    v := stack[len(stack)-1]
    if next[v] < len(out[v]) { // go on along an unused arc
        stack = append(stack, out[v][next[v]])
        next[v]++
    } else { // v is stuck: it is the next vertex of the circuit, read backwards
        circuit = append(circuit, v)
        stack = stack[:len(stack)-1]
    }
}
slices.Reverse(circuit)
```

Devre tersten çıkar: bir köşe, ondan çıkan kullanılmamış yay kalmadığında yazılır ve bu, ilk köşe için en son olur.

## De Bruijn dizileri

$0, 1, \dots, k - 1$ harflerinden oluşan $k \ge 2$ harflik bir alfabe ve $n \ge 2$ uzunluğu sabitleyin.

::: definition def:dig-de-bruijn-graph (De Bruijn çizgesi ve de Bruijn dizisi)
$k$ ve $n$ için bir **de Bruijn dizisi** (de Bruijn sequence), $k^n$ harfli devirli bir dizidir; uzunluğu $n$ olan her kelime, sonu dolanarak okunduğunda, ardışık $n$ harf olarak tam olarak bir kez görünür. $B(k, n)$ **de Bruijn çizgesi**nin (de Bruijn graph) köşeleri, uzunluğu $n - 1$ olan $k^{n-1}$ kelimedir. Uzunluğu $n$ olan her $a_1 a_2 \dots a_n$ kelimesi için, $a_1 \dots a_{n-1}$ köşesinden $a_2 \dots a_n$ köşesine giden bir yayı vardır.
:::

::: lean def:dig-de-bruijn-graph
:::

Yani bir yay, kuyruğunun ilk harfini atar ve sona bir harf ekler. Her köşenin çıkış derecesi $k$'dir, eklenen her harf için bir yay vardır. Giriş derecesi de $k$'dir, atılan her harf için bir yay vardır. Çizgenin $k^n$ yayı vardır, uzunluğu $n$ olan her kelime için bir tane. $0 \dots 0$ ve $(k-1) \dots (k-1)$ kelimelerinde ilmek vardır. @fig:dig-de-bruijn, $B(2, 3)$'ü gösteriyor.

::: theorem thm:dig-de-bruijn (De Bruijn dizileri vardır) {lean="none: rests on Euler's theorem for directed graphs"}
Her $k \ge 2$ ve $n \ge 2$ için $k$ ve $n$ değerlerine ait bir de Bruijn dizisi vardır.
:::

::: proof
$B(k, n)$'nin altta yatan çizgesi bağlantılıdır: bir $x$ kelimesinden bir $y$ kelimesine, $y$'nin harflerini tek tek ekleyerek $n - 1$ adımda varırız. Her köşede $\deg^{+} = \deg^{-} = k$ olur. Bu yüzden @thm:dig-euler-directed gereğince $B(k, n)$'nin $N = k^n$ olmak üzere bir $e_1, e_2, \dots, e_N$ Euler devresi vardır. $x_i$, $e_i$ yayının kelimesinin son harfi olsun. $e_i$'nin başı $e_{i+1}$'in kuyruğudur, bu yüzden $e_{i+1}$'in kelimesi, $e_i$'nin kelimesinden ilk harfi atılıp ardından $x_{i+1}$ eklenmiş hâlidir. Tümevarımla, $e_i$'nin kelimesi $x_{i-n+1} \dots x_{i-1} x_i$ olur ve indisler $N$ modülünde alınır. Uzunluğu $n$ olan her kelime tek bir yayın kelimesidir, bu yüzden $x_1, \dots, x_N$ devirli dizisinde tam olarak bir kez görünür.
:::

N. G. de Bruijn bu dizileri 1946'da saydı [@debruijn1946]. $k = 2$ için, devirli kaydırmalar farkıyla, bunlardan $2^{2^{n-1} - n}$ tane vardır. Bölüm 10, yönlü bir çizgenin Euler devrelerini BEST teoremiyle sayar ve her $k$ için $(k!)^{k^{n-1}} / k^n$ sayısını bulur. `DeBruijn` fonksiyonu diziyi devreden okur:

```go file=examples/D3/digraph/digraph.go region=debruijn
circuit := EulerCircuit(DeBruijnGraph(k, n), 0)
seq := make([]int, 0, len(circuit)-1)
for _, v := range circuit[1:] {
    seq = append(seq, v%k) // the letter that the arc into v adds
}
```

Kilit için, $k = 10$ ve $n = 4$ olan bir de Bruijn dizisi $10^4$ basamaktan oluşur. İlk üç basamağı sonuna tekrarlanarak yazılırsa, tüm kodları $10\,003$ tuş vuruşuyla dener. Hiçbir dizi bundan iyisini yapamaz, çünkü üçüncüden sonraki her tuş vuruşu en çok bir yeni kodu bitirir.

::: figure fig:dig-de-bruijn {fig=d3-dig-de-bruijn width=0.62}
$B(2, 3)$ de Bruijn çizgesi. Köşeleri uzunluğu 2 olan dört kelimedir. Sekiz yayı uzunluğu 3 olan kelimelerdir ve $00$ ile $11$ köşelerinde ilmekler vardır. Yaylar üzerindeki sayılar $00$'dan başlayan bir Euler devresi verir. Yayların son harfleri bu sırayla $0\,1\,0\,1\,1\,1\,0\,0$ de Bruijn dizisini verir ve `DeBruijn(2, 3)` bunu döndürür.
:::

::: check chk:dig-de-bruijn
1. Uzunluğu 3 olan her ikili kelimenin $0\,0\,0\,1\,0\,1\,1\,1$ devirli dizisinde bir kez göründüğünü kontrol edin.
2. $B(3, 2)$'nin kaç köşesi ve kaç yayı vardır?
3. Bir yönlü çizgenin yayları $12$, $23$, $31$, $14$ ve $41$'dir. Bu çizgenin bir Euler devresi var mıdır?
:::
