---
title: Alıştırmalar
source: content/C1-numerical-analysis/02-nonlinear-equations/exercises.md
source_hash: "645ba328"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:nle-by-hand {level=1}
$f(x) = x^3 - x - 1$ olsun ve kökü $p = 1.3247180$ olsun. Her yöntemden üç adım yapın ve hataları verin.

1. $[1, 2]$ aralığından başlayan ikiye bölme yöntemi.
2. $[1, 2]$ aralığından başlayan regula falsi ve $x_0 = 1$, $x_1 = 2$ ile başlayan kiriş yöntemi. Neden önce aynı sonucu verirler?
3. $x_0 = 1.5$ ile başlayan Newton yöntemi.
:::

::: exercise exr:nle-half-plus {level=1}
$x_{n + 1} = x_n/2 + 1/x_n$ yinelemesinin pozitif sabit noktasındaki mertebesini ve asimptotik hata sabitini bulun. Bu hangi yöntemdir?
:::

::: exercise exr:nle-reciprocal {level=1}
1. $a > 0$ olmak üzere, $1/x - a$ için Newton yönteminin $x_{n + 1} = x_n (2 - a x_n)$ adımını türetin.
2. Hangi $x_0$ için yakınsar? $r_n = 1 - a x_n$ ile $r_{n + 1} = r_n^2$ bağıntısını kullanın.
3. $x_0 = 0.3$ ile başlayarak üç adımda $1/3$ değerini hesaplayın.
:::

::: exercise exr:nle-stopping {level=1}
$f(x) = (x - 1)^{10}$ olsun. @sec:nle-brackets içindeki her durdurma testinde neyin ters gittiğini açıklayın: $\tau = 10^{-12}$ ile artık testi, Newton yöntemi için adım testi ve aralık testi.
:::

::: exercise exr:nle-falsi-sqrt2 {level=2}
1. $x^2 - 2$ için $[1, 2]$ aralığından başlayarak regula falsi yöntemini elle çalıştırın ve ilk üç noktanın $4/3$, $7/5$ ve $24/17$ olduğunu gösterin.
2. @eq:nle-falsi-rate ile verilen oranın $3 - 2\sqrt{2} \approx 0.1716$ olduğunu gösterin ve hatalarınızın oranlarıyla karşılaştırın.
:::

::: exercise exr:nle-aitken-secant {level=2}
1. $x_{n + 1} = g(x_n)$ ve $x_{n + 2} = g(x_{n + 1})$ olmak üzere, @eq:nle-aitken ile verilen $\hat{x}_n$ değerinin, $f(x) = g(x) - x$ için $x_n$ ve $x_{n + 1}$ noktalarından yapılan kiriş adımı olduğunu gösterin.
2. $x_n = 1/(n + 1)$ için $\hat{x}_n$ değerini hesaplayın ve $\hat{x}_n/x_n \to 1/2$ olduğunu gösterin. @prop:nle-aitken neden uygulanamaz?
:::

::: exercise exr:nle-triple {level=2}
1. $f(x) = (x - 1)^3$ için Newton yönteminin tam olarak $x_{n + 1} - 1 = \frac{2}{3} (x_n - 1)$ verdiğini ve $x - 3 f/f'$ adımının kökü tek adımda bulduğunu gösterin.
2. Bir program $e_{n + 1}/e_n$ oranlarının $0.75$'e yakınsadığını görüyor. Kökün katlılığını kaç diye tahmin eder?
:::

::: exercise exr:nle-cos-forms {level=2}
$x = \cos x$ denkleminin üç sabit nokta biçimi $g_1(x) = \cos x$, $g_2(x) = \arccos x$ ve $g_3(x) = (x + \cos x)/2$'dir. Her biri için $\lvert g_i'(p) \rvert$ değerini bulun. Hangi yinelemeler $p$ yakınında yakınsar ve hangisi en hızlıdır?
:::

::: exercise exr:nle-system-circle {level=2}
$x^2 + y^2 = 2$, $x = y$ denklem sistemini $(2, 0)$ noktasından başlayarak sistemler için Newton yöntemiyle çözün. Üç adım yapın ve hataların @thm:nle-newton-system teoreminin öngördüğü gibi davrandığını kontrol edin.
:::

::: exercise exr:nle-cost-digits {level=2}
Bir başlangıç değerinde yalnız bir doğru basamak var ve 16 basamak istiyoruz. $f'$ hesabı $f$ hesabının $\theta = 0.25$ katına mal olduğunda ve $\theta = 1$ katına mal olduğunda, Newton yönteminin ve kiriş yönteminin adım sayısını ve maliyetini sayın. @eq:nle-cost ile karşılaştırın.
:::

::: exercise exr:nle-secant-full {level=3}
@thm:nle-secant-order teoreminin varsayımları altında, $f''(p) \ne 0$ ve $e_n \ne 0$ iken şunu gösterin:
$$ \frac{\lvert e_{n + 1} \rvert}{\lvert e_n \rvert^\phi} \to \lvert C \rvert^{1/\phi} , \qquad C = \frac{f''(p)}{2 f'(p)} . $$
:::

::: exercise exr:nle-halley {level=3}
Halley yöntemi $x_{n + 1} = x_n - \dfrac{2 f(x_n) f'(x_n)}{2 f'(x_n)^2 - f(x_n) f''(x_n)}$ ile verilir. $f$ üç kez sürekli türevlenebilir olduğunda, basit bir kökte mertebesinin 3 olduğunu gösterin.
:::

::: exercise exr:nle-convex-everywhere {level=3}
$f$, $\mathbb{R}$ üzerinde iki kez türevlenebilir olsun; $f' > 0$, $f'' \ge 0$ olsun ve bir $p$ kökü bulunsun. Newton yönteminin her $x_0 \in \mathbb{R}$ için $p$'ye yakınsadığını gösterin. $x_1$'in $p$'ye $x_0$'dan çok daha uzak olduğu bir örnek verin.
:::

::: exercise exr:nle-double-condition {level=3}
$p(r) = p'(r) = 0 \ne p''(r)$ olsun.

1. $\varepsilon / p''(r) > 0$ olan küçük $\varepsilon$ için $p(x) - \varepsilon$ polinomunun $r \pm \sqrt{2 \varepsilon / p''(r)} + O(\varepsilon)$ biçiminde iki kökü olduğunu gösterin.
2. Katsayıları $u$ büyüklüğünde bağıl hatalar taşıyan bir polinomun çift katlı kökünün yalnızca yaklaşık $\sqrt{u}$ duyarlıkla bulunduğu sonucuna varın ve @fig:nle-multiple-root ile karşılaştırın.
:::

::: exercise exr:nle-brent-guarantee {level=4 source=brent1973}
Brent yönteminin, $[a, b]$ üzerinde işaret değiştiren her sürekli $f$ için yakınsadığını ispatlayın. Ayrıca $N$, aynı toleransla ikiye bölme yöntemi için gereken sayı olmak üzere, yöntemin en çok yaklaşık $N^2$ tane $f$ değerine ihtiyaç duyduğunu ispatlayın.
:::

::: exercise exr:nle-illinois-order {level=4 source=dowell1971}
Illinois yönteminin, $f'' \ne 0$ olan basit bir kökte $3^{1/3} \approx 1.442$ mertebesine sahip olduğunu gösterin.
:::

::: exercise exr:nle-basins-four {level=2 compute=true}
@fig:nle-newton-basins içindeki Go programını $z^4 = 1$ için değiştirin. Her başlangıç noktasını ulaştığı kökün rengiyle boyayın ve $10^{-8}$ içinde köke ulaşmak için gereken adımları sayın. $y = \pm x$ köşegenleri üzerindeki başlangıç noktalarının hiç yakınsamadığını gösterin ve nedenini açıklayın.
:::

## Konuşalım

- Hızlı bir yöntemin neden bekçi olarak yavaş bir yönteme ihtiyaç duyduğunu, örnek olarak Brent yöntemini kullanarak bir arkadaşınıza açıklayın.
- Newton yöntemi her adımda doğru basamakları ikiye katlar, ama yalnızca kökün yakınında. Yeni bir problem için iyi bir başlangıç noktasını nasıl bulacağınızı tartışın.
- Artık üzerinde mi, yoksa adım üzerinde mi bir durdurma testi daha iyidir? @sec:nle-brackets ve @sec:nle-newton içindeki örneklerle tartışın.
- Küçük proje: gerçek köklü bir polinomun bütün köklerini Newton yöntemi ve deflasyonla, kararlı bir sırayla bulan bir Go programı yazın ve eşlik matrisinin özdeğerleriyle karşılaştırın.
