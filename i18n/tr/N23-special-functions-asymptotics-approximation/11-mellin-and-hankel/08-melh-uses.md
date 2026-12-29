---
title: Diskler ve katmanlar
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/08-melh-uses.md
source_hash: "5fad6d7d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Lipschitz integrali

$z$ ekseni çevresinde simetrisi olan problemler, $e^{-k|z|} J_0(kr)$'nin $k > 0$ üzerindeki integrallerine götürür. Burada $r$, eksene uzaklıktır. En basitinin kapalı bir biçimi vardır.

::: proposition prop:melh-lipschitz (Lipschitz integrali) {lean="none: Mathlib has no integral for Complex.besselJ"}
$\operatorname{Re} a > 0$ olsun ve $b$ gerçek olsun. Esas karekökle
$$ \int_0^\infty e^{-ax} J_0(bx) \, dx = \frac{1}{\sqrt{a^2 + b^2}} , $$ {#eq:melh-lipschitz}
geçerlidir ve integral mutlak yakınsar.
:::

::: proof
$|J_0| \le 1$ olduğundan (@ex:lopc-bessel) integral mutlak yakınsar. $b = 0$ için iki taraf da $\frac1a$'dır. $J_0$ çift fonksiyon olduğundan $b > 0$ alabiliriz. $t = bx$ ile integral $\frac1b (\mathcal{L}J_0)(\frac ab)$'dir. @eq:lopc-bessel gereğince bu $\frac1b \big( \frac{a^2}{b^2} + 1 \big)^{-1/2}$'dir. $b$ çarpanı pozitiftir, dolayısıyla esas karekökün altına girebilir.
:::

$a = 1$ ve $b = 2$ için değer $\frac{1}{\sqrt5} = 0.4472135955$'tir. @sec:melh-hankel kısmının diliyle, $\frac{e^{-ax}}{x}$ fonksiyonunun 0. mertebeden Hankel dönüşümü $\frac{1}{\sqrt{a^2 + y^2}}$'dir.

::: example ex:melh-layers (Bir katmanın üstünde bir yük)
Boş uzayda bir $q$ yükünün potansiyelinin $\frac{q}{\text{uzaklık}}$ olduğu birimleri kullanıyoruz. Eksen üzerinde $h > 0$ yüksekliğinde bir birim yük bulunsun. @prop:melh-lipschitz gereğince potansiyeli şudur:
$$ \frac{1}{\sqrt{r^2 + (z - h)^2}} = \int_0^\infty e^{-k|z - h|} J_0(kr) \, dk \qquad (z \ne h) . $$ {#eq:melh-charge}
Demek ki $e^{\pm kz} J_0(kr)$ modlarının bir toplamıdır. Her mod Laplace denklemini çözer, çünkü $J_0(kr)$, Bessel denklemi gereğince, $u_{xx} + u_{yy} = -k^2 u$'yu sağlar.

$z > 0$ uzayı boş olsun, $-d < z < 0$ dielektrik sabiti $\varepsilon \ge 1$ olan bir katman olsun ve $z = -d$ düzlemi, potansiyeli 0 olan bir iletken olsun. Sürekli olan, $z = -d$'de 0 olan ve $V_z$'nin $z = 0$'da bir sıçraması olan bir potansiyel gerekir: yukarıdan limit, aşağıdan limitin $\varepsilon$ katıdır. Tek bir $k$ için yukarıda $e^{-k|z-h|} + A \, e^{-k(z+h)}$'yi, katmanda ise $S \, e^{-kh} \, \frac{\sinh k(z + d)}{\sinh kd}$'yi deneriz. $z = 0$'daki koşullar $1 + A = S$ ve $1 - A = \varepsilon S \coth kd$'dir. Demek ki
$$ V = \int_0^\infty \Big( e^{-k|z-h|} + A(k) \, e^{-k(z+h)} \Big) J_0(kr) \, dk \quad (z > 0, \; z \ne h) , \qquad A(k) = \frac{1 - \varepsilon \coth kd}{1 + \varepsilon \coth kd} . $$ {#eq:melh-layer}
$-1 < A(k) \le 0$ olduğundan integral $z > 0$, $z \ne h$ için mutlak yakınsar. $\varepsilon = 1$ için $A(k) = -e^{-2kd}$'dir ve @eq:melh-charge gereğince ikinci parça, $z = -h - 2d$'deki bir $-1$ yükünün potansiyelidir. Bu, yükün iletkendeki görüntüsüdür. $d \to \infty$ için $A = \frac{1 - \varepsilon}{1 + \varepsilon}$ elde ederiz; bu da bir görüntüdür, yeri $z = -h$'dir. Başka değerler için kapalı bir biçim yoktur ve @eq:melh-layer, hesaplanması gereken bir Hankel dönüşümüdür.
:::

## Karışık koşullu bir problem

::: proposition prop:melh-disc (Bir disk için integral) {lean="none: Mathlib has no integral for Complex.besselJ"}
$r \ge 0$ olsun. Has olmayan bir integral olarak
$$ \int_0^\infty \frac{\sin x}{x} \, J_0(rx) \, dx = \begin{cases} \dfrac\pi2 , & 0 \le r \le 1 , \\[1ex] \arcsin \dfrac1r , & r > 1 . \end{cases} $$ {#eq:melh-disc}
$r > 0$ için integral mutlak yakınsar.
:::

::: proof
$r = 0$ için iddia, $x = \pi\xi$ ile, 0 noktasındaki @prop:ftr-dirichlet-integral önermesidir. $r > 0$ olsun.

*Yakınsaklık.* $u(x) = \sqrt x \, J_0(x)$ ve $q(x) = 1 + \frac{1}{4x^2}$ olsun. @eq:frob-bessel-normal gereğince $u'' + q u = 0$'dır. $E = (u')^2 + q u^2$ olsun. O zaman $E' = 2u'(u'' + qu) + q' u^2 = q' u^2 \le 0$'dır, dolayısıyla $x \ge 1$ için $u(x)^2 \le E(x) \le E(1)$'dir. Dolayısıyla $rx \ge 1$ için $|J_0(rx)| \le C (rx)^{-1/2}$'dir ve orada $\frac{\sin x}{x} J_0(rx)$ modülce en çok $C r^{-1/2} x^{-3/2}$'dir. 0 yakınında sınırlıdır.

*Sönümleyen bir çarpan.* Baskın yakınsaklık (@thm:mct-dominated) gereğince integral, $a \to 0+$ iken $I_a = \int_0^\infty e^{-ax} \, \frac{\sin x}{x} \, J_0(rx) \, dx$'in limitidir. $\frac{\sin x}{x} = \int_0^1 \cos(tx) \, dt$'yi yerine koyar ve integrallerin sırasını değiştiririz; $e^{-ax}$ çarpanı sayesinde @thm:fub-fubini buna izin verir. $\cos(tx) = \operatorname{Re} e^{itx}$ ve @prop:melh-lipschitz ile
$$ I_a = \int_0^1 \operatorname{Re} \frac{1}{\sqrt{(a - it)^2 + r^2}} \, dt . $$ {#eq:melh-disc-damped}

*Limit.* $(a - it)^2 + r^2 = r^2 - t^2 + a^2 - 2iat$'dir. $a \to 0+$ olsun. $t < r$ için kök $\sqrt{r^2 - t^2} > 0$'a yakınsar. $t > r$ için $-i \sqrt{t^2 - r^2}$'ye yakınsar ve tersinin gerçek kısmı 0'a yakınsar. Ayrıca
$$ \big| (a - it)^2 + r^2 \big| = \big| a - i(t - r) \big| \cdot \big| a - i(t + r) \big| \ge r \, |t - r| , $$
dolayısıyla integrand modülce en çok $\big( r |t - r| \big)^{-1/2}$'dir; bu, $(0, 1)$ üzerinde integrallenebilirdir ve $a$'ya bağlı değildir. Baskın yakınsaklık gereğince $I_a \to \int_0^{\min(1, r)} \frac{dt}{\sqrt{r^2 - t^2}} = \arcsin \frac{\min(1, r)}{r}$'dir.
:::

@fig:melh-disc $r$'nin bu fonksiyonunu gösteriyor.

::: figure fig:melh-disc {fig=n23-melh-disc width=0.85}
$0 \le r \le 4$ için @prop:melh-disc önermesinin fonksiyonu. $r = 1$'e kadar $\frac\pi2$, sonra $\arcsin \frac1r$'dir. $r = 1$'de süreklidir ve sağ yandaki grafik düşey bir teğetle başlar. Noktalı eğri $\frac1r$'dir.
:::

İntegrand $r$'ye göre analitik olduğu hâlde, fonksiyon eksenin bir parçasında sabittir, ötekinde değildir. Disk üzerinde potansiyeli, düzlemin geri kalanında ise başka bir koşulu veren bir problemin gereksindiği budur.

::: example ex:melh-charged-disc (Yüklü bir disk)
Yarıçapı 1 olan ince, iletken bir disk, boş uzayda $z = 0$ düzleminde, merkezi orijinde olacak biçimde duruyor. Potansiyeli $V_0$'dır. $\mathbb{R}^3$'te sürekli olan, diskin dışında [[harmonic-function|harmonik]] olan, sonsuzda 0'a yakınsayan ve disk üzerinde $V_0$ olan bir $V$ fonksiyonu arıyoruz. Maksimum ilkesi gereğince en çok bir tane vardır. Onun şu olduğunu ileri sürüyoruz:
$$ V(r, z) = \frac{2V_0}{\pi} \int_0^\infty \frac{\sin k}{k} \, J_0(kr) \, e^{-k|z|} \, dk = \frac{2V_0}{\pi} \arcsin \frac1p , \qquad p = \frac{\varrho_1 + \varrho_2}{2} , $$ {#eq:melh-disc-potential}
burada $\varrho_1 = \sqrt{(r - 1)^2 + z^2}$ ve $\varrho_2 = \sqrt{(r + 1)^2 + z^2}$, diskin kenar çemberinin en yakın ve en uzak noktasına olan uzaklıklardır.

*Kapalı biçim.* $z = 0$ için $p = \max(1, r)$'dir ve bu, @prop:melh-disc önermesidir. $a = |z| > 0$ ve önce $r > 0$ olsun. @eq:melh-disc-damped gereğince integral $\int_0^1 \operatorname{Re} \big( r^2 + (a - it)^2 \big)^{-1/2} \, dt$'dir. $t$'nin $i \operatorname{arsinh} \frac{a - it}{r}$ fonksiyonunun türevi $\big( r^2 + (a - it)^2 \big)^{-1/2}$'dir. Demek ki integral $-\operatorname{Im} \operatorname{arsinh} \frac{a - i}{r} = \beta$'dır; burada $r \sinh(\alpha + i\beta) = a + i$, $\alpha > 0$ ve $0 < \beta < \frac\pi2$'dir. Bu denklemin iki kısmı $r \sinh \alpha \cos \beta = a$ ve $r \cosh \alpha \sin \beta = 1$'dir. $p = \frac{1}{\sin \beta} > 1$ ile bunlar $r \cosh \alpha = p$ ve $r \sinh \alpha = \frac{ap}{\sqrt{p^2 - 1}}$ verir, $\cosh^2 - \sinh^2 = 1$ ile de
$$ \frac{r^2}{p^2} + \frac{z^2}{p^2 - 1} = 1 . $$
Bu, $r$ ve $z$ düzleminde odakları $(\pm 1, 0)$ ve büyük yarı ekseni $p$ olan elipstir. Demek ki $2p = \varrho_1 + \varrho_2$'dir. $r = 0$ durumu bundan çıkar, çünkü @eq:melh-disc-potential eşitliğinin iki tarafı da $r$'ye göre süreklidir.

*Koşullar.* Kapalı biçim $\mathbb{R}^3$'te süreklidir, disk demek olan $p = 1$ için $V_0$'dır ve sonsuzda 0'a yakınsar. $z \ne 0$ için integral altında türev alabiliriz (@thm:mct-parameter-derivative). $n = 0$ ile @eq:bsfn-fourier ve $\theta$'nın bir ötelemesi gereğince $J_0(k \sqrt{x^2 + y^2}) = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{ik(x \sin\theta + y \cos\theta)} \, d\theta$'dır. Demek ki $x$'e ve $y$'ye göre $m$. mertebeden türevleri modülce en çok $k^m$'dir ve $e^{-k|z|}$ çarpanı integrallenebilir bir sınır verir. Her mod harmoniktir, dolayısıyla $V$, $z \ne 0$ için harmoniktir. Kapalı biçim, düzlemin $r > 1$ olan bir noktasının yakınında $x$, $y$ ve $z$'nin pürüzsüz bir fonksiyonudur. Demek ki Laplasyeni orada süreklidir ve düzlem üzerinde de 0'dır.

*Ne söyler?* Sabit potansiyelli yüzeyler $p = \text{sabit}$ elipsoitleridir. Uzakta $p$, orijine olan uzaklığa yakındır, dolayısıyla $V \approx \frac{2V_0}{\pi \cdot \text{uzaklık}}$'tır ve diskin yükü $\frac{2V_0}{\pi}$'dir. Diskin $r < 1$ olan bir noktasının yakınında elipsin denklemi $p^2 - 1 \approx \frac{z^2}{1 - r^2}$ verir, dolayısıyla $V \approx V_0 \Big( 1 - \frac{2}{\pi} \frac{|z|}{\sqrt{1 - r^2}} \Big)$'dir. Yüzeydeki alan $\frac{2V_0}{\pi \sqrt{1 - r^2}}$'dir ve kenarda sınırsız büyür.
:::

::: check chk:melh-uses
1. $\int_0^\infty x \, e^{-3x} J_0(4x) \, dx$'i hesaplayın.
2. $a > 0$ ile $f(x) = \frac{e^{-ax}}{x}$ fonksiyonunun dönüşümü $\mathcal{H}_0 f(y) = \frac{1}{\sqrt{a^2 + y^2}}$'dir. Bu $f$ için @eq:melh-hankel-plancherel geçerli midir?
3. $\int_0^\infty \frac{\sin x}{x} \, J_0(2x) \, dx$'in değeri nedir? Hangi $b > 0$ için $\int_0^\infty \frac{\sin bx}{x} \, J_0(x) \, dx = \frac\pi2$'dir?
:::
