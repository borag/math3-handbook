---
title: Alıştırmalar
source: content/N3-real-analysis/02-open-closed/exercises.md
source_hash: "42081b8c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mtop-open-closed-practice {level=1}
Verilen uzayda her kümenin açık mı, kapalı mı, ikisi birden mi, yoksa hiçbiri mi olduğuna karar verin.

1. $\mathbb{R}$ içinde $(0, 1]$, $\mathbb{Z}$, $\{1/n : n \ge 1\}$ ve $\mathbb{R} \setminus \mathbb{Q}$.
2. $\mathbb{R}^2$ içinde $\{ (x, y) : xy > 1 \}$, $\{ (x, y) : x^2 + y^2 \le 1, \ x \ne 0 \}$ ve $\mathbb{Q} \times \mathbb{Q}$.
3. $\ell^\infty$ içinde $\{ x : x_1 > 0 \}$ ve $\{ x : x_k > 0 \text{ her } k \text{ için} \}$.
:::

::: exercise exr:mtop-linf-limits {level=1}
Her dizinin $\ell^\infty$ içinde yakınsayıp yakınsamadığına karar verin ve yakınsıyorsa limitini bulun.

1. $x_n = (\tfrac1n, \tfrac1n, \tfrac1n, \dots)$.
2. $x_n = (1, \tfrac12, \tfrac13, \dots, \tfrac1n, 0, 0, \dots)$.
3. $x_n = e^{(1)} + e^{(2)} + \dots + e^{(n)} = (1, \dots, 1, 0, 0, \dots)$; burada $n$ tane 1 vardır.
4. Madde 2'deki dizi için aynı soruyu $\ell^1$ içinde yanıtlayın.
:::

::: exercise exr:mtop-closure-practice {level=1}
Her kümenin içini, kapanışını ve sınırını bulun.

1. $\mathbb{R}$ içinde $\mathbb{Q} \cap [0, 1]$.
2. $\mathbb{R}^2$ içinde $\{ (x, y) : y < x^2 \}$.
3. $\mathbb{R}$ içinde $\{ \tfrac1m + \tfrac1n : m, n \ge 1 \}$.
4. Bir ayrık uzayın bir $A$ kümesi.
:::

::: exercise exr:mtop-boundary-closed {level=2}
$A \subseteq X$ olsun.

1. $\partial A = \overline{A} \cap \overline{X \setminus A}$ olduğunu gösterin ve $\partial A$'nın kapalı olduğunu, ayrıca $\partial A = \partial (X \setminus A)$ olduğunu çıkarın.
2. $A$ ancak ve ancak hem açık hem kapalıysa $\partial A = \emptyset$ olduğunu gösterin.
3. $\operatorname{int} A$, $\partial A$ ve $\operatorname{int} (X \setminus A)$ kümelerinin ikişer ikişer ayrık olduğunu ve birleşimlerinin $X$ olduğunu gösterin.
4. $\partial(\partial A) \ne \partial A$ olan bir $A$ kümesini $\mathbb{R}$ içinde bulun.
:::

::: exercise exr:mtop-derived-closed {level=2}
$A \subseteq X$ için $A'$, $A$'nın yığılma noktalarının kümesi olsun. Buna Cantor'un türev kümesi denir.

1. Sonlu bir kümenin yığılma noktası olmadığını gösterin ve bu kümenin kapalı olduğunu çıkarın.
2. $A'$ kümesinin kapalı olduğunu gösterin. $x$, $A'$ kümesinin bir yığılma noktasıysa, $x$ etrafındaki her yuvarın $A$'nın sonsuz çoklukta noktasını içerdiğini gösterin.
3. $\overline{A} = A \cup A'$ ve $(A \cup B)' = A' \cup B'$ olduğunu gösterin.
:::

::: exercise exr:mtop-normed-ball-closure {level=2}
1. $d_2$ ile $\mathbb{R}^n$ içinde, $\ell^\infty$ içinde ve $d_\infty$ ile $C[a, b]$ içinde, $B(x, r)$ yuvarının kapanışının $\overline{B}(x, r)$ olduğunu ve $\overline{B}(x, r)$ yuvarının içinin $B(x, r)$ olduğunu gösterin.
2. 2-adik uzaklıkla $\mathbb{Q}$ içinde $B(0, 1) = \overline{B}(0, \tfrac12)$ olduğunu, dolayısıyla $B(0, 1)$ yuvarının kapalı olduğunu gösterin. $1 \in \overline{B}(0, 1)$ olduğunu gösterin ve $B(0, 1)$ yuvarının kapanışının $\overline{B}(0, 1)$ olmadığını çıkarın.
3. Her ultrametrik uzayda her açık yuvarın kapalı olduğunu gösterin.
:::

::: exercise exr:mtop-integers-open {level=2}
1. $\mathbb{Z}$'nin her alt kümesinin $\mathbb{Z}$ içinde hem açık hem kapalı olduğunu ve $\mathbb{Z}$ içindeki bir dizinin ancak ve ancak bir indeksten itibaren sabitse yakınsadığını gösterin.
2. Pozitif tam sayılar üzerinde $d(m, n) = |\tfrac1m - \tfrac1n|$ olsun. $d$'nin ayrık metriğe denk bir metrik olduğunu ve $\delta$ ayrık metrik olmak üzere hiçbir $\delta \le b\, d$ eşitsizliğinin geçerli olmadığını gösterin.
3. $\mathbb{R}$'nin uzaklığıyla $Y = [0, 1) \cup \{2\}$ olsun. $\{2\}$ ve $[0, 1)$ kümelerinin $Y$ içinde hem açık hem kapalı olduğunu gösterin.
:::

::: exercise exr:mtop-arctan-metric {level=2}
Gerçek $x$ ve $y$ için $d(x, y) = |\arctan x - \arctan y|$ olsun.

1. $d$'nin $\mathbb{R}$ üzerinde olağan metriğe denk bir metrik olduğunu gösterin.
2. $\mathbb{R}$'nin $d$ için sınırlı olduğunu ve $d$'nin olağan metrikle karşılaştırılabilir olmadığını gösterin.
3. $d$ için $x_n = n$ dizisinin terimlerinin birbirine yaklaştığını, yani $m, n \to \infty$ iken $d(x_m, x_n) \to 0$ olduğunu ve dizinin $\mathbb{R}$ içinde limitinin olmadığını gösterin.
:::

::: exercise exr:mtop-closed-lean {level=2 lean=true}
Mathlib'de `IsClosed s`, bir metrik uzayın `s` kümesinin kapalı olduğunu söyler. `Filter.Tendsto x Filter.atTop (nhds a)` ise `x` dizisinin `a`'ya yakınsadığını söyler. Lean'de `Metric.closedBall a r` kümesinin kapalı olduğunu ispatlayın. Ayrıca `s` kapalı ve her `n` için `x n ∈ s` ise ve `x` dizisi `a`'ya yakınsıyorsa `a ∈ s` olduğunu ispatlayın.
:::

::: lean exr:mtop-closed-lean
:::

::: exercise exr:mtop-binary-compute {level=2 compute=true}
1. $n \le 12$ için $\{0, 1\}^n$ kümesinin $2^n$ kelimesini listeleyin ve farklı herhangi iki kelimenin $d_\infty$ uzaklığının 1 olduğunu kontrol edin.
2. Uzunluğu $n$ olan $w_1, \dots, w_n$ kelimelerinden oluşan bir liste verilsin. $v$, $k$. harfi $w_k$ kelimesinin $k$. harfinden farklı olan kelime olsun. Birçok rastgele listede her $k$ için $d_\infty(v, w_k) = 1$ olduğunu kontrol edin.
3. Madde 2'nin, $\ell^\infty$ içindeki bir nokta dizisinin, $s \in \{0, 1\}^{\mathbb{N}}$ için $B(s, \tfrac12)$ yuvarlarının her birinde bir terim bulunduramayacağını nasıl gösterdiğini açıklayın.
:::

::: exercise exr:mtop-countable-base {level=3}
$X$ bir metrik uzay olsun.

1. $D$, $X$'in sayılabilir bir yoğun alt kümesi olsun. $X$'in her açık kümesinin, $a \in D$ ve $m \ge 1$ olmak üzere $B(a, 1/m)$ yuvarlarının birleşimi olduğunu gösterin. Böylece $X$'in bu özelliğe sahip sayılabilir bir açık küme ailesi, yani sayılabilir bir tabanı vardır.
2. Tersine, sayılabilir tabanı olan bir metrik uzayın ayrılabilir olduğunu gösterin.
3. Ayrılabilir bir metrik uzayın her alt uzayının ayrılabilir olduğunu çıkarın.
4. $\mathbb{R}^2$ içinde, $\{ (x, 0) : x \in \mathbb{R} \}$ alt uzayının hiçbir noktasını içermeyen yoğun bir alt küme bulun ve madde 3'ün neden bir ispat gerektirdiğini açıklayın.
:::

::: exercise exr:mtop-open-sets-of-r {level=3}
$U$, $\mathbb{R}$'nin açık bir kümesi olsun.

1. $x \in U$ için $I_x$, $x$'i içeren ve $U$ içinde kalan bütün açık aralıkların birleşimi olsun. $I_x$'in (sınırsız olabilen) bir açık aralık olduğunu ve bu tür iki aralığın ya eşit ya da ayrık olduğunu gösterin.
2. Her $I_x$ aralığının bir rasyonel sayı içerdiğini gösterin ve $U$'nun sayılabilir çoklukta ayrık açık aralığın birleşimi olduğunu çıkarın.
3. Aralıklar yerine açık daireler alınırsa aynı şey $\mathbb{R}^2$'nin açık kümeleri için de doğru mudur?
:::

::: exercise exr:mtop-sequences-c0 {level=3}
$c_0$, 0'a yakınsayan gerçek sayı dizilerinin kümesi olsun.

1. $c_0$'ın $\ell^\infty$'un kapalı bir alt kümesi olduğunu gösterin.
2. $c_0$'ın ayrılabilir olduğunu gösterin.
3. $X$ sonsuz bir küme ise, düzgün uzaklıkla sınırlı fonksiyonların $B(X)$ uzayının ayrılabilir olmadığını gösterin.
:::

::: exercise exr:mtop-cantor-set {level=3}
$C_0 = [0, 1]$ olsun ve $C_{n+1}$, $C_n$'nin her aralığının açık orta üçte biri çıkarılınca kalan küme olsun. Cantor kümesi $C = \bigcap_n C_n$'dir.

1. $C$'nin kapalı olduğunu ve içinin boş olduğunu gösterin.
2. $C$'nin yalıtılmış noktası olmadığını gösterin.
3. $C$'nin, her $a_k \in \{0, 2\}$ olmak üzere $\sum_{k \ge 1} a_k 3^{-k}$ sayılarının kümesi olduğunu gösterin ve $C$'nin sayılamaz olduğunu çıkarın.
:::

::: exercise exr:mtop-derived-sets {level=3}
@exr:mtop-derived-closed içindeki gibi $A'$, $A$'nın türev kümesi olsun. $A^{(2)} = (A')'$ olsun ve böyle devam edin.

1. $A = \{ \tfrac1m + \tfrac1n : m, n \ge 1 \}$ için $A'$, $A^{(2)}$ ve $A^{(3)}$ kümelerini bulun.
2. Her $k \ge 1$ için $A^{(k)} = \{0\}$ olan bir $A$ kümesini $\mathbb{R}$ içinde bulun.
3. Her $k$ için $A^{(k)} \ne \emptyset$ ve $\bigcap_k A^{(k)} = \emptyset$ olan bir $A$ kümesini $\mathbb{R}$ içinde bulun.
:::

::: exercise exr:mtop-cantor-bendixson {level=4 source=cantor1884}
Kapalı olan ve yalıtılmış noktası olmayan bir $P$ kümesine mükemmel denir. $A \subseteq \mathbb{R}$ olsun; $x$ merkezli her yuvar $A$'nın sayılamaz çoklukta noktasını içeriyorsa $x$ noktasına $A$'nın bir yoğunlaşma noktası denir. $F$, $\mathbb{R}$'nin kapalı bir kümesi olsun ve $P$, $F$'nin yoğunlaşma noktalarının kümesi olsun.

1. $F \setminus P$ kümesinin sayılabilir olduğunu gösterin. Bu kümenin her noktası, uçları rasyonel olan ve $F$ ile sayılabilir bir kümede kesişen bir aralıktadır.
2. $P \subseteq F$ olduğunu ve $P$'nin mükemmel olduğunu gösterin.
3. $\mathbb{R}$'nin her kapalı kümesinin, bir mükemmel kümeyle bir sayılabilir kümenin birleşimi olduğunu çıkarın.
:::

::: exercise exr:mtop-perfect-uncountable {level=4 source=kechris1995}
$P$, @exr:mtop-cantor-bendixson içindeki gibi $\mathbb{R}$'nin boş olmayan mükemmel bir kümesi olsun.

1. 0 ve 1'lerden oluşan her sonlu $s$ kelimesine, uzunluğu en çok $2^{-|s|}$ olan ve içi $P$ ile kesişen kapalı bir $I_s$ aralığı atayın. $I_{s0}$ ve $I_{s1}$ ayrık olsun ve $I_s$ içinde kalsın. Bunun yapılabileceğini gösterin.
2. $\sigma \in \{0, 1\}^{\mathbb{N}}$ için $I_{\sigma_1 \dots \sigma_n}$ aralıklarının $P$'nin tek bir $f(\sigma)$ noktasında kesiştiğini ve $f$'nin birebir olduğunu gösterin.
3. Boş olmayan her mükemmel kümenin sayılamaz olduğunu ve $\mathbb{R}$'nin her sayılamaz kapalı kümesinin $\{0, 1\}^{\mathbb{N}}$ ile arasında birebir örten bir fonksiyon bulunan bir küme içerdiğini çıkarın.
:::
