---
title: Sauer ve Shelah lemması
source: content/P8-high-dimensional-probability/09-vc-dimension/04-vcu-sauer.md
source_hash: "adfea03e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

VC boyutu $d$'nin üstünde büyüme fonksiyonu $2^N$'den küçüktür. Yine de $2^N - 1$ olabilirdi. Gerçekte ise en çok $N$'ye göre $d$ dereceli bir polinom kadardır ve bunun nedeni, parçalanan kümelerin bir sayımıdır.

::: lemma lem:vcu-pajor (Pajor lemması) {lean="none: Mathlib has it as Finset.card_le_card_shatterer; the tie is planned"}
$\mathcal{A}$, sonlu bir $F$ kümesinin alt kümelerinden oluşan bir sınıf olsun. O zaman $\mathcal{A}$, $F$'nin en az $\lvert \mathcal{A} \rvert$ alt kümesini parçalar.
:::

İspat, $F$'nin büyüklüğü üzerinde bir tümevarımdır (@exr:vcu-pajor). $\mathcal{A}$'yı, bir $x$ noktasını içermeyen elemanlar ve $x$'i içeren elemanlar olarak ikiye ayırın. Her iki parça da $x$'i içermeyen aynı $B$ kümesini parçalıyorsa $\mathcal{A}$ hem $B$'yi hem $B \cup \{x\}$'i parçalar, bu yüzden iki sayımın toplamında hiçbir şey kaybolmaz.

::: theorem thm:vcu-sauer (Sauer-Shelah lemması) {lean="none: in Mathlib the first bound for finite families follows from Finset.card_le_card_shatterer and Finset.card_shatterer_le_sum_vcDim; the tie is planned"}
$\mathcal{A}$'nın VC boyutu sonlu ve $d$ olsun. O zaman her $N \ge 1$ için şunlar geçerlidir:
$$ \Pi(N) \le \sum_{k=0}^d \binom Nk , \qquad \text{ve} \qquad \Pi(N) \le \Big( \frac{eN}{d} \Big)^d \quad \text{eğer } N \ge d \ge 1 . $$ {#eq:vcu-sauer}
:::

::: proof
$x_1, \ldots, x_N \in S$ olsun ve $F$, bu noktaların $m \le N$ elemanlı kümesi olsun. $(\mathbf{1}_A(x_i))_{i \le N}$ vektörlerinin sayısı, $A \cap F$ kümelerinin sayısıdır. @lem:vcu-pajor gereğince bu kümelerin sınıfı, $F$'nin en az bu kadar alt kümesini parçalar. Bu sınıfın parçaladığı bir alt küme $\mathcal{A}$ tarafından da parçalanır, bu yüzden en çok $d$ noktası vardır. $\sum_{k \le d} \binom mk \le \sum_{k \le d} \binom Nk$ tane en çok $d$ noktalı alt küme vardır (@thm:choose-counts-subsets).

İkinci sınır için $N \ge d \ge 1$ olsun. $d/N \le 1$ olduğundan $1 \le (N/d)^d (d/N)^k$ eşitsizliği $k \le d$ için geçerlidir. Böylece şunu elde ederiz:
$$ \sum_{k=0}^d \binom Nk \le \Big( \frac Nd \Big)^d \sum_{k=0}^N \binom Nk \Big( \frac dN \Big)^k = \Big( \frac Nd \Big)^d \Big( 1 + \frac dN \Big)^N \le \Big( \frac{eN}{d} \Big)^d . $$ {#eq:vcu-binomial}
:::

Demek ki $\Pi(N)$ ya bütün $N$'ler için $2^N$'dir ya da en çok $N$'ye göre bir polinom kadardır. Bu sonuca **Sauer-Shelah lemması** (Sauer-Shelah lemma) denir. Birinci sınır iyileştirilemez: sonsuz bir kümenin en çok $d$ noktalı bütün alt kümelerinin sınıfı $d$ boyutludur ve her $N$ için eşitliği sağlar.

Özel bir sınıf için büyüme fonksiyonu daha küçük olabilir. Düzlemin genel konumdaki, yani hiçbir üçü bir doğru üzerinde olmayan $N$ noktasından yarı düzlemlerin kestiği alt kümeleri sayalım.

::: example ex:vcu-count (Yarı düzlemler)
Bu sayı $c(N)$ olsun; $c(1) = 2$'dir. $N$ noktaya, konum genel kalacak şekilde bir $p$ noktası ekleyin. Eski noktaların bir $B$ alt kümesi, yeni noktaların iki alt kümesini ancak ve ancak yarı düzlemler hem $B$'yi hem $B \cup \{p\}$'yi kesiyorsa verir. Bu da ancak ve ancak $p$'den geçen ve eski noktaların hiçbirinden geçmeyen bir doğrunun bir yanında $B$, öbür yanında diğer eski noktalar bulunuyorsa olur. ($f$ ve $g$, iki yarı düzlemin $\langle a, x \rangle - b$ fonksiyonları olsun ve noktalarda sıfırları bulunmasın. $f$ ve $g$'nin bir ağırlıklı ortalaması $p$'de $0$'dır ve eski noktalarda $f$ ve $g$ ile aynı işaretlere sahiptir.)

Yönlü bir doğruyu $p$ çevresinde bir kez döndürün. Doğru, $N$ eski noktanın her birinden iki kez, $2N$ farklı yönde geçer. Bunların arasında $2N$ yay vardır. Bu yayların sol tarafında $2N$ farklı küme bulunur. Gerçekten de bir yaydan başka bir yaya giden iki yoldan biri en çok yarım dönüştür. Bu yolda doğru, eski noktalardan birinden yalnız bir kez geçer ve bu nokta iki yayın yalnız biri için soldadır. Böylece $c(N + 1) = c(N) + 2N$ ve şu eşitlik elde edilir:
$$ c(N) = N^2 - N + 2 = 2 \sum_{k=0}^2 \binom{N-1}{k} . $$ {#eq:vcu-count}
$N = 3, 4, 10$ için bu sayı $8$, $14$ ve $92$'dir. @thm:vcu-sauer içindeki sınır, $d = 3$ ile $8$, $15$ ve $176$ verir. Dört noktanın eksik kalan iki alt kümesi, @fig:vcu-four-points içindeki dolu noktalar ve içi boş noktalardır.
:::

@fig:vcu-growth bu sayıları karşılaştırır.

::: figure fig:vcu-growth {fig=p8-vcu-growth width=0.75}
Bütün alt kümelerin sayısı $2^N$, $\sum_{k \le 3} \binom Nk$ sınırı ve yarı düzlemler için $c(N) = N^2 - N + 2$ sayısı, $N \le 20$ için, logaritmik ölçekte. Üçü $N = 3$'e kadar eşittir. $N = 20$'de değerleri $1\,048\,576$, $1351$ ve $382$'dir.
:::

$n$ boyutta bu sayı $2 \sum_{k \le n} \binom{N-1}{k}$'dir. Thomas Cover bunu doğrusal karar kuralları için türetti [@cover1965].

::: check chk:vcu-sauer
1. Bir sınıf için $\Pi(10) = 200$'dür. Olabilecek en küçük VC boyutu kaçtır?
2. $F = \{1, \ldots, 7\}$ içinde en çok bir noktalı $8$ kümeyi yazın. Bu sınıf $F$'nin kaç alt kümesini parçalar?
3. $\mathcal{A}$'nın boyutu $5$ olsun. $\Pi(6) = 63$ mümkün müdür? Peki $\Pi(7) = 127$?
:::
