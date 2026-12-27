---
title: "Alıştırmalar"
source: content/N13-harmonic-analysis/09-weights/exercises.md
source_hash: "82082b8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hwt-two-values {level=1}
$a, b > 0$ olmak üzere $[0, \frac12)$ üzerinde $w = a$ ve $[\frac12, 1]$ üzerinde $w = b$ olsun. @eq:hwt-ap içindeki ortalamaların çarpımını $[0, 1]$ aralığı için, önce $p = 2$ için, sonra bütün $p > 1$ için hesaplayın.
:::

::: exercise exr:hwt-dual {level=1}
$w \in A_p$ ise $w^{1 - p'} \in A_{p'}$ olduğunu tanımdan gösterin. $w^{1-p'}$'nün karakteristiği nedir? Yanıtınızı $w = |x|$, $p = 3$ ve $[0, 1]$ aralığı için kontrol edin.
:::

::: exercise exr:hwt-constant {level=1}
Her ağırlık için $[w]_{A_2} \ge 1$ olduğunu ispatlayın. $[w]_{A_2} = 1$'in yalnızca $w$ hemen her yerde sabitse geçerli olduğunu gösterin.
:::

::: exercise exr:hwt-dilation {level=1}
$w \in A_p$, $r > 0$ ve $W(x) = w(rx)$ olsun. $[W]_{A_p}$'yi bulun.
:::

::: exercise exr:hwt-power {level=2}
@prop:hwt-power önermesini ispatlayın. Önce $0 \le b < n$ için $|x|^{-b} \in A_1$ olduğunu gösterin.
:::

::: exercise exr:hwt-nested {level=2}
$1 < p < q < \infty$ olsun. Her $w$ ağırlığı için $[w]_{A_q} \le [w]_{A_p}$ olduğunu ispatlayın. Demek ki $A_p \subseteq A_q$'dur. Doğru üzerinde $|x|^{1/2}$ hangi $q$'lar için $A_q$'dadır?
:::

::: exercise exr:hwt-doubling {level=2}
$1 \le p < \infty$ ile $w \in A_p$ olsun. Her $Q$ küpü ve $r \ge 1$ için $w(rQ) \le r^{np} \, [w]_{A_p} \, w(Q)$ olduğunu ispatlayın. Ayrıca $w(\mathbb{R}^n) = \infty$ olduğunu ispatlayın.
:::

::: exercise exr:hwt-jump-general {level=2}
$w$, $t > 1$ ile @ex:hwt-jump örneğinin ağırlığı olsun. $[w]_{A_1}$'i bulun. $1 < p < \infty$ için $2^{-p} \, t \le [w]_{A_p} \le t$ olduğunu ispatlayın.
:::

::: exercise exr:hwt-small-power {level=2}
$1 < p < \infty$ ile $w \in A_p$ ve $0 < s < 1$ olsun. $w^s \in A_p$ ve $[w^s]_{A_p} \le [w]_{A_p}^s$ olduğunu ispatlayın.
:::

::: exercise exr:hwt-log {level=3}
@prop:hwt-log önermesini ispatlayın.
:::

::: exercise exr:hwt-necessary {level=3}
@prop:hwt-necessary önermesini ispatlayın. Aynı uzunlukta komşu $I$ ve $J$ aralıklarını kullanın.
:::

::: exercise exr:hwt-riesz {level=3}
$a = n(p - 1)$ ve $1 < p < \infty$ ile $\mathbb{R}^n$ üzerinde $w = |x|^a$ olsun. Hiçbir Riesz dönüşümünün, kompakt destekli bütün sınırlı $f$'ler için $\lVert R_j f \rVert_{L^p(w)} \le C \lVert f \rVert_{L^p(w)}$'yi sağlamadığını gösterin.
:::

::: exercise exr:hwt-fefferman-stein {level=3}
@cor:hwt-vector sonucundan @thm:hlp-fefferman-stein teoremini çıkarın.
:::

::: exercise exr:hwt-sharp-exponent {level=3}
Doğru üzerinde bütün $w \in A_p$ ve bütün $f$'ler için $\lVert Mf \rVert_{L^p(w)} \le C \, [w]_{A_p}^s \, \lVert f \rVert_{L^p(w)}$ olduğunu varsayalım. $s \ge \frac{1}{p-1}$ olduğunu ispatlayın. Küçük $\delta > 0$ için $w = |x|^{(1 - \delta)(p-1)}$ ve $f = |x|^{-1 + \delta} \, 1_{[0, 1]}$ alın.
:::

::: exercise exr:hwt-rubio-de-francia {level=4 source=rubiodefrancia1984}
$2 < p < \infty$ ve $s = (\frac p2)'$ olsun. $\mathcal{T}$, $L^p(\mathbb{R}^n)$ üzerinde $|T(cf)| = |c| \, |Tf|$ olan operatörlerin bir kümesi ve $B > 0$ olsun.

1. Şunların denk olduğunu ispatlayın.
   - $T_1, \dots, T_N \in \mathcal{T}$ ve $f_1, \dots, f_N \in L^p$'nin bütün sonlu seçimleri için: $\ \big\lVert (\sum_j |T_j f_j|^2)^{1/2} \big\rVert_p \le B \, \big\lVert (\sum_j |f_j|^2)^{1/2} \big\rVert_p$.
   - $L^s$'deki her $u \ge 0$ için öyle bir $U \ge 0$ vardır ki $\lVert U \rVert_s \le \lVert u \rVert_s$'dir ve bütün $T \in \mathcal{T}$ ve $f \in L^p$ için $\int |Tf|^2 \, u \, dx \le B^2 \int |f|^2 \, U \, dx$'tir.
2. Bu önermeler geçerli olsun. $L^s$'deki her $u \ge 0$ için öyle bir $W \ge u$ majorantı olduğunu gösterin ki $\lVert W \rVert_s \le 2 \lVert u \rVert_s$ olsun ve bütün $T \in \mathcal{T}$ ve $f \in L^p$ için $\int |Tf|^2 \, W \, dx \le 2B^2 \int |f|^2 \, W \, dx$ olsun. Bu, doğru üzerinde $\mathcal{T} = \{H\}$ için ne söyler?
:::

::: exercise exr:hwt-a2-theorem {level=4 source=lerner2013}
1. $f \ge 0$, kompakt destekli ve sınırlı olsun. Dyadik küplerden oluşan, sabiti $\frac12$ olan ve $M_d f \le 2^{n+1} \mathcal{A}_{\mathcal{S}} f$'yi sağlayan bir $\mathcal{S}$ seyrek ailesi bulun.
2. @eq:hwt-domination eşitsizliğinden @eq:hwt-a2-theorem eşitsizliğini çıkarın.
3. Bütün $w \in A_2$ için $\lVert Hf \rVert_{L^2(w)} \le C \, [w]_{A_2}^s \, \lVert f \rVert_{L^2(w)}$ sınırının $s \ge 1$'i gerektirdiğini gösterin.
:::

::: exercise exr:hwt-compute-hilbert {level=2 compute=true}
Bir $x$ dizisinin ayrık Hilbert dönüşümü $\frac1\pi \sum_{j \ne i} \frac{x_j}{i - j}$, $i \in \mathbb{Z}$'dir. $i \ne 0$ için $w_i = |i|^a$ ve $w_0 = 1$ olsun. $-N, \dots, N$ üzerindeki diziler için, $w$ ağırlıklı $\ell^2$ üzerindeki normunun alt sınırlarını $a = 0, \pm 0.5, 0.8, 0.9$ ve $N = 100, 200, 400$ için hesaplayın. Bunları $\frac{1}{1 - a^2}$ ile karşılaştırın. $a = 0.9$ için sayılar neden $N$ ile birlikte hâlâ büyür?
:::

::: exercise exr:hwt-lean {level=2 lean=true}
$n \ge 1$ ile $w_1, \dots, w_n > 0$ olsun. $w_i$'lerin ve $\frac{1}{w_i}$'lerin ortalamalarının çarpımının en az $1$ olduğunu ve ancak ve ancak bütün $w_i$'ler eşitse $1$ olduğunu Lean'de ispatlayın.
:::

::: lean exr:hwt-lean
:::

## Konuşalım

- $A_2$ koşulunun neden $w$'nin ortalamasını $\frac1w$'nin ortalamasıyla karşılaştırdığını bir arkadaşınıza açıklayın.
- Tartışın: bu bölümün hangi ispatları ters Hölder eşitsizliğini kullanır ve hangileri yalnızca her küpteki $A_p$ koşulunu kullanır?
- Proje: bir yıldaki günlük yağmur miktarlarını, küçük bir sabit ekleyerek, alın. $p = 2$ için karakteristiği hesaplayın. Bu değere hangi gün bloğunda ulaşılır?
