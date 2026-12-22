---
title: Metrik dış ölçüler
source: content/N6-measure/13-hausdorff/02-haus-metric-outer.md
source_hash: "26e90d42"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bundan sonra $(X, d)$ bir metrik uzaydır. Boş olmayan bir $U \subseteq X$ kümesinin [[set-diameter|çapı]] $\operatorname{diam} U = \sup\{ d(x, y) : x, y \in U \}$ ile verilir ve $\operatorname{diam} \varnothing = 0$ olur. Boş olmayan iki kümenin uzaklığı $\operatorname{dist}(A, B) = \inf\{ d(a, b) : a \in A, b \in B \}$ ile tanımlanır ve $\operatorname{dist}(x, B) = \operatorname{dist}(\{x\}, B)$ olur.

Bölüm 3, Lebesgue ölçüsünü iki adımda kurdu: önce bütün alt kümeler üzerinde bir dış ölçü (@def:omeas-outer-measure), sonra Carathéodory testi (@def:omeas-caratheodory). Aynısını @sec:haus-thin kısmındaki toplamlar için yaparız. Bir metrik uzaydaki kümelerin ölçüsü, Borel kümeleri bu testi geçmedikçe işe yaramaz. Aşağıdaki özellik bunun gerçekleşmesini sağlar.

::: definition def:haus-metric-outer (Metrik dış ölçü)
Bir $X$ metrik uzayı üzerindeki bir $\mu^*$ dış ölçüsü, $\operatorname{dist}(A, B) > 0$ olan boş olmayan her $A, B \subseteq X$ için $\mu^*(A \cup B) = \mu^*(A) + \mu^*(B)$ koşulunu sağlıyorsa bu dış ölçüye **metrik dış ölçü** (metric outer measure) denir.
:::

Sayma ölçüsü bir metrik dış ölçüdür, çünkü bütün ayrık kümeler üzerinde toplamsaldır. En az iki noktalı bir $X$ kümesi üzerinde, boş olmayan $E$ için $\mu^*(E) = 1$ ve $\mu^*(\varnothing) = 0$ olsun. Bu bir dış ölçüdür ama metrik değildir: $a \ne b$ olan iki nokta için $\mu^*(\{a, b\}) = 1 \ne 2$ olur. $\{a, b\}$ test kümesiyle, $a \in A$ ve $b \notin A$ olan hiçbir $A$ kümesi Carathéodory testini geçemez. Yani yalnızca $\varnothing$ ve $X$ ölçülebilirdir.

::: theorem thm:haus-metric-borel (Carathéodory)
$\mu^*$, bir $X$ metrik uzayı üzerinde bir metrik dış ölçü olsun. O zaman $X$'in her Borel kümesi $\mu^*$-ölçülebilirdir ve $\mu^*$, Borel kümeleri üzerinde bir ölçüdür.
:::

::: proof
@thm:omeas-caratheodory gereğince ölçülebilir kümeler bir σ-cebir oluşturur ve $\mu^*$ bu σ-cebir üzerinde bir ölçüdür. Bu yüzden her kapalı $A$ kümesinin ölçülebilir olduğunu göstermek yeterlidir. @fig:omeas-split içindeki gibi, $\mu^*(E) < \infty$ olan bir $E$ test kümesi alın. $E_k = \{ x \in E : \operatorname{dist}(x, A) \ge 1/k \}$ olsun. Bu kümenin $E \cap A$ kümesine uzaklığı en az $1/k$'dır, dolayısıyla
$$ \mu^*(E \cap A) + \mu^*(E_k) = \mu^*\big( (E \cap A) \cup E_k \big) \le \mu^*(E) . $$
Geriye $\mu^*(E_k) \to \mu^*(E \setminus A)$ olduğunu göstermek kalır. $A$ kapalı olduğundan $x \notin A$ için $\operatorname{dist}(x, A) > 0$ olur. Bu yüzden $R_j = \{ x \in E \setminus A : \frac{1}{j+1} \le \operatorname{dist}(x, A) < \frac1j \}$ halkalarıyla $E \setminus A = E_k \cup \bigcup_{j \ge k} R_j$ yazılır. $j \ge i + 2$, $x \in R_i$ ve $y \in R_j$ ise $d(x, y) \ge \operatorname{dist}(x, A) - \operatorname{dist}(y, A) \ge \frac{1}{i+1} - \frac{1}{i+2} > 0$ olur. Böylece çift indisli halkalar birbirinden pozitif uzaklıktadır ve $\sum_{i \le N} \mu^*(R_{2i}) = \mu^*(\bigcup_{i \le N} R_{2i}) \le \mu^*(E)$ elde edilir. Aynısı tek sayı olan indisler için de geçerlidir, dolayısıyla $\sum_j \mu^*(R_j) \le 2 \mu^*(E) < \infty$ olur. Sonra $\mu^*(E \setminus A) \le \mu^*(E_k) + \sum_{j \ge k} \mu^*(R_j)$ olur ve kuyruk $0$'a yakınsar.
:::

Bu, yalnızca uzaklıkları kullanan @exr:omeas-metric-outer alıştırmasının ispatıdır. @exr:haus-metric-converse alıştırması karşıtını ispatlar: bütün kapalı kümeler ölçülebilirse $\mu^*$ metriktir.

::: check chk:haus-metric-outer
1. $\mathbb{R}^2$ içindeki birim karenin çapını ve $\mathbb{R}$ içinde $[0, 1]$ ile $[2, 3]$ arasındaki uzaklığı bulun.
2. $(0, 1)$ ve $(1, 2)$ kümeleri ayrıktır. @def:haus-metric-outer bunlar hakkında bir şey söyler mi?
3. @thm:haus-metric-borel ispatı $A$'nın kapalı olduğunu nerede kullanır?
:::
