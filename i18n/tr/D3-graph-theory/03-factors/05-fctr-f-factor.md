---
title: Tutte'nin f-faktör teoremi
source: content/D3-graph-theory/03-factors/05-fctr-f-factor.md
source_hash: "d752bf53"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $k$-faktör, her köşede aynı dereceyi ister. Çoğu zaman her köşenin kendi hedef derecesi vardır. Tutte bu genel soruyu mükemmel eşlemelere indirgedi.

## f-faktörler ve düzenek

::: definition def:fctr-f-factor ($f$-faktör)
$G$ bir çizge ve $f$, $V(G)$ kümesinden negatif olmayan tam sayılara giden bir fonksiyon olsun. $G$'nin, her $v$ köşesi için $\deg_H(v) = f(v)$ koşulunu sağlayan bir $H$ faktörüne $G$'nin bir **f-faktör**ü (f-factor) denir.
:::

::: lean def:fctr-f-factor
:::

Bir $k$-faktör, bütün $v$ köşeleri için $f(v) = k$ olan bir $f$-faktördür. Bir $v$ için $f(v) > \deg_G(v)$ ise $f$-faktör yoktur. Aksi hâlde Tutte'nin düzeneği $G$'yi şöyle bir $G_f$ çizgesine dönüştürür.

- Derecesi $d$ olan her $v$ köşesi, $v$'ye değen her ayrıt için bir tane olmak üzere $d$ tane *dış* köşeye ve $d - f(v)$ tane *iç* köşeye dönüşür.
- $v$'nin her iç köşesi, $v$'nin bütün dış köşeleriyle komşudur.
- $G$'nin her $uv$ ayrıtı, $u$'nun $uv$ için olan dış köşesini $v$'nin $uv$ için olan dış köşesine bağlar.

@fig:fctr-gadget içindeki resim tek bir köşe için düzeneği gösteriyor.

::: figure fig:fctr-gadget {fig=d3-fctr-gadget width=0.6}
Solda: dört ayrıtlı ve $f(v) = 2$ olan bir $v$ köşesi. Sağda: onun düzeneği; dört dış köşe $o_1, \dots, o_4$ ve içi boş çizilmiş $4 - 2 = 2$ iç köşe vardır. İç köşeler eşlemede $o_1$ ile $o_3$'ü alır. $o_2$ ve $o_4$ köşeleri kendi ayrıtları boyunca eşlenmek zorundadır, bu yüzden $v$, $e_2$ ve $e_4$ ayrıtlarını tutar.
:::

::: theorem thm:fctr-gadget (Tutte'nin düzeneği) {lean="none: Mathlib has no f-factors; the gadget graph and its matchings are a long proof"}
Her $v$ köşesi için $f(v) \le \deg_G(v)$ olsun. O zaman $G$'nin ancak ve ancak $G_f$'nin bir mükemmel eşlemesi varsa bir $f$-faktörü vardır.
:::

::: proof
$H$ bir $f$-faktör olsun. $H$'nin her ayrıtı için o ayrıtın iki dış köşesini birbiriyle eşleyin. Bu, her $v$ köşesinde $v$'nin $\deg_G(v) - f(v)$ dış köşesini serbest bırakır; bu sayı $v$'nin iç köşelerinin sayısına eşittir. Her iç köşe bunların hepsiyle komşu olduğundan onları ikişer ikişer eşleyebiliriz. Sonuç, $G_f$'nin bir mükemmel eşlemesidir.

Tersine, $N$, $G_f$'nin bir mükemmel eşlemesi olsun. $v$'nin bir iç köşesinin komşuları $v$'nin dış köşeleridir, bu yüzden $v$'nin iç köşeleri $v$'nin $\deg_G(v) - f(v)$ dış köşesini alır. $v$'nin geri kalan $f(v)$ dış köşesi, $G$'deki ayrıtları boyunca karşı uçtaki eşleriyle eşlenir. $H$, $G$'nin iki dış köşesi birbiriyle eşlenmiş ayrıtlarının kümesi olsun. O zaman her $v$ köşesi $H$'nin tam olarak $f(v)$ ayrıtı üzerindedir, yani $H$ bir $f$-faktördür.
:::

Düzeneğin $\sum_v (2 \deg_G(v) - f(v)) = 4m - \sum_v f(v)$ köşesi vardır. Bu yüzden çiçek algoritması, $G$'nin bir $f$-faktörü olup olmadığına polinom zamanda karar verir ve varsa bir tane bulur.

::: algorithm alg:fctr-f-factor (Düzenekle bir $f$-faktör)
1. bir $v$ için $f(v) > \deg_G(v)$ ise $f$-faktör olmadığını bildirin
2. $G_f$ düzeneğini kurun
3. @alg:gmat-blossom ile $G_f$'nin en büyük bir $N$ eşlemesini bulun
4. $N$ mükemmel değilse $f$-faktör olmadığını bildirin
5. $G$'nin, iki dış köşesi $N$'de birbiriyle eşlenmiş $uv$ ayrıtlarını döndürün
:::

`examples/D3/factors` içindeki `FFactor` fonksiyonu düzeneği şöyle kurar. `end` dizisi her ayrıtın iki dış köşesini tutar.

```go file=examples/D3/factors/factors.go region=gadget
edges := g.Edges()
outer := make([][]int, g.N()) // outer[v] lists the outer vertices of v
end := make([][2]int, len(edges))
size := 0
for i, e := range edges {
    for s, v := range e {
        end[i][s] = size
        outer[v] = append(outer[v], size)
        size++
    }
}
var inner [][]int
for v := range outer {
    k := len(outer[v]) - f[v] // the number of inner vertices of v
    if k < 0 {
        return nil // f(v) is larger than the degree of v
    }
    for ; k > 0; k-- {
        inner = append(inner, append([]int{size}, outer[v]...))
        size++
    }
}
h := graphs.New(size)
for _, e := range end {
    _ = h.AddEdge(e[0], e[1])
}
for _, in := range inner {
    for _, x := range in[1:] {
        _ = h.AddEdge(in[0], x)
    }
}
```

Sonra `blossom.Max` düzeneği eşler ve dış uçları eşlenmiş ayrıtlar faktörü oluşturur. Test, `FFactor` sonucunu, en çok 8 köşeli 1500 rastgele çizge üzerinde, rastgele $f$ değerleriyle, bütün ayrıt kümelerini tarayan bir aramayla karşılaştırır. Ayrıca Petersen çizgesinin bir 1-faktörünü bulur.

## f-faktör teoremi

Tutte teoremini $G_f$ çizgesine uygulamak, $G$'nin kendisi üzerine bir koşul verir. Bir $X$ köşe kümesi için $f(X) = \sum_{v \in X} f(v)$ yazın. Ayrık $S$ ve $T$ kümeleri için, $f(C)$ ile $C$ ve $T$ arasındaki ayrıtların sayısının toplamı tek sayı ise $G - S - T$ çizgesinin bir $C$ bileşenine *tek* deyin ve $q(S, T)$ tek bileşenlerin sayısı olsun.

::: theorem thm:fctr-f-factor (Tutte'nin $f$-faktör teoremi) {lean="none: Tutte's f-factor theorem is not in Mathlib; the proof is long"}
Bir $G$ çizgesinin ancak ve ancak köşelerin bütün ayrık $S$ ve $T$ kümeleri için
$$ f(S) - f(T) + \sum_{v \in T} \deg_{G - S}(v) - q(S, T) \ge 0 $$
koşulu sağlanıyorsa bir $f$-faktörü vardır.
:::

Bütün $v$ için $f(v) = 1$ ve $T = \emptyset$ olduğunda koşul $\lvert S \rvert \ge \operatorname{odd}(G - S)$ biçimini alır. Bu, Tutte teoremidir. Genel durumu ispatlamıyoruz. Tutte'nin kısa ispatı, kümeyi dikkatle seçerek Tutte teoremini $G_f$ çizgesine uygular [@tutte1954]; ayrıca bkz. [@lovasz1986] ve [@akiyama2011].

## Derece dizileri

Dereceleri $d_1, \dots, d_n$ olan basit bir çizge, $f(v_i) = d_i$ olmak üzere $K_n$'nin bir $f$-faktörüdür. $K_n$ için @thm:fctr-f-factor teoremindeki koşul basit bir biçim alır. Erdős ve Gallai bu koşulu ilk olarak, başka yollarla buldu.

::: theorem thm:fctr-erdos-gallai (Erdős ve Gallai) {lean="none: the Erdős-Gallai theorem is not in Mathlib; the proof is long"}
$d_1 \ge d_2 \ge \dots \ge d_n \ge 0$ tam sayılar olsun. Bu sayılar ancak ve ancak $d_1 + \dots + d_n$ toplamı çiftse ve her $k = 1, \dots, n$ için şu eşitsizlik sağlanıyorsa basit bir çizgenin dereceleridir:
$$ \sum_{i \le k} d_i \le k(k - 1) + \sum_{i > k} \min(d_i, k) . $$
:::

Koşulun gerekliliği bir sayımla görülür. Derecesi en büyük olan $k$ köşenin kendi aralarındaki ayrıtlarda en çok $k(k - 1)$ ayrıt ucu vardır. Geri kalan her $v_i$ köşesi onlara en çok $\min(d_i, k)$ ayrıt gönderir. Yeterlilik, @thm:fctr-f-factor teoreminin $K_n$ için uygulanmasından çıkar; burada $S$ derecesi büyük köşelerin, $T$ ise derecesi küçük köşelerin kümesidir.

$3, 3, 3, 1$ dizisinin toplamı çifttir, ama $k = 2$ için koşul $6 \le 2 + 2 + 1$ olur ve bu yanlıştır. Bu yüzden dereceleri bunlar olan basit bir çizge yoktur. Gerçekten de derecesi 3 olan üç köşenin her biri öbür üç köşenin hepsiyle komşu olurdu ve son köşenin derecesi de 3 olurdu.

::: check chk:fctr-f-factor
1. $G$ Petersen çizgesi ve bütün $v$ için $f(v) = 1$ iken $G_f$'nin kaç köşesi vardır?
2. Bütün $v$ için $f(v) = \deg_G(v)$ olduğunda $G_f$ nedir? Bu hangi $f$-faktörü verir?
3. $4, 4, 4, 1, 1$ basit bir çizgenin derece dizisi midir?
:::
