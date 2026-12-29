---
title: "İhlal edilen bir tek pariteli kesim bulmak"
source: content/C7-combinatorial-optimization/06-matching-polytope/07-mpol-separation.md
source_hash: "d8006363"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir program altı $0, \dots, 5$ köşesi arasındaki ayrıtlara aşağıdaki değerleri veriyor. Bütün öbür ayrıtların değeri 0.

| ayrıt | 01 | 02 | 12 | 03 | 24 | 34 | 35 | 45 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $10 x_e$ | 8 | 1 | 2 | 1 | 7 | 1 | 8 | 2 |

Her köşedeki toplam 1'dir. $x$, $\operatorname{PM}(K_6)$'da mıdır? @thm:mpol-edmonds gereğince $3 + 3$ biçimindeki on bölünüşe bakmalıyız. İhlal edileni bulmaya çalışın. $\{0, 1, 2\}$ kümesinin kesimi, değeri $\frac{1 + 7}{10} = \frac{8}{10} < 1$ olan $\{03, 24\}$'tür. Demek ki $x$ mükemmel eşlemelerin bir karışımı değildir.

60 köşe için $10^{17}$'den çok bölünüş vardır. Herhangi türden bir en küçük kesimi bulmak kolaydır, ama taraflarının köşe sayısı çift olabilir.

## Ağaçtaki en küçük tek pariteli kesim

$u_e \ge 0$ kapasiteler, $T$ de köşe sayısı çift olan, boş olmayan bir küme olsun. $\lvert U \cap T \rvert$'si tek sayı olan ve $u(\delta(U))$'su olabildiğince küçük olan bir $U$ kümesi arıyoruz. Eşlemeler için $u = x$ ve $T = V$ alırız. Bir Gomory-Hu ağacında (@def:fcut-gomory-hu-tree) herhangi iki köşe için, aralarındaki bir en küçük kesim vardır. Ağacın yalnızca $n - 1$ ayrıtı vardır.

::: theorem thm:mpol-padberg-rao (Padberg ve Rao) {lean="none: Mathlib has no Gomory-Hu trees; checked by the Go tests"}
$G = (V, E)$, kapasiteleri $u \ge 0$ olan bir çizge, $T \subseteq V$, köşe sayısı $\lvert T \rvert \ge 2$ çift olan bir küme ve $H$, $G$'nin $V$ üzerindeki bir Gomory-Hu ağacı olsun. $H$'nin, çıkarılınca $T$'yi köşe sayıları tek olan iki parçaya bölen ayrıtlarına bakın. En az bir tane vardır ve bunlardan etiketi en küçük olan biri, $\lvert U \cap T \rvert$'si tek sayı olan $\delta(U)$ kesimlerinin en küçüklerinden birini verir.
:::

::: proof
$F$, $T$'yi tek sayılı parçalara bölen ağaç ayrıtlarının kümesi olsun. Önce, bir $v$ köşesinin ancak ve ancak $v \in T$ ise $F$'de tek sayıda ayrıtı vardır. Çünkü $H$'nin $v$'deki dalları birlikte $T$'nin $\lvert T \rvert$ ya da $\lvert T \rvert - 1$ köşesini içerir ve ikinci sayı, yani tek olanı, $v \in T$ için ortaya çıkar. Demek ki $T$'nin tek sayıda köşesini içeren dalların sayısı ancak ve ancak $v \in T$ ise tek sayıdır.

Şimdi $\delta(U)$, $\lvert U \cap T \rvert$'si tek sayı olan herhangi bir $G$ kesimi olsun. $F$'deki ayrıt sayılarını bütün $v \in U$ üzerinden toplayın. Toplam tek sayıdır ve $F$'nin iki ucu da $U$'da olan bir ayrıtı iki kez sayılır. Demek ki bir $xy \in F$ ayrıtının tam olarak bir ucu $U$'dadır. Bu türden bir $U$ kümesi vardır, örneğin $t \in T$ ile $U = \{t\}$; bu yüzden $F$ boş değildir. $U$ kümesi $x$'i $y$'den ayırır ve $xy$'nin etiketi, $x$ ile $y$ arasındaki bir en küçük kesimin kapasitesidir. Demek ki etiket en çok $u(\delta(U))$'dur. $xy$ ayrıtının kendisi $T$'yi tek sayılı parçalara bölen bir kesim verir. Demek ki böyle hiçbir kesim $F$'deki en küçük etiketten küçük değildir.
:::

::: algorithm alg:mpol-odd-cut (En küçük tek pariteli kesim) {lean="none: checked by the Go tests"}
Girdi: kapasiteleri $u \ge 0$ olan bir $G$ çizgesi ve $\lvert T \rvert \ge 2$ çift olan bir $T$ köşe kümesi.

1. @alg:fcut-gomory-hu ile $G$'nin bir $H$ Gomory-Hu ağacını bulun.
2. $H$'nin her $e$ ayrıtı için $H$'nin $e$ olmadan kalan iki parçasından birini bulun ve onun $T$'deki köşelerini sayın.
3. Bulunan sayının tek sayı olduğu ayrıtlar arasından etiketi en küçük olan birini seçin. Onun $U$ parçasını ve etiketini döndürün.
:::

Algoritma durur, çünkü $H$'nin $n - 1$ ayrıtı vardır. Teorem, cevabının doğru olduğunu söyler. Algoritma $n - 1$ en büyük akış hesaplar; 2. ve 3. adımlar, her ayrıt için ağaçta bir aramayla, $O(n^2)$ adım daha sürer.

```go file=examples/C7/matchpoly/oddcut.go region=odd-cut
tree, _ := flows.CutTree(n, edges)
best := -1
splits := Splits(n, tree, inT)
for i, s := range splits {
    if s.Odd && (best < 0 || s.Edge.Cap < splits[best].Edge.Cap) {
        best = i
    }
}
return splits[best]
```

::: example ex:mpol-odd-cut (Altı köşenin ağacı)
Bu kısmın değerleri için program @fig:mpol-odd-cut içindeki ağacı bulur. Onda birlerle etiketleri 01 ve 35 için 10, 12 ve 45 için 4, 24 için 8'dir. En küçük iki etiket, $\{0, 1\}$ ve $\{3, 5\}$'i kalandan ayıran, köşe sayıları çift olan bölünüşlere aittir. Bunlar işe yaramaz. Tek sayılı parçalar veren üç ayrıt arasında en küçük etiket, $\{0, 1, 2\}$ ve $\{3, 4, 5\}$ bölünüşünün etiketi olan 8'dir. $8 < 10$ olduğundan bu eşitsizlik ihlal edilir.
:::

::: figure fig:mpol-odd-cut {fig=c7-mpol-odd-cut width=0.95}
Sol: bu kısmın noktası; değerler onda birlerledir. Kesikli çizgi ihlal edilen kesimdir. Sağ: etiketleriyle bir Gomory-Hu ağacı. Düz ayrıtlar altı köşeyi köşe sayıları tek olan iki parçaya, noktalı ayrıtlar köşe sayıları çift olan iki parçaya böler. Düz bir ayrıtın en küçük etiketi 8'dir.
:::

## Ne kazandırır?

$y \in \mathbb{Q}^E$ bir nokta ve $n$ çift olsun. $y$'yi $\operatorname{PM}(G)$'den ayırmak için önce $y \ge 0$'ı ve köşelerin denklemlerini test edin. Bunlar geçerliyse @alg:mpol-odd-cut algoritmasını $u = y$ ve $T = V$ ile çalıştırın. En küçük tek pariteli kesimin kapasitesi en az 1 ise $y$ politoptadır. Değilse ihlal edilen bir eşitsizliğimiz vardır. Bu, ayırma problemini (@def:pldy-separation-problem) polinom zamanda çözer. Bütün eşitsizliklerin katsayıları 0 ve 1'dir. Demek ki @thm:pldy-gls, bir en ucuz mükemmel eşlemenin Edmonds teoreminden ve akışlardan polinom zamanda bulunabileceğini söyler. Bölüm 5'in algoritması daha hızlıdır.

Öbür iki teoremin sonucu da aynıdır.

- $\lvert T \rvert$'si çift olan $T$-bağı çokyüzlüsü için $y \ge 0$'ı test edin ve sonra algoritmayı $T$ kümesiyle kullanın. $T$ boşsa ilk test yeter.
- Eşleme politopu için $y \ge 0$'ı ve köşeleri test edin ve @thm:mpol-matching-polytope ispatındaki gibi iki kopya üzerinde $\widehat y$ noktasını kurun. Köşe sayısı tek olan bir $W = A \cup B'$ kümesinin kesimi 1'in altındaysa ispat gereğince $A \setminus B$ ve $B \setminus A$'dan köşe sayısı tek olanı kendi çiçek eşitsizliğini ihlal eder.

::: pitfall pit:mpol-terminals (Doğru etiketler yetmez)
Her ayrıtında $1/3$ olan prizmada herhangi iki köşe arasındaki bir en küçük kesimin kapasitesi $1$'dir. Demek ki her ayrıtında $1$ etiketi olan $a, b, c, d, e, f$ yolu her çift için doğru sayıyı verir. Ama bu bir Gomory-Hu ağacı değildir: $bc$ ayrıtı $\{a, b\}$ kümesini ayırır ve $u(\delta(\{a, b\})) = 4/3$'tür. $T = \{b, c\}$ için tek sayılı parçalar veren tek ayrıt budur ve onun kümesi bir en küçük tek pariteli kesim değildir. İspat, ağacın her ayrıtının, kapasitesi kendi etiketi olan bir kesim vermesine ihtiyaç duyar.
:::

::: check chk:mpol-separation
1. Örnekte $T = \{0, 5\}$ olsun. Ağacın hangi ayrıtları $T$'yi tek sayılı parçalara böler? Böyle kesimlerin en küçüğü hangisidir?
2. Teorem neden $u \ge 0$ koşulunu ister?
3. Bir ağacın bütün etiketleri en az 1. Denklemler geçerliyse $x$ politopta mıdır? Politopun bir noktasının ağacının bütün etiketleri en az 1 olmak zorunda mıdır?
4. Köşelerin denklemleri geçerli. Bir ağaç neden en çok $n - 3$ ihlal edilen tek pariteli kesim verir?
:::
