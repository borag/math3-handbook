---
title: Çözümler
source: content/T8-diophantine-approximation/08-roth/solutions.md
source_hash: "3d2c47c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:drot-opening
1. Hata $\frac{29}{23} - \sqrt[3]2 = 9.485\cdot10^{-4}$ ve $\log(1/(9.485\cdot10^{-4}))/\log23 = 2.22$ olur (daha kesin değer $2.2199\ldots$). Burada $a_4 = 1$ ve $q_3 = 23$ olduğundan $2 + \log a_4/\log q_3$ sınırı $2$'dir. Üs biraz daha büyüktür, çünkü hata, $a_4 < t < a_4 + 2$ olmak üzere $1/(tq_3^2)$'dir ve $\log t$, $\log23$ ile karşılaştırıldığında küçük değildir.
2. $\frac{\sqrt2}3$'ün ilkel minimal polinomu $9x^2 - 2$'dir, dolayısıyla $a = 9$. O hâlde $a\alpha = 3\sqrt2$ olur ve minimal polinomu $x^2 - 18$'dir.
3. Evet: yalnızca sonlu sayıda vardır. $q^{\varepsilon/2} \geq 10$ ise $10q^{-2-\varepsilon} \leq q^{-2-\varepsilon/2}$ olur ve teorem $\frac\varepsilon2$ ile uygulanır. Geriye kalan $q$'ların her biri için sonlu sayıda $p$ vardır.
:::

::: answer chk:drot-index
1. $(1, 1, 1)$ noktasındaki değer $0$'dır ve $\partial_{(1,0,0)}$, değeri $1$ olan $x_2x_3$'ü verir. Dolayısıyla indeks $1$'dir.
2. @prop:drot-index-rules içindeki kural 3 gereğince en az $\frac m2 - \frac1{d_1}$.
3. $P = (x_1 - \beta_1)^{d_1}\cdots(x_m - \beta_m)^{d_m}$ alın. Bunun $\beta$'da sıfırdan farklı tek bir Taylor katsayısı vardır ve ağırlığı $1 + \dots + 1 = m$'dir.
:::

::: answer chk:drot-counting
1. $25$ nokta arasında $1 + 2 + 3 + 4 = 10$ nokta vardır. Koşul $\frac{i_1}4 + \frac{i_2}4 \leq \frac34 = 1 - 2\varepsilon$ olduğundan $\varepsilon = \frac18$'dir. Sınır $e^{-4/64}\cdot25 = e^{-1/16}\cdot25 \approx 23.5$'tir.
2. $m \geq 50\log6 = 89.58\ldots$ gerekir, dolayısıyla $m \geq 90$.
3. $e^{ty_i}$'lerin toplamının yerine $\cosh(ty_i)$'lerin toplamını koyar. Tek mertebeden terimler birbirini götürür ve sınır, küçük $t$ için $t$'ye göre ikinci derecedendir. Bu olmasaydı üstte $t$'ye göre doğrusal bir terim bulunurdu.
:::

::: answer chk:drot-polynomial
1. $\alpha^3 = 2$'den $\alpha^4 = 2\alpha$ ve $\alpha^5 = 2\alpha^2$ elde ederiz. En büyük katsayı $2$'dir. $H(f) = 2$ olduğundan @eq:drot-powers sınırı $3^4 = 81$ ve $3^5 = 243$'tür.
2. $\sqrt[3]2$ için $f = x^3 - 2$, $H(f) = 2$ ve $c = 12$ olur. $\frac{1+\sqrt5}2$ için $f = x^2 - x - 1$, $H(f) = 1$ ve $c = 8$ olur.
3. Her iki çarpan da noktada sıfır olur ve her birinin orada sıfırdan farklı bir birinci türevi vardır. Dolayısıyla her birinin indeksi $\frac12$'dir ve kural 2 gereğince çarpımın indeksi $1$'dir. Doğrudan: $(x - y)(xy - 2) = x^2y - xy^2 - 2x + 2y$ ve $\partial_{(2,0)}$, değeri $\sqrt2 \neq 0$ olan $y$'yi verir; ağırlığı $\frac22 = 1$'dir.
:::

::: answer chk:drot-small-value
1. $f$ polinomu indirgenemezdir ve derecesi $n \geq 2$'dir, dolayısıyla rasyonel kökü yoktur. İspat, $q^nf(p/q)$'nun sıfırdan farklı bir tam sayı olduğunu söyler, dolayısıyla $\lvert f(p/q)\rvert \geq q^{-n}$. Bu, Liouville'in ispatındaki alt sınırdır.
2. Burada $q_1^{d_1} = 10^{12}$ ve $q_1^{(1+\eta)d_1} = 10^{14}$. Dolayısıyla $12 \leq 4d_2 \leq 14$ ve $12 \leq 12d_3 \leq 14$. Çözümler $d_2 = 3$ ve $d_3 = 1$'dir.
3. $\frac12 - \frac1{12} - \frac13\bigl(\frac{13}{12}\bigr)^2 = \frac{180 - 169}{432} = \frac{11}{432}$ olur.
:::

::: answer chk:drot-lemma
1. $J_1 = (0, 0)$, $J_2 = (1, 0)$ ve $J_3 = (0, 1)$ alın. Satırlar $(1, x, x^2 + y)$, $(0, 1, 2x)$ ve $(0, 0, 1)$'dir, determinant $1$'dir.
2. $P = (x_1 + 2) + (x_1 + 2)x_2$ olduğundan $P_0 = P_1 = x_1 + 2$'dir. Dolayısıyla $l = 1$, $\varphi_1 = x_1 + 2$ ve $\psi_1 = 1 + x_2$.
3. Varsayım 1, $\omega \leq 10^{-2}$ değerlerine izin verir. $\omega = \frac1{100}$ için sınır $10\,\omega^{1/2} = 1$'dir.
:::

::: answer chk:drot-proof
1. $m > 144\log4 = 199.62\ldots$ gerekir, dolayısıyla en küçük seçim $m = 200$'dür.
2. @prop:drot-index-at-fractions içindeki varsayım 1, her $h$ için $\lvert\alpha - p_h/q_h\rvert < q_h^{-2-\varepsilon}$ olmasını gerektirir. Bir çözümün paydası olmayan bir tam sayı böyle bir kesir vermez.
3. Adım 5: adım 4 ile birlikte $m$ çözüm alır ve her biri bir öncekinin çok ötesinde olmalıdır.
:::

::: answer chk:drot-places
1. Roth teoremi $S = T = \emptyset$ ve $\mu = \nu = 1$ durumudur. $10^n$ paydaları için $S = \emptyset$, $T = \{2, 5\}$, $\mu = 1$ ve $\nu = 0$ alın. Üs $1 + \varepsilon$'dur.
2. $e^{-16.3} \approx 8.3\cdot10^{-8}$ olur ve $\lVert(3/2)^{163}\rVert \approx 0.0045$ çok daha büyüktür.
3. $c > 2$ için. Paydası $q$ olan kısmi toplamın hatası yaklaşık $q^{-c}$'dir ve Roth teoremi $2$'den büyük bir üs gerektirir.
:::

::: answer chk:drot-beyond
1. $a_{35} = 534$'tür. Kestirim $2 + \log534/\log q_{34} = 2.1627\ldots$ olur.
2. Bir yakınsayan için $\lvert\alpha - p_n/q_n\rvert > 1/((a_{n+1} + 2)q_n^2)$. $a_{n+1} \leq (\log q_n)^3$ ise sağ taraf en az $1/(((\log q_n)^3 + 2)q_n^2)$'dir. Dolayısıyla her $k > 3$, bütün büyük $n$'ler için işe yarar.
3. Sürekli kesri sona ermez: her $a_{n+1} = \lfloor q_n^{1/10}\rfloor$ en az $1$'dir.
:::

## Alıştırmalar

::: solution exr:drot-quadratic
$f = ax^2 + bx + e \in \mathbb{Z}[x]$, $\alpha$'nın $a \geq 1$ olan ilkel minimal polinomu, $\alpha'$ da öbür kök olsun. $p/q$, $q \geq 1$ olan bir kesir olsun.

$\lvert\alpha - p/q\rvert \geq 1$ ise $\lvert\alpha - p/q\rvert \geq 1/q^2$. Aksi hâlde $\lvert p/q - \alpha'\rvert < 1 + \lvert\alpha - \alpha'\rvert$. $q^2f(p/q) = ap^2 + bpq + eq^2$ sayısı bir tam sayıdır ve $f$'nin rasyonel kökü olmadığından $0$ değildir. Dolayısıyla
$$ \frac1{q^2} \leq \Bigl\lvert f\Bigl(\frac pq\Bigr)\Bigr\rvert = a\,\Bigl\lvert\frac pq - \alpha\Bigr\rvert\,\Bigl\lvert\frac pq - \alpha'\Bigr\rvert \leq a\,(1 + \lvert\alpha - \alpha'\rvert)\,\Bigl\lvert\frac pq - \alpha\Bigr\rvert . $$
Her iki durumda da $\lvert\alpha - p/q\rvert > c/q^2$ olur; burada $c = \frac1{2a(1 + \lvert\alpha - \alpha'\rvert)}$.

Şimdi $p/q$, @eq:drot-roth eşitsizliğini sağlasın. O hâlde $c/q^2 < q^{-2-\varepsilon}$, dolayısıyla $q^\varepsilon < 1/c$ ve $q < c^{-1/\varepsilon}$. Bu sonlu sayıdaki $q$'nun her biri için sonlu sayıda $p$ vardır. $q$ için bu sınır etkindir.
:::

::: solution exr:drot-index-example
$u = x - 1$ ve $v = y - 1$ ile polinom yalnızca $u^2v$ tek terimlisidir. Dolayısıyla $(1, 1)$'deki sıfırdan farklı tek Taylor katsayısı $J = (2, 1)$'e aittir ve indeks $\frac2{d_1} + \frac1{d_2}$'dir. Bu, $d = (2, 1)$ için $1 + 1 = 2$, $d = (1, 1)$ için $2 + 1 = 3$ ve $d = (3, 3)$ için $\frac23 + \frac13 = 1$ olur.
:::

::: solution exr:drot-three-power
$K \geq 0$ için $q_K = 2^{3^K}$ ve $p_K = \sum_{k\leq K}2^{3^K - 3^k}$ olsun. O hâlde
$$ q_K^{-3} = 2^{-3^{K+1}} < \xi - \frac{p_K}{q_K} = \sum_{k>K}2^{-3^k} < 2\cdot2^{-3^{K+1}} = 2q_K^{-3} . $$

*Aşkın.* $\xi$'nin ikili basamaklarında birler yalnızca ve tümüyle $3^k$ yerlerindedir ve bunların arasındaki uzaklıklar büyür. Dolayısıyla açılım bir yerden sonra periyodik değildir ve $\xi$ irrasyoneldir. $q_K \geq 4$ için $2q_K^{-3} \leq q_K^{-5/2}$ olur. Dolayısıyla sonsuz sayıda farklı $p_K/q_K$ kesri $\varepsilon = \frac12$ ile @eq:drot-roth eşitsizliğini sağlar. @thm:drot-roth gereğince $\xi$ sayısı cebirsel değildir.

*Liouville sayısı değil.* $r/s$, $s \geq 2$ olan bir kesir olsun. $\lvert\xi - r/s\rvert \geq \frac1{16s^3}$ olduğunu gösteririz. $K \geq 0$, $q_K^2 \geq 4s$ olan en küçük tam sayı olsun. $q_0^2 = 4 < 4s$ olduğundan $K \geq 1$ ve $q_{K-1}^2 < 4s$ olur. Dolayısıyla $q_K = q_{K-1}^3 < (4s)^{3/2} = 8s^{3/2}$.

$r/s \neq p_K/q_K$ ise $\lvert r/s - p_K/q_K\rvert \geq 1/(sq_K)$ olur ve $K$'nin seçimi gereğince $2q_K^{-3} \leq \frac1{2sq_K}$ olur. Dolayısıyla
$$ \Bigl\lvert\xi - \frac rs\Bigr\rvert \geq \frac1{sq_K} - \frac2{q_K^3} \geq \frac1{2sq_K} > \frac1{16s^{5/2}} . $$
$r/s = p_K/q_K$ ise $p_K$'nin tek sayı olduğunu kullanırız, çünkü yalnızca son terimi $2^0$ tektir. Dolayısıyla $p_K/q_K$ en sade biçimdedir, $s \geq q_K$ ve $\lvert\xi - r/s\rvert > q_K^{-3} \geq s^{-3}$ olur.

Bir Liouville sayısı için her $n$'ye karşılık $s \geq 2$ ve $\lvert\xi - r/s\rvert < s^{-n}$ olan bir kesir vardır. $n = 7$ için bu $s^4 < 16$ verirdi, bu ise $s \geq 2$ için yanlıştır. Dolayısıyla $\xi$ bir Liouville sayısı değildir ve Liouville teoremi onun aşkın olduğunu göstermez.
:::

::: solution exr:drot-epsilon-zero
$\varepsilon = 0$ için eşitsizlik $\lvert\alpha - p/q\rvert < 1/q^2$'dir. @prop:cfr-dirichlet gereğince her irrasyonel sayının bu özelliği taşıyan sonsuz sayıda kesri vardır. Dolayısıyla $\varepsilon = 0$ ile teorem her cebirsel irrasyonel $\alpha$ için yanlıştır.
:::

::: solution exr:drot-thue-equation
$\beta = \sqrt[4]2$ olsun. $x^4 - 2$ polinomu $2$ asalı için Eisenstein ölçütü gereğince indirgenemezdir, dolayısıyla $\beta$ derecesi $4$ olan bir cebirsel sayıdır.

$y = 0$ ise $x^4 = x$, dolayısıyla $x = 0$ ya da $x = 1$. Şimdi $(x, y)$, $y \neq 0$ olan bir çözüm olsun; $q = \lvert y\rvert$ ve $t = x/y$ olsun.

*Önce $\lvert x\rvert < 2q$.* $\lvert x\rvert \geq 2q$ ise $2y^4 \leq \frac18x^4$ ve $\lvert y\rvert \leq \frac12\lvert x\rvert$ olur. Dolayısıyla $\frac78x^4 \leq \lvert x + y\rvert \leq \frac32\lvert x\rvert$ ve $\lvert x\rvert^3 \leq \frac{12}7$. Bu, $\lvert x\rvert \leq 1$ verir ve $\lvert x\rvert \geq 2$ ile çelişir.

*Sonra $t$, $\beta$'ya ya da $-\beta$'ya yakındır.* $y^4$ ile bölmek $\lvert t^4 - 2\rvert = \lvert x + y\rvert/q^4 < 3/q^3$ verir. $t^4 - 2 = (t^2 + \sqrt2)(t - \beta)(t + \beta)$ olur. İlk çarpan en az $\sqrt2$'dir ve $\lvert t - \beta\rvert$ ile $\lvert t + \beta\rvert$'nın büyük olanı en az $\beta$'dır. Dolayısıyla küçük olanı $\frac3{\sqrt2\,\beta\,q^3} < \frac2{q^3}$'ten küçüktür. Buna göre $x/y$ ve $-x/y$ kesirlerinden biri, $p/q$ biçiminde yazıldığında, şunu sağlar:
$$ \Bigl\lvert\beta - \frac pq\Bigr\rvert < \frac2{q^3} \leq \frac1{q^{5/2}} \qquad\text{şu değerler için: } q \geq 4 . $$
$\varepsilon = \frac12$ ile @thm:drot-roth gereğince $q \geq 4$ olan yalnızca sonlu sayıda $(p, q)$ ikilisi bunu sağlar ve her biri sonlu sayıda $(x, y)$'den gelir. $q < 4$ için $\lvert x\rvert < 2q$ olduğundan bu çözümler de sonlu sayıdadır.

İspat $\lvert y\rvert$ için bir sınır vermez. $\lvert x\rvert, \lvert y\rvert \leq 400$ ile yapılan bir arama yalnızca $(0, 0)$ ve $(1, 0)$'ı bulur.
:::

::: solution exr:drot-almost-all
Khinchin teoremi şunu söyler: $\psi$, pozitif tam sayılar üzerinde artmayan pozitif bir fonksiyon olsun. O hâlde $\lvert\alpha - p/q\rvert < \psi(q)/q$ eşitsizliğinin, $\sum\psi(q)$ ıraksarsa hemen her $\alpha$ için sonsuz sayıda çözümü, yakınsarsa hemen her $\alpha$ için yalnızca sonlu sayıda çözümü vardır.

Önce $q \geq 2$ için $\psi(q) = \frac1{q\log q}$ ve $\psi(1) = \psi(2)$ alın. Bu fonksiyon azalır ve $\int\frac{dt}{t\log t} = \log\log t$ olduğundan $\sum\psi(q)$ integral testi gereğince ıraksar. Dolayısıyla hemen her $\alpha$ için sonsuz sayıda $(p, q)$ ikilisi $\lvert\alpha - p/q\rvert < 1/(q^2\log q)$ eşitsizliğini sağlar. $\alpha$ irrasyonel ise yalnızca sonlu sayıda ikili aynı kesri verir, çünkü sağ taraf $0$'a gider. Dolayısıyla sonsuz sayıda kesir bunu sağlar.

Şimdi $q \geq 2$ için $\psi(q) = \frac1{q(\log q)^{1+\varepsilon}}$ ve $\psi(1) = \psi(2)$ alın. Seri yakınsar, çünkü $\int\frac{dt}{t(\log t)^{1+\varepsilon}} = -\frac1{\varepsilon(\log t)^\varepsilon}$, $t \geq 2$ için sınırlıdır. Dolayısıyla hemen her $\alpha$ için yalnızca sonlu sayıda çözüm vardır. Bütün $\varepsilon > 0$ üzerinden birleşim için $\varepsilon = 1, \frac12, \frac13, \dots$ alın: ölçüsü $0$ olan kümelerin sayılabilir bir birleşiminin ölçüsü $0$'dır.
:::

::: solution exr:drot-count-one
$x = (\frac12 - \varepsilon)d \geq 0$ olsun. $0 \leq i \leq x$ olan $i$ tam sayıları $0, 1, \dots, \lfloor x\rfloor$'tir, dolayısıyla bunlardan $\lfloor x\rfloor + 1 \leq x + 1$ tane vardır. $x + 1 \leq (1 - 2\varepsilon^2)(d + 1)$ olduğunu iddia ediyoruz. Fark şudur:
$$ (1 - 2\varepsilon^2)(d + 1) - \Bigl(\frac12 - \varepsilon\Bigr)d - 1 = d\Bigl(\frac12 + \varepsilon - 2\varepsilon^2\Bigr) - 2\varepsilon^2 . $$
Parantez $\frac12 + \varepsilon(1 - 2\varepsilon) \geq 0$'dır ve $d \geq 1$'dir. Dolayısıyla fark en az $\frac12 + \varepsilon - 4\varepsilon^2 = \frac12(1 - 2\varepsilon)(1 + 4\varepsilon) \geq 0$'dır. $u = 2\varepsilon^2$ için $1 - u \leq e^{-u}$ ile sayı en çok $e^{-2\varepsilon^2}(d + 1)$'dir.

Lean ispatı aynı adımları izler. Süzülen küme, $\lfloor x\rfloor + 1$'den küçük sayıların bir alt kümesidir.

```lean
import Mathlib.Analysis.SpecialFunctions.Exp

example (d : ℕ) (hd : 1 ≤ d) (ε : ℝ) (h0 : 0 ≤ ε) (h1 : ε ≤ 1 / 2) :
    (((Finset.range (d + 1)).filter (fun i : ℕ => (i : ℝ) ≤ (1 / 2 - ε) * d)).card : ℝ)
      ≤ Real.exp (-2 * ε ^ 2) * (d + 1) := by
  have hd' : (1 : ℝ) ≤ d := by exact_mod_cast hd
  have hx : 0 ≤ (1 / 2 - ε) * (d : ℝ) :=
    mul_nonneg (by linarith) (by linarith)
  have hsub : (Finset.range (d + 1)).filter (fun i : ℕ => (i : ℝ) ≤ (1 / 2 - ε) * d)
      ⊆ Finset.range (⌊(1 / 2 - ε) * (d : ℝ)⌋₊ + 1) := by
    intro i hi
    have h := (Finset.mem_filter.mp hi).2
    exact Finset.mem_range.mpr (Nat.lt_succ_of_le (Nat.le_floor h))
  have hcard := Finset.card_le_card hsub
  rw [Finset.card_range] at hcard
  have hcard' : (((Finset.range (d + 1)).filter
      (fun i : ℕ => (i : ℝ) ≤ (1 / 2 - ε) * d)).card : ℝ)
      ≤ (⌊(1 / 2 - ε) * (d : ℝ)⌋₊ : ℝ) + 1 := by exact_mod_cast hcard
  have hfloor := Nat.floor_le hx
  have hexp := Real.add_one_le_exp (-2 * ε ^ 2)
  have hb : 0 ≤ 1 / 2 + ε - 2 * ε ^ 2 := by nlinarith
  have hc : 0 ≤ 1 / 2 + ε - 4 * ε ^ 2 := by nlinarith
  have hkey : (1 / 2 - ε) * (d : ℝ) + 1 ≤ (-2 * ε ^ 2 + 1) * (d + 1) := by
    nlinarith [mul_nonneg hb (sub_nonneg.mpr hd')]
  have hmul := mul_le_mul_of_nonneg_right hexp (by linarith : (0 : ℝ) ≤ (d : ℝ) + 1)
  linarith
```
:::

::: solution exr:drot-chebyshev
$w(I) = \sum_hi_h/d_h$ ve $u_h(I) = i_h/d_h - \frac12$ olsun, dolayısıyla $w - \frac m2 = \sum_hu_h$. $\sum_{I\in B}(w(I) - \frac m2)^2$ toplamını sınırlarız. $h \neq h'$ için $u_hu_{h'}$'nün kutu üzerindeki toplamı $\sum_{i=0}^{d_h}(\frac i{d_h} - \frac12) = 0$ çarpanını içerir. Dolayısıyla yalnızca kareler kalır. $d = d_h$ ile
$$ \frac1{d+1}\sum_{i=0}^d\Bigl(\frac id - \frac12\Bigr)^2 = \frac{2d + 1}{6d} - \frac14 = \frac{d + 2}{12d} \leq \frac14 . $$
Dolayısıyla $\sum_{I\in B}(w(I) - \frac m2)^2 \leq \frac m4N$. $w(I) \leq \frac m2 - \varepsilon m$ olan her nokta bu toplama en az $\varepsilon^2m^2$ katkıda bulunur. Dolayısıyla bunlardan en çok $\frac{m}{4\varepsilon^2m^2}N = \frac N{4\varepsilon^2m}$ tane vardır.

Bu, Roth teoremi için yeterlidir. Lemma yalnızca @prop:drot-polynomial içinde kullanılır; orada denklemlerin sayısı $M$ en çok $\frac N2$ olmalıdır. Şimdi $M \leq \frac{nN}{4\varepsilon^2m}$ olur ve bu, $m \geq \frac n{2\varepsilon^2}$ ise en çok $\frac N2$'dir. Bu koşul @eq:drot-m koşulunun yerine geçer. İspatın geri kalanı yalnızca $m$'nin kesirlerden önce $\varepsilon$ ve $\alpha$'dan belirlenip sabitlendiğini kullanır. Büyük $n$ için bu $m$, $\log(2n)$'li olandan daha büyüktür, dolayısıyla Roth lemmasının sabitleri daha kötüdür.
:::

::: solution exr:drot-expansion
Kutu üzerinde $P = \sum_Ip_Ix^I$ yazın. @eq:drot-divided-monomial gereğince
$$ \partial_JP(r) = \sum_{I\geq J}p_I\binom IJ\prod_h\Bigl(\frac{p_h}{q_h}\Bigr)^{i_h - j_h} . $$
$0 \leq i_h - j_h \leq d_h$ olduğundan her çarpım, $q_1^{d_1}\cdots q_m^{d_m}$ ile çarpıldıktan sonra bir tam sayı olur. Dolayısıyla $q_1^{d_1}\cdots q_m^{d_m}\partial_JP(r)$ bir tam sayıdır.

Sınır için $\lvert r_h\rvert^{i_h-j_h} \leq \max(1, \lvert r_h\rvert)^{d_h}$ ve $\lvert p_I\rvert \leq H(P)$ olur. Dolayısıyla $\lvert\partial_JP(r)\rvert$ en çok $H(P)\prod_h\max(1, \lvert r_h\rvert)^{d_h}$ ile şunun çarpımıdır:
$$ \sum_{I\in B}\binom IJ = \prod_{h=1}^m\,\sum_{i=0}^{d_h}\binom i{j_h} = \prod_{h=1}^m\binom{d_h+1}{j_h+1} \leq 2^{d_1+\dots+d_m} . $$
İkinci eşitlik, Pascal üçgeninin bir köşegeni boyunca alınan toplamdır. Eşitsizlik geçerlidir, çünkü $\binom{d+1}{j+1} = \binom dj + \binom d{j+1}$, toplamı $2^d$ olan $d$ satırının iki farklı elemanının toplamıdır.

Bu, @prop:drot-index-at-fractions ispatının kullandığı $2^D\cdot2^DH(P)$ sınırından daha iyidir, ama fark orada önemli değildir.
:::

::: solution exr:drot-derivative-index
$P = x^2 + y$ ve $d = (2, 2)$ için iki terimin ağırlıkları $1$ ve $\frac12$'dir, dolayısıyla $\operatorname{ind}P = \frac12$. $J = (1, 0)$ olsun. O hâlde $\partial_JP = 2x$'in indeksi $\frac12$'dir, ama kural 3 yalnızca $\frac12 - \frac12 = 0$ verir. Türev, en küçük ağırlıklı $y$ terimini yok etmiştir.

Bir değişkende $R(\beta) \neq 0$ ve $k \geq j$ olmak üzere $P = (x - \beta)^kR$ olsun. Dolayısıyla $a_k \neq 0$ ile $P = \sum_{i\geq k}a_i(x - \beta)^i$ olur ve
$$ \partial_jP = \sum_{i\geq k}\binom ija_i(x - \beta)^{i-j} . $$
En düşük terimin katsayısı $\binom kja_k$'dir. Bu $0$ değildir, çünkü $k \geq j$ ve karakteristik $0$'dır. Dolayısıyla indeks $\frac{k-j}d = \operatorname{ind}P - \frac jd$'dir.
:::

::: solution exr:drot-wronskian-three
$J_1 = (0, 0)$, $J_2 = (1, 0)$ ve $J_3 = (0, 1)$ alın. $x$, $y$ ve $xy$ için satırlar $(x, y, xy)$, $(1, 0, y)$ ve $(0, 1, x)$'tir ve
$$ \det = x(0\cdot x - y\cdot1) - y(1\cdot x - y\cdot0) + xy(1\cdot1 - 0\cdot0) = -xy - xy + xy = -xy \neq 0 . $$
İkinci üçlü için $(x + y) + (x - y) - 2x = 0$ olur, dolayısıyla polinomlar $\mathbb{Q}$ üzerinde doğrusal bağımlıdır. @lem:drot-wronskian ispatının ilk kısmı gereğince her genelleştirilmiş Wronskiyen $0$'dır.
:::

::: solution exr:drot-char-p
$K$'nin karakteristiği $p$ olsun; $k = 1$, $\varphi_1 = 1$ ve $\varphi_2 = x^p$ alın. Bunlar $K$ üzerinde doğrusal bağımsızdır. Bir genelleştirilmiş Wronskiyende $J_1 = 0$ ve $J_2 \in \{0, 1\}$ olur. $J_2 = 0$ için iki satır eşittir, dolayısıyla determinant $0$'dır. $J_2 = 1$ için ikinci satır $(0, px^{p-1}) = (0, 0)$'dır ve determinant yine $0$'dır. Dolayısıyla polinomlar bağımsız olduğu hâlde bütün genelleştirilmiş Wronskiyenler $0$'dır.

İspat adım 1'de bozulur. Zincir $W_0$'dan $W_1$'e büyümez, ama $\partial^{(p)}x^p = 1$ olduğundan $W_p$'de yeniden büyür. Orada $j'_h + 1 = p$ çarpanı $K$'de $0$'dır.
:::

::: solution exr:drot-lemma-one
$\gcd(p, q) = 1$ olduğundan $qx - p$ polinomu ilkeldir. Gauss lemması (@thm:pring-gauss-lemma) gereğince kuvveti $(qx - p)^k$ ilkeldir. Dolayısıyla $\mathbb{Z}[x]$ içinde $P$'yi böler (@lem:pring-divides-primitive) ve $R \in \mathbb{Z}[x]$, $R \neq 0$ ile $P = (qx - p)^kR$ olur. $P$'nin baş katsayısı, $R$'ninkinin $q^k$ katıdır. Dolayısıyla $q^k \leq H(P)$.

Bu, $m = 1$ için Roth lemmasıdır. $P$'nin derecesi en çok $d_1$, $H(P) \leq q_1^{\omega d_1}$ olsun ve $P$'nin, $q_1 > 1$ olan $p_1/q_1$'de mertebesi $k$ olan bir sıfırı bulunsun. O hâlde $q_1^k \leq q_1^{\omega d_1}$, dolayısıyla $k \leq \omega d_1$ olur ve $k/d_1$ indeksi en çok $\omega$'dır.

Şimdi $0 \leq p \leq q$ ile $P = (qx - p)^k$ olsun. $x^i$'nin katsayısının mutlak değeri $\binom kiq^ip^{k-i}$'dir. Bu sayıların toplamı $(q + p)^k \leq (2q)^k$'dir, dolayısıyla $H(P) \leq (2q)^k$ olur ve $i = k$, $H(P) \geq q^k$ verir.
:::

::: solution exr:drot-ten-power
$n_k = \lfloor2.5^k\rfloor$ ve $\xi = \sum_{k\geq1}10^{-n_k}$ olsun. $n_k$ sayıları kesin olarak artar ve $n_{k+1} - n_k \to \infty$. $\xi$'nin ondalık basamakları $n_k$ yerlerinde bir, başka yerlerde sıfırdır, dolayısıyla bir yerden sonra periyodik değildir ve $\xi$ irrasyoneldir.

$q = 10^{n_K}$ ve $p = q\sum_{k\leq K}10^{-n_k}$ olsun. O hâlde $n_{K+1} > 2.5^{K+1} - 1 \geq 2.5\,n_K - 1$ ve
$$ 0 < \xi - \frac pq < 2\cdot10^{-n_{K+1}} < 20\,q^{-5/2} \leq q^{-9/4} \qquad\text{şu sağlanınca: } q^{1/4} \geq 20 . $$
Bunlar sonsuz sayıda farklı kesirdir. Dolayısıyla $\xi$, $\varepsilon = \frac14$ ile @thm:drot-roth gereğince aşkındır.

$2.5$ yerine $1.5$ için hata en az $10^{-n_{K+1}} \geq 10^{-1.5(n_K+1)} = 10^{-1.5}q^{-1.5}$'tir. Büyük $q$ için bu, $q^{-2}$'den fazladır, dolayısıyla bu kesirler @eq:drot-roth eşitsizliğini sağlamaz. Toplam yine de aşkındır; bu, @cor:drot-lacunary ispatındaki gibi, $T = \{2, 5\}$ ile Ridout teoreminden çıkar.
:::

::: solution exr:drot-tower
$\delta = \varepsilon/4$ olsun. @thm:dcfr-exponent ve $\mu(\alpha) = 2$ gereğince bütün büyük $n$'ler için $a_{n+1} \leq q_n^\delta$ olur. $q_{n-1} \leq q_n$ ve $q_n^\delta \geq 1$ olduğundan
$$ q_{n+1} = a_{n+1}q_n + q_{n-1} \leq (a_{n+1} + 1)q_n \leq 2q_n^{1+\delta} \leq q_n^{1+2\delta} \qquad\text{şu sağlanınca: } q_n^\delta \geq 2 . $$
Bu, $q_{n_0} > e$ olmak üzere bütün $n \geq n_0$ için geçerli olsun. Tümevarımla $\log q_n \leq (1 + 2\delta)^{n-n_0}\log q_{n_0}$. Dolayısıyla
$$ \log\log q_n \leq (n - n_0)\log(1 + 2\delta) + \log\log q_{n_0} \leq 2\delta n + \log\log q_{n_0} . $$
$2\delta = \frac\varepsilon2$ olduğundan sağ taraf, $n \geq \frac2\varepsilon\log\log q_{n_0}$ için en çok $\varepsilon n$'dir.
:::

::: solution exr:drot-decreasing-degrees
$0 < \omega < \frac1{100}$ olsun, $p/q$ en sade biçimde ve $q \geq 64^{1/\omega}$ olan bir kesir olsun ve $p_1/q_1 = p_2/q_2 = p/q$ olsun. $d_1 = d_2 = d$ ve $P = (x_1 - x_2)^d$ olsun. $m = 2$ için @thm:drot-roth-lemma varsayımlarını kontrol ederiz.

- Varsayım 1, $0 < \omega \leq 10^{-2}$'dir ve sağlanır.
- Varsayım 3 sağlanır: $q_2^{d_2} = q_1^{d_1}$ ve $q^\omega \geq 64$.
- Varsayım 4 sağlanır: $H(P) = \max_i\binom di \leq 2^d \leq 64^d \leq q^{\omega d}$.

Varsayım 2 yanlıştır, çünkü $d_2 = d_1 > \omega d_1$. $u = x_1 - \frac pq$ ve $v = x_2 - \frac pq$ ile $P = (u - v)^d$ olur. Her $u^iv^{d-i}$ teriminin ağırlığı $\frac id + \frac{d-i}d = 1$'dir. Dolayısıyla $P$'nin $(\frac pq, \frac pq)$'daki indeksi $1$'dir. Ama lemmanın sonucu $\operatorname{ind}P \leq 10\sqrt\omega < 1$ olurdu. Dolayısıyla lemma, varsayım 2 olmadan yanlıştır.
:::

::: hint exr:drot-window
İki $q < q'$ çözümü için $\tau = 2 + \varepsilon$ ile @lem:dsie-gap sonucunu kullanın.
:::

::: solution exr:drot-window
*Bir pencere.* $Q \geq 4^{1/\varepsilon}$ olsun ve $p/q \neq p'/q'$, en sade biçimde ve $Q \leq q \leq q'$ olan iki çözüm olsun. $\tau = 2 + \varepsilon$ ile @lem:dsie-gap gereğince
$$ q' > \tfrac12q^{1+\varepsilon} \geq q^{1+\varepsilon/2} , $$
çünkü $q^{\varepsilon/2} \geq Q^{\varepsilon/2} \geq 2$. Dolayısıyla farklı çözümlerin paydaları farklıdır. $q^{(1)} < \dots < q^{(s)}$, $s \geq 1$ olmak üzere, $[Q, Q^k]$ içindeki paydalar olsun. O hâlde $q^{(s)} \geq Q^{(1+\varepsilon/2)^{s-1}}$ olur ve $q^{(s)} \leq Q^k$, $(1 + \frac\varepsilon2)^{s-1} \leq k$ verir. Dolayısıyla $s \leq 1 + \log k/\log(1 + \frac\varepsilon2)$.

*Pencerelerin sayısı.* $\alpha$, derecesi $n$ olan bir cebirsel tam sayı olsun ve Kısım 8.7'deki 1-3 seçimlerini yapın. $B$, $B^\eta \geq C_1$ ve $B^\omega \geq c^2$ olan en küçük tam sayı olsun. En sade biçimde ve $q \geq B$ olan çözümleri ele alırız. Böyle çözümler varsa $p_1/q_1$ bunların en küçük paydalı olanlarından biri olsun. $p_h/q_h$ seçilmişse ve $q > q_h^{2/\omega}$ olan bir çözüm varsa, $p_{h+1}/q_{h+1}$ böyle çözümlerden en küçük paydalı olan biri olsun.

Bu süreç, $s \leq m - 1$ olan bir $p_s/q_s$ ile durur. Durmazsa adım 4 ve 5'teki gibi $p_1/q_1, \dots, p_m/q_m$ elde ederiz ve adım 6'daki derecelerle @thm:drot-roth ispatı bir çelişki verir. Şimdi $p/q$, en sade biçimde ve $q \geq B$ olan herhangi bir çözüm olsun. O hâlde $q \geq q_1$. $h$, $q_h \leq q$ olan en büyük indis olsun. $q > q_h^{2/\omega}$ ise $p_{h+1}/q_{h+1}$ vardır ve $q_{h+1} \leq q$ olur; bu, $h$'nin seçimiyle çelişir. Dolayısıyla $q$, $[q_h, q_h^{2/\omega}]$ penceresindedir ve en çok $m - 1$ pencere vardır.

*Birlikte.* Ayrıca $B \geq 4^{1/\varepsilon}$ ise $q \geq B$ olan çözümlerin sayısı en çok şudur:
$$ (m - 1)\Bigl(1 + \frac{\log(2/\omega)}{\log(1 + \varepsilon/2)}\Bigr) . $$
Buradaki bütün sayılar $\varepsilon$ ve $f$'den hesaplanabilir; $q < B$ olan sonlu sayıda $q$ ve her biri için en çok iki $p$ vardır. Bu, @thm:drot-davenport-roth teoremini cebirsel tam sayılar için ispatlar. Pencerelerin nerede olduğunu hâlâ bilmiyoruz.
:::

::: solution exr:drot-cube-root-compute
$f_0 = x^3 - 2$ ile başlayın. Her adımda $a$, $1$'den büyük kökün tam kısmıdır ve bir sonraki polinom $-x^3f(a + 1/x)$'tir. Baş katsayısı pozitif olan ve $1$'den büyük tek bir gerçek kökü bulunan üçüncü dereceden bir polinom için $a$, $f(a) < 0$ olan son tam sayıdır.

- $f_0(1) = -1$ ve $f_0(2) = 6$, dolayısıyla $a_0 = 1$. $f_0(1 + y) = y^3 + 3y^2 + 3y - 1$'den $f_1 = x^3 - 3x^2 - 3x - 1$ elde ederiz.
- $f_1(3) = -10$ ve $f_1(4) = 3$, dolayısıyla $a_1 = 3$. $f_1(3 + y) = y^3 + 6y^2 + 6y - 10$'dan $f_2 = 10x^3 - 6x^2 - 6x - 1$ elde ederiz.
- $f_2(1) = -3$ ve $f_2(2) = 43$, dolayısıyla $a_2 = 1$. $f_2(1 + y) = 10y^3 + 24y^2 + 12y - 3$'ten $f_3 = 3x^3 - 12x^2 - 24x - 10$ elde ederiz.

Bir sonraki adımda $f_3(5) = -55$ ve $f_3(6) = 62$ olur, dolayısıyla $a_3 = 5$. Program şu $40$ bölümü verir:
$$ \begin{aligned} [1;\ &3, 1, 5, 1, 1, 4, 1, 1, 8, 1, 14, 1, 10, 2, 1, 4, 12, 2, 3, 2, \\ &1, 3, 4, 1, 1, 2, 14, 3, 12, 1, 15, 3, 1, 4, 534, 1, 1, 5, 1, \dots] . \end{aligned} $$

@thm:dcfr-exponent gereğince $p_n/q_n$'nin üssü, $a_{n+1}$ büyükse $2 + \log a_{n+1}/\log q_n$'ye yakındır. $q_2 = 4$ ve $a_3 = 5$ için bu $3.16$'dır, gerçek üs ise $3.33$'tür. $q_{12} = 76504$ ve $a_{13} = 10$ için $2.2155\ldots$ değerine karşı $2.2047\ldots$ olur; $q_{34}$ ve $a_{35} = 534$ için her ikisi de $2.1627$ ile başlar. $\log a_{n+1}/\log q_n$ sayısı bu aralıkta yalnızca $n = 2$, $5$, $8$ ve $10$ için $0.3$'ün üzerindedir. Dolayısıyla $q_n$ büyüdükçe büyük bölümlerin etkisi gitgide azalır; Roth teoremi de limit için bunu söyler.
:::
