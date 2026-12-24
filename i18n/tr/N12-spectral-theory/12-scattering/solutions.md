---
title: "Çözümler"
source: content/N12-spectral-theory/12-scattering/solutions.md
source_hash: "a8a86ba0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:scat-opening
1. $u = \operatorname{sech}^\lambda x$ ile $u'' = (\lambda^2 - (\lambda^2 + \lambda) \operatorname{sech}^2 x) u$'dur, dolayısıyla $-u'' - \operatorname{sech}^2 x \, u = -\lambda^2 u + (\lambda^2 + \lambda - 1) \operatorname{sech}^2 x \, u$'dur ve $\lambda^2 + \lambda = 1$ olduğunda son terim sıfır olur.
2. $t = 120$'de paketin, dalga sayıları $0$'a yakın olan en yavaş parçası kuyuya henüz ulaşmamış ya da ondan henüz ayrılmamıştır ve bağlı durum boyunca olan, kütlesi $3 \cdot 10^{-9}$ olan parça orada kalır. Daha büyük bir kutuyla ve $t = 200$ ile hesaplanan değer $0.73758$'dir (@ex:scat-packet).
:::

::: answer chk:scat-wave-operators
1. $\langle \psi, \Omega(t) \varphi \rangle = \langle e^{-itH} \psi, e^{-itH_0} \varphi \rangle = e^{itE} \langle \psi, e^{-itH_0} \varphi \rangle$'dir. $H_0 = -\Delta$'nın spektrumu saf mutlak sürekli olduğundan $e^{-itH_0} \varphi$, $0$'a zayıf yakınsar, dolayısıyla $\langle \psi, \Omega_\pm \varphi \rangle$ limiti $0$'dır.
2. $\Omega_+$ bir izometri olduğundan $\Omega_+^* \Omega_+ = I$'dır. $\Omega_+ \Omega_+^*$, $\operatorname{ran} \Omega_+$ üzerine izdüşümdür; bu, yalnızca $\Omega_+$ örten olduğunda $I$'dır, dolayısıyla $H$'nin bir özdeğeri olduğunda $I$ değildir.
:::

::: answer chk:scat-cook
1. Hayır. $\int_1^\infty t^{-1/2} \, dt$ ıraksar, dolayısıyla bu sınır @eq:scat-cook koşulunu vermez; Fourier desteği kompakt ve $0$'dan uzak olan paketler sınırlı kümeler üzerinde daha hızlı azalır ve bir boyut böyle ele alınır.
2. Hayır: $\int_{|x| > 1} |x|^{-2} \, dx = 4\pi \int_1^\infty dr = \infty$'dur.
:::

::: answer chk:scat-completeness
1. Evet. O zaman $\mathcal{H}_{ac}(H) = \mathcal{H}$'dir, dolayısıyla iki görüntü de $\mathcal{H}$'dir ve $\mathcal{H}$ üzerine örten bir izometri üniterdir.
2. $H - H_0 = V$ bir çarpma operatörüdür ve bu, yalnızca $0$ ise kompakttır, dolayısıyla hiçbir zaman iz sınıfından değildir.
:::

::: answer chk:scat-scattering-operator
1. $\lVert S \rVert \le \lVert \Omega_+^* \rVert \lVert \Omega_- \rVert = 1$ ve $S^* = \Omega_-^* \Omega_+^{**} = \Omega_-^* \Omega_+$'dır.
2. $S = \Omega_+^* \Omega_+ = I$'dır.
:::

::: answer chk:scat-one-dimension
1. $|t|^2 = \frac{4k^2}{4k^2 + \alpha^2} = \frac{4}{8} = \frac12$'dir.
2. $e^{ikx} (-ik) e^{-ikx} - ik e^{ikx} e^{-ikx} = -2ik$'dir.
:::

::: answer chk:scat-resonances
1. $k_2^2 = 33.10 - 1.53i$'dir, dolayısıyla $E_r = 33.10$ ve $\Gamma = 3.06$'dır; genişliği birincinin yedi katı olan bir tepedir.
2. Öz-eşlenik $H$'nin bir özdeğeri gerçektir. $\operatorname{Im} k < 0$ olan bir $k$ kutbunda $f_+ = e^{ikx}$ çözümü sağa doğru $e^{|\operatorname{Im} k| x}$ gibi büyür, dolayısıyla $L^2$'de değildir.
:::

::: answer chk:scat-computing
1. $\cos^2 \kappa h + \kappa \sin \kappa h \cdot \frac{\sin \kappa h}{\kappa} = \cos^2 \kappa h + \sin^2 \kappa h = 1$'dir; bu, $\kappa$'nın tam fonksiyonları arasında bir özdeşliktir, dolayısıyla sanal $\kappa$ için de geçerlidir.
2. @eq:scat-breit-wigner gereğince $1/|t|^2$, $E$'ye göre ikinci dereceden bir polinoma yakındır, dolayısıyla uydurma doğrusal en küçük karelerdir. $|t|^2$'nin kendisi ise rasyonel bir fonksiyondur.
:::

## Alıştırmalar

::: solution exr:scat-free
Her $t$ için $e^{itH_0} e^{-itH_0} = I$'dır, dolayısıyla iki limit de $I$'dır ve $S = I^* I = I$'dır.
:::

::: solution exr:scat-delta-unitarity
$|2ik - \alpha|^2 = 4k^2 + \alpha^2$'dir, dolayısıyla $|t|^2 = \frac{4k^2}{4k^2 + \alpha^2}$ ve $|r|^2 = \frac{\alpha^2}{4k^2 + \alpha^2}$'dir; bunların toplamı $1$'dir.
:::

::: solution exr:scat-square-barrier
@ex:scat-square-well örneğindeki eşleme, içeride yalnızca $q^2 = k^2 - V$'yi kullanır ve $V_0$ sonuca $q^2 - k^2$ yoluyla, karesi alınarak girer. Demek ki $q = \sqrt{k^2 - V_0}$ ile $|t|^{-2} = 1 + \frac{V_0^2 \sin^2 (2qa)}{4k^2 q^2}$'dir. Engel $2qa = n\pi$ olduğunda, $n \ge 1$ ile $E = V_0 + \frac{n^2\pi^2}{4a^2}$'de saydamdır. Engelin altında $q = i\kappa$'dır ve $\sin^2$, $\sinh^2$ olur, dolayısıyla orada $|t|^2 < 1$'dir.
:::

::: solution exr:scat-gaussian
$a = 1 + 2it$ ve $u = a^{-1/2} e^{-x^2/(2a)}$ olsun. O zaman $u_t = i a^{-3/2} (x^2/a - 1) e^{-x^2/(2a)}$ ve $u_{xx} = a^{-3/2} (x^2/a - 1) e^{-x^2/(2a)}$'dır, dolayısıyla $iu_t + u_{xx} = 0$ ve $u(0) = \varphi$'dir. Schrödinger denkleminin çözümünün tekliği gereğince (@thm:ston-stone) $u(t) = e^{-itH_0} \varphi$'dir. $\operatorname{Re}(1/a) = 1/(1 + 4t^2)$ olduğundan $|u|^2 = (1 + 4t^2)^{-1/2} e^{-x^2/(1 + 4t^2)}$ ve $\lVert u(t) \rVert_\infty = (1 + 4t^2)^{-1/4}$'tür. Paket $\sqrt{1 + 4t^2}$ genişliğiyle yayılır ve sup normu $(2|t|)^{-1/2}$'nin altında kalıp ona yaklaşır. Bu, bir boyuttaki $(4\pi |t|)^{-1/2} \lVert \varphi \rVert_1$ dağılma sınırıdır, dolayısıyla o sınır keskindir.
:::

::: solution exr:scat-unitary-change
Fonksiyonel hesap gereğince $e^{itUHU^*} = U e^{itH} U^*$'dır, dolayısıyla $e^{itUHU^*} e^{-itUH_0U^*} = U \Omega(t) U^*$'dır. $U$ ve $U^*$ izometri olduğundan $U \Omega(t) U^* \psi$ ancak ve ancak $\Omega(t) U^* \psi$ yakınsarsa yakınsar ve $U^*$ örtendir.
:::

::: solution exr:scat-commutes
$\hat g(\lambda) = \int g(s) e^{is\lambda} \, ds$ olsun. Fonksiyonel hesap ve Fubini gereğince, bir Bochner integrali olarak $\hat g(H) x = \int g(s) e^{isH} x \, ds$'dir ve aynısı $H_0$ için de geçerlidir. @thm:scat-intertwining teoreminin 2. maddesiyle $\hat g(H) \Omega = \int g(s) \Omega e^{isH_0} \, ds = \Omega \hat g(H_0)$'dır. $\hat g$ fonksiyonları, düzgün normda $C_0(\mathbb{R})$'de yoğun olan Schwartz uzayını içerir. $\mathcal{M}$, $f(H) \Omega = \Omega f(H_0)$ olan sınırlı Borel $f$'lerin kümesi olsun. Bu bir vektör uzayıdır. Sınırlı noktasal limitler altında kapalıdır: noktasal olarak $f_n \to f$ ve $\sup_n \sup_\lambda |f_n(\lambda)| < \infty$ ise, @prop:ston-calculus-rules önermesinin 3. maddesi gereğince $f_n(H) \to f(H)$ ve $f_n(H_0) \to f(H_0)$ güçlü yakınsamaları geçerlidir ve $\Omega$ sınırlıdır. Düzgün bir limit sınırlı bir noktasal limittir, dolayısıyla $C_0(\mathbb{R}) \subseteq \mathcal{M}$'dir ve $1 = \lim_n e^{-\lambda^2/n}$ de $\mathcal{M}$'dedir. $a < b$ için $\min(1, n \operatorname{dist}(\lambda, \mathbb{R} \setminus (a, b)))$ fonksiyonları $C_c(\mathbb{R})$'dedir ve artarak $\chi_{(a, b)}$'ye yakınsar, dolayısıyla $\chi_{(a, b)} \in \mathcal{M}$'dir. $\chi_B \in \mathcal{M}$ olan $B$ kümeleri bir Dynkin sistemi oluşturur: $\chi_{\mathbb{R}} = 1$, $\chi_{B^c} = 1 - \chi_B$ ve ayrık $B_k$'ler için $\sum_k \chi_{B_k}$'nin kısmi toplamları $1$ ile sınırlıdır. Açık aralıklar ve $\emptyset$, Borel kümelerini üreten bir π-sistemi oluşturur, dolayısıyla @thm:salg-pi-lambda gereğince her Borel $B$ için $\chi_B \in \mathcal{M}$'dir. Doğrusallık gereğince $\mathcal{M}$ basit fonksiyonları içerir ve her sınırlı Borel fonksiyonu basit fonksiyonların düzgün bir limitidir, dolayısıyla $\mathcal{M}$ bunların hepsini içerir. $f = \chi_B$ ile $E_H(B) \Omega_\pm = \Omega_\pm E_{H_0}(B)$'dir ve eşlenikler alınınca $\Omega_+^* E_H(B) = E_{H_0}(B) \Omega_+^*$ olur. Demek ki $S E_{H_0}(B) = \Omega_+^* E_H(B) \Omega_- = E_{H_0}(B) S$'dir. O zaman $\mu_{Sx}(B) = \lVert S E_{H_0}(B) x \rVert^2 \le \mu_x(B)$'dir, dolayısıyla $x \in D(H_0)$ olduğunda $\int \lambda^2 \, d\mu_{Sx} < \infty$'dur.
:::

::: solution exr:scat-pole-bound
$x < 0$ için, $a + b = 1$ ve $ik(a - b) = ik - \alpha$ ile $f_+ = a e^{ikx} + b e^{-ikx}$'tir, dolayısıyla her $k \ne 0$ için $a = \frac{2ik - \alpha}{2ik}$ ve $b = \frac{\alpha}{2ik}$'dir. $k = i|\alpha|/2$'de $2ik = -|\alpha| = \alpha$'dır, dolayısıyla $a = 0$, $b = 1$ ve $x < 0$ için $f_+ = e^{-ikx} = e^{|\alpha| x/2}$, $x > 0$ için $e^{ikx} = e^{-|\alpha| x/2}$'dir. Bu, $L^2$'de ve $H_\alpha$'nın tanım kümesinde olan $e^{-|\alpha| |x|/2}$'dir ve $H_\alpha f_+ = k^2 f_+ = -\frac{\alpha^2}{4} f_+$'dır. $\alpha > 0$ için kutup $k = -i\alpha/2$'dedir ve orada $f_+ = e^{\alpha x/2}$, $x > 0$ için büyür.
:::

::: solution exr:scat-constant
$H_0$ ile $H_0 + c$ değişmeli olduğundan $e^{it(H_0 + c)} e^{-itH_0} = e^{itc} I$'dır. $\varphi \ne 0$ için $e^{itc} \varphi$'nin $t \to \pm\infty$ iken limiti yoktur. @thm:scat-cook teoreminde $\lVert V e^{-itH_0} \varphi \rVert = |c| \lVert \varphi \rVert$ integrallenebilir değildir. Serbest hareketle gerçek hareketin buluşması için bir potansiyel sonsuzda $0$'a yakınsamalıdır.
:::

::: solution exr:scat-transport
$V$ sınırlıdır, dolayısıyla $H$, $H^1(\mathbb{R})$ üzerinde öz-eşleniktir. $x - t$'nin sabit olduğu doğrular boyunca $u(t, x) = e^{-i \int_{x - t}^x V} \varphi(x - t)$, $\varphi \in H^1$ için $u_t + u_x = -iVu$'yu, yani $iu_t = H u$'yu sağlar; dönüşüm de üniterdir, dolayısıyla $e^{-itH}$'dir. O zaman $(e^{itH} e^{-itH_0} \varphi)(x) = e^{i \int_x^{x + t} V} \varphi(x)$'tir. Faz her $x$ için $e^{i \int_x^{\pm\infty} V}$'ye yakınsar ve baskın yakınsaklık güçlü limitleri verir. Bunlar üniterdir, dolayısıyla tamdır ve $S = \Omega_+^* \Omega_- = e^{-i \int_x^\infty V - i \int_{-\infty}^x V} = e^{-i \int_{\mathbb{R}} V}$'dir. Hareket yalnızca fazı, her durum için aynı miktarda kaydırır.
:::

::: solution exr:scat-factorization
1. $A^* = -\frac{d}{dx} + \tanh x$'tir. O zaman $A^* A u = -u'' - (\tanh x)' u + \tanh^2 x \, u = -u'' + (1 - 2 \operatorname{sech}^2 x) u$ ve $A A^* u = -u'' + (\tanh x)' u + \tanh^2 x \, u = -u'' + u$'dur.
2. Pürüzsüz fonksiyonlar üzerinde $H A^* = A^* A A^* - A^* = A^* (H_0 + 1) - A^* = A^* H_0$'dır. Demek ki $A^* e^{\pm ikx} = (\tanh x \mp ik) e^{\pm ikx}$, $V$'li denklemi çözer. $\pm\infty$'da normalleştirmek $f_+ = \frac{\tanh x - ik}{1 - ik} e^{ikx}$ ve $f_- = \frac{\tanh x + ik}{ik - 1} e^{-ikx}$ verir.
3. $\overline{f_-} = \frac{\tanh x - ik}{-ik - 1} e^{ikx}$'tir, dolayısıyla kesin olarak $f_+ = \frac{-1 - ik}{1 - ik} \overline{f_-}$'dir. Böylece $b = 0$, $r = 0$ ve $t = \frac{1 - ik}{-1 - ik} = \frac{k + i}{k - i}$'dir. $Au = 0$, $u' = -\tanh x \, u$ demektir, dolayısıyla $u = c \operatorname{sech} x$ ve $Hu = A^* A u - u = -u$'dur.
:::

::: solution exr:scat-chain-rule
Açık gösterimle $e^{itA} e^{-itC} = \Omega_{AB}(t) \Omega_{BC}(t)$'dir ve
$$ \lVert \Omega_{AB}(t) \Omega_{BC}(t) \varphi - \Omega_{AB} \Omega_{BC} \varphi \rVert \le \lVert \Omega_{BC}(t) \varphi - \Omega_{BC} \varphi \rVert + \lVert (\Omega_{AB}(t) - \Omega_{AB}) \Omega_{BC} \varphi \rVert \to 0 , $$
olur, çünkü $\lVert \Omega_{AB}(t) \rVert = 1$'dir. İkinci kısım için $\Omega' = \operatorname*{s-lim} e^{itB} e^{-itA} P_{ac}(A)$ olsun. Aynı kestirim $\Omega_+(A, B) \Omega' = \operatorname*{s-lim} e^{itA} e^{-itA} P_{ac}(A) = P_{ac}(A)$ verir, dolayısıyla her $\psi \in \mathcal{H}_{ac}(A)$, $\Omega_+(A, B) \Omega' \psi$'ye eşittir ve görüntüdedir. Öteki içerme, @thm:scat-intertwining teoreminin 4. maddesidir.
:::

::: solution exr:scat-cook-power
1. Bir boyutta $e^{-itH_0}(e^{ibx} g)(x) = e^{ibx - ib^2 t} (e^{-itH_0} g)(x - 2bt)$'dir, çünkü iki taraf da denklemi aynı başlangıç değeriyle çözer. Her koordinat için @exr:scat-gaussian ile modül $s^{-3/2} e^{-|x - a - 2bt|^2/(2s^2)}$'dir.
2. $\gamma = \min(\beta, \frac54)$ olsun, dolayısıyla $1 < \gamma$ ve $2\gamma < 3$'tür. O zaman
$$ \lVert V e^{-itH_0} \varphi_{a, b} \rVert^2 \le C^2 s^{-3} \int (1 + |x|)^{-2\gamma} e^{-|x - c|^2/s^2} \, dx \le C^2 s^{-3} \int |x|^{-2\gamma} e^{-|x|^2/s^2} \, dx , $$
olur; burada $c = a + 2bt$'dir. İkinci adım $(1 + |x|)^{-2\gamma} \le |x|^{-2\gamma} = w(x)$'i kullanır ve Gauss fonksiyonunu merkeze taşır. $e^{-|x - c|^2/s^2} = \int_0^1 \chi_{\{e^{-|x - c|^2/s^2} > \lambda\}}(x) \, d\lambda$ yazın. $0 < \lambda < 1$ için bu kümelerin her biri $\rho = s \sqrt{\ln(1/\lambda)}$ ile $B(c, \rho)$ yuvarıdır ve $c = 0$ ile aynı formül, yarıçapları aynı olan $B(0, \rho)$ yuvarlarını verir. Şimdi $\int_{B(c, \rho)} w \le \int_{B(0, \rho)} w$'dir: $B(c, \rho) \setminus B(0, \rho)$ ve $B(0, \rho) \setminus B(c, \rho)$ kümelerinin ölçüleri eşittir, birincisinde $w \le \rho^{-2\gamma}$, ikincisinde $w \ge \rho^{-2\gamma}$'dır. $x$ ve $\lambda$'ya göre Tonelli teoremi (@thm:fub-tonelli) ikinci adımı verir. $x = sy$ değişken değişikliği $s^{3 - 2\gamma} \int |y|^{-2\gamma} e^{-|y|^2} \, dy$ verir; bu, $2\gamma < 3$ olduğundan sonludur. Demek ki norm en çok $C' s^{-\gamma} \le C' |2t|^{-\gamma}$'dır.
3. Bütün $b$'ler için $f \perp \varphi_{a, b}$ ise $f(x) e^{-|x - a|^2/2}$'nin Fourier dönüşümü sıfırdır, dolayısıyla $f = 0$'dır: $\varphi_{a, b}$'lerin gerdiği $\mathcal{D}$ uzayı yoğundur ve $H^2$'nin içindedir. $V$ sınırlıdır, dolayısıyla $H$, $D(H_0)$ üzerinde öz-eşleniktir. Madde 2 ve üçgen eşitsizliği gereğince @eq:scat-cook, $\mathcal{D}$ üzerinde geçerlidir ve @thm:scat-cook uygulanır.
:::

::: solution exr:scat-step-barrier
1. $u$ ve $u'$'nün $x_0$'daki sürekliliği, $\rho = \kappa_2/\kappa_1$ ve $E_j^\pm = e^{\pm i\kappa_j x_0}$ ile şunu verir:
$$ \begin{pmatrix} A_1 \\ B_1 \end{pmatrix} = \frac12 \begin{pmatrix} (1 + \rho) E_2^+ / E_1^+ & (1 - \rho) E_2^- / E_1^+ \\ (1 - \rho) E_2^+ / E_1^- & (1 + \rho) E_2^- / E_1^- \end{pmatrix} \begin{pmatrix} A_2 \\ B_2 \end{pmatrix} . $$
2. $(A_1, B_1) = (1, r)$, $(A_2, B_2) = (t, 0)$, $x_0 = 0$ ve $\rho = \kappa/k$ ile: $1 = \frac12 (1 + \rho) t$ ve $r = \frac12 (1 - \rho) t$'dir, dolayısıyla $t = \frac{2k}{k + \kappa}$ ve $r = \frac{k - \kappa}{k + \kappa}$'dır. $A e^{i\kappa x}$'in $\operatorname{Im}(\bar u u')$ akımı $\kappa |A|^2$'dir, dolayısıyla iletilen kesir $\frac{\kappa}{k} |t|^2 = \frac{4k\kappa}{(k + \kappa)^2} = 1 - |r|^2$'dir.
3. $-a$'daki ve $a$'daki basamakların çarpımının $M_{11} = e^{2ika} (\cos 2qa - \frac{i}{2} (\frac{q}{k} + \frac{k}{q}) \sin 2qa)$ elemanı vardır; burada $q = \sqrt{k^2 - V_0}$'dır. Demek ki $|t|^{-2} = |M_{11}|^2 = 1 + \frac14 (\frac{q}{k} - \frac{k}{q})^2 \sin^2 2qa = 1 + \frac{V_0^2 \sin^2 2qa}{4k^2 q^2}$'dir.
:::

::: solution exr:scat-resonance-strength
Karekök alın: $1 - \frac{2ik}{\alpha} = \pm e^{ikd}$. $z = kd$, $w = \frac{2}{\alpha d}$ deyin ve $(-1)^n$ işaretiyle $n\pi$'nin yakınında $z$ arayın. O zaman logaritmanın asıl değeriyle $z = n\pi + \frac1i \log(1 - izw)$'dir ve küçük $w$ için sağ taraf $n\pi$'nin yakınında bir büzülme dönüşümüdür, dolayısıyla yalnız bir sabit noktası vardır. Açılırsa $\frac1i \log(1 - izw) = -zw - \frac{i}{2} z^2 w^2 + O(w^3)$, dolayısıyla $z (1 + w) = n\pi - \frac{i}{2} n^2 \pi^2 w^2 + O(w^3)$ olur ve bu, formüldür. $\alpha = 20$ ve $d = 1$ için formül $k_1 = 2.856 - 0.049i$, $k_2 = 5.712 - 0.197i$ ve $k_3 = 8.568 - 0.444i$ verir; karşılaştırılacak değerler $2.862 - 0.036i$, $5.755 - 0.133i$ ve $8.696 - 0.266i$'dir. Sonraki terim $(n\pi w)^3$ mertebesindendir, dolayısıyla açılım $n\pi \ll \alpha d$ gerektirir.
:::

::: solution exr:scat-cook1957
1. $\int e^{-2|x|} |x|^{-2} \, dx = 4\pi \int_0^\infty e^{-2r} \, dr = 2\pi$'dir. $g \in L^2$, $h \in L^r$ ve $2 \le r \le 3$ ile $1/|x| = g + h$ olsun. $1/|x| < 1$ olan $\{|x| > 1\}$ üzerinde $|g| \ge \frac{1}{2|x|}$ ya da $|h| \ge \frac{1}{2|x|}$ olmasına göre ayırın: o zaman orada $|x|^{-r} \le |x|^{-2}$ olduğu kullanılarak $\int_{|x| > 1} |x|^{-r} \le 4 \int |g|^2 + 2^r \int |h|^r < \infty$ olur. Ama $r \le 3$ için $\int_{|x| > 1} |x|^{-r} = \infty$'dur.
2. $p > 2$ olduğundan $\int |u|^p \le \lVert u \rVert_\infty^{p - 2} \int |u|^2$'dir, dolayısıyla $\lVert u \rVert_p \le \lVert u \rVert_\infty^{1 - 2/p} \lVert u \rVert_2^{2/p}$ ve $1 - \frac2p = \frac2r$'dir. $u = e^{-itH_0} \varphi$ için @eq:scat-dispersive ve üniterlik $\lVert u \rVert_p \le (4\pi |t|)^{-3/r} \lVert \varphi \rVert_1^{2/r} \lVert \varphi \rVert_2^{1 - 2/r}$ verir. $\frac12 = \frac1r + \frac1p$ olduğundan Hölder gereğince $\lVert V u \rVert_2 \le \lVert V \rVert_r \lVert u \rVert_p$'dir. Demek ki Schwartz fonksiyonu olan $\varphi$ için $\lVert V e^{-itH_0} \varphi \rVert$ en çok $|t|^{-3/r}$'nin sabit bir katıdır; bu, $3/r > 1$ olduğundan $|t| \ge 1$ üzerinde integrallenebilirdir. $V \in L^2 + L^\infty$'dur, dolayısıyla @thm:krel-kato, $H$'yi $H^2$ üzerinde öz-eşlenik yapar ve @thm:scat-cook uygulanır.
:::

::: solution exr:scat-enss1978
1. $\psi$'nin yerine $0 < a < b$ ile $E_H([a, b]) \psi$'yi koyun; $0$ bir özdeğer olmadığından böyle vektörler $\mathcal{H}_c(H)$'de yoğundur. $\chi_{[-R, R]} E_H([a, b])$ kompakttır, dolayısıyla @thm:ston-rage her $R$ için $\frac1T \int_0^T \lVert \chi_{[-R, R]} e^{-itH} \psi \rVert^2 \, dt \to 0$ verir ve köşegen bir seçim, $\lVert \chi_{[-n, n]} e^{-it_n H} \psi \rVert < \frac1n$ olan $t_n$'leri verir.
2. $\psi_n = e^{-it_n H} \psi$ olsun ve $\eta$, Fourier dönüşümünü, $0 < a'$ olmak üzere, küçük bir hata farkıyla $a' \le |\xi| \le b'$'ye kessin. $\psi_n$'nin uzaktaki parçasını, $x$ ile momentumun işaretlerinin aynı olduğu (giden) ve zıt olduğu (gelen) parçalara ayırın. Momentumlarının büyüklüğü en az $2\pi a'$ olan, $x > R$'de başlayan ve sağa hareket eden serbest bir paket, $s > 0$ anında $[-1, 1]$'den en az yaklaşık $R + c|s|$ uzaklıkta kalır. Fazda kısmi integrasyon gereğince oradaki kuyrukları $(R + |s|)^{-2}$ mertebesindendir. Demek ki $R \to \infty$ iken $\int_0^\infty \lVert V e^{-isH_0} \varphi^{out} \rVert \, ds \to 0$'dır ve @thm:scat-cook teoreminin ispatındaki gibi $\lVert \Omega_+ \varphi^{out} - \varphi^{out} \rVert \to 0$'dır. Aynısı $\varphi^{in}$ ve $s < 0$ için de geçerlidir.
3. $\lVert \varphi^{in}_n \rVert^2 = \langle \varphi^{in}_n, \psi_n \rangle + o(1) = \langle e^{it_n H} \varphi^{in}_n, \psi \rangle + o(1)$'dir ve madde 2 gereğince $e^{it_n H} \varphi^{in}_n$, orijinden en az $c t_n$ uzaklıkta bir paket olan ve $0$'a zayıf yakınsayan $e^{it_n H_0} \varphi^{in}_n$'ye yakındır. Demek ki $\varphi^{in}_n \to 0$'dır; $\psi_n$'nin $\varphi^{out}_n$'ye, onun da $\operatorname{ran} \Omega_+$'ya uzaklığı $o(1)$'dir. Bu görüntü kapalıdır ve @thm:scat-intertwining gereğince $e^{-itH}$ altında değişmezdir, dolayısıyla $\psi$'nin ona uzaklığı $\psi_n$'ninkine eşittir ve bu $0$'a yakınsar. Böylece $\mathcal{H}_c(H) \subset \operatorname{ran} \Omega_+$'dır: dalga operatörleri tamdır ve $H$'nin tekil sürekli spektrumu yoktur.
:::

::: solution exr:scat-compute
$[1.5, 3.5]$'te $k$'nin $10^5$ değeriyle uydurma, $\alpha = 10$, $20$ ve $40$ için $E_r = 7.074$, $8.199$ ve $8.959$, $\Gamma = 1.165$, $0.414$ ve $0.1264$ ve $P = 0.995$, $0.9995$ ve $0.99996$ verir. $k_1 = 2.6459 - 0.1067i$, $2.8619 - 0.0360i$ ve $2.9930 - 0.0106i$ kutupları $E_r = \operatorname{Re} k_1^2 = 6.989$, $8.189$ ve $8.958$ ve $\Gamma = -2 \operatorname{Im} k_1^2 = 1.129$, $0.412$ ve $0.126$ verir. $E_r$'deki hata, kutup gerçek eksene yaklaşırken, @eq:scat-breit-wigner bağıntısının öngördüğü gibi, $0.085$'ten $0.001$'e iner.
:::

::: solution exr:scat-lean
```lean
import Mathlib

theorem delta_unitarity (α k : ℝ) (hk : 0 < k) :
    α ^ 2 / (4 * k ^ 2 + α ^ 2) + 4 * k ^ 2 / (4 * k ^ 2 + α ^ 2) = 1 := by
  have h : 4 * k ^ 2 + α ^ 2 ≠ 0 := by positivity
  field_simp
  ring
```

`positivity`, paydanın pozitif olduğunu `hk`'den ispatlar ve `field_simp`, onu yok etmek için `h`'yi kullanır. Geriye kalan, `ring`'in kapattığı bir polinom özdeşliğidir.

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
