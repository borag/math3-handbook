---
title: Brooks teoremi
source: content/D3-graph-theory/05-vertex-coloring/02-vcol-brooks.md
source_hash: "0e895322"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, Brooks teoremini (@thm:brooks) ifade etmişti: ne tam çizge ne de uzunluğu tek sayı olan bir döngü olan bağlantılı bir $G$ çizgesi için $\chi(G) \le \Delta(G)$ olur. D1, derecesi $\Delta(G)$'den küçük bir köşesi olan çizgenin durumunu ispatlamıştı (@prop:col-brooks-nonregular). İspat, çizgeyi bu $r$ köşesine olan uzaklığın azalan sırasına göre açgözlü boyadı ve $r$'yi en sona bıraktı. $r$ dışındaki her köşenin $r$'ye daha yakın bir komşusu vardır ve bu komşu daha sonra gelir, bu yüzden bir köşeden önce boyanmış komşularının sayısı en çok $\Delta - 1$'dir. $r$ köşesinin $\Delta$'dan az komşusu vardır. Şimdi düzenli durumu, L. Lovász'ın 1975'te verdiği ispatla ispatlayacağız [@lovasz1975].

## Aynı renkte iki komşu

$\Delta$-düzenli bir çizgede, herhangi bir sıranın son köşesi $x$'in boyanmış $\Delta$ komşusu vardır, bu yüzden bunlardan ikisi aynı rengi paylaşmak zorundadır. Lovász'ın fikri, önce $x$'in birbirine komşu olmayan iki komşusu $y$ ve $z$'yi, ikisini de 1 rengiyle boyamaktır. Diğer köşeler, $G - y - z$ içinde $x$'e olan uzaklığın azalan sırasına göre gelir. Bu çizgenin bağlantılı olması gerekir.

::: lemma lem:vcol-lovasz-triple (Lovász üçlüsü) {lean="none: needs 2-connectivity and a long case split"}
$G$, tam çizge olmayan, 2-bağlantılı ve $\Delta \ge 3$ olan $\Delta$-düzenli bir çizge olsun. O zaman $G$'nin öyle bir $x$ köşesi vardır ki $x$'in $y$ ve $z$ gibi iki komşusu birbirine komşu değildir ve $G - y - z$ bağlantılıdır.
:::

::: proof
Önce $G$'nin 3-bağlantılı olduğunu varsayalım. Çizge bağlantılıdır ve tam değildir, bu yüzden aralarındaki uzaklık 2 olan iki köşesi vardır ve aralarında bir $y x z$ yolu bulunur. O zaman $y$ ve $z$ komşu değildir ve $\kappa(G) \ge 3$ olduğundan $G - y - z$ bağlantılıdır.

Şimdi $\kappa(G) = 2$ olsun. O zaman öyle bir $x$ köşesi vardır ki $G - x$ çizgesinin bir [[cut-vertex|kesim köşesi]] vardır: iki köşeli bir ayırıcı kümeden $x$'i alın. $G$ 2-bağlantılı olduğundan $G - x$ bağlantılıdır ve en küçük derecesi en az $\Delta - 1 \ge 2$'dir. @thm:kcon-block-tree gereğince en az iki yaprak bloğu $B_1$ ve $B_2$ vardır ve @exr:kcon-leaf-block gereğince her yaprak bloğu 2-bağlantılıdır. $c_i$, $G - x$ çizgesinin $B_i$ içindeki kesim köşesi olsun. $x$'in $B_i - c_i$ içinde komşusu olmasaydı, $c_i$ köşesi $B_i - c_i$'yi $G$'nin geri kalanından ayırırdı ve $G$ 2-bağlantılı olmazdı. Demek ki $x$'in $B_1 - c_1$ içinde bir komşusu $y$ ve $B_2 - c_2$ içinde bir komşusu $z$ vardır.

$y$ ve $z$ komşu değildir, çünkü aralarındaki bir ayrıt $G - x$ çizgesinin tek bir bloğunda yer alırdı, oysa $y$ ve $z$ farklı bloklardadır ve kesim köşesi değildir. $B_1$ 2-bağlantılı olduğundan $B_1 - y$ bağlantılıdır ve $c_1$'i içerir. Aynı şekilde $B_2 - z$ bağlantılıdır ve $c_2$'yi içerir. Bu yüzden $G - x$ çizgesinden $y$ ve $z$ çıkarılınca bağlantılı bir çizge kalır. Son olarak $x$'in derecesi $\Delta \ge 3$'tür, yani $y$ ve $z$ dışında bir komşusu vardır ve $G - y - z$ bağlantılıdır.
:::

::: theorem thm:vcol-brooks (Brooks teoremi) {lean="none: Brooks's theorem is not in Mathlib; the proof is long"}
$G$, ne tam çizge ne de uzunluğu tek sayı olan bir döngü olan bağlantılı bir çizge olsun. O zaman $\chi(G) \le \Delta(G)$.
:::

::: proof
$\Delta = \Delta(G)$ olsun. $\Delta \le 2$ ise $G$ bağlantılı olduğundan, tam çizge olmadığından ve uzunluğu tek sayı olan bir döngü de olmadığından, bir yol ya da uzunluğu çift sayı olan bir döngüdür. O zaman $G$, tam çizge olan $K_1$ ya da $K_2$ değilse $\chi(G) \le 2 = \Delta$ olur. Öyleyse $\Delta \ge 3$ olsun. $G$ düzenli değilse sonucu @prop:col-brooks-nonregular verir. Öyleyse $G$, $\Delta$-düzenli olsun.

$G$'nin bir $v$ kesim köşesi olduğunu varsayalım. $C_1, \dots, C_t$, $G - v$ çizgesinin bileşenleri olsun, $t \ge 2$ ve $G_i = G[C_i \cup \{v\}]$ olsun. $v$'nin her $C_j$ içinde komşuları olduğundan, $G_i$ içinde $v$'nin $\Delta$'dan az komşusu vardır. $G_i$'yi, $v$'ye olan uzaklığın azalan sırasına göre, $v$ en sonda olacak biçimde açgözlü boyayın. @prop:col-brooks-nonregular içindeki gibi, bu en çok $\Delta$ renk kullanır. Her $G_i$ içindeki renkleri, $v$ 1 rengini alacak biçimde yeniden adlandırın. Boyamalar $v$ köşesinde uyuşur ve farklı iki $C_i$'yi birleştiren bir ayrıt yoktur, bu yüzden birlikte $G$'yi $\Delta$ renkle boyar.

Şimdi $G$ 2-bağlantılı olsun. @lem:vcol-lovasz-triple içindeki gibi $x, y, z$ köşelerini alın. Köşeleri şöyle sıralayın. Önce $y$ ve $z$ gelir. Sonra $G - y - z$ çizgesinin köşeleri, bu çizgede $x$'e olan uzaklığın azalan sırasına göre gelir. Bu çizge bağlantılı olduğundan uzaklık sonludur. $x$ köşesi en sonda gelir. $y$ ve $z$ komşu olmadığından açgözlü yöntem onlara 1 rengini verir. $x, y, z$ dışındaki bir $v$ köşesinin, $G - y - z$ içinde $x$'e giden bir en kısa yol üzerinde bir komşusu vardır ve bu komşu $v$'den sonra gelir. Bu yüzden $v$'den önce boyanmış komşularının sayısı en çok $\Delta - 1$'dir ve $v$, en çok $\Delta$ olan bir renk alır. $x$'in $\Delta$ komşusu arasında aynı renkli $y$ ve $z$ bulunur, bu yüzden komşuları en çok $\Delta - 1$ renk kullanır. Böylece $x$ de en çok $\Delta$ olan bir renk alır.
:::

Bu, D1'deki @thm:brooks teoremini ispatlar. @fig:vcol-brooks, 3-bağlantılı olan Petersen çizgesi üzerinde sırayı gösteriyor. Petersen çizgesinde üçgen olmadığından, herhangi bir $x$ köşesi ve onun herhangi iki komşusu üçlü olarak kullanılabilir.

::: figure fig:vcol-brooks {fig=d3-vcol-brooks width=0.8}
Petersen çizgesinde Lovász sırası. (a) Önce $y$ ve $z$ köşeleri gelir. Diğerleri, kalın gösterilen arama ağacı boyunca $G - y - z$ içinde $x$'e olan uzaklığın azalan sırasına göre gelir ve $x$ en sondadır. Sayılar sıradaki yerleri verir. (b) Bu sırayla açgözlü yöntem $y$ ve $z$'ye 1 rengini verir ve üç renk yeter.
:::

## Algoritma

İspat bir algoritmadır. Genişlik öncelikli arama, kesim köşesi için bir test ve 2-bağlantılı durumda üçlü için bir arama gerekir.

::: algorithm alg:vcol-brooks ($\Delta$ renkle bir boyama)
1. $G$ tam çizge ya da uzunluğu tek sayı olan bir döngü ise durun; $\Delta \le 2$ ise iki renkle boyayın
2. derecesi $\Delta$'dan küçük bir $r$ köşesi varsa: $r$'ye olan uzaklığın azalan sırasına göre, $r$ en sonda olacak biçimde açgözlü boyayın
3. $G$'nin bir $v$ kesim köşesi varsa: her $G[C_i \cup \{v\}]$ çizgesini, $v$ en sonda olacak biçimde 2. adımdaki gibi boyayın ve renkleri, $v$ hepsinde 1 rengini alacak biçimde yeniden adlandırın
4. Aksi hâlde @lem:vcol-lovasz-triple içindeki gibi $x, y, z$ köşelerini bulun ve şu sırayla açgözlü boyayın: $y$, $z$, sonra $G - y - z$ çizgesini $x$'e olan uzaklığın azalan sırasına göre, $x$ en sonda olacak biçimde

:::

`examples/D3/coloring` içinde `farFirst` fonksiyonu, bir genişlik öncelikli aramanın köşelerini kök en sonda olacak biçimde ters sırayla döndürür. Son durumda `Brooks` bütün üçlüleri dener ve lemma bir tanesinin başarılı olduğunu gösterir.

```go file=examples/D3/coloring/coloring.go region=brooks
for r := 0; r < n; r++ {
    if g.Degree(r) < delta { // not regular: color r last
        return d1col.Greedy(g, farFirst(g, r, make([]bool, n)))
    }
}
for v := 0; v < n; v++ {
    if !connectedWithout(g, v) { // a cut vertex
        return byCutVertex(g, v)
    }
}
for x := 0; x < n; x++ { // 2-connected and regular
    nb := g.Neighbors(x)
    for i, y := range nb {
        for _, z := range nb[i+1:] {
            if !g.HasEdge(y, z) && connectedWithout(g, y, z) {
                gone := make([]bool, n)
                gone[y], gone[z] = true, true
                order := append([]int{y, z}, farFirst(g, x, gone)...)
                return d1col.Greedy(g, order) // y and z get color 0
            }
        }
    }
}
```

Testler `Brooks` fonksiyonunu rastgele çizgeler, rastgele düzenli çizgeler, hiperküpler, Petersen çizgesi ve bir kesim köşesi olan 4-düzenli bir çizge üzerinde çalıştırır ve her boyamayı kontrol eder. Üçlüyü arama $O(n \Delta^2 (n + m))$ adıma mal olur; doğrusal zaman mümkündür (@exr:vcol-lovasz-paper).

::: pitfall pit:vcol-brooks-chi (Brooks sınırı genel olarak $\chi$'den çok uzak olabilir)
Brooks teoremi açgözlü sınırı tam olarak bir renk iyileştirir. $\chi$ değeri $\Delta$'dan çok küçük olan çizgeler hakkında hiçbir şey söylemez. $K_{1,n}$ yıldızında $\Delta = n$ ve $\chi = 2$'dir. İyi bir sınır için önce @thm:vcol-szekeres-wilf içindeki dejenerelik sınırını deneyin.
:::

::: check chk:vcol-brooks
1. İspatta $y$ ve $z$ köşelerinin neden komşu olmaması ve $G - y - z$ çizgesinin neden bağlantılı olması gerekir?
2. $K_{3,3}$ içinde @lem:vcol-lovasz-triple ile verilen türden bir $x, y, z$ üçlüsü bulun. İspattaki sıraya göre açgözlü yöntem ne verir?
3. İspat, $G$'nin uzunluğu tek sayı olan bir döngü olmadığını nerede kullanır? $G$'nin tam çizge olmadığını nerede kullanır?
:::
