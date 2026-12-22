---
title: "k-ortalamalar problemi"
source: content/C5-data-analysis/07-k-means/02-kmc-problem.md
source_hash: "b8beb152"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İyi bir kümenin noktaları merkezine yakındır. k-ortalamalar problemi bunu küçültülecek bir sayıya dönüştürür.

::: definition def:kmc-objective (k-ortalamalar problemi)
$x_1, \dots, x_n \in \mathbb{R}^p$ ve $1 \le k \le n$ olsun. Boş olmayan bir $C$ indis kümesi için ortalama $\bar x_C = \frac{1}{|C|} \sum_{i \in C} x_i$'dir ve
$$ W(C) = \sum_{i \in C} \lVert x_i - \bar x_C \rVert^2 , $$
ayrıca $W(\emptyset) = 0$'dır. En çok $k$ kümeye bir $\mathcal{C} = \{C_1, \dots, C_k\}$ bölüntüsünün **küme içi kareler toplamı** (within-cluster sum of squares) $W(\mathcal{C}) = W(C_1) + \dots + W(C_k)$'dir. $\mathbb{R}^p$'nin $M = (m_1, \dots, m_k)$ merkezleri için şunu da yazarız:
$$ W(\mathcal{C}, M) = \sum_{j=1}^{k} \sum_{i \in C_j} \lVert x_i - m_j \rVert^2 . $$
**k-ortalamalar problemi** (k-means problem), en çok $k$ kümeye bölüntüler arasında $W(\mathcal{C})$'si en küçük olan bir bölüntü ister; bu en küçük değer $W_k$'dir.
:::

::: lean def:kmc-objective
:::

Boş kümelere izin veririz, böylece $\ell_i \in \{1, \dots, k\}$ etiketleri her zaman bir bölüntü verir. Bu $W_k$'yi değiştirmez, çünkü aşağıda göreceğimiz gibi bir kümeyi bölmek $W$'yi hiçbir zaman yükseltmez.

## Ortalama en iyi merkezdir

::: proposition prop:kmc-mean (Ortalama, kareler toplamını minimize eder)
$y_1, \dots, y_m \in \mathbb{R}^p$'nin ortalaması $\bar y$ olsun. Her $c \in \mathbb{R}^p$ için
$$ \sum_{i=1}^{m} \lVert y_i - c \rVert^2 = \sum_{i=1}^{m} \lVert y_i - \bar y \rVert^2 + m \lVert \bar y - c \rVert^2 . $$ {#eq:kmc-mean}
Demek ki $c = \bar y$, soldaki toplamın en küçük olduğu tek noktadır.
:::

::: proof
$y_i - c = (y_i - \bar y) + (\bar y - c)$ yazın ve kareyi açın:
$$ \lVert y_i - c \rVert^2 = \lVert y_i - \bar y \rVert^2 + 2 (\bar y - c)^{\mathsf T} (y_i - \bar y) + \lVert \bar y - c \rVert^2 . $$
$i$ üzerinden toplayın. $\sum_i y_i = m \bar y$ olduğundan ortadaki terimler $2 (\bar y - c)^{\mathsf T} \sum_i (y_i - \bar y) = 0$ verir. Bu @eq:kmc-mean eşitliğidir. Son terimi $c \ne \bar y$ için pozitiftir.
:::

::: lean prop:kmc-mean
:::

Bu, noktalar üzerindeki düzgün dağılım için $E(Y - c)^2 = \operatorname{Var} Y + (EY - c)^2$ varyans özdeşliğidir. Bu bölümde üç kullanımı vardır.

Birincisi, bir kümenin kareler toplamı yalnızca kümenin içindeki uzaklıklara bağlıdır. $C$'nin noktaları için @eq:kmc-mean eşitliğinde $c = x_l$ alın; bu $\sum_{i \in C} \lVert x_i - x_l \rVert^2 = W(C) + |C| \lVert \bar x_C - x_l \rVert^2$ verir. $l \in C$ üzerinden toplamak $2 |C| W(C)$ verir, dolayısıyla
$$ W(C) = \frac{1}{2 |C|} \sum_{i \in C} \sum_{l \in C} \lVert x_i - x_l \rVert^2 . $$ {#eq:kmc-pairs}
Uzaklıkların kareleri, @thm:dmx-gram-distance gereğince Gram matrisinden gelir. Demek ki bir program $W$'yi noktalar olmadan, Öklid uzaklıklarının kareleri matrisinden bulabilir.

İkincisi, toplam kareler toplamı ayrılır. $\bar x$ bütün noktaların ortalaması ve $S$ örneklem kovaryansı ile $T = \sum_i \lVert x_i - \bar x \rVert^2 = (n - 1) \operatorname{tr} S$ olsun. Her küme için @eq:kmc-mean eşitliğinde $c = \bar x$ alın ve toplayın:
$$ T = W(\mathcal{C}) + B(\mathcal{C}) , \qquad B(\mathcal{C}) = \sum_{j=1}^{k} |C_j| \, \lVert \bar x_{C_j} - \bar x \rVert^2 . $$ {#eq:kmc-total}
$T$ toplamı bölüntüye bağlı değildir. Demek ki $W$'si en küçük olan bölüntü, aynı zamanda ortalamaları $\bar x$'ten, büyüklüklerle ağırlıklandırılmış olarak, en uzakta olan bölüntüdür. Standartlaştırılmış penguenler için $T = 341 \cdot 4 = 1364$'tür. @fig:kmc-opening içindeki kümeler için $W = 378.28$ ve $B = 985.72$'dir, yani toplamın $\%72.3$'ünü tutarlar.

Üçüncüsü, @eq:kmc-mean eşitliğinde, ayrık iki küme olan $A$'nın noktaları ve $B$'nin noktaları için $c = \bar x_{A \cup B}$ alın. Bu $W(A \cup B) \ge W(A) + W(B)$ verir. Demek ki bir kümeyi bölmek $W$'yi hiçbir zaman yükseltmez ve $W_1 \ge W_2 \ge \dots \ge W_n = 0$'dır.

## Verilen merkezler için en iyi bölüntü

::: definition def:kmc-voronoi (Voronoi hücreleri ve bölüntüsü)
$M = (m_1, \dots, m_k)$, $\mathbb{R}^p$'de merkezler olsun. $m_j$'nin **Voronoi hücresi** (Voronoi cell) şudur:
$$ V_j = \{ x \in \mathbb{R}^p : \lVert x - m_j \rVert \le \lVert x - m_l \rVert \text{, her } l = 1, \dots, k \} . $$
Noktaların $M$ için **Voronoi bölüntüsü** (Voronoi partition), $x_i$'yi, $x_i \in V_j$ olan en küçük $j$ için $C_j$ kümesine koyar. Demek ki her nokta en yakın bir merkeze, eşitlikte indisi en küçük olana gider. Şunu yazarız:
$$ \varphi(M) = \sum_{i=1}^{n} \min_{1 \le j \le k} \lVert x_i - m_j \rVert^2 . $$ {#eq:kmc-phi}
:::

::: lean def:kmc-voronoi
:::

$\lVert x - m_j \rVert^2 \le \lVert x - m_l \rVert^2$ eşitsizliği $2 (m_l - m_j)^{\mathsf T} x \le \lVert m_l \rVert^2 - \lVert m_j \rVert^2$ olarak okunur. $m_l \ne m_j$ için bu, $m_j$ ile $m_l$'ye aynı uzaklıktaki noktaların hiperdüzlemiyle sınırlanan kapalı bir yarı uzaydır. Demek ki $V_j$ en çok $k - 1$ yarı uzayın kesişimidir, yani dışbükey bir çokyüzlüdür. Düzlemde hücrelerin sınırları, @fig:kmc-voronoi içindeki gibi, merkez çiftlerinin orta dikmeleri üzerindedir.

::: figure fig:kmc-voronoi {fig=c5-kmc-voronoi width=0.8}
Bir dikdörtgende düzgün dağılmış altmış nokta ve büyük noktalarla çizilen üç merkezin, $c_1 = (1.5, 1)$, $c_2 = (4.5, 1.5)$ ve $c_3 = (2.5, 3.2)$'nin Voronoi hücreleri. Her noktanın işareti hücresinin işaretidir ve hücrelerde 20, 25 ve 15 nokta vardır. İçi boş kareler her hücrenin noktalarının ortalamalarıdır. Merkezlere göre maliyet $W(\mathcal{C}, M) = 89.59$'dur ve ortalamalara göre $W(\mathcal{C}) = 81.07$'ye düşer.
:::

::: proposition prop:kmc-voronoi (Verilen merkezler için Voronoi bölüntüsü en iyisidir)
$M = (m_1, \dots, m_k)$ merkezler olsun.

1. En çok $k$ kümeye her $\mathcal{C}$ bölüntüsü için $W(\mathcal{C}, M) \ge \varphi(M)$'dir ve $M$'nin Voronoi bölüntüsü için eşitlik sağlanır.
2. $\varphi$'nin bütün $M \in (\mathbb{R}^p)^k$ üzerindeki en küçük değeri $W_k$'dir ve optimal bir bölüntünün kümelerinin ortalamaları bu değere ulaşır.
:::

::: proof
1\. madde için, terimleri bir nokta için karşılaştırın. $x_i$, $C_j$ içindeyse $W(\mathcal{C}, M)$'deki terimi $\lVert x_i - m_j \rVert^2 \ge \min_l \lVert x_i - m_l \rVert^2$'dir; sağdaki, onun $\varphi(M)$'deki terimidir. Voronoi bölüntüsü her noktayı en yakın bir merkeze koyar, dolayısıyla bütün terimler eşittir.

2\. madde için, $\mathcal{C}$ herhangi bir bölüntü olsun ve $M$ onun kümelerinin ortalamalarını, boş bir küme için ise herhangi bir noktayı içersin. O zaman 1. madde gereğince $W(\mathcal{C}) = W(\mathcal{C}, M) \ge \varphi(M)$'dir. Demek ki optimal bir bölüntü için $W_k \ge \varphi(M)$'dir. Şimdi $M$ herhangi merkezler, $\mathcal{V}$ de onların Voronoi bölüntüsü olsun. 1. madde ve her kümeye uygulanan @prop:kmc-mean gereğince
$$ \varphi(M) = W(\mathcal{V}, M) \ge W(\mathcal{V}) \ge W_k . $$
İki eşitsizlik birlikte $\min_M \varphi(M) = W_k$ verir ve bu değere optimal bir bölüntünün ortalamalarında ulaşılır.
:::

::: lean prop:kmc-voronoi
:::

@fig:kmc-voronoi içinde merkezler hücrelerinin ortalamaları değildir ve onları ortalamalara taşımak maliyeti 89.59'dan 81.07'ye düşürür. Yeni merkezlerin yeni hücreleri vardır ve bazı noktalar hücre değiştirir. @sec:kmc-lloyd, hiçbir şey değişmeyene kadar iki adımı yineler.

## Problemin tamamı zordur

Dasgupta, $p$ boyutu girdinin bir parçası olduğunda $k = 2$ ile k-ortalamalar probleminin NP-zor olduğunu ispatladı [@dasgupta2008]. Aloise, Deshpande, Hansen ve Popat aynı olgunun kısa bir ispatını verdi [@aloise2009]. Demek ki bütün veriler için $W_2$'yi $n$ ve $p$'ye göre polinom zamanda bulan hiçbir program bilinmiyor.

Bazı özel durumlar kolaydır. Doğru üzerinde, yani $p = 1$ iken, her Voronoi hücresi bir aralıktır; dolayısıyla optimal bir küme, sıralanmış noktaların ardışık bir dizisidir. O zaman sıralanmış noktalar üzerinde dinamik programlama $W_k$'yi $O(k n^2)$ işlemde bulur.

::: check chk:kmc-problem
1. Doğru üzerindeki üç nokta 0, 1 ve 5'tedir. $\{0, 1\}, \{5\}$ bölüntüsünün $W$'sini iki yolla, ortalamayla ve @eq:kmc-pairs ile bulun.
2. Bütün noktalar aynı vektörle ötelendiğinde $W(\mathcal{C})$'nin değişmediğini, bütün noktalar bir $a$ sayısıyla çarpıldığında ise $a^2$ ile çarpıldığını gösterin.
3. İki merkez $m_1 = (0, 0)$ ve $m_2 = (2, 0)$'dır. Voronoi hücrelerini tarif edin ve $(1, 5)$ noktasının nereye gittiğini söyleyin.
:::
