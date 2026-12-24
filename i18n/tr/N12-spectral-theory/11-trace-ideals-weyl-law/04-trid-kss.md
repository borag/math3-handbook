---
title: "Bir fonksiyon ile bir çarpanın çarpımları"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/04-trid-kss.md
source_hash: "6a7aad55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Spektral teorinin birçok operatörü, $x$'in bir fonksiyonu ile $-\Delta$'nın bir fonksiyonunun çarpımıdır; örneğin $\mathbf{1}_U e^{t\Delta}$. İkinci çarpan bir $T_g$ Fourier çarpanıdır (@def:fpde-multiplier).

$f, g \in L^2(\mathbb{R}^n)$ ve $\check g(x) = \int e^{2\pi i x \cdot \xi} g(\xi) \, d\xi$, @thm:plch-plancherel anlamında ters dönüşüm olsun. $u \in L^2(\mathbb{R}^n)$ için $g \hat u$ çarpımı integrallenebilirdir, dolayısıyla $T_g u(x) = \int e^{2\pi i x \cdot \xi} g(\xi) \hat u(\xi) \, d\xi$ sınırlı bir fonksiyondur ve $(f(x) T_g) u = f \cdot T_g u$ deriz. Plancherel teoremi gereğince şu geçerlidir:
$$ T_g u(x) = \int \check g(x - y) \, u(y) \, dy . $$ {#eq:trid-tg-kernel}

::: proposition prop:trid-kss-two (Hilbert-Schmidt durumu)
$f, g \in L^2(\mathbb{R}^n)$ olsun. O zaman $f(x) T_g$, çekirdeği $f(x) \check g(x - y)$ olan integral operatördür, bir Hilbert-Schmidt operatörüdür ve şu geçerlidir:
$$ \lVert f(x) T_g \rVert_{\mathcal{S}_2} = \lVert f \rVert_2 \, \lVert g \rVert_2 . $$ {#eq:trid-kss-two}
:::

::: proof
Çekirdek, @eq:trid-tg-kernel çekirdeğinin $f(x)$ katıdır. Tonelli teoremi (@thm:fub-tonelli) ve Plancherel teoremi gereğince karesinin integrali $\int |f(x)|^2 \lVert \check g \rVert_2^2 \, dx = \lVert f \rVert_2^2 \lVert g \rVert_2^2$'dir. @thm:cst-hilbert-schmidt-kernel teoreminin ispatı $L^2[0, 1]$ yerine $L^2(\mathbb{R}^n)$ üzerinde de işler: çekirdeği $k \in L^2(\mathbb{R}^n \times \mathbb{R}^n)$ olan bir integral operatör, $\lVert T_k \rVert_{HS} = \lVert k \rVert_2$ olan bir Hilbert-Schmidt operatörüdür. @prop:cst-hs-compact ile bu, @eq:trid-kss-two eşitliğidir.
:::

Örneğin $f(x) e^{t\Delta}$, $g = \hat K_t$ durumudur, dolayısıyla $\lVert f(x) e^{t\Delta} \rVert_{\mathcal{S}_2}^2 = \lVert f \rVert_2^2 \int e^{-8\pi^2 t |\xi|^2} d\xi = (8\pi t)^{-n/2} \lVert f \rVert_2^2$'dir. Başka $p$'lerde norm için yalnızca bir sınır vardır.

::: theorem thm:trid-kss (Kato-Seiler-Simon eşitsizliği)
$2 \le p < \infty$ ve $f, g \in L^p(\mathbb{R}^n)$ olsun. O zaman $f(x) T_g \in \mathcal{S}_p$ ve $\lVert f(x) T_g \rVert_{\mathcal{S}_p} \le \lVert f \rVert_p \, \lVert g \rVert_p$ olur. $g \notin L^2$ için $f(x) T_g$ operatörü önce, $\hat u$'su sınırlı ve kompakt destekli olan $u$'ların yoğun kümesi üzerinde $u \mapsto f \cdot T_g u$ ile tanımlanır. İddia, onun $\mathcal{S}_p$'de, normu böyle olan bir operatöre genişlediğidir.
:::

Buna **Kato-Seiler-Simon eşitsizliği** (Kato-Seiler-Simon inequality) denir [@simon2005, Teorem 4.1]. $p = 2$'de @eq:trid-kss-two eşitliğidir, $p = \infty$'da ise sınırlı fonksiyonlar için $\lVert f T_g \rVert \le \lVert f \rVert_\infty \lVert g \rVert_\infty$ sınırıdır. İspat iki ucu karmaşık interpolasyonla (N13) birleştirir. Başka kitapların $e^{-ix \cdot \xi}$ dönüşümüyle $g(-i\nabla) = T_{g(2\pi \cdot)}$'dir ve sabit $(2\pi)^{-n/p}$ olur.

::: check chk:trid-kss
1. $L^2(\mathbb{R})$ üzerinde $\lVert \mathbf{1}_{[0, 1]}(x) \, T_{\mathbf{1}_{[-1, 1]}} \rVert_{\mathcal{S}_2}$'yi hesaplayın ve çekirdeğini bulun.
2. $B$ birim yuvar olmak üzere, @thm:trid-kss hangi $p$'ler için $L^2(\mathbb{R}^3)$ üzerinde $\mathbf{1}_{B}(x) (-\Delta + 1)^{-1}$'i $\mathcal{S}_p$'ye koyar?
:::
