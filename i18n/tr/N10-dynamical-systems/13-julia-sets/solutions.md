---
title: Çözümler
source: content/N10-dynamical-systems/13-julia-sets/solutions.md
source_hash: "0f1d08a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:jul-quadratic
1. Burada $\alpha = 2$, $\beta = 4$, $\gamma = 1$ olduğundan $c = 2 + 2 - 4 = 0$ olur ve $h(z) = 2z + 2$ için $h(p(z)) = 4z^2 + 8z + 4 = h(z)^2$ elde edilir.
2. $R = 3$. O zaman $f(2.5) = 3.25 > R$ olur, oysa $2 \mapsto 1 \mapsto -2 \mapsto 1$ sınırlıdır.
3. $f(-z) = f(z)$ olduğundan $z$ ve $-z$ noktalarının yörüngeleri ilk adımdan itibaren aynıdır.
:::

::: answer chk:jul-examples
1. $z^2$ için: $z^3 = 1$ denkleminin $1$ dışındaki kökleri, yani $e^{\pm 2\pi i/3}$. $z^2 - 2$ için: $z^2 + z - 1$ polinomunun kökleri, yani $(-1 \pm \sqrt5)/2$.
2. $w^2 - 3w + 1 = 0$ denkleminden $w = (3 + \sqrt5)/2$ bulunur. Öbür kök $(3 - \sqrt5)/2$, bunun tersidir.
3. $f^n(z) = h(w^{2^n})$ ifadesinin modülü en az $|w|^{2^n} - |w|^{-2^n}$ kadardır ve bu $\infty$'a ıraksar.
:::

::: answer chk:jul-basins
1. $f'(0) = 0$ ve $\lambda = f'(0) f'(-1) = 0$. İkisi de süperçekendir.
2. Sabit noktalar $z^2 - z + c$ polinomunun kökleridir ve toplamları $1$'dir. Dolayısıyla $2z_1 + 2z_2 = 2$.
3. Yörüngesi sabittir. Bu yüzden çeken bir çevrime ancak onun üzerindeyse yakınsar ve o zaman kendisi de çeken olurdu.
:::

::: answer chk:jul-properties
1. $c = 0$ için $f^{-1}(0) = \{0\}$. $c = -1$ için $f^{-1}(0) = \{1, -1\}$ ve $1$ kümenin içinde değildir.
2. $d \ge 2$ için $P'(0)$ değeri $0$'dır, sınır ise $r^{d-1}$'dir. $d = 1$ için iki taraf da $1$'dir, dolayısıyla sınır keskindir.
3. $\beta = \frac12 + \sqrt{9/4} = 2$. $z \in [-2, 2]$ ise $z + 2 \in [0, 4]$ ve $\pm\sqrt{z + 2} \in [-2, 2]$ olur.
:::

::: answer chk:jul-mandelbrot
1. $c = -2$: $0, -2, 2, 2, \ldots$. $c = i$: $0, i, -1 + i, -i, -1 + i, \ldots$. İkisi de sınırlıdır.
2. $c = 0$ için $\lambda = 0$. $c = -3/4$ için $\lambda^2 - 2\lambda - 3 = 0$ denkleminden $\lambda = -1$ bulunur (ya da öbür sabit noktanınki olan $3$).
3. Hayır, çünkü $\frac12 > \frac14$. $\frac12, 0.75, 1.0625, 1.6289, 3.1533$ yörüngesi $D_2$'den $5$. adımda çıkar.
:::

::: answer chk:jul-dichotomy
1. $c = i$ noktası $M$ içindedir, dolayısıyla $K_i$ bağlantılıdır. $c = 3i$ noktası $M$ içinde değildir, dolayısıyla $K_{3i}$ bir Cantor kümesidir ve $|3i| = 3$ ispatın kapsadığı aralıktadır.
2. $V_0$ açık yarı düzlem $H$ içindedir, $V_1$ ise $-H$ içindedir.
3. $G_0$'ın sabit noktası, yani $f$'nin $V_0$ içindeki sabit noktası.
:::

## Alıştırmalar

::: solution exr:jul-escape-3i
$R = 3$. O zaman $|f(0)| = |3i| = 3$ olur ve bu $R$'den büyük değildir. $f^2(0) = -9 + 3i$ noktasının modülü ise $\sqrt{90} = 9.4868 > 3$'tür. Dolayısıyla $n = 2$ ve $3i \notin M$. @thm:jul-dichotomy gereğince $K_{3i} = J_{3i}$ bir Cantor kümesidir ve $3 \ge 2.7247$ olduğundan @thm:jul-cantor ispatı onu kapsar. $c = -2.1$ için $R = 2.1$, $|f(0)| = 2.1$ değeri $R$'den büyük değildir ve $f^2(0) = 4.41 - 2.1 = 2.31 > 2.1$ olur. Yine $n = 2$, $-2.1 \notin M$ ve $K_{-2.1}$ bir Cantor kümesidir. Burada $2.1 < 2.368034$ olduğundan @thm:jul-cantor ispatı ve @exr:jul-cantor-extend içindeki genişletmesi buraya ulaşmaz ama @thm:jul-dichotomy ulaşır.
:::

::: solution exr:jul-orbit-i
$0 \mapsto i \mapsto -1 + i \mapsto -i \mapsto -1 + i$, çünkü $(-1 + i)^2 = -2i$ ve $(-i)^2 = -1$. Yörünge sınırlıdır, dolayısıyla $0 \in K_i$ ve $i \in M$. $z_\pm = \frac12 \pm \sqrt{\frac14 - i}$ sabit noktalarının çarpanları $2z_\pm = 1 \pm \sqrt{1 - 4i}$'dir. Go paketi modülleri $2.885147$ ve $1.386411$ olarak verir. İkisi de $1$'i aşar, dolayısıyla iki sabit nokta da iter ve @prop:jul-repelling gereğince $J_i$ içindedir.
:::

::: solution exr:jul-fixed-chebyshev
$z^2 - z - 2 = (z - 2)(z + 1)$. Çarpanlar $f'(2) = 4$ ve $f'(-1) = -2$'dir. İkisinin modülü de $1$'den büyüktür, dolayısıyla iki nokta da iter ve @prop:jul-repelling gereğince $J_{-2}$ içindedir. $2 = 2\cos 0$ ve $-1 = 2\cos(2\pi/3)$. Açı olarak $t = 0$ ve $t = 2\pi/3$, işaret farkıyla $t \mapsto 2t$ ile sabit kalır.
:::

::: solution exr:jul-conjugacy
1. $\alpha = 1$, $\beta = a$, $\gamma = b$ ile @prop:jul-normal-form, $h(z) = z + a/2$ ve $c = b + a/2 - a^2/4$ verir.
2. $\mu x(1 - x) = -\mu x^2 + \mu x$, dolayısıyla $\alpha = -\mu$, $\beta = \mu$, $\gamma = 0$ ve $c = \mu/2 - \mu^2/4$. O zaman $h(x) = -\mu x + \mu/2 = \mu(\frac12 - x)$.
3. $\mu$ ve $2 - \mu$ aynı $c$ değerini verir. O zaman $f_\mu$ ve $f_{2 - \mu}$ ikisi de $f_c$ ile eşleniktir, dolayısıyla $\mu \ne 0, 2$ için $y = \frac12 - \mu(\frac12 - x)/(2 - \mu)$ afin dönüşümüyle birbirleriyle de eşleniktir.
4. $c = 1.6 - 2.56 = -0.96$ ve $|c + 1| = 0.04 < 1/4$. Demek ki $f_c$'nin periyodu $2$ olan çeken bir çevrimi vardır ve eşleniklik gereğince $\mu = 3.2$ olan lojistik dönüşümün de vardır. Bu değer $3$ ile $1 + \sqrt6$ arasındadır.
:::

::: solution exr:jul-period-two
1. İki taraf da $z^4 + 2cz^2 - z + c^2 + c$'ye eşittir.
2. $c = -1$: $z^2 + z = 0$, çevrim $0, -1$. $c = 0$: $z^2 + z + 1 = 0$, çevrim $e^{2\pi i/3}, e^{4\pi i/3}$.
3. İki çarpanın ortak kökü, farkları olan $2z + 1$'in de köküdür. Dolayısıyla $z = -\frac12$ ve $c = z - z^2 = -3/4$. Orada ikinci çarpan $(z + \frac12)^2$'dir ve $-\frac12$ sabit noktasının çarpanı $2 \cdot (-\frac12) = -1$'dir.
4. $c = -2$ için ikinci çarpan $z^2 + z - 1$'dir ve kökleri $(-1 \pm \sqrt5)/2$, yaklaşık $0.618$ ve $-1.618$'dir. İkisi de, @thm:jul-chebyshev teoreminin gerektirdiği gibi, $[-2, 2]$ içindedir. Açılarla ifade edilirse bunlar $2\cos(2\pi/5)$ ve $2\cos(4\pi/5)$'tir ve işaret farkıyla $t \mapsto 2t$ ile yer değiştirir.
:::

::: solution exr:jul-disc-boundary
Çarpan $4z_1 z_2 = 4(c + 1) = e^{i\theta}$'dır. Gerçek noktalar $\theta = 0$, $c = -3/4$ (çarpan $1$'dir ve çevrim $-\frac12$ sabit noktasıyla birleşir) ve $\theta = \pi$, $c = -5/4$'tür (çarpan $-1$'dir ve çevrim periyot $4$'e ikilenir). Bunlar lojistik ailenin $\mu = 3$ ve $\mu = 1 + \sqrt6$ değerleridir.
:::

::: solution exr:jul-real-steps
@prop:jul-real-line ispatına göre $x_n \ge n(c - \frac14)$, dolayısıyla $n > 2/(c - \frac14)$ olur olmaz $x_n > 2$ olur. $c = 0.26$ için sınır $201$ adımdır, yörünge ise $30$ adım ister. $c = \frac14 + 10^{-4}$ için sınır $20001$ adımdır, gerçekte ise $312$ adım gerekir. Sınır $1/\varepsilon$ gibi, gerçek adım sayısı ise $\pi/\sqrt\varepsilon$ gibi büyür. Zamanın çoğu, adımların $c - \frac14$'e yakın olduğu $x = \frac12$ yakınında geçer.
:::

::: solution exr:jul-cardioid-third
$\lambda = e^{2\pi i/3}$ ile $c = \lambda/2 - \lambda^2/4 = -\frac18 + \frac{3\sqrt3}{8} i = -0.1250 + 0.6495 i$. Tavşan bu noktanın üstünde, $M$'nin kardioide orada bağlanan parçasındadır (@fig:jul-mandelbrot). Sabit noktası $\alpha$ kararlılığını yitirmiştir ama çarpanı hâlâ bir turun $0.333176$ kadarı döner, bu da $\frac13$'e yakındır. Bu, $K_c$'nin $\alpha$'da buluşan ve $f$'nin yerlerini değiştirdiği üç parçasına uyar.
:::

::: solution exr:jul-misiurewicz
@exr:jul-orbit-i gereğince $0$'ın yörüngesi $2$. adımda $-1 + i$'ye ulaşır, sonra bu nokta ile $-i$ arasında gidip gelir. Bu çevrimin çarpanı $4(-1 + i)(-i) = 4(1 + i)$'dir. Modülü $4\sqrt2 = 5.657$ olduğundan çevrim iter. $f_i$'nin çeken bir çevrimi olsaydı @rem:jul-one-cycle gereğince $0$'ın yörüngesi ona yakınsardı. Oysa $0$'ın yörüngesi iten bir çevrimde kalır.
:::

::: solution exr:jul-escape-sharp
1. $\varphi(s) = s^2 - s - |c|$ olsun. Bu fonksiyon $s > r_0$ için pozitif ve artandır. $|z| > r_0$ ise $|f(z)| - |z| \ge |z|^2 - |c| - |z| = \varphi(|z|) > 0$ olur. Tümevarımla modüller her adımda en az $\varphi(|z|)$ kadar artar, dolayısıyla $\infty$'a ıraksar.
2. $|c| \le 2$ ise $r_0 \le \frac12 + \frac32 = 2$ olur ve eşitlik yalnızca $|c| = 2$ için geçerlidir. $|c| > 2$ ise $r_0 < |c|$ koşulu $\frac14 + |c| < (|c| - \frac12)^2$ ile, yani $|c| > 2$ ile denktir.
3. $c = -|c|$ için $r_0$ gerçek bir sabit noktadır, çünkü $r_0^2 - r_0 = |c|$. Dolayısıyla $r_0 \in K_c$.
4. $c = i$ için $r_0 = \frac12 + \sqrt{5/4} = (1 + \sqrt5)/2$, yaklaşık $1.618$, yani $R = 2$'nin epey içindedir.
:::

::: solution exr:jul-chebyshev-cycles
$z = 2\cos t$ ve $t \in [0, \pi]$ ile $f^n(z) = z$ olması $2^n t \equiv \pm t \pmod{2\pi}$ demektir. Dolayısıyla $t = 2\pi k/(2^n - 1)$ ya da $t = 2\pi k/(2^n + 1)$. $[0, \pi]$ içinde birinci türden $2^{n-1}$, ikinci türden $2^{n-1} + 1$ değer vardır ve yalnızca $t = 0$ her iki türdendir. Böylece $2^n$ nokta vardır. Bunlar, derecesi $2^n$ olan $f^n(z) - z$ polinomunun bütün kökleridir. $f^n(2\cos t) = 2\cos(2^n t)$ ifadesinin türevi, $\sin t \ne 0$ iken $(f^n)'(z) = 2^n \sin(2^n t)/\sin t = \pm 2^n$ verir. $z = -2$ noktası periyodik değildir ve $z = 2$'de türev $4^n$'dir. Dolayısıyla her çevrim iter ve $2\pi k/(2^n - 1)$ açıları $[0, \pi]$ içinde yoğundur.
:::

::: solution exr:jul-circle-two
$|c| = 2$ olsun, yani $R = 2$. O zaman $|f^2(0)| = |c|\,|c + 1| = 2|c + 1|$ ve $|c + 1| \ge |c| - 1 = 1$ olur. Eşitlik yalnızca $c$ negatif bir gerçek sayı olduğunda, yani $c = -2$ iken geçerlidir. $c \ne -2$ için $|f^2(0)| > 2$ ve @thm:jul-mandelbrot-disc gereğince $c \notin M$. $c = -2$ için $0, -2, 2, 2, \ldots$ yörüngesi sınırlıdır.
:::

::: solution exr:jul-cantor-extend
$r^2 - r \ge |c|$ koşulunu sağlayan en küçük $r$ değeri $r_* = \frac12 + \sqrt{\frac14 + |c|}$'dir. $r_* < |c| - \frac14$ koşulu $\frac14 + |c| < (|c| - \frac34)^2$ ile, yani $|c|^2 - \frac52 |c| + \frac{5}{16} > 0$ ile denktir ve bu $|c| > (5 + 2\sqrt5)/4$ için geçerlidir. $[r_*, |c| - \frac14)$ aralığından herhangi bir $r$ alın. İspatın 1. adımı yalnızca $r^2 - r \ge |c|$ koşulunu, 2. adımı yalnızca $r < |c|$ koşulunu kullandı ve 4. adım $\kappa = 1/(2\sqrt{|c| - r}) < 1$ verir, dolayısıyla 5'ten 7'ye kadar olan adımlar geçerlidir. $|c| = 2.5$ için $r_* = 2.1583$ olur ve $r = 2.2$ için $r^2 - r = 2.64 \ge 2.5$ ve $\kappa = 1/(2\sqrt{0.3}) = 0.9129$.
:::

::: solution exr:jul-area-compute
Go paketi şunu verir:

| $h$ | $n_{\max} = 100$ | $10^3$ | $10^4$ | $10^4$'te sınır |
|---|---|---|---|---|
| $0.01$ | $1.54580$ | $1.51120$ | $1.50660$ | $0.17820$ |
| $0.005$ | $1.54630$ | $1.51130$ | $1.50790$ | $0.11005$ |
| $0.0025$ | $1.54670$ | $1.51032$ | $1.50683$ | $0.06506$ |

$n_{\max}$ adımla testi geçen bir hücre, @pit:jul-slow içindeki gibi daha çok adımla testi geçemeyebilir, bu yüzden sayılar düşer. Sınır terimi, $\partial M$ tarafından kesilen hücreleri ölçer ve bu $n_{\max}$'a değil $h$'ye bağlıdır. $h$ ile orantılı olsaydı $h = 0.0025 \cdot 0.065^{-1} \cdot 0.01 = 0.00038$ yeterdi. $h$ her yarıya indiğinde ölçülen $0.62$ ve $0.59$ oranları $\frac12$'den büyüktür, dolayısıyla daha küçük bir $h$ gerekir.
:::

::: solution exr:jul-two-methods-compute
Kaçış zamanı, her hücreyi test ettiği için ızgaranın bütün sınır hücrelerine ulaşır ama $J_c$ yakınındaki bir hücreyi, onun bir noktasını taşıyan bir hücreden ayıramaz. Ters yineleme her noktayı yuvarlama hatası farkıyla tam olarak $J_c$ üzerine koyar ama sınır hücrelerindeki payı nokta sayısıyla yavaş büyür, @fig:jul-inverse resmini çizen programın kontrol ettiği gibi. Hem $c = -1$ hem de tavşan için, $K_c$ parçalarının buluştuğu dar yerlere en son ulaşır: iki ya da üç parçanın değdiği $\alpha$ sabit noktası ve onun ters görüntüleri. $c = -1$ için bu $\alpha = (1 - \sqrt5)/2$'dir.
:::

::: solution exr:jul-lean
```lean
import Mathlib.Analysis.Complex.Norm
import Mathlib.Dynamics.FixedPoints.Basic

open Function

/-- The map `z ↦ z ^ 2 - 2` on `ℂ`. -/
def g (z : ℂ) : ℂ := z ^ 2 - 2

theorem fixed_two : IsFixedPt g 2 := by
  unfold IsFixedPt g
  norm_num

theorem orbit_bounded (n : ℕ) : ‖g^[n] 0‖ ≤ 2 := by
  rcases n with _ | _ | n
  · simp
  · show ‖g 0‖ ≤ 2
    norm_num [g]
  · show ‖g^[n + 2] 0‖ ≤ 2
    rw [iterate_add_apply]
    have h2 : g^[2] 0 = 2 := by
      show g (g 0) = 2
      norm_num [g]
    have h3 : g^[n] 2 = 2 := fixed_two.iterate n
    rw [h2, h3]
    norm_num
```
Yörünge $0, -2, 2, 2, \ldots$'dir. İki adımdan sonra sabit noktada durur ve `IsFixedPt.iterate` onu orada tutar. Dosya, el kitabının Mathlib sürümüyle derlenir.
:::

::: solution exr:jul-dense-cycles
1. $h_n(z) = 0$ demek $f^n(z) = g_1(z)$ demektir, $h_n(z) = 1$ demek ise $f^n(z) = g_2(z)$ demektir.
2. $h_n$ fonksiyonları $U$ üzerinde holomorftur ve $0$ ile $1$ değerlerini almaz, dolayısıyla normal bir aile oluşturur. $f^n = g_1 + (g_2 - g_1) h_n$ ve $g_2 - g_1$ hiç $0$ olmadığından, $f^n$ dizisinin bir alt dizisi bir fonksiyona ya da $\infty$'a yerel düzgün yakınsar. Dolayısıyla $U \subseteq F_c$ olur ve bu, $U \cap J_c \ne \emptyset$ ile ve @prop:jul-fatou ile çelişir.
3. Demek ki bir $z \in U$ ve $n \ge 1$ için $f^n(z) = g_i(z)$ olur ve o zaman $f^{n+1}(z) = f(g_i(z)) = z$. $J_c$ ile kesişen her açık küme, $J_c$ ile kesişen ve $c$'yi içermeyen daha küçük bir disk içerir, çünkü $J_c$'nin yalıtılmış noktası yoktur (olgu 1). Dolayısıyla periyodik noktalar $J_c$'nin her noktasına istenildiği kadar yaklaşır. Çeken çevrimler için @rem:jul-one-cycle gereğince, nötr çevrimler için de Fatou'nun ek bir argümanı gereğince [@milnor2006] yalnızca sonlu sayıda çevrim iten değildir. Dolayısıyla iten çevrimler de yoğundur.
:::

::: solution exr:jul-full
1. $P(c_0 + u) = \sum_k a_k u^k$ yazın. @lem:jul-coefficient ispatındaki gibi, $P(c_0 + re^{it})$'nin $t$ üzerinden ortalaması $a_0 = P(c_0)$'dır ve $|P(c_0 + re^{it})|^2$'nin ortalaması $\sum_k |a_k|^2 r^{2k}$'dır. $|P|$, $\overline{W}$ üzerindeki en büyük değeri $m$'yi bir $c_0 \in W$ noktasında alsaydı, küçük $r$ için $\sum_k |a_k|^2 r^{2k} \le m^2 = |a_0|^2$ olurdu, dolayısıyla $k \ge 1$ için $a_k = 0$ olurdu. O zaman $P$ sabittir ve $m$ değerini $\partial W$ üzerinde de alır.
2. $M$ kapalı olduğundan $W$ açıktır ve $\partial W \subseteq M$. $M$ üzerinde @thm:jul-mandelbrot-disc gereğince $|P_n| \le 2$ olur. Dolayısıyla bütün $n$ için $W$ üzerinde $|P_n| \le 2$ ve aynı teorem gereğince $W \subseteq M$. Bu, $W \cap M = \emptyset$ ile çelişir.
:::
