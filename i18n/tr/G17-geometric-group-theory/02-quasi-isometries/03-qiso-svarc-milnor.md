---
title: Švarc-Milnor lemması
source: content/G17-geometric-group-theory/02-quasi-isometries/03-qiso-svarc-milnor.md
source_hash: "a633faba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}^2$ grubu düzlemi ötelemelerle hareket ettirir. @ex:qiso-plane içinde bu grubu, $(0, 0)$ noktasının görüntüleri aracılığıyla düzlemle karşılaştırdık. Aynı karşılaştırma, bir uzay üzerinde iyi etki eden her grup için işe yarar. Önce “iyi” sözcüğünün ne demek olduğunu söyleyelim.

::: definition def:qiso-proper-space (Has metrik uzay)
Her $B(x, r)$ kapalı yuvarı kompakt olan metrik uzaya **has metrik uzay** (proper metric space) denir.
:::

$\mathbb{R}^n$ uzayları hastır. Köşe dereceleri sonlu ve ayrıtlarının uzunluğu $1$ olan bir çizge de hastır. $(0, 1)$ açık aralığı has değildir, çünkü kendi içinde bir kapalı yuvardır. Has bir uzay tamdır, çünkü bir Cauchy dizisi bir yuvarın içinde kalır.

::: definition def:qiso-geometric-action (Geometrik etki)
Bir $G$ grubunun bir $X$ metrik uzayı üzerindeki etkisi şu koşulları sağlıyorsa bu etkiye **geometrik etki** (geometric action) denir:

1. her $g \in G$ bir izometri olarak etki eder;
2. her $B$ yuvarı için $gB \cap B \neq \emptyset$ olan yalnızca sonlu sayıda $g \in G$ vardır;
3. $X = \bigcup_{g \in G} gK$ olacak şekilde bir $K$ kompakt kümesi vardır.
:::

Özellik 2 etkinin has olduğunu, özellik 3 ise eşkompakt olduğunu söyler. Bir noktanın sabitleyeni sonludur ama aşikâr olması gerekmez. Sonlu üreteçli bir grup, Cayley çizgesi üzerinde geometrik olarak etki eder. Sonlu bir grup, bir nokta üzerinde geometrik olarak etki eder.

::: theorem thm:qiso-svarc-milnor (Švarc-Milnor lemması)
$X$ has bir jeodezik metrik uzay olsun ve $G$ grubu $X$ üzerinde geometrik olarak etki etsin. O zaman $G$ sonlu üreteçlidir. Her $x_0 \in X$ ve $G$'nin her kelime metriği için $G \to X$, $g \mapsto g x_0$ dönüşümü bir kuazi izometridir.
:::

Bu teoreme **Švarc-Milnor lemması** (Švarc-Milnor lemma) denir. İspat, bir jeodeziği uzunluğu $1$ olan adımlara böler ve her bölme noktasının yanına yörüngenin bir noktasını koyar (@fig:qiso-lemma).

::: figure fig:qiso-lemma {fig=g17-qiso-lemma width=0.95}
Düzlem üzerinde $G = \mathbb{Z}^2$ için ispat; burada $x_0 = (0, 0)$ ve $g = (6, 3)$. Doğru parçası üzerindeki $p_i$ noktalarının birbirine uzaklığı, son adım dışında $1$'dir. Her $p_i$'nin yanında, uzaklığı en çok $D = \frac{\sqrt2}{2}$ olan bir $g_i x_0$ noktası vardır. Uzun oklar $s_i$ adımlarıdır.
:::

::: proof
Özellik 3'teki $K$ kümesi kompakttır, bu yüzden bir $B(x_0, D)$ yuvarının içindedir. O zaman $X$'in her noktasının $G x_0$ yörüngesine uzaklığı en çok $D$'dir. $S$, $G$ içinde $s \neq 1$ ve $d(x_0, s x_0) \leq 2D + 1$ olan bütün $s$ elemanlarının kümesi olsun. $s \in S$ için $B = B(x_0, 2D + 1)$ yuvarı $sB$ ile $s x_0$ noktasında kesişir. Dolayısıyla özellik 2 gereğince $S$ sonludur.

$g \in G$ ve $d = d(x_0, g x_0)$ olsun. $d = 0$ ise $g \in S \cup \{ 1 \}$ olur. $d > 0$ olsun ve $n$, $d \leq n < d + 1$ koşulunu sağlayan tam sayı olsun. $x_0$'dan $g x_0$'a giden bir jeodezik üzerinde, $d(p_{i-1}, p_i) \leq 1$ olacak şekilde $x_0 = p_0, p_1, \dots, p_n = g x_0$ noktaları vardır. $d(p_i, g_i x_0) \leq D$ olacak şekilde $g_i \in G$ seçin; burada $g_0 = 1$ ve $g_n = g$ olsun. $s_i = g_{i-1}^{-1} g_i$ olsun. $g_{i-1}$ bir izometri olarak etki ettiği için $d(x_0, s_i x_0) = d(g_{i-1} x_0, g_i x_0) \leq D + 1 + D$ olur. Dolayısıyla $s_i \in S \cup \{ 1 \}$ ve $g = s_1 s_2 \cdots s_n$ olur. Buna göre $S$, $G$'yi üretir ve her iki durumda da $|g|_S \leq d(x_0, g x_0) + 1$ olur.

Diğer yönde, $m = |g|_S$ ve $s_i \in S \cup S^{-1}$ olmak üzere $g = s_1 \cdots s_m$ olsun. $x_0, s_1 x_0, s_1 s_2 x_0, \dots$ noktaları arasındaki adımların uzunluğu en çok $2D + 1$'dir, bu yüzden $d(x_0, g x_0) \leq (2D + 1) |g|_S$ olur. Böylece şunu elde ederiz:
$$ |g^{-1}h|_S - 1 \leq d(g x_0, h x_0) \leq (2D + 1) \, |g^{-1}h|_S \qquad \text{şu elemanların hepsi için: } g, h \in G , $$ {#eq:qiso-orbit}
çünkü $d(g x_0, h x_0) = d(x_0, g^{-1}h x_0)$ eşitliği geçerlidir. Dolayısıyla yörünge dönüşümü, $S$'nin metriği için $L = 2D + 1$ ve $C = \max(1, D)$ sabitleriyle bir kuazi izometridir. Başka bir sonlu üreteç kümesi için @prop:qiso-first içindeki madde 1'i kullanın.
:::

Her varsayımın nerede kullanıldığına bakın. Adımları jeodezik verir, bu yüzden sonlu üreteçli olma bir sonuçtur, bir varsayım değildir. Özellik 2 $S$'yi sonlu yapar, özellik 3 ise yörüngeyi her noktanın yakınına getirir. $X$'in has olması kullanılmadı, çünkü buradaki özellik 2 yuvarlardan söz eder.

::: example ex:qiso-hypotheses (Neler ters gidebilir)
$\mathbb{Z}$ grubu düzlem üzerinde $n \cdot (x, y) = (x + n, y)$ ile etki eder. Özellik 1 ve 2 sağlanır, ama bütün yörüngelerle kesişen bir kompakt küme yoktur ve büyük $y$ için $(0, 0)$'ın yörüngesi $(0, y)$'nin yakınında değildir. $\mathbb{R}$ grubu doğru üzerinde ötelemelerle etki eder. Özellik 1 ve 3 sağlanır, özellik 2 sağlanmaz. Bu grup sayılabilir değildir, dolayısıyla sonlu üreteçli değildir.
:::

## Kompakt bir uzayın evrensel örtüsü

Temel grup evrensel örtü üzerinde etki eder ve orada bir metriğe ihtiyacımız vardır. Bir metrik uzaydaki $c \colon [0, 1] \to Y$ yolunun uzunluğu, $\sum_i d(c(t_{i-1}), c(t_i))$ toplamlarının $0 = t_0 < t_1 < \dots < t_n = 1$ için en küçük üst sınırıdır. Bu uzunluk sonsuz olabilir.

::: corollary cor:qiso-universal-cover (Kompakt uzayların evrensel örtüleri)
$Y$, $q \colon X \to Y$ evrensel örtüsü olan kompakt bir jeodezik uzay olsun. $X$ içindeki bir $c$ yolunun uzunluğunu $q \circ c$'nin uzunluğu olarak tanımlayın ve $d(x, x')$, $x$'ten $x'$'ye giden bütün yolların uzunluklarının en büyük alt sınırı olsun. O zaman

1. $d$, $X$'in topolojisi için bir metriktir ve $q$, belirli bir sabit yarıçaplı her yuvar üzerinde bir izometridir;
2. $X$ has bir jeodezik uzaydır;
3. $\pi_1(Y)$'ye izomorf olan güverte grubu, $X$ üzerinde geometrik olarak etki eder.

Dolayısıyla $\pi_1(Y)$ sonlu üreteçlidir ve $X$ ile kuazi izometriktir.
:::

::: proof
*Bir ölçek.* Açık yuvarlar için $B^\circ$ yazalım. Bunlar $Y$ içinde yol bağlantılıdır, çünkü merkezden her noktaya giden bir jeodezik içerirler. $Y$ kompakttır, bu yüzden öyle bir $\epsilon > 0$ vardır ki her $B^\circ(y, \epsilon)$ yuvarı düzgün örtülür. $x \in X$ ve $y = q(x)$ için $q$'nun $\sigma_x(y) = x$ koşulunu sağlayan tek bir $\sigma_x \colon B^\circ(y, \epsilon) \to X$ kesiti vardır ve bu kesitin görüntüsü $X$ içinde açıktır.

$c$, $x$'ten $x'$'ye giden ve uzunluğu $\epsilon$'dan küçük olan bir yol olsun. O zaman $q \circ c$, $B^\circ(y, \epsilon)$ içinde kalır. Bu yüzden yolların biricik yükseltilmesi gereğince $c = \sigma_x \circ q \circ c$ ve $x' = \sigma_x(q(x'))$ olur. Diğer yönde, $d(y, y') < \epsilon$ olsun. $y$'den $y'$'ye giden jeodeziğin, $x$'ten $\sigma_x(y')$'ye giden aynı uzunlukta bir yola yükseltmesi vardır. $Y$ içindeki yollar hiçbir zaman uçlarının uzaklığından daha kısa olmadığı için şunu elde ederiz:
$$ d(x, x') < \epsilon \implies x' = \sigma_x(q(x')) \text{ ve } d(x, x') = d(q(x), q(x')) , $$ {#eq:qiso-sheet}
ayrıca $\sigma_x$, $r \leq \epsilon$ için $B^\circ(y, r)$'yi $B^\circ(x, r)$ üzerine örten olarak gönderir.

*1.* $x$'ten sonlu uzaklıktaki noktaların kümesi, bulduğumuz yuvarlar sayesinde açıktır ve tümleyeni de açıktır. $X$ bağlantılıdır, bu yüzden $d$ sonludur. $d(x, x') = 0$ ise @eq:qiso-sheet gereğince $x' = \sigma_x(q(x)) = x$ olur. $\sigma_x(B^\circ(y, r))$ yuvarları $x$'in bir komşuluk tabanıdır, dolayısıyla $d$, $X$'in topolojisini verir. $B^\circ(x, \frac{\epsilon}{2})$ yuvarının iki noktasının uzaklığı $\epsilon$'dan küçüktür, bu yüzden $q$ bu uzaklığı korur.

*2.* $B(x, \frac{\epsilon}{2})$ yuvarı, $Y$ içindeki bir kapalı yuvarın $\sigma_x$ altındaki görüntüsüdür, bu yüzden kompakttır. $B(x, R)$'nin kompakt olduğunu varsayalım. Onu $z_i \in B(x, R)$ olmak üzere sonlu sayıda $B(z_i, \frac{\epsilon}{8})$ yuvarıyla örtün. $R < d(x, w) \leq R + \frac{\epsilon}{4}$ olsun. $x$'ten $w$'ye giden, uzunluğu en çok $R + \frac{3\epsilon}{8}$ olan bir yol ve bu yol üzerinde $d(x, z) = R$ olan bir $z$ noktası alın. Yolun $z$'den $w$'ye giden parçasının uzunluğu en çok $\frac{3\epsilon}{8}$'dir. $z \in B(z_i, \frac{\epsilon}{8})$ ise $w \in B(z_i, \frac{\epsilon}{2})$ olur. Dolayısıyla $B(x, R + \frac{\epsilon}{4})$, kompakt kümelerin sonlu bir birleşiminin kapalı bir alt kümesidir ve kompakttır. Tümevarımla bütün yuvarlar kompakttır.

$d = d(x, x')$ olsun. Her $n$ için $x$'ten $x'$'ye giden, uzunluğu $d + \frac1n$'den küçük olan bir yol ve bu yol üzerinde $d(x, m_n) = \frac{d}{2}$ olan bir $m_n$ noktası alın. O zaman $d(m_n, x') \leq \frac{d}{2} + \frac1n$ olur. Bir alt dizi, her iki uca uzaklığı $\frac{d}{2}$ olan bir $m$ noktasına yakınsar. Bunu iki yarı için yineleyin ve böyle devam edin. Bütün dyadik $t \in [0, 1]$ için, $d(\gamma(s), \gamma(t)) = |s - t| \, d$ olacak şekilde $\gamma(t)$ noktaları elde ederiz. $X$ tamdır, bu yüzden $\gamma$ bir jeodeziğe genişler.

*3.* $Y$'nin yuvarları yol bağlantılıdır, dolayısıyla $Y$ yerel yol bağlantılıdır. $G$ güverte grubu $\pi_1(Y)$'ye izomorftur ve her lif üzerinde geçişlidir (@thm:covr-deck-group). $q$'yu korur, bu yüzden uzunlukları ve $d$'yi de korur. $D$, $Y$'nin çapı ve $x_0 \in X$ olsun. $x \in X$ için $q(x)$'ten $q(x_0)$'a giden bir jeodeziğin yükseltmesi, $d(x, g x_0) \leq D$ olan bir $g x_0$ noktasında biter. Dolayısıyla $B(x_0, D)$ kompakt yuvarı her yörüngeyle kesişir. $B = B(x, R)$ ve $gB \cap B \neq \emptyset$ olsun. O zaman $d(x, gx) \leq 2R$ olur. Farklı $g$'ler bir lif içinde farklı $gx$ noktaları verir, çünkü sabit noktası olan bir güverte dönüşümü özdeşliktir. @eq:qiso-sheet gereğince bir lifin noktaları arasındaki uzaklıklar en az $\epsilon$'dur. Kompakt bir yuvar böyle noktalardan yalnızca sonlu sayıda içerir, dolayısıyla özellik 2 sağlanır. Gerisi @thm:qiso-svarc-milnor ile elde edilir.
:::

Kompakt bağlantılı bir Riemann manifoldu, uzaklığıyla birlikte, kompakt bir jeodezik uzaydır; bunu G8 ispatlar. Dolayısıyla temel grubu evrensel örtüsüyle kuazi izometriktir. $\mathbb{R}^2/\mathbb{Z}^2$ düz simidi için bu, @ex:qiso-plane ile verilen örnektir. Sonraki kısım, diğer kapalı yönlendirilebilir yüzeyleri bu sonucu kullanmadan doğrudan ele alır.

::: check chk:qiso-svarc-milnor
1. @thm:qiso-svarc-milnor için verilen ispat, $\mathbb{R}$ üzerinde $\mathbb{Z}$ ve $x_0 = 0$ için, en küçük $D$ alındığında hangi $D$, $S$ ve $L$'yi verir?
2. Çemberin yay uzunluğuna göre çapı $\pi$'dir. @cor:qiso-universal-cover için verilen ispatta işe yarayan en büyük $\epsilon$'u bulun.
3. Sonsuz devirli grup, uzunluk metriğiyle alınan kompakt bir dairesel halkanın evrensel örtüsüyle kuazi izometrik midir?
:::
