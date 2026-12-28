---
title: "Homojen çekirdekler"
source: content/N13-harmonic-analysis/04-singular-integrals/05-hcz-homogeneous.md
source_hash: "9d6e2fde"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Omega$, $S^{n-1}$ küresi üzerinde bir fonksiyon ve $K(x) = \Omega(x / |x|) \, |x|^{-n}$ olsun. O zaman $r > 0$ için $K(rx) = r^{-n} K(x)$'tir. Kutupsal koordinatlar gereğince
$$ \int_{r < |x| < R} K(x) \, dx = \log \frac Rr \int_{S^{n-1}} \Omega \, d\sigma . $$
Demek ki @eq:hcz-cancel ancak $\Omega$'nın ortalaması $0$ ise sağlanır ve o zaman integral bütün $r$ ve $R$ için $0$'dır. $\Omega$ ayrıca sürekli türevlenebilirse $\nabla K(rx) = r^{-n-1} \nabla K(x)$'tir. Demek ki $|\nabla K(x)| \le A |x|^{-n-1}$'dir ve @thm:hcz-main, $L = 0$ limitiyle uygulanır. Bu çekirdekler için $T$'nin çarpanını hesaplayabiliriz. Bölüm 3'teki gibi ona $T$'nin sembolü deriz.

::: proposition prop:hcz-symbol (Homojen bir çekirdeğin sembolü) {lean="none: new; Mathlib has multipliers of tempered distributions, but no symbol of a singular kernel"}
$\Omega$, $S^{n-1}$ üzerinde $\int \Omega \, d\sigma = 0$ olan sınırlı bir Borel fonksiyonu olsun. $\xi \ne 0$ ve $\omega = \xi / |\xi|$ için $m(\xi)$ şöyle tanımlansın:
$$ m(\xi) = \int_{S^{n-1}} \Omega(\theta) \Big( \log \frac{1}{|\omega \cdot \theta|} - \frac{i \pi}{2} \operatorname{sgn}(\omega \cdot \theta) \Big) d\sigma(\theta) . $$ {#eq:hcz-symbol}
$\int_{\varepsilon < |x| < R} K(x) e^{-2\pi i x \cdot \xi} dx$ integrallerinin mutlak değeri en çok $C_n \sup |\Omega|$'dır ve $\varepsilon \to 0$ ve $R \to \infty$ için $m(\xi)$'ye yakınsarlar. $f \in L^2(\mathbb{R}^n)$ için $T_{\varepsilon,R} f$ ve $T_\varepsilon f$ kesilmeleri $L^2$'de, çarpanı $m$ olan operatöre yakınsar.
:::

::: proof
$s = \omega \cdot \theta$, $a = 2\pi \varepsilon |\xi|$ ve $b = 2\pi R |\xi|$ olsun. $t = 2\pi r |\xi|$ ile kutupsal koordinatlarda integral şudur:
$$ \int_{S^{n-1}} \Omega(\theta) \int_a^b e^{-its} \, \frac{dt}{t} \, d\sigma(\theta) = \int_{S^{n-1}} \Omega(\theta) \int_a^b \big( e^{-its} - \cos t \big) \, \frac{dt}{t} \, d\sigma(\theta) , $$
çünkü $\Omega$'nın ortalaması $0$'dır. $s = 0$ olan kümenin küre üzerindeki ölçüsü $0$'dır. $s \ne 0$ olsun. İç integralin gerçek kısmı şudur:
$$ \int_{a|s|}^{b|s|} \frac{\cos u}{u} \, du - \int_a^b \frac{\cos u}{u} \, du = \int_{a|s|}^a \frac{\cos u}{u} \, du - \int_{b|s|}^b \frac{\cos u}{u} \, du . $$
Sağdaki iki integral de en çok $\log \frac{1}{|s|}$'dir. $a \to 0$ için birincisi $\log \frac{1}{|s|}$'ye yakınsar, çünkü $\cos u \to 1$'dir. $b \to \infty$ için ikincisi kısmi integrasyon gereğince $0$'a yakınsar. Sanal kısım $-\operatorname{sgn}(s) \int_{a|s|}^{b|s|} \frac{\sin u}{u} \, du$'dur. @prop:res-dirichlet-integral gereğince bu, bir $C$ sabitiyle sınırlıdır ve $-\frac\pi2 \operatorname{sgn}(s)$'ye yakınsar.

Demek ki iç integral en çok $2 \log \frac{1}{|s|} + C$'dir. Bu, küre üzerinde integrallenebilirdir. $\sigma$'nın dönmeler altında değişmezliği gereğince $\omega = e_1$ alabiliriz ve
$$ \frac1n \int_{S^{n-1}} \log \frac{1}{|\theta_1|} \, d\sigma(\theta) \le \int_{|x| < 1} \log \frac{1}{|x_1|} \, dx \le 2^{n-1} \int_{-1}^1 \log \frac{1}{|t|} \, dt = 2^n , $$
burada ilk adım, $r < 1$ için $\log \frac{1}{r |\theta_1|} \ge \log \frac{1}{|\theta_1|}$ olduğunu kullanır. Baskın yakınsaklık sınırı ve limiti verir. Plancherel teoremi ve baskın yakınsaklık gereğince $T_{\varepsilon,R} f$, $L^2$'de yakınsar. $R \to \infty$ için her noktada $T_{\varepsilon,R} f \to T_\varepsilon f$ olduğundan Fatou lemması $T_\varepsilon f$ için aynı limiti verir.
:::

Sembol yarı doğrular üzerinde sabittir, $m(r\xi) = m(\xi)$. Çift fonksiyon olan bir $\Omega$ yalnızca logaritmayı, tek fonksiyon olan bir $\Omega$ yalnızca işareti görür.

::: example ex:hcz-symbol ($(x_1^2 - x_2^2) / |x|^4$'ün sembolü)
Düzlemde $\theta = (\cos \varphi, \sin \varphi)$ ve $\Omega(\theta) = \cos 2\varphi$ olsun, dolayısıyla $K(x) = \frac{x_1^2 - x_2^2}{|x|^4}$'tür. $\omega = (\cos \psi, \sin \psi)$ ve $t = \varphi - \psi$ olsun. O zaman $\omega \cdot \theta = \cos t$ ve $\cos 2\varphi = \cos 2t \cos 2\psi - \sin 2t \sin 2\psi$'dir. $\sin 2t$'li terim $t$'ye göre tek fonksiyondur, dolayısıyla $0$ verir. Kısmi integrasyon şunu verir:
$$ m(\xi) = -\cos 2\psi \int_{-\pi}^\pi \cos 2t \, \log |\cos t| \, dt = -\cos 2\psi \int_{-\pi}^\pi \sin^2 t \, dt = -\pi \, \frac{\xi_1^2 - \xi_2^2}{|\xi|^2} . $$ {#eq:hcz-symbol-example}
Bir çekirdek döndürülürse sembolü onunla birlikte döner. $45$ derecelik bir dönme $x_1^2 - x_2^2$'yi $2 x_1 x_2$'ye çevirir, dolayısıyla $\frac{x_1 x_2}{|x|^4}$'ün sembolü $-\pi \frac{\xi_1 \xi_2}{|\xi|^2}$'dir. Bu, $T_{12}$'nin çekirdeğinin @eq:hcz-mixed-kernel içindeki çekirdek olduğunu ispatlar. Ayrıca $\frac{\xi_1^2}{|\xi|^2} = \frac12 + \frac12 \cdot \frac{\xi_1^2 - \xi_2^2}{|\xi|^2}$'dir, dolayısıyla $T_{11}$, $\frac12 I$ ile çekirdeği $-\frac{1}{2\pi} K$ olan tekil integralin toplamıdır.
:::

## Tek fonksiyon olan çekirdekler

Tek fonksiyon olan bir $\Omega$ için, $L^p$ üzerindeki sınırın hiç pürüzsüzlük kullanmayan bir ispatı vardır. Kutupsal koordinatlarda $\theta$ yönündeki yarı doğru üzerindeki integral ile $-\theta$ yönündeki yarı doğru üzerindeki integral birlikte bir doğru üzerinde bir Hilbert dönüşümü oluşturur. @fig:hcz-rotations tek bir yönün doğrularının düzlemi nasıl doldurduğunu gösteriyor.

::: figure fig:hcz-rotations {fig=n13-hcz-rotations width=0.95}
Solda: $x$'ten geçen, $\theta$ yönündeki doğru. $|t| < \varepsilon$ olan $x - t\theta$ noktaları kesilip çıkarılmıştır. Sağda: sabit tutulan bir $\theta$ için düzlem, $\theta$'ya dik olan her $x'$ için bir tane olmak üzere paralel doğruların birleşimidir. Her doğru üzerinde $H_{\theta,\varepsilon}$, $x = x' + s\theta$'nın $s$ değişkenindeki kesilmiş Hilbert dönüşümüdür.
:::

::: theorem thm:hcz-rotations (Dönmeler yöntemi) {lean="none: new; Mathlib has no singular integrals"}
$\Omega \in L^1(S^{n-1})$ tek fonksiyon olsun, yani $\Omega(-\theta) = -\Omega(\theta)$, $K(x) = \Omega(x / |x|) |x|^{-n}$ ve $1 < p < \infty$ olsun. $f \in L^p(\mathbb{R}^n)$ ve $\varepsilon > 0$ için $T_\varepsilon f(x)$ integrali hemen her $x$ için mutlak yakınsar ve $T_\varepsilon f$, $\varepsilon \to 0$ için $L^p$'de yakınsar. $Tf$ limiti şunu sağlar:
$$ \lVert Tf \rVert_p \le \frac\pi2 \, \lVert H \rVert_p \int_{S^{n-1}} |\Omega| \, d\sigma \ \lVert f \rVert_p , $$ {#eq:hcz-rotations}
burada $\lVert H \rVert_p$, Hilbert dönüşümünün $L^p(\mathbb{R})$ üzerindeki normudur.
:::

::: proof
*Tek bir yön.* Bir $\theta$ birim vektörü için $H_{\theta,\varepsilon} f$ şöyle tanımlansın:
$$ H_{\theta,\varepsilon} f(x) = \frac1\pi \int_{|t| > \varepsilon} f(x - t\theta) \, \frac{dt}{t} . $$
$x' \cdot \theta = 0$ ile $x = x' + s\theta$ ve $f_{x'}(s) = f(x' + s\theta)$ yazın. Tonelli teoremi gereğince hemen her $x'$ için $f_{x'} \in L^p(\mathbb{R})$'dir ve $H_{\theta,\varepsilon} f(x) = (H_\varepsilon f_{x'})(s)$'dir. @eq:hcz-hilbert eşitsizliğinin $p$'inci kuvvetinin $x'$ üzerinden integralini alırız. Bu, $\lVert H_{\theta,\varepsilon} f \rVert_p \le h_p \lVert f \rVert_p$ verir. $x'$'te, $(2 h_p)^p \lVert f_{x'} \rVert_p^p$ sınırıyla baskın yakınsaklık gereğince
$$ \lVert H_{\theta,\varepsilon} f - H_{\theta,\varepsilon'} f \rVert_p \to 0 , \qquad \lim_{\varepsilon \to 0} \lVert H_{\theta,\varepsilon} f \rVert_p = \Big( \int \lVert H f_{x'} \rVert_p^p \, dx' \Big)^{1/p} \le \lVert H \rVert_p \lVert f \rVert_p . $$ {#eq:hcz-direction}

*Minkowski'nin integral eşitsizliği.* $G$, $x$'in ve $\theta$'nın bir Borel fonksiyonu ve $\mu$ küre üzerinde sonlu bir ölçü olsun. O zaman
$$ \Big\lVert \int |G(\cdot, \theta)| \, d\mu(\theta) \Big\rVert_p \le \int \lVert G(\cdot, \theta) \rVert_p \, d\mu(\theta) . $$ {#eq:hcz-minkowski}
Sağ taraf sonlu olsun. $\lVert h \rVert_{p'} \le 1$ olan $h \ge 0$ için Tonelli teoremi ve Hölder eşitsizliği $h \int |G| \, d\mu$'nün integralini sağ tarafla sınırlar. $h$, $1_E$'nin bir katı alınırsa bu, fonksiyonun ölçüsü sonlu her $E$ kümesi üzerinde integrallenebilir olduğunu gösterir. Şimdi @lem:hip-converse lemmasını kullanın.

*Bütün yönler.* $\frac{1}{|t|} 1_{\{|t| > \varepsilon\}}$ fonksiyonu $L^{p'}(\mathbb{R})$'dedir. Demek ki Hölder eşitsizliği gereğince $\int_{|t| > \varepsilon} |f(x - t\theta)| \frac{dt}{|t|} \le C \lVert f_{x'} \rVert_p$'dir ve $x$'in bu fonksiyonunun, yarıçapı $\rho$ olan bir yuvarın $L^p$'sindeki normu en çok $C (2\rho)^{1/p} \lVert f \rVert_p$'dir. $d\mu = |\Omega| d\sigma$ ile @eq:hcz-minkowski gereğince $|\Omega(\theta)| \, |f(x - t\theta)| \frac{1}{|t|}$'nin $\theta$ ve $|t| > \varepsilon$ üzerinden integrali hemen her $x$ için sonludur. Demek ki kutupsal koordinatlar ve Fubini teoremi, değişken olarak önce $\theta$, sonra $-\theta$ ile, şunu verir:
$$ T_\varepsilon f(x) = \int_{S^{n-1}} \Omega(\theta) \int_\varepsilon^\infty f(x - r\theta) \, \frac{dr}{r} \, d\sigma = - \int_{S^{n-1}} \Omega(\theta) \int_\varepsilon^\infty f(x + r\theta) \, \frac{dr}{r} \, d\sigma . $$
İki biçimin ortalaması şudur:
$$ T_\varepsilon f(x) = \frac\pi2 \int_{S^{n-1}} \Omega(\theta) \, H_{\theta,\varepsilon} f(x) \, d\sigma(\theta) . $$ {#eq:hcz-rotation-formula}
@eq:hcz-minkowski gereğince $\lVert T_\varepsilon f - T_{\varepsilon'} f \rVert_p \le \frac\pi2 \int |\Omega| \, \lVert H_{\theta,\varepsilon} f - H_{\theta,\varepsilon'} f \rVert_p \, d\sigma$'dır. Bu, baskın yakınsaklık gereğince $0$'a yakınsar, dolayısıyla $Tf$ limiti vardır. Aynı biçimde $\lVert T_\varepsilon f \rVert_p \le \frac\pi2 \int |\Omega| \, \lVert H_{\theta,\varepsilon} f \rVert_p \, d\sigma$'dır ve @eq:hcz-direction, limitte @eq:hcz-rotations eşitsizliğini verir.
:::

Bu, **dönmeler yöntemi**dir (method of rotations). Çift fonksiyon olan bir $\Omega$ için iki yarı doğru, bir doğru üzerinde $\frac{1}{|t|}$ çekirdeğini verirdi ve bunun sınırı yoktur. Çıkış yolu, sonraki kısmın $T_{ij}$ için yaptığı gibi, çekirdeği çift fonksiyon olan bir operatörü çekirdeği tek fonksiyon olan iki operatörle yazmaktır.

::: check chk:hcz-homogeneous
1. $n = 1$ ve $\Omega(\pm 1) = \pm \frac1\pi$ için @eq:hcz-symbol içindeki sembolü hesaplayın.
2. @eq:hcz-symbol içindeki $m$ sembolünün küre üzerindeki ortalamasının $0$ olduğunu gösterin. Buna göre hangi operatörün sembolü $1$'dir?
3. @thm:hcz-rotations teoreminin ispatı $\Omega$'nın tek fonksiyon olduğunu nerede kullanır?
:::
