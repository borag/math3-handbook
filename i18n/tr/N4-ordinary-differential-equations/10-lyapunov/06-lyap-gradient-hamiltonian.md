---
title: Gradyan ve Hamilton sistemleri
source: content/N4-ordinary-differential-equations/10-lyapunov/06-lyap-gradient-hamiltonian.md
source_hash: "43ae6cab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çoğu sistem için bir Lyapunov fonksiyonu bulmak zordur. İki geniş sistem sınıfı ise yanında bir Lyapunov fonksiyonuyla gelir. Gradyan sisteminde alan, bir $V$ fonksiyonunun eğimi boyunca aşağı doğru işaret eder, bu yüzden $V$ her çözüm boyunca azalır. Hamilton sisteminde alan, bir $H$ fonksiyonunun düzey kümeleri boyunca ilerler, bu yüzden $H$ sabit kalır. Sarkaç ikinci sınıfa aittir ve sürtünme onu birinci sınıfa doğru iter.

## Gradyan sistemleri

::: definition def:lyap-gradient-system (Gradyan sistemi)
$V \colon W \to \mathbb{R}$, $W \subseteq \mathbb{R}^n$ açık kümesinde $C^2$ sınıfından olsun.
$$ \mathbf{x}' = -\nabla V(\mathbf{x}) $$ {#eq:lyap-gradient}
sistemine $V$'nin **gradyan sistemi** (gradient system) denir.
:::

::: lean def:lyap-gradient-system
:::

$-\nabla V$ alanı $C^1$ sınıfındandır, bu yüzden çözümler vardır ve tektir. Denge noktaları, [[gradient|gradyan]]ın sıfır olduğu kritik noktalardır, yani $V$'nin kritik noktalarıdır. @eq:lyap-vdot gereğince şu eşitlik geçerlidir:
$$ \dot V = \nabla V \cdot (-\nabla V) = -\lVert \nabla V \rVert^2 , $$ {#eq:lyap-gradient-vdot}
ve bu, denge noktası olmayan her noktada negatiftir. Bir regüler noktada alan, $V$'nin o noktadan geçen düzey kümesine ortogonaldir ve daha küçük değerlere doğru işaret eder.

::: proposition prop:lyap-gradient (Gradyan sisteminin özellikleri)
$\mathbf{x}' = -\nabla V(\mathbf{x})$, $W$ üzerinde bir gradyan sistemi olsun.

1. Denge noktası olmayan her çözüm boyunca $V$ kesin azalandır. Özel olarak sistemin, denge noktaları dışında periyodik çözümü yoktur.
2. $\mathbf{p}$, $V$'nin kesin bir yerel minimumu ise ve $V$'nin $\mathbf{p}$ yakınında başka kritik noktası yoksa, $\mathbf{p}$ asimptotik kararlıdır.
3. Bir çözüm tüm $t \ge 0$ için $W$'nin kompakt bir alt kümesinde kalıyorsa, onun her limit noktası bir denge noktasıdır.
:::

::: proof
1. $\nabla V \ne \mathbf{0}$ olan bir noktadan geçen çözüm, teklik gereğince hiçbir zaman bir denge noktasına ulaşmaz. Bu yüzden @eq:lyap-gradient-vdot her anda negatiftir ve $V(\mathbf{x}(t))$ kesin azalandır. $T > 0$ periyotlu bir periyodik çözüm için $V(\mathbf{x}(T)) = V(\mathbf{x}(0))$ olurdu.

2. $W$ içinde $\mathbf{p}$ merkezli bir $B_r$ yuvarı seçin. Bu yuvar üzerinde $\mathbf{x} \ne \mathbf{p}$ için $V(\mathbf{x}) > V(\mathbf{p})$ ve $\nabla V(\mathbf{x}) \ne \mathbf{0}$ olsun. O zaman @eq:lyap-gradient-vdot gereğince $V - V(\mathbf{p})$, $B_r$ üzerinde $\mathbf{p}$ noktasında kesin bir Lyapunov fonksiyonudur. @thm:lyap-asymptotic uygulanır.

3. $\mathbf{x}(t)$, $K$ kompakt kümesinde kalsın. @thm:lyap-lasalle ispatındaki gibi, $V(\mathbf{x}(t))$ bir $L$ limitine azalır, $\omega(\boldsymbol{\xi})$ üzerinde $V = L$ olur ve $\omega(\boldsymbol{\xi})$ değişmez olduğundan (@lem:lyap-limit-set) $\omega(\boldsymbol{\xi})$'nin her noktasında $\dot V = 0$ olur. @eq:lyap-gradient-vdot gereğince orada $\nabla V = \mathbf{0}$ olur.
:::

::: lean prop:lyap-gradient
:::

Bir $\mathbf{p}$ denge noktasındaki doğrusallaştırma $A = -D^2 V(\mathbf{p})$'dir, yani $V$'nin [[hessian-matrix|Hesse matrisi]]nin eksilisidir. Bu matris simetriktir (@prop:hessian-symmetric), bu yüzden özdeğerleri gerçektir. Dolayısıyla bir gradyan sisteminde, Hesse matrisinin tersinir olduğu bir denge noktasının yakınında spiral ve merkez bulunmaz. Hesse matrisi pozitif tanımlı olduğunda $\mathbf{p}$ kesin bir yerel minimumdur (@thm:second-derivative-test-rn) ve $A$'nın tüm özdeğerleri negatiftir.

::: example ex:lyap-gradient-two-wells (İki kuyu)
$\mathbb{R}^2$ üzerinde $V = x_1^4 - 2 x_1^2 + x_2^2$ alın. Gradyan sistemi şudur:
$$ x_1' = 4 x_1 - 4 x_1^3 , \qquad x_2' = -2 x_2 . $$
Kritik noktalar $\mathbf{0}$ ve $(\pm 1, 0)$'dır. $(\pm 1, 0)$ noktalarında Hesse matrisi $\operatorname{diag}(8, 2)$'dir, bu yüzden bu noktalar $V = -1$ olan kesin minimumlardır ve asimptotik kararlıdır. $\mathbf{0}$ noktasında Hesse matrisi $\operatorname{diag}(-4, 2)$'dir ve doğrusallaştırma $\operatorname{diag}(4, -2)$ bir eyerdir.

Burada iki denklem birbirine bağlı değildir ve havzaları tam olarak bulabiliriz. $x_1' = 4 x_1 (1 - x_1^2)$ denkleminin faz doğrusu (@thm:foe-phase-line), $x_1(0) > 0$ olduğunda $x_1(t) \to 1$ ve $x_1(0) < 0$ olduğunda $x_1(t) \to -1$ olduğunu gösterir. Ayrıca $x_2(t) = x_2(0) e^{-2t} \to 0$ olur. Böylece $(1, 0)$ noktasının çekim havzası $x_1 > 0$ yarı düzlemidir, $(-1, 0)$ noktasının çekim havzası $x_1 < 0$ yarı düzlemidir. $x_2$ ekseni üzerindeki çözümler eyere yakınsar. @fig:lyap-gradient yörüngeleri gösteriyor.
:::

::: figure fig:lyap-gradient {fig=n4-lyap-gradient width=1.0}
$V = x_1^4 - 2 x_1^2 + x_2^2$ fonksiyonunun gradyan sistemi. $V$'nin düzey eğrileri $V = -0.75, -0.4, 0, 0.6, 1.6$ için çizilmiştir ve $V = 0$ eğrisi, $\mathbf{0}$ noktasındaki eyerden geçen bir sekizdir. Yörüngeler (vurgu renginde) düzey eğrilerini dik açıyla keser ve kendi taraflarındaki minimuma doğru iner. $x_2$ ekseni iki havzayı ayırır.
:::

## Hamilton sistemleri

$n = 2m$ olsun ve $\mathbf{x} = (\mathbf{u}, \mathbf{v})$ yazın, burada $\mathbf{u}, \mathbf{v} \in \mathbb{R}^m$. Mekanikte $\mathbf{u}$ konumları, $\mathbf{v}$ momentumları tutar. $0$ ve $I$ blokları $m \times m$ boyutlu olmak üzere şu matris olsun:
$$ J = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix} , $$
O zaman $J^{\mathsf T} = -J$ olur.

::: definition def:lyap-hamiltonian (Hamilton sistemi)
$H \colon W \to \mathbb{R}$, $W \subseteq \mathbb{R}^{2m}$ açık kümesinde $C^2$ sınıfından olsun.
$$ \mathbf{x}' = J \nabla H(\mathbf{x}) , \qquad \text{yani} \qquad \mathbf{u}' = \frac{\partial H}{\partial \mathbf{v}} , \quad \mathbf{v}' = -\frac{\partial H}{\partial \mathbf{u}} , $$ {#eq:lyap-hamiltonian}
sistemine $H$'nin **Hamilton sistemi** (Hamiltonian system) denir. $H$ fonksiyonu onun Hamiltoniyenidir.
:::

::: lean def:lyap-hamiltonian
:::

$x_1' = x_2$, $x_2' = -\sin x_1$ sarkacı, $m = 1$ ile $H = \frac12 x_2^2 + 1 - \cos x_1$ enerjisinin Hamilton sistemidir. Düzlemde $J \nabla H$, gradyanın dik açıyla döndürülmüş hâlidir, bu yüzden alan $H$'nin düzey eğrilerine teğettir.

::: proposition prop:lyap-hamiltonian (Hamilton sisteminin özellikleri)
$\mathbf{x}' = J \nabla H(\mathbf{x})$, $W$ üzerinde bir Hamilton sistemi olsun.

1. $H$ bir [[first-integral|ilk integral]]dir: her çözüm boyunca sabittir.
2. $\mathbf{p}$, $H$'nin kesin bir yerel minimumu ya da kesin bir yerel maksimumu ise, $\mathbf{p}$ bir denge noktasıdır ve kararlıdır ama asimptotik kararlı değildir.
:::

::: proof
1. @eq:lyap-vdot gereğince $\dot H = \nabla H \cdot J \nabla H = \nabla H^{\mathsf T} J \nabla H$ olur. Bu sayı kendi devriğine, yani $\nabla H^{\mathsf T} J^{\mathsf T} \nabla H = -\dot H$ değerine eşittir, bu yüzden $\dot H = 0$ olur.

2. Bir yerel ekstremumda $\nabla H(\mathbf{p}) = \mathbf{0}$ olur, bu yüzden $\mathbf{p}$ bir denge noktasıdır. $\mathbf{p}$ kesin bir yerel minimum olsun. $\mathbf{p}$ merkezli bir $B_r$ yuvarı üzerinde $H - H(\mathbf{p})$ fonksiyonu $\mathbf{p}$ dışında pozitiftir ve çözümler boyunca türevi $0$'dır. Yani bir Lyapunov fonksiyonudur ve @thm:lyap-stability gereğince $\mathbf{p}$ kararlıdır. Kesin bir maksimum için, o da çözümler boyunca sabit olan $H(\mathbf{p}) - H$ kullanın.

$\mathbf{p}$'nin asimptotik kararlı olduğunu, $B_\eta$ içinden başlayan her çözümün $\mathbf{p}$'ye yakınsadığını varsayalım. $\boldsymbol{\xi} \in B_\eta$ için $H(\boldsymbol{\xi}) = H(\varphi_t(\boldsymbol{\xi})) \to H(\mathbf{p})$ olur, yani $H(\boldsymbol{\xi}) = H(\mathbf{p})$ olur. $\mathbf{p}$'ye yakın $\boldsymbol{\xi} \ne \mathbf{p}$ için bu, kesin ekstremumla çelişir.
:::

::: lean prop:lyap-hamiltonian
:::

Önerme, doğrusallaştırmadan daha fazlasını söyler. Bir denge noktasında doğrusallaştırma $A = J \, D^2 H(\mathbf{p})$'dir. $m = 1$ için izi $0$'dır, bu yüzden özdeğerleri $\pm \lambda$ biçimindedir ve $\lambda$ gerçek ya da saf sanaldır. Hesse matrisi tanımlı olduğunda özdeğerler saf sanaldır ve doğrusallaştırma karar vermez (Kısım 10.1). $J \nabla H$'nin diverjansı da $0$'dır, bu yüzden @thm:dep-liouville gereğince her zaman-$t$ dönüşümünün türevinin determinantı $1$'dir: akış alanı korur.

::: example ex:lyap-double-well (Çift kuyudaki parçacık)
$H = \frac12 x_2^2 + \frac14 x_1^4 - \frac12 x_1^2$ alın. Hamilton sistemi şudur:
$$ x_1' = x_2 , \qquad x_2' = x_1 - x_1^3 . $$
Bu sistem, $x_1 = \pm 1$ noktalarında iki kuyusu olan $\frac14 x_1^4 - \frac12 x_1^2$ potansiyelindeki bir parçacığı anlatır. Denge noktaları $\mathbf{0}$ ve $(\pm 1, 0)$'dır. $(\pm 1, 0)$ noktalarında $H$'nin Hesse matrisi $\operatorname{diag}(2, 1)$'dir, bu yüzden bu noktalar $H = -\frac14$ olan kesin minimumlardır. @prop:lyap-hamiltonian gereğince kararlıdırlar ve asimptotik kararlı değildirler. Doğrusallaştırmalarının özdeğerleri $\pm i\sqrt2$'dir.

$\mathbf{0}$ noktasında doğrusallaştırma $x_1' = x_2$, $x_2' = x_1$ olur ve özdeğerleri $\pm 1$'dir, bu yüzden $\mathbf{0}$ kararsızdır. Her yörünge $H$'nin bir düzey kümesinde yer alır. $-\frac14 < c < 0$ için $H = c$ düzey kümesi, her kuyuda bir tane olmak üzere iki kapalı eğriden oluşur. $c > 0$ için ise iki kuyuyu birden çevreleyen tek bir kapalı eğridir. Alan bu eğriler üzerinde sıfırlanmaz, bu yüzden her biri bir periyodik yörüngedir. @fig:lyap-hamiltonian bunları gösteriyor. @fig:lyap-gradient ile karşılaştırın: aynı türden bir fonksiyonun gradyan sisteminde yörüngeler düzey eğrilerini keser, Hamilton sisteminde ise eğriler boyunca ilerler.
:::

::: figure fig:lyap-hamiltonian {fig=n4-lyap-hamiltonian width=1.0}
$H = \frac12 x_2^2 + \frac14 x_1^4 - \frac12 x_1^2$ fonksiyonunun Hamilton sistemi. Yörüngeler, iki kuyunun içinde $H = -0.2$ ve $-0.1$, her ikisini çevreleyen $H = 0.15$ ve $0.6$ düzey eğrileridir. Saat yönünde ilerlerler. $H = 0$ sekizi (vurgu renginde), $\mathbf{0}$ noktasındaki eyerden ve $t \to \infty$ ile $t \to -\infty$ iken ona yakınsayan iki yörüngeden oluşur.
:::

Sürtünme, bir Hamilton sistemini $H$'nin azaldığı bir sisteme dönüştürür. @ex:lyap-damped-pendulum içindeki sönümlü sarkaç için $\dot H = -b x_2^2$ olur ve kararlı denge noktası asimptotik kararlı hâle gelir.

::: pitfall pit:lyap-euler-energy (Sayısal bir yöntem kararlılığı değiştirebilir)
Bir Hamilton sisteminin hesaplanmış yörüngesi $H$'yi sabit tutmak zorunda değildir. $x_1' = x_2$, $x_2' = -x_1$ için $h$ adımlı Euler yönteminin bir adımı $(x_1, x_2)$ noktasını $(x_1 + h x_2, x_2 - h x_1)$ noktasına götürür. Kısa bir hesap $(x_1 + h x_2)^2 + (x_2 - h x_1)^2 = (1 + h^2)(x_1^2 + x_2^2)$ verir. Böylece hesaplanan noktalar dışa doğru spiral çizer ve kararlı merkez kararsız görünür. Klasik Runge-Kutta yöntemi (@alg:foe-rk4) $H$'yi çok daha az değiştirir ama onu da tam olarak korumaz. Hesaplanmış bir yörüngenin resmine güvenmeden önce yörünge boyunca $H$'nin değerini kontrol edin.
:::

::: check chk:lyap-gradient-hamiltonian
1. $x_1' = -2 x_1$, $x_2' = -4 x_2$ bir gradyan sistemi midir? $x_1' = x_2$, $x_2' = -x_1$ bir gradyan sistemi midir?
2. $x_1' = x_2$, $x_2' = -x_1 + x_1^2$ için bir $H$ Hamiltoniyeni bulun. Hangi denge noktaları kararlıdır?
3. Bir gradyan sisteminin bir denge noktasındaki doğrusallaştırmasının özdeğerleri $\pm i$ olabilir mi?
:::
