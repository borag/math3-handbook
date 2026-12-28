---
title: Alıştırmalar
source: content/C4-optimization/10-proximal-methods/exercises.md
source_hash: "04acdc9e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:prox-abs-values {level=1}
$f(x) = \lvert x \rvert$ ve $\lambda = 1$ için $\operatorname{prox}_{\lambda f}$ değerini $v = 3$, $0.5$ ve $-2$ noktalarında hesaplayın. Her cevabı @eq:prox-characterization ile test edin.
:::

::: exercise exr:prox-max-subgradient {level=1}
$\mathbb{R}$ üzerinde $f(x) = \max(x, 2x - 1)$ olsun. @def:cvxf-subgradient tanımından $\partial f(1)$ kümesini, ayrıca $\partial f(0)$ ve $\partial f(2)$ kümelerini bulun. $f$ fonksiyonunun bir minimum noktası var mıdır?
:::

::: exercise exr:prox-ista-identity {level=1}
@eq:prox-lasso içinde $A = I$, $b = (3, 0.5, -2)$ ve $\lambda = 1$ olsun. Herhangi bir $x_0$ noktasından başlayıp @eq:prox-ista adımının bir kez uygulanmasının $S_\lambda(b)$ verdiğini ve bu noktanın lasso problemini çözdüğünü gösterin. Tek değişkenli $\frac12 (x - 3)^2 + \lvert x \rvert$ lasso probleminin çözümü nedir?
:::

::: exercise exr:prox-ball-box {level=2}
@prop:prox-indicator-projection önermesini kullanarak $C = \{ x : l \le x \le u \}$ kutusu ve $C = \{ x : \lVert x \rVert \le r \}$ yuvarı için $\operatorname{prox}_{\lambda \iota_C}$ değerini hesaplayın. Yuvar için bulduğunuz formülü @eq:prox-characterization ile kontrol edin. Cevap neden $\lambda$'ya bağlı değildir?
:::

::: exercise exr:prox-quadratic-forms {level=2}
Aşağıdakiler için $\lambda f$ fonksiyonunun proksimal operatörünü hesaplayın:

1. $\mu > 0$ olmak üzere $f(x) = \frac{\mu}{2} \lVert x \rVert^2$;
2. @eq:prox-quadratic formülünden $f(x) = \frac12 \lVert Ax - b \rVert^2$. Tek bir Cholesky ayrışımı neden bütün $v$ değerleri için yeter?
3. $\mathbb{R}$ üzerinde $f(x) = \lvert x \rvert + \frac{\mu}{2} x^2$, yani elastik ağın cezası. $\operatorname{prox}_{\lambda f}(v) = S_\lambda(v)/(1 + \lambda \mu)$ olduğunu gösterin.
:::

::: exercise exr:prox-envelope-interval {level=2}
@eq:prox-huber eşitliğini doğrudan türetin: $\lvert x \rvert + (x - v)^2/(2\lambda)$ ifadesini $x > 0$ üzerinde, $x < 0$ üzerinde ve $x = 0$ noktasında minimize edin ve sonuçları karşılaştırın. Sonra $C = [-1, 1]$ olsun. $M_{\lambda \iota_C}(v) = \frac{1}{2\lambda} \operatorname{dist}(v, C)^2$ olduğunu gösterin ve türevini hesaplayın. $\lambda = 1$ için @eq:prox-huber kullanarak $M_{\lvert \cdot \rvert}(v) + M_{\iota_C}(v) = \frac12 v^2$ olduğunu gösterin. Bu özdeşlik hangi eşlenik çiftini kullanır?
:::

::: exercise exr:prox-lasso-orthonormal {level=2}
$A$ matrisinin $a_j$ sütunları ortonormal olsun. @eq:prox-lasso lasso probleminin çözümünün $S_\lambda(A^{\mathsf T} b)$ olduğunu gösterin. Bu $A$ için @prop:prox-lasso-zero önermesini çıkarın ve $\lambda$ azaldıkça elemanların çözüme $\lvert a_j^{\mathsf T} b \rvert$ sayılarının sırasıyla girdiğini gösterin. Genel bir $A$ için @prop:prox-lasso-zero önermesini $A^{\mathsf T}(b - Ax) \in \lambda \partial \lVert x \rVert_1$ optimallik koşulundan ispatlayın. @fig:prox-lasso-path içindeki resimde sütunlar ortonormal değildir. Orada hangi eleman ilk girer ve neden?
:::

::: exercise exr:prox-interval-firm {level=2}
$[a, b]$ aralığı üzerine izdüşüm olan $x \mapsto \max(a, \min(b, x))$ dönüşümünün azalmayan olduğunu ve eğimlerinin en çok $1$ olduğunu gösterin. Bundan dönüşümün sıkıca genişlemeyen olduğunu çıkarın. $I - P$ dönüşümü de sıkıca genişlemeyen midir?
:::

::: exercise exr:prox-l1-decomposition {level=2}
$f(x) = \lVert x \rVert_1$ fonksiyonunun eşleniğinin $\{ y : \lVert y \rVert_\infty \le 1 \}$ kutusunun gösterge fonksiyonu olduğunu gösterin. @eq:prox-moreau-decomposition eşitliğini bu $f$ için eleman eleman kontrol edin ve $v - S_\lambda(v)$ vektörünün, $v$'nin $\{ y : \lVert y \rVert_\infty \le \lambda \}$ kutusuna izdüşümü olduğunu çıkarın.
:::

::: exercise exr:prox-subgradient-rate-proof {level=3}
@thm:prox-subgradient-rate teoremini ispatlayın.
:::

::: exercise exr:prox-firmly-nonexpansive-proof {level=3}
@thm:prox-firmly-nonexpansive teoremini ispatlayın.
:::

::: exercise exr:prox-moreau-smooth-proof {level=3}
@thm:prox-moreau-smooth teoremini ispatlayın.
:::

::: exercise exr:prox-gradient-rate-proof {level=3}
@thm:prox-gradient-rate teoremini ispatlayın.
:::

::: exercise exr:prox-moreau-paper {level=4 source=moreau1965}
J.-J. Moreau, proksimal operatörü ve zarfı bir Hilbert uzayında tanıttı [@moreau1965].

1. $K$ kapalı bir dışbükey koni olsun ve $K^\circ = \{ y : \langle y, x \rangle \le 0 \text{ şu noktaların her biri için: } x \in K \}$ onun kutup konisi olsun. $\iota_K$ fonksiyonunun eşleniğinin $\iota_{K^\circ}$ olduğunu gösterin. @eq:prox-moreau-decomposition eşitliğinden $v = P_K(v) + P_{K^\circ}(v)$ olduğunu çıkarın ve iki parçanın ortogonal olduğunu gösterin.
2. Her $v$ için $M_f(v) + M_{f^*}(v) = \frac12 \lVert v \rVert^2$ olduğunu gösterin.
3. Madde 1'i elemanları negatif olmayan vektörlerin konisine uygulayın.
:::

::: exercise exr:prox-point-paper {level=4 source=rockafellar1976}
R. T. Rockafellar, $x_{k+1} = \operatorname{prox}_{\lambda_k f}(x_k)$ proksimal nokta yöntemini $\lambda_k > 0$ adımlarıyla ve hatalarla birlikte inceledi [@rockafellar1976].

1. Pürüzsüz kısmı $0$ alarak @eq:prox-basic eşitsizliğini kullanın ve $f(x_k) - f^* \le \lVert x_0 - x^* \rVert^2 / (2 \sum_{j<k} \lambda_j)$ olduğunu gösterin.
2. Her adım bir hatayla hesaplansın: $\sum_k \varepsilon_k < \infty$ olmak üzere $\lVert x_{k+1} - \operatorname{prox}_{\lambda_k f}(x_k) \rVert \le \varepsilon_k$. Yinelemelerin sınırlı kaldığını gösterin.
3. Rockafellar yöntemi kısıtlı bir problemin dualine uyguladı. Bu durumda yöntem, Bölüm 9'daki hangi yöntemi verir?
:::

::: exercise exr:prox-lasso-counts {level=2 compute=true}
@sec:prox-fista kısmındaki lasso problemini kurun: $A$ matrisi $50 \times 200$ boyutunda olsun, $x^\circ$ vektörünün $10$ elemanı $\pm 1$ olsun ve $\lambda = 0.1 \lambda_{\max}$ alın. $x_0 = 0$ noktasından başlayarak $F(x_k) - F^* \le 10^{-6}$ koşuluna ulaşmak için şu yöntemlerin kaç adım gerektirdiğini sayın: $1/L$ ile ISTA, $L_0 = 1$ ve $\eta = 2$ ile geri izlemeli ISTA, FISTA ve yeniden başlatmalı FISTA. ISTA, FISTA ve yeniden başlatmalı FISTA için $\lambda = 0.05 \lambda_{\max}$ ve $0.2 \lambda_{\max}$ değerleriyle tekrarlayın. Sayılar nasıl değişiyor ve neden?
:::

::: exercise exr:prox-consensus-rho {level=2 compute=true}
@fig:prox-admm içindeki uzlaşma problemi üzerinde, yani $3$ bilinmeyenli $5$ denklemden oluşan $10$ blok için, $\rho = 0.1$, $1$ ve $10$ değerleriyle ADMM çalıştırın. İki artığın da en çok $10^{-6}$ olmasına kadar geçen adımları sayın ve $z$ limitini üst üste konmuş sistemin en küçük kareler çözümüyle karşılaştırın. $\rho = 0.1$ için hangi artık daha büyüktür, $\rho = 10$ için hangisi?
:::

::: exercise exr:prox-lean-projicc {level=2 lean=true}
$[a, b]$ üzerine izdüşüm genişlemeyendir. Bunu Lean'de `Set.coe_projIcc`, `abs_le` ve `le_total` üzerinden durum ayırarak ispatlayın.
```lean
import Mathlib
theorem prox_projIcc_nonexpansive (a b : ℝ) (h : a ≤ b) (x y : ℝ) :
    |(Set.projIcc a b h x : ℝ) - Set.projIcc a b h y| ≤ |x - y| := by
  sorry
```
:::

::: lean exr:prox-lean-projicc
:::
