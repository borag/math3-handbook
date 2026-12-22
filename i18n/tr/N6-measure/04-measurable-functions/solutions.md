---
title: Çözümler
source: content/N6-measure/04-measurable-functions/solutions.md
source_hash: "702631ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mfn-measurable
1. $\{f > \frac12\} = \{1\}$ kümesi σ-cebirde değildir, bu yüzden $f$ ölçülebilir değildir. $\{g > t\}$ kümeleri $X$, $\{3, 4\}$ ya da $\emptyset$ olur, bu yüzden $g$ ölçülebilirdir. $\{h > 1.5\} = \{2, 3, 4\}$ kümesi σ-cebirde değildir, bu yüzden $h$ ölçülebilir değildir.
2. $\{x^2 > t\}$ kümesi $t < 0$ için $\mathbb{R}$, $t = 0$ için $\mathbb{R} \setminus \{0\}$ ve $t > 0$ için $(-\infty, -\sqrt t) \cup (\sqrt t, \infty)$ olur. Her biri açıktır, yani bir Borel kümesidir.
3. Hayır, çünkü $\{\mathbf{1}_E > \frac12\} = E$. Ama $\mathbf{1}_E - \mathbf{1}_E = 0$ Borel ölçülebilirdir. Terimleri ölçülebilir olmayan bir toplam ölçülebilir olabilir.
:::

::: answer chk:mfn-operations
1. $x > 0$ için $\sup_n n x = \infty$ ve $\inf_n n x = x$. $x = 0$ için ikisi de $0$'dır. $x < 0$ için $\sup_n n x = x$ ve $\inf_n n x = -\infty$.
2. $f(x) \ge 0$ ise $\frac12(|f(x)| + f(x)) = f(x)$, $f(x) < 0$ ise $0$ olur. Yani $f^+ = \frac12(|f| + f)$ ve bu, @thm:mfn-operations gereğince ölçülebilirdir.
3. Evet. Tam değer fonksiyonu artandır, bu yüzden @prop:mfn-continuous-borel gereğince Borel ölçülebilirdir ve @prop:mfn-composition uygulanır.
:::

::: answer chk:mfn-simple
1. $\varphi = 3 \cdot \mathbf{1}_{[0, 1)} + 2 \cdot \mathbf{1}_{[1, 2]} - \mathbf{1}_{(2, 4]} + 0 \cdot \mathbf{1}_{(-\infty, 0) \cup (4, \infty)}$.
2. $\varphi_1$, $[0, \frac12)$ üzerinde $0$, $[\frac12, 1)$ üzerinde $\frac12$ ve $[1, 3]$ üzerinde $1$'dir. $\varphi_2$, $k = 0, \dots, 7$ için $[\frac{k}{4}, \frac{k + 1}{4})$ üzerinde $\frac{k}{4}$, $[2, 3]$ üzerinde $2$'dir.
3. Bölüm 5, $f$'nin integralini $\varphi_n$'lerin integrallerinin limiti olarak tanımlar. $\varphi_n$ artar ve $f$'nin altında kalır, bu yüzden bu limit gerçek değeri aşamaz. Noktasal yakınsaklık tek başına yetmez: $n \mathbf{1}_{(0, 1/n)}$ her noktada $0$'a yakınsar ama bu fonksiyonların her birinin alanı $1$'dir.
:::

::: answer chk:mfn-ae
1. $f \ne g$ olduğu küme tam olarak $(\mathbb{Q} \setminus [0, 1]) \cup \{\sqrt 2\}$'dir ve bu sayılabilir bir kümedir. Yani Lebesgue ölçüsüne göre hemen her yerde $f = g$ olur. Ama $f(\sqrt 2) = 0 \ne 2 = g(\sqrt 2)$ ve $\delta_{\sqrt 2}(\{\sqrt 2\}) = 1$, bu yüzden $\delta_{\sqrt 2}$-hemen her yerde eşit değillerdir.
2. Sabit $0$ fonksiyonu. $x < 1$ için $x^n \to 0$ olur ve istisna olan $\{1\}$ sıfır ölçülü bir kümedir.
:::

::: answer chk:mfn-egorov
1. $0.95^N < 0.01$ olmalı, yani $N > \ln 100 / \ln(1/0.95) \approx 89.8$. Demek ki $N = 90$: $0.95^{90} \approx 0.0099$, oysa $0.95^{89} \approx 0.0104$.
2. $f_n(0) = 0$ ve $x > 0$ için $n \ge 1/x$ olunca $f_n(x) = 0$ olur. $E = [0, \delta)$ dışında, tüm $n \ge 1/\delta$ için $f_n = 0$ olur, bu yüzden yakınsaklık orada düzgündür ve $m(E) = \delta$.
:::

::: answer chk:mfn-lusin
1. $F = \mathbb{R} \setminus \big((-0.002, 0.002) \cup (0.998, 1.002)\big)$ olsun; $m(\mathbb{R} \setminus F) = 0.008$. $F$ üzerinde $f$, $[0.002, 0.998]$ üzerinde $1$, geri kalanda $0$'dır. Bu iki kapalı parça birbirinden uzaktır, bu yüzden $f$, $F$ üzerinde süreklidir. $g$, $(-0.002, 1.002)$ dışında $0$, $[0.002, 0.998]$ üzerinde $1$ ve iki boşlukta doğrusal olsun.
2. Hayır. $m(\mathbb{R} \setminus F) = 0$ olan bir kapalı $F$ kümesinin tümleyeni sıfır ölçülü bir açık kümedir ve sıfır ölçülü tek açık küme $\emptyset$'dir. Yani $F = \mathbb{R}$ ve $f$ sürekli olurdu. Ama $\mathbf{1}_{[0, \infty)}$, $0$'da sıçrar.
:::

::: answer chk:mfn-image
1. $T_*m([0, 1]) = m([0, \frac12]) = \frac12$ ve $T_*m([1, 2]) = m([\frac12, 1]) = \frac12$.
2. $T(0) = T(1) = 0$, bu yüzden $T_*\mu = 2 \delta_0$.
3. $0 \le t < 1$ için $\lambda_f(t) = 4$, $1 \le t < 2$ için $\lambda_f(t) = 3$ ve $t \ge 2$ için $\lambda_f(t) = 0$. $f(1) = 3$ değeri yalnızca bir noktada alınır.
:::

::: answer chk:mfn-link-p1
1. $[0, 1]$ üzerinde $T(x) = 2x$ ile $\mu_X = T_*m$ ve $\mu_X([0, 1]) = m([0, \frac12]) = \frac12$.
2. $\mu_X = \frac12 \delta_{-1} + \frac12 \delta_1$ ve $X^2$'nin dağılımı, bu ölçünün $x \mapsto x^2$ altındaki görüntüsüdür, yani $\delta_1$.
:::

## Alıştırmalar

::: solution exr:mfn-three-values
1. $\{f > t\}$ kümesi $t < -1$ için $\mathbb{R}$, $-1 \le t < 0$ için $\mathbb{R} \setminus [1, 2)$, $0 \le t < 2$ için $[0, 1)$ ve $t \ge 2$ için $\emptyset$ olur.
2. $A = [0, 1)$, $B = [1, 2)$ ve $C = \mathbb{R} \setminus [0, 2)$ olsun. Her $f^{-1}(B')$, $A$, $B$, $C$ kümelerinden değeri $B'$ içinde olanların birleşimidir. Böylece $8$ küme vardır: $\emptyset$, $A$, $B$, $C$, $A \cup B$, $A \cup C$, $B \cup C$ ve $\mathbb{R}$.
:::

::: solution exr:mfn-cantor-indicator
$C$ kapalıdır, yani bir Borel kümesidir ve $\{\mathbf{1}_C > t\}$ kümesi $\mathbb{R}$, $C$ ya da $\emptyset$ olur. $m(C) = 0$ olduğu için hemen her yerde $\mathbf{1}_C = 0$ olur. Fonksiyon, $\mathbb{R} \setminus C$ açık kümesinin her noktasının yakınında $0$'dır, bu yüzden orada süreklidir. Ölçüsü $0$ olan bir küme hiçbir aralık içermez, bu yüzden $C$'nin bir noktasının her komşuluğu $\mathbb{R} \setminus C$ ile kesişir ve $\mathbf{1}_C$, $C$'nin noktalarında sürekli değildir. Süreklilik kümesi $\mathbb{R} \setminus C$'dir.
:::

::: solution exr:mfn-standard-form
Fonksiyon $[0, 1)$ üzerinde $1$, $[1, 2)$ üzerinde $0$, $2$ noktasında $2$, $(2, 3]$ üzerinde $3$, $(3, 4]$ üzerinde $2$ ve başka yerde $0$'dır. Yani standart biçim şudur:
$$ \varphi = 0 \cdot \mathbf{1}_{(-\infty, 0) \cup [1, 2) \cup (4, \infty)} + 1 \cdot \mathbf{1}_{[0, 1)} + 2 \cdot \mathbf{1}_{\{2\} \cup (3, 4]} + 3 \cdot \mathbf{1}_{(2, 3]} . $$
:::

::: solution exr:mfn-rational-test
1. $f(x) > t$ eşitsizliği ancak ve ancak $t$'den büyük bir $q$ rasyonel sayısı için $f(x) > q$ ise sağlanır. Yani $\{f > t\} = \bigcup_{q > t} \{f > q\}$ ve bu sayılabilir bir birleşimdir; @prop:mfn-test-sets uygulanır.
2. $\{f > t\} = \bigcup_{n \ge 1} \{f \ge t + \frac1n\}$.
:::

::: solution exr:mfn-abs-not-enough
$|f| = f^2 = 1$ sabittir, bu yüzden Borel ölçülebilirdir. Ama $\{f > 0\} = A$ Lebesgue ölçülebilir değildir, bu yüzden $f$ de değildir.
:::

::: solution exr:mfn-convergence-set
1. $g = \limsup_n f_n$ ve $h = \liminf_n f_n$ olsun; bunlar @thm:mfn-limits gereğince ölçülebilirdir. Limit $\mathbb{R}$ içinde ancak ve ancak $g = h$ ve ortak değer sonlu ise vardır. Yani küme $\{h > -\infty\} \cap \{g < \infty\} \cap \{g \le h\}$'dir. Burada $\{g \le h\}$, $\{h < g\} = \bigcup_{q \in \mathbb{Q}} (\{h < q\} \cap \{q < g\})$ kümesinin tümleyenidir, bu yüzden üç küme de ölçülebilirdir.
2. Bir gerçek sayı dizisi ancak ve ancak Cauchy dizisi ise yakınsar: her $k$ için, tüm $m, n \ge N$ değerlerinde $|f_m(x) - f_n(x)| \le \frac1k$ olacak şekilde bir $N$ vardır. Formül budur. Her $\{|f_m - f_n| \le \frac1k\}$ kümesi @thm:mfn-operations gereğince ölçülebilirdir ve formül sayılabilir çoklukta birleşim ve kesişim kullanır.
:::

::: solution exr:mfn-exp-image
$T^{-1}([1, t]) = [0, \ln t]$, bu yüzden $T_*m([1, t]) = \ln t$. Sonra $T_*m([a, b]) = \ln b - \ln a = \int_a^b \frac{dy}{y}$ ve $[1, e]$ üzerinde $h(y) = 1/y$.
:::

::: solution exr:mfn-distribution-jumps
$n > 1/t$ için $\{|f| > t - \frac1n\}$ kümeleri $\{|f| \ge t\}$ kümesine doğru azalır. Ölçü sonludur, bu yüzden yukarıdan süreklilik (@thm:salg-continuity) $\lambda_f(t - \frac1n) \to \mu\{|f| \ge t\}$ verir. $\lambda_f$ azalan olduğu için bu limit $\lambda_f(t-)$'dir. Yani $\lambda_f(t-) - \lambda_f(t) = \mu\{|f| \ge t\} - \mu\{|f| > t\} = \mu\{|f| = t\}$. $\{|f| = t\}$ kümeleri ayrıktır, bu yüzden her $k$ için bunlardan en fazla $k \mu(X)$ tanesinin ölçüsü $\frac1k$'dan büyüktür. Sıçramalar, sonlu kümelerin sayılabilir bir birleşimidir.
:::

::: solution exr:mfn-egorov-sharp
1. $Z$ sıfır ölçülü olsun. Her $\delta > 0$ için $(1 - \delta, 1)$ aralığının ölçüsü pozitiftir, bu yüzden $Z$ dışında bir noktası vardır. Yani $x_j \notin Z$, $x_j < 1$ ve $x_j \to 1$ olan noktalar vardır. Bu noktalarda limit $0$'dır ve her $n$ için $\sup_j x_j^n = 1$. Yani her $n$ için $\sup_{[0, 1] \setminus Z} |x^n - \mathbf{1}_{\{1\}}(x)| = 1$ ve yakınsaklık düzgün değildir.
2. Her $x$ için $n > x$ olunca $f_n(x) = 0$ olur. $f_n \to 0$ yakınsaması $E$ üzerinde düzgün olsaydı, bir $n$ için $E$ üzerinde $f_n = 0$ olurdu, yani $E \cap [n, \infty) = \emptyset$ ve $m(\mathbb{R} \setminus E) \ge m([n, \infty)) = \infty$ çıkardı.
:::

::: solution exr:mfn-staircase-compute
1. `examples/N6/simple` içindeki `CheckStaircase`, iki kontrolü de ızgara noktalarında çalıştırır ve $n \le 12$ için hiçbir hata bildirmez.
2. $f < n$ olan yerde, $\varphi_n$'nin seçimi gereğince $f - \varphi_n < 2^{-n}$ olur. $f \ge n$ olan yerde $\varphi_n = n$ olur ve $f - n > 2^{-n}$ eşitsizliği ancak ve ancak $1/x > n + 2^{-n}$ ise sağlanır. Yani küme $(0, 1/(n + 2^{-n}))$ olur ve ölçüsü $1/(n + 2^{-n})$'dir. Bu değer $n = 2$ için $0.44444$, $n = 4$ için $0.24615$ ve $n = 8$ için $0.12494$'tür. `TestStaircaseUniform` testi bu değerleri $10^5$ orta noktada $10^{-3}$ hassasiyetle bulur.
:::

::: solution exr:mfn-lean
Birim fonksiyonun karesi ölçülebilirdir, sinüs süreklidir ve bu yüzden ölçülebilirdir, ölçülebilir fonksiyonların toplamı da ölçülebilirdir. `fun_prop` taktiği aynı ispatı bulur.

```lean
import Mathlib

open MeasureTheory

theorem measurable_sq_add_sin : Measurable (fun x : ℝ => x ^ 2 + Real.sin x) :=
  (measurable_id.pow_const 2).add Real.measurable_sin

theorem measurable_sq_add_sin' : Measurable (fun x : ℝ => x ^ 2 + Real.sin x) := by
  fun_prop
```

Kod, Lean 4.36.0 ve Mathlib ile denetlendi.
:::

::: solution exr:mfn-composition-lebesgue
$A \subseteq C$ kümesinin dış ölçüsü $0$'dır, bu yüzden $A$ Lebesgue ölçülebilirdir ve $\mathbf{1}_A$ da öyledir. $\varphi$ dönüşümü $[0, 1]$ üzerinden $[0, 2]$ üzerine sürekli ve kesin artandır, bu yüzden tersi $\psi$ süreklidir. Şimdi $\mathbf{1}_A(\psi(y)) = 1$ eşitliği ancak ve ancak $\psi(y) \in A$, yani $y \in \varphi(A) = W$ ise sağlanır. Yani $\mathbf{1}_A \circ \psi = \mathbf{1}_W$ ve $\{\mathbf{1}_W > \frac12\} = W$ ölçülebilir değildir.
:::

::: solution exr:mfn-incomplete-limit
$A$, @exr:omeas-non-borel içindeki küme olsun: Cantor kümesi $C$'nin Borel kümesi olmayan bir alt kümesi. $f_n = 0$ ve $f = \mathbf{1}_A$ alın. O zaman $f_n \to f$ yakınsaması sıfır ölçülü $C$ Borel kümesinin dışında, yani hemen her yerde geçerlidir ve $\{f > \frac12\} = A$ olduğu için $f$ Borel ölçülebilir değildir.
:::

::: solution exr:mfn-lusin-converse
Her $k$ için, $m(\mathbb{R} \setminus F_k) < \frac1k$ olan ve $f$'nin üzerinde sürekli olduğu kapalı bir $F_k$ alın. $t$'yi sabitleyin. $\{f > t\} \cap F_k$ kümesi $F_k$ içinde açıktır, bu yüzden bir açık $U_k$ için $U_k \cap F_k$ olur ve bu bir Borel kümesidir. $Z = \bigcap_k (\mathbb{R} \setminus F_k)$ sıfır ölçülü küme olsun. O zaman şu eşitlik geçerlidir:
$$ \{f > t\} = \bigcup_k (U_k \cap F_k) \cup (\{f > t\} \cap Z) . $$
Son küme sıfır ölçülü $Z$ kümesinin içinde yer alır, bu yüzden Lebesgue ölçüsü tam olduğundan Lebesgue ölçülebilirdir.
:::

::: solution exr:mfn-egoroff-1911
$[a, b]$ üzerindeki Lebesgue ölçüsü sonludur, bu yüzden @thm:mfn-egorov, $m([a, b] \setminus E) < \frac{\varepsilon}{2}$ olan ve üzerinde $f_n \to f$ yakınsamasının düzgün olduğu ölçülebilir bir $E \subseteq [a, b]$ verir. @thm:omeas-regularity teoreminin 4. ifadesi gereğince $m(E \setminus F) < \frac{\varepsilon}{2}$ olan kapalı bir $F \subseteq E$ vardır. $E$ üzerinde düzgün olan yakınsama $F$ üzerinde de düzgündür ve $m([a, b] \setminus F) < \varepsilon$.
:::

::: solution exr:mfn-lusin-1912
1. $g_n(x) = d(x, \mathbb{R} \setminus U_n) / \big(d(x, \mathbb{R} \setminus U_n) + d(x, F_n)\big)$ olsun. Bu fonksiyon süreklidir, $F_n$ üzerinde $1$, $U_n$ dışında $0$'dır, bu yüzden $g_n \ne \mathbf{1}_A$ yalnızca $E_n = U_n \setminus F_n$ üzerinde olur. Sonsuz sayıda $E_n$ içinde bulunan bir nokta her $K$ için $\bigcup_{n \ge K} E_n$ kümesindedir ve bu kümenin ölçüsü $2^{1 - K}$'den küçüktür. Yani hemen her nokta yalnızca sonlu sayıda $E_n$ içindedir ve orada yeterince büyük her $n$ için $g_n = \mathbf{1}_A$ olur.
2. Madde 1 ve doğrusallık gereğince her basit $\psi$ fonksiyonu, sürekli fonksiyonların hemen her yerde limitidir. O zaman @thm:mfn-egorov gereğince, her $\eta > 0$ için $m\{|h - \psi| \ge \eta\} < \eta$ olan sürekli bir $h$ vardır. Her noktada $f$'ye yakınsayan basit $\psi_k$ fonksiyonlarını alın ($f^+$ ve $f^-$ için @thm:mfn-simple-approx) ve $m\{|h_k - \psi_k| \ge 2^{-k}\} < 2^{-k}$ olan sürekli $h_k$ fonksiyonlarını seçin. Madde 1'deki gibi, hemen her nokta bu kümelerin yalnızca sonlu sayıda tanesindedir, bu yüzden $h_k - \psi_k \to 0$ ve hemen her yerde $h_k \to f$ olur.
3. @exr:mfn-egoroff-1911 gereğince, $m([0, 1] \setminus F) < \varepsilon$ olan ve üzerinde $h_k \to f$ yakınsamasının düzgün olduğu kapalı bir $F \subseteq [0, 1]$ vardır. Sürekli fonksiyonların düzgün limiti süreklidir, bu yüzden $f$, $F$ üzerinde süreklidir.
:::
