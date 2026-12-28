---
title: En küçük karelerin koşullanması
source: content/C3-numerical-linear-algebra/04-qr-least-squares/06-qrl-ls-condition.md
source_hash: "a43a254e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$, $m \times n$ boyutunda ve tam sütun rankına sahip olsun, $x$ de $\lVert b - A x \rVert_2$ değerini en küçük yapsın. A1'e göre $x$, [[normal-equations|normal denklemler]] olan $A^{\mathsf T} A x = A^{\mathsf T} b$ denklemini (@thm:normal-equations) ve $R x = Q^{\mathsf T} b$ denklemini (@thm:least-squares-qr) sağlar. @prop:lsq-sensitivity, $b$ değiştiğinde $x$'in değişimini sınırlamıştı. Bu kısım $A$'daki değişimleri de ekler ve $x$'i hesaplamanın üç yolunu karşılaştırır.

## b ile görüntü uzayı arasındaki açı

$r = b - A x$ artık olsun. Artık, $A$'nın görüntü uzayına ortogonaldir, bu yüzden $b = A x + r$ ortogonal bir toplamdır. $b$ ile görüntü uzayı arasındaki $\theta \in [0, \pi/2]$ açısını şöyle tanımlarız:
$$ \cos \theta = \frac{\lVert A x \rVert_2}{\lVert b \rVert_2} , \qquad \sin \theta = \frac{\lVert r \rVert_2}{\lVert b \rVert_2} . $$ {#eq:qrl-theta}
Küçük bir $\theta$, iyi bir uyum demektir. @fig:qrl-ls-geometry bu durumu gösteriyor.

::: figure fig:qrl-ls-geometry {fig=c3-qrl-ls-geometry width=0.85}
$n = 2$ olan $\mathbb{R}^3$ içindeki en küçük kareler problemi. Düzlem, $A$'nın görüntü uzayıdır. $b$ vektörü (siyah), düzlem üzerindeki izdüşümü $A x$ (vurgulu) ve düzleme ortogonal olan artık $r = b - A x$ (gri) olarak ayrılır. $b$ ile düzlem arasındaki $\theta$ açısı, verinin ne kadar iyi uyduğunu ölçer.
:::

## A ve b'deki değişimler

::: theorem thm:qrl-ls-perturbation (En küçük karelerin duyarlılığı) {lean="none: the first order expansion uses the pseudoinverse and an O(epsilon^2) term, and Mathlib has no pseudoinverse of a real matrix"}
$A \in \mathbb{R}^{m \times n}$ tam sütun rankına sahip olsun. $x$, $b$ için en küçük kareler çözümü, $r$ bu çözümün artığı ve $\theta < \pi/2$ açısı olsun; $\kappa = \kappa_2(A)$ olsun. $\lVert E \rVert_2 \le \varepsilon \lVert A \rVert_2$ ve $\lVert f \rVert_2 \le \varepsilon \lVert b \rVert_2$ koşullarını sağlayan bir $E$ matrisi ve bir $f$ vektörü için $x + \delta x$, $A + E$ ve $b + f$ için en küçük kareler çözümü olsun. O zaman şunlar geçerlidir:
$$ \delta x = A^{+} (f - E x) + (A^{\mathsf T} A)^{-1} E^{\mathsf T} r + O(\varepsilon^{2}) , $$ {#eq:qrl-ls-first-order}
Burada $A^{+} = (A^{\mathsf T} A)^{-1} A^{\mathsf T}$'dir. Ayrıca şu eşitsizlik geçerlidir:
$$ \frac{\lVert \delta x \rVert_2}{\lVert x \rVert_2} \le \varepsilon \Bigl( \frac{2 \kappa}{\cos \theta} + \kappa^{2} \tan \theta \Bigr) + O(\varepsilon^{2}) . $$ {#eq:qrl-ls-perturbation}
:::

::: proof
$0 \le t \le 1$ ve küçük $\varepsilon$ için $A + t E$ matrisi tam sütun rankına sahiptir, bu yüzden $A + t E$ ve $b + t f$ için $x(t)$ çözümü tektir. Bu çözüm, $(A + t E)^{\mathsf T} (A + t E) x(t) = (A + t E)^{\mathsf T} (b + t f)$ normal denklemlerini sağlar. Bu denklemlerin katsayıları $t$'nin polinomlarıdır, bu yüzden $x(t)$, 0 yakınında $t$'nin pürüzsüz bir fonksiyonudur. $t = 0$'da türev almak şunu verir:
$$ A^{\mathsf T} A \, x'(0) + (E^{\mathsf T} A + A^{\mathsf T} E) x = A^{\mathsf T} f + E^{\mathsf T} b . $$
$b - A x = r$ olduğundan bu, $A^{\mathsf T} A \, x'(0) = A^{\mathsf T} (f - E x) + E^{\mathsf T} r$ olur ve $\delta x = x(1) - x(0) = x'(0) + O(\varepsilon^{2})$ eşitliği @eq:qrl-ls-first-order bağıntısını verir.

Sınır için $\lVert A^{+} \rVert_2 = 1/\sigma_n$ ve $\lVert (A^{\mathsf T} A)^{-1} \rVert_2 = 1/\sigma_n^{2}$ olur; burada $\sigma_n$, $A$'nın en küçük tekil değeridir. Böylece şunu buluruz:
$$ \lVert x'(0) \rVert_2 \le \frac{\varepsilon \lVert b \rVert_2 + \varepsilon \lVert A \rVert_2 \lVert x \rVert_2}{\sigma_n} + \frac{\varepsilon \lVert A \rVert_2 \lVert r \rVert_2}{\sigma_n^{2}} . $$
$\lVert x \rVert_2$'ye bölün ve $\kappa = \lVert A \rVert_2 / \sigma_n$ eşitliğini kullanın. @eq:qrl-theta bağıntısına göre $\lVert b \rVert_2 \cos \theta = \lVert A x \rVert_2 \le \lVert A \rVert_2 \lVert x \rVert_2$ ve $\lVert r \rVert_2 = \lVert b \rVert_2 \sin \theta$ olur. Dolayısıyla üç terim en çok $\varepsilon \kappa / \cos \theta$, $\varepsilon \kappa$ ve $\varepsilon \kappa^{2} \tan \theta$ kadardır. $\kappa \le \kappa / \cos \theta$ olduğundan toplam, @eq:qrl-ls-perturbation bağıntısının sağ tarafını aşmaz.
:::

$\kappa^{2} \tan \theta$ terimi $E^{\mathsf T} r$'den gelir: $A$'daki bir değişim görüntü uzayını döndürür ve artık, yeni görüntü uzayında bir bileşen kazanır. Uyum iyi olduğunda sınır yaklaşık $\kappa \varepsilon$ kadardır. Artık büyük olduğunda $\kappa^{2}$ her yöntemde ortaya çıkar, çünkü problemin kendisinde vardır.

## Householder QR ile en küçük kareler

::: algorithm alg:qrl-lsq (Householder QR ile en küçük kareler)
1. $A$'yı @alg:qrl-householder-qr ile ayrıştırın, $v_k$ vektörlerini ve $\beta_k$ sayılarını saklayın
2. $c \leftarrow b$; $k = 1, \dots, n$ için: $I - \beta_k v_k v_k^{\mathsf T}$ matrisini $c$'ye uygulayın
3. $R x = c_{1 : n}$ sistemini geriye doğru yerine koyma ile çözün
4. artığın normu $\lVert c_{n + 1 : m} \rVert_2$ olur
:::

$Q$ matrisi hiç oluşturulmaz ve maliyet baş terim olarak $2 m n^{2} - \tfrac23 n^{3}$ flop'tur. Normal denklemlerin maliyeti $m n^{2} + \tfrac13 n^{3}$'tür; $m \gg n$ olduğunda yaklaşık yarısı kadardır.

::: theorem thm:qrl-ls-backward-stable (Householder QR ile en küçük kareler geriye doğru kararlıdır) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
$A \in \mathbb{R}^{m \times n}$ tam sütun rankına sahip olsun ve $\hat{x}$, @eq:bks-model altında @alg:qrl-lsq ile hesaplansın. O zaman $\hat{x}$, şu problemin kesin en küçük kareler çözümüdür:
$$ \min_{y} \lVert (b + \Delta b) - (A + \Delta A) y \rVert_2 , \qquad \lVert \Delta a_j \rVert_2 \le \tilde{\gamma}_{mn} \lVert a_j \rVert_2 , \quad \lVert \Delta b \rVert_2 \le \tilde{\gamma}_{mn} \lVert b \rVert_2 . $$ {#eq:qrl-ls-backward}
:::

::: proof
2\. adım, 1. adımın $A$'nın sütunlarına uyguladığı hesaplanmış yansımaların aynısını $b$'ye uygular. Yani $b$, @thm:qrl-householder-stable ispatı için bir sütun daha olur ve aynı ortogonal $Q$ kullanılır:
$$ A + \Delta A_1 = Q \begin{bmatrix} \hat{R} \\ 0 \end{bmatrix} , \qquad b + \Delta b = Q \hat{c} , $$
burada $\lVert \Delta a_j^{(1)} \rVert_2 \le \tilde{\gamma}_{mn} \lVert a_j \rVert_2$ ve $\lVert \Delta b \rVert_2 \le \tilde{\gamma}_{mn} \lVert b \rVert_2$ olur. @thm:dls-triangular-backward gereğince 3. adımda hesaplanan $\hat{x}$, $\lvert \Delta R \rvert \le \gamma_n \lvert \hat{R} \rvert$ olmak üzere $(\hat{R} + \Delta R) \hat{x} = \hat{c}_{1 : n}$ denklemini sağlar. Şöyle tanımlayın:
$$ \Delta A = \Delta A_1 + Q \begin{bmatrix} \Delta R \\ 0 \end{bmatrix} , \qquad \text{böylece} \qquad A + \Delta A = Q \begin{bmatrix} \hat{R} + \Delta R \\ 0 \end{bmatrix} . $$
Her $y$ için şu eşitlik geçerlidir:
$$ \lVert (b + \Delta b) - (A + \Delta A) y \rVert_2^{2} = \lVert \hat{c}_{1 : n} - (\hat{R} + \Delta R) y \rVert_2^{2} + \lVert \hat{c}_{n + 1 : m} \rVert_2^{2} , $$
Bunun nedeni $Q$'nun ortogonal olmasıdır; $y = \hat{x}$ için birinci terim 0'dır. $Q [\Delta R; 0]$ matrisinin $j$ sütununun normu en çok $\gamma_n \lVert \hat{r}_j \rVert_2 \le \gamma_n (1 + \tilde{\gamma}_{mn}) \lVert a_j \rVert_2$ kadardır; bu da $\Delta a_j$ için sınırı verir.
:::

Teorem, @eq:qrl-ls-perturbation ile birlikte $\hat{x}$'in hatasını birinci mertebede $u (\kappa / \cos \theta + \kappa^{2} \tan \theta)$'nın bir katıyla sınırlar. Artığın normu küçük olduğunda normal denklemler daha kötü sonuç verir. $A^{\mathsf T} A$'yı kayan noktada oluşturmak, koşul sayısı $\kappa^{2}$ olan bir matriste bağıl büyüklüğü $u$ olan bir hata yapar (@prop:dls-normal-equations-condition). Bu yüzden $\theta$ ne olursa olsun hataları $u \kappa^{2}$ mertebesindedir.

## Deney

`TestLeastSquares` testi, $m = 40$, $n = 10$, $\lVert A \rVert_2 = 1$, $\kappa_2(A) = \kappa$ olan, normu 1 olan bir $x$ çözümüne ve $A$'nın görüntü uzayına ortogonal, normu $\rho$ olan bir $r$ artığına sahip problemler kurar. $b = A x + r$ alır, böylece kesin çözüm bilinir. @fig:qrl-ls-sensitivity, $\rho = 10^{-10}$ ve $\rho = 1$ için bağıl hataları gösteriyor.

Küçük artıkta QR, $u \kappa$ doğrusunu, normal denklemler ise $u \kappa^{2}$ doğrusunu izler: $\kappa = 10^{6}$ iken hatalar $4.0 \cdot 10^{-12}$ ve $1.3 \cdot 10^{-5}$'tir. $\kappa = 10^{9}$ iken $u \kappa^{2} \approx 10^{2}$ olur, hesaplanan $A^{\mathsf T} A$ pozitif tanımlı olmaz ve Cholesky durur. Büyük artıkta iki yöntem de $u \kappa^{2}$ doğrusunu izler ve QR, 1.3 ile 20 arasında bir çarpanla daha iyidir. Test, QR hatasının $100 u (\kappa + \kappa^{2} \rho)$ değerinin altında kaldığını kontrol eder.

::: figure fig:qrl-ls-sensitivity {fig=c3-qrl-ls-sensitivity width=0.95}
$m = 40$ ve $n = 10$ için, en küçük kareler çözümünün bağıl hatası ile $\kappa_2(A)$, ikisi de logaritmik ölçekte. (a) Normu $10^{-10}$ olan artık. (b) Normu 1 olan artık. Siyah noktalar: Householder QR. Renkli noktalar: Cholesky ile normal denklemler. Gri doğrular $u \kappa$ ve $u \kappa^{2}$'dir. Eksik renkli noktalar, Cholesky'nin başarısız olduğu matrisleri gösterir.
:::

## Genişletilmiş sistem

Artık ve çözüm birlikte $r + A x = b$ ve $A^{\mathsf T} r = 0$ denklemlerini sağlar. Bu, kare bir doğrusal denklem sistemidir.

::: definition def:qrl-augmented-system (Genişletilmiş sistem)
$A \in \mathbb{R}^{m \times n}$ ve $\alpha > 0$ olsun. $A$ ve $b$ için en küçük kareler probleminin şu sistemine **genişletilmiş sistem** (augmented system) denir:
$$ K_\alpha \begin{bmatrix} r / \alpha \\ x \end{bmatrix} = \begin{bmatrix} b \\ 0 \end{bmatrix} , \qquad K_\alpha = \begin{bmatrix} \alpha I_m & A \\ A^{\mathsf T} & 0 \end{bmatrix} . $$ {#eq:qrl-augmented}
:::

::: lean def:qrl-augmented-system
:::

Birinci blok satır $r + A x = b$, ikincisi $A^{\mathsf T} r / \alpha = 0$ denklemidir. Dolayısıyla $(r/\alpha, x)$ çifti, @eq:qrl-augmented sistemini ancak ve ancak $x$, $r$ artığına sahip bir en küçük kareler çözümü olduğunda sağlar (@thm:normal-equations).

::: proposition prop:qrl-augmented (Genişletilmiş matrisin spektrumu) {lean="none: the eigenvalues need the singular values of a rectangular matrix with their multiplicities, which Mathlib does not have"}
$m \ge n$ olmak üzere $A \in \mathbb{R}^{m \times n}$ matrisinin tekil değerleri $\sigma_1 \ge \dots \ge \sigma_n$ olsun ve $\alpha > 0$ olsun. Simetrik $K_\alpha$ matrisinin $\alpha$ özdeğeri en az $m - n$ katlıdır; ayrıca $K_\alpha$ şu $2n$ özdeğere sahiptir:
$$ \lambda_i^{\pm} = \frac{\alpha}{2} \pm \sqrt{\frac{\alpha^{2}}{4} + \sigma_i^{2}} \qquad (i = 1, \dots, n) . $$ {#eq:qrl-augmented-eigenvalues}
Dolayısıyla $K_\alpha$, ancak ve ancak $A$ tam sütun rankına sahip olduğunda tekil değildir ve o zaman $m$ pozitif, $n$ negatif özdeğere sahiptir.
:::

::: proof
$A = U \Sigma V^{\mathsf T}$ tam bir tekil değer ayrışımı olsun; $U$'nun sütunları $u_i$, $V$'nin sütunları $v_i$ olsun. $i > n$ için $A^{\mathsf T} u_i = 0$ olur, bu yüzden $K_\alpha (u_i, 0) = (\alpha u_i, 0)$ olur: bunlar $\alpha$ için $m - n$ bağımsız özvektördür. $i \le n$ için $(s u_i, t v_i)$ deneyin. $A v_i = \sigma_i u_i$ ve $A^{\mathsf T} u_i = \sigma_i v_i$ olduğundan
$$ K_\alpha \begin{bmatrix} s u_i \\ t v_i \end{bmatrix} = \begin{bmatrix} (\alpha s + \sigma_i t) u_i \\ \sigma_i s v_i \end{bmatrix} . $$
Bu, $\alpha s + \sigma_i t = \lambda s$ ve $\sigma_i s = \lambda t$ olduğunda, yani $(s, t)$ çifti $\begin{bmatrix} \alpha & \sigma_i \\ \sigma_i & 0 \end{bmatrix}$ matrisinin bir özvektörü olduğunda $\lambda (s u_i, t v_i)$ olur. Bu matrisin özdeğerleri $\lambda^{2} - \alpha \lambda - \sigma_i^{2} = 0$ denkleminin kökleridir ve bunlar @eq:qrl-augmented-eigenvalues bağıntısındaki değerlerdir. Bulunan $m - n + 2n = m + n$ özvektör ortogonaldir, bu yüzden hepsi bunlardır. $\lambda_i^{-}$ kökü ancak ve ancak $\sigma_i = 0$ olduğunda 0'dır, aksi hâlde $\lambda_i^{-} < 0 < \alpha < \lambda_i^{+}$ olur.
:::

$\alpha$'nın seçimi önemlidir. $\alpha = 1$ ve $\lVert A \rVert_2 = 1$ için $\lambda_1^{+} \approx 1.618$ ve $\lvert \lambda_n^{-} \rvert \approx \sigma_n^{2}$ olur, bu yüzden $\kappa_2(K_1) \approx 1.618 \kappa^{2}$ olur; bu, normal denklemler kadar kötüdür. $\alpha = \sigma_n / \sqrt{2}$ için $\lambda_n^{-} = -\alpha$ ve $\kappa_2(K_\alpha) \approx \sqrt{2} \kappa$ olur [@bjorck1996, Bölüm 2]. `TestAugmentedEigenvalues` testi, $\kappa = 100$ için $\kappa_2(K_\alpha) = 141.9$ bulur.

Genişletilmiş sistem $A^{\mathsf T} A$'yı oluşturmaz. Seyrek $A$ için $K_\alpha$ seyrek kalır ve Bölüm 3'teki pivotlamayla yapılan seyrek bir $L D L^{\mathsf T}$ ayrışımı onu çözer.

::: check chk:qrl-ls-condition
1. $b \in \operatorname{range}(A)$ için $\theta$ nedir ve @eq:qrl-ls-perturbation sınırı nedir?
2. @thm:qrl-ls-backward-stable ispatı, $A$'nın sütunları ve $b$ için neden aynı $Q$'yu gerektirir?
3. $\alpha = 1$ ve $\sigma_n = 10^{-3}$ ile $\lambda_n^{-}$ özdeğeri iki basamak hassasiyetle nedir?
:::
