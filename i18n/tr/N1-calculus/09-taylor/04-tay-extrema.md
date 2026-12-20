---
title: Ekstremumlar ve temas mertebesi
source: content/N1-calculus/09-taylor/04-tay-extrema.md
source_hash: "c10b893e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$c$ kritik noktasında teğet doğru yataydır ve @thm:fermat-extremum bundan fazla bilgi vermez. Taylor polinomunun bir sonraki terimi $\tfrac12 f''(c)(x - c)^2$ olur. $f''(c) > 0$ ise bu terim yukarı doğru açılan bir paraboldür ve bir yerel minimum bekleriz.

::: theorem thm:second-derivative-test (İkinci türev testi)
$f$, $c$ noktasını içeren bir $I$ açık aralığında türevlenebilir olsun, $f'(c) = 0$ olsun ve $f''(c)$ var olsun.

1. $f''(c) > 0$ ise $f$ fonksiyonunun $c$ noktasında kesin bir yerel minimumu vardır.
2. $f''(c) < 0$ ise $f$ fonksiyonunun $c$ noktasında kesin bir yerel maksimumu vardır.
:::

::: proof
$f''(c) > 0$ olsun. $f'(c) = 0$ olduğundan
$$ f''(c) = \lim_{x \to c} \frac{f'(x) - f'(c)}{x - c} = \lim_{x \to c} \frac{f'(x)}{x - c} > 0 . $$
Bu yüzden $0 < |x - c| < \delta$ için $f'(x)/(x - c) > 0$ olacak biçimde, $(c - \delta, c + \delta) \subseteq I$ koşulunu sağlayan bir $\delta > 0$ vardır. O zaman $c - \delta < x < c$ için $f'(x) < 0$ ve $c < x < c + \delta$ için $f'(x) > 0$ olur. @prop:derivative-sign-monotone gereğince $f$, $(c - \delta, c]$ aralığında kesin azalan ve $[c, c + \delta)$ aralığında kesin artandır. Yani $0 < |x - c| < \delta$ için $f(x) > f(c)$ olur. Madde 2 için madde 1'i $-f$ fonksiyonuna uygulayın.
:::

::: lean thm:second-derivative-test
:::

İspat, $f''$ fonksiyonunun sürekliliğini kullanmaz. $f''$ sürekli ise Taylor teoremi daha kısa bir ispat verir: $\xi$, $c$ ile $x$ arasında olmak üzere $f(x) - f(c) = \tfrac12 f''(\xi)(x - c)^2$ olur ve $x$, $c$'ye yakınsa $f''(\xi) > 0$ olur.

::: example ex:tay-second-test (Bir üçüncü dereceden polinom)
$f(x) = x^3 - 3x$ olsun. O zaman $f'(x) = 3(x - 1)(x + 1)$ olur ve kritik noktalar $\pm 1$'dir. Ayrıca $f''(x) = 6x$ olur. $f''(-1) = -6 < 0$ ve $f''(1) = 6 > 0$ olduğundan $-1$ noktasında bir yerel maksimum, $1$ noktasında bir yerel minimum vardır. @fig:tay-second-derivative-test içindeki (a) paneli, iki noktadaki $T_2$ parabollerini gösterir. Her noktanın yakınında grafik, teğetinin parabolle aynı tarafında kalır.
:::

::: figure fig:tay-second-derivative-test {fig=n1-second-derivative-test width=0.9}
(a) $x^3 - 3x$ fonksiyonunun grafiği mürekkeple, $-1$ ve $1$ noktalarındaki $T_2$ Taylor polinomları renkle. (b) Hepsinde $f'(0) = f''(0) = 0$ olan $x^3$, $x^4$ ve $-x^4$ fonksiyonları. Birincinin 0'da ekstremumu yoktur, ikincinin minimumu, üçüncünün maksimumu vardır.
:::

$f''(c) = 0$ olduğunda test bir şey söylemez. @fig:tay-second-derivative-test içindeki (b) paneli üç olası durumu gösterir. O zaman, 0 olmayan ilk yüksek mertebeden türeve bakarız. @exr:tay-higher-test genel kuralı ispatlar: $f'(c) = \dots = f^{(n-1)}(c) = 0$ ve $f^{(n)}(c) \ne 0$ ise $n$ çiftken $c$ bir yerel ekstremumdur, $n$ tekken değildir.

Aynı fikir, bir grafiğin teğet doğrusunu ya da başka bir eğriyi ne kadar yakından izlediğini ölçer. $f$ ve $g$ fonksiyonlarının $a$ noktasında $k = 0, 1, \dots, n$ için $f^{(k)}(a) = g^{(k)}(a)$ ve $f^{(n+1)}(a) \ne g^{(n+1)}(a)$ ise bu fonksiyonların $a$ noktasında $n$. **mertebeden temas**ı vardır. Bu $n$ sayısına **temas mertebesi** (order of contact) denir. Yani $f$ fonksiyonunun $T_n$ polinomu $f$ ile en az $n$. mertebeden temas eder ve teğet doğru en az 1. mertebeden temas eder.

::: example ex:tay-order-contact (Teğetle temas)
$x^2$, $x^3$ ve $x^4$ fonksiyonlarının 0 noktasında $y = 0$ teğetleriyle teması sırasıyla 1., 2. ve 3. mertebedendir. @fig:tay-order-contact, mertebe ne kadar yüksekse grafiğin 0'ın yakınında o kadar düz olduğunu gösterir. $x^2$ eğrisi teğetin bir tarafında kalır, $x^3$ onu keser ve $x^4$ yine bir tarafta kalır.
:::

::: figure fig:tay-order-contact {fig=n1-taylor-order-contact width=0.8}
$x^2$, $x^3$ ve $x^4$ fonksiyonları 0'ın yakınında, ortak teğetleri $y = 0$ ile birlikte. Temas mertebeleri 1, 2 ve 3'tür. Mertebe çiftken grafik teğetini keser, tekken teğetin bir tarafında kalır.
:::

Resim açıklamasındaki tek-çift kuralı genel olarak geçerlidir. $f$, $a$ noktasını içeren bir açık aralıkta $n + 1$ kez türevlenebilir olsun ve $f^{(n+1)}$ fonksiyonu $a$ noktasında sürekli olsun. $t$, $a$ noktasındaki teğet doğru olsun ve $f$ ile $t$ arasında $n \ge 1$ mertebeden temas olsun. O zaman $f''(a) = \dots = f^{(n)}(a) = 0$ ve $f^{(n+1)}(a) \ne 0$ olur. $n$. mertebeden @thm:taylor-lagrange gereğince şunu buluruz:
$$ f(x) - t(x) = \frac{f^{(n+1)}(\xi)}{(n+1)!} (x - a)^{n+1} , $$
ve $x$, $a$'ya yakınsa $f^{(n+1)}(\xi)$, $f^{(n+1)}(a)$ ile aynı işarete sahiptir. $n$ tekse $n + 1$ çifttir ve $f - t$, $a$ noktasının iki yanında aynı işaretlidir. $n$ çiftse $f - t$ fonksiyonu $a$ noktasında işaret değiştirir ve grafik teğeti keser. Özellikle $f''(a) = 0$ ve $f'''(a) \ne 0$ olan bir büküm noktasında temas 2. mertebedendir ve grafik, $x^3$ örneğindeki gibi teğeti keser.

::: check chk:tay-extrema
1. $x^4 - 2x^2$ fonksiyonunun yerel ekstremumlarını ikinci türev testiyle bulun.
2. $\cos$ fonksiyonunun 0 noktasında $y = 1$ doğrusuyla temas mertebesi kaçtır?
3. $f'(0) = f''(0) = 0$ olan ve 0'da yerel maksimumu bulunan bir fonksiyon bulun.
:::
