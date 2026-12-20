---
title: Fubini teoremi
source: content/N6-measure/07-fubini-tonelli/04-fub-fubini.md
source_hash: "1eb8ba0a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her iki işareti de alan bir fonksiyonu $f = f^+ - f^-$ biçiminde ayırır ve her parça için Tonelli teoremini kullanırız. Bu, parçaların integralleri sonlu olduğunda, yani $f$ integrallenebilir olduğunda işe yarar.

::: theorem thm:fub-fubini (Fubini teoremi)
$\mu$ ve $\nu$ σ-sonlu olsun ve $f$, $\mu \otimes \nu$ için $X \times Y$ üzerinde integrallenebilir olsun. O zaman:

1. hemen her $x$ için $f_x$ fonksiyonu $\nu$-integrallenebilirdir ve hemen her $y$ için $f^y$ fonksiyonu $\mu$-integrallenebilirdir;
2. hemen her yerde tanımlı olan $x \mapsto \int_Y f_x \, d\nu$ ve $y \mapsto \int_X f^y \, d\mu$ fonksiyonları integrallenebilirdir;
3. üç integral birbirine eşittir:
$$ \int_{X \times Y} f \, d(\mu \otimes \nu) = \int_X \Big( \int_Y f(x, y) \, d\nu(y) \Big) d\mu(x) = \int_Y \Big( \int_X f(x, y) \, d\mu(x) \Big) d\nu(y) . $$ {#eq:fub-fubini}
:::

::: proof
$|f|$ için @thm:fub-tonelli gereğince $\int_X \big(\int_Y |f_x| \, d\nu\big) d\mu = \int |f| < \infty$ olur. Bu yüzden iç integral, sıfır ölçülü bir $N$ kümesi dışındaki her $x$ için sonludur (@prop:lint-finite-ae) ve $N = \{x : \int |f_x| \, d\nu = \infty\}$ kümesi @thm:fub-tonelli gereğince ölçülebilirdir. $x \notin N$ için şunu alın:
$$ g(x) = \int_Y f_x^+ \, d\nu - \int_Y f_x^- \, d\nu , $$
$N$ üzerinde de $g = 0$ alın. $f^+$ ve $f^-$ için Tonelli teoremi, iki terimin de ölçülebilir ve integrallerinin sonlu olduğunu gösterir. Dolayısıyla $g$ integrallenebilirdir ve $\int_X g \, d\mu = \int f^+ - \int f^- = \int f$ olur. Öbür sıra için ispat aynıdır.
:::

İki teoremi kullanmanın olağan yolu iki adımlı bir kontroldür.

1. Tonelli teoremini $|f|$ için, daha kolay olan sırayla uygulayın ve $\int\!\!\int |f| < \infty$ olduğunu gösterin.
2. O zaman Fubini teoremi, $f$ için iki sıraya da izin verir.

İlk adım için tahmin gerekmez: Tonelli teoremi, sonlu olsun ya da olmasın, $\int |f|$ integralinin gerçek değerini verir.

::: example ex:fub-null-sections
Teoremin 1. maddesindeki “hemen her” sözcükleri gereklidir. $[0, 1] \times (0, 1]$ üzerinde $x$ rasyonel olduğunda $f(x, y) = \frac{1}{y}$ ve aksi hâlde $f(x, y) = 0$ olsun. $\mathbb{Q} \times (0, 1]$ kümesinin ölçüsü $0$'dır, bu yüzden hemen her yerde $f = 0$ olur ve $\int f = 0$ çıkar. Rasyonel $x$ için $f_x(y) = \frac1y$ kesiti integrallenebilir değildir. Öbür $x$ değerleri için kesit $0$'dır. Böylece iç integral hemen her $x$ için $0$'dır ve @eq:fub-fubini geçerlidir.
:::

N2, bir kutu üzerinde Riemann integralleri için Fubini teoremini ispatladı (@thm:fubini-box). Orada hem $f$ hem de her $f_x$ kesiti Riemann integrallenebilir olmak zorundaydı. Burada yalnızca $f$ için bir koşul gerekir ve bu, doğal koşuldur. Böylece @rem:mult-lebesgue açıklamasında söz verildiği gibi Fubini ve Tonelli teoremleri tam hâliyle elde edilir.

## Tam ölçüler

$\mathbb{R}^2$ üzerindeki Lebesgue ölçüsü, $\mathcal{L} \otimes \mathcal{L}$ σ-cebirindekinden daha çok küme üzerinde tanımlıdır (@sec:fub-product-measure). Teoremler bu ölçü için de geçerlidir, yalnızca bir “hemen her” daha gerekir.

::: theorem thm:fub-complete (Tam ölçüler için Fubini ve Tonelli)
$\mu$ ve $\nu$ tam ve σ-sonlu olsun ve $\lambda$, $\mu \otimes \nu$ ölçüsünün tamlaması olsun. $f$ fonksiyonu $\lambda$-ölçülebilir olsun ve ya $f \ge 0$ olsun ya da $f$ fonksiyonu $\lambda$-integrallenebilir olsun. O zaman hemen her $x$ için $f_x$ kesiti $\nu$-ölçülebilirdir ve hemen her $y$ için $f^y$ kesiti $\mu$-ölçülebilirdir. $f$ fonksiyonu $\lambda$-integrallenebilir ise hemen her $x$ için $f_x$ fonksiyonu $\nu$-integrallenebilirdir ve hemen her $y$ için $f^y$ fonksiyonu $\mu$-integrallenebilirdir. İç integraller tanımlı oldukları yerde ölçülebilirdir ve @eq:fub-tonelli ya da @eq:fub-fubini, $\mu \otimes \nu$ yerine $\lambda$ alınarak geçerlidir.
:::

İspatı @exr:fub-complete-proof verir. Fikir şudur: $\lambda$-ölçülebilir bir $f$, bir $\lambda$-sıfır kümesi dışında $\mathcal{A} \otimes \mathcal{B}$-ölçülebilir bir $g$'ye eşittir ve sıfır ölçülü bir kümenin kesitleri hemen her $x$ için sıfır ölçülüdür. $\mu = \nu = m$ alındığında teorem, $\mathbb{R}^2$ üzerinde $\ge 0$ olan ya da integrallenebilir olan her Lebesgue ölçülebilir fonksiyonu kapsar.

::: check chk:fub-fubini
1. $(0, \infty)^2$ üzerinde $f(x, y) = (x - y) e^{-x - y}$ olsun. $f$'nin integrallenebilir olduğunu gösterin ve $\int f$ değerini @eq:fub-fubini ile bulun.
2. @thm:fub-fubini teoreminin ispatında $g(x) = \int f_x \, d\nu$ fonksiyonunu neden her $x$ için tanımlayamayız?
3. $f$, $\mathbb{R}$ üzerinde integrallenebilir ve $g$ de $\mathbb{R}$ üzerinde integrallenebilir olsun. $h(x, y) = f(x) g(y)$ fonksiyonunun $\mathbb{R}^2$ üzerinde integrallenebilir olduğunu ve $\int h = \int f \int g$ olduğunu gösterin.
:::
