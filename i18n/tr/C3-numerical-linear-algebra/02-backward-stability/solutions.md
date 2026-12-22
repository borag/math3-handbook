---
title: Çözümler
source: content/C3-numerical-linear-algebra/02-backward-stability/solutions.md
source_hash: "6d8bbeed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bks-opening
1. $m_1 = 4$ ve $S_1 = 0$. $x_2 = 7$ için: $d_2 = 3$, $m_2 = 5.5$ ve $S_2 = 3 \cdot 1.5 = 4.5$. $x_3 = 13$ için: $d_3 = 7.5$, $m_3 = 8$ ve $S_3 = 4.5 + 7.5 \cdot 5 = 42$. $x_4 = 16$ için: $d_4 = 8$, $m_4 = 10$ ve $S_4 = 42 + 8 \cdot 6 = 90$.
2. $S_4 = 90$ ve $n m^2 = 4 (10^8 + 10)^2$, bu yüzden $\kappa = \sqrt{1 + 4 (10^8 + 10)^2 / 90} \approx 2.108 \cdot 10^7$.
3. Varyans yalnızca $x_i - m$ sapmalarına bağlıdır ve bir kaydırma onları değiştirmez. Koşul sayısı, $n m^2 / S_n$ terimi aracılığıyla aritmetik ortalamaya bağlıdır ve bir kaydırma ortalamayı değiştirir.
:::

::: answer chk:bks-model
1. $u = 2^{-4} = 0.0625$. En büyük sayı $(2 - 2^{-3}) \cdot 2^3 = 15$, en küçük pozitif normal sayı $2^{-2} = 0.25$'tir.
2. $2^{11}$ ile $2^{12}$ arasında aralık 2'dir. Bu yüzden $2049$, $2048$ ile $2050$ arasında bir eşitliktir ve son biti 0 olan $2048$'e yuvarlanır. $2050$ biçimin içindedir. $2051$, $2050$ ile $2052$ arasında bir eşitliktir ve $2052$'ye yuvarlanır. Eşitlik durumları $2049$ ve $2051$'dir.
3. @lem:bks-gamma-rules içindeki 2. madde $(1 + \theta_2)(1 + \theta_3) = 1 + \theta_5$ verir, sonra $(1 + \theta_5)/(1 + \theta_1) = 1 + \theta_6$ olur. Böylece $\lvert \theta_6 \rvert \le \gamma_6 = 6/(2048 - 6) \approx 2.94 \cdot 10^{-3}$.
:::

::: answer chk:bks-products
1. İlk iki terim 7 toplamanın hepsinden geçer, $i \ge 2$ için $i$. terim $9 - i$ toplamadan geçer. Sayılar $7, 7, 6, 5, 4, 3, 2, 1$'dir. Bir iç çarpımda son terim $\gamma_2$ sabitini alır: biri çarpım, biri toplama için iki çarpan. Düz bir toplamda $\gamma_1$ alır.
2. $\lvert A \rvert \, \lvert B \rvert = 2 - 10^{-8}$ ve $AB = 10^{-8}$. Bu yüzden @eq:bks-matmul, $\gamma_2 (2 - 10^{-8})/10^{-8} \approx 4 \cdot 10^8 u \approx 4.4 \cdot 10^{-8}$ bağıl hataya izin verir.
3. $(256/32)^{\log_2 12} = 12^3 = 1728$ ve $32^2 + 5 \cdot 32 = 1184$, yani köşeli parantezin içi $1728 \cdot 1184 - 5 \cdot 256 = 2\,044\,672$ olur. Klasik yöntemin sabiti $256^2 = 65\,536$'dır.
:::

::: answer chk:bks-stability
1. $J = \begin{bmatrix} 1 & -1 \end{bmatrix}$ matrisinin $\infty$-normundan $\mathbb{R}$'ye operatör normu 2'dir. $\lVert x \rVert_\infty = 1$ ve $f(x) = 10^{-6}$ ile $\kappa = 2 \cdot 10^6$ buluruz.
2. $\operatorname{fl}(x_1 + x_2) = x_1 (1 + \delta) + x_2 (1 + \delta) = f(x + \Delta x)$ ve $\Delta x = \delta x$, yani $\varepsilon = u$ ve $\Delta y = 0$. $f$ doğrusal olduğundan $C$ sabiti 0'dır ve teorem, $\kappa = 2 \lVert x \rVert_\infty / \lvert x_1 + x_2 \rvert$ ile $\kappa u$ bağıl hatasını verir. Gerçek bağıl hata $\lvert \delta \rvert \le u$'dur. Dolayısıyla $x_1$ ve $x_2$ ters işaretliyse sınır kötümserdir.
3. Evet: $\det \hat{A} = -2^{-104} \ne 0$. $\hat{A}$'nın rankı en çok bir olan matrislere uzaklığı $\sigma_2(\hat{A}) = \lvert \det \hat{A} \rvert / \sigma_1(\hat{A}) \approx 2^{-105}$'tir, çünkü $\sigma_1(\hat{A}) \approx 2$. Yani rankı bir olan bir matris $\hat{A}$'ya yaklaşık $2^{-105}$ kadar yakındır, ama geriye doğru kararlılık kesin bir eşitlik ister ve hiçbir rankı bir olan matris $\hat{A}$'ya eşit değildir.
:::

::: answer chk:bks-backward-error
1. $r = (0.01, 0.01)$, $E \lvert y \rvert + f = (5.99, 13.99)$ ve $D_2 = I$. Böylece $D_1 = \operatorname{diag}(0.01/5.99, 0.01/13.99)$, $\Delta A$'nın satırları $(1, 2) \cdot 0.01/5.99$ ve $(3, 4) \cdot 0.01/13.99$, ve $\Delta b = -(3 \cdot 0.01/5.99, 7 \cdot 0.01/13.99)$ olur. 1. satırda $(b + \Delta b)_1 - ((A + \Delta A) y)_1 = 0.01 - 0.01 (3 + 2.99)/5.99 = 0$. 2. satır da $13.99 = 7 + 6.99$ ile aynıdır.
2. Paydalar $\lVert A \rVert \, \lVert y \rVert \le \lVert A \rVert \, \lVert y \rVert + \lVert b \rVert$ eşitsizliğini sağlar, bu da ilk eşitsizliği verir. İkincisi için, her $i$ için $(\lvert A \rvert \, \lvert y \rvert + \lvert b \rvert)_i \le \lVert A \rVert_\infty \lVert y \rVert_\infty + \lVert b \rVert_\infty$. $\lvert r_i \rvert = \lVert r \rVert_\infty$ olan $i$ numaralı satırı alın. O zaman $\omega(y) \ge \lvert r_i \rvert / (\lvert A \rvert \, \lvert y \rvert + \lvert b \rvert)_i \ge \eta(y)$. $b_i = 0$ ve tüm $j$ için $a_{ij} y_j = 0$ olan bir satırda $r_i \ne 0$ ise $\omega(y) = \infty$ olur.
3. $\operatorname{cond}(A) \le \kappa_\infty(A) = 10^{12}$, yani $\omega(y) \operatorname{cond}(A) \le 2.2 \cdot 10^{-4}$. O zaman @eq:bks-omega-forward, bağıl hatanın en çok $400 u / (1 - 2.2 \cdot 10^{-4}) \approx 4.4 \cdot 10^{-14}$ olduğunu verir. $2u$ kadar bir norm bazında geri hata ise yalnızca yaklaşık $4 \cdot 10^{12} u \approx 4.4 \cdot 10^{-4}$ verirdi.
:::

::: answer chk:bks-triangular
1. $T^{-1}$'in satırları $(1, 0)$ ve $(-10^6, 1)$'dir, yani $\kappa_\infty(T) = (10^6 + 1)^2 \approx 10^{12}$. $\lvert T^{-1} \rvert \, \lvert T \rvert$ matrisinin satırları $(1, 0)$ ve $(2 \cdot 10^6, 1)$'dir, yani $\operatorname{cond}(T) = 2 \cdot 10^6 + 1$. $x = (1, -10^6)$ için $\lvert T \rvert \, \lvert x \rvert = (1, 2 \cdot 10^6)$ ve $\lvert T^{-1} \rvert (1, 2 \cdot 10^6) = (1, 3 \cdot 10^6)$, yani $\operatorname{cond}(T, x) = 3$.
2. @eq:bks-triangular-backward içinde sağ taraf değişmez. @eq:cond-componentwise-bound içindeki 2 çarpanı $A$ ve $b$'nin iki pertürbasyonundan gelir; burada yalnızca $T$ değişir.
3. Sınır $\gamma_n \operatorname{cond}(T) < 1$ ister. Bu $n = 10$, $20$ ve $40$ için sağlanır ve $2.46u$, $2.86u$ ile $24.9u$ hataları $\gamma_n \operatorname{cond}(T, x)$'in altında kalır. $n = 60$ için $\gamma_{60} \operatorname{cond}(T) \approx 1.7 \cdot 10^4$, yani önerme hiçbir sınır vermez.
:::

::: answer chk:bks-precision
1. Çarpımlar $\hat{z} = (1, 2, 3)$ ve kısmi toplamlar $\hat{s} = (1, 3, 6)$'dır. Yürüyen sınır $u (1 + 3 + 6 + 1 + 2 + 3) = 16 u$'dur. Bütün işlemler kesin olduğundan gerçek hata 0'dır.
2. $2049 = 2^{11} + 1$ sayısı 12 bit ister, yani yarım duyarlığın içermediği ilk tam sayıdır. $p$ bitlik bir biçimde $2^p + 1$, $2^p$ ile $2^p + 2$ arasında bir eşitliktir ve $2^p$'ye yuvarlanır. Bu yüzden birlerin toplamı $2^p$'de durur.
3. Komşular $2048$ ve $2050$'dir ve $2049$ tam ortadadır. Her birinin olasılığı $\frac12$'dir ve beklenen değer $\frac12 (2048 + 2050) = 2049$'dur.
:::

## Alıştırmalar

::: solution exr:bks-formats-by-hand
1. $u = 2^{-11} \approx 4.88 \cdot 10^{-4}$. En büyük sayı $(2 - 2^{-10}) \cdot 2^{15} = 65\,504$, en küçük pozitif normal sayı $2^{-14} \approx 6.10 \cdot 10^{-5}$'tir.
2. $u = 2^{-8} \approx 3.91 \cdot 10^{-3}$. En büyük sayı $(2 - 2^{-7}) \cdot 2^{127} \approx 3.39 \cdot 10^{38}$, en küçük pozitif normal sayı $2^{-126} \approx 1.18 \cdot 10^{-38}$'dir.
3. Yarım duyarlıkta $70\,000$, $65\,504 + 16$'nın, yani en büyük sayının yarım aralık üstünün üzerindedir; bu yüzden $\infty$'a taşar. $2047 < 2^{11}$, 11 bitlik bir tam sayıdır, yani yarım duyarlık onu kesin olarak saklar. bfloat16'da $2^{16}$ ile $2^{17}$ arasındaki aralık $2^9 = 512$'dir ve $70\,000/512 \approx 136.7$, bu yüzden bfloat16 $137 \cdot 512 = 70\,144$ saklar. $2^{10}$ ile $2^{11}$ arasındaki aralık 8'dir, bu yüzden $2047$, $2048$ olur. `TestExerciseNumbers` testi aralıkları kontrol eder.
:::

::: solution exr:bks-tenth
1. $0.1 = 1.100110011001100\ldots_2 \cdot 2^{-4}$ ve periyot $1100$'dür. Yarım duyarlık noktadan sonra 10 bit tutar, $1.1001100110$, ve sonraki bit 0'dır, bu yüzden aşağı yuvarlanıp $819/8192$ olur. bfloat16 7 bit tutar, $1.1001100$, ve sonraki bitler $11\ldots$'dir, bu yüzden yukarı yuvarlanıp $1.1001101_2 \cdot 2^{-4} = 205/2048$ olur.
2. Yarım duyarlıkta $(819/8192 - 1/10)/(1/10) = -1/4096 = -u/2$. bfloat16'da bağıl hata $1/1024 = u/4$'tür.
3. $\operatorname{fl}(0.2) = 819/4096$, yani kesin toplam $2457/8192$'dir. $\frac14$ ile $\frac12$ arasında aralık $2^{-12} = 2/8192$'dir, bu yüzden toplam $2456/8192$ ile $2458/8192$ arasında bir eşitliktir. Eşitlik durumunda anlamlı kısmı çift olan komşuya yuvarlanır: $1228 \cdot 2^{-12} = 307/1024$. Ama $\operatorname{fl}(0.3) = 1229/4096$, yani eşitlik bir son basamak birimi kadar bozulur.
:::

::: solution exr:bks-variance-decimal
1. $10\,201$, $10\,404$ ve $10\,609$ kareleri $1.020 \cdot 10^4$, $1.040 \cdot 10^4$ ve $1.061 \cdot 10^4$'e yuvarlanır. Toplamları $3.121 \cdot 10^4$'tür. Aritmetik ortalama $306/3 = 102$ ve $3 \cdot \operatorname{fl}(102^2) = 3.120 \cdot 10^4$'tür. Bu yüzden tek geçişli formül $10/2 = 5$ verir.
2. İki geçiş: $-1$, $0$ ve $1$ sapmaları kesindir ve $(1 + 0 + 1)/2 = 1$. Welford: $m_1 = 101$, $S_1 = 0$; sonra $d_2 = 1$, $m_2 = 101.5$, $S_2 = 0.5$; sonra $d_3 = 1.5$, $m_3 = 102.0$, $S_3 = 0.5 + 1.5 \cdot 1 = 2.0$. Yani $s^2 = 1$.
3. $\kappa = \sqrt{1 + 3 \cdot 102^2/2} = \sqrt{15\,607} \approx 124.9$, yani $\kappa u \approx 0.062$ ve $\kappa^2 u \approx 7.8$. Tek geçişli yöntemin hatası olan 4, $\kappa^2 u$ büyüklüğündedir. Diğer iki algoritma burada kesindir ve sınırlarının çok içindedir.
:::

::: solution exr:bks-gamma-numbers
1. $\gamma_n = nu/(1 - nu) \le 2nu$ eşitsizliği $1 - nu \ge \frac12$ olduğunda geçerlidir. $\gamma_n \le 1.01\,nu$ eşitsizliği $1/(1 - nu) \le 1.01$ olduğunda, yani $nu \le 1/101 \approx 0.0099$ olduğunda geçerlidir.
2. Yarım duyarlıkta $\gamma_{186} = 186/(2048 - 186) \approx 0.0999$ ve $\gamma_{187} \approx 0.1005$, yani $n = 186$. bfloat16'da $\gamma_{23} = 23/233 \approx 0.0987$ ve $\gamma_{24} = 24/232 \approx 0.1034$, yani $n = 23$. `TestExerciseNumbers` testi ikisini de kontrol eder.
3. $nu = 10^4/2048 \approx 4.9 > 1$, bu yüzden $\gamma_n$ tanımsızdır ve @prop:bks-dot-order hiçbir şey vaat etmez. İkişerli toplamanın sabiti $\gamma_{15} \approx 7.4 \cdot 10^{-3}$'tür, çünkü $\lceil \log_2 10^4 \rceil + 1 = 15$.
:::

::: solution exr:bks-gamma-sharp
1. Binom teoremine göre $n \ge 2$ için $(1 + u)^n = 1 + nu + \binom{n}{2} u^2 + \ldots > 1 + nu$.
2. $(1 - u)^{-1} \ge 1 + u$, yani $(1 - u)^{-n} \ge (1 + u)^n \ge 1 + nu$. Bernoulli eşitsizliği $(1 - u)^n \ge 1 - nu$, $(1 - u)^{-n} \le 1/(1 - nu) = 1 + \gamma_n$ verir.
3. $nu \le \frac12$ için $(1 - u)^{-n} = 1 + nu + \frac{n(n + 1)}{2} u^2 + O(n^3 u^3)$ ve $\gamma_n = nu + n^2 u^2 + O(n^3 u^3)$. Fark $\frac{n(n - 1)}{2} u^2 + O(n^3 u^3) = O(n^2 u^2)$'dir.
:::

::: solution exr:bks-lean-gamma-two
```lean
import Mathlib

theorem gamma_two (u : ℝ) (h0 : 0 ≤ u) (h1 : 2 * u < 1) :
    (1 + u) ^ 2 - 1 ≤ 2 * u / (1 - 2 * u) := by
  rw [le_div_iff₀ (by linarith)]
  nlinarith [sq_nonneg u, mul_nonneg h0 (sq_nonneg u)]

theorem two_roundings (u d₁ d₂ : ℝ) (h0 : 0 ≤ u) (h1 : 2 * u < 1)
    (hd₁ : |d₁| ≤ u) (hd₂ : |d₂| ≤ u) :
    |(1 + d₁) * (1 + d₂) - 1| ≤ 2 * u / (1 - 2 * u) := by
  have e : (1 + d₁) * (1 + d₂) - 1 = d₁ + d₂ + d₁ * d₂ := by ring
  have h : |d₁ + d₂ + d₁ * d₂| ≤ (1 + u) ^ 2 - 1 := by
    calc |d₁ + d₂ + d₁ * d₂| ≤ |d₁| + |d₂| + |d₁ * d₂| := abs_add_three _ _ _
      _ = |d₁| + |d₂| + |d₁| * |d₂| := by rw [abs_mul]
      _ ≤ u + u + u * u := add_le_add (add_le_add hd₁ hd₂) (mul_le_mul hd₁ hd₂ (abs_nonneg _) h0)
      _ = (1 + u) ^ 2 - 1 := by ring
  rw [e]
  exact h.trans (gamma_two u h0 h1)
```
İlk ispat, `le_div_iff₀` ile $1 - 2u > 0$ ile çarpar. Eşitsizlik o zaman $(2u + u^2)(1 - 2u) \le 2u$, yani $-3u^2 - 2u^3 \le 0$ olur ve `nlinarith` bunu $u^2 \ge 0$ ve $u \cdot u^2 \ge 0$ ile ispatlar. İkinci ispat çarpımı açar, üç terimi üçgen eşitsizliğiyle sınırlar ve böylece birinci teoremin sınırladığı en büyük çarpım $(1 + u)^2$'ye indirger.
:::

::: solution exr:bks-sum-order
1. $\hat{s}_k$ kısmi toplamı, $k = 2, \dots, n$ için bir $1 + \delta_k$ çarpanıyla çarpılır. $x_1$ ve $x_2$ terimleri $n - 1$ toplamanın hepsinden geçer, $i \ge 2$ için $x_i$ ise $n + 1 - i$ toplamadan geçer. @lem:bks-gamma-rules sonucuna göre $\hat{s} = \sum_i x_i (1 + \theta^{(i)})$ ve $i = 1$ için $\lvert \theta^{(i)} \rvert \le \gamma_{n - 1}$, $i \ge 2$ için $\gamma_{n + 1 - i}$'dir. Üçgen eşitsizliği sınırı verir.
2. $\gamma_{n - 1}, \gamma_{n - 1}, \gamma_{n - 2}, \dots, \gamma_1$ ağırlıkları azalır. Yeniden düzenleme eşitsizliğine göre, ağırlıkların $\lvert x_i \rvert$ ile çarpımlarının toplamı, en büyük ağırlıklar en küçük $\lvert x_i \rvert$ ile buluştuğunda, yani $\lvert x_i \rvert$'nin artan sırasında en küçüktür.
3. Küçük uçtan: $0.004 + 0.004 = 0.008$ ve böyle devam edip $0.040$'a kadar, hepsi kesin. Sonra $1 + 0.04 = 1.04$, kesin toplam. Büyük uçtan: $1 + 0.004 = 1.004$, $1.00$'a yuvarlanır ve bu on kez olur, yani sonuç $0.04$ hatayla $1.00$'dır.
:::

::: solution exr:bks-running-sum
1. Modelin ikinci biçimine göre $\hat{s}_i (1 + \eta_i) = \hat{s}_{i - 1} + x_i$, yani $i \ge 2$ için $\hat{s}_i = \hat{s}_{i - 1} + x_i - \eta_i \hat{s}_i$ ve $\hat{s}_1 = x_1$. Bunları toplamak $\hat{s}_n = s - \sum_{i = 2}^{n} \eta_i \hat{s}_i$ verir ve $\lvert \eta_i \rvert \le u$ sınırı verir.
2. $\lvert \hat{s}_i \rvert \le (1 + \gamma_{i - 1}) \sum_{j \le i} \lvert x_j \rvert$ ve $\sum_{i = 2}^{n} \sum_{j \le i} \lvert x_j \rvert \le (n - 1) \sum_j \lvert x_j \rvert$. Böylece yürüyen sınır en çok $(n - 1) u (1 + \gamma_{n - 1}) \sum_j \lvert x_j \rvert = \gamma_{n - 1} \sum_j \lvert x_j \rvert$ olur, çünkü $(n - 1) u (1 + \gamma_{n - 1}) = \gamma_{n - 1}$.
3. Kısmi toplamlar $-1, 0, -1, 0, \dots$'dır ve hepsi kesindir. Yürüyen sınır, 3'ten $n - 1$'e kadar tek sayı olan $i$'lerden gelen $u (n/2 - 1)$'dir. Önsel sınır $\gamma_{n - 1} n \approx n^2 u$'dur. İkisi de gerçek hata olan 0'ın üstündedir, ama yürüyen sınır önsel sınırın yaklaşık $2n$'de biridir.
:::

::: solution exr:bks-mixed-example
1. $\Delta x = 0$ ve $\Delta y = (0, (x + 1) - \operatorname{fl}(x + 1))$ alın. O zaman $\hat{y} + \Delta y = f(x)$. Modele göre $\lvert (x + 1) - \operatorname{fl}(x + 1) \rvert \le u \lvert x + 1 \rvert \le u \lVert y \rVert_\infty$. Bu, $c = 1$ ile @eq:bks-mixed koşuludur.
2. $\hat{y} = (2^{-60}, 1)$, çünkü $1 + 2^{-60}$, 1'e yuvarlanır. İlk eleman $\tilde{x} = 2^{-60}$ olmasını gerektirir, o zaman $f(\tilde{x})$'in ikinci elemanı $1 + 2^{-60} \ne 1$ olur.
3. $J = (1, 1)^{\mathsf T}$ matrisinin normu 1'dir, yani $\kappa_f(x) = \lvert x \rvert / \max(\lvert x \rvert, \lvert x + 1 \rvert)$. $x = 2^{-60}$'ta $\kappa_f(x) \approx 2^{-60}$, ama bağıl hata yaklaşık $2^{-60}$'tır. O zaman @def:bks-mixed-stable $c \ge 1/u$ ister, yani algoritma ileri kararlı değildir. Karma kararlı bir algoritmanın hatası, @eq:bks-forward-from-backward içindeki ve $\kappa$'nın çarpmadığı $\varepsilon'$ terimini içerir.
:::

::: solution exr:bks-stochastic-mean
1. $\operatorname{E}[\operatorname{sr}(x)] = \bigl( b (x - a) + a (b - x) \bigr)/(b - a) = x$. Sonra $\operatorname{E}[\operatorname{sr}(x)^2] - x^2 = \bigl( b^2 (x - a) + a^2 (b - x) \bigr)/(b - a) - x^2 = (x - a)(b - x)$. Toplamı $b - a$ olan iki sayının çarpımı, ikisi de $(b - a)/2$ olduğunda en büyüktür.
2. Normal aralıkta $2^e \le \lvert x \rvert < 2^{e + 1}$ olan $x$ için aralık $b - a = 2^{e - p + 1} = 2u \cdot 2^e \le 2u \lvert x \rvert$'dir. Hata $x - a$ ya da $b - x$'tir ve ikisi de en çok $b - a$'dır.
3. $2049$, $2048$ ile $2050$'nin ortasındadır, yani olasılık $\frac12$'dir. Her adım 2048'i bağımsız olarak $\frac12$ olasılıkla geçer, yani adım sayısı ortalaması 2 olan geometrik dağılıma uyar.
:::

::: solution exr:bks-eta-by-hand
1. $Ay = (3.01, 2)$, yani $r = (-0.01, 0)$. $\lVert A \rVert_\infty = 3$ ile $\eta(y) = 0.01/(3 \cdot 1.01 + 3) = 1/603 \approx 1.658 \cdot 10^{-3}$. $\lvert A \rvert \, \lvert y \rvert + \lvert b \rvert$ vektörü $(6.01, 4)$'tür, yani $\omega(y) = 0.01/6.01 = 1/601 \approx 1.664 \cdot 10^{-3}$. `TestExerciseNumbers` testi ikisini de kontrol eder.
2. $D_1 = \operatorname{diag}(-1/601, 0)$ ve $D_2 = I$, yani $\Delta A$'nın satırları $-(2, 1)/601$ ve $(0, 0)$, $\Delta b = (3/601, 0)$'dır. 1. satırda $(A + \Delta A) y = 3.01 - 3.01/601$ ve $b + \Delta b = 3 + 3/601$ olur; $6.01/601 = 0.01$ olduğundan bunlar eşittir.
3. İleri hata $0.01$'dir. $A^{-1}$'in satırları $(1, -1)$ ve $(-1, 2)$'dir, yani $\kappa_\infty(A) = 9$ ve @eq:bks-eta-forward $(18/603)/(1 - 9/603) = 18/594 \approx 0.030$ verir. Ayrıca $\lvert A^{-1} \rvert \, \lvert A \rvert$ matrisinin satırları $(3, 2)$ ve $(4, 3)$'tür, yani $\operatorname{cond}(A) = 7$ ve $\operatorname{cond}(A, x) = 7$. O zaman @eq:bks-omega-forward $14/594 \approx 0.024$ verir, biraz daha keskin.
:::

::: solution exr:bks-triangular-two
1. $\hat{x}_1 = (b_1/t_{11})(1 + \delta_1)$, yani $t_{11} (1 + \delta_1)^{-1} \hat{x}_1 = b_1$ ve $(1 + \delta_1)^{-1} = 1 + \theta_1$. Sonra $\hat{x}_2 = \bigl( b_2 - t_{21} \hat{x}_1 (1 + \delta_2) \bigr)(1 + \delta_3)(1 + \delta_4)/t_{22}$, yani $t_{22} (1 + \delta_3)^{-1} (1 + \delta_4)^{-1} \hat{x}_2 + t_{21} (1 + \delta_2) \hat{x}_1 = b_2$. Bu, $\Delta t_{21} = \delta_2 t_{21}$ ve $\Delta t_{22} = \theta_2 t_{22}$ verir.
2. Bir FMA ile $\operatorname{fl}(b_2 - t_{21} \hat{x}_1) = (b_2 - t_{21} \hat{x}_1)(1 + \delta_3)$ tek bir yuvarlama içerir. Böylece $\Delta t_{21} = 0$ olur ve $t_{22}$ hâlâ $\theta_2$ çarpanını alır.
3. Üç sınırın hepsi en çok $\gamma_2 \lvert t_{ij} \rvert$'dir, yani $\Delta b = 0$ ile $\lvert \Delta T \rvert \le \gamma_2 \lvert T \rvert$. @eq:bks-omega-def gereğince bu, $\omega_{\lvert T \rvert, 0}(\hat{x}) \le \gamma_2$ demektir; yani @eq:bks-triangular-backward sınırının $n = 2$ durumudur.
:::

::: solution exr:bks-eigen-backward
1. Koşul $\Delta A \, y = \lambda y - Ay = r$'dir. O zaman $\lVert r \rVert_2 \le \lVert \Delta A \rVert_2 \lVert y \rVert_2$, yani $\lVert \Delta A \rVert_2 \ge \lVert r \rVert_2 / \lVert y \rVert_2$. $\Delta A = r y^* / (y^* y)$ matrisi $\Delta A \, y = r$ verir ve @lem:cond-rank-one gereğince normu $\lVert r \rVert_2 \lVert y \rVert_2 / \lVert y \rVert_2^2 = \lVert r \rVert_2 / \lVert y \rVert_2$'dir.
2. $\lVert \lambda y - Ay \rVert_2$, $\lambda y$ vektörü $Ay$'nin $y$'den geçen doğru üzerindeki ortogonal izdüşümü olduğunda, yani $y^* (\lambda y - Ay) = 0$ olduğunda en küçüktür. Böylece $\lambda = y^* A y / y^* y$.
3. $(A - \lambda I + \Delta A) y = 0$ olduğunda çift $(A - \lambda I) y = 0$ denklemini sağlar. Bu, $A - \lambda I$ matrisi, $b = 0$, $f = 0$ ve $\lVert E \rVert_2 = 1$ ile @thm:bks-rigal-gaches teoremidir. Artığı $0 - (A - \lambda I) y = r$'dir ve teorem $\lVert r \rVert_2 / \lVert y \rVert_2$ verir.
:::

::: solution exr:bks-blocked-dot
1. $x_i y_i$ terimi çarpımından bir çarpan, bloğundaki toplamalardan en çok $b - 1$ ve blok toplamlarının toplamalarından en çok $k - 1$ çarpan alır. Yani en çok $b + k - 1$ çarpan taşır ve @lem:bks-gamma-rules, $\lvert \theta^{(i)} \rvert \le \gamma_{b + k - 1}$ verir. Üçgen eşitsizliği sınırı verir.
2. $b + n/b - 1$, aritmetik ve geometrik ortalama eşitsizliğine göre $b = n/b$ olduğunda en küçüktür. O zaman $b = \sqrt n$ ve sabit $2\sqrt n - 1$'dir.
3. $n = 10^6$ için sabitler $10^6$, $1999$ ve $21$'dir. Hiçbiri @fig:bks-dot-error içindeki resmi betimlemez. Soldan sağa toplamanın hatası $n = 10^6$'da $3\sqrt n \, u \approx 3000u$'dur ve ikişerli toplam $2u$'nun altında kalır. Bunlar `TestDotError` testindekinden başka rastgele verilerdir, bu yüzden sabit @sec:bks-products içindeki $2.44$'ten farklıdır. Sınırlar en kötü durumu kapsar ve gerçekte oluşan hatalar, @prop:bks-probabilistic önermesinin açıkladığı gibi, $\sqrt n \, u$ gibi davranır.
:::

::: solution exr:bks-kahan-determinant
1. FMA, $w - bc$ kesin değerinin tek bir yuvarlamasıyla $\operatorname{fl}(-bc + w)$ hesaplar. Bu değer $F$ içindedir, yani yuvarlama onu değiştirmez.
2. $f = (ad - w)(1 + \varepsilon_1)$. $ad - w + e = ad - bc = x$ olduğundan $f + e = x + (ad - w) \varepsilon_1$ ve $\hat{x} = (f + e)(1 + \varepsilon_2)$. Böylece $\hat{x} - x = x \varepsilon_2 + (ad - w) \varepsilon_1 (1 + \varepsilon_2)$. Burada $ad - w = x - e$ ve $\lvert e \rvert \le u \lvert bc \rvert$, yani $\lvert \hat{x} - x \rvert \le u \lvert x \rvert + u (1 + u)(\lvert x \rvert + u \lvert bc \rvert)$. Bu, sınırdır.
3. $ad = 1 - 2^{-60}$, 1'e yuvarlanır, çünkü 1'in altındaki aralık $2^{-53}$'tür. Yani saf sonuç $1 - 1 = 0$'dır ve bağıl hata 1'dir. Kahan algoritması $w = 1$, $e = 0$ ve $f = \operatorname{fl}(ad - 1) = -2^{-60}$ verir; bu kesindir, yani $\hat{x} = -2^{-60} = x$. `TestExerciseNumbers` testi iki sonucu da `math.FMA` ile kontrol eder.
:::

::: solution exr:bks-chebyshev-bound
1. Bağımsızlığa ve 0 ortalamaya göre $\operatorname{E}\bigl[ (\sum_i \delta_i)^2 \bigr] = \sum_i \operatorname{E}[\delta_i^2] + \sum_{i \ne j} \operatorname{E}[\delta_i] \operatorname{E}[\delta_j] = \sum_i \operatorname{E}[\delta_i^2] \le n u^2$.
2. Chebyshev eşitsizliği $\operatorname{P}\bigl( \lvert \sum_i \delta_i \rvert > \lambda \sqrt n \, u \bigr) \le n u^2 / (\lambda^2 n u^2) = 1/\lambda^2$ verir.
3. $\lambda = 10$ için başarısızlık olasılığı burada $10^{-2}$, @prop:bks-probabilistic içinde yaklaşık $2 e^{-50} \approx 3.9 \cdot 10^{-22}$'dir. Varyans üzerindeki bir sınır ağır kuyruklara izin verir. Hoeffding eşitsizliği her $\delta_i$'nin sınırlı olduğunu kullanır ve $e^{-\lambda^2/2}$ gibi azalan kuyruklar verir.
:::

::: solution exr:bks-chan-variance
$d_i = \operatorname{fl}(x_i - \hat{m}) = (x_i - \hat{m})(1 + \alpha_i)$ olsun. Her $\operatorname{fl}(d_i^2)$ terimi üç çarpan taşır ve toplam en çok $n - 1$ tane daha ekler. Böylece $\hat{S} = \sum_i (x_i - \hat{m})^2 (1 + \theta^{(i)})$ ve $\lvert \theta^{(i)} \rvert \le \gamma_{n + 2}$. Çapraz terim @prop:bks-welford ispatındaki gibi yok olur, yani $\sum_i (x_i - \hat{m})^2 = S_n + n (m - \hat{m})^2 = S_n + n m^2 \varepsilon^2$. Dolayısıyla $\lvert \hat{S} - S_n \rvert \le \gamma_{n + 2} (S_n + n m^2 \varepsilon^2) + n m^2 \varepsilon^2$ ve $S_n$'ye bölmek sınırı verir. Aynı işaretli veriler için $\operatorname{fl}(\sum x_i)/n$ en çok $\gamma_n$ bağıl hataya sahiptir. $n m^2 / S_n \le \kappa^2$ olduğundan son terim en çok $\gamma_n^2 \kappa^2 (1 + \gamma_{n + 2}) \approx n^2 \kappa^2 u^2$'dir. Chan, Golub ve LeVeque, $\hat{m}$ hatasının çoğunu gideren $-\bigl( \sum_i d_i \bigr)^2 / n$ düzeltmesini ekler ve tek geçişli formül ile güncellemeler için sınırları verirler [@chan1983].
:::

::: solution exr:bks-strassen-error
$e(m)$, $m$ mertebesi için sınırın sabiti olsun; yani $\lVert C - \hat{C} \rVert_{\max} \le e(m) u \lVert A \rVert_{\max} \lVert B \rVert_{\max} + O(u^2)$. $m = n_0$ için klasik yöntem, @thm:bks-matmul ile $\lvert C - \hat{C} \rvert \le \gamma_{n_0} \lvert A \rvert \, \lvert B \rvert$ verir ve $\lvert A \rvert \, \lvert B \rvert$'nin her elemanı en çok $n_0 \lVert A \rVert_{\max} \lVert B \rVert_{\max}$'tır, yani $e(n_0) = n_0^2$. $2m$ mertebesinde bir düzeyde, $C$'nin her bloğu yedi çarpımın ikisinin ya da dördünün toplamıdır ve her çarpımın çarpanları en çok iki bloğun toplamıdır. $C_{11} = M_1 + M_4 - M_5 + M_7$ ifadesinde dört çarpım, çarpanlarının boyutlarından $4$, $2$, $2$ ve $4$ çarpanlarını taşır; bu $12 e(m)$ verir. Toplamalar $c \, m u \lVert A \rVert_{\max} \lVert B \rVert_{\max}$ büyüklüğünde hatalar ekler. Yani $e(2m) \le 12 e(m) + c m$. Yerine koyma, @eq:bks-strassen içindeki köşeli parantezin bu indirgeme bağıntısını $c = 50$ ve $e(n_0) = n_0^2$ ile çözdüğünü gösterir; Higham'ın kitabı toplamaların sayımını ayrıntılı yapar [@higham2002].

Alıştırmanın son kısmı için çift duyarlıkta $1 \times 1$ bloklar, $a_{11} = 1$, $a_{12} = 2^{-60}$, $b_{12} = 0$ ve $b_{22} = 1$ alın. O zaman $c_{12} = a_{12} b_{22} = 2^{-60}$ ve $(\lvert A \rvert \, \lvert B \rvert)_{12} = 2^{-60}$. Strassen yöntemi $c_{12} = M_3 + M_5$'i, $M_3 = a_{11} (b_{12} - b_{22}) = -1$ ve $M_5 = \operatorname{fl}(a_{11} + a_{12}) b_{22} = 1$ ile oluşturur, yani $\hat{c}_{12} = 0$. $2^{-60}$ hatası $(\lvert A \rvert \, \lvert B \rvert)_{12}$'ye eşittir, bu yüzden $c_n u < 1$ olan hiçbir $c_n u \lvert A \rvert \, \lvert B \rvert$ sınırı geçerli değildir.
:::

::: solution exr:bks-harmonic-compute
`TestExerciseNumbers` testindeki `harmonic` fonksiyonu iki maddeyi de yapar.

1. En yakına yuvarlanan toplam $k = 513$'te, $7.0859375$ değerinde değişmeyi bırakır. Sonraki bütün terimler kaybolur ve hata $9.7876 - 7.0859 \approx 2.70$'tir.
2. Stokastik yuvarlama ile beş tohum $9.680$, $9.719$, $9.844$, $9.797$ ve $9.695$ verir; hataların büyüklüğü $0.009$ ile $0.108$ arasındadır.
3. 4 ile 8 arasında yarım duyarlığın aralığı $2^{2 - 10} = 2^{-8}$'dir. Yarım aralığın altındaki bir terim, $2^{-9} = 1/512$, en yakına yuvarlamayla toplama eklendiğinde kaybolur. Bu yüzden toplam $k = 513$'te durur. Stokastik yuvarlama ise ortalamada yine $1/k$ ekler, bu yüzden toplam büyümeye devam eder.
:::
