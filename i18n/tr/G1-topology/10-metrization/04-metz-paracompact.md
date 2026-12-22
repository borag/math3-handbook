---
title: Parakompakt uzaylar
source: content/G1-topology/10-metrization/04-metz-paracompact.md
source_hash: "ab863050"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir metrik uzayın sayılabilir bir tabanı olmak zorunda değildir, bu yüzden Urysohn teoremi birçok metrik uzayı kapsamaz. Daha ileri gitmek için kompaktlıktan daha zayıf bir sonluluk biçimine ihtiyacımız var. Kompaktlık, bir açık örtünün sonlu bir alt örtüsü olmasını ister. Parakompaktlık ise yalnızca her noktanın, daha ince bir örtünün sonlu sayıda kümesini görmesini ister.

## Yerel sonlu aileler

::: definition def:metz-locally-finite (Yerel sonlu aile)
Bir $X$ uzayının alt kümelerinden oluşan $(A_i)_{i \in I}$ ailesine, $X$'in her noktasının yalnızca sonlu sayıda $i$ için $A_i$ ile kesişen bir komşuluğu varsa **yerel sonlu** (locally finite) denir.
:::

::: lean def:metz-locally-finite
:::

Sonlu bir aile yerel sonludur. $\mathbb{R}$ içinde, $n \in \mathbb{Z}$ için $[n, n + 2]$ aralıkları yerel sonlu bir aile oluşturur: $x$ noktasının $(x - 1, x + 1)$ komşuluğu bunların en çok dördüyle kesişir. $n \ge 1$ için $[1/(n+1), 1/n]$ aralıkları $(0, 1]$ içinde yerel sonlu bir aile oluşturur, ama $[0, 1]$ içinde oluşturmaz, çünkü $0$'ın her komşuluğu bunların sonsuz çoğuyla kesişir (@fig:metz-locally-finite).

::: figure fig:metz-locally-finite {fig=g1-metz-locally-finite width=1.0}
(a) $\mathbb{R}$ içinde $[n, n + 2]$ aralıkları yerel sonlu bir aile oluşturur: $x$'in komşuluğu bunlardan yalnızca birkaçıyla kesişir. (b) $[1/(n+1), 1/n]$ aralıkları $[0, 1]$ içinde yerel sonlu değildir: $0$'ın her komşuluğu bunların sonsuz çoğuyla kesişir.
:::

Sonlu sayıda kapalı kümenin birleşimi kapalıdır. Yerel sonluluk aynı sonucu sonsuz aileler için de verir ve asıl kullanımı budur.

::: lemma lem:metz-closure-union (Yerel sonlu bir ailenin kapanışları)
$(A_i)_{i \in I}$ yerel sonlu olsun. O zaman $(\overline{A_i})_{i \in I}$ yerel sonludur ve
$$ \overline{\bigcup_i A_i} = \bigcup_i \overline{A_i} . $$
Özel olarak, yerel sonlu bir kapalı küme ailesinin birleşimi kapalıdır.
:::

::: proof
$A_i$ ile kesişmeyen bir açık küme $\overline{A_i}$ ile de kesişmez. Her noktanın sonlu sayıda $A_i$ kümesiyle kesişen bir açık komşuluğu vardır, bu yüzden sonlu sayıda $\overline{A_i}$ kümesiyle kesişir. $\supseteq$ kapsaması, her $\overline{A_i}$ kümesi kapalı $\overline{\bigcup_i A_i}$ kümesinin içinde olduğu için doğrudur. $x \notin \bigcup_i \overline{A_i}$ olsun. Yalnızca $A_{i_1}, \dots, A_{i_k}$ ile kesişen bir açık $W \ni x$ alın. O zaman $W \setminus (\overline{A_{i_1}} \cup \dots \cup \overline{A_{i_k}})$, $x$'i içeren ve hiçbir $A_i$ ile kesişmeyen bir açık kümedir. Yani $x \notin \overline{\bigcup_i A_i}$ olur.
:::

::: lean lem:metz-closure-union
:::

$[0, 1]$ içinde $1/n$ noktaları yerel sonlu olmayan bir kapalı küme ailesi oluşturur ve birleşimleri kapalı değildir. Yani teorem bu koşulu gerektirir.

## İnceltmeler ve parakompaktlık

::: definition def:metz-refinement (İnceltme)
$\mathcal{U}$ ve $\mathcal{V}$, $X$'in örtüleri olsun. $\mathcal{V}$'nin her kümesi $\mathcal{U}$'nun bir kümesinin içinde yer alıyorsa $\mathcal{V}$, $\mathcal{U}$'nun bir *inceltmesidir* (refinement). Kümeleri açıksa ona açık inceltme denir.
:::

::: lean def:metz-refinement
:::

::: definition def:metz-paracompact (Parakompakt uzay)
$X$ uzayının her açık örtüsünün yerel sonlu bir açık inceltmesi varsa $X$ uzayına **parakompakt** (paracompact) denir.
:::

::: lean def:metz-paracompact
:::

Bazı kitaplar, aralarında Engelking de var, Hausdorff özelliğini tanıma koyar. Biz Mathlib gibi onu tanımın dışında tutarız ve ona ihtiyaç duyan teoremlere ekleriz. Bir alt örtü bir inceltmedir, bu yüzden kompakt bir uzay parakompakttır. Ayrık bir uzay parakompakttır: noktalarından oluşan örtü her örtüyü inceltir ve yerel sonludur.

::: example ex:metz-real-line (Gerçek doğru parakompakttır)
$\mathcal{U}$, $\mathbb{R}$'nin bir açık örtüsü olsun. Her $n \in \mathbb{Z}$ için $\mathcal{U}$'nun sonlu sayıda kümesi kompakt $[n, n + 1]$ kümesini örter. Bunların her birini $(n - 1, n + 2)$ ile kesiştirin. Bütün $n$ değerleri için bu kümelerin hepsi $\mathcal{U}$'nun bir açık inceltmesini oluşturur. Bir $x$ noktasının $(x - 1, x + 1)$ komşuluğu en çok beş $n$ değeri için $(n - 1, n + 2)$ ile kesişir, bu yüzden inceltme yerel sonludur. @fig:metz-refinement içindeki resim daha basit bir durumu gösteriyor.
:::

::: figure fig:metz-refinement {fig=g1-metz-refinement width=0.9}
(a) $\mathbb{R}$'nin $(-n, n)$ aralıklarından oluşan açık örtüsü yerel sonlu değildir: her nokta, sonlu tanesi dışında hepsinin içindedir. (b) $n \in \mathbb{Z}$ için $(n - 1, n + 1)$ aralıkları, yerel sonlu bir inceltme oluşturur.
:::

## Parakompakt Hausdorff uzayları normaldir

::: theorem thm:metz-paracompact-normal (Dieudonné teoremi)
Parakompakt bir Hausdorff uzayı normaldir.
:::

::: proof
Önce $X$'in regüler olduğunu gösterelim. $C$ kapalı ve $x \notin C$ olsun. Her $y \in C$ için Hausdorff özelliği, $x$'i ve $y$'yi içeren ayrık açık kümeler verir; $y$'yi içerene $U_y$ diyelim. O zaman $x \notin \overline{U_y}$ olur. $U_y$ kümeleri ve $X \setminus C$, $X$'in bir açık örtüsünü oluşturur. $\mathcal{V}$ yerel sonlu bir açık inceltme olsun ve $\mathcal{V}_C$ de onun $C$ ile kesişen kümelerinin ailesi olsun. $V \in \mathcal{V}_C$ kümesi $X \setminus C$ içinde yer almaz, bu yüzden bir $U_y$ içinde yer alır ve $x \notin \overline{V}$ olur. $W = \bigcup \mathcal{V}_C$ kümesi açıktır ve $C$'yi içerir. @lem:metz-closure-union gereğince $\overline{W}$, $V \in \mathcal{V}_C$ için $\overline{V}$ kümelerinin birleşimidir, bu yüzden $x \notin \overline{W}$ olur. O zaman $W$ ve $X \setminus \overline{W}$, sırasıyla $C$'yi ve $x$'i içeren ayrık açık kümelerdir. Bir Hausdorff uzayı $T_1$ uzayıdır, bu yüzden $X$ regülerdir.

Normallik için, $x$ yerine $C$ ile ayrık kapalı bir $D$ kümesiyle aynı argümanı tekrarlayın. Her $y \in C$ için @prop:sax-regular-nbhd, $\overline{U_y} \cap D = \emptyset$ olan bir açık $U_y \ni y$ verir. Aynı adımlar, $\overline{W} \cap D = \emptyset$ olan bir açık $W \supseteq C$ verir.
:::

::: lean thm:metz-paracompact-normal
:::

Bölüm 7, normal bir uzayın sonlu açık örtüleri için birimin ayrışımlarını kurdu. Parakompaktlık bunları bütün açık örtüler için verir. $X \to [0, 1]$ sürekli fonksiyonlarından oluşan bir $(\varphi_i)_{i \in I}$ ailesi, $\operatorname{supp} \varphi_i$ destekleri yerel sonlu bir aile oluşturuyorsa ve her $x$ için $\sum_i \varphi_i(x) = 1$ ise bu aileye bir birimin ayrışımı denir. Her noktanın yakınında toplamın yalnızca sonlu sayıda terimi sıfırdan farklıdır, bu yüzden toplam sürekli bir fonksiyondur. Her $i$ için $\operatorname{supp} \varphi_i \subseteq U_i$ ise aile bir $(U_i)_{i \in I}$ açık örtüsüne bağlıdır.

::: theorem thm:metz-partition (Parakompakt uzaylarda birimin ayrışımları)
$X$ parakompakt bir Hausdorff uzayı ve $(U_i)_{i \in I}$ bir açık örtü olsun. O zaman $(U_i)$ örtüsüne bağlı bir $(\varphi_i)_{i \in I}$ birimin ayrışımı vardır.
:::

::: lean thm:metz-partition
:::

İspat, @thm:ury-partition ispatını izler; sonlu örtüler için olan daraltma lemması yerine yerel sonlu örtüler için bir daraltma lemması kullanılır. Bunu @exr:metz-partition alıştırması istiyor. Bu biçimde birimin ayrışımları, bir manifold üzerindeki yerel nesneleri, örneğin teğet uzaylardaki metrikleri ya da bir denklemin yerel çözümlerini, global nesnelere yapıştırır.

## Metrik uzaylar parakompakttır

::: theorem thm:metz-stone (Stone teoremi)
Her metriklenebilir uzay parakompakttır.
:::

A. H. Stone bunu 1948'de ispatladı. Aşağıdaki kısa ispat, M. E. Rudin'in 1969 tarihli ispatıdır.

::: proof
Uyumlu bir $d$ metriği ve bir $\mathcal{U}$ açık örtüsü seçin. İyi sıralama teoremiyle (@thm:cho-well-ordering) örtüyü, bir $\kappa$ ordinalinin altındaki ordinallerle $(U_\alpha)_{\alpha < \kappa}$ olarak indisleyebiliriz. $n \ge 1$ ve $\alpha < \kappa$ için, bir $c$ noktasına aşağıdaki koşullar sağlandığında $\alpha$ için $n$ rankında bir merkez denir:

1. $\alpha$, $c \in U_\alpha$ olan en küçük indistir,
2. $c$, $j < n$ olan hiçbir $V_{\beta, j}$ kümesinde değildir ve
3. $B(c, 3 \cdot 2^{-n}) \subseteq U_\alpha$.

$V_{\alpha, n}$, bu merkezler üzerinden $B(c, 2^{-n})$ yuvarlarının birleşimi olsun. Bu, $V_{\alpha, n}$ kümesini $n$ üzerinde tümevarımla tanımlar. Her $V_{\alpha, n}$ açıktır ve 3. koşul gereğince $V_{\alpha, n} \subseteq U_\alpha$ olur.

$V_{\alpha, n}$ kümeleri $X$'i örter. $x \in X$ olsun, $\alpha$ da $x \in U_\alpha$ olan en küçük indis olsun ve $B(x, 3 \cdot 2^{-n}) \subseteq U_\alpha$ olacak şekilde $n$ seçin. Ya $x$, $j < n$ olan bir $V_{\beta, j}$ içindedir ya da $x$, $\alpha$ için $n$ rankında bir merkezdir ve bu durumda $x \in V_{\alpha, n}$ olur.

Aile yerel sonludur. $x \in X$ olsun. $x \in V_{\alpha, n}$ olacak şekilde $\alpha$ ve $n$ seçin, ayrıca $B(x, 2^{-j}) \subseteq V_{\alpha, n}$ olacak şekilde $j \ge 1$ seçin. $\varepsilon = 2^{-n-j}$ olsun. $B(x, \varepsilon)$ kümesinin bu kümelerden en çok $n + j - 1$ tanesiyle kesiştiğini gösteriyoruz.

(a) $i \ge n + j$ olsun. $i$ rankında bir $c$ merkezi, $n < i$ olduğu için 2. koşul gereğince $V_{\alpha, n}$ içinde değildir. Yani $d(x, c) \ge 2^{-j}$ olur. $B(c, 2^{-i})$, $B(x, \varepsilon)$ ile kesişseydi $d(x, c) < 2^{-i} + \varepsilon \le 2 \varepsilon \le 2^{-j}$ olurdu ki bu yanlıştır. Yani $B(x, \varepsilon)$ hiçbir $V_{\beta, i}$ ile kesişmez.

(b) $i < n + j$ olsun ve $\beta < \gamma$ olsun (@fig:metz-rudin). $c$ ve $c'$, sırasıyla $\beta$ ve $\gamma$ için $i$ rankında merkezler olsun. 1. koşul gereğince $c' \notin U_\beta$ ve 3. koşul gereğince $B(c, 3 \cdot 2^{-i}) \subseteq U_\beta$ olur. Yani $d(c, c') \ge 3 \cdot 2^{-i}$ olur ve $B(c, 2^{-i})$ içindeki her noktanın $B(c', 2^{-i})$ içindeki her noktaya uzaklığı $2^{-i}$'den büyüktür. O zaman $V_{\beta, i}$ içindeki her noktanın $V_{\gamma, i}$ içindeki her noktaya uzaklığı $2^{-i}$'den büyüktür. $B(x, \varepsilon)$ içindeki iki noktanın uzaklığı $2 \varepsilon$ sayısından küçüktür ve $2 \varepsilon \le 2^{-i}$ olur. Yani $B(x, \varepsilon)$, en çok bir $\beta$ için $V_{\beta, i}$ ile kesişir.

\(a) ve (b) gereğince $B(x, \varepsilon)$, $1$'den $n + j - 1$'e kadar her $i$ için en çok bir küme ile kesişir ve başka hiçbiriyle kesişmez.
:::

::: lean thm:metz-stone
:::

::: figure fig:metz-rudin {fig=g1-metz-rudin width=0.85}
Rudin'in ispatının (b) maddesi. $\beta$ için bir $c$ merkezinin büyük yuvarı $B(c, 3 \cdot 2^{-i})$, $U_\beta$ içindedir ve sonraki bir $\gamma$ indisi için bir $c'$ merkezi $U_\beta$ dışındadır. Bu yüzden $c$ ve $c'$ çevresindeki $2^{-i}$ yarıçaplı küçük yuvarlar birbirinden $2^{-i}$'den fazla uzaktır.
:::

İspat, yerel sonluluktan fazlasını verir. Sabit bir $n$ için $V_{\alpha, n}$ kümeleri birbirinden $2^{-n}$'den fazla uzaktır. Kısım 5 bunu kullanır.

::: check chk:metz-paracompact
1. Bütün $(-1/n, 1/n)$ aralıklarının ailesi $\mathbb{R}$ içinde yerel sonlu mudur? $\mathbb{R} \setminus \{ 0 \}$ içinde?
2. $\mathbb{R}^2$'nin, $\mathbb{Z}^2$ noktaları çevresindeki $1$ yarıçaplı açık disklerle örtüsü yerel sonlu mudur?
3. Rudin'in ispatında örtünün sıralanması neden gereklidir?
:::
