---
title: "Alıştırmalar"
source: content/N12-spectral-theory/12-scattering/exercises.md
source_hash: "ec8a7351"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:scat-free {level=1}
$\Omega_\pm(H_0, H_0) = I$ ve $S = I$ olduğunu gösterin.
:::

::: exercise exr:scat-delta-unitarity {level=1}
Nokta etkileşimi için $|r|^2 + |t|^2 = 1$ olduğunu doğrudan @prop:scat-delta önermesinin formüllerinden kontrol edin.
:::

::: exercise exr:scat-square-barrier {level=1}
$V$, $(-a, a)$ üzerinde $V_0 > 0$, başka yerlerde $0$ olsun ve $k^2 > V_0$ olsun. $|t(k)|^2$'yi @ex:scat-square-well örneğinden bulun ve engelin üstünde, engelin saydam olduğu enerjileri bulun.
:::

::: exercise exr:scat-gaussian {level=1}
$L^2(\mathbb{R})$ üzerinde $\varphi(x) = e^{-x^2/2}$ olsun. $u(t, x) = (1 + 2it)^{-1/2} e^{-x^2/(2(1 + 2it))}$'nin, $u(0) = \varphi$ ile $iu_t + u_{xx} = 0$ denklemini çözdüğünü, dolayısıyla $u(t) = e^{-itH_0} \varphi$ olduğunu gösterin. $|u(t, x)|^2$'yi ve $\lVert u(t) \rVert_\infty$'u bulun.
:::

::: exercise exr:scat-unitary-change {level=2}
$U$ üniter olsun. $\Omega_\pm(U H U^*, U H_0 U^*)$'ın ancak ve ancak $\Omega_\pm(H, H_0)$ varsa var olduğunu ve o zaman $U \Omega_\pm(H, H_0) U^*$'a eşit olduğunu gösterin.
:::

::: exercise exr:scat-commutes {level=2}
$\Omega = \Omega_\pm$ var olsun. Her sınırlı Borel $f$ fonksiyonu için $f(H) \Omega = \Omega f(H_0)$ olduğunu, önce $g \in L^1(\mathbb{R})$ ile $f = \hat g$ için @thm:scat-intertwining teoreminin 2. maddesinden, gösterin. $S$'nin $H_0$'ın her spektral izdüşümüyle değişmeli olduğunu ve $D(H_0)$'ı kendi içine götürdüğünü çıkarın.
:::

::: exercise exr:scat-pole-bound {level=2}
$\alpha < 0$ olsun. $t$'nin $k = i|\alpha|/2$ kutbunda, @prop:scat-delta önermesindeki aynı eşlemeyle devam ettirilen $f_+(x, k)$ Jost çözümünün, özdeğeri $-\alpha^2/4$ olan bir özfonksiyonun, $e^{-|\alpha| |x|/2}$'nin bir katı olduğunu gösterin. $\alpha > 0$ için kutup neden özdeğer vermez?
:::

::: exercise exr:scat-constant {level=2}
$c \ne 0$ olsun. Her öz-eşlenik $H_0$ için $\Omega_\pm(H_0 + c, H_0)$'ın var olmadığını gösterin. @thm:scat-cook teoreminin hangi varsayımı bozulur?
:::

::: exercise exr:scat-transport {level=2}
$L^2(\mathbb{R})$ üzerinde, $H^1(\mathbb{R})$ üzerinde $H_0 = -i \frac{d}{dx}$ ve $V$ gerçek, sınırlı ve integrallenebilir olmak üzere $H = H_0 + V$ olsun. $(e^{-itH} \varphi)(x) = e^{-i \int_{x - t}^x V} \varphi(x - t)$ olduğunu, $\Omega_\pm$'nin $e^{i \int_x^{\pm\infty} V}$ ile çarpmalar olduğunu ve $S = e^{-i \int_{\mathbb{R}} V} I$ olduğunu gösterin.
:::

::: exercise exr:scat-factorization {level=3}
$H^1(\mathbb{R})$ üzerinde $A = \frac{d}{dx} + \tanh x$ ve $H = -\frac{d^2}{dx^2} - 2 \operatorname{sech}^2 x$ olsun.

1. $A^* A = H + 1$ ve $A A^* = H_0 + 1$ olduğunu gösterin.
2. $A^*$'ın, $-u'' = k^2 u$'nun çözümlerini $-u'' - 2 \operatorname{sech}^2 x \, u = k^2 u$'nun çözümlerine götürdüğünü gösterin ve $f_\pm$'yi bulun.
3. @prop:scat-reflectionless önermesini çıkarın ve $\ker A = \mathbb{C} \operatorname{sech} x$'in bağlı durum olduğunu gösterin.
:::

::: exercise exr:scat-chain-rule {level=3}
$\Omega_\pm(A, B)$ ve $\Omega_\pm(B, C)$ var olsun. $\Omega_\pm(A, C)$'nin var olduğunu ve $\Omega_\pm(A, B) \Omega_\pm(B, C)$'ye eşit olduğunu gösterin. $\Omega_+(A, B)$ ve $\operatorname*{s-lim}_{t \to \infty} e^{itB} e^{-itA} P_{ac}(A)$ varsa, $B$'nin spektrumu saf mutlak sürekli olduğunda $\operatorname{ran} \Omega_+(A, B) = \mathcal{H}_{ac}(A)$ olduğunu gösterin.
:::

::: exercise exr:scat-cook-power {level=3}
$\mathbb{R}^3$ üzerinde $\beta > 1$ ile $|V(x)| \le C (1 + |x|)^{-\beta}$ ve $V$ gerçek olsun.

1. $\varphi_{a, b}(x) = e^{-|x - a|^2/2 + i b \cdot x}$ için, $s^2 = 1 + 4t^2$ ile $|e^{-itH_0} \varphi_{a, b}(x)| = s^{-3/2} e^{-|x - a - 2bt|^2/(2s^2)}$ olduğunu gösterin.
2. $\gamma = \min(\beta, \frac54) > 1$ ile $|t| \ge 1$ için $\lVert V e^{-itH_0} \varphi_{a, b} \rVert \le C' |t|^{-\gamma}$ olduğunu gösterin.
3. $\Omega_\pm(H_0 + V, H_0)$'ın var olduğu sonucuna varın.
:::

::: exercise exr:scat-step-barrier {level=3}
$-u'' + Vu = k^2 u$'nun bir çözümünü, $V = V_j$ olan $j$-inci parça üzerinde, $\kappa_j = \sqrt{k^2 - V_j}$ ile $A_j e^{i\kappa_j x} + B_j e^{-i\kappa_j x}$ olarak yazın.

1. $x_0$'da, ikisi de $k^2$'nin altında olan $V_1$'den $V_2$'ye bir basamak için, $(A_2, B_2)$'yi $(A_1, B_1)$'e götüren matrisi bulun.
2. $x_0 = 0$'da $0$'dan $V_0 < k^2$'ye basamak için, yansıyan $\frac{k - \kappa}{k + \kappa}$ genliğini bulun ve iletilen akımın, gelen akımın $\frac{4k\kappa}{(k + \kappa)^2}$ kesri olduğunu gösterin.
3. İki basamağı çarparak @exr:scat-square-barrier alıştırmasındaki engeli elde edin.
:::

::: exercise exr:scat-resonance-strength {level=3}
@ex:scat-two-barriers örneğindeki engeller için, her $n \ge 1$ ve büyük $\alpha$ için bir $k_n = \frac{n\pi}{d + 2/\alpha} - i \frac{2n^2\pi^2}{\alpha^2 d^3} + O(\alpha^{-3})$ kutbu olduğunu gösterin. $\alpha = 20$ için olan değerlerle karşılaştırın ve hatanın neden $n$ ile büyüdüğünü açıklayın.
:::

::: exercise exr:scat-cook1957 {level=4 source=cook1957}
Cook [@cook1957], $V \in L^2(\mathbb{R}^3)$ için dalga operatörlerinin varlığını @thm:scat-cook teoreminin akıl yürütmesiyle ispatladı.

1. $e^{-|x|}/|x|$ Yukawa potansiyelinin $L^2(\mathbb{R}^3)$'te olduğunu, $1/|x|$ Coulomb potansiyelinin ise hiçbir $r \in [2, 3]$ için $L^2 + L^r$'de olmadığını gösterin.
2. $2 < r < 3$ ile $V \in L^r(\mathbb{R}^3)$ ve $p = \frac{2r}{r - 2}$ olsun. @eq:scat-dispersive, üniterlik ve $|u|^p \le \lVert u \rVert_\infty^{p - 2} |u|^2$'den çıkan $\lVert u \rVert_p \le \lVert u \rVert_\infty^{2/r} \lVert u \rVert_2^{1 - 2/r}$ sınırıyla $\lVert e^{-itH_0} \varphi \rVert_p \le (4\pi |t|)^{-3/r} \lVert \varphi \rVert_1^{2/r} \lVert \varphi \rVert_2^{1 - 2/r}$ olduğunu gösterin ve $\Omega_\pm$'nin var olduğunu çıkarın.
:::

::: exercise exr:scat-enss1978 {level=4 source=enss1978}
Enss [@enss1978] asimptotik tamlığı bir paketi zaman içinde izleyerek ispatladı. Akıl yürütmesini, $V$ sınırlı, gerçek ve $[-1, 1]$'in dışında sıfır olmak üzere $L^2(\mathbb{R})$ üzerinde $H = H_0 + V$ için uygulayın.

1. $\psi \in \mathcal{H}_c(H)$ olsun. @thm:ston-rage ile, her $R$ için $\lVert \chi_{[-R, R]} e^{-it_n H} \psi \rVert \to 0$ olan $t_n \to \infty$ zamanlarını bulun.
2. $e^{-it_n H} \psi$'nin uzaktaki parçasını, $P = -i \frac{d}{dx}$ momentumunun işareti çarpı $x$'in işaretine göre bir giden ve bir gelen parçaya ayırın. Serbest hareket altında, $[-R, R]$'nin dışında başlayan bir giden paketin $[-1, 1]$ ile, $R \to \infty$ iken $0$'a yakınsayan bir kütleyle kesiştiğini gösterin. Aynısını geçmişte bir gelen paket için gösterin.
3. $e^{-it_n H} \psi$'nin büyük $n$ için $\operatorname{ran} \Omega_+$'ya yakın olduğunu ve $\psi \in \operatorname{ran} \Omega_+$ olduğunu çıkarın.
:::

::: exercise exr:scat-compute {level=2 compute=true}
`examples/N12/scattering` içindeki `Coefficients` ve `BreitWigner` ile, @ex:scat-two-barriers örneğindeki engeller için $\alpha = 10$, $20$ ve $40$ ile $|t|^2$'yi hesaplayın, birinci tepeyi uydurun ve $E_r$ ve $\Gamma$'yı $k_1$ kutbuyla karşılaştırın.
:::

::: exercise exr:scat-lean {level=1 lean=true}
Gerçek $\alpha$ ve $k > 0$ için $\frac{\alpha^2}{4k^2 + \alpha^2} + \frac{4k^2}{4k^2 + \alpha^2} = 1$ olduğunu, yani @exr:scat-delta-unitarity alıştırmasındaki özdeşliği, `field_simp` ile Lean'de ispatlayın.
:::

## Konuşalım

- Dalga operatörleri iki hareketi, hiçbir deneyin ulaşmadığı $t = \pm\infty$'da karşılaştırır. Bu neden yine de doğru kavramdır?
- Bir rezonans, gerçek eksenin dışında bir kutuptur, bir özdeğer değildir. Hangi anlamda vardır?
