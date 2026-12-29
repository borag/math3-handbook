---
title: Alıştırmalar
source: content/N24-integral-equations/05-boundary-integral-equations/exercises.md
source_hash: "e67fecd7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:layr-gauss-circle {level=1}
$\Gamma$ birim çember, $\rho \ge 0$ olmak üzere $x = (\rho, 0)$ ve $y = (\cos\theta, \sin\theta)$ olsun.

1. $y \ne x$ için aşağıdaki eşitliği gösterin:
$$ \frac{\partial \Phi(x - y)}{\partial n(y)} = - \frac{1}{4\pi} \Big( 1 + \frac{1 - \rho^2}{1 - 2\rho\cos\theta + \rho^2} \Big) . $$
2. @lem:layr-gauss lemmasını bu eğri için ispatlayın. Birim disk için Poisson çekirdeğinin integralinin 1 olduğunu kullanın.
:::

::: exercise exr:layr-double-cosine {level=1}
$\Gamma$ birim çember ve $\varphi = \cos\theta$ olsun.

1. İçeride ve dışarıda $D\varphi$'yi bulun.
2. $\Gamma$ üzerinde $D\varphi$'nin içeriden ve dışarıdan normal türevini hesaplayın. Ne fark ediyorsunuz?
:::

::: exercise exr:layr-circle-kernel {level=1}
$\Gamma$, $r$ yarıçaplı bir çember olsun.

1. Uzunluğu $\ell$ olan bir yay, çemberin yay üzerinde olmayan her noktasından aynı açı altında, merkezdeki açının yarısı altında görülür. $k(x, y)$'yi, başka bir hesap yapmadan, bu olgudan ve @eq:layr-angle eşitliğinden bulun.
2. Bu çember için $N$ düğümlü @alg:layr-dirichlet algoritmasının matrisini yazın ve sistemi bütün $f_0, \dots, f_{N-1}$ verileri için çözün.
:::

::: exercise exr:layr-single-constant {level=1}
$\Gamma$, 0 çevresindeki $r$ yarıçaplı çember ve $\psi = 1$ olsun.

1. $S_0\psi$'yi bütün düzlemde bulun. Toplam yükü ve merkezdeki değeri kullanın.
2. $\Gamma$ üzerinde hangi $r$ için $S_0\psi = 0$'dır?
3. Normal türevin sıçramasını kontrol edin.
:::

::: exercise exr:layr-graph {level=2}
$\Gamma$'nın bir parçası, $C^2$ sınıfından bir $q$ fonksiyonunun $y_2 = q(y_1)$ grafiğidir ve $\Omega$ grafiğin altındadır.

1. $x = (s, q(s))$ ve $y = (t, q(t))$ olsun. Aşağıdaki eşitliği gösterin:
$$ k(x, y) \, \sqrt{1 + q'(t)^2} = \frac{q(s) - q(t) - q'(t)(s - t)}{2\pi \, \big( (s - t)^2 + (q(s) - q(t))^2 \big)} , \qquad s \ne t . $$
2. $s \to t$ için limiti bu formülden bulun. $-\frac{\kappa}{4\pi}$ ile karşılaştırın.
3. 1. maddedeki fonksiyonu $q(t) = t^2$ için hesaplayın.
:::

::: exercise exr:layr-limit-infinity {level=2}
$v$, $|x| > \rho$ için sınırlı bir harmonik fonksiyon olsun.

1. $v$'nin sonsuzda bir $c$ limiti olduğunu ve büyük $|x|$ için $|v(x) - c| \le \frac{A}{|x|}$ ve $|\nabla v(x)| \le \frac{A}{|x|^2}$ olduğunu gösterin. Bir çember için @thm:layr-exterior teoremini kullanın.
2. $c$'nin, her $R > \rho$ için, $v$'nin $|x| = R$ çemberi üzerindeki ortalaması olduğunu gösterin.
3. $|x| > 1$ için, sonsuzda bir limiti olmayan ama $\frac{v(x)}{|x|} \to 0$'ı sağlayan bir $v$ harmonik fonksiyonu verin.
:::

::: exercise exr:layr-total-charge {level=2}
$\psi \in C(\Gamma)$ ve $Q = \int_\Gamma \psi \, ds$ olsun.

1. $Q = - \lim_{|x| \to \infty} \frac{2\pi \, S_0\psi(x)}{\log|x|}$ olduğunu gösterin.
2. $\Gamma$'yı içine alan her $R$ yarıçaplı çember için $Q = - \int_{|x| = R} \nabla S_0\psi \cdot \frac xR \, ds$ olduğunu gösterin. Bu formülde limit yoktur.
3. $Q = 0$ ve $p = \int_\Gamma y \, \psi(y) \, ds(y) \in \mathbb{C}^2$ olsun. $|x| \to \infty$ iken $S_0\psi(x) = \frac{p \cdot x}{2\pi |x|^2} + O(|x|^{-2})$ olduğunu gösterin. Bunu birim çember üzerinde $\psi = \cos\theta$ için kontrol edin.
:::

::: exercise exr:layr-circle-fourier {level=2}
$\Gamma$, 0 çevresindeki $r$ yarıçaplı çember olsun ve $\sum |c_n| < \infty$ ile $f(\theta) = \sum_{n \in \mathbb{Z}} c_n e^{in\theta}$ olsun.

1. $(K - \frac12)\varphi = f$'yi Fourier katsayılarını karşılaştırarak çözün.
2. $\varphi = e^{in\theta}$, $n \ne 0$ için $D\varphi$ fonksiyonunun, kutupsal koordinatları $\rho < r$ ve $\theta$ olan noktada $-\frac12 \big( \frac{\rho}{r} \big)^{|n|} e^{in\theta}$ olduğunu gösterin. Dirichlet probleminin çözümünü bir seri olarak yazın.
3. $c_0 = 0$ olsun. $\partial_n^{\mathrm{in}} u = f$ olan Neumann problemini aynı yolla çözün.
:::

::: exercise exr:layr-outer-representation {level=2}
$u$, $\Omega'$'da harmonik ve sınırlı olsun, dışarıdan bir $\partial_n u = \partial_n^{\mathrm{ex}} u$ normal türevi olsun ve $c$ onun sonsuzdaki limiti olsun (@exr:layr-limit-infinity).

1. Aşağıdaki eşitliği gösterin:
$$ \int_\Gamma \Big( u(y) \, \frac{\partial \Phi(x - y)}{\partial n(y)} - \Phi(x - y) \, \partial_n u(y) \Big) \, ds(y) = \begin{cases} u(x) - c & \text{şunlar için: } x \in \Omega' , \\ -c & \text{şunlar için: } x \in \Omega . \end{cases} $$
2. $c = 0$ olsun ve $w$, $\Omega$'da harmonik, içeriden bir normal türevi olan ve $\Gamma$ üzerinde $w = u$ olan bir fonksiyon olsun. $\psi = \partial_n^{\mathrm{in}} w - \partial_n^{\mathrm{ex}} u$ ile $S_0\psi$'nin $\Omega$'da $w$, $\Omega'$'da $u$ olduğunu gösterin.
:::

::: exercise exr:layr-ellipse-operator {level=2}
$0 \le q < 1$ olsun ve $\Gamma$, karmaşık düzlemde noktaları $e^{it} + q e^{-it}$ olan elips olsun. Yarı eksenleri $1 + q$ ve $1 - q$'dur.

1. $P_n(z)$, $n \ge 1$, $\zeta \ne 0$ için $P_n \big( \zeta + \frac q\zeta \big) = \zeta^n + \big( \frac q\zeta \big)^n$ olan polinom olsun. $P_1$, $P_2$ ve $P_3$'ü bulun. $P_n$ neden bütün $n$'ler için vardır?
2. $\Omega$'da $D \cos nt = -\frac12 \operatorname{Re} P_n$ ve $D \sin nt = - \frac12 \operatorname{Im} P_n$ olduğunu gösterin.
3. Şimdi $\Gamma$, yarı eksenleri 2 ve 1 olan elips ve $f = e^{x_1} \cos x_2$ olsun. $m(f) = \sum_{k \ge 0} \frac{(3/4)^k}{(k!)^2}$ olduğunu gösterin ve bu sayıyı hesaplayın.
:::

::: exercise exr:layr-dilation {level=2}
$r > 0$ ve $r\Gamma = \{ rx : x \in \Gamma \}$ olsun.

1. $\Gamma$ üzerindeki $\varphi(x)$ yoğunluğunu $r\Gamma$ üzerindeki $\varphi(x/r)$ yoğunluğuyla karşılaştırırsak $r\Gamma$ ile $\Gamma$'nın $K$ operatörlerinin aynı olduğunu gösterin.
2. $r\Gamma$'nın denge yoğunluğunu bulun ve $c(r\Gamma) = r \, c(\Gamma)$ olduğunu gösterin.
3. Uzunluklar metreyle ölçülürse bir eğrinin kapasitesi $.5$'tir. Hangi uzunluk birimi için $S_0\psi = 1$ denkleminin bu eğri üzerinde çözümü yoktur?
:::

::: exercise exr:layr-two-circles {level=2}
Bir kabloda, sınırı $|x| = r$ olan bir iç iletken ve sınırı $|x| = R$ olan bir dış iletken vardır; $r < R$. Birinci çember üzerinde $Q$ yükü, ikincisi üzerinde $-Q$ yükü, ikisi de sabit yoğunlukla bulunur.

1. İki tek tabaka potansiyelinin toplamı olan $v$ potansiyelini bütün düzlemde bulun.
2. $\int_{\mathbb{R}^2} |\nabla v|^2 \, dx$ enerjisini hem doğrudan hem de iki çember üzerinden $\int \psi v \, ds$ olarak hesaplayın.
:::

::: exercise exr:layr-positive {level=3}
1. $c(\Gamma) < 1$ olsun. $\psi \ne 0$ olan her $\psi \in C(\Gamma)$ için $\int_\Gamma \psi \, \overline{S_0\psi} \, ds > 0$ olduğunu gösterin. $\int_\Gamma \chi \, ds = 0$ ile $\psi = a\psi_0 + \chi$ yazın.
2. $c(\Gamma) = 1$ ve $c(\Gamma) > 1$ için ne doğru kalır?
3. $S_0$, $L^2(\Gamma)$ üzerinde kompakt bir öz-eşlenik operatördür ve 0 olmayan özdeğerlerinin özfonksiyonları @lem:fdet-regularity gereğince süreklidir. $c(\Gamma) < 1$ için ve $c(\Gamma) > 1$ için kaç negatif özdeğeri vardır?
:::

::: exercise exr:layr-robin {level=3}
Bir cisim sınırından ısı yitirir ve kayıp oradaki sıcaklıkla orantılıdır. Bu, Robin problemini verir: $\Omega$'da $\Delta u = 0$ ve $\Gamma$ üzerinde $\partial_n^{\mathrm{in}} u + hu = g$; burada $g, h \in C(\Gamma)$ ve $h > 0$'dır.

1. En çok bir $u$ çözümü olduğunu gösterin.
2. $c(\Gamma) \ne 1$ olsun. $u = S_0\psi$ koyun, $\psi$ için bir denklem bulun ve bunun her $g$ için tam olarak bir çözümü olduğunu gösterin.
3. $c(\Gamma) = 1$ olsun. $u = S_0\psi + \int_\Gamma \psi \, ds$'nin, tam olarak bir çözümü olan bir denklem verdiğini gösterin.
:::

::: exercise exr:layr-hole {level=3}
$\Gamma_1$ ve $\Gamma_2$, $C^2$ sınıfından iki kapalı eğri olsun ve $\Gamma_2$, $\Gamma_1$'in içinde olsun. $\Omega$ bunların arasındaki bölge, $\Gamma = \Gamma_1 \cup \Gamma_2$ ve $n$, $\Omega$'dan dışarı bakan normal olsun. Demek ki $\Gamma_2$ üzerinde deliğin içine bakar. Sıçrama bağıntıları $\Gamma$ üzerinde aynı işaretlerle doğrudur, çünkü bir eğrinin potansiyeli ötekinin yakınında pürüzsüzdür.

1. $\Gamma_2$ üzerinde $\varphi = 1$ ve $\Gamma_1$ üzerinde $\varphi = 0$ olsun. $(K - \frac12)\varphi = 0$ olduğunu gösterin.
2. $K - \frac12$ ve $K' - \frac12$'nin sıfır uzaylarının boyutunun 1 olduğunu gösterin. $S_0\psi$'nin delikteki değerlerine bakın.
3. $z$, delikte bir nokta olsun. Aşağıdaki denklemin
$$ \big( K - \tfrac12 \big) \varphi + \Big( \int_{\Gamma_2} \varphi \, ds \Big) \log|x - z| = f(x) , \qquad x \in \Gamma , $$
her $f \in C(\Gamma)$ için tam olarak bir çözümü olduğunu gösterin ve bunu $\Omega$'daki Dirichlet problemini çözmek için kullanın. Teklik için, deliğin çevresindeki bir eğriden geçen akıyı hesaplayın.
:::

::: exercise exr:layr-circle-spectrum {level=3}
$\Gamma$, 0 çevresindeki $r$ yarıçaplı çember olsun.

1. $K$ ve $K'$'nin özdeğerlerinin yalnızca $-\frac12$ ve 0 olduğunu çekirdekle gösterin ve özuzayları bulun.
2. Enerjilerle ikinci bir ispat verin. $\int_\Gamma \psi \, ds = 0$ ve $v = S_0\psi$ olsun. $x^* = \frac{r^2 x}{|x|^2}$, $x \neq 0$ için $v(x^*) = v(x)$ olduğunu gösterin ve $v$'nin içerideki enerjisinin dışarıdaki enerjisine eşit olduğunu çıkarın.
3. Bütün elipsler arasında hangilerinin yalnızca bu iki özdeğeri vardır?
:::

::: exercise exr:layr-rank-one {level=4}
$\Gamma$, $C^2$ sınıfından bir kapalı eğri olsun ve $K$'nin $C(\Gamma)$ üzerindeki görüntüsünün boyutunun 1 olduğunu varsayın. $\Gamma$'nın bir çember olduğunu ispatlayın.
:::

::: exercise exr:layr-star {level=2 compute=true}
$\Gamma$, $\gamma(\theta) = (1 + .3 \cos 5\theta) \, (\cos\theta, \sin\theta)$ eğrisi ve $f = e^{x_1} \cos x_2$ olsun.

1. @sec:layr-opening kısmındaki tabloyu bu eğri için, $(.5, .3)$ ve $(1.2, 0)$ noktalarıyla ve $N = 16, 32, 64, 128, 256$ ile yapın.
2. Elipste $(.5, .3)$'te $10^{-10}$'luk bir hata için 64 düğüm gerekiyordu. Burada kaç düğüm gerekir? Bu eğride farklı olan nedir?
3. $(0, 0)$'daki hataları da hesaplayın. Neden daha küçükler?
:::

::: exercise exr:layr-lean {level=2 lean=true}
$\mathbb{C}$'de köşeleri $z_0, z_1, \dots, z_{n-1}$ olan bir çokgen, üzerinde olmayan bir $x$ noktasından görülüyor. $w_j = z_j - x$ ve $w_n = w_0$ koyun. $z_j$'den $z_{j+1}$'e giden kenar $\arg \frac{w_{j+1}}{w_j} \in (-\pi, \pi)$ açısı altında görülür. Lean'de ispatlayın:

1. Bütün $w_j \ne 0$ ise, bir $k$ tam sayısıyla $\sum_{j=0}^{n-1} \arg \frac{w_{j+1}}{w_j} = 2\pi k$'dir.
2. $n = 3$ ise ve üç açı pozitifse toplamları $2\pi$'dir.

O zaman $x$ noktası üçgenin içindedir ve madde 2, @lem:layr-gauss lemmasının birinci durumudur.
:::

## Konuşalım

1. Bölgenin içinde bir ızgara kullanan bir program, sıcaklığı ızgaranın bütün noktalarında bulur. Bu bölümün yöntemi önce kenar üzerinde bir yoğunluk bulur. Hangi durumda hangi programı kullanırdınız?
2. İçerideki problemin ispatı dışarıdaki bir fonksiyona bakar. Bu ispatın hikâyesini bir arkadaşınıza yüklerle ve formül kullanmadan anlatın.
3. Bir doğru parçasının kapasitesi uzunluğunun dörtte biridir ve doğru parçasının alanı olmadığı hâlde pozitiftir. Alanı olmayan başka hangi kümelerin yine de pozitif bir kapasitesi olabilir?
