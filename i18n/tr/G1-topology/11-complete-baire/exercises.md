---
title: Alıştırmalar
source: content/G1-topology/11-complete-baire/exercises.md
source_hash: "b1de3df1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cplt-which-gdelta {level=1}
$\mathbb{R}$'nin bu alt kümelerinden hangileri $G_\delta$ kümesidir? Hangileri tam metriklenebilirdir?

1. $[0, 1)$.
2. $\mathbb{Z}$.
3. $\{ 1/n : n \ge 1 \}$.
4. $\mathbb{Q} \cap [0, 1]$.
:::

::: exercise exr:cplt-sqrt2 {level=1}
$\sqrt{2} - 1$ sayısının ilk üç kısmi bölümünü bulun. Ayrıca @thm:cplt-nn-irrationals içinde $\Phi(x) = \sqrt{2} - 1$ olacak şekilde $x \in \mathcal{N}$ noktasını bulun.
:::

::: exercise exr:cplt-discrete-uniformity {level=1}
$X$, $\Delta_X$'i içeren bütün kümelerden oluşan düzgün yapıya sahip bir küme olsun. $X$ üzerindeki hangi filtreler Cauchy filtresidir? $X$ tam mıdır?
:::

::: exercise exr:cplt-interval-metric {level=2}
$\mathbb{R}$ içinde $U = (0, 1)$ olsun. @thm:cplt-open-subset ile verilen $\rho$ metriğini yazın ve $\rho(2^{-n}, 2^{-n - 1})$ değerini hesaplayın. $2^{-n}$ dizisinin $\rho$ için bir Cauchy dizisi olmadığını gösterin.
:::

::: exercise exr:cplt-closed-polish {level=2}
Bir Polonya uzayının kapalı bir alt kümesinin ve açık bir alt kümesinin Polonya uzayı olduğunu gösterin. Yalıtılmış noktası olmayan boş olmayan bir Polonya uzayının sayılamaz olduğunu gösterin.
:::

::: exercise exr:cplt-product-polish {level=2}
$X_1, X_2, \dots$ birer Polonya uzayı olsun. Her $d_n$ tam olduğunda @thm:metz-countable-product ile verilen $D$ metriğinin tam olduğunu ve $\prod_n X_n$ uzayının bir Polonya uzayı olduğunu gösterin.
:::

::: exercise exr:cplt-open-baire {level=2}
Bir Baire uzayının açık bir alt uzayının Baire uzayı olduğunu gösterin. Bir Baire uzayının kapalı bir alt uzayı her zaman bir Baire uzayı mıdır? $\mathbb{R}^2$'nin bir alt uzayı olan $(\mathbb{Q} \times \{ 0 \}) \cup (\mathbb{R} \times (0, 1))$ uzayındaki $\mathbb{Q} \times \{ 0 \}$ kümesini düşünün.
:::

::: exercise exr:cplt-lean {level=2 lean=true}
Lean ve Mathlib ile, bir Baire uzayında yoğun açık kümelerin sayılabilir bir kesişiminin yoğun olduğunu ve bir Polonya uzayının bir $G_\delta$ alt kümesinin Polonya uzayı olduğunu ispatlayın. İspatların kullandığı aksiyomları yazdırın.
:::

::: lean exr:cplt-lean
:::

::: exercise exr:cplt-uniform-topology {level=3}
$X$ bir düzgün uzay olsun. Bir $U$ dolayı için $U[x] \subseteq N$ olduğunda $N$ kümesine $x$'in bir komşuluğu deyin.

1. Her noktasının komşuluğu olan $O$ kümelerinin bir topoloji oluşturduğunu gösterin.
2. Her $U$ dolayı için $x$ noktasının $U[x]$ kümesinin bir iç noktası olduğunu gösterin. ($V \circ V \subseteq U$ olacak şekilde bir $V$ alın.)
3. Bu topolojide $x$'in komşuluklarının yukarıda tanımlanan kümeler olduğu sonucunu çıkarın.
:::

::: exercise exr:cplt-nn-sigma-compact {level=3}
1. Bir $K \subseteq \mathcal{N}$ kümesinin, ancak ve ancak kapalıysa ve $x_n \le b_n$ eşitsizliğini her $x \in K$ ile her $n$ için sağlayan bir $b \in \mathcal{N}$ varsa kompakt olduğunu gösterin.
2. $\mathcal{N}$'nin sayılabilir sayıda kompakt kümenin birleşimi olmadığını gösterin. (Bir kompakt kümenin içinin boş olduğunu gösterin ve @cor:cplt-baire sonucunu kullanın.)
:::

::: exercise exr:cplt-irrationals-nn {level=3}
$\mathbb{P}$'nin hem $\mathbb{Z} \times (\mathbb{P} \cap (0, 1))$ ile hem de $\mathcal{N}$ ile homeomorf olduğunu gösterin. İpucu: $x \mapsto (\lfloor x \rfloor, x - \lfloor x \rfloor)$.
:::

::: exercise exr:cplt-cantor-nn {level=3}
$C = \{ 0, 1 \}^{\mathbb{N}}$ olsun ve $C_\infty$, sonsuz sayıda $1$ terimi olan dizilerden oluşan alt kümesi olsun. $C_\infty$'un $C$'nin bir $G_\delta$ kümesi olduğunu ve $x \in \mathcal{N}$ noktasını $0^{x_0} 1 \, 0^{x_1} 1 \, 0^{x_2} 1 \dots$ dizisine gönderen dönüşümün $\mathcal{N}$'den $C_\infty$ üzerine bir homeomorfizma olduğunu gösterin. Burada $0^k$, $k$ tane sıfırdan oluşan bir bloktur.
:::

::: exercise exr:cplt-alexandroff-paper {level=4 source=alexandroff1924cr}
Alexandroff'un 1924 tarihli notu @thm:cplt-alexandrov teoremini ayrılabilir uzaylar için ispatlar ve Hausdorff'un aynı yıla ait makalesi bu koşulu kaldırır [@hausdorff1924]. Notun sonucunu bu bölümün terimleriyle ifade edin. @thm:cplt-alexandrov ispatı ayrılabilirliği kullanıyor mu? Sonucun $F_\sigma$ kümeleri için geçersiz olduğunu gösterin: bir Polonya uzayının tam metriklenebilir olmayan bir $F_\sigma$ alt kümesini verin.
:::

::: exercise exr:cplt-weil-paper {level=4 source=weil1937}
Weil'in kitabı, daha önceki yazarların yalnızca bir metrikle ispatladığı sonuçları düzgün uzaylar için ispatlar. Bunlardan ikisini ispatlayın. Tam bir düzgün uzayın kapalı bir alt kümesi tamdır. Topolojisi Hausdorff olan bir düzgün uzayın tam bir alt kümesi kapalıdır.
:::

::: exercise exr:cplt-baire-thesis {level=4 source=baire1899}
Baire'in tezi, bir aralık üzerinde sürekli fonksiyonların noktasal limitinin yoğun bir kümenin noktalarında sürekli olduğunu gösterir. Bunu bir $X$ Baire uzayı için ispatlayın. Her $x$ için $f_n(x) \to f(x)$ olacak şekilde $f_n \colon X \to \mathbb{R}$ sürekli olsun.

1. $\varepsilon > 0$ ve $N$ için $F_N = \{ x : |f_m(x) - f_n(x)| \le \varepsilon \text{ şu değerlerin her biri için: } m, n \ge N \}$ kümesinin kapalı olduğunu ve $F_N$ kümelerinin $X$'i örttüğünü gösterin.
2. $F_N$ kümelerinin içlerinin $O_\varepsilon$ birleşiminin yoğun ve açık olduğunu ve $O_\varepsilon$'un her noktasının, $f$'nin en çok $3 \varepsilon$ kadar değiştiği bir komşuluğu olduğunu gösterin.
3. $f$'nin $\bigcap_k O_{1/k}$ kümesinin her noktasında sürekli olduğu sonucunu çıkarın.
:::
