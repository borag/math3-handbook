---
title: Alıştırmalar
source: content/D7-extremal-combinatorics/01-turan-stability/exercises.md
source_hash: "7a541162"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:tstb-turan-plus-edge {level=1}
$T_2(8)$ çizgesine bir ayrıt ekleyin. Yeni çizgenin kaç üçgeni vardır? Bu sayıyı @thm:tstb-rademacher ve @eq:tstb-moon-moser ile karşılaştırın. Sonra $T_3(9)$ çizgesine bir ayrıt ekleyin ve 4 köşeli tam alt çizgeleri sayın.
:::

::: exercise exr:tstb-five-vertices {level=1}
5 köşesi ve 5 ayrıtı olan, üçgen içermeyen bütün çizgeleri izomorfizma farkıyla bulun. Her birini iki parçalı yapmak için kaç ayrıt silinmelidir?
:::

::: exercise exr:tstb-prism {level=1}
Prizmanın $1, 2, 3$ ve $1', 2', 3'$ olmak üzere iki üçgeni ve $11'$, $22'$, $33'$ ayrıtları vardır. Prizmanın $T_2(6) = K_{3,3}$ çizgesine @def:tstb-edit-distance anlamındaki uzaklığını bulun.
:::

::: exercise exr:tstb-23-edges {level=1}
10 köşesi ve 23 ayrıtı olan bir çizgenin hiç üçgeni yoktur. @thm:tstb-furedi gereğince kaç silme onu iki parçalı yapar? @thm:tstb-efps hangi sayıyı verir? @prop:tstb-nonbipartite ne söyler?
:::

::: exercise exr:tstb-dense-conjecture {level=1}
@thm:tstb-efps yardımıyla, @rem:tstb-conjecture içindeki sanıyı $m \ge \frac{n^2}{5}$ ayrıtlı çizgeler için ispatlayın. Bu aralıktaki hangi $m$ değerleri için ispat $\frac{n^2}{25}$ sayısının tamamını verir?
:::

::: exercise exr:tstb-rademacher-sharp {level=2}
$n \ge 3$ ve $0 \le q \le \lceil n/2 \rceil - 1$ olsun.

1. $n$ köşesi, $\lfloor n^2/4 \rfloor + q$ ayrıtı ve tam $q \lfloor n/2 \rfloor$ üçgeni olan bir çizge bulun. Buradan, @thm:tstb-rademacher ile verilen sınıra her $n \ge 3$ için ulaşıldığı sonucunu çıkarın.
2. $n \ge 5$ tek sayı olsun. $T_2(n)$ çizgesinin küçük parçasına bir ayrıt ekleyin. Bu çizgenin kaç üçgeni vardır?
3. Daha büyük $q$ için daha az üçgen mümkündür. 6 köşesi, $9 + 3$ ayrıtı ve $3 \cdot 3$ sayısından az üçgeni olan bir çizge bulun.
:::

::: exercise exr:tstb-moon-moser-edges {level=2}
$G$, $n$ köşesi ve $m \ge 1$ ayrıtı olan bir çizge olsun.

1. $s = 2$ için @eq:tstb-moon-moser eşitsizliğinin @prop:tur-triangle-count ile verilen sınır olduğunu gösterin.
2. @thm:tstb-moon-moser ispatını $s = 2$ için baştan sona izleyin. Eşitliğin ancak ve ancak bütün dereceler eşit ise ve bir ayrıtın dışındaki her köşe o ayrıtın uçlarından en az birine komşu ise sağlandığını gösterin.
3. Bu çizgelerin, en az 2 parçası olan ve parçaları eşit büyüklükte olan tam çok parçalı çizgeler olduğunu ispatlayın.
:::

::: exercise exr:tstb-majorizing-graphs {level=2}
@thm:tstb-degree-majorization içindeki majorize eden $H$ çizgesi yapılan seçimlere bağlıdır ve başka çizgeler de $G$'yi majorize edebilir.

1. $G$ 5-döngü ve $r = 2$ olsun. İnşanın verebileceği bütün $H$ çizgelerini bulun. Sabit $\{1, 2, 3, 4, 5\}$ köşe kümesi üzerinde bunlardan kaç tane vardır?
2. $G$ iki ayrık $ab$ ve $cd$ ayrıtından oluşsun ve $r = 2$ olsun. $K_{1,3}$'ün bir kopyasının ve $K_{2,2}$'nin bir kopyasının $G$'yi majorize ettiğini gösterin. İnşa bunlardan hangilerini verebilir?
3. $G$, bir üçgen ile 3 köşeli bir yolun ayrık birleşimi olsun ve $r = 3$ olsun. $x_1$'in iki seçiminin, ayrıt sayıları farklı olan $H$ çizgelerine götürdüğünü gösterin.
:::

::: exercise exr:tstb-best-nonbipartite {level=2}
1. Her $n \ge 5$ için $n$ köşesi ve $\lfloor \frac{(n-1)^2}{4} \rfloor + 1$ ayrıtı olan, üçgen içermeyen ve iki parçalı olmayan bir çizge bulun.
2. Bir 5-döngünün köşelerinin yerine, bu sırayla, 1, 2, 2, 2 ve 1 köşeli bağımsız kümeler koyun ve ardışık kümeleri tam olarak birleştirin. 8 köşeli bu çizgenin ayrıt sayısının madde 1'deki sayı olduğunu ve bu çizgenin $n = 8$ için bulduğunuz çizgeye izomorf olmadığını gösterin.
:::

::: exercise exr:tstb-pentagon-clique {level=2}
$r \ge 2$ olsun ve $G$, 5-döngü ile $K_{r-2}$'nin birleştirmesi olsun.

1. $G$'nin $K_{r+1}$ içermediğini ve $r$-parçalı olmadığını gösterin. $\delta(G)/n$ değerini bulun ve $\frac{3r - 4}{3r - 1}$ ile karşılaştırın.
2. $r \ge 3$, $a \ge 1$ ve $b \ge 1$ olsun. Beşgenin, parçaları $a$ büyüklüğünde olan şişirilmesini ve $b$ büyüklüğünde $r - 2$ bağımsız kümeyi, herhangi ikisi arasında tam olarak birleştirin. $\delta(G)/n \le \frac{3r - 4}{3r - 1}$ olduğunu ve eşitliğin yalnızca $b = 3a$ için sağlandığını gösterin.
3. @ex:tstb-join örneğinin neden tek tek köşeleri değil de bağımsız kümeleri kullandığını madde 2 yardımıyla açıklayın.
:::

::: exercise exr:tstb-large-cut {level=2}
Her çizgenin, ayrıtlarının en az yarısını içeren iki parçalı bir alt çizgesi vardır (@prop:large-cut). $G$, $n \ge 1$ köşesi ve $m$ ayrıtı olan bağlantılı bir çizge olsun. Bu alıştırmada bu sınıra yaklaşık $\frac{n}{4}$ eklersiniz.

1. $V$, boş olmayan $W_1, \dots, W_k$ kümelerinin ayrık birleşimi olsun ve her üretilmiş $G[W_i]$ çizgesi bir yıldız ya da tek köşe olsun. $f$, $W_i$ kümelerinin içindeki ayrıtların sayısı olsun. $G$'nin en az $\frac{m}{2} + \frac{f}{2}$ ayrıtlı iki parçalı bir alt çizgesi olduğunu gösterin. (Her $i$ için yıldızın hangi tarafının sola gideceğini rastgele seçin.)
2. $V$'nin, en çok bir tane tek köşe içeren böyle bir bölüntüsü olduğunu gösterin. (Köklü bir kapsayan ağaç ve kökten olabildiğince uzak bir yaprak alın.)
3. Buradan $G$'nin en az $\frac{m}{2} + \frac{n-1}{4}$ ayrıtlı iki parçalı bir alt çizgesi olduğu sonucunu çıkarın ve $n$ tek sayı iken $K_n$ için eşitlik olduğunu gösterin.
:::

::: exercise exr:tstb-compute-distance {level=2 compute=true}
`examples/D7/stability` içindeki `TriangleFree` ve `Distance` programlarını kullanın. Her $n \le 9$ için, $n$ köşeli ve üçgen içermeyen bir çizgenin iki parçalı olması için gereken en büyük silme sayısını ve bu maksimumun ortaya çıktığı ayrıt sayılarını bulun. $\lfloor n^2/25 \rfloor$ ile karşılaştırın. Hangi $n$ için Erdős'ün sanısındaki değere ulaşılmaz?
:::

::: exercise exr:tstb-lean-five {level=2 lean=true}
Mathlib'de `G.CliqueFree 3`, bir `G` çizgesinin üçgen içermediğini söyler, `G.edgeFinset` onun ayrıtlarının kümesidir ve `SimpleGraph.turanNumber n r`, $t_r(n)$ sayısıdır.

1. `turanNumber 5 2 = 6` olduğunu ispatlayın.
2. 5 köşeli ve üçgen içermeyen bir çizgenin en çok 6 ayrıtı olduğunu ispatlayın. Turán'ın teoremi olan `SimpleGraph.CliqueFree.card_edgeFinset_le` teoremini kullanın.
:::

::: exercise exr:tstb-majorization-equality {level=3}
$r \ge 1$ olsun ve $G$, $n \ge 1$ köşesi olan ve $K_{r+1}$ içermeyen bir çizge olsun. Aynı köşe kümesi üzerinde $G$'yi derece bakımından majorize eden her $r$-parçalı $H$ çizgesinin dereceleri $G$'ninkilerle aynıysa, $G$'ye *sıkı* deyin.

1. Sıkı bir çizgenin tam çok parçalı olduğunu gösterin. Boş olmayan parçalarının sayısının tam $r$ olduğunu ya da çizgenin $n < r$ olmak üzere $K_n$ olduğunu gösterin.
2. $G$, boş olmayan parçalarının sayısı tam $r$ olan tam çok parçalı bir çizge olsun. $G$'nin sıkı olduğunu gösterin. ($W(v)$, $H$'nin $v$'yi içeren bağımsız kümesi ise $\sum_v \frac{1}{\lvert W(v) \rvert}$ nedir?)
3. Sıkı bir $G$ çizgesi ve $2$-parçalı olup $G$'yi majorize eden bir $H \ne G$ çizgesi bulun.
:::

::: exercise exr:tstb-stability-k4 {level=3}
Bu alıştırma, $K_4$ içermeyen çizgeler için @thm:tstb-stability hakkındadır.

1. $0 < \varepsilon \le 1$ için $\delta = \frac{\varepsilon^2}{6}$ seçiminin işe yaradığını gösterin. Bu seçim, $\varepsilon = 0.1$ ve $n = 600$ için $t_3(n)$ sayısının kaç ayrıt altına izin verir?
2. $0 \le a < k$ ve $n = 3k$ olsun ve $H$, parçaları $k + a$, $k$ ve $k - a$ köşeli olan tam 3-parçalı çizge olsun. $H$'nin $t_3(n) - a^2$ ayrıtı olduğunu ve $T_3(n)$ çizgesine uzaklığının tam $2ak - a^2$ olduğunu gösterin.
3. $0 < \varepsilon < \frac{1}{9}$ olsun ve $\delta$, teoremin $r = 3$ ve bu $\varepsilon$ ile geçerli olduğu herhangi bir sayı olsun. $\delta \le 9 \varepsilon^2$ olduğunu gösterin. Demek ki madde 1'deki kare gereklidir.
:::

::: exercise exr:tstb-turan-plus-one {level=3}
$r \ge 2$ olsun, $n \ge 2r$ sayısı $r$ ile bölünsün ve $G$'nin $n$ köşesi ve $t_r(n) + 1$ ayrıtı olsun.

1. $T_r(n)$ çizgesine bir ayrıt eklenince elde edilen çizgenin $r + 1$ köşeli tam alt çizgelerinin sayısının tam $\left( \frac{n}{r} \right)^{r-1}$ olduğunu gösterin.
2. $x$, $t_r(n) + 1 = \left( 1 - \frac{1}{x} \right) \frac{n^2}{2}$ eşitliğini sağlayan gerçek sayı olsun. $\frac{1}{x} = \frac{1}{r} - \frac{2}{n^2}$ ve $x > r$ olduğunu gösterin.
3. @cor:tstb-many-cliques yardımıyla, $G$'nin en az $\frac{2}{r + 1} \left( \frac{n}{r} \right)^{r-1}$ tane $r + 1$ köşeli tam alt çizgesi olduğunu ispatlayın. Demek ki madde 1'deki çizge $\frac{r+1}{2}$ çarpanı farkıyla en iyisidir. Bu, $r = 2$ için ne söyler?
:::

::: exercise exr:tstb-pentagon-map {level=3}
$G$'den $\{1, 2, 3, 4, 5\}$ üzerindeki 5-döngüye bir *homomorfizma*, $V$'den $\{1, 2, 3, 4, 5\}$ kümesine giden öyle bir $f$ dönüşümüdür ki $f(u)$ ve $f(v)$, $G$'nin her $uv$ ayrıtı için döngüde ardışıktır. $G$, $n \ge 1$ köşesi olan, üçgen içermeyen ve $\delta(G) > \frac{3n}{8}$ koşulunu sağlayan bir çizge olsun. $G$'den 5-döngüye bir homomorfizma olduğunu ispatlayacaksınız. İndisler 5 modunda alınır.

1. $G$'nin iki parçalı olduğunu ya da bir $v_1 v_2 v_3 v_4 v_5$ 5-döngüsü içerdiğini gösterin.
2. $A_i$, $v_{i-1}$ ve $v_{i+1}$ köşelerine komşu olan köşelerin kümesi, $B$ de hiçbir $A_i$ içinde olmayan köşelerin kümesi olsun. $\lvert B \rvert < \frac{n}{8}$ ve $\lvert A_i \rvert < \frac{n}{4}$ olduğunu gösterin. $A_1 \cup \dots \cup A_5$ kümesinin köşeleri arasındaki her ayrıtın bir $A_i$ ile $A_{i+1}$ kümesini birleştirdiğini gösterin.
3. $b$, $a_1 \in A_1$ ve $a_2 \in A_2$ köşelerine komşu olsun. $G$'nin her köşesinin, $b, a_1, a_2, v_1, \dots, v_5$ listesinin 8 teriminden en çok 3'üne komşu olduğunu gösterin. Buradan bir çelişki çıkarın.
4. Her $b \in B$ için şu koşulu sağlayan tek bir $i$ olduğunu gösterin: $b$'nin $A_{i-1}$ içinde ve $A_{i+1}$ içinde komşuları vardır, başka hiçbir $A_j$ kümesinde komşusu yoktur. İspatı bitirin. Her iki ucu $B$ içinde olan bir $bb'$ ayrıtı için 8 terimli bir liste yine yardımcı olur.
5. @ex:tstb-run içindeki 8 köşeli çizgenin en küçük derecesinin $\frac{3n}{8}$ olduğunu ve bu çizgeden 5-döngüye hiçbir homomorfizma olmadığını gösterin.
:::

::: exercise exr:tstb-book {level=4 source=bollobasnikiforov2005}
$G$'nin $n$ köşesi ve $m > \frac{n^2}{4}$ ayrıtı olsun. @thm:tur-mantel gereğince bir üçgeni vardır. Bir ayrıtın $\frac{n}{6}$ sayısından fazla üçgende bulunduğunu ispatlayacaksınız; bu sonuç ve daha güçlü sonuçlar için bakınız [@bollobasnikiforov2005]. Bir $e$ ayrıtı için $t_e$, $e$'yi içeren üçgenlerin sayısı, $b$ de en büyük $t_e$ olsun. $T$ üçgenlerin sayısı, $t(v)$ de $v$'yi içeren üçgenlerin sayısı olsun.

1. $\sum_e t_e = 3T$ olduğunu ve $\sum_{e = uv} t_e (d(u) + d(v)) = 2 S$ olduğunu gösterin; burada $S = \sum_v t(v) d(v)$ olur.
2. $x, y, z$ bir üçgen oluştursun. $d(x) + d(y) + d(z) \le n + t_{xy} + t_{yz} + t_{xz}$ olduğunu gösterin. Buradan $S \le nT + \sum_e t_e^2$ sonucunu çıkarın.
3. Neden $\sum_{e = uv} (b - t_e)(n + t_e - d(u) - d(v)) \ge 0$ olduğunu açıklayın.
4. Toplamı açın ve $b \left( nm - \sum_v d(v)^2 \right) + (6b - n) T \ge 0$ olduğunu gösterin.
5. $\sum_v d(v)^2 > nm$ olduğunu gösterin ve ispatı bitirin.
:::

## Konuşalım

- Bir arkadaşınıza kararlılığın ne demek olduğunu $K_{5,5}$ örneğiyle anlatın. 10 köşeli ve üçgen içermeyen çizgelerden hangileri ona yakındır, 20 ayrıtlı hangi çizge yakın değildir?
- Rademacher'in ispatı bir köşe siler, Moon ve Moser'in eşitsizliği ikilileri sayar, Füredi'nin teoremi ise parçalar kurar. Bu yöntemlerin her biri hangi sorular için en iyisidir?
- Düzenleme uzaklığı, iki çizgenin benzer olduğunu söylemenin iyi bir yolu mudur? Size benzer görünen ama aralarındaki uzaklık büyük olan iki çizge bulun.
- *Öğretin.* @thm:tstb-furedi ispatını tahtada beşgenin şişirilmesiyle açıklayın. Parçaları çizin ve @eq:tstb-greedy eşitsizliğinin her köşede bir eşitlik olduğunu gösterin. Teorem 5 silmeye izin verir, inşa ise 4 silme yapar. İspat bir silmeyi nerede kaybeder?
- Proje: 11 ya da 12 köşeli, üçgen içermeyen ve çok sayıda silme gerektiren çizgeler arayın. Beşgenin, parçaları farklı büyüklükte olan şişirilmesinden başlayın ya da bir çizgeyi küçük adımlarla değiştirip iyi değişiklikleri koruyun. En iyi sayılarınızı $\frac{n^2}{25}$ ile ve @thm:tstb-efps ile verilen sınırla karşılaştırın.
