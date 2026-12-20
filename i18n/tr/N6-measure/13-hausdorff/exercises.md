---
title: Alıştırmalar
source: content/N6-measure/13-hausdorff/exercises.md
source_hash: "6f0f6490"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:haus-middle-half {level=1}
Ortadaki yarısı çıkarılan Cantor kümesi, $x/4$ ve $x/4 + \frac34$ dönüşümlerinin çekicisidir. Benzerlik boyutunu ve Hausdorff boyutunu bulun.
:::

::: exercise exr:haus-finite {level=1}
$E$, bir metrik uzayda $k$ noktadan oluşan bir küme olsun. $\mathcal{H}^0(E)$, $s > 0$ için $\mathcal{H}^s(E)$ ve $\dim_H E$ değerlerini bulun.
:::

::: exercise exr:haus-delta-not-metric {level=1}
$\mathcal{H}^0_1$ dış ölçüsünün $\mathbb{R}$ üzerinde bir metrik dış ölçü olmadığını gösterin. $A = \{0\}$ ve $B = \{\frac12\}$ kümelerini kullanın.
:::

::: exercise exr:haus-heuristic {level=2}
$F$, $\mathbb{R}^n$ üzerinde oranları $r_i \in (0, 1)$ olan $f_1, \dots, f_q$ benzerliklerinin çekicisi olsun. $f_i(F)$ kümelerinin ayrık olduğunu ve bir $t$ için $0 < \mathcal{H}^t(F) < \infty$ olduğunu varsayın. $t$ sayısının benzerlik boyutu olduğunu gösterin.
:::

::: exercise exr:haus-even-digits {level=2}
$E$, her $a_k \in \{0, 2, 4, 6, 8\}$ olmak üzere $\sum_{k \ge 1} a_k 10^{-k}$ biçimindeki sayıların kümesi olsun. $E$ kümesinin kendine benzer olduğunu gösterin ve $\dim_H E$ değerini bulun.
:::

::: exercise exr:haus-carpet {level=2}
Birim kareyi kenarı $\frac13$ olan $9$ kareye bölün ve ortadaki açık kareyi çıkarın. Bunu kalan her karede tekrarlayın. Geriye kalan küme Sierpiński halısıdır. Hausdorff boyutunun $\log 8/\log 3$ olduğunu gösterin.
:::

::: exercise exr:haus-one-over-n {level=2}
$E = \{1/n : n \ge 1\}$ olsun. $\dim_H E = 0$ olduğunu ve $0 < \delta < 1$ için $\lfloor \delta^{-1/2} \rfloor \le N_\delta(E) \le 2 \delta^{-1/2} + 1$ eşitsizliğinin geçerli olduğunu gösterin. Buradan $\dim_B E = \frac12$ sonucunu çıkarın.
:::

::: exercise exr:haus-cantor-box {level=2}
$C$ Cantor kümesi için $2^k \le N_{3^{-k}}(C) \le 2^{k+1}$ olduğunu gösterin ve $\dim_B C = \log 2/\log 3$ sonucunu çıkarın.
:::

::: exercise exr:haus-unequal {level=2}
$F$, $\mathbb{R}$ üzerinde $x/2$ ve $x/4 + \frac34$ dönüşümlerinin çekicisi olsun. $\dim_H F = \log\frac{1 + \sqrt5}{2} / \log 2$ olduğunu gösterin.
:::

::: exercise exr:haus-graph {level=2}
$f : [0, 1] \to \mathbb{R}$, $L$ sabitiyle Lipschitz olsun ve $G = \{ (x, f(x)) : 0 \le x \le 1 \}$ olsun. $1 \le \mathcal{H}^1(G) \le \sqrt{1 + L^2}$ olduğunu gösterin. Buradan $\dim_H G = 1$ sonucunu çıkarın.
:::

::: exercise exr:haus-metric-converse {level=3}
$\mu^*$, $X$ metrik uzayında her kapalı kümenin ölçülebilir olduğu bir dış ölçü olsun. $\mu^*$ dış ölçüsünün bir metrik dış ölçü olduğunu gösterin.
:::

::: exercise exr:haus-content {level=3}
$\mathcal{H}^s_\infty(E)$, çaplar üzerinde hiçbir sınır olmaksızın $E$ kümesinin bütün sayılabilir örtüleri üzerinden $\sum_j (\operatorname{diam} U_j)^s$ toplamlarının infimumu olsun. Ancak ve ancak $\mathcal{H}^s_\infty(E) = 0$ ise $\mathcal{H}^s(E) = 0$ olduğunu gösterin.
:::

::: exercise exr:haus-hausdorff {level=4 source=hausdorff1918}
Hausdorff'un makalesi [@hausdorff1918], Cantor kümesinin $s = \log 2/\log 3$ mertebesinde pozitif ve sonlu bir ölçüsü olduğunu gösterdi. $\mathcal{H}^s(C) = 1$ olduğunu şöyle ispatlayın.

1. $k$ üzerinden tümevarımla, $C_k$ kümesinin aralıklarının uç noktaları $x \le y$ için $c(y) - c(x) \le (y - x)^s$ olduğunu gösterin. $x \le \frac13$ ve $y \ge \frac23$ için $u = \frac13 - x$ ve $v = y - \frac23$ alın; $t^s$ fonksiyonunun içbükey olduğunu ve $2^{1/s} = 3$ eşitliğini kullanın.
2. Bunu $0 \le x \le y \le 1$ olan bütün $x, y$ için genişletin ve @thm:haus-mass-distribution ile bitirin.
:::

::: exercise exr:haus-hutchinson {level=4 source=hutchinson1981}
Hutchinson'un makalesi [@hutchinson1981], açık küme koşulu altında @thm:haus-self-similar teoreminin 2. maddesini ispatladı. Koşulun gerekli olduğunu gösterin: $\mathbb{R}$ üzerinde $x/2$, $x/2 + \frac14$ ve $x/2 + \frac12$ dönüşümleri için benzerlik boyutu $s$ değerini, çekiciyi ve onun boyutunu bulun. Sonra açık küme koşulunun sağlanmadığını doğrudan gösterin.
:::

::: exercise exr:haus-compute {level=2 compute=true}
@alg:haus-box-count ile $x/2$ ve $x/4 + \frac34$ dönüşümleri için $10^6$ noktayla kaos oyununu oynayın ve $\delta = 2^{-k}$, $k = 4, \dots, 14$ için eğimi uydurun. Sonucu @exr:haus-unequal ile karşılaştırın. $N_\delta$ sayıları hangi sayılardır?
:::

::: exercise exr:haus-lean {level=2 lean=true}
Lean ve Mathlib ile $\mathbb{R}$ içindeki rasyonel sayılar kümesinin Hausdorff boyutunun $0$ olduğunu ispatlayın: `dimH (Set.range ((↑) : ℚ → ℝ)) = 0`. `Set.Countable.dimH_zero` teoremini kullanın.
:::
