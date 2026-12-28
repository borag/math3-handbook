---
title: Fonksiyon serileri ve M-testi
source: content/N1-calculus/14-function-series/05-fs-m-test.md
source_hash: "d215efb8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sum_{k \ge 1} x^k/k^2$ serisi, $|x^k/k^2| \le 1/k^2$ olduğu ve $\sum 1/k^2$ yakınsadığı için (@prop:p-series), @thm:comparison-test gereğince her $x \in [-1, 1]$ noktasında yakınsar. Toplamı $[-1, 1]$ üzerinde bir fonksiyondur. Bu fonksiyon sürekli midir? Her kısmi toplam bir polinomdur, bu yüzden soru, kısmi toplamların düzgün yakınsayıp yakınsamadığıdır.

::: definition def:fs-series-of-functions (Fonksiyon serisi)
Her $k \ge 1$ için $u_k : D \to \mathbb{R}$ olsun. $\sum_{k \ge 1} u_k$ **fonksiyon serisi** (series of functions), kısmi toplamlarının $s_n = u_1 + \cdots + u_n$ dizisidir. $(s_n)$ dizisi $D$ üzerinde noktasal olarak (ya da düzgün olarak) yakınsıyorsa seri de $D$ üzerinde noktasal olarak (ya da düzgün olarak) yakınsar. Toplamı $f = \lim s_n$ limitidir ve $f(x) = \sum_{k=1}^\infty u_k(x)$ biçiminde yazılır.
:::

::: lean def:fs-series-of-functions
:::

Bu tanım, @def:series-converges tanımını her noktada yineler ve düzgün yakınsaklığı ekler. @prop:uniform-cauchy içindeki Cauchy ölçütü, yalnızca sayılardan oluşan bir seriye ihtiyaç duyan bir teste dönüşür.

::: theorem thm:weierstrass-m-test (Weierstrass M-testi)
$u_k : D \to \mathbb{R}$ olsun ve $M_k$ sayıları şunu sağlasın:
$$ |u_k(x)| \le M_k \quad\text{şu değerlerin her biri için: } x \in D \text{ ve } k , \qquad \sum_{k=1}^\infty M_k \text{ yakınsak} . $$
O zaman $\sum u_k$ serisi $D$ üzerinde düzgün yakınsar, her $x \in D$ noktasında mutlak yakınsar ve toplamı $f$ şunu sağlar:
$$ |f(x) - s_n(x)| \le \sum_{k = n+1}^\infty M_k \quad\text{şu değerlerin her biri için: } x \in D . $$ {#eq:fs-m-tail}
:::

::: proof
$m > n$ ve $x \in D$ için şunu buluruz:
$$ |s_m(x) - s_n(x)| = \left| \sum_{k=n+1}^m u_k(x) \right| \le \sum_{k=n+1}^m M_k . $$
$\varepsilon > 0$ olsun. @prop:ser-cauchy gereğince, her $m > n \ge N$ için $\sum_{k=n+1}^m M_k < \varepsilon$ olacak şekilde bir $N$ vardır. Böylece kısmi toplamlar @eq:fs-uniform-cauchy koşulunu sağlar ve @prop:uniform-cauchy gereğince düzgün yakınsar. Her $x$ noktasındaki mutlak yakınsaklık, $|u_k(x)| \le M_k$ eşitsizliğine @thm:comparison-test uygulanarak elde edilir. @eq:fs-m-tail için yukarıdaki eşitsizlikte $m \to \infty$ alın ve @prop:limit-preserves-le önermesini kullanın.
:::

::: lean thm:weierstrass-m-test
:::

M harfi, üstten bir sınır anlamına gelen majorant sözcüğünün baş harfidir. Son iki kısmın teoremleriyle birlikte M-testi, toplamın özelliklerini terimlerin özelliklerinden çıkarmayı sağlar.

::: corollary cor:fs-termwise (Bir serinin sürekliliği, integralleri ve türevleri)
$u_k$ fonksiyonları $[a, b]$ üzerinde sürekli olsun, $[a, b]$ üzerinde $|u_k| \le M_k$ olsun ve $\sum M_k$ yakınsasın. O zaman:

1. $f = \sum u_k$ toplamı $[a, b]$ üzerinde süreklidir ve $\int_a^b f = \sum_{k=1}^\infty \int_a^b u_k$ olur.
2. Ayrıca her $u_k$ fonksiyonunun $[a, b]$ üzerinde sürekli bir türevi varsa ve $[a, b]$ üzerinde $|u_k'| \le M_k'$ olup $\sum M_k'$ yakınsıyorsa, $f$ türevlenebilirdir ve her $x \in [a, b]$ için $f'(x) = \sum_{k=1}^\infty u_k'(x)$ olur.
:::

::: proof
Her $s_n$ kısmi toplamı @thm:continuity-algebra gereğince süreklidir ve @thm:weierstrass-m-test gereğince $s_n \to f$ yakınsaklığı düzgündür. İntegralin doğrusallığından $\int_a^b s_n = \sum_{k=1}^n \int_a^b u_k$ olduğu için madde 1 @thm:uniform-limit-continuous ve @thm:uniform-limit-integral teoremlerinden çıkar. Madde 2 için, $\sum u_k'$ serisi M-testi ile düzgün yakınsar. Bu yüzden $s_n' = \sum_{k \le n} u_k'$ düzgün yakınsar ve $(s_n(a))$ yakınsar. Gerisini @thm:uniform-limit-derivative verir.
:::

::: lean cor:fs-termwise
:::

::: example ex:fs-m-test (M-testini kullanmak)
1. $[-1, 1]$ üzerinde $\sum_{k \ge 1} x^k/k^2$, $M_k = 1/k^2$ ile. $f$ toplamı $[-1, 1]$ üzerinde süreklidir. $k \ge 2$ için $\dfrac{1}{k^2} < \dfrac{1}{k(k-1)} = \dfrac{1}{k - 1} - \dfrac1k$ olduğundan, @eq:fs-m-tail içindeki kuyruk teleskopik olarak toplanır:
$$ \lVert f - s_n \rVert_{[-1, 1]} \le \sum_{k=n+1}^\infty \frac{1}{k^2} < \sum_{k=n+1}^\infty \left( \frac{1}{k - 1} - \frac1k \right) = \frac1n . $$
@fig:fs-m-test kısmi toplamları ve hataları gösteriyor.
2. $0 < r < 1$ olmak üzere $[-r, r]$ üzerinde $\sum_{k \ge 0} x^k$ geometrik serisi, $M_k = r^k$ ile. Bu seri orada düzgün yakınsar. @cor:fs-termwise sonucunun 2. maddesini, oran testiyle (@thm:ratio-test) yakınsak toplamı olan $M_k' = k r^{k-1}$ için uygulayarak terim terim türev alabiliriz: $|x| \le r$ için $\sum_{k \ge 1} k x^{k-1} = 1/(1 - x)^2$ olur ve dolayısıyla bütün $|x| < 1$ için de olur.
3. Aynı geometrik seri $(-1, 1)$ üzerinde düzgün yakınsamaz. Kısmi toplamları $s_n(x) - \dfrac{1}{1 - x} = -\dfrac{x^n}{1 - x}$ eşitliğini sağlar. Sabit bir $n$ için $x \to 1^-$ iken pay 1'e, payda 0'a yakınsar. Bu yüzden hiçbir $n$ için $s_n - 1/(1 - x)$ fonksiyonu $(-1, 1)$ üzerinde sınırlı değildir. @prop:fs-uniform-norm gereğince yakınsaklık düzgün değildir.
:::

::: figure fig:fs-m-test {fig=n1-m-test width=1}
(a) $[-1, 1]$ üzerinde $\sum_{k \ge 1} x^k/k^2$ serisinin $s_1$, $s_2$ ve $s_4$ kısmi toplamları ve $f$ toplamı (düz gri). 0 yakınında iyi uyuşurlar, $x = 1$ yakınında birbirinden açılırlar. (b) $n = 1, \dots, 10$ için $\lVert f - s_n \rVert$ düzgün hataları (dolu noktalar). Her biri, M-testinin $1/n$ sınırının (içi boş noktalar) altındadır. En büyük hata, bütün terimlerin pozitif olduğu $x = 1$ noktasındadır.
:::

M-testi yeterlidir, gerekli değildir. $\sum_{k \ge 1} (-1)^{k+1} x^k/k$ serisi $[0, 1]$ üzerinde düzgün yakınsar: her $x$ için terimleri azalan bir alterne seridir, bu yüzden @thm:alternating-series-test gereğince $n$ terimden sonraki kuyruğu en çok $x^{n+1}/(n+1) \le 1/(n+1)$ olur. Ama en iyi $M_k$ değeri $\sup_{[0, 1]} x^k/k = 1/k$ olur ve $\sum 1/k$ ıraksar, bu yüzden M-testi uygulanamaz.

::: pitfall pit:fs-m-test-bound
$M_k$ sınırı, bütün $x \in D$ için aynı sayıyla geçerli olmalıdır. $(-1, 1)$ üzerinde $|x^k| \le |x|^k$ olur ve her $x$ için $\sum |x|^k$ yakınsar. Ama $|x|^k$ bir $M_k$ sayısı değildir, $x$'e bağlıdır. En iyi sabit sınır $M_k = \sup_{(-1, 1)} |x^k| = 1$ olur ve $\sum 1$ ıraksar. @ex:fs-m-test örneğinin 3. maddesi, sonucun geçersiz olduğunu gösterir.
:::

::: check chk:fs-m-test
1. $\sum_{k \ge 1} \dfrac{1}{k^2 + x^2}$ serisinin $\mathbb{R}$ üzerinde düzgün yakınsadığını ve toplamının sürekli olduğunu ispatlayın.
2. $[-1, 1]$ üzerinde $\sum_{k \ge 1} x^k/k^2$ serisinin $s_{10}$ kısmi toplamının hatası için bir sınır verin.
3. M-testi, $[-\tfrac12, \tfrac12]$ üzerinde $\sum_{k \ge 1} x^k/k$ serisine uygulanabilir mi? $[-1, 1]$ üzerinde?
:::
