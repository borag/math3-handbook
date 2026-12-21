---
title: Alıştırmalar
source: content/N4-ordinary-differential-equations/02-linear-systems/exercises.md
source_hash: "f0ab5397"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lsys-third-order {level=1}
$y''' + y = 0$ denklemini $\mathbf{x}' = C\mathbf{x}$ sistemi olarak yazın. $C$ matrisinin özdeğerlerini bulun ve denklemin gerçek çözümlerinin bir tabanını verin.
:::

::: exercise exr:lsys-exp-simple {level=1}
Şu matrisler için $e^{tA}$'yı hesaplayın:
$$ A = \begin{bmatrix} 2 & 0 & 0 \\ 0 & -1 & 0 \\ 0 & 0 & 0 \end{bmatrix} \quad \text{ve} \quad A = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix} , $$
ve her durumda $\mathbf{x}(0) = (1, 1, 1)$ koşuluyla $\mathbf{x}' = A\mathbf{x}$ sisteminin çözümünü yazın.
:::

::: exercise exr:lsys-classify-five {level=1}
$\mathbf{x}' = A\mathbf{x}$ sisteminin $\mathbf{0}$ denge noktasını @thm:lsys-classification ile sınıflandırın ve kararlı olup olmadığını söyleyin:
$$ \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}, \quad \begin{bmatrix} 0 & -3 \\ 3 & 0 \end{bmatrix}, \quad \begin{bmatrix} 1 & -5 \\ 1 & -3 \end{bmatrix}, \quad \begin{bmatrix} 2 & 3 \\ 1 & 0 \end{bmatrix}, \quad \begin{bmatrix} -3 & 1 \\ -1 & -1 \end{bmatrix} . $$
Her odak ya da merkez için dönme yönünü verin.
:::

::: exercise exr:lsys-order-n-solve {level=1}
$y'' - 3y' + 2y = 0$ denklemini $y(0) = 1$, $y'(0) = 0$ koşullarıyla, $y'' + 4y = 0$ denklemini de $y(0) = 0$, $y'(0) = 2$ koşullarıyla çözün.
:::

::: exercise exr:lsys-putzer-compute {level=2}
Şu matris için $e^{tA}$'yı Putzer yöntemiyle hesaplayın:
$$ A = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end{bmatrix} , $$
özdeğerleri $1, 1, 2$ sırasıyla alın. Sonucu $A$ matrisinin blok yapısıyla kontrol edin.
:::

::: exercise exr:lsys-real-form {level=2}
$A = \begin{bmatrix} 3 & -2 \\ 4 & -1 \end{bmatrix}$ olsun. Özdeğerlerin $1 \pm 2i$ olduğunu gösterin, @prop:lsys-real-pair içindeki gerçek $(\mathbf{u}, \mathbf{w})$ tabanını bulun ve $e^{tA}$ ifadesini kapalı biçimde yazın. Cevabınızı @alg:lsys-expm2 ile kontrol edin.
:::

::: exercise exr:lsys-steady {level=2}
$x'' + x' + x = \cos \omega t$ denkleminin durağan durumunu $\omega$ fonksiyonu olarak, $a(\omega)\cos(\omega t - \varphi(\omega))$ biçiminde bulun. Genlik hangi $\omega$ için en büyüktür ve $\omega = 1$ için faz gecikmesi $\varphi$ kaçtır?
:::

::: exercise exr:lsys-laplace-tsin {level=2}
Üstel mertebeden bir $f$ için integral işareti altında türev alarak $\mathcal{L}\{tf(t)\}(s) = -F'(s)$ olduğunu gösterin ve bunu kullanarak $\mathcal{L}\{t\sin t\}$ ile $\mathcal{L}\{t\cos t\}$ ifadelerini bulun.
:::

::: exercise exr:lsys-undetermined-solve {level=2}
$y'' + 2y' + y = e^{-t}$ ve $y'' + y = t^2$ denklemlerinin genel çözümünü bulun.
:::

::: exercise exr:lsys-laplace-resonance {level=2}
$y'' + y = \sin t$ denklemini $y(0) = y'(0) = 0$ koşullarıyla Laplace dönüşümü ile çözün. $1/(s^2 + 1)^2$ ifadesinin ters dönüşümü için @exr:lsys-laplace-tsin alıştırmasını kullanın.
:::

::: exercise exr:lsys-picard-series {level=3}
@thm:lsys-exp-solution teoreminin varlık kısmını başka bir yolla ispatlayın. $\mathbf{x}_0(t) = \mathbf{x}_0$, $\mathbf{x}_{k+1}(t) = \mathbf{x}_0 + \int_0^t A\mathbf{x}_k(s) \, ds$ Picard yinelemelerinin $\sum_{j=0}^{k} \frac{t^j A^j}{j!}\mathbf{x}_0$ kısmi toplamları olduğunu gösterin ve bunların her sınırlı aralıkta düzgün olarak $e^{tA}\mathbf{x}_0$ ifadesine yakınsadığı sonucunu çıkarın.
:::

::: exercise exr:lsys-node-proof {level=3}
@thm:lsys-classification teoreminin düğüm durumunun ispatını tamamlayın. $\lambda_1 < \lambda_2 < 0$ olsun. $\mathbf{v}_1$ doğrusunun iki yarısı ve $\mathbf{0}$ noktası dışındaki her yörüngenin $\mathbf{0}$ noktasına $\mathbf{v}_2$ doğrusuna teğet olarak yaklaştığını gösterin. Ayrıca $t \to -\infty$ iken $\mathbf{v}_2$ doğrusu üzerinde olmayan bir yörüngenin $\mathbf{v}_1$ ile paralel hâle geldiğini gösterin.
:::

::: exercise exr:lsys-companion {level=3}
@eq:lsys-companion eşlik matrisinin $\det(xI - C)$ karakteristik polinomunun $p(x) = x^n + a_{n-1}x^{n-1} + \dots + a_0$ olduğunu ispatlayın. Ayrıca $C$ matrisinin her özdeğerinin yalnızca bir tane bağımsız özvektörü olduğunu gösterin ve ancak ve ancak $p$ polinomunun $n$ farklı kökü varsa $C$ matrisinin köşegenleştirilebilir olduğu sonucunu çıkarın.
:::

::: exercise exr:lsys-bounded {level=3}
Ancak ve ancak iki koşul sağlanırsa $\mathbf{x}' = A\mathbf{x}$ sisteminin bütün çözümlerinin $[0, \infty)$ üzerinde sınırlı olduğunu ispatlayın. Koşullar şunlardır: $A$ matrisinin her özdeğerinin gerçek kısmı $\le 0$'dır ve gerçek kısmı $0$ olan her özdeğerin yalnızca $1$ boyutlu Jordan blokları vardır.
:::

::: exercise exr:lsys-putzer-general {level=4 source=putzer1966}
Putzer'in makalesi [@putzer1966], @prop:lsys-putzer önermesindeki yöntemi verir. Makaledeki $r_k$ fonksiyonunun, $\lambda \mapsto e^{\lambda t}$ fonksiyonunun $\lambda_1, \dots, \lambda_k$ noktalarındaki bölünmüş farkı olduğunu gösterin: farklı noktalar için,
$$ r_k(t) = \sum_{j=1}^{k} \frac{e^{\lambda_j t}}{\prod_{i \le k, \, i \ne j}(\lambda_j - \lambda_i)} . $$
İki nokta çakıştığında ne olur?
:::

::: exercise exr:lsys-dubious {level=4 source=molervanloan2003}
Derleme makalesi [@molervanloan2003], serinin kısmi toplamlarının neden $e^A$ ifadesini kayan noktalı sayılarla hesaplamak için kötü bir yol olduğunu açıklar. $A = \begin{bmatrix} -49 & 24 \\ -64 & 31 \end{bmatrix}$ alın. Özdeğerlerini ve $e^A$ matrisini kesin olarak bulun, serinin en büyük $A^k/k!$ teriminin büyüklüğünü tahmin edin ve serinin çift duyarlıkta alınan bir toplamının kaç doğru basamak verebileceğini açıklayın. Sonra ölçekleme ve kare alma yönteminin (@alg:expm) bu sorunu neden önlediğini açıklayın.
:::

::: exercise exr:lsys-atlas {level=2 compute=true}
Elemanları $[-2, 2]$ aralığında düzgün dağılan $25$ rastgele $2 \times 2$ matris üreten bir program yazın. Her matrisi @alg:lsys-classify ile sınıflandırın ve onu türüyle birlikte iz-determinant düzleminde bir nokta olarak işaretleyin. Hangi türler pratikte hiç görünmez ve neden?
:::

::: exercise exr:lsys-lean {level=2 lean=true}
Mathlib ile Lean'de matris üsteli `NormedSpace.exp` ile gösterilir. `Matrix.exp_diagonal` kullanarak sıfır $2 \times 2$ matrisinin üstelinin birim matris olduğunu ve köşegen bir matrisin üstelinin üstellerden oluşan köşegen matris olduğunu ispatlayın. Sonra `Real.exp` ile $\operatorname{diag}(a, b)$ durumunu yazın.
:::

::: lean exr:lsys-lean
:::
