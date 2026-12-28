---
title: "Alıştırmalar"
source: content/N7-functional-analysis/10-compact-spectral-theorem/exercises.md
source_hash: "e27c22d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cst-kernel-quadratic {level=1}
$T$, $L^2[0, 1]$ üzerinde çekirdeği $x^2 + y^2$ olan integral operatörü olsun.

1. $T$'nin görüntü kümesinin $1$ ve $x^2$ ile gerildiğini gösterin ve $T$'nin sıfırdan farklı iki özdeğerini ve özfonksiyonlarını bulun.
2. Özdeğerlerin toplamının $\int_0^1 k(x, x) \, dx$, karelerinin toplamının $\lVert k \rVert_{L^2}^2$ olduğunu kontrol edin.
3. $k$ bir Mercer çekirdeği midir?
:::

::: exercise exr:cst-hs-volterra {level=1}
$\lVert V^* V \rVert_{\mathrm{HS}}$'yi $1 - \max(x, y)$ çekirdeğinden hesaplayın ve $\sum_{n \ge 1} (2n - 1)^{-4} = \pi^4/96$ olduğunu çıkarın.
:::

::: exercise exr:cst-rayleigh-second {level=1}
$f(x) = x (1 - x)(1 - 2x)$ olsun.

1. $f$'nin, $n$ tek sayı olan her $\sin(n \pi x)$'e ortogonal olduğunu gösterin.
2. $R_K(f)$'yi hesaplayın ve bunun $\mu_2 = 1/(4 \pi^2)$ için bir alt sınır olduğunu gösterin. Ne kadar yakındır?
:::

::: exercise exr:cst-volterra-square {level=2}
$T = V^2$ olsun, yani $T f(x) = \int_0^x (x - t) f(t) \, dt$ olsun.

1. $\mu > 0$ ile $T^* T u = \mu u$'nun, $u(1) = u'(1) = 0$ ve $u''(0) = u'''(0) = 0$ ile $u'''' = u/\mu$'ye götürdüğünü gösterin.
2. $\kappa_1 < \kappa_2 < \cdots$, $1 + \cos\kappa \cosh\kappa = 0$'ın pozitif kökleri olmak üzere $s_n(T) = 1/\kappa_n^2$ olduğunu çıkarın.
3. $\kappa_1$, $s_1(T)$ ve $s_2(T)$'yi sayısal olarak hesaplayın ve $\lVert V^2 \rVert$'yi $\lVert V \rVert^2$ ile karşılaştırın.
:::

::: exercise exr:cst-exp-kernel {level=2}
$[0, 1]^2$ üzerinde $k(x, y) = e^{-|x - y|}$ olsun.

1. Sürekli $f$ için $u = T_k f$'nin $-u'' + u = 2 f$, $u'(0) = u(0)$ ve $u'(1) = -u(1)$ koşullarını sağladığını gösterin.
2. $\omega > 0$, $\tan\omega = 2\omega/(\omega^2 - 1)$ denklemini çözmek üzere, özdeğerlerin $\mu = 2/(1 + \omega^2)$ olduğunu çıkarın ve özfonksiyonları bulun.
3. İlk beş özdeğeri hesaplayın ve toplamlarını $\int_0^1 k(x, x) \, dx$ iziyle karşılaştırın.
:::

::: exercise exr:cst-periodic-kernel {level=2}
$0 \le t \le 1$ için $g(t) = \frac12 (t^2 - t + \frac16)$ olsun, $g$ periyodu $1$ olacak biçimde genişletilsin ve $[0, 1]^2$ üzerinde $k(x, y) = g(x - y)$ olsun.

1. $g(t) = \sum_{n \ge 1} \cos(2 \pi n t)/(2 \pi^2 n^2)$ olduğunu gösterin.
2. $T_k$'nin özdeğerlerini ve özfonksiyonlarını katlılıklarıyla birlikte bulun.
3. $\lVert k \rVert_{L^2}$'yi hesaplayın ve $\sum_n 1/n^4 = \pi^4/90$ olduğunu bir kez daha çıkarın.
:::

::: exercise exr:cst-sqrt-k {level=2}
1. $\sqrt{K}$'nin özdeğerlerini ve özfonksiyonlarını bulun.
2. $\sqrt{K}$'nin bir Hilbert-Schmidt operatörü olduğunu, ama iz sınıfından olmadığını gösterin.
3. $L^2[-\pi, \pi]$ içindeki $\sum_{n \ge 1} \cos(n\theta)/n = -\log|2 \sin(\theta/2)|$ eşitliğini kullanarak $\sqrt{K}$'nin, çekirdeği $\frac1\pi \log \big| \sin(\frac{\pi (x + y)}{2}) / \sin(\frac{\pi (x - y)}{2}) \big|$ olan integral operatörü olduğunu gösterin.
:::

::: exercise exr:cst-weyl-square {level=2}
$Q = [0, 1]^2$ birim karesi üzerinde $2 \sin(m \pi x) \sin(n \pi y)$, $m, n \ge 1$, fonksiyonları, @thm:cst-hilbert-schmidt-kernel teoreminin ispatı gereğince $L^2(Q)$'nun bir tam ortonormal sistemini oluşturur. Bunlar, sınırda $u = 0$ ile $-\Delta u = \lambda u$'nun özfonksiyonlarıdır.

1. Özdeğerleri bulun ve $N(t)$'nin, yarıçapı $\sqrt t/\pi$ olan diskteki $m, n \ge 1$ olan $(m, n)$ noktalarının sayısı olduğunu gösterin.
2. $N(t) \sim t/(4 \pi)$ olduğunu gösterin; bu, $|Q| = 1$ için @eq:cst-weyl yasasıdır.
3. $5 \pi^2$ özdeğerinin çift katlı olduğunu gösterin ve katlılığı $3$ ya da daha büyük olan bir özdeğer bulun.
:::

::: exercise exr:cst-resonance {level=2}
$f - \lambda K f = 1$ denklemini ele alın.

1. $\sqrt\lambda/2$, $\pi/2$'nin bir tek sayı katı değilken $f(x) = \cos(\sqrt\lambda (x - \frac12)) / \cos(\sqrt\lambda/2)$ olduğunu gösterin.
2. $\lambda = 5$ için @eq:cst-solution çözümünü yazın ve $x = \frac12$'deki kısmi toplamlarını hesaplayıp $f(\frac12)$ ile karşılaştırın.
3. Denklem hangi $\lambda = n^2 \pi^2$ için çözülebilir? $\lambda = 4 \pi^2$ için bütün çözümleri bulun.
:::

::: exercise exr:cst-normal {level=3}
$H$ karmaşık bir Hilbert uzayı ve $T \in B(H)$ kompakt ve normal olsun. Bir $(e_n)$ ortonormal dizisinin ve, dizi sonsuz iken $|\lambda_n| \to 0$ olan, $\lambda_n \ne 0$ karmaşık sayılarının var olduğunu ve her $x$ için $T x = \sum_n \lambda_n \langle e_n, x \rangle e_n$ olduğunu ispatlayın. Birbiriyle değişmeli olan $A = \frac12 (T + T^*)$ ve $B = \frac{1}{2i} (T - T^*)$ kompakt öz-eşlenik operatörlerini ve $A$'nın özuzaylarını kullanın.
:::

::: exercise exr:cst-min-max-proof {level=3}
@thm:cst-min-max teoremini ispatlayın.

1. $E$'nin boyutu $n$ olsun. $E$'nin, $e_1^+, \dots, e_{n-1}^+$'ya ortogonal birim bir vektör içerdiğini ve bu vektörde $R_T \le \mu_n^+$ olduğunu gösterin.
2. $e_1^+, \dots, e_n^+$'nın germesi üzerinde $R_T \ge \mu_n^+$ olduğunu gösterin.
3. $T$'nin $n$'den az pozitif özdeğeri varsa $n$ boyutlu her $E$'nin, $R_T(x) \le 0$ olan bir $x \ne 0$ vektörü içerdiğini gösterin.
:::

::: exercise exr:cst-mercer-proof {level=3}
@thm:cst-mercer teoremini ispatlayın. $k_N(x, y) = k(x, y) - \sum_{n \le N} \mu_n e_n(x) \overline{e_n(y)}$ olsun.

1. $k_N$'nin sürekli ve $T_{k_N}$'nin pozitif olduğunu gösterin.
2. $k_N(x, x) \ge 0$ olduğunu gösterin. $k_N(x_0, x_0) < 0$ ise $k_N$'nin, $x_0$'daki bir tümsek fonksiyonuyla çarpımının integralini alın.
3. $\sum_n \mu_n |e_n(x)|^2 \le k(x, x)$ olduğunu çıkarın ve @eq:cst-mercer serisinin kuyruklarını Cauchy-Schwarz eşitsizliğiyle sınırlayın.
4. Sabit $x$ için serinin $y$'ye göre düzgün yakınsadığını ve toplamının $k(x, y)$ olduğunu gösterin.
5. Köşegen üzerinde Dini teoremiyle (@prop:nsp-dini) sonuca varın.
:::

::: exercise exr:cst-weak-compactness {level=3}
$H$ ayrılabilir olmak üzere $T \in B(H)$ kompakt ve öz-eşlenik olsun.

1. $x \mapsto \langle x, T x \rangle$'in kapalı birim yuvar üzerinde supremumuna ulaştığını gösterin. @prop:fred-weak-to-norm önermesini ve yuvarın zayıf dizisel kompaktlığını (Bölüm 7) kullanın.
2. Supremum pozitif ise ona birim bir vektörde ulaşıldığını ve bu vektörün bir özvektör olduğunu gösterin.
3. $0$'dan başka özdeğeri olmayan kompakt öz-eşlenik bir operatörün $0$ olduğunu çıkarın. $L^2[0, 1]$ üzerindeki $M f(x) = x f(x)$ operatörü öz-eşleniktir (@sec:sptr-self-adjoint) ve özdeğeri yoktur (@ex:sptr-multiplication-no-eigenvalue). $\sup \{ \langle f, M f \rangle : \lVert f \rVert \le 1 \} = 1$ supremumuna ulaşılmadığını, dolayısıyla 1. maddenin $M$ için bozulduğunu gösterin.
:::

::: exercise exr:cst-trace-basis {level=3}
$H$ ayrılabilir olmak üzere $T \in B(H)$ kompakt, öz-eşlenik, pozitif ve iz sınıfından olsun.

1. Sayılabilir her $(u_n)$ tam ortonormal sistemi için $\sum_n \langle u_n, T u_n \rangle = \lVert \sqrt T \rVert_{\mathrm{HS}}^2 = \operatorname{tr} T$ olduğunu gösterin.
2. $K$ ve $1$, $\sqrt2 \cos(n \pi x)$ sistemi için $\langle u_n, K u_n \rangle$'yi hesaplayın ve toplamın $\frac16$ olduğunu kontrol edin.
3. Bir tam ortonormal sistem için $\sum_n \langle u_n, T u_n \rangle < \infty$ olan pozitif kompakt bir $T$'nin iz sınıfından olduğunu gösterin.
:::

::: exercise exr:cst-schmidt-best {level=4 source=schmidt1907}
$T \colon H_1 \to H_2$, tekil değerleri $s_n$ olan kompakt bir operatör olsun.

1. $F$'nin rankı en çok $N$ olsun. $e_1, \dots, e_{N+1}$'in germesinde, $\ker F$ içinde olan birim bir vektör bulunduğunu gösterin ve $\lVert T - F \rVert \ge s_{N+1}$ olduğunu çıkarın.
2. @eq:cst-schmidt serisinin ilk $N$ teriminin bu sınıra ulaştığını gösterin.
3. Bir $T$ Hilbert-Schmidt operatörü için $\lVert T - F \rVert_{\mathrm{HS}}^2 \ge \sum_{n > N} s_n^2$ olduğunu gösterin. 1\. maddeden çıkan $s_{m+n-1}(A + B) \le s_m(A) + s_n(B)$ eşitsizliğini kullanın.
4. $k \in L^2([0, 1]^2)$ için, $\sum_{j \le N} a_j(x) b_j(y)$ ile $L^2$ içindeki en iyi yaklaşımın, $T_k$'nin Schmidt açılımının ilk $N$ teriminin toplamı olduğunu çıkarın.
:::

::: exercise exr:cst-mercer-positive {level=4 source=mercer1909}
$k$, $[a, b]^2$ üzerinde $k(y, x) = \overline{k(x, y)}$ ile sürekli olsun ve $T_k$'nin pozitif olduğunu varsayın. $k$'nin bir Mercer çekirdeği olduğunu gösterin. Farklı $x_i$ noktaları ve $c_i$ sayıları verildiğinde $f = \sum_i c_i \varphi_{\varepsilon, i}$ alın; burada $\varphi_{\varepsilon, i} \ge 0$'ın integrali $1$'dir ve $\varphi_{\varepsilon, i}$, $x_i$'nin $\varepsilon$ yakınında yaşar. Sonra $\varepsilon \to 0$ alın.
:::

::: exercise exr:cst-compute {level=2 compute=true}
$K$'yi $n = 10$, $100$ ve $1000$ aralıkla @alg:cst-kernel ile ayrıklaştırın.

1. En büyük üç özdeğeri $1/(k^2 \pi^2)$ ile karşılaştırın. Hata $n$'ye nasıl bağlıdır?
2. Bütün özdeğerlerin toplamını $\frac16$ ile karşılaştırın.
3. İç düğümlerin matrisinin, ikinci fark matrisinin $n^2$ katının tersi olduğunu gösterin ve özdeğerlerini kapalı biçimde bulun. Madde 1 ve 2'nin sonuçlarını açıklayın.
:::

::: exercise exr:cst-lean {level=1 lean=true}
Lean'de Mathlib ile, `T : E →L[ℂ] E`, karmaşık bir `E` Hilbert uzayı üzerinde `(T : E →ₗ[ℂ] E).IsSymmetric` ile kompakt olsun. `T`'nin özuzaylarının toplamının kapanışının bütün uzay olduğunu gösterin. `ContinuousLinearMap.orthogonalComplement_iSup_eigenspaces_eq_bot` ve `Submodule.topologicalClosure_eq_top_iff` kullanın. Sonra `ContinuousLinearMap.eq_zero_of_forall_hasEigenvalue_eq_zero` ile, `T`'nin her özdeğeri $0$ ise `T = 0` olduğunu gösterin. Bunlar @thm:cst-spectral teoreminin hangi maddesini ifade eder?
:::

::: lean exr:cst-lean
:::
