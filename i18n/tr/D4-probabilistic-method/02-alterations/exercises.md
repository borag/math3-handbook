---
title: "Alıştırmalar"
source: content/D4-probabilistic-method/02-alterations/exercises.md
source_hash: "7556a7f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:altr-ramsey-k6 {level=1}
$k = 6$ için $n - \binom{n}{6} 2^{-14}$'ü $n = 17, \dots, 22$ için hesaplayın ve onu en büyük yapan $n$'yi bulun. @thm:altr-ramsey-deletion, $R(6, 6)$ için hangi alt sınırı verir? Bunu $\binom{n}{6} 2^{-14} < 1$ olan en büyük $n$ ile ve Erdős'ün $2^{k/2}$ sınırıyla karşılaştırın.
:::

::: exercise exr:altr-dominating-cubic {level=1}
En küçük derecesi $\delta = 3$ olan çizgeler için @thm:altr-dominating teoreminin sınırını $n$'nin bir kesri olarak hesaplayın. Bunu Petersen çizgesine uygulayın ve $n / (\Delta + 1)$ alt sınırıyla karşılaştırın. Petersen çizgesinin 3 köşeli bir baskın kümesini bulun.
:::

::: exercise exr:altr-crossing-k6 {level=1}
@prop:altr-crossing-euler önermesinin $m - 3n + 6$ sınırını $K_6$ ve $K_7$ için hesaplayın. @fig:altr-crossing yardımıyla $\operatorname{cr}(K_6)$'yı bulun. $K_7$ için sınırı Hill'in $H(7)$ sayısıyla karşılaştırın.
:::

::: exercise exr:altr-codes-15 {level=1}
$n = 15$ ve $d = 5$ için $V(15, 4)$'ü, @thm:altr-codes teoreminin sınırını, $2^{15} / V(15, 4)$ açgözlü sınırını ve Hamming sınırını hesaplayın.
:::

::: exercise exr:altr-independent-p {level=2}
$G$'nin $n$ köşesi ve $m \ge n/2$ ayrıtı olsun.

1. @thm:altr-independent teoreminin ispatını $p$'yi serbest bırakarak yeniden yapın ve her $p \in [0, 1]$ için $\alpha(G) \ge np - mp^2$ olduğunu gösterin.
2. En iyi $p$'nin $\alpha(G) \ge n^2 / (4m)$ verdiğini gösterin; bu, teoremin sınırıdır.
3. İspat neden $m \ge n/2$ gerektirir?
:::

::: exercise exr:altr-hypergraph-independent {level=2}
3-düzgün bir $H$ hiperçizgesinin $n$ köşesi ve her biri 3 köşeli bir küme olan $m \ge n/3$ ayrıtı vardır. Hiç ayrıt içermeyen bir köşe kümesi bağımsızdır. Rastgele bir kümeyle ve onun içindeki her ayrıttan bir köşe silerek, $H$'nin en az
$$ \frac{2}{3} \, n \sqrt{\frac{n}{3m}} $$
köşeli bir bağımsız kümesi olduğunu ispatlayın.
:::

::: exercise exr:altr-short-cycles-count {level=2}
1. $G(n, p)$'deki $K_4$ kopyalarının beklenen sayısının $\binom{n}{4} p^6$ olduğunu gösterin.
2. $G(n, p)$'de 1 köşesinden geçen, uzunluğu $\ell$ olan döngülerin beklenen sayısının $(n - 1)^{\underline{\ell - 1}} \, p^\ell / 2$ olduğunu gösterin.
3. 2\. maddenin cevabını $n$ köşenin hepsi üzerinden toplayın ve sonucun neden @eq:altr-cycles-mean ifadesinin $\ell$ katı olduğunu açıklayın.
:::

::: exercise exr:altr-greedy-steps {level=2}
$u_t$, @alg:altr-greedy-dominating algoritmasının $t$ adımından sonra baskılanmamış köşelerin sayısı olsun.

1. Her $t \ge 0$ için açgözlü kümenin en çok $t + u_t$ köşesi olduğunu gösterin.
2. $u_t \le n \bigl( 1 - (\delta + 1)/n \bigr)^t$ olduğunu gösterin.
3. $n = 100$ ve $\delta = 9$ için $t + 100 \cdot 0.9^t$'yi en küçük yapan $t$'yi bulun. Sonucu @thm:altr-dominating teoreminin sınırıyla karşılaştırın.
:::

::: exercise exr:altr-crossing-bipartite {level=2}
1. @prop:planar-edge-bound gereğince, $n \ge 3$ köşeli, üçgeni olmayan bağlantılı bir düzlemsel çizgenin en çok $2n - 4$ ayrıtı vardır. Aynı sınırın, bağlantılı olsun ya da olmasın, $n \ge 3$ köşeli ve üçgeni olmayan her düzlemsel çizge için geçerli olduğunu gösterin.
2. $n \ge 3$ köşeli ve üçgeni olmayan her çizge için $\operatorname{cr}(G) \ge m - 2n + 4$ olduğunu @prop:altr-crossing-euler önermesindeki gibi ispatlayın.
3. $\operatorname{cr}(K_{3,3}) \ge 1$ ve $\operatorname{cr}(K_{4,4}) \ge 4$ sonuçlarını çıkarın.
:::

::: exercise exr:altr-rich-lines {level=2}
$P$ düzlemde $n$ noktalı bir küme ve $r \ge 2$ olsun. @thm:altr-szemeredi-trotter ile, $P$'nin en az $r$ noktasını içeren doğruların sayısının en çok şu kadar olduğunu gösterin:
$$ \frac{4096 \, n^2}{r^3} + \frac{16 n}{r} . $$
:::

::: exercise exr:altr-dominating-exact {level=3}
$G$'nin $n$ köşesi olsun ve en küçük derecesi $\delta \ge 1$ olsun.

1. Her $p \in [0, 1]$ için $\gamma(G) \le np + n (1 - p)^{\delta + 1}$ olduğunu, @thm:altr-dominating teoreminin ispatındaki gibi ama $1 - p \le e^{-p}$ adımı olmadan gösterin.
2. Sağ tarafı en küçük yapan $p$'yi bulun ve en küçük değerin şu olduğunu gösterin:
$$ n \left( 1 - \frac{\delta}{\delta + 1} (\delta + 1)^{-1/\delta} \right) . $$
3. Bunu $\delta = 3$ için @eq:altr-dominating ile karşılaştırın.
:::

::: exercise exr:altr-crossing-best-p {level=3}
@thm:altr-crossing-lemma teoreminin ispatında $\operatorname{cr}(G) \ge m/p^2 - 3n/p^3$ sınırı her $p \in (0, 1]$ için geçerlidir. Bunu en büyük yapan $p$'yi bulun ve $m \ge 9n/2$ olduğunda $\operatorname{cr}(G) \ge 4 m^3 / (243 n^2)$ olduğunu ispatlayın. Sabiti $1/64$ ile karşılaştırın.
:::

::: exercise exr:altr-unit-circles {level=3}
$P$ düzlemde $n$ noktalı bir küme olsun.

1. $C$, yarıçapı 1 olan çemberlerden oluşan bir küme olsun. Bir $c$ sabiti için $I(P, C) \le c \bigl( n^{2/3} \lvert C \rvert^{2/3} + n + \lvert C \rvert \bigr)$ olduğunu ispatlayın. Ayrıtlar için çember yayları kullanarak @thm:altr-szemeredi-trotter teoreminin ispatını izleyin.
2. $P$'nin en çok $c' n^{4/3}$ nokta ikilisinin arasındaki uzaklığın 1 olduğu sonucunu çıkarın.
:::

::: exercise exr:altr-r4k {level=3}
@prop:altr-r3k önermesinin ispatını, üçgenler yerine $K_4$ kopyalarıyla ve $p = n^{-1/2}$ ile izleyin. Bir $c > 0$ sabiti ve bütün büyük $k$ için $R(4, k) \ge c (k / \ln k)^2$ olduğunu ispatlayın.
:::

::: exercise exr:altr-ajtai-averaging {level=4 source=ajtai1982}
Kesişme lemmasının ilk ispatı olasılık kullanmadı [@ajtai1982]. Büyüklüğü sabit olan kümeler üzerinden bir ortalamayla bir kesişme lemması ispatlayın. $G$'nin $n$ köşesi ve $m \ge 4n$ ayrıtı olsun, $\operatorname{cr}(G)$ kesişmeli iyi bir çizim sabitleyin ve $4 \le s \le n$ olsun. $x_H \ge m_H - 3 n_H$ sınırının, $s$ köşeli bütün $H$ üretilmiş alt çizgeleri üzerinden ortalamasını alın. $s$'yi, bir $c > 0$ sabiti için $\operatorname{cr}(G) \ge c \, m^3 / n^2$ olduğunu ispatlayacak biçimde seçin.
:::

::: exercise exr:altr-distinct-distances {level=4 source=szekely1997}
Székely, kesişme lemmasını Erdős'ün uzaklıklar üzerine bir sorusu için kullandı [@szekely1997]. $P$ düzlemde $n$ noktalı bir küme ve $t$, bu noktalar arasındaki birbirinden farklı uzaklıkların sayısı olsun. Bir $c > 0$ sabiti için $t \ge c \, n^{4/5}$ olduğunu ispatlayın. Merkezleri $P$'nin noktaları, yarıçapları bu $t$ uzaklık olan $nt$ çemberi çizin. $P$'nin en az 3 noktasını içeren her çember üzerinde ardışık noktaları birleştirin. Aynı nokta ikilisini birçok kez birleştiren ayrıtların sayısını sınırlayın.
:::

::: exercise exr:altr-dominating-compute {level=2 compute=true}
`examples/D4/deletion` içindeki `Random`, `RandomDominating` ve `GreedyDominating` fonksiyonlarını kullanın. $n = 400$ ve $q = 0.02, 0.05, 0.1, 0.2$ için bir $G(n, q)$ çizgesi çekin, en küçük derecesi $\delta$'yı bulun ve @thm:altr-dominating teoreminin sınırını hesaplayın. Rastgele yöntemi $p = \ln(\delta + 1)/(\delta + 1)$ ile 20 kez çalıştırın ve ortalama büyüklüğü ve açgözlü büyüklüğü sınırla karşılaştırın. Hangi yöntem daha küçük kümeler verir? Rastgele yöntemin ortalaması sınırın altında kalıyor mu?
:::

::: exercise exr:altr-lean-complement {level=2 lean=true}
Mathlib'de bir çizge `SimpleGraph V`, tümleyeni `Gᶜ`'dir ve `G.IsIndepSet s`, `s` kümesinin hiçbir iki köşesinin `G`'de komşu olmadığını söyler. `s`'nin ancak ve ancak `Gᶜ`'nin bir kliği ise `G`'nin bir bağımsız kümesi olduğunu Lean'de ifade edin ve ispatlayın. `SimpleGraph.isClique_compl` kullanın. Sonra @thm:altr-independent teoreminin neden $\overline{G}$'nin en az $n/(2d)$ köşeli bir kliğini verdiğini açıklayın.
:::
