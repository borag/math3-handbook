---
title: "Alıştırmalar"
source: content/D4-probabilistic-method/12-thresholds/exercises.md
source_hash: "cc02aa34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:kkc-two-or-one {level=1}
$\mathcal{F}$, $\{1, 2, 3\}$'ün $\{1, 2\}$'yi ya da $\{3\}$'ü içeren alt kümelerinin yukarı kümesi olsun. $\mu_p(\mathcal{F})$'yi bir polinom olarak, $p_c(\mathcal{F})$'yi de dört basamağa kadar bulun. Her $p$'deki en ucuz örtüyü bulun ve $q(\mathcal{F})$'yi hesaplayın.
:::

::: exercise exr:kkc-triangles {level=1}
$X$, $K_4$'ün $6$ ayrıtı ve $\mathcal{F}$, $[4]$ üzerindeki, üçgen içeren çizgelerin yukarı kümesi olsun. $p = 1/2$'de bedeli $1/2$ olan bir örtü ve $p = 1/4$'te bedeli $1/2$ olan $2$ üyeli bir örtü bulun. $q(\mathcal{F}) \ge 1/2$ olduğunu gösterin.
:::

::: exercise exr:kkc-find-sunflower {level=1}
$\{1, 2, 8\}$, $\{1, 3, 6\}$, $\{2, 5, 7\}$, $\{2, 6, 7\}$, $\{3, 4, 9\}$, $\{4, 7, 8\}$, $\{4, 8, 9\}$ ailesinde $3$ taç yapraklı bir ayçiçeği bulun. Ailede bundan başka böyle bir ayçiçeği var mıdır? @thm:kkc-erdos-rado, büyüklüğü $3$ olan $7$ kümeden oluşan bir ailede bir ayçiçeği bulunmasını zorunlu kılar mı?
:::

::: exercise exr:kkc-pm-four {level=1}
@ex:kkc-three-families örneğindeki $\mathcal{F}_3$'ün minimal elemanları olan $K_4$'ün $3$ mükemmel eşlemesi üzerindeki düzgün ölçünün $\tau = 1/\sqrt{3}$ ile $\tau$-yayılmış olduğunu, daha küçük hiçbir $\tau$ ile olmadığını gösterin. @prop:kkc-spread-bound, $q$ ve $q_f$ için hangi sınırları verir? Bunları $q = 1/\sqrt{6}$ ile karşılaştırın.
:::

::: exercise exr:kkc-rounds-ten {level=1}
$\ell = 10$ için @sec:kkc-park-pham kısmındaki turların $\ell_0, \ell_1, \dots$ sınırlarını listeleyin ve $r$'yi bulun. $\mathbb{E}[C]$ için $\frac{1}{4} \sum_{i=1}^{r} 2^{-\ell_{i-1}}$ sınırını hesaplayın. $\rho = 0.1$ için $p' = 1 - (1 - \rho)^r$ ile $r \rho$'yu karşılaştırın.
:::

::: exercise exr:kkc-cover-cost {level=2}
$\mathcal{F}$ aşikâr olmayan bir yukarı küme olsun ve $c(p)$, $\mathcal{F}$'nin bir örtüsünün $p$'deki en küçük bedeli olsun. Her $p \in [0, 1]$ için $\mu_p(\mathcal{F}) \le c(p)$ olduğunu ispatlayın ve @thm:kkc-q-le-pc teoremini bundan çıkarın. $\mathcal{F}$, sabit bir $A$ kümesini içeren kümelerin yukarı kümesi olduğunda, her $p$ için eşitlik bulunduğunu gösterin.
:::

::: exercise exr:kkc-rows-m {level=2}
$m \ge 1$ ve $n \ge 2$ olsun ve $\mathcal{F}$, $[m] \times [n]$'nin, $m$ satırın her biriyle kesişen alt kümelerinin yukarı kümesi olsun. $1/(2n) \le q(\mathcal{F}) < 1/n$ olduğunu ispatlayın. $L = \ln(m / \ln 2)$ olsun. $p_c(\mathcal{F}) \ge L/(n + L)$ olduğunu ispatlayın. $m = n^3$ için $p_c(\mathcal{F}) / q(\mathcal{F})$ ile $\ln \ell(\mathcal{F})$'yi karşılaştırın.
:::

::: exercise exr:kkc-erdos-rado-most {level=2}
Her birinin en çok $w$ noktası olan, birbirinden farklı, sayıları $w! \, (r - 1)^w$'den çok kümelerden oluşan bir ailenin $r$ taç yapraklı bir ayçiçeği içerdiğini ispatlayın. Bütün kümelerin büyüklüğü $w$ olacak biçimde, her kümeye yeni noktalar ekleyin; farklı kümelere farklı noktalar ekleyin.
:::

::: exercise exr:kkc-sunflower-graph {level=2}
$r \ge 2$ olsun. $2 (r - 1)^2$'den çok ayrıtı olan bir çizgenin ikişer ikişer ayrık $r$ ayrıtı ya da aynı köşede $r$ ayrıtı olduğunu @thm:kkc-erdos-rado teoremini kullanmadan ispatlayın. $K_{r-1, r-1}$'de ikisinin de bulunmadığını gösterin.
:::

::: exercise exr:kkc-fixed-set {level=2}
$g$, aşikâr olmayan bir $\mathcal{F}$ yukarı kümesinin, $p$'deki bedeli $c$ olan bir zayıf örtüsü olsun. $\mu_p(\mathcal{F}) \le c$ olduğunu ispatlayın ve @prop:kkc-fractional önermesini bundan çıkarın. $a \ge 1$ noktalı sabit bir $A$ kümesini içeren kümelerin yukarı kümesi için $q$, $q_f$ ve $p_c$'yi hesaplayın.
:::

::: exercise exr:kkc-lean-upset {level=2 lean=true}
Lean'de `kkcFamily`, `Fin 3`'ün `{0, 1}`'i ya da `2`'yi içeren alt kümelerinin ailesi olsun. `IsUpperSet kkcFamily` ifadesini ispatlayın ve tümleyeninin bir aşağı küme olduğunu `IsUpperSet.compl` ile çıkarın. Aynısını, verilen bir kümeler `Finset`'inin bir üyesini içeren kümelerin ailesi için yapın.
:::

::: exercise exr:kkc-compute-ratio {level=2 compute=true}
En çok $8$ nokta üzerinde $50$ rastgele aile çekin. Her biri için $\mu_p$'yi @alg:kkc-mu-p ile, $p_c$'yi @alg:kkc-critical ile ve $q$'yu @alg:kkc-expectation-threshold ile hesaplayın. $\ell \ge 2$ olan aileler için $p_c / (q \ln \ell)$'yi yazdırın. En büyük oran $46.2$'nin ne kadar altındadır?
:::

::: exercise exr:kkc-fragment-uniform {level=3}
$\mathcal{H}'$, $m$ ve $M_t$, $|X| = N$ olmak üzere @lem:kkc-fragment lemmasındaki gibi olsun, ama $W$, $w + t \le N$ olmak üzere, $X$'in büyüklüğü $w$ olan düzgün dağılımlı rastgele bir alt kümesi olsun. Şunu ispatlayın:
$$ \mathbb{E}[M_t] \le \binom{m}{t} \binom{N}{w + t} \Big/ \binom{N}{w} . $$
:::

::: exercise exr:kkc-thirds {level=3}
@thm:kkc-park-pham teoreminin ispatını $\rho = 64 p$ ve $\ell_i = \lfloor \ell_{i-1}/3 \rfloor$ sınırlarıyla yürütün. $p_c(\mathcal{F}) \le 64 \, q(\mathcal{F}) \big( \lfloor \log_3 \ell \rfloor + 1 \big)$ olduğunu ispatlayın. Büyük $\ell$ için hangi sınır daha iyidir?
:::

::: exercise exr:kkc-hamilton-path {level=3}
$n \ge 2$ olsun ve $\mathcal{F}$, $[n]$ üzerindeki, Hamilton yolu olan çizgelerin yukarı kümesi olsun. $K_n$'nin Hamilton yolları üzerindeki düzgün ölçünün $(2e/n)$-yayılmış olduğunu ispatlayın ve $p_c(\mathcal{F}) \le 32 e \big( \lfloor \log_2 (n - 1) \rfloor + 1 \big) / n$ olduğunu çıkarın.
:::

::: exercise exr:kkc-partite-matching {level=3}
$k \ge 2$ ve $n \ge 1$ olsun. $V_1, \dots, V_k$, her birinde $n$ nokta olan ayrık kümeler ve $X = V_1 \times \dots \times V_k$, her birinin her parçada tek bir noktası olan olanaklı ayrıtlar olsun. $\mathcal{F}$, mükemmel eşlemesi olan ayrıt kümelerinin yukarı kümesi olsun. $p_c(\mathcal{F}) \le 16 (e/n)^{k-1} \big( \lfloor \log_2 n \rfloor + 1 \big)$ olduğunu ispatlayın.
:::

::: exercise exr:kkc-epsilon {level=4}
$0 < \varepsilon \le 1$, $\mathcal{F}$ aşikâr olmayan bir yukarı küme ve $p = 16 \, \varepsilon^{-2} q(\mathcal{F}) \big( \lfloor \log_2 \ell \rfloor + 1 \big)$ olsun. $p \le 1$ olduğunda $\mu_p(\mathcal{F}) \ge 1 - \varepsilon$ olduğunu ispatlayın. @thm:kkc-park-pham teoreminin ispatında $\rho$'yu değiştirin.
:::

::: exercise exr:kkc-duality {level=4 source=frankston2021}
$\mathcal{F}$, zayıf $p$-küçük olmayan, aşikâr olmayan bir yukarı küme olsun. Minimal elemanlarının $(2p)$-yayılmış bir ölçü taşıdığını doğrusal programlama dualitesiyle ispatlayın. $\tau^*$, minimal elemanların $\tau$-yayılmış bir ölçü taşıdığı $\tau$'ların infimumu olsun. $q_f(\mathcal{F}) \le \tau^* \le 2 q_f(\mathcal{F})$ olduğunu çıkarın.
:::
