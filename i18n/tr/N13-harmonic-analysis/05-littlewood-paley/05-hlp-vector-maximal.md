---
title: "Aynı anda birçok maksimal fonksiyon"
source: content/N13-harmonic-analysis/05-littlewood-paley/05-hlp-vector-maximal.md
source_hash: "0e51ef38"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Maksimal fonksiyon doğrusal değildir, dolayısıyla @prop:hlp-marcinkiewicz-zygmund onun hakkında hiçbir şey söylemez. Ama her $\Delta_j f$ parçasının yerine kendine ait bir ortalama konursa maksimal fonksiyonların listeleri için bir sınır gerekir. $r = \infty$ için hemen bir sınır vardır: $\sup_j Mf_j \le M(\sup_j |f_j|)$.

::: theorem thm:hlp-fefferman-stein (Fefferman-Stein) {lean="none: new; the Carleson project has the maximal theorem but not for sequences"}
$1 < p, r < \infty$ olsun. Yalnızca $n$, $p$ ve $r$'ye bağlı bir $C$ sabiti vardır öyle ki $\mathbb{R}^n$ üzerindeki ölçülebilir fonksiyonların bütün $(f_j)$ dizileri için
$$ \Big\lVert \Big( \sum_j (Mf_j)^r \Big)^{1/r} \Big\rVert_p \le C \, \Big\lVert \Big( \sum_j |f_j|^r \Big)^{1/r} \Big\rVert_p . $$ {#eq:hlp-fefferman-stein}
:::

Bu, **vektör değerli maksimal eşitsizlik**tir (vector-valued maximal inequality). $p = r$ durumu her $f_j$ için maksimal teoremdir. $p > r$ için $(Mf_j)^r$'lerin toplamını bir $w$ ağırlığına karşı test ederiz ve @thm:hmx-weighted maksimal operatörü $f_j$'lerden $w$'ye taşır. $p < r$ için böyle bir adım yoktur. Orada $p = 1$'de bir zayıf sınır ispatlar ve $1$ ile $r$ arasında interpolasyon yaparız.

::: proof
Sağ taraf sonlu olsun. O zaman her $f_j$, $L^p$'dedir. Monoton yakınsaklık gereğince, $C$, $N$'den bağımsız olmak üzere, sonlu sayıda $f_1, \dots, f_N$ fonksiyonunu ele almak yeter. $F = \big( \sum_j |f_j|^r \big)^{1/r}$ olsun.

*$p = r$ durumu.* @prop:ldiff-maximal-lp gereğince $\sum_j \int (Mf_j)^r \, dx \le C \sum_j \int |f_j|^r \, dx$'tir.

*$p > r$ durumu.* $q$, $\frac pr$'nin eşlenik üssü olsun ve $w \ge 0$, $\lVert w \rVert_q \le 1$ olan bir basit fonksiyon olsun. $r$ üssüyle @eq:hmx-weighted-strong, Hölder eşitsizliği ve $L^q$, $1 < q < \infty$, üzerindeki maksimal teorem gereğince
$$ \int \sum_j (Mf_j)^r \, w \, dx \le C \int F^r \, Mw \, dx \le C \, \lVert F^r \rVert_{p/r} \lVert Mw \rVert_q \le C' \lVert F \rVert_p^r . $$ {#eq:hlp-weight-duality}
Karmaşık bir $h$ basit fonksiyonu için $w = |h|$ kullanırız. $\sum_j (Mf_j)^r$ fonksiyonu $L^{p/r}$'dedir, dolayısıyla @lem:hip-converse onun oradaki normunu $C' \lVert F \rVert_p^r$ ile sınırlar. $r$'inci mertebeden kök iddiadır.

*$p < r$ durumu.* @exr:hlp-fs-small-p, $F \in L^1(\mathbb{R}^n)$ ve $\alpha > 0$ için şunu ispatlar:
$$ \Big| \Big\{ \Big( \sum_j (Mf_j)^r \Big)^{1/r} > \alpha \Big\} \Big| \le \frac{C}{\alpha} \int F \, dx . $$ {#eq:hlp-fs-weak}
$F$'nin $\alpha$ yüksekliğindeki durma küplerinin dışında $F \le \alpha$'dır ve $p = r$ durumu yeter. İçeride her $|f_j|$'nin yerine küpler üzerindeki ortalamalarını koyarız ve bu, $Mf_j$'yi küplerden uzakta yalnızca sabit bir çarpanla değiştirir. Sonra @thm:hip-marcinkiewicz, $1$ ve $r$ üsleri arasında sınırı verir.
:::

$k$'nin integrallenebilir bir radyal majorantı varsa @thm:hmx-majorant gereğince $\sup_t |f_j * k_t| \le C Mf_j$'dir. Demek ki teorem, farklı $j$'ler için farklı $t_j$ ölçekleriyle, her $(f_j * k_{t_j})_j$ listesini sınırlar. $r = 1$ için geçersizdir.

::: example ex:hlp-many-intervals (Birçok kısa aralık)
$n = 1$ olsun ve $1 \le j \le N$ için $f_j$, $[\frac{j-1}{N}, \frac jN)$'nin gösterge fonksiyonu olsun. O zaman $\sum_j f_j = 1_{[0, 1)}$'in her $L^p$'deki normu $1$'dir. Numarası $i$ olan aralığın ortasında, $Mf_j$ için en iyi aralık, numarası $j$ olan aralığın uzak ucunda biter. Demek ki orada $Mf_j = \frac{1}{2|i - j| + 1}$'dir. $N = 2K + 1$ ve ortadaki aralık için
$$ \sum_{j=1}^N Mf_j\big( \tfrac12 \big) = 1 + 2 \sum_{m=1}^{K} \frac{1}{2m + 1} , $$ {#eq:hlp-many-intervals}
ve bu, $\log N$ gibi büyür. $N = 9$ için $2.5746$, $N = 99$ için $4.8755$'tir. @exr:hlp-fs-one, toplamın $[0, 1)$'in tümünde en az $\frac12 \log N$ olduğunu gösterir. $r > 1$ için $(2m + 1)^{-r}$ kuvvetlerinin toplamı yakınsar ve hiçbir şey büyümez.
:::

::: check chk:hlp-vector-maximal
1. $\sup_j Mf_j \le M(\sup_j |f_j|)$ olduğunu ispatlayın.
2. @eq:hlp-weight-duality içinde neden $r = 1$ alamayız?
3. Ayrık $E_j$ kümeleriyle $f_j = 1_{E_j}$ olsun. Teorem $p = r$ için ne der?
:::
