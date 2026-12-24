---
title: Liflenmeler
source: content/G9-differential-topology/05-tubular-neighbourhoods/08-tubn-ehresmann.md
source_hash: "8469b2e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir batırma, kaynağının her noktasının yakınında bir izdüşüm gibi görünür. Hedefinin her noktasının yakınında da bir izdüşüm müdür? Bu soru, bütün bir lifin yakınında bir çarpım yapısı ister ve bir lif büyük olabilir. Kompakt lifler de yetmez, çünkü lifin yakınlarında kaynağın bir parçası eksik olabilir. Doğru koşul, dönüşümün has olmasıdır.

## Has batırmalar

Hatırlayın: her kompakt kümenin ters görüntüsü kompakt ise $p \colon E \to B$ bir [[proper-map|has dönüşüm]] olur. Bir manifolda giden has bir dönüşüm kapalıdır: $p(x_j) \to b$ ise $x_j$ noktaları kompakt bir kümenin ters görüntüsünde bulunur, bu yüzden bir alt dizi $b$ üzerindeki bir noktaya yakınsar.

::: theorem thm:tubn-ehresmann (Ehresmann'ın liflenme teoremi) {lean="none: Mathlib has fibre bundles, and no theorem on proper submersions"}
$B$ sınırı olmayan bağlantılı bir manifold, $E \neq \emptyset$ de sınırı olan ya da olmayan bir manifold olsun. $p \colon E \to B$, $\partial E$'ye kısıtlaması da bir batırma olan, pürüzsüz ve has bir batırma olsun.

1. Her $b \in B$ noktasının bir $U$ komşuluğu ve bir $\Psi \colon p^{-1}(b) \times U \to p^{-1}(U)$ difeomorfizması vardır, öyle ki $p(\Psi(x, u)) = u$ olur.
2. $p$ dönüşümü örtendir. Lifleri, sınırı $p^{-1}(b) \cap \partial E$ olan kompakt manifoldlardır ve hepsi birbirine difeomorftur.
:::

Bu teoreme **Ehresmann liflenme teoremi** (Ehresmann's fibration theorem) denir. Madde 1, $p$'nin pürüzsüz bir lif demeti olduğunu söyler.

::: proof
*Lifler.* $F = p^{-1}(b)$ olsun. $F$ kompakttır. $p$ ve $p|_{\partial E}$ batırma olduğundan, $\{b\}$ noktası için @thm:trnv-preimage-boundary gereğince $F$, sınırı $F \cap \partial E$ olan bir manifolddur.

*Koordinat alanlarının yükseltilmesi.* $O$, $b$'nin bir haritayla $\mathbb{R}^m$ ile özdeşleştirilen bir komşuluğu olsun; burada $b = \mathbf{0}$ olsun. $\partial_1, \dots, \partial_m$ koordinat alanları olsun. $p^{-1}(O)$ üzerinde öyle pürüzsüz $V_1, \dots, V_m$ alanları arıyoruz ki şunlar sağlansın:
$$ dp(V_i) = \partial_i , \qquad V_i \text{ şuna teğet: } \partial E \text{, şunun noktalarında: } \partial E . $$ {#eq:tubn-lift}
$E$'nin bir $x$ iç noktasının yakınında $p$'nin bir izdüşüm olduğu koordinatlar vardır ve koordinat alanlarını alırız. Bir $x \in \partial E$ noktasının yakınında, son koordinatı $s \geq 0$ olan bir yarı uzaya giden bir harita kullanın. $p|_{\partial E}$ kısıtlaması bir batırmadır, bu yüzden $\partial E$ üzerinde $x$ yakınında $dp(W_i) = \partial_i$ koşulunu sağlayan $W_i$ alanları vardır. Bunları $s$'ye göre sabit olacak şekilde genişletin. O zaman $dp(W_i) = \sum_j A_{ij} \partial_j$ olur; burada $A$, $s = 0$ için birim matris olan pürüzsüz bir matristir. Demek ki $A$, $x$ yakınında tersinirdir ve $\sum_j (A^{-1})_{ij} W_j$ alanları @eq:tubn-lift koşullarını sağlar. Şimdi yerel çözümleri bir birimin ayrışımı ile toplayın. @eq:tubn-lift koşullarının çözümlerinin dışbükey bir bileşimi yine bir çözümdür.

*Akışlar.* $Q = (-1, 1)^m$ olsun ve $\chi \colon \mathbb{R}^m \to [0, 1]$, kompakt destekli, pürüzsüz ve $Q$ üzerinde $\chi = 1$ olan bir fonksiyon olsun. $E$'ye sıfırla genişletilen $(\chi \circ p) V_i$ alanı $p^{-1}(\operatorname{supp} \chi)$ kümesinin dışında sıfırdır ve $p$ has olduğundan bu küme kompakttır. @lem:tubn-time-flow gereğince bu alanın bütün zamanlar için bir $\theta^i$ akışı vardır. $x \in p^{-1}(Q)$ için $p(\theta^i_s(x))$ noktası, $Q$ içinde olduğu sürece $\partial_i$ yönünde $1$ hızıyla hareket eder. Şöyle tanımlayın:
$$ \Psi(x, u) = \theta^m_{u_m} \circ \dots \circ \theta^1_{u_1}(x) \qquad \text{şunlar için: } x \in F, \ u \in Q . $$ {#eq:tubn-trivialization}
$\mathbf{0}$ üzerindeki nokta önce $(u_1, 0, \dots, 0)$ üzerindeki bir noktaya, sonra $(u_1, u_2, 0, \dots, 0)$ üzerindeki bir noktaya gider ve bu böyle sürer. Demek ki $p(\Psi(x, u)) = u$ olur. $\Psi$ dönüşümü pürüzsüzdür ve
$$ y \mapsto \bigl( \theta^1_{-u_1} \circ \dots \circ \theta^m_{-u_m}(y), \ u \bigr) , \qquad u = p(y) , $$ {#eq:tubn-trivialization-inverse}
dönüşümü $p^{-1}(Q)$ üzerinde pürüzsüz bir terstir. Bu, madde 1'i ispatlar.

*Madde 2.* $p(E)$ görüntüsü, $p$ bir batırma olduğundan açıktır, $p$ has olduğundan kapalıdır ve boş değildir. Demek ki $p(E) = B$ olur. Madde 1 gereğince, lifi $F$'ye difeomorf olan $b'$ noktalarının kümesi açıktır ve tümleyeni de açıktır. $B$ bağlantılı olduğundan bu küme $B$'dir.
:::

Sınırı olmayan kompakt bir $E$ için geriye yalnız bir koşul kalır: bağlantılı bir manifolda giden her batırma bir demettir. $\dim E = \dim B$ ise lifler sonlu kümelerdir ve $p$ sonlu sayıda yaprağı olan bir örtüdür.

::: example ex:tubn-hopf-bundle (Yeniden Hopf dönüşümü)
$S^3 \to S^2$ Hopf dönüşümü bir batırmadır (@prop:sie-hopf-map) ve $S^3$ kompakttır. Demek ki bu dönüşüm, hiçbir hesap gerekmeden, lifi $S^1$ olan bir demettir. Bir çarpım değildir, çünkü $S^3$ basit bağlantılıdır, $S^2 \times S^1$ ise değildir.
:::

## Neler ters gidebilir

::: example ex:tubn-not-proper (Has olma koşulu olmadan)
$E = \mathbb{R}^2 \setminus \{(0, 0)\}$ ve $p(x, y) = x$ olsun. Bu, $\mathbb{R}$ üzerine örten bir batırmadır. $0$ üzerindeki lif iki yarı doğrunun birleşimidir ve diğer her lif bir doğrudur. Demek ki birbirine difeomorf olmayan lifler vardır ve $p$, $0$ yakınında bir demet değildir. İspattaki $\partial_1$ alanının yükseltmesi $\partial/\partial x$ alanıdır ve bunun $(-1, 0)$ noktasından çıkan akış çizgisi $1$ süre sonra delikte biter. $x$'in hiçbir kesme fonksiyonu bunu önlemez, çünkü $p^{-1}([-1, 1])$ kompakt değildir.
:::

::: example ex:tubn-annulus-projection (Sınır üzerindeki koşul)
$E$, düzlemdeki $1 \leq x^2 + y^2 \leq 4$ dairesel halkası olsun ve $B = (-2, 2)$ aralığı üzerinde $p(x, y) = x$ olsun. $p \colon p^{-1}(B) \to B$ dönüşümü has bir batırmadır. $|x| < 1$ için lifin iki bileşeni, $1 < |x| < 2$ için bir bileşeni vardır. $p$'nin iç çembere kısıtlaması $(1, 0)$ ve $(-1, 0)$ noktalarında batırma değildir ve lif tam da orada değişir. $(-1, 1)$ üzerinde ve $(1, 2)$ üzerinde teorem uygulanır.
:::

::: pitfall pit:tubn-critical (Kritik noktalar)
Teorem, $E$'nin her noktasında bir batırma ister. $S^1$'den $S^1$'e giden $z \mapsto z^2$ dönüşümü bir örtüdür. Riemann küresinin $z \mapsto z^2$ dönüşümü has ve örtendir, ama $0$ ve $\infty$ noktalarında kritiktir; orada lif iki nokta değil, bir noktadır. Kritik değerleri ve ters görüntülerini çıkarın, dönüşüm bir demet olur.
:::

Kapalı bir manifold üzerindeki bir $f \colon M \to \mathbb{R}$ dönüşümünün her zaman kritik noktaları vardır, bu yüzden hiçbir zaman bir demet değildir. Ama komşu iki kritik değer arasında teorem geçerlidir: regüler değerlerden oluşan açık bir aralık üzerinde $f$ bir demettir. Üstelik bir çarpımdır, çünkü yükseltilmiş alanın akışı bütün aralığı kateder. Bölüm 6 bu olgudan başlar ve kritik değerlerde ne olduğunu inceler.

::: check chk:tubn-ehresmann
1. $p|_{\partial E}$ kısıtlamasının bir batırma olduğunu varsaymazsak, has bir batırma için ispatın hangi adımı başarısız olur?
2. $S^2$'den $S^1$'e giden bir batırma var mıdır? $\mathbb{R}$'ye bir yükseltme kullanın.
3. $p \colon E \to B$, $B$ bağlantılı ve $\dim E = \dim B$ olmak üzere has bir batırma olsun ve bir lif tek bir noktadan oluşsun. $p$'nin bir difeomorfizma olduğunu gösterin.
:::
