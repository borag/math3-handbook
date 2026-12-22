---
title: "Çözümler"
source: content/N9-partial-differential-equations/01-examples-classification/solutions.md
source_hash: "a933c455"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pcl-opening
1. Sabit $x$ için $y$'nin $u - y^2$ fonksiyonunun türevi $0$'dır, dolayısıyla $C^1$ sınıfından bir $h$ ile $u(x, y) = y^2 + h(x)$ olur. $y = x$ doğrusu her düşey doğruyu bir kez keser. $u(x, x) = \varphi(x)$ değerleri $h(x) = \varphi(x) - x^2$ verir, dolayısıyla her $\varphi \in C^1(\mathbb{R})$ için bir çözüm seçerler.
2. Mertebe $3$'tür. $u_{xxx}$ teriminin katsayısı $1$'dir ve $u u_x$ çarpımı $3$ mertebeli türev içermez. Demek ki denklem yarı doğrusaldır ve doğrusal değildir.
3. Hayır. $u = \frac{x}{1 + t}$ fonksiyonu $t > -1$ için denklemi çözer, çünkü $u_t = -\frac{x}{(1 + t)^2}$ ve $u u_x = \frac{x}{(1 + t)^2}$'dir. $w = u + u$ için, $x \ne 0$ iken $w_t + w w_x = 2u_t + 4 u u_x = 2 u u_x \ne 0$ buluruz.
:::

::: answer chk:pcl-models
1. Akı $\mathbf{F} = u b - k \nabla u$'dur. Sabit $b$ ve $k$ için ve kaynak yokken denge yasası $u_t + b \cdot \nabla u = k \Delta u$ verir.
2. Sol taraf $a u$, sağ taraf $-3b^2 u$'dur. Demek ki $a = -3b^2$'dir. $b = 0$ için fonksiyon $0$'dır ve her $a$ için denklemi çözer.
3. $\nu$ normali kutunun dışını gösterir. $\mathbf{F} \cdot \nu > 0$ ise nicelik dışarı çıkar ve içerideki miktar azalır.
:::

::: answer chk:pcl-two-variables
1. Burada $a = 1$, $b = x$, $c = y$ ve $b^2 - ac = x^2 - y$'dir. $(2, 1)$'de $3$'tür: hiperbolik. $(1, 1)$'de $0$'dır: parabolik. $(0, 1)$'de $-1$'dir: eliptik.
2. Eğim için olan denklem $y'^2 - 4 = 0$'dır, dolayısıyla karakteristikler $y - 2x = \text{sabit}$ ve $y + 2x = \text{sabit}$ doğrularıdır. $\xi = y - 2x$ ve $\eta = y + 2x$ ile denklem $v_{\xi\eta} = 0$ olur. Demek ki $C^2$ sınıfından $F$ ve $G$ ile $u = F(y - 2x) + G(y + 2x)$'tir.
3. Isı denkleminde $b^2 - ac = 0$, yeni biçimde $b^2 - ac = -1$'dir. @prop:pcl-invariant gereğince işaret değişemez.
:::

::: answer chk:pcl-symbol
1. Matrisin $x$ ve $y$ için, özdeğerleri $3$ ve $-1$ olan $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$ bloğu ve $z$ için $2$ elemanı vardır. İşaretler $(+, +, -)$'dir, dolayısıyla denklem hiperboliktir.
2. Hayır. Normal $(0, 1)$'dir ve $\sigma = y \cdot 0^2 + 1^2 = 1 \ne 0$'dır.
3. Mertebe $4$'tür, dolayısıyla $\partial_t^2$ düşük mertebeli bir terimdir. $\xi$, normalin uzay parçası olmak üzere sembol $|\xi|^4$'tür. Yalnızca $\xi = 0$ için $0$'dır, dolayısıyla karakteristik düzlemler $t = \text{sabit}$ düzlemleridir.
:::

::: answer chk:pcl-well-posed
1. Bir çözüm $x$'e bağlı değildir, dolayısıyla yalnızca sabit $g$ için vardır: birinci özellik bozulur. $g = 0$ için, $h(0) = 0$ olan her $h(y)$ fonksiyonu bir çözümdür, dolayısıyla ikincisi bozulur. Üçüncü özellik, verilen veriler için olan çözümden söz eder, dolayısıyla burada bir anlamı yoktur.
2. $g_n^{(k)}$'nin büyüklüğü şimdi $n^{k-1}$'dir. Yalnızca $k = 0$ için $0$'a yakınsar. $u_n$'nin büyüklüğü $\frac{\sinh n|y|}{n^2}$'dir ve bu hâlâ $\infty$'a ıraksar. Demek ki 3. madde doğru kalır ve problem, $g$'nin supremum normu için iyi konulmuş değildir.
3. Hata $10^{-16} \sinh(n)/n$'dir. $n = 41$ için $0.78$, $n = 42$ için $2.1$'dir. Demek ki $n$ yaklaşık $41$'dir.
:::

::: answer chk:pcl-kovalevskaya
1. $C = 3$ ve $T = \frac{1}{3e} = 0.123$'tür.
2. Adım 1'de. Bir türev $1/\varepsilon = k/\delta$ çarpanına mal olur, dolayısıyla $L$'nin $k$ kez kullanılması en çok $(Ck/\delta)^k$'ye mal olur ve $k!$ bunu geri öder. $2$ mertebeli türevlerle bedel $k^{2k}$ gibi büyürdü. Adım 4'te mertebe bir rol oynamaz.
3. Evet. $u_{xx} = u_t$ olarak yazıldığında denklem, $x$'e göre ikinci türev için çözülmüştür ve sağ tarafın $t$'ye göre mertebesi $1$'dir. $x = 0$ doğrusu karakteristik değildir. Zamanın rolünü $x$ oynamak üzere @cor:pcl-second-order, doğrunun her noktasının yakınında bir holomorf çözüm verir.
:::

::: answer chk:pcl-limits
1. $e^{-x}$'in mertebesi çift sayı olan bütün türevleri $e^{-x}$'tir. Demek ki seri $\sum_k \frac{t^k}{k!} e^{-x} = e^{t - x}$'tir ve her $t$ için yakınsar.
2. $t = 0$ doğrusu karakteristiktir. $u_t = Lu$ biçiminde $L$ operatörünün mertebesi $1$ değil, $2$'dir. Katsayılar ve veriler analitik olabilir.
3. $f$ fonksiyonu $C^\infty$ sınıfındandır ama gerçek analitik değildir.
:::

::: answer chk:pcl-computing
1. Denklem $10^{-20}$ ya da $10^{20}$ ile çarpılırsa tip değişmez ve yuvarlama hataları elemanların büyüklüğüyle orantılıdır. Yalnızca $\varepsilon$ ile, küçük denklemin bütün özdeğerleri sıfır sayılırdı.
2. $G = \sinh(10)/100 \approx e^{10}/200 = 110$.
3. Hayır. $M = I$ ve $J = 2I$ için özdeğerler $1$ ve $4$'tür. Yalnızca işaretler aynıdır. $J$ ortogonalse özdeğerler eşittir.
:::

## Alıştırmalar

::: solution exr:pcl-six-equations
1. $1$. mertebeden, doğrusal ve homojen: bütün katsayılar yalnızca $x$'e bağlıdır.
2. $2$. mertebeden, yarı doğrusal: ikinci türevlerin katsayıları sabittir ve $\sin u$, $u$'ya göre doğrusal değildir.
3. $3$. mertebeden, doğrusal.
4. $2$. mertebeden, kuazi doğrusal: ikinci türevler, $u_x$ ve $u_y$'yi içeren katsayılarla, doğrusal olarak geçer.
5. $2$. mertebeden, tümüyle doğrusal olmayan: ikinci türevlerin çarpımlarını içerir.
6. $1$. mertebeden, tümüyle doğrusal olmayan: en yüksek mertebeli olanlar birinci türevlerdir ve kare olarak geçerler.
:::

::: solution exr:pcl-type-constant
Burada $a = 1$, $b = 2$, $c = 1$ ve $b^2 - ac = 3 > 0$'dır, dolayısıyla denklem hiperboliktir. Eğimler $y'^2 - 4y' + 1 = 0$'ı çözer, dolayısıyla $y' = 2 \pm \sqrt 3$'tür. Karakteristikler $y - (2 + \sqrt 3) x = \text{sabit}$ ve $y - (2 - \sqrt 3) x = \text{sabit}$ doğrularıdır.

$\xi = y - (2 + \sqrt 3)x$ ve $\eta = y - (2 - \sqrt 3)x$ olsun. Bu, $A = C = 0$ ve $B \ne 0$ olan tersinir bir doğrusal değişken değiştirmedir. Demek ki bütün düzlemde $v_{\xi\eta} = 0$'dır ve @ex:pcl-wave-variables örneğindeki gibi şu elde edilir:
$$ u(x, y) = F \big( y - (2 + \sqrt 3) x \big) + G \big( y - (2 - \sqrt 3) x \big) , \qquad F, G \in C^2(\mathbb{R}) . $$
:::

::: solution exr:pcl-mixed-derivative
Sabit $x$ için $y \mapsto u_x(x, y)$ fonksiyonu sabittir, dolayısıyla $u_x(x, y) = u_x(x, 0)$ olur. $x$'e göre $0$'dan başlayarak integral alın: $u(x, y) - u(0, y) = u(x, 0) - u(0, 0)$. Demek ki
$$ u(x, y) = u(x, 0) + u(0, y) - u(0, 0) , $$
olur ve bütün çözümler, $C^2$ sınıfından $F$, $G$ ile $F(x) + G(y)$'dir. Verilen verilerle çözüm $u(x, y) = f(x) + g(y) - f(0)$'dır. Bunun için $u(x, 0) = f(x) + g(0) - f(0) = f(x)$ ve $u(0, y) = g(y)$ olur. Formül gereğince başka çözüm yoktur.
:::

::: solution exr:pcl-heat-solution
$u_t = -e^{-t} \sin x$ ve $u_{xx} = -e^{-t} \sin x$'tir, dolayısıyla $u_t = u_{xx}$ olur. $w = e^{at} \cos bx$ için $w_t = aw$ ve $w_{xx} = -b^2 w$ buluruz. $x = 0$'da $w$ fonksiyonu $0$ değildir, dolayısıyla $w$ ancak ve ancak $a = -b^2$ ise bir çözümdür.
:::

::: solution exr:pcl-parabolic-form
1. Burada $a = 1$, $b = -1$, $c = 1$ ve $b^2 - ac = 0$'dır. Eğim $y' = b/a = -1$'dir, dolayısıyla $\xi = x + y$ karakteristikler üzerinde sabittir. $\eta = x$ ile $\xi_x = \xi_y = \eta_x = 1$ ve $\eta_y = 0$'dır. Demek ki $A = 1 - 2 + 1 = 0$, $B = 1 - 1 = 0$ ve $C = 1$ olur. $u_x = v_\xi + v_\eta$ olduğundan kanonik biçim şudur:
$$ v_{\eta\eta} = v_\xi + v_\eta . $$
2. $E = e^{\eta/2 - \xi/4}$ ve $v = Ew$ olsun. O zaman $v_\xi = E(w_\xi - \frac14 w)$, $v_\eta = E(w_\eta + \frac12 w)$ ve $v_{\eta\eta} = E(w_{\eta\eta} + w_\eta + \frac14 w)$ olur. Bunları yerine koyun ve $E$'ye bölün:
$$ w_{\eta\eta} + w_\eta + \tfrac14 w = w_\xi - \tfrac14 w + w_\eta + \tfrac12 w . $$
$w_{\eta\eta}$ ve $w_\xi$ dışındaki bütün terimler sadeleşir, dolayısıyla $w_\xi = w_{\eta\eta}$ olur.
:::

::: solution exr:pcl-hyperbolic-form
Burada $a = 1$, $b = 0$, $c = -x^2$ ve $b^2 - ac = x^2 > 0$'dır. Eğimler $y' = \pm x$'tir, dolayısıyla karakteristikler $y \mp \frac12 x^2 = \text{sabit}$ parabolleridir. $\xi = y - \frac12 x^2$ ve $\eta = y + \frac12 x^2$ olsun. O zaman $\xi_x = -x$, $\eta_x = x$, $\xi_y = \eta_y = 1$ ve şunlar elde edilir:
$$ A = C = x^2 - x^2 = 0 , \qquad B = -x^2 - x^2 = -2x^2 . $$
Düşük mertebeli terimler $\xi_{xx} = -1$ ve $\eta_{xx} = 1$'den gelir. Demek ki denklem $-4x^2 v_{\xi\eta} - v_\xi + v_\eta = 0$ olur. $x^2 = \eta - \xi$ olduğundan kanonik biçim şudur:
$$ v_{\xi\eta} = \frac{v_\eta - v_\xi}{4(\eta - \xi)} , \qquad \eta > \xi . $$
:::

::: solution exr:pcl-invariant
1. $(p_1, q_1) = (\xi_x, \xi_y)$ ve $(p_2, q_2) = (\eta_x, \eta_y)$ yazın. $B^2 - AC$'nin terimleri şunlardır:
   - $a^2$: $p_1^2 p_2^2 - p_1^2 p_2^2 = 0$ ve aynı yolla $c^2$;
   - $ab$: $2p_1 p_2 (p_1 q_2 + q_1 p_2) - 2p_1^2 p_2 q_2 - 2p_1 q_1 p_2^2 = 0$;
   - $bc$: $2q_1 q_2 (p_1 q_2 + q_1 p_2) - 2p_1 q_1 q_2^2 - 2q_1^2 p_2 q_2 = 0$;
   - $b^2$: $(p_1 q_2 + q_1 p_2)^2 - 4 p_1 q_1 p_2 q_2 = (p_1 q_2 - q_1 p_2)^2$;
   - $ac$: $2 p_1 p_2 q_1 q_2 - p_1^2 q_2^2 - q_1^2 p_2^2 = -(p_1 q_2 - q_1 p_2)^2$.

   Toplam $(p_1 q_2 - q_1 p_2)^2 (b^2 - ac)$'dir ve $p_1 q_2 - q_1 p_2 = \det J$'dir.
2. $d = b^2 - ac$ olsun. O zaman $a Q(p, q) = (ap + bq)^2 - d q^2$'dir. $d < 0$ ise $a \ne 0$'dır ve $Q(p, q) = 0$, $q = 0$ ve $ap = 0$ verir, dolayısıyla $p = q = 0$ olur. $d \ge 0$ ve $a = 0$ ise $Q(1, 0) = 0$'dır. $d \ge 0$ ve $a \ne 0$ ise $p = -b + \sqrt d$ ve $q = a \ne 0$ alın. O zaman $ap + bq = a\sqrt d$ ve $aQ = a^2 d - d a^2 = 0$ olur. Demek ki ifade doğrudur.

   Yeni form, bir $r \in \mathbb{R}^2$ sütunu için $Q'(r) = r^{\mathsf T} J M J^{\mathsf T} r = Q(J^{\mathsf T} r)$'dir. $Q$ yalnızca $0$'da $0$ ise ve $Q'(r) = 0$ ise $J^{\mathsf T} r = 0$'dır ve $J$ tersinir olduğundan $r = 0$ olur.
:::

::: solution exr:pcl-variable-conduction
1. Isının yoğunluğu $\kappa u$, akısı $-\lambda(x) u_x$'tir. $u_t$ ve $u_{xx}$ sürekli olan $u$ için, $n = 1$ ile @prop:pcl-balance önermesi $\kappa u_t = (\lambda u_x)_x = \lambda u_{xx} + \lambda' u_x$ verir. $2$ mertebeli yalnızca bir terim vardır, o da $\lambda u_{xx}$'tir, dolayısıyla $b^2 - ac = 0$'dır ve denklem paraboliktir.
2. $u_t = 0$ ise $\lambda u_x$ bir $C$ sabitidir, dolayısıyla $u(0) = 0$ ile $u(x) = C \int_0^x \frac{ds}{\lambda(s)}$ olur. $1$'deki değer şunu verir:
$$ u(x) = \frac{\int_0^x ds/\lambda(s)}{\int_0^1 ds/\lambda(s)} . $$
$\lambda = 1 + x$ için bu, $u(x) = \frac{\log(1 + x)}{\log 2}$'dir.
:::

::: solution exr:pcl-backward-heat
1. $u_n(x, t) = \frac1n e^{n^2 (T - t)} \sin nx$ fonksiyonu için $(u_n)_t = -n^2 u_n = (u_n)_{xx}$ ve $u_n(x, T) = g_n(x)$'tir. $T = 1$ ve $n = 10$ için $t = 0$'daki büyüklük $\frac{1}{10} e^{100} = 2.7 \cdot 10^{42}$'dir.
2. Problemin iyi konulmuş olduğunu varsayın. Teklik gereğince $g = 0$ için çözüm $0$, $g_n$ için çözüm $u_n$'dir. Burada $\sup |g_n| = \frac1n \to 0$'dır, ama her $t < T$ için $\sup_x |u_n(x, t)| = \frac1n e^{n^2(T - t)} \to \infty$ olur. Bu, üçüncü özellikle çelişir.
3. $g_n(x) = e^{-n} \sin nx$ alın. $k$ mertebeli türevin büyüklüğü $n^k e^{-n} \to 0$'dır. Çözümün büyüklüğü $e^{n^2(T - t) - n}$'dir ve bu her $t < T$ için $\infty$'a ıraksar.
:::

::: solution exr:pcl-cauchy-data
1. $S$ üzerinde $z = 0$ ve $\partial_\nu z = 0$'dır. $S$ üzerinde $z = 0$ olduğundan $z$'nin her teğet yöndeki türevi $0$'dır. Demek ki $S$ üzerinde $\nabla z = 0$ olur. $\tau$, $P$'de $S$'ye teğet olsun ve $\gamma$, $S$ içinde $\gamma(0) = P$ ve $\gamma'(0) = \tau$ olan bir $C^1$ eğrisi olsun. $H\tau = 0$'ı elde etmek için $\nabla z(\gamma(s)) = 0$'ın $s = 0$'da türevini alın.

   $\tau \perp \nu$ için, $H$ simetrik olduğundan $\tau \cdot H\nu = H\tau \cdot \nu = 0$'dır. Demek ki bir $\mu$ sayısı için $H\nu = \mu\nu$ olur. $H$ ve $\mu\nu\nu^{\mathsf T}$ matrisleri $\nu$ üzerinde ve bütün $\tau \perp \nu$'ler üzerinde çakışır, dolayısıyla eşittir. $P$'de $Lz$'nin mertebesi en çok $1$ olan terimleri $0$'dır, dolayısıyla şu elde edilir:
$$ 0 = (Lz)(P) = \sum_{i,j} a_{ij}(P) \mu \nu_i \nu_j = \mu \, \sigma(P, \nu) . $$
   $\sigma(P, \nu) \ne 0$ olduğundan $\mu = 0$ ve $H = 0$ buluruz.
2. $C^2$ sınıfından olan $z = \varphi^2$'yi alın. $S$ üzerinde $z = 0$ ve $\nabla z = 2\varphi \nabla\varphi = 0$'dır, dolayısıyla Cauchy verileri $0$'dır. $S$ üzerindeki ikinci türevler $2\varphi \varphi_{x_i x_j} + 2 \varphi_{x_i} \varphi_{x_j} = 2 \varphi_{x_i} \varphi_{x_j}$'dir. $\nabla \varphi \ne 0$ olduğundan bunların en az biri $0$'dan farklıdır. $P$'de $(Lz)(P) = 2 \sigma(P, \nabla\varphi(P)) = 0$'dır.
:::

::: solution exr:pcl-light-cone
1. Koşul $\varphi_t^2 = c^2 |\nabla\varphi|^2$'dir. $\alpha \in [0, \frac{\pi}{2}]$, $(\nabla\varphi, \varphi_t)$ normali ile $t$ ekseni arasındaki açı olsun. O zaman $\tan \alpha = |\nabla\varphi| / |\varphi_t|$ olur. Teğet düzlem $t$ ekseniyle $\beta = \frac{\pi}{2} - \alpha$ açısını yapar, dolayısıyla $\tan\beta = |\varphi_t| / |\nabla\varphi|$'dir. ($\nabla\varphi = 0$ ise $\beta = \frac{\pi}{2}$'dir ve $\varphi_t \ne 0$ olduğundan yüzey orada karakteristik değildir.) Demek ki koşul $\tan\beta = c$'dir. $c = 1$ için $\beta = 45$ derecedir, genel olarak da $\beta = \arctan c$'dir.
2. $\varphi = t - \psi(x)$ ile koşul $1 = c^2 |\nabla\psi|^2$'dir. $h \in C^2$ olmak üzere $\psi = h(|x|)$ ise $|\nabla\psi| = |h'|$'dür, dolayısıyla süreklilik gereğince tek bir işaretle $h' = \pm\frac1c$ olur. Demek ki $\psi(x) = t_0 \pm \frac{|x|}{c}$'dir. Bunlar, tepesi $(0, t_0)$'da olan koninin iki yarısıdır.
:::

::: solution exr:pcl-shift-series
1. Burada $L = \partial_x$'tir ve seri $\sum_k \frac{t^k}{k!} u_0^{(k)}(x)$'tir. Bu, $u_0$'ın $x$'teki, artışı $t$ olan Taylor serisidir, dolayısıyla toplam $u_0(x + t)$'dir. Seri $|t| < R - |x|$ için yakınsamak zorundadır, çünkü $u_0$, $x$ merkezli ve bu yarıçaplı diskte holomorftur. $|x| < R - \delta$ için bu, bütün $|t| \le \delta$'ları içerir.
2. $u_0^{(k)}(x) = k!\,(1 - x)^{-k-1}$'dir ve seri $\frac{1}{1 - x} \sum_k \big( \frac{t}{1 - x} \big)^k$'dir. Ancak ve ancak $|t| < |1 - x|$ ise yakınsar. Toplam $\frac{1}{1 - x - t}$'dir.
3. Burada $C = 1$'dir, dolayısıyla $T = \delta/e$'dir ve gerçek sınır en az $\delta$'dır. Kayıp Adım 2'den gelir. O adım, bir türev için Cauchy kestirimini $k$ kez kullanır; bu, $e^k \frac{k!}{\delta^k}$'ye varan $\frac{k^k}{\delta^k}$'yi verir. $L = \partial_x$ için, $k$ mertebeli türevin kestirimi bir seferde kullanılabilir: $|u_0^{(k)}(x)| \le \frac{k!}{\delta^k} \sup |u_0|$ (@thm:cif-estimates). O zaman seri $|t| < \delta$ için yakınsar.
:::

::: solution exr:pcl-heat-diverges
1. $\frac{1}{x - i} = \frac{x + i}{x^2 + 1}$'dir ve sanal kısmı $\frac{1}{1 + x^2}$'dir. $\frac{1}{x - i}$'nin $2k$ mertebeli türevi $(2k)!\,(x - i)^{-2k-1}$'dir. Gerçek $x$ için sanal kısmın türevi, türevin sanal kısmıdır. $x - i = \rho e^{-i\theta}$ olduğundan $(2k)!\,\rho^{-2k-1} e^{i(2k+1)\theta}$ buluruz ve bunun sanal kısmı iddianın kendisidir.
2. $s_k = \sin((2k+1)\theta)$ ve $c_k = \cos((2k+1)\theta)$ olsun. O zaman $s_{k+1} = s_k \cos 2\theta + c_k \sin 2\theta$ olur. $s_k \to 0$ olduğunu varsayın. O zaman $|c_k| \to 1$ olur ve eşitlik $\sin 2\theta = 0$ verir. $0 < \theta < \pi$ olduğundan $\theta = \frac{\pi}{2}$'dir. Ama o zaman her $k$ için $|s_k| = 1$ olur; bu bir çelişkidir.
3. 2\. madde gereğince bir $\varepsilon > 0$ ve $|s_k| \ge \varepsilon$ olan sonsuz sayıda $k$ vardır. $\frac{(2k)!}{k!} = (k + 1)(k + 2) \cdots (2k) \ge k^k$'dir. Demek ki bu $k$'ler için serinin teriminin büyüklüğü en az şudur:
$$ \frac{|t|^k}{k!} (2k)!\,\rho^{-2k-1} \varepsilon \ge \frac{\varepsilon}{\rho} \Big( \frac{k |t|}{\rho^2} \Big)^k , $$
ve bu, $t \ne 0$ için $\infty$'a ıraksar. Terimler $0$'a yakınsamaz, dolayısıyla seri ıraksar.
:::

::: solution exr:pcl-ultrahyperbolic
1. $n = 4$ ile işaretler $(+, +, -, -)$'dir. Denklem eliptik değildir, $n_0 = 0$ olduğundan parabolik değildir, $n_+ = n_- = 2$ olduğundan hiperbolik değildir. Üç tipin hiçbirinden değildir. $x_1 - y_1 = 0$ düzleminin normali $(1, 0, -1, 0)$'dır ve $\sigma = 1 - 1 = 0$'dır, dolayısıyla düzlem karakteristiktir. $y_2 = 0$ düzlemi için $\sigma = -1$'dir, dolayısıyla karakteristik değildir.
2. $u_n = \frac{e^{-\sqrt n}}{n} \sin(n y_1) \sinh(n y_2)$ fonksiyonu için $(u_n)_{y_1 y_1} = -n^2 u_n$ ve $(u_n)_{y_2 y_2} = n^2 u_n$'dir ve $u_n$ $x$'e bağlı değildir. Demek ki denklemi çözer. $y_2 = 0$ üzerindeki verileri $u = 0$ ve $u_{y_2} = e^{-\sqrt n} \sin n y_1$'dir. Bunlar @prop:pcl-hadamard önermesinin verileridir ve çözümün büyüklüğü de aynıdır. Demek ki oradaki ispat kelimesi kelimesine geçerlidir.
3. @prop:pcl-cauchy-data, $y_2 = 0$ üzerinde geçerlidir. Analitik veriler için @cor:pcl-second-order düzlemin yakınında bir çözüm verir. Holmgren teoremi $C^2$'de teklik verir. Bölüm, analitik olmayan hangi veriler için bir çözüm bulunduğunu ya da başka hangi verilerin iyi konulmuş bir problem verdiğini söylemez.
:::

::: solution exr:pcl-majorants
1. $\rho < r < \rho_0$ olsun. Cauchy kestirimleri gereğince, $K$, $|x| = r$ üzerinde $|a|$, $|b|$ ve $|u_0|$ için bir sınır olmak üzere, üç serinin her birinin katsayılarının büyüklüğü en çok $K r^{-k} \le K \rho^{-k}$'dir. $\frac{M}{1 - x/\rho}$'nun katsayıları $M \rho^{-k}$'dir. $M = K$ alın.
2. $a = \sum a_i x^i$ ve $b = \sum b_i x^i$ olsun. Denklemin iki tarafındaki $t^j x^k$ katsayıları şunu verir:
$$ (j + 1)\, c_{j+1, k} = \sum_{i=0}^{k} \big( a_i (k - i + 1)\, c_{j, k-i+1} + b_i\, c_{j, k-i} \big) , $$
ve $c_{0k}$, $u_0$'ın katsayısıdır. Demek ki $c_{jk}$'ler $j$ üzerinde tümevarımla belirlenir. Yalnızca toplamlar, çarpımlar ve $j + 1$'e bölmeler geçer, dolayısıyla $c_{jk}$, katsayıları negatif olmayan bir polinomdur. $a$, $b$, $u_0$'ın yerine majorantlarını koyun. Aynı polinomlar $V$'nin $C_{jk}$ katsayılarını verir, dolayısıyla $|c_{jk}| \le C_{jk}$ olur.
3. $V_x + V = e^{-x} W_x$ olduğundan problem, $W(0, x) = \frac{M e^x}{1 - x/\rho}$ ile $\big( 1 - \frac{x}{\rho} \big) W_t = M W_x$'tir. $s_t = M$ ve $s_x = 1 - \frac{x}{\rho}$'dur, dolayısıyla her $W = h(s)$ fonksiyonu denklemi çözer. $t = 0$'da $s = x - \frac{x^2}{2\rho}$, küçük $x$ için $1 - \frac{x}{\rho} = \sqrt{1 - 2s/\rho}$, yani $x = X(s) = \rho \big( 1 - \sqrt{1 - 2s/\rho} \big)$ verir. Demek ki şu elde edilir:
$$ V = \frac{M e^{X(s) - x}}{\sqrt{1 - 2s/\rho}} , \qquad s = x - \frac{x^2}{2\rho} + Mt . $$
Bu, $|s| < \frac{\rho}{2}$ olduğu sürece, dolayısıyla $(0, 0)$ yakınında, $(t, x)$'e göre holomorftur. Oradaki kuvvet serisi $V$ için olan problemi çözer, dolayısıyla 2. maddedeki teklik gereğince $\sum C_{jk} t^j x^k$'dir ve $(0, 0)$ yakınında mutlak yakınsar. 2. madde gereğince $u$'nun serisi de orada yakınsar. İki taraftaki katsayılar aynı olduğundan toplamı denklemi çözer.
:::

::: solution exr:pcl-hadamard-lectures
1. Gerçek kısım $u_y$, sanal kısım $u_x$'tir; ikisi de $C^1$ sınıfındandır. Cauchy-Riemann denklemleri $(u_y)_x = (u_x)_y$ ve $(u_y)_y = -(u_x)_x$'tir. Birincisi ikinci türevlerin simetrisidir, ikincisi $\Delta u = 0$'dır.
2. $h$ fonksiyonu $D^+ \cup I$'ya sürekli olarak genişler. $I$ üzerinde $u = 0$'dır, dolayısıyla $u_x = 0$'dır ve $h(x) = g(x)$ gerçektir. @thm:harm-schwarz-reflection teoreminin 2. maddesi gereğince $h$, $|z| < r$ diski üzerinde holomorf bir fonksiyona genişler. Bunun $I$'nın bir noktasındaki Taylor serisi bu noktanın yakınında yakınsar ve gerçek $x$ için toplamı $g(x)$'tir. Demek ki $g$, $I$ üzerinde gerçek analitiktir.
3. $|x|^3$ fonksiyonu $C^2$ sınıfındandır, ama $0$ yakınında gerçek analitik değildir: küçük $x > 0$ için $x^3$'e eşit olan bir kuvvet serisi $x^3$'tür ve bu, $x < 0$ için $|x|^3$ değildir. Demek ki hiçbir $r > 0$ için $D^+$'da çözüm yoktur. $u$ doğrunun altında bir çözümse, $-u(x, -y)$ doğrunun üstünde aynı verilerle bir çözümdür, dolayısıyla altta da çözüm yoktur. $g_n \to g$ polinomları için $u_n$ çözümleri bütün düzlemde vardır. @prop:pcl-hadamard gereğince $g$'deki küçük değişiklikler $u$'da büyük değişiklikler verebilir, dolayısıyla $u_n$'ler yakınsamayabilir ve bir çelişki yoktur.
:::

::: solution exr:pcl-mach
Burada $a = 1 - M^2$, $b = 0$, $c = 1$'dir ve özdeğerler $1 - M^2$ ile $1$'dir. Denklem $M = 0, \dots, 0.8$ için eliptik, $M = 1$ için paraboliktir. Orada denklem $u_{yy} = 0$'dır ve karakteristikler $x = \text{sabit}$ doğrularıdır. $M > 1$ için hiperboliktir. Eğimler $(1 - M^2) y'^2 + 1 = 0$'ı çözer, dolayısıyla $m = \frac{1}{\sqrt{M^2 - 1}}$'dir.

| $M$ | $m$ eğimi | Derece cinsinden açı |
| --- | --- | --- |
| $1.2$ | $1.508$ | $56.4$ |
| $1.4$ | $1.021$ | $45.6$ |
| $1.6$ | $0.801$ | $38.7$ |
| $1.8$ | $0.668$ | $33.7$ |
| $2.0$ | $0.577$ | $30.0$ |

$\tan\theta = \frac{1}{\sqrt{M^2 - 1}}$ olduğundan $\theta$ açısı için $\sin\theta = \frac1M$'dir. $M \to 1$ (yukarıdan) iken $\theta \to 90$ derece olur ve doğrular akışa dik hâle gelir. $M \to \infty$ iken $\theta \to 0$ olur ve bozulma akışın yönüne yakın kalır. Kesin aritmetikte $M = 1$ ızgaranın bir noktasıdır; yuvarlama varken onu @alg:pcl-type algoritmasının toleransı bulur.
:::

::: solution exr:pcl-lean-heat
`HasDerivAt.exp` zincir kuralını içerir. Her `convert`, aynı sayının iki biçimi arasında bir eşitlik bırakır; `ring` bunu kapatır.

```lean
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Deriv
import Mathlib.Analysis.SpecialFunctions.ExpDeriv

open Real

theorem heat_solution (x t : ℝ) :
    HasDerivAt (fun s => exp (-s) * sin x) (-(exp (-t) * sin x)) t ∧
    HasDerivAt (fun y => exp (-t) * sin y) (exp (-t) * cos x) x ∧
    HasDerivAt (fun y => exp (-t) * cos y) (-(exp (-t) * sin x)) x := by
  refine ⟨?_, (hasDerivAt_sin x).const_mul _, ?_⟩
  · have h : HasDerivAt (fun s : ℝ => exp (-s)) (exp (-t) * -1) t :=
      (hasDerivAt_id t).neg.exp
    convert h.mul_const (sin x) using 1
    ring
  · convert (hasDerivAt_cos x).const_mul (exp (-t)) using 1
    ring
```

Üç parça $u_t = -e^{-t} \sin x$, $u_x = e^{-t} \cos x$ ve $(u_x)_x = -e^{-t} \sin x$ der. Demek ki her noktada $u_t = u_{xx}$'tir.
:::
