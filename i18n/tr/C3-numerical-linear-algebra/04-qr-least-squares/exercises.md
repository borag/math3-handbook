---
title: Alıştırmalar
source: content/C3-numerical-linear-algebra/04-qr-least-squares/exercises.md
source_hash: "774de3c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:qrl-house-34 {level=1}
@sec:qrl-householder içindeki işaret kuralını kullanın.

1. $x = (3, 4)$ için $\alpha$ değerini, $v_1 = 1$ olan $v$ vektörünü ve $\beta$ değerini bulun. $(I - \beta v v^{\mathsf T}) x = \alpha e_1$ olduğunu kontrol edin.
2. Aynısını $x = (-3, 4)$ için yapın.
:::

::: exercise exr:qrl-givens-34 {level=1}
1. $c = \tfrac35$ ve $s = \tfrac45$ olan dönmenin $(3, 4)$ vektörünü $(5, 0)$ vektörüne götürdüğünü gösterin.
2. @alg:qrl-givens algoritmasını $(a, b) = (3, 4)$ ve $(a, b) = (4, 3)$ için izleyin. Her durumda hangi dal çalışır?
3. $(3, 4)$ vektörünü $(0, 5)$ vektörüne götüren, yani ilk bileşeni sıfır yapan dönmeyi bulun.
:::

::: exercise exr:qrl-cost-2n {level=1}
$m = 2n$ olsun.

1. @prop:qrl-householder-cost ile, yalnızca $R$ için ve $R$ ile $Q$'nun ilk $n$ sütunu için Householder QR'nin flop sayısını bulun.
2. Normal denklemlerin flop sayısını bulun: $A^{\mathsf T} A$ (simetriyi kullanın), $A^{\mathsf T} b$ ve Cholesky. Hangisi daha ucuzdur?
:::

::: exercise exr:qrl-pivot-hand {level=1}
$A$ matrisinin sütunları $a_1 = (1, 0, 0)$ ve $a_2 = (2, 2, 1)$ olsun.

1. Sütun pivotlama önce hangi sütunu alır?
2. $A \Pi = Q R$ ayrışımının $\lvert r_{11} \rvert$, $\lvert r_{12} \rvert$ ve $\lvert r_{22} \rvert$ değerlerini, yer değiştirmiş sütunlara Gram-Schmidt uygulayarak hesaplayın.
3. @eq:qrl-pivot-decreasing eşitsizliğini kontrol edin. $\lvert r_{11} r_{22} \rvert$ değerinin $a_1$ ve $a_2$ ile gerilen paralelkenarın alanına eşit olduğunu da kontrol edin.
:::

::: exercise exr:qrl-reflection-product {level=2}
1. $H = I - 2 v v^{\mathsf T}/(v^{\mathsf T} v)$ Householder yansımasının $-1$ özdeğerine bir kez, $1$ özdeğerine $m - 1$ katlılıkla sahip olduğunu gösterin. $\det H = -1$ olduğunu sonuçlandırın.
2. $k$ yansımanın çarpımının, determinantı $(-1)^{k}$ olan ortogonal bir matris olduğunu gösterin.
3. $n$ mertebeli kare bir matrisin Householder QR ayrışımı $n - 1$ ya da $n$ yansıma kullanır. Bu, $\det A$ işaretini $R$'nin köşegeni cinsinden nasıl verir?
:::

::: exercise exr:qrl-cgs-mgs-same {level=2}
Kesin aritmetikte @alg:qrl-cgs ve @alg:qrl-mgs algoritmalarının aynı $Q$ ve $R$ matrislerini hesapladığını gösterin. $j$ üzerinden tümevarım kullanın ve @alg:qrl-mgs içinde, $q_i$ çıkarılmadan önceki $w$ vektörünün $a_j - \sum_{l < i} r_{lj} q_l$ olduğunu gösterin.
:::

::: exercise exr:qrl-augmented-nonsingular {level=2}
$A \in \mathbb{R}^{m \times n}$ ve $\alpha > 0$ olsun. Tekil değer ayrışımını kullanmadan, @eq:qrl-augmented içindeki $K_\alpha$ matrisinin ancak ve ancak $A$ tam sütun rankına sahipse tekil olmadığını gösterin. $K_\alpha (y, z) = 0$ olduğunu varsayın ve birinci blok satırın $y$ ile iç çarpımını alın.
:::

::: exercise exr:qrl-padded-two {level=2}
$A$ matrisinin sütunları $a_1 = (3, 4)$ ve $a_2 = (2, 1)$ olsun.

1. @alg:qrl-mgs algoritmasını $A$ üzerinde çalıştırın.
2. @alg:qrl-householder-qr algoritmasını $4 \times 2$ boyutundaki @eq:qrl-padded matrisi üzerinde elle çalıştırın. $\beta_1 = \beta_2 = 1$ olduğunu, $v_k = (e_k, q_k)$ olduğunu ve üçgen çarpanın $-R$ olduğunu kontrol edin.
:::

::: exercise exr:qrl-hessenberg-rq {level=2}
$H$, $n$ mertebeli bir üst Hessenberg matrisi olsun ve $H = Q R$ onun dönmelerle ayrışımı olsun, @eq:qrl-hessenberg-qr.

1. $R G_1^{\mathsf T}$ matrisinin köşegen altında yalnızca $(2, 1)$ konumunda sıfır olmayan eleman içerdiğini gösterin.
2. $R Q = R G_1^{\mathsf T} \cdots G_{n - 1}^{\mathsf T}$ matrisinin üst Hessenberg olduğunu tümevarımla gösterin.
3. $R Q = Q^{\mathsf T} H Q$ olduğunu gösterin, yani $R Q$ matrisi $H$'nin özdeğerlerine sahiptir.
:::

::: exercise exr:qrl-lean-rotation {level=2 lean=true}
Satırları $(c, -s)$ ve $(s, c)$ olan, $c^{2} + s^{2} = 1$ koşulunu sağlayan 2 mertebeli bir matrisin ortogonal olduğunu Lean'de ispatlayın. `Matrix.mem_orthogonalGroup_iff` üyeliği $A A^{\mathsf T} = I$ eşitliğine çevirir ve `Matrix.mul_fin_two` çarpımı eleman eleman yazar.

```lean
import Mathlib

theorem rotation_mem_orthogonalGroup (c s : ℝ) (h : c ^ 2 + s ^ 2 = 1) :
    !![c, -s; s, c] ∈ Matrix.orthogonalGroup (Fin 2) ℝ := by
  sorry
```
:::

::: lean exr:qrl-lean-rotation
:::

::: exercise exr:qrl-wy-two {level=2}
$H_1 = I - \beta_1 v_1 v_1^{\mathsf T}$ ve $H_2 = I - \beta_2 v_2 v_2^{\mathsf T}$ olsun.

1. $H_1 H_2$ çarpımını açın ve $Y = [v_1 \; v_2]$ için $H_1 H_2 = I - Y T Y^{\mathsf T}$ olacak şekilde $T$ matrisini bulun. @eq:qrl-wy ile karşılaştırın.
2. $m = 3$, $v_1 = (1, 1, 0)$, $v_2 = (0, 1, 1)$ ve $\beta_1 = \beta_2 = 1$ için $T$ matrisini hesaplayın ve formülü $e_1$ vektöründe kontrol edin.
:::

::: exercise exr:qrl-rotation-error {level=3}
$c$ ve $s$, kesin olarak $c^{2} + s^{2} = 1$ koşulunu sağlayan kayan noktalı sayılar olsun. $x \in \mathbb{R}^{2}$ için $\hat{y}$, $G x$ değerinin hesaplanmış hâli olsun; $y_1 = c x_1 + s x_2$ ve $y_2 = -s x_1 + c x_2$ olsun.

1. @eq:bks-model ile $i = 1, 2$ için $\lvert \hat{y}_i - y_i \rvert \le \gamma_2 (\lvert c \rvert \lvert x_1 \rvert + \lvert s \rvert \lvert x_2 \rvert)$ olduğunu gösterin.
2. $\hat{y} = G x + f$ ve $\lVert f \rVert_2 \le \sqrt{2} \gamma_2 \lVert x \rVert_2$ olduğunu sonuçlandırın. Bu, tek bir dönme için @lem:qrl-apply-reflection sonucunun benzeridir.
3. Uygulamada $c$ ve $s$ hesaplanır ve $c^{2} + s^{2} = 1$ koşulunu yalnızca yaklaşık olarak sağlar. Akıl yürütmenin nasıl değiştirileceğini açıklayın.
:::

::: exercise exr:qrl-padded-q {level=3}
$q \in \mathbb{R}^{m}$ normu 1 olan bir vektör olsun ve $P = I - v v^{\mathsf T}$ olsun; burada $v = (1, q) \in \mathbb{R}^{1 + m}$, yani $n = 1$ için @thm:qrl-mgs-householder içindeki yansımadır.

1. $P$ matrisinin bir yansıma olduğunu gösterin.
2. $P e_1 = (0, -q)$ ve $P (0, z) = (-q^{\mathsf T} z, z - q q^{\mathsf T} z)$ olduğunu gösterin.
3. 2\. maddeyi kullanarak, kesin aritmetikte doldurulmuş matrisin ortogonal çarpanının ilk $n$ sütununun neden $(0, -Q)$ olduğunu açıklayın.
:::

::: exercise exr:qrl-kappa-squared {level=3}
Bu alıştırma, @thm:qrl-ls-perturbation içindeki $\kappa^{2} \tan \theta$ teriminin ulaşılabilir olduğunu gösterir. $0 < \varepsilon < 1$ olsun ve şu matrisleri alın:
$$ A = \begin{bmatrix} 1 & 0 \\ 0 & \varepsilon \\ 0 & 0 \end{bmatrix} , \qquad b = \begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix} . $$

1. $x$, $r$, $\kappa_2(A)$ ve $\tan \theta$ değerlerini bulun.
2. $E$ matrisinin $(3, 2)$ konumunda tek sıfır olmayan elemanı $\delta$ olsun. $A + E$ için en küçük kareler çözümünü kesin olarak bulun.
3. $\lVert \delta x \rVert_2 / \lVert x \rVert_2 = (\lVert E \rVert_2 / \lVert A \rVert_2) \kappa^{2} \tan \theta + O(\delta^{2})$ olduğunu gösterin ve @eq:qrl-ls-first-order ile karşılaştırın.
:::

::: exercise exr:qrl-augmented-scaling {level=3}
$A$ matrisinin tekil değerleri $\sigma_1 \ge \dots \ge \sigma_n > 0$ olsun ve $\kappa = \sigma_1 / \sigma_n$ olsun.

1. $m > n$ için @prop:qrl-augmented ile $K_\alpha$ matrisinin en küçük büyüklükteki özdeğerinin $\min(\alpha, \lvert \lambda_n^{-} \rvert)$, en büyük büyüklükteki özdeğerinin ise $\lambda_1^{+}$ olduğunu gösterin.
2. $\alpha = \sigma_n / \sqrt{2}$ için $\kappa_2(K_\alpha) = \tfrac12 + \sqrt{\tfrac14 + 2 \kappa^{2}} \le 1 + \sqrt{2} \kappa$ olduğunu gösterin.
3. $\sigma_1 = 1$ ve $\alpha = 1$ için $\kappa_2(K_1) \ge 1.618 \kappa^{2}$ olduğunu gösterin. Yani $K_1$ matrisi, $A^{\mathsf T} A$ kadar kötü koşulludur.
:::

::: exercise exr:qrl-kahan-singular {level=4 source=kahan1966}
$K = K_n(\theta) = D U$ olsun, @prop:qrl-kahan ispatındaki gibi.

1. $U^{-1}$ matrisinin $(i, j)$ elemanının, $j > i$ için $c (1 + c)^{j - i - 1}$ olduğunu gösterin.
2. $K^{-1}$ matrisinin her elemanını $(1 + c)^{n - 1} s^{1 - n}$ ile sınırlayın ve $\sigma_n(K) \ge s^{n - 1} / (n (1 + c)^{n - 1})$ olduğunu sonuçlandırın.
3. @prop:qrl-kahan ile $c (1 + c)^{n - 2} \le \lvert r_{nn} \rvert / \sigma_n \le n (1 + c)^{n - 1}$ olduğunu gösterin. Her iki tarafı $n = 50$ ve $\theta = 1.2$ için hesaplayın ve `TestKahan` testinin verdiği $2.0 \cdot 10^{6}$ değeriyle karşılaştırın.
:::

::: exercise exr:qrl-lauchli {level=4 source=lauchli1961}
3 mertebeli Läuchli matrisi şudur:
$$ A = \begin{bmatrix} 1 & 1 & 1 \\ \varepsilon & 0 & 0 \\ 0 & \varepsilon & 0 \\ 0 & 0 & \varepsilon \end{bmatrix} . $$

1. $A^{\mathsf T} A$ matrisini ve özdeğerlerini hesaplayın, $\kappa_2(A) = \sqrt{3 + \varepsilon^{2}}/\varepsilon$ olduğunu gösterin.
2. $\varepsilon^{2} < u$ olsun, böylece $\operatorname{fl}(1 + \varepsilon^{2}) = 1$ olur. Hesaplanan $A^{\mathsf T} A$ matrisinin tekil olduğunu, dolayısıyla normal denklemlerin başarısız olduğunu gösterin.
3. $A$ üzerinde klasik ve değiştirilmiş Gram-Schmidt yöntemlerini elle çalıştırın. Yalnızca $\operatorname{fl}(1 + \varepsilon^{2}) = 1$ yuvarlamasını uygulayın, diğer bütün işlemleri kesin alın. Klasik yöntemin $\hat{q}_2^{\mathsf T} \hat{q}_3 = \tfrac12$, değiştirilmiş yöntemin $\hat{q}_2^{\mathsf T} \hat{q}_3 = 0$ verdiğini gösterin. Her ikisi için $\hat{q}_1^{\mathsf T} \hat{q}_2$ değerini hesaplayın.
:::

::: exercise exr:qrl-orthogonality-compute {level=3 compute=true}
@fig:qrl-orthogonality içindeki deneyi yineleyin.

1. $\kappa = 10, 10^{2}, \dots, 10^{14}$ için $\kappa_2(A) = \kappa$ olan $60 \times 12$ boyutunda bir $A = U \Sigma V^{\mathsf T}$ matrisi kurun ve @alg:qrl-cgs, @alg:qrl-mgs, @alg:qrl-cgs2 ve Householder QR için $\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2$ değerini hesaplayın.
2. Klasik ve değiştirilmiş yöntemlerin eğimlerini logaritmik ölçekte uydurun ve 2 ile 1 değerleriyle karşılaştırın.
:::

## Konuşalım

- Klasik Gram-Schmidt, ortogonalliği $u \kappa^{2}$ kadar kaybeder, yine de Krylov çözücüleri onu iki kez çalıştırarak kullanır. Daha ucuz ya da daha paralel bir yöntem, ne zaman iki kat aritmetiğe değer?
- $\kappa^{2} \tan \theta$ terimi yönteme değil, probleme aittir. Veriler uyuşmuyorsa, en küçük kareler çözümünü tam doğrulukla hesaplamak ne anlama gelir?
