---
title: Çözümler
source: content/G1-topology/05-compact-spaces/solutions.md
source_hash: "5a0838c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tcpt-covers
1. İkisi de kompakttır. Sierpiński uzayı sonludur. Sonlu tümleyenler topolojisinde her alt küme, metinde gösterildiği gibi kompakttır.
2. $n \in \mathbb{Z}$ için $(n - 1/2, n + 1/2)$ kümeleri açıktır ve $\mathbb{Z}$'yi örter, her biri de bir tam sayı içerir. Bunların hiçbir sonlu parçası $\mathbb{Z}$'yi örtmez.
3. Ailenin her sonlu parçasının kesişimi, en büyük indisi $n$ olan $F_n$'dir ve $F_n$ boş değildir. Bu yüzden ailenin sonlu kesişim özelliği vardır ve @thm:tcpt-fip bir ortak nokta verir.
:::

::: answer chk:tcpt-hausdorff
1. $\mathbb{Q}$ bir metrik uzaydır, bu yüzden Hausdorff uzayıdır. Sierpiński uzayı Hausdorff değildir: $0$ çevresindeki tek açık küme bütün uzaydır. $\mathbb{R}$ üzerindeki sayılabilir tümleyenler topolojisinde boş olmayan iki açık kümenin tümleyenleri sayılabilirdir, bu yüzden bu kümeler kesişir ve uzay Hausdorff uzayı değildir.
2. $t \mapsto q(t, 1)$ dönüşümü $[-1, 1]$ üzerinde süreklidir, bu yüzden $K$, @thm:tcpt-image gereğince kompakttır. $0_2$'nin her komşuluğu, küçük $t \ne 0$ için $q(t, 2) = q(t, 1)$ noktasını içerir ve bu yüzden $K$ ile kesişir. Ama $0_2 \notin K$.
3. $t \mapsto (\cos 2\pi t, \sin 2\pi t)$ dönüşümü. $[0, 1)$ kompakt değildir ve ters dönüşüm $(1, 0)$ noktasında sürekli değildir.
:::

::: answer chk:tcpt-products
1. $S^1$ çemberi $\mathbb{R}^2$'de kapalı ve sınırlıdır, bu yüzden kompakttır; $[0, 1]$ de öyledir. @thm:tcpt-finite-product teoremini uygulayın.
2. $[0, 1] \times \mathbb{R}$ kümesi sınırlı olmadığı için kompakt değildir. İkinci küme kapalıdır ve $[-1, 1]^2$ karesinin içindedir, bu yüzden kompakttır.
3. $C \subseteq X \times Y$ kapalı olsun ve $\pi$, $Y$'ye izdüşüm olmak üzere $y \notin \pi(C)$ olsun. O zaman $(X \times Y) \setminus C$ açık kümesi $X \times \{ y \}$'yi içerir. Çarpanların rolleri değiştirilerek uygulanan tüp lemması, $X \times W$ kümesi $C$ ile ayrık olacak şekilde $y$'yi içeren açık bir $W$ kümesi verir. Böylece $W$, $\pi(C)$ ile kesişmez ve $\pi(C)$ kapalıdır.
:::

::: answer chk:tcpt-variants
1. $F$, sayılabilir kompakt bir $X$ uzayında kapalı olsun ve $U_1, U_2, \dots$, $X$'in $F$'yi örten açık kümeleri olsun. $X \setminus F$ kümesini ekleyin ve $X$'in sonlu bir alt örtüsünü alın.
2. Ayrık topolojide hayır: $\mathbb{N}$ kümesinin yığılma noktası yoktur. Sonlu tümleyenler topolojisinde evet: her nokta her sonsuz kümenin yığılma noktasıdır, çünkü çevresindeki bir açık küme yalnızca sonlu sayıda noktayı dışarıda bırakır.
3. $\omega_1$ çevresindeki her açık küme, sayılabilir ordinaller içeren bir $(\alpha, \omega_1]$ aralığı içerir, bu yüzden $\omega_1$ bir yığılma noktasıdır. Sayılabilir ordinallerin bir $(\alpha_n)$ dizisinin, @prop:tcpt-omega-one ispatındaki gibi, sayılabilir bir $\gamma$ supremumu vardır. O zaman $(\gamma, \omega_1]$, hiçbir terim içermeyen ve $\omega_1$ çevresinde bulunan bir açık kümedir.
:::

::: answer chk:tcpt-local
1. Evet. $x \in [0, 1)$ noktasının, alt uzayda $[0, (x + 1)/2)$ açık kümesi vardır ve bu küme $[0, (x + 1)/2]$ kompakt kümesinin içindedir; $2$ noktası ise yalıtılmıştır.
2. $\infty \mapsto 1$ ile $[0, 1]$'e homeomorftur; bu, @thm:tcpt-one-point teoreminin 3. maddesinden çıkar. Ayrıntıları @exr:tcpt-interval-circle alıştırması istiyor.
3. $m$ ve $n$ sayılarının $\{ m \}$ ve $\{ n \}$ açık kümeleri vardır. Bir $n$ sayısının ve $\infty$ noktasının $\{ n \}$ ve $\mathbb{N}^* \setminus \{ n \}$ açık kümeleri vardır; ikincisi açıktır, çünkü $\{ n \}$ kapalı ve kompakttır.
:::

::: answer chk:tcpt-proper
1. Birincisi hastır: Kompakt bir $K \subseteq [0, R]$ kümesinin ters görüntüsü, yarıçapı $\sqrt{R}$ olan diskin kapalı bir alt kümesidir. İkincisi has değildir: $\{ 0 \}$ kümesinin ters görüntüsü bir doğrudur.
2. $f \colon X \to Y$ ve $g \colon Y \to Z$ has ise ve $K \subseteq Z$ kompaktsa, $(g \circ f)^{-1}(K) = f^{-1}(g^{-1}(K))$ olur ve $g^{-1}(K)$ kompakttır.
3. Bir $h$ homeomorfizması altında $K$'nin ters görüntüsü, $K$'nin sürekli $h^{-1}$ dönüşümü altındaki görüntüsüdür, bu yüzden @thm:tcpt-image gereğince kompakttır.
:::

## Alıştırmalar

::: solution exr:tcpt-which
1. Kompakt, çünkü sonlu bir uzayın açık kümeleri sonlu sayıdadır.
2. Kompakt değil: $\mathbb{R}^2$'de kapalı değildir ve Hausdorff uzayının kompakt bir alt kümesi kapalıdır.
3. Kompakt: $\mathbb{R}^3$'te kapalı ve sınırlıdır.
4. Kompakt değil. Küme sayılabilirse topoloji ayrıktır. Sayılamazsa, farklı $a_1, a_2, \dots$ noktalarını alın ve $U_n$'yi, $m \ne n$ olan bütün $a_m$ noktalarının kümesinin tümleyeni olarak tanımlayın. Bu kümeler açıktır ve uzayı örter, $a_n$ ise yalnızca $U_n$ içindedir.
5. Kompakt değil; bu, @sec:tcpt-covers kısmında gösterildi.
6. Kompakt. Sorgenfrey doğrusunda $0$ çevresindeki bir açık küme bir $[0, \varepsilon)$ aralığı içerir, bu yüzden sonlu tanesi dışında bütün $1/n$ noktalarını içerir; sonlu sayıda başka açık küme geri kalanı içerir.
7. Kompakt, çünkü sonlu tümleyenler topolojisinde her alt küme kompakttır.
:::

::: solution exr:tcpt-no-subcover
$\mathbb{R}$ için $(-n, n)$ aralıkları. Açık disk için $0$ merkezli, yarıçapı $1 - 1/n$ olan diskler. $\mathbb{Q} \cap [0, 1]$ için $|q - 1/\sqrt{2}| > 1/n$ olan $q$ noktalarının kümeleri: $1/\sqrt{2}$ irrasyonel olduğu için bunların birleşimi bütün kümedir ve her sonlu birleşim $1/\sqrt{2}$ yakınındaki rasyonelleri dışarıda bırakır. $[0, \omega_1)$ için $\alpha < \omega_1$ olan $[0, \alpha)$ kümeleri.
:::

::: solution exr:tcpt-interval-circle
$(0, 1)$ uzayı yerel kompakt ve Hausdorff'tur. $t \mapsto (\cos 2\pi t, \sin 2\pi t)$ dönüşümü, $(0, 1)$'den $S^1 \setminus \{ (1, 0) \}$ üzerine bir homeomorfizmadır: sürekli bir birebir örten dönüşümdür ve tersi süreklidir, çünkü değerleri $(0, 1)$ içinde olan bir argüman fonksiyonuyla verilir. Çember kompakt ve Hausdorff'tur, bu yüzden @thm:tcpt-one-point teoreminin 3. maddesi $(0, 1)^* \cong S^1$ sonucunu verir. Aynı biçimde, $[0, 1)$ aralığının birim dönüşümü $[0, 1] \setminus \{ 1 \}$ üzerine bir homeomorfizmadır, bu yüzden $[0, 1)^* \cong [0, 1]$.
:::

::: solution exr:tcpt-tube-proof
$V_y$ kümeleri $Y$'yi örter, bu yüzden bunların sonlu tanesi, $V_{y_1}, \dots, V_{y_k}$, $Y$'yi örter. $W = U_{y_1} \cap \dots \cap U_{y_k}$ olsun; bu, $x$ çevresinde bir açık kümedir. $(a, b) \in W \times Y$ olsun. O zaman bir $i$ için $b \in V_{y_i}$ ve $a \in U_{y_i}$ olur, bu yüzden $(a, b) \in U_{y_i} \times V_{y_i} \subseteq N$. Dolayısıyla $W \times Y \subseteq N$.
:::

::: solution exr:tcpt-two-compact
Her $y \in L$ için @thm:tcpt-compact-closed teoremi $U_y \supseteq K$ ve $V_y \ni y$ ayrık açık kümelerini verir. Sonlu sayıda $V_{y_1}, \dots, V_{y_k}$ kümesi $L$'yi örter. $V$ bunların birleşimi ve $U = U_{y_1} \cap \dots \cap U_{y_k}$ olsun.
:::

::: solution exr:tcpt-intersection
1. İki küme de kapalıdır, bu yüzden kesişimleri $C$ kapalıdır. $C$, kompakt $K$ kümesinin kapalı bir alt kümesidir, bu yüzden @thm:tcpt-closed-subset, $K$ alt uzayında uygulanarak, onun kompakt olduğunu verir.
2. $i = 1, 2$ için $K_i = q([-1, 1] \times \{ i \})$ olsun. İkisi de $[-1, 1]$'in sürekli görüntüsü olarak kompakttır. Kesişimleri $q(([-1, 0) \cup (0, 1]) \times \{ 1 \})$'dir; bu küme $[-1, 0) \cup (0, 1]$'e homeomorftur ve kompakt değildir.
:::

::: solution exr:tcpt-order-max
$f(X)$'in en büyük elemanı olmadığını varsayın. O zaman her $x \in X$ için $f(x) < y$ olan bir $y \in f(X)$ vardır, bu yüzden $y \in f(X)$ olan $f^{-1}((-\infty, y))$ açık kümeleri $X$'i örter. Bunların sonlu tanesi, yani $y_1, \dots, y_n$ için olanlar, $X$'i örter. $y_j$ bunların en büyüğü olsun. O zaman her $x$ için $f(x) < y_j$ olur; bu, $f(x) = y_j$ olan bir nokta için sağlanmaz.
:::

::: solution exr:tcpt-product-factors
$X \times Y \to X$ izdüşümü sürekli ve örtendir, bu yüzden $X$, @thm:tcpt-image gereğince kompakttır. Kapalı dönüşüm özelliği, çarpanları değiştirilmiş hâliyle @chk:tcpt-products içindeki 3. maddedir. $\{ (x, y) : x y = 1 \}$ hiperbolü kapalıdır ve birinci çarpana izdüşümü $\mathbb{R} \setminus \{ 0 \}$'dır, bu da kapalı değildir.
:::

::: solution exr:tcpt-lean
```lean
example {X : Type*} [TopologicalSpace X] [CompactSpace X] (s : Set X) (hs : IsClosed s) :
    IsCompact s :=
  hs.isCompact

example {X : Type*} [TopologicalSpace X] [T2Space X] (s : Set X) (hs : IsCompact s) :
    IsClosed s :=
  hs.isClosed
```
:::

::: solution exr:tcpt-omega-one-closed
1. $B$, $[\beta, \omega_1]$ kümesini $\mathcal{U}$'nun sonlu sayıda kümesi örtecek şekildeki $\beta \le \omega_1$ ordinallerinin kümesi olsun. $\mathcal{U}$'nun bir kümesi $\omega_1$'i içerir ve bir $(\alpha, \omega_1]$ aralığı içerir, bu yüzden $\alpha + 1 \in B$. $\beta$, $B$'nin en küçük elemanı olsun ve $\beta > 0$ varsayın. $\mathcal{U}$'dan bir $U$ kümesi $\beta$'yı içerir. $\beta$ bir limit ordinalse $U$, $\alpha < \beta$ olan bir $(\alpha, \beta]$ aralığı içerir ve o zaman $\alpha + 1 < \beta$ elemanı $B$ içindedir. $\beta = \alpha + 1$ ise $\mathcal{U}$'nun bir kümesi $\alpha$'yı içerir ve $\alpha \in B$ olur. İki durum da $\beta$ seçimiyle çelişir, bu yüzden $\beta = 0$.
2. $[0, \omega_1]$ uzayı kompakttır, sıralama topolojisi Hausdorff'tur ve $[0, \omega_1)$, $\omega_1$ noktası çıkarılmış alt uzaydır. $[0, \omega_1)$ yerel kompakt olduğu için @thm:tcpt-one-point teoreminin 3. maddesi uygulanır. Her $\alpha$ noktası, $[0, \alpha + 1)$ açık kümesindedir ve bu küme, 1. maddenin $\omega_1$ yerine $\alpha$ için uygulanmasıyla, $[0, \alpha]$ kompakt kümesinin içindedir.
3. $[0, \omega_1]$ içindeki bir dizi ya sonsuz kez $\omega_1$ değerini alır ve o zaman sabit bir alt dizisi vardır, ya da $[0, \omega_1)$ içinde bir alt dizisi vardır ve bu alt dizinin @prop:tcpt-omega-one önermesi gereğince yakınsak bir alt dizisi vardır.
:::

::: solution exr:tcpt-q-star
@thm:tcpt-one-point teoreminin 1. maddesi, $\mathbb{Q}^*$'ın kompakt olduğunu gösterir. $U$, $0$ çevresinde bir açık küme olsun ve $K$ kompakt olmak üzere $\mathbb{Q}^* \setminus K$, $\infty$ çevresinde bir açık küme olsun. @sec:tcpt-local kısmındaki akıl yürütmeye göre $\mathbb{Q}$'nun kompakt bir alt kümesinin $\mathbb{Q}$ içindeki içi boştur. Bu yüzden $U \not\subseteq K$ ve iki açık küme kesişir. İspatın 2. maddesi bozulur, çünkü $0$ noktasının kompakt bir komşuluğu yoktur.
:::

::: solution exr:tcpt-closed-fibres
$X \setminus U_y$ kümesi kapalıdır, bu yüzden $f(X \setminus U_y)$ kapalıdır ve $V_y$ açıktır. $f^{-1}(y) \subseteq U_y$ olduğu için $V_y$, $y$'yi içerir. Ayrıca $f^{-1}(V_y) \subseteq U_y$. Sonlu sayıda $V_{y_1}, \dots, V_{y_k}$ kümesi $K$'yi örter. O zaman $f^{-1}(K)$, $U_{y_1} \cup \dots \cup U_{y_k}$ içindedir; bu, $\mathcal{U}$'nun kümelerinden oluşan sonlu bir birleşimdir.
:::

::: solution exr:tcpt-compact-nbhds
$x \in U \subseteq K$ olacak şekilde $U$ açık ve $K$ kompakt alın. $K$ kümesi kompakt bir Hausdorff uzayıdır ve $x$ noktası ile $K \setminus (U \cap W)$ kümesi ayrıktır. İkinci küme $K$ içinde kapalıdır, bu yüzden kompakttır. $K$ içinde uygulanan @thm:tcpt-compact-closed teoremi gereğince $K$ içinde açık olan, $A \ni x$ ve $B \supseteq K \setminus (U \cap W)$ ayrık kümeleri vardır. $V = A \cap U \cap W$ olsun; bu, $X$ içinde açıktır. $K$ kapalı olduğu için kapanışı $K$ içindedir ve $K \setminus B$, $K$ içinde kapalı olup $A$'yı içerdiği için kapanış $B$ ile kesişmez. Böylece $\overline{V} \subseteq K \setminus B \subseteq U \cap W \subseteq W$ olur ve $\overline{V}$, $K$'nin kapalı bir alt kümesi olarak kompakttır.
:::

::: solution exr:tcpt-not-sequential
$S = \{ n_2, n_4, n_6, \dots \}$ olsun. $n_k$ indisleri farklı olduğu için çift sayı olan $k$ için $x_{n_k}(S) = 1$ ve tek sayı olan $k$ için $x_{n_k}(S) = 0$ olur. $S$ koordinatına izdüşüm süreklidir, bu yüzden $x_{n_k} \to x$ ise $\{ 0, 1 \}$ ayrık uzayında $x_{n_k}(S) \to x(S)$ olur. Ama bu dizi iki değeri de sonsuz kez alır, bu yüzden yakınsamaz.
:::

::: solution exr:tcpt-bicompact
Makale, her açık örtünün sonlu bir alt örtüsü olması için bikompakt sözcüğünü kullanır. Bikompakt bir uzay, @thm:tcpt-variants gereğince yığılma noktası kompakttır. Tersine, $X$ sayılabilir bir $\mathcal{B}$ tabanı olan ve yığılma noktası kompakt bir Hausdorff uzayı olsun ve $\mathcal{U}$ bir açık örtü olsun. $\mathcal{U}$'nun bir kümesinin içinde kalan her $B \in \mathcal{B}$ için böyle bir küme seçin. Seçilen kümeler sayılabilir bir alt örtü oluşturur, çünkü $x \in U \in \mathcal{U}$ olan her noktanın $x \in B \subseteq U$ olan bir taban kümesi $B$ vardır. @thm:tcpt-variants teoreminin 3. maddesi gereğince $X$ sayılabilir kompakttır, bu yüzden bu sayılabilir örtünün sonlu bir alt örtüsü vardır.
:::

::: solution exr:tcpt-alexandroff
$X$ uzayı, $X^*$ metrik uzayının bir alt uzayıdır, bu yüzden metriklenebilirdir. Her $x \in X$ için $d(x, \infty) > 0$ olur, bu yüzden bir $K_n$ içindedir. $d(\cdot, \infty)$ sürekli olduğu için $K_n$ kümesi $X^*$ içinde kapalıdır ve bu yüzden kompakttır. Sayılamaz bir ayrık uzay yerel kompakt ve metriklenebilirdir. Onun tek nokta kompaktlaştırması kompakttır ve sayılamaz sayıda yalıtılmış noktası vardır, bu yüzden ayrılabilir değildir; oysa kompakt bir metrik uzay ayrılabilirdir (@prop:cpt-separable). Bu yüzden metriklenebilir değildir.
:::
