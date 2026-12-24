---
title: "Dalga operatörleri"
source: content/N12-spectral-theory/12-scattering/02-scat-wave-operators.md
source_hash: "228f7387"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H$ ve $H_0$, $\mathcal{H}$ üzerinde öz-eşlenik olsun. Ana durumumuz, $H^2(\mathbb{R}^n)$ üzerinde $H_0 = -\Delta$ ve $H$'yi $D(H_0)$ üzerinde, örneğin @thm:krel-kato-rellich gereğince, öz-eşlenik yapan gerçek bir $V$ potansiyeliyle $H = H_0 + V$'dir. Şunu tanımlayın:
$$ \Omega(t) = e^{itH} e^{-itH_0} , $$
bu, üniter bir operatördür. @eq:scat-asymptotic gereğince $\lVert e^{-itH} \psi - e^{-itH_0} \varphi \rVert = \lVert \psi - \Omega(t) \varphi \rVert$'dir, dolayısıyla $\psi$, $t \to \infty$ iken ancak ve ancak $\Omega(t) \varphi \to \psi$ ise $\varphi$'nin serbest hareketini izler.

::: definition def:scat-wave-operator (Dalga operatörü)
$(H, H_0)$ çiftinin **dalga operatörü** (wave operator) denen iki operatörü şunlardır:
$$ \Omega_\pm = \Omega_\pm(H, H_0) = \operatorname*{s-lim}_{t \to \pm \infty} e^{itH} e^{-itH_0} , $$
var oldukları yerde, yani her $\varphi \in \mathcal{H}$ için $\lim \Omega(t) \varphi$ var olduğunda.
:::

Demek ki $\Omega_- \varphi$, hareketi uzak geçmişte $\varphi$'nin serbest hareketi olan durumdur, $\Omega_+ \varphi$ ise uzak gelecekte $\varphi$ gibi hareket eden durumdur. @fig:scat-wave-operator, @sec:scat-opening kısmındaki kuyu için $\Omega_- \varphi$'yi gösterir. $V = 0$ ise $\Omega_\pm = I$'dır (@exr:scat-free).

::: figure fig:scat-wave-operator {fig=n12-scat-wave-operator width=0.95}
@fig:scat-opening içindeki kuyu ve ortalama dalga sayısı $0.4$ olan, merkezi $0$'daki $\varphi$ serbest paketi; $\psi = \Omega_- \varphi$, $\Omega(-300) \varphi$ olarak hesaplanmıştır. (a) $t = -60$ ve $t = 0$'da $|e^{-itH_0} \varphi|^2$ (kesikli) ve $|e^{-itH} \psi|^2$ (düz çizgi). (b) $t$'ye karşı $\lVert e^{-itH} \psi - e^{-itH_0} \varphi \rVert$'nin 10 tabanında logaritması: gerçek hareket, $t \to -\infty$ iken serbest harekete yaklaşır ve aradaki uzaklık, paketin kuyunun yakınında kalan yavaş parçasının büyüklüğü olan yaklaşık $10^{-4}$'e kadar iner. $t = -300$'de uzaklık kuruluş gereği $0$'dır ve resim $t = -240$'ta durur.
:::

::: theorem thm:scat-intertwining (Örgüleme)
$\Omega = \Omega_+$ ya da $\Omega_-$ var olsun. O zaman:

1. $\Omega$ bir izometridir ve görüntüsü kapalıdır;
2. her $s \in \mathbb{R}$ için $e^{isH} \Omega = \Omega e^{isH_0}$'dır;
3. $\Omega D(H_0) \subset D(H)$'dir ve $D(H_0)$ üzerinde $H \Omega = \Omega H_0$'dır;
4. $H_0$'ın spektrumu, örneğin $H_0 = -\Delta$'daki gibi, saf mutlak sürekliyse $\operatorname{ran} \Omega \subset \mathcal{H}_{ac}(H)$'dir.
:::

::: proof
1. $\lVert \Omega \varphi \rVert = \lim \lVert \Omega(t) \varphi \rVert = \lVert \varphi \rVert$'dir ve bir izometrinin görüntüsü tamdır, dolayısıyla kapalıdır.

2. $e^{isH} \Omega(t) = \Omega(t + s) e^{isH_0}$'dır. Bunu $\varphi$'ye uygulayın ve $t \to \pm \infty$ alın; $e^{isH}$ sınırlı olduğundan sol taraf $e^{isH} \Omega \varphi$'ye yakınsar.

3. $\varphi \in D(H_0)$ olsun. 2\. madde gereğince şu geçerlidir:
$$ \frac{e^{isH} \Omega \varphi - \Omega \varphi}{s} = \Omega \, \frac{e^{isH_0} \varphi - \varphi}{s} \to \Omega (i H_0 \varphi) \qquad (s \to 0) . $$
@def:ston-generator ve @thm:ston-stone gereğince $\Omega \varphi \in D(H)$ ve $i H \Omega \varphi = i \Omega H_0 \varphi$'dir.

4. Gerçek olmayan $z$ için 3. madde, $D(H_0)$ üzerinde $(z - H) \Omega \varphi = \Omega (z - H_0) \varphi$ verir, dolayısıyla $R_H(z) = (z - H)^{-1}$ ve $R_{H_0}(z)$ rezolventleri için $R_H(z) \Omega = \Omega R_{H_0}(z)$'dir. $\psi = \Omega \varphi$ olsun. O zaman $\Omega^* \Omega = I$ olduğundan $\langle \psi, R_H(z) \psi \rangle = \langle \Omega \varphi, \Omega R_{H_0}(z) \varphi \rangle = \langle \varphi, R_{H_0}(z) \varphi \rangle$'dir. $z = \lambda + i\varepsilon$ ve $P_\varepsilon(u) = \frac{\varepsilon}{\pi (u^2 + \varepsilon^2)}$ Poisson çekirdeğiyle sanal kısımlar, $-\pi$'ye bölününce,
$$ \int P_\varepsilon(\lambda - s) \, d\mu_\psi(s) = \int P_\varepsilon(\lambda - s) \, d\mu^0_\varphi(s) , $$
eşitliğini verir; burada $\mu_\psi$, $\psi$'nin $H$ için spektral ölçüsü, $\mu^0_\varphi$ ise $\varphi$'nin $H_0$ için spektral ölçüsüdür. $g \in C_c(\mathbb{R})$ ile çarpın ve $\lambda$'ya göre integral alın. @thm:fub-fubini gereğince taraflar $\int (P_\varepsilon * g) \, d\mu$ olur ve $\varepsilon \to 0$ iken $P_\varepsilon * g \to g$ sınırlı ve noktasal olarak geçerlidir, dolayısıyla @thm:mct-dominated gereğince $\int g \, d\mu_\psi = \int g \, d\mu^0_\varphi$'dir. $\mathbb{R}$ üzerinde sonlu bir Borel ölçüsü bu integrallerle belirlenir (@thm:rmk-riesz teoremindeki teklik), dolayısıyla $\mu_\psi = \mu^0_\varphi$'dir ve bu, mutlak süreklidir. Demek ki $\psi \in \mathcal{H}_{ac}(H)$'dir (@def:spbd-spectral-types).
:::

3\. madde gereğince dalga operatörleri, $\mathcal{H}$ üzerindeki $H_0$'ı $\operatorname{ran} \Omega_\pm$ üzerindeki $H$'ye taşır: $H$'nin görüntüye kısıtlaması $H_0$'a üniter olarak denktir. 4\. madde gereğince görüntüler $\mathcal{H}_{ac}(H)$'nin içindedir, dolayısıyla $H$'nin özvektörleri ikisine de ortogonaldir ve $H$'nin bir bağlı durumu olduğunda $\Omega_\pm$ üniter değildir. Dalga operatörleri çiftteki değişiklikler altında da iyi davranır: üniter $U$ için $\Omega_\pm(U H U^*, U H_0 U^*) = U \Omega_\pm U^*$'dır (@exr:scat-unitary-change) ve sağ taraf var olduğunda $\Omega_\pm(A, C) = \Omega_\pm(A, B) \Omega_\pm(B, C)$'dir (@exr:scat-chain-rule).

::: check chk:scat-wave-operators
1. $H_0 = -\Delta$ ve $H\psi = E\psi$ olsun. $\langle \psi, \Omega_\pm \varphi \rangle = 0$ olduğunu doğrudan tanımdan gösterin.
2. $\Omega_+^* \Omega_+ = I$ midir? $\Omega_+ \Omega_+^* = I$ midir?
:::
