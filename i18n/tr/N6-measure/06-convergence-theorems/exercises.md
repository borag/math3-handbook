---
title: Alıştırmalar
source: content/N6-measure/06-convergence-theorems/exercises.md
source_hash: "8f1e8585"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mct-hypotheses {level=1}
Her dizi için $f$ limitini bulun, $\lim_n \int f_n$ değerini bulun ve monoton yakınsaklık teoremi ile baskın yakınsaklık teoreminden hangilerinin uygulanabildiğini söyleyin.

1. $[0, \infty)$ üzerinde $f_n = \mathbf{1}_{[0, n]}$.
2. $[0, 1]$ üzerinde $f_n(x) = x^n$.
3. $[0, \infty)$ üzerinde $f_n(x) = e^{-nx}$.
:::

::: exercise exr:mct-nxn {level=1}
$[0, 1]$ üzerinde $f_n(x) = n x^n$ olsun. $\int_0^1 f_n \, dx$ değerini ve $f_n$ dizisinin hemen her yerdeki limitini bulun. Kütle hangi yöne gidiyor? $\sup_n f_n$ fonksiyonunun integrallenebilir olmadığını gösterin.
:::

::: exercise exr:mct-decreasing {level=2}
$f_1 \ge f_2 \ge \cdots \ge 0$ ölçülebilir olsun, $f_n \to f$ olsun ve $\int f_1 < \infty$ olsun. $\int f_n \to \int f$ olduğunu ispatlayın. @thm:mct-monotone teoremini $f_1 - f_n$ fonksiyonlarına uygulayın. Sonra $f_n = \mathbf{1}_{[n, \infty)}$ ile $\int f_1 < \infty$ koşulunun gerekli olduğunu gösterin.
:::

::: exercise exr:mct-dct-example {level=2}
$\lim_n \int_0^\infty \big(1 + \frac{x}{n}\big)^{-n} \sin \frac{x}{n} \, dx$ değerini bulun. $x \ge 0$ için $(1 + \frac{x}{n})^n$ ifadesinin $n$ ile arttığını kullanın.
:::

::: exercise exr:mct-gaussian-derivative {level=2}
$t > 0$ için $F(t) = \int_0^\infty e^{-t x^2} \, dx = \frac12 \sqrt{\pi / t}$ olsun. İntegral işareti altında türev alın, her $(\delta, \infty)$ aralığında bir zarf kullanın ve $\int_0^\infty x^2 e^{-x^2} \, dx$ değerini bulun. Sonra $\int_0^\infty x^4 e^{-x^2} \, dx$ değerini bulun.
:::

::: exercise exr:mct-fatou-strict {level=2}
$[0, 1]$ üzerinde, $n$ çift ise $f_n = 1 + \mathbf{1}_{[0, 1/2]}$, $n$ tek ise $f_n = 1 + \mathbf{1}_{(1/2, 1]}$ olsun. $\liminf_n f_n$ fonksiyonunu bulun ve Fatou eşitsizliğinin kesin olduğunu gösterin. $\int \liminf_n f_n = 1$ ve $\liminf_n \int f_n = \infty$ olacak şekilde bir $f_n \ge 0$ dizisi var mıdır?
:::

::: exercise exr:mct-density-chain {level=2}
$g, h \ge 0$ ölçülebilir olsun, $\nu = g \cdot \mu$ ve $\rho = h \cdot \nu$ olsun. @eq:mct-density eşitliğini kullanarak $\rho = (hg) \cdot \mu$ olduğunu ispatlayın. $\mu = m$, $g = 2 \cdot \mathbf{1}_{[0, 1]}$ ve $h(x) = x$ için $\rho([0, \frac12])$ değerini bulun.
:::

::: exercise exr:mct-series-limit {level=2}
Her $k$ için $n \to \infty$ iken $a_{n, k} \to a_k$ olan ve $\sum_k b_k < \infty$ olmak üzere $|a_{n, k}| \le b_k$ koşulunu sağlayan $a_{n, k}$ sayıları verilsin. $\mathbb{N}$ üzerinde sayma ölçüsüyle @thm:mct-dominated teoremini kullanarak $\sum_k a_{n, k} \to \sum_k a_k$ olduğunu ispatlayın. Sonra $\sum_{k=0}^{n} \binom{n}{k} n^{-k} \to e$ olduğunu gösterin.
:::

::: exercise exr:mct-second-dream {level=2 compute=true}
@cor:mct-series-signed ile $\int_0^1 x^x \, dx = \sum_{n=1}^{\infty} (-1)^{n + 1} n^{-n}$ olduğunu ispatlayın. Sonra kısmi toplamlarla ve alterne bir serinin hata sınırıyla toplamı sekiz basamak doğrulukla bulun.
:::

::: exercise exr:mct-lean {level=2 lean=true}
Mathlib ile Lean'de Borel ve Cantelli'nin birinci lemmasını (@prop:mct-borel-cantelli) ispatlayın. `∑' i, μ (s i) ≠ ∞` koşulunu sağlayan `s : ℕ → Set α` kümeleri için `μ (Filter.limsup s Filter.atTop) = 0` olduğunu gösterin. `MeasureTheory.measure_limsup_atTop_eq_zero` kullanın.
:::

::: exercise exr:mct-sinc-limit {level=3}
$F$, @prop:mct-sinc-laplace içindeki gibi olsun ve $I = \lim_{R \to \infty} \int_0^R \frac{\sin x}{x} \, dx$ olsun.

1. $h > 0$, $[R, S]$ üzerinde azalan ve türevi sürekli olsun. Kısmi integrasyonla $\big| \int_R^S h(x) \sin x \, dx \big| \le 2 h(R)$ olduğunu gösterin.
2. $I$ değerinin var olduğunu ve her $t > 0$ ile $R > 0$ için $\big| F(t) - \int_0^R e^{-tx} \frac{\sin x}{x} \, dx \big| \le \frac2R$ olduğunu çıkarın.
3. $t \to 0$ iken $\int_0^R e^{-tx} \frac{\sin x}{x} \, dx \to \int_0^R \frac{\sin x}{x} \, dx$ olduğunu gösterin ve $I = \frac{\pi}{2}$ sonucuna varın.
:::

::: exercise exr:mct-vitali-converse {level=3}
$\mu(X) < \infty$ olsun, $f_n$ ve $f$ integrallenebilir olsun ve $\int |f_n - f| \to 0$ olsun. $(f_n)$ dizisinin düzgün integrallenebilir olduğunu ispatlayın. İntegralin mutlak sürekliliğini (@thm:lint-absolute-continuity) ve Markov eşitsizliğini (@prop:lint-markov) kullanın.
:::

::: exercise exr:mct-ui-equivalent {level=3}
$\mu(X) < \infty$ olsun. İntegrallenebilir fonksiyonlardan oluşan bir $\mathcal{F}$ ailesinin, ancak ve ancak aşağıdaki iki koşulun ikisi de sağlanıyorsa düzgün integrallenebilir olduğunu ispatlayın:

1. $\sup_{f \in \mathcal{F}} \int |f| < \infty$;
2. her $\varepsilon > 0$ için öyle bir $\delta > 0$ vardır ki $\mu(A) < \delta$ olan her $A$ ve her $f \in \mathcal{F}$ için $\int_A |f| < \varepsilon$ olur.
:::

::: exercise exr:mct-densities-converge {level=3}
$f_n \ge 0$ ve $f \ge 0$ integrallenebilir olsun, hemen her yerde $f_n \to f$ olsun ve $\int f_n \to \int f$ olsun. $\int |f_n - f| \to 0$ olduğunu ispatlayın. @thm:mct-dominated teoremini $(f - f_n)^+ \le f$ fonksiyonlarına uygulayın ve $|f_n - f| = 2 (f - f_n)^+ + (f_n - f)$ eşitliğini kullanın. Bu sonuç, @sec:mct-escape kısmındaki iğnelerle neden çelişmez?
:::

::: exercise exr:mct-levi {level=2}
Beppo Levi, monoton yakınsaklık teoremini 1906'da negatif olmayan integrallenebilir fonksiyonların serileri için ifade etti [@levi1906]. Onun biçimini ispatlayın: $g_k \ge 0$ integrallenebilir ve $\sum_k \int g_k < \infty$ ise $\sum_k g_k$ hemen her yerde sonludur ve integrallenebilirdir. Sonra integraller üzerindeki koşulun atılamayacağını gösterin: $[0, 1]$ üzerinde $\int g_k \to 0$ olan ama pozitif ölçülü bir kümede $\sum_k g_k = \infty$ olan $g_k \ge 0$ fonksiyonları bulun.
:::
