---
title: Çözümler
source: content/N24-integral-equations/09-wiener-hopf/solutions.md
source_hash: "848e2fd6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:whop-opening
1. Parçacık $\frac89$ olasılıkla devam eder, dolayısıyla $\lambda = \frac49$, $b = \sqrt{1 - \frac89} = \frac13$, $u(0) = 3$ ve $u(\infty) = 9$'dur.
2. Koşul $\frac1b = \frac{3}{b^2}$'dir, dolayısıyla $b = 3$ ve $\lambda = \frac{1 - b^2}{2} = -4$'tür.
3. $\int_0^x e^y (1 + y) \, dy = xe^x$ ve $\int_x^\infty e^{-y} (1 + y) \, dy = (2 + x)e^{-x}$'tir. Demek ki sağ taraf $\frac12 \big( x + (2 + x) \big) = 1 + x$'tir. Diferansiyel denklem de aynısını gösterir: $\lambda = \frac12$ için ve 1 terimi olmadan, $u'(0) = u(0)$ ile $u'' = 0$'dır.
:::

::: answer chk:whop-symbol
1. $\omega \ne 0$ için $\hat k(\omega) = c \, \frac{e^{i\omega} - 1}{i\omega} = c \, e^{i\omega/2} \, \frac{\sin(\omega/2)}{\omega/2}$ ve $\hat k(0) = c$'dir. $\omega \ne 0$ ile $\hat k(\omega) = 1$ ise $c \, \frac{\sin^2(\omega/2)}{\omega/2}$ sanal kısmı 0'dır. Demek ki $\sin \frac\omega2 = 0$'dır ve o zaman $\hat k(\omega) = 0 \ne 1$'dir. $\sigma$'nın olabilecek tek sıfırı, $c = 1$ için, $\omega = 0$'dır. Denklem ancak ve ancak $c \ne 1$ ise her $g$ için çözülebilir.
2. $\sigma = 1 - \frac{3i}{\omega + i}$'dir, dolayısıyla $x > 0$ için $k(x) = 3e^{-x}$ ve $x < 0$ için $k(x) = 0$'dır.
3. Young eşitsizliği gereğince $u \mapsto k * u$'nun $L^p(\mathbb{R})$ üzerindeki normu en çok $\lVert k \rVert_1 < 1$'dir. Demek ki Neumann serisi tersi verir ve $r = k + k * k + k * k * k + \cdots$'dir. Bu seri $L^1(\mathbb{R})$'de yakınsar.
:::

::: answer chk:whop-factorization
1. Üst yarı düzlemde $3i$ sıfırı ve $i$ kutbu vardır, dolayısıyla $\kappa = 0$'dır. Çarpanlar $\sigma_- = \frac{\omega - 3i}{\omega - i}$ ve $\sigma_+ = \frac{\omega + 2i}{\omega + i}$'dir.
2. Üst yarı düzlemde $i$ kutbu vardır ve sıfır yoktur, dolayısıyla $\kappa = -1$'dir. $\sigma = \frac{\omega + i}{\omega - i} \cdot \frac{\omega + 2i}{\omega + i}$'dir. Demek ki $\sigma_- = 1$ ve $\sigma_+ = \frac{\omega + 2i}{\omega + i}$'dir.
3. Şimdi $\sigma \in \mathcal{W}_+$'dır, dolayısıyla $\sigma_- = \frac{\sigma}{\sigma_+} \in \mathcal{W}_+$'dır. Ama $\sigma_- \in \mathcal{W}_-$'dir de. İkisinde birden yalnızca sabitler vardır ve $\infty$'daki limit 1'dir.
:::

::: answer chk:whop-krein
1. $2i$ sıfırı üst yarı düzlemde, $-i$ kutbu alt yarı düzlemdedir, dolayısıyla $\kappa = 1$'dir. $\sigma = \frac{\omega - i}{\omega + i} \cdot \frac{\omega - 2i}{\omega - i}$'den $\sigma_+ = 1$ ve $\sigma_- = \frac{\omega - 2i}{\omega - i}$ elde ederiz. Demek ki $\tau(\omega) = \frac{1}{\sigma_-(-\omega)} = \frac{\omega + i}{\omega + 2i}$'dir ve $w_0 = W_\tau e^{-x}$'in dönüşümü $\tau \cdot \frac{i}{\omega + i} = \frac{i}{\omega + 2i}$'dir. Buradan $w_0 = e^{-2x}$'tir ve koşul $\int_0^\infty g(x) \, e^{-2x} \, dx = 0$'dır.
2. Burada $\kappa = -2$ ve $\sigma_+ = 1$'dir. Sıfır uzayı, $e^{-x}$, $xe^{-x}$ tabanıyla $N_2$'dir. Demek ki boyutu 2 olan bir uzayda sonsuz çoklukta çözüm vardır.
3. İki uzayda da çözüm $W_{1/\sigma_+} W_{1/\sigma_-} g$'dir ve bu integral formülleri $p$'ye bağlı değildir.
:::

::: answer chk:whop-rational
1. $b = \sqrt{1 + 8} = 3$'tür. Demek ki $r(x, y) = -\frac43 e^{-3|x-y|} - \frac23 e^{-3(x+y)}$ ve $g = 1$ için $u(x) = \frac19 + \frac29 e^{-3x}$'tir.
2. Burada $P = \omega + i$ ve $Q = \omega - i$'dir. $\omega$ yerine $i \frac{d}{dx}$ konunca denklem $u' + u = g' - g$'dir. Alt yarı düzlemdeki kutupların sayısı 0'dır, dolayısıyla sınır koşulu yoktur. $u = \dots + ce^{-x}$'teki sabit, @ex:whop-mobius içindeki gibi, serbesttir.
3. Üstel fonksiyonları $1 - b|x - y| + O(b^2)$ ve $1 - b(x + y) + O(b^2)$ olarak yazın. O zaman $r(x, y) = \frac{1}{2b} \big( 2b + b(x + y) - b|x - y| + O(b^2) \big)$'dir. Limit $1 + \min(x, y)$'dir. Bu çekirdek sınırlı değildir, dolayısıyla sınırlı bir operatör vermez.
:::

::: answer chk:whop-technique
1. Problem doğrusaldır, dolayısıyla $u$, @thm:whop-mixed-problem teoremindeki çözümün iki katıdır: $u = 2e^{-x} \operatorname{erfc} \sqrt{r - x}$. Toplam akı $2\sqrt{\frac2\pi} \int_0^\infty x^{-1/2} e^{-x} \, dx = 2\sqrt{\frac2\pi} \cdot \sqrt\pi = 2\sqrt2$'dir.
2. @eq:whop-technique-split eşitliğinin sol tarafı o zaman en çok $C(1 + |\omega|)^{1/2}$'dir, dolayısıyla $E$ yine sabittir. Ama sol tarafın 0'a yakınsadığını bilmeyiz. Demek ki sabit 0'dan farklı olabilir ve @pit:whop-energy içindeki $u + cv$ fonksiyonlarını elde ederiz.
3. $f$ sınır fonksiyonunun dönüşümü, $H$ @eq:whop-flux-transform ile verilmek üzere, $A = \frac Hm$'dir. @eq:whop-energy gereğince enerji $\frac{1}{2\pi} \int m|A|^2 \, d\omega = \frac{1}{2\pi} \int H \bar A \, d\omega$'dır. Burada $A$ integrallenebilirdir, çünkü $|A| \le C(1 + |\omega|)^{-3/2}$'dir. $H(\omega) = \int_0^\infty q(x) e^{i\omega x} \, dx$'i yerine koyar ve integrallerin sırasını değiştiririz. Sonuç $\int_0^\infty q(x) \, \overline{f(x)} \, dx = \int_0^\infty q(x) \, e^{-x} \, dx$'tir. Değer $\sqrt{\frac2\pi} \int_0^\infty x^{-1/2} e^{-2x} \, dx = \sqrt{\frac2\pi} \cdot \sqrt{\frac\pi2} = 1$'dir.
:::

::: answer chk:whop-milne
1. $J = 1$ için sağ taraf $\int_{-\infty}^x k(s) \, ds$'dir ve bu 1'den küçüktür. Eksik olan parça, kenardan geçip yıldızı terk eden ışıktır. $x = 0$'da sağ taraf $\frac12$'dir.
2. *Adım 1.* $\hat u$ fonksiyonu $\operatorname{Im} \omega > \varepsilon$ için vardır ve @eq:whop-milne-strip, $\varepsilon < \operatorname{Im} \omega < \delta$ için geçerlidir. $h$'nin $(-\infty, 0)$ üzerindeki sınırında $\int_0^\infty E_1(y) \, e^{\varepsilon y} \, dy$ integrali vardır ve bu, $\varepsilon < 1$ olduğundan sonludur. *Adım 3.* Sol taraf $\operatorname{Im} \omega > \varepsilon$ için, sağ taraf $\operatorname{Im} \omega < \delta$ için holomorftur. Sol tarafın sınırını $\operatorname{Im} \omega \ge \frac{\varepsilon + \delta}{2}$ için kullanırız; orada $|\hat u| \le \frac{2c}{\delta - \varepsilon}$'dur. Sağ tarafın $\operatorname{Im} \omega \le \delta$ için sınırı değişmez. Gerisi aynıdır, dolayısıyla $u$, $J$'nin bir katıdır.
3. Sembol $\frac{\omega^2}{\omega^2 + 1}$'dir, dolayısıyla $\sigma_1 = 1$, $\tau_+ = 1$ ve $\gamma = 0$'dır. Çözümler $1 + x$'in katlarıdır. $J = x + q + o(1)$ olması için $J = 1 + x$ alırız, dolayısıyla $q = 1$'dir.
:::

::: answer chk:whop-finite-section
1. Fark $2 - 4 + \frac{6(1 + e^{-T/2})}{3 + e^{-T/2}} = \frac{4e^{-T/2}}{3 + e^{-T/2}} \approx \frac43 e^{-T/2}$'dir. $\frac12$ hızı, $\sigma$'nın $\pm\frac i2$ sıfırlarının gerçek doğruya uzaklığıdır.
2. $W_\sigma u = g$ denklemi bir Volterra denklemidir. $x < T$ için yalnızca $u$'nun $(0, T)$ üzerindeki değerlerini içerir, dolayısıyla $(0, T)$ üzerinde $u_T = u$'dur. $L^p(0, \infty)$'da bir $u$ çözümü varsa bu, her $\kappa \ge 0$ için doğrudur. $\kappa > 0$ için Volterra denkleminin çözümü, @ex:whop-mobius içindeki gibi, büyüyebilir. $u_T$ fonksiyonları yine onun parçalarıdır, ama $L^p$'de sınırlı değildir.
3. @eq:whop-triangular gereğince $P_T W_{\sigma_+} = P_T W_{\sigma_+} P_T$'dir. $P_T P_T = P_T$ olduğundan $P_T W_{\sigma_+} W_{\sigma_-} P_T = P_T W_{\sigma_+} P_T \cdot P_T W_{\sigma_-} P_T$'dir. Öteki sırada fark $P_T W_{\sigma_-} (I - P_T) W_{\sigma_+} P_T$'dir. $\lambda = \frac38$ için iki çarpanın da çekirdeği, her biri kendi tarafında, $-\frac12 e^{-|x - y|}$'dir. Demek ki farkın $(0, T)$ üzerindeki çekirdeği $\frac14 \int_T^\infty e^{x - z} \, e^{y - z} \, dz = \frac18 e^{x + y - 2T}$'dir ve bu 0 değildir.
:::

## Alıştırmalar

::: solution exr:whop-one-sided
1. @eq:whop-two-transforms gereğince $\sigma(\omega) = 1 - \frac{i}{\omega + i} = \frac{\omega}{\omega + i}$'dir. $\omega = 0$ sıfırı vardır.
2. Genel olarak $\sigma(\omega) = \frac{\omega - i(c - 1)}{\omega + i}$'dir ve sıfırı $i(c - 1)$'dir. Bu sayının sanal kısmı $\operatorname{Re} c - 1$'dir. Demek ki ancak ve ancak $\operatorname{Re} c \ne 1$ ise gerçek sıfır yoktur. $\operatorname{Re} c > 1$ için sıfır üst yarı düzlemdedir ve $\kappa = 1$'dir. $\operatorname{Re} c < 1$ için sıfır da kutup da alt yarı düzlemdedir ve $\kappa = 0$'dır.
:::

::: solution exr:whop-check-solution
1. Birinci integral $e^{-x} \int_0^x (4e^y - 2e^{y/2}) \, dy = e^{-x} \big( 4e^x - 4e^{x/2} \big) = 4 - 4e^{-x/2}$'dir. Alt sınırda iki terim birbirini götürür. İkinci integral $e^x \int_x^\infty (4e^{-y} - 2e^{-3y/2}) \, dy = e^x \big( 4e^{-x} - \frac43 e^{-3x/2} \big) = 4 - \frac43 e^{-x/2}$'dir.
2. Toplam $8 - \frac{16}{3} e^{-x/2}$'dir. Demek ki @eq:whop-opening denkleminin sağ tarafı $1 + \frac38 \big( 8 - \frac{16}{3} e^{-x/2} \big) = 4 - 2e^{-x/2}$'dir.
:::

::: solution exr:whop-winding
1. $t(\omega) = \frac{(\omega - i)^2}{\omega^2 + 1} = \frac{\omega^2 - 1}{\omega^2 + 1} - \frac{2\omega}{\omega^2 + 1} i$'dir. $-\infty, -1, 0, 1, \infty$'daki değerler $1, i, -1, -i, 1$'dir. Bütün değerler birim çember üzerindedir. Sanal kısım $\omega < 0$ için pozitif, $\omega > 0$ için negatiftir; gerçek kısım önce 1'den $-1$'e azalır, sonra 1'e artar. Demek ki nokta çemberi pozitif yönde bir kez dolanır ve $\kappa = 1$'dir.
2. Üst yarı düzlemde sıfırlar eksi kutupları sayarız. Birinci fonksiyonun orada $2i$ sıfırı vardır ve kutbu yoktur, dolayısıyla $\kappa = 1$'dir. İkincinin iki sıfırı vardır ve kutbu yoktur, dolayısıyla $\kappa = 2$'dir. Üçüncünün $3i$ sıfırı ve $i$ ile $2i$ kutupları vardır, dolayısıyla $\kappa = 1 - 2 = -1$'dir.
:::

::: solution exr:whop-read-factors
1. Sıfırlar $\pm 2i$, kutuplar $\pm i$'dir. Demek ki $\sigma_+ = \frac{\omega + 2i}{\omega + i}$ ve $\sigma_- = \frac{\omega - 2i}{\omega - i}$'dir. $\frac{1}{\sigma_+} = 1 - \frac{i}{\omega + 2i}$'den $\gamma_+(x) = -e^{-2x}$ elde ederiz ve $\sigma$ çift olduğundan $\gamma_- = \gamma_+$'dır.
2. $1 - \sigma = -\frac{3}{\omega^2 + 1}$'dir, dolayısıyla $k(x) = -\frac32 e^{-|x|}$'tir. Bu, $\lambda = -\frac32$ ve $b = 2$ durumudur.
3. @prop:whop-exponential gereğince $u(x) = \frac14 + \frac14 e^{-2x}$'tir. Demek ki $u(0) = \frac12$ ve $u(\infty) = \frac14$'tür. @prop:whop-constant, $u(0) = \frac{1}{\sigma_-(0)} = \frac12$ ve $u(\infty) = \frac{1}{\sigma(0)} = \frac14$ verir. Burada kenardaki değer limitten büyüktür, çünkü $k < 0$'dır.
:::

::: solution exr:whop-exponential-source
1. $W_{1/\sigma_-} g(x) = e^{-ax} + \int_x^\infty \gamma_-(y - x) \, e^{-ay} \, dy = e^{-ax} \Big( 1 + \int_0^\infty \gamma_-(s) \, e^{-as} \, ds \Big)$'dir. @eq:whop-gamma gereğince parantez $\frac{1}{\sigma_-}$'nin $\omega = -ia$'daki değeridir. @thm:whop-krein gereğince $u = W_{1/\sigma_+} W_{1/\sigma_-} g$'dir. $(0, \infty)$ üzerindeki fonksiyonlar için $W_{1/\sigma_+}$ operatörü dönüşümü $\frac{1}{\sigma_+}$ ile çarpar ve $\hat g(\omega) = \frac{i}{\omega + ia}$'dır. Bu, $\hat u$ için olan formüldür.
2. Burada $\sigma_-(-i) = \frac{-i - i/2}{-2i} = \frac34$ ve $\sigma_+ = \frac{\omega + i/2}{\omega + i}$'dir. Demek ki $\hat u(\omega) = \frac43 \cdot \frac{i}{\omega + i/2}$ ve $u(x) = \frac43 e^{-x/2}$'dir. Kontrol: $-u'' + \frac14 u = 0 = g - g''$. Kenarda $u'(0) - g'(0) = -\frac23 + 1 = \frac13$ ve $u(0) - g(0) = \frac43 - 1 = \frac13$'tür.
3. Şimdi $\sigma_-(-\frac i2) = \frac{-i}{-3i/2} = \frac23$'tür ve
$$ \hat u(\omega) = \frac32 \cdot \frac{i(\omega + i)}{(\omega + i/2)^2} = \frac32 \Big( \frac{i}{\omega + i/2} - \frac{1/2}{(\omega + i/2)^2} \Big) . $$
$x e^{-ax}$ fonksiyonunun dönüşümü $-\frac{d}{da} \frac{i}{\omega + ia} = -\frac{1}{(\omega + ia)^2}$'dir. Demek ki $u(x) = \big( \frac32 + \frac34 x \big) e^{-x/2}$'dir. Kaynağın üssü, homojen diferansiyel denklemin çözümünün üssüyle aynıdır ve $x$ çarpanını bu verir.
:::

::: solution exr:whop-product
1. $x > 0$ için
$$ W_\sigma W_\tau u(x) = \alpha\beta \, u(x) + \int_0^\infty \big( \beta f(x - y) + \alpha g(x - y) \big) u(y) \, dy + \int_0^\infty f(x - z) \int_0^\infty g(z - y) \, u(y) \, dy \, dz . $$
Son terimde sırayı değiştiririz (Fubini). $u(y)$'nin çarpanı $\int_0^\infty f(x - z) \, g(z - y) \, dz$'dir. $(0, \infty)$ üzerinde $f = 0$ ise $z < x$ için $f(x - z) = 0$'dır. $x > 0$ olduğundan $z > 0$ üzerindeki integral, bütün $z \in \mathbb{R}$ üzerindeki integraldir ve bu $(f * g)(x - y)$'dir. $\sigma\tau$ sembolü, $\alpha\beta$ artı $\beta f + \alpha g + f * g$'nin dönüşümüdür. Demek ki sağ taraf $W_{\sigma\tau} u(x)$'tir.
2. $v = S'u$ olsun; o zaman $v(z) = u(z) - 2\int_z^\infty e^{z - y} u(y) \, dy$'dir. Buradan
$$ \begin{aligned} S S' u(x) &= u(x) - 2\int_x^\infty e^{x-y} u(y) \, dy - 2\int_0^x e^{-(x-y)} u(y) \, dy \\ & \qquad + 4 \int_0^\infty u(y) \, e^{-x-y} \int_0^{\min(x, y)} e^{2z} \, dz \, dy . \end{aligned} $$
İçteki integral $\frac12 \big( e^{2\min(x, y)} - 1 \big)$'dir ve $e^{-x - y + 2\min(x, y)} = e^{-|x - y|}$'dir. Demek ki $e^{-|x-y|}$'li terimler birbirini götürür ve
$$ S S' u(x) = u(x) - 2e^{-x} \int_0^\infty e^{-y} \, u(y) \, dy . $$
$Pu = 2e^{-x} \int_0^\infty e^{-y} u(y) \, dy$ olsun. O zaman $P e^{-x} = 2e^{-x} \cdot \frac12 = e^{-x}$'tir, dolayısıyla $P^2 = P$'dir ve $P$'nin görüntüsü $e^{-x}$'in katlarının kümesidir. Demek ki $S'S = I$'dır, ama $SS' = I - P$'dir. Çarpım kuralı $W_t W_{1/t}$ için geçerli değildir, çünkü $t$, $\mathcal{W}_-$'de değildir ve $\frac1t$, $\mathcal{W}_+$'da değildir.
:::

::: solution exr:whop-one-sided-kernel
1. $y > x$ için $k(x - y) = 0$'dır, dolayısıyla denklem $u(x) - \int_0^x k(x - y) \, u(y) \, dy = g(x)$'tir. @prop:volt-convolution-resolvent gereğince bunun, her sınırlı aralık üzerinde integrallenebilir olan tam olarak bir çözümü vardır. Demek ki $W_\sigma$, $L^p(0, \infty)$ üzerinde birebirdir. @thm:whop-krein gereğince $\kappa < 0$ için birebir değildir. Buradan $\kappa \ge 0$'dır.
2. Burada $\sigma \in \mathcal{W}_+$'dır. $\kappa = 0$ ise @sec:whop-factorization kısmının “Kendinizi sınayın” sorularından üçüncüsü gereğince $\sigma = \sigma_+$'dır. Demek ki $\sigma$'nın $\operatorname{Im} \omega \ge 0$ için sıfırı yoktur. Tersine, $\sigma$'nın orada sıfırı olmasın. O zaman $\sigma$, $t$'nin bir fonksiyonu olarak kapalı diskte sürekli ve sıfırsızdır ve @thm:whop-factorization teoreminin ispatındaki Adım 5'teki gibi $\kappa = 0$'dır. $z = -i\omega$ ile bu, $a = k$ alınarak, @thm:volt-paley-wiener teoreminin koşuludur: $\operatorname{Re} z \ge 0$ için $1 - \hat a(z) \ne 0$. O teoremin iddiası bir noktada daha güçlüdür: $\sigma$'nın gerçek sıfırı olmadığını önceden varsaymaz.
3. Ancak ve ancak $g$, @eq:whop-conditions içindeki $\kappa$ tane koşulu sağlarsa. Koşullar sağlanıyorsa Krein teoremi $L^p(0, \infty)$'da bir çözüm verir ve teklik gereğince bu, Volterra denkleminin çözümüdür. Sağlanmıyorsa $L^p(0, \infty)$'da çözüm yoktur.
:::

::: solution exr:whop-null-functions
1. $\sigma = 1 + \frac{2i}{\omega - i}$'dir, dolayısıyla $W_\sigma u(x) = u(x) - 2\int_x^\infty e^{x-y} u(y) \, dy$'dir ve bu $S'$'dir. $W_\sigma u = 0$, yani $u(x) = 2e^x \int_x^\infty e^{-y} u(y) \, dy$ olsun. Sağ taraf süreklidir, dolayısıyla $u$ süreklidir ve o zaman sağ tarafın bir türevi vardır. $u' = u - 2u = -u$ elde ederiz, dolayısıyla $u = ce^{-x}$'tir. Kontrol: $2e^x \int_x^\infty e^{-2y} \, dy = e^{-x}$. Sıfır uzayının boyutu her $p$ için 1'dir.
2. @lem:whop-shifts gereğince bir çözüm $S e^{-2x}$'tir:
$$ S e^{-2x} = e^{-2x} - 2e^{-x} \int_0^x e^{-y} \, dy = 3e^{-2x} - 2e^{-x} . $$
Bütün çözümler, bir $c$ sabitiyle, $u = 3e^{-2x} + ce^{-x}$'tir. Kontrol: $S'(3e^{-2x}) = 3e^{-2x} - 6e^x \cdot \frac13 e^{-3x} = e^{-2x}$.
3. $\kappa = -1$'dir ve $\sigma_+ = \frac{\omega + 2i}{\omega + i}$ ile $\sigma = t^{-1} \sigma_+$'dır. Sıfır uzayı $W_{1/\sigma_+} N_1$'dir. $W_{1/\sigma_+} e^{-x}$ fonksiyonunun dönüşümü $\frac{\omega + i}{\omega + 2i} \cdot \frac{i}{\omega + i} = \frac{i}{\omega + 2i}$'dir. Demek ki sıfır uzayı $e^{-2x}$'in katlarının kümesidir. Üs, sembolün $-2i$ sıfırından gelir.
:::

::: solution exr:whop-line-zero
1. $u \in L^2$ ve $C_\sigma u = 0$ ise hemen hemen her yerde $\sigma \hat u = 0$'dır. Bir nokta dışında $\sigma \ne 0$ olduğundan $\hat u = 0$ ve $u = 0$'dır. $L^\infty$'da 1 sabiti $1 - \int \frac12 e^{-|x-y|} \, dy = 0$'ı sağlar.
2. Şimdi $\hat g$ süreklidir ve hemen hemen her yerde $\hat u(\omega) = \frac{\omega^2 + 1}{\omega^2} \hat g(\omega)$'dır. $\hat g(0) \ne 0$ ise 0'ın yakınında bir $c > 0$ ile $|\hat u(\omega)| \ge \frac{c}{\omega^2}$'dir. Bu fonksiyon $L^2$'de değildir. Demek ki $\int g \, dx = \hat g(0) = 0$'dır.
3. $w(x) = -\frac12 \int |x - y| \, g(y) \, dy$ olsun. O zaman $w'' = -g$'dir. $[-R, R]$'nin dışında $g = 0$ ve $m = \int y \, g(y) \, dy$ olsun. $x > R$ için $w(x) = -\frac12 \int (x - y) \, g(y) \, dy = \frac m2$, $x < -R$ için $w(x) = -\frac m2$ elde ederiz. Demek ki $w$ sınırlıdır, $u = g + w$ de öyledir.

   Sonra $k * u = w$ olduğunu gösteririz. $v = k * u$ fonksiyonu sınırlıdır ve $k(x) = \frac12 e^{-|x|}$ olduğundan (@sec:whop-opening kısmındaki gibi) $v - v'' = u$'yu sağlar. Ayrıca $w - w'' = w + g = u$'dur. Demek ki $z = v - w$, $z'' = z$'yi sağlar. Bu denklemin $\mathbb{R}$ üzerinde sınırlı bir çözümü 0'dır. Buradan $u - k * u = g + w - w = g$'dir.

   Çözüm ancak ve ancak $m = 0$ ise $L^2(\mathbb{R})$'dedir. $m = 0$ için kompakt desteklidir. $m \ne 0$ için limitleri $\pm\frac m2$'dir. O zaman $L^2(\mathbb{R})$'de hiçbir çözüm yoktur: 0'ın yakınında $\hat g(\omega) = im\omega + O(\omega^2)$'dir, dolayısıyla $\frac{\omega^2 + 1}{\omega^2} \hat g$, $L^2$'de değildir.
:::

::: solution exr:whop-oscillation
1. $\lambda = 1$ için @eq:whop-opening-wave formülünde $\beta = 1$'dir. Doğrudan kontrol: $\int_0^x e^y (\sin y + \cos y) \, dy = e^x \sin x$ ve $\int_x^\infty e^{-y} (\sin y + \cos y) \, dy = e^{-x} \cos x$. Demek ki $(0, \infty)$ üzerindeki integral $\sin x + \cos x$'tir.
2. @eq:whop-opening-ode gereğince sınırlı çözümler, $u'' = -u - 1$ ve $u'(0) = u(0) - 1$ olan sınırlı fonksiyonlardır. Demek ki $B = A - 2$ ile $u = -1 + A\cos x + B\sin x$'tir. Bunlar, herhangi bir $A$ sabitiyle, $u(x) = -1 - 2\sin x + A(\sin x + \cos x)$'tir.
3. $p < \infty$ ile $u \in L^p(0, \infty)$ bir çözüm olsun. $e^{-|x|}$ çekirdeği, $p'$ eşlenik üssü için $L^{p'}$'dedir. Hölder eşitsizliği gereğince $u = \int_0^\infty e^{-|x-y|} u(y) \, dy$ sınırlıdır ve süreklidir. Demek ki @sec:whop-opening gereğince $\sin x + \cos x$'in bir katıdır. Bu fonksiyon periyodiktir, dolayısıyla yalnızca 0 katı $L^p(0, \infty)$'dadır.
4. $c \sin(\beta x + \beta x_0) = c\cos(\beta x_0) \sin \beta x + c\sin(\beta x_0) \cos \beta x$'tir. Demek ki $c \cos \beta x_0 = 1$ ve $c \sin \beta x_0 = \beta$'dır. Bu, $x_0 = \frac{\arctan \beta}{\beta}$ ve $c = \sqrt{1 + \beta^2}$ verir. $\lambda \to \frac12$ için $\beta \to 0$ ve $x_0 \to 1$'dir. Bu, $\lambda = \frac12$ için $-1$'de 0 olan $1 + x$ çözümüne uyar. Milne denklemi için buna karşılık gelen sayı $q$'dur.
:::

::: solution exr:whop-milne-loss
1. Tonelli teoremi gereğince $\int E_1(|x|) \, dx = \int_1^\infty \frac2s \, \frac{ds}{s} = 2$'dir, dolayısıyla $k$, $\int k \, dx = c$ ile integrallenebilirdir. Bu, Fubini teoremine izin verir: $\hat k(\omega) = \frac c2 \int_1^\infty \frac{2s}{s^2 + \omega^2} \, \frac{ds}{s} = c \int_1^\infty \frac{ds}{s^2 + \omega^2}$. $\omega > 0$ için bu $\frac c\omega \big( \frac\pi2 - \arctan \frac1\omega \big) = c \, \frac{\arctan \omega}{\omega}$'dır.
2. $|\hat k(\omega)| \le c < 1$'dir, dolayısıyla $\sigma$ pozitiftir ve $\kappa = 0$'dır. @prop:whop-constant gereğince $u(0) = \frac{1}{\sqrt{1 - c}}$ ve $u(\infty) = \frac{1}{1 - c}$'dir. $c = 0.9$ için bunlar 3.1623 ve 10'dur.
3. $|\operatorname{Im} \omega| < 1$ için $\hat k$'nin bir integral olarak formülü yine geçerlidir. $\omega = -i\eta$'da bu şudur:
$$ \hat k(-i\eta) = c \int_1^\infty \frac{ds}{s^2 - \eta^2} = \frac{c}{2\eta} \log \frac{1 + \eta}{1 - \eta} = c \Big( 1 + \frac{\eta^2}{3} + \frac{\eta^4}{5} + \cdots \Big) . $$
Bu, $0 < \eta < 1$ için $c$'den $\infty$'a artar, dolayısıyla tam olarak bir noktada 1'dir. $c = 0.9$ için ikiye bölme yöntemi $\eta = 0.5254$ verir. $-i\eta$ noktası $\sigma_+$'nın bir sıfırıdır. @sec:whop-rational kısmındaki gibi, kenarın $\frac1\eta = 1.9032$ uzunluğu boyunca hissedilmesini bekleriz.
:::

::: solution exr:whop-milne-edge
1. @eq:whop-milne-solution gereğince $J$, her sınırlı aralık üzerinde integrallenebilir bir fonksiyonun integralidir ve
$$ J'(x) = \frac{1}{\sqrt3} \Big( 1 + \int_0^x \gamma \, dt + \gamma(x) \Big) = 1 + \varepsilon(x) , \qquad \varepsilon(x) = \frac{1}{\sqrt3} \Big( \gamma(x) - \int_x^\infty \gamma \, dt \Big) , $$
çünkü $1 + \int_0^\infty \gamma \, dt = \sqrt3$'tür. Şimdi Milne denkleminde $J(y) = J(0) + \int_0^y J'(z) \, dz$ yazın. Fubini teoremiyle
$$ J(x) = J(0) \int_{-\infty}^x k(s) \, ds + \int_0^\infty J'(z) \int_{-\infty}^{x - z} k(s) \, ds \, dz . $$
Sağ taraf, bir sabit artı $J(0) \, k(s) + \int_0^\infty J'(z) \, k(s - z) \, dz$'nin 0'dan $x$'e kadar $s$ üzerinden integralidir. Demek ki bu fonksiyon hemen hemen her $x$ için $J'(x)$'tir.
2. $J(x)$ ile çarpar ve $(0, X)$ üzerinde integral alırız. $k$ çift olduğundan son terim $\int_0^\infty J'(y) \int_0^X k(y - x) \, J(x) \, dx \, dy$'dir. $y < X$ için içteki integral, Milne denklemi gereğince $J(y) - \int_X^\infty k(x - y) \, J(x) \, dx$'tir. Demek ki
$$ \begin{aligned} \int_0^X J' J \, dx &= J(0) \int_0^X k J \, dx + \int_0^X J' J \, dy \\ & \qquad - \int_0^X J'(y) \int_X^\infty k(x - y) J(x) \, dx \, dy + \int_X^\infty J'(y) \int_0^X k(x - y) J(x) \, dx \, dy . \end{aligned} $$
Son terimde $x$ ile $y$'nin adlarını değiştiririz. Son iki terim birlikte $-D(X)$'tir ve iddia buradan çıkar.
3. $J = x + q$ ve $J' = 1$ ile $D(X)$'teki parantez $x - y$'dir. $s = x - y$ koyun. $s < X$ için $y < X < y + s$ olan $y$ noktaları, uzunluğu $s$ olan bir aralığı doldurur. Demek ki $D(X) \to \int_0^\infty s \cdot s \, k(s) \, ds = \frac12 \int_1^\infty \int_0^\infty s^2 e^{-sv} \, ds \, \frac{dv}{v} = \int_1^\infty \frac{dv}{v^4} = \frac13$'tür. Öteki tarafta $J(0) \int_0^X kJ \, dx$, Milne denkleminin $x = 0$'daki hâli gereğince $J(0) \int_0^\infty k(y) \, J(y) \, dy = J(0)^2$'ye yakınsar. Buradan $J(0) = \frac{1}{\sqrt3}$'tür.
4. $J(x) = x + q + \varrho(x)$ yazın; burada $\varrho$ sınırlıdır ve $\infty$'da 0'a yakınsar. $J' = 1 + \varepsilon$ yazın. $D(X)$'teki parantez şudur:
$$ (x - y) + (\varrho(x) - \varrho(y)) + \varepsilon(y) \, J(x) - \varepsilon(x) \, J(y) . $$
Birinci terim $\frac13$ limitini verir. İkincisi için $y = \frac X2$'de böleriz. $y > \frac X2$ için en çok $2 \sup_{x > X/2} |\varrho| \cdot \int_0^\infty s \, k(s) \, ds$ verir. $y < \frac X2$ için $s > \frac X2$'dir ve bu parça en çok $C \int_{X/2}^\infty s \, k(s) \, ds$'dir. İkisi de 0'a yakınsar.

   Son iki terim için $|J(x)| \le c(1 + x)$ ve $1 + x \le (1 + y)(1 + |x - y|)$ eşitsizliklerini kullanırız. $e(y) = (1 + y) \, |\varepsilon(y)|$ ve $K(s) = \int_s^\infty (1 + v) \, k(v) \, dv$ olsun. O zaman iki terim birlikte en çok $c \int_0^\infty K(|X - y|) \, e(y) \, dy$'dir ve $K$, $(0, \infty)$ üzerinde integrallenebilirdir. $e_1(y) = (1 + y) \, |\gamma(y)|$ ve $e_2(y) = \int_y^\infty (1 + t) \, |\gamma(t)| \, dt$ ile $e \le e_1 + e_2$'dir. @lem:whop-milne-symbol gereğince $e_1$ integrallenebilirdir, $e_2$ ise sınırlıdır ve 0'a yakınsar. Demek ki $e_2$'li parça 0'a yakınsar. $e_1$'li parça integrallenebilir iki fonksiyonun evrişimidir, dolayısıyla $X$'in integrallenebilir bir fonksiyonudur. $(Y, Y + 1)$ üzerindeki ortalaması $Y \to \infty$ iken 0'a yakınsar.

   Demek ki $D(X)$'in $(Y, Y + 1)$ üzerindeki ortalaması $\frac13$'e yakınsar. Madde 2 gereğince $D(X)$'in $J(0)^2$ limiti vardır ve ortalamaların limiti aynıdır.
:::

::: solution exr:whop-small-kernel
1. $|1 - \sigma(\omega)| = |\hat k(\omega)| \le \lVert k \rVert_1 < 1$'dir. Demek ki eğri, merkezi 1 ve yarıçapı $\lVert k \rVert_1$ olan disktedir ve bu disk 0'ı içermez. Esas logaritma diskte süreklidir. Demek ki $\log \sigma$ süreklidir, iki uçta aynı değeri alır ve $\kappa = 0$'dır.
2. Madde 1'deki gibi sembolün sıfırı yoktur. $L^2(0, \infty)$ üzerinde $\lVert K \rVert \le \lVert k \rVert_1 < 1$ ile $W_\sigma = I - K$'dir. Neumann serisi bir ters verir. Demek ki sıfır uzayı $\{0\}$'dır ve görüntü bütün uzaydır. @thm:whop-krein gereğince birincisi $\kappa < 0$'ı, ikincisi $\kappa > 0$'ı dışlar.
3. $\log \sigma = -\sum_{n \ge 1} \frac1n \hat k^n$ serisi $\mathcal{W}$'de yakınsar. Demek ki $\log \sigma$, $-\sum_{n \ge 1} \frac1n k^{*n}$'nin dönüşümüdür; burada $k^{*n}$, $n$ tane $k$ çarpanının evrişimidir. @thm:whop-factorization teoreminin ispatındaki gibi
$$ \log \sigma_+(\omega) = -\sum_{n=1}^\infty \frac1n \int_0^\infty k^{*n}(x) \, e^{i\omega x} \, dx . $$
4. $\sigma(\omega) = \frac{\omega - i\varepsilon}{\omega + i} = 1 - \frac{i(1 + \varepsilon)}{\omega + i}$ alın. Çekirdek $(0, \infty)$ üzerinde $(1 + \varepsilon)e^{-x}$, $(-\infty, 0)$ üzerinde 0'dır ve normu $1 + \varepsilon$'dur. $i\varepsilon$ sıfırı üst yarı düzlemdedir, kutup değildir, dolayısıyla $\kappa = 1$'dir.
5. $\sigma(0) = 0$'dır. $\sigma(\omega) = 0$ ise gerçek kısım $\int k(x) \, (1 - \cos \omega x) \, dx = 0$ verir. İntegrand $\ge 0$'dır, dolayısıyla hemen hemen her yerde 0'dır. $\omega \ne 0$ için $1 - \cos \omega x$ çarpanı yalnızca bir dizinin noktalarında 0'dır. O zaman hemen hemen her yerde $k = 0$ olur, ama $\int k \, dx = 1$'dir.
:::

::: solution exr:whop-even-index
1. Gerçek değerli çift bir çekirdek için $\sigma(\omega) = 1 - \int k(x) \cos \omega x \, dx$ gerçektir. Süreklidir ve $\pm\infty$'daki limiti 1'dir. Bir yerde negatif olsaydı bir sıfırı olurdu. Demek ki $\sigma > 0$'dır. Eğri pozitif gerçek eksen üzerinde kalır ve $\kappa = 0$'dır.
2. Şimdi $\sigma(-\omega) = \sigma(\omega)$'dır. $t(-\omega) = \frac{1}{t(\omega)}$ olduğundan $G(t) = \sigma(\omega)$ fonksiyonu $G(\frac1t) = G(t)$'yi sağlar. $t$ çemberi bir kez dolanınca $\frac1t$ onu öteki yönde dolanır. Demek ki $G(\frac1t)$'nin indeksi $-\kappa$'dır. Buradan $\kappa = -\kappa$ ve $\kappa = 0$'dır.
3. $(0, \infty)$ üzerinde $k(x) = 2e^{-x}$ ve $(-\infty, 0)$ üzerinde $k = 0$ için sembol $\frac{\omega - i}{\omega + i}$'dir ve $\kappa = 1$'dir.
4. Gerçek değerli $k$ için $\sigma(-\omega) = \overline{\sigma(\omega)}$'dır, dolayısıyla eğri simetriktir. $\psi(\omega)$, $\sigma(\omega)$'nın $[0, \infty]$ üzerinde $\psi(\infty) = 0$ olan sürekli bir argümanı olsun. O zaman $-\psi(-\omega)$, $[-\infty, 0]$ üzerinde sürekli bir argümandır. Argüman $[-\infty, 0]$ üzerinde 0'dan $-\psi(0)$'a, $[0, \infty]$ üzerinde $\psi(0)$'dan 0'a değişir. Toplam değişim $-2\psi(0) = 2\pi\kappa$'dır, dolayısıyla $\kappa = -\frac{\psi(0)}{\pi}$'dir. $\sigma(0) > 0$ ise $\psi(0)$, $\pi$'nin bir tam sayı katıdır ve katsayı çift sayıdır. $\sigma(0) < 0$ ise katsayı bir tek sayıdır.
:::

::: solution exr:whop-square-root
1. $\zeta \mapsto \zeta^2$ fonksiyonu holomorftur ve çeyrek düzlemi $y > 0$ yarı düzlemi üzerine gönderir. Demek ki $U$ harmoniktir. $x > 0$, $y = 0$ yarı doğrusu, $x = \xi^2$ ile, $\eta = 0$'dan gelir ve orada $U = \frac{1}{1 + \xi^2}$'dir. $x < 0$ yarı doğrusu, $x = -\eta^2$ ile, $\xi = 0$'dan gelir. $x = \xi^2 - \eta^2$ ve $y = 2\xi\eta$ olduğundan $\xi = 0$ için $\partial_\xi U = 2\eta \, \partial_y u$'dur. Demek ki orada $\partial_\xi U = 0$'dır.
2. $U$'yu $\xi < 0$'a, $\xi$'nin çift bir fonksiyonu olarak genişletiriz. Sonra $\eta > 0$'da, sınır değeri $\frac{1}{1 + \xi^2}$ olan harmonik bir fonksiyon ararız. Şu fonksiyon
$$ U = \operatorname{Re} \frac{i}{\zeta + i} = \frac{\eta + 1}{\xi^2 + (\eta + 1)^2} $$
bu özellikleri taşır ve $\xi$'ye göre çifttir, dolayısıyla $\xi = 0$ için $\partial_\xi U = 0$'dır. Buradan, $z = x + iy$ ve esas kök ile, $u(x, y) = \operatorname{Re} \frac{i}{\sqrt z + i}$'dir.
3. $x < 0$ için $\xi = 0$ ve $\eta = \sqrt{|x|}$ koyarız, dolayısıyla $u(x, 0) = \frac{1}{1 + \sqrt{|x|}}$'dir. $\eta = 0$ için $\partial_\eta U = \frac{\xi^2 - 1}{(\xi^2 + 1)^2}$ ve $\partial_\eta U = 2\xi \, \partial_y u$'dur. Demek ki akı şudur:
$$ -\partial_y u(x, 0) = \frac{1 - x}{2\sqrt x \, (1 + x)^2} , \qquad x > 0 . $$
0'da $\frac12 x^{-1/2}$ gibi sonsuza gider. $x > 1$ için negatiftir. $x = \xi^2$ ile toplam akı $\int_0^\infty \frac{1 - \xi^2}{(1 + \xi^2)^2} \, d\xi = \big[ \frac{\xi}{1 + \xi^2} \big]_0^\infty = 0$'dır. 0'ın yakınında giren ısı uzakta yeniden çıkar.
4. $D$, böyle iki çözümün, $\zeta$'nın çeyrek düzlemdeki bir fonksiyonu olarak, farkı olsun. Sınırlı ve harmoniktir, kenarlara kadar süreklidir, $\eta = 0$ için 0'dır ve $\xi = 0$ için $\partial_\xi D = 0$'dır. $f = \partial_\xi D - i \, \partial_\eta D$ fonksiyonu holomorftur ve gerçek kısmı $\xi = 0$ için 0'dır. Yansıma ilkesi gereğince (bir dönmeden sonra @thm:harm-schwarz-reflection) $f$, bu kenarın ötesine $f(-\bar\zeta) = -\overline{f(\zeta)}$ ile genişler. Bunlar $D$'nin çift genişlemesinin türevleridir. Demek ki çift genişleme $\eta > 0$'da harmoniktir. $\eta \ge 0$ için süreklidir ve $\eta = 0$ için 0'dır. Aynı teorem gereğince onun $\eta < 0$'a tek fonksiyon olarak genişlemesi $\mathbb{C}$ üzerinde harmoniktir. Sınırlıdır, dolayısıyla sabittir (@cor:harm-liouville) ve sabit 0'dır.

   Sınırlı olmayan bir çözüm $u + \operatorname{Im} \sqrt z$'dir. Çeyrek düzlemde ikinci terim $\eta$'dır; $\eta = 0$ için 0'dır ve $\partial_\xi \eta = 0$'dır.
:::

::: solution exr:whop-milne-source
1. $\gamma$ integrallenebilir olduğundan $u$ fonksiyonu sınırlıdır. $(0, \infty)$ üzerindeki 1 fonksiyonunun dönüşümü $\operatorname{Im} \omega > 0$ için $\frac i\omega$'dır. Demek ki $\hat u(\omega) = \frac{iA}{\omega \, \tau_+(\omega)}$'dır. $u$'yu 0 ile genişletin ve $h = k * u - u$ olsun. $|u| \le c(1 + x)$ olan her $u$ için geçerli olan @eq:whop-milne-strip gereğince ve $\sigma_1 = \tau_- \tau_+$ ile
$$ \hat h(\omega) = -iA \, \frac{\omega \, \tau_-(\omega)}{\omega^2 + 1} = -\frac A2 \, \tau_-(\omega) \cdot \frac{i}{\omega + i} - \frac{iA}{2} \cdot \frac{\tau_-(\omega)}{\omega - i} , \qquad 0 < \operatorname{Im} \omega < \delta . $$
Şeritte $|\hat h| \le \frac{C}{1 + |\omega|}$'dır. @thm:whop-milne teoreminin ispatındaki Adım 4'teki gibi $h$, $\mathbb{R}$ üzerindeki dönüşümü sağ taraf olan fonksiyondur. Son terim, $(0, \infty)$ üzerinde 0 olan bir fonksiyonun dönüşümüdür. Birinci terim, $C_{\tau_-} g$ fonksiyonunun $-\frac A2$ katının dönüşümüdür; burada $x > 0$ için $g(x) = e^{-x}$ ve $x < 0$ için $g(x) = 0$'dır. $x > 0$ için bu $-\frac A2 \, W_{\tau_-} e^{-x}$'tir. @exr:whop-exponential-source alıştırmasındaki gibi $W_{\tau_-} e^{-x} = \tau_-(-i) \, e^{-x}$ ve $\tau_-(-i) = \tau_+(i) = \frac2A$'dır. Demek ki $x > 0$ için $h(x) = -e^{-x}$, yani orada $u = e^{-x} + k * u$'dur.
2. İki çözümün farkı, Milne denkleminin aynı sınıftaki bir çözümüdür, dolayısıyla @thm:whop-milne gereğince $J$'nin bir katıdır. Bütün çözümler, bir $c$ sabitiyle, $A \big( 1 + \int_0^x \gamma \, dt \big) + cJ(x)$'tir. Yalnızca $c = 0$ olan sınırlıdır.
3. $u(0) = A = \frac{2}{\tau_+(i)} = H(1)$ ve $u(\infty) = A \big( 1 + \int_0^\infty \gamma \, dt \big) = \sqrt3 \, H(1)$'dir. `H` fonksiyonu $u(0) = 2.9078$ ve $u(\infty) = 5.0365$ verir. $e^{-x}$ sağ tarafı, $L = 20$ ve $n = 400$ için `Bounded` fonksiyonuyla bir kontrol 2.90765 ve 5.03593 verir.
:::

::: solution exr:whop-closed-range
1. $f = C_\sigma u$ ve $h = C_{\tilde\sigma} v$ olsun, ikisi de $L^2(\mathbb{R})$'dedir. $W_\sigma u = 0$ olduğundan $(0, \infty)$ üzerinde $f = 0$'dır; aynı biçimde $(0, \infty)$ üzerinde $h = 0$'dır. Dönüşümler $\hat f = \sigma \hat u$ ve $\hat h(\omega) = \sigma(-\omega) \, \hat v(\omega)$ eşitliklerini sağlar. Demek ki
$$ F(\omega) = \sigma(\omega) \, \hat u(\omega) \, \hat v(-\omega) = \hat f(\omega) \, \hat v(-\omega) = \hat u(\omega) \, \hat h(-\omega) . $$
Bu, integrallenebilir bir fonksiyondur. $v(-x)$ ve $h(-x)$ fonksiyonlarının dönüşümleri $\hat v(-\omega)$ ve $\hat h(-\omega)$'dır. Demek ki $F$, sürekli $f * v(-\cdot)$ fonksiyonunun, ayrıca $u * h(-\cdot)$'nin dönüşümüdür. Birincisi $(0, \infty)$ üzerinde 0'dır, çünkü $f$ ve $v(-x)$ orada 0'dır. İkincisi $(-\infty, 0)$ üzerinde 0'dır. İkisi eşittir, dolayısıyla 0'dır ve hemen hemen her yerde $F = 0$'dır.
2. $\sigma(\omega) \to 1$ olduğundan, $|\omega| > R$ için $\sigma(\omega) \ne 0$ olan bir $R$ vardır. Demek ki hemen hemen her $|\omega| > R$ için $\hat u(\omega) \, \hat v(-\omega) = 0$'dır. $\bar v$ fonksiyonunun dönüşümü $\overline{\hat v(-\omega)}$'dır. Demek ki $w = u * \bar v$'nin dönüşümü $\hat u(\omega) \, \overline{\hat v(-\omega)}$'dır; bu, $|\omega| > R$ için 0 olan integrallenebilir bir fonksiyondur. $w(x) = \frac{1}{2\pi} \int_{-R}^R \hat w(\omega) \, e^{-i\omega x} \, d\omega$ formülü, $x$'in bir tam fonksiyonunu tanımlar. Ama $u$ ve $\bar v$ orada 0 olduğundan $(-\infty, 0)$ üzerinde $w = 0$'dır. Demek ki $w = 0$'dır.

   $\operatorname{Im} \omega > 0$ için $u$ ve $\bar v$'nin dönüşümleri holomorftur ve çarpımları $w$'nin dönüşümüdür, yani 0'dır. Özdeşlik teoremi (@thm:cif-identity) gereğince en az biri bütün yarı düzlemde 0'dır. Demek ki $u = 0$ ya da $v = 0$'dır ($\eta > 0$ ile $u(x) e^{-\eta x}$ için @cor:ftr-injective).
3. $W_\sigma$'nın birebir ve görüntüsünün kapalı olduğunu varsayın. O zaman $W_\sigma$, bir Banach uzayı üzerine birebir örten bir dönüşümdür. @thm:omap-open-mapping gereğince her $u$ için $\lVert u \rVert_2 \le c \lVert W_\sigma u \rVert_2$ olan bir $c$ sabiti vardır. @lem:whop-almost-null içinde, desteği $[1, 2]$'de olan bir $\varphi \ne 0$ alırız. O zaman $v_n \in L^2(0, \infty)$'un normu sabittir ve $\lVert W_\sigma v_n \rVert_2 \le \lVert C_\sigma v_n \rVert_2 \to 0$'dır. Bu bir çelişkidir.
4. $W_{\tilde\sigma}$ birebir olsun ve $w \in L^2(0, \infty)$ her $u$ için $\int (W_\sigma u) \, w \, dx = 0$'ı sağlasın. @eq:whop-transpose gereğince her $u$ için $\int u \, (W_{\tilde\sigma} w) \, dx = 0$'dır. Demek ki $W_{\tilde\sigma} w = 0$ ve $w = 0$'dır. Buradan görüntü yoğundur. Görüntünün bütün uzay olduğunu varsayın. O zaman öyle bir $c$ vardır ki her $g$, $\lVert u \rVert_2 \le c \lVert g \rVert_2$ olan bir $u$ ile $W_\sigma u$'dur. @prop:whop-line önermesinin ispatındaki gibi bu, her $v \in L^2(0, \infty)$ için $\lVert v \rVert_2 \le c \lVert W_{\tilde\sigma} v \rVert_2$ verir. Ama $\tilde\sigma(-\omega_0) = 0$'dır ve @lem:whop-almost-null lemmasının $\tilde\sigma$ ve $-\omega_0$ için fonksiyonları bununla çelişir. Demek ki görüntü yoğundur ama bütün uzay değildir, dolayısıyla kapalı değildir.

Madde 2 gereğince iki operatörden en az biri birebirdir. Demek ki madde 3 ya da madde 4 uygulanabilir.
:::

::: solution exr:whop-gauss
1. Normal yoğunluğun dönüşümü $e^{-\omega^2/2}$'dir (@rem:whop-transform içindeki değişken değiştirmesiyle @thm:ftr-gaussian). Demek ki $\sigma(\omega) = 1 - \frac12 e^{-\omega^2/2}$'dir. $\frac12$ ile 1 arasındadır, dolayısıyla $\kappa = 0$'dır.
2. `Factor` fonksiyonu şunu verir:

   | $n$ | $\sigma_+(0)$ | $\sigma_+(i)$ | $\sigma_+(1)$ |
   | --- | --- | --- | --- |
   | 64 | 0.70710678 | 0.84407623 | $0.81796524 - 0.16633560i$ |
   | 256 | 0.70710678 | 0.84407602 | $0.81796520 - 0.16633582i$ |
   | 1024 | 0.70710678 | 0.84407602 | $0.81796520 - 0.16633582i$ |

   @cor:whop-even gereğince $\sigma_+(0) = \sqrt{\sigma(0)} = \frac{1}{\sqrt2}$'dir. Gerçek $\omega$ için $\sigma_-(\omega) = \overline{\sigma_+(\omega)}$'dır, dolayısıyla $|\sigma_+(1)|^2 = \sigma(1)$ ve $|\sigma_+(1)| = \sqrt{1 - \frac12 e^{-1/2}} = 0.83470634$'tür. Program ikisiyle de bütün basamaklarda uyuşur.
3. @sec:whop-opening kısmındaki gibi $u(x) = 1 + \int_0^\infty k(x - y) \, u(y) \, dy$'dir. @prop:whop-constant gereğince $u(0) = \frac{1}{\sqrt{\sigma(0)}} = \sqrt2$ ve $u(\infty) = 2$'dir. Adımların dağılımı simetrikse kenardaki değer ona bağlı değildir. $(0, 20)$ üzerinde `Cut` fonksiyonu $n = 250$, 500, 1000 ve 2000 için $u(1) = 1.740849$, 1.740787, 1.740771 ve 1.740767 verir. Demek ki $u(1) = 1.7408$'dir.
:::

::: solution exr:whop-lean
Madde 1 ve 2 için $y$'ye göre ilkeller veririz. Bunlar $4e^{y - x} - 4e^{y/2 - x}$ ve $\frac43 e^{x - 3y/2} - 4e^{x - y}$'dir. İkincisi $\infty$'da 0'a yakınsar ve türevi $\ge 0$'dır, dolayısıyla Mathlib $(x, \infty)$ üzerinde integrallenebilirliği ve integralin değerini verir. Madde 3 için $(0, \infty)$'u $x$'te keser ve her parçada mutlak değeri kaldırırız.

```lean
import Mathlib.Analysis.SpecialFunctions.Exp
import Mathlib.Analysis.SpecialFunctions.ExpDeriv
import Mathlib.MeasureTheory.Integral.IntegralEqImproper

open Real MeasureTheory Set Filter Topology

/-- The solution of @sec:whop-opening. -/
noncomputable def u (x : ℝ) : ℝ := 4 - 2 * exp (-x / 2)

/-- Part 1, with an antiderivative. -/
theorem left_part (x : ℝ) :
    ∫ y in (0 : ℝ)..x, exp (-(x - y)) * u y = 4 - 4 * exp (-x / 2) := by
  have h (y : ℝ) : HasDerivAt
      (fun y => 4 * exp (y - x) - 4 * exp (y / 2 - x))
      (exp (-(x - y)) * u y) y := by
    have h1 := (((hasDerivAt_id y).sub_const x).exp).const_mul 4
    have h2 := ((((hasDerivAt_id y).div_const 2).sub_const x).exp).const_mul 4
    refine (h1.sub h2).congr_deriv ?_
    have e : exp (y / 2 - x) = exp (y - x) * exp (-y / 2) := by
      rw [← exp_add]; ring_nf
    simp only [id, u, neg_sub]
    rw [e]; ring
  rw [intervalIntegral.integral_eq_sub_of_hasDerivAt (fun y _ => h y)
    (by unfold u; exact (by fun_prop : Continuous _).intervalIntegrable _ _)]
  have e : x / 2 - x = -x / 2 := by ring
  simp [e]

/-- An antiderivative for part 2. -/
theorem right_deriv (x y : ℝ) : HasDerivAt
    (fun y => 4 / 3 * exp (x - 3 * y / 2) - 4 * exp (x - y))
    (exp (-(y - x)) * u y) y := by
  have h1 := (((((hasDerivAt_id y).const_mul 3).div_const 2).const_sub x).exp).const_mul (4 / 3)
  have h2 := (((hasDerivAt_id y).const_sub x).exp).const_mul 4
  refine (h1.sub h2).congr_deriv ?_
  have e : exp (x - 3 * y / 2) = exp (x - y) * exp (-y / 2) := by
    rw [← exp_add]; ring_nf
  simp only [id, u, neg_sub]
  rw [e]; ring

theorem right_tendsto (x : ℝ) : Tendsto
    (fun y => 4 / 3 * exp (x - 3 * y / 2) - 4 * exp (x - y)) atTop (𝓝 0) := by
  have h1 : Tendsto (fun y : ℝ => x - 3 * y / 2) atTop atBot :=
    tendsto_const_nhds.add_atBot (tendsto_neg_atTop_atBot.comp
      ((tendsto_id.const_mul_atTop (by norm_num : (0 : ℝ) < 3)).atTop_div_const two_pos))
  have h2 : Tendsto (fun y : ℝ => x - y) atTop atBot :=
    tendsto_const_nhds.add_atBot tendsto_neg_atTop_atBot
  simpa using ((tendsto_exp_atBot.comp h1).const_mul (4 / 3)).sub
    ((tendsto_exp_atBot.comp h2).const_mul 4)

theorem u_nonneg {y : ℝ} (hy : 0 ≤ y) : 0 ≤ u y := by
  have : exp (-y / 2) ≤ 1 := exp_le_one_iff.2 (by linarith)
  unfold u; linarith

theorem right_integrable {x : ℝ} (hx : 0 ≤ x) :
    IntegrableOn (fun y => exp (-(y - x)) * u y) (Ioi x) :=
  integrableOn_Ioi_deriv_of_nonneg' (fun y _ => right_deriv x y)
    (fun _ hy => mul_nonneg (exp_pos _).le (u_nonneg (hx.trans (le_of_lt hy))))
    (right_tendsto x)

/-- Part 2. -/
theorem right_part {x : ℝ} (hx : 0 ≤ x) :
    ∫ y in Ioi x, exp (-(y - x)) * u y = 4 - 4 / 3 * exp (-x / 2) := by
  rw [integral_Ioi_of_hasDerivAt_of_tendsto' (fun y _ => right_deriv x y)
    (right_integrable hx) (right_tendsto x)]
  have e : x - 3 * x / 2 = -x / 2 := by ring
  simp [e]

/-- Part 3: the equation. -/
theorem edge_equation {x : ℝ} (hx : 0 ≤ x) :
    1 + 3 / 8 * ∫ y in Ioi (0 : ℝ), exp (-|x - y|) * u y = u x := by
  have hl : ∫ y in Ioc 0 x, exp (-|x - y|) * u y = 4 - 4 * exp (-x / 2) := by
    rw [← left_part, intervalIntegral.integral_of_le hx]
    refine setIntegral_congr_fun measurableSet_Ioc fun y hy => ?_
    simp only [abs_of_nonneg (sub_nonneg.2 hy.2)]
  have hc : EqOn (fun y => exp (-(y - x)) * u y)
      (fun y => exp (-|x - y|) * u y) (Ioi x) := fun y (hy : x < y) => by
    simp only [abs_of_nonpos (sub_nonpos.2 hy.le), neg_sub]
  have hr := right_part hx
  rw [setIntegral_congr_fun measurableSet_Ioi hc] at hr
  have hi : IntegrableOn (fun y => exp (-|x - y|) * u y) (Ioc 0 x) := by
    unfold u
    exact ((by fun_prop : Continuous _).integrableOn_Icc).mono_set Ioc_subset_Icc_self
  rw [← Ioc_union_Ioi_eq_Ioi hx, setIntegral_union (Ioc_disjoint_Ioi le_rfl)
    measurableSet_Ioi hi ((right_integrable hx).congr_fun hc measurableSet_Ioi), hl, hr]
  unfold u; ring
```
:::
