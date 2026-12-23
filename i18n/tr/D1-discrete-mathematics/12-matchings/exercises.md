---
title: Alıştırmalar
source: content/D1-discrete-mathematics/12-matchings/exercises.md
source_hash: "5cf25534"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:match-find {level=1}
Her çizge için bir en büyük eşleme ve bir en küçük köşe örtüsü bulun ve bunları $\nu(G)$ ile $\beta(G)$ değerlerini vermek için kullanın.

1. $X = \{a, b, c, d\}$, $Y = \{1, 2, 3, 4\}$ ve $N(a) = \{1, 2\}$, $N(b) = \{1\}$, $N(c) = \{2, 3, 4\}$, $N(d) = \{2\}$ olan iki parçalı çizge.
2. $Q_3$ küpü.
3. $C_7$ döngüsü.
:::

::: exercise exr:match-hall-check {level=1}
Kümelerin farklı temsilcileri olup olmadığına karar verin. Temsilcileri verin ya da Hall koşulunu sağlamayan bir küme grubu gösterin.

1. $A_1 = \{1, 2\}$, $A_2 = \{1, 2\}$, $A_3 = \{1, 2, 3, 4\}$, $A_4 = \{3\}$.
2. $A_1 = \{1, 2\}$, $A_2 = \{2, 3\}$, $A_3 = \{1, 3\}$, $A_4 = \{3, 4, 5\}$, $A_5 = \{1, 2, 3\}$.
:::

::: exercise exr:match-gs-run {level=1}
1. @alg:gale-shapley algoritmasını, teklif alanları teklif eden olarak alıp @fig:stable-blocking içindeki listelerde çalıştırın. Sonucun @fig:gale-shapley-rounds içindeki eşleme olduğunu gösterin.
2. Dört teklif eden $a$, $b$, $c$, $d$ ve dört teklif alan $1$, $2$, $3$, $4$ için listeler şöyledir:
$$ \begin{gathered} a\colon 1, 2, 3, 4 \quad b\colon 1, 4, 3, 2 \quad c\colon 2, 1, 3, 4 \quad d\colon 4, 2, 3, 1 \\ 1\colon d, c, b, a \quad 2\colon a, c, d, b \quad 3\colon b, a, d, c \quad 4\colon c, b, a, d . \end{gathered} $$
Algoritmayı $a$, $b$, $c$, $d$ teklif eden olacak şekilde çalıştırın ve teklifleri sayın. Sonra $1$, $2$, $3$, $4$ teklif eden olacak şekilde çalıştırın. İki sonuç aynı mı?
:::

::: exercise exr:match-tutte-small {level=1}
1. $G$ çizgesi üç üçgenden ve bir $s$ köşesinden oluşsun; $s$ köşesinden her üçgene birer ayrıt gitsin. @eq:match-tutte-condition kullanarak $G$ çizgesinin mükemmel eşlemesi olmadığını gösterin.
2. İki köşeden oluşan bir $S$ kümesiyle $K_{2,4}$ çizgesinin mükemmel eşlemesi olmadığını gösterin.
3. Ayrıtları $12$, $23$, $24$, $45$, $46$ olan ağacın mükemmel eşlemesi olmadığını gösteren bir $S$ kümesi bulun.
:::

::: exercise exr:match-regular {level=2}
1. $G$, tarafları $X$ ve $Y$ olan bir iki parçalı çizge olsun ve $k \ge 1$ olsun. $X$ içindeki her köşenin derecesi en az $k$, $Y$ içindeki her köşenin derecesi en çok $k$ olsun. $G$ çizgesinin $X$'i örten bir eşlemesi olduğunu gösterin.
2. Bir okulda her kulübün en az 3 üyesi var ve her öğrenci en çok 3 kulüptedir. Her kulübün, hiçbir öğrenci iki kulübün başkanı olmayacak biçimde, üyelerinden birini başkan seçebileceğini gösterin.
3. @sec:hall-theorem kısmına göre, $k$-düzenli bir iki parçalı çizgenin ayrıtları $k$ mükemmel eşlemeye ayrılır. Bunun iki parçalı olmayan çizgelerde geçerli olmadığını gösterin: Petersen çizgesinin bir mükemmel eşlemesi vardır ama ayrıtları üç mükemmel eşlemeye ayrılmaz. (İpucu: böyle bir ayrımda eşlemelerden ikisi, on köşenin hepsinden geçen çift uzunlukta döngülerin birleşimini oluşturur. Petersen çizgesinde uzunluğu 5'ten küçük döngü yoktur ve @exr:conn-petersen-hamilton gereğince Hamilton döngüsü de yoktur.)
:::

::: exercise exr:match-latin-square {level=2}
1. $r < n$ olmak üzere her $r \times n$ Latin dikdörtgenin, her seferinde bir satır eklenerek bir $n \times n$ Latin kareye genişletilebileceğini gösterin.
2. @fig:latin-rectangle içindeki dikdörtgeni yeni satırıyla birlikte bir $5 \times 5$ Latin kareye genişletin.
3. $n$ mertebeli en az $n! \, (n-1)! \cdots 2! \, 1!$ Latin kare olduğunu gösterin. $k$-düzenli bir iki parçalı çizgenin en az $k!$ mükemmel eşlemesi olduğunu ispatsız kullanabilirsiniz. Bu, Marshall Hall'un 1948 tarihli bir teoreminden çıkar [@hall1948].
:::

::: exercise exr:match-greedy-half {level=2}
$M$, bir $G$ çizgesinde maksimal bir eşleme, $M^*$ ise bir en büyük eşleme olsun.

1. $M$ ayrıtlarının $2 \lvert M \rvert$ ucunun bir köşe örtüsü oluşturduğunu gösterin.
2. Buradan $\lvert M^* \rvert \le 2 \lvert M \rvert$ ve $\beta(G) \le 2 \nu(G)$ sonucunu çıkarın.
3. $\lvert M^* \rvert = 2 \lvert M \rvert$ olacak şekilde bir çizge ve bir maksimal eşleme verin.
:::

::: exercise exr:match-chessboard {level=2}
Bir domino, satranç tahtasının kenar paylaşan iki karesini örter. Bir tahtanın dominolarla döşenmesi, köşeleri kareler ve ayrıtları kenar paylaşan kareleri birleştiren çizgenin mükemmel eşlemesidir.

1. Bu çizgenin iki parçalı olduğunu gösterin.
2. $8 \times 8$ bir tahtadan karşıt köşelerdeki iki kare çıkarılıyor. Kalan 62 karenin dominolarla döşenemeyeceğini gösterin ve beyaz karelerden oluşan ve $\lvert N(S) \rvert < \lvert S \rvert$ olan bir $S$ kümesi bulun.
3. $2 \times n$ bir tahtanın $F_{n+1}$ döşemesi olduğunu gösterin. Burada $F_1 = F_2 = 1$ ve $F_{k+1} = F_k + F_{k-1}$ Fibonacci sayılarıdır.
:::

::: exercise exr:match-sdr {level=2}
1. 52 kartlık bir deste, her birinde 4 kart olan 13 yığına dağıtılıyor. Seçilen 13 kartın değerleri 13 farklı $A, 2, \dots, 10, J, Q, K$ değeri olacak biçimde her yığından bir kart seçilebileceğini gösterin.
2. $A_1, \dots, A_n$, $n$ elemanlı bir kümenin her biri $k \ge 1$ elemanlı alt kümeleri olsun ve her eleman bu kümelerin tam $k$ tanesinde bulunsun. Kümelerin farklı temsilcileri olduğunu gösterin.
:::

::: exercise exr:match-tutte-hall {level=2}
$G$, tarafları $X$ ve $Y$ olan ve @eq:match-tutte-condition koşulunu sağlayan bir iki parçalı çizge olsun.

1. $S \subseteq X$ için, $S$ içindeki her köşenin $G - N(S)$ çizgesinin tek köşeli bir bileşeni olduğunu gösterin. Buradan $\lvert S \rvert \le \lvert N(S) \rvert$ sonucunu çıkarın.
2. @thm:hall teoreminden $G$ çizgesinin bir mükemmel eşlemesi olduğunu çıkarın. Bu, @thm:tutte teoremini iki parçalı çizgeler için ispatlar.
:::

::: exercise exr:match-bipartite-compute {level=2 compute=true}
`examples/D1/matching` içindeki `Max` fonksiyonunu kullanın. Rastgele iki parçalı $G(n, n, p)$ çizgesinde, $x \in X$ ve $y \in Y$ olan $n^2$ tane $xy$ çiftinin her biri, bağımsız olarak $p$ olasılıkla bir ayrıttır.

1. $n = 100$ ve $p = (\ln n + c)/n$ olsun. $c = 0.5, 1, 1.5, 2$ için, her biri 2000 çizgeyle, mükemmel eşleme olasılığını tahmin edin.
2. Sonuçları, büyük $n$ için Erdős ve Rényi'nin bulduğu $e^{-2 e^{-c}}$ limitiyle karşılaştırın.
3. Derecesi 0 olan bir köşenin bulunma olasılığını tahmin edin ve madde 1 ile karşılaştırın. Bu size ne düşündürüyor?
:::

::: exercise exr:match-gs-compute {level=2 compute=true}
`examples/D1/galeshapley` içindeki `Match` fonksiyonunu kullanın. $2n$ kişinin her birine, her sıralama eşit olasılıklı olacak biçimde rastgele bir liste verin.

1. $n = 100$ ve $n = 1000$ için 200 çalıştırmadaki ortalama teklif sayısını bulun ve $n \ln n$ ile karşılaştırın.
2. Bir teklif edenin listesinde ve bir teklif alanın listesinde eşinin ortalama yerini bulun. Bunları $\ln n$ ve $n / \ln n$ ile karşılaştırın.
:::

::: exercise exr:match-konig-hall {level=3}
@thm:konig, @thm:hall teoreminden ispatlanmıştı. Karşıtını ispatlayın: @thm:konig teoremini kabul edin ve $G$ çizgesi @eq:match-hall-condition koşulunu sağlasın. $C$ bir en küçük köşe örtüsü olsun ve $S = X \setminus C$ olsun.

1. $N(S) \subseteq C \cap Y$ olduğunu gösterin.
2. Buradan $\lvert C \rvert \ge \lvert X \rvert$ olduğunu ve $G$ çizgesinin $X$'i örten bir eşlemesi olduğunu çıkarın.
:::

::: exercise exr:match-gs-optimal {level=3}
Bir kararlı eşleme $p$ ile $r$'yi eşliyorsa, $r$ teklif alanına $p$ teklif edeni için [mümkün]{.idx} denir.

1. Hiçbir teklif edenin, kendisi için mümkün olan bir teklif alan tarafından reddedilmediğini gösterin. (İpucu: böyle ilk reddi, yani $p$'nin $r$ tarafından $q$ lehine reddedilmesini ve $p$ ile $r$'yi eşleyen bir kararlı eşlemeyi inceleyin.)
2. Buradan @alg:gale-shapley algoritmasının, tekliflerin sırası ne olursa olsun, her teklif edene mümkün olan en iyi teklif alanı verdiğini çıkarın.
3. Bu eşlemede her teklif alanın, mümkün olan en kötü teklif edeni aldığını gösterin.
4. @fig:stable-blocking içindeki listelerin tek bir kararlı eşlemesi olduğunu göstermek için @exr:match-gs-run alıştırmasının 1. maddesini kullanın.
:::

::: exercise exr:match-tree-perfect {level=3}
1. Bir ağacın en çok bir mükemmel eşlemesi olduğunu gösterin. (İpucu: bir yaprak, komşusuyla eşlenmek zorundadır.)
2. Bir $T$ ağacının, ancak ve ancak her $v$ köşesi için $\operatorname{odd}(T - v) = 1$ ise bir mükemmel eşlemesi olduğunu gösterin.
:::

::: exercise exr:match-receiver-lies {level=3}
Üç teklif eden $A$, $B$, $C$ ve üç teklif alan $1$, $2$, $3$ için listeler şöyledir:
$$ A\colon 3, 2, 1 \quad B\colon 3, 2, 1 \quad C\colon 2, 3, 1 \qquad 1\colon C, B, A \quad 2\colon A, C, B \quad 3\colon C, A, B . $$

1. @alg:gale-shapley algoritmasını çalıştırın ve teklif alan $2$'nin eşini bulun.
2. Teklif alan $2$, $A, B, C$ biçiminde yanlış bir liste veriyor. Algoritmayı yeniden çalıştırın ve $2$'nin gerçekten daha çok tercih ettiği bir eş bulduğunu gösterin.
3. Gerçek listeler için bütün kararlı eşlemeleri bulun.
:::

::: exercise exr:match-birkhoff {level=4}
Bu alıştırma A1'deki matrisleri kullanır ve atlanabilir. Elemanları $a_{ij} \ge 0$ olan bir kare matriste her satırın ve her sütunun toplamı 1 ise matrise çift stokastik denir. Bir permütasyon matrisinin her satırında ve her sütununda bir tane 1, başka yerlerde 0 vardır. Birkhoff, 1946'da [@birkhoff1946] her çift stokastik $A$ matrisinin, $t_i > 0$ ve $t_1 + \dots + t_k = 1$ olmak üzere $t_1 P_1 + \dots + t_k P_k$ biçiminde permütasyon matrislerinin toplamı olduğunu ispatladı.

1. $a_{ij} > 0$ olduğunda $i$. satırı $j$. sütuna bağlayın. Bir $S$ satır kümesi için bu satırlardaki elemanları iki yolla toplayın ve $\lvert N(S) \rvert \ge \lvert S \rvert$ olduğunu gösterin.
2. $P$, bu çizgenin bir mükemmel eşlemesinin permütasyon matrisi olsun ve $t$, $A$ matrisinin $P$'nin birlerinin bulunduğu yerlerdeki en küçük elemanı olsun. $t < 1$ ise $(A - tP)/(1 - t)$ matrisinin çift stokastik olduğunu ve $A$'dan daha az sıfırdan farklı elemanı olduğunu gösterin. Teoremi sıfırdan farklı eleman sayısı üzerinden tümevarımla ispatlayın.
3. Satırları $(\tfrac12, \tfrac12, 0)$, $(0, \tfrac12, \tfrac12)$, $(\tfrac12, 0, \tfrac12)$ olan matrisi bu biçimde yazın.
:::
