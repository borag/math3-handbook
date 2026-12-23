---
title: Polinom zamanlı indirgemeler
source: content/D12-algorithms/11-np-reductions/04-npc-reductions.md
source_hash: "623d2aa1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## İndirgemeler

Bir indirgeme, bir problemi başka bir problemin algoritmasıyla çözer. Bölüm 9, iki parçalı eşlemeyi en büyük akışa indirgedi. Bu bölüm indirgemenin en basit biçimini kullanır: cevabı koruyan bir örnek çevirisi.

::: definition def:npc-reduction (Polinom zamanlı indirgeme)
Bir makinenin polinom zamanda hesapladığı ve her $x$ için şu koşulu sağlayan bir $f: \{0, 1\}^* \to \{0, 1\}^*$ fonksiyonuna, $A$ karar probleminden $B$ karar problemine bir **polinom zamanlı indirgeme** (polynomial-time reduction) denir:
$$
x \in A \iff f(x) \in B .
$$
Böyle bir fonksiyon varsa $A \le_p B$ yazılır.
:::

::: lean def:npc-reduction
:::

@fig:npc-reduction tanımı çizer. $f$'nin bir indirgeme olduğunu ispatlamak için üç şey gösterilmelidir: $f$ polinom zaman alır, evet örneği evet örneğine gider ve hayır örneği hayır örneğine gider. Sonuncusu çoğu zaman karşıt tersi biçiminde gösterilir: $f(x) \in B$ ise $x \in A$ olur. İndirgemenin $x \in A$ olup olmadığını bilmesi gerekmez. İndirgeme yalnızca $f(x)$'i kurar.

::: figure fig:npc-reduction {fig=d12-npc-reduction width=0.85}
$A$'dan $B$'ye bir $f$ indirgemesi. $A$'nın her evet örneğini $B$'nin bir evet örneğine (gölgeli) ve her hayır örneğini bir hayır örneğine gönderir. Birebir ya da örten olmayabilir.
:::

$A \le_p B$, $A$'nın bir polinom farkıyla $B$'den daha zor olmadığını söyler. Aşağıdaki iki kural bunu kesinleştirir.

::: theorem thm:npc-reduction-transitive (İndirgemelerin bileşkesi) {lean="none: the proof composes two machines, and Mathlib has no composition of machines with several stacks"}
$A \le_p B$ ve $B \le_p C$ ise $A \le_p C$ olur.
:::

::: proof
$f$ ve $g$ indirgemeler olsun. Uzunluğu $n$ olan girdilerde en çok $p(n)$ ve $q(n)$ adımda hesaplansınlar. Burada $p$ ve $q$ negatif olmayan katsayılı polinomlardır. Bir makine her adımda en çok bir simge yazar, bu yüzden $|f(x)| \le |x| + p(|x|)$ olur. $g(f(x))$'i, önce birinci makineyi sonra ikinci makineyi çalıştırarak hesaplayın. Bu en çok $p(n) + q(n + p(n))$ adım alır ve bu, $n = |x|$'e göre bir polinomdur. Ayrıca $x \in A \iff f(x) \in B \iff g(f(x)) \in C$ olur.
:::

::: proposition prop:npc-p-closed (P ve NP indirgemeler altında kapalıdır) {lean="none: the proof composes two machines, and Mathlib has no composition of machines with several stacks"}
$A \le_p B$ olsun. $B \in \mathrm{P}$ ise $A \in \mathrm{P}$ olur. $B \in \mathrm{NP}$ ise $A \in \mathrm{NP}$ olur.
:::

::: proof
$f$ indirgeme olsun. Bir makine $B$'ye polinom zamanda karar veriyorsa, $f(x)$'i hesaplayıp o makineyi onun üzerinde çalıştırmak $A$'ya karar verir. Zaman sınırı @thm:npc-reduction-transitive ispatındaki gibidir. $V$ ve $p$, $B$ için bir doğrulayıcı oluşturuyorsa $V'(x, y) = V(f(x), y)$ olsun. Polinom $p'(n) = p(n + r(n))$ olsun. Burada $r$, $f$'nin zamanını sınırlar ve iki polinomun da katsayıları negatif değildir. O zaman $x \in A$, ancak ve ancak $f(x) \in B$ ise doğrudur; $f(x) \in B$ de ancak ve ancak $|y| \le p(|f(x)|) \le p'(|x|)$ olan ve $V(f(x), y) = 1$ sağlayan bir $y$ varsa doğrudur.
:::

Yani $A \le_p B$ ise ve $A$, P'de değilse $B$ de P'de değildir. İndirgemeler zorluğu ileriye, algoritmaları geriye taşır.

## Bağımsız kümeler, klikler ve örtüler

İlk indirgemeler D1'den gelir. $G$'de bir $S$ köşe kümesi, köşelerinden hiçbir ikisi komşu değilse bağımsızdır. $\overline G$ tümleyeninde iki farklı köşe, ancak ve ancak $G$'de komşu değillerse komşudur (@def:complement-graph). Yani $S$, ancak ve ancak $\overline G$'nin bir kliği ise $G$'de bağımsızdır.

::: proposition prop:npc-independent-clique (Bağımsız küme ve klik)
$(G, k) \mapsto (\overline G, k)$ dönüşümü, INDEPENDENT-SET'ten CLIQUE'e ve ayrıca CLIQUE'ten INDEPENDENT-SET'e bir polinom zamanlı indirgemedir.
:::

::: proof
Yukarıdaki gözleme göre $G$'nin $k$ köşeli bir bağımsız kümesi, ancak ve ancak $\overline G$'nin $k$ köşeli bir kliği varsa vardır. Tümleyenin tümleyeni $G$'dir, bu yüzden roller değiştirilince aynısı geçerlidir. Komşuluk matrisinin köşegen dışındaki elemanlarını tersine çevirmek $O(n^2)$ adım alır.
:::

::: lean prop:npc-independent-clique
:::

@fig:npc-complement bir örnek gösterir. Go fonksiyonu tek satırdır.

::: figure fig:npc-complement {fig=d12-npc-complement width=0.8}
Solda: bir $G$ çizgesi, bir kirişli 6-döngü ve $\{0, 2, 4\}$ bağımsız kümesi. Sağda: $\overline G$ tümleyeni, aynı küme burada bir üçgendir. İkisi de türünün en büyüğüdür ve büyüklükleri 3'tür.
:::

```go file=examples/D12/np/reduce.go region=reduce-independent-clique
return g.Complement(), k
```

$G$'nin bir [[vertex-cover|köşe örtüsü]], her ayrıtın en az bir ucunu içeren bir $C$ köşe kümesidir (@def:vertex-cover). VERTEX-COVER, $G$'nin en çok $k$ köşeli bir köşe örtüsü olduğu $(G, k)$ ikililerinin kümesi olsun.

::: proposition prop:npc-cover-independent (Köşe örtüsü ve bağımsız küme)
$G$'nin bir $S$ köşe kümesi, ancak ve ancak $V \setminus S$ bir köşe örtüsü ise bağımsızdır. Yani $(G, k) \mapsto (G, n - k)$ dönüşümü, INDEPENDENT-SET'ten VERTEX-COVER'a ve ters yönde de bir polinom zamanlı indirgemedir. Burada $n$ köşe sayısıdır.
:::

::: proof
$S$, ancak ve ancak hiçbir ayrıtın iki ucu da $S$'de değilse, yani her ayrıtın en az bir ucu $V \setminus S$'de ise bağımsızdır. Böylece $G$'nin $k$ köşeli bir bağımsız kümesi, ancak ve ancak $n - k$ köşeli bir köşe örtüsü varsa vardır. Daha az köşeli bir örtü, köşe eklenerek büyütülebilir, bu yüzden “en çok $n - k$” aynı cevabı verir. Dönüşüm $n - k$'yi hesaplar ve $G$'yi kopyalar.
:::

::: lean prop:npc-cover-independent
:::

Testler her iki önermeyi de, bütün alt kümeler üzerinde bir arama ile, en çok 6 köşeli bütün çizgelerde kontrol eder.

## Hamilton yolları ve döngüleri

$G$'nin bir Hamilton yolu, her köşeden bir kez geçen bir yoldur. HAM-PATH, böyle bir yolu olan çizgelerin kümesi olsun. Bir yol, kapanış ayrıtı olmayan bir döngüdür, bu yüzden yeni bir köşe onu kapatabilir.

::: proposition prop:npc-path-cycle (Hamilton yolu ve döngüsü) {lean="none: the proof turns a Hamiltonian path into a cycle through the new vertex and back, and it is long"}
$n \ge 2$ köşeli bir $G$ çizgesi için $G^+$, $G$'ye $G$'nin bütün köşelerine bağlanan yeni bir $z$ köşesi eklenerek elde edilen çizge olsun. O zaman $G$'nin bir Hamilton yolu, ancak ve ancak $G^+$'nın bir Hamilton döngüsü varsa vardır. Yani HAM-PATH $\le_p$ HAM-CYCLE.
:::

::: proof
$v_1, \dots, v_n$, $G$'nin bir Hamilton yoluysa $z, v_1, \dots, v_n, z$, $G^+$'nın bir Hamilton döngüsüdür, çünkü $z$ hem $v_1$'e hem $v_n$'e komşudur. Bu döngünün $n + 1 \ge 3$ köşesi vardır. Tersine, $G^+$'nın bir Hamilton döngüsü $z$'den bir kez geçer: $\dots, v_1, z, v_n, \dots$. $z$'yi ve onun iki ayrıtını silin. Geriye kalan, $G$'nin bütün köşelerinden geçen ve yalnızca $G$'nin ayrıtlarını kullanan bir yoldur.

İndirgeme için $n \ge 2$ olduğunda $f(G) = G^+$ olsun. En çok bir köşeli bir çizgenin bir Hamilton yolu vardır: boş yol ya da tek köşe. $f$ onu sabit bir evet örneğine, yani üçgene gönderir. $G^+$'yı kurmak $O(n^2)$ adım alır.
:::

```go file=examples/D12/np/reduce.go region=reduce-path-cycle
n := len(g)
h := NewGraph(n+1, nil)
for u := 0; u < n; u++ {
    copy(h[u], g[u])
    h[u][n], h[n][u] = true, true // the new vertex n sees every vertex
}
return h
```

@fig:npc-path-cycle kurulumu gösterir. Öbür yönde, döngülerden yollara bir indirgeme de vardır ve daha çok özen ister. Bölüm 12, iki problemin de NP-tam olduğunu ispatlar. O zaman @thm:npc-complete-in-p gereğince her biri ötekine indirgenir.

::: figure fig:npc-path-cycle {fig=d12-npc-path-cycle width=0.7}
Köşeleri 0'dan 4'e kadar olan bir $G$ çizgesi. 0, 1, 2, 3, 4 Hamilton yolu vurgu renginde gösterilmiştir. 0 köşesinin tek komşusu vardır, bu yüzden $G$'nin Hamilton döngüsü yoktur. Yeni $z$ köşesi kesikli ayrıtlarla bütün köşelere bağlanır ve $z0$ ile $z4$ ayrıtları yolu $G^+$'nın bir Hamilton döngüsüne kapatır.
:::

::: check chk:npc-reductions
1. @prop:npc-independent-clique indirgemesi, $K_4$ tam çizgesi ve $k = 2$ için ne üretir? Cevap evet midir?
2. Bir çizgenin 10 köşesi vardır ve en büyük bağımsız kümesi 4 köşelidir. En küçük köşe örtüsünün büyüklüğü kaçtır?
3. Özel durum olmasa, @prop:npc-path-cycle tek köşeli bir çizge için neden bozulurdu?
:::
