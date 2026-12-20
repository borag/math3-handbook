---
title: Çözümler
source: content/N4-ordinary-differential-equations/08-sturm-liouville/solutions.md
source_hash: "72ae35db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:strm-problems
1. $e^{2t}$ ile çarpın. $(e^{2t} y')' = e^{2t} (y'' + 2 y')$ olduğundan denklem $(e^{2t} y')' + \lambda e^{2t} y = 0$ olur. Burada $p = w = e^{2t}$ ve $q = 0$'dır.
2. $y'(a) = 0$ koşulu, $\alpha = \frac{\pi}{2}$ için $\cos\alpha \, y(a) - \sin\alpha \, p(a) y'(a) = 0$ koşuludur. $y(b) = 0$ koşulunda $\beta = \pi$'dir.
3. $[0, 1]$ aralığında problem tekildir, çünkü $p(t) = t$ fonksiyonu $0$'da sıfır olur. $[1, 2]$ aralığında problem düzgündür: $p = t$ fonksiyonu $C^1$ sınıfındadır ve pozitiftir, $q = 0$ ve $w = 1$'dir.
:::

::: answer chk:strm-self-adjoint
1. $\langle 1, t \rangle_w = \int_{-1}^1 t (1 + t^2) \, dt = 0$, çünkü integrant tek fonksiyondur.
2. $y = t$ için $L y = -(t^2)' = -2t$ ve $z = 1$ için $L z = 0$'dır. Böylece $z L y - y L z = -2t$ olur ve $-\big( p (y' z - y z') \big)' = -(t^2)' = -2t$ bulunur.
3. Hayır. @prop:strm-simple gereğince bir özdeğerin bütün özfonksiyonları tek bir fonksiyonun katlarıdır, oysa $\sin t$ ve $\cos t$ doğrusal bağımsızdır.
:::

::: answer chk:strm-sturm
1. $[s, s + \pi]$ böyle bir aralık olsun. $\sin(t - s)$ fonksiyonu $y'' + y = 0$ denkleminin çözümüdür ve ardışık sıfırları $s$ ile $s + \pi$'dir. $2 + \sin t \ge 1$ olduğundan ve iki katsayı aralıkta eşit olmadığından @thm:strm-comparison, her çözümün $(s, s + \pi)$ içinde bir sıfırı olduğunu verir.
2. Hayır. $[0, 1]$ aralığında katsayı $e^t \le e$ eşitsizliğini sağlar, bu yüzden @ex:strm-spacing gereğince ardışık sıfırlar en az $\pi / \sqrt{e} = 1.91$ uzaktadır.
3. Evet. Bu, @ex:strm-kneser örneğindeki Euler denklemidir ve $c = 1 > \frac14$ için çözümleri $\sqrt{t} \cos\big( \frac{\sqrt3}{2} \ln t - \varphi \big)$'dir.
:::

::: answer chk:strm-pruefer
1. $y = \sin t$ için $p y' = \cos t$ olur, dolayısıyla $\rho = 1$ ve $\theta = t$'dir. Bu durumda $\theta' = 1 = \cos^2 t + \sin^2 t$ olur. Bu, $p = 1$ ve $Q = 1$ için @eq:strm-pruefer denklemidir.
2. $y'(a) = 0$ olması $\cos\theta(a) = 0$ demektir, yani $\theta(a) = \frac{\pi}{2}$'dir.
3. $\lambda = 1$ için $y = \sin t$ ve $\theta = t$ olur, yani $\theta(\pi, 1) = \pi$'dir. $\lambda = 4$ için $y = \frac12 \sin 2t$ fonksiyonunun sıfırları $\frac{\pi}{2}$ ve $\pi$'dir. Bu noktalarda açı $\pi$'yi geçer ve $2\pi$'ye ulaşır. Böylece $\theta(\pi, 4) = 2\pi$ olur.
:::

::: answer chk:strm-oscillation
1. @thm:strm-oscillation gereğince dört.
2. $\ell = \int_0^1 (1 + t) \, dt = \frac32$ ve $\lambda_{10} \approx (10 \pi / 1.5)^2 = 438.6$'dır.
3. $\lambda_3$'e, çünkü $k$-ıncı özfonksiyonun $k - 1$ sıfırı vardır.
:::

::: answer chk:strm-expansion
1. $L y + c w y = \mu w y$ denklemi $L y = (\mu - c) w y$ denklemidir. Yani $y$, ancak ve ancak eski problemin $\mu - c$ için özfonksiyonuysa yeni problemin $\mu$ için özfonksiyonudur. Koşullar aynıdır.
2. $f = \frac{1}{\sqrt2} \varphi_1 + \frac{3}{\sqrt2} \varphi_2$ olduğundan $c_1 = \frac{1}{\sqrt2}$, $c_2 = \frac{3}{\sqrt2}$ ve $k \ge 3$ için $c_k = 0$'dır.
3. @prop:strm-green-compact önermesinin 1. maddesi gereğince $1/\lambda_k$, $k \ge 1$ sayıları. $0$ sayısı $K$'nın özdeğeri değildir, çünkü $K f = 0$ yalnızca $f = 0$ için olur.
:::

::: answer chk:strm-rayleigh
1. $R[\sin \pi t] = \int_0^1 \pi^2 \cos^2 \pi t \, dt / \int_0^1 \sin^2 \pi t \, dt = \pi^2$.
2. Fonksiyon süreklidir, $[0, \frac12]$ ve $[\frac12, 1]$ üzerinde $C^1$ sınıfındadır ve $0$ ile $1$'de sıfır olur. Türevi $\pm 1$'dir, dolayısıyla pay $1$'dir ve payda $2 \int_0^{1/2} t^2 \, dt = \frac{1}{12}$'dir. Böylece $R = 12$ olur.
3. $1 \le w \le 2$ eşitsizliğinden $\frac12 \int y'^2 / \int y^2 \le R[y] \le \int y'^2 / \int y^2$ elde edilir. $y$ üzerinden minimum alınca $\frac{\pi^2}{2} \le \lambda_1 \le \pi^2$ bulunur.
:::

## Alıştırmalar

::: solution exr:strm-forms
1. $(\sqrt{1 - t^2} \, y')' = \sqrt{1 - t^2} \, y'' - \frac{t}{\sqrt{1 - t^2}} y'$. Böylece $\sqrt{1 - t^2}$'ye bölmek $(\sqrt{1 - t^2} \, y')' + \frac{\lambda}{\sqrt{1 - t^2}} y = 0$ verir. Burada $p = \sqrt{1 - t^2}$, $q = 0$ ve $w = (1 - t^2)^{-1/2}$'dir.
2. $e^{-t^2}$ ile çarpmak $(e^{-t^2} y')' + \lambda e^{-t^2} y = 0$ verir. Burada $p = w = e^{-t^2}$ ve $q = 0$'dır.
3. $e^{-t}$ ile çarpmak $(t e^{-t} y')' + \lambda e^{-t} y = 0$ verir. Burada $p = t e^{-t}$, $w = e^{-t}$ ve $q = 0$'dır.
4. $[-\frac12, \frac12]$ aralığında Chebyshev ve Hermite problemleri düzgündür, Laguerre problemi ise düzgün değildir, çünkü $t \le 0$ için $p = t e^{-t} \le 0$'dır. $[1, 2]$ aralığında Hermite ve Laguerre problemleri düzgündür, Chebyshev'in $\sqrt{1 - t^2}$ katsayısı ise tanımlı değildir. Aralıkların tamamında üçü de tekildir: Chebyshev'de $p(\pm 1) = 0$ ve $w$ sınırsızdır, Hermite'de aralık sınırsızdır, Laguerre'de $p(0) = 0$ ve aralık sınırsızdır.
:::

::: solution exr:strm-mixed
1. $y(0) = 0$ koşulu $\alpha = 0$ verir ve $y'(1) = 0$ koşulu $\beta = \frac{\pi}{2}$ verir.
2. $\lambda = 0$ için $y(0) = 0$ koşulunu sağlayan çözümler $c t$'dir ve $y'(1) = c = 0$ olur. $\lambda = -\nu^2 < 0$ için çözümler $c \sinh \nu t$'dir ve $c \ne 0$ için $y'(1) = c \nu \cosh \nu \ne 0$ olur. $\lambda = \mu^2 > 0$ için çözümler $c \sin \mu t$'dir ve $y'(1) = c \mu \cos \mu = 0$ koşulu $\mu = (k - \frac12)\pi$ ister. Böylece $\lambda_k = \big( (k - \frac12)\pi \big)^2$ olur ve özfonksiyonlar $\sin\big( (k - \frac12)\pi t \big)$'dir. Bunların $(0, 1)$ içindeki sıfırları $1 \le j < k - \frac12$ için $t = j / (k - \frac12)$'dir, yani $j = 1, \dots, k - 1$.
3. Çözüm $y = \sin(\mu t) / \mu$ ve $y' = \cos \mu t$'dir, dolayısıyla $\tan\theta = \tan(\mu t) / \mu$ olur ve $\theta$, $t = j\pi / \mu$ noktasında $j \pi$'yi geçer. $\mu = (k - \frac12)\pi$ için $y'(1) = 0$ ve $y(1) \ne 0$'dır, ayrıca açı $\pi, \dots, (k - 1)\pi$ düzeylerini geçmiştir. Böylece $\theta(1) = \frac{\pi}{2} + (k - 1)\pi = \beta + (k - 1)\pi$ olur.
:::

::: solution exr:strm-sine-zeros
1. $\sin 3t$ ve $\cos 3t$, $y'' + 9 y = 0$ denkleminin doğrusal bağımsız çözümleridir, dolayısıyla @thm:strm-separation uygulanır.
2. $9 \le 10$ katsayıları eşit değildir, bu yüzden @thm:strm-comparison teoremindeki istisna durum ortaya çıkmaz. $y'' + 10 y = 0$ denkleminin her çözümü, $\sin 3t$ fonksiyonunun ardışık $\frac{j\pi}{3}$ ve $\frac{(j+1)\pi}{3}$ sıfırları arasında bir sıfıra sahiptir.
3. Çözümler $A \sin(\sqrt8 \, t - \varphi)$'dir ve ardışık sıfırları arasındaki uzaklık $\pi / \sqrt8 = 1.11 > 1$'dir.
:::

::: solution exr:strm-rayleigh-parabola
1. $\int_0^1 (1 - 2t)^2 \, dt = \frac13$ ve $\int_0^1 t^2 (1 - t)^2 \, dt = \frac{1}{30}$, dolayısıyla $R = 10$ olur. Bu, $\pi^2 = 9.8696$ değerinin yaklaşık $\%1.3$ üzerindedir.
2. @chk:strm-rayleigh sorusunun cevabındaki gibi $R = 12$'dir.
3. $y = t - t^3$ için $\int_0^1 (1 - 3t^2)^2 \, dt = \frac45$ ve $\int_0^1 (t - t^3)^2 \, dt = \frac{8}{105}$, dolayısıyla $R = 10.5$ olur. @thm:strm-rayleigh teoreminin 2. maddesinin ispatındaki gibi Parseval özdeşliğine göre $R[y] - \lambda_1$, $\lambda_k - \lambda_1$ farklarının $c_k^2 / \sum_j c_j^2$ ağırlıklarıyla alınan ağırlıklı ortalamasıdır. $t (1 - t)$ fonksiyonu $\frac12$'ye göre simetriktir, bu yüzden çift modlar $\sin 2j\pi t$ için katsayıları $0$'dır. $1 + t$ çarpanı simetriyi bozar ve $\sin 2\pi t$ için bir katsayı verir. Bu modun farkı $\lambda_2 - \lambda_1 = 3\pi^2$ büyüktür.
:::

::: solution exr:strm-lagrange
1. $L t = -1 + t^2$ ve $L t^2 = -(2t + 2t^2)' + t^3 = -2 - 4t + t^3$. Böylece $z L y - y L z = t^4 - t^2 + 2t + 4t^2 - t^4 = 3t^2 + 2t$ olur ve integrali $2$'dir. Sağ taraf $\big[ (1 + t)(t \cdot 2t - 1 \cdot t^2) \big]_0^1 = \big[ (1 + t) t^2 \big]_0^1 = 2$'dir.
2. $0$'da iki fonksiyon da sıfır olur. $1$'de $y' = -y$ ve $z' = -z$'dir, dolayısıyla $y z' - y' z = -y z + y z = 0$ olur.
3. $y = t$ ve $z = 1$ için $y(0) = 0$ ve $z'(0) = 0$'dır, ayrıca $0$'da $p (y z' - y' z) = -1$'dir. Önerme, iki fonksiyonun her uçta aynı koşulu sağlamasını ister.
:::

::: solution exr:strm-expansion-one
1. $\langle 1, \varphi_k \rangle = \sqrt2 \int_0^1 \sin\big( (k - \frac12)\pi t \big) \, dt = \frac{\sqrt2}{(k - \frac12)\pi} \big( 1 - \cos (k - \frac12)\pi \big) = \frac{\sqrt2}{(k - \frac12)\pi}$. @thm:strm-expansion teoreminin 2. maddesi gereğince $\sum_k \langle 1, \varphi_k \rangle \varphi_k$ serisi norm anlamında $1$'e yakınsar ve $\langle 1, \varphi_k \rangle \varphi_k = \frac{2}{(k - \frac12)\pi} \sin\big( (k - \frac12)\pi t \big)$'dir.
2. Parseval $\sum_k \frac{2}{(k - \frac12)^2 \pi^2} = \| 1 \|^2 = 1$ verir, yani $\sum_k \frac{8}{(2k - 1)^2} = \pi^2$.
3. Her kısmi toplam $0$'da sıfırdır. Serinin $[0, 1]$ üzerinde düzgün yakınsadığını varsayalım. O zaman toplamı sürekli olurdu ve $1$ ile aynı katsayılara sahip olurdu, dolayısıyla teoremin 1. maddesi gereğince $1$'e eşit olurdu ve $0$'daki değeri $1$ olurdu. Demek ki yakınsama $0$ yakınında düzgün değildir.
:::

::: solution exr:strm-airy-zeros
1. $[0, 10]$ üzerinde $1 \le 1 + t \le 11$ olur ve @ex:strm-spacing, $\frac{\pi}{\sqrt{11}} = 0.947 \le t_2 - t_1 \le \pi$ verir.
2. $1 + t \ge 1$ olduğundan @thm:strm-comparison teoremindeki $\sin(t - s)$ ile karşılaştırma, her $(s, s + \pi)$ açık aralığında bir sıfır verir. $(0, \pi)$, $(\pi, 2\pi)$ ve $(2\pi, 3\pi)$ ayrık aralıkları $[0, 10]$ içindedir, dolayısıyla en az $3$ sıfır vardır. On iki sıfır en az $11 \cdot 0.947 > 10$ uzunluk kaplardı, dolayısıyla en çok $11$ sıfır vardır.
3. $[0, 5]$ üzerinde $1 \le 1 + t \le 6$ olur. Aralıklar en az $\pi / \sqrt6 = 1.28$'dir, dolayısıyla en çok $4$ sıfır vardır ve $(0, \pi)$ en az $1$ sıfır verir. $[5, 10]$ üzerinde $6 \le 1 + t \le 11$ olur. Uzunluğu $\pi / \sqrt6 = 1.28$ olan her açık aralık bir sıfır içerir ve $[5, 10]$ içine üç ayrık aralık sığar, dolayısıyla en az $3$ sıfır vardır. Aralıklar en az $0.947$ olduğundan en çok $6$ sıfır vardır. Birlikte $[0, 10]$ içinde $4$ ile $10$ arasında sıfır vardır.
4. $\frac{1}{\pi} \int_0^{10} \sqrt{1 + t} \, dt = \frac{2}{3\pi} \big( 11^{3/2} - 1 \big) = 7.53$. Bu, resimdeki $u$ fonksiyonunun $7$ sıfırıyla uyuşur.
:::

::: solution exr:strm-pruefer-explicit
1. $y = \sin(\mu t)/\mu$ ve $y' = \cos \mu t$, dolayısıyla $\tan\theta = y / y' = \tan(\mu t)/\mu$ olur. Açı $j\pi$'yi tam olarak $y$'nin $j\pi / \mu$ sıfırlarında geçer. $\theta(1) = k\pi$ ise $y(1) = 0$ olur, yani bir $j$ için $\mu = j\pi$'dir. Açı $t = 1$'den önce $\pi, \dots, (j - 1)\pi$ düzeylerini geçmiştir, dolayısıyla $j = k$ olur.
2. $y = \sinh(\nu t)/\nu$ ve $y' = \cosh \nu t > 0$, dolayısıyla $\theta \in (0, \frac{\pi}{2})$ ve $\tan\theta = \tanh(\nu t)/\nu$ olur. $t = 1$'de bu en çok $1/\nu$'dür, dolayısıyla $\theta(1) \to 0$.
3. $\cot\theta(1) = y'(1)/y(1)$ değeri, $\lambda = -\nu^2$ için $\nu \coth \nu$, $\lambda = 0$ için $1$ ve $\lambda = \mu^2$ için $\mu \cot \mu$'dür. İlki, $\lambda$ artarak $0$'a giderken azalır, çünkü $\nu \coth \nu$ fonksiyonu $\nu$ ile artar. Sonuncunun $\mu$'ye göre türevi $(\sin \mu \cos \mu - \mu)/\sin^2 \mu < 0$'dır. $\cot$ fonksiyonu her $(j\pi, (j + 1)\pi)$ aralığında azaldığından ve $\theta(1)$ sürekli olduğundan $\theta(1)$, $\mu = k\pi$ değerleri arasında artar. $\mu = k\pi$ noktasında $\mu \cot\mu$ değeri $-\infty$'dan $+\infty$'a sıçrar, dolayısıyla $\theta(1)$, $k\pi$'yi aşağıdan geçer ve orada da artar.
:::

::: solution exr:strm-periodic
1. Sınır terimi, $p (y z' - y' z)$ ifadesinin $2\pi$'deki değeri eksi $0$'daki değeridir. $p = 1$ olduğunda ve $y, y', z, z'$ değerleri iki uçta eşit olduğunda bu terim $0$'dır. O zaman @thm:strm-real-orthogonal ispatı değişmeden uygulanır.
2. İkisi de $2\pi$-periyodiktir ve $-y'' = y$ denklemini sağlar. @prop:strm-simple ispatı, iki özfonksiyonun $a$'da aynı ayrık koşulu sağlamasını kullanır ve bu, Wronskiyenlerinin orada sıfır olmasını gerektirir. Periyodik koşullar yalnızca $a$ ucunu içeren bir koşul vermez ve $\cos t$ ile $\sin t$ fonksiyonlarının Wronskiyeni $1$'dir.
3. $A \sin(n t + \varphi)$ özfonksiyonlarının $[0, 2\pi)$ içinde $2n$ sıfırı vardır: bir sıfır $0$'da ise $(0, 2\pi)$ içinde $2n - 1$, değilse $2n$ sıfır. $k$-ıncı özdeğer için sayı $k - 1$ değildir ve özdeğer tarafından sabitlenmiş bile değildir.
:::

::: solution exr:strm-lower-bound
1. $y \ne 0$ gerçek olmak üzere $L y = \lambda w y$ olsun. Kısmi integrasyon $\lambda \int w y^2 = \int (p y'^2 + q y^2) + \cot\alpha \, y(a)^2 - \cot\beta \, y(b)^2$ verir. Burada $\alpha = 0$ ya da $\beta = \pi$ için ilgili terim atlanır. Verilen açılar için $\cot\alpha \ge 0$ ve $\cot\beta \le 0$'dır, dolayısıyla $\lambda \int w y^2 \ge \int q y^2 \ge \min(q/w) \int w y^2$ olur.
2. $q \ge 0$ ise $\lambda \ge 0$ olur ve $\lambda = 0$ olması $\int p y'^2 = 0$ ister. Bu durumda $y$ bir $c \ne 0$ sabitidir, sonra $q = 0$ olur ve iki sınır terimi de sıfırlanır, yani $\cot\alpha = \cot\beta = 0$: $q = 0$ olan Neumann problemi.
3. $y'(1) = 2 y(1)$ koşulunda $\cot\beta = 2$'dir, dolayısıyla $\beta < \frac{\pi}{2}$'dir. $\lambda = -\nu^2$ için $\sinh \nu t$ çözümü bu koşulu $\nu \cosh\nu = 2 \sinh \nu$ olduğunda, yani $\tanh \nu = \frac{\nu}{2}$ olduğunda sağlar. Newton yöntemi $\nu = 1.9150$ verir, dolayısıyla $\lambda = -3.6673$ bir özdeğerdir.
:::

::: solution exr:strm-compute
1. İlk beş özdeğer $6.637406$, $35.709789$, $93.272832$, $179.570578$ ve $294.623875$'tir.
2. @thm:strm-oscillation gereğince özfonksiyonların $(0, 1)$ içinde sırasıyla $0$, $1$, $2$, $3$ ve $4$ sıfırı vardır.
3. Sapmalar $-0.3206$, $-0.4242$, $-0.4533$, $-0.4664$ ve $-0.4738$'dir ve @fig:strm-weyl içindeki resimdeki gibi $-\frac12$'ye doğru yaklaşır.
4. $\lambda_5$ için $n = 250, 500, 1000$ adımlı hatalar $0.368$, $0.0369$ ve $0.00235$'tir. $10.0$ ve $15.7$ oranları, dördüncü mertebeden bir yöntemin çarpanı olan $16 = 2^4$ değerine yaklaşır. İlk oran $16$'dan daha uzaktır, çünkü $n = 250$ için hata henüz asimptotik biçimi olan $C n^{-4}$'e ulaşmamıştır.
:::

::: solution exr:strm-lean
$t \mapsto n \pi t$ fonksiyonunun türevi `hasDerivAt_id` ve `HasDerivAt.const_mul` ile $n\pi$ bulunur. Zincir kuralı, `HasDerivAt.sin` ve `HasDerivAt.cos` biçiminde iki türevi verir ve `ring` biçimleri eşleştirir. $0$ ve $1$'deki değerler `Real.sin_zero` ve `Real.sin_nat_mul_pi` ile bulunur, bunları `simp` kendisi bulur. Dosya Mathlib'e karşı kontrol edildi.

```lean
open Real

theorem sin_mode_deriv (n t : ℝ) :
    HasDerivAt (fun t => Real.sin (n * π * t)) (n * π * Real.cos (n * π * t)) t := by
  have h : HasDerivAt (fun t => n * π * t) (n * π) t := by
    simpa using (hasDerivAt_id t).const_mul (n * π)
  convert h.sin using 1
  ring

theorem sin_mode_deriv2 (n t : ℝ) :
    HasDerivAt (fun t => n * π * Real.cos (n * π * t))
      (-(n * π) ^ 2 * Real.sin (n * π * t)) t := by
  have h : HasDerivAt (fun t => n * π * t) (n * π) t := by
    simpa using (hasDerivAt_id t).const_mul (n * π)
  convert h.cos.const_mul (n * π) using 1
  ring

theorem sin_mode_ends (n : ℕ) :
    Real.sin ((n : ℝ) * π * 0) = 0 ∧ Real.sin ((n : ℝ) * π * 1) = 0 := by
  constructor
  · simp
  · simp
```
:::

::: solution exr:strm-picone
1. $F = \frac{u}{v} (p_1 u' v - p_2 u v') = p_1 u u' - p_2 u^2 \frac{v'}{v}$ olsun. $(p_1 u')' = -Q_1 u$ ve $(p_2 v')' = -Q_2 v$ kullanılınca şu bulunur:
$$ F' = -Q_1 u^2 + p_1 u'^2 + Q_2 u^2 - p_2 \Big( \frac{2 u u' v'}{v} - \frac{u^2 v'^2}{v^2} \Big) , $$
Özdeşliğin sağ tarafı açılınca da aynı ifade çıkar.
2. $[t_1, t_2]$ üzerinde $v \ne 0$ ise $F$ orada $C^1$ sınıfındadır ve $u = 0$ olan $t_1$ ile $t_2$'de sıfır olur. Dolayısıyla sağ tarafın integrali $0$'dır. Üç terimin hiçbiri negatif değildir, bu yüzden her biri sıfırdır ve $u' v - u v' = 0$ olması $(u/v)' = 0$ verir. O zaman $u = c v$ olur ve $v(t_1) \ne 0$ iken $u(t_1) = 0$ olması $c = 0$ verir, yani $u = 0$ olur. Bu yanlıştır.
3. Demek ki $v$ fonksiyonunun $[t_1, t_2]$ içinde bir sıfırı vardır. $p_1 = p_2$ için bu, @thm:strm-comparison teoreminin ispatından sonra belirtilen, kapalı aralıklı ve $v = c u$ istisna durumunu da kapsayan biçimidir. Özdeşlik bunu $p_1 \ge p_2$ durumuna genişletir.
:::

::: solution exr:strm-liouville
1. $' = d/dt$ yazın ve $s' = \sqrt{w/p}$ kullanın, böylece $p s' = \sqrt{p w} = m^2$ olur. Sonra $p y' = p s' (u/m)_s = m u_s - u m_s$ ve $(p y')' = s' (m u_{ss} - u m_{ss})$ bulunur. Denklem $-s' (m u_{ss} - u m_{ss}) + q u / m = \lambda w u / m$ olur. $s' m$'ye bölmek ve $s' m^2 = w$ kullanmak $-u_{ss} + \big( \frac{q}{w} + \frac{m_{ss}}{m} \big) u = \lambda u$ verir. $m > 0$ olduğundan $u$, tam olarak $y$'nin sıfır olduğu yerlerde sıfır olur.
2. $u$'nun Prüfer açısı, $p = 1$ ve $\lambda - C$ ile $\lambda + C$ arasında kalan $Q = \lambda - \tilde q$ için @eq:strm-pruefer denklemini çözer. @lem:strm-angle-comparison gereğince $\theta_{\lambda - C} \le \theta \le \theta_{\lambda + C}$ olur. Burada $\theta_\mu$, aynı $0$ başlangıcıyla $\mu$ sabiti için açıdır. $\mu > 0$ için $\theta_\mu$ açısı $\sin(\sqrt\mu \, s)$ fonksiyonununkidir, dolayısıyla $\theta_\mu(\ell) \ge k\pi$ olması tam olarak $\sqrt\mu \, \ell \ge k\pi$ demektir. $\mu \le 0$ için açı $\pi$'nin altında kalır. $\lambda = \lambda_k$ için açı $\ell$'de $k\pi$'dir, dolayısıyla $\theta_{\lambda_k + C}(\ell) \ge k\pi$ olması $\lambda_k + C \ge (k\pi/\ell)^2$ verir ve $\theta_{\lambda_k - C}(\ell) \le k\pi$ olması $\lambda_k - C \le (k\pi/\ell)^2$ verir.
3. Böylece $\lambda_k = (k\pi/\ell)^2 + O(1)$ olur ve bundan @eq:strm-weyl formülü çıkar. @ex:strm-euler örneği için $s = \ln(1 + t)$, $\ell = \ln 2$ ve $m = (1 + t)^{-1/2} = e^{-s/2}$'dir, dolayısıyla $\tilde q = m_{ss}/m = \frac14$ ve $C = \frac14$ olur. Kesin özdeğerler $(k\pi/\ln 2)^2 + \frac14$ üst sınırı sağlar.
:::

::: solution exr:strm-green-sum
1. @eq:bvp-green-eigen gereğince $\int_0^1 G_0(t, s) \sin(k\pi s) \, ds = \sin(k\pi t)/(k\pi)^2$'dir. $\sqrt2$ ile çarpınca bu, $K \varphi_k = \varphi_k / \lambda_k$ olur.
2. $\varphi_k(\frac12)^2 = 2 \sin^2 \frac{k\pi}{2}$ değeri tek $k$ için $2$, çift $k$ için $0$'dır, dolayısıyla sol taraf $\frac{2}{\pi^4} \sum_{k \text{ tek}} k^{-4} = \frac{1}{48}$ olur. Sağ tarafta $G_0(\frac12, s)$, $s \le \frac12$ için $\frac{s}{2}$ ve $s \ge \frac12$ için $\frac{1 - s}{2}$'dir, dolayısıyla $\int_0^1 G_0(\frac12, s)^2 \, ds = 2 \int_0^{1/2} \frac{s^2}{4} \, ds = \frac{1}{48}$ olur.
3. $g = G_0(\frac12, \cdot)$ fonksiyonunun katsayıları $\langle g, \varphi_k \rangle = K \varphi_k(\frac12) = \varphi_k(\frac12)/\lambda_k$'dir, dolayısıyla sol taraf $\sum_k \langle g, \varphi_k \rangle^2$ olur. @thm:strm-expansion teoreminin 2. maddesindeki Parseval özdeşliği bunun $\| g \|^2$'ye, yani sağ tarafa eşit olduğunu söyler.
:::

::: solution exr:strm-interlace-modes
1. $y_k$, $Q_k = \lambda_k w - q$ ile $(p y')' + Q_k y = 0$ denklemini çözer ve $Q_{k+1} - Q_k = (\lambda_{k+1} - \lambda_k) w > 0$'dır. Böylece @thm:strm-comparison teoremindeki istisna durum dışarıda kalır ve $y_{k+1}$ fonksiyonunun, $y_k$ fonksiyonunun iki ardışık sıfırının arasında, uçlardan farklı bir sıfırı vardır. Dirichlet koşullarında $a$ ve $b$, $y_k$ fonksiyonunun sıfırlarıdır.
2. $y_k$ fonksiyonunun $a = z_0 < z_1 < \dots < z_k = b$ sıfırları $k$ aralık oluşturur ve her biri iç kısmında $y_{k+1}$ fonksiyonunun bir sıfırını içerir. @thm:strm-oscillation gereğince $y_{k+1}$ fonksiyonunun $(a, b)$ içinde tam olarak $k$ sıfırı vardır, dolayısıyla her aralık tek bir sıfır içerir.
3. $y_2$ fonksiyonunun sıfırı $0.4142$'dir ve $y_3$ fonksiyonunun sıfırları $0.2599$ ile $0.5874$'tür, yani $(0, 0.4142)$ ve $(0.4142, 1)$ aralıklarının her birinde bir tane. $y_4$ fonksiyonunun sıfırları $0.1892$, $0.4142$ ve $0.6818$'dir, yani $(0, 0.2599)$, $(0.2599, 0.5874)$ ve $(0.5874, 1)$ aralıklarının her birinde bir tane.
:::

::: solution exr:strm-sturm-paper
1. İlk kısım, $V''$ fonksiyonunun $x$ ile $X$ arasında $V'$ kadar ya da daha fazla kez sıfır olup işaret değiştirdiğini söyler. Ayrıca $x$'ten başlayarak sayınca $V'$ fonksiyonunun her sıfırı, aynı sıradaki $V''$ sıfırından büyüktür.
2. $V = \rho \sin\theta$ ve $K \frac{dV}{dx} = \rho \cos\theta$ ile $K \frac{dV}{dx} / V$ oranı $\cot\theta$'dır. Koşul $\cot\theta''(x) \le \cot\theta'(x)$ der ve $\cot$ fonksiyonu $(0, \pi)$ üzerinde azaldığından bu, $\theta''(x) \ge \theta'(x)$ demektir.
3. Açılar $f = \frac{\cos^2\theta}{K} + G \sin^2\theta$ ile $\theta' = f'(x, \theta)$ ve $\theta'' = f''(x, \theta)$ denklemlerini çözer. $K'' \le K'$ ve $G'' \ge G'$ eşitsizliklerinden $f' \le f''$ çıkar. @lem:strm-angle-comparison gereğince $[x, X]$ üzerinde $\theta' \le \theta''$ olur. $x$'ten sonra $V'$ fonksiyonunun $j$-inci sıfırı, $\theta'$ açısının $j\pi$'ye ulaştığı noktadır ve o noktada $\theta'' \ge j\pi$ olur, dolayısıyla $V''$ fonksiyonunun $j$-inci sıfırı orada ya da daha önce olur. $\theta''(X) \ge \theta'(X)$ olduğundan $V''$ açısı, $V'$ açısından en az o kadar çok $j\pi$ düzeyini geçer.
4. Sturm, $m$ ile azalmayan bir $G(x, m)$ ve artmayan bir $K(x, m)$ alır, bunlar $m'$ noktasındaki $G', K'$ değerlerinden $m''$ noktasındaki $G'', K''$ değerlerine gider, ayrıca başlangıç oranı artmaz. $V''$ fonksiyonunun $[x, X]$ içindeki işaret değiştirme sayısının $V'$ fonksiyonununkini aşan kısmının, $m$ değeri $m'$ ile $m''$ arasında artarken $V(X, m)$ fonksiyonunun işaret değiştirme sayısına tam olarak eşit olduğunu belirtir. Açıda, lemma $\theta(X, m)$ fonksiyonunun $m$ ile azalmadığını gösterir. Her seferinde $\pi$'nin bir katını geçtiğinde $V(X, m)$ işaret değiştirir ve çözüm aralık içinde bir sıfır kazanır. $G = \lambda w - q$, $K = p$ ve $\lambda$ parametresiyle $\theta(b, \lambda)$ fonksiyonunun kesin artışı @prop:strm-pruefer-monotone önermesinin içeriğidir ve geçtiği $k\pi$ düzeylerini saymak @thm:strm-oscillation teoremini verir.
:::

::: solution exr:strm-liouville-paper
1. Onun denklemi $g \frac{\partial u}{\partial t} = \frac{\partial}{\partial x}\big( k \frac{\partial u}{\partial x} \big) - l u$ biçimindedir ve $x$'te $\frac{\partial u}{\partial x} - h u = 0$, $X$'te $\frac{\partial u}{\partial x} + H u = 0$ koşulları vardır. $V$ fonksiyonları, aynı (B) koşullarıyla onun (A) denklemini, $\frac{d}{dx}\big( k \frac{dV}{dx} \big) + (g r - l) V = 0$ denklemini çözer. Dolayısıyla $p = k$, $q = l$, $w = g$ ve $\lambda = r$'dir.
2. $x$'te koşul $k V' = h k \, V$'dir, dolayısıyla $\cot\alpha = h k$ olur ve $0 \le h < \infty$ için $\alpha \in (0, \frac{\pi}{2}]$, $h = \infty$ için $\alpha = 0$'dır. $X$'te $k V' = -H k \, V$'dir, dolayısıyla $\cot\beta = -H k$ olur ve $\beta \in [\frac{\pi}{2}, \pi)$, $H = \infty$ için $\beta = \pi$'dir. Bunlar @exr:strm-lower-bound alıştırmasındaki açılardır ve onun özdeşliği $r \int g V^2 \ge \int l V^2$ verir. $l \ge 0$ her yerde $0$ değilse sağ taraf pozitiftir, çünkü $V$ fonksiyonunun yalnızca yalıtılmış sıfırları vardır.
3. Eşit olmayan kökler, (C) içindeki fonksiyonun her kökte işaret değiştirdiği anlamına gelir. Bu bölümde bu, her düzeyin bir kez geçildiğini söyleyen @prop:strm-pruefer-monotone önermesindeki $\theta(b, \lambda)$ fonksiyonunun kesin artışıdır ve her özdeğerin tek bir özfonksiyonu olduğunu söyleyen @prop:strm-simple ile birlikte düşünülür.
4. $u(x, t) = \sum_n A_n e^{-r_n t} V_n(x)$ ve $A_n = \int_x^X g f V_n \, dx / \int_x^X g V_n^2 \, dx$, yani $g$ ağırlığıyla ağırlıklı iç çarpım için katsayılar.
:::
