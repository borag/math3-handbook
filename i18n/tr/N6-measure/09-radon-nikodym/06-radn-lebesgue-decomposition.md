---
title: Lebesgue ayrışımı
source: content/N6-measure/09-radon-nikodym/06-radn-lebesgue-decomposition.md
source_hash: "3d10d8a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ölçü $\mu$'ye göre mutlak sürekli olmak zorunda değildir, ona göre tekil olmak zorunda da değildir. $\mathbb{R}$ üzerindeki $\delta_0 + m$ ölçüsü $m$'ye göre ikisinden de değildir, ama mutlak sürekli bir parçayla tekil bir parçanın toplamıdır. Bu her zaman olur.

::: theorem thm:radn-lebesgue-decomposition (Lebesgue ayrışımı)
$\mu$ ve $\nu$, $(X, \mathcal{A})$ üzerinde σ-sonlu ölçüler olsun. Şunları sağlayan tek bir $\nu_a$ ölçüsü ve tek bir $\nu_s$ ölçüsü vardır:
$$ \nu = \nu_a + \nu_s , \qquad \nu_a \ll \mu , \qquad \nu_s \perp \mu . $$
:::

::: proof
$\rho = \mu + \nu$ olsun. Bu bir σ-sonlu ölçüdür. $\mu \ll \rho$ olduğundan @thm:radn-radon-nikodym bize $u = \frac{d\mu}{d\rho} \ge 0$ verir. $S = \{u = 0\}$ olsun ve $\nu_s(A) = \nu(A \cap S)$ ile $\nu_a(A) = \nu(A \setminus S)$ tanımlayalım. O zaman $\mu(S) = \int_S u \, d\rho = 0$ ve $\nu_s(X \setminus S) = 0$ olur, yani $\nu_s \perp \mu$. $\mu(A) = 0$ ise $\int_A u \, d\rho = 0$ olur, dolayısıyla $A$ üzerinde $\rho$-hemen her yerde $u = 0$ olur (@prop:lint-zero-ae). $A \setminus S$ üzerinde $u > 0$ olduğundan bu küme $\rho$-sıfırdır, dolayısıyla $\nu$-sıfırdır ve $\nu_a(A) = 0$ olur. Böylece $\nu_a \ll \mu$.

Teklik için $\nu = \lambda_a + \lambda_s$ bu türden başka bir toplam olsun ve $\mu(S') = 0$, $\lambda_s(X \setminus S') = 0$ olsun. $T = S \cup S'$ koyalım, böylece $\mu(T) = 0$ olur. Her $A \in \mathcal{A}$ için $\nu_a(A \cap T) = \lambda_a(A \cap T) = 0$ ve $\nu_s(A \setminus T) = \lambda_s(A \setminus T) = 0$ olur. Böylece $\nu_s(A) = \nu(A \cap T) = \lambda_s(A)$ ve $\nu_a(A) = \nu(A \setminus T) = \lambda_a(A)$ bulunur.
:::

$(\nu_a, \nu_s)$ çiftine, $\nu$'nün $\mu$'ye göre **Lebesgue ayrışımı** (Lebesgue decomposition) denir. @thm:radn-radon-nikodym gereğince bir $g \ge 0$ için $\nu_a = g \cdot \mu$ olur, dolayısıyla
$$ \nu(A) = \int_A g \, d\mu + \nu_s(A) . $$ {#eq:radn-lebesgue-decomposition}

Doğru üzerinde, $\mu = m$ alındığında, tekil kısım bir kez daha ayrışır. $\lambda \perp m$ olan ve her $x$ noktası için $\lambda(\{x\}) = 0$ olan bir $\lambda$ Borel ölçüsüne $\mathbb{R}$ üzerinde **tekil sürekli ölçü** (singular continuous measure) denir. Sınırlı kümelerde sonluysa dağılım fonksiyonu süreklidir. Cantor ölçüsü bunlardan biridir (@ex:radn-lebesgue-dirac-cantor).

::: proposition prop:radn-line-decomposition (Doğru üzerinde bir ölçünün üç parçası)
$\nu$, $\mathbb{R}$ üzerinde sınırlı kümelerde sonlu olan bir Borel ölçüsü olsun. O zaman $\nu = \nu_{ac} + \nu_{sc} + \nu_d$ olur. Burada $\nu_{ac} \ll m$, $\nu_{sc}$ tekil süreklidir ve sayılabilir $D = \{x : \nu(\{x\}) > 0\}$ kümesi için $\nu_d = \sum_{x \in D} \nu(\{x\}) \delta_x$ olur. Üç parça tektir.
:::

::: proof
$\nu([-k, k]) < \infty$ olduğundan $\nu$ ölçüsü σ-sonludur. $D \cap [-k, k]$ kümesinde kütlesi en az $\frac1j$ olan en çok $j \nu([-k, k])$ nokta vardır, dolayısıyla $D$ sayılabilirdir. $m$'ye göre $\nu = \nu_a + \nu_s$ Lebesgue ayrışımını alalım ve $\nu_{ac} = \nu_a$ koyalım. $\nu_a$ noktalara kütle vermediğinden $\nu_s$'nin atomları $\nu$'nün atomlarıdır. Böylece $\nu_d(A) = \nu_s(A \cap D)$ olur ve $\nu_{sc}(A) = \nu_s(A \setminus D)$ tekil süreklidir. Teklik için: $\nu_{sc} + \nu_d \perp m$ olduğundan @thm:radn-lebesgue-decomposition gereğince $\nu_{ac} = \nu_a$ olur ve $\nu_d$ noktaların kütleleriyle belirlenir.
:::

@fig:radn-decomposition, $[0, 1]$ üzerindeki bir olasılık ölçüsünün üç parçasını dağılım fonksiyonları aracılığıyla çizer. $F$'nin sıçramaları $\nu_d$'yi, Cantor merdiveni $\nu_{sc}$'yi, pürüzsüz kalan kısım ise $\nu_{ac}$'yi verir.

::: figure fig:radn-decomposition {fig=n6-radn-decomposition width=0.95}
$[0, 1]$ üzerinde $F(x) = 0.4 x^2 + 0.35 c(x) + 0.15 \cdot \mathbf{1}_{[0.5, 1]}(x) + 0.1 \cdot \mathbf{1}_{[0.8, 1]}(x)$ dağılım fonksiyonu ve üç parçası. Burada $c$ Cantor fonksiyonudur. Mutlak sürekli parçanın yoğunluğu $0.8 x$'tir. Tekil sürekli parça $0.35 \mu_c$'dir. Atomik parçanın kütleleri $0.5$ noktasında $0.15$, $0.8$ noktasında $0.1$'dir.
:::

::: check chk:radn-lebesgue-decomposition
1. $\nu = \delta_0 + \delta_1$ ölçüsünün $\mu = \delta_0 + m$'ye göre Lebesgue ayrışımını bulun.
2. @fig:radn-decomposition içindeki ölçü için $\nu_{ac}([0, \frac12])$, $\nu_{sc}([0, \frac12])$ ve $\nu_d([0, \frac12])$ değerlerini bulun.
3. Teoremin ispatında her $\rho$-sıfır küme neden aynı zamanda $\nu$-sıfırdır?
:::
