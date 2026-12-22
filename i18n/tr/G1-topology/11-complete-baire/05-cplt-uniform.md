---
title: Düzgün uzaylar
source: content/G1-topology/11-complete-baire/05-cplt-uniform.md
source_hash: "57330efe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir topoloji, hangi noktaların bir noktaya yakın olduğunu söyler. İki nokta çiftinin ne zaman eşit derecede yakın olduğunu söylemez. Cauchy dizileri, düzgün süreklilik ve tamlık ise buna ihtiyaç duyar. Bir metrik bunu $\{ (x, y) : d(x, y) < \varepsilon \}$ kümeleriyle söyler. Düzgün uzay bu kümeleri tutar, sayıları bırakır.

$U, V \subseteq X \times X$ bağıntıları için $U^{-1} = \{ (y, x) : (x, y) \in U \}$, $V \circ V = \{ (x, z) : (x, y), (y, z) \in V \text{ şu değerlerden biri için: } y \}$ ve köşegen için $\Delta_X = \{ (x, x) : x \in X \}$ yazın.

::: definition def:cplt-uniform-space (Düzgün uzay)
$X \times X$ üzerinde aşağıdaki özelliklere sahip bir $\mathcal{U}$ [[set-filter|filtresine]], $X$ kümesi üzerinde bir **düzgün yapı** (uniform structure) denir.

1. Her $U \in \mathcal{U}$ kümesi $\Delta_X$'i içerir.
2. $U \in \mathcal{U}$ ise $U^{-1} \in \mathcal{U}$ olur.
3. Her $U \in \mathcal{U}$ için $V \circ V \subseteq U$ olacak şekilde bir $V \in \mathcal{U}$ vardır.

Bir düzgün yapıyla birlikte verilen $X$ kümesine **düzgün uzay** (uniform space) denir.
:::

::: lean def:cplt-uniform-space
:::

::: definition def:cplt-entourage (Dolay)
Bir $\mathcal{U}$ düzgün yapısının üyelerine onun **dolay**ları (entourage) denir. Bir $U$ dolayı ve $x \in X$ için $U[x] = \{ y : (x, y) \in U \}$ yazın.
:::

::: lean def:cplt-entourage
:::

$(x, y) \in U$ ifadesini “$x$ ve $y$ birbirine $U$-yakındır” diye okuyun. Koşul 3 üçgen eşitsizliğidir: $V$ büyüklüğündeki iki adım, toplamda en çok $U$ büyüklüğünde bir adım eder (@fig:cplt-entourage). Bir düzgün uzayın bir topolojisi vardır: bir $U$ dolayı için $U[x] \subseteq N$ oluyorsa $N$ kümesi $x$'in bir komşuluğudur. Aksiyomları @exr:cplt-uniform-topology alıştırması kontrol ediyor. Düzgün uzaylar arasındaki bir $f \colon X \to Y$ dönüşümü, $Y$'nin her $V$ dolayı için $\{ (x, x') : (f(x), f(x')) \in V \}$ kümesi $X$'in bir dolayı ise düzgün süreklidir.

::: figure fig:cplt-entourage {fig=g1-cplt-entourage width=0.85}
$\mathbb{R}$'nin dolayları, $X \times X$ karesinde çizilmiştir. (a) $\Delta_X$ köşegeninin çevresinde, uzaklığı $\varepsilon$'dan küçük olan ikililerin oluşturduğu $U_\varepsilon$ bandı. $x$'ten geçen düşey kesit $U_\varepsilon[x] = (x - \varepsilon, x + \varepsilon)$'dur. (b) $V \circ V \subseteq U$ olan bir $V$ dolayı: genişliğin yarısı kadar olan bant.
:::

::: proposition prop:cplt-metric-uniform (Bir metriğin düzgün yapısı)
$(X, d)$ bir metrik uzay olsun ve $U_\varepsilon = \{ (x, y) : d(x, y) < \varepsilon \}$ alınsın. $\varepsilon > 0$ olan bir $U_\varepsilon$ kümesini içeren kümeler bir düzgün yapı oluşturur. Bu yapının topolojisi metriğin topolojisidir ve metrik uzaylar arasındaki düzgün sürekli dönüşümleri N3'tekilerdir.
:::

::: proof
$U_\varepsilon$ kümeleri bir filtre tabanı oluşturur, çünkü $U_\varepsilon \cap U_\delta = U_{\min(\varepsilon, \delta)}$ olur. Her biri $\Delta_X$'i içerir, her biri simetriktir ve üçgen eşitsizliği gereğince $U_{\varepsilon/2} \circ U_{\varepsilon/2} \subseteq U_\varepsilon$ olur. $U_\varepsilon[x]$ kümesi $B(x, \varepsilon)$ yuvarıdır, bu yüzden komşuluklar metriğin komşuluklarıdır. $f$ üzerindeki koşul şunu söyler: her $\varepsilon > 0$ için, $d(x, x') < \delta$ olduğunda $d(f(x), f(x')) < \varepsilon$ olacak şekilde bir $\delta > 0$ vardır. Bu, [[uniformly-continuous-map|düzgün süreklilik]]tir.
:::

::: lean prop:cplt-metric-uniform
:::

Denk metrikler farklı düzgün yapılar verebilir. $(0, 1)$ üzerinde, Kısım 1'deki $\rho$ metriği $h$ dönüşümünü düzgün sürekli yapar, olağan metrik yapmaz. Demek ki düzgün yapı topolojiden fazlasını, metrikten azını taşır.

::: proposition prop:cplt-group-uniform (Bir topolojik grubun düzgün yapısı)
$G$, birim elemanı $e$ olan bir [[topological-group|topolojik grup]] olsun. $e$'nin bir $V$ komşuluğu için $U_V = \{ (x, y) : x^{-1} y \in V \}$ olsun. Bir $U_V$ kümesini içeren kümeler $G$ üzerinde bir düzgün yapı oluşturur ve bu yapının topolojisi $G$'nin topolojisidir.
:::

::: proof
$U_V$ kümeleri bir filtre tabanı oluşturur, çünkü $U_V \cap U_W = U_{V \cap W}$ olur. $e \in V$ olduğundan her biri $\Delta_G$'yi içerir. $y^{-1} x = (x^{-1} y)^{-1}$ olduğundan $U_V^{-1} = U_{V^{-1}}$ olur ve ters alma sürekli olduğundan $V^{-1}$, $e$'nin bir komşuluğudur. Çarpma $(e, e)$ noktasında süreklidir, bu yüzden $e$'nin $W W \subseteq V$ olan bir $W$ komşuluğu vardır. $x^{-1} y \in W$ ve $y^{-1} z \in W$ ise $x^{-1} z = (x^{-1} y)(y^{-1} z) \in V$ olur, yani $U_W \circ U_W \subseteq U_V$ olur. Son olarak $U_V[x] = x V$ olur ve $x$ ile soldan öteleme bir homeomorfizma olduğundan $xV$ kümeleri $x$'in komşuluklarıdır.
:::

## Cauchy filtreleri ve tamlık

Bir metrik uzaydaki $(x_n)$ dizisi, her $\varepsilon$ için bir $\{ x_n : n \ge N \}$ kuyruğunun bütün nokta çiftleri $U_\varepsilon$ içindeyse bir Cauchy dizisidir. Filtre, kuyrukların yerini alır.

::: definition def:cplt-cauchy-filter (Cauchy filtresi)
Bir $X$ düzgün uzayında her $U$ dolayı için $A \times A \subseteq U$ olan bir $A \in \mathcal{F}$ varsa $\mathcal{F}$ filtresine bir **Cauchy filtresi** (Cauchy filter) denir. Her Cauchy filtresi yakınsıyorsa $X$ uzayına tam denir.
:::

::: lean def:cplt-cauchy-filter
:::

Yakınsak bir filtre bir Cauchy filtresidir. $\mathcal{F} \to x$ olsun (@def:fil-filter-limit) ve $U$ bir dolay olsun. $V \circ V \subseteq U$ olan simetrik bir $V$ dolayı alın; örneğin $W \circ W \subseteq U$ olan bir $W$ için $W \cap W^{-1}$. O zaman $A = V[x]$, $x$'in bir komşuluğudur, dolayısıyla $A \in \mathcal{F}$ olur ve $A$'nın iki noktası $V \circ V$-yakındır.

::: proposition prop:cplt-metric-complete (Tamlığın iki anlamı)
Bir metrik uzay, ancak ve ancak her Cauchy dizisi yakınsıyorsa bir düzgün uzay olarak tamdır.
:::

::: proof
Uzay bir düzgün uzay olarak tam olsun ve $(x_n)$ bir Cauchy dizisi olsun. Dizinin kuyrukları bir filtre tabanı oluşturur ve bu tabanın filtresi bir Cauchy filtresidir. Filtre bir $x$ noktasına yakınsar, bu yüzden $x$ merkezli her yuvar bir kuyruk içerir ve $x_n \to x$ olur. Tersine, her Cauchy dizisi yakınsasın ve $\mathcal{F}$ bir Cauchy filtresi olsun. $A_n \times A_n \subseteq U_{1/n}$ olan $A_n \in \mathcal{F}$ kümelerini ve $x_n \in A_1 \cap \dots \cap A_n$ noktalarını seçin. $m \ge n$ için $x_m$ ve $x_n$ noktaları $A_n$ içindedir, bu yüzden $d(x_m, x_n) < 1/n$ olur ve bir $x$ için $x_n \to x$ olur. $A_n$'nin her noktasının $x_n$'e uzaklığı $1/n$'den küçüktür, dolayısıyla $A_n \subseteq B(x, 1/n + d(x_n, x))$ olur ve bu yuvar $\mathcal{F}$'ye aittir. Yarıçapı $0$'a gider, bu yüzden $x$ merkezli her yuvar $\mathcal{F}$'ye aittir ve $\mathcal{F} \to x$ olur.
:::

::: lean prop:cplt-metric-complete
:::

Demek ki bir topolojik grubun, metrik olmadan da kendi Cauchy filtreleri ve kendi tamlığı vardır. Toplama altında $\mathbb{Q}$ grubu tam değildir ve tamlaması $\mathbb{R}$'dir. Bir düzgün uzayın topolojisi @def:ury-completely-regular içindeki ayırma özelliğine sahiptir ve ancak ve ancak dolayların kesişimi $\Delta_X$ ise bir $T_1$ topolojisidir. Tersine, her tam regüler uzayın, topolojisini veren bir düzgün yapısı vardır [@engelking1989]. @fig:cplt-classes içindeki resim üç yapı türünü gösteriyor.

::: figure fig:cplt-classes {fig=g1-cplt-classes width=0.8}
Metriklerden topolojilere. Bir metrik bir düzgün yapı verir ve $T_1$ topolojili bir düzgün yapı tam regüler bir topoloji verir. Her ok bir şeyi unutur: $(0, 1)$ üzerinde aynı topolojiye sahip iki metrik farklı düzgün yapılar verebilir. Her tam regüler topoloji bir düzgün yapıdan gelir, ama yalnızca metriklenebilir olanlar bir metrikten gelir. $\{ 0, 1 \}^{\mathbb{R}}$ grubunun bir düzgün yapısı vardır ve uyumlu bir metriği yoktur.
:::

::: check chk:cplt-uniform
1. $\{ (x, y) \in \mathbb{R}^2 : |x - y| < 1 + |x| \}$ kümesinin, $\mathbb{R}$'nin metrik düzgün yapısının bir dolayı olduğunu gösterin.
2. $(\mathbb{R}, +)$ grubunda $V = (-1, 1)$ için $U_V$ dolayı nedir?
3. Bir $X$ kümesi üzerinde, $\Delta_X$'i içeren bütün kümelerin ailesi bir düzgün yapı mıdır? Topolojisi nedir?
:::
