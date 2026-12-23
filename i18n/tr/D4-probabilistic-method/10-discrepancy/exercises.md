---
title: "Alıştırmalar"
source: content/D4-probabilistic-method/10-discrepancy/exercises.md
source_hash: "b084850b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dsc-subsets-four {level=1}
$\mathcal{S}$, $[4]$'ün boş olmayan 15 alt kümesinin sistemi olsun. $\operatorname{disc}(\mathcal{S}) = 2$ olduğunu gösterin. Sonra $[n]$'nin boş olmayan bütün alt kümelerinin sisteminin diskrepansının $\lceil n/2 \rceil$ olduğunu gösterin.
:::

::: exercise exr:dsc-set-sums {level=1}
$n = 6$ olsun; kümeler $S_1 = \{1, 2, 3\}$, $S_2 = \{2, 4, 6\}$, $S_3 = \{1, 4, 5\}$ ve $S_4 = \{3, 5, 6\}$, boyama $\chi = (1, -1, -1, 1, 1, -1)$ olsun. Dört $\chi(S_i)$ toplamını ve $\operatorname{disc}(\mathcal{S}, \chi)$'yi hesaplayın. Diskrepansı 1 olan bir boyama bulun ve diskrepansı 0 olan bir boyama bulunmadığını gösterin.
:::

::: exercise exr:dsc-sylvester-four {level=1}
$H_4$ Sylvester matrisini yazın ve $H_4^{\mathsf T} H_4 = 4 I$ olduğunu kontrol edin. @thm:dsc-hadamard-lower teoremindeki dört kümeyi bulun ve diskrepanslarının 2 olduğunu gösterin. Teorem hangi sınırı verir?
:::

::: exercise exr:dsc-progression-count {level=1}
$[5]$ içindeki aritmetik dizileri listeleyin ve 22 tane olduklarını kontrol edin. $[n]$'nin iki noktalı her kümesinin bir aritmetik dizi olduğunu, dolayısıyla $\mathcal{P}_n$'nin iki noktalı en az $n(n - 1)/2$ kümesi olduğunu gösterin.
:::

::: exercise exr:dsc-binary-numbers {level=1}
$h(0.1)$ ve $h(0.2)$'yi üç basamağa kadar hesaplayın ve $0.6 n - 1 > 0.469 n$ olan en küçük $n$'yi bulun. $\{-1, 1\}^{20}$'nin, verilen bir noktaya Hamming uzaklığı en çok 2 olan noktalarının sayısını, @prop:dsc-binomial-sum önermesinin $2^{20 h(0.1)}$ sınırıyla karşılaştırın.
:::

::: exercise exr:dsc-random-small-sets {level=2}
$\mathcal{S}$, her birinin en çok $s \ge 1$ noktası olan $m \ge 1$ kümeden oluşan bir sistem olsun. $\operatorname{disc}(\mathcal{S}) \le \sqrt{2 s \ln(2m)}$ olduğunu ispatlayın. Bu sınırı, her birinin en çok 100 noktası olan $m = 10^6$ küme için hesaplayın ve @thm:dsc-random teoreminin $n = 10^6$ nokta için sınırıyla karşılaştırın.
:::

::: exercise exr:dsc-binomial-lower {level=2}
$0 < \alpha < 1$ ve $k = \alpha n$ bir tam sayı olsun. Şunu ispatlayın:
$$ \binom{n}{k} \ge \frac{2^{h(\alpha) n}}{n + 1} . $$
$n$ ve $\alpha$ parametreli binom dağılımının en büyük değerini $k$'de aldığını gösterin. Bu, @prop:dsc-binomial-sum hakkında ne söyler?
:::

::: exercise exr:dsc-hadamard-weak {level=2}
@thm:dsc-hadamard-lower teoreminin ispatında, parite adımının yerine yalnızca $(s + x_1)^2 \ge 0$ eşitsizliğini kullanın. $\lvert \chi(S_i) \rvert \ge \sqrt{n - 1}/2$ olan bir küme bulunduğunu ve $n \ge 1$ için $\sqrt{n - 1}/2 \ge (\sqrt{n} - 1)/2$ olduğunu gösterin. $H_8$ Sylvester matrisi için, @thm:dsc-hadamard-lower teoreminden ve diskrepansın bir tam sayı olmasından hangi alt sınır çıkar?
:::

::: exercise exr:dsc-disc-lindisc {level=2}
$n \ge 1$ olmak üzere, yalnızca $S_1 = [n]$ kümesinden oluşan sistem için $\operatorname{disc}$, $\operatorname{herdisc}$ ve $\operatorname{lindisc}$'i bulun. @def:dsc-hereditary tanımından sonraki $\operatorname{disc} \le \operatorname{lindisc}$ ve $\operatorname{disc} \le \operatorname{herdisc}$ sınırlarının kesin eşitsizlik olabileceğini çıkarın. Ayrıca, boş olmayan bir kümesi olan her sistem için $\operatorname{lindisc}(\mathcal{S}) \ge 1$ olduğunu gösterin.
:::

::: exercise exr:dsc-lindisc-start {level=2}
$H = \operatorname{herdisc}(\mathcal{S})$ olsun ve $w$'nin bileşenleri $\{-1, -1/2, 0, 1/2, 1\}$'de olsun. Önce $w_j = \pm 1/2$ olan noktaların, sonra hâlâ 0'da olan noktaların bir boyamasıyla, $\lvert \sum_{j \in S_i} (x_j - w_j) \rvert \le 3H/2$ eşitsizliğini her $i$ için sağlayan bir $x \in \{-1, 1\}^n$ bulun.
:::

::: exercise exr:dsc-lean-choose {level=2 lean=true}
Lean 4'te, Mathlib ile, gerçek sayılar üzerinde $\binom{n}{k} \le n^k/k!$ ve doğal sayılar üzerinde $\binom{n}{k} \le n^k$ olduğunu ispatlayın. `Nat.choose_le_pow_div` ve `Nat.choose_le_pow` kullanın. Ayrıca $\sum_{i \le k} \binom{n}{i} \le \sum_{i \le k} n^i/i!$ olduğunu ispatlayın ve $\sum_{i \le 2} \binom{20}{i} = 211$ olduğunu kontrol edin.
:::

::: exercise exr:dsc-compute-walk {level=2 compute=true}
`examples/D4/discrepancy` içindeki programlarla, 200 nokta üzerinde 200 kümeden oluşan, geliş olasılığı $1/2$ olan rastgele bir sistem çekin. 20 rastgele boyamanın ve `Greedy` boyamasının diskrepansını hesaplayın. `Greedy`, sırayla her noktaya, küme toplamlarının kareleri toplamını daha küçük yapan rengi verir. Aynısını @alg:dsc-beck-fiala için ve $\gamma = 0.05$, $\delta = \sqrt{n}/2$, $\sqrt{n}$ ve $2 \sqrt{n}$ ile, her biri için beş tohumla, @alg:dsc-walk için yapın. Hangi boyama en iyisidir ve bunlar @thm:dsc-random ile karşılaştırıldığında nasıldır?
:::

::: exercise exr:dsc-box-count-r {level=3}
$r > 1$ olsun. @eq:dsc-box-condition koşulunu $\sum_i \mathbb{E}[\log_2 (1/w_i(B_i))] \le cn/r$ olarak değiştirin. En az $(1 - 1/r) \, 2^{(1 - c) n}$ boyama içeren bir kutu bulunduğunu ispatlayın. $r = 2$'nin @prop:dsc-box-count önermesini verdiğini kontrol edin.
:::

::: exercise exr:dsc-partial-fifth {level=3}
$n \ge 13$, $m \ge 1$ ve $\lambda \ge 2$ olsun ve $m \, e^{-\lambda^2/2} (\lambda^2/\ln 2 + 6) \le n/10$ sağlansın. $n$ nokta üzerinde $m$ kümeden oluşan bir sistemin, en az $n/5$ noktası boyalı olan ve her $i$ için $\lvert y(S_i) \rvert < \lambda \sqrt{n}$ eşitsizliğini sağlayan bir kısmi boyaması olduğunu ispatlayın. $h(0.2) < 0.722$ olduğunu kullanın.
:::

::: exercise exr:dsc-beck-fiala-lindisc {level=3}
Her nokta en çok $t \ge 1$ kümede olsun. @thm:dsc-beck-fiala teoreminin yüzen boyamasını, aktif kümeler için $x(S) = w(S)$ kuralıyla, $w \in [-1, 1]^n$'de başlatın. Her $S$ kümesi için $\lvert \sum_{j \in S} (x_j - w_j) \rvert < 2t$ olan bir $x$ boyamasında bittiğini ispatlayın. $\operatorname{lindisc}(\mathcal{S}) < 2t$ olduğunu çıkarın. Bunu, @thm:dsc-beck-fiala ve @thm:dsc-lindisc teoremlerinin birlikte verdiği sınırla karşılaştırın.
:::

::: exercise exr:dsc-intervals {level=3}
$\mathcal{S}$, $[n]$'nin aralıklarının sistemi olsun. $\operatorname{lindisc}(\mathcal{S}) \le 2$ olduğunu @thm:dsc-lindisc teoremini kullanmadan ispatlayın. $w \in [-1, 1]^n$ için $x_1, x_2, \dots$'yi sırayla, her $P_k = \sum_{j \le k} (x_j - w_j)$ toplamı $[-1, 1]$'de olacak biçimde seçin. Ayrıca $\operatorname{lindisc}(\mathcal{S}) \ge 1$ olduğunu gösteren bir $w$ vektörü bulun.
:::

::: exercise exr:dsc-six {level=4 source=spencer1985}
@exr:dsc-partial-fifth sonucunu, $m = n$ için @thm:dsc-spencer teoreminin turlarında, $j$ turunda alıştırmanın izin verdiği en küçük $\lambda_j \ge 2$ ile kullanın. Bütün büyük $n$'ler için, $n$ nokta üzerindeki $n$ kümenin diskrepansının $40 \sqrt{n}$'den küçük olduğunu gösterin.
:::

::: exercise exr:dsc-beck-fiala-matrix {level=4 source=beckfiala1981}
$A$, sütunları $\sum_i \lvert a_{ij} \rvert \le 1$ eşitsizliğini sağlayan bir gerçek $m \times n$ matris olsun. Her $w \in [-1, 1]^n$ için, $\lvert (A (x - w))_i \rvert < 2$ eşitsizliğini her $i$ için sağlayan bir $x \in \{-1, 1\}^n$ bulunduğunu ispatlayın. @thm:dsc-beck-fiala teoremini çıkarın.
:::
