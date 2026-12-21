---
title: Ağlar
source: content/G1-topology/08-filters-nets/02-fil-nets.md
source_hash: "b7f36b9a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dizi, $\mathbb{N}$ üzerinde tanımlı bir fonksiyondur ve limiti yalnızca $\mathbb{N}$'nin sıralamasına bağlıdır: büyük indisli terimler limite yakın olmalıdır. Ağ bu fikri korur ve herhangi iki indisin her zaman ortak bir sonraki indisi bulunduğu her indis kümesine izin verir.

::: definition def:fil-directed-set (Yönlendirilmiş küme)
Yansıyan ve geçişken bir $\le$ bağıntısı olan ve her $d, e \in D$ için bir üst sınırın, yani $d \le f$ ve $e \le f$ olacak şekilde bir $f \in D$ elemanının bulunduğu boş olmayan bir $D$ kümesine **yönlendirilmiş küme** (directed set) denir.
:::

::: lean def:fil-directed-set
:::

Bağıntının ters simetrik olması gerekmez ve iki indis karşılaştırılabilir olmak zorunda değildir. Şunlar yönlendirilmiş kümelerdir.

- Sıralamasıyla $\mathbb{N}$ ve her tam sıralı küme, örneğin $[0, \omega_1)$.
- Bir $x$ noktasının komşuluklarının $\mathcal{N}(x)$ ailesi; burada $M \subseteq N$ olduğunda $N \le M$ alınır. $N \cap M$ kümesi, $N$ ve $M$ için bir üst sınırdır. Bu, @fig:fil-opening içindeki resimdeki sıralamadır.
- Bir $I$ kümesinin sonlu alt kümeleri, içermeye göre sıralanmış olarak. Birleşim bir üst sınırdır.
- $[a, b]$ aralığının etiketli bölüntüleri: $a = t_0 < t_1 < \dots < t_k = b$ noktaları ve her aralıkta bir $s_i \in [t_{i-1}, t_i]$ etiketi. $P$'nin her noktası $Q$'nun da noktası olduğunda $Q$ bölüntüsü $P$'den sonra gelir. İki bölüntünün, herhangi etiketlerle, noktalarının birleşimi bir üst sınırdır. Noktaları aynı, etiketleri farklı iki bölüntünün her biri ötekinden sonra gelir, bu yüzden sıralama ters simetrik değildir.
- İki yönlendirilmiş kümenin $D \times E$ çarpımı; burada $d \le d'$ ve $e \le e'$ olduğunda $(d, e) \le (d', e')$ alınır.

@fig:fil-directed bunlardan üçünü çiziyor.

::: figure fig:fil-directed {fig=g1-fil-directed width=1.0}
Üç yönlendirilmiş küme. (a) Doğal sayılar, bir zincir. (b) $\{ 1, 2, 3 \}$ kümesinin alt kümeleri, içermeye göre sıralanmış; $\{ 1 \}$ ve $\{ 2 \}$ karşılaştırılamaz, $\{ 1, 2 \}$ ikisinin de üst sınırıdır. (c) $[0, 1]$ aralığının üç bölüntüsü; üstteki ikisi karşılaştırılamaz, ikisinin noktalarını da taşıyan en alttaki her birinden sonra gelir.
:::

::: definition def:fil-net (Ağ)
Bir $X$ uzayında **ağ** (net), yönlendirilmiş bir $D$ kümesinden gelen $x \colon D \to X$ fonksiyonudur. $x(d)$ yerine $x_d$, ağ için de $(x_d)_{d \in D}$ yazarız. Bir $d_0 \in D$ için her $d \ge d_0$ olduğunda $x_d \in A$ ise ağ, $A$ kümesinde *sonunda* bulunur. Her $d_0$ için bir $d \ge d_0$ olup $x_d \in A$ ise ağ, $A$ kümesinde *sık sık* bulunur.
:::

::: lean def:fil-net
:::

$A$ içinde sonunda ve $B$ içinde sonunda bulunan bir ağ, $A \cap B$ içinde sonunda bulunur: $d_1$ $A$ için, $d_2$ $B$ için işe yarıyorsa, $d_1$ ve $d_2$'nin bir üst sınırı ikisi için de işe yarar. Bu adım yönlendirilmiş kümenin üst sınırlarını kullanır ve aşağıdaki ispatlar onu tekrar tekrar kullanır.

::: definition def:fil-net-limit (Ağın limiti)
$X$ içindeki bir $(x_d)_{d \in D}$ ağı, $x$ noktasının her komşuluğunda sonunda bulunuyorsa $x \in X$ noktasına *yakınsar* ve $x_d \to x$ yazılır. O zaman $x$, ağın bir *limiti*dir.
:::

::: lean def:fil-net-limit
:::

$D = \mathbb{N}$ için bu, dizilerin yakınsamasıdır (@def:tsp-convergence). $x_\alpha = \alpha$ olan $(\alpha)_{\alpha < \omega_1}$ ailesi, $[0, \omega_1)$ ile indislenmiş, $[0, \omega_1]$ içinde bir ağdır. Bu ağ $\omega_1$'e yakınsar: $\omega_1$'in bir komşuluğu bir $(\gamma, \omega_1]$ aralığı içerir ve her $\alpha \ge \gamma + 1$ için $x_\alpha$ bu aralıktadır.

Analizden iki ağ gelir. $f \colon [a, b] \to \mathbb{R}$ sürekli olsun. Etiketli bir bölüntünün $\sum_i f(s_i)(t_i - t_{i-1})$ Riemann toplamı, etiketli bölüntülerle indislenmiş bir ağdır ve $\int_a^b f$ değerine yakınsar (@exr:fil-riemann). $(a_i)_{i \in I}$ gerçek sayılar olsun. $\sum_{i \in K} a_i$ kısmi toplamı, $K \subseteq I$ sonlu kümeleriyle indislenmiş bir ağdır. $I = \mathbb{N}$ için bu ağ ancak ve ancak $\sum a_n$ serisi mutlak yakınsaksa yakınsar. Bu limitler E. H. Moore ve H. L. Smith'i 1922'de ağlara götürdü [@moore1922].

## Kapanış, süreklilik ve limitler

İlk teorem, @thm:sax-sequence-lemma teoremini her uzay için onarır.

::: theorem thm:fil-closure-nets (Ağlarla kapanış)
$A \subseteq X$ olsun. Bir $x$ noktası ancak ve ancak $A$'nın noktalarından oluşan bir ağ $x$'e yakınsıyorsa $\overline{A}$ içindedir.
:::

::: proof
$x \in \overline{A}$ olsun. Her $N \in \mathcal{N}(x)$, $x$ çevresinde bir açık küme içerir ve bu küme @prop:tsp-closure-limit-points gereğince $A$ ile kesişir. Her $N$ için bir $x_N \in N \cap A$ noktası seçin. Bu, $\mathcal{N}(x)$ ile indislenmiş bir ağ verir. $N_0$, $x$'in bir komşuluğu ve $N \ge N_0$ ise $x_N \in N \subseteq N_0$ olur. Demek ki $x_N \to x$.

Tersine, her $x_d \in A$ olmak üzere $x_d \to x$ olsun. $x$ çevresindeki her açık küme bir $x_d$ içerir, dolayısıyla $A$ ile kesişir ve $x \in \overline{A}$ olur.
:::

::: lean thm:fil-closure-nets
:::

İspat her komşulukta bir nokta seçer, bu yüzden seçim aksiyomunu kullanır. $[0, \omega_1]$ içinde yukarıdaki $(\alpha)_{\alpha < \omega_1}$ ağı $\omega_1$'e seçim kullanmadan ulaşır ve $\mathbb{R}_c$ içinde @exr:fil-cocountable-net alıştırması $[0, 1]$ içinde $2$'ye yakınsayan bir ağ verir.

::: theorem thm:fil-continuity-nets (Ağlarla süreklilik)
Bir $f \colon X \to Y$ dönüşümü ancak ve ancak $x_d \to x$ olan her $(x_d)$ ağı için $f(x_d) \to f(x)$ oluyorsa $x$ noktasında süreklidir. Bu yüzden $f$ ancak ve ancak bütün ağların limitlerini koruyorsa süreklidir.
:::

::: proof
$f$, $x$ noktasında sürekli olsun, $x_d \to x$ olsun ve $V$, $f(x)$'in bir komşuluğu olsun. $x$'in bir $U$ komşuluğu için $f(U) \subseteq V$ olur, ağ sonunda $U$ içindedir ve dolayısıyla $f(x_d)$ sonunda $V$ içindedir.

$f$, $x$ noktasında sürekli olmasın. O zaman $f(x)$'in bir $V$ komşuluğu için her $N \in \mathcal{N}(x)$ ile $f(N) \not\subseteq V$ olur. $f(x_N) \notin V$ olacak şekilde $x_N \in N$ seçin. @thm:fil-closure-nets teoremindeki gibi $x_N \to x$ olur ve $f(x_N)$ hiçbir zaman $V$ içinde değildir. Son iddia, $f$ her noktada sürekli olduğunda sürekli olduğu için @thm:tmap-equivalent-forms gereğince çıkar.
:::

::: lean thm:fil-continuity-nets
:::

::: theorem thm:fil-hausdorff-nets (Ağlarla Hausdorff özelliği)
Bir $X$ uzayı ancak ve ancak $X$ içindeki her ağın en çok bir limiti varsa bir Hausdorff uzayıdır.
:::

::: proof
@exr:fil-unique-limit alıştırması, bir Hausdorff uzayında bir ağın en çok bir limiti olduğunu ispatlar. Tersine, $x \ne y$ noktalarını hiçbir iki ayrık açık küme ayırmasın. $N$ ve $M$, $x$ ve $y$ çevresinde açık kümeler içerdiği için $N \in \mathcal{N}(x)$ ve $M \in \mathcal{N}(y)$ için $N \cap M$ boş değildir. Bir ağı $\mathcal{N}(x) \times \mathcal{N}(y)$ yönlendirilmiş kümesiyle indisleyin ve $z_{(N, M)} \in N \cap M$ seçin. $x$'in bir $N_0$ komşuluğu için her $(N, M) \ge (N_0, X)$ indisinde $z_{(N, M)} \in N \subseteq N_0$ olur. Demek ki $z \to x$, aynı şekilde $z \to y$ ve ağın iki limiti vardır.
:::

::: lean thm:fil-hausdorff-nets
:::

Diziler Hausdorff özelliğini test etmez. $\mathbb{R}_c$ içinde bir dizinin en çok bir limiti vardır, çünkü bir terimden itibaren sabittir. Ama $\mathbb{R}_c$'nin boş olmayan iki açık kümesinin tümleyenleri sayılabilirdir, bu yüzden kesişirler ve $\mathbb{R}_c$ bir Hausdorff uzayı değildir.

## Alt ağlar ve kümelenme noktaları

Bir dizinin alt dizileri vardır. Bir ağın alt ağları vardır ve bunların indisleri yeni bir yönlendirilmiş kümeden gelebilir.

::: definition def:fil-subnet (Alt ağ)
$(x_d)_{d \in D}$ bir ağ olsun. Bir $(y_e)_{e \in E}$ ağı, şu özelliği taşıyan bir $\varphi \colon E \to D$ dönüşümü için $y_e = x_{\varphi(e)}$ olduğunda $(y_e)_{e \in E}$ ağına $(x_d)$ ağının bir **alt ağ**ı (subnet) denir: her $d_0 \in D$ için bir $e_0 \in E$ vardır ve her $e \ge e_0$ için $\varphi(e) \ge d_0$ olur.
:::

::: lean def:fil-subnet
:::

$\varphi$'nin birebir ya da artan olması gerekmez. Yalnızca $E$'nin indislerini $D$ içinde uzağa taşımalıdır. Bir alt dizi, $E = \mathbb{N}$ ve $\varphi(k) = n_k$ ile bir alt ağdır. @fig:fil-subnet içindeki resimde görüldüğü gibi, bir dizinin alt ağı alt dizi olmak zorunda değildir. $x$'e yakınsayan bir ağın alt ağı $x$'e yakınsar. Ağ $d \ge d_0$ için $N$ içindeyse, alt ağ $e \ge e_0$ için $N$ içindedir.

::: figure fig:fil-subnet {fig=g1-fil-subnet width=1.0}
(a) Limiti olmayan $x_n = (-1)^n (1 + 1/n)$ dizisi. (b) Sıralamasıyla birlikte $t \ge 1$ gerçek sayılarıyla indislenmiş $y_t = x_{2 \lfloor t \rfloor}$ alt ağı. $\varphi(t) = 2 \lfloor t \rfloor$ dönüşümü $t \ge n$ için $\varphi(t) \ge n$ sağlar. Alt ağ, kesikli çizgiyle gösterilen $1$'e yakınsar ve indis kümesi $\mathbb{N}$ olmadığı için bir alt dizi değildir.
:::

::: definition def:fil-cluster-point (Ağın kümelenme noktası)
Bir ağ, $x$ noktasının her komşuluğunda sık sık bulunuyorsa $x$ noktasına ağın **kümelenme noktası** (cluster point) denir.
:::

::: lean def:fil-cluster-point
:::

Bir limit, bir kümelenme noktasıdır. @fig:fil-subnet içindeki resimdeki dizinin $1$ ve $-1$ olmak üzere iki kümelenme noktası vardır ve limiti yoktur.

::: theorem thm:fil-cluster-subnet (Kümelenme noktaları ve alt ağlar)
Bir $x$ noktası ancak ve ancak $(x_d)_{d \in D}$ ağının bir alt ağı $x$'e yakınsıyorsa bu ağın bir kümelenme noktasıdır.
:::

::: proof
$x$ bir kümelenme noktası olsun. $E$, $d \in D$, $N \in \mathcal{N}(x)$ ve $x_d \in N$ olan $(d, N)$ ikililerinin kümesi olsun. $d \le d'$ ve $N' \subseteq N$ olduğunda $(d, N) \le (d', N')$ alın. $E$ kümesi yönlendirilmiştir. $(d_1, N_1)$ ve $(d_2, N_2)$, $E$ içinde olsun, $d_3$, $d_1$ ve $d_2$'nin bir üst sınırı olsun ve $N = N_1 \cap N_2$ olsun. Ağ $N$ içinde sık sık bulunur, bu yüzden bir $d \ge d_3$ için $x_d \in N$ olur ve $(d, N)$, $E$ içinde bir üst sınırdır.

$\varphi(d, N) = d$ olsun. $d_0 \in D$ için $(d_0, X)$ ikilisi $E$ içindedir ve her $(d, N) \ge (d_0, X)$ için $\varphi(d, N) \ge d_0$ olur. Demek ki $y_{(d, N)} = x_d$ bir alt ağdır. $N_0 \in \mathcal{N}(x)$ olsun. Bir $d$ için $x_d \in N_0$ olur ve her $(d', N') \ge (d, N_0)$ için $x_{d'} \in N' \subseteq N_0$ olur. Demek ki alt ağ $x$'e yakınsar.

Tersine, bir $(x_{\varphi(e)})_{e \in E}$ alt ağı $x$'e yakınsasın. $N \in \mathcal{N}(x)$ ve $d_0 \in D$ olsun. Bir $e_1$ için $e \ge e_1$ iken $\varphi(e) \ge d_0$ olur ve bir $e_2$ için $e \ge e_2$ iken $x_{\varphi(e)} \in N$ olur. $e_1$ ve $e_2$'nin bir $e$ üst sınırı, $x_d \in N$ olan $d = \varphi(e) \ge d_0$ indisini verir.
:::

::: lean thm:fil-cluster-subnet
:::

Diziler için teorem bozulur. @exr:tcpt-not-sequential alıştırmasındaki dizinin, kompakt bir uzayda bulunduğu için bir kümelenme noktası vardır (@thm:fil-compact-nets) ve yakınsak bir alt dizisi yoktur. İspatın kurduğu alt ağın indis kümesi $E$, $\mathbb{N}$'den çok daha büyük olabilir.

::: check chk:fil-nets
1. $0$'ı içeren açık aralıkların kümesi, ters içermeye göre sıralandığında yönlendirilmiş bir küme midir? Tam sıralı mıdır?
2. $n \ge 1$ için $\mathbb{R}$ içinde $x_n = n$ olsun. Gerçek $t \ge 1$ için $y_t = x_{\lfloor t \rfloor}$ bir alt ağ mıdır? Yakınsar mı?
3. @thm:fil-cluster-subnet ispatında her $d_0$ için $(d_0, X)$ neden $E$ içindedir?
:::
