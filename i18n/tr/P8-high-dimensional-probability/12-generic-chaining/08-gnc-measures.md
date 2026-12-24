---
title: Ölçüler, elipsoitler ve işaretler
source: content/P8-high-dimensional-probability/12-generic-chaining/08-gnc-measures.md
source_hash: "95005883"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Birçok küme yerine bir ölçü

$T$ üzerindeki bir olasılık ölçüsü, bütün bir kabul edilebilir dizinin bilgisini taşıyabilir. Büyük ölçülü bir komşuluğu olan bir $t$ noktası ucuzdur, boş bir bölgedeki bir nokta ise pahalıdır.

::: proposition prop:gnc-measure (Bir ölçü ile biçim) {lean="none: it is equivalent to the definition that the text ties"}
Öyle evrensel $c, C > 0$ sabitleri vardır ki
$$ c \, \gamma_2(T, d) \le \inf_\mu \, \sup_{t \in T} \int_0^\infty \sqrt{\log \frac{1}{\mu(B(t, \varepsilon))}} \, d\varepsilon \le C \, \gamma_2(T, d) , $$ {#eq:gnc-measure}
burada infimum, $T$ üzerindeki, sayılabilir bir küme üzerinde yoğunlaşmış bütün $\mu$ olasılık ölçüleri üzerinden alınır.
:::

Önermenin ispatı @exr:gnc-measure alıştırmasıdır. @eq:gnc-measure içindeki supremumu sonlu yapan bir ölçüye **baskın ölçü** (majorizing measure) denir. Kısım 12.1'deki $t_1, \ldots, t_n$ noktaları için, $k < n$ olan $t_k$ noktasına $\frac{3}{\pi^2 k^2}$ kütlesini, kalanı da $t_n$ noktasına verin. O zaman supremum her $n$ için $3.2$'den küçüktür.

## Elipsoitler

::: proposition prop:gnc-ellipsoid (Bir elipsoidin $\gamma_2$ değeri) {lean="none: the lower bound rests on thm:gnc-upper"}
$a_1 \ge a_2 \ge \cdots \ge a_n > 0$ ve $\mathcal{E} = \{ x \in \mathbb{R}^n : \sum_i x_i^2/a_i^2 \le 1 \}$ olsun. Evrensel $c, C > 0$ sabitleriyle şu geçerlidir:
$$ c \, \Big( \sum_{i=1}^n a_i^2 \Big)^{1/2} \le \gamma_2(\mathcal{E}, \lvert \cdot \rvert) \le C \, \Big( \sum_{i=1}^n a_i^2 \Big)^{1/2} . $$ {#eq:gnc-ellipsoid}
:::

::: proof
Cauchy ve Schwarz eşitsizliği gereğince $\sup_{x \in \mathcal{E}} \langle g, x \rangle = \big( \sum_i a_i^2 g_i^2 \big)^{1/2}$ olur. Bu uzunluğun ortalaması en çok $(\sum_i a_i^2)^{1/2}$'dir. Bu ortalama en az, $a_i \mathbb{E} \lvert g_i \rvert$ ortalamalarından oluşan vektörün uzunluğu kadardır; bu uzunluk da $\sqrt{2/\pi} \, (\sum_i a_i^2)^{1/2}$'dir. Şimdi @thm:gnc-majorizing teoremini kullanın.
:::

Sağdaki eşitsizliğin Gauss değişkenleri kullanmayan doğrudan bir ispatı da vardır (@exr:gnc-ellipsoid). $a_i = 1/\sqrt i$ olsun. O zaman $\gamma_2$'nin mertebesi $\sqrt{\log n}$'dir ve @exr:chn-ellipsoid gereğince entropi integrali en az $\log n$ mertebesindedir (@fig:gnc-ellipsoid).

::: figure fig:gnc-ellipsoid {fig=p8-gnc-ellipsoid width=0.8}
Yarı eksenleri $1/\sqrt i$, $i \le n$, olan elipsoitler; $n$, $10$ ile $10^6$ arasındadır. Noktalı düz çizgi: bir örneklemden bulunan $w(\mathcal{E})$ genişliği. Kesik çizgi: $(\sum_i a_i^2)^{1/2}$. Noktalardan oluşan çizgi: $0.147 \log n$, yani entropi integrali için Bölüm 10'daki alt sınır. Her eğri $n = 10$'daki değerine bölünmüştür, bu yüzden yalnızca büyüme karşılaştırılabilir.
:::

## Rastgele işaretlerin toplamları

$T \subseteq \ell^2$ olsun ve $\varepsilon_1, \varepsilon_2, \ldots$ bağımsız rastgele işaretler olsun. $\sum_i \varepsilon_i t_i$, $t \in T$, sürecine **Bernoulli süreci** (Bernoulli process) denir. Şöyle yazarız:
$$ b(T) = \mathbb{E} \sup_{t \in T} \sum_i \varepsilon_i t_i , \qquad w(T) = \mathbb{E} \sup_{t \in T} \sum_i g_i t_i , $$
burada her zamanki gibi, sonlu alt kümeler üzerinden ortalamaların supremumu alınır. İki basit üst sınır vardır. Birincisi $b(T) \le \sup_{t \in T} \sum_i \lvert t_i \rvert$ sınırıdır, çünkü her işaret en çok $1$'dir. İkincisi şudur:
$$ b(T) \le \sqrt{\pi/2} \; w(T) . $$ {#eq:gnc-bernoulli-easy}
İkincisi için $g_i = \varepsilon_i \lvert g_i \rvert$ yazın ve $\lvert g_i \rvert$ üzerinden ortalamayı supremumun içinde alın. $\ell^1$'in $\mathbb{R}^n$ içindeki birim yuvarı için birinci sınır kesindir, $b(T) = 1$, ama $w(T)$, $\sqrt{2 \log n}$ gibi büyür. İki basit sınırın bir karışımı her zaman yeterli midir?

::: theorem thm:gnc-bernoulli (Bednorz ve Latała) {lean="none: the proof is not in this volume"}
Aşağıdaki özelliği taşıyan evrensel bir $C$ sabiti vardır. $T \subseteq \ell^2$ boş olmayan ve $b(T) < \infty$ koşulunu sağlayan bir küme olsun. O zaman öyle $T_1, T_2 \subseteq \ell^2$ kümeleri vardır ki $T \subseteq T_1 + T_2$ ve
$$ \sup_{t \in T_1} \sum_i \lvert t_i \rvert \le C \, b(T) , \qquad w(T_2) \le C \, b(T) . $$ {#eq:gnc-bernoulli}
:::

İspat [@bednorzlatala2014, Teorem 1.1] içindedir. Teorem, basit sınırlarla birlikte, her $T$ kümesi için $b(T)$'yi sabit bir çarpan farkıyla belirler. @exr:gnc-bernoulli basit yarıyı içerir ve öbür yarıyı sonlu kümelere indirger.

## Rastgele alt kümeler

$X$ sonlu bir küme ve $0 < p < 1$ olsun. $X_p \subseteq X$ rastgele kümesi, $X$'in her noktasını ötekilerden bağımsız olarak $p$ olasılığıyla içerir. $\lambda_i \ge 0$ olan $\lambda = (\lambda_i)_{i \in X}$ ağırlıkları için $\sum_{i \in X_p} \lambda_i$ toplamları bir **seçici süreci** (selector process) oluşturur; bir $\Lambda$ ailesindeki her $\lambda$ için bir değişken vardır. Şöyle tanımlayalım:
$$ M = \mathbb{E} \sup_{\lambda \in \Lambda} \sum_{i \in X_p} \lambda_i . $$
Supremum ne zaman $M$'den çok daha büyük olabilir? $X$'in alt kümelerinden oluşan bir $\mathcal{F}$ ailesine, şu koşulları sağlayan bir $\mathcal{G}$ alt kümeler ailesi varsa $p$-*küçük* deriz: $\mathcal{F}$'nin her üyesi $\mathcal{G}$'nin bir üyesini içerir ve
$$ \sum_{S \in \mathcal{G}} p^{\lvert S \rvert} \le \frac12 . $$ {#eq:gnc-small}
O zaman $\mathcal{G}$ üzerinden birleşim sınırı $\mathbb{P}(X_p \in \mathcal{F}) \le \frac12$ verir. Örneğin $\lvert X \rvert = N$, $L \ge 2e$ ve $k = \lceil LpN \rceil \ge 1$ olsun. En az $k$ noktalı kümelerin ailesi $p$-küçüktür: $\mathcal{G}$ olarak $k$ noktalı bütün kümeleri alın ve $\binom Nk p^k \le (eNp/k)^k \le (e/L)^k \le \frac12$ eşitsizliklerini kullanın.

::: theorem thm:gnc-selector (Park ve Pham) {lean="none: the proof is not in this volume"}
Aşağıdaki özelliği taşıyan evrensel bir $L > 0$ sabiti vardır. $X$ sonlu bir küme olsun, $0 < p < 1$ olsun ve $\Lambda$, $0 < M < \infty$ koşulunu sağlayan, $\lambda_i \ge 0$ ağırlıklarından oluşan bir aile olsun. O zaman
$$ \Big\{ S \subseteq X : \; \sup_{\lambda \in \Lambda} \sum_{i \in S} \lambda_i \ge L M \Big\} $$ {#eq:gnc-selector}
ailesi $p$-küçüktür.
:::

İspat [@parkpham2024b, Teorem 1.2] içindedir. Markov eşitsizliği gereğince $X_p$'nin bu ailede olma olasılığı en çok $1/L$'dir. Teorem daha fazlasını söyler: bu olasılığın küçük olduğunu bir birleşim sınırı gösterir.

::: check chk:gnc-measures
1. @eq:gnc-measure içindeki integrali, aralarındaki uzaklıklar eşit ve $a$ olan $N$ nokta ve düzgün ölçü için hesaplayın.
2. @thm:gnc-bernoulli içindeki $T_1$ ve $T_2$ kümelerini, $\mathbb{R}^n$ içinde $\ell^1$'in birim yuvarı ve $\ell^2$'nin birim yuvarı için bulun.
:::
