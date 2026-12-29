---
title: Alıştırmalar
source: content/N24-integral-equations/09-wiener-hopf/exercises.md
source_hash: "6602c218"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:whop-one-sided {level=1}
$c \in \mathbb{C}$ olsun; $x > 0$ için $k(x) = c \, e^{-x}$ ve $x < 0$ için $k(x) = 0$ olsun.

1. $c = 1$ için sembolü bulun. Gerçek doğru üzerinde bir sıfırı var mıdır?
2. Hangi $c$'ler için sembolün gerçek sıfırı yoktur? Bu $c$'ler için dolanım sayısını bulun.
:::

::: exercise exr:whop-check-solution {level=1}
$u(x) = 4 - 2e^{-x/2}$ ve $x \ge 0$ olsun.

1. $\int_0^x e^{-(x-y)} u(y) \, dy$ ve $\int_x^\infty e^{x - y} u(y) \, dy$'yi hesaplayın.
2. $u$'nun her $x \ge 0$'da $\lambda = \frac38$ ile @eq:whop-opening denklemini sağladığı sonucunu çıkarın.
:::

::: exercise exr:whop-winding {level=1}
$t(\omega) = \frac{\omega - i}{\omega + i}$ olsun.

1. Gerçek $a$ ve $b$ ile $t(\omega) = a + ib$ yazın. $\omega = -\infty, -1, 0, 1, \infty$ için $t(\omega)$ noktasını izleyin ve $t$'nin dolanım sayısını bundan bulun.
2. $\frac{\omega - 2i}{\omega + 3i}$, $\frac{(\omega - i)(\omega - 2i)}{(\omega + i)^2}$ ve $\frac{(\omega + i)(\omega - 3i)}{(\omega - i)(\omega - 2i)}$'nin dolanım sayılarını bulun.
:::

::: exercise exr:whop-read-factors {level=1}
$\sigma(\omega) = \frac{\omega^2 + 4}{\omega^2 + 1}$ olsun.

1. $\sigma_+$ ve $\sigma_-$'yi ve @eq:whop-gamma içindeki $\gamma_+$ ve $\gamma_-$ fonksiyonlarını bulun.
2. Hangi $k$ çekirdeğinin sembolü budur?
3. $W_\sigma u = 1$'in çözümünü bulun. $u(0)$ ve $u(\infty)$'u @prop:whop-constant ile karşılaştırın.
:::

::: exercise exr:whop-exponential-source {level=2}
$\kappa = 0$ olsun ve $a > 0$ ile $g(x) = e^{-ax}$ olsun.

1. $W_{1/\sigma_-} g = \frac{g}{\sigma_-(-ia)}$ olduğunu gösterin. $W_\sigma u = g$'nin çözümünün dönüşümünün şu olduğu sonucunu çıkarın:
$$ \hat u(\omega) = \frac{1}{\sigma_-(-ia)} \cdot \frac{i}{(\omega + ia) \, \sigma_+(\omega)} . $$
2. $k(x) = \frac38 e^{-|x|}$ ve $a = 1$ olsun. $u$'yu bulun ve @eq:whop-boundary-problem ile kontrol edin.
3. $k(x) = \frac38 e^{-|x|}$ ve $a = \frac12$ olsun. $u$'yu bulun.
:::

::: exercise exr:whop-product {level=2}
$\sigma = \alpha + \hat f$ ve $\tau = \beta + \hat g$, $\mathcal{W}$'de olsun.

1. $(0, \infty)$ üzerinde $f = 0$ olsun. $W_\sigma W_\tau u$'yu çift katlı bir integralle yazın ve $W_\sigma W_\tau = W_{\sigma\tau}$'yu, @lem:whop-product içindeki $E$, $R$ ve $Q$ operatörleri olmadan ispatlayın.
2. $S = W_t$ ve $S' = W_{1/t}$ olsun. $u \in L^p(0, \infty)$ için $S S' u$'yu hesaplayın ve $I - SS'$'nin, $e^{-x}$'in katlarının uzayı üzerine bir izdüşüm olduğunu gösterin.
:::

::: exercise exr:whop-one-sided-kernel {level=2}
$(-\infty, 0)$ üzerinde $k = 0$ olsun ve $\sigma = 1 - \hat k$'nin $\mathbb{R}$ üzerinde sıfırı olmasın.

1. $W_\sigma u = g$'nin bir Volterra denklemi olduğunu gösterin. $\kappa \ge 0$ olduğu sonucunu çıkarın.
2. Ancak ve ancak $\sigma$'nın üst yarı düzlemde sıfırı yoksa $\kappa = 0$ olduğunu gösterin. @thm:volt-paley-wiener ile karşılaştırın.
3. $\kappa > 0$ olsun. $g \in L^p(0, \infty)$ için Volterra denkleminin, sınırlı aralıklar üzerinde integrallenebilir olan bir çözümü vardır. Bu çözüm ne zaman $L^p(0, \infty)$'dadır?
:::

::: exercise exr:whop-null-functions {level=2}
$\sigma(\omega) = \frac{\omega + i}{\omega - i}$ olsun.

1. $W_\sigma$'yı yazın. $L^p(0, \infty)$'daki sıfır uzayını bir diferansiyel denklemle bulun.
2. $W_\sigma u = e^{-2x}$'in bütün çözümlerini bulun.
3. $\frac{\omega + 2i}{\omega - i}$ sembolü için sıfır uzayını bulun.
:::

::: exercise exr:whop-line-zero {level=2}
$k(x) = \frac12 e^{-|x|}$ olsun; o zaman $\sigma(\omega) = \frac{\omega^2}{\omega^2 + 1}$ yalnızca $\omega = 0$ noktasında 0'dır. Bütün doğru üzerinde $u - k * u = g$ denklemini ele alıyoruz.

1. $C_\sigma$'nın $L^2(\mathbb{R})$ üzerinde birebir olduğunu, $L^\infty(\mathbb{R})$ üzerinde birebir olmadığını gösterin.
2. $g \in L^1 \cap L^2$ olsun. Bir $u \in L^2(\mathbb{R})$ çözümü varsa $\int g \, dx = 0$ olduğunu gösterin.
3. $g$, $\int g \, dx = 0$ olan, kompakt destekli sürekli bir fonksiyon olsun. $u(x) = g(x) - \frac12 \int_{-\infty}^\infty |x - y| \, g(y) \, dy$'nin sınırlı bir çözüm olduğunu gösterin. Bu çözüm ne zaman $L^2(\mathbb{R})$'dedir?
:::

::: exercise exr:whop-oscillation {level=2}
@eq:whop-opening içinde $\lambda = 1$ olsun.

1. $\sin x + \cos x$'in, denklemin 1 terimi olmayan biçiminin bir çözümü olduğunu gösterin.
2. @eq:whop-opening denkleminin bütün sınırlı çözümlerini bulun.
3. 1 terimi olmayan denklemin, $p < \infty$ olan hiçbir $L^p(0, \infty)$'da $u \ne 0$ çözümünün olmadığını gösterin.
4. $\lambda > \frac12$ için @eq:whop-opening-wave dalgasını $0 < \beta x_0 < \frac\pi2$ ile $c \sin(\beta(x + x_0))$ olarak yazın. Dalga, yarı doğrunun dışındaki $-x_0$ noktasında 0 olurdu. $x_0$'ı ve $\lambda \to \frac12$ için limitini bulun.
:::

::: exercise exr:whop-milne-loss {level=2}
$E_1(x) = \int_1^\infty e^{-xs} \, \frac{ds}{s}$ ve $0 < c < 1$ olsun. $k(x) = \frac c2 E_1(|x|)$ olsun.

1. $\sigma(\omega) = 1 - c \, \frac{\arctan \omega}{\omega}$'yı @eq:whop-two-transforms ile elde edin. Sıranın değiştirilmesine hangi teorem izin verir?
2. $\kappa = 0$ olduğunu gösterin. $W_\sigma u = 1$'in çözümü için $u(0)$ ve $u(\infty)$'u ve bunların $c = 0.9$ için değerlerini bulun.
3. $\sigma$'nın, $0 < \eta < 1$ ile $\omega = -i\eta$ olan tam olarak bir sıfırı olduğunu gösterin. $c = 0.9$ için $\eta$'yı hesaplayın.
:::

::: exercise exr:whop-milne-edge {level=3}
$k(x) = \frac12 E_1(|x|)$ ve $J$, Milne denkleminin @eq:whop-milne-solution çözümü olsun. $J(0)$'ı yeniden, şimdi çarpanlar olmadan buluyoruz.

1. Hemen hemen her $x > 0$ için $J'(x) = J(0) \, k(x) + \int_0^\infty k(x - y) \, J'(y) \, dy$ olduğunu gösterin.
2. $X > 0$ için şöyle olsun:
$$ D(X) = \int_0^X \int_X^\infty k(x - y) \, \big( J'(y) \, J(x) - J'(x) \, J(y) \big) \, dx \, dy . $$
$D(X) = J(0) \int_0^X k(x) \, J(x) \, dx$ olduğunu göstermek için madde 1'i $J(x)$ ile çarpın ve integralini alın.
3. Büyük $x$ için $J(x) \approx x + q$ ve $J'(x) \approx 1$'dir. Bunları $D(X)$'in içine koyun ve $D(X)$'in limitini bulun. $J(0)^2 = \int_0^\infty s^2 \, k(s) \, ds = \frac13$ sonucunu çıkarın.
4. Madde 3'teki limiti gerekçelendirin. *İpucu: $D(X)$'in $Y < X < Y + 1$ üzerindeki ortalamasını ele alın.*
:::

::: exercise exr:whop-small-kernel {level=3}
$k \in L^1(\mathbb{R})$ ile $\sigma = 1 - \hat k$ olsun.

1. $\lVert k \rVert_1 < 1$ olsun. $\sigma$'nın sıfırı olmadığını ve $\kappa = 0$ olduğunu $\sigma$'nın eğrisinden gösterin.
2. Aynısını eğri olmadan, Neumann serisi ve @thm:whop-krein ile ispatlayın.
3. $\lVert k \rVert_1 < 1$ olsun. $\log \sigma_+$'yı $k$, $k * k$, $k * k * k$, ... fonksiyonlarıyla yazın.
4. 1 sayısının en iyi sayı olduğunu gösterin: her $\varepsilon > 0$ için $\lVert k \rVert_1 = 1 + \varepsilon$ ve $\kappa = 1$ olan bir çekirdek vardır.
5. $k \ge 0$ ve $\int k \, dx = 1$ olsun. $\sigma$'nın $\mathbb{R}$ üzerindeki tek sıfırının $\omega = 0$ olduğunu gösterin.
:::

::: exercise exr:whop-even-index {level=3}
$k \in L^1(\mathbb{R})$ çift olsun ve $\sigma$'nın $\mathbb{R}$ üzerinde sıfırı olmasın.

1. $k$ gerçek değerli olsun. $\mathbb{R}$ üzerinde $\sigma > 0$ ve $\kappa = 0$ olduğunu gösterin.
2. $k$'nin değerleri karmaşık olsun. $\kappa = 0$'ın yine doğru olduğunu gösterin.
3. $\sigma$'nın sıfırının olmadığı ve $\kappa \ne 0$ olan gerçek değerli bir çekirdek verin.
4. $k$ gerçek değerli olsun, ama çift olmasın. $\sigma(\mathbb{R})$ eğrisinin gerçek eksene göre simetrik olduğunu gösterin. $\sigma(0) > 0$ ise $\kappa$'nın çift sayı, $\sigma(0) < 0$ ise tek sayı olduğu sonucunu çıkarın.
:::

::: exercise exr:whop-square-root {level=3}
Laplace denklemi için karma problemi ele alın: $y > 0$ için $\Delta u = 0$; $x > 0$ için $u(x, 0) = \frac{1}{1 + x}$ ve $x < 0$ için $\partial_y u(x, 0) = 0$.

1. $\zeta = \xi + i\eta$ ile $x + iy = \zeta^2$ ve $U(\xi, \eta) = u(x, y)$ koyun. $U$, $\xi > 0$, $\eta > 0$ çeyrek düzleminde hangi problemi çözer?
2. $U$'yu $\eta > 0$ yarı düzlemine genişletin ve $U$ ile $u$'yu bulun.
3. $x < 0$ için sınır değerini ve $x > 0$ için $-\partial_y u(x, 0)$ akısını bulun. Akı 0 noktasında nasıl davranır ve toplam akı nedir?
4. $u$'nun, $y \ge 0$ için sürekli olan ve $x < 0$ için birinci türevleri kenara kadar sürekli olan tek sınırlı çözüm olduğunu gösterin. Sınırlı olmayan ikinci bir çözüm verin.
:::

::: exercise exr:whop-milne-source {level=3}
Bir ışık demeti bir yıldızın kenarına dışarıdan, kenara dik açıyla düşüyor. İlk soğurulma, $e^{-x}$ yoğunluğuyla $x$ derinliğindedir. Bu yüzden şunun çözümlerini arıyoruz:
$$ u(x) = e^{-x} + \tfrac12 \int_0^\infty E_1(|x - y|) \, u(y) \, dy , \qquad x > 0 . $$

1. $\tau_+$ ve $\gamma$, @lem:whop-milne-symbol içindeki gibi ve $A = \frac{2}{\tau_+(i)}$ olsun. $u(x) = A \big( 1 + \int_0^x \gamma(t) \, dt \big)$'nin sınırlı bir çözüm olduğunu gösterin. *İpucu: @thm:whop-milne teoreminin ispatındaki Adım 4'ü izleyin ve $\frac{\omega}{\omega^2 + 1} = \frac12 \big( \frac{1}{\omega + i} + \frac{1}{\omega - i} \big)$ eşitliğini kullanın.*
2. $|u(x)| \le c(1 + x)$ olan bütün çözümleri bulun.
3. $u(0)$ ve $u(\infty)$'u @eq:whop-hopf-formula içindeki $H$ fonksiyonuyla bulun ve onları `examples/N24/wienerhopf` paketiyle hesaplayın.
:::

::: exercise exr:whop-closed-range {level=4}
$k \in L^1(\mathbb{R})$ olsun ve $\sigma = 1 - \hat k$'nin bir $\omega_0 \in \mathbb{R}$ sıfırı olsun. $W_\sigma$'nın $L^2(0, \infty)$ üzerindeki görüntüsünün kapalı olmadığını gösterin. Bir yolun adımları şunlardır.

1. $W_{\tilde\sigma}$, çekirdeği $k(-x)$ olan operatör olsun. $u$, $W_\sigma$'nın sıfır uzayında ve $v$, $W_{\tilde\sigma}$'nın sıfır uzayında olsun. İkisini de 0 ile genişletin ve hemen hemen her $\omega$ için $\sigma(\omega) \, \hat u(\omega) \, \hat v(-\omega) = 0$ olduğunu gösterin. *İpucu: İki yarı doğru üzerinde $C_\sigma u$ ve $C_{\tilde\sigma} v$ hakkında ne biliyorsunuz?*
2. $u = 0$ ya da $v = 0$ olduğunu gösterin. *İpucu: $\hat u(\omega) \, \overline{\hat v(-\omega)}$'nın kompakt destekli olduğunu gösterin. Bu, $u * \bar v$'nin dönüşümüdür.*
3. $W_\sigma$ birebir olsun. Görüntüsünün kapalı olmadığını göstermek için @lem:whop-almost-null lemmasını kullanın.
4. $W_{\tilde\sigma}$ birebir olsun. $W_\sigma$'nın görüntüsünün yoğun olduğunu, ama $W_\sigma$'nın örten olmadığını gösterin.
:::

::: exercise exr:whop-gauss {level=2 compute=true}
$k(x) = \frac{1}{2\sqrt{2\pi}} \, e^{-x^2/2}$, yani normal dağılımın yoğunluğunun yarısı olsun.

1. $\sigma$'yı bulun ve $\kappa = 0$ olduğunu gösterin.
2. @alg:whop-factors ile ve $n = 64$, 256 ve 1024 noktayla $\sigma_+$'yı $\omega = 0$, $i$ ve 1'de hesaplayın. $\sigma_+(0)$ ve $|\sigma_+(1)|$'i kesin değerlerle kontrol edin.
3. Bir rastgele yürüyüşün adımları normal dağılımlıdır ve yürüyüş her adımdan önce $\frac12$ olasılıkla durur. $x \ge 0$'da başlar ve 0'ın altına inince biter. Ziyaret ettiği noktaların $u(x)$ ortalama sayısını $x = 0$ ve $x \to \infty$ için bulun. $u(1)$'i paketin `Cut` fonksiyonuyla, uzun bir aralık için hesaplayın.
:::

::: exercise exr:whop-lean {level=2 lean=true}
$u(x) = 4 - 2e^{-x/2}$'nin @sec:whop-opening kısmındaki denklemi çözdüğünü Lean'de ispatlayın. $x \ge 0$ için şunları gösterin:

1. $\int_0^x e^{-(x - y)} \, u(y) \, dy = 4 - 4e^{-x/2}$;
2. $\int_x^\infty e^{-(y - x)} \, u(y) \, dy = 4 - \frac43 e^{-x/2}$;
3. $1 + \frac38 \int_0^\infty e^{-|x - y|} \, u(y) \, dy = u(x)$.
:::

## Konuşalım

1. Bütün doğru üzerinde yalnızca $\sigma$'nın bir sıfırı olup olmadığı sorulur. Yarı doğru üzerinde eğrisinin 0'ın çevresini kaç kez dolandığı da sorulur. Bu ikinci soru nereden gelir? Bunu bir arkadaşınıza @sec:whop-opening kısmındaki parçacıkla açıklayın.
2. Bir bilgisayar $(0, \infty)$ üzerindeki denklemi değil, $(0, T)$ üzerindeki kesilmiş denklemi çözer. Her zaman bir cevap verir. Ona güvenmeden önce neyi kontrol ederdiniz?
3. Karma problemde ve Milne probleminde, cevabın tek türlü olması için önce bir fonksiyon sınıfı seçmemiz gerekti. Bu seçim yöntemin bir zayıflığı mıdır, yoksa problem hakkında bir şey mi söyler?
