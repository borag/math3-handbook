---
title: Alıştırmalar
source: content/N4-ordinary-differential-equations/08-sturm-liouville/exercises.md
source_hash: "760652c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:strm-forms {level=1}
Her denklemi $(p y')' - q y + \lambda w y = 0$ biçiminde yazın ve $p$, $q$ ile $w$'yi verin.

1. Chebyshev denklemi, $(-1, 1)$ üzerinde $(1 - t^2) y'' - t y' + \lambda y = 0$.
2. Hermite denklemi, $\mathbb{R}$ üzerinde $y'' - 2 t y' + \lambda y = 0$.
3. Laguerre denklemi, $(0, \infty)$ üzerinde $t y'' + (1 - t) y' + \lambda y = 0$.
4. Üç problemden hangileri $[-\frac12, \frac12]$ üzerinde, $[1, 2]$ üzerinde ve verilen aralığın tamamında düzgündür?
:::

::: exercise exr:strm-mixed {level=1}
$[0, 1]$ üzerinde $y(0) = 0$ ve $y'(1) = 0$ ile $-y'' = \lambda y$ denklemini ele alın.

1. Koşulların $\alpha$ ve $\beta$ açılarını bulun.
2. Özdeğerleri ve özfonksiyonları bulun ve $k$-ıncı özfonksiyonun $(0, 1)$ içinde $k - 1$ sıfırı olduğunu kontrol edin.
3. $\lambda > 0$ için $y(0) = 0$, $y'(0) = 1$ olan çözümün $\theta(1, \lambda)$ Prüfer açısını bulun ve $\lambda_k$ değerinde bunun $\beta + (k - 1)\pi$'ye eşit olduğunu kontrol edin.
:::

::: exercise exr:strm-sine-zeros {level=1}
1. @thm:strm-separation ile $\sin 3t$ fonksiyonunun ardışık iki sıfırı arasında $\cos 3t$ fonksiyonunun tek bir sıfırı olduğunu gösterin.
2. @thm:strm-comparison ile $\sin 3t$ fonksiyonunun ardışık iki sıfırı arasında $y'' + 10 y = 0$ denkleminin her çözümünün bir sıfırı olduğunu gösterin.
3. $y'' + 8 y = 0$ denkleminin sıfırdan farklı hiçbir çözümünün uzunluğu $1$ olan bir aralıkta iki sıfırı olmadığını gösterin.
:::

::: exercise exr:strm-rayleigh-parabola {level=1}
$y(0) = y(1) = 0$ ile $[0, 1]$ üzerinde $-y'' = \lambda y$ için:

1. $R[t (1 - t)]$ değerini hesaplayın ve $\lambda_1 = \pi^2$ ile karşılaştırın.
2. $R[\min(t, 1 - t)]$ değerini hesaplayın.
3. $c = 1$ için $R[t (1 - t)(1 + c t)]$ değerini hesaplayın. Bu değer neden $c = 0$ durumundakinden büyüktür?
:::

::: exercise exr:strm-lagrange {level=2}
$[0, 1]$ üzerinde $L y = -((1 + t) y')' + t y$ olsun.

1. $y = t$ ve $z = t^2$ için $L y$ ve $L z$ değerlerini hesaplayın ve iki tarafı da hesaplayarak @eq:strm-green eşitliğini kontrol edin.
2. $y(0) = z(0) = 0$ ve $y'(1) + y(1) = z'(1) + z(1) = 0$ olan her $y$, $z$ için @eq:strm-green eşitliğindeki sınır teriminin sıfır olduğunu gösterin.
3. $y(0) = 0$ ve $z'(0) = 0$ olup $0$ noktasındaki sınır teriminin $0$ olmadığı $y$ ve $z$ fonksiyonlarını bulun. Bu neden @prop:strm-lagrange ile çelişmez?
:::

::: exercise exr:strm-expansion-one {level=2}
@exr:strm-mixed alıştırmasının normalleştirilmiş özfonksiyonları $\varphi_k = \sqrt2 \sin\big( (k - \frac12) \pi t \big)$ biçimindedir.

1. $f = 1$ fonksiyonunun katsayılarını hesaplayın ve integral normunda $1 = \sum_{k \ge 1} \frac{2}{(k - \frac12)\pi} \sin\big( (k - \frac12)\pi t \big)$ olduğunu gösterin.
2. @thm:strm-expansion teoremindeki Parseval özdeşliğini kullanarak $\sum_{k \ge 1} \frac{1}{(2k - 1)^2} = \frac{\pi^2}{8}$ olduğunu gösterin.
3. $1$ fonksiyonu $0$ noktasındaki koşulu sağlamaz. Bu, serinin $t = 0$ noktasındaki yakınsaması için ne anlama gelir?
:::

::: exercise exr:strm-airy-zeros {level=2}
@fig:strm-interlace içindeki resimdeki gibi $[0, 10]$ üzerinde $y'' + (1 + t) y = 0$ denklemini ele alın.

1. Bir $y \ne 0$ çözümünün ardışık sıfırlarının uzaklığının $\frac{\pi}{\sqrt{11}}$ ile $\pi$ arasında olduğunu gösterin.
2. Her $y \ne 0$ çözümünün $[0, 10]$ içinde en az $3$ ve en çok $11$ sıfırı olduğunu çıkarın.
3. $[0, 10]$ aralığını $[0, 5]$ ve $[5, 10]$ olarak bölün ve iki sınırı da iyileştirin.
4. $t$ yakınındaki kısa bir aralıkta sıfırların uzaklığı yaklaşık $\pi / \sqrt{1 + t}$ kadardır. $(0, 10]$ içindeki sıfır sayısını $\frac{1}{\pi} \int_0^{10} \sqrt{1 + t} \, dt$ ile tahmin edin ve @fig:strm-interlace içindeki resimde görülen $u$ fonksiyonunun $7$ sıfırıyla karşılaştırın.
:::

::: exercise exr:strm-pruefer-explicit {level=2}
$y(0) = 0$ ile $[0, 1]$ üzerinde $-y'' = \lambda y$ için $\theta(t, \lambda)$, $\theta(0) = 0$ olan Prüfer açısı olsun.

1. $\lambda = \mu^2 > 0$ için $\tan\theta = \frac{\tan \mu t}{\mu}$ olduğunu ve $\theta(1, \lambda) = k\pi$ olmasının tam olarak $\mu = k\pi$ olmasına denk geldiğini gösterin.
2. $\lambda = -\nu^2 < 0$ için $\tan\theta = \frac{\tanh \nu t}{\nu}$ olduğunu ve $\nu \to \infty$ iken $\theta(1, \lambda) \to 0$ olduğunu gösterin.
3. $\theta(1, \lambda)$ değerinin $\lambda$ ile arttığını doğrudan kontrol edin.
:::

::: exercise exr:strm-periodic {level=2}
$y(0) = y(2\pi)$ ve $y'(0) = y'(2\pi)$ ile $[0, 2\pi]$ üzerinde $-y'' = \lambda y$ denklemini ele alın.

1. Bu koşulları sağlayan iki fonksiyon için @eq:strm-green eşitliğindeki sınır teriminin sıfır olduğunu gösterin. Böylece özdeğerler gerçektir ve farklı özdeğerlere ait özfonksiyonlar ortogonaldir.
2. $\cos t$ ve $\sin t$ fonksiyonlarının aynı özdeğere ait bağımsız özfonksiyonlar olduğunu gösterin. @prop:strm-simple ispatının hangi adımı bozulur?
3. $\lambda = n^2$ için özfonksiyonların $(0, 2\pi)$ içinde kaç sıfırı vardır? @thm:strm-oscillation ile karşılaştırın.
:::

::: exercise exr:strm-lower-bound {level=2}
@eq:strm-conditions koşullarında $0 \le \alpha \le \frac{\pi}{2}$ ve $\frac{\pi}{2} \le \beta \le \pi$ olsun.

1. $L y = \lambda w y$ eşitliğini $y$ ile çarpın, kısmi integral alın ve her özdeğerin $\lambda \ge \min_{[a, b]} q / w$ eşitsizliğini sağladığını gösterin.
2. $q \ge 0$ olduğunda ve problem $q = 0$ olan Neumann problemi olmadığında bütün özdeğerlerin pozitif olduğunu çıkarın.
3. Sınırın $\beta < \frac{\pi}{2}$ için bozulduğunu bir örnekle gösterin: $y(0) = 0$ ve $y'(1) = 2 y(1)$ ile $[0, 1]$ üzerinde $-y'' = \lambda y$ denkleminin negatif bir özdeğerini bulun.
:::

::: exercise exr:strm-compute {level=2 compute=true}
@alg:strm-pruefer-shoot algoritmasını kendi Runge-Kutta çözücünüzle programlayın ya da Go paketi `sturm`'u kullanın.

1. @fig:strm-weyl içindeki resimdeki problemin, yani $y(0) = 0$ ve $y'(1) + y(1) = 0$ ile $[0, 1]$ üzerinde $-((1 + t) y')' + t y = \lambda y$ probleminin ilk beş özdeğerini hesaplayın.
2. Her biri için özfonksiyonu çözün ve $(0, 1)$ içindeki sıfırlarını sayın.
3. $\ell = 2(\sqrt2 - 1)$ ile $k = 1, \dots, 5$ için $\ell \sqrt{\lambda_k} / \pi - k$ değerini hesaplayın.
4. Madde 1'i $n = 250, 500, 1000$ Runge-Kutta adımıyla yineleyin ve $\lambda_5$ hatasının $n$ ile nasıl düştüğünü tahmin edin.
:::

::: exercise exr:strm-lean {level=2 lean=true}
$y = \sin(n \pi t)$ fonksiyonu, Dirichlet koşullarıyla $[0, 1]$ üzerinde $-y'' = \lambda y$ denkleminin bir özfonksiyonudur. Lean'de `HasDerivAt` ile türevinin $n\pi \cos(n \pi t)$ olduğunu, $n\pi \cos(n\pi t)$ fonksiyonunun türevinin $-(n\pi)^2 \sin(n\pi t)$ olduğunu ve bir $n$ doğal sayısı için $\sin(n\pi \cdot 0) = \sin(n \pi \cdot 1) = 0$ olduğunu ispatlayın.
:::

::: lean exr:strm-lean
:::

::: exercise exr:strm-picone {level=3}
$p_1 \ge p_2 > 0$ fonksiyonları $C^1$ sınıfından, $Q_1 \le Q_2$ fonksiyonları $J$ üzerinde sürekli olsun. $u \ne 0$, ardışık sıfırları $t_1 < t_2$ olan ve $(p_1 u')' + Q_1 u = 0$ denklemini çözen fonksiyon olsun. $v$ de $(p_2 v')' + Q_2 v = 0$ denklemini çözsün.

1. $v \ne 0$ olan yerlerde Picone özdeşliğini ispatlayın:
$$ \Big( \frac{u}{v} \big( p_1 u' v - p_2 u v' \big) \Big)' = (Q_2 - Q_1) u^2 + (p_1 - p_2) u'^2 + p_2 \frac{(u' v - u v')^2}{v^2} . $$
2. $v$ fonksiyonunun $[t_1, t_2]$ içinde sıfırı olmadığını varsayın. Özdeşliğin integralini alın ve $v$ fonksiyonunun $u$ fonksiyonunun bir katı olduğunu gösterin. Bu yanlıştır.
3. Teoremi çıkarın: $v$ fonksiyonunun $[t_1, t_2]$ içinde bir sıfırı vardır. Bu, @thm:strm-comparison teoreminin hangi durumunu genişletir?
:::

::: exercise exr:strm-liouville {level=3}
$p$ ve $w$ fonksiyonları $C^2$ sınıfından olsun ve $[a, b]$ üzerinde $p, w > 0$ olsun. $s(t) = \int_a^t \sqrt{w / p} \, d\tau$, $\ell = s(b)$, $m = (p w)^{1/4}$ ve $y(t) = u(s(t)) / m(t)$ olsun.

1. $-(p y')' + q y = \lambda w y$ denkleminin $[0, \ell]$ üzerinde $\tilde q = \frac{q}{w} + \frac{1}{m} \frac{d^2 m}{d s^2}$ ile $-u_{ss} + \tilde q \, u = \lambda u$ denklemine dönüştüğünü ve Dirichlet koşullarının Dirichlet koşulu olarak kaldığını gösterin.
2. $|\tilde q| \le C$ olsun. $\lambda - C$ ve $\lambda + C$ sabit katsayılarıyla @lem:strm-angle-comparison lemmasını kullanarak Dirichlet koşulları için şunu gösterin:
$$ \Big( \frac{k\pi}{\ell} \Big)^2 - C \le \lambda_k \le \Big( \frac{k\pi}{\ell} \Big)^2 + C . $$
3. @eq:strm-weyl formülünü çıkarın ve $\tilde q$ fonksiyonunun sabit olduğu @ex:strm-euler örneğindeki tel için sınırları kontrol edin.
:::

::: exercise exr:strm-green-sum {level=3}
Dirichlet koşullarıyla $[0, 1]$ üzerinde $-y'' = \lambda y$ için Green fonksiyonu, @eq:bvp-green-tent formülündeki $G_0$ çadırıdır; $w = 1$, $\lambda_k = (k\pi)^2$ ve $\varphi_k = \sqrt2 \sin k\pi t$ alınır.

1. İntegrali hesaplayarak $K \varphi_k = \varphi_k / \lambda_k$ olduğunu kontrol edin.
2. @thm:strm-expansion ispatında $\sum_k \varphi_k(t)^2 / \lambda_k^2 \le \int_0^1 G_0(t, s)^2 \, ds$ eşitsizliği kullanılır. $\sum_{k \text{ tek}} k^{-4} = \frac{\pi^4}{96}$ eşitliğini kullanarak her iki tarafı $t = \frac12$ noktasında hesaplayın ve eşit olduklarını gösterin.
3. Bu eşitliği $G_0(\frac12, \cdot)$ fonksiyonu için Parseval özdeşliğiyle açıklayın.
:::

::: exercise exr:strm-interlace-modes {level=3}
$y_k$ ve $y_{k + 1}$, Dirichlet koşullu düzgün bir problemin özfonksiyonları olsun.

1. @thm:strm-comparison ile $y_k$ fonksiyonunun $[a, b]$ içindeki ardışık iki sıfırı arasında $y_{k + 1}$ fonksiyonunun bir sıfırı olduğunu gösterin.
2. @thm:strm-oscillation teoremindeki sıfır sayılarını kullanarak, $a$ ve $b$ uçları da sayıldığında $y_k$ fonksiyonunun ardışık sıfırları arasında kalan $k$ aralığın her birinde $y_{k + 1}$ fonksiyonunun tek bir sıfırı olduğunu gösterin.
3. Bunu, @eq:strm-euler modlarının $2^{j/k} - 1$ sıfırları için $k = 2$ ve $k = 3$ ile kontrol edin.
:::

::: exercise exr:strm-sturm-paper {level=4 source=sturm1836}
Sturm, [@sturm1836] makalesinin XII numaralı kısmında $[x, X]$ üzerinde $\frac{d}{dx}\big( K' \frac{dV'}{dx} \big) + G' V' = 0$ ve $\frac{d}{dx}\big( K'' \frac{dV''}{dx} \big) + G'' V'' = 0$ denklemlerini karşılaştırır. Burada $G'' \ge G'$, $0 < K'' \le K'$ ve sol uçtaki $K'' \frac{dV''}{dx} / V''$ oranı $K' \frac{dV'}{dx} / V'$ oranından büyük değildir.

1. XII numaralı kısımdaki teoremin ifadesini okuyun ve ilk kısmını çevirin. $V''$ ve $V'$ fonksiyonlarının işaret değiştirme sayısı ve aynı sıradaki sıfırlar hakkında ne söylüyor?
2. Oran koşulunu, $V'$ ve $V''$ fonksiyonlarının sol uçtaki $\theta'$ ve $\theta''$ Prüfer açılarıyla yazın ve iki açı da $(0, \pi)$ içinde olduğunda bunun $\theta''(x) \ge \theta'(x)$ anlamına geldiğini gösterin.
3. İlk kısmı @lem:strm-angle-comparison ile ispatlayın.
4. İkinci kısımda Sturm, $G$ ve $K$ fonksiyonlarını bir $m$ parametresine bağlar. Bunun @prop:strm-pruefer-monotone önermesine nasıl götürdüğünü açıklayın.
:::

::: exercise exr:strm-liouville-paper {level=4 source=liouville1836}
Liouville, [@liouville1836] makalesine öz ısısı $g$, iletkenliği $k$ ve yayma katsayısı $l$ noktadan noktaya değişen bir çubuktaki ısıyla başlar.

1. Kısım I'i okuyun. Sıcaklık için denklemini, $x$ ve $X$ uçlarındaki koşullarını ve $V$ fonksiyonları için denklemini @def:strm-problem tanımındaki gösterimle yazın. Onun harflerinden hangileri $p$, $q$, $w$ ve $\lambda$'dır?
2. $0 \le h, H \le \infty$ için koşullarının $\alpha$ ve $\beta$ açılarını bulun. $l \ge 0$ özdeş olarak $0$ değilse parametresinin değerlerinin pozitif olduğunu göstermek için @exr:strm-lower-bound alıştırmasını ve ispatını kullanın.
3. Bir dipnotta, parametre için kendi (C) denkleminin köklerinin Sturm'un ispatladığı gibi hepsinin birbirinden farklı olduğunu söyler. Bu bölümün hangi sonuçları buna karşılık gelir?
4. Onun ısı probleminin çözümünü $V$ fonksiyonlarına göre bir seri olarak yazın; katsayıları ağırlıklı iç çarpımla verin.
:::
