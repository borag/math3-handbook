---
title: Bir ağaçta bütün en küçük kesimler
source: content/C7-combinatorial-optimization/04-flows-cuts/07-fcut-gomory-hu.md
source_hash: "27561c43"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:fcut-opening kısmında yedi ayrıtlı bir ağaç bize 28 sayının hepsini söyledi. Ama onu 28 sayıdan yaptık. Şimdi onu yedi akış hesabıyla kuruyoruz. Sayılardan fazlasını da istiyoruz: ağacın her ayrıtı bir kesim göstermelidir.

Bu kısımda ve sonrakinde $G = (V, E)$, $n \ge 2$ köşeli ve $u(e) \ge 0$ kapasiteleri olan yönsüz bir çizgedir. Paralel ayrıtlara izin verilir ve $G$'nin bağlantılı olması gerekmez. $U \subseteq V$ için $\delta(U)$, tam olarak bir ucu $U$'da olan ayrıtların kümesi olsun. Demek ki $\delta(U) = \delta(V \setminus U)$. $x$ ile $y$ *arasında bir kesim*, bunların tam olarak birini içeren bir $U$ kümesidir ve $\lambda(x, y)$ böyle bir kümenin en küçük $u(\delta(U))$ kapasitesidir.

## Kesişen iki kesim

Haritada iki kasaba grubu alın: $U = \{B, E, H\}$ ve $W = \{A, B\}$. Kapasiteleri 7 ve 18, toplamları 25'tir. Gruplar kesişir: B ikisindedir ve her birinde ötekinde olmayan bir kasaba vardır. Onların yerine $U \cap W = \{B\}$ ve $U \cup W = \{A, B, E, H\}$ alın. Kapasiteler 13 ve 6'dır ve toplam 19'a düşer. Ya da yerlerine $U \setminus W = \{E, H\}$ ve $W \setminus U = \{A\}$ alın. Kapasiteler 14 ve 9, toplam 23'tür. Toplam hiçbir zaman büyüyemez.

::: lemma lem:fcut-cut-submodular (Kesimler için iki eşitsizlik) {lean="none: exercise exr:fcut-lean-cut proves the first inequality for a finite graph with weights"}
Bütün $U, W \subseteq V$ kümeleri için
$$ u(\delta(U \cap W)) + u(\delta(U \cup W)) \le u(\delta(U)) + u(\delta(W)) , $$ {#eq:fcut-submodular}
$$ u(\delta(U \setminus W)) + u(\delta(W \setminus U)) \le u(\delta(U)) + u(\delta(W)) . $$ {#eq:fcut-posimodular}
:::

::: proof
İki küme $V$'yi dört parçaya böler: $U \cap W$, $U \setminus W$, $W \setminus U$ ve geri kalan $R$. Bir $e$ ayrıtına ve uçlarını içeren iki parçaya bakın. İki uç da aynı parçadaysa $e$ kesimlerin hiçbirinde değildir. Öbür ayrıtlar için $e$'nin @eq:fcut-submodular eşitsizliğinin her yanında kaç kez göründüğünü sayın.

| $e$'nin uçları | sağ yan | sol yan |
| --- | --- | --- |
| $U \cap W$ ve $R$ | 2 | 2 |
| $U \setminus W$ ve $W \setminus U$ | 2 | 0 |
| başka herhangi iki parça | 1 | 1 |

Örneğin $U \cap W$ ile $U \setminus W$ arasındaki bir ayrıt $\delta(W)$'de ve $\delta(U \cap W)$'dedir, dört kesimin öbür ikisinde değildir. $u(e) \ge 0$ olduğundan birinci eşitsizlik çıkar. İkincisi için $\delta(W) = \delta(V \setminus W)$ eşitliğini kullanın ve @eq:fcut-submodular eşitsizliğini $U$ ve $V \setminus W$ kümelerine uygulayın. Bunların kesişimi $U \setminus W$'dir. Birleşimleri $W \setminus U$'nun tümleyenidir ve kesimi $W \setminus U$'nunkiyle aynıdır.
:::

@fig:fcut-uncross örneği gösterir. Birinci eşitsizlik, @eq:spst-submodular eşitsizliğindeki gibi bir kümeye giren yaylar için de, ondan çıkan yaylar için de geçerlidir. İkincisi yaylar için geçerli değildir. Tek yay $z$'den $v$'ye gitsin ve $U = \{v, z\}$, $W = \{z\}$ olsun. $U$'ya ya da $W$'ye hiçbir yay girmez, ama $U \setminus W = \{v\}$ kümesine bir yay girer.

::: figure fig:fcut-uncross {fig=c7-fcut-uncross width=0.95}
Solda: kesişen iki kasaba grubu; sınırı düz çizgili ve kapasitesi 7 olan $U = \{B, E, H\}$ ile sınırı kesikli ve kapasitesi 18 olan $W = \{A, B\}$. Ortada: 13 ile $\{B\}$ kesişimi ve 6 ile $\{A, B, E, H\}$ birleşimi. Kalın çizilen AH yolu solda iki kesimde de vardır, burada hiçbirinde yoktur. Sağda: 14 ile $\{E, H\}$ ve 9 ile $\{A\}$ farkları. Burada kalın çizilen BC yolu iki kesimden de kaybolmuştur.
:::

Sonraki lemma, en küçük kesimlerin bunu nasıl kullandığını söyler. Bir en küçük kesimin içinde, öbür en küçük kesimler için her zaman yer vardır.

::: lemma lem:fcut-uncross (Kesişmeyen en küçük kesimler) {lean="none: Mathlib has no network flows; checked by the Go tests"}
$U$, $p$ ve $q$ köşeleri arasında bir en küçük kesim olsun ve $x \ne y$ olmak üzere $x, y \in U$ olsun. $W$, $x$ ile $y$ arasında bir en küçük kesim olsun ve gerekirse $W$'nin yerine tümleyenini koyun; öyle ki $W$, $p$ ve $q$'dan $U$'nun dışında olanı içermesin. O zaman $U \cap W$ de $x$ ile $y$ arasında bir en küçük kesimdir.
:::

::: proof
$p \in U$ ve $q \notin U$ olsun; demek ki $q \notin W$. O zaman $U \cup W$, $p$'yi içerir ve $q$'yu içermez. $p$ ile $q$ arasında bir kesimdir, dolayısıyla $u(\delta(U \cup W)) \ge u(\delta(U))$ olur. @eq:fcut-submodular gereğince $u(\delta(U \cap W)) \le u(\delta(W))$'dir. Ve $U \cap W$, $x$ ve $y$'den tam olarak birini içerir, çünkü $W$ öyledir ve ikisi de $U$'dadır.
:::

## Ağaç

::: definition def:fcut-gomory-hu-tree (Gomory-Hu ağacı)
Köşe kümesi $V$ olan ve şu özelliği taşıyan bir $T$ ağacına $G$'nin bir **Gomory-Hu ağacı** (Gomory-Hu tree) denir. $T$'nin her $xy$ ayrıtı için, $xy$ çıkarıldığında $T$'nin ayrıldığı iki parça, $G$'de $x$ ile $y$ arasındaki bir en küçük kesimin iki tarafıdır. $xy$'nin *etiketi* bu kesimin $\lambda(x, y)$ kapasitesidir.
:::

$x$ ve $y$ herhangi iki köşe olsun. *O zaman $\lambda(x, y)$, $T$'de $x$'ten $y$'ye giden yoldaki en küçük etikettir ve bu etiketi taşıyan ayrıt, $x$ ile $y$ arasında bir en küçük kesim gösterir*. @eq:fcut-ultra gereğince $\lambda(x, y)$ en az yoldaki en küçük etikettir. Yolun her ayrıtı $T$'de $x$'i $y$'den ayırır, dolayısıyla kesimi onları $G$'de ayırır ve $\lambda(x, y)$ en çok onun etiketidir.

Haritada ağaç, @sec:fcut-opening kısmındaki ağaçtır. @fig:fcut-tree onu gösterir.

::: figure fig:fcut-tree {fig=c7-fcut-tree width=0.85}
Haritanın Gomory-Hu ağacı. Kasabalar kendi yerlerindedir ve kalın çizgiler, etiketleriyle birlikte ağacın ayrıtlarıdır. İnce gri çizgiler öbür yollardır. Bu haritada ağacın her ayrıtı bir yoldur, ama bu zorunlu değildir. Kesikli eğriler, 3 ile CD, 6 ile AC ve 7 ile AB ayrıtlarının kesimleridir.
:::

::: pitfall pit:fcut-only-values (Doğru sayılar, yanlış kesimler)
Bir ağacın bütün yollardaki en küçük etiketleri doğru olabilir ve ağaç yine de yanlış kesimler gösterebilir. Kapasitesi 1 olan dört ayrıtlı 1, 2, 3, 4 döngüsünü alın. Bütün $\lambda(x, y)$ sayıları 2'dir, dolayısıyla üç etiketi 2 olan 1, 3, 2, 4 yolu bütün sayıları verir. Ama ortadaki ayrıtı olmadan parçaları $\{1, 3\}$ ve $\{2, 4\}$'tür ve bu kesimin kapasitesi 4'tür. O bir Gomory-Hu ağacı değildir. 1, 2, 3, 4 yolu ise öyledir.
:::

## Yedi akış

Bütün köşeleri içeren bir torbayla başlayın ve tekrar tekrar bir torbayı bir en küçük kesimle ikiye bölün. Torbalar bir ağacın köşeleridir ve sonunda her torbada bir köşe vardır.

::: algorithm alg:fcut-gomory-hu (Kesimlerin ağacı) {lean="none: checked by the Go tests"}
Girdi: $n \ge 2$ köşeli ve $u \ge 0$ sonlu kapasiteleri olan bir $G$ çizgesi.

1. Tek düğümü $V$ torbası olan bir ağaçla başlayın.
2. En az iki köşesi olan bir $X$ torbası olduğu sürece:
   1. $X$'te $p \ne q$ seçin. $X$ düğümü olmadan ağaç dallara ayrılır. Her dal için, torbalarının birleşimini bir köşeye daraltın. $X$'in köşeleri olduğu gibi kalır.
   2. Bu küçük çizgede $p$ ile $q$ arasında, tarafları $W \ni p$ ve $W' \ni q$ olan bir en küçük kesim bulun.
   3. $X$'in yerine $X \cap W$ ve $X \cap W'$ düğümlerini koyun ve bunları, etiketi kesimin kapasitesi olan bir ayrıtla birleştirin. Her dalı, iki düğümden kendi tarafında olanına bağlayın.
3. Ağacı döndürün.
:::

::: theorem thm:fcut-gomory-hu (Gomory ve Hu) {lean="none: Mathlib has no network flows; checked by the Go tests"}
$n \ge 2$ köşeli ve $u \ge 0$ sonlu kapasiteleri olan her $G$ çizgesinin bir Gomory-Hu ağacı vardır. @alg:fcut-gomory-hu, $n - 1$ en büyük akış hesabıyla bir tane bulur.
:::

::: proof
Her adım torba sayısını bir artırır ve bir akış gerektirir. Demek ki $n - 1$ adım vardır ve sonuç $V$ üzerinde bir ağaçtır. Aşağıdakinin her an geçerli olduğunu gösteriyoruz.

*Değişmez*. Torbaların ağacının, $X$ ve $Y$ torbaları arasındaki her ayrıtı için şu özelliği taşıyan $x \in X$ ve $y \in Y$ köşeleri vardır. Ayrıtın iki tarafı, $G$'de $x$ ile $y$ arasında bir en küçük kesim oluşturur ve bunun kapasitesi etikettir.

Sonda torbalar tek köşelidir ve değişmez, @def:fcut-gomory-hu-tree tanımının kendisidir. Başta ayrıt yoktur. Bir adımı ele alın.

*Küçük çizgedeki kesim, $G$'de bir en küçük kesimdir.* Küçük çizgenin kesimleri, $G$'nin hiçbir dalı bölmeyen kesimleridir. Demek ki $G$'de $p$ ile $q$ arasında, hiçbir dalı bölmeyen bir en küçük kesime gerek vardır. Olabildiğince az dal bölen bir $W$ alın ve onun $B$ dalını böldüğünü varsayın. Değişmez gereğince $B$, bir $y \in B$ ile bir $x \in X$ arasındaki bir en küçük kesimin bir tarafıdır. O zaman $U = V \setminus B$ de öyledir ve $p, q \in U$'dur. $y \notin W$ varsayabiliriz, çünkü aksi hâlde tümleyeni alırız. @lem:fcut-uncross gereğince $W \setminus B$, $p$ ile $q$ arasında bir en küçük kesimdir. $B$'yi bölmez ve $W$'nin bölmediği başka hiçbir dalı da bölmez, çünkü dallar ayrıktır. Bu, $W$'nin seçimiyle çelişir.

*Değişmez, adımdan sonra da geçerlidir.* Yeni ayrıt için $p$ ve $q$'yu alın. $X$'e değmeyen bir ayrıtın torbaları ve tarafları aynı kalır. Şimdi $X$ ile $B$ dalındaki bir $Y$ torbası arasındaki bir ayrıta bakın. $B$ ve $V \setminus B$ tarafları değişmez. $x \in X$ ve $y \in Y$ onun köşeleri ve $B \subseteq W$ olsun; demek ki ayrıt artık $X \cap W$'de biter. Öbür durum, $p$ yerine $q$ ile aynıdır. $x \in W$ ise hiçbir şey değişmez. $x \notin W$ ise $p$'nin $x$'in yerini alabileceğini iddia ediyoruz. $B$ kümesi $p$ ile $y$ arasında bir kesimdir, dolayısıyla $\lambda(p, y) \le u(\delta(B)) = \lambda(x, y)$ olur. Öbür yön için, $p$ ile $q$ arasındaki $W$ en küçük kesimine @lem:fcut-uncross lemmasını uygulayın. Bu, $p$ ile $y$ arasında bir $Z \subseteq W$ en küçük kesimi verir. Ne $q$ ne de $x$, $Z$'dedir.

- $p \in Z$ ise $Z$, $p$ ile $q$ arasında bir kesimdir. Demek ki $u(\delta(Z)) \ge \lambda(p, q) = u(\delta(W)) \ge \lambda(x, y)$ olur, çünkü $W$, $y$'yi içerir ve $x$'i içermez.
- $y \in Z$ ise $Z$, $y$ ile $x$ arasında bir kesimdir. Demek ki $u(\delta(Z)) \ge \lambda(x, y)$ olur.

İki durumda da $\lambda(p, y) \ge \lambda(x, y)$'dir. Demek ki $B$, $p$ ile $y$ arasında aynı etiketli bir en küçük kesimdir.
:::

::: example ex:fcut-seven-steps (Haritanın ağacı)
Program $q$ olarak, alfabe sırasında, kendi torbasının ilk kasabası olmayan ilk kasabayı, $p$ olarak da bu torbanın ilk kasabasını alır.

| adım | $p$, $q$ | torba | parçalar | etiket |
| --- | --- | --- | --- | --- |
| 1 | A, B | bütün kasabalar | A, C, D, F, G ve B, E, H | 7 |
| 2 | A, C | A, C, D, F, G | A ve C, D, F, G | 6 |
| 3 | C, D | C, D, F, G | C ve D, F, G | 3 |
| 4 | B, E | B, E, H | B, H ve E | 9 |
| 5 | D, F | D, F, G | D ve F, G | 4 |
| 6 | F, G | F, G | F ve G | 5 |
| 7 | B, H | B, H | B ve H | 11 |

5\. adımdan sonra D torbası ile F, G torbası, D ve F kasabaları için 4 etiketiyle birleşir. 6\. adım F'yi G'den ayırır. D'yi içeren dal G'nin tarafındadır. Demek ki ayrıt artık D'den G'ye gider ve etiketi hâlâ 4'tür: D ile F arasındaki bir en küçük kesim, D ile G arasında da bir en küçük kesimdir.
:::

Aşağıdaki satırlar bir adımın kesimini bulur ve `x` torbasını böler. `class` dilimi her köşenin torbasının numarasını tutar.

```go file=examples/C7/flows/gomoryhu.go region=gomory-hu
group := make([]int, n) // the vertex of the contracted graph to which v belongs
for v, c := range class {
    if c == x {
        group[v] = size + v // a vertex of the class x stays as it is
    } else {
        group[v] = branch[c] // each branch of the tree at x becomes one vertex
    }
}
var small []Edge
for _, e := range edges {
    small = append(small, Edge{group[e.U], group[e.V], e.Cap})
}
r, _, _ := Dinitz(TwoWays(size+n, small), size+p, size+q)
side := r.Reach(size + p) // the side of p in a smallest cut between p and q
value := CutValue(small, side)
for v, c := range class { // the vertices of x on the side of q form the new class
    if c == x && !side[size+v] {
        class[v] = size
    }
}
```

Gusfield daraltmaların gerekli olmadığını gösterdi: $n - 1$ akışın hepsi $G$'nin kendisinde hesaplanabilir [@gusfield1990]. Bunu ifade ediyoruz ama kullanmıyoruz. Yönlü çizgeler için bunların hiçbiri geçerli değildir, çünkü $x$'ten $y$'ye ve $y$'den $x$'e en küçük kesimlerin kapasiteleri farklı olabilir.

::: check chk:fcut-gomory-hu
1. Haritanın ağacından $\lambda(H, G)$'yi ve H ile G arasında bir en küçük kesimi okuyun.
2. $G$'nin kendisi pozitif kapasiteli bir ağaçtır. Hangi ağaç onun bir Gomory-Hu ağacıdır?
3. $U$ ve $W$ grupları örneğinde @eq:fcut-submodular eşitsizliğini hangi ayrıtlar kesin yapar, @eq:fcut-posimodular eşitsizliğini hangileri kesin yapar?
:::
