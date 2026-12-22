---
title: Mükemmel çizgeler ve kirişli çizgeler
source: content/D3-graph-theory/05-vertex-coloring/07-vcol-perfect.md
source_hash: "b7131674"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 5.3 ve 5.4, $\chi(G)$ değerinin $\omega(G)$ değerinin çok üstünde olabileceğini gösterdi. Bu kısım, klik sınırının her üretilmiş alt çizgede kesin olduğu çizgeleri inceliyor.

::: definition def:vcol-perfect (Mükemmel çizge)
$G$ çizgesinin her $H$ üretilmiş alt çizgesi için $\chi(H) = \omega(H)$ ise $G$ çizgesine **mükemmel çizge** (perfect graph) denir.
:::

::: lean def:vcol-perfect
:::

$K_4$ ile $C_5$ çizgelerinin ayrık birleşiminde $\chi = \omega = 4$ olur, ama bu çizge mükemmel değildir: üretilmiş alt çizgesi $C_5$ için $\chi = 3$ ve $\omega = 2$'dir. Hiçbir mükemmel çizge, $r \ge 2$ olmak üzere uzunluğu tek sayı olan $C_{2r+1}$ döngüsünü üretilmiş alt çizge olarak içermez.

İki parçalı çizgeler mükemmeldir, çünkü üretilmiş bir $H$ alt çizgesi iki parçalıdır ve $\chi(H) = \omega(H) \le 2$ olur. Bunların tümleyenleri de mükemmeldir.

::: corollary cor:vcol-bipartite-complement (İki parçalı çizgelerin tümleyenleri) {lean="none: Mathlib has no perfect graphs; the proof needs Kőnig's theorem on edge covers"}
$H$ iki parçalı ise $\overline{H}$ mükemmeldir.
:::

::: proof
$\overline{H}$ çizgesinin üretilmiş bir alt çizgesi, $H$ çizgesinin üretilmiş bir alt çizgesinin tümleyenidir ve bu alt çizge yine iki parçalıdır. Bu yüzden $n$ köşeli ve iki parçalı her $H$ çizgesi için $\chi(\overline{H}) = \omega(\overline{H})$ olduğunu göstermek yeter.

$\overline{H}$ çizgesinin bir kliği $H$ çizgesinin bir bağımsız kümesidir, bu yüzden $\omega(\overline{H}) = \alpha(H)$ olur. $\overline{H}$ çizgesinin bir renk sınıfı $H$ çizgesinin bir kliğidir. $H$ çizgesinde üçgen olmadığından her sınıf ya tek bir köşedir ya da $H$ çizgesinin bir ayrıtının iki ucudur. Büyüklüğü 2 olan $j$ sınıfı bulunan bir boyama $n - j$ renk kullanır ve bu $j$ ayrıt $H$ çizgesinin bir eşlemesini oluşturur. Tersine, $j$ ayrıtlı bir eşleme böyle bir boyama verir. Dolayısıyla $\chi(\overline{H}) = n - \nu(H)$ olur. Kőnig teoremine (@thm:konig) göre $\nu(H) = \beta(H)$ ve Gallai özdeşliklerine (@thm:gmat-gallai-identities) göre $n - \beta(H) = \alpha(H)$ olur. Bunları birleştirince $\chi(\overline{H}) = \alpha(H) = \omega(\overline{H})$ bulunur.
:::

Demek ki Kőnig teoremi, mükemmel bir çizge hakkında bir önermedir.

## Kirişli çizgeler

$G$ çizgesindeki bir $C$ döngüsünün [kiriş]{.idx}i, $C$ üzerinde ardışık olmayan iki köşeyi birleştiren bir ayrıttır.

::: definition def:vcol-chordal (Kirişli çizge)
İçindeki uzunluğu en az 4 olan her döngünün bir kirişi varsa çizgeye **kirişli çizge** (chordal graph) denir. Komşuları bir klik oluşturan $v$ köşesine **simpleksel köşe** (simplicial vertex) denir. $G$ çizgesinin **mükemmel eleme sıralaması** (perfect elimination order), her $v_i$ köşesinin $G[\{v_i, \dots, v_n\}]$ üretilmiş alt çizgesinde simpleksel olduğu bir $v_1, \dots, v_n$ köşe sıralamasıdır.
:::

::: lean def:vcol-chordal
:::

Yani mükemmel bir eleme sıralamasında, her köşenin sonraki komşuları bir klik oluşturur. Kirişli bir çizgenin her üretilmiş alt çizgesi kirişlidir. Ağaçlar ve tam çizgeler kirişlidir, 5.1 kısmındaki aralık çizgeleri de öyledir (@exr:vcol-interval-chordal). $n \ge 4$ için $C_n$ döngüsü kirişli değildir.

$a$ ve $b$, bağlantılı bir çizgenin komşu olmayan köşeleri olsun. $a$ ve $b$ içermeyen bir $S$ köşe kümesi, $G - S$ çizgesinde $a$ ve $b$ farklı bileşenlerde kalıyorsa bir [$a$-$b$ ayırıcısı]{.idx} olur. $S$'nin hiçbir öz alt kümesi $a$-$b$ ayırıcısı değilse $S$ minimal bir $a$-$b$ ayırıcısıdır.

::: lemma lem:vcol-separator-clique (Minimal ayırıcılar kliktir) {lean="none: Mathlib has no chordal graphs and no minimal separators; the proof is long"}
Kirişli bir çizgede her minimal $a$-$b$ ayırıcısı bir kliktir.
:::

::: proof
$S$, kirişli bir $G$ çizgesinin minimal bir $a$-$b$ ayırıcısı olsun. $A$ ve $B$, $G - S$ çizgesinin sırasıyla $a$ ve $b$ içeren bileşenleri olsun. Her $s \in S$ köşesinin $A$ içinde bir komşusu vardır. Aksi hâlde $S \setminus \{s\}$ yine $a$ ile $b$ köşelerini ayırırdı, çünkü $s$ üzerinden geçen her $a$-$b$ yolu $s$ köşesine $A$ içindeki bir köşeden girmek zorundadır ya da daha önce $S \setminus \{s\}$ kümesine rastlar. Aynı biçimde her $s \in S$ köşesinin $B$ içinde de bir komşusu vardır.

$x, y \in S$ köşelerinin komşu olmadığını varsayalım. $P$, iç köşelerinin hepsi $A$ içinde olan, $x$ ile $y$ arasındaki en kısa yol olsun. $Q$ da iç köşeleri $B$ içinde olan böyle bir yol olsun. Her birinin en az iki ayrıtı vardır. Birlikte uzunluğu en az 4 olan bir döngü oluştururlar. Bu döngünün kirişi yoktur: $P$ ve $Q$ en kısadır, hiçbir ayrıt $A$ ile $B$ arasında bağlantı kurmaz ve $xy$ bir ayrıt değildir. Bu, $G$ için yapılan seçimle çelişir.
:::

::: lemma lem:vcol-dirac-simplicial (Dirac lemması) {lean="none: Mathlib has no chordal graphs and no simplicial vertices; the proof is long"}
Her kirişli çizgenin bir simpleksel köşesi vardır. Çizge tam değilse, komşu olmayan iki simpleksel köşesi vardır.
:::

::: proof
$n$ köşe sayısı üzerinden tümevarım kullanın. Tam bir çizgede her köşe simpleksel olur. $G$ kirişli olsun ve tam olmasın. $G$ bağlantılı değilse tümevarımı iki bileşene uygulayın. O hâlde $G$ bağlantılı olsun ve komşu olmayan $a$ ve $b$ köşeleri bulunsun. $S$ minimal bir $a$-$b$ ayırıcısı olsun, $A$ ve $B$ de $G - S$ çizgesinin sırasıyla $a$ ve $b$ içeren bileşenleri olsun.

Kirişli $G_A = G[A \cup S]$ çizgesinin köşe sayısı $G$'den azdır. Tam ise $A$'nın her köşesi onda simpleksel olur. Değilse tümevarımla komşu olmayan iki simpleksel köşesi vardır. @lem:vcol-separator-clique gereğince $S$ bir kliktir, bu yüzden bu iki köşeden en az biri $A$ içinde yer alır. $A$'nın bir köşesinin bütün komşuları $A \cup S$ içindedir. Bu yüzden $G_A$ içinde simpleksel olan bir $A$ köşesi $G$ içinde de simpleksel olur. Aynı biçimde $B$, $G$'nin bir simpleksel köşesini içerir. Hiçbir ayrıt $A$ ile $B$ arasında bağlantı kurmaz, bu yüzden bu iki köşe komşu değildir.
:::

G. A. Dirac bu lemmayı 1961'de ispatladı [@dirac1961].

::: theorem thm:vcol-chordal-peo (Kirişli çizgeler ve eleme sıralamaları) {lean="none: Mathlib has no chordal graphs and no perfect elimination orders; the proof is long"}
Bir çizge ancak ve ancak mükemmel bir eleme sıralaması varsa kirişlidir.
:::

::: proof
$G$ kirişli olsun. @lem:vcol-dirac-simplicial gereğince $G$ çizgesinin bir $v_1$ simpleksel köşesi vardır. $G - v_1$ çizgesi kirişlidir ve tümevarımla mükemmel bir $v_2, \dots, v_n$ eleme sıralaması vardır. O zaman $v_1, \dots, v_n$ sıralaması $G$ için mükemmel bir eleme sıralamasıdır.

Tersine, $v_1, \dots, v_n$ mükemmel bir eleme sıralaması olsun ve $C$ uzunluğu en az 4 olan bir döngü olsun. $v_i$, $C$ köşeleri arasında sıralamada ilk gelen köşe olsun. $C$ üzerindeki iki komşusu sonra gelir, bu yüzden birbirine komşudur. $C$'nin uzunluğu en az 4 olduğundan bu iki köşe $C$ üzerinde ardışık değildir. Dolayısıyla aralarındaki ayrıt $C$'nin bir kirişidir.
:::

::: theorem thm:vcol-chordal-perfect (Kirişli çizgeler mükemmeldir) {lean="none: Mathlib has no perfect graphs and no greedy coloring in a given order"}
$v_1, \dots, v_n$, $G$ çizgesinin mükemmel bir eleme sıralaması olsun. $v_n, v_{n-1}, \dots, v_1$ sırasıyla yapılan açgözlü boyama $\omega(G)$ renk kullanır. Özellikle her kirişli çizge mükemmeldir.
:::

::: proof
Açgözlü algoritma $v_i$ köşesini boyadığında, $v_i$ köşesinin boyanmış komşuları eleme sıralamasındaki sonraki komşularıdır. Bunlar $v_i$ ile birlikte bir klik oluşturur, bu yüzden en çok $\omega(G) - 1$ tanedir. Dolayısıyla $v_i$ için $1, \dots, \omega(G)$ renklerinden biri boştur. Buradan $\chi(G) \le \omega(G)$ çıkar ve eşitlik sağlanır. Kirişli bir çizgenin her üretilmiş alt çizgesi kirişlidir, bu yüzden aynısı onun için de geçerlidir.
:::

## Sözlük sıralı genişlik öncelikli arama

Mükemmel bir eleme sıralamasını hızlı bulmak için D. J. Rose, R. E. Tarjan ve G. S. Lueker, beraberlikleri bozan bir kuralla genişlik öncelikli arama kullandı [@rose1976].

::: algorithm alg:vcol-lexbfs (Sözlük sıralı genişlik öncelikli arama)
**Girdi:** $n$ köşeli bir $G$ çizgesi.

**Çıktı:** köşelerin bir $\sigma_1, \dots, \sigma_n$ sıralaması.

1. Her köşeye boş etiketi verin.
2. $i = n, n - 1, \dots, 1$ için: henüz seçilmemiş köşeler arasından etiketi sözlük sıralamasında en büyük olan bir $v$ köşesi seçin. $\sigma_{n+1-i} = v$ olsun. $v$ köşesinin henüz seçilmemiş her komşusunun etiketine $i$ sayısını ekleyin.
:::

Etiket, azalan sayılardan oluşan bir listedir. Komşuları daha önce seçilmiş olan bir köşenin etiketi daha büyüktür, bu yüzden arama köşeleri genişlik öncelikli bir arama gibi gezer.

```go file=examples/D3/coloring/coloring.go region=lexbfs
n := g.N()
label := make([][]int, n)
done := make([]bool, n)
order := make([]int, 0, n)
for i := n; i > 0; i-- {
    best := -1 // a vertex left with the largest label
    for v := 0; v < n; v++ {
        if !done[v] && (best < 0 || slices.Compare(label[v], label[best]) > 0) {
            best = v
        }
    }
    done[best] = true
    order = append(order, best)
    for _, w := range g.Neighbors(best) {
        if !done[w] {
            label[w] = append(label[w], i)
        }
    }
}
return order
```

::: theorem thm:vcol-lexbfs (Rose, Tarjan ve Lueker) {lean="none: a statement about the output of the LexBFS algorithm, and Mathlib has no model of it"}
$G$ çizgesi ancak ve ancak @alg:vcol-lexbfs ile elde edilen sıralamanın tersi mükemmel bir eleme sıralamasıysa kirişlidir.
:::

“Yeter” yönü @thm:vcol-chordal-peo teoremidir, diğer yönü atlıyoruz. Daha iyi bir veri yapısıyla arama ve sıralamanın test edilmesi $O(n + m)$ zaman alır. Program $O(n^2)$ zaman alır. `Chordal` fonksiyonu aramayı çalıştırır ve sıralamayı test eder, `ChordalColor` ise @fig:vcol-chordal ile gösterildiği gibi arama sırasıyla açgözlü boyama yapar.

::: figure fig:vcol-chordal {fig=d3-vcol-chordal width=1.0}
Sekiz köşeli kirişli bir çizge. (a) Sayılar, @alg:vcol-lexbfs ile elde edilen sıralamanın tersi olan mükemmel bir eleme sıralamasını verir. Her köşenin sonraki komşuları bir klik oluşturur. (b) Arama sırasıyla yapılan açgözlü boyama dört renk kullanır, ortadaki kliğin köşe sayısı kadar.
:::

## Mükemmel çizge teoremleri

İki teoremi ispatsız veriyoruz. İkisini de C. Berge 1961'de sanı olarak ortaya attı [@berge1961].

::: theorem thm:vcol-perfect-graph (Mükemmel çizge teoremi) {lean="none: the perfect graph theorem is not in Mathlib; the proof is long"}
Bir çizge ancak ve ancak tümleyeni mükemmelse mükemmeldir.
:::

L. Lovász bunu 1972'de ispatladı [@lovasz1972b]. $r \ge 2$ olmak üzere uzunluğu tek sayı olan, üretilmiş bir $C_{2r+1}$ döngüsüne [tek delik]{.idx} denir, bunun tümleyenine de [tek karşı delik]{.idx} denir. @def:vcol-perfect tanımından sonraki gözlem ve mükemmel çizge teoremi gereğince mükemmel bir çizge bunların hiçbirini içermez.

::: theorem thm:vcol-strong-perfect (Güçlü mükemmel çizge teoremi) {lean="none: the strong perfect graph theorem is not in Mathlib; its proof has about 150 pages"}
Bir çizge ancak ve ancak hiçbir tek delik (uzunluğu tek sayı olan delik) ve hiçbir tek karşı delik içermiyorsa mükemmeldir.
:::

M. Chudnovsky, N. Robertson, P. Seymour ve R. Thomas bunu 2006'da, 179 sayfalık bir makalede ispatladı [@chudnovsky2006].

::: check chk:vcol-perfect
1. $W_5$ tekerlek çizgesi mükemmel mi? Dış döngüsünde altı köşe bulunan $W_6$ mükemmel mi?
2. Bir ağacın hangi köşeleri simpleksel köşedir? Bir ağacın mükemmel bir eleme sıralamasını tarif edin.
3. Her köşesi simpleksel olan bir çizgenin tam çizgelerin ayrık birleşimi olduğunu gösterin.
:::
