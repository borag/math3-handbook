---
title: "Alıştırmalar"
source: content/D4-probabilistic-method/06-dependent-random-choice/exercises.md
source_hash: "ffd6ab23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:drch-numbers {level=1}
$n = 1000$, $d = 300$, $r = 2$ ve $m = 10$ olsun. @eq:drch-condition koşulunun sol tarafını $t = 1, \dots, 5$ için hesaplayın. En iyi $t$ hangisidir, @thm:drch-lemma hangi $a$'yı verir ve ispatı hangi büyüklüğü verir?
:::

::: exercise exr:drch-cube-degrees {level=1}
$Q_4$ küpünün köşe sayısını, her köşesinin derecesini, ayrıt sayısını ve iki parçasının büyüklüklerini bulun. @cor:drch-cube sonucunun $r(Q_4)$ için verdiği sınırı $2^{3d}$ sınırıyla karşılaştırın.
:::

::: exercise exr:drch-subdivision-count {level=1}
$K_k$'nin 1-altbölüntüsünün $k(k + 1)/2$ köşesi ve $k(k - 1)$ ayrıtı olduğunu gösterin ve sayıları @fig:drch-subdivision içindeki $k = 5$ için kontrol edin. Her $k \ge 1$ için $k(k + 1)/2 \le k^2$ olduğunu gösterin.
:::

::: exercise exr:drch-common-q3 {level=1}
$Q_3$ küpünde uzaklığı 1, 2 ve 3 olan iki köşenin ortak komşularının sayısını bulun. $Q_3$'ün, herhangi 2 köşesinin tam olarak 2 ortak komşusu olan 4 köşeli bir kümesini bulun.
:::

::: exercise exr:drch-embedding-tight {level=2}
@lem:drch-embedding lemmasını, $U$'nun herhangi $r$ köşesinin en az $a + b - 1$ ortak komşusu olacak biçimde değiştirin. $G$'nin yine $H$'yi içerdiğini ispatlayın. İspatınız, hiçbir köşenin kendisiyle komşu olmamasını nerede kullanır? $a + b - 2$ ortak komşunun yeterli olmadığını bir örnekle gösterin.
:::

::: exercise exr:drch-kst-compare {level=2}
$s = 2$ ve $t = 2, 3, 10$ için, $\operatorname{ex}(n, K_{2,t})$'nin $c \, n^{3/2}$ biçimindeki sınırlarında üç $c$ sabitini hesaplayın. @prop:drch-kst-again önermesinin sabitini, @thm:drch-turan-bipartite teoreminin $h = 2 + t$ sabitini ve @thm:tur-kst teoreminin, doğrusal terimi olmadan, $\frac{1}{2} (t - 1)^{1/2}$ sabitini kullanın. Hangisi en iyisidir?
:::

::: exercise exr:drch-ramsey-families {level=2}
@thm:drch-ramsey-bipartite ile, her $k \ge 2$ için $r(C_{2k}) \le 128 k$ ve her $s \ge 1$ için $r(K_{s,s}) \le s^2 \, 2^{s+4}$ olduğunu gösterin. İkinci sınırı $r(K_{s,s}) \ge 2s$ alt sınırıyla karşılaştırın.
:::

::: exercise exr:drch-r-c4 {level=2}
$r(C_4) = 6$ olduğunu ispatlayın. Üst sınır için $K_6$'nın, 3 ayrıtı aynı renkte olan bir $v$ köşesini alın. Alt sınır için $K_5$'in ayrıtlarını, her renk bir 5-döngü oluşturacak biçimde boyayın. @thm:drch-ramsey-bipartite teoreminin sınırıyla karşılaştırın.
:::

::: exercise exr:drch-subdivision-turan {level=2}
$F$, $f \ge 1$ köşeli ve $q$ ayrıtlı bir çizge ve $F'$, onun 1-altbölüntüsü olsun. $\operatorname{ex}(n, F') < (f + q) \, n^{3/2}$ olduğunu @thm:drch-turan-bipartite ile ispatlayın. Her sabit $F$ için $\operatorname{ex}(n, F') = O(n^{3/2})$ sonucunu çıkarın.
:::

::: exercise exr:drch-subdivision-random {level=2}
$t \ge 1$ bir tam sayı ve $p = n^{-1/2 - 1/(2t)}$ olsun.

1. $K_{2t+2}$'nin 1-altbölüntüsünün $v = (t + 1)(2t + 3)$ köşesi ve $e = (2t + 2)(2t + 1)$ ayrıtı olduğunu gösterin.
2. $G(n, p)$'de onun kopyalarının beklenen sayısının en çok $n^v p^e = n^{-(t+1)/t}$ olduğunu gösterin.
3. Markov eşitsizliğiyle (@thm:markov-inequality), $G(n, p)$'de en az $1 - n^{-(t+1)/t}$ olasılıkla hiç kopya olmadığı sonucunu çıkarın.
:::

::: exercise exr:drch-lean-degrees {level=2 lean=true}
Mathlib'de sonlu bir çizge, `[Fintype V]` ile bir `SimpleGraph V`'dir ve `G.CliqueFree n`, $G$'nin $n$ köşeli kliği olmadığını söyler.

1. $n$'den az köşesi olan bir çizgenin `CliqueFree n` olduğunu Lean'de `SimpleGraph.cliqueFree_of_card_lt` ile ispatlayın. $n$ köşeli bir kliği olan bir çizgenin en az $n$ köşesi olduğu sonucunu çıkarın ve bunun neden $r(H) \ge \lvert V(H) \rvert$ verdiğini açıklayın.
2. `v`'nin derecesi için `G.degree v` ile, gerçek sayılar üzerinde şunu ifade edin ve ispatlayın:
$$ \frac{\bigl( \sum_v d(v) \bigr)^{t+1}}{n^t} \le \sum_v d(v)^{t+1} $$
burada $n$, köşe sayısıdır. `pow_sum_div_card_le_sum_pow` kullanın. Sonra derecelerin toplamının yerine `SimpleGraph.sum_degrees_eq_twice_card_edges` ile $2e$ koyun ve bunun @thm:drch-lemma teoreminin ispatının hangi adımı olduğunu açıklayın.
:::

::: exercise exr:drch-compute-t {level=2 compute=true}
`examples/D4/dependent` içindeki `RandomBipartite`, `Choose` ve `BipartiteBound` fonksiyonlarını kullanın. Her parçasında 100 köşe olan ve $p = 1/2$ olan bir rastgele iki parçalı çizge çekin. $r = 2$, $m = 10$ ve $t = 1, \dots, 5$ için `Choose` fonksiyonunu $Y$ havuzuyla 40 tohum için çalıştırın ve $\lvert U \rvert$'nun ortalamasını @eq:drch-bipartite sınırıyla karşılaştırın. En büyük kümeleri hangi $t$ verir? Sınır, en iyi $t$ için iyi bir yol gösterici midir?
:::

::: exercise exr:drch-no-repetition {level=3}
@thm:drch-lemma teoreminin ispatını, $t \le n$ olmak üzere $T$, birbirinden farklı $t$ köşeden oluşan düzgün dağılımlı rastgele bir küme olacak biçimde değiştirin.

1. $\mathbb{P}(S \subseteq A) = \binom{\lvert N(S) \rvert}{t} / \binom{n}{t}$ olduğunu ve bunun en çok $(\lvert N(S) \rvert / n)^t$ olduğunu gösterin.
2. $G$'nin, lemmadaki gibi, en az $\sum_v \binom{d(v)}{t} / \binom{n}{t} - \binom{n}{r} (m/n)^t$ köşeli bir $U$ kümesi olduğunu ispatlayın.
3. $G$ $d$-düzenli olsun. Yeni birinci terimin en çok $d^t / n^{t-1}$ olduğunu, dolayısıyla tekrarlı seçimin en az bu kadar büyük bir sınır verdiğini gösterin.
:::

::: exercise exr:drch-bipartite-host {level=3}
$H$, $r \le a$ ile @thm:drch-turan-bipartite teoremindeki gibi olsun. $G$, her birinde $n$ köşe olan $X$ ve $Y$ parçalı, en az $2h \, n^{2 - 1/r}$ ayrıtlı iki parçalı bir çizge olsun. $G$'nin, $A$'sı $X$'te ve $B$'si $Y$'de olan bir $H$ kopyası içerdiğini @eq:drch-bipartite ile ispatlayın.
:::

::: exercise exr:drch-cube-basic {level=3}
$d \ge 2$, $N = 2^{3d}$, $t = \lceil 3d/2 \rceil$, $m = 2^d$ ve $a = 2^{d-1}$ olsun. $G$, $K_N$'nin bir 2-boyamasında ayrıtı daha çok olan rengin çizgesi olsun. @eq:drch-condition koşulunun $r = d$ ile $G$ için sağlandığını gösterin ve $r(Q_d) \le 2^{3d}$ sonucunu çıkarın.
:::

::: exercise exr:drch-subdivision-general {level=3}
$F$, $f \ge 2$ köşeli ve $q$ ayrıtlı bir çizge olsun. $G$'nin $n$ köşesi ve en az $\varepsilon n^2$ ayrıtı olsun; $f + q \le \varepsilon^3 n$ ve $f \le \varepsilon \sqrt{n}$ olduğunu varsayalım. $G$'nin, $F$'nin 1-altbölüntüsünü içerdiğini ispatlayın.
:::

::: exercise exr:drch-degenerate-embed {level=4 source=foxsudakov2011}
Fox ve Sudakov, dejenere çizgeleri iki zengin kümeyle gömer [@foxsudakov2011, Lemma 7.1]. $G$'nin $U_1$ ve $U_2$ köşe kümeleri, $k = 1, 2$ için $U_k$'nin en çok $r$ köşeli her alt kümesinin $U_{3-k}$'de en az $n$ ortak komşusu olacak biçimde olsun. $G$'nin, $n$ köşeli her $r$-dejenere iki parçalı çizgeyi içerdiğini ispatlayın.
:::

::: exercise exr:drch-tight-subdivision {level=4 source=foxsudakov2011}
Fox ve Sudakov, Alon, Krivelevich ve Sudakov'un sınırını ağırlıklı bir sayımla ispatlar [@foxsudakov2011, Teorem 8.1]. $G$'nin $k$ köşeli bir $U$ kümesi, $1 \le i \le \binom{k}{2}$ olan her $i$ için, $U$'nun, $U$'nun dışında $i$'den az ortak komşusu olan ikililerinin sayısı $i$'den az olacak biçimde olsun. $G$'nin, $K_k$'nin 1-altbölüntüsünü içerdiğini ispatlayın. Sonra $n$ köşeli ve $\varepsilon n^2$ ayrıtlı her çizgenin, $k$'si $\varepsilon \sqrt{n}$ mertebesinde olan böyle bir kümesi olduğunu ispatlayın.
:::
