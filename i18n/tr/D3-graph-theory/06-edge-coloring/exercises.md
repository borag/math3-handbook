---
title: Alıştırmalar
source: content/D3-graph-theory/06-edge-coloring/exercises.md
source_hash: "f5c1fd4c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ecol-small {level=1 compute=true}
$C_n$ döngü çizgesinin, $K_{1,n}$ yıldızının, $K_{2,3}$'ün, prizmanın ve dış döngüsünde $n \ge 4$ köşe bulunan $W_n$ tekerleğinin kromatik indeksini bulun. Prizma, $abc$ ve $a'b'c'$ üçgenlerinden ve $aa'$, $bb'$, $cc'$ ayrıtlarından oluşan kübik çizgedir. Küçük $n$ değerleri için sonuçlarınızı `examples/D3/edgecolor` içindeki `ChromaticIndex` ile kontrol edin.
:::

::: exercise exr:ecol-line-k4 {level=1}
1. $L(K_4)$ çizgesinin $K_{2,2,2}$ oktahedronu olduğunu gösterin.
2. $S$, bir çizgenin, herhangi iki ayrıtı bir uç paylaşan bir ayrıt kümesi olsun. $S$'nin bütün ayrıtlarının ortak bir köşe içerdiğini ya da $S$'nin bir üçgenin ayrıtları olduğunu gösterin.
3. $\Delta(G) \ge 3$ olan her $G$ çizgesi için $\omega(L(G)) = \Delta(G)$ olduğunu çıkarın.
:::

::: exercise exr:ecol-k33 {level=1 compute=true}
$K_{3,3}$ çizgesinin tarafları $\{a_1, a_2, a_3\}$ ve $\{b_1, b_2, b_3\}$ olsun. $1, 2, 3$ renkleriyle yapılan bir ayrıt boyama $c$ için $c(a_i b_j)$ değerini $3 \times 3$ bir tablonun $i$. satırına ve $j$. sütununa yazın. Bunun, bu ayrıt boyamalar ile 3. mertebeden Latin kareler arasında birebir örten bir eşleme verdiğini gösterin ve bunları sayın. Sayımı `Proper` kullanan kısa bir programla kontrol edin.
:::

::: exercise exr:ecol-complete {level=2}
1. Çift $n$ için $\chi'(K_n) = n - 1$ ve tek sayı olan $n$ için $\chi'(K_n) = n$ olduğunu gösterin. @thm:fctr-complete-one-factorization ve @thm:ecol-overfull sonuçlarını kullanın.
2. $n \ge 5$ tek sayı ise $K_n - e$ çizgesinin ikinci sınıf olduğunu gösterin. $n = 3$ için ne olur?
:::

::: exercise exr:ecol-cut-vertex {level=2}
$G$, bir $v$ kesim köşesi olan ve $r \ge 1$ için $r$-düzenli bir çizge olsun. $G$'nin ikinci sınıf olduğunu gösterin. $G - v$ çizgesinin, $v$'nin bir komşusunu içeren bir $C$ bileşenini ve $|C|$'nin paritesini düşünün.
:::

::: exercise exr:ecol-petersen-line {level=2 compute=true}
$P$ Petersen çizgesi olsun. $L(P)$ çizgesinin köşe ve ayrıt sayısını ve derecelerini bulun. $\omega(L(P))$ değerini bulmak için @exr:ecol-line-k4 alıştırmasını kullanın ve $\chi(L(P))$ değerini bulun. Cevaplarınızı `LineGraph` ve `Colorable` ile kontrol edin.
:::

::: exercise exr:ecol-hamiltonian-tait {level=2}
Hamilton döngüsü olan bir kübik çizgenin bir Tait boyaması olduğunu gösterin. @exr:ecol-small alıştırmasındaki prizmanın ve $Q_3$ küpünün Hamilton döngüleri olduğunu gösterin.
:::

::: exercise exr:ecol-greedy-bad {level=2}
Açgözlü ayrıt boyama, ayrıtları verilen bir sırayla alır ve her ayrıta, iki ucunda da önceki hiçbir ayrıtın taşımadığı en küçük rengi verir. Her $\Delta \ge 2$ için, en büyük derecesi $\Delta$ olan bir ağaç ve ayrıtlarının açgözlü yöntemin $2\Delta - 1$ renk kullandığı bir sırası olduğunu gösterin. Demek ki @prop:ecol-greedy-bound sınırı, açgözlü yöntem için en iyi sınırdır.
:::

::: exercise exr:ecol-shannon-sharp {level=2}
1. En büyük derecesi $\Delta$ olan Shannon üçgeninin $\chi' = \lfloor 3\Delta/2 \rfloor$ olduğunu ve tek sayı olan $\Delta$ için katlılığının $\mu = (\Delta + 1)/2$ olduğunu gösterin.
2. $\Delta$ tek sayı ise @thm:ecol-vizing-multigraph sınırının bu çoklu çizge için gerçek değerden bir fazla olduğunu gösterin.
3. @thm:ecol-vizing-multigraph teoreminin, $\mu \le \Delta/2$ olan her çoklu çizge için @thm:ecol-shannon teoremini verdiğini gösterin.
:::

::: exercise exr:ecol-konig-hall {level=3}
@thm:ecol-konig için üçüncü bir ispat verin. $G$, tarafları $X$ ve $Y$ olan ve $\Delta = \Delta(G) \ge 1$ olan iki parçalı bir çizge olsun.

1. $X$ içindeki derecesi $\Delta$ olan bütün köşeleri örten bir $M_X$ eşlemesini bulmak için Hall teoremini (@thm:hall) kullanın. Aynı biçimde $Y$ için bir $M_Y$ eşlemesi bulun.
2. $M_X \cup M_Y$ kümesinin her bileşeni bir yol ya da çift uzunlukta bir döngüdür. Derecesi $\Delta$ olan bütün köşeleri örten tek bir eşleme elde etmek için her bileşenden ayrıtlar seçin.
3. Bu eşlemeyi çıkarın ve $\Delta$ üzerinden tümevarım kullanın.
:::

::: exercise exr:ecol-rotation {level=3}
@lem:ecol-fan-rotation lemmasını ispatlayın.
:::

::: exercise exr:ecol-parity-lemma {level=3}
$G$, bir Tait boyaması olan kübik bir çizge ve $S$ bir köşe kümesi olsun. Her renk için, bir ucu $S$ içinde ve bir ucu $S$ dışında olan o renkteki ayrıtların sayısının $|S|$ ile aynı paritede olduğunu gösterin. Köprüsü olan bir kübik çizgenin Tait boyaması olmadığını çıkarın.
:::

::: exercise exr:ecol-petersen-parity {level=3}
Petersen çizgesini Bölüm 4'teki gibi numaralandırın: $u_0 u_1 u_2 u_3 u_4$ dış döngüsü, $v_i v_{i+2}$ iç ayrıtları ve $u_i v_i$ kolları, indisler mod 5. Bir Tait boyaması olduğunu varsayın.

1. Bir rengin üç kolda, diğer iki rengin de birer kolda olduğunu göstermek için $S = \{u_0, \dots, u_4\}$ ile @exr:ecol-parity-lemma alıştırmasını kullanın.
2. 1 rengi üç kolda olsun ve diğer iki kol $u_j v_j$ ile $u_k v_k$ olsun. $u_j u_k$ ve $v_j v_k$ ayrıtlarının ikisinin de 1 renginde olduğunu gösterin.
3. Bir çelişki elde edin.
:::

::: exercise exr:ecol-petersen-vertex {level=3}
$P$ Petersen çizgesi ve $v$ bir köşe olsun.

1. $P - v$ çizgesinin ikinci sınıf olduğunu gösterin. Bir eşlemenin örttüğü köşelerin sayısının paritesini kullanın.
2. $P - v$ çizgesinin $\Delta(H) = 3$ olan hiçbir $H$ alt çizgesinin aşırı dolu olmadığını gösterin. Demek ki @thm:ecol-overfull teoremi, $P - v$ çizgesinin sınıfını açıklamaz.
:::

::: exercise exr:ecol-konig-paper {level=4}
D. Kőnig 1916'da düzenli iki parçalı çizgelerin 1-faktörizasyonu olduğunu ispatladı ve ayrıt boyama teoremini bu olgudan çıkardı [@konig1916]. Onun adımı, @sec:ecol-konig içindeki gibi düzenli bir üst çizgedir, ama çoklu ayrıt içermez. $G$, en büyük derecesi $\Delta$ ve en küçük derecesi $\delta < \Delta$ olan iki parçalı bir çizge olsun. $G$'nin, tarafları yer değiştirmiş ikinci bir $G'$ kopyasını alın ve derecesi $\Delta$'dan küçük her $x$ köşesini kopyası $x'$ ile birleştirin. Sonucun, $G$'yi içeren, en küçük derecesi $\delta + 1$ olan basit bir iki parçalı çizge olduğunu gösterin. $G$'nin $\Delta$-düzenli basit bir iki parçalı çizgenin alt çizgesi olduğunu çıkarın.
:::

::: exercise exr:ecol-misra-paper {level=4}
J. Misra ve D. Gries, @alg:ecol-misra-gries algoritmasını $O(mn)$ çalışma süresiyle verdi [@misra1992].

1. Yelpazenin büyümesini, son köşesinde boş olan bir $d$ rengi $u$ köşesinde boş olur olmaz ya da yelpazedeki bir $w$ için $uw$ ayrıtının rengi olur olmaz durdurun. @thm:ecol-misra-gries ispatının yine çalıştığını gösterin.
2. Her $x$ köşesi ve her $\gamma$ rengi için $c(xy) = \gamma$ olan $y$ komşusunu ya da hiçbirinin olmadığını veren bir tablo tutun. Her köşedeki boş renklerin bir listesini de tutun. O zaman algoritmanın bir adımının $O(n)$ sürede yapıldığını gösterin.
:::

::: exercise exr:ecol-shannon-paper {level=4}
Shannon sınırının [@shannon1949] çift $\Delta$ için 2-faktörlerle kısa bir ispatı vardır.

1. $G$, en büyük derecesi çift $\Delta$ olan, ilmeksiz bir çoklu çizge olsun. $G$'nin, ilmeksiz $\Delta$-düzenli bir çoklu çizgenin alt çizgesi olduğunu gösterin. $G$'nin iki kopyasını kullanın.
2. $G$'nin ayrıtlarını $3\Delta/2$ renkle boyamak için, Euler turlarıyla yapılan ispatı ilmeksiz çoklu çizgelerde de çalışan @cor:fctr-two-factorable sonucunu kullanın.
3. Bu yöntem, $\Delta$ tek sayı olduğunda neden daha zayıf bir sınır verir?
:::

::: exercise exr:ecol-holyer-paper {level=4}
Holyer'in makalesi [@holyer1981] köşe boyamaları hakkında da bir sonuç verir.

1. @thm:ecol-holyer teoremindeki problemin NP içinde olduğunu gösterin.
2. Kübik bir çizgenin ayrıt çizgesinin 4-düzenli olduğunu gösterin.
3. @thm:ecol-holyer teoreminden, 4-düzenli bir çizgenin üç renkle köşe boyamasının olup olmadığına karar vermenin NP-tam olduğunu çıkarın.
:::
