---
title: Alıştırmalar
source: content/N6-measure/09-radon-nikodym/exercises.md
source_hash: "843e2f37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:radn-hahn-line {level=1}
$[0, 3]$ üzerinde $\nu = f \cdot m$ olsun ve $f(x) = x - 1$ alın. $\nu$ için bir Hahn ayrışımı ile $\nu^+([0, 3])$, $\nu^-([0, 3])$ ve $|\nu|([0, 3])$ kütlelerini bulun.
:::

::: exercise exr:radn-dirac-lebesgue {level=1}
$\mathcal{B}(\mathbb{R})$ üzerinde $\delta_0 \ll m$ midir? $m \ll \delta_0$ midir? $\delta_0$ ve $m$ karşılıklı tekil midir?
:::

::: exercise exr:radn-twice {level=1}
$\mu$ σ-sonlu olsun. $\frac{d(2\mu)}{d\mu}$ ve $\frac{d\mu}{d(2\mu)}$ türevlerini bulun.
:::

::: exercise exr:radn-variation-sup {level=2}
$\nu$ işaretli bir ölçü olsun. $|\nu|(A)$ değerinin, $A$'nın ölçülebilir $A_1, \dots, A_k$ kümelerine bölüntüleri üzerinden alınan $\sum_{i=1}^{k} |\nu(A_i)|$ toplamlarının en büyük değeri olduğunu gösterin. $\nu = f \cdot \mu$ için bu en büyük değerin $\int_A |f| \, d\mu$ olduğunu çıkarın.
:::

::: exercise exr:radn-chain-three {level=2}
$(0, \infty)$ üzerinde $\mu = m$, $\nu(A) = \int_A e^{-x} \, dx$ ve $\lambda(A) = \int_A x e^{-x} \, dx$ olsun. @prop:radn-chain-rule önermesini kullanarak $\frac{d\lambda}{d\nu}$ türevini bulun. Sonra $\frac{d\mu}{d\nu} = 1 / \frac{d\nu}{d\mu}$ olduğunu gösterin.
:::

::: exercise exr:radn-dirac-plus-lebesgue {level=2}
$\delta_0 + m$ ölçüsünün $m$'ye göre Lebesgue ayrışımını bulun. Sonra $m \ll \delta_0 + m$ olduğunu gösterin ve $\frac{dm}{d(\delta_0 + m)}$ türevini bulun.
:::

::: exercise exr:radn-partition {level=2}
$\Omega = \{1, \dots, 6\}$ kümesi düzgün olasılıkla verilsin, $f(\omega) = \omega^2$ olsun ve $\mathcal{G}$, $\{1, 2, 3\}$ ile $\{4, 5, 6\}$ kümelerinin ürettiği σ-cebir olsun. $\mathbb{E}[f \mid \mathcal{G}]$ değerini bulun ve @prop:radn-tower önermesini $\mathcal{H} = \{\emptyset, \Omega\}$ için kontrol edin.
:::

::: exercise exr:radn-hahn-proof {level=3}
@thm:radn-hahn ispatının kanıtsız kabul ettiği adımı ispatlayın: işaretli bir ölçü sınırlıdır. $\sup_A \nu(A) = \infty$ olduğunu varsayın ve $|\nu(D_k)| \ge 1$ koşulunu sağlayan ayrık $D_1, D_2, \dots$ kümelerini kurun.
:::

::: exercise exr:radn-jordan-proof {level=3}
@thm:radn-jordan içindeki teklik ifadesini ispatlayın: $\lambda_1 \perp \lambda_2$ olan sonlu $\lambda_1$ ve $\lambda_2$ ölçüleriyle $\nu = \lambda_1 - \lambda_2$ ise $\lambda_1 = \nu^+$ ve $\lambda_2 = \nu^-$ olur.
:::

::: exercise exr:radn-rn-proof {level=3}
@thm:radn-radon-nikodym ispatını tamamlayın. İki türevin $\mu$-hemen her yerde eşit olduğunu gösterin ve $\nu \ll \mu$ işaretli ölçüsü durumunu ispatlayın.
:::

::: exercise exr:radn-epsilon-delta-proof {level=3}
@thm:radn-epsilon-delta teoremini ispatlayın. Sonra teoremin $(0, 1)$ üzerinde $\nu(A) = \int_A \frac{dx}{x}$ ölçüsü için geçerli olmadığını gösterin ve ispatın hangi adımının bozulduğunu söyleyin.
:::

::: exercise exr:radn-radon1913 {level=4 source=radon1913}
Radon'un makalesi [@radon1913], $\mathbb{R}^n$ üzerinde mutlak sürekli bir küme fonksiyonunun yoğunluğu olduğunu ispatladı. $\nu$, $[0, 1]$ üzerinde sonlu bir Borel ölçüsü olsun ve $K > 0$ alın. Şunu gösterin: ancak ve ancak $0 \le g \le K$ olan bir $g$ ile $\nu = g \cdot m$ ise $[0, 1]$ içindeki her $I$ aralığı için $\nu(I) \le K m(I)$ olur.
:::

::: exercise exr:radn-nikodym1930 {level=4 source=nikodym1930}
Nikodym [@nikodym1930] teoremi soyut ölçü uzayları için ispatladı. $\mu$ sonlu bir ölçü olsun ve $\nu \ll \mu$, genel olarak σ-sonlu olmayan herhangi bir ölçü olsun. Ölçülebilir bir $g : X \to [0, \infty]$ için $\nu = g \cdot \mu$ olduğunu gösterin. $\nu$'nün σ-sonlu olduğu kümeleri kullanın.
:::

::: exercise exr:radn-compute {level=2 compute=true}
@alg:radn-dyadic algoritmasını uygulayan Go paketi `radon` ile $[0, 1]$ üzerinde $\mu = m$ alın ve $n = 4$, $8$, $16$ ve $24$ düzeylerinde oranları bulun.

1. $F(x) = x^2$ olan $\nu$ için, $x = 0.3$ ve $x = 0.5$ noktalarında. Hangi limitleri beklersiniz?
2. $F = c$ olan Cantor ölçüsü için, $x = 0.5$ ve $x = \frac14$ noktalarında.
:::

::: exercise exr:radn-lean {level=2 lean=true}
Mathlib ile Lean'de `μ : Measure α` olsun. `MeasureTheory.withDensity_one` ile `μ.withDensity 1 = μ` olduğunu ve $2$ sabit yoğunluklu ölçünün `2 • μ` olduğunu ispatlayın.
:::
