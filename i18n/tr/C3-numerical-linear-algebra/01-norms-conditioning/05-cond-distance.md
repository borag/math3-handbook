---
title: Tekilliğe uzaklık
source: content/C3-numerical-linear-algebra/01-norms-conditioning/05-cond-distance.md
source_hash: "a21003ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki matris tekil bir matrise yakındır: son elemanını $10^{-10}$ kadar değiştirirseniz satırlar eşit olur. Koşul sayısının büyük olması bir rastlantı değildir. Koşul sayısı, bir matrisin tekil matrislere ne kadar yakın olduğunu tam olarak ölçer.

## Gastinel ve Kahan teoremi

Tersinir bir $A$ matrisi ve bir operatör normu için şu sayıya $A$'nın **tekilliğe uzaklık** (distance to singularity) değeri denir:
$$ \operatorname{dist}(A) = \min \{ \lVert \Delta A \rVert : A + \Delta A \text{ tekil} \} , $$ {#eq:cond-distance}
$\operatorname{dist}(A)/\lVert A \rVert$ ise bağıl uzaklıktır. Minimum vardır, çünkü tekil matrisler kapalı bir küme oluşturur. $\lVert \Delta A \rVert \le \lVert A \rVert$ koşulunu sağlayan matrisler de kapalı ve sınırlı bir küme oluşturur ve bu küme $\Delta A = -A$ matrisini içerir.

::: theorem thm:cond-gastinel-kahan (Gastinel ve Kahan) {lean="none: Mathlib has no distance to the singular matrices, and the proof builds a nearest singular matrix from dual vectors in every operator norm"}
$A$ tersinir olsun. Her operatör normunda
$$ \operatorname{dist}(A) = \frac{1}{\lVert A^{-1} \rVert} , \qquad \frac{\operatorname{dist}(A)}{\lVert A \rVert} = \frac{1}{\kappa(A)} . $$ {#eq:cond-gastinel-kahan}
En yakın tekil matrislerden biri $A + \Delta A$ matrisidir. Burada $\Delta A = -w y^* / \lVert A^{-1} \rVert$, $\lVert w \rVert = 1$, $\lVert A^{-1} w \rVert = \lVert A^{-1} \rVert$ ve $y$, $A^{-1} w$ vektörünün bir dual vektörüdür.
:::

::: proof
$\lVert \Delta A \rVert < 1/\lVert A^{-1} \rVert$ ise $\lVert A^{-1} \rVert \, \lVert \Delta A \rVert < 1$ olur ve @lem:man-near-invertible gereğince $A + \Delta A$ tersinirdir. Yani $\operatorname{dist}(A) \ge 1/\lVert A^{-1} \rVert$.

Öbür eşitsizlik için $w$, $x = A^{-1} w$ ve $y$ teoremdeki gibi olsun. Böylece $\lVert x \rVert = \lVert A^{-1} \rVert$, $y^* x = \lVert x \rVert$ ve $\lVert y \rVert_D = 1$ olur. @eq:cond-operator-norm içindeki maksimuma ulaşıldığı için $w$ vektörü vardır, $y$ de @prop:cond-dual-dual gereğince vardır. $\Delta A = -w y^* / \lVert x \rVert$ ile
$$ (A + \Delta A) x = w - w \, \frac{y^* x}{\lVert x \rVert} = 0 , $$
ve $x \ne 0$ olduğundan $A + \Delta A$ tekildir. @lem:cond-rank-one gereğince $\lVert \Delta A \rVert = \lVert w \rVert \, \lVert y \rVert_D / \lVert x \rVert = 1/\lVert A^{-1} \rVert$ olur.
:::

Yani $\kappa(A) = 10^{10}$ olan bir matris $10^{-10}$ büyüklüğünde bir bağıl değişimden sonra tekil olur ve daha küçük hiçbir değişim bunu yapmaz. $\kappa(A) u \ge 1$ ise $A$'nın elemanlarını çift duyarlığa yuvarlamak tekil bir matris verebilir. Böyle bir matris çalışma duyarlığında tekildir ve hiçbir yöntem onu tekil bir matristen ayıramaz.

Örnek: satırları $(1, 2)$ ve $(3, 4)$ olan $A$ için $\infty$-normunda $\lVert A^{-1} \rVert_\infty = 3$ olur ve @sec:cond-problems içindeki gibi $w = (-1, 1)$, $x = (3, -2)$ ve $y = (1, 0)$ alırız. O zaman $\Delta A = -\frac13 w y^{\mathsf T}$ matrisinin satırları $(\frac13, 0)$ ve $(-\frac13, 0)$ olur, $A + \Delta A$ matrisinin satırları ise $(\frac43, 2)$ ve $(\frac83, 4)$ olur. Determinantı $\frac{16}{3} - \frac{16}{3} = 0$'dır ve $\lVert \Delta A \rVert_\infty = \frac13$'tür.

## 2-norm

2-normunda @eq:svd-inverse gereğince $\lVert A^{-1} \rVert_2 = 1/\sigma_n$ olur, dolayısıyla $\operatorname{dist}_2(A) = \sigma_n$ bulunur. İspattaki yapı, A1'in en yakın tekil matrisini verir. $w = u_n$ alın, yani son sol tekil vektörü. O zaman $x = A^{-1} u_n = v_n / \sigma_n$ olur, dual vektörü $y = v_n$ olur ve $\Delta A = -\sigma_n u_n v_n^*$ bulunur. Bu, rank $n - 1$ için Eckart ve Young teoreminin (@thm:eckart-young) matrisidir. Tekil değer ayrışımının son terimini atmak, hem 2-normunda hem de Frobenius normunda en yakın tekil matrisi verir.

Açılıştaki matris için $\delta = 10^{-10}$ alınca tekil değerler $\sigma_1 \approx 2$ ve $\sigma_2 \approx 5 \cdot 10^{-11}$ olur. Böylece $\kappa_2(A) \approx 4 \cdot 10^{10}$ olur ve en yakın tekil matris $5 \cdot 10^{-11}$ 2-norm uzaklığındadır, bu da $2.5 \cdot 10^{-11}$ bağıl uzaklık eder. `norms` paketinin `TestDistance` testi, bu matris için $\sigma_2 = 1/\lVert A^{-1} \rVert_2$ eşitliğini kontrol eder. İki taraf da `SingularValues` fonksiyonunun Jacobi yöntemiyle hesaplanır.

@fig:cond-distance, teoremi $2 \times 2$ matrislerin bir düzleminde gösteriyor. Düzlem $A = \operatorname{diag}(2, 0.5)$ matrisinden geçer ve noktaları $A + s E_1 + t E_2$ biçimindedir. Burada $E_1$ ve $E_2$, Frobenius iç çarpımına göre ortonormaldir. $\det(A + s E_1 + t E_2) = 2(0.5 + s) - t^2/2$ olduğundan düzlemin tekil matrisleri bir parabol oluşturur.

::: figure fig:cond-distance {fig=c3-cond-distance width=0.7}
$A = \operatorname{diag}(2, 0.5)$ matrisinden geçen, $A + s E_1 + t E_2$ matrislerinin düzlemi. Burada $E_1 = e_2 e_2^{\mathsf T}$ ve $E_2 = (e_1 e_2^{\mathsf T} + e_2 e_1^{\mathsf T})/\sqrt2$'dir. Düzlemin tekil matrisleri $s = t^2/4 - 0.5$ parabolünü oluşturur. $A$ merkezli ve yarıçapı $\sigma_2 = 0.5$ olan disk, parabole yalnızca tepe noktasında, yani $A - \sigma_2 u_2 v_2^{\mathsf T} = \operatorname{diag}(2, 0)$ matrisinde değer.
:::

Bölüm 6, koşul sayısı ile uzaklığı özdeğerler için aynı biçimde birbirine bağlar: koşul sayısı büyük olan bir özdeğer, iki katlı bir özdeğeri olan bir matrise yakın bir matrise aittir.

::: check chk:cond-distance
1. $\operatorname{diag}(3, 0.01)$ matrisinin tekil matrislere 2-norm uzaklığını ve en yakın tekil matrislerden birini bulun.
2. Satırları $(1, 1)$ ve $(1, 2)$ olan $A$ için $\operatorname{dist}_\infty(A)$ değerini bulun.
3. $\kappa_\infty(A) = 10^{20}$ ise çift duyarlıkla çalışan bir program $A$'nın tekil olup olmadığına karar verebilir mi? Açıklayın.
:::
