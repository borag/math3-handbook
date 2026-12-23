---
title: "İki taban için belirsizlik"
source: content/C6-signal-processing/09-sparse-representations/05-sprs-uncertainty.md
source_hash: "c5a1643b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Darbeler ve sinüzoitler $\mathbb{C}^m$'nin iki ortonormal tabanıdır. Donoho-Stark eşitsizliği (@thm:uncp-donoho-stark), sıfırdan farklı hiçbir vektörün ikisinde birden seyrek olmadığını söyler. İspat iki taban hakkında tek bir olgu kullanır: bir darbe ile bir sinüzoitin her çarpımı küçüktür. Demek ki eşevreliliği küçük olan herhangi iki taban için işler.

$u_1, \dots, u_m$ ve $v_1, \dots, v_m$, $\mathbb{K}^m$'nin ortonormal tabanları ve $(U \ V)$, $2m$ vektörün hepsinin sözlüğü olsun. Eşevreliliği $\mu = \max_{i,j} |\langle u_i, v_j \rangle|$'dir. $\sum_j |\langle u_i, v_j \rangle|^2 = \lVert u_i \rVert^2 = 1$ olduğundan $m$ terimden biri en az $\frac1m$'dir. Buradan şu çıkar:
$$ \frac{1}{\sqrt m} \le \mu \le 1 . $$ {#eq:sprs-two-bases-mu}

::: theorem thm:sprs-uncertainty (İki taban için belirsizlik) {lean="none: the uncertainty principle for two bases needs a Cauchy-Schwarz bound on the coefficients in both bases with the coherence, which has no short proof from Mathlib"}
$y \in \mathbb{K}^m$, $y \ne 0$ vektörünün $(u_i)$ tabanında $p$ tane, $(v_j)$ tabanında $q$ tane sıfırdan farklı katsayısı olsun. O zaman şunlar geçerlidir:
$$ p \, q \ge \frac{1}{\mu^2} \quad \text{ve} \quad p + q \ge \frac2\mu . $$ {#eq:sprs-uncertainty}
Bunun sonucu olarak $\operatorname{spark}(U \ V) \ge \frac2\mu$'dür ve sıfırdan farklı elemanlarının sayısı $\frac1\mu$'den az olan bir gösterim, biricik en seyrek gösterimdir.
:::

::: proof
$\alpha_i = \langle u_i, y \rangle$ ve $\beta_j = \langle v_j, y \rangle$ olsun; o zaman $y = \sum_j \beta_j v_j$ olur. Her $i$ için, sıfırdan farklı $q$ terim üzerinde Cauchy-Schwarz eşitsizliği şunu verir:
$$ |\alpha_i| = \Big| \sum_j \beta_j \langle u_i, v_j \rangle \Big| \le \mu \sum_j |\beta_j| \le \mu \sqrt q \, \Big( \sum_j |\beta_j|^2 \Big)^{1/2} = \mu \sqrt q \, \lVert y \rVert . $$ {#eq:sprs-uncertainty-step}
Kareleri, $\alpha_i \ne 0$ olan $p$ indis üzerinden topluyoruz. Sonuç $\lVert y \rVert^2 \le p \, \mu^2 q \, \lVert y \rVert^2$'dir, dolayısıyla $pq \ge \mu^{-2}$ olur. $p + q$ için sınır bundan çıkar (@exr:sprs-sum).

Şimdi $(\alpha, \beta) \ne 0$, $(U \ V)$'nin sıfır uzayında olsun; o zaman $U\alpha = -V\beta$ olur. Bu vektöre $y$ deyin. $y = 0$ olsaydı $\alpha = 0$ ve $\beta = 0$ olurdu, çünkü $U$'nun sütunları ve $V$'nin sütunları bağımsızdır. Demek ki $y \ne 0$'dır ve @eq:sprs-uncertainty gereğince $\lVert \alpha \rVert_0 + \lVert \beta \rVert_0 \ge \frac2\mu$ olur. Bu, spark için sınırdır ve @thm:sprs-uniqueness teoreminin 1. maddesi son iddiayı verir.
:::

Genel bir sözlük için @thm:sprs-uniqueness, $\frac12(1 + \frac1\mu)$'nün altında biriciklik verir. İki taban için sınır bunun yaklaşık iki katıdır: $\mathbb{R}^{64}$'teki darbeler ve kosinüslerle $\frac1\mu = 5.66$, sıfırdan farklı $3$ eleman yerine $5$ elemana izin verir.

::: example ex:sprs-comb (Bir tarak iki kez seyrektir)
$\mathbb{C}^m$'deki darbeleri ve $w_k(n) = \frac{1}{\sqrt m} e^{2\pi i kn/m}$ sinüzoitlerini alın. Bütün $\langle e_n, w_k \rangle$ çarpımlarının büyüklüğü $\frac{1}{\sqrt m}$'dir, dolayısıyla $\mu = \frac{1}{\sqrt m}$, @eq:sprs-two-bases-mu eşitsizliğinin izin verdiği en küçük değerdir. O zaman @eq:sprs-uncertainty, $pq \ge m$ der; bu yine Donoho-Stark eşitsizliğidir.

$m = 64$ olsun ve $y$, $8$'in $8$ katında $y(n) = \frac{1}{\sqrt 8}$, başka her yerde $0$ olan tarak olsun. Katsayıları şunlardır:
$$ \langle w_k, y \rangle = \frac{1}{8 \sqrt8} \sum_{l=0}^{7} e^{-2\pi i kl/8} , $$
bu, $8$, $k$'yi bölüyorsa $\frac{1}{\sqrt8}$, bölmüyorsa $0$'dır. Demek ki tarağın iki tabandaki katsayıları aynıdır (@fig:sprs-comb). Burada $p = q = 8$, $pq = 64$ ve $p + q = 16 = \frac2\mu$'dür. İki sınıra da ulaşılır.

Tarağın ayrıca, sıfırdan farklı $8 = \frac1\mu$ elemanı olan iki farklı gösterimi vardır: biri darbelerle, biri sinüzoitlerle. Demek ki “$\frac1\mu$'den az” koşulu, “en çok $\frac1\mu$” koşuluna zayıflatılamaz.
:::

::: figure fig:sprs-comb {fig=c6-sprs-comb width=0.95}
$\mathbb{C}^{64}$'te $8$ dişli tarak (solda) ve sinüzoitlerin tabanındaki katsayıları (sağda).
:::

Taraklar $\mathbb{Z}/m\mathbb{Z}$'nin alt gruplarından gelir ve asal bir $m$ için aşikâr olanlar dışında hiç yoktur (@prop:uncp-subgroups).

::: check chk:sprs-uncertainty
1. İki tabanın ortak bir vektörü olduğunda @thm:sprs-uncertainty ne söyler?
2. $\mathbb{C}^{100}$'ün bir vektörü $4$ sinüzoitin toplamıdır. Örneklerinden en az kaçı sıfırdan farklıdır?
3. İspatın hangi adımı $(v_j)$'nin ortonormal olduğunu kullanır?
:::
