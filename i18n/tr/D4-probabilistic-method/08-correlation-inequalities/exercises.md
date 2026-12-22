---
title: "Alıştırmalar"
source: content/D4-probabilistic-method/08-correlation-inequalities/exercises.md
source_hash: "a9bd5b09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:corr-list-upsets {level=1}
$\mathcal{P}([2])$'nin yukarı kümelerini listeleyin. Bunların hangileri aynı zamanda aşağı kümedir?
:::

::: exercise exr:corr-harris-g3 {level=1}
$G(3, p)$'de $A$, çizgenin en az bir ayrıtı olması, $B$ ise en az iki ayrıtı olması olayı olsun. $\mathbb{P}_p(A)$, $\mathbb{P}_p(B)$ ve $\mathbb{P}_p(A \cap B)$'yi bulun ve @thm:corr-harris teoremini kontrol edin. Fark hangi $p$ için $0$'dır?
:::

::: exercise exr:corr-daykin-check {level=1}
@eq:corr-daykin eşitsizliğini $\mathcal{A} = \{\{1\}, \{2\}\}$ ve $\mathcal{B} = \{\{1\}, [2]\}$ için kontrol edin. @eq:corr-daykin eşitsizliğinde eşitlik sağlanan, boş olmayan iki aile bulun.
:::

::: exercise exr:corr-tree-edges {level=1}
$K_4$ tam çizgesinin $16$ kapsayan ağacı vardır. $T$, bunların arasından düzgün dağılımla seçilen biri olsun. Bir $e$ ayrıtı için $\mathbb{P}(e \in T)$'yi bulun. Ortak köşesi olan iki ayrıt için ve ayrık iki ayrıt için $\mathbb{P}(e \in T, \, f \in T)$'yi bulun ve @prop:corr-spanning-tree ile karşılaştırın.
:::

::: exercise exr:corr-conditioning {level=2}
$[n]$ üzerindeki çizgelerin özellikleri olarak $Q$ artan, $R$ azalan ve $\mathbb{P}_p(R) > 0$ olsun. $\mathbb{P}_p(Q \mid R) \le \mathbb{P}_p(Q)$ olduğunu gösterin. Düzlemsel bir $G(n, p)$'nin bağlantılı olmasının, en çok $G(n, p)$'nin kendisinin bağlantılı olması kadar olası olduğu sonucunu çıkarın.
:::

::: exercise exr:corr-product-mixed {level=2}
$k, l \ge 1$ ile $\mathcal{U}_1, \dots, \mathcal{U}_k$, $[n]$'nin alt kümelerinden oluşan yukarı kümeler, $\mathcal{D}_1, \dots, \mathcal{D}_l$ de aşağı kümeler olsun. $\mathcal{I}$, $k + l$ ailenin hepsinin kesişimi olsun. $\mu_p(\mathcal{I}) \le \mu_p(\bigcap_i \mathcal{U}_i) \, \mu_p(\bigcap_j \mathcal{D}_j)$ olduğunu ve $\mu_p(\mathcal{I}) \le \prod_i \mu_p(\mathcal{U}_i) \prod_j \mu_p(\mathcal{D}_j)$ eşitsizliğinin bozulabileceğini gösterin.
:::

::: exercise exr:corr-daykin-downsets {level=2}
$\mathcal{A}$ ve $\mathcal{B}$, $[n]$'nin alt kümelerinden oluşan aşağı kümeler olsun. $\mathcal{A} \wedge \mathcal{B} = \mathcal{A} \cap \mathcal{B}$ olduğunu gösterin ve @cor:corr-daykin sonucundan $|\mathcal{A}| \, |\mathcal{B}| \le 2^n \, |\mathcal{A} \cap \mathcal{B}|$ eşitsizliğini çıkarın.
:::

::: exercise exr:corr-product-lsm {level=2}
$\mu$, $\mathcal{P}([n])$ üzerinde, her $S$ için $\mu(S) > 0$ olan ve @eq:corr-lsm eşitsizliğinde bütün $S, T$ için eşitlik sağlanan bir olasılık ölçüsü olsun. Her $p_i$'si $(0, 1)$'de olan bir $p$ için $\mu = \mu_p$ olduğunu gösterin.
:::

::: exercise exr:corr-holley-monotone {level=2}
Her $i$ için $p_i \le q_i$ olan $p, q \in [0, 1]^n$ alın. $\mu_1 = \mu_p$ ve $\mu_2 = \mu_q$'nun @eq:corr-holley koşulunu sağladığını gösterin ve her $\mathcal{U}$ yukarı kümesi için $\mu_p(\mathcal{U}) \le \mu_q(\mathcal{U})$ olduğu sonucunu çıkarın.
:::

::: exercise exr:corr-bk-example {level=2}
$n = 3$ olsun; $\mathcal{A}$, $\{1, 2\}$ ile kesişen kümelerin, $\mathcal{B}$ ise $\{2, 3\}$ ile kesişen kümelerin ailesi olsun. $\mathcal{A} \square \mathcal{B}$'yi bulun. $p_1 = p_2 = p_3 = p$ ile $\mu_p(\mathcal{A} \square \mathcal{B})$'yi $\mu_p(\mathcal{A}) \, \mu_p(\mathcal{B})$ ve $\mu_p(\mathcal{A} \cap \mathcal{B})$ ile karşılaştırın.
:::

::: exercise exr:corr-compute {level=2 compute=true}
$n = 2, \dots, 12$ için, $\mathcal{P}([n])$ üzerinde $100$ rastgele artan fonksiyon çifti ve her çift için rastgele bir çarpım ölçüsü çekin. Her $\mathbb{E}[fg] - \mathbb{E}[f] \, \mathbb{E}[g]$ farkını @alg:corr-exact-mean ile hesaplayın ve en küçüğünü ve en büyüğünü bildirin. Sonra $n \le 6$ için rastgele log-süpermodüler ölçülerde @thm:corr-four-functions teoremini @alg:corr-check-four ile kontrol edin.
:::

::: exercise exr:corr-lean {level=2 lean=true}
Lean'de Mathlib ile ifade edin ve ispatlayın: `Finset (Fin n)`'nin iki $\mathcal{A}, \mathcal{B}$ aşağı kümesi için `#𝒜 * #ℬ ≤ 2 ^ n * #(𝒜 ∩ ℬ)`. `IsLowerSet.le_card_inter_finset` kullanın.
:::

::: exercise exr:corr-harris-chains {level=3}
$m \ge 1$ olsun ve $X_1, \dots, X_n$, değerleri $\{0, 1, \dots, m\}$'de olan bağımsız rastgele değişkenler olsun. $f, g \colon \{0, \dots, m\}^n \to \mathbb{R}$ her koordinatta artan olsun. $\mathbb{E}[f(X) g(X)] \ge \mathbb{E}[f(X)] \, \mathbb{E}[g(X)]$ olduğunu, @thm:corr-harris teoreminin ispatındaki gibi, $n$ üzerinde tümevarımla ispatlayın.
:::

::: exercise exr:corr-four-sublattice {level=3}
$\mathcal{L} \subseteq \mathcal{P}([n])$ birleşimler ve kesişimler altında kapalı olsun. $\alpha, \beta, \gamma, \delta \colon \mathcal{L} \to [0, \infty)$, bütün $S, T \in \mathcal{L}$ için @eq:corr-four-hyp eşitsizliğini sağlasın. Bütün $\mathcal{A}, \mathcal{B} \subseteq \mathcal{L}$ için @eq:corr-four eşitsizliğinin geçerli olduğunu gösterin. $\mathcal{L}$ üzerindeki log-süpermodüler bir ölçü için FKG eşitsizliğini çıkarın.
:::

::: exercise exr:corr-holley-to-fkg {level=3}
$\mu$, $\mathcal{P}([n])$ üzerinde log-süpermodüler bir olasılık ölçüsü olsun; $f, g$ artan, $g \ge 0$ ve $\mathbb{E}[g] > 0$ olsun. @thm:corr-holley teoremini $\mu_1 = \mu$ ve $\mu_2 = \mu g / \mathbb{E}[g]$'ye uygulayın ve @thm:corr-fkg teoremini çıkarın.
:::

::: exercise exr:corr-kleitman-sharp {level=3}
$n \ge 1$ ve $k > n$ olsun. $[n]$'nin alt kümelerinden oluşan $k$ kesişen ailenin birleşiminin en büyük büyüklüğünü bulun.
:::

::: exercise exr:corr-fkg-paper {level=4 source=fortuin1971}
Fortuin, Kasteleyn ve Ginibre'nin makalesini okuyun. Eşitsizliği sonlu bir dağılmalı kafes üzerinde ifade ederler. Bu biçimi @exr:corr-four-sublattice alıştırmasından ve Birkhoff teoreminden ispatlayın: her sonlu dağılmalı kafes, birleşimler ve kesişimler altında kapalı bir küme ailesine izomorftur.
:::

::: exercise exr:corr-ahlswede-paper {level=4 source=ahlswede1978}
Ahlswede ve Daykin'in makalesini okuyun ve oradaki ispatı @thm:corr-four-functions teoreminin ispatıyla karşılaştırın. Sonra $\mathcal{A}$, $[n]$'nin alt kümelerinden oluşan bir aile, $\mathcal{A} - \mathcal{A}$ da $S, T \in \mathcal{A}$ olan $S \setminus T$ kümelerinin ailesi olsun. $|\mathcal{A} - \mathcal{A}| \ge |\mathcal{A}|$ olduğunu ispatlayın.
:::
