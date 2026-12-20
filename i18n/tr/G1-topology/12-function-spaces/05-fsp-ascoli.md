---
title: Ascoli teoremi
source: content/G1-topology/12-function-spaces/05-fsp-ascoli.md
source_hash: "c29d2e8d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N3, $K$ kompakt bir metrik uzay olduğunda $C(K)$ uzayının kompakt kümelerini buldu: bunlar sınırlı ve eş sürekli olan kapalı kümelerdir (@thm:asc-arzela-ascoli). Burada $X$ metriği olmayan bir uzaydır ve $C(X, \mathbb{R}^n)$ kompakt-açık topolojiyle donatılmıştır. $\mathbb{R}^n$ uzayının $|\cdot|$ normunu kullanırız. Bir noktada [[equicontinuous-family|eş süreklilik]] tanımı, bir $\delta$ yerine bir komşuluğa ihtiyaç duyar.

Her $\varepsilon > 0$ için $x$'in, her $f \in \mathcal{F}$ ve her $y \in N$ için $|f(y) - f(x)| < \varepsilon$ olan bir $N$ komşuluğu varsa, bir $\mathcal{F} \subseteq C(X, \mathbb{R}^n)$ ailesine $x \in X$ noktasında *eş sürekli* denir. Aile her noktada eş sürekliyse ona eş sürekli denir. Her $x$ için $\{ f(x) : f \in \mathcal{F} \}$ sınırlıysa aileye [[pointwise-bounded|noktasal sınırlı]] denir. $X$ bir metrik uzay olduğunda bunlar N3'ün tanımlarıdır (@def:asc-equicontinuous-at, @def:asc-pointwise-bounded). İspat bir lemmaya dayanır.

::: lemma lem:fsp-equicontinuous-topologies (İki topoloji aynıdır)
Eş sürekli bir $\mathcal{G} \subseteq C(X, \mathbb{R}^n)$ ailesi üzerinde noktasal topoloji ile kompakt-açık topoloji eşittir.
:::

::: proof
Kompakt-açık topoloji daha incedir. Tersini göstermek için $f \in \mathcal{G}$ alalım, $K$ kompakt olsun ve $\varepsilon > 0$ verilsin. @thm:fsp-compact-open-metric gereğince, $f$'nin öyle bir noktasal komşuluğunu bulmak yeter ki bu komşuluğun $\mathcal{G}$ içindeki noktaları $B_K(f, \varepsilon)$ içinde kalsın. Her $x \in K$ noktasının, her $g \in \mathcal{G}$ ve $y \in N_x$ için $|g(y) - g(x)| < \varepsilon/4$ olacak şekilde bir $N_x$ komşuluğu vardır. Bunların sonlu sayıdaki $N_{x_1}, \dots, N_{x_m}$ tanesi $K$'yı örter. Her $i$ için $|g(x_i) - f(x_i)| < \varepsilon/4$ olan bir $g \in \mathcal{G}$ alalım. $y \in K$ için $y \in N_{x_i}$ olacak şekilde bir $i$ seçelim. O zaman
$$ |g(y) - f(y)| \le |g(y) - g(x_i)| + |g(x_i) - f(x_i)| + |f(x_i) - f(y)| < \tfrac34 \varepsilon . $$
Dolayısıyla $\sup_K |g - f| < \varepsilon$ olur.
:::

::: theorem thm:fsp-ascoli (Ascoli teoremi)
$X$ yerel kompakt bir Hausdorff uzayı olsun ve $\mathcal{F} \subseteq C(X, \mathbb{R}^n)$ alalım. $\mathcal{F}$ ailesinin kompakt-açık topolojideki kapanışı, ancak ve ancak $\mathcal{F}$ eş sürekli ve noktasal sınırlıysa kompakttır.
:::

::: proof
$\mathcal{F}$ eş sürekli ve noktasal sınırlı olsun. $\mathcal{H}$, $\mathcal{F}$ ailesinin noktasal topolojili $(\mathbb{R}^n)^X$ içindeki kapanışı olsun. $x \in X$ ve $\varepsilon > 0$ alalım, $N$ de tanımdaki $\varepsilon/2$ için komşuluk olsun. $|h(y) - h(x)| \le \varepsilon/2$ eşitsizliği noktasal topolojide $h$ üzerine konmuş kapalı bir koşuldur, bu yüzden her $h \in \mathcal{H}$ ve $y \in N$ için sağlanır. Böylece $\mathcal{H}$ eş süreklidir ve elemanları süreklidir. Her $x$ için $C_x$, $\{ f(x) : f \in \mathcal{F} \}$ kümesinin kapanışı olsun; bu, $\mathbb{R}^n$ içinde kompakt bir kümedir. $\prod_x C_x$ çarpımı @thm:tych-tychonoff gereğince kompakttır ve $(\mathbb{R}^n)^X$ içinde kapalıdır. Bu çarpım $\mathcal{F}$'yi içerir, dolayısıyla $\mathcal{H}$'yi de içerir ve $\mathcal{H}$ noktasal topolojide kompakttır. @lem:fsp-equicontinuous-topologies gereğince $\mathcal{H}$, $C(X, \mathbb{R}^n)$ içinde kompakttır. Hausdorff olan $C(X, \mathbb{R}^n)$ uzayının kompakt kümeleri kapalıdır (@prop:fsp-hausdorff, @thm:tcpt-compact-closed). Bu yüzden $\mathcal{F}$'nin kapanışı $\mathcal{H}$ içinde yer alır ve kompakt bir kümenin kapalı alt kümesi olarak kompakttır.

Tersine, $\mathcal{K}$, $\mathcal{F}$'nin kapanışı olsun ve kompakt olsun. $f \mapsto f(x)$ dönüşümü süreklidir, dolayısıyla $\{ f(x) : f \in \mathcal{K} \}$ kompakttır ve $\mathcal{F}$ noktasal sınırlıdır. $x \in X$ ve $\varepsilon > 0$ alalım. $x \in U \subseteq K$ olacak şekilde kompakt bir $K$ ve açık bir $U$ alalım. $f \in \mathcal{K}$ için $B_K(f, \varepsilon/3)$ kümeleri @thm:fsp-compact-open-metric gereğince açıktır ve bunların sonlu sayıda tanesi, diyelim ki $f_1, \dots, f_m$ için olanlar, $\mathcal{K}$'yı örter. Her $f_i$ dönüşümü $x$ noktasında süreklidir, bu yüzden her $i$ ve $y \in N$ için $|f_i(y) - f_i(x)| < \varepsilon/3$ olacak şekilde $x$'in bir $N \subseteq U$ komşuluğu vardır. $f \in \mathcal{F}$ için $\sup_K |f - f_i| < \varepsilon/3$ olan bir $i$ alalım. $y \in N$ için
$$ |f(y) - f(x)| \le |f(y) - f_i(y)| + |f_i(y) - f_i(x)| + |f_i(x) - f(x)| < \varepsilon . $$
Dolayısıyla $\mathcal{F}$, $x$ noktasında eş süreklidir.
:::

İspatın ilk yarısı $X$ üzerinde hiçbir koşul kullanmaz. Yerel kompaktlık ikinci yarıda, $x$'in bir komşuluğu olan kompakt $K$ kümesi aracılığıyla devreye girer. $X$ kompakt bir metrik uzay olduğunda kompakt-açık topoloji, sup normunun topolojisidir (@prop:fsp-comparison) ve noktasal sınırlı eş sürekli bir aile sınırlıdır (@prop:asc-uniform-bound). Böylece @thm:fsp-ascoli, N3'teki @thm:asc-arzela-ascoli teoremini verir. Kompaktlık olmadığında koşul değişir. $\mathbb{R}$ üzerindeki $f_n(x) = \sin(n x)$ dönüşümleri $1$ ile sınırlıdır ve $0$ noktasında eş sürekli değildir, bu yüzden kapanışları kompakt değildir. $0 < t \le 1$ olan her $x \mapsto t x$ dönüşümü $\mathbb{R}$ üzerinde sınırsızdır, buna rağmen $t \in [0, 1]$ olan bu dönüşümlerin ailesinin kapanışı kompakttır.

::: check chk:fsp-ascoli
1. $C(\mathbb{R}, \mathbb{R})$ içindeki $\{ x \mapsto x + c : c \in [0, 1] \}$ ailesi eş sürekli midir? Kapanışı kompakt mıdır?
2. $c \in \mathbb{R}$ için $x \mapsto c$ sabit dönüşümlerinin ailesi noktasal sınırlı mıdır?
3. $C(X, \mathbb{R}^n)$ içindeki yakınsak bir dizi, limitiyle birlikte neden kompakt bir küme oluşturur? Eş sürekli midir?
:::
