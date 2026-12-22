---
title: "İki parçalı çizgeleri gömme"
source: content/D4-probabilistic-method/06-dependent-random-choice/05-drch-embedding.md
source_hash: "0cbccaa4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, seyrek iki parçalı bir çizgenin bir kopyasını @thm:drch-lemma teoreminin $U$ kümesinin yardımıyla bulur. Dönüşüm açgözlüdür: $H$'nin bir parçası $U$'nun içine herhangi bir biçimde gider, öteki parçası da birer birer, ortak komşulukların içine gider.

::: lemma lem:drch-embedding (Zengin bir kümenin içine gömme) {lean="none: a greedy embedding of a bipartite graph; the proof is long"}
$H$, $\lvert A \rvert = a$ ve $\lvert B \rvert = b$ olan $A$ ve $B$ parçalarıyla [[bipartite-graph|iki parçalı bir çizge]] olsun ve $r \ge 1$ olsun. $B$'nin her köşesinin en çok $r$ komşusu olduğunu varsayalım. $G$, $\lvert U \rvert \ge \max(a, r)$ olan ve herhangi $r$ köşesinin en az $a + b$ ortak komşusu olan bir $U$ köşe kümesi bulunan bir çizge olsun. O zaman $G$, $H$'yi içerir.
:::

::: proof
$V(H)$'den $V(G)$'ye, $H$'nin her ayrıtını $G$'nin bir ayrıtına gönderen birebir bir $f$ dönüşümü kuruyoruz. $\lvert U \rvert \ge a$ olduğundan $A$'yı herhangi bir birebir dönüşümle $U$'nun içine gönderebiliriz. $B$'yi $b_1, \dots, b_b$ olarak sıralayın ve bu köşeleri bu sırayla gönderin.

$j$ adımında $S = f(N(b_j))$, yani $b_j$'nin komşularının görüntülerinin kümesi olsun. O zaman $S \subseteq U$ ve $\lvert S \rvert \le r$ olur. $\lvert U \rvert \ge r$ olduğundan $S$ kümesi, $U$'nun $r$ köşeli bir $R$ alt kümesinin içindedir. $R$'nin her ortak komşusu $S$'nin de bir ortak komşusudur, bu yüzden $\lvert N(S) \rvert \ge \lvert N(R) \rvert \ge a + b$ olur. Şimdiye kadar $a + j - 1 < a + b$ köşe kullanılmıştır. Demek ki $N(S)$'nin kullanılmamış bir $w$ köşesi vardır ve $f(b_j) = w$ koyarız.

Her adım kullanılmamış bir köşe aldığından $f$ dönüşümü birebirdir. $H$'nin her ayrıtı bir $b_j$'yi bir $x \in A$ köşesiyle birleştirir. O zaman $f(x) \in S$ ve $f(b_j) \in N(S)$'dir, bu yüzden $f(x) f(b_j)$, $G$'nin bir ayrıtıdır.
:::

$b_j$'nin komşusu yoksa $S = \emptyset$ ve $N(S) = V(G)$'dir. İspat yine işler: $U$'nun $r$ köşesinin $a + b$ ortak komşusu vardır, dolayısıyla $G$'nin en az $a + b$ köşesi vardır. $\lvert U \rvert \ge r$ koşulu gereklidir: @pit:drch-small-u gereğince, $r$'den az köşeli bir küme bu özelliği boş yere sağlar ve o zaman $S$'nin ortak komşusu bulunmayabilir.

@fig:drch-embedding, lemmayı 6-döngü için gösterir. Burada $a = b = 3$ ve $r = 2$'dir, bu yüzden $U$'nun her ikilisinin $6$ ortak komşusu olması gerekir.

::: figure fig:drch-embedding {fig=d4-drch-embedding width=1}
(a) $A = \{a_1, a_2, a_3\}$ ve $B = \{b_1, b_2, b_3\}$ ile iki parçalı bir çizge olarak $H$ 6-döngüsü. (b) Bir $U = \{u_1, u_2, u_3\}$ kümesi ve alt sırada, soldan sağa, $w_1, \dots, w_8$ olmak üzere 8 köşesi daha olan, $U$'nun her ikilisinin tam olarak 6 ortak komşusu bulunan bir çizge. Dönüşüm $a_i$'yi $u_i$'ye, $b_1, b_2, b_3$'ü de komşularının görüntülerinin kullanılmamış ilk ortak komşuları olan $w_1, w_2, w_3$'e gönderir.
:::

## Program olarak gömme

İspat bir algoritmadır. Arama gerektirmez, çünkü kullanılmamış bir ortak komşunun her seçimi işe yarar.

::: algorithm alg:drch-embed (Açgözlü gömme)
1. $A$'nın $i$ numaralı köşesini $U$'nun $i$ numaralı köşesine gönderin ve bu köşeleri kullanılmış olarak işaretleyin
2. $B$'nin her $b_j$ köşesi için, sırayla: $S$, $b_j$'nin komşularının görüntülerinin kümesi olsun
3. $b_j$'yi $N(S)$'nin kullanılmamış ilk köşesine gönderin ve onu kullanılmış olarak işaretleyin; böyle bir köşe yoksa başarısızlık bildirin
4. dönüşümü döndürün
:::

`examples/D4/dependent` içindeki `Embed` fonksiyonu bu adımları izler. $H$ çizgesi, $a$ ile ve `hb[j]`'nin, $B$'nin $j$ numaralı köşesinin $A$'daki komşularını tuttuğu bir `hb` listesiyle verilir.

```go file=examples/D4/dependent/dependent.go region=embed
used := make([]bool, g.N)
f = make([]int, a+len(hb))
for i := 0; i < a; i++ {
    f[i] = u[i]
    used[u[i]] = true
}
s := []int{}
for j, nb := range hb {
    s = s[:0]
    for _, i := range nb {
        s = append(s, f[i])
    }
    found := false
    for _, w := range g.CommonNeighbors(s) {
        if !used[w] {
            f[a+j], used[w], found = w, true, true
            break
        }
    }
    if !found {
        return nil, false
    }
}
```

Testler, $G(60, 0.7)$ (tohum 3) üzerinde $K_{3,3}$, $Q_3$ ve $K_5$'in 1-altbölüntüsü için önce `Choose`, sonra `Embed` fonksiyonunu çalıştırır ve her dönüşümün birebir olduğunu ve ayrıtları ayrıtlara gönderdiğini kontrol eder. Son bir test, $K_{2,2}$ ve tek bir ortak komşusu olan bir $U$ ikilisi için `Embed` fonksiyonunun başarısızlık bildirdiğini kontrol eder.

İspat $a + b$ ortak komşudan biraz azını kullanır. $j$ adımında yalnızca $a + j - 1$ köşe kullanılmıştır ve $S$'nin bunların arasındaki köşeleri $S$'nin ortak komşuları değildir. @exr:drch-embedding-tight, $a + b - 1$ ortak komşunun yeterli olduğunu gösterir.

::: check chk:drch-embedding
1. @lem:drch-embedding lemmasının ispatı, $\lvert U \rvert \ge r$ olmasını nerede kullanır?
2. $G$'nin hangi köşeleri $b_j$'nin görüntüsü olabilir ve $f$'nin $A$ üzerindeki seçimi neden serbesttir?
3. @fig:drch-embedding içinde $b_3$ neden $w_2$'ye değil de $w_3$'e gönderilir?
:::
