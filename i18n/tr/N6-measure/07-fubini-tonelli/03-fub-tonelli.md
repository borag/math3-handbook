---
title: Tonelli teoremi
source: content/N6-measure/07-fubini-tonelli/03-fub-tonelli.md
source_hash: "23a28c23"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yüzeyin altındaki hacim, iki yönden de dilimlerle bulunabilir. @fig:fub-tonelli, birim kare üzerinde $f(x, y) = \frac12 + x^2 y$ fonksiyonunun altındaki cismi gösteriyor. Sabit bir $x$ için dilimin alanı
$$ A(x) = \int_0^1 \Big(\frac12 + x^2 y\Big) \, dy = \frac12 + \frac{x^2}{2} , $$
sabit bir $y$ için dilimin alanı ise $B(y) = \frac12 + \frac{y}{3}$'tür. İkisinin integrali de hacmi verir: $\int_0^1 A = \frac12 + \frac16 = \frac23$ ve $\int_0^1 B = \frac12 + \frac16 = \frac23$.

::: figure fig:fub-tonelli {fig=n6-fub-tonelli width=0.95}
Birim kare üzerinde $z = \frac12 + x^2 y$ yüzeyinin altındaki cisim. Solda: sabit $x$ için dilimler, alanları $A(x) = \frac12 + \frac{x^2}{2}$. Sağda: sabit $y$ için dilimler, alanları $B(y) = \frac12 + \frac{y}{3}$. $\int_0^1 A$ ve $\int_0^1 B$ integrallerinin ikisi de $\frac23$ olan hacmi verir.
:::

$f \ge 0$ olan bir fonksiyon ve σ-sonlu ölçüler için integrallerin sırası hiçbir zaman önemli değildir ve integrallenebilirlik koşulu gerekmez.

::: theorem thm:fub-tonelli (Tonelli teoremi)
$\mu$ ve $\nu$ σ-sonlu olsun ve $f : X \times Y \to [0, \infty]$ fonksiyonu $\mathcal{A} \otimes \mathcal{B}$-ölçülebilir olsun. O zaman $x \mapsto \int_Y f_x \, d\nu$ fonksiyonu $\mathcal{A}$-ölçülebilirdir, $y \mapsto \int_X f^y \, d\mu$ fonksiyonu $\mathcal{B}$-ölçülebilirdir ve $[0, \infty]$ içinde
$$ \int_{X \times Y} f \, d(\mu \otimes \nu) = \int_X \Big( \int_Y f(x, y) \, d\nu(y) \Big) d\mu(x) = \int_Y \Big( \int_X f(x, y) \, d\mu(x) \Big) d\nu(y) . $$ {#eq:fub-tonelli}
:::

::: proof
$f = \mathbf{1}_E$ için iç integraller $\nu(E_x)$ ve $\mu(E^y)$'dir ve @eq:fub-tonelli eşitliği @thm:fub-product-measure teoreminin kendisidir. @eq:fub-tonelli eşitliğinin iki tarafı da $f$'ye göre toplamsaldır ve $c \ge 0$ sabitleriyle çarpmaya uyar (@thm:lint-additive ve @def:lint-nonnegative tanımından sonraki kurallar). Bu yüzden eşitlik $f \ge 0$ olan basit fonksiyonlar için geçerlidir. Genel bir $f$ için, artarak $f$'ye yakınsayan basit $\varphi_n \ge 0$ fonksiyonlarını alın (@thm:mfn-simple-approx). Her $x$ için $\int \varphi_n(x, y) \, d\nu(y)$ integrali, @thm:mct-monotone gereğince $\int f(x, y) \, d\nu(y)$ integraline artarak yakınsar. Böylece limit $x$'e göre ölçülebilirdir (@thm:mfn-limits). Dış integral için ve @eq:fub-tonelli eşitliğinin sol tarafı için @thm:mct-monotone teoremini bir kez daha kullanın. Öbür sıra için ispat aynıdır.
:::

$\mathbb{N}$ üzerindeki sayma ölçüleri için Tonelli teoremi şunu söyler: $a_{mn} \ge 0$ terimli bir çift seri satırlara ya da sütunlara göre toplanabilir ve sonuç $[0, \infty]$ içinde aynıdır. @sec:fub-counterexamples kısmındaki Go testleri bunu $a_{mn} = 2^{-m} 3^{-n}$ ile kontrol eder.

::: example ex:fub-frullani
$0 < a < b$ için
$$ \int_0^\infty \frac{e^{-ax} - e^{-bx}}{x} \, dx = \ln \frac{b}{a} . $$
İntegrantın $x$'e göre temel fonksiyonlarla yazılabilen bir ters türevi yoktur, ama integrant ikinci bir değişkene göre bir integraldir: $\frac{e^{-ax} - e^{-bx}}{x} = \int_a^b e^{-xy} \, dy$. $e^{-xy}$ fonksiyonu $(0, \infty) \times [a, b]$ üzerinde sürekli ve pozitiftir, bu yüzden Tonelli teoremi sırayı değiştirir:
$$ \int_0^\infty \int_a^b e^{-xy} \, dy \, dx = \int_a^b \int_0^\infty e^{-xy} \, dx \, dy = \int_a^b \frac{dy}{y} = \ln \frac{b}{a} . $$
$a = 1$ ve $b = 2$ için değer $\ln 2 \approx 0.6931$'dir.
:::

::: check chk:fub-tonelli
1. $\int_0^1 \int_0^1 (x + y)^2 \, dx \, dy$ integralini her iki sırayla bulun.
2. $\int_0^1 \int_0^1 \frac{dx \, dy}{(x + y)^{3/2}}$ integralinin sonlu olduğunu göstermek için Tonelli teoremini kullanın.
3. @thm:fub-tonelli teoreminin ispatı neden $f \ge 0$ koşuluna ihtiyaç duyar?
:::
