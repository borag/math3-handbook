---
title: "Ekstrapolasyon"
source: content/N13-harmonic-analysis/09-weights/07-hwt-extrapolation.md
source_hash: "aeb93b90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L^2(dx)$ üzerindeki bir sınır, başka bilgi olmadan $L^p$ üzerinde bir sınır vermez. Ama bütün $w \in A_2$ için $L^2(w)$ üzerindeki bir sınır bütün $p$'ler için olan sınırları içerir. Ağırlıkları Rubio de Francia algoritması seçer.

::: theorem thm:hwt-extrapolation (Rubio de Francia ekstrapolasyonu) {lean="none: new; Mathlib has no classes of weights"}
$1 < r < \infty$ ve $\varphi : [1, \infty) \to [0, \infty)$ artan olsun. $\mathcal{F}$, $\mathbb{R}^n$ üzerinde ölçülebilir $\ge 0$ fonksiyonların $(f, g)$ çiftlerinden oluşan bir aile olsun; öyle ki bütün $(f, g) \in \mathcal{F}$ ve bütün $W \in A_r$ için
$$ \lVert g \rVert_{L^r(W)} \le \varphi([W]_{A_r}) \, \lVert f \rVert_{L^r(W)} . $$ {#eq:hwt-start}
$1 < p < \infty$ ve $w \in A_p$ olsun. O zaman yalnızca $n$'ye, $p$'ye, $r$'ye, $\varphi$'ye ve $[w]_{A_p}$'nin bir üst sınırına bağlı öyle bir $C$ sabiti vardır ki bütün $(f, g) \in \mathcal{F}$ için
$$ \lVert g \rVert_{L^p(w)} \le C \, \lVert f \rVert_{L^p(w)} . $$ {#eq:hwt-extrapolated}
:::

Buna ağırlıklar için **ekstrapolasyon teoremi** (extrapolation theorem) denir. Bir sağ taraf sonsuzsa hiçbir şey ileri sürülmez. Doğrusal olan ya da olmayan bir $T$ operatörü için $(|f|, |Tf|)$ çiftlerini kullanırız.

İspat, $g$'nin normunu $\int g h \, w \, dx$'lerin supremumu olarak yazar ve $f$ ile $h$'den tek bir $W \in A_r$ ağırlığı yapar. Sonra $W$ için Hölder eşitsizliği $L^p(w)$ ve $L^{p'}(w)$'deki normlara geri götürür.

::: proof
*İki algoritma.* @thm:hwt-muckenhoupt gereğince, $M$'nin $L^p(w)$ üzerindeki ve $v = w^{1 - p'} \in A_{p'}$ olmak üzere $L^{p'}(v)$ üzerindeki normunu sınırlayan bir $B > 0$ vardır. $L^{p'}(w)$'deki $h \ge 0$ için $S' h = \frac1w M(hw)$ olsun. $w^{-p'} w = v$ ve $w^{p'} v = w$ olduğundan
$$ \int (S' h)^{p'} \, w \, dx = \int M(hw)^{p'} \, v \, dx \le B^{p'} \int (hw)^{p'} \, v \, dx = B^{p'} \int h^{p'} \, w \, dx . $$
Demek ki @lem:hwt-algorithm, $L^p(w)$ üzerinde $M$ için ve $L^{p'}(w)$ üzerinde $S'$ için geçerlidir. $\mathcal{R}$ ve $\mathcal{R}'$, ikisi de $B$ ile, bu iki algoritma olsun. 3. özellik şunu söyler:
$$ M(\mathcal{R} k) \le 2B \, \mathcal{R} k , \qquad M(w \, \mathcal{R}' h) \le 2B \, w \, \mathcal{R}' h . $$ {#eq:hwt-two-a1}
$k$ ve $h$ hemen her yerde $0$ olan fonksiyonlar değilse iki fonksiyon da pozitiftir, çünkü böyle bir fonksiyonun $M$'si her yerde pozitiftir. Hemen her yerde sonludurlar. Demek ki @eq:hwt-a1-maximal gereğince ikisi de karakteristiği en çok $a = 2B \omega_n n^{n/2}$ olan $A_1$ ağırlıklarıdır.

*$W$ ağırlığı.* $\lVert f \rVert_{L^p(w)} < \infty$ olan $(f, g) \in \mathcal{F}$ alalım. $\lVert k_0 \rVert_{L^p(w)} = 1$ olan bir $k_0 > 0$ fonksiyonunu sabit tutalım, örneğin $\sum_i 2^{-i} \, w(B_i(0))^{-1/p} \, 1_{B_i(0)}$'ın bir sabit katını. $\varepsilon > 0$ ve $k = f + \varepsilon k_0$ olsun. $\lVert h \rVert_{L^{p'}(w)} = 1$ olan $h \ge 0$ alalım. $W = (w \, \mathcal{R}' h) \, (\mathcal{R} k)^{1 - r}$ koyun. @eq:hwt-jones gereğince $W \in A_r$ ve $[W]_{A_r} \le a \cdot a^{r-1} = a^r$'dir. Bu sayı $f$, $h$ ve $\varepsilon$'a bağlı değildir. Hölder eşitsizliği ve 2. özellik gereğince
$$ J := \int (\mathcal{R} k)(\mathcal{R}' h) \, w \, dx \le \lVert \mathcal{R} k \rVert_{L^p(w)} \lVert \mathcal{R}' h \rVert_{L^{p'}(w)} \le 4 \, \big( \lVert f \rVert_{L^p(w)} + \varepsilon \big) . $$ {#eq:hwt-j}

*Eşleştirme.* $h \le \mathcal{R}' h$ olduğundan $r$ ve $r'$ üsleriyle Hölder eşitsizliği şunu verir:
$$ \int g h \, w \, dx \le \int g W^{1/r} \cdot W^{-1/r} \, w \, \mathcal{R}' h \, dx \le \Big( \int g^r \, W \, dx \Big)^{1/r} \Big( \int W^{-r'/r} (w \, \mathcal{R}' h)^{r'} \, dx \Big)^{1/r'} . $$
Burada $\frac{r'}{r} = r' - 1$ ve $(r - 1)(r' - 1) = 1$'dir. Demek ki $W^{-r'/r} (w \, \mathcal{R}' h)^{r'} = w \, \mathcal{R}' h \cdot \mathcal{R} k$'dir ve ikinci integral $J$'dir. Birinci integral için @eq:hwt-start eşitsizliğini ve sonra $f \le k \le \mathcal{R} k$'yi kullanırız:
$$ \int g^r \, W \, dx \le \varphi(a^r)^r \int f^r \, (\mathcal{R} k)^{1 - r} \, w \, \mathcal{R}' h \, dx \le \varphi(a^r)^r \, J . $$
Birlikte $\int g h \, w \, dx \le \varphi(a^r) \, J \le 4 \varphi(a^r) \big( \lVert f \rVert_{L^p(w)} + \varepsilon \big)$'dur.

*Son.* $\varepsilon \to 0$ olsun. O zaman $L^{p'}(w)$'de normu $1$ olan bütün $h \ge 0$'lar için $\int g h \, w \, dx \le 4 \varphi(a^r) \lVert f \rVert_{L^p(w)}$'dir. $h$, $1_E$'nin bir sabit katı olunca bu, $g$'nin $w(E) < \infty$ olan her $E$ kümesi üzerinde $w \, dx$ için integrallenebilir olduğunu gösterir. $w \, dx$ ölçüsü için @lem:hip-converse gereğince $\lVert g \rVert_{L^p(w)} \le 4 \varphi(a^r) \lVert f \rVert_{L^p(w)}$'dir.
:::

İspat $\lVert g \rVert_{L^p(w)}$'nin sonlu olduğunu varsaymaz ve $p < r$ ile $p > r$ durumlarını kapsar. Bu durumları ayrı ayrı ele alırsak her biri iki algoritmanın yalnız birini gerektirir [@duoandikoetxea2001, Bölüm 7].

::: example ex:hwt-extrapolate-hilbert (Tek bir üs yeter)
@eq:hwt-singular eşitsizliğini yalnızca $p = 2$ için bildiğimizi varsayalım. $r = 2$'yi ve kompakt destekli sınırlı $f$'ler için $(|f|, |Tf|)$ çiftlerini alın. $\varphi(t)$, $[W]_{A_2} \le t$ olan bütün $W$'ler üzerinden, $T$'nin $L^2(W)$ üzerindeki normlarının supremumu olsun. $p = 2$ için @eq:hwt-singular gereğince sonludur ve artandır. Teorem @eq:hwt-singular eşitsizliğini $T$ için, bütün $p$'ler ve bütün $w \in A_p$ için verir. $w = 1$ için bunlar $L^p(\mathbb{R}^n)$, $1 < p < \infty$, üzerindeki sınırlardır.
:::

## Fonksiyon dizileri

::: corollary cor:hwt-vector (Vektör değerli sınırlar) {lean="none: new; Mathlib has no classes of weights"}
$T_1, T_2, \dots$ kompakt destekli sınırlı fonksiyonları ölçülebilir fonksiyonlara götürsün. Bütün $j$'ler, böyle bütün $f$'ler ve bütün $W \in A_2$ için, artan bir ortak $\varphi$ fonksiyonuyla, $\lVert T_j f \rVert_{L^2(W)} \le \varphi([W]_{A_2}) \lVert f \rVert_{L^2(W)}$ olduğunu varsayalım. $1 < p, r < \infty$ ve $w \in A_p$ olsun. O zaman öyle bir $C$ sabiti vardır ki kompakt destekli sınırlı fonksiyonların bütün $(f_j)$ dizileri için
$$ \Big\lVert \Big( \sum_j |T_j f_j|^r \Big)^{1/r} \Big\rVert_{L^p(w)} \le C \, \Big\lVert \Big( \sum_j |f_j|^r \Big)^{1/r} \Big\rVert_{L^p(w)} . $$ {#eq:hwt-vector}
:::

::: proof
Teoremi iki kez kullanırız. Önce bütün $j$ ve $f$ için $(|f|, |T_j f|)$ çiftlerini, varsayımda $2$ üssüyle ve sonuçta $r$ üssüyle alın. Demek ki öyle artan bir $\varphi_1$ fonksiyonu vardır ki bütün $j$, $f$ ve $W \in A_r$ için $\int |T_j f|^r \, W \, dx \le \varphi_1([W]_{A_r})^r \int |f|^r \, W \, dx$'tir. $\varphi_1(t)$ olarak $[W]_{A_r} \le t$ olan bütün ağırlıklar için en küçük sabiti alırız.

$f = f_j$ koyun ve $j$ üzerinden toplayın. $F = (\sum_j |f_j|^r)^{1/r}$ ve $G = (\sum_j |T_j f_j|^r)^{1/r}$ çifti için bu $\int G^r \, W \, dx \le \varphi_1([W]_{A_r})^r \int F^r \, W \, dx$ verir. Bu, bütün $(F, G)$ çiftleri için @eq:hwt-start eşitsizliğidir. Varsayımda $r$ üssüyle ve sonuçta $p$ üssüyle teorem, @eq:hwt-vector eşitsizliğidir.
:::

Operatörlerin doğrusal olması gerekmez. $T_j = M$ ve $w = 1$ için sonuç, Fefferman ve Stein'ın Kısım 5.5'teki eşitsizliğidir (@exr:hwt-fefferman-stein).

::: check chk:hwt-extrapolation
1. $p = r = 2$ ise ve $\mathcal{R}' h$ ile $\mathcal{R} k$ eşitse ispat hangi $W$ ağırlığını verir?
2. İspat $f$'ye neden $\varepsilon k_0$ ekler?
3. @eq:hwt-start eşitsizliğinin yalnızca $W = 1$ için bilindiğini varsayalım. Sonuç $w = 1$ için geçerli midir?
:::
