---
title: "Analitik aileler"
source: content/N12-spectral-theory/07-perturbation-theory/06-krel-analytic.md
source_hash: "0d92b269"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:krel-analytic-family ((A) tipi analitik aile)
$D \subset \mathbb{C}$ açık ve bağlantılı olsun. Kapalı operatörlerin bir $T(\beta)$, $\beta \in D$, ailesinde bütün $T(\beta)$'ların tanım kümesi aynı $D_0$ ise ve her $x \in D_0$ için $\beta \mapsto T(\beta) x$, $D$ üzerinde analitikse, bu aileye **(A) tipi analitik aile** (analytic family of type (A)) denir. $D$, $\mathbb{R}$ ile kesişiyorsa ve her gerçek $\beta \in D$ için $T(\beta)$ öz-eşlenikse aile öz-eşleniktir.
:::

$A$ öz-eşlenik, $B$ simetrik olsun ve @eq:krel-relative geçerli olsun. $|\beta| a < 1$ için $\lVert A u \rVert \le \lVert (A + \beta B) u \rVert + |\beta| (a \lVert A u \rVert + b \lVert u \rVert)$'dir, dolayısıyla $A$'nın ve $A + \beta B$'nin grafik normları denktir ve $A + \beta B$, $D(A)$ üzerinde kapalıdır. Demek ki $A + \beta B$, $|\beta| < 1/a$, (A) tipi bir analitik ailedir ve @thm:krel-kato-rellich gereğince öz-eşleniktir.

::: theorem thm:krel-rellich (Rellich teoremi)
$T(\beta)$, $D$ üzerinde (A) tipi öz-eşlenik bir analitik aile olsun, $\beta_0 \in D$ gerçek olsun ve $E_0$, $T(\beta_0)$'ın katlılığı $1$ olan, özvektörü $\psi_0$ olan yalıtılmış bir özdeğeri olsun. O zaman $\beta_0$ çevresinde bir $U$ diski, bir $\varepsilon > 0$ ve $E(\beta_0) = E_0$, $\psi(\beta_0) = \psi_0$, $\psi(\beta) \ne 0$ ve $T(\beta) \psi(\beta) = E(\beta) \psi(\beta)$'yı sağlayan $E \colon U \to \mathbb{C}$ ve $\psi \colon U \to \mathcal{H}$ analitik fonksiyonları vardır. $\beta \in U$ için $E(\beta)$, $\sigma(T(\beta))$'nın $|z - E_0| < \varepsilon$ olan biricik $z$ noktasıdır. Gerçek $\beta$ için gerçektir ve katlılığı $1$'dir.
:::

::: proof
*Rezolvent.* $z_0 \in \rho(T(\beta_0))$'ı sabit tutun ve $R_0(z) = (z - T(\beta_0))^{-1}$ yazın. Her $\beta$ için $T(\beta) R_0(z_0)$ kapalıdır ve $\mathcal{H}$'nin tümü üzerinde tanımlıdır, dolayısıyla kapalı grafik teoremi (@thm:omap-closed-graph) gereğince sınırlıdır. Her $\beta \mapsto F(\beta) y = T(\beta) R_0(z_0) y$ analitiktir, dolayısıyla $D$'deki kapalı diskler üzerinde sınırlıdır ve Banach-Steinhaus teoremi (@thm:omap-banach-steinhaus) gereğince $\lVert F(\beta) \rVert$ de öyledir. $F(\beta) y = \frac{1}{2\pi i} \oint F(\zeta) y \, \frac{d\zeta}{\zeta - \beta}$ Cauchy formülü her $y$ için geçerlidir ve bu sınırla birlikte $F$'nin fark bölümlerinin normda yakınsadığını gösterir, dolayısıyla $F$ normda analitiktir. $\Gamma$, $|z - E_0| = \varepsilon$ çemberi olsun; $\varepsilon$, kapalı diskte $\sigma(T(\beta_0))$'ın biricik noktası $E_0$ olacak kadar küçük olsun. $z \in \Gamma$ için şöyle tanımlayın:
$$ K(\beta, z) = \big( F(\beta) - F(\beta_0) \big) \big( I + (z_0 - z) R_0(z) \big) = \big( T(\beta) - T(\beta_0) \big) R_0(z) . $$
Bu, $\beta$'ya göre analitik, $z$'ye göre süreklidir ve $K(\beta_0, z) = 0$'dır, dolayısıyla $z \in \Gamma$ ve $\beta_0$ çevresindeki bir $U$ diskindeki $\beta$ için $\lVert K(\beta, z) \rVert \le \frac12$'dir. $D_0$ üzerinde $z - T(\beta) = (I - K(\beta, z)) (z - T(\beta_0))$'dır, dolayısıyla $\Gamma \subset \rho(T(\beta))$'dır ve
$$ R(\beta, z) = R_0(z) \big( I - K(\beta, z) \big)^{-1} , $$
Neumann serisi gereğince $\beta$'ya göre normda analitiktir ve $z$'ye göre süreklidir.

*Özdeğer.* $P(\beta) = \frac{1}{2\pi i} \oint_\Gamma R(\beta, z) \, dz$ Riesz izdüşümü $\beta$'ya göre analitiktir ve $P(\beta_0)$, @prop:krel-riesz-projection gereğince $\mathbb{C} \psi_0$ üzerine izdüşümdür. $U$ küçültüldükten sonra $\lVert P(\beta) - P(\beta_0) \rVert < 1$'dir ve @thm:krel-stability teoreminin ispatındaki argüman $\dim \operatorname{ran} P(\beta) = 1$ verir. $\psi(\beta) = P(\beta) \psi_0$ olsun. Analitiktir, $\psi(\beta_0) = \psi_0$'dır ve daha küçük bir $U$ üzerinde $\psi(\beta) \ne 0$'dır. @prop:krel-riesz-projection önermesinin 1. ve 2. maddeleri gereğince $\operatorname{ran} P(\beta) = \mathbb{C} \psi(\beta)$, $D_0$'da yatar ve $T(\beta)$ altında değişmezdir; $\sigma(T(\beta))$'nın $\Gamma$'nın içindeki parçası da $T(\beta)$'nın bu uzay üzerindeki tek bir $E(\beta)$ özdeğeridir. @prop:krel-riesz-projection önermesinin 1. maddesindeki gibi $T(\beta) P(\beta) = \frac{1}{2\pi i} \oint_\Gamma z R(\beta, z) \, dz$'dir ve bu analitiktir, dolayısıyla
$$ E(\beta) = \frac{\langle \psi_0, T(\beta) P(\beta) \psi_0 \rangle}{\langle \psi_0, P(\beta) \psi_0 \rangle} $$
analitiktir. Payda daha küçük bir $U$ üzerinde $0$ değildir, çünkü $\lVert \psi_0 \rVert^2$'ye yakınsar. Gerçek $\beta$ için $T(\beta)$ öz-eşleniktir, dolayısıyla $E(\beta)$ gerçektir ve $P(\beta)$, 3. madde gereğince $\ker(T(\beta) - E(\beta))$ üzerine izdüşümdür, dolayısıyla katlılık $1$'dir.
:::

İspat ayrıca, $T(\beta_0) R_0(z) = z R_0(z) - I$ olduğundan, $T(\beta_0) P(\beta) = \frac{1}{2\pi i} \oint_\Gamma (z R_0(z) - I) (I - K(\beta, z))^{-1} \, dz$'nin normda analitik olduğunu gösterir. Demek ki $T(\beta_0) \psi(\beta) = T(\beta_0) P(\beta) \psi_0$ analitiktir ve $\psi$, $T(\beta_0)$'ın grafik normuyla $D_0$'ın içine analitiktir.

## Rayleigh-Schrödinger serisi

$H_0$ öz-eşlenik ve rezolventi kompakt olsun. @thm:spub-compact-resolvent gereğince, $\lambda_k$ özdeğerleriyle, $\psi_k$, $k \ge 0$, özvektörlerinden oluşan ortonormal bir tabanı vardır. $\lambda_0$ basit olsun ve $B$ simetrik ve $H_0$-sınırlı olsun. $H_0 + \beta B$'nin $\lambda_0$ yakınındaki özdeğerinin $E(\beta) = \sum_{j \ge 0} E_j \beta^j$ Taylor serisine **Rayleigh-Schrödinger serisi** (Rayleigh-Schrödinger series) denir.

::: proposition prop:krel-rayleigh-schrodinger (İlk iki terim)
Bu durumda $H_0 + \beta B$'nin $E(0) = \lambda_0$ olan $E(\beta)$ özdeğeri $\beta = 0$ yakınında analitiktir ve
$$ E_1 = \langle \psi_0, B \psi_0 \rangle , \qquad E_2 = - \sum_{k \ge 1} \frac{|\langle \psi_k, B \psi_0 \rangle|^2}{\lambda_k - \lambda_0} . $$ {#eq:krel-second-order}
:::

::: proof
$H_0 + \beta B$ ailesine uygulanan @thm:krel-rellich gereğince $E$ ve $\psi$, $0$ yakınında analitiktir. $\langle \psi_0, \psi(0) \rangle = 1$ olduğundan $\varphi(\beta) = \psi(\beta) / \langle \psi_0, \psi(\beta) \rangle$, $0$ yakınında analitiktir ve $\langle \psi_0, \varphi(\beta) \rangle = 1$'dir. Grafik normuyla $D(H_0)$'ın içine analitiktir ve $B$ bu uzay üzerinde sınırlıdır, dolayısıyla $B \varphi(\beta)$ analitiktir ve Taylor katsayıları, $B$'nin $\varphi$'nin katsayılarına uygulanmasıyla elde edilir. $\langle \psi_0, \varphi_1 \rangle = 0$ olmak üzere $\varphi(\beta) = \psi_0 + \beta \varphi_1 + O(\beta^2)$ yazın. $(H_0 + \beta B) \varphi = E \varphi$'nin $\psi_k$ ile iç çarpımını alın ve $\langle \psi_k, H_0 \varphi \rangle = \lambda_k \langle \psi_k, \varphi \rangle$'yi kullanın:
$$ (E(\beta) - \lambda_k) \langle \psi_k, \varphi(\beta) \rangle = \beta \langle \psi_k, B \varphi(\beta) \rangle . $$
$k = 0$ için bu, $E(\beta) - \lambda_0 = \beta \langle \psi_0, B \varphi(\beta) \rangle$'dir ve $\beta$ ile $\beta^2$ mertebeli terimler $E_1 = \langle \psi_0, B \psi_0 \rangle$ ve $E_2 = \langle \psi_0, B \varphi_1 \rangle = \langle B \psi_0, \varphi_1 \rangle$ verir. $k \ge 1$ için $\beta$ mertebeli terimler $(\lambda_0 - \lambda_k) \langle \psi_k, \varphi_1 \rangle = \langle \psi_k, B \psi_0 \rangle$ verir, dolayısıyla
$$ \varphi_1 = - \sum_{k \ge 1} \frac{\langle \psi_k, B \psi_0 \rangle}{\lambda_k - \lambda_0} \, \psi_k , $$
ve $\langle B \psi_0, \varphi_1 \rangle$, @eq:krel-second-order eşitliğidir.
:::

Temel durum için $\lambda_k > \lambda_0$'dır, dolayısıyla $E_2 \le 0$'dır.

::: proposition prop:krel-hellmann-feynman (Hellmann-Feynman teoremi)
$A$ ve $B$, @thm:krel-kato-rellich teoremindeki gibi olsun; $E(\beta)$ ve $\psi(\beta)$, $A + \beta B$ ailesi için @thm:krel-rellich teoremindeki gibi olsun. O zaman gerçek $\beta \in U$ için
$$ E'(\beta) = \frac{\langle \psi(\beta), B \psi(\beta) \rangle}{\lVert \psi(\beta) \rVert^2} . $$
:::

Bu, **Hellmann-Feynman teoremi**dir; @exr:krel-hellmann-feynman onu ispatlar.

## Kesişmeler

::: example ex:krel-crossing (Bir kesişme ve bir kaçınılan kesişme)
$\gamma \ge 0$ olsun ve şu aileyi alın:
$$ T(\beta) = \begin{pmatrix} \beta & \gamma \\ \gamma & -\beta \end{pmatrix} \quad \text{uzay: } \mathbb{C}^2 , \qquad \text{özdeğerleri: } \pm \sqrt{\beta^2 + \gamma^2} . $$
$\gamma = 0$ için $\beta$ ve $-\beta$ özdeğerleri analitiktir ve $\beta = 0$'da kesişir; orada $0$ özdeğerinin katlılığı $2$'dir. @thm:krel-rellich orada uygulanamaz, ama dallar analitiktir. $\gamma > 0$ için özdeğerler $\mathbb{R}$ üzerinde hiç buluşmaz: $\beta = 0$'daki aralık $2\gamma$'dır; bu, bir kaçınılan kesişmedir (@fig:krel-crossing). Ama $\sqrt{\beta^2 + \gamma^2}$'nin, iki özdeğerin buluştuğu $\beta = \pm i\gamma$'da dallanma noktaları vardır, dolayısıyla $0$'daki Taylor serisinin yakınsaklık yarıçapı $\gamma$'dır. Küçük bir aralık, küçük bir yakınsaklık diski demektir.
:::

::: figure fig:krel-crossing {fig=n12-krel-crossing width=0.95}
@ex:krel-crossing örneğindeki özdeğerler, gerçek $\beta$'ya göre. (a) $\gamma = 0$ için $\pm\beta$ doğruları $\beta = 0$'da kesişir. (b) $\gamma = 0.3$ için $\pm\sqrt{\beta^2 + \gamma^2}$ eğrileri $\beta = 0$'da $2\gamma$ aralığını korur; kesikli doğrular (a) panelinin eğrileridir.
:::

::: check chk:krel-analytic
1. $T(\beta) = \operatorname{diag}(0, 1) + \beta \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ olsun. $0$ yakınındaki özdeğer için $E_1$ ve $E_2$'yi @eq:krel-second-order formülünden bulun ve bunları $\frac12 (1 - \sqrt{1 + 4\beta^2})$ kesin özdeğeriyle karşılaştırın.
2. $\gamma > 0$ ile @ex:krel-crossing örneğindeki aile için, $\sqrt{\beta^2 + \gamma^2}$'nin $0$'daki serisi hangi gerçek $\beta$'nın ötesinde ıraksar?
:::
