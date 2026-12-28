---
title: Normal ve normal olmayan matrisler
source: content/C3-numerical-linear-algebra/06-eigenvalue-perturbation/03-ept-normality.md
source_hash: "d26e7ddd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir matris, $A^{*} A = A A^{*}$ ise ya da buna denk olarak özvektörlerden oluşan bir ortonormal tabanı varsa [[normal-operator|normal]] matristir. Bu kısım, bir matrisin normal olmaktan ne kadar uzak olduğunu ölçer.

## Bauer-Fike teoremi

A2, Bauer-Fike teoremini ispatladı (@prop:man-bauer-fike). $A = V \Lambda V^{-1}$ ise $A + E$ matrisinin her $\mu$ özdeğeri şunu sağlar:
$$ \min_i \lvert \mu - \lambda_i \rvert \le \kappa(V) \lVert E \rVert . $$ {#eq:ept-bauer-fike}
Normal bir matris için $V$ üniter olabilir ve $A + E$ matrisinin her özdeğeri, $A$ matrisinin bir özdeğerine en çok $\lVert E \rVert$ uzaklıktadır. Hiçbir sınır bundan daha iyi olamaz, çünkü $E = \varepsilon I$ her özdeğeri $\varepsilon$ kadar kaydırır.

@fig:ept-bauer-fike içindeki resimde, $V$ matrisinin sütunları birim vektör olduğunda, $A + E$ matrisinin özdeğerleri 1, 2 ve 3 noktalarına $0.165$ içinde kalır ve disklerin epey içindedir.

::: figure fig:ept-bauer-fike {fig=c3-ept-bauer-fike width=0.9}
Satırları $(1, 1, 0)$, $(0, 2, 1)$ ve $(0, 0, 3)$ olan $A$ matrisi, $\kappa(V) = 3.78$ ve özdeğerleri (siyah). Gri noktalar, $\lVert E \rVert = 0.1$ olan 200 rastgele karmaşık $E$ için $A + E$ matrisinin özdeğerleridir. Bunlar, yarıçapı $0.378$ olan Bauer-Fike disklerinin (kesikli) içindedir. Renkli çemberler, bir $E_0$ için $V^{-1} (A + E_0) V$ matrisinin Gershgorin diskleridir. Yarıçapları $0.066$, $0.164$ ve $0.205$ olup her biri $A + E_0$ matrisinin bir özdeğerini içerir.
:::

Gershgorin teoremini (@thm:man-gershgorin) $V^{-1} (A + E) V = \Lambda + V^{-1} E V$ matrisine uygulamak, merkezleri $\lambda_i$ değerlerinin yakınında olan diskler verir. Bu diskler ayrık olduğunda her biri tek bir özdeğer içerir, dolayısıyla özdeğerler birebir eşleştirilebilir (@exr:ept-gershgorin).

## Normallikten sapma

Schur teoremi (@thm:spec-schur) gereğince her $A$ matrisinin $A = Q (D + N) Q^{*}$ biçiminde bir ayrışımı vardır. Burada $Q$ üniter, $D$ köşegen, $N$ ise kesin üst üçgen matristir. $A$ ancak ve ancak $N = 0$ ise normaldir.

::: definition def:ept-departure (Normallikten sapma)
$A$ matrisinin **normallikten sapma**sı (departure from normality) $\operatorname{dep}(A) = \lVert N \rVert_F$ sayısıdır. Burada $A = Q (D + N) Q^{*}$ bir Schur biçimidir.
:::

::: lean def:ept-departure
:::

Frobenius normu üniter değişmezdir ve $D$ ile $N$ matrislerinin sıfırdan farklı elemanları farklı yerlerdedir. Bu yüzden $\lVert A \rVert_F^{2} = \lVert D \rVert_F^{2} + \lVert N \rVert_F^{2}$ olur. Buradan şu eşitlik bulunur:
$$ \operatorname{dep}(A)^{2} = \lVert A \rVert_F^{2} - \sum_{i = 1}^{n} \lvert \lambda_i \rvert^{2} , $$ {#eq:ept-dep}
Bu ifade Schur biçimine bağlı değildir. Satırları $(1, c)$ ve $(0, 2)$ olan matris için sonuç $\lvert c \rvert$, $J_n$ için $\sqrt{n - 1}$ olur.

::: theorem thm:ept-henrici (Henrici) {lean="none: the bound compares the eigenvalues of A + E with those of A through a Schur form and the inverse of a triangular matrix with a nilpotent part, and Mathlib has no such perturbation bound"}
$A = Q (D + N) Q^{*}$ bir Schur biçimi olsun. $\nu \ge \lVert N \rVert$ olsun (örneğin $\nu = \operatorname{dep}(A)$) ve $\theta$ şöyle tanımlansın:
$$ \theta = \lVert E \rVert \sum_{k = 0}^{n - 1} \nu^{k} . $$
$A + E$ matrisinin her $\mu$ özdeğeri $\min_i \lvert \mu - \lambda_i \rvert \le \max(\theta, \theta^{1/n})$ eşitsizliğini sağlar. $A$ normal ise $\min_i \lvert \mu - \lambda_i \rvert \le \lVert E \rVert$ olur.
:::

::: proof
$\delta = \min_i \lvert \mu - \lambda_i \rvert > 0$ olsun. $\mu I - A - E = (\mu I - A) \bigl( I - (\mu I - A)^{-1} E \bigr)$ matrisi tekil olduğundan $1 \le \lVert (\mu I - A)^{-1} \rVert \lVert E \rVert$ olur.

$D_\mu = \mu I - D$ yazalım. Burada $\lVert D_\mu^{-1} \rVert = 1 / \delta$ olur. Bu durumda $\mu I - A = Q D_\mu (I - D_\mu^{-1} N) Q^{*}$ ve $D_\mu^{-1} N$ nilpotent olduğundan Neumann serisi biter:
$$ (\mu I - A)^{-1} = Q \Bigl( \sum_{k = 0}^{n - 1} (D_\mu^{-1} N)^{k} \Bigr) D_\mu^{-1} Q^{*} . $$ {#eq:ept-henrici-series}
Normları alınca $\lVert (\mu I - A)^{-1} \rVert \le \sum_{k = 0}^{n - 1} \nu^{k} / \delta^{k + 1}$ elde edilir. Bu nedenle şu eşitsizlik geçerlidir:
$$ 1 \le \lVert E \rVert \sum_{k = 0}^{n - 1} \frac{\nu^{k}}{\delta^{k + 1}} . $$
$\delta \ge 1$ ise her $\delta^{k + 1} \ge \delta$ olduğundan $1 \le \theta / \delta$ ve $\delta \le \theta$ bulunur. $\delta < 1$ ise her $\delta^{k + 1} \ge \delta^{n}$ olduğundan $\delta^{n} \le \theta$ bulunur. $A$ normal ise $N = 0$ olur ve @eq:ept-henrici-series eşitliğindeki toplam tek terim olan $D_\mu^{-1}$ olur. O zaman $1 \le \lVert E \rVert / \delta$ olur.
:::

Demek ki özdeğerler, normal bir matris için en çok $\lVert E \rVert$ kadar kayar. Normallikten sapması büyük bir matris için ise $\lVert E \rVert^{1/n}$ gibi kayar. $J_{16}$ için $\nu = \operatorname{dep}(J_{16}) = \sqrt{15}$ seçimi, @fig:ept-opening içindeki pertürbasyon için $\theta = 8.9 \cdot 10^{-8}$ ve $\theta^{1/16} = 0.36$ sınırını verir. $\nu = \lVert N \rVert = 1$ seçimi $\theta = 1.6 \cdot 10^{-15}$ ve @sec:ept-opening kısmındaki $0.119$ sınırını verir. Bu sınır gerçek değer olan $0.1$'e yakındır.

Satırları $(0, \eta)$ ve $(0, 0)$ olan matris kusurludur, bu yüzden Bauer-Fike teoremi hiçbir şey söylemez. Bu matrisin normallikten sapması $\eta$'dır ve ispat $\delta \le \lVert E \rVert + (\eta \lVert E \rVert)^{1/2}$ sonucunu verir (@exr:ept-henrici-2x2). Yani $\eta$ en çok $\lVert E \rVert$ mertebesinde olduğunda, normale yakın bir matris neredeyse normal bir matris kadar kararlıdır.

::: check chk:ept-normality
1. @fig:ept-bauer-fike içindeki, satırları $(1, 1, 0)$, $(0, 2, 1)$ ve $(0, 0, 3)$ olan matris için $\operatorname{dep}(A)$ değerini hesaplayın.
2. $\operatorname{dep}(A) = 0$ olması neden $A$ matrisinin normal olduğunu gösterir?
3. $n = 2$, $\nu = 1$ ve $\lVert E \rVert = 10^{-8}$ için @thm:ept-henrici ne verir?
:::
