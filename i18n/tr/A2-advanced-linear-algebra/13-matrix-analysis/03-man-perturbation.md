---
title: Doğrusal denklem sistemlerinde pertürbasyon
source: content/A2-advanced-linear-algebra/13-matrix-analysis/03-man-perturbation.md
source_hash: "47744fff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bilgisayar $A$ ve $b$'yi $10^{-16}$ civarında bağıl hatalarla saklar ve her adımda yuvarlama yapar. Bu yüzden $Ax = b$ sisteminin hesaplanan çözümü, en iyi durumda, yakın bir sistemin kesin çözümüdür. Bu kısım iki soruyu yanıtlar. Yakın bir sistemin çözümü $x$'ten ne kadar uzaktadır? Peki, verilen bir $y$'nin kesin olarak çözdüğü sistem ne kadar yakındır? A1, yalnızca $b$'deki bir değişimin etkisini @eq:condition-bound ile sınırlamıştı. Burada $A$ da değişir ve norm herhangi bir operatör normu olabilir.

Tersinir bir $A$ ve bir operatör normu için koşul sayısı $\kappa(A) = \lVert A \rVert \, \lVert A^{-1} \rVert$ ile verilir. 2-norm için bu, @def:condition-number içindeki $\sigma_1 / \sigma_n$ sayısıdır. Norm önemli olduğunda $\kappa_1$, $\kappa_2$ ve $\kappa_\infty$ yazarız. Her zaman $\kappa(A) \ge 1$ olur, çünkü $1 = \lVert I \rVert \le \lVert A \rVert \, \lVert A^{-1} \rVert$.

::: lemma lem:man-near-invertible (Tersinir bir matrise yakın matrisler)
$A$ tersinir olsun ve bir operatör normunda $\lVert A^{-1} \rVert \, \lVert E \rVert < 1$ olsun. O zaman $A + E$ tersinirdir ve
$$ \lVert (A + E)^{-1} \rVert \le \frac{\lVert A^{-1} \rVert}{1 - \lVert A^{-1} \rVert \, \lVert E \rVert} . $$
:::

::: proof
$A + E = A (I + A^{-1} E)$ yazın. $\lVert -A^{-1} E \rVert \le \lVert A^{-1} \rVert \, \lVert E \rVert < 1$ olduğundan @prop:man-neumann, $I + A^{-1} E$ matrisinin tersinir olduğunu ve tersinin normunun en çok $1 / (1 - \lVert A^{-1} \rVert \, \lVert E \rVert)$ olduğunu gösterir. Sonra $(A + E)^{-1} = (I + A^{-1} E)^{-1} A^{-1}$ olur.
:::

::: lean lem:man-near-invertible
:::

Böylece $\lVert E \rVert / \lVert A \rVert < 1 / \kappa(A)$ koşulunu sağlayan her $A + E$ matrisi tersinirdir: $1 / \kappa(A)$, $A$'dan tekil matrislere olan bağıl uzaklık için bir alt sınırdır. 2-norm için bu sayı uzaklığın kendisidir; A1 bunu Eckart ve Young teoremiyle bulmuştu.

::: theorem thm:man-perturbation (Bir doğrusal denklem sisteminde pertürbasyon) {lean="none: the proof needs the Neumann series bound for the inverse of A plus E in an operator norm, and it is long"}
$A$ tersinir olsun, $b \ne 0$ olmak üzere $Ax = b$ ve $(A + E) y = b + e$ olsun; norm, $\kappa(A) \lVert E \rVert / \lVert A \rVert < 1$ koşulunu sağlayan bir operatör normu olsun. O zaman
$$ \frac{\lVert y - x \rVert}{\lVert x \rVert} \le \frac{\kappa(A)}{1 - \kappa(A) \lVert E \rVert / \lVert A \rVert} \left( \frac{\lVert E \rVert}{\lVert A \rVert} + \frac{\lVert e \rVert}{\lVert b \rVert} \right) . $$ {#eq:man-perturbation}
:::

::: proof
$(A + E) y = b + e$ denkleminden $Ax = b$ denklemini çıkarın: $(A + E)(y - x) = e - E x$. @lem:man-near-invertible gereğince
$$ \lVert y - x \rVert \le \frac{\lVert A^{-1} \rVert}{1 - \lVert A^{-1} \rVert \, \lVert E \rVert} \left( \lVert e \rVert + \lVert E \rVert \, \lVert x \rVert \right) . $$
$\lVert x \rVert$'e bölün ve $\lVert b \rVert \le \lVert A \rVert \, \lVert x \rVert$ eşitsizliğini $\lVert e \rVert / \lVert x \rVert \le \lVert A \rVert \, \lVert e \rVert / \lVert b \rVert$ biçiminde kullanın. Sonra $\lVert A^{-1} \rVert = \kappa(A) / \lVert A \rVert$ yazın.
:::

Verinin bağıl değişimleri küçük olduğunda öndeki çarpan $\kappa(A)$'ya yakındır. Yani çözümün bağıl hatası, verinin bağıl hatasının en çok yaklaşık $\kappa(A)$ katıdır. @fig:man-perturbed-solutions sınırın işleyişini gösterir. Çözümlerin yayıldığı yön, $A$'nın en çok küçülttüğü yöndür.

::: figure fig:man-perturbed-solutions {fig=a2-man-perturbed-solutions width=0.95}
$\lVert E \rVert_2 = 0.01$ olan 400 rastgele $E$ için $(A + E) y = b$ sistemlerinin $y$ çözümleri; $b = A(1, 1)$ olduğundan $x = (1, 1)$. (a) $A = \begin{bmatrix} 1 & 0.2 \\ 0.2 & 1 \end{bmatrix}$ ve $\kappa_2 = 1.5$: küçük, yuvarlak bir bulut. (b) $A = \begin{bmatrix} 1 & 0.9 \\ 0.9 & 1 \end{bmatrix}$ ve $\kappa_2 = 19$: $(1, -1)$ yönünde uzanan, uzunluğu öncekinin yaklaşık sekiz katı olan ince bir bulut. Her $y$, @eq:man-perturbation eşitsizliğini sağlar.
:::

## Artık ve geri hata

$y$ hesaplanan bir çözüm olsun. $y - x$ hatası bilinmez, ama @def:residual içindeki $r = b - Ay$ artığı tek bir çarpımla hesaplanır. $A(x - y) = r$ olduğundan $\lVert x - y \rVert \le \lVert A^{-1} \rVert \, \lVert r \rVert$ elde ederiz ve $\lVert b \rVert \le \lVert A \rVert \, \lVert x \rVert$ ile şunu buluruz:
$$ \frac{\lVert y - x \rVert}{\lVert x \rVert} \le \kappa(A) \frac{\lVert r \rVert}{\lVert b \rVert} . $$ {#eq:man-residual-bound}
$\kappa(A)$ büyükse küçük bir artık, küçük bir hata demek değildir. Artık başka bir şeyi, geri hatayı ölçer.

::: proposition prop:man-backward-error (Bir çözümün geri hatası) {lean="none: this library has not stated it yet: the proof is a computation with the rank one matrix r times y star"}
$y \ne 0$ ve $r = b - Ay$ olsun. $E = r y^* / \lVert y \rVert_2^2$ matrisi için $(A + E) y = b$ ve $\lVert E \rVert_2 = \lVert r \rVert_2 / \lVert y \rVert_2$ olur. $(A + E') y = b$ koşulunu sağlayan her $E'$ için $\lVert E' \rVert_2 \ge \lVert r \rVert_2 / \lVert y \rVert_2$ olur.
:::

::: proof
$E y = r \, (y^* y) / \lVert y \rVert_2^2 = r$ olduğundan $(A + E) y = Ay + r = b$ olur. Bir birim vektör $z$ için $\lVert E z \rVert_2 = |y^* z| \, \lVert r \rVert_2 / \lVert y \rVert_2^2$ olur ve Cauchy-Schwarz eşitsizliğine göre bu, $z = y / \lVert y \rVert_2$ için en büyüktür. $(A + E') y = b$ ise $E' y = r$ olur ve $\lVert r \rVert_2 \le \lVert E' \rVert_2 \, \lVert y \rVert_2$ bulunur.
:::

Böylece $y$, matrisi $A$'dan bağıl olarak $\lVert r \rVert_2 / (\lVert A \rVert_2 \lVert y \rVert_2)$ kadar farklı olan bir sistemi kesin olarak çözer. Bu sayıyı her zaman $u = 2^{-53} \approx 1.1 \times 10^{-16}$ birim yuvarlamasının büyüklüğünde tutan bir yöntem, verinin izin verdiği kadar iyidir. Bölüm 14 böyle bir yönteme geriye doğru kararlı der. @thm:man-perturbation gereğince bu durumda hata yaklaşık $\kappa(A) u$ olur ve @fig:man-error-bound bunu kısmi pivotlu Gauss yok etmesi için gösterir.

::: figure fig:man-error-bound {fig=a2-man-error-bound width=0.95}
$\kappa_2$ değeri 1 ile $10^{12}$ arasında olan, 12. mertebeden 41 matris üzerinde `float64` ile kısmi pivotlu Gauss yok etmesi. Bağıl artık (daireler) her matris için $u$ civarında kalır. Bağıl hata (noktalar), $\kappa_2$ ile birlikte $u \kappa_2$ doğrusu (kesikli çizgi) boyunca büyür ve @eq:man-residual-bound eşitsizliğini sağlar.
:::

## Koşul sayısını tahmin etmek

Sınırlar $\kappa(A)$'ya ihtiyaç duyar ve $\lVert A^{-1} \rVert$ için $A^{-1}$ gerekiyor gibi görünür; bu da çözümün kendisinden daha pahalıdır. W. Hager, 1-norm için bunun bir yolunu buldu [@hager1984]. $x \mapsto \lVert A^{-1} x \rVert_1$ fonksiyonu dışbükeydir ve $\lVert x \rVert_1 \le 1$ yuvarındaki en büyük değeri $\lVert A^{-1} \rVert_1$'dir; bu değere @eq:man-norm-formulas gereğince bir $e_j$ köşesinde ulaşılır. Hager yöntemi, $A$ ve $A^{\mathsf T}$ ile yapılan çözümlerle köşeden köşeye tırmanır. A1'deki LU çarpanları bilindikten sonra her adım yaklaşık $n^2$ işlem gerektirir ve birkaç adım yeter. `examples/A2/cond` içindeki `Cond1Estimate` fonksiyonu bunu yapar. A1'deki $H_2, \dots, H_{10}$ Hilbert matrislerinde, 27'den $3.5 \times 10^{13}$'e kadar, kesin $\kappa_1$ değerini bulur. 200 rastgele matriste 177 kez kesin değeri buldu ve hiçbir zaman gerçek değerin 0.58 katının altına düşmedi. Kaybolan basamakları saymak için bu yeterlidir.

::: check chk:man-perturbation
1. $A = \begin{bmatrix} 1 & 1 \\ 1 & 1.01 \end{bmatrix}$ için $\kappa_\infty(A)$ değerini bulun.
2. $\kappa(A) = 10^8$ olan bir sistemin hesaplanan çözümünde $\lVert r \rVert / \lVert b \rVert = 10^{-15}$. Bağıl hatayı sınırlayın.
3. $A = I$ ve $b = (1, 1)$ olsun. $y = (1, 0)$ için $(A + E) y = b$ koşulunu sağlayan en küçük 2-normlu $E$ matrisini bulun.
:::
