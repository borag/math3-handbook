---
title: "Yine iki taraf"
source: content/C7-combinatorial-optimization/06-matching-polytope/02-mpol-bipartite.md
source_hash: "87fca6ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç aşçı bir günde üç işi paylaşıyor. Matrisin $i$ numaralı satırı, $i$ numaralı aşçının her işe günün ne kadarını ayırdığını söyler:
$$ A = \frac16 \begin{pmatrix} 3 & 2 & 1 \\ 0 & 4 & 2 \\ 3 & 0 & 3 \end{pmatrix} . $$ {#eq:mpol-cooks}
Her satırın toplamı 1'dir, yani her aşçı bütün gün çalışır. Her sütunun toplamı 1'dir, yani her işte bütün gün çalışılır. Her an her aşçının bir işinin ve her işin bir aşçısının olduğu bir plan var mı? Okumayı sürdürmeden önce onu günün altıda birleriyle bulmaya çalışın.

Plan her an bir permütasyondur: $i$ numaralı aşçıya $\pi(i)$ işini verir. 2 numaralı aşçı hiçbir zaman 1 numaralı işi, 3 numaralı aşçı da hiçbir zaman 2 numaralı işi yapmaz. Bu yüzden yalnızca üç permütasyon mümkündür. $P_1$ matrisinin birleri 11, 22, 33 yerlerinde, $P_2$'ninkiler 12, 23, 31 yerlerinde, $P_3$'ünküler 13, 22, 31 yerlerindedir. 11 yerindeki $\frac36$ elemanı yalnızca $P_1$'de, 12'deki $\frac26$ elemanı yalnızca $P_2$'de, 13'teki $\frac16$ elemanı yalnızca $P_3$'te geçer. Demek ki tek aday $A = \frac12 P_1 + \frac13 P_2 + \frac16 P_3$'tür ve bu dokuz yerin hepsinde doğrudur. Aşçılar günün yarısında $P_1$'i, üçte birinde $P_2$'yi ve altıda birinde $P_3$'ü izler. @fig:mpol-birkhoff toplamı gösteriyor.

::: figure fig:mpol-birkhoff {fig=c7-mpol-birkhoff width=0.95}
1/2, 1/3 ve 1/6 ağırlıklı üç permütasyon matrisinin toplamı olarak aşçıların matrisi. Dolu bir kare, 1 olan bir elemandır. Solda karelerin büyüklüğü elemanların büyüklüğüdür.
:::

## Çift stokastik matrisler

::: definition def:mpol-doubly-stochastic (Çift stokastik matris)
Elemanları gerçek sayı olan bir kare matrisin hiçbir elemanı negatif değilse ve her satırının ve her sütununun toplamı 1 ise ona **çift stokastik matris** (doubly stochastic matrix) denir.
:::

Bir permütasyon matrisi, elemanları 0 ve 1 olan bir çift stokastik matristir. Çift stokastik matrislerin bir karışımı yine çift stokastiktir. D1, @exr:match-birkhoff alıştırmasında, Hall teoremiyle, başka hiçbir şeyin ortaya çıkmadığını ispatlar. Burada yalnızca sıkı kısıtları sayan bir ispat var.

::: theorem thm:mpol-birkhoff (Birkhoff ve von Neumann) {lean="none: Mathlib has it as extremePoints_doublyStochastic; an exercise of this chapter uses it"}
$n \ge 1$ olsun. $n \times n$ çift stokastik matrislerin $D_n$ kümesi, $n!$ permütasyon matrisinin dışbükey örtüsüdür ve bunlar onun köşeleridir.
:::

::: proof
$D_n$ kümesi $\mathbb{R}^{n \times n}$'de bir çokyüzlüdür. Elemanları 0 ile 1 arasında olan bütün matrislerin küpünün içindedir ve tam sayı noktaları permütasyon matrisleridir. @cor:pldy-right-system gereğince $D_n$'nin her köşesinin tam sayılı bir matris olduğunu göstermek yeter. $n$ üzerinden tümevarım kullanırız. $n = 1$ için tek matris $(1)$'dir.

$n \ge 2$ ve $A$ bir köşe olsun. @prop:cvxs-extreme-active gereğince $A$'da sıkı olan $n^2$ doğrusal bağımsız kısıt vardır. Satırların ve sütunların $2n$ denkleminin rankı en çok $2n - 1$'dir, çünkü satır denklemlerinin toplamı sütun denklemlerinin toplamına eşittir. Demek ki sıkı kısıtların en az $n^2 - 2n + 1$ tanesi $a_{ij} = 0$ biçimindedir. O hâlde $A$'nın en çok $2n - 1$ pozitif elemanı vardır.

$n$ satırın her birinin pozitif bir elemanı vardır. Her satırın iki tane olsaydı en az $2n$ tane olurdu. Demek ki bir $i$ satırının yalnızca bir pozitif $a_{ij}$ elemanı vardır ve bu 1'dir. $j$ sütununun geri kalanı 0'dır. $i$ satırını ve $j$ sütununu silin. Geriye bir $A'$ çift stokastik matrisi kalır. Bu, $D_{n-1}$'in bir köşesidir. Çünkü $A'$ oradaki başka iki matrisin orta noktası olsaydı satırı ve sütunu ikisine de geri koyabilirdik ve $A$ bir köşe olmazdı. Tümevarımla $A'$ tam sayılı bir matristir, dolayısıyla $A$ da öyledir.
:::

Bu, **Birkhoff-von Neumann teoremi** (Birkhoff-von Neumann theorem) adını taşır. Bir algoritma da verir. Program, bütün yerlerinde pozitif eleman bulunan bir $\pi$ permütasyonu bulur. Permütasyon matrisini, ağırlığı bu elemanların en küçüğü olmak üzere çıkarır ve kalanla bunu yineler.

```go file=examples/C7/matchpoly/birkhoff.go region=decompose
for rest := big.NewRat(1, 1); rest.Sign() > 0; { // rest is the sum of each row of left
    col := positive(left)
    w := new(big.Rat).Set(rest)
    for i, j := range col {
        if left[i][j].Cmp(w) < 0 {
            w.Set(left[i][j])
        }
    }
    for i, j := range col { // at least one entry becomes 0
        left[i][j].Sub(left[i][j], w)
    }
    rest.Sub(rest, w)
    terms = append(terms, Term{w, col})
}
```

Neden işe yarar? Birkaç turdan sonra `left` matrisinin bütün satır ve sütunlarının toplamı aynı `rest` sayısıdır. `rest` pozitifse `left` bölü `rest` çift stokastiktir. Teorem gereğince o, permütasyon matrislerinin bir karışımıdır ve bu karışımda ağırlığı pozitif olan her birinin bütün birleri pozitif elemanlardadır. Demek ki `positive` bir permütasyon bulur. Bu, iki parçalı bir çizgede bir mükemmel eşlemedir ve artırıcı yollar onu $O(n^3)$ adımda bulur. Her tur en az bir elemanı 0 yapar, sonuncusu $n$ elemanı 0 yapar. Demek ki en çok $n^2 - n + 1$ tur ve toplam $O(n^5)$ adım vardır. Gerçekte $(n-1)^2 + 1$ matris her zaman yeter (@exr:mpol-birkhoff-count).

::: pitfall pit:mpol-unique (Karışım tek değildir)
Bütün elemanları $\frac13$ olan $3 \times 3$ matris; $\operatorname{id}$, $1 \to 2 \to 3 \to 1$ ve $1 \to 3 \to 2 \to 1$ döndürmelerinin $\frac13$ ağırlıklı karışımıdır. Aynı zamanda iki sayının yerini değiştiren üç permütasyonun karışımıdır. Demek ki bir plan, tablosuyla belirlenmez.
:::

## İki parçalı bir çizgenin eşlemeleri

Bir permütasyon matrisi, bir tarafında satırlar, öbür tarafında sütunlar olan tam iki parçalı çizgenin bir mükemmel eşlemesidir. Demek ki teorem bu çizgenin mükemmel eşleme politopunu hiçbir tek pariteli kesim olmadan betimler. Aynısı her iki parçalı çizge için ve mükemmel olmayan eşlemeler için de doğrudur.

::: definition def:mpol-matching (Eşleme politopu) {lean="none: Mathlib has matchings of simple graphs, but not the hull of their incidence vectors"}
Bir $G = (V, E)$ çizgesinin bütün eşlemelerinin geliş vektörlerinin $\mathbb{R}^E$'deki dışbükey örtüsüne $G$'nin **eşleme politopu** (matching polytope) denir. Onu $\operatorname{M}(G)$ ile gösteririz.
:::

Boş küme bir eşlemedir, bu yüzden $\operatorname{M}(G)$ her zaman 0 noktasını içerir.

::: theorem thm:mpol-bipartite (İki parçalı bir çizgenin eşlemeleri) {lean="none: Mathlib has the case of doubly stochastic matrices only"}
$G = (V, E)$ iki parçalı bir çizge olsun. O zaman
$$ \operatorname{M}(G) = \{ x \in \mathbb{R}^E : x \ge 0, \ x(\delta(v)) \le 1 \text{, her köşe için: } v \in V \} , $$
$$ \operatorname{PM}(G) = \{ x \in \mathbb{R}^E : x \ge 0, \ x(\delta(v)) = 1 \text{, her köşe için: } v \in V \} . $$
:::

::: proof
$Q$ sağ taraftaki ilk küme olsun. Her ayrıtın bir ucu vardır, bu yüzden $Q$ üzerinde $0 \le x_e \le 1$'dir ve $Q$ sınırlıdır. Tam sayı noktaları eşlemelerin geliş vektörleridir. $Q$'nun her $x$ köşesinin bir tam sayı noktası olduğunu gösteriyoruz. O zaman @cor:pldy-right-system ilk iddiayı verir.

$F$, $0 < x_e < 1$ olan ayrıtların kümesi olsun ve $F$'nin boş olmadığını varsayın.

*Bir döngü.* $F$'nin bir döngü içerdiğini varsayın. Uzunluğu çifttir, çünkü $G$ iki parçalıdır. (İki paralel ayrıt, uzunluğu 2 olan bir döngüdür.) Döngüdeki değerlere sırayla $\varepsilon$ ve $-\varepsilon$ ekleyin. Hiçbir $x(\delta(v))$ toplamı değişmez. Küçük $\varepsilon > 0$ için yeni nokta $Q$'dadır, $-\varepsilon$ ile elde ettiğimiz nokta da öyle. $x$ noktası ikisinin orta noktasıdır, bu yüzden $Q$'nun köşesi değildir.

*Bir yol.* $F$ hiç döngü içermiyorsa $F$'de bir en uzun yol alın. Ucu $u$'nun $F$'nin yalnızca bir ayrıtı vardır, çünkü öyle olmasaydı yol daha uzun olabilirdi ya da bir döngü olurdu. $u$'daki öbür ayrıtların değeri 0 ya da 1'dir. 1 değeri olamaz, çünkü $u$'daki toplam en çok 1'dir. Demek ki $x(\delta(u)) < 1$'dir. Aynısı öbür uçta da geçerlidir. Yol boyunca sırayla $\varepsilon$ ve $-\varepsilon$ ekleyin. İç köşelerdeki toplamlar değişmez ve iki uçta yer vardır. $x$ yine $Q$'nun iki noktasının orta noktasıdır ve $Q$'nun köşesi değildir.

Demek ki $F$ boştur ve $x$ bir tam sayı noktasıdır.

İkinci iddia için $x \ge 0$ denklemleri sağlasın. İlk iddia gereğince $x$ eşlemelerin bir karışımıdır. Her $v$ köşesi için $x(\delta(v)) = 1$ toplamı, $\lvert M \cap \delta(v) \rvert \le 1$ sayılarının ortalamasıdır. Demek ki ağırlığı pozitif olan her eşleme $v$'yi örter ve mükemmeldir.
:::

@def:pldy-integral-polyhedron diliyle iki çokyüzlü de tam sayılıdır. Köşe sayısı tek olan bir $U$ kümesinin bir tarafta öbüründen daha çok köşesi vardır ve denklemler, aradaki farkı zaten kesimi geçmeye zorlar.

## Dualiteden Kőnig teoremi

D1, iki parçalı bir çizgede bir eşlemenin en büyük büyüklüğünün, bir köşe örtüsünün en küçük büyüklüğü olduğunu ispatlar (@thm:konig). Doğrusal programlama başka bir ispat verir. $\nu$, bir eşlemenin en büyük büyüklüğü olsun. @thm:mpol-bipartite ve @prop:pldy-linear-over-hull gereğince bu, $\sum_e x_e$'nin, $x(\delta(v)) \le 1$ olan $x \ge 0$ üzerindeki maksimumudur. @prop:pldy-duality gereğince aynı zamanda şu dual programın minimumudur:
$$ \min \sum_{v \in V} y_v \quad \text{kısıtlar:} \quad y \ge 0, \quad y_u + y_v \ge 1 \text{, her ayrıt için: } uv . $$ {#eq:mpol-cover-program}
Bir köşe örtüsü, elemanları 0 ve 1 olan bir çözümdür. Bu türden bir optimal çözüm var mı? Bir optimal $y$ alın ve $A$ ile $B$ çizgenin iki tarafı olsun. Bir $0 < \theta \le 1$ eşiği seçin ve şöyle koyun:
$$ C_\theta = \{a \in A : y_a \ge \theta\} \cup \{b \in B : y_b > 1 - \theta\} . $$
Bu bir köşe örtüsüdür: $ab$, $y_a < \theta$ olan bir ayrıtsa $y_b \ge 1 - y_a > 1 - \theta$ olur. Büyüklüğü nedir? $\theta$'yı 0'dan 1'e kadar olan aralıktan rastgele çekin. $a$ köşesi $\min(y_a, 1)$ olasılığıyla, $b$ de $\min(y_b, 1)$ olasılığıyla $C_\theta$'dadır. Demek ki $C_\theta$'nın beklenen büyüklüğü en çok $\sum_v y_v = \nu$'dür. En az bir $C_\theta$'nın büyüklüğü en çok bu kadardır. Hiçbir örtünün köşe sayısı $\nu$'den az değildir, çünkü bir en büyük eşlemenin her ayrıtının kendi köşesine ihtiyacı vardır. Demek ki iki sayı eşittir.

::: check chk:mpol-bipartite
1. Satırları $(\frac12, \frac12)$ ve $(\frac12, \frac12)$ olan matris iki matrisin bir karışımıdır. Hangilerinin? Karışım tek midir?
2. İspattaki sayıma göre $D_4$'ün $4 \times 4$ bir köşesinde $a_{ij} = 0$ biçiminde en az kaç sıkı kısıt vardır? Gerçekte kaç tane vardır?
3. Bir yolun üç ayrıtı 12, 23, 34. Eşleme politopunun bütün köşelerini bulun.
4. Dört köşeli bir döngüde $y = (\frac12, \frac12, \frac12, \frac12)$ alın. Hangi $C_\theta$ örtüleri ortaya çıkar?
:::
