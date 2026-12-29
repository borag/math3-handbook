---
title: Alıştırmalar
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/exercises.md
source_hash: "443afc53"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:sdpt-sine {level=1}
$x \to \infty$ iken $\int_0^{\pi/2} e^{-x \sin t} \, dt$'nin açılımının ilk üç terimini bulun. Onları, integralin $0.1011264$ olduğu $x = 10$'da test edin.
:::

::: exercise exr:sdpt-beta {level=1}
@eq:sdpt-peak içindeki $I_n$ integrali için şunu gösterin:
$$ I_n = \sqrt{\frac\pi n} \, \Big( 1 - \frac{3}{8n} + O \Big( \frac{1}{n^2} \Big) \Big) . $$
@sec:sdpt-opening kısmındaki tabloyla karşılaştırın.
:::

::: exercise exr:sdpt-reciprocal {level=1}
1. $x \to \infty$ iken $\int_0^\infty e^{-x(t + 1/t)} \, dt$'nin baş terimini ve ilk düzeltmesini bulun.
2. $x = 10$'da integral $1.176612 \cdot 10^{-9}$'dur. Düzeltmeyle ve düzeltmesiz bağıl hatalar ne kadar büyüktür?
:::

::: exercise exr:sdpt-directions {level=1}
$f(z) = z - \frac{z^3}3$ olsun.

1. Eyer noktalarını, değerlerini ve en dik iniş yönlerini bulun.
2. Bir en dik iniş yolu, 1 eyer noktasından sola doğru ayrılır. Nerede biter?
3. $-1$'den çıkan en dik iniş yollarını bulun. Sonsuzda hangi sektörlerde biterler?
:::

::: exercise exr:sdpt-gamma-forms {level=2}
1. Euler integralinde $t = xe^w$ koyun ve $x > 0$ için şunu gösterin:
$$ \Gamma(x + 1) = x^{x+1} \int_{-\infty}^\infty e^w e^{-x(e^w - w)} \, dw , \qquad \Gamma(x) = x^x \int_{-\infty}^\infty e^{-x(e^w - w)} \, dw . $$
2. İki integral için de @eq:sdpt-correction içindeki $A$ sayısını hesaplayın. Onu $\Gamma(x) = x^x \int_0^\infty \frac1s \, e^{-x(s - \ln s)} \, ds$ için de hesaplayın.
3. Üç sayının neden uyuştuğunu açıklayın.
:::

::: exercise exr:sdpt-wallis {level=2}
$W_n = \int_0^{\pi/2} \sin^n \theta \, d\theta$ olsun.

1. $W_n = \sqrt{\frac{\pi}{2n}} \, \big( 1 - \frac{1}{4n} + O(n^{-2}) \big)$ olduğunu gösterin.
2. Bunu $W_n W_{n-1} = \frac{\pi}{2n}$ kesin formülüyle karşılaştırın.
:::

::: exercise exr:sdpt-fresnel-tail {level=2}
1. $x > 0$ için şunu gösterin:
$$ \int_x^\infty e^{it^2} \, dt = \frac{i}{2x} \, e^{ix^2} + R , \qquad |R| \le \frac{1}{2x^3} . $$
2. $\int_0^5 \cos(t^2) \, dt$'yi bu yolla hesaplayın ve hatayı sınırla karşılaştırın. Değer $0.6114667$'dir.
:::

::: exercise exr:sdpt-cubic-phase {level=2}
$x \to +\infty$ iken $\int_0^1 e^{ixt^3} \, dt = \Gamma \big( \frac43 \big) \, e^{i\pi/6} \, x^{-1/3} + O \big( \frac1x \big)$ olduğunu gösterin. ($[0, \infty)$ yarı doğrusunu bir açıyla döndürün.)
:::

::: exercise exr:sdpt-middle-trinomial {level=2}
$T_n$, $(1 + z + z^2)^n$'de $z^n$'nin katsayısı olsun.

1. $T_n = \frac{1}{2\pi} \int_{-\pi}^\pi (1 + 2 \cos\theta)^n \, d\theta$ olduğunu gösterin.
2. $T_n = \frac{3^{n + 1/2}}{2\sqrt{\pi n}} \, \big( 1 - \frac{3}{16n} + O(n^{-2}) \big)$ olduğunu gösterin. $n$ tek sayı ise integrand iki işareti de alır. Bu neden bir sorun değildir?
:::

::: exercise exr:sdpt-legendre-large {level=2}
$a > 0$ olsun. $n \to \infty$ iken şunu göstermek için @eq:sdpt-legendre-integral eşitliğini kullanın:
$$ P_n(\cosh a) \sim \frac{e^{(n + 1/2) a}}{\sqrt{2\pi n \sinh a}} . $$
:::

::: exercise exr:sdpt-constant-phase {level=2}
$f$, bir $D$ bölgesinde $f' \ne 0$ ile holomorf olsun ve $\gamma$, $D$'de $|\gamma'(s)| = 1$ olan pürüzsüz bir yol olsun.

1. $\frac{d}{ds} \operatorname{Re} f(\gamma(s)) \ge -|f'(\gamma(s))|$ olduğunu gösterin. Hangi $\gamma'(s)$ için eşitlik vardır?
2. Bütün $s$'ler için eşitlik olsun. $\operatorname{Im} f$'nin $\gamma$ üzerinde sabit olduğunu gösterin.
3. $\operatorname{Im} f$, $\gamma$ üzerinde sabit olsun. $\operatorname{Re} f$'nin olabildiğince hızlı azaldığını ya da olabildiğince hızlı arttığını gösterin.
:::

::: exercise exr:sdpt-square {level=2}
$x > 0$ için $Q(x) = \int_0^1 \int_0^1 e^{-x(s + t + st)} \, ds \, dt$ olsun.

1. @thm:sdpt-laplace-many neden uygulanamaz?
2. @sec:asxp-opening kısmındaki $S(y) = \int_0^\infty \frac{e^{-u}}{1 + yu} \, du$ fonksiyonuyla $\big| Q(x) - \frac{1}{x^2} \, S \big( \frac1x \big) \big| \le \frac{e^{-x}}{x^2}$ olduğunu gösterin.
3. $x \to \infty$ iken $Q(x)$'in açılımını bulun.
:::

::: exercise exr:sdpt-airy-fourier {level=2}
$x > 0$ olsun ve $a$ gerçek olsun.

1. Has olmayan bir integral olarak $\int_{-\infty}^\infty e^{ix(t^3/3 + at)} \, dt = 2\pi \, x^{-1/3} \, \mathrm{Ai}(a \, x^{2/3})$ olduğunu gösterin.
2. $a = -1$ alın. İki durağan nokta için de $g = 1$ ile @eq:sdpt-stationary terimlerini toplayın ve toplamı @eq:sdpt-airy-minus ile karşılaştırın.
:::

::: exercise exr:sdpt-moving-minimum {level=3}
$x > 0$ için $G(x) = \int_0^\infty e^{-t - x/\sqrt t} \, dt$ olsun.

1. $e^{-t}$ çarpanı $x$ içermez. $\varphi(t) = \frac{1}{\sqrt t}$ ve $g(t) = e^{-t}$ ile Laplace yönteminin hiçbir şey vermediğini gösterin. İntegrand nerede en büyüktür?
2. İyi bir $k$ için $t = x^k s$ olan bir $s$ değişkeni seçin ve $t_0 = (x/2)^{2/3}$ ile, $x \to \infty$ iken şunu gösterin:
$$ G(x) = 2 \sqrt{\frac{\pi t_0}{3}} \; e^{-3t_0} \Big( 1 + \frac{5}{36 \, t_0} + O \Big( \frac{1}{t_0^2} \Big) \Big) . $$
:::

::: exercise exr:sdpt-airy-zeros {level=3}
$x > 0$ için $\zeta = \frac23 x^{3/2}$ ve $W(\zeta) = \sqrt\pi \, x^{1/4} \, \mathrm{Ai}(-x)$ olsun. $j \ge 0$ için $\zeta_j = \frac\pi4 + j\pi$ olsun.

1. $\mathrm{Ai}$'nin $\ge -1$ olan gerçek sıfırının olmadığını ve $0 < \zeta \le \zeta_0$ için $W(\zeta) > 0$ olduğunu gösterin.
2. $W$'nin $\zeta_j$'deki işaretinin $(-1)^j$ olduğunu gösterin.
3. $W'' = -\big( 1 + \frac{5}{36 \zeta^2} \big) W$ olduğunu gösterin. $W$'yi bir sinüsle karşılaştırın ve $W$'nin $(\zeta_0, \infty)$ içindeki herhangi iki sıfırının uzaklığının en az $\frac{9\pi}{10}$ olduğunu gösterin.
4. $\mathrm{Ai}$'nin sonsuz sayıda $0 > a_1 > a_2 > \cdots$ gerçek sıfırı olduğunu, her $(\zeta_{k-1}, \zeta_k)$ aralığına bunlardan tam olarak birinin ait olduğunu ve şunun geçerli olduğunu çıkarın:
$$ a_k = - \Big( \frac{3\pi (4k - 1)}{8} \Big)^{2/3} \Big( 1 + O \Big( \frac{1}{k^2} \Big) \Big) \qquad (k \to \infty) . $$
:::

::: exercise exr:sdpt-debye-oscillating {level=3}
$0 < \beta < \frac\pi2$ sabit olsun. Tam sayılar üzerinden $n \to \infty$ iken şunu gösterin:
$$ J_n \Big( \frac{n}{\cos\beta} \Big) = \sqrt{\frac{2}{\pi n \tan\beta}} \; \Big( \cos \big( n(\tan\beta - \beta) - \tfrac\pi4 \big) + O \Big( \frac1n \Big) \Big) . $$
($-\pi \le v \le \pi$ ve küçük bir $\delta > 0$ ile $w = \delta \, (|v| - \beta) + iv$ yolunu deneyin.)
:::

::: exercise exr:sdpt-coefficient-bound {level=3}
@thm:sdpt-laplace içinde $\mu \ge 1$ olsun ve $p(\tau) = \sum p_n \tau^n$ ile $q(\tau) = \sum q_n \tau^n$, $|\tau| \le r$ için yakınsasın; orada $|p(\tau) - p_0| \le \frac{p_0}2$ ve $|q(\tau)| \le M$ olsun.

1. Bütün $n$'ler için $|c_n| \le \frac M\mu \, r^{-n} \big( \frac{2}{p_0} \big)^{(n+\alpha)/\mu}$ olduğunu gösterin.
2. Bu, @eq:sdpt-laplace içindeki $n$ numaralı terim için bir sınır verir. $\frac{n + \alpha}{\mu} \le \frac12 \, p_0 \, r^\mu x$ olduğu sürece sınırların azaldığını gösterin. Demek ki yararlı terimlerin sayısı en az $x$ gibi büyür.
:::

::: exercise exr:sdpt-transition {level=4 source=olver2026}
$a$ gerçek olsun ve $n$ pozitif bir tam sayı olsun.

1. Her sınırlı aralıktaki $a$'lar için düzgün olarak şunu gösterin:
$$ \Big( \frac n2 \Big)^{1/3} J_n \big( n + a n^{1/3} \big) \to \mathrm{Ai} \big( {-2^{1/3}} a \big) \qquad (n \to \infty) . $$
2. $j_n$, $J_n$'nin en küçük pozitif sıfırı ve $a_1 = -2.338107$, $\mathrm{Ai}$'nin en büyük sıfırı olsun. $(0, n]$ üzerinde $J_n > 0$ olduğunu ve $j_n = n + 2^{-1/3} |a_1| \, n^{1/3} + o(n^{1/3})$ olduğunu gösterin. Bunu $j_{100} = 108.8362$ ile test edin.
:::

::: exercise exr:sdpt-airy-program {level=2 compute=true}
1. Karmaşık $x$ ile @eq:sdpt-airy-rule için bir program yazın. $\mathrm{Ai}(2 + i)$'yi $N = 5$, $10$ ve $20$ ile ve iyi $h$ adımlarıyla hesaplayın.
2. Doğruluğu bir tablo olmadan nasıl görebilirsiniz?
3. @thm:sdpt-airy içindeki baş terimle ve iki terimin toplamıyla karşılaştırın.
:::

::: exercise exr:sdpt-lean {level=2 lean=true}
@eq:sdpt-peak içindeki $I_n$ integrali ve $n \ge 1$ için kısmi integrasyon $(2n + 1) \, I_n = 2n \, I_{n-1}$ verir. Bunu Lean'de şu biçimde ispatlayın:
$$ (2n + 3) \int_{-1}^1 (1 - t^2)^{n+1} \, dt = (2n + 2) \int_{-1}^1 (1 - t^2)^n \, dt \qquad (n \ge 0) . $$
$t \, (1 - t^2)^{n+1}$'in türevini ve `intervalIntegral.integral_eq_sub_of_hasDerivAt`'ı kullanın.
:::

## Konuşalım

- Büyük bir $x$ için $\int g \, e^{-x\varphi}$ integrali, bir noktadaki yalnızca birkaç türevi bilir. Bu, ters problem için, yani $\varphi$ ve $g$'yi integralden bulmak için ne söyler?
- Göz için en iyi yol bir en dik iniş yoludur. Onun yerine ne zaman bir çokgen ya da bir çember alırdınız?
- Fizikte $\int e^{iS/\hbar}$, bir parçacığın bütün yolları üzerinde bir toplamdır ve $S$ eylemdir. $\hbar$ küçük olduğunda hangi yollar kalır? Bu bölüm bunun hakkında neyi ispatlar ve neyi ispatlamaz?
