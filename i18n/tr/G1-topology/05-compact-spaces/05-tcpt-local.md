---
title: Yerel kompaktlık
source: content/G1-topology/05-compact-spaces/05-tcpt-local.md
source_hash: "629c813a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}$ doğrusu kompakt değildir ama her $x$ noktasının $[x - 1, x + 1]$ kompakt komşuluğu vardır. Analizdeki birçok uzay bu yerel anlamda kompakttır.

::: definition def:tcpt-locally-compact (Yerel kompakt uzay)
$X$ topolojik uzayının her $x$ noktası için $x \in U \subseteq K$ olacak biçimde bir $U$ açık kümesi ve bir $K$ kompakt kümesi varsa $X$ uzayına **yerel kompakt** (locally compact) denir.
:::

::: lean def:tcpt-locally-compact
:::

Her kompakt uzay, $K = X$ alınarak yerel kompakttır. $\mathbb{R}^n$, her ayrık uzay ve $\mathbb{R}^n$'nin her açık ya da kapalı alt kümesi de öyledir. $\mathbb{Q}$ uzayı yerel kompakt değildir. $0 \in U \subseteq K$ olacak biçimde $U$ açık ve $K$ kompakt olsun. O zaman $U$, bir $(-\varepsilon, \varepsilon) \cap \mathbb{Q}$ kümesini içerir. $\delta < \varepsilon$ olan bir irrasyonel sayı alın. $[-\delta, \delta] \cap \mathbb{Q}$ kümesi $\mathbb{Q}$ içinde kapalıdır ve $K$ içinde yer alır, bu yüzden @thm:tcpt-closed-subset gereğince kompakt olurdu. Ama kompakt değildir: bu kümenin noktalarından oluşan ve $\mathbb{R}$ içinde $\delta$'ya yakınsayan bir dizinin, bu küme içinde yakınsayan bir alt dizisi yoktur. Bu, @thm:cpt-sequential-equivalence teoremiyle çelişir.

Kompakt olmayan yerel kompakt bir Hausdorff uzayının eksiği azdır. $\infty$ adını verdiğimiz bir nokta ekleriz ve $\infty$'un komşuluklarını kompakt kümelerin tümleyenleri olarak alırız.

::: definition def:tcpt-one-point (Tek nokta kompaktlaştırması)
$X$ bir topolojik uzay ve $\infty$, $X$'te olmayan bir nokta olsun. $X^* = X \cup \{ \infty \}$ üzerinde, $X$'in açık kümesi olan ya da $K$, $X$'in kapalı kompakt bir alt kümesi olmak üzere $X^* \setminus K$ biçiminde yazılan kümelere açık denir. $X^*$ uzayına $X$'in **tek nokta kompaktlaştırması** (one-point compactification) denir.
:::

::: lean def:tcpt-one-point
:::

::: theorem thm:tcpt-one-point (Tek nokta kompaktlaştırması)
$X$ bir topolojik uzay olsun.

1. @def:tcpt-one-point tanımındaki açık kümeler $X^*$ üzerinde bir topoloji oluşturur. $X^*$ uzayı kompakttır ve $X$, onun açık bir alt uzayıdır.
2. $X$ yerel kompakt bir Hausdorff uzayıysa $X^*$ bir Hausdorff uzayıdır.
3. $X$ yerel kompakt bir Hausdorff uzayı, $Y$ kompakt bir Hausdorff uzayı ve $p \in Y$ olsun. $h \colon X \to Y \setminus \{ p \}$ bir homeomorfizma ise $h$ ve $\infty \mapsto p$ bir $X^* \to Y$ homeomorfizması verir.
:::

::: proof
1. Boş küme ve $X^* = X^* \setminus \varnothing$ açıktır. İkinci türden iki küme için $(X^* \setminus K_1) \cap (X^* \setminus K_2) = X^* \setminus (K_1 \cup K_2)$ olur ve kapalı kompakt kümelerin sonlu birleşimi kapalı ve kompakttır. $X$'te açık bir $U$ için $U \cap (X^* \setminus K) = U \setminus K$ olur ve bu küme $X$'te açıktır. Birleşimler için: $X$'in açık kümelerinin birleşimi $X$'te açıktır. $X^* \setminus K_i$ kümelerinin birleşimi $X^* \setminus \bigcap_i K_i$ olur ve $\bigcap_i K_i$ her $K_i$ içinde kapalıdır, bu yüzden @thm:tcpt-closed-subset gereğince kompakttır. Son olarak $(X^* \setminus K) \cup U = X^* \setminus (K \setminus U)$ olur ve $K \setminus U$ kapalı ve kompakttır. Her iki türden açık kümelerin birleşimi bu durumlara indirgenir. $X^*$'ın $X$ içinde kalan açık kümeleri $X$'in açık kümeleridir, bu yüzden $X$ açık bir alt uzaydır. $X^*$'ın bir açık örtüsü verilsin. Bu örtüde $\infty$'u içeren bir $X^* \setminus K$ kümesi vardır ve $K$'yi örtmek için sonlu sayıda küme daha yeter.
2. $X$'in iki noktası, $X$'in ayrık açık kümelerinde yer alır. $x \in X$ ve $\infty$ için $x \in U \subseteq K$ olacak biçimde $U$ açık ve $K$ kompakt alın. $K$ kümesi @thm:tcpt-compact-closed gereğince kapalıdır, bu yüzden $U$ ve $X^* \setminus K$, $x$ ve $\infty$ noktalarını içeren ayrık açık kümelerdir.
3. $g \colon X^* \to Y$ önermedeki birebir örten dönüşüm olsun. $p \notin V$ olan bir $V \subseteq Y$ kümesi ancak ve ancak $Y \setminus \{ p \}$ içinde açıksa, yani ancak ve ancak $g^{-1}(V)$, $X$'te açıksa $Y$'de açıktır. $p \in V$ olsun ve $C = Y \setminus V$ alın. $V$ açıksa $C$, $Y$'de kapalıdır, bu yüzden kompakttır ve $g^{-1}(C) = h^{-1}(C)$, $X$'in kompakt bir alt kümesidir; $X$ bir Hausdorff uzayı olduğundan kapalıdır. $g^{-1}(C)$ kompaktsa $C = h(g^{-1}(C))$ de kompakttır ve Hausdorff uzayı $Y$ içinde kapalıdır. Böylece $V$ ancak ve ancak $g^{-1}(V) = X^* \setminus g^{-1}(C)$ açıksa açıktır ve $g$ bir homeomorfizmadır.
:::

::: lean thm:tcpt-one-point
:::

$X$ kompaktken $X^* \setminus X = \{ \infty \}$ kümesi açıktır ve $\infty$ yalıtılmış bir noktadır. Bu yüzden bu yapı yalnızca kompakt olmayan uzaylar için ilgi çekicidir. O zaman $X$, $X^*$ içinde yoğundur, çünkü $\infty$'u içeren her açık küme $X$ ile kesişir.

::: proposition prop:tcpt-sphere (Küreler)
$n \ge 1$ için $\mathbb{R}^n$'nin tek nokta kompaktlaştırması, $S^n = \{ (u, v) \in \mathbb{R}^n \times \mathbb{R} : |u|^2 + v^2 = 1 \}$ küresine homeomorftur.
:::

::: proof
$N = (0, 1)$ kuzey kutbu olsun. $S^n \setminus \{ N \}$ kümesinden $\mathbb{R}^n$'ye giden $\sigma(u, v) = u / (1 - v)$ dönüşümü süreklidir. $n = 1$ durumunu ele alan @prop:tmap-stereographic önermesindeki gibi, doğrudan bir hesap bu dönüşümün birebir örten olduğunu ve sürekli tersinin şu olduğunu gösterir:
$$ \tau(t) = \Big( \frac{2 t}{|t|^2 + 1}, \frac{|t|^2 - 1}{|t|^2 + 1} \Big) . $$
Küre $\mathbb{R}^{n + 1}$ içinde kapalı ve sınırlıdır, bu yüzden kompakt ve Hausdorff'tur. @thm:tcpt-one-point teoreminin 3. maddesi $\tau$ dönüşümüne uygulanır.
:::

::: lean prop:tcpt-sphere
:::

@fig:tcpt-sphere dönüşümü $n = 2$ için gösteriyor. Düzlemde $0$'dan uzak noktalar kürede $N$'ye yakın noktalara gider, bu yüzden sonsuzdaki nokta $N$'ye gider. $n = 2$ için bu, karmaşık analizdeki Riemann küresidir.

::: figure fig:tcpt-sphere {fig=g1-tcpt-sphere width=0.8}
Kuzey kutbu $N$'den stereografik izdüşüm. $N$'den düzlemin bir $t$ noktasına çizilen doğru küreyi bir noktada daha, $\tau(t)$'de keser. $0$ merkezli $1/2$, $1$ ve $2$ yarıçaplı çemberler, kürede $N$'ye daha çok yaklaşan çemberlere gider.
:::

İkinci bir örnek, ayrık topolojili $\mathbb{N}$'dir. Kompakt kümeleri sonlu kümeleridir, bu yüzden $\infty$'u içeren açık kümeler, $\infty$'u ve sonlu sayıda sayı dışındaki bütün sayıları içeren kümelerdir. $\mathbb{R}$'nin $L = \{ 1/n : n \ge 1 \} \cup \{ 0 \}$ alt uzayı kompakt ve Hausdorff'tur ve $n \mapsto 1/(n + 1)$, $\mathbb{N}$'den $L \setminus \{ 0 \}$ üzerine bir homeomorfizmadır. Teoremin 3. maddesi gereğince $\mathbb{N}^*$, @fig:tcpt-onepoint-n içindeki resimde görüldüğü gibi $L$'ye homeomorftur.

::: figure fig:tcpt-onepoint-n {fig=g1-tcpt-onepoint-n width=0.9}
Üstte: ayrık $\mathbb{N}$ uzayı, sağ tarafa $\infty$ noktası eklenmiş. Altta: $\mathbb{R}$'nin $\{ 1/n \} \cup \{ 0 \}$ alt uzayı. $n \mapsto 1/(n + 1)$ ve $\infty \mapsto 0$ dönüşümü bir homeomorfizmadır; $\infty$'u içeren bir açık küme, sonlu sayıda nokta dışında bütün noktaları içerir.
:::

::: check chk:tcpt-local
1. $\mathbb{R}$'nin alt uzayı olarak $[0, 1) \cup \{ 2 \}$ yerel kompakt mıdır?
2. $[0, 1)$'in tek nokta kompaktlaştırmasını betimleyin.
3. $\mathbb{N}^*$ uzayının bir Hausdorff uzayı olduğunu doğrudan @def:tcpt-one-point tanımını kullanarak gösterin.
:::
