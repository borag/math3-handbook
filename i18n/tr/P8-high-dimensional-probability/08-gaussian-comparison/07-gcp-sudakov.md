---
title: Sudakov alt sınırı
source: content/P8-high-dimensional-probability/08-gaussian-comparison/07-gcp-sudakov.md
source_hash: "a61178fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kümenin birçok noktası birbirinden uzaksa supremum büyüktür. Bağımsız değişkenlerle karşılaştırma bunu kesinleştirir. $N(T, d, \varepsilon)$, bir sürecin kanonik metriği $d$ için @def:rmn-covering içindeki [[covering-number|örtme sayısı]] olsun.

::: theorem thm:gcp-sudakov (Sudakov alt sınırı) {lean="none: not in Mathlib"}
Öyle bir evrensel $c > 0$ sabiti vardır ki boş olmayan bir $T$ kümesi üzerindeki her merkezlenmiş $(X_t)_{t \in T}$ Gauss süreci ve her $\varepsilon > 0$ için şu geçerlidir:
$$ \mathbb{E} \sup_{t \in T} X_t \ge c \, \varepsilon \sqrt{\log N(T, d, \varepsilon)} . $$ {#eq:gcp-sudakov}
Bir $\varepsilon > 0$ için $N(T, d, \varepsilon) = \infty$ ise sol taraf $\infty$ olur.
:::

Bu alt sınıra **Sudakov alt sınırı** (Sudakov minoration) denir.

::: proof
$t_1, \ldots, t_N \in T$ noktaları $i \ne j$ için $d(t_i, t_j) \ge \varepsilon$ koşulunu sağlasın. Bağımsız standart Gauss değişkenleri $g_i$ için $Y_i = \frac{\varepsilon}{\sqrt2} \, g_i$ değişkenlerinin uzaklıkları $\varepsilon \le d(t_i, t_j)$ olur. @thm:gcp-sudakov-fernique gereğince şu geçerlidir:
$$ \mathbb{E} \sup_{t \in T} X_t \ge \mathbb{E} \max_{i \le N} X_{t_i} \ge \frac{\varepsilon}{\sqrt2} \, \mathbb{E} \max_{i \le N} g_i . $$ {#eq:gcp-separated}
$N \ge 2$ için $\mathbb{E} \max_{i \le N} g_i / \sqrt{\log N}$ oranı pozitiftir ve $N \to \infty$ iken $\sqrt2$'ye yakınsar (@prop:sgv-gaussian-maximum). Demek ki bu oran en az evrensel bir $c_1 > 0$ sabiti kadardır. $N = 1$ için hem $\mathbb{E} g_1$ hem de $\log N$ değeri $0$'dır. Dolayısıyla @eq:gcp-separated eşitsizliğinin sağ tarafı, $c = c_1/\sqrt2$ olmak üzere en az $c \, \varepsilon \sqrt{\log N}$ kadardır.

$N(T, d, \varepsilon)$ sonluysa, uzaklıkları en az $\varepsilon$ olan en az $N(T, d, \varepsilon)$ nokta vardır (@prop:rmn-packing) ve @eq:gcp-sudakov eşitsizliği elde edilir. Sonsuzsa her $N$ için böyle $N$ nokta vardır ve sol taraf bütün $N$ değerleri için en az $c \, \varepsilon \sqrt{\log N}$ kadardır.
:::

Sayısal bir integrasyon $N = 2$ için $0.678$ oranını, $3 \le N \le 1000$ için ise daha büyük oranlar verir. @fig:gcp-sudakov, @eq:gcp-separated ile verilen sınırı supremumla karşılaştırır.

::: figure fig:gcp-sudakov {fig=p8-gcp-sudakov width=0.95 panels=2}
(a) Yarı eksenleri $1$ ve $\frac12$ olan bir elips ve içinde, uzaklıkları en az $\varepsilon = 0.4$ olan $13$ nokta. Çemberlerin yarıçapı $0.2$'dir. (b) Rastgele bir aramanın bulduğu ayrılmış nokta kümeleri için @eq:gcp-separated ile verilen sınırın $\varepsilon$'a göre grafiği. Kesikli çizgi, elips üzerindeki supremumun ortalamasıdır: $0.966$.
:::

::: example ex:gcp-ball-covering (Yuvar)
$\mathbb{R}^n$ uzayının birim yuvarı $B$ için supremum $\lvert g \rvert$ olur ve ortalaması en çok $\sqrt n$'dir. Böylece @thm:gcp-sudakov, $\log N(B, \varepsilon) \le n/(c\varepsilon)^2$ sınırını verir. Hacim ise $n \log(1/\varepsilon) \le \log N(B, \varepsilon) \le n \log(1 + 2/\varepsilon)$ sınırlarını verir (@prop:rmn-volume). Sabit bir $\varepsilon < 1$ için üç sınırın hepsi $n$ mertebesindedir. $\varepsilon \to 0$ iken birincisi fazlasıyla büyüktür.
:::

Supremum için örtme sayılarıyla bir üst sınır, bütün $\varepsilon$ ölçeklerini aynı anda gerektirir. Bu, Bölüm 10'un konusudur.

## Az köşeli politoplar {#sec:gcp-maurey}

Yüksek bir boyutta küçük örtülere giden doğrudan bir yol da vardır.

::: lemma lem:gcp-maurey (Maurey lemması) {lean="none: not in Mathlib"}
$K \subseteq \mathbb{R}^n$, $V$ noktanın dışbükey örtüsü olsun ve $K$'nin çapı en çok $1$ olsun. O zaman her $\varepsilon > 0$ için şu geçerlidir:
$$ N(K, \varepsilon) \le V^{\lceil 1/\varepsilon^2 \rceil} . $$ {#eq:gcp-maurey}
:::

Bir $x \in K$ noktası, $v_i$ köşeleri ve toplamı $1$ olan $\lambda_i \ge 0$ sayılarıyla $x = \sum_i \lambda_i v_i$ biçimindedir. Demek ki $\lambda_i$ olasılıkla $v_i$ olan rastgele $Z$ köşesi için $x = \mathbb{E} Z$ olur. $Z$'nin $k = \lceil 1/\varepsilon^2 \rceil$ bağımsız kopyasının ortalaması pozitif olasılıkla $x$'e yakındır ve en çok $V^k$ değer alabilir. İspat @exr:gcp-maurey alıştırmasındadır. Sınır, $n$ boyutuna bağlı değildir. @fig:gcp-maurey bir üçgen için bu değerleri gösterir.

::: figure fig:gcp-maurey {fig=p8-gcp-maurey width=0.95 panels=2}
(a) Bir üçgenin üç köşesinin, tekrara izin verilerek alınan ortalamaları. Büyük nokta $v_1$, $v_1$ ve $v_2$'nin ortalamasıdır. (b) Aynısı sekiz köşenin ortalamaları için. Kenarların uzunluğu $1$ iken, çemberlerin merkezi üçgenin bir $x$ noktası, yarıçapı ise $k = 3$ ve $k = 8$ için $1/\sqrt{2k}$'dir.
:::

Birim yuvarın içindeki az köşeli bir politopun hacmi küçüktür. Politopun $V$ köşesi varsa ve $4 \log V \le n$ ise @exr:gcp-polytope-volume şunu gösterir:
$$ \frac{\operatorname{vol}(K)}{\operatorname{vol}(B)} \le \Big( 4 \sqrt{e} \, \sqrt{\frac{\log V}{n}} \Big)^n . $$ {#eq:gcp-polytope-volume}
$1000$ boyutta bir milyon köşe için parantezin değeri $0.775$'tir ve kuvveti $10^{-110}$'dan küçüktür.

::: check chk:gcp-sudakov
1. $e_1, e_2, \ldots$ bir Hilbert uzayının ortonormal tabanı ve $X_i = g_i$ olsun. @eq:gcp-sudakov eşitsizliği neden $\mathbb{E} \sup_i g_i = \infty$ olduğunu söyler?
2. @lem:gcp-maurey içindeki merkezlerin sayısı, herhangi bir boyutta sonlu bir kümenin dışbükey örtüsü için sonludur. Bu, sonsuz boyutlu bir Hilbert uzayının birim yuvarı için de doğru mudur?
:::
