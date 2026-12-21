---
title: Tamlık topolojik bir özellik değildir
source: content/G1-topology/11-complete-baire/01-cplt-recall.md
source_hash: "e492ef72"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir metrik uzayda her [[cauchy-sequence-metric|Cauchy dizisi]] yakınsıyorsa bu uzaya [[complete-metric-space|tam]] denir (@def:cmpl-complete). @thm:baire-category gereğince tam bir metrik uzayda yoğun açık kümelerin sayılabilir bir kesişimi yoğundur, bu yüzden her tam metrik uzay bir [[baire-space|Baire uzayı]]dır. Her iki ifade de metriği kullanır. Sıradaki örnek, metriğin önemli olduğunu gösterir.

::: proposition prop:cplt-not-topological (Tamlık topolojik bir özellik değildir)
$(0, 1)$ aralığı ile $\mathbb{R}$ doğrusu, olağan metriklerle homeomorftur. Doğru tamdır, aralık ise tam değildir.
:::

::: proof
$h(x) = \tan(\pi x - \pi/2)$ dönüşümü $(0, 1)$ aralığından $\mathbb{R}$ üzerine sürekli ve kesin artandır. Tersi olan $y \mapsto 1/2 + \arctan(y)/\pi$ dönüşümü de süreklidir. Yani $h$ bir homeomorfizmadır. $n \ge 2$ için $1/n$ dizisi $(0, 1)$ içinde bir Cauchy dizisidir ve $(0, 1)$ içinde limiti yoktur.
:::

Homeomorfizma, $\mathbb{R}$'nin metriğini $(0, 1)$ üzerindeki $\rho(x, y) = |h(x) - h(y)|$ metriğine taşır. Bu metrik tamdır, çünkü $h$, $((0, 1), \rho)$ uzayından $\mathbb{R}$ üzerine bir izometridir. $(0, 1)$'in olağan topolojisini de verir, çünkü $h$ bir homeomorfizmadır. Ters yönde, $d(x, y) = |\arctan x - \arctan y|$, $\mathbb{R}$ üzerinde tam olmayan uyumlu bir metriktir: $n$ dizisi $d$ için Cauchy dizisidir ve limiti yoktur. Demek ki bir topolojinin hem tam hem de tam olmayan uyumlu metrikleri olabilir.

$(0, 1)$ üzerinde tam bir metrik bulmanın ikinci bir yolu vardır. $f(x) = 1/(x (1 - x))$ olsun ve $\Gamma \subseteq \mathbb{R}^2$, $f$'nin grafiği olsun. $\Gamma$ kümesi $\mathbb{R}^2$ içinde kapalıdır. Noktaları $y \, x (1 - x) = 1$ denklemini sağlar ve bu tür noktaların bir limiti de $0 < x < 1$ ile bu denklemi sağlar. Yani $\Gamma$ tamdır ve $(x, y) \mapsto x$ izdüşümü $\Gamma$'dan $(0, 1)$ üzerine bir homeomorfizmadır. $\Gamma$'nın metriği, $(0, 1)$ üzerinde $|x - x'| + |f(x) - f(x')|$ tam metriğini verir (@fig:cplt-graph-metric). Kısım 2 aynı yöntemi her açık küme için kullanır.

::: figure fig:cplt-graph-metric {fig=g1-cplt-graph-metric width=0.8}
$(0, 1)$ aralığı, $f(x) = 1/(x (1 - x))$ fonksiyonunun $\Gamma$ grafiği olarak; $\Gamma$ düzlemin kapalı bir alt kümesidir. $x_n = 2^{-n}$ noktaları eksen üzerinde birbirine yaklaşır, ama $\Gamma$ üzerindeki noktaları birbirinden uzaklaşarak yükselir. Bu yüzden $(x_n)$, $\Gamma$'nın metriği için bir Cauchy dizisi değildir.
:::

::: definition def:cplt-completely-metrizable (Tam metriklenebilir uzay)
Bir $X$ topolojik uzayının tam olan uyumlu bir metriği varsa $X$'e **tam metriklenebilir** (completely metrizable) denir.
:::

::: lean def:cplt-completely-metrizable
:::

Tam metriklenebilir bir uzaya homeomorf olan bir uzay da tam metriklenebilirdir, bu yüzden bu bir topolojik özelliktir. Her tam metrik uzay tam metriklenebilirdir, $(0, 1)$ de öyledir. Tam metriklenebilir bir uzayın kapalı bir alt uzayı, @thm:cmpl-closed-subspace gereğince tam metriklenebilirdir. $\mathbb{Q}$ uzayı metriklenebilirdir ama tam metriklenebilir değildir (@prop:cplt-rationals).

Baire özelliği topolojiktir. Bir kümenin $X$ içinde açık ve yoğun olması, uyumlu metriğin seçiminden bağımsızdır. Bu yüzden @thm:baire-category şunu verir.

::: corollary cor:cplt-baire (Tam metriklenebilir uzaylar Baire uzaylarıdır)
Tam metriklenebilir bir uzayda yoğun açık kümelerin her sayılabilir kesişimi yoğundur.
:::

::: lean cor:cplt-baire
:::

::: check chk:cplt-recall
1. $(0, \infty)$ üzerindeki $|x - y|$ metriği tam mıdır? Uzay tam metriklenebilir mi?
2. Bir metrik uzayın tam olmayan uyumlu bir metriği var. Yine de tam metriklenebilir olabilir mi?
3. $\Gamma$ grafiği neden kapalıdır ve $(0, 1)$ üzerinde $1/x$ grafiği, $(0, 1)$'i her iki ucunda tam yapmaya neden yetmez?
:::
