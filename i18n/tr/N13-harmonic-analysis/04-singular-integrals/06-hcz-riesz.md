---
title: "Riesz dönüşümleri"
source: content/N13-harmonic-analysis/04-singular-integrals/06-hcz-riesz.md
source_hash: "1f95345e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Küre üzerinde tek fonksiyon olan en basit fonksiyonlar $\theta_j$ koordinatlarıdır. Her yön için bir operatör verirler.

::: definition def:hcz-riesz-transform (Riesz dönüşümleri) {lean="none: Mathlib has no singular integrals"}
$c_n = \Gamma(\frac{n+1}{2}) \, \pi^{-(n+1)/2}$ olsun. $j = 1, \dots, n$ için $R_j$ **Riesz dönüşümü** (Riesz transform) şudur:
$$ R_j f(x) = \lim_{\varepsilon \to 0} \, c_n \int_{|y| > \varepsilon} \frac{y_j}{|y|^{n+1}} \, f(x - y) \, dy , $$ {#eq:hcz-riesz-transform}
burada limit, $1 < p < \infty$ olmak üzere $f \in L^p(\mathbb{R}^n)$ için $L^p$'de ve $f \in L^1(\mathbb{R}^n)$ için ölçüde alınır.
:::

Çekirdek, $\Omega(\theta) = c_n \theta_j$ ile $K(x) = \Omega(x / |x|) |x|^{-n}$'dir, dolayısıyla limitler @thm:hcz-main gereğince vardır. $n = 1$, $2$, $3$ için sabitler $c_1 = \frac1\pi = 0.3183$, $c_2 = \frac{1}{2\pi} = 0.1592$ ve $c_3 = \frac{1}{\pi^2} = 0.1013$'tür. $n = 1$ için $R_1$ operatörü Hilbert dönüşümüdür.

::: proposition prop:hcz-riesz-symbol (Riesz dönüşümlerinin sembolleri) {lean="none: new; Mathlib has the multipliers of tempered distributions, but no Riesz transforms"}
$L^2(\mathbb{R}^n)$ üzerinde $R_j$ operatörünün çarpanı $-i \xi_j / |\xi|$'dir. $1 < p < \infty$ ve $f \in L^p(\mathbb{R}^n)$ için
$$ \sum_{j=1}^n R_j^2 f = -f . $$ {#eq:hcz-riesz-squares}
:::

::: proof
@prop:hcz-symbol gereğince çarpan, $V(\omega) = \int \theta \operatorname{sgn}(\omega \cdot \theta) \, d\sigma$ vektörüyle $-\frac{i\pi}{2} c_n V_j(\omega)$'dır. $\omega$'yı sabit bırakan her ortogonal dönüşüm, $\sigma$'nın değişmezliği gereğince $V(\omega)$'yı da sabit bırakır. Demek ki $V(\omega) = a_n \omega$'dır, burada $a_n = \omega \cdot V(\omega) = \int |\omega \cdot \theta| \, d\sigma = \int |\theta_1| \, d\sigma$'dır. $a_n$'yi bulmak için $|x_1| e^{-\pi |x|^2}$'nin $\mathbb{R}^n$ üzerinde integralini iki yoldan alırız:
$$ \frac1\pi = 2 \int_0^\infty t e^{-\pi t^2} dt = a_n \int_0^\infty r^n e^{-\pi r^2} dr = a_n \, \frac{\Gamma(\frac{n+1}{2})}{2 \pi^{(n+1)/2}} = \frac{a_n c_n}{2} . $$ {#eq:hcz-riesz-constant}
Demek ki $a_n c_n = \frac2\pi$'dir ve çarpan $-i \omega_j$'dir. Çarpanların karelerinin toplamı $-1$'dir. Bu, @eq:hcz-riesz-squares eşitliğini $L^2$ üzerinde ve süreklilik gereğince, $L^2 \cap L^p$'nin yoğun olduğu $L^p$ üzerinde verir.
:::

::: corollary cor:hcz-riesz-norm (Boyuta bağlı olmayan normlar) {lean="none: new; Mathlib has no Riesz transforms and no bound for the Hilbert transform on Lp"}
$1 < p < \infty$ olsun. Bütün $n$ ve $j$ için, $f \in L^p(\mathbb{R}^n)$ ise $\lVert R_j f \rVert_p \le \lVert H \rVert_p \lVert f \rVert_p$'dir. $u \in \mathcal{S}(\mathbb{R}^n)$ ve bütün $i$ ve $j$ için
$$ \partial_i \partial_j u = -R_i R_j \Delta u , \qquad \lVert \partial_i \partial_j u \rVert_p \le \lVert H \rVert_p^2 \, \lVert \Delta u \rVert_p . $$ {#eq:hcz-second-derivatives}
:::

::: proof
@eq:hcz-riesz-constant gereğince $\int |c_n \theta_j| \, d\sigma = c_n a_n = \frac2\pi$'dir ve @thm:hcz-rotations $\frac\pi2 \cdot \frac2\pi = 1$ çarpanını verir. $-R_i R_j$'nin çarpanı $\xi_i \xi_j / |\xi|^2$'dir, dolayısıyla özdeşlik @eq:hcz-second-symbol eşitliğidir. Şimdi ilk sınırı iki kez kullanın.
:::

Bu, @eq:hcz-question sorusunu yanıtlar. $1 < p < \infty$ olan her $p$ için bütün ikinci türevler, bütün boyutlar için aynı olan bir sabitle Laplasyenle sınırlıdır. $p = 2$ için sabit, @eq:hcz-second-l2 eşitsizliğindeki gibi $1$'dir.

Riesz dönüşümleri $H$'nin $\mathbb{R}^n$'deki doğru karşılığıdır, çünkü koordinatlar gibi dönerler. $f_\rho(x) = f(\rho x)$ olduğunu anımsayın.

::: proposition prop:hcz-riesz-rotation (Koordinatlarla birlikte dönen operatörler) {lean="none: new; Mathlib has no Riesz transforms"}
$n \ge 2$ olsun ve $T_1, \dots, T_n$, $L^2(\mathbb{R}^n)$ üzerinde çarpanları sınırlı operatörler olsun. Her $r > 0$ sayısı ve bütün $f$ için $T_j (f_r) = (T_j f)_r$ olduğunu ve her $\rho = (\rho_{jk})$ ortogonal matrisi için şunun geçerli olduğunu varsayalım:
$$ T_j (f_\rho) = \sum_{k=1}^n \rho_{kj} \, (T_k f)_\rho \qquad (j = 1, \dots, n) . $$ {#eq:hcz-covariance}
O zaman bütün $j$ için $T_j = c R_j$ olan bir $c \in \mathbb{C}$ vardır. Riesz dönüşümleri bu koşulları sağlar.
:::

$L^2(\mathbb{R}^n)$ üzerinde sınırlı bir operatörün sınırlı bir çarpanı, Bölüm 3'ün doğru üzerinde kullandığı gibi, ancak ve ancak operatör ötelemelerle değişmeliyse vardır. Önermenin ispatı @exr:hcz-riesz-rotation alıştırmasıdır. Çarpanlar cinsinden @eq:hcz-covariance, $m = (m_1, \dots, m_n)$ için $m(\rho\xi) = \rho \, m(\xi)$ der. Demek ki $m(\xi)$, $\xi$'yi sabit bırakan bütün $\rho$'lar altında sabit kalır ve $\xi$'nin bir katıdır. Düzlemde yansımalar gereklidir: $(-R_2, R_1)$ çifti @eq:hcz-covariance koşulunu bütün dönmeler için sağlar.

::: example ex:hcz-square (Bir karenin Riesz dönüşümü)
$f$, $Q = [0, 1]^2$'nin gösterge fonksiyonu olsun. $\frac{x_1 - y_1}{|x - y|^3} = \partial_{y_1} \frac{1}{|x - y|}$ olduğundan önce $y_1$ üzerinden integral alabiliriz. $Q$'nun dışındaki ve $x_1 \ne 0, 1$ olan $x$ için
$$ R_1 f(x) = \frac{1}{2\pi} \big( S(x_1 - 1) - S(x_1) \big) , \qquad S(a) = \operatorname{arsinh} \frac{x_2}{|a|} + \operatorname{arsinh} \frac{1 - x_2}{|a|} . $$ {#eq:hcz-square}
Aynı formül $Q$'nun içinde de geçerlidir: kesip çıkardığımız $|x - y| = \varepsilon$ çemberi üzerinde $\frac{1}{|x - y|}$ sabittir, dolayısıyla çemberin katkısı $0$'dır. $a = |x_1 - 1|$ küçük ve $0 < x_2 < 1$ olsun. $t \to \infty$ için $\operatorname{arsinh} t = \log 2t + o(1)$ olduğundan $R_1 f(x) = \frac1\pi \log \frac1a + O(1)$'dir. Demek ki $f$ sınırlı olduğu halde $R_1 f$ karenin iki kenarında sınırsızdır. $(0.99, 0.5)$'te değer $1.31$, merkezde $0$'dır. @fig:hcz-riesz bunu gösteriyor.
:::

::: figure fig:hcz-riesz {fig=n13-hcz-riesz width=0.95}
Birim karenin $f$ gösterge fonksiyonunun $R_1 f$ Riesz dönüşümü. Solda: düzlemdeki değerler, pozitif için mavi, negatif için kırmızı. Renk $\pm 0.05$, $\pm 0.1$, $\pm 0.2$, $\pm 0.4$ ve $\pm 0.8$ yüksekliklerinde değişir. Değerler $x_1 = \frac12$ doğrusuna göre yansımada işaret değiştirir. Sağda: $x_2 = \frac12$ doğrusu üzerindeki değerler. $x_1 = 0$ (düşey eksen) ve $x_1 = 1$ (kesikli) kenarlarında bir logaritma gibi $-\infty$'a ve $\infty$'a giderler.
:::

::: check chk:hcz-riesz
1. $L^2$ üzerinde $\langle R_j f, g \rangle = -\langle f, R_j g \rangle$ olduğunu ve gerçek $f$ için $R_j f$'nin gerçek olduğunu gösterin.
2. $u \in \mathcal{S}(\mathbb{R}^n)$ olsun ve $\Lambda u$'nun dönüşümü $2\pi |\xi| \, \hat u(\xi)$ olsun. $\partial_j u = -R_j \Lambda u$ ve $\Lambda u = \sum_j R_j \partial_j u$ olduğunu gösterin.
3. $f \in L^2$ için $\lVert R_1 f \rVert_2^2 + \dots + \lVert R_n f \rVert_2^2$'yi hesaplayın.
:::
