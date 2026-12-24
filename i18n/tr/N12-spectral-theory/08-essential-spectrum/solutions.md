---
title: "Çözümler"
source: content/N12-spectral-theory/08-essential-spectrum/solutions.md
source_hash: "0a8bb348"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:essp-opening
1. $\int \operatorname{sech}^2 x \, dx = [\tanh x]_{-\infty}^{\infty} = 2$'dir. $t = \tanh x$ ile $dt = \operatorname{sech}^2 x \, dx$ ve $\operatorname{sech}^2 = 1 - t^2$'dir, dolayısıyla $\int \operatorname{sech}^4 x \, dx = \int_{-1}^1 (1 - t^2) \, dt = \frac43$'tür.
2. $s^2 \cdot st$ çarpımı tek fonksiyondur, dolayısıyla integrali $0$'dır. Ayrıca bunlar, öz-eşlenik $H_V$'nin farklı $-4$ ve $-1$ özdeğerleri için özvektörleridir.
:::

::: answer chk:essp-parts
1. Hiçbir şey değişmez: $5$ katlılığı sonlu olduğundan $\sigma_d(A_1) = \{ -3, -2 \} \cup \{ -\frac1n : n \ge 2 \}$ ve $\sigma_{ess}(A_1) = \{0\}$'dır.
2. @thm:spub-compact-resolvent gereğince, özdeğerler sonlu katlı ve $|\lambda_n| \to \infty$ olmak üzere $\sigma(A) = \{ \lambda_n \}$'dir. Demek ki sınırlı bir aralık yalnızca sonlu sayıda $\lambda_n$ içerir, $\sigma(A)$'nın her noktası yalıtılmıştır ve $\sigma(A) = \sigma_d(A)$'dır.
:::

::: answer chk:essp-weyl-sequences
1. $c_n = 0$ için $\bar u_n u_m$'de $e^{ikx}$ çarpanları birbirini götürür ve $\langle u_n, u_m \rangle = (L_n L_m)^{-1/2} \int \varphi(x/L_n) \varphi(x/L_m) \, dx$'tir; bu, genel olarak, örneğin $\varphi \ge 0$ için, $0$ değildir. Demek ki $(u_n)$ ortonormal değildir. Bir tekil Weyl dizisidir: $\lVert (H_0 - k^2) u_n \rVert$ üzerindeki sınır $c_n$'yi kullanmadı ve $g \in L^1 \cap L^2$ için $|\langle g, u_n \rangle| \le L_n^{-1/2} \lVert \varphi \rVert_\infty \lVert g \rVert_1 \to 0$'dır, dolayısıyla, $u_n$'ler sınırlı ve $L^1 \cap L^2$ yoğun olduğundan, $u_n \rightharpoonup 0$'dır.
2. $\ker(A - \lambda)$'daki herhangi bir ortonormal dizi, çünkü o zaman $(A - \lambda) x_n = 0$'dır.
:::

::: answer chk:essp-weyl
1. @prop:sadj-sum-product önermesinin 3. maddesi gereğince $D(A)$ üzerinde $(A + B)^* = A^* + B^* = A + B$'dir. $B$ sonlu ranklıysa $B (A - i)^{-1}$ de öyledir ve sonlu ranklı sınırlı bir operatör kompakttır.
2. $n \ne 0$ için denklem $E = r + \frac1r$, $n = 0$'da ise $E = 2r - 2$ verir. Demek ki $r^2 - 2r - 1 = 0$'dır ve $|r| < 1$, $r = 1 - \sqrt2$ verir. O zaman $E = -2\sqrt2$'dir.
:::

::: answer chk:essp-schrodinger
1. Evet. $R > 0$ için $V \chi_{\{|x| < R\}}$ sınırlı ve kompakt desteklidir, dolayısıyla $L^2$'dedir ve $|V \chi_{\{|x| \ge R\}}| \le (1 + R)^{-1/4}$'tür; bu, büyük $R$ için küçüktür. $4\pi \int_0^\infty (1 + r)^{-1/2} r^2 \, dr = \infty$ olduğundan $V$, $L^2$'de değildir.
2. $V \in L^2(\mathbb{R})$'dir, dolayısıyla @thm:essp-schrodinger gereğince $\sigma_{ess}(H) = [0, \infty)$'dur. $V \ge 0$ olduğundan $H \ge 0$'dır, dolayısıyla $0$'ın aşağısında spektrum yoktur.
:::

::: answer chk:essp-confining
1. $\log(1 + x^2) \ge 0$ süreklidir ve $\infty$'a gider, dolayısıyla evet. $-x^2$ alttan sınırlı değildir, dolayısıyla hayır.
2. $|x| > 1$ için $\{ y : x^2 y^2 < 1 \}$ diliminin uzunluğu $\frac{2}{|x|}$'tir ve $\int_{|x| > 1} \frac{2}{|x|} \, dx = \infty$'dur. Kanalın genişliği $\frac{2}{|x|}$ olduğundan, desteği kanalda çok uzakta olan bir birim vektör için kabaca $\int |\partial_y u|^2 \ge \frac{\pi^2 x^2}{4}$'tür. Demek ki böyle vektörlerin enerjisi büyüktür ve bir Weyl dizisi vermezler. Teorem yalnızca yeterli bir koşul verir.
:::

::: answer chk:essp-fredholm
1. $P$'nin çekirdeği, sonsuz boyutlu olan $I - P$'nin görüntüsüdür, dolayısıyla $P$ bir Fredholm operatörü değildir. $(P - \frac12)^2 = \frac14$'tür, dolayısıyla $P - \frac12$ tersinirdir ve indeksi $0$ olan bir Fredholm operatörüdür.
2. $C$ öz-eşleniktir, dolayısıyla kapalıdır ve $C$'nin grafik normuyla $D(C)$, @prop:ubd-closed-graph-norm gereğince tamdır.
:::

::: answer chk:essp-periodic
1. $H(\theta) = c + 2 \cos\theta$, $[c - 2, c + 2]$'deki bütün değerleri alır. $\Delta(E) = E - c$'dir ve $|E - c| \le 2$ aynı aralığı verir.
2. $a^2 + 2 + 2 \cos\theta$, $\theta = \pi$'de en küçük, $\theta = 0$'da en büyüktür. Demek ki $\pm |a|$, $H(\pi)$'nin, $\pm \sqrt{a^2 + 4}$ ise $H(0)$'ın özdeğerleridir.
:::

::: answer chk:essp-computing
1. Matris başka bir operatöre aittir: $\operatorname{sech} x$'in $0$ olmadığı $\pm L$'de Dirichlet koşulu, $-u''$'nün yerinde de fark bölümü vardır. Bunlar $e^{-2L}$ ve $h^2$ mertebesinde hatalara yol açar.
2. @thm:essp-floquet-bloch gereğince $\{ |\Delta| \le 2 \}$, $p$ tane $B_k$ bandının birleşimidir ve algoritmanın döndürdüğü her aralık, birbirine değen bantların bir birleşimidir.
:::

::: solution exr:essp-projection
$\sigma(P) \subset \{0, 1\}$'dir; $\operatorname{ran} P \ne 0$ ise $1$, $\dim \operatorname{ran} P$ katlılığıyla bir özdeğerdir ve $\ker P \ne 0$ ise $0$, $\dim \ker P$ katlılığıyla bir özdeğerdir. İki nokta da yalıtılmıştır, dolayısıyla her biri, özuzayı sonlu boyutlu ve sıfırdan farklıysa $\sigma_d$'de, özuzayı sonsuz boyutluysa $\sigma_{ess}$'dedir.

| $\operatorname{ran} P$ | $\ker P$ | $\sigma_d(P)$ | $\sigma_{ess}(P)$ |
| --- | --- | --- | --- |
| sonlu | sonlu | $\sigma(P)$ | $\emptyset$ |
| sonsuz | sonlu | $\ker P \ne 0$ ise $\{0\}$ | $\{1\}$ |
| sonlu | sonsuz | $P \ne 0$ ise $\{1\}$ | $\{0\}$ |
| sonsuz | sonsuz | $\emptyset$ | $\{0, 1\}$ |
:::

::: solution exr:essp-compact
*Weyl teoremiyle.* $T$ kompakttır, dolayısıyla sıfır operatörüne göre göreli kompakttır ve $T = 0 + T$ öz-eşleniktir. Sonsuz boyutlu bir uzayda $\sigma_{ess}(0) = \{0\}$'dır, dolayısıyla $\sigma_{ess}(T) = \{0\}$'dır.

*Doğrudan.* $\delta > 0$ ve $J = \{ t : |t| \ge \delta \}$ olsun. $E(J)$ sonsuz ranklı olsaydı görüntüsünde ortonormal bir $(x_n)$ dizisi olurdu. O zaman $x_n \rightharpoonup 0$'dır, dolayısıyla @prop:fred-weak-to-norm gereğince $T x_n \to 0$'dır; oysa $\lVert T x_n \rVert^2 = \int_J t^2 \, d\mu_{x_n} \ge \delta^2$'dir. Demek ki $E(J)$ sonlu ranklıdır. $\lambda \ne 0$ ve $\delta = |\lambda|/2$ için bu, $E((\lambda - \delta, \lambda + \delta))$'nın sonlu ranklı olduğunu gösterir, dolayısıyla @prop:essp-characterization önermesinin 2. maddesi gereğince $\lambda \notin \sigma_{ess}(T)$'dir. $0 \notin \sigma_{ess}(T)$ ise bir $\delta$ için $E((-\delta, \delta))$ sonlu ranklıdır ve $\mathcal{H} = \operatorname{ran} E((-\delta, \delta)) \oplus \operatorname{ran} E(J)$ sonlu boyutlu olurdu. Demek ki $\sigma_{ess}(T) = \{0\}$'dır.
:::

::: solution exr:essp-multiplication
$\lVert x_n \rVert^2 = n \cdot \frac1n = 1$ ve $\lVert (M_x - \lambda) x_n \rVert^2 = n \int_{I_n} (x - \lambda)^2 \, dx \le \frac{1}{n^2}$'dir. $g \in L^2(0, 1)$ için Cauchy-Schwarz eşitsizliği, baskın yakınsaklık gereğince, $|\langle g, x_n \rangle| \le \lVert \chi_{I_n} g \rVert \to 0$ verir. Demek ki $(x_n)$ bir tekil Weyl dizisidir ve @thm:essp-weyl-criterion gereğince $\lambda \in \sigma_{ess}(A)$'dır. $\sigma(M_x) = [0, 1]$, yani $x$'in esas görüntüsü olduğundan $\sigma_{ess}(A) = [0, 1]$'dir.
:::

::: solution exr:essp-free-band
$p = 1$ için $H(\theta) = 2 \cos\theta$'dır ve değerleri $[-2, 2]$'yi doldurur. Diskriminant $\operatorname{tr} M_0 = E$'dir ve $|E| \le 2$ aynı kümedir. $a = 0$ için @ex:essp-period-two, $[-2, 0] \cup [0, 2]$ verir.
:::

::: solution exr:essp-characterization
$I_\varepsilon = (\lambda - \varepsilon, \lambda + \varepsilon)$ olsun. @prop:spub-spectrum-support önermesinin 1. maddesi gereğince, $\sigma(A)$ ile kesişmeyen bir Borel kümesi için $E = 0$'dır.

*Madde 1.* $\lambda \in \sigma_d(A)$ olsun. $I_\varepsilon \cap \sigma(A) = \{\lambda\}$ olan bir $\varepsilon$ seçin. O zaman $E(I_\varepsilon) = E(\{\lambda\})$'dır; bu, @prop:spub-spectrum-support önermesinin 2. maddesi gereğince $\ker(A - \lambda)$ üzerine izdüşümdür ve sonlu ranklıdır. Tersine, $\lambda \in \sigma(A)$ olsun ve $E(I_\varepsilon)$'un rankı sonlu bir $m$ olsun. $I_\varepsilon \cap \sigma(A)$'nın $m + 1$ noktası olsaydı, $I_\varepsilon$'da bunların çevresindeki ayrık açık aralıkların sıfırdan farklı ortogonal $E(J_k) \le E(I_\varepsilon)$ izdüşümleri olurdu ve rank en az $m + 1$ olurdu. Demek ki $I_\varepsilon \cap \sigma(A)$ sonludur ve $\lambda$ yalıtılmıştır. $I_{\varepsilon'} \cap \sigma(A) = \{\lambda\}$ olan daha küçük bir $\varepsilon'$ için $E(\{\lambda\}) = E(I_{\varepsilon'}) \ne 0$ sonlu ranklıdır, dolayısıyla $\lambda$ sonlu katlı bir özdeğerdir.

*Madde 2.* Her $E(I_\varepsilon)$ sonsuz ranklıysa her $E(I_\varepsilon) \ne 0$'dır, dolayısıyla $\lambda \in \sigma(A)$'dır ve 1. madde gereğince $\lambda \notin \sigma_d(A)$'dır. $\lambda \in \sigma_{ess}(A)$ ise $\lambda \in \sigma(A) \setminus \sigma_d(A)$'dır, dolayısıyla 1. madde gereğince hiçbir $E(I_\varepsilon)$ sonlu ranklı değildir.

*Madde 3.* $\lambda_k \in \sigma_{ess}(A)$ ile $\lambda_k \to \lambda$ ve $\varepsilon > 0$ olsun. $|\lambda_k - \lambda| < \frac\varepsilon2$ için $(\lambda_k - \frac\varepsilon2, \lambda_k + \frac\varepsilon2) \subset I_\varepsilon$'dur, dolayısıyla $E(I_\varepsilon)$ sonsuz ranklıdır ve 2. madde gereğince $\lambda \in \sigma_{ess}(A)$'dır. $\lambda$, birbirinden farklı $\mu_k \in \sigma_d(A)$ noktalarının bir limitiyse her $I_\varepsilon$ sonsuz sayıda $\mu_k$ içerir ve bunların özvektörleri ortogonaldir ve $\operatorname{ran} E(I_\varepsilon)$'da yatar. Demek ki $E(I_\varepsilon)$ sonsuz ranklıdır ve $\lambda \in \sigma_{ess}(A)$'dır.
:::

::: solution exr:essp-compact-resolvent
$A$'nın rezolventi kompaktsa @thm:spub-compact-resolvent, $|\lambda_n| \to \infty$ olan sonlu katlı özdeğerler verir, dolayısıyla $\sigma(A)$'nın her noktası yalıtılmıştır ve $\sigma_{ess}(A) = \emptyset$'dir. Tersine, $\sigma_{ess}(A) = \emptyset$ olsun. @prop:essp-characterization önermesinin 2. maddesi gereğince her $\lambda \in \mathbb{R}$'nin çevresinde, $E(I_\lambda)$'sı sonlu ranklı olan bir $I_\lambda$ aralığı vardır. Bunların sonlu sayıda olanı $[-N, N]$'yi örter, dolayısıyla $E([-N, N])$ sonlu ranklıdır. O zaman $\sigma(A) \cap [-N, N]$, 1. maddenin ispatındaki gibi, sonlu katlı özdeğerlerin sonlu bir kümesidir ve $E([-N, N])$, özuzayları üzerine $E(\{\lambda\})$ izdüşümlerinin toplamıdır. Bütün özuzayların ortonormal tabanları, özvektörlerin ortonormal bir $(e_n)$ dizisini verir. Her $x$ için $E([-N, N]) x \to x$ olduğundan bu dizi tamdır. Her $[-N, N]$ yalnızca sonlu sayıda $\lambda_n$ içerir, dolayısıyla $|\lambda_n| \to \infty$'dur ve @thm:spub-compact-resolvent gereğince $A$'nın rezolventi kompakttır. İkinci iddia için: @thm:essp-weyl teoreminin 2. maddesi gereğince $\sigma_{ess}(A + B) = \sigma_{ess}(A) = \emptyset$'dir.
:::

::: solution exr:essp-confining
*Form.* $|V| \le V + 2c$ ve $V + c \le |V| + c$'dir, dolayısıyla $Q(q)$, $H^1$ üzerindeki $\int (V + c) |u|^2$ formunun tanım kümesidir. Bu form @exr:qfrm-multiplication gereğince kapalı ve negatif olmayan bir formdur, $\int |\nabla u|^2$ de öyledir, dolayısıyla toplamları $q + c$, @exr:qfrm-form-sum gereğince kapalıdır ve $q \ge -c$'dir.

*Kompaktlık.* $\lVert u \rVert_+^2 = q(u) + (c + 1) \lVert u \rVert^2 = \lVert \nabla u \rVert^2 + \int (V + c + 1) |u|^2$ olsun ve $K$, $Q(q)$'nun bu normdaki birim yuvarı olsun. $V + c + 1 \ge 1$ olduğundan $K$, $L^2$'de sınırlıdır. @eq:essp-tails gereğince kuyruklar düzgün olarak küçüktür. Ötelemeler için, önce $u \in C_c^\infty$ için, sonra $H^1$'deki yoğunluk gereğince, $\lVert \tau_h u - u \rVert \le |h| \lVert \nabla u \rVert \le |h|$'dir. Demek ki @thm:lsp-kolmogorov-riesz gereğince $K$, $L^2(\mathbb{R}^n)$'de tümüyle sınırlıdır. @thm:qfrm-representation gereğince $\lVert (H + c + 1)^{1/2} u \rVert = \lVert u \rVert_+$ ile $Q(q) = D((H + c + 1)^{1/2})$'dir, dolayısıyla $(H + c + 1)^{-1/2}$, $L^2$'nin birim yuvarını $K$'nin içine götürür ve kompakttır. O zaman $(H + c + 1)^{-1} = (H + c + 1)^{-1/2} (H + c + 1)^{-1/2}$ kompakttır ve $H$'nin rezolventi kompakttır.

*Spektrum.* @thm:spub-compact-resolvent gereğince $\sigma(H)$, $|\lambda_n| \to \infty$ olan sonlu katlı özdeğerlerin bir dizisidir. $H \ge -c$ olduğundan $\lambda_n \to \infty$'dur ve @cor:essp-compact-resolvent gereğince $\sigma_{ess}(H) = \emptyset$'dir.
:::

::: solution exr:essp-fredholm
*$\lambda \notin \sigma_{ess}$ bir Fredholm operatörü verir.* $\lambda \in \rho(A)$ ise $A - \lambda$, $D_A$'dan $\mathcal{H}$ üzerine birebir örten bir dönüşümdür. $\lambda \in \sigma_d(A)$ ise, @exr:essp-characterization alıştırmasındaki gibi, $E((\lambda - \varepsilon, \lambda + \varepsilon)) = E(\{\lambda\}) = P$ olan bir $\varepsilon$ seçin. Çekirdek, sonlu boyutlu $\operatorname{ran} P$'dir. $|t - \lambda| \ge \varepsilon$ için $f(t) = (t - \lambda)^{-1}$, aksi durumda $f(t) = 0$ olsun. O zaman $|f| \le \frac1\varepsilon$'dur ve $t f(t)$ sınırlıdır, dolayısıyla $y \in \operatorname{ran} P^\perp$ için $x = f(A) y$ vektörü $D(A)$'da yatar ve $(A - \lambda) x = E(\{ |t - \lambda| \ge \varepsilon \}) y = (I - P) y = y$'dir. Ayrıca $e \in \operatorname{ran} P$ için $\langle e, (A - \lambda) x \rangle = \langle (A - \lambda) e, x \rangle = 0$'dır. Demek ki $\operatorname{ran}(A - \lambda) = \operatorname{ran} P^\perp$ kapalıdır, koboyutu $\dim \ker(A - \lambda)$'dır ve indeks $0$'dır.

*Bir Fredholm operatörü $\lambda \notin \sigma_{ess}$ verir.* $N = \ker(A - \lambda)$, $Q$ izdüşümüyle, sonlu boyutlu olsun ve görüntü kapalı olsun. $A - \lambda$'nın, $D_A$'nın kapalı bir alt uzayı olan $D(A) \cap N^\perp$'e kısıtlaması, bir Hilbert uzayı olan $\operatorname{ran}(A - \lambda)$ üzerine sınırlı, birebir örten bir dönüşümdür. @thm:omap-bounded-inverse gereğince $w \in D(A) \cap N^\perp$ için $\lVert w \rVert \le \lVert w \rVert_A \le M \lVert (A - \lambda) w \rVert$'dir. $\lambda \in \sigma_{ess}(A)$ ise bir $(x_n)$ tekil Weyl dizisi alın. O zaman $Q$ sonlu ranklı ve $x_n \rightharpoonup 0$ olduğundan $Q x_n \to 0$'dır. Demek ki $w_n = x_n - Q x_n$ için $\lVert w_n \rVert \to 1$ ve $(A - \lambda) w_n = (A - \lambda) x_n \to 0$'dır; bu, sınırla çelişir.

*İndeks.* Gerçek $\lambda$ için @prop:sadj-kernel-range gereğince $\operatorname{ran}(A - \lambda)^\perp = \ker(A - \lambda)$'dır ve görüntü kapalıdır, dolayısıyla koboyutu $\dim \ker(A - \lambda)$'dır.
:::

::: solution exr:essp-sech-one
$s' = -st$ ve $t' = s^2$ ile $u' = (s^2 + ikt + k^2) e^{ikx}$ ve $u'' = (-2s^2 t + 2ik s^2 - k^2 t + ik^3) e^{ikx}$'tir. Demek ki $-u'' - 2s^2 u = (k^2 t - ik^3) e^{ikx} = k^2 u$'dur.

$a = \frac{d}{dx} + t$ olsun, dolayısıyla $a^* = -\frac{d}{dx} + t$'dir. $H^2(\mathbb{R})$ üzerinde $a^* a = -\frac{d^2}{dx^2} + t^2 - s^2 = H + 1$ ve $a a^* = -\frac{d^2}{dx^2} + t^2 + s^2 = H_0 + 1$'dir. $E < 0$ ile $H u = E u$ olsun. $a u \ne 0$ ise $a a^* (a u) = a (H + 1) u = (E + 1) a u$'dur, dolayısıyla $H_0 (a u) = E (a u)$'dur; bu, $H_0 \ge 0$ olduğundan olanaksızdır. Demek ki $a u = 0$, yani $u' = -t u$ ve $u = C \operatorname{sech} x$'tir ve $E = -1$'dir.

$x \to \infty$ iken $u \approx (1 - ik) e^{ikx}$, $x \to -\infty$ iken $u \approx -(1 + ik) e^{ikx}$'tir. İkisi de $e^{ikx}$'in katlarıdır ve oranları, mutlak değeri $1$ olan $-\frac{1 - ik}{1 + ik}$'dir. Soldan gelen bir dalga bir faz değişikliğiyle geçer ve hiçbir parçası geri dönmez.
:::

::: solution exr:essp-sech-family
$t^2 = 1 - s^2$ ile $a_n^* a_n = -\frac{d^2}{dx^2} + n^2 t^2 - n s^2 = H_n + n^2$ ve $a_n a_n^* = -\frac{d^2}{dx^2} + n^2 t^2 + n s^2 = H_{n-1} + n^2$'dir. $f' = -n t f$ denklemi $f = C \operatorname{sech}^n x$ verir; $-f' + n t f = 0$ ise $L^2$'de olmayan $f = C \cosh^n x$'i verir. Demek ki $\ker a_n = \operatorname{span} \{\operatorname{sech}^n\}$ ve $\ker a_n^* = 0$'dır.

$n = 0$ durumu, $\sigma_d = \emptyset$ olan $H_0$'dır. İddiayı $n - 1$ için varsayın. $E < 0$ ile $H_n u = E u$ olsun. $a_n u = 0$ ise $u$, $\operatorname{sech}^n$'nin bir katıdır ve $E = -n^2$'dir. Aksi durumda $H_{n-1} (a_n u) = a_n (a_n^* a_n - n^2) u = E \, a_n u$'dur, dolayısıyla $E \in \{ -1, \ldots, -(n - 1)^2 \}$'dir. Tersine, $j < n$ ve $w \ne 0$ ile $H_{n-1} w = -j^2 w$ ise $a_n^* w \ne 0$ ve $H_n (a_n^* w) = a_n^* (a_n a_n^* - n^2) w = -j^2 a_n^* w$'dur. $E \ne -n^2$ için $a_n$, $E$'nin özuzayı üzerinde birebirdir, dolayısıyla bu özuzayın boyutu en çok $1$'dir; $E = -n^2$ için, $-n^2 \notin \sigma(H_{n-1})$ olduğundan her özvektör $\ker a_n$'de yatar. Demek ki $H_n$'nin negatif özdeğerleri, hepsi basit olan $-1, \ldots, -n^2$'dir. $V = -n(n + 1) \operatorname{sech}^2 x$, $L^2(\mathbb{R})$'dedir, dolayısıyla @thm:essp-schrodinger gereğince $\sigma_{ess}(H_n) = [0, \infty)$'dur ve negatif spektrum $\sigma_d(H_n)$'dir. Özfonksiyonlar $\operatorname{sech}^n x$, $a_n^* \operatorname{sech}^{n-1} x$, $a_n^* a_{n-1}^* \operatorname{sech}^{n-2} x$ ve benzerleridir.
:::

::: solution exr:essp-step
$M_V$ sınırlıdır, dolayısıyla göreli sınırı $0$'dır (@exr:krel-bounded) ve $H = H_0 + V$, $H^2(\mathbb{R})$ üzerinde öz-eşleniktir. $\langle u, H u \rangle = \lVert u' \rVert^2 - \int_0^\infty |u|^2 \ge -\lVert u \rVert^2$ olduğundan $\sigma(H) \subset [-1, \infty)$'dur. $\lambda = k^2 - 1$ için @ex:essp-cutoff-waves örneğindeki $u_n$'leri alın. Destekleri, $V = -1$ olan $(0, \infty)$'da yatar, dolayısıyla $(H - \lambda) u_n = (H_0 - k^2) u_n \to 0$'dır ve $\lambda \in \sigma_{ess}(H)$'dir. Demek ki $\sigma_{ess}(H) = [-1, \infty)$'dur. $M_V$ göreli kompakt olsaydı @thm:essp-weyl teoreminin 2. maddesi $[0, \infty)$ verirdi. Doğrudan: $(H_0 - i) u_n \rightharpoonup 0$'dır, ama $V (H_0 - i)^{-1} (H_0 - i) u_n = -u_n$'nin normu $1$'dir, dolayısıyla @prop:fred-weak-to-norm gereğince $V (H_0 - i)^{-1}$ kompakt değildir.
:::

::: solution exr:essp-jacobi-limit
$(H - H_b) u(n) = (a_n - 1) u(n + 1) + (a_{n-1} - 1) u(n - 1) + (b_n - b) u(n)$'dir. Her terim, elemanları $0$'a yakınsayan köşegen bir $D$ operatörü ile bir kaydırmanın çarpımıdır. $D$, $|n| \le N$'ye kesilmişlerinin norm limitidir ve bunlar sonlu ranklıdır, dolayısıyla @prop:fred-ideal önermesinin 1. maddesi gereğince kompakttır. @prop:fred-ideal önermesinin 2. maddesi gereğince $D$ ile bir kaydırmanın çarpımı kompakttır ve 1. madde gereğince $H - H_b$ toplamı da öyledir. @thm:essp-weyl teoreminin 2. maddesi gereğince, @exr:essp-free-band ve @thm:essp-floquet-bloch ile, $\sigma_{ess}(H) = \sigma_{ess}(H_{free}) + b = [b - 2, b + 2]$'dir.

$\mathbb{N} = \{1, 2, \ldots\}$ ile $\ell^2(\mathbb{N})$ üzerinde $\ell^2(\mathbb{Z}) = \ell^2(\mathbb{N}) \oplus \ell^2(\mathbb{Z} \setminus \mathbb{N})$ yazın. O zaman $H_{free} = H_+ \oplus H_- + F$'dir; burada $F$'nin rankı $2$'dir ve $F$, $0$ ile $1$ arasındaki bağdan gelir. $n \mapsto 1 - n$ yansıması $H_-$'yi $H_+$'ya üniter olarak denk yapar, dolayısıyla @prop:essp-characterization önermesinin 2. maddesi gereğince $[-2, 2] = \sigma_{ess}(H_+ \oplus H_+) = \sigma_{ess}(H_+)$'dır. O zaman çözümün birinci parçası $\ell^2(\mathbb{N})$ üzerinde de işler.
:::

::: solution exr:essp-kronig-limit
$k = m\pi$'de $f(k) = (-1)^m$'dir. $0 < \delta < \pi$ ile $k = (m - 1)\pi + \delta$ olsun. O zaman $(-1)^{m-1} f(k) = \cos\delta + \frac{\alpha}{2k} \sin\delta$'dır ve $|f(k)| \le 1$, $\frac{\alpha}{2k} \le \frac{1 - \cos\delta}{\sin\delta} = \tan\frac\delta2$ olmasını gerektirir. $k < m\pi$ olduğundan bu $\delta \ge 2 \arctan \frac{\alpha}{2m\pi}$ verir, dolayısıyla $\varepsilon_m(\alpha) = \pi - 2 \arctan \frac{\alpha}{2m\pi} \to 0$ ile $k \ge m\pi - \varepsilon_m(\alpha)$'dır. $E \le 0$ için $\Delta(E) = 2 \cosh\kappa + \frac{\alpha}{\kappa} \sinh\kappa > 2$'dir, dolayısıyla orada spektrum yoktur. Demek ki spektrum $\bigcup_m [(m\pi - \varepsilon_m)^2, m^2\pi^2]$'de yatar. $\alpha \to \infty$ iken $u'$'nün $\alpha u(n)$ sıçraması, enerjisi sınırlı durumlar için $u(n) \to 0$ olmasını zorunlu kılar. O zaman $(n, n + 1)$ hücreleri birbirinden kopar ve $(0, 1)$ üzerindeki Dirichlet probleminin kopyalarına ayrılır; özdeğerler, her biri sonsuz katlı olan $m^2\pi^2$'dir.
:::

::: solution exr:essp-period-three
$w = e^{i\theta}$ ile
$$ H(\theta) = \begin{pmatrix} v_0 & 1 & \bar w \\ 1 & v_1 & 1 \\ w & 1 & v_2 \end{pmatrix} . $$
$(H u)(3m)$'deki $u(3m - 1) = u(2 + 3(m - 1))$ terimi $\sum_m u(2 + 3(m - 1)) e^{-im\theta} = \bar w (U u)_2$'yi, $(H u)(3m + 2)$'deki $u(3(m + 1))$ terimi $w (U u)_0$'ı verir; öteki terimler $1$ ve $v_j$ elemanlarını verir. $e_j = E - v_j$ ile birinci satıra göre açılım şunu verir:
$$ \det (E - H(\theta)) = e_0 (e_1 e_2 - 1) - (e_2 + w) - (\bar w + e_1) = \Delta(E) - 2 \cos\theta , $$
ve $\operatorname{tr}(M_2 M_1 M_0) = e_0 e_1 e_2 - e_0 - e_1 - e_2 = \Delta(E)$'dir. Demek ki $E \in \sigma(H(\theta))$, ancak ve ancak $\Delta(E) = 2 \cos\theta$ ise geçerlidir.

Her $y \in [-2, 2]$ için $\Delta(E) = y$'nin, katlılıklarıyla sayıldığında üç gerçek kökü vardır; bunlar Hermitesel bir matrisin özdeğerleridir. $|\Delta(E_0)| < 2$ ile $\Delta'(E_0) = 0$ olsaydı, $\Delta(E_0)$ yakınında bir yandaki $y$ değerleri için yalnızca bir kök olurdu, dolayısıyla $\Delta$, $|\Delta| < 2$ olan yerde kesin monotondur. Demek ki $\{ |\Delta| \le 2 \}$, üzerinde $\Delta$'nın $\pm 2$ arasında değiştiği üç aralıktan oluşur ve bunların ikisi ancak ve ancak $\Delta \mp 2$'nin çift katlı bir kökünde, yani $H(0)$'ın ya da $H(\pi)$'nin çift katlı bir özdeğerinde birbirine değer.

$v = (0, 0, c)$ için $\Delta(E) = E^3 - c E^2 - 3E + c$'dir. $c = 0$ için $\Delta - 2 = (E + 1)^2 (E - 2)$ ve $\Delta + 2 = (E - 1)^2 (E + 2)$'dir, dolayısıyla bantlar $\pm 1$'de birbirine değer ve $[-2, 2]$'yi doldurur. $H(0)$ için $(1, -1, 0)$ vektörünün özdeğeri $-1$'dir ve $(1, 1, 0)/\sqrt2$ ile $(0, 0, 1)$'in gergisi üzerinde matris, özdeğerleri $\frac12 (1 + c \pm \sqrt{(c - 1)^2 + 8})$ olan $\begin{pmatrix} 1 & \sqrt2 \\ \sqrt2 & c \end{pmatrix}$'dir. Bunlardan biri yalnızca $(3 + c)^2 = (c - 1)^2 + 8$, yani $c = 0$ ise $-1$'dir. $H(\pi)$ için $\operatorname{diag}(1, 1, -1)$ ile eşleme, köşegen dışında $1, -1, 1$ elemanlarını verir; $(1, 1, 0)$'ın özdeğeri $1$'dir ve geri kalan, yalnızca $(3 - c)^2 = (c + 1)^2 + 8$, yani $c = 0$ ise $1$ özdeğeri olan $\begin{pmatrix} -1 & \sqrt2 \\ \sqrt2 & c \end{pmatrix}$'dir. Demek ki $c \ne 0$ için $H(0)$ ve $H(\pi)$'nin bütün özdeğerleri basittir ve üç bant iki spektral aralıkla ayrılır.
:::

::: solution exr:essp-weyl-form
1. $\sigma(A)$ kapalı olduğundan Weyl'in kümesi $\sigma(A)$'da yatar. $\sigma(A)$'nın bu kümenin dışındaki bir noktası yalıtılmıştır ve sonsuz katlı bir özdeğer değildir. $\sigma(A)$'nın yalıtılmış bir $\lambda$ noktası bir özdeğerdir, çünkü küçük $\varepsilon$ için $E(\{\lambda\}) = E((\lambda - \varepsilon, \lambda + \varepsilon)) \ne 0$'dır. Demek ki Weyl'in kümesinin dışındaki noktalar $\sigma_d(A)$'yı oluşturur ve küme $\sigma_{ess}(A)$'dır. Kompakt öz-eşlenik bir $K$, $A$'ya göre göreli kompakttır ve $A + K$ sınırlı ve öz-eşleniktir, dolayısıyla @thm:essp-weyl Weyl'in sonucunu verir.
2. $D$ için $E(\Omega)$, $r_j \in \Omega$ olan $e_j$'lerin gergisi üzerine izdüşümdür, dolayısıyla $\sigma(D)$, $\{ r_j \}$'nin kapanışıdır; bu ise $[0, 1]$'dir. $[0, 1]$'in her noktası başka $r_j$'lerin bir limitidir, dolayısıyla $\sigma_d(D) = \emptyset$ ve $\sigma_{ess}(D) = [0, 1]$'dir. @exr:essp-multiplication gereğince $\sigma_{ess}(M_x) = [0, 1]$'dir ve $M_x$'in hiçbir özdeğeri yoktur, çünkü hemen her yerde $(x - \lambda) f = 0$ olması $f = 0$ olmasını zorunlu kılar.
3. @thm:essp-weyl yalnızca esas spektrumların aynı olduğunu söyler ve $\sigma_{ess}(U D U^{-1}) = [0, 1] = \sigma_{ess}(M_x)$'tir. $\sigma_{ess}$'in içindeki özdeğerler hakkında hiçbir şey söylemez; kompakt bir pertürbasyon onları yaratabilir ya da yok edebilir.
:::

::: solution exr:essp-kronig-wells
1. Uzunluğu $\ell = 1 - b$ olan serbest bir parça üzerinde $(u, u')$, $\begin{pmatrix} \cos k\ell & \frac{\sin k\ell}{k} \\ -k \sin k\ell & \cos k\ell \end{pmatrix}$ ile, engel üzerinde ise $\begin{pmatrix} \cosh \kappa b & \frac{\sinh \kappa b}{\kappa} \\ \kappa \sinh \kappa b & \cosh \kappa b \end{pmatrix}$ ile çarpılır. Çarpımın izi $2 \cos k\ell \cosh \kappa b + (\frac\kappa k - \frac k\kappa) \sin k\ell \sinh \kappa b$'dir; bu, istenen formüldür. İz, periyodun nerede başladığına bağlı değildir.
2. $V_0 = \alpha/b$ ile $\kappa b = (\alpha b - k^2 b^2)^{1/2} \to 0$'dır, dolayısıyla $\cosh \kappa b \to 1$ ve $\frac{\sinh \kappa b}{\kappa} = b (1 + o(1))$'dir. O zaman $\frac{\kappa^2 - k^2}{k \kappa} \sinh \kappa b = \frac{(\kappa^2 - k^2) b}{k} (1 + o(1)) \to \frac{\alpha}{k}$ ve $\Delta(E) \to 2 \cos k + \frac{\alpha}{k} \sin k$'dir.
3. $E = -\kappa^2 < 0$ için $u_1 = \cosh \kappa x$ ve $u_2 = \frac{\sinh \kappa x}{\kappa}$'dir, dolayısıyla $\Delta = 2 \cosh\kappa + \frac\alpha\kappa \sinh\kappa$'dır. $\alpha \ge 0$ için $\Delta > 2$'dir. Genel olarak $\Delta - 2 = \frac{\sinh\kappa}{\kappa} (2\kappa \tanh\frac\kappa2 + \alpha)$'dır ve $\kappa \tanh\frac\kappa2$, $0$'dan $\infty$'a artar. Demek ki $\alpha < 0$ için $\Delta = 2$ olan tek bir $\kappa_0 > 0$ vardır, $\kappa > \kappa_0$ için $\Delta > 2$'dir ve spektrum $-\kappa_0^2$'de başlar.
:::

::: solution exr:essp-box-sech
$h = 10^{-3}$ ile:

| $L$ | $E_0$ | $E_1$ | $E_2$ | $E_3$ |
| --- | --- | --- | --- | --- |
| $5$ | $-3.999999993$ | $-0.998908784$ | $0.19406665$ | $0.72168811$ |
| $10$ | $-4.000000191$ | $-1.000000320$ | $0.03405031$ | $0.13509834$ |
| $20$ | $-4.000000191$ | $-1.000000369$ | $0.00720722$ | $0.02880429$ |
| $40$ | $-4.000000191$ | $-1.000000369$ | $0.00166456$ | $0.00665767$ |

$L \ge 20$ için $E_0$ ve $E_1$'in hataları fark bölümünün hatalarıdır; $h$ yarıya indirildiğinde dörtte birine inerler. $(\frac{m\pi}{2(L - 3/2)})^2$ öngörüsü $m = 1$ için $0.20142$, $0.034151$, $0.0072094$, $0.0016646$ ve $m = 2$ için $0.80568$, $0.13660$, $0.028837$, $0.0066585$'tir; bunlar büyük $L$ için $E_2$ ve $E_3$'e yakındır.

$k > 0$ için $u_k = (3t^2 - 3ikt - 1 - k^2) e^{ikx}$, $O(e^{-2|x|})$ hatayla, $+\infty$ yakınında $(1 - ik)(2 - ik) e^{ikx}$, $-\infty$ yakınında $(1 + ik)(2 + ik) e^{ikx}$'tir. $\beta = \arctan k + \arctan\frac k2$ ile $(1 - ik)(2 - ik) = \rho e^{-i\beta}$ yazın. Gerçek çözümler $\operatorname{Re}(e^{i\gamma} u_k)$'dir ve $\pm L$'deki Dirichlet koşulları $\cos(kL - \beta + \gamma) = 0 = \cos(-kL + \beta + \gamma)$ verir, dolayısıyla $2(kL - \beta) = m\pi$'dir. Küçük $k$ için $\beta \approx \frac32 k$'dir, dolayısıyla $k (2L - 3) \approx m\pi$'dir.
:::

::: solution exr:essp-lean-compact
```lean
import Mathlib

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℂ E]

theorem isCompactOperator_of_sub (S T : E →L[ℂ] E) (hS : IsCompactOperator S)
    (hTS : IsCompactOperator (T - S)) : IsCompactOperator T := by
  have h := hS.add hTS
  have e : (⇑S + ⇑(T - S) : E → E) = ⇑T := by
    ext x
    simp
  rwa [e] at h

theorem isCompactOperator_sub_trans (A C D : E →L[ℂ] E)
    (hCA : IsCompactOperator (C - A)) (hDC : IsCompactOperator (D - C)) :
    IsCompactOperator (D - A) := by
  have h := hDC.add hCA
  have e : (⇑(D - C) + ⇑(C - A) : E → E) = ⇑(D - A) := by
    ext x
    simp
  rwa [e] at h
```

`IsCompactOperator` fonksiyonun bir özelliğidir, dolayısıyla `hS.add hTS` noktasal $S + (T - S)$ toplamı hakkındadır ve `simp` bu fonksiyonun $T$ olduğunu gösterir. $0$ kompakt olduğundan bağıntı yansımalıdır ve `IsCompactOperator.neg` gereğince simetriktir; ikinci teorem onu geçişken yapar. $C - A$'sı kompakt olan sınırlı öz-eşlenik $A$ ve $C$ için @thm:essp-weyl teoreminin 2. maddesi $\sigma_{ess}(C) = \sigma_{ess}(A)$ verir, dolayısıyla $\sigma_{ess}$ her sınıf üzerinde sabittir.

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
