---
title: Çözümler
source: content/N10-dynamical-systems/05-bifurcations/solutions.md
source_hash: "4c1bab67"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bif-families
1. $0$ noktasındaki çarpanı her $\mu$ için $\frac12$'dir, bu yüzden sabit nokta $\mu = 0$ için hiperboliktir. @prop:bif-hyperbolic gereğince $0$ yakınındaki portre, $0$'a yakın $\mu$ değerleri için değişmez.
2. $\mu = 0.1$ için denge noktaları $0$ ve $0.1$'dir. $f_x = \mu - 2x$ özdeğerleri $0.1$ ve $-0.1$'dir. Birim zaman dönüşümünün çarpanları $0$'da $e^{0.1} = 1.105$, $0.1$'de $e^{-0.1} = 0.905$'tir.
3. Hayır. $f(x, \mu) = \mu\sin x$ için $f(0, \mu) = 0$, $f_x(0, 1) = \cos 0 = 1$ ve $f_{x\mu}(0, 1) = 1$ olur. Ama $f_{xx}(0, 1) = -\sin 0 = 0$'dır, bu yüzden @eq:bif-transcritical-test denklemindeki son koşul sağlanmaz. $0$ yakınındaki sabit noktalar $0$ ve $\sin x / x = 1/\mu$ denkleminin çözümleridir. $\mu > 1$ için bunlar iki simetrik noktadır: bu bir dirgendir.
:::

::: answer chk:bif-saddle-node
1. $f(0, 0) = 0$, $f_x = 1 - 2x$ ifadesi $0$'da $1$'dir, $f_{xx} = -2 \ne 0$ ve $f_\mu = 1 \ne 0$. Sabit noktalar $\mu - x^2 = 0$ denklemini sağlar, yani $\rho(x) = x^2$ ve $\rho''(0) = 2 = -f_{xx}/f_\mu$.
2. Sabit noktalar $\mu = xe^{-x}$ denklemini sağlar. $\mu = 0.2$ için bunlar $0.2592$ ve $2.5426$'dır. $\mu e^x$ çarpanı bir sabit noktada $x$'e eşittir, bu yüzden $0.2592$ noktası $0.2592$ çarpanıyla çekendir, $2.5426$ noktası ise itendir.
3. Burada $f_\mu(x, \mu) = x(1 - x)$ olduğundan $f_\mu(0, 1) = 0$'dır: $0$ noktası her $\mu$ için sabittir. @eq:bif-fold-test denklemindeki son koşul sağlanmaz ve çatallanma transkritiktir (@ex:bif-logistic-transcritical).
:::

::: answer chk:bif-normal-forms
1. $\lambda_i = \lambda^\alpha$ koşulunu sağlayan $y^\alpha e_i$ tek terimlileri. $2$. derecede $\alpha = (2, 0)$, $(1, 1)$, $(0, 2)$ için $\lambda^\alpha$ sırasıyla $\frac14$, $\frac18$, $\frac1{16}$'dır. Yalnızca $\frac14 = \lambda_2$ görülür, bu yüzden $y_1^2 e_2$ rezonanttır. $3$. derecede değerler $\frac18, \frac1{16}, \frac1{32}, \frac1{64}$'tür ve hiçbiri rezonant değildir.
2. Burada $a = 1$, $b = 0$ olduğundan $c = a/2 = \frac12$ olur. @eq:bif-flip-normal gereğince yeni dönüşüm $-y + y^3 + O(y^4)$'tür ve kübik katsayı $a^2 + b = 1$'dir.
3. $p = q + 1$ olduğunda $z^p \bar z^q$ rezonanttır. Yani $z^2 \bar z$ rezonanttır, $z^3$ değildir.
:::

::: answer chk:bif-hopf
1. $f = -x^3$, $g = -y^3$ olduğundan $f_{xxx} = g_{yyy} = -6$ ve bütün ikinci türevler sıfırdır. Bu durumda $a = -12/16 = -\frac34$.
2. Yarıçap $\sqrt{\alpha'(0)\mu/|a|} = \sqrt\mu$'dür, bu da kesin yarıçaptır.
3. $r^2 = \frac12 (1 \pm \sqrt{0.6})$ olduğundan $r = 0.3357$ ve $r = 0.9420$ bulunur. İkisinin arasında $r' = r(\mu + r^2 - r^4) > 0$'dır, çünkü $r = 0.5$'te $\mu + r^2 - r^4 = -0.1 + 0.25 - 0.0625 = 0.0875$'tir. Yani çözüm, yarıçapı $0.9420$ olan çeken yörüngeye doğru dışarı hareket eder.
:::

::: answer chk:bif-flip
1. $\lambda(\mu) = -(1 + \mu)$, $\lambda'(0) = -1$, $f_{xx} = 2$, $f_{xxx} = 0$ olduğundan $c = 1 > 0$'dır. Çevrim, $\lambda'(0)\mu/c = -\mu < 0$ olduğunda, yani $\mu > 0$ için vardır ve çekendir.
2. $f$ artansa $f'(p) \ge 0$ olur, bu yüzden çarpan $-1$ olamaz. Ayrıca $f$'nin asal periyodu $2$ olan bir noktası olamaz: $x < f(x)$ ise $f(x) \le f^2(x)$ olur, yani $f^2(x) \ne x$'tir; $x > f(x)$ durumu da aynıdır.
3. $4 + 2\mu - \mu^2 = 4 + 6.4 - 10.24 = 0.16$, buna karşılık $1 - 4 \cdot 0.2 = 0.2$'dir. Aradaki fark, kesin çarpanın $-\nu^2 = -0.04$ terimidir.
:::

::: answer chk:bif-neimark-sacker
1. Dönüşüm $2\pi/5$ kadar döndürür ve yarıçapı $1 + \mu$ ile çarpar. $\mu < 0$ için bütün yörüngeler $0$'a yakınsar, $\mu > 0$ için sonsuza ıraksar, $\mu = 0$ için $0$ merkezli her çember değişmezdir. $\mu \ne 0$ için yalıtılmış bir değişmez eğri yoktur: kübik katsayı $d = 0$'dır ve @thm:bif-neimark-sacker uygulanamaz.
2. $\lambda_0 = i$ için $\lambda_0^4 = 1$ olur, bu yüzden @eq:bif-strong-resonance koşulu $k = 4$ için sağlanmaz.
3. $1 - 4(\mu - 1)$ diskriminantı $\mu > \frac54$ için negatiftir. $\mu = 2.1$'de modül $\sqrt{\mu - 1} = \sqrt{1.1} = 1.0488$'dir.
:::

::: answer chk:bif-global
1. $2\pi/\sqrt{3} = 3.628$.
2. Hopf analizi yereldir: alanı $(1, 0)$ noktasının küçük bir komşuluğunda ve yarıçapı yaklaşık $2\sqrt{\mu + 1}$ olan yörüngeler için betimler. $\mu_c$'de periyodik yörünge büyüktür ve bu komşuluktan uzakta, $(0, 0)$'daki eyer noktasıyla karşılaşır. Ayrıca orada iki denge noktasındaki özdeğerler de hâlâ hiperboliktir.
3. Değişmez çember üzerinde eyer-düğüm çatallanması: periyot $|\mu - \mu_c|^{-1/2}$ gibi büyür. Bir homoklinik halkanın yakınında ise yalnızca $-\ln|\mu - \mu_c|$ gibi büyür.
:::

## Alıştırmalar

::: solution exr:bif-fold-flow
1. Denge noktaları $\cosh x = \mu$ denklemini sağlar. $\mu < 1$ için yoktur, $\mu = 1$ için yalnızca $x = 0$ vardır, $\mu > 1$ için iki tane vardır: $x = \pm \operatorname{arccosh} \mu$. $-\sinh x$ türevi pozitif olan denge noktasında negatiftir ve bu nokta çekendir; negatif olanda pozitiftir ve o nokta itendir.
2. $f = \mu - \cosh x$ ile: $f(0, 1) = 0$, $f_x(0, 1) = -\sinh 0 = 0$, $f_{xx}(0, 1) = -1 \ne 0$ ve $f_\mu = 1 \ne 0$.
3. $(\mu, x)$ düzlemindeki $\mu = \cosh x$ eğrisi, $(1, 0)$ tepe noktasından sağa doğru açılır. Üst yarısı çeken, alt yarısı itendir.
:::

::: solution exr:bif-transcritical-flow
1. Denge noktaları $0$, $\mu$ ve $-1$'dir. $0$ yakınında yalnızca $0$ ve $\mu$ vardır. $0$'daki özdeğer $f_x(0, \mu) = \mu$'dür, $\mu$'deki özdeğer $-\mu(1 + \mu)$'dür.
2. $f = \mu x + (\mu - 1)x^2 - x^3$ olduğundan $f_x(0, 0) = 0$, $f_{x\mu}(0, 0) = 1$ ve $f_{xx}(0, 0) = -2$'dir. @prop:bif-transcritical, $q'(0) = -2 \cdot 1/(-2) = 1$ verir ve gerçekten $q(\mu) = \mu$'dür. $\pm f_{x\mu}\mu = \pm\mu$ özdeğerleri, $\mu$ ve $-\mu(1 + \mu)$ ile birinci mertebeye kadar uyuşur.
3. $\mu < 0$ için $0$ denge noktası çeken, $\mu$ itendir. $\mu > 0$ için durum tersidir.
:::

::: solution exr:bif-logistic-multiplier
1. $f_\mu'(x) = \mu(1 - 2x)$ olduğundan çarpan $0$'da $\mu$, $p_\mu$'de $\mu(1 - 2p_\mu) = 2 - \mu$'dür.
2. $0$, $0 < \mu < 1$ için çekendir. $p_\mu$, $|2 - \mu| < 1$ olduğunda, yani $1 < \mu < 3$ için çekendir.
3. $\mu = 1$'de iki çarpan da $1$'dir ve iki sabit nokta kesişir: transkritik çatallanma (@ex:bif-logistic-transcritical). $\mu = 3$'te $2 - \mu$ çarpanı $-1$'dir: @prop:bif-logistic-flip içindeki flip.
:::

::: solution exr:bif-brusselator
1. $y' = 0$ denkleminden $x^2 y = Bx$ gelir, sonra $x' = A - x = 0$ olduğundan $x = A$ ve $y = B/A$ bulunur. @ex:bif-brusselator içindeki Jacobi matrisinin izi $B - 1 - A^2$, determinantı $-(B - 1)A^2 + A^2 B = A^2$'dir.
2. Özdeğerler $\frac12 \operatorname{tr} J \pm \frac12 \sqrt{(\operatorname{tr} J)^2 - 4A^2}$'dir. $B_c = 1 + A^2$ yakınında iz küçüktür ve özdeğerler karmaşıktır, $\alpha(B) = \frac12 (B - B_c)$ olduğundan $\alpha'(B_c) = \frac12$ ve $\omega(B_c) = \sqrt{\det J} = A$'dır.
3. $A = 1$ için $a = -\frac38$ ve $r \approx \sqrt{\alpha'(B - B_c)/|a|} = \sqrt{0.5 \cdot 0.03 \cdot 8/3} = 0.2$'dir.
:::

::: solution exr:bif-normal-form-cubic
1. $h(y) = y + cy^2$ fonksiyonunun tersi $h^{-1}(z) = z - cz^2 + 2c^2 z^3 + O(z^4)$'tür. Önce $f(h(y)) = y + (a + c)y^2 + (2ac + b)y^3 + O(y^4)$ olur. $h^{-1}$ uygulanınca, $z^2 = y^2 + 2(a + c)y^3 + O(y^4)$ olduğundan şu bulunur:
$$ g(y) = y + (a + c)y^2 + (2ac + b)y^3 - cy^2 - 2c(a + c)y^3 + 2c^2 y^3 + O(y^4) = y + ay^2 + by^3 + O(y^4) . $$
Bu, rezonans sayımıyla uyuşur: $\lambda = 1$ iken her tek terimli rezonanttır ve $L_A h_m = h_m - h_m = 0$'dır.
2. $x + \mu + x^2 + x^3 = x$ denkleminden $\mu = -x^2 - x^3 = -x^2(1 + x)$ çıkar.
3. $y^2 = x^2(1 + x)$ olduğundan $\mu = -y^2$ olur ve $y \mapsto y + \mu + y^2$ dönüşümünün sabit noktaları aynı denklemi sağlar. Ayrıca $dy/dx = \sqrt{1 + x} + x/(2\sqrt{1 + x}) = (2 + 3x)/(2\sqrt{1 + x})$ ifadesi $x > -\frac23$ için pozitiftir. Yani $y$, sabit noktalar eğrisini normal biçimin parabolüne çeviren, $0$ yakınındaki bir koordinattır.
:::

::: solution exr:bif-lyapunov-system
1. Burada $\omega = 1$, $f = x^2$ ve $g = x^2$'dir. Sıfırdan farklı tek türevler $f_{xx} = g_{xx} = 2$'dir, bu yüzden $a = \frac{1}{16}(-f_{xx} g_{xx}) = -\frac14$. @eq:bif-hopf-displacement gereğince yer değiştirme yaklaşık $2\pi a r_0^3/\omega = -\frac{\pi}{2} \cdot 10^{-6} = -1.571 \cdot 10^{-6}$'dır. Hesaplanan $-1.56 \cdot 10^{-6}$ değeri, $r_0^4$ mertebesindeki terimler kadar farklıdır.
2. $u' = y$, $y' = -u$ dönmesi saat yönündedir. $v = -y$ ile sistem $u' = -v$, $v' = u + u^2 + uv$ olur. Yani $f = 0$, $g = u^2 + uv$, $g_{uu} = 2$, $g_{uv} = 1$, $g_{vv} = 0$ ve üçüncü türevler yoktur. Bu durumda $a = \frac{1}{16}\big( -g_{uv}(g_{uu} + g_{vv}) \big) = -\frac{2}{16} = -\frac18$.
:::

::: solution exr:bif-flip-cubic
1. $\lambda(\mu) = -(1 + \mu)$ olduğundan $\lambda'(0) = -1$'dir. $f_{xx}(0, 0) = 0$ ve $f_{xxx} = 6$ olduğundan $c = 1$'dir. Çevrim, $\lambda'(0)\mu/c = -\mu < 0$ için, yani $\mu > 0$ için vardır ve $c > 0$ olduğundan çekendir.
2. $f$ tek fonksiyon olduğundan $x \ne 0$ olan bir $\{ x, -x \}$ çevrimi için $f(x) = -x$ gerekir: $-(1 + \mu)x + x^3 = -x$ denkleminden $x^2 = \mu$ çıkar. Yani çevrim $\{ \sqrt\mu, -\sqrt\mu \}$'dür. @thm:bif-flip gereğince $0$ yakınındaki tek çevrim budur.
3. $x = \pm\sqrt\mu$'da $f'(x) = -(1 + \mu) + 3x^2 = 2\mu - 1$ olduğundan çarpan $(2\mu - 1)^2 = 1 - 4\mu + 4\mu^2$'dir. @eq:bif-flip-multiplier birinci mertebeye kadar $1 + 4\lambda'(0)\mu = 1 - 4\mu$ öngörür. Çevrim, $|2\mu - 1| < 1$ olduğunda, yani $0 < \mu < 1$ için çekendir.
:::

::: solution exr:bif-snic-integral
1. $\sin^3\theta$, $[-1, 1]$ içindeki her değeri alır, bu yüzden denge noktaları ancak ve ancak $|\mu| \le 1$ ise vardır. Maksimum $1$ yalnızca $\theta = \pi/2$'de alınır. Yani $\mu \uparrow 1$ iken $\sin^3\theta = \mu$ denkleminin $\pi/2$ yakınındaki iki çözümü orada buluşur.
2. $\theta = \pi/2 + u$ ile $\sin\theta = \cos u = 1 - u^2/2 + O(u^4)$ olduğundan $\sin^3\theta = 1 - \frac32 u^2 + O(u^4)$.
3. $\theta' = (\mu - 1) + \frac32 u^2 + O(u^4)$. Darboğaz, baş mertebede $\int_{\mathbb{R}} du/((\mu - 1) + \frac32 u^2) = \pi/\sqrt{\frac32(\mu - 1)}$ süre alır, çemberin geri kalanı ise sınırlı bir süre alır. Yani $C = \pi\sqrt{2/3} = 2.565$.
:::

::: solution exr:bif-henon-flip
1. Jacobi matrisi $\left(\begin{smallmatrix} -2ax & 1 \\ b & 0 \end{smallmatrix}\right)$'dir, izi $-2ax$, determinantı $-b$'dir. Yani karakteristik polinom $\lambda^2 + 2ax\lambda - b$'dir.
2. $\lambda = -1$ için $1 - 2ax - b = 0$, yani $x = (1 - b)/(2a)$. Bir sabit nokta $ax^2 + (1 - b)x - 1 = 0$ denklemini sağlar. Yerine koyunca $(1 - b)^2/(4a) + (1 - b)^2/(2a) = 1$ çıkar, yani $a = \frac34 (1 - b)^2$.
3. $b = 0.3$ için: $a_1 = 0.75 \cdot 0.49 = 0.3675$, $x = 0.7/0.735 = 0.9524$, $y = bx = 0.2857$. Çarpanların çarpımı $-b$'dir, bu yüzden ikinci çarpan $0.3$'tür. @alg:bif-continuation testleri bu flipi bulur.
:::

::: solution exr:bif-delayed-logistic
1. $(0, 0)$'da Jacobi matrisi $\left(\begin{smallmatrix} 0 & 1 \\ 0 & \mu \end{smallmatrix}\right)$'dir ve çarpanları $0$ ile $\mu$'dür. $0 < \mu < 1$ için bu nokta çekendir.
2. $\lambda^2 - \lambda + (\mu - 1)$ polinomunun kökleri $\frac12 (1 \pm \sqrt{5 - 4\mu})$'dür ve $\mu \le \frac54$ için gerçektir. $1 < \mu \le \frac54$ için $0 \le \sqrt{5 - 4\mu} < 1$ olduğundan iki kök de $(0, 1)$ içinde yer alır.
3. $\mu = 2$'de $\lambda = \frac12 (1 \pm i\sqrt3) = e^{\pm i\pi/3}$'tür ve argümanı $\pi/3$'tür. $\mu = 2.1$'de modül $\sqrt{1.1} = 1.0488$'dir.
:::

::: solution exr:bif-subcritical-radii
1. $\mu + r^2 - r^4 = 0$ denkleminden $r^2 = \frac12 (1 \pm \sqrt{1 + 4\mu})$ çıkar. $-\frac14 < \mu < 0$ için iki değer de pozitiftir ve iki periyodik yörünge vardır. $\mu > 0$ için yalnızca $+$ işareti $r^2 > 0$ verir, yani bir yörünge vardır.
2. Türev $\mu + 3r^2 - 5r^4$'tür. Bir periyodik yörüngede $\mu = r^4 - r^2$ olduğundan türev $2r^2 - 4r^4 = 2r^2(1 - 2r^2)$'ye eşittir. $r^2 > \frac12$ olduğunda, yani $+$ işaretinde negatiftir ve yörünge çekendir. $-$ işaretinde pozitiftir ve yörünge itendir.
3. $\mu = -\frac14$'te iki yarıçap $r^2 = \frac12$'de çakışır ve orada $2r^2(1 - 2r^2) = 0$'dır.
:::

::: solution exr:bif-ns-model
1. $z = re^{i\varphi}$ ile $f_\mu(z) = r(1 + \mu - r^2) e^{i(\varphi + \theta_0)}$ olur. Yani $r^2 < 1 + \mu$ olduğu sürece $r \mapsto g(r) = r(1 + \mu - r^2)$, $\varphi \mapsto \varphi + \theta_0$.
2. $g(\sqrt\mu) = \sqrt\mu$ olduğundan çember değişmezdir. $0 < \mu \le \frac12$ olsun. $g$ fonksiyonu, $r_m = \sqrt{(1 + \mu)/3} \ge \sqrt\mu$ olmak üzere $(0, r_m]$ üzerinde artandır ve $r < \sqrt\mu$ için $g(r) > r$, $r > \sqrt\mu$ için $g(r) < r$'dir. Yani $(0, r_m]$ üzerinde $r$'nin yörüngesi monoton olarak $\sqrt\mu$'ye yakınsar. $r_m < r < 1$ için $0 < g(r) \le g(r_m) = \frac23 (1 + \mu) r_m \le r_m$ olduğundan bir adım $(0, r_m]$ içine götürür. $-1 < \mu \le 0$ ve $0 < r < \sqrt{1 + \mu}$ için $0 < g(r) < r$ olduğundan $r$, $g$'nin $[0, r)$ içindeki bir sabit noktasına azalarak yakınsar ve bu nokta yalnızca $0$ olabilir.
3. Çember üzerinde dönüşüm, $\theta_0$ kadar dönmedir ve dönme sayısı $1$ modülünde $\theta_0/2\pi$'dir. Orada periyodik yörüngeler ancak ve ancak $\theta_0/2\pi$ rasyonel ise vardır ve o zaman çemberin her noktası periyodiktir.
:::

::: solution exr:bif-pitchfork-theorem
1. $h(x, \mu) = \int_0^1 f_x(sx, \mu) \, ds$ fonksiyonu $C^4$'tür ve $f_x$, $x$'e göre çift olduğundan bu fonksiyon da çifttir. Sonra $h(0, \mu) = f_x(0, \mu)$ olduğundan $h(0, 0) = 0$ ve $h_\mu(0, 0) = f_{x\mu}(0, 0)$'dır. Ayrıca $h_{xx}(0, 0) = \int_0^1 s^2 f_{xxx}(0, 0) \, ds = \frac13 f_{xxx}(0, 0)$.
2. $0$'dan farklı denge noktaları, $x \ne 0$ için $h$'nin sıfırlarıdır. $h_\mu(0, 0) \ne 0$ olduğundan @thm:bder-implicit-function onları $(0, 0)$ yakınında $\mu = m(x)$ biçiminde bir $C^4$ eğrisi olarak verir. Teklikten dolayı $m$ çifttir, bu yüzden $m'(0) = m'''(0) = 0$. $h(x, m(x)) = 0$ eşitliğinin $0$'da iki kez türevi $h_{xx} + h_\mu m''(0) = 0$ verir, yani $m''(0) = -f_{xxx}/(3f_{x\mu})$ olur ve bu, verilen $m$'yi sağlar.
3. $k = -f_{xxx}/(6f_{x\mu})$ olsun. O zaman $m$, $0$'ın her iki yanında monotondur ve değerleri $k$'nin işaretini taşır. Yani bu işaretten küçük $\mu$ için tam iki çözüm $\pm x(\mu)$ vardır ve $x^2 = (\mu/k)(1 + o(1))$'dir, öbür yanda çözüm yoktur. Böyle bir noktada $h = 0$ olduğundan $f_x = h + xh_x = xh_x$. @thm:bif-flip ispatındaki gibi $h_x = -h_\mu m'(x) = -f_{x\mu} \cdot 2kx(1 + o(1)) = \frac13 f_{xxx} x(1 + o(1))$. Yani $f_x = \frac13 f_{xxx}x^2(1 + o(1))$ ve bu, $f_{xxx} < 0$ olduğunda negatiftir.
4. $f = \mu\sin x - x^3$ tek fonksiyondur, $f_x(0, \mu) = \mu$, $f_{x\mu}(0, 0) = 1$ ve $f_{xxx}(0, 0) = -\mu - 6 = -6$'dır. Yani küçük $\mu > 0$ için, iten $0$ noktasının yanı sıra $x^2 = \mu(1 + o(1))$ olan iki çeken denge noktası vardır. $\mu < 0$ için $0$, $0$ yakınındaki tek denge noktasıdır ve çekendir. Bu, süperkritik bir dirgen çatallanmasıdır.
:::

::: solution exr:bif-hopf-average
1. $r' = \cos\theta \, x' + \sin\theta \, y'$. Doğrusal terimler $-\omega r\cos\theta\sin\theta + \omega r\sin\theta\cos\theta = 0$ verir, kübik terimler homojenlikten dolayı $r^3\Phi(\theta)$ verir. Benzer biçimde $r\theta' = \cos\theta \, y' - \sin\theta \, x' = \omega r + r^3(\cos\theta \, g - \sin\theta \, f)$ olduğundan $\theta' = \omega + r^2\Psi(\theta)$.
2. $dr/d\theta = r^3\Phi/(\omega + r^2\Psi) = r^3\Phi/\omega + O(r^5)$. Yani $r(\theta) = r_0 + O(r_0^3)$, sonra $r^3 = r_0^3 + O(r_0^5)$ olur ve $[0, 2\pi]$ üzerinden integral almak formülü verir.
3. $c = \cos\theta$, $s = \sin\theta$ yazın. $\Phi$'nin, $c$'nin ya da $s$'nin üssü tek sayı olan bir kuvvetini içeren terimlerinin ortalaması $0$'dır. Geriye $f_{30}c^4 + f_{12}c^2 s^2 + g_{21}c^2 s^2 + g_{03}s^4$ kalır. Ortalamalar $\langle c^4 \rangle = \langle s^4 \rangle = \frac38$ ve $\langle c^2 s^2 \rangle = \frac18$'dir. Yani $\Phi$'nin ortalaması $\frac18 (3f_{30} + f_{12} + g_{21} + 3g_{03})$'tür. $f_{xxx} = 6f_{30}$, $f_{xyy} = 2f_{12}$, $g_{xxy} = 2g_{21}$ ve $g_{yyy} = 6g_{03}$ olduğundan bu, $\frac1{16}(f_{xxx} + f_{xyy} + g_{xxy} + g_{yyy})$'ye eşittir ve @eq:bif-lyapunov-coefficient içindeki ikinci parantez sıfır olur. 2. madde gereğince $P(r_0) - r_0 = (2\pi/\omega) a r_0^3 + O(r_0^5)$ ve $a$ bu ortalamadır, tıpkı @eq:bif-hopf-displacement içindeki gibi.
:::

::: solution exr:bif-transcritical-maps
1. @prop:bif-transcritical önermesini $F(x, \mu) = f(x, \mu) - x$ fonksiyonuna uygulayın: $F(0, \mu) = 0$, $F_x(0, 0) = 0$, $F_{x\mu} = f_{x\mu}$ ve $F_{xx} = f_{xx}$. $0$ yakınında sabit noktalar $0$ ve $q(0) = 0$, $q'(0) = -2f_{x\mu}/f_{xx}$ olan bir $C^1$ eğrisi $q(\mu)$'dür. Çarpanlar $1 + F_x$'tir, yani $0$'da $1 + f_{x\mu}(0, 0)\mu + o(\mu)$, $q(\mu)$'de $1 - f_{x\mu}(0, 0)\mu + o(\mu)$'dür. Yani iki sabit nokta $\mu = 0$'da kararlılıklarını değiş tokuş eder.
2. $x \ne 0$ için $xe^{\mu - x} = x$ denkleminden $x = \mu$ çıkar. Sonra $f_x = e^{\mu - x}(1 - x)$ ifadesi $0$'da $e^\mu$, $\mu$'de $1 - \mu$'dür. Ayrıca $f_{x\mu}(0, 0) = 1$ ve $f_{xx}(0, 0) = -2$ olduğundan $q'(0) = 1$'dir ve bu, $q(\mu) = \mu$ ile uyuşur.
3. Küçük $\mu > 0$ için $e^\mu > 1$ ve $0 < 1 - \mu < 1$'dir. Yani $0$ itendir, $\mu$ çekendir.
:::

::: solution exr:bif-homoclinic-period
1. $u = \delta e^{\lambda_+ t}$, $t = \ln(1/\delta)/\lambda_+$ anında $1$'e ulaşır. O zaman $v = e^{\lambda_- t} = \delta^{-\lambda_-/\lambda_+} = \delta^{|\lambda_-|/\lambda_+}$.
2. Periyot, karenin içinde geçen süre ile dışarıda geçen sınırlı sürenin toplamıdır. $\delta = K(\mu_c - \mu)$ ile karenin içindeki süre $\ln(1/\delta)/\lambda_+ = -\ln(\mu_c - \mu)/\lambda_+ - \ln K/\lambda_+$'dır. Eyer noktası yakınında alan doğrusal kısmına yakındır ve @thm:hgr-hartman-grobman içindeki koordinat değişimi ya da pürüzsüz bir doğrusallaştırma süreyi sınırlı bir miktar değiştirir.
3. @ex:bif-homoclinic içinde $\mu_c$'de $1/\lambda_+ = 1.52$'dir ve $\mu_c - \mu$'deki her $10$ çarpanı periyoda $1.52 \ln 10 = 3.50$ ekler. Hesaplanan $10.25$, $13.73$, $17.23$ periyotları $3.48$ ve $3.50$ farkla ayrılır.
:::

::: solution exr:bif-hopf-paper
Hopf, $\mathbb{R}^n$ üzerinde analitik bir $x' = F(x, \mu)$ sistemini ele alır ve $F(0, \mu) = 0$ olduğunu varsayar. $D_x F(0, \mu)$ matrisinin $\alpha(0) = 0$, $\omega(0) \ne 0$ ve $\alpha'(0) \ne 0$ olan bir $\alpha(\mu) \pm i\omega(\mu)$ çiftine sahip olduğunu ve $\mu = 0$'da başka hiçbir özdeğerin $i\omega(0)$'ın tam sayı katı olmadığını varsayar. Genliği yaklaşık $\varepsilon$ ve periyodu $2\pi/\omega(0)$ yakınında olan, $\mu = \mu(\varepsilon)$ ile verilen bir $x(t, \varepsilon)$ periyodik yörünge ailesinin var olduğunu ispatlar. Diğer özdeğerlerin gerçek kısmı negatifse bu ailenin kararlılığını, 2. ve 3. mertebeden Taylor terimlerinden hesaplanan bir katsayının, yani birinci Lyapunov katsayısının işareti belirler. Hopf bu katsayının sıfırdan farklı olduğunu varsaymadı. Bunun yerine, katsayı sıfır olduğunda ya $\mu(\varepsilon) \equiv 0$ olduğunu, yani kritik parametrede bir periyodik yörünge ailesi bulunduğunu, ya da $\mu(\varepsilon)$'nin sıfırdan farklı ilk teriminin tarafı belirlediğini belirtti. İndirgemede, $x' = F(x, \mu)$, $\mu' = 0$ genişletilmiş sistemi, @thm:stm-center-manifold gereğince $(0, 0)$'da $3$ boyutlu bir merkez manifolduna sahiptir ve diğer özdeğerler sol yarı düzlemdeyse bu manifold yakındaki yörüngeleri çeker. Onun üzerinde sistem, @thm:bif-hopf varsayımlarını sağlayan düzlemsel alanlardan oluşan bir ailedir ve $0$ yakınındaki periyodik yörüngeler onun üzerinde yer alır. Çeviri, yorum ve indirgeme için [@marsden1976] kaynağına bakın.
:::

::: solution exr:bif-ns-proof
$d < 0$ ve küçük $\beta > 0$ olmak üzere kesilmiş normal biçim $r \mapsto (1 + \beta) r + d r^3$, $\varphi \mapsto \varphi + \theta(\beta)$ için $r_0 = \sqrt{-\beta/d}$ çemberi değişmezdir ve radyal dönüşümün orada türevi $1 + \beta + 3dr_0^2 = 1 - 2\beta$'dır, yani çember çekendir. Tam dönüşüm için $r = r_0(1 + \rho)$ yazın. Dönüşüm $\rho \mapsto (1 - 2\beta)\rho + O(\beta\rho^2) + O(\sqrt\beta \, \beta)$, $\varphi \mapsto \varphi + \theta + O(\beta)$ olur. Hata terimleri $O(r^4)$ kalanından gelir ve $\varphi$'ye bağlıdır. $|R| \le C\sqrt\beta$ ve Lipschitz sabiti en çok $1$ olan $\rho = R(\varphi)$ Lipschitz fonksiyonlarının uzayında, grafik dönüşümü $R$'nin grafiğini yeni bir $\mathcal{T}R$ fonksiyonunun grafiğinin üzerine götürür. $1 - 2\beta$ radyal büzülmesi, açı farklarını en çok $1 + O(\beta)$ çarpanıyla genişleten açı değişiminden daha güçlüdür. Yani $C$ yeterince büyük seçildiğinde, küçük $\beta$ için $\mathcal{T}$ bir büzülme dönüşümüdür. Sabit noktası değişmez eğridir. Kuznetsov bu kestirimleri $\beta = \rho(\mu) - 1$ parametre değişiminden sonra yapar ve eğrinin tek ve çeken olduğunu gösterir [@kuznetsov2004, Kısım 4.6 ve 4.7].
:::

::: solution exr:bif-continuation
1. Sabit noktalar $\mu - x^2 = x$ denklemini sağlar, yani $\mu = x^2 + x$. Bir katlanma, $\mu$ yönünde bir dönüm noktasıdır: $d\mu/dx = 2x + 1 = 0$ denklemi $x = -\frac12$, $\mu = -\frac14$'te sağlanır. Çarpan $-2x$'tir ve $x = \frac12$, $\mu = \frac34$'te $-1$ olur: bir flip.
2. $(0, 0)$'dan $0.02$ adımla artan $\mu$ yönünde başlatılınca program $\mu = 0.75$, $x = 0.5$'te $10^{-8}$ hassasiyetle bir flip bildirir. Hesaplanan her nokta $10^{-10}$ hassasiyetle $\mu = x^2 + x$ üzerindedir. Öbür yönde $\mu = -0.25$, $x = -0.5$'te bir katlanma bildirir. `TestQuadraticFamily` testi bu değerleri kontrol eder.
3. $\mu = 1$'de sabit noktalar $x = \frac12 (-1 \pm \sqrt5)$, yani $0.618$ ve $-1.618$'dir ve çarpanları $-1.236$ ve $3.236$'dır. İkisi de iter. Dal, $x = -1.618$'e ancak katlanmayı geçtikten sonra ulaşır.
:::

::: solution exr:bif-lean
Çarpınca $\mu x(1 - x) = x$ denklemi $x(\mu(1 - x) - 1) = 0$ olur. İkinci çarpan ancak ve ancak $1 - x = 1/\mu$ ise sıfırdır. Aşağıdaki ispat bunu izler. Lean 4 ve Mathlib ile kontrol edilmiştir.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring
import Mathlib.Tactic.LinearCombination
import Mathlib.Tactic.Linarith

theorem logistic_fixed_points (μ x : ℝ) (hμ : μ ≠ 0) :
    μ * x * (1 - x) = x ↔ x = 0 ∨ x = 1 - 1 / μ := by
  constructor
  · intro h
    have h2 : x * (μ * (1 - x) - 1) = 0 := by linear_combination h
    rcases mul_eq_zero.mp h2 with h0 | h1
    · exact Or.inl h0
    · have h3 : μ * (1 - x) = 1 := by linear_combination h1
      have h4 : 1 - x = 1 / μ := eq_one_div_of_mul_eq_one_right h3
      exact Or.inr (by linarith)
  · rintro (h | h)
    · rw [h]; ring
    · rw [h]; field_simp; ring
```

`eq_one_div_of_mul_eq_one_right` lemması $\mu(1 - x) = 1$ eşitliğini $1 - x = 1/\mu$ eşitliğine çevirir ve `field_simp`, karşıt yönde paydayı temizler.
:::
