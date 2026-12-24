---
title: "Alıştırmalar"
source: content/D4-probabilistic-method/04-random-graphs/exercises.md
source_hash: "4932234f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gnp-isolated-mean {level=1}
$p = \ln n / n$ olsun. $G(n, p)$'nin yalıtılmış köşelerinin beklenen sayısının 1'e yakınsadığını gösterin. Bu sayıyı $n = 100$ ve $n = 1000$ için hesaplayın.
:::

::: exercise exr:gnp-pendant-triangle {level=1}
$H$, bir üçgene, onun bir köşesinden yeni bir köşeye giden bir ayrıt daha eklenerek elde edilen çizge olsun. $d(H)$ ve $m(H)$'yi hesaplayın. $H$ dengeli midir? Kesin dengeli midir? $H$'nin ortaya çıkışının eşiği nedir?
:::

::: exercise exr:gnp-beta-two {level=1}
$\beta(2)$'yi $1 - \beta = e^{-2\beta}$'dan, @alg:gnp-giant-fraction ile ya da ikiye bölme yöntemiyle, üç basamağa kadar bulun. $G(10^5, 2/10^5)$'in yaklaşık kaç köşesi dev bileşendedir?
:::

::: exercise exr:gnp-union-coupling {level=2}
$0 \le p \le p' \le 1$ olsun ve $r$, $1 - p' = (1 - p)(1 - r)$ eşitliğini sağlasın. $G(n, p)$ ile, aynı köşeler üzerinde ondan bağımsız bir $G(n, r)$'nin birleşiminin dağılımının $G(n, p')$'nün dağılımı olduğunu gösterin. @prop:gnp-monotone-coupling önermesinin 2. maddesini bu bağlaşımdan çıkarın.
:::

::: exercise exr:gnp-bt-decreasing {level=2}
$Q$ aşikâr olmayan azalan bir özellik olsun ve $Q^c$, $Q$ içinde olmayan çizgelerin özelliği olsun. $Q^c$'nin artan ve aşikâr olmayan bir özellik olduğunu gösterin ve @thm:gnp-bollobas-thomason teoreminden, $Q$'nun bir eşik fonksiyonu olduğunu çıkarın. $\mathbb{P}_p(Q)$ bunun iki yanında nasıl davranır?
:::

::: exercise exr:gnp-edges-poisson {level=2}
Bir $a > 0$ sabitiyle $p = 2a/n^2$ olsun. @prop:gnp-factorial-moments ile, $G(n, p)$'nin ayrıtlarının sayısının dağılımda, beklenen değeri $a$ olan Poisson dağılımına yakınsadığını gösterin.
:::

::: exercise exr:gnp-degree-one {level=2}
$p = (\ln n + \ln \ln n + c)/n$ olsun. Derecesi 1 olan köşelerin beklenen sayısının $e^{-c}$'ye, yalıtılmış köşelerin beklenen sayısının ise 0'a yakınsadığını gösterin.
:::

::: exercise exr:gnp-gilbert-small {level=2}
$C_n$, $G(n, p)$'nin bağlantılı olması olasılığı ve $q = 1 - p$ olsun. @rem:gnp-gilbert-recursion içindeki özyinelemeyle $C_4$'ü $p$ ve $q$'nun bir polinomu olarak yazın ve $p = 1/2$'de $C_4$'ü hesaplayın. Değeri, 4 etiketli köşe üzerindeki bağlantılı çizgeleri sayarak kontrol edin: 16 ağaç ve 4, 5 ve 6 ayrıtlı çizgeler.
:::

::: exercise exr:gnp-cycles-mean {level=2}
$0 < c < 1$ ve $p = c/n$ olsun. $G(n, p)$'nin bütün uzunluklardaki döngülerinin beklenen sayısının en çok $\frac{1}{2} \ln \frac{1}{1 - c}$ olduğunu gösterin. Bu sınırı $c = 1/2$ için hesaplayın ve neden $n$ ile sonsuza ıraksamadığını açıklayın.
:::

::: exercise exr:gnp-star-threshold {level=3}
$X$, $G(n, p)$ içindeki derecesi en az 3 olan köşelerin sayısı olsun. @thm:gnp-subgraph-threshold teoremini kullanmadan, $X$'in birinci ve ikinci momentleriyle, $n^{-4/3}$'ün $X \ge 1$ özelliği için bir eşik fonksiyonu olduğunu gösterin. $m(K_{1,3})$ ile karşılaştırın.
:::

::: exercise exr:gnp-components-count {level=2}
$p = (\ln n + c)/n$ olsun ve $K$, $G(n, p)$'nin bileşenlerinin sayısı olsun. $K - 1$'in dağılımda, beklenen değeri $e^{-c}$ olan Poisson dağılımına yakınsadığını gösterin.
:::

::: exercise exr:gnp-unicyclic {level=3}
$0 < c < 1$ ve $p = c/n$ olsun. $G(n, p)$'nin, tam olarak bir döngüsü ve en çok $\ln^2 n$ köşesi olan bileşenlerindeki köşelerin beklenen sayısının $n \to \infty$ iken sınırlı kaldığını gösterin. İpucu: $k$ köşeli ve $k$ ayrıtlı bağlantılı bir çizge, bir kapsayan ağaç ile bir ayrıttan oluşur ve $c e^{1 - c} < 1$'dir.
:::

::: exercise exr:gnp-rado-universal {level=3}
$R$ bir Rado çizgesi olsun.

1. Her sonlu çizgenin $R$'nin üretilmiş bir alt çizgesine izomorf olduğunu gösterin.
2. $R$'den sonlu bir köşe kümesi çıkarılınca yine bir Rado çizgesi kaldığını gösterin.
3. $R$'nin tümleyeninin bir Rado çizgesi, dolayısıyla $R$'ye izomorf olduğunu gösterin.
:::

::: exercise exr:gnp-sprinkling {level=3}
$c > 1$, $p_2 = 1/(n \ln n)$ olsun ve $p_1$, $1 - c/n = (1 - p_1)(1 - p_2)$ eşitliğini sağlasın; böylece $G(n, c/n)$, $G(n, p_1)$ ile ondan bağımsız bir $G(n, p_2)$'nin birleşimidir. Yüksek olasılıkla $G(n, p_1)$'in her bileşeninin en çok $K \ln n$ ya da en az $n^{2/3}$ köşesi olduğunu varsayın. Yüksek olasılıkla $G(n, p_2)$'nin ayrıtlarının, en az $n^{2/3}$ köşeli bütün bileşenleri bir bileşende birleştirdiğini gösterin. İpucu: büyük bileşenleri, her birinde en az $n^{2/3}$ köşe olan iki gruba ayırın ve ayırmaları sayın.
:::

::: exercise exr:gnp-evolution {level=4 source=erdosrenyi1960}
Makalenin dev bileşen hakkındaki kısmını okuyun. Erdős ve Rényi $G(n, m)$ ve $m \sim cn$ ile çalışır, bu yüzden onların kritik değeri $c = 1/2$'dir. Onların $c > 1$ için en büyük bileşen hakkındaki önermesini @prop:gnp-models ile $G(n, p)$'ye çevirin ve yöntemlerini @sec:gnp-giant kısmındaki keşifle karşılaştırın.
:::

::: exercise exr:gnp-bt-paper {level=4 source=bollobasthomason1987}
Her monoton özelliğin bir eşiği olduğunun ispatını okuyun. Makalenin, sonlu bir kümenin alt kümeleri için ispatladığı sonucu ifade edin ve @thm:gnp-bollobas-thomason teoreminin, $n$ köşenin ikilileri durumu olduğunu gösterin.
:::

::: exercise exr:gnp-connected-compute {level=2 compute=true}
@alg:gnp-sample ve @alg:gnp-components ile, $n = 1000$, $c = -1, 0, 1$ ve her biri için 1000 örnekle, $G(n, (\ln n + c)/n)$'nin bağlantılı olması olasılığını kestirin. Üreteci ve tohumu belirtin. Kestirimleri $e^{-e^{-c}}$ ile karşılaştırın.
:::

::: exercise exr:gnp-lean-apply {level=2 lean=true}
Mathlib'de `G(V, p)`, sonlu bir `V` tipi üzerindeki binom rastgele çizgenin dağılımıdır. `SimpleGraph.binomialRandom_apply` ile, çizgelerden oluşan bir `S` kümesinin olasılığını ayrıt göstergelerinin dağılımıyla ifade edin.
:::
