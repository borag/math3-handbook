---
title: Alıştırmalar
source: content/N6-measure/04-measurable-functions/exercises.md
source_hash: "89740684"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mfn-three-values {level=1}
$\mathbb{R}$ üzerinde $f = 2 \cdot \mathbf{1}_{[0, 1)} - \mathbf{1}_{[1, 2)}$ olsun. Böylece $f$, $2$, $-1$ ve $0$ olmak üzere üç değer alır.

1. Her $t$ gerçek sayısı için $\{f > t\}$ kümesini bulun.
2. Borel kümeleri $B$ için bütün $f^{-1}(B)$ kümelerini bulun. Kaç tane vardır?
:::

::: exercise exr:mfn-cantor-indicator {level=1}
$C$, Cantor kümesi olsun. $\mathbf{1}_C$ fonksiyonunun Borel ölçülebilir olduğunu ve hemen her yerde $0$ olduğunu gösterin. $\mathbf{1}_C$ fonksiyonunun sürekli olduğu noktaların kümesini bulun.
:::

::: exercise exr:mfn-standard-form {level=1}
$\mathbb{R}$ üzerinde $\varphi = \mathbf{1}_{[0, 3]} - \mathbf{1}_{[1, 2]} + 2 \cdot \mathbf{1}_{[2, 4]}$ fonksiyonunu standart biçimde yazın.
:::

::: exercise exr:mfn-rational-test {level=2}
$(X, \mathcal{A})$ bir ölçülebilir uzay ve $f : X \to \overline{\mathbb{R}}$ olsun.

1. Her $q$ rasyonel sayısı için $\{f > q\} \in \mathcal{A}$ ise $f$ fonksiyonunun ölçülebilir olduğunu gösterin.
2. Her $t$ gerçek sayısı için $\{f \ge t\} \in \mathcal{A}$ ise $f$ fonksiyonunun ölçülebilir olduğunu gösterin.
:::

::: exercise exr:mfn-abs-not-enough {level=2}
$A \subseteq \mathbb{R}$, Vitali kümesi gibi Lebesgue ölçülebilir olmayan bir küme olsun ve $f = \mathbf{1}_A - \mathbf{1}_{\mathbb{R} \setminus A}$ olsun. $|f|$ ve $f^2$ fonksiyonlarının Borel ölçülebilir olduğunu, ama $f$ fonksiyonunun Lebesgue ölçülebilir olmadığını gösterin.
:::

::: exercise exr:mfn-convergence-set {level=2}
$f_1, f_2, \dots : X \to \mathbb{R}$ ölçülebilir olsun.

1. $\{x : \lim_n f_n(x) \text{ gerçek sayılarda vardır}\}$ kümesinin ölçülebilir olduğunu gösterin. Bu kümeyi $\limsup_n f_n$ ve $\liminf_n f_n$ ile yazın.
2. Aynı kümenin $\bigcap_{k} \bigcup_{N} \bigcap_{m, n \ge N} \{|f_m - f_n| \le \frac1k\}$ olduğunu gösterin. Burada $k, N, m, n \ge 1$.
:::

::: exercise exr:mfn-exp-image {level=2}
$[0, 1]$ üzerinde Lebesgue ölçüsü $m$ ile $T(x) = e^x$ olsun. $1 \le t \le e$ için $T_*m([1, t])$ değerini bulun. $1 \le a < b \le e$ için $T_*m([a, b]) = \int_a^b h(y) \, dy$ eşitliğini sağlayan bir $h$ yoğunluğu bulun.
:::

::: exercise exr:mfn-distribution-jumps {level=2}
$\mu$ sonlu bir ölçü ve $f$ ölçülebilir olsun. $t > 0$ için $\lambda_f(t-) - \lambda_f(t) = \mu\{|f| = t\}$ olduğunu gösterin. Burada $\lambda_f(t-)$, soldan limittir. $\lambda_f$ fonksiyonunun en çok sayılabilir çoklukta sıçraması olduğunu gösterin.
:::

::: exercise exr:mfn-egorov-sharp {level=2}
1. $[0, 1]$ üzerinde $f_n(x) = x^n$ olsun. $[0, 1] \setminus Z$ üzerinde $f_n \to \mathbf{1}_{\{1\}}$ düzgün yakınsaması olacak şekilde sıfır ölçülü bir $Z$ kümesi bulunmadığını gösterin. Yani Egorov teoremindeki küçük kümenin ölçüsü $0$ olamaz.
2. $\mathbb{R}$ üzerinde $f_n = \mathbf{1}_{[n, \infty)}$ olsun. Her noktada $f_n \to 0$ olduğunu ve $m(\mathbb{R} \setminus E) < \infty$ olan hiçbir $E$ kümesi üzerinde $f_n \to 0$ düzgün yakınsaması olmadığını gösterin.
:::

::: exercise exr:mfn-staircase-compute {level=2 compute=true}
@alg:mfn-staircase içindeki basamak programını $(0, 1]$ üzerinde $f(x) = 1/x$ için, $10^5$ orta noktalı bir ızgarada çalıştırın.

1. $n \le 12$ için her ızgara noktasında $\varphi_n \le \varphi_{n+1} \le f$ olduğunu ve $f < n$ olan yerlerde $f - \varphi_n \le 2^{-n}$ olduğunu kontrol edin.
2. $n = 2, 4, 8$ için $m\{f - \varphi_n > 2^{-n}\}$ değerini tahmin edin ve kesin değerin $1/(n + 2^{-n})$ olduğunu gösterin.
:::

::: exercise exr:mfn-lean {level=2 lean=true}
Lean içinde Mathlib ile `fun x : ℝ => x ^ 2 + Real.sin x` dönüşümünün `Measurable` olduğunu iki yolla ispatlayın: `Measurable.add`, `measurable_id.pow_const` ve `Real.measurable_sin` ile, bir de `fun_prop` taktiği ile.
:::

::: exercise exr:mfn-composition-lebesgue {level=3}
$\varphi$, $W$ ve $A = \varphi^{-1}(W)$, @exr:omeas-non-borel içindeki gibi olsun ve $\psi = \varphi^{-1} : [0, 2] \to [0, 1]$ olsun. $\mathbf{1}_A$ fonksiyonunun Lebesgue ölçülebilir olduğunu, $\psi$ fonksiyonunun sürekli olduğunu ve $\mathbf{1}_A \circ \psi = \mathbf{1}_W$ fonksiyonunun Lebesgue ölçülebilir olmadığını gösterin.
:::

::: exercise exr:mfn-incomplete-limit {level=3}
$m$, $\mathbb{R}$ üzerindeki Borel kümelerine kısıtlanmış Lebesgue ölçüsü olsun. $f_n$ Borel ölçülebilir olacak ve $m$-hemen her yerde $f_n \to f$ olacak şekilde, Borel ölçülebilir olmayan bir $f$ fonksiyonu ile $f_n$ fonksiyonları bulun. Demek ki @prop:mfn-ae-change önermesinin 2. maddesi için tam bir ölçü gerekir.
:::

::: exercise exr:mfn-lusin-converse {level=3}
$f : \mathbb{R} \to \mathbb{R}$ olsun. Her $\varepsilon > 0$ için $m(\mathbb{R} \setminus F) < \varepsilon$ olan ve $f$ fonksiyonunun $F$ üzerindeki kısıtlamasının sürekli olduğu bir $F$ kapalı kümesi bulunduğunu varsayın. $f$ fonksiyonunun Lebesgue ölçülebilir olduğunu gösterin.
:::

::: exercise exr:mfn-egoroff-1911 {level=4 source=egoroff1911}
Egoroff teoremini üç sayfalık bir notta ispatladı [@egoroff1911]. Teoremin şu biçimini Lebesgue ölçüsü için ispatlayın: $[a, b]$ üzerinde hemen her yerde $f_n \to f$ ise, $f_n$ Lebesgue ölçülebilir ise ve $\varepsilon > 0$ ise, $m([a, b] \setminus F) < \varepsilon$ olan ve üzerinde $f_n \to f$ düzgün yakınsaması bulunan bir $F \subseteq [a, b]$ kapalı kümesi vardır. Kendi ifadenizi nottaki ifadeyle karşılaştırın.
:::

::: exercise exr:mfn-lusin-1912 {level=4 source=lusin1912}
Lusin'in notu [@lusin1912], ölçülebilir bir fonksiyonun neredeyse tam ölçülü bir kapalı küme üzerinde sürekli olduğunu ispatlar. @thm:mfn-lusin teoreminin $[0, 1]$ üzerindeki $f$ için, Egorov teoremini kullanan ikinci bir ispatını şu adımlarla verin.

1. Lebesgue ölçülebilir bir $A \subseteq [0, 1]$ kümesi için, hemen her yerde $g_n \to \mathbf{1}_A$ olan sürekli $g_n$ fonksiyonları bulun. $m(U_n \setminus F_n) < 2^{-n}$ olan kapalı $F_n \subseteq A$ ve açık $U_n \supseteq A$ kümelerini kullanın.
2. $[0, 1]$ üzerindeki her Lebesgue ölçülebilir $f$ fonksiyonunun, sürekli fonksiyonların hemen her yerde limiti olduğunu çıkarın.
3. @exr:mfn-egoroff-1911 alıştırmasını uygulayın ve ispatı tamamlayın.
:::
