---
title: Çözümler
source: content/G1-topology/02-maps-and-homeomorphisms/solutions.md
source_hash: "eb7df038"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tmap-continuity
1. Yalnızca sabit dönüşümler. $f(a) \ne f(b)$ ise, $f(b)$ çevresinde $f(a)$'yı içermeyen bir açık aralığın ters görüntüsü $\{ b \}$ olur ve bu açık değildir.
2. Sonlu tümleyenler topolojisinde kapalı kümeler sonlu kümeler ve $\mathbb{R}$'dir. Bire bir bir dönüşüm altında her sonlu kümenin ters görüntüsü sonludur ve $\mathbb{R}$'nin ters görüntüsü $\mathbb{R}$'dir. Bu yüzden dönüşüm, @thm:tmap-equivalent-forms içindeki (2) gereğince süreklidir.
3. $f$, $x$ noktasında sürekliyse ve $V$, $f(x)$'in bir komşuluğuysa, $f^{-1}(V)$, $x$'in bir $U$ komşuluğunu içerir, dolayısıyla kendisi de bir komşuluktur. Tersine, $U = f^{-1}(V)$ alın; o zaman $f(U) \subseteq V$ olur.
:::

::: answer chk:tmap-building
1. $(-\infty, 0]$ ve $[0, \infty)$ kümeleri kapalıdır, $x$ ve $x^2$ dönüşümleri bunlar üzerinde süreklidir ve $0$'da aynı değeri alırlar. @thm:tmap-pasting uygulanır.
2. $(a, \infty)$ kümeleri olağan topoloji için açıktır, bu yüzden birim dönüşüm süreklidir. $x \mapsto -x$ altında $(0, \infty)$'un ters görüntüsü $(-\infty, 0)$'dır ve bu $R$'de açık değildir.
3. $A = [0, 1)$ ve $B = \mathbb{R} \setminus A$ alın; dönüşümler $A$ üzerinde $0$, $B$ üzerinde $1$ olsun. Kümelerin hiçbiri ne açık ne kapalıdır ve yapıştırılan dönüşüm $0$'da ve $1$'de sıçrar.
:::

::: answer chk:tmap-homeomorphisms
1. $t \mapsto t/(1 - t)$ dönüşümü; tersi $s \mapsto s/(1 + s)$'dir.
2. Hayır. Birim dönüşüm sürekli bir bire bir örten dönüşümdür ama tersi sürekli değildir: $\{ 0 \}$, ayrık topolojide açıktır, olağan topolojide açık değildir.
3. $f$ sürekli olduğundan, @exr:tmap-closure-image gereğince $f(\overline{A}) \subseteq \overline{f(A)}$ olur. Bunu $f^{-1}$ ve $f(A)$ için uygularsak $f^{-1}(\overline{f(A)}) \subseteq \overline{A}$ elde ederiz, dolayısıyla $\overline{f(A)} \subseteq f(\overline{A})$ olur.
:::

::: answer chk:tmap-open-closed
1. Üstel fonksiyon, $\mathbb{R}$'den $(0, \infty)$ açık kümesi üzerine bir homeomorfizmadır, bu yüzden açık kümeleri $(0, \infty)$'un açık kümelerine götürür ve bunlar $\mathbb{R}$'de açıktır. Kapalı küme $\mathbb{R}$, kapalı olmayan $(0, \infty)$'a gider.
2. Ayrık bir uzayın her alt kümesi hem açık hem kapalıdır.
3. $f$ ve $g$ açıksa ve $U$ açıksa, $f(U)$ açıktır ve $g(f(U))$ da açıktır.
:::

::: answer chk:tmap-initial-final
1. $\mathbb{R}$'de açık olan $V$ için $f^{-1}(V)$ kümeleri. Ters görüntüler birleşimleri ve kesişimleri koruduğu için bunlar zaten bir topoloji oluşturur.
2. $\{ 0 \}$, $\{ 1 \}$ kümelerinin ters görüntüleri $(-\infty, 0)$ ve $[0, \infty)$'dır; yalnızca ilki açıktır. Bu yüzden açık kümeler $\varnothing$, $\{ 0 \}$ ve $\{ 0, 1 \}$'dir; bu, Sierpiński uzayının bir kopyasıdır.
3. Boş bir ailenin başlangıç topolojisi aşikâr topolojidir, çünkü boş alt taban $\{ \varnothing, X \}$'i üretir. Boş bir ailenin varış topolojisi ayrık topolojidir, çünkü her küme boş koşulu sağlar.
:::

::: answer chk:tmap-sequences
1. Bir dizi, ancak ve ancak belli bir yerden sonra $x$'e eşitse $x$'e yakınsar, çünkü $\{ x \}$, $x$'in bir komşuluğudur. Böyle bir dizi, belli bir yerden sonra $f(x)$'e eşit olan bir diziye gider ve bu dizi her uzayda $f(x)$'e yakınsar.
2. @prop:tsp-cocountable-sequences gereğince $\mathbb{R}_c$'nin yakınsak dizileri belli bir yerden sonra limitlerine eşittir ve madde 1 uygulanır.
:::

## Alıştırmalar

::: solution exr:tmap-finite-maps
1. $f^{-1}(\{ a \}) = \{ b \}$ açık değildir, bu yüzden $f$ sürekli değildir. $g$ için $\{ a \}$ ve $\{ a, b \}$ kümelerinin ters görüntüleri $\{ a, b \}$ ve $X$'tir, dolayısıyla $g$ süreklidir. $h$ için iki ters görüntü de $\{ a \}$'dır, dolayısıyla $h$ süreklidir.
2. Bir homeomorfizma, boş olmayan en küçük açık küme $\{ a \}$'yı kendi üzerine ve iki noktalı açık küme $\{ a, b \}$'yi kendi üzerine götürür. Bu yüzden önce $a$'yı, sonra $b$'yi, sonra $c$'yi sabit bırakır.
:::

::: solution exr:tmap-intervals
1. Dönüşüm bire bir örtendir; kendisi ve tersi $s \mapsto (s - a)/(b - a)$ polinomdur, dolayısıyla süreklidir.
2. Tersi $s \mapsto s/(1 + s)$'dir ve iki dönüşüm de paydaları sıfır olmayan polinomların oranlarıdır.
:::

::: solution exr:tmap-identity
$(\mathbb{R}, \mathcal{T})$'den $(\mathbb{R}, \mathcal{T}')$'ye birim dönüşüm, ancak ve ancak $\mathcal{T}' \subseteq \mathcal{T}$ ise süreklidir. Sonlu tümleyenler topolojisi diğer üçünün içinde yer alır ve her topoloji ayrık topolojinin içinde yer alır. Olağan topoloji ile sayılabilir tümleyenler topolojisi karşılaştırılamaz. $(0, 1)$ kümesi birincide açıktır, ikincide açık değildir; irrasyonel sayılar ikincide açık bir küme oluşturur, birincide oluşturmaz. Bir topolojinin kendisine giden dört birim dönüşümün dışında, sürekli olanlar sayılabilir tümleyenler, olağan ve ayrık topolojilerden sonlu tümleyenler topolojisine gider. Ayrıca ayrık topolojiden sayılabilir tümleyenler ve olağan topolojilere de giderler.
:::

::: solution exr:tmap-sierpinski
$S$'nin açık kümeleri $\varnothing$, $\{ 1 \}$ ve $S$'dir; ters görüntüleri $\varnothing$, $f^{-1}(1)$ ve $X$'tir. Yani $f$, ancak ve ancak $f^{-1}(1)$ açıksa süreklidir. $X \to S$ dönüşümü, değerinin $1$ olduğu kümeyle belirlenir, bu yüzden $U \mapsto \chi_U$ dönüşümü açık kümelerden sürekli dönüşümler üzerine bire bir örten bir dönüşümdür.
:::

::: solution exr:tmap-pasting-proof
1. $Y$'de kapalı bir $F$ için $h^{-1}(F) = \bigcup_{j=1}^{k} f_j^{-1}(F)$ olur; burada $f_j$, $A_j$ üzerindeki dönüşümdür. @thm:tmap-pasting ispatındaki gibi her $f_j^{-1}(F)$, $X$'te kapalıdır ve kapalı kümelerin sonlu birleşimi kapalıdır.
2. $Y$'de açık bir $V$ için $h^{-1}(V) = \bigcup_i f_i^{-1}(V)$ olur. $f_i^{-1}(V)$ kümesi $U_i$'de açıktır, yani $X$'in bir açık $O$ kümesi için $O \cap U_i$ biçimindedir ve $X$'te açıktır. Açık kümelerin her birleşimi açıktır.
:::

::: solution exr:tmap-graph-closed
1. $(x, y)$ grafiğin dışında olsun, yani $y \ne f(x)$. $y$'yi içeren $V$ ve $f(x)$'i içeren $W$ ayrık açık kümelerini seçin. O zaman $f^{-1}(W) \times V$ açıktır, $(x, y)$'yi içerir ve grafikle kesişmez: $(x', f(x'))$ bu kümede olsaydı, $f(x')$, $W \cap V$ içinde olurdu. Demek ki grafiğin tümleyeni açıktır.
2. Grafik $\{ (0, 0), (1, 1) \}$'dir. $(1, 0)$ noktasını içeren her temel açık küme $U \times V$ için $1 \in U$ ve $0 \in V$ olur, dolayısıyla $V = S$ olur ve küme $(1, 1)$'i de içerir. Yani grafiğin tümleyeni açık değildir.
:::

::: solution exr:tmap-closure-image
$f$ sürekli olsun ve $x \in \overline{A}$ olsun. $f(x)$'i içeren her açık $V$ kümesinin ters görüntüsü açıktır ve $x$'i içerir, dolayısıyla $A$ ile kesişir ve $V$, $f(A)$ ile kesişir. Yani $f(x) \in \overline{f(A)}$ olur. Sonra ikinci biçim sağlansın ve $A = f^{-1}(B)$ olsun. O zaman $f(\overline{A}) \subseteq \overline{f(A)} \subseteq \overline{B}$ olur, dolayısıyla $\overline{A} \subseteq f^{-1}(\overline{B})$ olur. Son olarak üçüncü biçim sağlansın ve $B$ kapalı olsun. O zaman $\overline{f^{-1}(B)} \subseteq f^{-1}(B)$ olur, dolayısıyla $f^{-1}(B)$ kapalıdır ve $f$, @thm:tmap-equivalent-forms gereğince süreklidir.
:::

::: solution exr:tmap-open-closed-examples
1. Açık değildir, çünkü $\mathbb{R}$, $[0, \infty)$ üzerine gider. Kapalıdır: $F$ kapalı olsun ve $x_n \in F$ için $x_n^2 \to y$ olsun. $(x_n)$ dizisi sınırlıdır, bu yüzden bir alt dizisi $F$ içinde bir $x$'e yakınsar ve $y = x^2 \in f(F)$ olur.
2. Açıktır, çünkü uzunluğu $2\pi$'den küçük bir açık aralık açık bir yay üzerine gider ve her açık küme bu tür aralıkların birleşimidir. Kapalı değildir: $\{ 2\pi n + 1/n : n \ge 1 \}$ kümesi, yığılma noktası olmadığı için kapalıdır ve görüntüsünün kendisine ait olmayan $(1, 0)$ yığılma noktası vardır.
3. Açıktır, çünkü $(a, b) \times (c, d)$, $(a + c, b + d)$ üzerine gider. Kapalı değildir: $\{ (x, 1/x - x) : x > 0 \}$ kümesi, $x \to 0$ iken değerleri $\infty$'a giden ve $(0, \infty)$ üzerinde sürekli olan bir dönüşümün grafiği olarak kapalıdır ve görüntüsü $(0, \infty)$'dur.
:::

::: solution exr:tmap-subbasis-order
1. $\{ \max(f, g) > a \} = \{ f > a \} \cup \{ g > a \}$ ve $\{ \max(f, g) < b \} = \{ f < b \} \cap \{ g < b \}$ olur ve ikisi de açıktır. Minimum için birleşim ile kesişimin yerini değiştirin.
2. $s = \sup_i f_i$ ise $\{ s > a \} = \bigcup_i \{ f_i > a \}$ olur ve bu açıktır. $f_n(x) = \min(1, \max(0, nx))$ dönüşümleri süreklidir ve supremumları $x \le 0$ için $0$, $x > 0$ için $1$'dir; bu sürekli değildir.
:::

::: solution exr:tmap-lean
Mathlib, kapalı küme biçimini `continuous_iff_isClosed` olarak ispatlar, kapalı bir kümenin ters görüntüsünü `IsClosed.preimage` ile, bileşkeleri `Continuous.comp` ile verir:

```lean
example {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] (f : X → Y) :
    Continuous f ↔ ∀ s : Set Y, IsClosed s → IsClosed (f ⁻¹' s) :=
  continuous_iff_isClosed

example {X Y : Type*} [TopologicalSpace X] [TopologicalSpace Y] {f : X → Y}
    (hf : Continuous f) {s : Set Y} (hs : IsClosed s) : IsClosed (f ⁻¹' s) :=
  hs.preimage hf

example {X Y Z : Type*} [TopologicalSpace X] [TopologicalSpace Y] [TopologicalSpace Z]
    {f : X → Y} {g : Y → Z} (hf : Continuous f) (hg : Continuous g) : Continuous (g ∘ f) :=
  hg.comp hf
```
:::

::: solution exr:tmap-initial-proof
1. $g$ sürekliyse $f_i \circ g$ bileşkeleri de süreklidir. Tersine, $f_i^{-1}(V)$ kümeleri $X$'in bir alt tabanını oluşturur ve $g^{-1}(f_i^{-1}(V)) = (f_i \circ g)^{-1}(V)$ açıktır. @prop:tmap-subbasis-test gereğince $g$ süreklidir.
2. $\mathcal{T}$ başlangıç topolojisi olsun. $(X, \mathcal{T}') \to (X, \mathcal{T}')$ birim dönüşümü süreklidir, bu yüzden her $f_i$, $\mathcal{T}'$ üzerinde süreklidir ve $\mathcal{T} \subseteq \mathcal{T}'$ olur. $g \colon (X, \mathcal{T}) \to (X, \mathcal{T}')$ birim dönüşümü için $f_i \circ g = f_i$ olur ve bu $\mathcal{T}$ üzerinde süreklidir, dolayısıyla $g$ süreklidir ve $\mathcal{T}' \subseteq \mathcal{T}$ olur.
:::

::: solution exr:tmap-cofinite
1. $f$ sürekliyse her $f^{-1}(y)$ lifi kapalıdır, yani sonludur ya da tüm $\mathbb{R}$'dir; ikinci durumda $f$ sabittir. Tersine, sabit bir dönüşüm süreklidir ve her lif sonluysa sonlu bir kümenin ters görüntüsü sonlu kümelerin sonlu birleşimidir. Sabit olmayan bir polinomun her lifte en çok derecesi kadar kökü vardır.
2. $f(a) \ne f(b)$ olsun ve $f(a)$'yı içeren $V$ ile $f(b)$'yi içeren $W$ ayrık açık aralıklarını alın. O zaman $f^{-1}(V)$ ve $f^{-1}(W)$, $\mathbb{R}_f$'de açık ve boş değildir, dolayısıyla tümleyenleri sonludur ve kesişirler. İkisinde de olan bir noktanın görüntüsü $V \cap W = \varnothing$ içinde olurdu, bu imkânsızdır.
:::

::: solution exr:tmap-interval-not-homeomorphic
1. $h \colon [0, 1) \to (0, 1)$ bir homeomorfizma olsun. Bu, $(0, 1)$'den $(0, 1) \setminus \{ h(0) \}$ üzerine bir homeomorfizmaya kısıtlanır. İlk küme bağlantılıdır, ikincisi bir aralık değildir, dolayısıyla bağlantılı değildir.
2. $[0, 1]$'den iki uçtan herhangi birini çıkarmak bir aralık bırakır, yani $[0, 1]$'in çıkarılınca geriye bağlantılı bir küme bırakan iki noktası vardır. $[0, 1)$'de bu özelliğe yalnızca $0$ sahiptir. Bir homeomorfizma bu tür noktaların sayısını korur.
3. $\mathbb{R}$'den bir nokta çıkarmak bağlantılı olmayan bir küme bırakır. $\mathbb{R}^2$'den bir nokta çıkarmak, herhangi iki noktası iki doğru parçasından oluşan bir yolla birleştirilebilen bir küme bırakır, dolayısıyla bağlantılıdır (@thm:mcon-path-connected).
:::

::: solution exr:tmap-embedding-criterion
1. $f$ açıksa ve $U$, $X$'te açıksa, $f(U)$, $Y$'de açıktır, dolayısıyla $f(U) = f(U) \cap f(X)$, $f(X)$'te açıktır. Yani $X \to f(X)$ bire bir örten dönüşümü açıktır ve @prop:tmap-open-bijection gereğince bir homeomorfizmadır. Kapalı durum aynıdır.
2. $X \to f(X)$ dönüşümünün tersi, $r$'nin $f(X)$ üzerine kısıtlamasıdır ve bu süreklidir. $\mathbb{R}$'nin $\mathbb{R}^2$'ye eksen olarak içerme dönüşümü, $r(x, y) = x$ ile, açık değildir, çünkü eksen açık değildir.
:::

::: solution exr:tmap-frechet
1. $X$ kapalıdır ve $\varnothing$ kapalıdır, çünkü hiç dizisi yoktur. Kapalı kümelerin kesişimi kapalıdır. $A$ ve $B$ kapalı olsun ve $A \cup B$'nin bir dizisinin limiti $x$ olsun. Sonsuz sayıda terim, örneğin $A$ içindedir ve limiti $x$ olan bir alt dizi oluşturur, dolayısıyla $x \in A$ olur. Yani kapalı kümelerin sonlu birleşimleri kapalıdır ve tümleyenler bir topoloji oluşturur.
2. $F$ değer kümesinde kapalı olsun ve $f^{-1}(F)$'nin bir dizisinin limiti $x$ olsun. Görüntüler $F$ içindedir ve limitleri $f(x)$'tir, dolayısıyla $f(x) \in F$ olur. Yani $f^{-1}(F)$ kapalıdır.
3. Yakınsak bir dizi belli bir yerden sonra limitine eşittir, bu yüzden her küme yakınsak dizilerinin limitlerini içerir ve her küme kapalıdır. Yani madde 1'deki topoloji ayrıktır ve limitleri veren sayılabilir tümleyenler topolojisinden farklıdır.
:::
