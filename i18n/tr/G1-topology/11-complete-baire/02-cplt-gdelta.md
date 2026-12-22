---
title: $G_\delta$ kümeleri
source: content/G1-topology/11-complete-baire/02-cplt-gdelta.md
source_hash: "cd49830d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tam bir metrik uzayın bir alt uzayı, ancak ve ancak kapalıysa tamdır. Yeni bir metrikle daha fazla alt uzay tam olur. Cevap, açık kümelerin sayılabilir kesişimleri olan [[g-delta-set|$G_\delta$ kümeleri]] sınıfıdır (@def:baire-g-delta). Bir metrik uzayın her kapalı $F$ kümesi bir $G_\delta$ kümesidir: $\{ x : d(x, F) < 1/n \}$ açık kümelerinin kesişimidir.

::: theorem thm:cplt-open-subset (Açık alt kümeler)
$(X, d)$ tam bir metrik uzay olsun ve $U \ne X$, tümleyeni $F$ olan bir açık küme olsun. $U$ üzerinde şu fonksiyonu ele alın:
$$ \rho(x, y) = d(x, y) + \left| \frac{1}{d(x, F)} - \frac{1}{d(y, F)} \right| $$
O zaman $\rho$, $U$ üzerinde tam bir metriktir ve $U$'nun $X$'in alt uzayı olarak topolojisini verir.
:::

::: proof
$x \in U$ için $d(x, F) > 0$ olur, çünkü $F$ kapalıdır. Bu yüzden $g(x) = 1/d(x, F)$, $U$ üzerinde sürekli bir fonksiyondur ve $\rho(x, y) = d(x, y) + |g(x) - g(y)|$ bir metriktir. $d \le \rho$ olduğundan her $d$-yuvarı, aynı yarıçaplı $\rho$-yuvarını içerir. $g$ sürekli olduğundan, $x \in U$ ve $\varepsilon > 0$ için öyle bir $\delta \le \varepsilon/2$ vardır ki $d(x, y) < \delta$ iken $|g(x) - g(y)| < \varepsilon/2$ olur ve o zaman $\rho(x, y) < \varepsilon$ olur. Böylece iki metriğin açık kümeleri aynıdır.

$(x_n)$, $\rho$ için bir Cauchy dizisi olsun. Bu dizi $d$ için de bir Cauchy dizisidir, bu yüzden bir $x \in X$ için $x_n \to x$ olur. $g(x_n)$ sayıları $\mathbb{R}$'de bir Cauchy dizisi oluşturur, bu yüzden bir $M$ ile sınırlıdırlar. O zaman her $n$ için $d(x_n, F) \ge 1/M$ olur ve $d(\cdot, F)$ sürekli olduğundan $d(x, F) \ge 1/M$ olur. Yani $x \in U$ ve $U$ içinde $x_n \to x$ olur. İki metriğin yakınsak dizileri aynıdır, bu yüzden $\rho(x_n, x) \to 0$ olur.
:::

::: lean thm:cplt-open-subset
:::

$|g(x) - g(y)|$ terimi, $F$'ye yakın ve ondan farklı uzaklıklarda olan iki nokta için büyüktür. $U$'nun sınırına doğru giden bir dizi artık bir Cauchy dizisi değildir (@fig:cplt-open-subset).

::: figure fig:cplt-open-subset {fig=g1-cplt-open-subset width=0.9}
Düzlemdeki bir açık $U$ dairesi için @thm:cplt-open-subset teoremindeki metrik. (a) $x_n$ noktaları $F$ sınır çemberine doğru gider; $d$ için yakındırlar. (b) Bir yarıçap boyunca $g(x) = 1/d(x, F)$ fonksiyonunun grafiği: $g(x_n)$ değerleri sınırsız büyür, bu yüzden $x_n$ noktaları $\rho$ için birbirinden uzaktır.
:::

::: theorem thm:cplt-alexandrov (Alexandroff ve Hausdorff)
Tam metriklenebilir bir uzayın bir $G_\delta$ alt kümesi tam metriklenebilirdir.
:::

::: proof
$d$, $X$ üzerinde uyumlu tam bir metrik olsun ve $G = \bigcap_n U_n$ olsun; her $U_n$ açıktır. $U_n \ne X$ olduğunu varsayabiliriz; $F_n = X \setminus U_n$ olsun ve $G$ üzerinde $g_n(x) = 1/d(x, F_n)$ alalım. Şunu tanımlayın:
$$ \rho(x, y) = d(x, y) + \sum_{n \ge 1} 2^{-n} \min \bigl( |g_n(x) - g_n(y)|, 1 \bigr) . $$
@thm:metz-countable-product ve @thm:cplt-open-subset teoremlerindeki gibi, her $g_n$ fonksiyonu $G$ üzerinde sürekli olduğundan $\rho$, $G$ üzerinde $G$'nin topolojisini veren bir metriktir. $(x_k)$, $\rho$ için bir Cauchy dizisi olsun. Bu dizi $d$ için de Cauchy'dir, bu yüzden $X$ içinde $x_k \to x$ olur. Her $n$ için $g_n(x_k)$ sayıları bir Cauchy dizisi oluşturur, bu yüzden sınırlıdırlar ve daha önceki gibi $x \in U_n$ olur. Yani $x \in G$ ve $\rho(x_k, x) \to 0$ olur.
:::

::: lean thm:cplt-alexandrov
:::

Karşıtı her metrik uzayda geçerlidir.

::: theorem thm:cplt-gdelta-converse (Tam metriklenebilir alt uzaylar $G_\delta$ kümeleridir)
$Y$, bir $(X, d)$ metrik uzayının bir alt uzayı olsun. $Y$ tam metriklenebilir ise $Y$, $X$'in bir $G_\delta$ kümesidir.
:::

::: proof
$\rho$, $Y$ üzerinde uyumlu tam bir metrik olsun ve $\overline{Y}$, $Y$'nin $X$ içindeki kapanışı olsun. $n \ge 1$ için $W_n$, $d$-çapı $1/n$'den küçük olan ve $Y$ ile kesişimi $\rho$-çapı $1/n$'den küçük bir küme olan $X$'in açık $V$ kümelerinin birleşimi olsun. Her $W_n$ açıktır. Her $y \in Y$, $W_n$ içindedir. $y$ merkezli $1/(3n)$ yarıçaplı $\rho$-yuvarı $Y$'de açıktır, bu yüzden $X$'in bir açık $V$ kümesi için $V \cap Y$'ye eşittir ve $V$'yi $d$-çapı $1/n$'den küçük olacak şekilde küçültebiliriz.

Böylece $Y \subseteq \overline{Y} \cap \bigcap_n W_n$ olur. $x$ sağ tarafta olsun. $W_n$'nin tanımındaki gibi $x$'i içeren $V_n$ açık kümelerini seçin ve $y_n \in V_1 \cap \dots \cap V_n \cap Y$ alın; $x \in \overline{Y}$ olduğundan bu mümkündür. $m \ge n$ için hem $y_m$ hem $y_n$, $V_n \cap Y$ içindedir, bu yüzden $\rho(y_m, y_n) < 1/n$ olur. Yani $(y_n)$, $\rho$ için Cauchy'dir ve bir $y \in Y$ noktasına yakınsar; $d$ için de yakınsar. Ama $d(y_n, x) < 1/n$ olduğundan $x = y \in Y$ olur. Böylece $Y = \overline{Y} \cap \bigcap_n W_n$ olur. Kapalı $\overline{Y}$ kümesi bir $G_\delta$ kümesidir, bu yüzden $Y$ de öyledir.
:::

::: theorem thm:cplt-irrationals (İrrasyonel sayılar)
İrrasyonel sayıların $\mathbb{P} = \mathbb{R} \setminus \mathbb{Q}$ kümesi tam metriklenebilirdir.
:::

::: proof
$\mathbb{P}$ kümesi, $q \in \mathbb{Q}$ için sayılabilir sayıda $\mathbb{R} \setminus \{ q \}$ açık kümesinin kesişimidir. @thm:cplt-alexandrov teoremini uygulayın.
:::

::: lean thm:cplt-irrationals
:::

::: proposition prop:cplt-rationals (Rasyonel sayılar)
$\mathbb{Q}$ uzayı tam metriklenebilir değildir.
:::

::: proof
Tam metriklenebilir olsaydı, @thm:cplt-gdelta-converse gereğince $\mathbb{R}$'nin bir $G_\delta$ kümesi olurdu. @prop:baire-rationals gereğince değildir. Doğrudan bir ispat @cor:cplt-baire sonucunu kullanır: $\mathbb{Q} \setminus \{ q \}$ kümeleri, kesişimi boş olan, $\mathbb{Q}$'nun sayılabilir çoklukta yoğun açık kümeleridir.
:::

::: check chk:cplt-gdelta
1. $[0, 1)$ aralığını $\mathbb{R}$'nin açık kümelerinin sayılabilir bir kesişimi olarak yazın.
2. $\mathbb{R}$ içinde $U = (0, \infty)$ için @thm:cplt-open-subset teoremindeki $\rho$ metriği nedir?
3. $[0, 1]$ içindeki irrasyonel sayıların kümesi tam metriklenebilir midir? $[0, 1]$ içindeki rasyonel sayıların kümesi tam metriklenebilir midir?
:::
