---
title: Çözümler
source: content/N5-complex-analysis/11-entire/solutions.md
source_hash: "7991c298"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ent-products
1. Birincisi @thm:ent-product-convergence gereğince yakınsar. İkincisinde $P_N = \prod_{n \le N} \frac{n}{n + 1} = \frac{1}{N + 1} \to 0$ olur ve hiçbir çarpan $0$ değildir, bu yüzden ıraksar.
2. $|z| \le r$ üzerinde $\sum r/n^2 < \infty$ olduğundan @thm:ent-product-holomorphic uygulanır. Sıfırlar $-n^2$ noktalarıdır ve hepsi basittir.
3. @eq:ent-log-derivative gereğince, tam sayıların dışında $\frac{F'}{F}(z) = \sum_{n \ge 1} \frac{2z}{z^2 - n^2}$ olur.
:::

::: answer chk:ent-sine
1. $\sin \pi i = i \sinh \pi$ olduğundan çarpım $\frac{\sinh \pi}{\pi} \approx 3.676$ olur.
2. $z$ yerine $z/\pi$ yazın: $\sin z = z \prod_{n \ge 1} (1 - \frac{z^2}{n^2 \pi^2})$. $z = 3\pi$ için $n = 3$ olan çarpan $0$ olur.
3. Bağıl hata yaklaşık $x^2/N = 12.25/N$ kadardır, bu yüzden $N \approx 12\,250$ olur.
:::

::: answer chk:ent-weierstrass
1. Burada $E_1(w) = (1 - w) e^{w} = 1 - \frac{w^2}{2} - \frac{w^3}{3} - \cdots$ ve $E_2(w) = (1 - w) e^{w + w^2/2}$ olur.
2. $\frac{2(p + 1)}{3} > 1$ olmalıdır, bu yüzden $p = 1$ olur.
3. Burada $m = 0$ ve çarpım boştur, bu yüzden bir $g$ tam fonksiyonu için $f = e^{g}$ olur.
:::

::: answer chk:ent-mittag-leffler
1. $\sum_{n \ge 1} \frac{1}{(z - n)^2}$ toplamı işe yarar. Kutupların dışında $\sum 1/n^2$ ile karşılaştırılarak yerel düzgün yakınsar.
2. $|z| \le r$ ve $n \ge 2r$ için $|\frac{1}{z - n}| \ge \frac{2}{3n}$ olur ve $\sum \frac{1}{n}$ ıraksar. Kareler en çok $\frac{4}{n^2}$ kadardır.
3. $\tan z = \frac{\sin z}{\cos z}$ yazın. Kutuplar, $\cos z$ fonksiyonunun basit sıfırları olan $(k + \frac{1}{2})\pi$, $k \in \mathbb{Z}$ noktalarıdır.
:::

::: answer chk:ent-jensen
1. Sol taraf $\log |a| + \log \frac{r}{|a|} = \log r$ olur. Çember üzerinde $|z - a| = \frac{1}{r} |r^2 - \bar a z|$ olur ve harmonik $\log |r^2 - \bar a z|$ fonksiyonunun ortalaması $2 \log r$ olur. Bu yüzden sağ taraf $\log r$ olur.
2. $n$ artan olduğundan, @eq:ent-jensen-counting gereğince $n(r) \le \int_r^{er} \frac{n(t)}{t} \, dt \le \log M(er) - \log |f(0)| \le er$ olur.
3. $g$ fonksiyonunun $D(0, R)$ üzerinde sıfırsız olacağı biçimde $R > r$ seçilmesinde: böylece $\log |g|$ kapalı diskin yakınında harmonik olur.
:::

::: answer chk:ent-order
1. Mertebeler $1$, $2$ ve $2$'dir. $\sin(z^2)$ için $M(r) \le e^{r^2}$ olur ve $z = re^{i\pi/4}$ noktasında modül $\sinh r^2$ olur.
2. Üsler $\frac{1}{2}$, $3$ ve $0$'dır.
3. @prop:ent-zero-count ispatındaki gibi, $n(r) \log 2 \le \log M(2r) - \log |f(0)| \le 4r^2$ olur.
:::

::: answer chk:ent-hadamard
1. Burada $m = 0$ ve $p = 1$ olur, $\pm a$ için çarpanların çarpımı $1 - z^2/a^2$ olur. Sinüste olduğu gibi $g = 0$ olur, bu yüzden $\cos \pi z = \prod_{k \ge 1} \big( 1 - \frac{4z^2}{(2k - 1)^2} \big)$ olur.
2. O zaman $\deg g \le 1$ olmak üzere $f = e^{g}$ olur, bunun mertebesi $0$ ya da $1$'dir (@exr:ent-noninteger-proof).
3. $a \ne 0$ olmak üzere $f(z) = e^{az}$ olur.
:::

::: answer chk:ent-blaschke
1. Burada $B(z) = e^{i\theta} z \frac{z - 1/2}{1 - z/2}$ ve $B'(0) = -\frac{1}{2} e^{i\theta} > 0$ olur, bu yüzden $B(z) = z \frac{1/2 - z}{1 - z/2}$ olur.
2. $B$ dönüşümü bir $R > 1$ için $|z| \le R$ üzerinde düzgün süreklidir ve çember üzerinde $|B| = 1$ olur.
3. Evet, çünkü $\sum 2^{-n} = 1 < \infty$: bu sıfırlara sahip @eq:ent-blaschke-infinite Blaschke çarpımı.
:::

## Alıştırmalar

::: solution exr:ent-products-converge
1. $\frac{n^3 - 1}{n^3 + 1} = \frac{n - 1}{n + 1} \cdot \frac{n^2 + n + 1}{n^2 - n + 1}$ yazın. $n^2 + n + 1 = (n + 1)^2 - (n + 1) + 1$ olduğundan ikinci kesirlerin çarpımı teleskopik olarak sadeleşir:
$$ \prod_{n=2}^{N} \frac{n - 1}{n + 1} = \frac{1 \cdot 2}{N(N + 1)} , \qquad \prod_{n=2}^{N} \frac{n^2 + n + 1}{n^2 - n + 1} = \frac{N^2 + N + 1}{3} . $$
İkisinin çarpımı $\frac{2}{3}$'e yakınsar.
2. $|1 + i/n| = (1 + 1/n^2)^{1/2}$ modüllerinin çarpımı yakınsaktır. $\arctan(1/n) \ge \frac{1}{2n}$ olduğundan $\arctan(1/n)$ argümanlarının toplamı $\infty$ olur. Bu yüzden kısmi çarpımların modülleri $1$ ile $\sqrt{\sinh(\pi)/\pi}$ arasındadır ve kısmi çarpımlar $0$ etrafında durmadan döner. Çarpım ıraksar.
3. $n = 2k$ ve $2k + 1$ için iki çarpanın çarpımı $1 + \frac{1}{\sqrt{2k}} - \frac{1}{\sqrt{2k + 1}} - \frac{1}{\sqrt{2k(2k + 1)}} = 1 - \frac{1}{2k} + O(k^{-3/2})$ olur. Bu sayılar büyük $k$ için $(0, 1)$ içindedir ve $\frac{1}{2k}$ toplamı ıraksar. Bu yüzden kısmi çarpımlar $0$'a yakınsar ve çarpım ıraksar.
:::

::: solution exr:ent-zeros-order
1. Sıfırlar $2\pi i k$, $k \in \mathbb{Z}$ noktalarıdır, hepsi basittir, çünkü türev $e^{z}$ sıfır değildir. Mertebe $1$'dir ve $\lambda = 1$ olur.
2. $\sin w$ fonksiyonu $w = k\pi$ noktalarında sıfırlanır. Bu yüzden $\sin(z^2)$ fonksiyonunun $0$'da mertebesi $2$ olan bir sıfırı vardır ve $k \ge 1$ için $\pm \sqrt{k\pi}$ ve $\pm i \sqrt{k\pi}$ noktalarında basit sıfırları vardır. Mertebe $2$'dir (@sec:ent-order). $\sum_k 4 (k\pi)^{-s/2}$ toplamı ancak ve ancak $s > 2$ ise yakınsar, bu yüzden $\lambda = 2$ olur.
3. $\cosh \sqrt{z} = \cos(i\sqrt{z})$ fonksiyonu $i \sqrt{z} = \pm(k - \frac{1}{2})\pi$ olduğunda, yani $z = -((k - \frac{1}{2})\pi)^2$ noktalarında sıfırlanır. Sıfırlar basittir, mertebe $\cos \sqrt{z}$ için olduğu gibi $\frac{1}{2}$'dir ve $\lambda = \frac{1}{2}$ olur.
4. Sıfırlar basit olan $2^n$ noktalarıdır ve $\lambda = 0$ olur. $|z| = r$ üzerinde $|1 - z/2^n| \le 1 + r/2^n$ olur. $2^n \le r$ olan $n$ değerleri için, bunlar en çok $\log_2 r + 1$ tanedir, $\log(1 + r/2^n) \le \log 2r$ olur. Diğer $n$ değerleri için $\log(1 + r/2^n) \le r/2^n$ olur ve bunların toplamı en çok $2$'dir. Bu yüzden $\log M(r) \le (\log_2 r + 1) \log 2r + 2 \le C (\log r)^2$ olur ve mertebe $0$'dır.
:::

::: solution exr:ent-jensen-polynomial
Burada $p = (z - 1)(z - 2)$ ve $p(0) = 2$ olur. $r = \frac{3}{2}$ için @eq:ent-jensen eşitliğinin sol tarafı $\log 2 + \log \frac{3}{2} = \log 3$ olur. Sağ taraf, $\log |z - 1|$ ortalaması ile $\log |z - 2|$ ortalamasının toplamıdır ve $\log \frac{3}{2} + \log 2 = \log 3$ olur. $r = 3$ için iki sıfır da içeridedir ve iki taraf $\log 2 + \log 3 + \log \frac{3}{2} = \log 9$ ve $\log 3 + \log 3 = \log 9$ olur.

Genel olgu: $|a| > r$ için $z - a$ fonksiyonunun kapalı diskte sıfırı yoktur ve @eq:ent-jensen ortalama olarak $\log |a|$ verir. $0 < |a| < r$ için $\log |a| + \log \frac{r}{|a|} = \log r$ verir. $a = 0$ için çember üzerinde $\log |z| = \log r$ olur.
:::

::: solution exr:ent-dyadic
Çarpım, $\sum |z|^{2^n} < \infty$ olduğundan $\mathbb{D}$ üzerinde yakınsar. Tümevarımla $(1 - z) \prod_{n = 0}^{N - 1} (1 + z^{2^n}) = 1 - z^{2^N}$ olur: $1 - z^{2^{N}}$ ifadesini $1 + z^{2^{N}}$ ile çarpın. $N \to \infty$ iken $z^{2^N} \to 0$ olur. Kısmi çarpımı açmak, $n < N$ için farklı $2^n$ kuvvetlerinin toplamı olan $k$ değerleri üzerinden $\sum z^{k}$ verir. Formül, her $k \ge 0$ sayısının tek bir biçimde böyle bir toplam olduğunu söyler: her tam sayının tek bir ikili açılımı vardır.
:::

::: solution exr:ent-cos-product
1. $2z$ ile @eq:ent-sine-product uygulanırsa $\sin 2\pi z = 2\pi z \prod_{m \ge 1} (1 - 4z^2/m^2)$ olur. $m = 2N$ değerine kadar kısmi çarpımı alın ve bunu, $1 - z^2/k^2$ çarpanlarını veren çift $m = 2k$ değerlerine ve tek $m = 2k - 1$ değerlerine göre ikiye ayırın. $N \to \infty$ iken $m$ çift olan çarpanların çarpımı $\frac{\sin \pi z}{\pi z}$ değerine yakınsar. Bu yüzden tam sayı olmayan $z$ için $m$ tek olan çarpanların çarpımı $\frac{\sin 2\pi z}{2 \sin \pi z} = \cos \pi z$ değerine yakınsar. Tam sayılarda, @thm:ent-product-holomorphic gereğince, iki taraf da süreklidir.
2. Sağ taraftaki $z^2$ katsayısı $-4 \sum_k \frac{1}{(2k - 1)^2}$ olur, @sec:ent-sine içindeki sinüs için olduğu gibi. Sol tarafta bu katsayı $-\frac{\pi^2}{2}$ olur. Bu yüzden toplam $\frac{\pi^2}{8}$ olur.
3. @eq:ent-log-derivative gereğince $-\pi \tan \pi z = \sum_k \frac{-8z/(2k - 1)^2}{1 - 4z^2/(2k - 1)^2}$ olur. Bu yüzden $\pi \tan \pi z = \sum_{k \ge 1} \frac{8z}{(2k - 1)^2 - 4z^2}$ olur.
:::

::: solution exr:ent-order-sum-product
1. $\lambda > \max(\rho_f, \rho_g)$ olsun ve $\rho_f, \rho_g < \mu < \lambda$ seçin. Büyük $r$ için $M_{fg}(r) \le M_f(r) M_g(r) \le e^{2r^{\mu}} \le e^{r^{\lambda}}$ ve $M_{f + g}(r) \le 2e^{r^{\mu}} \le e^{r^{\lambda}}$ olur.
2. $\rho_f > \rho_g$ olsun. O zaman $f = (f + g) + (-g)$ olur ve madde 1, $\rho_f \le \max(\rho_{f+g}, \rho_g)$ verir. $\rho_f > \rho_g$ olduğundan bu, $\rho_{f + g} \ge \rho_f$ demektir. Madde 1 ile birlikte $\rho_{f+g} = \rho_f$ olur.
3. $z$ merkezli $1$ yarıçaplı çember üzerinde Cauchy kestirimleri (@thm:cif-estimates) gereğince $|z| = r$ için $|f'(z)| \le M_f(r + 1)$ olur. $\mu < \lambda$ ve büyük $r$ için $e^{(r + 1)^{\mu}} \le e^{r^{\lambda}}$ olduğundan $f'$ fonksiyonunun mertebesi en çok $\rho_f$ olur. Tersine, $|f(z)| \le |f(0)| + r M_{f'}(r)$ olduğundan $f$ fonksiyonunun mertebesi en çok $\rho_{f'}$ olur.
4. $f = e^{z}$ ve $g = 1 - e^{z}$ alın. O zaman $f + g = 1$ fonksiyonunun mertebesi $0$'dır.
:::

::: solution exr:ent-blaschke-two
1. Burada $B(z) = e^{i\theta} \frac{(z - 1/2)(z + 1/2)}{(1 - z/2)(1 + z/2)} = e^{i\theta} \frac{z^2 - 1/4}{1 - z^2/4}$ olur. $0$'da değer $-\frac{1}{4} e^{i\theta}$ olur, bu yüzden $e^{i\theta} = -1$ ve $B(z) = \frac{1/4 - z^2}{1 - z^2/4}$ olur.
2. $B(z) = \varphi(z^2)$ olur, burada $\varphi(w) = \frac{1/4 - w}{1 - w/4} = -\varphi_{1/4}(w)$ diskin bir otomorfizmasıdır.
3. Türev $B'(z) = 2z \varphi'(z^2)$ olur ve $\varphi'$ fonksiyonunun sıfırı yoktur. Bu yüzden $B' = 0$ yalnızca $z = 0$ noktasında olur. $\mathbb{D}$ içindeki $\frac{1}{4}$'ten farklı her $w$ değeri $\pm z$ gibi iki noktada alınır, $w = \frac{1}{4}$ ise yalnızca $0$'da, çift katlı bir değer olarak alınır. Her iki durumda da mertebeyle birlikte sayım $2$'dir.
:::

::: solution exr:ent-sinh-product
1. @chk:ent-sine içindeki gibi, $\prod (1 + 1/n^2) = \frac{\sinh \pi}{\pi} \approx 3.676$ olur.
2. $z = ix$ ile, gerçek $x$ için $\sinh \pi x = \pi x \prod (1 + x^2/n^2)$ olur, $x > 0$ için çarpanlar pozitiftir. Logaritma alın ve terim terim türev alın, @eq:ent-log-derivative içindeki gibi: $\pi \coth \pi x = \frac{1}{x} + \sum_n \frac{2x}{n^2 + x^2}$. Böylece
$$ \sum_{n \ge 1} \frac{1}{n^2 + x^2} = \frac{\pi x \coth \pi x - 1}{2x^2} . $$
3. $\pi x \coth \pi x = 1 + \frac{\pi^2 x^2}{3} + O(x^4)$ olduğundan limit $\frac{\pi^2}{6} = \sum 1/n^2$ olur. Seri $x$'e göre düzgün yakınsar, bu yüzden limit terim terim alınabilir. Bu, @prop:res-basel için üçüncü bir ispat verir.
:::

::: solution exr:ent-gamma-preview
1. Çarpanlar $E_1(-z/n)$ olur. $\sum 1/n^2 < \infty$ olduğundan, $p_n = 1$ ile @thm:ent-weierstrass uygulanır. $\sum 1/n = \infty$ olduğundan cins $1$'dir. Sıfırlar $0$ ve $-n$ noktalarıdır, hepsi basittir.
2. $G(z) G(-z) = -z^2 \prod (1 + z/n)(1 - z/n) e^{-z/n} e^{z/n} = -z^2 \prod (1 - z^2/n^2) = -\frac{z \sin \pi z}{\pi}$ olur.
3. $G(z - 1)$ fonksiyonunun sıfırları $z - 1 \in \{0, -1, -2, \dots\}$ olan noktalardır, yani $1, 0, -1, \dots$, hepsi basit. $(z - 1) G(z)$ fonksiyonunun da aynı basit sıfırları vardır. Bu yüzden oranın kaldırılabilir tekil noktaları vardır ve sıfırı yoktur.
:::

::: solution exr:ent-compute-sine
1. $|P_N(z) - \sin \pi z|$ hataları şunlardır:

| $z$ | $N = 10$ | $N = 100$ | $N = 1000$ | $N = 10^4$ |
|---|---|---|---|---|
| $0.5$ | $0.0241$ | $0.00249$ | $2.50 \cdot 10^{-4}$ | $2.50 \cdot 10^{-5}$ |
| $2.5$ | $0.823$ | $0.0642$ | $0.00627$ | $6.25 \cdot 10^{-4}$ |
| $0.5 + i$ | $1.33$ | $0.144$ | $0.0145$ | $0.00145$ |

2. Burada $|\sin \pi z|$ değerleri $1$, $1$ ve $\cosh \pi = 11.59$ olur. Bu yüzden $N$ çarpı bağıl hata, $N = 10^4$ için $0.25$, $6.25$ ve $1.25$ olur, bunlar $|z|^2$ değerleridir.
3. $e^{-z^2/N}$ çarpanıyla, $N = 100$, $1000$ ve $10^4$ için hatalar $z = 0.5$ noktasında $1.24 \cdot 10^{-5}$, $1.25 \cdot 10^{-7}$ ve $1.25 \cdot 10^{-9}$, $z = 0.5 + i$ noktasında $7.2 \cdot 10^{-4}$, $7.2 \cdot 10^{-6}$ ve $7.2 \cdot 10^{-8}$ olur. Hatalar $N^{-1}$ yerine $N^{-2}$ gibi azalır. Nedeni $\sum_{n > N} n^{-2} = \frac{1}{N} - \frac{1}{2N^2} + O(N^{-3})$ olmasıdır.
:::

::: solution exr:ent-lean-euler
Birinci ifade Mathlib teoremidir. İkincisi için $\pi \cdot \frac{1}{2}$ ifadesini $\pi/2$ gerçek sayısı olarak yeniden yazın ve $\sin(\pi/2) = 1$ eşitliğini kullanın. Dosya, planda belirtilen Mathlib sürümüyle, `lake env lean` komutuyla kontrol edildi.

```lean
import Mathlib

open Filter Topology

/-- Euler's product for the sine, as Mathlib states it. -/
example (z : ℂ) :
    Tendsto (fun n : ℕ => Real.pi * z * ∏ j ∈ Finset.range n, (1 - z ^ 2 / ((j : ℂ) + 1) ^ 2))
      atTop (𝓝 (Complex.sin (Real.pi * z))) :=
  Complex.tendsto_euler_sin_prod z

/-- At z = 1/2 the partial products tend to sin (π/2) = 1. -/
example :
    Tendsto (fun n : ℕ => Real.pi * (1 / 2 : ℂ) *
        ∏ j ∈ Finset.range n, (1 - (1 / 2 : ℂ) ^ 2 / ((j : ℂ) + 1) ^ 2))
      atTop (𝓝 1) := by
  have h := Complex.tendsto_euler_sin_prod (1 / 2 : ℂ)
  have hs : Complex.sin (Real.pi * (1 / 2 : ℂ)) = 1 := by
    rw [show (Real.pi : ℂ) * (1 / 2 : ℂ) = (Real.pi / 2 : ℝ) by push_cast; ring]
    rw [← Complex.ofReal_sin, Real.sin_pi_div_two]
    simp
  rwa [hs] at h
```
:::

::: solution exr:ent-weierstrass-proof
1. $|z| \le r$ için $\sum_n (r/|a_n|)^{p + 1} = r^{p + 1} \sum_n |a_n|^{-(p + 1)} < \infty$ olur.
2. Her $k$ için büyük $n$ değerlerinde $(\log(n + 1))^{-k} \ge \frac{1}{n}$ olur, bu yüzden $r = 1$ için $\sum (r/\log(n + 1))^{k}$ ıraksar. $p_n = n - 1$ ile, $\log(n + 1) \ge 2r$ olduğunda terim $(r/\log(n + 1))^{n} \le 2^{-n}$ olur.
3. $\sqrt{n}$ noktasını listede tam $n$ kez yazın. O zaman listedeki $|a|^{-(p + 1)}$ değerlerinin toplamı $\sum_n n \cdot n^{-(p + 1)/2}$ olur, bu da $\frac{p + 1}{2} - 1 > 1$, yani $p \ge 4$ olduğunda yakınsar. Bu yüzden $\prod_{n \ge 1} E_4(z/\sqrt{n})^{n}$ böyle bir fonksiyondur.
:::

::: solution exr:ent-mittag-leffler-proof
1. $\max(|m|, |n|) = k$ olan noktalar bir karenin sınırı üzerindedir, bunlardan $8k$ tane vardır ve $k \le |\omega| \le \sqrt{2} k$ olur. Bu yüzden $\sum_{\omega \ne 0} |\omega|^{-s}$ toplamı $\sum_k 8k (\sqrt{2} k)^{-s}$ ile $\sum_k 8k \cdot k^{-s}$ arasındadır. İkisi de ancak ve ancak $s > 2$ ise yakınsar.
2. $|z| \le r$ ve $|\omega| \ge 2r$ için şu eşitsizlik geçerlidir:
$$ \Big| \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} \Big| = \frac{|z| \, |2\omega - z|}{|\omega|^2 |z - \omega|^2} \le \frac{r \cdot 3|\omega|}{|\omega|^2 \cdot |\omega|^2/4} = \frac{12 r}{|\omega|^3} . $$
$s = 3$ ile madde 1 ve M-testi sayesinde, @thm:ent-mittag-leffler ispatındaki gibi, sonlu sayıda terimden sonra seri $|z| \le r$ üzerinde düzgün yakınsar. $\omega$ kutbu için $q$ polinomu, $\frac{1}{(z - \omega)^2}$ fonksiyonunun $0$ noktasındaki ilk Taylor terimi olan $\frac{1}{\omega^2}$ sabitidir. Bu fonksiyon Bölüm 13'te inceleniyor.
3. Sabit $z$ ve büyük $|\omega|$ için $|z - \omega| \le 2|\omega|$ olur, bu yüzden $\frac{1}{|z - \omega|^2} \ge \frac{1}{4|\omega|^2}$ olur ve madde 1 gereğince $\sum |\omega|^{-2} = \infty$ olur.
:::

::: solution exr:ent-jensen-proof
1. $r < 1$ için $1 - z$ fonksiyonunun $\bar D(0, r)$ içinde sıfırı yoktur, bu yüzden @eq:ent-jensen, $\int_0^{2\pi} \log |1 - re^{it}| \, dt = 0$ verir. $\frac{1}{2} \le r \le 1$ için $|1 - re^{it}|^2 = (1 - r)^2 + 4r \sin^2 \frac{t}{2} \ge 2 \sin^2 \frac{t}{2}$ ve $|1 - re^{it}| \le 2$ olur. Bu yüzden $|\log |1 - re^{it}|| \le \log 2 + |\log(\sqrt{2} |\sin \frac{t}{2}|)|$ olur, bu integrallenebilir bir fonksiyondur. Baskın yakınsaklık teoremi gereğince $r = 1$ için integral $0$ olur.
2. $b_1, \dots, b_k$ çember üzerindeki sıfırlar olsun ve $f = g \prod_j (z - b_j)$ yazın. @eq:ent-jensen eşitliğini $g$ için uygulayın. Ölçeklenmiş hâliyle madde 1 gereğince, $\log |re^{it} - b_j|$ ortalaması $\log r = \log |b_j|$ olur. Bu yüzden $\sum_j \log |z - b_j|$ eklemek her iki tarafa $k \log r$ ekler ve $b_j$ sıfırları $\log(r/|b_j|) = 0$ terimlerini ekler.
3. $f(z) = c \prod_k (z - a_k)$ yazın. $\log |f|$ ortalaması, @exr:ent-jensen-polynomial içindeki olguyla, $\log |c| + \sum_k \log \max(r, |a_k|)$ olur ve madde 1 bunu $|a_k| = r$ durumuna genişletir. $\log |f(0)|$ değeri $\log |c| + \sum_k \log |a_k|$ olur. Fark $\sum_{|a_k| < r} \log \frac{r}{|a_k|}$ olur.
:::

::: solution exr:ent-noninteger-proof
1. $g(z) = c z^d + \cdots$ olsun, $c \ne 0$ ve $d \ge 1$. $|z| = r$ üzerinde $|P e^{g}| \le C r^k e^{|c| r^d + C r^{d-1}}$ olur, bu yüzden mertebe en çok $d$'dir. $c = |c| e^{i\alpha}$ yazın ve $z = re^{-i\alpha/d}$ alın. O zaman $\operatorname{Re} g(z) \ge |c| r^d - C r^{d - 1}$ ve büyük $r$ için $|P(z)| \ge \delta > 0$ olur. Bu yüzden $M(r) \ge \delta e^{|c| r^d/2}$ olur ve mertebe en az $d$'dir. $d = 0$ için fonksiyon bir polinomdur, mertebesi $0$'dır.
2. $f$ fonksiyonunun sonlu sayıda sıfırı olsun. @eq:ent-hadamard içinde çarpım sonludur ve her $E_p(z/a_n)$, $1 - z/a_n$ ile derecesi en çok $p$ olan bir polinomun üstelinin çarpımıdır. Bu yüzden bir $P$ polinomu ve bir $h$ polinomu için $f = P e^{h}$ olur. Madde 1 gereğince $f$ fonksiyonunun mertebesi $\deg h$ olur, bir tam sayı. $w \in \mathbb{C}$ için, sabitin mertebesi $0 < \rho$ olduğundan @exr:ent-order-sum-product gereğince $f - w$ fonksiyonunun mertebesi aynı $\rho$'dur. Bu yüzden $f - w$ fonksiyonunun sonsuz sayıda sıfırı vardır.
3. $\cos w = 2$ denklemi ancak ve ancak bir $k \in \mathbb{Z}$ için $w = \pm i \operatorname{arccosh} 2 + 2\pi k$ ise sağlanır ve $\operatorname{arccosh} 2 = \log(2 + \sqrt{3}) \approx 1.317$ olur. $\cos \sqrt{z}$ yalnızca $z = w^2$ değerine bağlı olduğundan çözümler $k \in \mathbb{Z}$ için $z_k = (2\pi k + 1.317 i)^2$ olur, her $k$ için bir tane. Bunlar sonsuz tanedir, @cor:ent-noninteger-order bunu söyler.
:::

::: solution exr:ent-hadamard-borel
1. Önce $g(0) = 0$ ve $A = A(R)$ olsun. $|z| = R$ üzerinde $\operatorname{Re} g$ ortalaması $0$'dır, bu yüzden $A \ge 0$ olur ve $A = 0$ yalnızca $g = 0$ için olur. $A > 0$ olsun. $\operatorname{Re} g \le A$ olan yerde $g$ noktasının $0$'a uzaklığı, $2A$'ya uzaklığından büyük değildir, bu yüzden $h = g/(2A - g)$ dönüşümü $D(0, R)$ kümesini $h(0) = 0$ olacak biçimde $\bar{\mathbb{D}}$ içine gönderir. $D(0, R)$ üzerinde Schwarz lemması (@thm:conf-schwarz-lemma) gereğince $|z| = r$ için $|h(z)| \le r/R$ olur. O zaman $g = 2Ah/(1 + h)$ ifadesi $|g| \le \frac{2A r/R}{1 - r/R} = \frac{2Ar}{R - r}$ verir. Genel $g$ için bunu $g - g(0)$ fonksiyonuna uygulayın, onun $|z| = R$ üzerindeki gerçek kısmı en çok $A + |g(0)|$ kadardır. Bu, $|g| \le \frac{2r(A + |g(0)|)}{R - r} + |g(0)|$ sınırını verir.
2. Özetle: $|w| \le \frac{1}{2}$ için $|E_p(w)| \ge e^{-c|w|^{p+1}}$ ve $|w| \ge \frac{1}{2}$ için $|E_p(w)| \ge |1 - w| e^{-c|w|^{p}}$ olur. Çarpımı $|a_n| \le 2r$ olan sıfırlar ve diğerleri olarak ayırın. $D(a_n, |a_n|^{-(\rho + \varepsilon)})$ disklerinin dışında $|1 - z/a_n| \ge |a_n|^{-1 - \rho - \varepsilon}$ olur. Bu disklerin yarıçaplarının toplamı sonludur, bu yüzden bu disklerle kesişmeyen $|z| = r$ çemberleri $r \to \infty$ olan bir dizi için vardır. Bu sınırları @prop:ent-zero-count ile birleştirmek, bu çemberler üzerinde $\log |P| \ge -r^{\rho + 2\varepsilon}$ verir.
3. $f/P$ oranı sıfırsız bir tam fonksiyondur, bu yüzden $f/P = e^{g}$ olur. Madde 2'deki çemberler üzerinde $\operatorname{Re} g = \log |f| - \log |P| \le 2r^{\rho + 2\varepsilon}$ olur. Harmonik $\operatorname{Re} g$ fonksiyonu için maksimum ilkesiyle aynı sınır disk üzerinde de geçerlidir. $R = 2r$ ile madde 1, $|z| = r$ üzerinde $|g(z)| \le C r^{\rho + 2\varepsilon}$ verir. Cauchy kestirimleriyle $g$ fonksiyonunun $c_k$ Taylor katsayısı için $k > \rho + 2\varepsilon$ olduğunda $|c_k| \le C r^{\rho + 2\varepsilon - k} \to 0$ olur. $\rho + 2\varepsilon < p + 1$ ile bu, $\deg g \le p$ verir.
:::

::: solution exr:ent-quotient-region
1. Değilse, bir $\delta > 0$ ve $\operatorname{dist}(b_n, \mathbb{C} \setminus U) \ge \delta$ olan sonsuz sayıda $n$ vardır. Bu $b_n$ noktaları, $\bar U$ içinde $\mathbb{C} \setminus U$ kümesine en az $\delta$ uzaklıkta olan noktalar kümesinde yer alır. $U$ sınırlı olduğundan bu küme kompakttır ve $U$ içindedir. Bu durumda kutupların $U$ içinde bir yığılma noktası olurdu, bu imkânsızdır.
2. $K \subseteq U$ kompakt olsun ve $\eta = \operatorname{dist}(K, \mathbb{C} \setminus U) > 0$ alın. Büyük $n$ için $|b_n - c_n| \le \eta/2$ olur ve $z \in K$ için $|z - c_n| \ge \eta$ olur. Bu yüzden $w_n = \frac{b_n - c_n}{z - c_n}$ için $|w_n| \le \frac{1}{2}$ olur ve @prop:ent-elementary-bound gereğince $|1 - E_n(w_n)| \le 2^{-n-1}$ olur. $c_n \notin U$ olduğundan her çarpan $U$ üzerinde holomorftur. @thm:ent-product-holomorphic gereğince çarpım $U$ üzerinde yerel düzgün yakınsar. $n$ indisli çarpan $w_n = 1$ olduğunda, yani $z = b_n$ noktasında sıfırlanır ve sıfır basittir.
3. $h$ çarpım olsun ve $g = fh$ alın. @thm:ent-quotient ispatındaki gibi $g$ fonksiyonunun $f$ fonksiyonunun kutuplarında kaldırılabilir tekil noktaları vardır, bu yüzden $g$ fonksiyonu $U$ üzerinde holomorftur ve $f = g/h$ olur.
:::
