---
title: Çekirdekler ve yarı çekirdekler
source: content/D3-graph-theory/09-directed-graphs/07-dig-kernels.md
source_hash: "d1da09d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7, çizgeleri listelerden boyamak için çekirdekleri kullandı. Hatırlayın (@def:lcol-kernel): bir $D$ yönlü çizgesinin çekirdeği, dışındaki her köşeden $K$'ye giden bir yay bulunan bir bağımsız $K$ kümesidir. Çekirdeği olmayan yönlü çizgeler de vardır: uzunluğu 3 olan yönlü döngünün çekirdeği yoktur. Bu kısım yönlü döngüsüz çizgelerde çekirdekleri bulur ve çekirdeğin daha zayıf bir biçiminin her zaman var olduğunu ispatlar.

## Döngüsüz çizgelerin çekirdekleri

Bir $K$ kümesi ancak ve ancak her $v$ köşesi şu kuralı sağlıyorsa bir çekirdektir:
$$ v \in K \iff \text{hiçbir yay } v \text{ köşesinden şu kümeye gitmez: } K . $$ {#eq:dig-kernel-rule}
Gerçekten de soldan sağa yön $K$'nin bağımsız olduğunu, öbür yön ise $K$'nin dışındaki her köşeden $K$'ye bir yay gittiğini söyler.

::: proposition prop:dig-acyclic-kernel (Döngüsüz çizgelerin tek bir çekirdeği vardır) {lean="none: the Digraph library of Mathlib has no kernels and no cycles"}
Her yönlü döngüsüz çizgenin tek bir çekirdeği vardır.
:::

::: proof
@thm:dig-topological-order ile bir $v_1, \dots, v_n$ topolojik sırası alalım. Böylece $v_i$ köşesinden çıkan her yay daha sonraki bir köşede biter. $v_n, v_{n-1}, \dots, v_1$ köşelerine sırayla @eq:dig-kernel-rule ile karar verelim. $v_i$ köşesine geldiğimizde $v_i$'den çıkan yayların bütün başları için karar verilmiştir, bu yüzden kural $v_i \in K$ olup olmadığını belirler. Bu yolla kurulan küme kuralı her köşede sağlar, dolayısıyla bir çekirdektir. Her çekirdek kuralı sağlar, bu yüzden aynı yolla kurulur ve çekirdek tektir.
:::

Özellikle her kuyu çekirdeğin içindedir. `examples/D3/digraph` içindeki `AcyclicKernel` fonksiyonu ispatı izler. M. Richardson 1953'te varlık kısmını çok daha geniş bir sınıfa genişletti [@richardson1953]. Teoremini ispatsız veriyoruz. @exr:dig-richardson-strong alıştırması güçlü bağlantılı bir çizgenin durumunu ispatlar.

::: theorem thm:dig-richardson (Richardson teoremi) {lean="none: Richardson's theorem is not in Mathlib; the proof is long"}
Uzunluğu tek sayı olan yönlü döngüsü olmayan her yönlü çizgenin bir çekirdeği vardır.
:::

Uzunluğu 3 olan yönlü döngü, uzunluğu tek sayı olan döngülerin dışarıda bırakılması gerektiğini gösterir. Bir turnuvada çekirdek, diğer bütün köşelerin yendiği tek bir köşedir, bu yüzden çoğu turnuvanın çekirdeği yoktur.

## Yarı çekirdekler

Çekirdek, dışındaki her köşenin $K$'ye tek bir adımda ulaşmasını ister. İki adıma izin verirsek her yönlü çizgede böyle bir küme vardır. V. Chvátal ve L. Lovász bunu bir sayfalık bir makalede ispatladı [@chvatal1974].

::: definition def:dig-semi-kernel (Yarı çekirdek)
Bir $D$ yönlü çizgesinde, dışındaki her köşenin $S$'ye uzunluğu en çok 2 olan bir yönlü yolla ulaştığı bağımsız bir $S$ kümesine **yarı çekirdek** (semi-kernel) denir.
:::

::: lean def:dig-semi-kernel
:::

Her çekirdek bir yarı çekirdektir. Chvátal ve Lovász yayları ters yönde kullandı: yollar $S$'den öbür köşelere gidiyordu. İki biçim aynı teoremdir; biri $D$'ye, öbürü bütün yayları ters çevrilmiş $D$'ye uygulanır.

::: theorem thm:dig-semi-kernel (Chvátal ve Lovász) {lean="none: Mathlib has no semi-kernels; the proof is long"}
Her yönlü çizgenin bir yarı çekirdeği vardır.
:::

::: proof
Köşe sayısı üzerinden tümevarım kullanırız. Boş çizgenin yarı çekirdeği boş kümedir. $D$'nin bir $x$ köşesi olsun. $D'$, $D$'den $x$ köşesi ve $ux$ yayı olan her $u$ köşesi çıkarılarak elde edilen çizge olsun. Tümevarımla $D'$'nin bir $S'$ yarı çekirdeği vardır. İki durum ortaya çıkar.

Durum 1: $x$'ten $S'$'ye hiçbir yay gitmez. $S = S' \cup \{x\}$ olsun. $S'$'den $x$'e giden yay yoktur, çünkü $x$'e giden yayların kuyruk köşeleri $D'$'de değildir. Bu yüzden $S$ bağımsızdır. $D'$'nin bir köşesi $S'$'ye en çok iki adımda ulaşır, çıkarılmış bir $u$ köşesinin ise $S$'ye giden $ux$ yayı vardır.

Durum 2: $x$'ten $S'$ içindeki bir $y$ köşesine bir yay gider. $S = S'$ olsun. O zaman $x$, $S$'ye bir adımda ulaşır. Çıkarılmış her $u$ köşesi ise $u \to x \to y$ boyunca iki adımda ulaşır. $D'$'nin köşeleri $S'$'ye daha önceki gibi ulaşır.

Her iki durumda da $S$, $D$'nin bir yarı çekirdeğidir.
:::

Tümevarım bir algoritmadır. Kalan en küçük $x$ köşesini alın, $x$ köşesini ve $x$'e giden yayların kuyruk köşelerini çıkarın, işlemi yineleyin. Sonra alınan köşelere sonuncudan başlayarak karar verin: $x$, $S$'ye giden bir yayı yoksa $S$'ye katılır. Bu, `examples/D3/digraph` içindeki `SemiKernel` fonksiyonudur:

```go file=examples/D3/digraph/digraph.go region=semikernel
gone := make([]bool, n)
var taken []int
for x := range n {
    if gone[x] {
        continue
    }
    taken = append(taken, x)
    gone[x] = true
    for _, u := range into[x] { // the vertices with an arc into x
        gone[u] = true
    }
}
in := make([]bool, n)
for i := len(taken) - 1; i >= 0; i-- {
    x := taken[i]
    // x joins S unless x has an arc into S; no arc of S enters x, since those tails were removed with x
    in[x] = !slices.ContainsFunc(out[x], func(w int) bool { return in[w] })
}
```

Bir turnuvada bağımsız bir kümenin tek köşesi vardır. Yani yarı çekirdek, diğer bütün köşelerin en çok iki adımda ulaştığı bir $w$ köşesidir. Bütün yayları ters çevirirseniz $w$, diğer bütün köşelere en çok iki adımda ulaşan bir köşe, yani bir kral olur. Böylece @thm:dig-semi-kernel, her turnuvanın bir kralı olduğunun ikinci bir ispatını verir, ama hangi köşe olduğunu söylemez.

::: check chk:dig-kernels
1. $1 \to 2 \to 3 \to 4 \to 5$ yönlü yolunun çekirdeğini bulun.
2. $1 \to 2 \to 3 \to 1$ yönlü döngüsünün bir yarı çekirdeğini bulun. Tek midir?
3. Bir yönlü döngüsüz çizgenin köşesi varsa çekirdeği neden boş olmaz?
:::
