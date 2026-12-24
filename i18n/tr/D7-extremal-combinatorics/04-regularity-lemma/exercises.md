---
title: Alıştırmalar
source: content/D7-extremal-combinatorics/04-regularity-lemma/exercises.md
source_hash: "870c15ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:szrl-three-densities {level=1}
$G$'nin köşeleri $1, \dots, 8$ olsun ve $i - j$ farkı 8 modülüne göre $1$, $-1$ ya da $4$ sayısına denk ise $i$ ile $j$ komşu olsun. $A = \{1, 2, 3, 4\}$ ve $B = \{5, 6, 7, 8\}$ olsun. $d(V, V)$, $d(A, B)$ ve $d(\{1, 4\}, \{5, 8\})$ değerlerini bulun. Son ikili hangi $\varepsilon$ değerleri için $(A, B)$ ikilisinin $\varepsilon$-düzenliliğine karşı bir tanıktır?
:::

::: exercise exr:szrl-complement {level=1}
1. $A$ ve $B$ ayrık olsun ve $(A, B)$ ikilisi $G$ içinde $\varepsilon$-düzenli olsun. $(A, B)$ ikilisinin $G$'nin tümleyeninde $1 - d(A, B)$ yoğunluğuyla $\varepsilon$-düzenli olduğunu gösterin.
2. Bunun $(V, V)$ ikilisi için yanlış olduğunu 2 köşeli bir çizgeyle gösterin.
:::

::: exercise exr:szrl-single-vertices {level=1}
$G$'nin $n$ köşesi ve $m$ ayrıtı olsun. Tek köşelere bölüntünün enerjisini bulun ve her bölüntünün enerjisinin en çok $\frac{2m}{n^2}$ olduğu sonucuna varın. 4-döngü için üç bölüntünün enerjilerini bulun: tek parça, karşılıklı köşelerden oluşan iki ikili ve tek köşeler.
:::

::: exercise exr:szrl-sparse-pair {level=1}
$0 < \varepsilon \le 1$ olsun. $d(A, B) \le \varepsilon^3$ olan bir $(A, B)$ ikilisinin $\varepsilon$-düzenli olduğunu gösterin. Aynısını $d(A, B) \ge 1 - \varepsilon^3$ için gösterin.
:::

::: exercise exr:szrl-slicing-constants {level=2}
$A$ ve $B$ ayrık ve $\lvert A \rvert = \lvert B \rvert$ olsun; $A_0 \subseteq A$ ve $B_0 \subseteq B$ kümelerinin her birinin $\rho \lvert A \rvert$ köşesi olsun. $A_0$'ın bütün köşelerini $B_0$'ın bütün köşelerine bağlayın. $A$ ile $B$ arasında başka ayrıt yoktur.

1. $\varepsilon = \frac{1}{4}$ ve $\rho = \frac{1}{8}$ olsun. $(A, B)$ ikilisinin $\varepsilon$-düzenli olduğunu gösterin.
2. $A' \supseteq A_0$ ve $B' \supseteq B_0$ kümeleri $A$ ve $B$'nin köşelerinin yarısını içersin. $d(A', B')$ değerini bulun ve $(A', B')$ ikilisinin $\frac{1}{4}$-düzenli olmadığını gösterin. Bunu @lem:szrl-slicing ile karşılaştırın.
3. $s \ge 2$ bir tam sayı olmak üzere $\varepsilon = s^{-2}$ olsun ve $\alpha$, $\varepsilon \le \alpha \le 1$ koşulunu sağlayan bir rasyonel sayı olsun. $\varepsilon$-düzenli bir ikili ve bu ikilinin, payı $\alpha$ olan ve $\frac{\varepsilon^{3/2}}{\alpha}$-düzenli bir ikili olmayan parçalarını bulun.
:::

::: exercise exr:szrl-random-pair {level=2}
$A$ ve $B$, her birinin $k$ köşesi olan ayrık kümeler olsun ve $0 \le p \le 1$ olsun. Her $a \in A$ köşesini her $b \in B$ köşesine $p$ olasılıkla bağlayın; bütün seçimler bağımsız olsun. $0 < \varepsilon \le 1$ olsun.

1. $(A, B)$ ikilisinin en az $1 - 2 \cdot 4^k e^{-\varepsilon^4 k^2 / 2}$ olasılıkla $\varepsilon$-düzenli olduğunu gösterin.
2. $\varepsilon = 0.1$ olsun. $k = 28\,000$ köşenin en az $0.99$ olasılık için yeterli olduğunu gösterin.
:::

::: exercise exr:szrl-variance {level=2}
$\mathcal{P}$, $n$ köşeli ve $m$ ayrıtlı $G$ çizgesinin köşe kümesinin bir bölüntüsü olsun. $u$ ve $v$ köşelerini bağımsız olarak, her birini $\frac{1}{n}$ olasılıkla seçin. $u \in V_i$ ve $v \in V_j$ ise $Z_{\mathcal{P}} = d(V_i, V_j)$ olsun.

1. $\mathbb{E}[Z_{\mathcal{P}}] = d(V, V)$ ve $q(\mathcal{P}) = d(V, V)^2 + \operatorname{Var}(Z_{\mathcal{P}})$ olduğunu gösterin.
2. $\mathcal{Q}$, $\mathcal{P}$'nin bir inceltmesi olsun. $\operatorname{Var}(Z_{\mathcal{Q}}) = \operatorname{Var}(Z_{\mathcal{P}}) + \mathbb{E}\big[ (Z_{\mathcal{Q}} - Z_{\mathcal{P}})^2 \big]$ olduğunu gösterin.
3. Ne zaman $q(\mathcal{P}) = \frac{2m}{n^2}$ olur? Bu durumda $G$ çizgesini betimleyin.
:::

::: exercise exr:szrl-unequal-parts {level=2}
$G$'nin $n$ köşesi olsun ve $\mathcal{P}$, $n - k + 1$ köşeli bir $W$ parçasından ve $k - 1$ tek köşeden oluşsun; burada $2 \le k \le n$.

1. Her $\varepsilon > 0$ için, parçaların $k^2$ sıralı ikilisinden en çok $2k - 1$ tanesinin $\varepsilon$-düzenli olmadığını gösterin. Demek ki $k \ge \frac{2}{\varepsilon}$ için bunlar, her $G$ çizgesinde en çok $\varepsilon k^2$ ikilidir.
2. $n \ge 40$ çift olsun, $G$ çizgesi $K_{n/2}$'nin iki ayrık kopyasından oluşsun ve $k - 1 \le \frac{n}{4}$ olsun. $\mathcal{P}$'nin @def:szrl-regular-partition anlamında $\frac{1}{3}$-düzenli olmadığını gösterin.
:::

::: exercise exr:szrl-sparse-graphs {level=2}
$0 < \varepsilon \le 1$ olsun ve $G$'nin $n$ köşesi ve $m$ ayrıtı olsun.

1. $2m \le \varepsilon^3 n^2$ ise tek parçalı bölüntünün $\varepsilon$-düzenli olduğunu gösterin. Bunun $m \le n^{1.9}$ ve $n \ge \left( \frac{2}{\varepsilon^3} \right)^{10}$ olan bütün çizgeler için geçerli olduğu sonucuna varın.
2. $m \le n^{1.9}$ olsun; $k$ ve $\delta > 0$ sayılarını sabit tutalım. Büyük $n$ için, $k$ parçaya her dengeli bölüntünün indirgenmiş çizgesinin, $\varepsilon$ ne olursa olsun, hiç ayrıtı olmadığını gösterin. Düzenlilik lemması böyle bir çizge hakkında bize ne söyler?
:::

::: exercise exr:szrl-four-cycles {level=2}
$G$'nin $n$ köşesi ve $m$ ayrıtı olsun ve $d = \frac{2m}{n^2}$ olsun.

1. $\hom(C_4, G) \ge d^4 n^4$ olduğunu Cauchy ve Schwarz eşitsizliğiyle ve özdeğer kullanmadan ispatlayın.
2. $G$'nin en az $d^4 n^4 - 2n^3$ etiketli 4-döngüsü olduğu sonucuna varın.
3. Madde 2'ye göre 100 köşeli ve 2500 ayrıtlı bir çizgenin en az kaç 4-döngüsü olmalıdır? $K_{50,50}$ çizgesinin kaç 4-döngüsü vardır?
:::

::: exercise exr:szrl-paley-17 {level=2}
1. 17 modülüne göre sıfırdan farklı kareleri listeleyin. $P(17)$ Paley çizgesinde dereceyi ve ortak komşu sayılarını bulun ve bunlardan $\hom(C_4, P(17))$ değerini hesaplayın.
2. Özdeğerleri katlılıklarıyla birlikte bulun ve aynı sayıyı bunlardan hesaplayın.
3. Her $n \equiv 1 \pmod 4$ asalı için $\hom(C_4, P(n)) = \left( \frac{n-1}{2} \right)^4 + \frac{(n-1)(n^2 + 6n + 1)}{16}$ olduğunu gösterin.
4. $P(17)$ çizgesinin kaç üçgeni vardır? (b) özelliğinden gelen $\frac{1}{6} \cdot \frac{17^3}{8}$ sayısıyla karşılaştırın.
:::

::: exercise exr:szrl-wrong-eigenvalues {level=2}
1. Çift $n$ için $G_n$ çizgesi $K_{n/2}$'nin iki ayrık kopyasından oluşsun. $2e(G_n) = \frac{1}{2} n^2 + o(n^2)$ olduğunu gösterin. @thm:szrl-quasirandom içindeki (a), (c), (d) ve (e) özelliklerinin her birini $p = \frac{1}{2}$ için doğrudan kontrol edin.
2. 3 ile bölünebilen $n$ için $T_n$, parçalarının büyüklüğü $\frac{n}{3}$ olan tam 3-parçalı çizge olsun. Özdeğerlerini bulun. $\lambda_2 = o(n)$ olduğunu, ama $T_n$ çizgelerinin $\frac{2}{3}$ yoğunluğuyla kuazi rastgele olmadığını gösterin. (e) özelliğinin hangi kısmı sağlanmaz?
:::

::: exercise exr:szrl-compute-energy {level=2 compute=true}
`examples/D7/regularity` içindeki `Hidden`, `Energy` ve `Greedy` fonksiyonlarını kullanın.

1. 60 köşeli dört gizli grup, 7 tohumu ve satırları $(0.8, 0.2, 0.5, 0.1)$, $(0.2, 0.7, 0.1, 0.6)$, $(0.5, 0.1, 0.3, 0.9)$ ve $(0.1, 0.6, 0.9, 0.2)$ olan olasılıkları alın. Tek parçayla başlayın ve `Greedy` fonksiyonunun altı adımını $\eta = 0.02$ ile çalıştırın. Enerjileri gizli grupların enerjisiyle karşılaştırın.
2. Aynısını $0.5$ olasılığı ve 7 tohumuyla 240 köşeli bir grup için yapın. Bu çizgede gizli grup olmadığını enerjilerden nasıl görebilirsiniz?
:::

::: exercise exr:szrl-lean-energy {level=2 lean=true}
Mathlib'de `P : Finpartition (univ : Finset V)` sonlu bir tipin bir bölüntüsüdür, `P.parts` parçalarının kümesidir ve `G.edgeDensity A B`, rasyonel sayı olarak $d(A, B)$ değeridir.

1. Mathlib'deki `P.energy G`, @def:szrl-energy ile verilen enerjiden nasıl farklıdır? Bunun en çok 1 olduğunu ispatlayın.
2. @def:szrl-energy ile verilen enerjiyi tanımlayın ve `V` boş değilse bunun en çok 1 olduğunu ispatlayın.
:::

::: exercise exr:szrl-several-graphs {level=3}
$G_1, \dots, G_r$ aynı $V$ köşe kümesi üzerinde çizgeler olsun. $0 < \varepsilon \le 1$ olsun.

1. Çizgelere bağlı olmayan bir $M(\varepsilon, r)$ sayısının ve $V$'nin en çok $M(\varepsilon, r)$ parçaya, her $G_t$ için $\varepsilon$-düzenli olan bir bölüntüsünün var olduğunu gösterin. ($r$ enerjiyi toplayın.) Adım sayısı $r$'ye nasıl bağlıdır?
2. Bir öğrenci @thm:szrl-regularity sonucunu her çizgeye uyguluyor ve $r$ bölüntünün ortak inceltmesini alıyor. Bunun başarısız olabileceğini gösterin: bütün büyük çift $n$ sayıları için $n$ köşeli öyle bir çizge vardır ki $\{V\}$ bu çizge için $\frac{1}{4}$-düzenlidir, ama köşe ikililerine bir bölüntü düzenli değildir. (Rastgele bir çizge alın.)
:::

::: exercise exr:szrl-equitable-refinement {level=3}
$0 < \varepsilon \le 1$ ve $m_0 \ge 1$ olsun. Şu özelliği taşıyan bir $M = M(\varepsilon, m_0)$ sayısının var olduğunu ispatlayın. $G$, $n \ge M$ köşeli bir çizge olsun ve $\mathcal{A}$, $V$'nin en çok $m_0$ parçalı bir bölüntüsü olsun. O zaman $k \le M$ parçalı öyle bir dengeli bölüntü vardır ki parçaların en çok $\varepsilon k^2$ sıralı ikilisi $\varepsilon$-düzenli değildir. Ayrıca en çok $\varepsilon k$ tanesi dışında bütün parçaları $\mathcal{A}$'nın parçalarının içinde kalır.

1. Tam olarak $k_0 = m_0 \lceil \frac{1}{\varepsilon} \rceil$ parçası olan ve $m_0$'dan az sayıda parçası $\mathcal{A}$'nın parçalarının içinde kalmayan bir dengeli bölüntü bulun.
2. @thm:szrl-equitable ispatının her adımında $\mathcal{Q}$ yerine onun $\mathcal{A}$ ile ortak inceltmesini koyun. Enerjiye ve parça sayısına ne olur?
3. $k_s$ sayılarını seçin ve ispatı bitirin.
:::

::: exercise exr:szrl-half-graph-count {level=3}
$H_n$ yarı çizge olsun.

1. $k \ge 1$ ve $n \ge 8k$ olsun. $H_n$'nin $2n$ köşesinin $k$ parçaya her dengeli bölüntüsünde $\frac{1}{16}$-düzenli olmayan sıralı ikililerin sayısının $\frac{k}{9}$'dan fazla olduğunu gösterin. (@prop:szrl-half-graph ispatındaki $I$ ve $J$ kümelerini kullanın. Kaç $x$ sayısı aynı $(P, Q)$ ikilisine ait olabilir?)
2. $k$ çift olsun ve $n$, $\frac{k}{2}$ ile bölünebilsin. $k$ parçaya öyle bir dengeli bölüntü bulun ki her $\varepsilon > 0$ için en çok $k$ sıralı ikili düzenli olmasın.
3. $n$ büyükse yarı çizgenin $\varepsilon$-düzenli bir bölüntüsü için en çok kaç parça gerekir? @prop:szrl-tower ile karşılaştırın.
:::

::: exercise exr:szrl-bipartite {level=3}
$0 \le p \le 1$ olsun. Her $n$ için $G_n$, her birinin $n$ köşesi olan $A_n$ ve $B_n$ taraflarına sahip iki parçalı bir çizge olsun ve $e(A_n, B_n) = pn^2 + o(n^2)$ olsun. $u, v \in A_n$ için $c(u, v) = \lvert N(u) \cap N(v) \rvert$ olsun. Aşağıdaki özelliklerin denk olduğunu ispatlayın.

(a) $\big\lvert e(X, Y) - p \lvert X \rvert \lvert Y \rvert \big\rvert$ ifadesinin bütün $X \subseteq A_n$ ve $Y \subseteq B_n$ üzerinden en büyük değeri $o(n^2)$'dir.

(b) $\sum_{u, v \in A_n} c(u, v)^2 \le p^4 n^4 + o(n^4)$.

(c) $\sum_{u, v \in A_n} \lvert c(u, v) - p^2 n \rvert = o(n^3)$.

(d) Her $\varepsilon > 0$ için $(A_n, B_n)$ ikilisi bütün büyük $n$ sayıları için $\varepsilon$-düzenlidir.

((c) özelliğinden (d) özelliğine geçmek için @prop:szrl-codegree-test sonucunu kullanın.)
:::

::: exercise exr:szrl-common-neighbors {level=4 source=alonduke1994}
$A$ ve $B$ boş olmayan köşe kümeleri, $a = \lvert A \rvert$, $b = \lvert B \rvert$ ve $d = d(A, B)$ olsun; $u, v \in A$ için $c(u, v) = \lvert N(u) \cap N(v) \cap B \rvert$ olsun. $0 < \varepsilon \le 1$ ve $\theta = \frac{\varepsilon^5}{16}$ olsun. Ortak komşular düzenliliği $\varepsilon$'un bir kuvveti farkıyla belirler [@alonduke1994]:

1. $\sum_{u, v \in A} \big( c(u, v) - d^2 b \big) \ge 0$ olduğunu gösterin.
2. $c(u, v) \le (d^2 + \theta) b$ eşitsizliğinin, en çok $\theta a^2$ tanesi dışında, $a^2$ sıralı $(u, v)$ ikilisinin hepsi için sağlandığını varsayın. $\sigma(A, B) \le 4 \theta a^2 b$ olduğunu gösterin ve $(A, B)$ ikilisinin $\varepsilon$-düzenli olduğu sonucuna varın.
3. Şimdi $(A, B)$ ikilisi $0 < \gamma \le 1$ olmak üzere $\gamma$-düzenli olsun. $\lvert c(u, v) - d^2 b \rvert \le 2 \gamma b$ eşitsizliğinin, en çok $4 \gamma a^2$ tanesi dışında bütün sıralı $(u, v)$ ikilileri için sağlandığını gösterin. (Derecesi tipik olan bir $u$'yu sabit tutun. $\lvert N(u) \cap B \rvert < \gamma b$ durumunu ayrıca ele alın.)
4. $c(u, v) > (d^2 + \theta) b$ olan sıralı $(u, v)$ ikililerinin sayısının ya $(A, B)$ ikilisinin $\varepsilon$-düzenli olduğunu ya da $\frac{\varepsilon^5}{64}$-düzenli olmadığını söylediği sonucuna varın.
:::

## Konuşalım

- Düzenlilik lemmasının, köşegenine göre simetrik olan büyük bir siyah beyaz resim hakkında ne söylediğini çizge teorisi bilmeyen bir arkadaşınıza açıklayın.
- Enerji, 4-döngülerin sayısı ve @prop:szrl-rectangles içindeki $\lVert f \rVert^2$ sayısı kare toplamlarıdır. Kareler, sayıların kendilerinin toplamının göstermediği neyi gösterir?
- *Öğretin.* 8 ve 8 köşeli yarı çizgeyi tahtaya bir matris olarak çizin. Sınıf satırları ve sütunları önce iki, sonra dört aralığa kessin ve düzgün bir gri olmayan blokları işaretlesin. Parçaların başka bir seçimi bunlardan kaçınabilir mi?
- Proje: Birkaç yüz köşeli gerçek bir ağ alın. `Greedy` fonksiyonunu birkaç $\eta$ değeriyle çalıştırın ve enerjinin adımlara göre grafiğini çizin. Aynı sayıda ayrıtı olan rastgele bir çizgeyle karşılaştırın. Parçaların bir anlamı var mı?
