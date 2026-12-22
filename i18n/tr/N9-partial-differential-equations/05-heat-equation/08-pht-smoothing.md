---
title: "Pürüzsüzleştirme ve zamanın yönü"
source: content/N9-partial-differential-equations/05-heat-equation/08-pht-smoothing.md
source_hash: "b4d45711"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çözümler pürüzsüzdür

@thm:pht-cauchy gereğince $K_t * g$ çözümü, $g$'nin sıçramaları olsa bile, $t > 0$ için pürüzsüzdür. Daha fazlası doğrudur: uzay ve zamanın küçük bir parçasındaki her çözüm, dışarıda ne olursa olsun, pürüzsüzdür.

::: definition def:pht-smoothing (Pürüzsüzleştirme etkisi) {lean="none: an informal name for the smoothness of solutions for t > 0, not a definition to state"}
Bir evrim denkleminin çözümlerinin, $t = 0$'daki verileri pürüzsüz olmadığında da, her $t > 0$ anında her mertebeden türevleri varsa, denklemin bir **pürüzsüzleştirme etkisi** (smoothing effect) vardır.
:::

Taşıma denkleminin böyle bir etkisi yoktur: bir köşeyi taşır ve korur.

::: proposition prop:pht-interior (İçeride pürüzsüzlük) {lean="none: Mathlib has no interior regularity for the heat equation with a cutoff and a heat kernel representation"}
$U \subset \mathbb{R}^n$ açık olsun; $u$'nun $U \times (0, T]$ üzerinde sürekli $u_t$, $u_{x_i}$, $u_{x_i x_j}$ türevleri olsun ve orada $u_t = \Delta u$ olsun.

1. $u$'nun $U \times (0, T]$ üzerinde her mertebeden sürekli kısmi türevleri vardır.
2. Her $t \in (0, T]$ için $x \mapsto u(x, t)$ fonksiyonu $U$ üzerinde analitiktir: her noktanın yakınında Taylor serisinin toplamıdır.
:::

::: proof
Plan. Adım 1, $u$'yu bir kesme fonksiyonuyla çarpar ve çarpımı ısı çekirdeğinin bir integrali olarak yazar. Adım 2, çekirdeğin tekilliğiyle hiç karşılaşılmadığını, dolayısıyla türev alabileceğimizi görür. Adım 3, $x$'in karmaşık olmasına izin verir ve Cauchy kestirimlerini kullanır.

Adım 1. $x_0 \in U$ ve $0 < t_0 \le T$ olan $(x_0, t_0)$'ı sabitleyin. $|x - x_0| \le 3r$ kapalı yuvarı $U$'nun içinde kalacak biçimde $r > 0$ seçin ve $t_1 = \frac{t_0}{4}$, $t_2 = \frac{t_0}{2}$ alın. $|y - x_0| \le 2r$ için $1$ ve $|y - x_0| \ge 3r$ için $0$ olan pürüzsüz bir $\eta(y)$ ile $s \le t_1$ için $0$ ve $s \ge t_2$ için $1$ olan pürüzsüz bir $\theta(s)$ fonksiyonu alın. Bunlar vardır. $\varphi$ bir yumuşatıcı olsun (@def:lsp-mollifier). $\eta$ için, $A$, $|y - x_0| \le \frac52 r$ yuvarı olmak üzere $\mathbf{1}_A * \varphi_{r/2}$ alın. $\theta$ için bir boyutta, $I = [\frac38 t_0, 2T]$ olmak üzere $\mathbf{1}_I * \varphi_{t_0/8}$ alın ve onu $s \le T$ için kullanın. @prop:lsp-mollify önermesinden sonraki metin gereğince ikisi de pürüzsüzdür. $\zeta(y, s) = \eta(y) \theta(s)$ ve, $\zeta = 0$ olan yerde $v = 0$ olmak üzere, $v = \zeta u$ olsun. O zaman şu geçerlidir:
$$ v_s - \Delta v = \zeta_s u - 2 \nabla\zeta \cdot \nabla u - u \Delta\zeta = F(y, s) , $$ {#eq:pht-cutoff}
çünkü $u_s = \Delta u$'dur. $F$ fonksiyonu $\mathbb{R}^n \times [0, T]$ üzerinde süreklidir ve $U \times (0, T]$'nin kompakt bir alt kümesinin dışında $0$'dır, dolayısıyla sınırlıdır. $\zeta$'nın sabit olduğu yerde, özel olarak $|y - x_0| < 2r$ ve $s > t_2$ için de $0$'dır.

$x$'i ve $0 < t \le T$'yi sabitleyin ve $0 \le s < t$ için $G(s) = \int K_{t-s}(x - y) v(y, s) \, dy$ olsun. İntegral $|y - x_0| \le 3r$ yuvarı üzerindendir ve integrantın $s$'ye göre sürekli bir türevi vardır. Demek ki @thm:mct-parameter-derivative gereğince şu geçerlidir:
$$ G'(s) = \int_{\mathbb{R}^n} \big( -\Delta K_{t-s}(x - y) \, v + K_{t-s}(x - y) \, v_s \big) \, dy = \int_{\mathbb{R}^n} K_{t-s}(x - y) F(y, s) \, dy . $$
Son adımda Laplace operatörünü iki kısmi integrasyonla $v$'ye taşıdık; sınır terimi yoktur, çünkü yuvarın kenarının yakınında $v = 0$'dır. Şimdi $G(0) = 0$'dır. $s \to t$ için @eq:pht-near-far sınırı, sınırlı ve düzgün sürekli $v$ fonksiyonu için $G(s) \to v(x, t)$ verir. $G'$ fonksiyonu $\sup |F|$ ile sınırlıdır. Demek ki şu elde edilir:
$$ v(x, t) = \int_0^t \int_{\mathbb{R}^n} K_{t-s}(x - y) F(y, s) \, dy \, ds . $$ {#eq:pht-representation}

Adım 2. $\tau > 0$ için $K(z, \tau) = K_\tau(z)$, $\tau \le 0$ için $K(z, \tau) = 0$ olsun. Bu fonksiyon, orijin çıkarılmış $\mathbb{R}^n \times \mathbb{R}$ üzerinde pürüzsüzdür. Yalnızca $z \ne 0$ olan $(z, 0)$ noktaları bir gerekçe gerektirir. Böyle bir noktanın yakınında $\tau > 0$ için her türev, $q$ polinomları ve $l$ üsleriyle $q(z) \tau^{-l} e^{-|z|^2/(4\tau)}$ terimlerinin sonlu bir toplamıdır ve bunlar $\tau \to 0$ iken $0$'a yakınsar (@lem:tay-exp-small).

Şimdi $|x - x_0| < r$ ve $\frac34 t_0 < t \le T$ olsun. $F(y, s) \ne 0$ ise $|y - x_0| \ge 2r$ ya da $s \le t_2$'dir. Demek ki şu geçerlidir:
$$ |x - y| \ge r \qquad \text{ya da} \qquad t - s \ge \tfrac14 t_0 . $$ {#eq:pht-gap}
$(x - y, t - s)$ noktası, orijini içermeyen bir kompakt kümede kalır. Orada $K$'nin bütün türevleri sınırlıdır. Demek ki $v(x, t) = \int_0^T \int_{\mathbb{R}^n} K(x - y, t - s) F(y, s) \, dy \, ds$'nin integral altında istediğimiz kadar çok kez türevini alabiliriz ve sonuçlar süreklidir. Bu $(x, t)$'ler için $v = u$'dur. Bu, 1. maddeyi ispatlar.

Adım 3. $t = t_0$ olsun ve $x$ yerine, $|x - x_0| < r$ ve $|x'| < \frac r2$ olan bir $z = x + ix' \in \mathbb{C}^n$ noktası koyun. Çekirdekte $|x - y|^2$ yerine, gerçek kısmı $|x - y|^2 - |x'|^2$ olan $\sum_j (z_j - y_j)^2$'yi koyarız. @eq:pht-gap gereğince iki durum vardır. $|x - y| \ge r$ ise gerçek kısım en az $\frac34 r^2$'dir ve $\tau = t_0 - s$ ile çekirdek en çok $(4\pi\tau)^{-n/2} e^{-3r^2/(16\tau)}$'dur; bu, $\tau > 0$ için sınırlıdır. $\tau \ge \frac14 t_0$ ise en çok $(\pi t_0)^{-n/2} e^{r^2/(4t_0)}$'dır. Demek ki $(y, s)$ üzerinden integral bütün bu $z$'ler için yakınsar. Bu, sınırlı bir $V(z)$ fonksiyonudur, diyelim ki $|V| \le C$; $z$'ye göre süreklidir ve her $z_j$'ye göre holomorftur (@prop:cif-integral-holomorphic). Gerçek $z$ için $u(z, t_0)$'dır.

$\rho > 0$, $\rho\sqrt n < \frac r2$ olacak biçimde olsun. $|x - x_0| < \frac r2$ olan gerçek $x$ için, $|z_j - x_j| \le \rho$ olan bütün $z$'lere izin vardır. Değişkenlerde birbiri ardınca kullanılan Cauchy kestirimi (@thm:cif-estimates) şunu verir:
$$ |D^\alpha u(x, t_0)| \le C \, \alpha! \, \rho^{-|\alpha|} $$ {#eq:pht-analytic-bound}
ve bu her $\alpha$ çoklu indisi için geçerlidir. $x_0$'daki Taylor formülü (@thm:taylor-higher-order-rn) gereğince, $x_0 + h$'de, mertebesi $m$'den küçük terimlerden sonraki kalan en çok $C\rho^{-m} \sum_{|\alpha| = m} |h^\alpha| \le C\big( \frac{n|h|}{\rho} \big)^m$'dir. $|h| < \frac\rho n$ için bu, $m \to \infty$ iken $0$'a yakınsar. Bu, 2. maddedir.
:::

$t$'ye göre çözüm pürüzsüzdür, ama genel olarak analitik değildir. Tychonoff örneğinde $u(0, t) = \varphi(t)$'nin $t = 0$'daki Taylor serisi $0$'dır, $t > 0$ için ise kendisi $0$ değildir.

Sınırlı veriler için, $|\partial_{x_i} K_t|$'nin integrali $\frac{1}{\sqrt{\pi t}}$ olduğundan (@eq:pht-kernel-gradient), @thm:pht-cauchy teoreminin çözümü şunu sağlar:
$$ |u_{x_i}(x, t)| \le \frac{\sup |g|}{\sqrt{\pi t}} . $$ {#eq:pht-gradient}

## Zaman geriye işlemez

$T$ anındaki $h$ sıcaklığını bildiğimizi ve geçmişi sorduğumuzu varsayalım. $\mathbb{R}^n \times (0, T]$ üzerinde $u(\cdot, T) = h$ olan bir çözüm istiyoruz. @prop:pht-interior önermesinin 2. maddesi gereğince $h$ analitik olmalıdır. Demek ki $h$'nin bir köşesi varsa ya da $h$ bir açık küme üzerinde $0$ olup özdeş olarak $0$ değilse, ne kadar kısa olursa olsun hiçbir zaman aralığında geçmiş yoktur.

Bir geçmiş varsa, $h$'deki küçük bir hata geçmişte dev bir hataya yol açabilir.

::: example ex:pht-backward (Zamanda geriye doğru bir hata)
$t = \frac12$ anında gerçek sıcaklık $e^{-1/2} \cos x$'tir. Bir termometre $e^{-1/2} \cos x + 0.001 \cos 4x$ gösterir. İki fonksiyonun da bir geçmişi vardır, çünkü $e^{-\omega^2 t} \cos \omega x$ bir çözümdür. Birincisi $t = 0$'daki $\cos x$'ten gelir. İkincisi $\cos x + 0.001 \, e^{8} \cos 4x = \cos x + 2.98 \cos 4x$'ten gelir. Geriye doğru yarım zaman biriminde hata $e^8 = 2981$ katına çıkmıştır. @fig:pht-backward ikisini de gösteriyor.
:::

::: figure fig:pht-backward {fig=n9-pht-backward width=0.95}
(a) $t = \frac12$'deki iki sıcaklık: $e^{-1/2} \cos x$ ve $e^{-1/2} \cos x + 0.001 \cos 4x$. Eğriler birbirinden ayırt edilemez. (b) Bunların geldiği, $t = 0$'daki sıcaklıklar: $\cos x$ (ince) ve $\cos x + 2.98 \cos 4x$ (kalın).
:::

Demek ki geriye doğru problem, yalnızca sonlu sayıda türevi gören hiçbir normda iyi konulmuş değildir. Denklem ileriye doğru kısa dalgaları unutur ve hiç kimse onları kesin olmayan verilerden geri alamaz. $t \to -t$ değişikliği farklı bir denklem verir: $u_t = -\Delta u$. Isı denklemi zamanın yönünü bilir.

Kenarında değerleri $0$ olan sınırlı bir küme üzerinde geçmiş, var olduğunda, en azından biriciktir. Bölüm 8 bunu, [@evans2010, Kısım 2.3] içindeki gibi, bir enerjiyle ispatlar.

::: check chk:pht-smoothing
1. $u_t = u_{xx}$'in $\mathbb{R} \times (0, 1]$ üzerinde $u(x, 1) = |x|$ olan bir çözümü var mıdır? Ya $u(x, 1) = x^2$ olan?
2. @prop:pht-interior önermesinin ispatında $|y - x_0| < 2r$ ve $s > t_2$ için neden $F(y, s) = 0$'dır?
3. $t = 0.1$ anında bir $\varepsilon \cos 10x$ hatası yapılıyor. $t = 0$'da bu hata ne kadar büyüktür?
:::
