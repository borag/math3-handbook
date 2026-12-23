---
title: Parametreli integraller
source: content/N6-measure/06-convergence-theorems/05-mct-parameter.md
source_hash: "a279ae28"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok fonksiyon integrallerle tanımlanır; örneğin N1'deki $\Gamma(s) = \int_0^\infty x^{s - 1} e^{-x} \, dx$ gama fonksiyonu ya da şu fonksiyon:
$$ F(t) = \int_0^\infty e^{-tx} \, \frac{\sin x}{x} \, dx \qquad (t > 0). $$ {#eq:mct-sinc-laplace}
@fig:mct-parameter, bu integralin içindeki fonksiyonları birkaç $t$ değeri için ve onların verdiği $F$ fonksiyonunu gösteriyor. $F$ sürekli midir? İntegral işaretinin altında türev alabilir miyiz? Her iki soru da integrallerin limitleriyle ilgilidir, bu yüzden baskın yakınsaklık ikisini de yanıtlar.

::: figure fig:mct-parameter {fig=n6-mct-parameter width=0.95}
Solda: $(0, 12]$ üzerinde $t = 0.2, 0.5, 1$ için $x \mapsto e^{-tx} \frac{\sin x}{x}$ fonksiyonları. Büyük bir $t$ dalgaları daha hızlı söndürür. Sağda: $0 < t \le 4$ için @eq:mct-sinc-laplace ile verilen $F(t)$ integrali. @prop:mct-sinc-laplace bunun $\frac{\pi}{2} - \arctan t$ olduğunu gösterir.
:::

Bu kısımda $T$, $\mathbb{R}$'nin bir aralığı gibi bir metrik uzaydır ve $f : T \times X \to \mathbb{R}$, her $t \in T$ için $f(t, \cdot)$ ölçülebilir olacak biçimde bir fonksiyondur.

## Süreklilik

::: theorem thm:mct-parameter-continuity (Parametreli bir integralin sürekliliği)
$t_0 \in T$ olsun. Hemen her $x$ için $t \mapsto f(t, x)$ fonksiyonunun $t_0$'da sürekli olduğunu ve $|f(t, x)| \le g(x)$ eşitsizliğini her $t \in T$ ile hemen her $x$ için sağlayan integrallenebilir bir $g$ bulunduğunu varsayın. O zaman $F(t) = \int f(t, x) \, d\mu(x)$ her $t$ için tanımlıdır ve $t_0$'da süreklidir.
:::

::: proof
$|f(t, \cdot)| \le g$ olduğundan her $f(t, \cdot)$ integrallenebilirdir. $t_n \to t_0$ olsun. O zaman hemen her $x$ için $f(t_n, x) \to f(t_0, x)$ olur ve $g$ bir zarftır, bu yüzden @thm:mct-dominated gereğince $F(t_n) \to F(t_0)$ bulunur. Bir metrik uzayda dizilerin limitlerini koruyan bir fonksiyon $t_0$'da süreklidir.
:::

## Türev alma

::: theorem thm:mct-parameter-derivative (İntegral işaretinin altında türev alma)
$T$ açık bir aralık olsun ve her $t \in T$ için $f(t, \cdot)$ integrallenebilir olsun. Kısmi türev $\partial_t f(t, x)$ her $t \in T$ ve her $x$ için var olsun ve $|\partial_t f(t, x)| \le g(x)$ eşitsizliğini her $t$ ile $x$ için sağlayan integrallenebilir bir $g$ bulunsun. O zaman $F(t) = \int f(t, x) \, d\mu(x)$, $T$ üzerinde türevlenebilirdir ve
$$ F'(t) = \int \partial_t f(t, x) \, d\mu(x) . $$ {#eq:mct-derivative}
:::

::: proof
$t \in T$ sabit olsun ve $h_n \to 0$, $h_n \ne 0$, $t + h_n \in T$ olsun. Fark bölümleri
$$ q_n(x) = \frac{f(t + h_n, x) - f(t, x)}{h_n} $$
ölçülebilirdir ve $\partial_t f(t, x)$'e yakınsar. Bu nedenle $\partial_t f(t, x)$, @thm:mfn-limits gereğince ölçülebilirdir. Ortalama değer teoremiyle (@thm:mean-value), $t$ ile $t + h_n$ arasında bir $c$ için $q_n(x) = \partial_t f(c, x)$ olur, dolayısıyla $|q_n| \le g$ bulunur. @thm:mct-dominated gereğince
$$ \frac{F(t + h_n) - F(t)}{h_n} = \int q_n \, d\mu \to \int \partial_t f(t, x) \, d\mu(x) . $$
Bu, $h_n \to 0$ olan her dizi için geçerlidir. Bu yüzden $F'(t)$ vardır ve @eq:mct-derivative ile verilir.
:::

Zarfın yalnızca her noktanın yakınında işe yaraması yeter. Her $t_0 \in T$ için $T$ içinde $t_0$'ı içeren bir $J$ açık aralığı ve $J \times X$ üzerinde $|\partial_t f| \le g_J$ olacak biçimde integrallenebilir bir $g_J$ varsa, teoremi her $J$ üzerinde uygulayın.

## $e^{-tx} \sin x / x$ integrali

::: proposition prop:mct-sinc-laplace
Her $t > 0$ için @eq:mct-sinc-laplace ile verilen $F$ fonksiyonu şudur:
$$ F(t) = \frac{\pi}{2} - \arctan t . $$
:::

::: proof
$x > 0$ için $f(t, x) = e^{-tx} \frac{\sin x}{x}$ olsun. $|\sin x| \le x$ olduğundan $|f(t, x)| \le e^{-tx}$ olur. Böylece $F(t)$ tanımlıdır ve $|F(t)| \le \int_0^\infty e^{-tx} \, dx = \frac1t$ bulunur. Kısmi türev $\partial_t f(t, x) = -e^{-tx} \sin x$ ifadesidir. $\delta > 0$ için $J = (\delta, \infty)$ aralığında bunun integrallenebilir bir zarfı vardır: $e^{-\delta x}$. @thm:mct-parameter-derivative gereğince $t > 0$ için şu olur:
$$ F'(t) = -\int_0^\infty e^{-tx} \sin x \, dx = -\frac{1}{1 + t^2} , $$
burada son integral iki kez kısmi integrasyonla bulunur. Demek ki bir $C$ sabiti için $F(t) = C - \arctan t$ olur. $t \to \infty$ iken $|F(t)| \le \frac1t \to 0$ ve $\arctan t \to \frac{\pi}{2}$ olduğundan $C = \frac{\pi}{2}$ bulunur.
:::

$t \to 0$ iken $F(t) \to \frac{\pi}{2}$ olur. $\frac{\sin x}{x}$ fonksiyonu $(0, \infty)$ üzerinde Lebesgue integrallenebilir değildir (@prop:lint-sinc), bu yüzden $t = 0$ yakınında hiçbir zarf işe yaramaz. Ama @exr:mct-sinc-limit, $F(t)$'nin $\int_0^\infty \frac{\sin x}{x} \, dx$ has olmayan Riemann integraline yakınsadığını gösterir. Bu integral de böylece $\frac{\pi}{2}$ olur.

## Gama fonksiyonu

::: example ex:mct-gamma
Gama fonksiyonu $(0, \infty)$ üzerinde türevlenebilirdir ve türevi şudur:
$$ \Gamma'(s) = \int_0^\infty x^{s - 1} \ln x \, e^{-x} \, dx . $$
$0 < a < b$ olsun. $s \in (a, b)$ ve $x > 0$ için $x^{s - 1} \le x^{a - 1} + x^{b - 1}$ olur, çünkü $x \le 1$ için $x^{s - 1} \le x^{a - 1}$ ve $x \ge 1$ için $x^{s - 1} \le x^{b - 1}$ geçerlidir. Böylece $\partial_s (x^{s - 1} e^{-x}) = x^{s - 1} \ln x \, e^{-x}$ ifadesinin zarfı şudur:
$$ g(x) = (x^{a - 1} + x^{b - 1}) \, |\ln x| \, e^{-x} . $$
$0$ yakınında her $\varepsilon > 0$ için $|\ln x| \le C_\varepsilon x^{-\varepsilon}$ olur. $\varepsilon = \frac{a}{2}$ alınca $g$, en çok bir sabit çarpı $x^{a/2 - 1}$ kadardır ve bu $(0, 1]$ üzerinde integrallenebilirdir. $\infty$ yakınında $e^{-x}$ her kuvveti ve logaritmayı geçer. Demek ki $g$ integrallenebilirdir ve @thm:mct-parameter-derivative, $(a, b)$ üzerinde uygulanır.
:::

::: check chk:mct-parameter
1. $F(t) = \int_0^1 e^{tx} \, dx$ olsun. $F'(0)$ değerini @eq:mct-derivative ile bulun ve $F(t) = \frac{e^t - 1}{t}$ ile kontrol edin.
2. @prop:mct-sinc-laplace ispatında $e^{-\delta x}$ zarfı neden $(0, \infty)$ aralığının tamamında işe yaramaz?
3. $[0, 1]$ üzerinde $f(t, x) = \mathbf{1}_{[0, t]}(x)$ olsun. $F(t) = \int_0^1 f(t, x) \, dx$ sürekli midir? @thm:mct-parameter-continuity, $t_0 = \frac12$'de uygulanabilir mi?
:::
