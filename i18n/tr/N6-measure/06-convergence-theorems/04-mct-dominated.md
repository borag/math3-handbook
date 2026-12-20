---
title: Baskın yakınsaklık teoremi
source: content/N6-measure/06-convergence-theorems/04-mct-dominated.md
source_hash: "e8772ab9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:mct-escape kısmındaki üç dizinin hepsi kütlesini kaybeder ve hiçbirinin integrallenebilir bir zarfı yoktur. @fig:mct-no-envelope, platoların en küçük zarfını çizer ve @ex:mct-envelopes bu zarfın integralinin harmonik seri olduğunu hesaplamıştı.

::: figure fig:mct-no-envelope {fig=n6-mct-no-envelope width=0.85}
$n = 1, \dots, 6$ için $\frac1n \mathbf{1}_{[0, n]}$ platoları (ince çizgiler) ve en küçük zarfları $\sup_n \frac1n \mathbf{1}_{[0, n]}$ (kalın çizgi). Bu zarf $(k - 1, k]$ üzerinde $\frac1k$'dir. Zarfın altında $K$'ya kadar kalan alan $1 + \frac12 + \dots + \frac1K$'dir ve sınırsız büyür.
:::

Şimdi integrallenebilir bir zarfı olan bir dizi alalım. $n \ge 1$ ve $x > 0$ için $f_n$ ve $g$ şöyle olsun:
$$ f_n(x) = \frac{n \sin(x/n)}{x (1 + x^2)}, \qquad g(x) = \frac{1}{1 + x^2}. $$
$|\sin u| \le |u|$ olduğundan $|f_n| \le g$ olur ve $\int_0^\infty g \, dm = \frac{\pi}{2}$'dir. $u \to 0$ iken $\frac{\sin u}{u} \to 1$ olduğundan her $x > 0$ için $f_n(x) \to g(x)$ olur. @fig:mct-dominated, fonksiyonları zarflarının altında gösterir.

::: figure fig:mct-dominated {fig=n6-mct-dominated width=0.85}
$(0, 6]$ üzerinde $n = 1, 2, 4$ için $f_n(x) = \frac{n \sin(x/n)}{x(1 + x^2)}$ fonksiyonları ve zarfları $g(x) = \frac1{1 + x^2}$ (kesikli çizgi). Fonksiyonlar $g$'ye doğru yükselir ve $(0, \infty)$ üzerindeki integralleri yaklaşık $0.993$, $1.236$ ve $1.390$'dır. Teorem, bu integrallerin $\int_0^\infty g \, dm = \frac{\pi}{2} \approx 1.571$ değerine yakınsadığını söyler.
:::

## Teorem

::: theorem thm:mct-dominated (Baskın yakınsaklık teoremi)
$f_1, f_2, \dots$ ve $f$, $X$ üzerinde $\mathbb{R}$ değerli ölçülebilir fonksiyonlar olsun ve hemen her yerde $f_n \to f$ olsun. $g$ integrallenebilir olsun ve her $n$ için hemen her yerde $|f_n| \le g$ olsun. O zaman $f$ integrallenebilirdir,
$$ \lim_{n \to \infty} \int |f_n - f| \, d\mu = 0 , \qquad \text{ve} \qquad \lim_{n \to \infty} \int f_n \, d\mu = \int f \, d\mu . $$ {#eq:mct-dominated}
:::

Buna **baskın yakınsaklık teoremi** (dominated convergence theorem) denir. Her $n$ için $|f_n| \le g$ olan integrallenebilir bir $g$ fonksiyonuna dizi için bir **baskın fonksiyon** (dominating function) denir. @sec:mct-escape kısmındaki ifadeyle bu, integrallenebilir bir zarftır.

::: proof
Sayılabilir sayıda koşul, sıfır ölçülü tek bir $N$ kümesinin dışında birlikte sağlanır. $N$ üzerinde bütün fonksiyonları $0$ yapalım. @prop:lint-zero-ae gereğince hiçbir integral değişmez. Artık her noktada $f_n \to f$ ve $|f_n| \le g$ olur, dolayısıyla $|f| \le g$ ve $f$ integrallenebilirdir.

$h_n = 2g - |f_n - f|$ fonksiyonları en az $0$'dır, çünkü $|f_n - f| \le |f_n| + |f| \le 2g$ ve bu fonksiyonlar $2g$'ye yakınsar. Fatou lemması şunu verir:
$$ \int 2g \le \liminf_n \int \big(2g - |f_n - f|\big) = \int 2g - \limsup_n \int |f_n - f| . $$
$\int 2g$ sayısı sonludur, bu yüzden onu çıkarabiliriz: $\limsup_n \int |f_n - f| \le 0$. Bu, @eq:mct-dominated içindeki ilk limittir. İkincisi $\big|\int f_n - \int f\big| \le \int |f_n - f|$ eşitsizliğinden gelir.
:::

İspat Fatou lemmasını bir kez kullanır. Bu lemma, $2g$ onları aşağıda tuttuğu için kütleyi sonsuza kaçıramayan fonksiyonlara uygulanır. Örnekte teorem şunu verir:
$$ \lim_{n \to \infty} \int_0^\infty \frac{n \sin(x/n)}{x(1 + x^2)} \, dx = \int_0^\infty \frac{dx}{1 + x^2} = \frac{\pi}{2} . $$

::: corollary cor:mct-bounded
$\mu(X) < \infty$ olsun ve $f_n$ ile $f$ ölçülebilir olsun. Hemen her yerde $f_n \to f$ olsun ve bir $C$ sabiti için $|f_n| \le C$ olsun. O zaman $\int f_n \to \int f$ olur.
:::

::: proof
$C$ sabiti integrallenebilirdir, çünkü $\int C \, d\mu = C \mu(X) < \infty$.
:::

Bu, sınırlı yakınsaklık teoremidir. $\mu(X) < \infty$ gerektirir: platolar ve tümsekler $[0, \infty)$ üzerinde $1$ ile sınırlıdır ve kütlelerini kaybederler.

## N3'ün teoremleri

N3, $[a, b]$ üzerindeki integrali için monoton ve baskın yakınsaklık teoremlerini ifade etti ve ispatlarını bu cilde bıraktı. @sec:lint-riemann gereğince N3'ün integrali, $[a, b]$ üzerinde Lebesgue ölçüsüne göre integraldir. Bu yüzden onları şimdi ispatlayabiliriz.

*@thm:leb-dominated-convergence ispatı.* Lebesgue ölçüsü tam olduğundan $f$ limiti ölçülebilirdir (@prop:mfn-ae-change). Dolayısıyla bu, $[a, b]$ üzerinde $\mu = m$ için @thm:mct-dominated teoremidir.

*@thm:leb-monotone-convergence ispatı.* Hemen her yerde $f_1 \le f_2 \le \cdots$ olsun ve $\int f_n \le C$ olsun. $f_n - f_1$ fonksiyonları hemen her yerde en az $0$'dır ve artar. Bu yüzden @thm:mct-monotone gereğince limitleri olan $h$ için $\int h = \lim_n \int (f_n - f_1) \le C - \int f_1 < \infty$ olur. Böylece $h$ integrallenebilirdir ve hemen her yerde sonludur (@prop:lint-finite-ae). Orada $f_n(x)$, $f(x) = f_1(x) + h(x)$ sonlu sayısına yakınsar ve $\int f_n \to \int f_1 + \int h = \int f$ olur.

::: check chk:mct-dominated
1. $\lim_n \int_0^1 \frac{n x}{1 + n^2 x^2} \, dx$ değerini bulmak için @thm:mct-dominated teoremini kullanın. Zarf nedir?
2. İspat, $\int 2g$'yi çıkardığı adımda neden $\int g < \infty$ ister?
3. $[0, 1]$ üzerinde $x^n$ fonksiyonu @cor:mct-bounded sonucunun varsayımlarını sağlar mı? $\lim_n \int_0^1 x^n \, dx$ değerini bulun.
:::
