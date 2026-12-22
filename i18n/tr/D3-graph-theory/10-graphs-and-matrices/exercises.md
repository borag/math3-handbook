---
title: Alıştırmalar
source: content/D3-graph-theory/10-graphs-and-matrices/exercises.md
source_hash: "fe1407c4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:gmx-star-spectrum {level=1 compute=true}
$K_{1,3}$ yıldızının spektrumunu ve Laplace spektrumunu elle bulun. İkisini de `examples/D3/spectral` içindeki `Eigenvalues` ile kontrol edin.
:::

::: exercise exr:gmx-kite-trees {level=1 compute=true}
$G$, $K_4$'ten bir ayrıt çıkarılmış çizge olsun. $\tau(G)$ değerini $\det L_v$ olarak bulun, sonra Laplace spektrumu $0, 2, 4, 4$'ten yeniden bulun. Sayıyı `TreeCount` ile kontrol edin.
:::

::: exercise exr:gmx-tutte-c4 {level=1}
$1, 2, 3, 4$ döngüsünün Tutte matrisini yazın ve determinantını hesaplayın. İki mükemmel eşlemeden hangi tek terimliler gelir?
:::

::: exercise exr:gmx-complete-bipartite-trees {level=2}
$K_{p,q}$ çizgesinin Laplace spektrumunun $0$, katlılığı $p - 1$ olan $q$, katlılığı $q - 1$ olan $p$ ve $p + q$ olduğunu gösterin. Buradan $\tau(K_{p,q}) = p^{q-1}q^{p-1}$ sonucunu çıkarın.
:::

::: exercise exr:gmx-star-lambda {level=2}
$\lambda_1(K_{1,n-1}) = \sqrt{n - 1}$ olduğunu gösterin. Sonra @thm:rayleigh içinde bir test vektörü kullanarak her $G$ çizgesi için $\lambda_1(G) \ge \sqrt{\Delta(G)}$ olduğunu gösterin.
:::

::: exercise exr:gmx-petersen-trees {level=2 compute=true}
Petersen çizgesinin Laplace spektrumunu spektrumundan bulun ve 2000 kapsayan ağacı olduğunu gösterin. Sayıyı `TreeCount` ile kontrol edin.
:::

::: exercise exr:gmx-cube-ratio {level=2}
@thm:gmx-ratio-bound sonucunu kullanarak $\alpha(Q_d) \le 2^{d-1}$ olduğunu gösterin ve bu büyüklükte bir bağımsız küme bulun. @thm:gmx-hoffman, $Q_d$ için ne verir?
:::

::: exercise exr:gmx-complement-laplacian {level=2}
$L(\bar G) = nI - J - L(G)$ olduğunu ve $\bar G$ çizgesinin Laplace özdeğerlerinin $0$ ile $i = 2, \dots, n$ için $n - \mu_i$ sayıları olduğunu gösterin. Bunu kullanarak $\tau(K_n - e) = (n - 2)n^{n-3}$ olduğunu gösterin.
:::

::: exercise exr:gmx-lagrange {level=3}
@thm:gmx-cauchy-binet sonucunu, satırları $(a_1, \dots, a_m)$ ve $(b_1, \dots, b_m)$ olan $2 \times m$ boyutlu $M$ matrisine ve $N = M^{\mathsf T}$ matrisine uygulayın. Lagrange özdeşliğini
$$ \Big( \sum_i a_i^2 \Big) \Big( \sum_i b_i^2 \Big) - \Big( \sum_i a_ib_i \Big)^2 = \sum_{i < j} (a_ib_j - a_jb_i)^2 , $$
türetin ve Cauchy-Schwarz eşitsizliğini çıkarın.
:::

::: exercise exr:gmx-complete-digraph-circuits {level=3 compute=true}
$K_n^{*}$, herhangi iki köşe arasında iki yönde de yayı olan $n$ köşeli yönlü çizge olsun. $\operatorname{ec}(K_n^{*}) = n^{n-2}\big((n-2)!\big)^n$ olduğunu gösterin. $n = 3$ ve $n = 4$ durumlarını `EulerCircuits` ile kontrol edin.
:::

::: exercise exr:gmx-find-matching {level=3}
@alg:gmx-tutte-test ile bir mükemmel eşleme bulun: ayrıtların üzerinden bir kez geçin ve bir ayrıt olmadan çizge testi hâlâ geçiyorsa o ayrıtı silin. Bütün testler doğru cevap verdiğinde kalan ayrıtların bir mükemmel eşleme oluşturduğunu gösterin. Hata olasılığını $mn/q$ ile sınırlayın.
:::

::: exercise exr:gmx-odd-cycle-bounds {level=3}
$n$ tek sayı olsun. $C_n$ için Hoffman sınırını ve oran sınırını hesaplayın ve bunları $\chi(C_n) = 3$ ve $\alpha(C_n) = (n - 1)/2$ ile karşılaştırın.
:::

::: exercise exr:gmx-three-eigenvalues {level=3}
1. Tam olarak iki farklı özdeğeri olan bağlantılı bir çizgenin tam çizge olduğunu gösterin.
2. $G$ bağlantılı ve $k$-düzenli olsun ve tam olarak üç farklı özdeğeri olsun: $k$, $\theta$ ve $\eta$. $(A - \theta I)(A - \eta I) = \frac{(k - \theta)(k - \eta)}{n} J$ olduğunu gösterin ve $G$ çizgesinin çapının 2 olduğunu çıkarın.
:::

::: exercise exr:gmx-kirchhoff {level=4}
$u$ ve $v$, bağlantılı bir $G$ çizgesinin iki köşesi olsun. $G_{uv}$, $u$ ve $v$ köşelerinin tek bir köşede birleştirildiği ve aralarındaki ayrıtların atıldığı çoklu çizge olsun.

1. $G$ çizgesinin $L$ matrisinden $u$ ve $v$ köşelerinin satırları ve sütunları silindiğinde determinantın $\tau(G_{uv})$ olduğunu gösterin.
2. Her ayrıt 1 ohm'luk bir direnç ise Kirchhoff yasaları [@kirchhoff1847], $u$ ile $v$ arasındaki direnci $\tau(G_{uv})/\tau(G)$ olarak verir. Bunu $C_4$ çizgesinin iki komşu köşesi için, seri ve paralel dirençlerin kurallarıyla kontrol edin.
:::

::: exercise exr:gmx-kasteleyn-8 {level=4 compute=true}
@thm:gmx-kasteleyn içindeki çarpımı $8 \times 8$ tahta için kısa bir programla hesaplayın ve sonucun $12\,988\,816$ olduğunu gösterin. Bu sayımı ilk olarak Kasteleyn'in makalesi [@kasteleyn1961] yaptı.
:::

::: exercise exr:gmx-schwartz-degrees {level=4}
$p$, sıfır olmayan bir polinom olsun ve $x_i$ değişkeninde derecesi en çok $d_i$ olsun. Her $s_i$ değerini sonlu bir $S_i$ kümesinden düzgün olarak seçin. @thm:gmx-schwartz-zippel ispatını uyarlayarak $\Pr[p(s_1, \dots, s_m) = 0] \le \sum_i d_i/|S_i|$ olduğunu gösterin. Schwartz bu türden bir sınırı ispatladı [@schwartz1980].
:::

::: exercise exr:gmx-wilf-equality {level=4}
$G$ bağlantılı olsun. Ancak ve ancak $G$ tam çizge ya da uzunluğu tek sayı olan bir döngü ise $\chi(G) = 1 + \lambda_1(G)$ olduğunu gösterin [@wilf1967]. Önce @prop:gmx-perron-graph ile, $G$ çizgesinin her üretilmiş öz alt çizgesi $H$ için $\lambda_1(H) < \lambda_1(G)$ olduğunu gösterin.
:::

::: exercise exr:gmx-fiedler-paper {level=4}
Bu bilgiler Fiedler'in makalesindedir [@fiedler1973].

1. $G$ çizgesine bir ayrıt eklemenin $\mu_2$ değerini azaltmadığını gösterin.
2. @eq:gmx-fiedler-min içinde bir test vektörü kullanarak $\mu_2 \le \frac{n}{n-1}\,\delta(G)$ olduğunu gösterin.
3. Buradan $\mu_2 \le n$ olduğunu ve eşitliğin yalnızca $K_n$ için sağlandığını çıkarın.
:::
