---
title: "Çözümler"
source: content/D4-probabilistic-method/10-discrepancy/solutions.md
source_hash: "b55d1b91"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dsc-opening
1. $S_1$ kümesinin 3 noktası vardır, dolayısıyla $\chi(S_1)$ tek sayıdır ve diskrepans en az 1'dir. $\chi = (1, -1, 1, -1, -1)$ boyaması $\chi(S_1) = 1$, $\chi(S_2) = -1$ ve $\chi(S_3) = 0$ verir. Dolayısıyla $\operatorname{disc}(\mathcal{S}) = 1$'dir.
2. Sınır, iki basamağa kadar $\sqrt{200 \ln 200} = 32.55$'tir. 100 noktalı bir kümenin toplamı 100 olabilir, dolayısıyla teorem olanaklı en büyük toplamı üçte birinden aza indirir.
3. $\exp(-2 s^2/(4 \lvert S \rvert))$'yi, bütün kümeler için ortak bir sınır olan $\exp(-s^2/(2n))$ ile değiştirmek için $\lvert S \rvert \le n$'yi kullanır. Her kümenin en çok $s$ noktası varsa aynı ispat $\sqrt{2 s \ln(2m)}$ verir (@exr:dsc-random-small-sets).
:::

::: answer chk:dsc-hadamard
1. $H_4$'ün satırları $(1, 1, 1, 1)$, $(1, -1, 1, -1)$, $(1, 1, -1, -1)$ ve $(1, -1, -1, 1)$'dir. Dolayısıyla $S_1 = \{1, 2, 3, 4\}$, $S_2 = \{1, 3\}$, $S_3 = \{1, 2\}$ ve $S_4 = \{1, 4\}$'tür.
2. $H^{\mathsf T} \mathbf{1} = n e_1$ adımında. İlk sütun $\mathbf{1}$'dir, dolayısıyla toplamı $n$'dir; öteki her sütun ilkine ortogonaldir, dolayısıyla toplamı 0'dır. Bu, @eq:dsc-hadamard-sum içindeki $(H x) \cdot \mathbf{1} = n x_1$'i verir.
3. $(3/4)^{100} \approx 3.2 \cdot 10^{-13}$'tür. Demek ki 100 nokta üzerinde 100 kümeden oluşan rastgele sistemlerin, $3.2 \cdot 10^{-13}$'ten küçük bir oranı dışında hepsinin diskrepansı $10/8$'den büyük, yani en az 2'dir.
:::

::: answer chk:dsc-partial
1. $y = (0, 1, -1, 0)$'dır. $\chi_1$ ile $\chi_2$'nin farklı olduğu noktalar olan 2 boyalı noktası vardır ve $y(\{1, 2, 3\}) = 0$'dır.
2. $\Delta = 5/2$ ile @eq:dsc-box, $B_1 = \lfloor 4/5 + 1/2 \rfloor = 1$ ve $B_2 = \lfloor -3/5 + 1/2 \rfloor = -1$ verir, dolayısıyla kutu $(1, -1)$'dir. 1, 2, 3, 4 ve 5 noktalarını $+1$, 6'dan 10'a kadar olan noktaları $-1$ ile boyayın. O zaman $\chi(S_1) = 5 - 1 = 4$ ve $\chi(S_2) = 2 - 5 = -3$ olur.
3. Sınır $4 \sqrt{100 \ln 20} = 69.2$'dir, @thm:dsc-random ise $\sqrt{200 \ln 2000} = 39.0$ verir. Burada rastgele boyamanın sınırı daha iyidir. Kısmi boyama sınırı yalnızca büyüme mertebesinde, $m/n$ sabitken büyük $n$ için üstündür ve noktaların yalnızca bir kısmını boyar.
:::

::: answer chk:dsc-spencer
1. $j$ turunda, $P_j$'ye indirgenmiş aynı $m$ küme ve $n_j \le n \le m$ nokta vardır.
2. 10 turdan sonra en çok $0.9^{10} \cdot 1000 = 348.7$, yani en çok 348 nokta kalır. $0.9^{66} \cdot 1000 = 0.955 < 1$ olduğundan 66. turdan önce hiç nokta kalmamıştır ve ispat 66 tur içinde durur.
3. $120 + 78 \sqrt{\ln 100} = 287.4$'tür. @thm:dsc-random teoreminin sınırı $\sqrt{2 \ln(2 \cdot 10^8)} = 6.18$'dir ve çok daha küçüktür. Spencer'ın sınırının mertebesi daha iyidir, ama sabitleri büyüktür (@pit:dsc-constants).
:::

::: answer chk:dsc-beck-fiala
1. $t = 1$ için sayım $2a \le p$ verir, dolayısıyla $p \ge 1$ olduğundan $a \le p/2 < p$'dir. Teorem $\operatorname{disc}(\mathcal{S}) \le 1$ olduğunu söyler. Her nokta en çok bir kümededir, dolayısıyla kümeler ayrıktır. Her kümenin noktalarını dönüşümlü olarak $+1, -1, +1, \dots$ ile boyayın; o zaman her toplam 0 ya da 1'dir.
2. Böyle bir küme başlangıçta aktif değildir ve orada $x(S) = 0$'dır. İspat $\lvert \chi(S) \rvert < 2t$, yani en çok $2t - 1$ verir. Kümenin en çok $t$ noktası vardır, dolayısıyla $\lvert \chi(S) \rvert \le \lvert S \rvert \le t$'dir; bu, $t \ge 2$ için daha iyi bir sınırdır.
3. Her biri tek sayı olan 3 sayının toplamı tek sayıdır ve $\lvert \chi(S) \rvert \le 3$'tür. Dolayısıyla değer 1 ya da 3'tür. İspatın $2t - 1 = 7$ sınırı burada hiçbir şey eklemez.
:::

::: answer chk:dsc-hereditary
1. $J$'ye kısıtlama, yalnızca $J$ kümesinden oluşur. Diskrepansı, $\lvert J \rvert$ çift sayıysa 0, $\lvert J \rvert$ tek sayıysa 1'dir. Bir noktalı bir $J$ kümesi 1 verir, dolayısıyla $\operatorname{herdisc}(\mathcal{S}) = 1$'dir.
2. Burada $H = 1$'dir. $1/2$ bileşenleri $2^{-1}$'in tek sayı katlarıdır, dolayısıyla $J = \{1, 2\}$'dir. Kısıtlama yalnızca $\{1, 2\}$ kümesinden oluşur ve $z = (1, -1, 0)$, $z(S_1 \cap J) = 0$ verir. O zaman $w' = w + z/2 = (1, 0, 0)$ olur. $k = 0$ durumu $x_1 = 1$'i korur ve $\{2, 3\}$'ü diskrepansı en çok 1 olacak biçimde boyar; örneğin $x = (1, 1, -1)$. O zaman $x(S_1) - w(S_1) = 1 - 1 = 0$'dır, dolayısıyla $E(x, w) = 0 \le 3/2$'dir.
3. Bir noktalı dört küme; $\{1, 2\}$, $\{2, 3\}$, $\{3, 4\}$, $\{1, 3\}$, $\{2, 4\}$, $\{1, 4\}$; $\{1, 2, 3\}$, $\{2, 3, 4\}$ ve $\{1, 2, 3, 4\}$. Toplamı $4 + 6 + 2 + 1 = 13$'tür.
:::

::: answer chk:dsc-algorithms
1. $c = 4 \sqrt{\ln 16}$ için $c^2/16 = \ln 16$'dır, dolayısıyla $n \exp(-c^2/16) = n/16$'dır ve eşitlik geçerlidir. Ayrıca $c = 4 \sqrt{2.7726} = 6.66$'dır.
2. O noktada $x_1$ koordinatı donmuştur ve küme sıkıdır. $(1, 0)$ ve $(1, 1)$ vektörleri $\mathbb{R}^2$'yi gerer, dolayısıyla bir adım için hiçbir yön kalmaz. $(1, -1/2)$ noktası politopun bir köşesidir.
3. $\tau u$ adımı, her sıkı kümenin sıfırlardan ve birlerden oluşan $v_i$ vektörüne ortogonaldir. Dolayısıyla $x(S_i) = x \cdot v_i$ değişmez.
:::

## Alıştırmalar

::: solution exr:dsc-subsets-four
$[n]$'nin bir boyamasının $+1$'li $p$ ve $-1$'li $n - p$ noktası olsun. $+1$'li noktaların kümesinin toplamı $p$, $-1$'li noktaların kümesinin toplamı $-(n - p)$'dir. Dolayısıyla diskrepans en az $\max(p, n - p) \ge \lceil n/2 \rceil$'dir. $p = \lceil n/2 \rceil$ için her toplam $-(n - p)$ ile $p$ arasındadır, dolayısıyla her $\lvert \chi(S) \rvert \le \lceil n/2 \rceil$'dir. Demek ki diskrepans $\lceil n/2 \rceil$'dir ve $n = 4$ için 2'dir.
:::

::: solution exr:dsc-set-sums
Toplamlar $\chi(S_1) = 1 - 1 - 1 = -1$, $\chi(S_2) = -1 + 1 - 1 = -1$, $\chi(S_3) = 1 + 1 + 1 = 3$ ve $\chi(S_4) = -1 + 1 - 1 = -1$'dir. Dolayısıyla $\operatorname{disc}(\mathcal{S}, \chi) = 3$'tür. $(1, 1, -1, -1, 1, -1)$ boyaması $1, -1, 1, -1$ toplamlarını verir, dolayısıyla diskrepansı 1'dir. Her kümenin 3 noktası vardır, dolayısıyla her toplam tek sayıdır ve hiçbir zaman 0 değildir.
:::

::: solution exr:dsc-sylvester-four
$H_4$'ün satırları $(1, 1, 1, 1)$, $(1, -1, 1, -1)$, $(1, 1, -1, -1)$ ve $(1, -1, -1, 1)$'dir. Her sütunun $\pm 1$ olan 4 elemanı vardır, dolayısıyla uzunluğunun karesi 4'tür; farklı iki sütun ise tam olarak 2 yerde aynıdır, dolayısıyla iç çarpımları 0'dır. Böylece $H_4^{\mathsf T} H_4 = 4 I$'dır.

Kümeler $S_1 = \{1, 2, 3, 4\}$, $S_2 = \{1, 3\}$, $S_3 = \{1, 2\}$ ve $S_4 = \{1, 4\}$'tür. Her birinin nokta sayısı çift sayıdır, dolayısıyla her toplam çift sayıdır. $S_2$, $S_3$ ve $S_4$ üzerinde 0 toplamı $x_3 = x_2 = x_4 = -x_1$ gerektirir ve o zaman $\chi(S_1) = -2 x_1 \ne 0$ olur. Dolayısıyla diskrepans en az 2'dir. $(1, -1, -1, -1)$ boyaması $-2, 0, 0, 0$ toplamlarını verir, dolayısıyla diskrepans 2'dir. Teorem $\sqrt{4}/2 = 1$ sınırını verir.
:::

::: solution exr:dsc-progression-count
$[5]$ içinde bir noktalı 5 küme vardır. Adımı 1, nokta sayısı 2 ile 5 arasında olan $4 + 3 + 2 + 1 = 10$ dizi vardır. Adımı 2 olanlar $\{1, 3\}$, $\{2, 4\}$, $\{3, 5\}$ ve $\{1, 3, 5\}$'tir. Adımı 3 olanlar $\{1, 4\}$ ve $\{2, 5\}$, adımı 4 olan ise $\{1, 5\}$'tir. Toplam $5 + 10 + 4 + 2 + 1 = 22$'dir. $a < b$ olan bir $\{a, b\}$ kümesi, ilk noktası $a$, adımı $b - a$ olan 2 noktalı dizidir. Dolayısıyla iki noktalı $n(n - 1)/2$ kümenin her biri $\mathcal{P}_n$'dedir.
:::

::: solution exr:dsc-binary-numbers
Üç basamağa kadar $h(0.1) = 0.1 \log_2 10 + 0.9 \log_2 (10/9) = 0.469$ ve $h(0.2) = 0.2 \log_2 5 + 0.8 \log_2 (5/4) = 0.722$'dir. $0.6 n - 1 > 0.469 n$ eşitsizliği $0.131 n > 1$ demektir, dolayısıyla $n > 7.63$'tür ve en küçük $n$ 8'dir. $\{-1, 1\}^{20}$'de 2 yarıçaplı yuvarın $\binom{20}{0} + \binom{20}{1} + \binom{20}{2} = 1 + 20 + 190 = 211$ noktası vardır. Sınır $2^{20 h(0.1)} = 2^{9.38} \approx 666$'dır; bu, sayımın verdiği 211'in yaklaşık üç katıdır.
:::

::: solution exr:dsc-random-small-sets
@thm:dsc-random teoreminin ispatını $t = \sqrt{2 s \ln(2m)}$ ile izleyin. Boş olmayan bir $S$ kümesi için Hoeffding eşitsizliği, $\sigma > 0$ olduğunda $\mathbb{P}(\chi(S) \ge \sigma) \le \exp(-\sigma^2/(2 \lvert S \rvert)) \le \exp(-\sigma^2/(2s))$ verir. $\sigma = \lfloor t \rfloor + 1 > t$ ile tam sayı adımı $\mathbb{P}(\lvert \chi(S) \rvert > t) < 2 e^{-t^2/(2s)} = 1/m$ verir. $m$ küme üzerinden birleşim sınırı ispatı bitirir.

$m = 10^6$ ve $s = 100$ için sınır $\sqrt{200 \ln(2 \cdot 10^6)} = 53.9$'dur. $n = 10^6$ nokta üzerinde herhangi büyüklükte kümeler için @thm:dsc-random, bunun yüz katı olan $\sqrt{2 \cdot 10^6 \ln(2 \cdot 10^6)} = 5387$'yi verir.
:::

::: solution exr:dsc-binomial-lower
$0 \le i \le n$ için $p_i = \binom{n}{i} \alpha^i (1 - \alpha)^{n - i}$ olsun. Bu sayılar pozitiftir ve toplamları $(\alpha + 1 - \alpha)^n = 1$'dir. $i < n$ için
$$ \frac{p_{i+1}}{p_i} = \frac{(n - i) \alpha}{(i + 1)(1 - \alpha)} , $$
ve bu, ancak ve ancak $i \le n \alpha - (1 - \alpha) = k - 1 + \alpha$ ise en az 1'dir. Dolayısıyla $i \le k - 1$ için $p_{i+1} \ge p_i$, $i \ge k$ için $p_{i+1} < p_i$'dir. Böylece $p_k$, $n + 1$ sayının en büyüğüdür ve $p_k \ge 1/(n + 1)$'dir. $\alpha^k (1 - \alpha)^{n - k} = 2^{n (\alpha \log_2 \alpha + (1 - \alpha) \log_2 (1 - \alpha))} = 2^{-h(\alpha) n}$ olduğundan $\binom{n}{k} \ge 2^{h(\alpha) n}/(n + 1)$ elde ederiz.

Demek ki $\alpha \le 1/2$ için @prop:dsc-binomial-sum önermesinin sınırı bir $n + 1$ çarpanı farkıyla doğrudur. Üste $h(\alpha)$'nın yerine ondan küçük hiçbir sayı konamaz.
:::

::: solution exr:dsc-hadamard-weak
Yalnızca $(s + x_1)^2 \ge 0$ ile @eq:dsc-hadamard-sum, $\lVert 2 A x \rVert^2 \ge n^2 - n$ verir. $n$ tane $(2 (A x)_i)^2$ karesinin en büyüğü en az ortalamaları olan $n - 1$'dir, dolayısıyla $\lvert \chi(S_i) \rvert \ge \sqrt{n - 1}/2$ olan bir küme vardır. Sonra, $\sqrt{n - 1} \ge \sqrt{n} - 1$'dir: $n \ge 1$ için iki taraf da en az 0'dır ve kareler $n - 1 \ge n - 2 \sqrt{n} + 1$, yani $\sqrt{n} \ge 1$ verir. $H_8$ için @thm:dsc-hadamard-lower, $\operatorname{disc} \ge \sqrt{8}/2 = 1.41$ verir. Diskrepans bir tam sayıdır, dolayısıyla en az 2'dir.
:::

::: solution exr:dsc-disc-lindisc
$[n]$'nin bir boyaması için $\chi([n]) \equiv n \pmod 2$'dir ve $\lvert \chi([n]) \rvert \le 1$ olanaklıdır. Dolayısıyla $n$ çift sayıysa $\operatorname{disc} = 0$, $n$ tek sayıysa $\operatorname{disc} = 1$'dir. $J$'ye kısıtlama, yalnızca $J$ kümesinden oluşur ve diskrepansı 0 ya da 1'dir; bir noktalı bir $J$ kümesi 1 verir. Dolayısıyla $\operatorname{herdisc} = 1$'dir.

$\operatorname{lindisc}$ için $w \in [-1, 1]^n$ olsun. $\sum_j x_j$ toplamları $-n, -n + 2, \dots, n$ değerlerinin hepsini alır ve $\sum_j w_j$, $[-n, n]$'dedir. Dolayısıyla $\lvert \sum_j (x_j - w_j) \rvert \le 1$ olan bir $x$ vardır ve $\operatorname{lindisc} \le 1$'dir. Çift sayı olan $n$ için $\operatorname{disc} = 0 < 1 = \operatorname{herdisc}$ ve sıradaki paragraf gereğince $\operatorname{lindisc} = 1$ elde ederiz.

$S$, bir sistemin boş olmayan bir kümesi ve $j_0 \in S$ bir noktası olsun. $w_{j_0} = 0$ ve $j \ne j_0$ için $w_j = 1$ olsun. Her $x$ için
$$ \sum_{j \in S} (x_j - w_j) = x_{j_0} + \sum_{j \in S, \, j \ne j_0} (x_j - 1) . $$
Her $x_j - 1$ terimi 0 ya da $-2$'dir, dolayısıyla toplam tek sayıdır ve mutlak değeri en az 1'dir. Dolayısıyla $\operatorname{lindisc}(\mathcal{S}) \ge 1$'dir.
:::

::: solution exr:dsc-lindisc-start
$w_j = \pm 1$ olan yerlerde $x_j = w_j$ olsun. $J_1$, $w_j = \pm 1/2$ olan $j$'lerin kümesi olsun. $J_1$ boş değilse $\mathcal{S}|_{J_1}$'in diskrepansı en çok $H$ olan bir $z$ boyamasını alın ve $j \in J_1$ için $w'_j = w_j + z_j/2$, öteki durumda $w'_j = w_j$ olsun. O zaman $w'_j \in \{-1, 0, 1\}$'dir ve
$$ \Bigl\lvert \sum_{j \in S_i} (w'_j - w_j) \Bigr\rvert = \frac{\lvert z(S_i \cap J_1) \rvert}{2} \le \frac{H}{2} . $$
$w'_j = \pm 1$ olan yerlerde $x_j = w'_j$ olsun. $J_0$, $w'_j = 0$ olan $j$'lerin kümesi olsun. $J_0$ boş değilse onu $\mathcal{S}|_{J_0}$'ın diskrepansı en çok $H$ olan bir boyamasıyla boyayın. O zaman $\lvert \sum_{j \in S_i} (x_j - w'_j) \rvert = \lvert x(S_i \cap J_0) \rvert \le H$ olur. İkisi birlikte $\lvert \sum_{j \in S_i} (x_j - w_j) \rvert \le H + H/2 = 3H/2$ verir. Bu, @thm:dsc-lindisc teoreminin ispatındaki iddianın $k = 1$ durumudur.
:::

::: solution exr:dsc-lean-choose
```lean
import Mathlib.Data.Nat.Choose.Bounds
import Mathlib.Data.Nat.Choose.Sum
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic

open Nat Finset

/-- A binomial coefficient is at most `n ^ k / k!`, over the reals. -/
example (n k : ℕ) : (n.choose k : ℝ) ≤ (n : ℝ) ^ k / (k ! : ℝ) := by
  exact_mod_cast Nat.choose_le_pow_div k n

/-- In the natural numbers, a binomial coefficient is at most `n ^ k`. -/
example (n k : ℕ) : n.choose k ≤ n ^ k :=
  Nat.choose_le_pow n k

/-- The sum of the binomial coefficients up to `k` is at most the sum of `n ^ i / i!`. -/
example (n k : ℕ) :
    (∑ i ∈ range (k + 1), (n.choose i : ℝ)) ≤ ∑ i ∈ range (k + 1), (n : ℝ) ^ i / (i ! : ℝ) := by
  apply sum_le_sum
  intro i _
  exact_mod_cast Nat.choose_le_pow_div i n

/-- The number of points of the Hamming ball of radius 2 in a cube of dimension 20. -/
example : ∑ i ∈ range 3, (20 : ℕ).choose i = 211 := by
  decide
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi. $\binom{n}{k} \le n^k/k!$ sınırı, $n/10$'a yakın $k$ için @prop:dsc-binomial-sum önermesinden zayıftır. $n = 20$ ve $k = 2$ için, sayımın verdiği 211'e yakın olan $1 + 20 + 200 = 221$'i verir.
:::

::: solution exr:dsc-compute-walk
Sistemi `RandomSystem(200, 200, 0.5, rng)` ile ve $(2026, 1)$ tohumlu PCG üreteciyle çektik. Başka tohumlar başka sayılar verir.

1. $s = 1, \dots, 20$ için $(s, 1)$ tohumlu yirmi rastgele boyamanın diskrepanslarının ortalaması $25.50$, en küçüğü 18, en büyüğü 42'ydi. @thm:dsc-random teoreminin sınırı $\sqrt{400 \ln 400} = 48.95$'tir.
2. Açgözlü boyamanın diskrepansı 18'di.
3. En büyük derece $t = 123$'tü ve yüzen boyamanın diskrepansı 123'tü; bu, $2t - 1 = 245$ sınırının altındadır. @thm:dsc-beck-fiala teoreminin sınırı yoğun sistemler için zayıftır ve boyama onu izler.
4. $\gamma = 0.05$ ve 1'den 5'e kadar tohumlarla yürüyüş, $\delta = \sqrt{200}/2$ için 16, 19, 14, 16, 19 diskrepanslarını verdi (ortalama $16.80$). $\delta = \sqrt{200}$ için 17, 19, 21, 21, 13 (ortalama $18.20$), $\delta = 2 \sqrt{200}$ için 24, 30, 18, 20, 27 (ortalama $23.80$) verdi.

En küçük $\delta$'lı yürüyüş ortalamada en iyisiydi ve açgözlü boyama ona yakındı. İkisi de @thm:dsc-random teoreminin sınırının yaklaşık üçte biriydi. Büyük bir $\delta$, hiçbir küme sıkı olmadan önce toplamların büyümesine izin verir ve $\delta = 2 \sqrt{200}$ için ortalama, rastgele boyamaların ortalamasına yakındı.
:::

::: solution exr:dsc-box-count-r
@prop:dsc-box-count önermesinin ispatını aynı $T$ kümesiyle izleyin; dolayısıyla $\lvert T \rvert \le 2^{cn}$'dir. Şimdi $\mathbb{E}[L] \le cn/r$'dir ve Markov eşitsizliği $\mathbb{P}(B \notin T) \le \mathbb{P}(L \ge cn) \le 1/r$ verir. Dolayısıyla en az $(1 - 1/r) 2^n$ boyamanın kutusu $T$'dedir. $r > 1$ için bu sayı pozitiftir, dolayısıyla $T$ boş değildir. Güvercin yuvası ilkesi gereğince $T$'de, en az $(1 - 1/r) 2^n / 2^{cn} = (1 - 1/r) \, 2^{(1 - c) n}$ boyama içeren bir kutu vardır. $r = 2$ için bu $2^{(1 - c) n - 1}$'dir.
:::

::: solution exr:dsc-partial-fifth
$\Delta = \lambda \sqrt{n}$ ile kutuları ve @lem:dsc-partial-general lemmasının ispatındaki ağırlıkları kullanın. Orada $\mathbb{E}[\log_2 (1/w(B_i))]$ üzerine verilen sınır @eq:dsc-partial-condition koşulunu kullanmaz, dolayısıyla $m$ küme üzerinden toplam, $c = 1/5$ ile, en çok $n/10 = cn/2$'dir. @prop:dsc-box-count gereğince en az $2^{0.8 n - 1}$ boyama içeren bir kutu vardır.

$n \ge 13$ için $0.078 n \ge 1.014 > 1$'dir, dolayısıyla $0.8 n - 1 > 0.722 n > h(0.2) n$'dir. $\chi_1$ kutudaki bir boyama olsun. $\alpha = 1/5$ ile @prop:dsc-binomial-sum gereğince, $\chi_1$'e Hamming uzaklığı en çok $n/5$ olan en çok $2^{h(0.2) n}$ boyama vardır. Kutu bundan çoğunu içerir, dolayısıyla kutuda $d_H(\chi_1, \chi_2) > n/5$ olan bir $\chi_2$ vardır. O zaman $y = (\chi_1 - \chi_2)/2$, $n/5$'ten çok nokta boyar ve her $i$ için $\lvert y(S_i) \rvert < \lambda \sqrt{n}$'dir.
:::

::: solution exr:dsc-beck-fiala-lindisc
@thm:dsc-beck-fiala teoreminin ispatını $x = w$'den başlatın. $w_j = \pm 1$ olan noktalar başlangıçta sabittir. Kural şudur: her aktif küme için $x(S) = w(S)$'dir; bu, başlangıçta geçerlidir. $a(t + 1) \le tp$ sayımı $x$'e bağlı değildir, dolayısıyla homojen sistemin bir $z \ne 0$ çözümü vardır ve her hareket aktif kümeler için $z(S) = 0$'ı korur. Dolayısıyla kural her hareketten sonra geçerlidir ve en çok $n$ hareketten sonra $x$ bir boyamadır.

Bir $S$ kümesini ve onun aktif olmadığı ilk anı alın. O anda $x(S) = w(S)$'dir. O andan sonra yalnızca $S$'nin yüzen, en çok $t$ noktası, her biri 2'den az olmak üzere değişir. Dolayısıyla $\lvert \sum_{j \in S} (x_j - w_j) \rvert < 2t$'dir. Bu, her $w$ için geçerlidir ve @eq:dsc-lindisc içindeki maksimuma ulaşılır, dolayısıyla $\operatorname{lindisc}(\mathcal{S}) < 2t$'dir.

Her $\mathcal{S}|_J$ kısıtlamasında her nokta en çok $t$ kümededir. Dolayısıyla @thm:dsc-beck-fiala, $\operatorname{herdisc}(\mathcal{S}) \le 2t - 1$ ve @thm:dsc-lindisc, $\operatorname{lindisc}(\mathcal{S}) \le 4t - 2$ verir. Doğrudan elde edilen sınır daha iyidir: $t \ge 2$ için $2t < 4t - 2$'dir, $t = 1$ için ise doğrudan elde edilen sınır kesin bir eşitsizliktir.
:::

::: solution exr:dsc-intervals
$P_0 = 0$ olsun ve $P_{k-1} \in [-1, 1]$ olduğunu varsayın. O zaman $P_{k-1} - w_k \in [-2, 2]$'dir. $P_{k-1} - w_k \le 0$ ise $x_k = 1$ olsun; böylece $P_k = P_{k-1} - w_k + 1 \in [-1, 1]$ olur. Öteki durumda $x_k = -1$ olsun; böylece $P_k \in (-1, 1]$ olur. Demek ki her $P_k$, $[-1, 1]$'dedir. $\{a, \dots, b\}$ aralığı için
$$ \sum_{j=a}^{b} (x_j - w_j) = P_b - P_{a-1} \in [-2, 2] . $$
Dolayısıyla @eq:dsc-lindisc içindeki minimum her $w$ için en çok 2'dir ve $\operatorname{lindisc}(\mathcal{S}) \le 2$'dir. $w = 0$ için $\{1\}$ aralığı her $x$ için $\lvert x_1 - w_1 \rvert = 1$ verir, dolayısıyla $\operatorname{lindisc}(\mathcal{S}) \ge 1$'dir.
:::

::: hint exr:dsc-six
$f(\lambda) = e^{-\lambda^2/2} (\lambda^2/\ln 2 + 6)$ olsun. Türevi $\lambda e^{-\lambda^2/2} (2/\ln 2 - \lambda^2/\ln 2 - 6) < 0$'dır, dolayısıyla $f$ azalır ve $f(2) = 1.59$'dur. $m = n$ ve $t = n_j/n \le 1$ için, @exr:dsc-partial-fifth koşulu $j$ turunda $f(\lambda) \le t/10$'dur. $\lambda(t)$, $f(\lambda) = t/10$ denkleminin kökü olsun; o zaman $\lambda(t) > 2$ ve $\lambda(1) = 3.277$'dir. $j$ turu, $F(t) = \lambda(t) \sqrt{t}$ olmak üzere, her toplama $\lambda(t_j) \sqrt{n_j} = F(t_j) \sqrt{n}$'den azını ekler.

Turları $n_j \ge 13$ olduğu sürece çalıştırın. O zaman $n_{j+1} \le 0.8 n_j$ ve $t_j \le 0.8^j$'dir. $u = \lambda^2$ ile $\ln f = \ln t - \ln 10$ bağıntısı $t \, du/dt = -1/(1/2 - 1/(u + 6 \ln 2))$ verir ve bu, $u \ge 4$ için en az $-2.7$'dir. Dolayısıyla $d(u t)/dt = u + t \, du/dt > 0$'dır ve $F$ artar. Bilgisayarla alınan toplam $\sum_{j \ge 0} F(0.8^j) = 36.33$ verir. En çok 12 nokta kaldığında onları herhangi bir biçimde boyayın; bu, her toplamı en çok 12 değiştirir. Toplam $36.33 \sqrt{n} + 12$'den küçüktür, bu da $n \ge 11$ için $40 \sqrt{n}$'den küçüktür.
:::

::: hint exr:dsc-beck-fiala-matrix
Yüzen boyamayı $x = w$'den başlatın. $F$ yüzen noktaların kümesi olmak üzere, $\sum_{j \in F} \lvert a_{ij} \rvert > 1$ ise $i$ satırına aktif deyin ve aktif satırlar için $(A (x - w))_i = 0$'ı koruyun. $\lvert a_{ij} \rvert$'lerin aktif satırlar ve $j \in F$ üzerinden toplamı $a$'dan büyük ve en çok $p$'dir, dolayısıyla $a < p$'dir ve @thm:dsc-beck-fiala teoreminin ispatındaki gibi bir hareket vardır. Bir satır aktif olmaktan çıktıktan sonra yüzen noktalarının toplam ağırlığı en çok 1'dir ve her biri 2'den az değişir. Dolayısıyla satır 2'den az değişir. Teorem için bunu, $w = 0$ ile, $t$'ye bölünmüş geliş matrisine uygulayın. O zaman $\lvert \chi(S) \rvert < 2t$'dir [@beckfiala1981].
:::
