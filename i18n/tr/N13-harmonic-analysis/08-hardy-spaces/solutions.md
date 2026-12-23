---
title: "Çözümler"
source: content/N13-harmonic-analysis/08-hardy-spaces/solutions.md
source_hash: "5f6e2761"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:hhs-opening
1. İntegral $1 - 4c$'dir, dolayısıyla yalnızca $c = \frac14$ için.
2. $s = \frac{\sqrt2}{2}$ ile $(1 + s)(1 - s) = s^2$'dir. Bu $\pi F(1 + s) = \log \frac{1 + s}{1 - s} = 2 \log (1 + \sqrt2)$ verir, dolayısıyla $\lVert Hf_1 \rVert_1 = \frac8\pi \log (1 + \sqrt2) = 2.2444$'tür.
3. @eq:hhs-antiderivative içindeki oran $1 - \frac{N}{(x - 1)(x - N)}$'dir. Demek ki baş terim $- \frac{N}{\pi x^2}$'dir.
:::

::: answer chk:hhs-atoms
1. $ca$ fonksiyonu bir atomdur, çünkü üç koşul geçerli kalır. Toplam genel olarak bir atom değildir. $a_1 = \frac12 \operatorname{sgn}(x) 1_{\{|x| < 1\}}$ ve $a_2(x) = a_1(x - 4)$ olsun. O zaman $a_1 + a_2$'nin modülü $\frac12$'dir, ama desteğini içeren bir aralığın uzunluğu en az $6$'dır.
2. Atomların katlarının sonlu bir toplamı sınırlı ve kompakt desteklidir. Böyle toplamların limiti sınırsız olabilir, örneğin $[0, 8^{-j}]$ aralıkları üzerindeki, $|a_j| = 8^j$ olan $a_j$ atomlarıyla $\sum_j 2^{-j} a_j$. Demek ki sonlu toplamlar tam bir uzay değildir.
3. $Q$ üzerindeki ortalama $0$'dır ve daha küçük her dyadik aralık üzerinde $1$ ya da $-1$'dir. Demek ki $Q$ üzerinde $M_Q f = 1$'dir.
:::

::: answer chk:hhs-singular
1. Yalnızca küpten uzakta, $K(x, y) a(y)$'nin integralinde $K(x, z)$'yi çıkardığımız yerde. Küpün yakınında $L^2$ üzerindeki sınır yeter.
2. $A = 1$ ile $\lVert f \rVert_1 \le C \lVert f \rVert_{H^1}$ der. Çekirdek $0$'dır. Bu, daha büyük bir sabitle @prop:hhs-complete önermesinin 1. maddesidir.
3. $Hf \in L^1$ olduğundan integral baskın yakınsaklık gereğince $0$'a yakınsar. $[-r, r]$ üzerindeki bir atom için, $R \ge 2r$ ise büyüklüğü $\frac rR$'dir. $f$'nin bir ayrışımında istenildiği kadar uzun aralıklar üzerinde atomlar olabilir, dolayısıyla ortak bir $r$ yoktur.
:::

::: answer chk:hhs-maximal
1. $f$ fonksiyonu $[0, 2]$ üzerindeki bir atomun $2$ katıdır, dolayısıyla @eq:hhs-atom-grand gereğince büyük $|x|$ için $\mathcal{G} f(x) \le \frac{C}{x^2}$'dir. Azalma daha hızlı değildir. $\varphi \in C_c^\infty$, $\lVert \varphi \rVert_{(L)} \le 1$ olacak biçimde seçilen bir $c > 0$ ile, $|y| \le 2$ için $c y$ olsun. Büyük $|x|$ ve $t = |x|$ için $f * \varphi_t(x) = \frac{c}{t^2} \int f(y) (x - y) \, dy = \frac{c}{x^2}$ elde ederiz.
2. Adım 2'de $\Lambda < \infty$ için. Bu olmadan $\Lambda^{1/2}$'ye bölemeyiz. Adım 1'de $\varphi$ için seri düzgün yakınsar ve $f \in L^1$, onun evrişimle yer değiştirmesine izin verir.
3. $b_{k+1,i} \, \eta_{k,j}$ çarpımlarının integrali $0$ değildir. $c_{k,j,i}$ sayıları $\int A_{k,j} = 0$'ı sağlar ve $\sum_j c_{k,j,i} = 0$ olduğundan $j$ üzerinden toplamı değiştirmezler.
:::

::: answer chk:hhs-riesz
1. Maksimal operatör $L^2$ üzerinde sınırlıdır ve $|h|^{1/2} \in L^2$'dir. $|G|$ için son adım, yanlış olan $\lVert M|h| \rVert_1 \le C \lVert h \rVert_1$'i gerektirir. Ayrıca $W^{1/2}$ yerel integrallenebilirdir, ama $W$'nin öyle olması gerekmez.
2. $f$ fonksiyonu değildir, çünkü $\int f = \pi$'dir. $g$ fonksiyonu $- \frac12 f'$'dür ve $Hf = \frac{x}{1 + x^2}$'dir. $H$ türevle değişmeli olduğundan $Hg = - \frac12 \cdot \frac{1 - x^2}{(1 + x^2)^2}$'dir. Bu integrallenebilirdir, dolayısıyla $g \in H^1(\mathbb{R})$'dir.
3. $\frac52 - 2 + \frac12 = 1$. $|x| > t$ için $\pi P_t(x) = \frac{t}{x^2} - \frac{t^3}{x^4} + \dots$'dır. İki toplam $\frac52 - 4 + \frac32 = 0$ ve $\frac52 - 16 + \frac{27}{2} = 0$'dır.
:::

::: answer chk:hhs-duality
1. $b$ sınırlı olduğundan $\ell_b(f) = \int fb = 1 + 1 = 2$'dir.
2. Madde 1'in son paragrafı her $f \in H^1$ için $\ell_{b_N}(f) \to \ell_b(f)$ olduğunu gösterir ve $\ell_{b_N}(f) = \int fb_N$'dir. Örnekte $b_N$ çift fonksiyon, bütün $a_j$'ler tek fonksiyondur. Demek ki $\int f b_N = \sum_j 2^{-j} \int a_j b_N = 0$ ve $\ell_b(f) = \sum_j 2^{-j} \int a_j b = 0$'dır.
3. $X_Q$ üzerindeki $|\ell(f)| \le C |Q|^{1/2} \lVert f \rVert_2$ sınırında. $H^1$ atomları yalnızca $|\ell(f)| \le \lVert \ell \rVert \, |Q| \, \lVert f \rVert_\infty$ verir ve $L^\infty$'un bir alt uzayı üzerindeki sınırlı bir fonksiyonelin bir fonksiyondan gelmesi gerekmez.
:::

::: answer chk:hhs-div-curl
1. $s$'nin seçiminde. $n = 1$ için $\frac1n < \frac1s < 1$ koşulunun çözümü yoktur ve $1 < r < n$ olan bir $r$ yoktur.
2. Koşul $\frac12 < \frac1s < 1$'dir, yani $1 < s < 2$'dir. $s = \frac43$ için $\frac1r = \frac32 - \frac34 = \frac34$ ve $r = \frac43$ elde ederiz.
3. $u \in C_c^\infty(\mathbb{R}^2)$ gerçek olsun ve $0$ olmasın ve $E = B = (\partial_2 u, - \partial_1 u)$ olsun. O zaman $\operatorname{div} E = 0$ ve $E \cdot B = |\nabla u|^2$'dir. Bunun integrali pozitiftir, dolayısıyla $H^1$'de değildir.
:::

::: answer chk:hhs-interpolation
1. $q = 1$ ile $b_k$ parçaları yalnızca $\frac{1}{|Q_k|} \int |b_k| \le C \beta \alpha$'yı sağlar. @ex:hhs-not-hardy gereğince böyle bir fonksiyonun $H^1$'de olması gerekmez.
2. Doğru üzerinde koşul $\gamma \le 1$'dir ve bu, $2$ moment verir. Düzlemde $|\gamma| \le 2$'dir ve bu, $1 + 2 + 3 = 6$ moment verir.
3. $A_2 = 1$ ve, $\lVert f \rVert_1 \le \lVert f \rVert_{H^1}$ olduğundan, $A_1 \le 1$'dir. Sınır $\lVert f \rVert_p \le C \lVert f \rVert_p$'dir.
:::

::: answer chk:hhs-computing
1. $K = 2$ ve $g_2 = f$'dir. $k = 1$ için, ilk yarısındaki $3$ değerinden ötürü, yalnızca $[0, \frac12)$ seçilir. Ortalaması $1$'dir, dolayısıyla $g_1 = 1, 1, -1, -1$'dir ve parça $c = \frac12 \cdot 2 = 1$ ile $2, -2$'dir. $k = 0$ için aynı aralık seçilir ve parça $0$'dır. $k = -1$ için $Q$'nun tümü seçilir ve parça $c = 1$ ile $1, 1, -1, -1$'dir.
2. Küçük $2^k$ için $Q$ aralığı seçilir ve $g_k = f_Q \ne 0$'dır. Demek ki adım 4'ün koşulu hiçbir zaman gerçekleşmez. Parçaların toplamı $f - f_Q$'dur.
3. $\sum_j s_j = 0$ ve $\sum_j s_j x_j = - \int f$'dir. Demek ki $\pi F(x) = (\log |x| + 1) \int f + o(1)$'dir ve $|F|$, $\log |x|$ gibi $\infty$'a ıraksar.
:::

## Alıştırmalar

::: solution exr:hhs-which
$f_2$ ve $f_4$ fonksiyonları $[-1, 1]$ ve $[0, 4)$ üzerinde atomdur. $f_1$ için, desteği içeren bir aralığın uzunluğu en az $2$'dir ve orada $|f_1| = 1 > \frac12$'dir. $f_3$ için integral $\frac12 \ne 0$'dır.
:::

::: solution exr:hhs-scaling
$a$, $Q$ üzerinde bir atomsa $r^n a(rx - h)$, $\frac1r (Q + h)$ küpü üzerinde bir atomdur: integrali $0$'dır ve $r^n / |Q|$ bu küpün ölçüsünün tersidir. Demek ki bir $f = \sum_j c_j a_j$ ayrışımı $g = \sum_j r^{-n} c_j \cdot r^n a_j(rx - h)$ verir ve $\lVert g \rVert_{H^1} \le r^{-n} \lVert f \rVert_{H^1}$'dir. Ters dönüşüm $f(x) = g(\frac{x + h}{r})$ öteki eşitsizliği verir.
:::

::: solution exr:hhs-integral
İntegral $L^1$ üzerinde sürekli bir fonksiyoneldir ve @eq:hhs-decomposition serisi $L^1$'de yakınsar. Demek ki $\int f = \sum_j c_j \int a_j = 0$'dır. $f \ge 0$ ve $\int f = 0$ ise hemen her yerde $f = 0$'dır. Son soru için $\int f = 2 - c$'dir, dolayısıyla yalnızca $c = 2$ olabilir. $c = 2$ için fonksiyon $[0, 1]$ üzerinde $-1$, $(1, 2]$ üzerinde $1$'dir. Bu, bir atomun $2$ katıdır.
:::

::: solution exr:hhs-constant
$cf$, $Q$ üzerinde bir atomsa $|Q| \ge 2$ ve $|c| \le \frac12$'dir. $|c| \le \frac12$ ise $cf$, $[0, 2)$ üzerinde bir atomdur. Buradan $f = 2 \cdot \frac12 f$, $\lVert f \rVert_{H^1} \le 2$ verir. Alt sınır $\lVert f \rVert_{H^1} \ge \lVert f \rVert_1 = 2$'dir.
:::

::: solution exr:hhs-bounded
$f \ne 0$ ve $c = |Q| \, \lVert f \rVert_\infty$ olsun. O zaman $\frac fc$, $Q$ üzerinde bir atomdur, dolayısıyla $\lVert f \rVert_{H^1} \le c$'dir. İki blok için $Q = [0, N + 1)$, $N + 1$'i verir. @ex:hhs-telescoping örneğinin $N = 2^m - 1$ için sınırı $2 \log_2(N + 1)$'dir ve bu, büyük $N$ için çok daha küçüktür. Bir tek atom, büyük bir küp üzerinde her yerde küçük olmak zorundadır, ama $f$ yalnızca iki küçük aralık üzerinde büyüktür.
:::

::: solution exr:hhs-tail
$\int_e^\infty \frac{dx}{x \log^2 x} = 1$ olduğundan $f$ integrallenebilirdir ve $\int f = 0$'dır. $X > e$ ile $x = -X$ olsun. @eq:hhs-tail içindeki gibi
$$ \pi Hf(-X) = - \int \frac{f(y)}{X + y} \, dy = \int_0^1 \frac{dy}{X + y} - \int_e^\infty \frac{1}{X + y} \cdot \frac{dy}{y \log^2 y} . $$
Birinci integral en az $\frac{1}{X + 1} \ge \frac1X - \frac{1}{X^2}$'dir. İkincisinde $\frac{1}{X + y} = \frac1X - \frac{y}{X(X + y)}$ yazarız. O zaman ikinci integral $\frac1X - \frac1X \int_e^\infty \frac{dy}{(X + y) \log^2 y}$'dir. $y > X$ için $X + y \le 2y$'dir, dolayısıyla son integral en az $\int_X^\infty \frac{dy}{2y \log^2 y} = \frac{1}{2 \log X}$'tir. Birlikte
$$ \pi Hf(-X) \ge \frac{1}{2 X \log X} - \frac{1}{X^2} . $$
Sağ tarafın $X > e$ üzerinden integrali sonsuzdur. Demek ki $Hf \notin L^1(\mathbb{R})$'dir ve @thm:hhs-singular gereğince $f \notin H^1(\mathbb{R})$'dir.
:::

::: solution exr:hhs-fourier
$L^1$'deki bir fonksiyonun dönüşümü süreklidir ve $\hat f(0) = \int f = 0$'dır. $a \ne 0$ bir atom olsun. O zaman Fourier evirme formülü gereğince $\hat a \ne 0$'dır, dolayısıyla bir $\xi_1$ için $\hat a(\xi_1) \ne 0$'dır ve $\xi_1 \ne 0$'dır. $S \xi_0 = \xi_1$ olan tersinir bir $S$ matrisi seçin ve $f(x) = a(S^{-T} x)$ olsun; burada $S^{-T}$, devrik matrisin tersidir. $x = S^T y$ değişken değiştirmesi $\hat f(\xi) = |\det S| \, \hat a(S \xi)$ verir, dolayısıyla $\hat f(\xi_0) \ne 0$'dır. $f$ fonksiyonu sınırlı ve kompakt desteklidir ve $\int f = 0$'dır. @exr:hhs-bounded gereğince $f \in H^1$'dir.
:::

::: solution exr:hhs-two-blocks
$m \ge 1$, $2^{m-1} < N + 1 \le 2^m$ olan tam sayı olsun. $[0, 2^m)$'nin içindeki, uzunluğu $\ell \le 2^{m-1}$ olan her aralık, $[0, 2^m)$'nin içindeki, uzunluğu $2 \ell$ olan bir aralığın içindedir. Demek ki $|I_j| = 2^j$ olan $I_0 = [N, N + 1) \subset I_1 \subset \dots \subset I_m = [0, 2^m)$ aralıkları vardır. $2^{-j} 1_{I_j} - 2^{-j-1} 1_{I_{j+1}}$ fonksiyonu $I_j$ üzerinde $2^{-j-1}$, $I_{j+1}$'in geri kalanı üzerinde $-2^{-j-1}$'dir. Bu, $I_{j+1}$ üzerinde bir atomdur. $j < m$ üzerinden toplam $1_{I_0} - 2^{-m} 1_{[0, 2^m)}$'dir, dolayısıyla normu en çok $m$'dir. @ex:hhs-telescoping gereğince $1_{[0, 1)} - 2^{-m} 1_{[0, 2^m)}$'nin normu da en çok $m$'dir. Farkın normu en çok $2m \le 2 + 2 \log_2 (N + 1)$'dir.
:::

::: solution exr:hhs-l2-atoms
Bir ölçek değişikliği $Q$'yu $[0, 1)^n$'ye götürür ve o zaman dyadik maksimal fonksiyonla $M_Q a \le M_d a$'dır. Demek ki $\lVert M_Q a \rVert_{L^q(Q)} \le q' \lVert a \rVert_q$'dur; $q < \infty$ için @eq:hmx-dyadic-lp gereğince, $q = \infty$ için de hiçbir ortalama $\lVert a \rVert_\infty$'dan büyük olmadığından. Hölder eşitsizliği şunu verir:
$$ \int_Q M_Q a \, dx \le |Q|^{1/q'} \, q' \, \lVert a \rVert_q \le q' \, |Q|^{1/q'} \, |Q|^{1/q - 1} = q' . $$
Şimdi @lem:hhs-dyadic, $\lVert a \rVert_{H^1} \le 6 \cdot 2^n q'$'yü verir. $\lVert a \rVert_q \le |Q|^{1/q} \cdot \frac{1}{|Q|}$ olduğundan her $H^1$ atomu bir $L^q$ atomunun koşullarını sağlar. Demek ki $L^q$ atomlarıyla norm en çok $\lVert f \rVert_{H^1}$'dir. Öteki yönde, $L^q$ atomlarıyla $f = \sum_j c_j a_j$ olsun. Seri $H^1$ Banach uzayında mutlak yakınsar ve $\lVert f \rVert_{H^1} \le 6 \cdot 2^n q' \sum_j |c_j|$'dir.
:::

::: solution exr:hhs-hardy-inequality
$a$, uzunluğu $\ell$ ve merkezi $z$ olan bir $I$ aralığı üzerinde bir atom olsun. $\int a = 0$ olduğundan
$$ |\hat a(\xi)| = \Big| \int a(x) \big( e^{-2\pi i x \xi} - e^{-2 \pi i z \xi} \big) \, dx \Big| \le 2 \pi |\xi| \int_I \frac{|x - z|}{\ell} \, dx = \frac{\pi \ell}{2} \, |\xi| . $$
Demek ki $\int_{|\xi| \le 1/\ell} \frac{|\hat a|}{|\xi|} \, d\xi \le \frac{\pi \ell}{2} \cdot \frac2\ell = \pi$'dir. Cauchy-Schwarz eşitsizliği ve Plancherel teoremi gereğince
$$ \int_{|\xi| > 1/\ell} \frac{|\hat a|}{|\xi|} \, d\xi \le \lVert a \rVert_2 \Big( \int_{|\xi| > 1/\ell} \frac{d\xi}{\xi^2} \Big)^{1/2} \le \ell^{-1/2} (2 \ell)^{1/2} = \sqrt2 . $$
$f = \sum_j c_j a_j$ ise her $\xi$ için $|\hat f(\xi)| \le \sum_j |c_j| \, |\hat a_j(\xi)|$'dir, çünkü seri $L^1$'de yakınsar. Buradan $f$ için integral en çok $(\pi + \sqrt2) \sum_j |c_j|$'dir. İnfimum alın.
:::

::: solution exr:hhs-llogl
$Q$ yuvarı içeren bir küp, $B$ ise $Q$'yu içeren bir yuvar olsun. $B$ için @thm:hmx-llogl gereğince $Mf$ fonksiyonu $B$ üzerinde integrallenebilirdir. $x \in R \in \mathcal{D}(Q)$ ise $R$, sıfır ölçülü bir küme farkıyla, $r = \sqrt n \, \ell(R)$ olan $B_r(x)$ yuvarının içindedir ve $|B_r(x)| = C |R|$'dir. Demek ki $Q$ üzerinde $M_Q f \le C Mf$'dir ve $\int_Q M_Q f < \infty$'dur. @lem:hhs-dyadic gereğince $f \in H^1$'dir.
:::

::: solution exr:hhs-positive
$\delta = R - R'$ olsun ve $B' = B_{R'}(z)$ üzerinde $h = f$, başka yerde $h = 0$ olsun. $\Phi \ge 0$, $\int \Phi = 1$, $B_1(0)$'ın dışında $\Phi = 0$ ve $B_{1/2}(0)$ üzerinde $\Phi \ge c > 0$ olan bir $\Phi \in C_c^\infty(\mathbb{R}^n)$ seçin. $x \in B'$ olsun.

$0 < r < \frac\delta2$ ise $B_{2r}(x)$ yuvarı, $f \ge 0$ olan $B_R(z)$'nin içindedir. $B_r(x)$ üzerinde $\Phi_{2r}(x - y) \ge c \, (2r)^{-n}$'dir. Demek ki
$$ \frac{1}{|B_r(x)|} \int_{B_r(x)} h \, dy \le C \int \Phi_{2r}(x - y) f(y) \, dy \le C \, M_\Phi f(x) . $$
$r \ge \frac\delta2$ ise $h$'nin ortalaması en çok $C \delta^{-n} \lVert f \rVert_1$'dir. Buradan $B'$ üzerinde $Mh \le C M_\Phi f + C_\delta \lVert f \rVert_1$'dir. Sağ taraf @thm:hhs-maximal gereğince $B'$ üzerinde integrallenebilirdir. @thm:hmx-llogl teoreminin karşıt kısmı gereğince $h \log^+ h$ integrallenebilirdir.
:::

::: solution exr:hhs-not-reflexive
$a_j$'ler atomdur, dolayısıyla $\lVert a_j \rVert_{H^1} \le 1$'dir. Bir alt dizinin bir $f \in H^1(\mathbb{R})$'ye zayıf yakınsadığını varsayalım. $\ell_b$ fonksiyonelleriyle test ederiz.

$b \in C_c(\mathbb{R})$ olsun. O zaman $\int a_j b$, $b$'nin $(0, \frac1j)$ ve $(-\frac1j, 0)$ üzerindeki ortalamalarının farkının yarısıdır ve $0$'a yakınsar. Demek ki bütün $b \in C_c(\mathbb{R})$'ler için $\int fb = \ell_b(f) = 0$'dır ve hemen her yerde $f = 0$'dır. Şimdi $b = \operatorname{sgn} \in \mathrm{BMO}$ olsun. O zaman bütün $j$'ler için $\ell_b(a_j) = \int |a_j| = 1$'dir, ama $\ell_b(f) = 0$'dır. Bu bir çelişkidir.

@thm:wtop-reflexive-ball teoreminin 2. maddesi gereğince refleksif bir uzaydaki sınırlı bir dizinin zayıf yakınsak bir alt dizisi vardır. Demek ki $H^1(\mathbb{R})$ refleksif değildir. @thm:hhs-duality gereğince BMO, $H^1$'in dualidir, dolayısıyla BMO'nun duali $H^1$'in ikinci dualidir. Kanonik gömme örten değildir.
:::

::: solution exr:hhs-poincare-cubes
$Q$ üzerinde $F = |\nabla v|$, başka yerde $F = 0$ olsun. Küp dışbükeydir, dolayısıyla $x, y \in Q$ için $x$'ten $y$'ye doğru parçası $Q$'nun içindedir ve $|x - y| \le \sqrt n \, \ell(Q)$'dur. @lem:hhs-poincare lemmasının ispatındaki gibi
$$ |v(x) - v_Q| \le \frac{1}{|Q|} \int_0^{\sqrt n \, \ell(Q)} \rho^{n-1} \, d\rho \int_{|\theta| = 1} \int_0^\infty F(x + s\theta) \, ds \, d\sigma(\theta) = \frac{n^{n/2}}{n} \int \frac{F(w)}{|x - w|^{n-1}} \, dw . $$
@thm:hip-hls gereğince $\lVert (v - v_Q) 1_Q \rVert_q \le C \lVert F \rVert_r$'dir. $|Q|^{1/q}$'ya böleriz ve $|Q|^{-1/q} = |Q|^{1/n} |Q|^{-1/r} = \ell(Q) \, |Q|^{-1/r}$'dir.
:::

::: solution exr:hhs-riesz-higher
*Madde 1.* $\lambda_0, \dots, \lambda_n$ özdeğerler ve $|\lambda_0|$ en büyük modül olsun. O zaman $|Ae|^2 \le \lambda_0^2$'dir. $\lambda_0 = - \sum_{i \ge 1} \lambda_i$ olduğundan Cauchy-Schwarz eşitsizliği $\lambda_0^2 \le n \sum_{i \ge 1} \lambda_i^2 = n (\lVert A \rVert^2 - \lambda_0^2)$ verir. Demek ki $\lambda_0^2 \le \frac{n}{n+1} \lVert A \rVert^2$'dir.

*Madde 2.* $h$'nin ikinci türevlerinin $A$ matrisi simetriktir ve izi $\Delta h = 0$'dır. $F$'nin bileşenleri harmonik olduğundan $\Delta |F|^2 = 2 \lVert A \rVert^2$'dir. $|F|^2$'nin gradyanı $2AF$'dir. $F \ne 0$ olan yerde $|F|^q = (|F|^2)^{q/2}$ için zincir kuralı şunu verir:
$$ \Delta |F|^q = q \, |F|^{q-2} \, \lVert A \rVert^2 + q (q - 2) \, |F|^{q-4} \, |AF|^2 . $$
$q \ge 2$ için bu negatif değildir. $q < 2$ için $e = F / |F|$ ile 1. madde, bunun en az $q |F|^{q-2} \lVert A \rVert^2 \big( 1 - (2 - q) \frac{n}{n+1} \big)$ olduğunu gösterir. Son çarpan ancak ve ancak $q \ge \frac{n-1}{n}$ ise $\ge 0$'dır.

*Madde 3.* $t > 0$ için şöyle olsun:
$$ h(x, t) = - \int \frac{\hat f(\xi)}{2\pi |\xi|} \, e^{2\pi i x \cdot \xi - 2\pi t |\xi|} \, d\xi , \qquad F = (\partial_t h, \partial_1 h, \dots, \partial_n h) . $$
İntegral yakınsar, çünkü $\hat f$ sınırlıdır ve $n \ge 2$ için $\frac{1}{|\xi|}$, $0$'ın yakınında integrallenebilirdir. İntegral işaretinin altında türev alırız. Demek ki $h$ gerçek ve harmoniktir, $\partial_t h = P_t * f$'dir ve @prop:hcz-riesz-symbol gereğince $\partial_j h = P_t * R_j f$'dir. Türevler $F$'de 2. maddedekinden başka bir sırada bulunur, ama bu $|F|$'yi değiştirmez. $F_0 = (f, R_1 f, \dots, R_n f) \in L^1$ ve $q = \frac{n-1}{n} \ge \frac12$ olsun.

$|F|^q$ fonksiyonu süreklidir ve küçük küreler üzerindeki ortalamasını aşmaz: $F$'nin bir sıfırında bu açıktır, başka yerde $\Delta |F|^q \ge 0$'dan çıkar. $F = P_t * F_0$ ve $F_0 \in L^1$ olduğundan, $t \ge \varepsilon$ için sonsuzda $0$'a yakınsar. $t = \varepsilon$ için sınır değerlerinin, $P_t(x) \le C (|x|^2 + t^2)^{-n/2}$ olduğundan, $t > 0$ için harmonik, $t \ge 0$ için sürekli ve sonsuzda $0$ olan bir Poisson genişlemesi vardır. Demek ki @eq:hhs-majorant için yapılan akıl yürütme, çemberler yerine kürelerle, şunu verir:
$$ |F(x, t + \varepsilon)|^q \le \int P_t(x - y) \, |F(y, \varepsilon)|^q \, dy . $$
$\varepsilon \to 0$ iken $L^1$'de $F(\cdot, \varepsilon) = P_\varepsilon * F_0 \to F_0$'dır. $\big| |v|^q - |w|^q \big| \le |v - w|^q$ olduğundan $L^{1/q}$'da $|F(\cdot, \varepsilon)|^q \to |F_0|^q$'dur. Buradan
$$ |P_t * f(x)| \le |F(x, t)| \le \big( M(|F_0|^q)(x) \big)^{1/q} . $$
$\frac1q > 1$ olduğundan $M$, $L^{1/q}$ üzerinde sınırlıdır ve $\lVert \sup_t |P_t * f| \rVert_1 \le C \int |F_0| \, dx$'tir.

Geriye, $P_1$'in yerine $\lVert \Phi \rVert_{(L)} < \infty$ olan bir $\Phi$ çekirdeği koymak kalır. $n + 1 + 2I \ge L$ olsun. $1 \le s \le 2$ ve $|x| \ge 4$ için binom serisi şunu verir:
$$ P_s(x) = c_n \frac{s}{(s^2 + |x|^2)^{(n+1)/2}} = \sum_{i=0}^\infty \beta_i \, s^{2i+1} \, |x|^{-n-1-2i} . $$
$1, s, s^3, \dots, s^{2I-1}$ polinomları $[1, 2]$ üzerinde doğrusal bağımsızdır. Doğrusal bağımsız $I + 1$ fonksiyon için, değerlerin matrisinin tersinir olduğu $I + 1$ nokta vardır. Demek ki $\sum_i \kappa_i = 1$ ve $0 \le k < I$ için $\sum_i \kappa_i s_i^{2k+1} = 0$ olan sonlu çoklukta $s_i \in [1, 2]$ ve $\kappa_i$ sayıları vardır. O zaman $\Phi = \sum_i \kappa_i P_{s_i}$'nin integrali $1$'dir. Serisinde $i < I$ olan terimler birbirini götürür. Serinin terim terim türevini alabiliriz, dolayısıyla $|x| \ge 4$ için $\Phi$ ve türevleri en çok $C |x|^{-L}$'dir. Demek ki $\lVert \Phi \rVert_{(L)} < \infty$ ve $M_\Phi f \le \sum_i |\kappa_i| \sup_t |P_t * f|$'dir. Şimdi @thm:hhs-maximal iddiayı verir.

$f \notin L^2$ için ispat [@feffermanstein1972] makalesindedir.
:::

::: solution exr:hhs-latter
Kısım 8.4'teki $3 \Rightarrow 1$ ispatını aynı kümeler, fonksiyonlar ve sayılarla kullanırız. Şimdi $|O_k| \le 2^{-kp} \lVert \mathcal{G} f \rVert_p^p < \infty$'dur, dolayısıyla $O_k \ne \mathbb{R}^n$'dir ve Whitney küpleri vardır. $|g_k| \le C 2^k$ ve $|A_{k,j}| \le C 2^k$ sınırları aynı ispatla geçerlidir.

*Yakınsaklık.* $\int |f - g_k| \le \int_{O_k} |f| + C 2^k |O_k|$'dir. $\mathcal{G} f \le C Mf$ olduğundan @eq:hmx-cut-bound, $2^k |O_k| \le C \int_{\{|f| > c 2^k\}} |f|$ verir ve bu, $k \to \infty$ iken $0$'a yakınsar. Ayrıca $|O_k| \to 0$'dır. Demek ki $k \to \infty$ iken $L^1$'de $g_k \to f$'dir ve $k \to -\infty$ iken $g_k$ düzgün olarak $0$'a yakınsar. Sabit tutulan $k$ için $\sum_j A_{k,j}$ serisi $L^1$'de $g_{k+1} - g_k$'ye yakınsar. Buradan distribüsyonlar anlamında $f = \sum_k \sum_j A_{k,j}$'dir.

*Bir tek seri.* $\psi \in C_c^\infty$ için $\int A_{k,j} \psi$ sayılarının çift serisi mutlak yakınsar, dolayısıyla parçaların sırası önemli değildir. Gerçekten, $\int A_{k,j} = 0$ şunu verir:
$$ \Big| \int A_{k,j} \, \psi \, dx \Big| \le C \, 2^k |Q_{k,j}| \, \min \big( \lVert \psi \rVert_\infty , \; \ell(Q_{k,j}) \, \lVert \nabla \psi \rVert_\infty \big) . $$
$k \ge 0$ için $2^k |O_k| \le C \lVert f \rVert_1$ ve $\ell(Q_{k,j}) \le |O_k|^{1/n} \le 2^{-kp/n} \lVert \mathcal{G} f \rVert_p^{p/n}$'yi kullanırız. $k < 0$ ve $p < 1$ için $2^k |O_k| \le 2^{k(1 - p)} \lVert \mathcal{G} f \rVert_p^p$'yi kullanırız. $p = 1$ için bütün $2^k |O_k|$'lerin toplamı en çok $2 \lVert \mathcal{G} f \rVert_1$'dir.

*Katsayılar.* $Q = 12 Q_{k,j}$ ve $c = C 2^k |Q|^{1/p}$ olsun. O zaman $|a| \le |Q|^{-1/p}$, $\int a = 0$ ve $Q$'nun dışında $a = 0$ olmak üzere $A_{k,j} = c \, a$'dır. Toplam şudur:
$$ \sum |c|^p = C \sum_{k \in \mathbb{Z}} 2^{kp} \sum_j |Q_{k,j}| = C \sum_{k \in \mathbb{Z}} 2^{kp} |O_k| \le C \, \lVert \mathcal{G} f \rVert_p^p . $$
Son adımda, $2^k < \mathcal{G} f(x)$ olan bütün $k$'ler üzerinden $2^{kp}$'nin toplamı en çok $C \, \mathcal{G} f(x)^p$'dir.

*Karşıt.* $a$, merkezi $z$ olan $Q$ üzerinde böyle bir fonksiyon olsun. @eq:hhs-atom-grand içindeki gibi $\mathcal{G} a \le C |Q|^{-1/p}$'dir ve $Q^*$'ın dışında $\mathcal{G} a(x) \le C |Q|^{1 - 1/p} \, \ell(Q) \, |x - z|^{-n-1}$'dir. $p$'inci kuvvetin $\mathbb{R}^n \setminus Q^*$ üzerindeki integrali, ancak ve ancak $p(n + 1) > n$ ise sonludur ve $Q$'ya bağlı olmayan bir sınırı vardır. Demek ki $p > \frac{n}{n+1}$ yeter. Bu aynı zamanda gereklidir. $\int y_1 a(y) \, dy = m \ne 0$ olsun ve $\varphi \in C_c^\infty$, $\lVert \varphi \rVert_{(L)} \le 1$ ile, $|y| \le 2$ için $c y_1$ olsun. Büyük $|x|$ ve $t = |x|$ için $a * \varphi_t(x) = - c m \, t^{-n-1}$ elde ederiz. Demek ki $\mathcal{G} a \ge c |m| \, |x|^{-n-1}$'dir ve bu, $p \le \frac{n}{n+1}$ için sonsuzda $L^p$'de değildir. Bu $p$'ler için Kısım 8.8'in atomları daha çok moment gerektirir ve [@latter1978] ayrışımı onlar için ispatlar.
:::

::: solution exr:hhs-compute
$|x| > 2N$ için dönüşüm işaret değiştirmez, dolayısıyla parça $|F(-2N)| + |F(2N)|$'dir. Program (bkz. `TestTails`) şunları bulur:

| $N$ | $1$ | $10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
|---|---|---|---|---|---|---|---|
| $\lVert Hf_N \rVert_1$ | $2.2444$ | $5.0886$ | $8.0193$ | $10.9510$ | $13.8828$ | $16.8145$ | $19.7462$ |
| $\lvert x \rvert > 2N$'den gelen parça | $0.5494$ | $0.3555$ | $0.3502$ | $0.3498$ | $0.3497$ | $0.3497$ | $0.3497$ |

$|t| \to \infty$ iken $L(t) - L(t - 1) = \log |t| + 1 + o(1)$ ile $\pi F(2N) \to \log 2$ ve $\pi |F(-2N)| \to \log \frac32$ elde ederiz. Demek ki limit $\frac1\pi \log 3 = 0.3497$'dir. Büyüme, iki bloğun kuyruklarının henüz birbirini götürmediği $|x| \le 2N$'dedir.
:::

::: solution exr:hhs-lean
Sonlu bir toplamın integrali integrallerin toplamıdır. Norm için her noktada üçgen eşitsizliğini kullanırız.

```lean
import Mathlib.MeasureTheory.Integral.Bochner.Basic

open MeasureTheory

theorem sum_atoms {α ι : Type*} [MeasurableSpace α] {μ : Measure α}
    (s : Finset ι) (c : ι → ℂ) (a : ι → α → ℂ)
    (ha : ∀ j ∈ s, Integrable (a j) μ)
    (h0 : ∀ j ∈ s, ∫ x, a j x ∂μ = 0)
    (h1 : ∀ j ∈ s, ∫ x, ‖a j x‖ ∂μ ≤ 1) :
    ∫ x, ∑ j ∈ s, c j * a j x ∂μ = 0 ∧
      ∫ x, ‖∑ j ∈ s, c j * a j x‖ ∂μ ≤ ∑ j ∈ s, ‖c j‖ := by
  have hc : ∀ j ∈ s, Integrable (fun x => c j * a j x) μ :=
    fun j hj => (ha j hj).const_mul _
  constructor
  · rw [integral_finsetSum s hc]
    refine Finset.sum_eq_zero fun j hj => ?_
    rw [integral_const_mul, h0 j hj, mul_zero]
  · calc ∫ x, ‖∑ j ∈ s, c j * a j x‖ ∂μ
        ≤ ∫ x, ∑ j ∈ s, ‖c j * a j x‖ ∂μ :=
          integral_mono (integrable_finsetSum s hc).norm
            (integrable_finsetSum s fun j hj => (hc j hj).norm)
            fun x => norm_sum_le _ _
      _ = ∑ j ∈ s, ‖c j‖ * ∫ x, ‖a j x‖ ∂μ := by
          rw [integral_finsetSum s fun j hj => (hc j hj).norm]
          refine Finset.sum_congr rfl fun j _ => ?_
          simp_rw [norm_mul]
          exact integral_const_mul _ _
      _ ≤ ∑ j ∈ s, ‖c j‖ := Finset.sum_le_sum fun j hj =>
          mul_le_of_le_one_right (norm_nonneg _) (h1 j hj)
```

İntegrallenebilir sözcüğü çıkarılamaz. $\mathbb{R}$ üzerinde $a_1 = 1$ ve $a_2 = 1_{[0, 1]} - 1$ olsun. İki fonksiyondan hiçbiri integrallenebilir değildir. Mathlib'de $a_1$, $a_2$, $|a_1|$ ve $|a_2|$'nin integralleri $0$'dır, ama $a_1 + a_2 = 1_{[0, 1]}$'in integrali $1$'dir.

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
