---
title: Çözümler
source: content/N3-real-analysis/12-bounded-variation/solutions.md
source_hash: "b863bf85"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bv-variation
1. Fonksiyon $[-1, 0]$ üzerinde $1$'den $0$'a azalır, $[0, 2]$ üzerinde $0$'dan $4$'e artar. @prop:bv-additive gereğince $V_{-1}^{2}(f) = 1 + 4 = 5$ olur.
2. Her bölüntü $V(f, P) = 1$ verir, bu yüzden $V_0^2(f) = 1$ olur. $g$ için $1$'i içeren bir bölüntü $|3 - 0| + |1 - 3| = 5$ verir. $1$ noktasını eklemek $V(g, P)$'yi küçültmez, bu yüzden $V_0^2(g) = 5$ olur.
3. $f$ sabitse her toplam $0$'dır. $V_a^b(f) = 0$ ise $\{a, x, b\}$ bölüntüsü her $x$ için $|f(x) - f(a)| \le 0$ verir.
:::

::: answer chk:bv-jordan
1. Fonksiyon $[0, \pi]$ üzerinde $2$ azalır ve $[\pi, 2\pi]$ üzerinde $2$ artar. Bu yüzden $[0, \pi]$ üzerinde $v = 1 - \cos x$, $[\pi, 2\pi]$ üzerinde $v = 3 + \cos x$ olur. O zaman @eq:bv-jordan, $[0, \pi]$ üzerinde $p = 0$ ve $n = 1 - \cos x$, $[\pi, 2\pi]$ üzerinde $p = 1 + \cos x$ ve $n = 2$ verir.
2. Bir yol, $[0, 3]$ üzerinde ikisi de artan $g = x^2$ ve $h = 2x$ almaktır. Jordan ayrışımı başka bir yoldur: $[0, 1]$ üzerinde $p = 0$, $[1, 3]$ üzerinde $p = (x - 1)^2$; $[0, 1]$ üzerinde $n = 2x - x^2$, $[1, 3]$ üzerinde $n = 1$.
3. Değişim fonksiyonu $[0, 1)$ üzerinde $v = 0$, $[1, 2]$ üzerinde $v = 1$'dir. @prop:bv-variation-continuous önermesinin söylediği gibi $v$ de $f$ de $1$'de sıçrar.
:::

::: answer chk:bv-jumps
1. Fonksiyon $1$, $2$ ve $3$'te $1$ sıçrar; burada $f(3^+) = f(3) = 6$ ve $f(3^-) = 5$'tir. Sıçrama fonksiyonu $J = \lfloor x \rfloor$, sürekli kısım ise $x$'tir.
2. $\frac14$'ün basamakları $0, 2, 0, 2, \dots$ olduğundan @prop:bv-cantor-function içindeki 3. madde $c(\frac14) = \sum_{k \ge 1} 2^{-2k} = \frac13$ verir.
3. $d(x) = 1 - c(1 - x)$ olsun. O zaman $d \in F$. $x \le \frac13$ için $1 - x \ge \frac23$ olur ve @eq:bv-cantor-equation, $d(x) = 1 - \frac12 - \frac12 c(1 - 3x) = \frac12 d(3x)$ verir. Diğer iki durum aynıdır, bu yüzden $T d = d$ olur ve sabit nokta tek olduğundan $d = c$'dir.
:::

::: answer chk:bv-stieltjes
1. @prop:bv-step-integrator gereğince integral $1 \cdot 1 = 1$'dir.
2. @prop:bv-smooth-integrator gereğince integral $\int_0^{\pi/2} \cos^2 x \, dx = \frac{\pi}{4}$ olur.
3. Her toplam $\sum \Delta \alpha_i = \alpha(b) - \alpha(a)$'dır. Bu, artan olsun olmasın her $\alpha$ için geçerlidir.
:::

::: answer chk:bv-existence
1. @eq:bv-parts, $\int_0^3 \lfloor x \rfloor \, dx = 3 \cdot 3 - 0 - \int_0^3 x \, d\lfloor x \rfloor = 9 - 6 = 3$ verir; bu da $0 + 1 + 2$'dir.
2. @prop:bv-rs-bound içindeki 1. madde gereğince integral en çok $\lVert \sin(e^x) \rVert_\infty V_0^1(\alpha) \le 1 \cdot 2$'dir.
3. $[-1, 0]$ üzerinde integratör $-x$, $[0, 1]$ üzerinde $x$'tir. Bu yüzden integral $\int_{-1}^0 (-x) \, dx + \int_0^1 x \, dx = 1$ olur. Kısmi integrasyonla: $1 \cdot 1 - (-1) \cdot 1 - \int_{-1}^1 |x| \, dx = 2 - 1 = 1$.
:::

::: answer chk:bv-uses
1. $x < 1$ için $F(x) = 0$, $k = 1, \dots, 5$ için $k \le x < k + 1$ üzerinde $F(x) = k/6$, $x \ge 6$ için $F(x) = 1$. @prop:bv-step-integrator gereğince $\int_0^6 x \, dF = (1 + 2 + \dots + 6)/6 = \frac72$.
2. Burada $\lfloor x \rfloor$ tek sayı iken $A(x) = 1$, çift sayı iken $A(x) = 0$ ve $f'(x) = -1/x^2$'dir. Böylece @eq:bv-abel, $\sum_{n = 1}^N (-1)^{n+1}/n = A(N)/N + \int_1^N A(x)/x^2 \, dx$ verir ve $0 \le A(N)/N \le 1/N$'dir.
3. Sol taraf $\frac12$, sağ taraf $0 \cdot \xi + 1 \cdot (1 - \xi)$'dir. Bu yüzden $\xi = \frac12$.
:::

::: answer chk:bv-riesz
1. $\alpha(0) = 0$, $0 < t < 1$ için $\alpha(t) = 1 + t$ ve $1 \le t \le 2$ için $\alpha(t) = t - 1$ alın. $0$'daki $1$ sıçraması $f(0)$'ı, $1$'deki $-2$ sıçraması $-2 f(1)$'i, $1$ eğimi $\int_0^2 f$'yi verir. Bu yüzden $\lVert \Lambda \rVert \le V_0^2(\alpha) = 1 + 2 + 2 = 5$. $f_k$, $[1 - 1/k, 1 + 1/k]$ dışında $1$ olsun; bu aralıkta $1$'de $-1$'e doğrusal olarak iner ve geri çıkar. O zaman $\lVert f_k \rVert_\infty = 1$ ve $\Lambda(f_k) \ge 5 - 2/k$. Bu yüzden $\lVert \Lambda \rVert = 5$.
2. $t > a$ için $h_{t, n}(a) = 1$'dir. Bu yüzden $\alpha(a) = 0$ ve $a < t \le b$ için $\alpha(t) = 1$: $a$'da $1$ büyüklüğünde tek bir sıçrama.
3. Doğrusallık, türevin doğrusallığıdır. $f_n(x) = \sin(n x)/n$ olsun. O zaman $\lVert f_n \rVert_\infty \le 1/n$ ve $f_n'(0) = 1$ olur, dolayısıyla hiçbir $|f'(0)| \le C \lVert f \rVert_\infty$ sınırı geçerli değildir.
:::

## Alıştırmalar

::: solution exr:bv-variations
1. $\cos x - \sin x$ türevi $\frac{\pi}{4}$ ve $\frac{5\pi}{4}$'te sıfır olur. Fonksiyon $1$'den $\sqrt2$'ye artar, $-\sqrt2$'ye düşer ve $1$'e çıkar. Böylece $V = (\sqrt2 - 1) + 2\sqrt2 + (1 + \sqrt2) = 4\sqrt2$.
2. Her $[k, k + 1)$ üzerinde $1$ artar, $1$, $2$ ve $3$'te $1$ düşer. Bu yüzden $V = 6$.
3. $\{-1, 0, 1\}$ bölüntüsü $2$ verir ve fonksiyon artandır, $f(1) - f(-1) = 2$. Bu yüzden $V = 2$.
4. Uçları sırayla rasyonel ve irrasyonel olan $m$ parça seçin. O zaman $V(f, P) = m$ olur, bu yüzden $V = \infty$.
5. $f \ge 0$ olduğundan her terim $|f(x_i) - f(x_{i-1})| \le f(x_i) + f(x_{i-1})$ sağlar. Bu yüzden $V(f, P) \le f(0) + f(1) + 2 \sum_{0 < i < m} f(x_i) \le 1 + 2 \sum_{n \ge 2} n^{-2}$. Her $n < N$ için $\frac1{n+1}$ ile $\frac1n$ arasına bir irrasyonel nokta, $\frac1N$'den önce de $0$ koyan bölüntüler $V(f, P) = 1 + 2 \sum_{n = 2}^{N} n^{-2}$ verir. Euler toplamı $\sum n^{-2} = \frac{\pi^2}{6}$ ile $V = 1 + 2 \sum_{n \ge 2} n^{-2} = \frac{\pi^2}{3} - 1$.
:::

::: solution exr:bv-rs-examples
1. $\int_0^2 x^2 \cdot 3x^2 \, dx = \frac{96}{5}$.
2. Basamak kısmının $1$, $2$ ve $3$'te $1$ sıçramaları vardır ve $1 + 2 + 3 = 6$ verir. Pürüzsüz kısım $\int_0^3 x \, dx = \frac92$ verir. İntegral $\frac{21}{2}$'dir.
3. @prop:bv-rs-additive ile aralığı $0$'da bölün: $-\int_{-1}^0 e^x \, dx + \int_0^1 e^x \, dx = -(1 - e^{-1}) + (e - 1) = e + e^{-1} - 2$.
4. İntegratör, $1$ ve $2$ noktalarında $1$ sıçraması olan bir basamak fonksiyonunun $x$'ten çıkarılmasıyla elde edilir. Bu yüzden integral $\int_0^2 x^2 \, dx - (1 + 4) = \frac83 - 5 = -\frac73$.
:::

::: solution exr:bv-jumps-example
1. Burada $f(1^-) = 1$, $f(1) = 2$ ve $f(1^+) = 3$ olduğundan tek sıçrama $\sigma(1) = 2$'dir. Sıçrama fonksiyonu $[0, 1)$ üzerinde $J = 0$, $J(1) = f(1) - f(1^-) = 1$ ve $(1, 2]$ üzerinde $J = 2$'dir. Sürekli kısım $f - J = x$'tir.
2. $y < x$ için $f(x) - f(y) = \sum_{k \colon y < r_k \le x} 2^{-k} \ge 0$. Bir $z$ noktası ve bir $N$ sabitleyin. $[0, 1]$ içinde $r_1, \dots, r_N$ noktalarından yalnızca sonlu sayıda vardır; bu yüzden $z$'ye yakın $y < z < x$ için $(y, x]$ bunların hiçbirini içermez, yalnızca $z = r_k$ ve $k \le N$ ise $z$'nin kendisi hariç. O zaman $f(x) - f(y)$ en çok $2^{-N}$, $z = r_k$ ise buna ek olarak $2^{-k}$'dır. $N \to \infty$ iken bu, $\sigma(r_k) = 2^{-k}$ ve irrasyonel $z$ için $\sigma(z) = 0$ olduğunu gösterir. $f(0) = 0$ olduğundan sıçrama fonksiyonu $J(x) = \sum_{r_k \le x} 2^{-k} = f(x)$ ve $f - J = 0$'dır. Fonksiyon, $(0, 1]$'in her rasyonel sayısında bir sıçraması olan saf bir sıçrama fonksiyonudur.
:::

::: solution exr:bv-algebra
1. $|f(x) g(x) - f(y) g(y)| \le |f(x)| \, |g(x) - g(y)| + |g(y)| \, |f(x) - f(y)|$. $P$'nin parçaları üzerinden toplayın ve supremum alın.
2. $|1/g(x) - 1/g(y)| = |g(y) - g(x)| / |g(x) g(y)| \le |g(x) - g(y)|/m^2$.
3. @exr:bv-lipschitz-composition gereğince $|f - g|$ sınırlı değişimlidir ve $BV[a, b]$ bir vektör uzayıdır.
4. $f_n = f$ ($[1/n, 1]$ üzerinde) ve $f_n = f(1/n)$ ($[0, 1/n]$ üzerinde) olsun. O zaman $f_n$, $[0, 1/n]$ üzerinde sabittir ve $[1/n, 1]$ üzerinde sürekli türevi vardır, bu yüzden $f_n \in BV[0, 1]$. $|f(x)| \le x$ olduğundan $\lVert f - f_n \rVert_\infty \le 2/n$ bulunur.
:::

::: solution exr:bv-lipschitz-composition
1. $|\varphi(f(x_i)) - \varphi(f(x_{i-1}))| \le L |f(x_i) - f(x_{i-1})|$. Toplayın ve supremum alın. $|y|$ ve $y^2$ fonksiyonları, $f$'nin değerlerini içeren sınırlı $[-B, B]$ aralığında sırasıyla $1$ ve $2B$ sabitleriyle Lipschitz'tir.
2. $x > 0$ için N1 kuralları türevi verir. $0$'da $f(h)/h = h \sin(1/h^2)$ oranı $0$'a yakınsar. $y_k = ((k + \frac12)\pi)^{-1/2}$ noktalarında $f(y_k) = (-1)^k/((k + \frac12)\pi)$ olur, bu yüzden @ex:bv-xsin örneğindeki gibi değişim en az $\sum_k 1/((k + \frac12)\pi) = \infty$'dur.
3. $x \ne 0$ için $g'(x) = 2x \sin^2(1/x) - \sin(2/x)$ ve $g'(0) = 0$ olduğundan $|g'| \le 3$ ve $g$ Lipschitz'tir. Karekök artandır. Ama $(h \circ g)(x) = x |\sin(1/x)|$, $x_k = 1/((k + \frac12)\pi)$ noktasında $x_k$ değerini, $1/(k\pi)$ noktasında $0$ değerini alır, bu yüzden değişimi en az $\sum_k x_k = \infty$'dur.
:::

::: solution exr:bv-jordan-examples
1. $v(x) = x + 1$. O zaman $p = \frac12 (x + 1 + |x| - 1) = \max(x, 0)$ ve $n = \frac12 (x + 1 - |x| + 1) = 1 + \min(x, 0)$.
2. Fonksiyon $[-2, -1]$ üzerinde $-2$'den $2$'ye artar, $[-1, 1]$ üzerinde $-2$'ye düşer ve $[1, 2]$ üzerinde $2$'ye çıkar. Bu yüzden üç aralıkta $v = f + 2$, $6 - f$ ve $10 + f$ olur. O zaman $p = f + 2$, $4$, $f + 6$ ve $n = 0$, $2 - f$, $4$.
3. Burada $[-1, 0)$ üzerinde $v = 0$, $v(0) = 1$ ve $(0, 1]$ üzerinde $v = 2$. Bu yüzden $[-1, 0)$ üzerinde $p = 0$, $[0, 1]$ üzerinde $p = 1$; $[-1, 0]$ üzerinde $n = 0$, $(0, 1]$ üzerinde $n = 1$. İkisi de $0$'da farklı taraflardan süreksizdir ve $p - n = f$.
:::

::: solution exr:bv-power-sine
1. $x_k = 1/((k + \frac12)\pi)$ noktalarında $|f_a(x_k)| = x_k^a \ge x_k$ olur ve işaretler sırayla değişir. @ex:bv-xsin örneğindeki gibi değişim en az $\sum_k x_k = \infty$'dur.
2. $[\varepsilon, 1]$ üzerinde $f_a'(x) = a x^{a-1} \sin(1/x) - x^{a-2} \cos(1/x)$, bu yüzden $|f_a'(x)| \le a x^{a-1} + x^{a-2}$. @eq:bv-variation-integral gereğince $V_\varepsilon^1(f_a) \le \int_0^1 (a x^{a-1} + x^{a-2}) \, dx = 1 + 1/(a - 1)$. İlk iç noktası $\varepsilon$ olan bir bölüntü en çok $|f_a(\varepsilon)| + V_\varepsilon^1(f_a) \le 2 + 1/(a - 1)$ verir.
3. $1/(2k\pi)$ noktalarında türev $-(2k\pi)^{2-a}$'dır ve $a < 2$ için sınırsızdır. $L$ sabitli bir Lipschitz fonksiyonun türevlenebildiği her yerde $|f'| \le L$'dir.
:::

::: solution exr:bv-floor-integral
1. İntegratör $1, \dots, n$ noktalarında $1$ sıçrar ve @prop:bv-step-integrator $1 + 2 + \dots + n$ verir.
2. @eq:bv-parts, $\int_0^n \lfloor x \rfloor \, dx = n \cdot n - \frac{n (n + 1)}{2} = \frac{n (n - 1)}{2}$ verir ve doğrudan $\sum_{k = 0}^{n - 1} k$ aynı sonucu verir.
3. $S = \sum_{k = 1}^{n} k^2$ ile basamak formülü $S$ verir. Kısmi integrasyonla bu, $n^3 - \int_0^n \lfloor x \rfloor \, 2x \, dx = n^3 - \sum_{k = 0}^{n - 1} k (2k + 1) = n^3 - 2 (S - n^2) - \frac{n(n - 1)}{2}$ olur. Bu yüzden $3S = n^3 + \frac32 n^2 + \frac12 n$ ve $S = n (n + 1)(2n + 1)/6$.
:::

::: solution exr:bv-cantor-integrals
1. Kısmi integrasyonla $m_1 = 1 \cdot c(1) - 0 - \int_0^1 c \, dx$. Simetri $\int_0^1 c(x) \, dx = \int_0^1 (1 - c(x)) \, dx$ verir, bu yüzden $\int_0^1 c = \frac12$ ve $m_1 = \frac12$.
2. Bunlar, $c = Tc$ sabit noktası için @eq:bv-cantor-equation içindeki birinci ve üçüncü durumdur.
3. $[\frac13, \frac23]$ üzerinde integratör sabittir. $\varphi(u) = u/3$ dönüşümü ve madde 2 şunu verir: $\int_0^{1/3} x^2 \, dc = \int_0^1 \frac{u^2}{9} \, d\big( \tfrac12 c(u) \big) = \frac{1}{18} m_2$. $\varphi(u) = \frac{2 + u}{3}$ dönüşümü $\int_{2/3}^1 x^2 \, dc = \frac{1}{18} \int_0^1 (2 + u)^2 \, dc = \frac{1}{18} (4 + 4 m_1 + m_2)$ verir. Toplayın ve $m_1 = \frac12$ koyun: $\frac{16}{18} m_2 = \frac{6}{18}$, yani $m_2 = \frac38$.
:::

::: solution exr:bv-compute
1. Hatalar aşağıdadır.

| $n$ | $\theta = 0$ | $\theta = \frac12$ | $\theta = 1$ |
|---|---|---|---|
| $300$ | $-0.0075$ | $-0.0025$ | $0.0025$ |
| $3000$ | $-0.00075$ | $-0.00025$ | $0.00025$ |
| $30000$ | $-0.000075$ | $-0.000025$ | $0.000025$ |

$0$ noktası bir ızgara noktasıdır. $0$'daki $\frac12$ sıçraması $[-h, 0]$ parçasına düşer; bu parçanın $-(1 - \theta) h$ etiketi $-\frac12 (1 - \theta) h$ hatasını getirir. Yoğunluk kısmı, $[0, 1]$ üzerinde $\frac12 x$'in bir Riemann toplamıdır ve hatası $\frac12 (\theta - \frac12) h$'dır. Toplam $(\theta - \frac34) h$'dır.

2. Orta nokta etiketleri, $c$'nin simetrisi sayesinde her $n = 3^k$ için yuvarlama hatası farkıyla $m_1 = 0.5$ verir. $m_2$ için orta nokta toplamları $0.374981$, $0.3749998$ ve $0.374999997$'dir. Sol ve sağ etiketler $m_1$'i $0.0062$, $0.00069$ ve $0.000076$ ile ıskalar; bunlar $\frac12 h$'a yakındır.
3. Farklar $0.049167$, $0.0049917$ ve $0.00049992$'dir. $1/N$'in altındadırlar ve $1/(2N)$'e yakındırlar.
:::

::: solution exr:bv-lean
`LocallyBoundedVariationOn f s` tanımı; `a`, `b` ve `a ∈ s`, `b ∈ s` ispatlarının bir fonksiyonudur. `s = Icc a b` için `s ∩ Icc a b` kümesi `Icc a b`'dir ve `Set.inter_self` kesişimi kaldırır.

```lean
import Mathlib

open Set

theorem monotone_bv (f : ℝ → ℝ) {a b : ℝ} (hab : a ≤ b)
    (hf : MonotoneOn f (Icc a b)) : BoundedVariationOn f (Icc a b) := by
  have h := hf.locallyBoundedVariationOn a b ⟨le_rfl, hab⟩ ⟨hab, le_rfl⟩
  rwa [inter_self] at h

theorem monotone_variation (f : ℝ → ℝ) {a b : ℝ} (hab : a ≤ b)
    (hf : MonotoneOn f (Icc a b)) :
    eVariationOn f (Icc a b) = ENNReal.ofReal (f b - f a) := by
  have h := hf.eVariationOn_eq (a := a) (b := b) ⟨le_rfl, hab⟩ ⟨hab, le_rfl⟩
  rwa [inter_self] at h

theorem lipschitz_bv (f : ℝ → ℝ) {C : NNReal} {a b : ℝ} (hab : a ≤ b)
    (hf : LipschitzOnWith C f (Icc a b)) : BoundedVariationOn f (Icc a b) := by
  have h := hf.locallyBoundedVariationOn a b ⟨le_rfl, hab⟩ ⟨hab, le_rfl⟩
  rwa [inter_self] at h
```
:::

::: solution exr:bv-jordan-minimal
1. $x < y$ olsun. $[x, y]$'nin her bölüntüsü için $|\Delta f_i| \le \Delta g_i + \Delta h_i$, bu yüzden $V_x^y(f) \le (g(y) - g(x)) + (h(y) - h(x))$. $v(y) - v(x) = V_x^y(f)$ (@prop:bv-additive) ve @eq:bv-jordan eşitliği şunu verir:
$$ \begin{aligned} p(y) - p(x) &= \tfrac12 \big( V_x^y(f) + f(y) - f(x) \big) \\ &\le \tfrac12 \big( (g(y) - g(x)) + (h(y) - h(x)) + (g(y) - g(x)) - (h(y) - h(x)) \big) , \end{aligned} $$
bu da $g(y) - g(x)$'tir. Bu yüzden $g - p$ artandır ve $h - n = g - p - f(a)$ da artandır.
2. Madde 1, $x = a$ ve $y = b$ ile $V_a^b(f) \le (g(b) - g(a)) + (h(b) - h(a))$ verir. $(p, n)$ çifti eşitliği verir, çünkü $p(b) + n(b) = v(b)$ ve $p(a) = n(a) = 0$.
:::

::: solution exr:bv-common-discontinuity
1. $1$, bir $[x_{j-1}, x_j]$ parçasının içinde olsun, $x_{j-1} < 1 < x_j$. O zaman $\Delta \alpha_j = 1$, diğer parçalarda $\Delta \alpha_i = 0$ ve $S = f(t_j)$. $t_j = x_{j-1}$ etiketi $0$, $t_j = x_j$ etiketi $1$ verir. Böyle bölüntüler her incelikte vardır, bu yüzden toplamların limiti yoktur.
2. $1 = x_j$ ise $\Delta \alpha_i \ne 0$ olan tek parça $[x_{j-1}, 1]$'dir ve orada $f = 0$'dır. Bu yüzden her toplam $0$'dır.
3. $\delta$, @def:bv-rs-integral içinde $\varepsilon$ için seçilen sayı olsun ve $P_\varepsilon$'un inceliği $\delta$'dan küçük olsun. $P_\varepsilon$'un her inceltmesinin inceliği $\delta$'dan küçüktür, bu yüzden toplamları integralin $\varepsilon$ yakınındadır.
:::

::: solution exr:bv-cantor-holder
1. @eq:bv-cantor-equation eşitliğinden tümevarımla, $c$ fonksiyonu $C_n$'nin her aralığında $2^{-n}$ artar ve @prop:bv-cantor-function içindeki 2. madde gereğince boşluklarda sabittir. Uzunluğu $3^{-n}$ olan bir $I$ aralığı $C_n$'nin en çok iki aralığıyla kesişir, çünkü aralarındaki boşlukların uzunluğu en az $3^{-n}$'dir. Bu yüzden $c$, $I$ üzerinde en çok $2 \cdot 2^{-n}$ değişir.
2. $0 < |x - y| \le 1$ olsun ve $3^{-n-1} < |x - y| \le 3^{-n}$ olacak şekilde $n \ge 0$ seçin. $3^s = 2$ olduğundan madde 1 $|c(x) - c(y)| \le 2 \cdot 2^{-n} = 2 \cdot 2 \cdot (3^{-n-1})^s < 4 |x - y|^s$ verir.
3. $3^{-n}$ sayısının üçlü basamakları ilk $n$ basamakta $0$, sonra $2$'dir, bu yüzden $c(3^{-n}) = 2^{-n} = (3^{-n})^s$. $r > s$ için $K 3^{-nr}$ sınırı, büyük $n$ için $3^{-ns}$'den küçüktür.
:::

::: solution exr:bv-helly-convergence
1. Sabit bir $P$ bölüntüsü için $V(\alpha, P) = \lim_n V(\alpha_n, P) \le M$.
2. @prop:bv-rs-additive gereğince $\int_a^b f \, d\beta - S(f, \beta, P, t) = \sum_i \int_{x_{i-1}}^{x_i} (f - f(t_i)) \, d\beta$. $i$. parçada $|f - f(t_i)| \le \omega(\delta)$ olur, bu yüzden @prop:bv-rs-bound içindeki 1. madde $i$. terimi $\omega(\delta) V_{x_{i-1}}^{x_i}(\beta)$ ile sınırlar. @prop:bv-additive ile toplayın.
3. $\varepsilon > 0$ olsun ve $\omega(\delta) M < \varepsilon$ olacak şekilde $P$ seçin. Madde 2 ve madde 1 gereğince $\int f \, d\alpha_n$ ve $\int f \, d\alpha$, sırasıyla $S(f, \alpha_n, P, t)$ ve $S(f, \alpha, P, t)$'nin $\varepsilon$ yakınındadır. Sonlu toplamlar $n \to \infty$ iken yakınsar, bu yüzden $\limsup_n \big| \int f \, d\alpha_n - \int f \, d\alpha \big| \le 2 \varepsilon$.
4. $\alpha_n(x) = -n^2 x$ ($[0, \frac1n]$ üzerinde), $\alpha_n(x) = -n^2 (\frac2n - x)$ ($[\frac1n, \frac2n]$ üzerinde) ve $\alpha_n = 0$ ($[\frac2n, 1]$ üzerinde) olsun. O zaman her $x$ için $\alpha_n(x) \to 0$. $f(x) = x$ ile $\frac1n$ ve $\frac2n$'de bölmek $\int_0^1 x \, d\alpha_n = -n^2 \cdot \frac{1}{2n^2} + n^2 \cdot \frac{3}{2n^2} = 1$ verir. Burada $V_0^1(\alpha_n) = 2n$.
:::

::: solution exr:bv-helly
1. $g_n(d)$ değerleri $[0, M]$ içindedir, bu yüzden @prop:asc-diagonal sayılabilir $D$ kümesine uygulanır. Artan fonksiyonların limitleri artandır, bu yüzden $\varphi$, $D$ üzerinde artandır.
2. Alt diziyi $(g_k)$ ile yazın. $x \in (a, b)$, $G$'nin bir süreklilik noktası olsun ve $d, d' \in D$ için $d < x < d'$ olsun. O zaman $g_k(d) \le g_k(x) \le g_k(d')$, bu yüzden $\varphi(d) \le \liminf g_k(x) \le \limsup g_k(x) \le \varphi(d')$. Burada $\varphi(d) = G(d)$ ve $\varphi(d') \le G(d')$. $D$ içinden $d \uparrow x$ ve $d' \downarrow x$ iken iki sınır da $G(x)$'e yakınsar. $a$ ve $b$ uçları $D$ içindedir.
3. $G$ fonksiyonu artandır, bu yüzden en çok sayılabilir sayıda süreksizlik noktası vardır. Bu noktalarda $g_k(x)$ değerleri sınırlıdır ve @prop:asc-diagonal, bu alt dizinin orada da yakınsayan bir alt dizisini verir.
4. @thm:bv-jordan gereğince $f_n = f_n(a) + p_n - n_n$ ve $p_n$, $n_n$ artandır, $0 \le p_n, n_n \le v_n(b) \le M$. Önce $f_n(a)$'nın yakınsadığı, sonra $p_n$'nin her yerde yakınsadığı, sonra $n_n$'nin her yerde yakınsadığı bir alt dizi seçin. Bu alt dizi boyunca $f_n$ her noktada yakınsar ve limit $f$, @exr:bv-helly-convergence içindeki madde 1'deki gibi $V_a^b(f) \le M$ sağlar.
:::

::: solution exr:bv-riesz
1. $f = 1$ seçimi $\gamma(b) - \gamma(a) = 0$ verir. $t \in [a, b)$ ve $t + 1/n \le b$ olsun ve $h = h_{t, n}$ yazın. $\int h \, d\gamma$ integrali @thm:bv-rs-exists gereğince vardır, bu yüzden @thm:bv-parts gereğince $\int \gamma \, dh$ de vardır ve onu $t$ ile $t + 1/n$'yi içeren bölüntüler boyunca hesaplayabiliriz. $[t, t + 1/n]$ dışındaki parçalar $0$ katkı verir, çünkü orada $h$ sabittir. İçeride $\Delta h_i = -n \Delta x_i$ olur, bu yüzden toplam, $\gamma$'nın bir Riemann toplamının $-n$ katıdır. $\gamma$ fonksiyonu iki artan fonksiyonun farkıdır, bu yüzden Riemann integrallenebilirdir (@thm:monotone-integrable) ve $\int_a^b \gamma \, dh = -n \int_t^{t + 1/n} \gamma \, dx$. $h(a) = 1$ ve $h(b) = 0$ ile @eq:bv-parts şunu verir:
$$ 0 = \int_a^b h \, d\gamma = -\gamma(a) + n \int_t^{t + 1/n} \gamma \, dx . $$
$n \to \infty$ iken $\gamma$'nın $[t, t + 1/n]$ üzerindeki ortalaması $\gamma(t^+)$ değerine yakınsar. Bu yüzden $\gamma(t^+) = \gamma(a)$.
2. $\gamma = \alpha - \beta$ olsun. O zaman $\gamma(a) = 0$ ve $\gamma$, $(a, b)$ üzerinde sağdan süreklidir, bu yüzden madde 1, $a < t < b$ için $\gamma(t) = \gamma(t^+) = 0$ verir ve $\gamma(b) = \gamma(a) = 0$.
3. $a < t < b$ olsun. $|h_{s, n} - h_{t, n}| \le n |s - t|$ sınırı $\Lambda(h_{s, n}) \le \Lambda(h_{t, n}) + n |s - t| \Lambda(1)$ verir. $\alpha(s) \le \Lambda(h_{s, n})$ olduğundan $s \downarrow t$ iken her $n$ için $\alpha(t^+) \le \Lambda(h_{t, n})$ olur, bu yüzden $\alpha(t^+) \le \alpha(t)$. Fonksiyon artandır, bu yüzden $\alpha(t^+) = \alpha(t)$.
4. @thm:bv-riesz ispatında hem $\alpha^+$ hem $\alpha^-$, madde 3 gereğince normalleştirilmiştir. Bu yüzden $\alpha = \alpha^+ - \alpha^-$ normalleştirilmiştir ve $V_a^b(\alpha) = \lVert \Lambda \rVert$. Madde 2 gereğince bu, tek normalleştirilmiş integratördür.
:::

::: solution exr:bv-young
1. Orta noktası $u$ olan bir $[x, y]$ parçasında $S_{n+1}$ toplamının terimleri $f(x)(g(u) - g(x)) + f(u)(g(y) - g(u))$, $S_n$'nin terimi $f(x)(g(y) - g(x))$'tir. Fark $(f(u) - f(x))(g(y) - g(u))$'dur.
2. $2^n$ terimin her biri en çok $K 2^{-(n+1)\beta} \cdot K 2^{-(n+1)\eta} \le K^2 2^{-n(\beta + \eta)}$'dir. Bu yüzden $|S_{n+1} - S_n| \le K^2 2^{-n(\beta + \eta - 1)}$. Bu, oranı $1$'den küçük geometrik bir sınırdır, bu yüzden $(S_n)$ bir Cauchy dizisidir.
3. $f(x_{i-1}) \Delta f_i = \frac12 \big( f(x_i)^2 - f(x_{i-1})^2 \big) - \frac12 (\Delta f_i)^2$ eşitliğinden şu sonuç bulunur:
$$ S_n = \tfrac12 \big( f(1)^2 - f(0)^2 \big) - \tfrac12 \sum_i (\Delta f_i)^2 , $$
ve $\beta > \frac12$ için $\sum_i (\Delta f_i)^2 \le 2^n K^2 2^{-2n\beta} \to 0$.
4. @exr:fs-takagi-modulus ile $m = n$ için her $|\Delta T_i| \le (n + 1) 2^{-n}$. Bu yüzden $\sum_i (\Delta T_i)^2 \le (n + 1)^2 2^{-n} \to 0$ ve madde 3'teki özdeşlik, $T(0) = T(1) = 0$ olduğundan $S_n \to \frac12 (T(1)^2 - T(0)^2) = 0$ verir.
:::
