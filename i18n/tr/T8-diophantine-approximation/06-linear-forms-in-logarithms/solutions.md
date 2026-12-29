---
title: Çözümler
source: content/T8-diophantine-approximation/06-linear-forms-in-logarithms/solutions.md
source_hash: "7e625859"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dbak-opening
1. $\Lambda = 3\log2 - 2\log3 = \log\frac89 = -0.11778\ldots$ $\frac89$ oranı $1$'den küçüktür, bu yüzden $1$'in solundadır.
2. Hayır. $\beta_1 = 1$ ve $\beta_2 = \sqrt2$ ile $\alpha_1 = 2$ ve $\alpha_2 = 3$ alın. Logaritmalar, @ex:dbak-three-logs içindeki gibi, $\mathbb{Q}$ üzerinde doğrusal bağımsızdır. Sayı cebirsel bir $\beta$ olsaydı, $-\beta \cdot 1 + \log2 + \sqrt2\log3 = 0$ eşitliği @thm:dbak-homogeneous ile çelişirdi.
3. $\alpha = 2$ sayısını $\log2$ ve $\log2 + 2\pi i$ değerleriyle alın. Rasyonel $r, s$ ile bir $r\log2 + s(\log2 + 2\pi i) = 0$ bağıntısının sanal kısmı $2\pi s = 0$'dır, bu yüzden $s = 0$ ve ardından $r = 0$ olur.
:::

::: answer chk:dbak-height
1. En sade biçimde $-\frac{12}{18} = -\frac23$ olur, bu yüzden @eq:dbak-height-rational gereğince $h = \log\max(2, 3) = \log3$.
2. $x^2 = \frac12$ eşitliğinden $2x^2 - 1$ elde ederiz. Kökleri $\pm\frac{\sqrt2}2$ birim çemberin içindedir, bu yüzden $M = 2$ ve $h = \frac12\log2$.
3. $\lvert P\rvert_v = 1$ adımı. Bir $p$ asal sayısı bütün katsayıları bölerse, $p$ üzerindeki $v$ yerleri için $\lvert P\rvert_v < 1$ olur. O zaman sonlu yerler $r\log a$ artı negatif bir sayı verir ve formül yanlış olur.
:::

::: answer chk:dbak-auxiliary
1. $n = 3$ için $\gamma_r(\lambda) = \lambda_r + \lambda_3\beta_r$ olur. $(1, 0, 1)$ vektörü $\gamma_1 = 1 + \beta_1$ ve $\gamma_2 = \beta_2$ verir, $(0, 1, 0)$ ise $\gamma_1 = 0$ ve $\gamma_2 = 1$ verir. Böylece
$$ \Phi(z_1, z_2) = \exp\bigl((1 + \beta_1)z_1\log\alpha_1 + \beta_2z_2\log\alpha_2\bigr) - \exp(z_2\log\alpha_2) . $$
2. $m = (1, 0)$ için her terim $\gamma_1(\lambda)$ çarpanını alır; bu çarpan ikinci terim için $0$'dır. Böylece $\varphi_m(l) = (1 + \beta_1)\alpha_1^l\alpha_3^l$. Bu sayı $K$'dedir.
3. Denklemlerin katsayıları $K$'dedir. $K$ üzerinde Siegel lemması (@cor:dgsc-siegel-number-field) bunların her birini $\mathbb{Q}$ üzerinde $d$ denkleme dönüştürür ve lemmanın $dM/((L + 1)^n - dM)$ üssü ancak en az $2dM$ bilinmeyen varsa en çok $1$ olur.
:::

::: answer chk:dbak-extrapolation
1. $S_{16} = N^{1 + 16/16} = N^2$, bu yüzden üs $2$'dir ve $T_{16}/N^2 = 2^{-16}$.
2. $e^{\ell(\lambda)l}$ sayısı yalnızca bir $l \geq 0$ tam sayısı için $\alpha_i$'lerin kuvvetlerinin bir çarpımıdır. O zaman $\varphi_m(l)$ cebirseldir ve @lem:dbak-values içindeki madde 3 uygulanır.
3. O zaman $L\rho = N^{2 - 1/(8n) + 1 + (J+2)/(8n)} = N^{3 + (J+1)/(8n)}$ olur, ama $ST$ hâlâ yaklaşık $N^{3 + J/(8n)}/2^{J+2}$'dir. $f$'nin çember üzerindeki sınırında $N$'nin kuvveti kazançtakinden büyüktür, bu yüzden @eq:dbak-upper negatif bir sayı vermez. Adım başarısız olur.
:::

::: answer chk:dbak-proof
1. $\mu \in \mathbb{Z}$ için $\ell(\mu) = \mu i\pi$ olur. Bu sayı ancak ve ancak $\mu$ çift ise $2\pi i\mathbb{Z}$'dedir. Böylece grup $2\mathbb{Z}$'dir ve $\tau = 2$ (ya da $-2$).
2. $l = 1, 2$ için satırlar $(2, 3)$ ve $(4, 9)$'dur. Determinant $18 - 12 = 6$'dır ve formül $2 \cdot 3 \cdot (3 - 2) = 6$ verir.
3. Noktaların çokluğu, @lem:dbak-exponential sınıfları ayırırken kullanılır: bunun için $(L + 1)^n \leq S_{J_1}$ gerekir. Türevlerin çokluğu, tek bir sınıf için olan adımda kullanılır: bunun için $k \leq L$ olmak üzere $ke_r$ mertebeleri, yani $L \leq T_{J_1}$ gerekir.
:::

::: answer chk:dbak-explicit
1. Yalnızca $1 + \log B$ çarpanı değişir. Bu çarpan $1 + 2\log B$ olur, bu yüzden sınır $\frac{1 + 2\log B}{1 + \log B}$ ile çarpılır. Bu sayı $2$'den küçüktür.
2. Burada $d = 1$ ve $h(\frac{11}{10}) = \log11 = 2.3979\ldots$, öte yandan $\lvert\log1.1\rvert = 0.0953\ldots$ Böylece $A = \log11$.
3. Sayılar çarpımsal bağımlıdır: $8 = 2^3$. $b_1 = 3$ ve $b_2 = 1$ için $\log8 - 3\log2$ formu $0$'dır.
:::

::: answer chk:dbak-reduction
1. $n \geq \log(Aq/\varepsilon)/\log B = \log_{10}20000 = 4.30\ldots$ için çözümler dışlanır. Böylece $n = 0, 1, 2, 3, 4$ kalır.
2. $\varepsilon > 0$ gerekir ve $\lVert\nu q\rVert \leq \frac12$'dir. Bu yüzden $M\lVert\tau q\rVert$ sayısı $\frac12$'den küçük olmalıdır. Bir yakınsayanın $q$ paydası için $\lVert\tau q\rVert < \frac1q$ olur (@thm:cfr-error), bu yüzden $q > 6M$ koşulu $M\lVert\tau q\rVert < \frac16$ verir.
3. Doğrusal formda: $n \geq 13$ koşulu $\frac{9\lvert\psi\rvert^n}{c\sqrt5} < 0.01$ olmasını sağlar. Böylece @eq:dbak-fibonacci içindeki parantez negatiftir, $\Gamma \neq 0$ ve $\lvert\Gamma\rvert < 1.01 \cdot 10^{-m}$.
:::

::: answer chk:dbak-uses
1. Hem $n$ hem de $n + 1$, $2^i3^j$ biçiminde olmalıdır. $101$'e kadar bu sayılar $1, 2, 3, 4, 6, 8, 9, 12, 16$, $18, 24, 27, 32, 36$, $48, 54, 64, 72, 81, 96$'dır. Komşular $(1, 2)$, $(2, 3)$, $(3, 4)$ ve $(8, 9)$'dur. Böylece $n = 1, 2, 3, 8$.
2. Tek bir kökü olan bir polinom, $r$ rasyonel olmak üzere $a(x - r)^k$ biçimindedir. $f = x^2$ ve $n = 2^j$ için $f(n) = 4^j$ değerinin en büyük asal çarpanı $2$'dir ve bu büyümez.
3. Burada $x = 3$, $p = 2$, $y = 2$ ve $q = 3$. Her ikisi de geçerlidir: $p = 2$, $y = 2$'yi böler ve $q = 3$, $x = 3$'ü böler.
:::

## Alıştırmalar

::: solution exr:dbak-three-fifths
$5$ yeri $\lvert\frac35\rvert_5 = 5$ ve $\log5$ terimini verir. $3$ yeri $\lvert\frac35\rvert_3 = \frac13$ verir, sonsuz yer de $\frac35$ verir. Her iki terim de $0$'dır. Böylece $h(\frac35) = \log5$.

İlkel minimal polinom $5x - 3$'tür ve $M = 5\max(1, \frac35) = 5$ olur. @thm:dbak-height-mahler gereğince yine $h = \log5$.
:::

::: solution exr:dbak-root-two
İlkel minimal polinom, kökleri $\pm\sqrt2$ olan $x^2 - 2$'dir. Böylece $M = 2$ ve $h(\sqrt2) = \frac12\log2$.

@prop:dbak-height-rules içindeki madde 2 gereğince $2h(\sqrt2) = h(2) = \log2$. Bu, aynı değeri verir.
:::

::: solution exr:dbak-height-zero
$\alpha = 0$ ise $h(\alpha) = 0$ olur. $n \geq 1$ ile $\alpha^n = 1$ ise, @prop:dbak-height-rules içindeki madde 2 gereğince $n\,h(\alpha) = h(1) = 0$ olur.

Tersine, $\alpha \neq 0$ sayısının derecesi $d$ olsun ve $h(\alpha) = 0$ olsun. $k \geq 1$ için bütün $\alpha^k$ kuvvetleri $\mathbb{Q}(\alpha)$'dadır, bu yüzden dereceleri en çok $d$'dir ve $h(\alpha^k) = k\,h(\alpha) = 0$ olur. @thm:dbak-northcott gereğince böyle sayılardan yalnızca sonlu tane vardır. Böylece en az bir $j < k$ çifti için $\alpha^j = \alpha^k$ ve $\alpha^{k-j} = 1$ olur.
:::

::: solution exr:dbak-mahler-quadratic
Kökler $2 \pm \sqrt3$, yani $3.7320\ldots$ ve $0.2679\ldots$ sayılarıdır. Böylece $M = 2 + \sqrt3 = 3.7320\ldots$ Polinom indirgenemezdir, çünkü kökleri irrasyoneldir. @thm:dbak-height-mahler gereğince her iki kökün yüksekliği $\frac12\log(2 + \sqrt3) = 0.65847\ldots$ olur.
:::

::: solution exr:dbak-height-inverse
$\alpha \neq 0$ sayısının derecesi $d$, ilkel minimal polinomu da $\alpha_1 = \alpha$ olmak üzere $P = a_d(x - \alpha_1)\cdots(x - \alpha_d)$ olsun. Hiçbir kök $0$ değildir, çünkü $P$ indirgenemezdir ve $\alpha \neq 0$'dır. Böylece $a_0 = P(0) = a_d\prod(-\alpha_i) \neq 0$. Ters çevrilmiş polinom şudur:
$$ P^*(x) = x^dP\Bigl(\frac1x\Bigr) = a_d\prod_{i=1}^d(1 - \alpha_ix) = a_0\prod_{i=1}^d\Bigl(x - \frac1{\alpha_i}\Bigr) . $$
Katsayıları, $P$'nin katsayılarının ters sırada yazılmışıdır. Böylece bunlar aralarında asal tam sayılardır ve $P^*$ polinomunun derecesi $d$, bir kökü de $\frac1\alpha$'dır. $\mathbb{Q}(\frac1\alpha) = \mathbb{Q}(\alpha)$ olduğundan $\frac1\alpha$ sayısının derecesi $d$'dir. Dolayısıyla $\pm P^*$, $\frac1\alpha$ sayısının ilkel minimal polinomudur. Şimdi
$$ M(P^*) = \lvert a_0\rvert\prod_i\max\Bigl(1, \frac1{\lvert\alpha_i\rvert}\Bigr) = \lvert a_d\rvert\prod_i\lvert\alpha_i\rvert\max\Bigl(1, \frac1{\lvert\alpha_i\rvert}\Bigr) = \lvert a_d\rvert\prod_i\max(\lvert\alpha_i\rvert, 1) = M(P) . $$
@thm:dbak-height-mahler gereğince $h(\frac1\alpha) = \frac1d\log M(P^*) = \frac1d\log M(P) = h(\alpha)$.

Mathlib'de mutlak logaritmik yükseklik `NumberField.absLogHeight₁` adını taşır. $\mathbb{Q}(x)$ cismini ve bu cisim üzerindeki `Height.mulHeight₁` yüksekliğini kullanır; karakteristiği $0$ olan herhangi bir cismin elemanları için tanımlıdır ve aşkın elemanlar için değeri $0$'dır. İspat $\mathbb{Q}(x^{-1}) = \mathbb{Q}(x)$ eşitliğini ve bu cisimdeki `Height.mulHeight₁_inv` kuralını kullanır. İlk lemma yüksekliği $\mathbb{Q}(x^{-1})$'den eşit bir cisme taşır.

```lean
import Mathlib.NumberTheory.Height.NumberField

open NumberField IntermediateField

theorem absMulHeight₁_eq_of_adjoin_eq {K : Type*} [Field K] [CharZero K] (x y : K)
    (hx : IsIntegral ℚ x) (F : IntermediateField ℚ K) [NumberField F]
    (hF : ℚ⟮x⟯ = F) (hy : y ∈ F) (hyx : y = x) :
    absMulHeight₁ x =
      (Height.mulHeight₁ (⟨y, hy⟩ : F)) ^ (Module.finrank ℚ F : ℝ)⁻¹ := by
  subst hF
  subst hyx
  unfold absMulHeight₁
  rw [dite_eq_left_of_eq_true (eq_true hx)]
  rfl

theorem absLogHeight₁_inv {K : Type*} [Field K] [CharZero K] (x : K) :
    absLogHeight₁ x⁻¹ = absLogHeight₁ x := by
  unfold absLogHeight₁
  congr 1
  by_cases hx : IsIntegral ℚ x
  · have : FiniteDimensional ℚ ℚ⟮x⟯ := adjoin.finiteDimensional hx
    have : NumberField ℚ⟮x⟯ := {}
    have hmem : x ∈ ℚ⟮x⟯ := mem_adjoin_simple_self ℚ x
    have hF : ℚ⟮x⁻¹⟯ = ℚ⟮x⟯ := by
      apply le_antisymm
      · rw [adjoin_simple_le_iff]
        exact inv_mem hmem
      · rw [adjoin_simple_le_iff]
        have h := inv_mem (mem_adjoin_simple_self ℚ x⁻¹)
        rwa [inv_inv] at h
    rw [absMulHeight₁_eq_of_adjoin_eq x⁻¹ x⁻¹ hx.inv ℚ⟮x⟯ hF (inv_mem hmem) rfl,
      absMulHeight₁_eq_of_adjoin_eq x x hx ℚ⟮x⟯ rfl hmem rfl]
    congr 1
    exact Height.mulHeight₁_inv (⟨x, hmem⟩ : ℚ⟮x⟯)
  · have hx' : ¬ IsIntegral ℚ x⁻¹ := fun h => hx (by simpa using h.inv)
    unfold absMulHeight₁
    rw [dite_eq_right_of_eq_false (eq_false hx), dite_eq_right_of_eq_false (eq_false hx')]
```
:::

::: solution exr:dbak-largest-coefficient
(1) $P = a_d(x - \alpha_1)\cdots(x - \alpha_d)$ yazın. $x^{d-k}$'nin katsayısı, köklerin $k$'li çarpımlarının ($\binom dk$ tane) toplamının $\pm a_d$ katıdır. $k$ kökün bir çarpımının mutlak değeri en çok $\prod_i\max(1, \lvert\alpha_i\rvert)$'dir. Böylece katsayı mutlak değerce en çok $\binom dkM(P) \leq \binom{d}{\lfloor d/2\rfloor}M(P)$ olur. $P = (x + 1)^d$ için $M(P) = 1$'dir ve $x^{\lfloor d/2\rfloor}$'nin katsayısı $\binom{d}{\lfloor d/2\rfloor}$'dir. Böylece eşitlik sağlanır.

(2) $\lvert a\rvert = 1$ olsun. $w = z/a$ ile $\lvert z - a\rvert = \lvert w - 1\rvert$ olur ve $w$, $z$ ile birlikte birim çemberi dolaşır. Böylece ortalama şudur:
$$ I = \int_0^1\log\lvert e^{2\pi it} - 1\rvert\,dt = \int_0^1\log(2\sin\pi t)\,dt . $$
İntegral vardır: $0 < t \leq \frac12$ için $\sin\pi t \geq 2t$ olur, bu yüzden integrand $\log4t$ ile $\log2$ arasındadır; öbür yarı da $t \mapsto 1 - t$ simetrisi gereğince aynıdır. $2\sin\pi t = 2\sin\frac{\pi t}2 \cdot 2\cos\frac{\pi t}2$ eşitliğinden şunu elde ederiz:
$$ I = \int_0^1\log\Bigl(2\sin\frac{\pi t}2\Bigr)dt + \int_0^1\log\Bigl(2\cos\frac{\pi t}2\Bigr)dt . $$
$t = 2u$ ile birinci integral, simetri gereğince, $2\int_0^{1/2}\log(2\sin\pi u)\,du = I$ olur. $t = 1 - s$ ile ikincisi birincisine dönüşür. Böylece $I = 2I$ ve $I = 0$.

Artık $\log\lvert z - a\rvert$'nın ortalaması her $a$ için $\log\max(1, \lvert a\rvert)$'dır. $P$'nin kökleri üzerinden toplayın: bu, @eq:dbak-jensen eşitliğini ispatlar. Birim çember üzerinde $\lvert P(z)\rvert \leq \sum_j\lvert a_j\rvert = L(P)$ olur. Böylece $\log\lvert P\rvert$'nin ortalaması en çok $\log L(P)$'dir, yani $M(P) \leq L(P)$.
:::

::: solution exr:dbak-height-sum
$\sigma = \alpha_1 + \dots + \alpha_k$ olsun ve derecesi $m$ olan $K$ bütün $\alpha_i$'leri içersin. Sonlu bir $v$ yeri için ultrametrik eşitsizlik $\lvert\sigma\rvert_v \leq \max_i\lvert\alpha_i\rvert_v$ verir, bu yüzden $\max(1, \lvert\sigma\rvert_v) \leq \prod_i\max(1, \lvert\alpha_i\rvert_v)$ olur. $K$'nin bir $\tau$ gömmesi için
$$ \lvert\tau(\sigma)\rvert \leq k\max_i\lvert\tau(\alpha_i)\rvert \leq k\prod_i\max(1, \lvert\tau(\alpha_i)\rvert) . $$
Böylece @eq:dbak-infinite-part içinde $m$ gömmenin her biri, $\alpha_i$'lerin terimlerinin toplamından en çok $\log k$ fazlasını verir. $m$'ye bölün.

$\log k$ sayısı daha küçük olamaz. $\alpha_1 = \dots = \alpha_k = 1$ için sol taraf $h(k) = \log k$'dir ve $h(1) = 0$'dır.
:::

::: solution exr:dbak-degree-one
Derecesi $1$ olan sayılar rasyonel sayılardır. @eq:dbak-height-rational gereğince, en sade biçimdeki $\frac pq$ için koşul $\lvert p\rvert \leq 10$ ve $q \leq 10$'dur. Pozitif olanlar, $1 \leq p, q \leq 10$ ve $\gcd(p, q) = 1$ olan $\frac pq$ kesirleridir. $\max(p, q) = k$ için $p = k$ olan $\Phi(k)$ kesir ve $q = k$ olan $\Phi(k)$ kesir vardır; burada $\Phi$ Euler fonksiyonudur ve $\frac11$ iki kez sayılır. Böylece pozitif sayıların sayısı şudur:
$$ 2(\Phi(1) + \dots + \Phi(10)) - 1 = 2 \cdot 32 - 1 = 63 $$
$63$ negatif sayı ve $0$ ile birlikte $127$ sayı vardır.
:::

::: solution exr:dbak-trivial
$2^a$ sayısı çift, $3^b$ sayısı tektir, bu yüzden $\lvert2^a - 3^b\rvert \geq 1$. $3^b$'ye bölün: $\Lambda = a\log2 - b\log3$ ile $\lvert e^\Lambda - 1\rvert \geq 3^{-b}$ elde ederiz.

$\lvert\Lambda\rvert \leq \frac12 3^{-b}$ olduğunu varsayalım. O zaman $\lvert\Lambda\rvert \leq \frac16$ olur ve $\lvert e^x - 1\rvert \leq \lvert x\rvert e^{\lvert x\rvert}$ eşitsizliği şunu verir:
$$ \lvert e^\Lambda - 1\rvert \leq \frac12 3^{-b}e^{1/6} < 0.6 \cdot 3^{-b} . $$
Bu, ilk eşitsizlikle çelişir. Böylece $\lvert\Lambda\rvert > \frac12 3^{-b}$.
:::

::: solution exr:dbak-integral
Basit kesirlere ayırma şunu verir:
$$ \frac1{1 + x^3} = \frac{1}{3(1 + x)} - \frac{2x - 1}{6(x^2 - x + 1)} + \frac{1}{2(x^2 - x + 1)} . $$
$[0, 1]$ üzerinde birinci terim $\frac13\log2$ verir. İkincisi, her iki uçta $0$ olan $-\frac16\log(x^2 - x + 1)$ ifadesini verir. $x^2 - x + 1 = (x - \frac12)^2 + \frac34$ ile üçüncü terim şunu verir:
$$ \frac12 \cdot \frac2{\sqrt3}\Bigl[\arctan\frac{2x - 1}{\sqrt3}\Bigr]_0^1 = \frac1{\sqrt3} \cdot \frac\pi3 = \frac{\pi\sqrt3}9 . $$
Böylece integral $\frac13\log2 + \frac{\pi\sqrt3}9 = 0.835649\ldots$ olur. $\log(-1) = i\pi$ alın. O zaman $\pi = -i\log(-1)$ olur ve integral şudur:
$$ \frac13\log2 - \frac{i\sqrt3}9\log(-1) , $$
yani cebirsel katsayılı, logaritmalarda bir doğrusal formdur. Pozitiftir, bu yüzden $0$ değildir. @cor:dbak-products gereğince aşkındır.
:::

::: solution exr:dbak-pi-log-two
$\log(-1) = i\pi$ ile $\pi + \log2 = -i\log(-1) + 1 \cdot \log2$ olur. $-i$ ve $1$ katsayıları cebirseldir ve sayı pozitiftir. @cor:dbak-products gereğince aşkındır.
:::

::: solution exr:dbak-reduction-fails
Bir $k$ tam sayısı ve bir $x$ gerçek sayısı için $\lVert kx\rVert \leq \lvert k\rvert\lVert x\rVert$ olur: $p$ tam sayı ve $\lvert e\rvert = \lVert x\rVert$ olmak üzere $x = p + e$ ise $kx = kp + ke$ olur. $aq$ tam sayısını eklemek uzaklığı değiştirmez. Böylece
$$ \lVert\nu q\rVert = \lVert aq + b\tau q\rVert = \lVert b\tau q\rVert \leq \lvert b\rvert\lVert\tau q\rVert \leq M\lVert\tau q\rVert , $$
ve $\varepsilon \leq 0$.

$-M \leq b \leq 0$ ise, $n = -b$ ve $m = a$ değerleri $n\tau - m + \nu = -b\tau - a + a + b\tau = 0$ verir. Bu, her $A$ ve $B$ için, $0 \leq n \leq M$ olan gerçek bir çözümdür. Hiçbir lemma onu dışlayamaz.
:::

::: solution exr:dbak-powers-diverge
$\alpha_1 = 2$, $\alpha_2 = 3$ ve gerçek logaritmalarla @thm:dbak-quantitative (ispatsız verildi) gereğince öyle bir hesaplanabilir $C > 0$ vardır ki $\Lambda = a\log2 - b\log3 \neq 0$ ve $\max(a, b) \leq B$ için $\lvert\Lambda\rvert > B^{-C}$ olur. $a = 0$ ya da $b = 0$ ise $\lvert2^a - 3^b\rvert$ sayısı $3^b - 1$ ya da $2^a - 1$'dir ve iddia doğrudur. Bu yüzden $a, b \geq 1$ ve $B = \max(a, b) \geq 2$ olsun. O zaman $\Lambda \neq 0$.

$X = \max(2^a, 3^b)$ olsun. Küçük olan kuvvet $Xe^{-\lvert\Lambda\rvert}$'dır, bu yüzden $\lvert2^a - 3^b\rvert = X(1 - e^{-\lvert\Lambda\rvert})$ olur. $0 < x \leq 1$ için $1 - e^{-x} \geq x - \frac{x^2}2 \geq \frac x2$, $x > 1$ için de $1 - e^{-x} > \frac12$ olur. Ayrıca $X \geq 2^B$'dir. Dolayısıyla
$$ \lvert2^a - 3^b\rvert \geq \frac12 X\min(1, \lvert\Lambda\rvert) > \frac12 2^BB^{-C} . $$
Sağ taraf $B$ ile birlikte $\infty$'a gider. Sonuç efektiftir: verilen bir $K$ için, $\max(a, b) \geq B_0$ olduğunda $\lvert2^a - 3^b\rvert > K$ olacak şekilde bir $B_0$ hesaplayabiliriz.
:::

::: solution exr:dbak-constant-shape
@prop:dbak-height-rules içindeki madde 3, $\log\lvert\alpha\rvert \geq -d\,h(\alpha)$ verir. Bunu $h(\frac1\alpha) = h(\alpha)$ ile $\frac1\alpha$'ya da uygulayın: o zaman $\log\lvert\alpha\rvert \leq d\,h(\alpha)$ olur. Böylece $\lvert\log\alpha_n\rvert \leq d\,h(\alpha_n)$ ve şunu alabiliriz:
$$ A_n = \max(d\,h(\alpha_n), 0.16) \leq d\max(1, h(\alpha_n)) . $$
Öbür $A_i$'ler sabittir. Böylece @eq:dbak-matveev iddiayı şu sabitle verir:
$$ C = 1.4 \cdot 30^{n+3} \cdot n^{4.5} \cdot d^3(1 + \log d)A_1\cdots A_{n-1} , $$
bu sabit $\alpha_n$'ye ve $b_i$'lere bağlı değildir.

$\alpha_n = \alpha^k$ ve $b_n = 1$ için yükseklik $h(\alpha^k) = k\,h(\alpha)$'dır ve sınırda $k$ çarpanı vardır. $\alpha_n = \alpha$ ve $b_n = k$ için çarpan $\max(1, h(\alpha))$'dır ve $k$ yalnızca $B \geq k$ olmak üzere $1 + \log B$ yoluyla girer. Büyük $k$ için ikinci okuma çok daha iyidir: $k$ yerine $\log k$.
:::

::: solution exr:dbak-nonreciprocal
$a_d$ baş katsayı ve $a_0 = P(0)$ olsun. O zaman $M(P) \geq \lvert a_d\rvert$. @exr:dbak-height-inverse çözümündeki gibi $M(P^*) = M(P)$ olur ve $P^*$ polinomunun baş katsayısı $a_0$'dır, bu yüzden $M(P) \geq \lvert a_0\rvert$. $\lvert a_d\rvert \geq 2$ ya da $\lvert a_0\rvert \geq 2$ ise $M(P) \geq 2 > \frac{\sqrt5}2$ olur. Bu yüzden $\lvert a_d\rvert = \lvert a_0\rvert = 1$ olsun. $P$ yerine $-P$ koymak hiçbir şeyi değiştirmez, bu yüzden $a_d = 1$ olsun. O zaman $P = \prod(x - \alpha_i)$, $P^*(z) = \prod(1 - \alpha_iz)$ ve $\prod\lvert\alpha_i\rvert = 1$.

*Kuvvet serisi.* $P^*$ polinomunun katsayıları tam sayıdır ve $P^*(0) = 1$'dir. Böylece $1/P^*$ tam sayı katsayılı bir kuvvet serisidir, $f = a_0P/P^*$ de öyledir. Sabit terimi $a_0^2 = 1$'dir. $f = 1$ ise $P^* = a_0P = \pm P$ olur ve bu dışlanmıştır. Böylece $k \geq 1$ ve bir $a_k \neq 0$ tam sayısı ile $f = 1 + a_kz^k + \dots$ olur.

*Bölüm.* Kökler eşlenik çiftler hâlinde gelir, çünkü $P$ gerçektir. Bu yüzden $1 - \alpha_iz$ çarpanlarının, eşlenik alma altında kapalı bir kök kümesi üzerindeki çarpımı, $\alpha_i$ yerine $\overline{\alpha_i}$ konursa değişmez. $\lvert\alpha\rvert = 1$ için $1 - \alpha z = -\alpha(z - \overline\alpha)$ olur, bu yüzden çember üzerindeki kökler $P^*/P$ içinde $\lvert\kappa\rvert = 1$ olan bir $\kappa = \prod(-\alpha_i)$ sabiti verir. Şöyle koyalım:
$$ g(z) = \frac{a_0}\kappa\prod_{\lvert\alpha_i\rvert < 1}\frac{z - \alpha_i}{1 - \overline{\alpha_i}z}, \qquad h(z) = \prod_{\lvert\alpha_i\rvert > 1}\frac{1 - \overline{\alpha_i}z}{z - \alpha_i} . $$
O zaman $0$ yakınında $f = g/h$ olur. Her iki fonksiyon da yarıçapı $1$'den büyük bir diskte holomorftur ve birim çember üzerinde $\lvert1 - \overline\alpha z\rvert = \lvert\overline z - \overline\alpha\rvert = \lvert z - \alpha\rvert$ olur, bu yüzden orada $\lvert g\rvert = \lvert h\rvert = 1$'dir. $0$'da
$$ \lvert g(0)\rvert = \prod_{\lvert\alpha_i\rvert < 1}\lvert\alpha_i\rvert = \prod_{\lvert\alpha_i\rvert > 1}\frac1{\lvert\alpha_i\rvert} = \lvert h(0)\rvert = \frac1{M(P)} , $$
çünkü $\prod\lvert\alpha_i\rvert = 1$.

*Katsayılar.* $g = \sum g_jz^j$ ve $h = \sum h_jz^j$ yazın. $g = fh$ eşitliğinden $j < k$ için $g_j = h_j$ ve ayrıca $g_k = h_k + a_kh_0$ elde ederiz. $\lvert a_k\rvert \geq 1$ olduğundan $\lvert g_k - h_k\rvert \geq \lvert h_0\rvert = \frac1M$ olur, bu yüzden $\lvert g_k\rvert, \lvert h_k\rvert$ sayılarından biri en az $\frac1{2M}$'dir. Bu $u$ fonksiyonu için Parseval formülü şunu verir:
$$ \lvert u_0\rvert^2 + \lvert u_k\rvert^2 \leq \sum_j\lvert u_j\rvert^2 = \int_0^1\lvert u(e^{2\pi it})\rvert^2\,dt = 1 . $$
Böylece $\frac1{M^2} + \frac1{4M^2} \leq 1$ ve $M(P) \geq \frac{\sqrt5}2$.
:::

::: solution exr:dbak-alternating
*Denklem.* $N$ sayısının, $a \neq b$ ve $a \geq 1$ olmak üzere, $m \geq 2$ basamağı $abab\dots$ olsun ve $w = 10a + b$ olsun. $m$ çift ise $N = w\frac{10^m - 1}{99}$ olur. $m$ tek ise $N = 10w\frac{10^{m-1} - 1}{99} + a$ olur. Her iki durumda da
$$ 99N = w \cdot 10^m - w', \qquad w' = w \ (m \text{ çift}), \quad w' = 10b + a \ (m \text{ tek}) . $$
$F_n = N$ olsun. $\sqrt5F_n = \varphi^n - \psi^n$ ile şunu elde ederiz:
$$ \Gamma = \varphi^n10^{-m}\frac{99}{w\sqrt5} - 1 = 10^{-m}\Bigl(\frac{99\psi^n}{w\sqrt5} - \frac{w'}w\Bigr) . $$
$n \geq 8$ için $\frac{99}{\sqrt5}\varphi^{-8} = 0.942\ldots < 1 \leq w'$ olur, bu yüzden $\Gamma \neq 0$. $\frac{w'}w$ oranı en çok $\frac{91}{19}$'dur, bu yüzden $\lvert\Gamma\rvert < 5 \cdot 10^{-m}$. $10^m > F_n > (\varphi^n - 1)/\sqrt5$ eşitsizliğinden $n \geq 20$ için $\lvert\Gamma\rvert < 12\varphi^{-n}$ elde ederiz.

*İlk sınır.* $K = \mathbb{Q}(\sqrt5)$, $d = 2$, sayılar olarak $\varphi$, $10$ ve $\frac{99}{w\sqrt5}$, üsler olarak da $n$, $-m$ ve $1$ alın; $B = n$ olsun. @ex:dbak-fibonacci içindeki gibi $A_1 = \log\varphi$ ve $A_2 = 2\log10$. Üçüncü sayının karesi $\frac{9801}{5w^2}$'dir. Burada $9801 = 3^4 \cdot 11^2$'dir ve en büyük payda, $9801$ ile aralarında asal olan $5 \cdot 98^2 = 48020$'dir. Böylece $2h \leq \log48020$ olur ve @exr:dbak-constant-shape içindeki $\lvert\log\alpha\rvert \leq d\,h(\alpha)$ eşitsizliği gereğince $A_3 = \log48020$ alınabilir. $n = 3$ ile @thm:dbak-matveev, $C = 2.3164\ldots \cdot 10^{13}$ sabitini ve şunu verir:
$$ n\log\varphi - \log12 < C(1 + \log n) . $$
$n = 2 \cdot 10^{15}$ için sol taraf $9.62 \cdot 10^{14}$, sağ taraf $8.39 \cdot 10^{14}$'tür. Böylece $n < 2 \cdot 10^{15}$.

*İndirgeme.* $\lvert\Gamma\rvert < 0.005$ olduğundan $\Lambda = \log(1 + \Gamma)$ sayısı $\lvert\Lambda\rvert < 12.1\varphi^{-n}$ eşitsizliğini sağlar. $\log10$'a böldükten sonra
$$ \lvert n\tau - m + \nu\rvert < 6\varphi^{-n}, \qquad \tau = \frac{\log\varphi}{\log10}, \quad \nu = \frac{\log(99/(w\sqrt5))}{\log10} . $$
$81$ tane $w$ sayısının her biri için paketin `TwoDigits` fonksiyonu @lem:dbak-reduction sonucunu $M = 2 \cdot 10^{15}$, $A = 6$, $B = \varphi$ ve $q > 6M$ olan ilk yakınsayanla, $\varepsilon \leq 0$ ise bir sonrakiyle kullanır. En büyük sınır $n \leq 99$'dur.

*Tablo.* `Alternating` fonksiyonu $n \leq 99$ için $F_n$'yi test eder. En az iki basamaklı ve $abab\dots$, $a \neq b$ biçiminde olan Fibonacci sayıları $13$, $21$, $34$ ve $89$'dur.
:::

::: solution exr:dbak-two-logs
*Tek bir forma indirgeme.* $b_2 = 0$ ise, $\alpha_1 \neq 1$ olduğundan, $\lvert\Lambda\rvert = \lvert b_1\rvert\lvert\log\alpha_1\rvert \geq \lvert\log\alpha_1\rvert > 0$ olur. $b_1 = 0$ durumu aynıdır. Bu yüzden $b_1, b_2 \neq 0$ olsun ve $\beta = \frac{b_1}{b_2}$ ile $\Lambda_0 = \beta\log\alpha_1 - \log\alpha_2$ koyalım. O zaman $\lvert\Lambda\rvert = \lvert b_2\rvert\lvert\Lambda_0\rvert \geq \lvert\Lambda_0\rvert$ olur ve $\lvert\Lambda_0\rvert$'ı alttan sınırlamak yeterlidir. $\lvert\Lambda_0\rvert > 1$ ise ispatlanacak bir şey yoktur. Bu yüzden $\lvert\Lambda_0\rvert \leq 1$ olsun. O zaman $\lvert\beta\rvert \leq (1 + \lvert\log\alpha_2\rvert)/\lvert\log\alpha_1\rvert$.

$K = \mathbb{Q}(\alpha_1, \alpha_2)$ cisminin derecesi $d$ olsun ve $D \geq 1$, $D\alpha_1$ ile $D\alpha_2$ cebirsel tam sayı olacak şekilde bir tam sayı olsun. Bu çözümde $c \geq 1$, yalnızca $\alpha_1$ ve $\alpha_2$'ye bağlı bir sayının yerine geçer. $b_1$, $b_2$, $B$ ya da $N$'ye bağlı değildir. $\beta$ için sınır $\lvert\beta\rvert \leq c$'dir. $\beta$'nın paydası en çok $B$'dir.

*Parametreler.* $N$, $\log B \leq N$ olan büyük bir tam sayı olsun. $n = 2$ için @sec:dbak-extrapolation kısmındaki gibi $L = \lfloor N^{15/8}\rfloor$, $J_1 = 80$, $S_J = N^{1 + J/16}$ ve $T_J = N^2/2^J$ olsun. Şunu gösteriyoruz: $\lvert\Lambda_0\rvert \leq \exp(-N^{17/2})$ ise bir çelişki vardır.

*Fonksiyonlar.* $0 \leq \lambda_i \leq L$ olan $\lambda = (\lambda_1, \lambda_2)$ için $\gamma(\lambda) = \lambda_1 + \lambda_2\beta$ koyalım. $p(\lambda)$ tam sayılarını alın ve $m \geq 0$ tam sayıları için şöyle koyun:
$$ \varphi_m(z) = \sum_\lambda p(\lambda)\gamma(\lambda)^me^{\gamma(\lambda)z\log\alpha_1}, \qquad \psi_m(l) = \sum_\lambda p(\lambda)\gamma(\lambda)^m\alpha_1^{\lambda_1l}\alpha_2^{\lambda_2l} . $$
$\varphi_m$ fonksiyonu tam fonksiyondur ve $\varphi_m' = \log\alpha_1 \cdot \varphi_{m+1}$ olur. $\psi_m(l)$ sayısı $l \geq 0$ tam sayıları için $K$'dedir. $\beta\log\alpha_1 = \log\alpha_2 + \Lambda_0$ olduğundan
$$ \varphi_m(l) - \psi_m(l) = \sum_\lambda p(\lambda)\gamma(\lambda)^m\alpha_1^{\lambda_1l}\alpha_2^{\lambda_2l}\bigl(e^{\lambda_2l\Lambda_0} - 1\bigr) . $$

*Kestirimler.* $\lvert p(\lambda)\rvert \leq e^{cN^3}$, $m \leq N^2$ ve $l \leq N^6$ olsun. $\lvert\gamma(\lambda)\rvert \leq cL$ olur, bu yüzden $\lvert\gamma(\lambda)^m\rvert \leq e^{cN^3}$ ve @lem:dbak-values içindeki gibi:

1. Bütün $z$ için $\lvert\varphi_m(z)\rvert \leq \exp(c(N^3 + L\lvert z\rvert))$.
2. $b_2^mD^{2Ll}\psi_m(l)$ bir cebirsel tam sayıdır ve eşlenikleri en çok $\exp(c(N^3 + Ll))$'dir. $b_2^m$ çarpanı en çok $B^{N^2} \leq e^{N^3}$'tür. @lem:dgsc-liouville gereğince ya $\psi_m(l) = 0$ ya da $\lvert\psi_m(l)\rvert \geq \exp(-c(N^3 + Ll))$ olur.
3. $\lvert\lambda_2l\Lambda_0\rvert \leq LN^6\lvert\Lambda_0\rvert \leq 1$ ve $\lvert x\rvert \leq 1$ için $\lvert e^x - 1\rvert \leq 2\lvert x\rvert$ olur. Böylece $\delta = \exp(cN^{63/8})\lvert\Lambda_0\rvert$ ile $\lvert\varphi_m(l) - \psi_m(l)\rvert \leq \delta$, çünkü $Ll \leq N^{63/8}$.

*Yardımcı fonksiyon.* $0 \leq m \leq N^2$ ve $1 \leq l \leq N$ için $\psi_m(l) = 0$ denklemleri, $(L + 1)^2 > N^{15/4}$ tane $p(\lambda)$ bilinmeyeninde, $K$ üzerinde en çok $2N^3$ doğrusal denklemdir. $b_2^mD^{2LN}$ ile çarptıktan sonra katsayıları, evleri en çok $\exp(cN^3)$ olan cebirsel tam sayılardır. Büyük $N$ için $N^{15/4} \geq 4dN^3$ olur ve @cor:dgsc-siegel-number-field, hepsi birden sıfır olmayan ve $\lvert p(\lambda)\rvert \leq e^{cN^3}$ eşitsizliğini sağlayan $p(\lambda)$ tam sayılarını verir.

*Ekstrapolasyon.* $J \leq J_1$ üzerinde tümevarımla, $m \leq T_J$ ve $1 \leq l \leq S_J$ için $\psi_m(l) = 0$ olduğunu gösteriyoruz. $J = 0$ için bu, $p(\lambda)$'ların seçimidir. $J < J_1$ olsun, $m \leq T_{J+1}$ ve $S_J < l \leq S_{J+1}$ olsun; $f = \varphi_m$, $S = \lfloor S_J\rfloor$, $T = \lfloor T_{J+1}\rfloor + 1$ ve $E(z) = \prod_{k=1}^S(z - k)^T$ koyalım. $j < T$ için $m + j \leq T_J$ olur, bu yüzden hipotez ve kestirim 3 gereğince
$$ \lvert f^{(j)}(k)\rvert = \lvert\log\alpha_1\rvert^j\lvert\varphi_{m+j}(k)\rvert \leq c^j\delta \qquad (1 \leq k \leq S) . $$
Şimdi maksimum ilkesinin yerini rezidü teoremi alır. $\rho = N^{1 + (J+2)/16} \geq 2S_{J+1}$ olsun. $f(z)/((z - l)E(z))$ fonksiyonunun $\lvert z\rvert = \rho$ çemberinin içinde $l$'de ve $1, \dots, S$'de kutupları vardır. Böylece
$$ \frac{f(l)}{E(l)} = \frac1{2\pi i}\oint_{\lvert z\rvert = \rho}\frac{f(z)\,dz}{(z - l)E(z)} - \sum_{k=1}^S\frac1{2\pi i}\oint_{\lvert z - k\rvert = 1/2}\frac{f(z)\,dz}{(z - l)E(z)} . $$
$k$ yakınında $f = P_k + R_k$ yazın; burada $P_k$, $k$'deki, derecesi $T$'den küçük Taylor polinomudur. O zaman $R_k/((z - l)E)$ fonksiyonu $\lvert z - k\rvert \leq \frac12$ diskinde holomorftur, bu yüzden küçük integrale yalnızca $P_k$ katkıda bulunur. Bu çember üzerinde $\lvert P_k\rvert \leq Tc^T\delta$, $\lvert z - l\rvert \geq \frac12$ ve $\lvert E(z)\rvert \geq 2^{-ST}$ olur. Böylece küçük integral en çok $Tc^T2^{ST}\delta$'dır. Büyük çember üzerinde @eq:dbak-ratio içindeki gibi $\lvert E(l)/E(z)\rvert \leq (2N^{-1/16})^{ST}$ ve $\lvert z - l\rvert \geq \frac\rho2$ olur. $\lvert E(l)\rvert \leq S_{J+1}^{ST}$ ile şunu elde ederiz:
$$ \lvert f(l)\rvert \leq 2\bigl(2N^{-1/16}\bigr)^{ST}\max_{\lvert z\rvert = \rho}\lvert f(z)\rvert + S_{J+1}^{ST}STc^T2^{ST}\delta . $$
$X = N^{3 + J/16}$ olsun. @sec:dbak-extrapolation kısmındaki gibi $ST \geq X/2^{J+2}$ ve $L\rho \leq X$ olur, kestirim 1 de $\max\lvert f\rvert \leq e^{cX}$ verir. Birinci terimde bir $c' > 0$ sabiti ile $(2N^{-1/16})^{ST} \leq \exp(-c'X\log N)$ olur. $ST \leq N^8$ ve $S_{J+1} \leq N^6$ olduğundan ikinci terim en çok $\exp(cN^8\log N)\delta$'dır. Böylece
$$ \lvert\psi_m(l)\rvert \leq \lvert f(l)\rvert + \delta \leq 2\exp(cX - c'X\log N) + \exp(cN^8\log N)\delta . $$
Öte yandan $N^3 + Ll \leq N^3 + LS_{J+1} \leq 2X$ olur. Böylece sıfırdan farklı bir $\psi_m(l)$, kestirim 2 gereğince $\lvert\psi_m(l)\rvert \geq \exp(-2cX)$ eşitsizliğini sağlar. Büyük $N$ için birinci terim bunun yarısından küçüktür, çünkü $\log N$ büyür. Ayrıca $\exp(cN^8\log N)\delta \leq \exp(cN^8\log N + cN^{63/8} - N^{17/2})$ olur ve büyük $N$ için bu, $e^{-N^8}$'den küçüktür. $X \leq N^{127/16}$ olduğundan bu, büyük $N$ için $\exp(-2cX)$'in yarısından küçüktür. Böylece $\psi_m(l) = 0$.

*Son.* $J_1 = 80$ adımdan sonra $1 \leq l \leq S_{80} = N^6$ için $\psi_0(l) = 0$ olur. $a_\lambda = \alpha_1^{\lambda_1}\alpha_2^{\lambda_2}$ sayıları birbirinden farklıdır, çünkü $\alpha_1$ ve $\alpha_2$ çarpımsal bağımsızdır; ayrıca bu sayılar $0$ değildir. $\psi_0(l) = \sum_\lambda p(\lambda)a_\lambda^l$ ve $(L + 1)^2 \leq N^6$ olduğundan, sabit polinomlarla @lem:dbak-exponential bütün $\lambda$ için $p(\lambda) = 0$ verir. Bu, $p(\lambda)$'ların seçimiyle çelişir.

*Sabit.* $N_0$, yukarıdaki bütün “büyük $N$ için” koşulları $N \geq N_0$ için geçerli olacak şekilde hesaplanabilir bir sayı olsun. $N = \max(N_0, \lceil\log B\rceil)$ alın. O zaman $\lvert\Lambda_0\rvert > \exp(-N^{17/2})$ olur. $\log B \geq \log3 > 1$ olduğundan $N \leq (N_0 + 2)\log B$ olur, bu yüzden her $C \geq (N_0 + 2)^{17/2}$ için şu geçerlidir:
$$ \lvert\Lambda\rvert \geq \lvert\Lambda_0\rvert > \exp\bigl(-(N_0 + 2)^{17/2}(\log B)^{17/2}\bigr) \geq e^{-C(\log B)^9} $$
$b_1 = 0$ ya da $b_2 = 0$ ise $\lvert\Lambda\rvert$ en az $\lvert\log\alpha_i\rvert$'lerin küçüğü kadardır. Bu yüzden $C$ olarak $(N_0 + 2)^{17/2}$ ile iki $\bigl\lvert\log\lvert\log\alpha_i\rvert\bigr\rvert$ sayısının en büyüğünü alın. İspat $\frac{17}2$ üssünü verir ve daha az adım daha küçük bir üs verirdi.
:::

::: solution exr:dbak-near-powers
$0 < \lvert2^a - 3^b\rvert < 100$ olsun. $a = 0$ ise $3^b - 1 < 100$ ve $b \leq 4$ olur. $b = 0$ ise $2^a - 1 < 100$ ve $a \leq 6$ olur. Bu yüzden $a, b \geq 1$ olsun ve önce $b \geq 6$ olsun.

*Doğrusal form.* $\Lambda = b\log3 - a\log2$ ve $X = \max(2^a, 3^b)$ olsun. @exr:dbak-powers-diverge çözümündeki gibi $X(1 - e^{-\lvert\Lambda\rvert}) < 100$ olur, bu yüzden $1 - e^{-\lvert\Lambda\rvert} < 100 \cdot 3^{-b} \leq 0.138$. O zaman $\lvert\Lambda\rvert < 0.149$ olur ve $0 \leq x \leq 0.149$ için geçerli olan $1 - e^{-x} \geq x(1 - \frac x2) \geq 0.92x$ eşitsizliği şunu verir:
$$ \lvert\Lambda\rvert < 120 \cdot 3^{-b} . $$

*İlk sınır.* @thm:dbak-two-logs içinde $\alpha_1 = 2$, $\alpha_2 = 3$, $b_1 = a$, $b_2 = b$ ve $d = 1$ alın. O zaman $a_1 = 1$ ve $a_2 = \log3$ olur ve
$$ \log\lvert\Lambda\rvert \geq -24.34\log3\,\bigl(\max(\log b' + 0.14, 21)\bigr)^2, \qquad b' = \frac a{\log3} + b . $$
$\lvert\Lambda\rvert < 0.149$ ve $b \geq 6$ eşitsizliklerinden $a < 1.63b$ elde ederiz, bu yüzden $b' < 2.5b$. $\log b' + 0.14 \leq 21$ ise $b\log3 < \log120 + 24.34\log3 \cdot 441$ olur, bu yüzden $b < 10739$. Aksi hâlde $b > e^{20.8}/2.5 > 4 \cdot 10^8$ olur ve o zaman $b\log3$, $26.8(\log(2.5b) + 0.14)^2$'den çok daha büyüktür. Bu olanaksızdır. Böylece $b < 11000$.

*İndirgeme.* $\frac{\log3}{\log2}$'nin yakınsayanlarının paydaları $1, 1, 2, 5, 12, 41, 53, 306, 665, 15601, \dots$ sayılarıdır. $1 \leq q < 15601$ için, @thm:cfr-best-approximation gereğince, bütün $p$ tam sayıları için $\lvert q\frac{\log3}{\log2} - p\rvert \geq \lvert665\frac{\log3}{\log2} - 1054\rvert$ olur. Böylece $b < 15601$ için
$$ \lvert\Lambda\rvert \geq \lvert665\log3 - 1054\log2\rvert = 4.365\ldots \cdot 10^{-5} . $$
Bu, $\lvert\Lambda\rvert < 120 \cdot 3^{-b}$ ile birlikte $3^b < 2.75 \cdot 10^6$ verir, bu yüzden $b \leq 13$.

*Tablo.* $b \leq 13$ ve $2^a < 3^{13} + 100$ için `NearPowers` programı bütün ikilileri listeler. $36$ tane $(a, b)$ ikilisi vardır:

| $b$ | $0 < \lvert2^a - 3^b\rvert < 100$ olan $a$ |
| --- | --- |
| $0$ | $1, 2, 3, 4, 5, 6$ |
| $1$ | $0, 1, 2, 3, 4, 5, 6$ |
| $2$ | $0, 1, 2, 3, 4, 5, 6$ |
| $3$ | $0, 1, 2, 3, 4, 5, 6$ |
| $4$ | $0, 1, 2, 3, 4, 5, 6, 7$ |
| $5$ | $8$ |

$6$'dan $13$'e kadar hiçbir $b$ ortaya çıkmaz. En büyük kuvvetler $2^8 - 3^5 = 13$ eşitliğindekilerdir.
:::
