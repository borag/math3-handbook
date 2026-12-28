---
title: "Yatay asimptotlar"
source: content/S17-functions-and-graphs/11-rational-functions/03-rfn-horizontal.md
source_hash: "4673802a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki $c(t) = \frac{30t}{t + 20}$ derişimi, $t$ büyükken 30'a yaklaşır. Bu kısımda “yaklaşır” sözünü kesin hâle getiriyoruz ve sayıyı payın ve paydanın dereceleriyle baş katsayılarından buluyoruz.

## Tanım

::: definition def:rfn-horizontal (Yatay asimptot)
$f$, bir $r$ sayısı için her $x > r$ değerinde tanımlı bir fonksiyon olsun. Her $\varepsilon > 0$ sayısı için şu koşulu sağlayan bir $M$ sayısı varsa $y = c$ doğrusu $f$ fonksiyonunun grafiğinin sağ uçtaki yatay asimptotudur:
$$ |f(x) - c| < \varepsilon \quad \text{şu koşulu sağlayan her sayı için: } x > M. $$
Sol uçta $f$'nin her $x < r$ değerinde tanımlı olması gerekir ve $x > M$ yerine $x < -M$ yazılır.
:::

Sözle: yeterince sağdaki bütün $x$ değerleri için $f(x)$ ile $c$ arasındaki fark istediğimiz kadar küçüktür. **Yatay asimptot**, sağ uçta, sol uçta ya da iki uçta birden asimptot olan bir $y = c$ doğrusudur. $\varepsilon$ sayısı izin verdiğimiz fark büyüklüğüdür, $M$ ise sağa ne kadar gitmemiz gerektiğini söyler.

::: example ex:rfn-tank (Tank ne zaman 30'a yaklaşır)
$30t$ ifadesini $t + 20$ ile bölün: $30t = 30(t + 20) - 600$, dolayısıyla
$$ c(t) = 30 - \frac{600}{t + 20}, \qquad 30 - c(t) = \frac{600}{t + 20}. $$
$t > -20$ için fark pozitiftir, yani $c(t) < 30$: grafik $c = 30$ doğrusunun altında kalır. Fark, $t + 20 > 600$ olduğunda, yani $t > 580$ olduğunda 1'den küçüktür. $t > 5980$ olduğunda $0.1$'den küçüktür. Genel olarak, $\varepsilon$ farkı için $M = \frac{600}{\varepsilon} - 20$ sayısı işe yarar. Demek ki $c = 30$, sağ uçta bir yatay asimptottur.
:::

Yaklaşık 10 saat sonra derişimin litrede 30 gramdan farkı, litrede 1 gramdan azdır. Yaklaşık 100 saat sonra bu fark litrede 0.1 gramdan azdır.

## Üç durum

::: theorem thm:rfn-horizontal (Derecelerden yatay asimptotlar)
$f(x) = \frac{p(x)}{q(x)}$ olsun. Burada $p$ polinomunun derecesi $m$, baş katsayısı $a$; $q$ polinomunun derecesi $n$, baş katsayısı $b$'dir.

1. $m < n$ ise $y = 0$ doğrusu iki uçta da yatay asimptottur.
2. $m = n$ ise $y = \frac{a}{b}$ doğrusu iki uçta da yatay asimptottur.
3. $m > n$ ise, her $K > 0$ sayısı için, $|x| > M$ olan her $x$ değerinde $|f(x)| > K$ olacak biçimde bir $M$ sayısı vardır. Grafiğin yatay asimptotu yoktur.
:::

::: proof
@prop:pdiv-fraction ile $f(x) = s(x) + \frac{r(x)}{q(x)}$ olur. Burada $s$ ve $r$, $p$ polinomunun $q$ ile bölümünden çıkan bölüm ve kalandır, $\frac rq$ ise basit cebirsel kesirdir. @prop:pdiv-proper-small ile, $|x| \ge M_0$ için $q(x) \ne 0$ ve $\left|\frac{r(x)}{q(x)}\right| \le \frac{C}{|x|}$ olacak biçimde pozitif $C$ ve $M_0$ sayıları vardır.

1. $m < n$ ise @prop:pdiv-quotient-degree ile $s = 0$ olur, yani $f(x) = \frac{r(x)}{q(x)}$. $\varepsilon > 0$ verilsin. $M_0$ ile $\frac{C}{\varepsilon}$ sayılarının büyüğüne $M$ diyelim. $|x| > M$ için $|f(x)| \le \frac{C}{|x|} < \frac{C}{C/\varepsilon} = \varepsilon$ elde ederiz. Bu iki uçta da geçerlidir.

2. $m = n$ ise $s$ polinomunun derecesi 0 ve baş katsayısı $\frac ab$'dir, yani $s$ sabit $\frac ab$ sayısıdır. O zaman $f(x) - \frac ab = \frac{r(x)}{q(x)}$ olur ve 1. maddedeki $M$ aynen işe yarar.

3. $m > n$ ise $s$ polinomunun derecesi $m - n \ge 1$ ve baş katsayısı $\frac ab$'dir. @lem:pgr-tail ile, $|x| \ge R$ için $|s(x)| \ge \frac12 \left|\frac ab\right| |x|^{m - n} \ge \frac12 \left|\frac ab\right| |x|$ olacak biçimde bir $R \ge 1$ vardır. $|x| \ge C$ için ayrıca $\frac{C}{|x|} \le 1$ olur. Bu yüzden, $|x|$ sayısı $R$, $M_0$ ve $C$ sayılarından büyük olduğunda,
$$ |f(x)| \ge |s(x)| - \left|\frac{r(x)}{q(x)}\right| \ge \tfrac12 \left|\tfrac ab\right| |x| - 1. $$
Bu, $|x| > \frac{2(K + 1)}{|a/b|}$ olduğunda $K$ sayısından büyüktür. $M$, bu dört sayının en büyüğü olsun.

$y = c$ doğrusu sağ uçta yatay asimptot olsaydı, $\varepsilon = 1$ alabilir ve yeterince büyük bütün $x$ değerleri için $|f(x)| < |c| + 1$ elde ederdik. Bu, $K = |c| + 1$ için yanlıştır. Sol uç da aynıdır.
:::

@fig:rfn-horizontal üç durumu gösteriyor.

::: figure fig:rfn-horizontal {fig=s17-rfn-horizontal width=1}
(a) $y = \frac{2x}{x^2 + 1}$: payın derecesi daha küçüktür ve grafik iki uçta da $x$ eksenine yaklaşır. (b) $y = \frac{2x^2}{x^2 + 1}$: dereceler eşittir ve grafik noktalı $y = 2$ doğrusuna yaklaşır. (c) $y = \frac{x^3}{x^2 + 1}$: payın derecesi daha büyüktür ve grafik her yatay şeridin dışına çıkar.
:::

::: example ex:rfn-horizontal-find (Dereceleri okumak)
(a) $\frac{3x^2 - 1}{2x^2 + x}$: dereceler eşit ve 2'dir, yani yatay asimptot $y = \frac32$'dir.

(b) $\frac{5x + 1}{x^3 - 2}$: dereceler 1 ve 3'tür, yani asimptot $y = 0$'dır.

(c) $\frac{x^2 + 1}{x - 3}$: dereceler 2 ve 1'dir, yani yatay asimptot yoktur. Kısım 4 bunun yerine eğik bir doğru bulur.

(d) $\frac{(1 - 2x)^2}{(x + 1)(3 - x)}$: çarpımları açmamız gerekmez. Baş terimler $(-2x)^2 = 4x^2$ ve $x \cdot (-x) = -x^2$'dir, yani asimptot $y = \frac{4}{-1} = -4$'tür.
:::

## Asimptotun yukarısında mı, altında mı

2\. maddede fark $f(x) - \frac ab = \frac{r(x)}{q(x)}$ olur. Farkın işareti, grafiğin asimptotun hangi yanında kaldığını; farkın kökleri ise grafiğin asimptotla nerede kesiştiğini söyler.

::: proposition prop:rfn-side (Asimptotun hangi yanında)
$f = \frac pq$ ve dereceler eşit olsun, ayrıca $c = \frac ab$ ve $\frac rq$ basit olmak üzere $f(x) = c + \frac{r(x)}{q(x)}$ olsun. O zaman $f$ fonksiyonunun grafiği $y = c$ doğrusuyla tam olarak tanım kümesindeki $r(x) = 0$ olan $x$ sayılarında kesişir. Grafik, $\frac{r(x)}{q(x)} > 0$ olan yerde doğrunun yukarısında, $\frac{r(x)}{q(x)} < 0$ olan yerde altındadır. $r \ne 0$ ise büyük $|x|$ için bu işaret, $r$ ve $q$ polinomlarının baş terimlerinin bölümünün işaretidir.
:::

::: proof
$f(x) = c$ eşitliği ancak ve ancak $\frac{r(x)}{q(x)} = 0$, yani $r(x) = 0$ ise sağlanır. $r$ polinomunun derecesi $k$, baş katsayısı $e$ olsun. @lem:pgr-tail ile, büyük $|x|$ için $r(x)$ ile $e x^k$ aynı işaretlidir, $q(x)$ ile $b x^n$ de aynı işaretlidir. Böylece $\frac{r(x)}{q(x)}$ ile $\frac{e x^k}{b x^n}$ aynı işaretlidir.
:::

::: example ex:rfn-cross (Asimptotunu kesen bir grafik)
$f(x) = \frac{2x^2 + x}{x^2 + 1}$ olsun. Dereceler eşittir ve $2x^2 + x = 2(x^2 + 1) + x - 2$ olur. Bu yüzden
$$ f(x) = 2 + \frac{x - 2}{x^2 + 1}. $$
$y = 2$ doğrusu yatay asimptottur. Grafik onunla $x = 2$ noktasında kesişir, orada $f(2) = \frac{10}{5} = 2$ olur. $x > 2$ için $\frac{x - 2}{x^2 + 1}$ farkı pozitiftir, yani grafik doğrunun yukarısındadır. $x < 2$ için fark negatiftir, yani grafik doğrunun altındadır ve en solda doğruya aşağıdan yaklaşır (@fig:rfn-cross).
:::

::: figure fig:rfn-cross {fig=s17-rfn-cross width=0.7}
$y = \frac{2x^2 + x}{x^2 + 1}$ grafiği ve noktalı yatay asimptotu $y = 2$. Grafik asimptotu $(2, 2)$ noktasında keser, 2'nin sağında asimptotun yukarısındadır; sağ uçta ona yukarıdan, sol uçta aşağıdan yaklaşır.
:::

::: pitfall pit:rfn-never-cross (Bir grafik asimptotunu kesebilir)
Asimptot bir çit değildir. Tanım yalnızca uzakta farkın küçülmesini ister, grafiğin orta kısmı hakkında bir şey söylemez. @ex:rfn-cross içinde grafik yatay asimptotunu $(2, 2)$ noktasında keser. Bir grafik $x = a$ düşey asimptotunu kesemez, ama bunun nedeni yalnızca $a$ sayısının tanım kümesinde olmamasıdır.
:::

::: check chk:rfn-horizontal
1. $\frac{4x - 3}{2x + 7}$, $\frac{x^2 - 1}{x^3 + x}$ ve $\frac{x^3}{1 - x^2}$ fonksiyonlarının yatay asimptotlarını bulun.
2. $\frac{x^2 + 3x}{x^2 + 1}$ fonksiyonunun grafiği yatay asimptotuyla nerede kesişir? Büyük pozitif $x$ için grafik asimptotun yukarısında mı, altında mı?
3. Hangi $t > 0$ değerleri için $c(t) = \frac{30t}{t + 20}$ derişimi litrede en az 29 gramdır?
:::
