---
title: Alıştırmalar
source: content/N3-real-analysis/04-compactness/exercises.md
source_hash: "15844c09"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cpt-which-compact {level=1}
Bu kümelerden hangilerinin olağan metriklerle kompakt olduğuna karar verin.

1. $\mathbb{R}$ içinde: $[0, 1] \cup [2, 3]$, $\mathbb{Q} \cap [0, 1]$, $[0, \infty)$ ve $\{ (-1)^n + 1/n : n \ge 1 \}$.
2. $\mathbb{R}^2$ içinde: birim çember, $\{ (x, x^2) : |x| \le 1 \}$ yayı, açık birim disk, köşeleri $(0, 0)$, $(1, 0)$ ve $(0, 1)$ olan kapalı üçgen ve $\{ (x, y) : xy \ge 1 \}$ kümesi.
3. 1\. maddedeki kompakt olmayan her küme için, varsa, onu içeren en küçük kompakt kümeyi bulun.
:::

::: exercise exr:cpt-finite-subcover {level=1}
1. $(-1, \tfrac12)$ aralığının ve $n \ge 1$ için $(1/n, 2)$ aralıklarının $[0, 1]$ için bir açık örtü oluşturduğunu gösterin ve iki üyeli sonlu bir alt örtü bulun.
2. $n \ge 1$ için $(-1, 1 - 1/n)$ aralıklarının $[0, 1)$ kümesini örttüğünü ve hiçbir sonlu alt ailenin onu örtmediğini gösterin.
3. @fig:cpt-opening içindeki gibi, her $x \in [0, 1]$ için $r(x) = 0.06 + 0.08x$ olsun. $x_0 = 0$ ve $x_{j+1} = x_j + r(x_j)$ alın. $j = 0, 1, \dots$ için $(x_j - r(x_j), x_j + r(x_j))$ aralıklarının her $J$ için $[0, x_J]$ kümesini örttüğünü gösterin. $x_j \ge 0.06j$ olduğunu gösterin ve $x_J + r(x_J) > 1$ olacak biçimde en küçük $J$'yi bulun.
:::

::: exercise exr:cpt-ternary-quarter {level=1}
1. $\tfrac14$ ve $\tfrac34$ sayılarının üçlü tabandaki basamaklarını bulun ve her iki sayının da Cantor kümesinde olduğunu çıkarın.
2. $C_n$ aşamalarının aralıklarının uç noktalarının $C$ içindeki $k/3^n$ sayıları olduğunu gösterin. $\tfrac14$ sayısının bu aralıkların hiçbirinin uç noktası olmadığını gösterin.
:::

::: exercise exr:cpt-union {level=2}
$X$ bir metrik uzay olsun.

1. $X$ içindeki sonlu sayıda kompakt kümenin birleşiminin kompakt olduğunu açık örtülerle gösterin.
2. $X$ içindeki boş olmayan herhangi bir kompakt küme ailesinin kesişiminin kompakt olduğunu gösterin.
3. Birleşimi kompakt olmayan, $\mathbb{R}$ içinde sayılabilir sayıda kompakt küme verin.
4. $K$ kompakt ve $F$, $X$ içinde kapalı olsun. $K \cap F$ kümesinin kompakt olduğunu gösterin.
:::

::: exercise exr:cpt-separable {level=2}
1. Her tümüyle sınırlı metrik uzayın ayrılabilir olduğunu gösterin.
2. $\mathbb{R}$ uzayının ayrılabilir olduğunu ama tümüyle sınırlı olmadığını gösterin.
3. $\ell^\infty$ uzayının kapalı birim yuvarının, ikişer ikişer uzaklığı $1$ olan sayılamaz sayıda nokta içerdiğini gösterin. Bunun tümüyle sınırlı olmadığını, dolayısıyla kompakt olmadığını çıkarın.
:::

::: exercise exr:cpt-cantor-uncountable {level=2}
1. @eq:cpt-cantor-map içindeki $\varphi$ birebir örten dönüşümünü ve @thm:cantor-diagonal teoremini kullanarak Cantor kümesinin sayılamaz olduğunun ikinci bir ispatını verin.
2. Bütün $C_n$ aşamalarının aralıklarının uç noktalarından oluşan kümenin sayılabilir olduğunu gösterin. $C$ içindeki noktaların çoğunun böyle uç noktalar olmadığını çıkarın.
:::

::: exercise exr:cpt-l1-ball {level=2}
$B$, $\ell^1$ uzayının kapalı birim yuvarı olsun.

1. Birim vektörleri kullanarak $B$ kümesinin kompakt olmadığını gösterin.
2. $U_0$, her $k$ için $|x_k| < \tfrac12$ olan $x \in \ell^1$ elemanlarının kümesi, $U_n$ ise $|x_n| > \tfrac13$ olan $x$ elemanlarının kümesi olsun. Bu kümelerin $\ell^1$ içinde açık olduğunu ve $B$ kümesini örttüğünü ve hiçbir sonlu alt ailenin $B$ kümesini örtmediğini gösterin.
3. Her $n$ için $|x_n| \le 2^{-n}$ olan $x \in \ell^1$ elemanlarının kümesinin kompakt olduğunu gösterin.
:::

::: exercise exr:cpt-discrete {level=2}
1. Ayrık metrikli bir metrik uzayın ancak ve ancak sonlu ise kompakt olduğunu gösterin.
2. $K$, bir metrik uzayın, her noktası $K$'nin bir yalıtılmış noktası olan kompakt bir kümesi olsun. $K$ kümesinin sonlu olduğunu gösterin.
3. Sonsuz bir kompakt metrik uzayın yalıtılmış olmayan bir noktası olduğunu gösterin.
:::

::: exercise exr:cpt-compact-lean {level=2 lean=true}
Mathlib'de `IsCompact s`, `s` kümesinin her açık örtüsünün sonlu bir alt örtüsü olduğunu söyler. `Bornology.IsBounded s` ise `s` kümesinin sınırlı olduğunu söyler. `Set.Icc (0 : ℝ) 1` kümesinin kompakt olduğunu `isCompact_Icc` ile Lean'de ispatlayın. Sonra bir metrik uzayın kompakt kümesinin kapalı ve sınırlı olduğunu `IsCompact.isClosed` ve `IsCompact.isBounded` ile, $\mathbb{R}$ içinde kapalı ve sınırlı bir kümenin kompakt olduğunu `Metric.isCompact_of_isClosed_isBounded` ile gösterin.
:::

::: lean exr:cpt-compact-lean
:::

::: exercise exr:cpt-lebesgue-fails {level=2}
1. $(0, 1]$ aralığının $(1/n, 2)$ aralıklarıyla örtüsünün Lebesgue sayısı olmadığını gösterin.
2. $\mathbb{R}$ içinde $A = \{ n : n \ge 2 \} \cup \{ n + 1/n : n \ge 2 \}$ olsun. $A$ kümesinin kapalı olduğunu gösterin. $A$ kümesinin her noktasını, $A$ kümesinin başka hiçbir noktasını içermeyen bir açık aralıkla örtün ve bu örtünün Lebesgue sayısı olmadığını gösterin.
3. $X$, her açık örtüsünün bir Lebesgue sayısı olan tümüyle sınırlı bir metrik uzay olsun. $X$ uzayının kompakt olduğunu gösterin.
:::

::: exercise exr:cpt-tb-cauchy-subsequence {level=3}
1. Bir metrik uzayın bir $A$ kümesinin, ancak ve ancak $A$ içindeki her dizinin Cauchy dizisi olan bir alt dizisi varsa tümüyle sınırlı olduğunu gösterin.
2. Bir metrik uzayın, ancak ve ancak tamlaması (@def:cmpl-completion) kompakt ise tümüyle sınırlı olduğunu çıkarın.
3. $\mathbb{Q} \cap [0, 1]$ kümesinin tümüyle sınırlı olduğunu gösterin ve tamlamasını bulun.
:::

::: exercise exr:cpt-hilbert-diagonal {level=3}
$H$, @def:cpt-hilbert-cube tanımındaki Hilbert küpü olsun.

1. $H$ içindeki bir $(x^{(k)})$ dizisinin, ancak ve ancak her $n$ için $x^{(k)}_n \to x_n$ ise $d_2$ metriğine göre $x \in H$ noktasına yakınsadığını gösterin.
2. @thm:cpt-countable-product teoremini kullanarak $H$ kümesinin kompakt olduğunun ikinci bir ispatını verin.
3. 1\. maddenin $\ell^2$ uzayının kapalı birim yuvarında bozulduğunu gösterin: bu yuvarda, her terimi yakınsayan ama $d_2$ metriğine göre yakınsamayan bir dizi bulun.
:::

::: exercise exr:cpt-l2-tails {level=3}
$K \subseteq \ell^2$ olsun. Her $\varepsilon > 0$ için, $\sum_{n > N} x_n^2 < \varepsilon^2$ eşitsizliğini bütün $x \in K$ noktalarında birden sağlayan bir $N$ varsa, $K$'nin kuyrukları düzgün olarak küçüktür diyelim.

1. $K$ kapalı ve sınırlı ise ve kuyrukları düzgün olarak küçükse $K$ kümesinin kompakt olduğunu gösterin.
2. $\ell^2$ uzayının kompakt bir kümesinin kuyruklarının düzgün olarak küçük olduğunu gösterin. Sonlu bir $\varepsilon$-ağı kullanın.
3. $c_n \ge 0$ olsun. Her $n$ için $|x_n| \le c_n$ olan $x \in \ell^2$ elemanlarının kümesinin, ancak ve ancak $\sum c_n^2$ yakınsak ise kompakt olduğunu gösterin.
:::

::: exercise exr:cpt-box-dimension {level=3}
$N(s)$, $C$ Cantor kümesini örten, uzunluğu $s$ olan aralıkların en küçük sayısı olsun.

1. $s$ büyüdükçe $N(s)$ değerinin artmadığını gösterin. $3^{-n-1} \le s \le 3^{-n}$ için @eq:cpt-cantor-boxes bağıntısını kullanarak $\log N(s) / \log(1/s)$ oranını iki yönden sınırlayın ve $s \to 0$ iken bu oranın $\log 2 / \log 3$ değerine yakınsadığını gösterin.
2. $D_0 = [0, 1]$ olsun ve $D_{n+1}$, $D_n$ kümesinin her aralığının dıştaki çeyreklerini tutsun; böylece $D_1 = [0, \tfrac14] \cup [\tfrac34, 1]$ olur. $D = \bigcap_n D_n$ kümesinin kompakt ve sayılamaz olduğunu, $D$ için 1. maddedeki limitin $\tfrac12$ olduğunu gösterin.
:::

::: exercise exr:cpt-cantor-sum {level=3}
1. Her $z \in [0, 1]$ sayısının bazı $x, y \in C$ için $(x + y)/2$ biçiminde olduğunu gösterin. $z$ sayısını 3 tabanında yazın ve $0$, $1$ ya da $2$ basamaklarının her birini, $0$ ya da $2$ olan iki basamağın toplamının yarısı olarak yazın.
2. $C + C = \{ x + y : x, y \in C \}$ kümesinin $[0, 2]$ aralığı olduğunu çıkarın.
3. $C - C = \{ x - y : x, y \in C \}$ kümesinin $[-1, 1]$ aralığı olduğunu gösterin. $y \in C$ için $1 - y \in C$ olduğunu kullanın.
:::

::: exercise exr:cpt-borel-countable {level=4 source=borel1895}
Borel örtü teoremi şunu söyler: sayılabilir sayıda $J_1, J_2, \dots$ açık aralığı kapalı ve sınırlı bir $[a, b]$ aralığını örtüyorsa, bunlardan sonlu sayıda aralık da onu örter. Bunu @thm:cpt-heine-borel teoremini kullanmadan, $\mathbb{R}$ uzayının tamlığıyla ispatlayın.

1. Hiçbir sonlu alt ailenin $[a, b]$ aralığını örtmediğini varsayın ve $K_n = [a, b] \setminus (J_1 \cup \dots \cup J_n)$ olsun. Her $K_n$ kümesinin boş olmayan kapalı bir küme olduğunu ve $K_1 \supseteq K_2 \supseteq \cdots$ olduğunu gösterin.
2. $m_n$, $K_n$ kümesinin en küçük elemanı olsun. $m_n$'nin var olduğunu, $(m_n)$ dizisinin azalmadığını ve $m$ limitinin her $K_n$ içinde olduğunu gösterin.
3. $m$ noktasını içeren $J_k$ aralığından bir çelişki elde edin.
4. $\mathbb{R}$ içindeki her açık küme, uç noktaları rasyonel olan açık aralıkların birleşimidir. Bunu kullanarak Borel teoreminden, $[a, b]$ aralığının her açık örtüsünün sonlu bir alt örtüsü olduğunu çıkarın.
:::

::: exercise exr:cpt-cantor-image {level=4 source=kechris1995}
$K$ boş olmayan kompakt bir metrik uzay olsun. $C$ içinde $x_k \to x$ iken $K$ içinde $f(x_k) \to f(x)$ oluyorsa, $f \colon C \to K$ dönüşümü süreklidir. Bu alıştırma, $C$ kümesinden $K$ üzerine sürekli bir dönüşümün var olduğunu gösterir.

1. $L$, $K$ içinde boş olmayan bir kompakt küme ve $\varepsilon > 0$ olsun. Bir $m$ için $L$ kümesinin, çapı en çok $\varepsilon$ olan $2^m$ boş olmayan kapalı kümenin birleşimi olduğunu gösterin. Kümeler tekrar edebilir.
2. $K$ içinde, 0 ve 1'lerden oluşan her sonlu $w$ kelimesi için boş olmayan bir kapalı $K_w \subseteq K$ kümesi kurun: $K_\emptyset = K$, $K_w = K_{w0} \cup K_{w1}$ olsun ve $n \to \infty$ iken $\sup_{|w| = n} \operatorname{diam} K_w \to 0$ olsun. 1. maddeyi harf blokları için kullanın.
3. $\sigma \in \{0, 1\}^{\mathbb{N}}$ için $K_{\sigma_1 \dots \sigma_n}$ kümelerinin tek bir $g(\sigma)$ ortak noktası olduğunu gösterin. $g$ dönüşümünün $\{0, 1\}^{\mathbb{N}}$ kümesini $K$ üzerine gönderdiğini ve $\sigma$ ile $\tau$ uzun bir başlangıç kelimesinde aynıysa $g(\sigma)$ ile $g(\tau)$ noktalarının yakın olduğunu gösterin.
4. @eq:cpt-cantor-map içindeki $\varphi$ ile $f = g \circ \varphi^{-1}$ dönüşümünün $C$ kümesinden $K$ üzerine sürekli bir dönüşüm olduğunu çıkarın.
:::

::: exercise exr:cpt-box-count {level=2 compute=true}
1. $C_m$ kümesinin $2^m$ aralığının sol uç noktalarını $3^m$ paydalı tam sayılar olarak listeleyen bir program yazın. $m = 10$ ve $n = 0, \dots, 10$ için, bir sol uç nokta içeren $[j 3^{-n}, (j + 1) 3^{-n})$ kutularını sayın ve sayının $2^n$ olduğunu kontrol edin.
2. $m = 14$ için, $n = 4, \dots, 20$ olmak üzere, bir sol uç nokta içeren $2^{-n}$ kenarlı kutuları sayın. $(n \log 2, \log N_n)$ noktalarına bir doğru uydurun ve eğimini $\log 2 / \log 3$ ile karşılaştırın.
3. 2\. maddeyi, @exr:cpt-box-dimension alıştırmasındaki $D$ kümesi için, sol uç noktaları 4 tabanında 0 ve 3 basamaklarıyla yazarak tekrarlayın.
:::
