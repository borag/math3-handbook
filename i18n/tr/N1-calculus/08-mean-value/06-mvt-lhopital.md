---
title: L'Hôpital kuralı
source: content/N1-calculus/08-mean-value/06-mvt-lhopital.md
source_hash: "d5514cd6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5'te $\lim_{x \to 0} \big(\sqrt{1 + x} - 1\big)/x = \tfrac12$ gibi limitler cebirle hesaplandı: $\sqrt{1 + x} + 1$ ile çarpın. Pay ve payda birlikte 0'a yakınsarken limit, bunların ne kadar hızlı yakınsadığına bağlıdır ve türevler bu hızı ölçer. 0'ın yakınında pay yaklaşık $\tfrac12 x$, payda ise $x$'tir, bu yüzden oran yaklaşık $\tfrac12$'dir. Cauchy ortalama değer teoremi bunu kesin hâle getirir.

::: theorem thm:lhopital (L'Hôpital kuralı)
$f$ ve $g$, $(a, b)$ üzerinde türevlenebilir olsun ve her $x \in (a, b)$ için $g'(x) \ne 0$ olsun. $x \to a^+$ iken $f(x) \to 0$ ve $g(x) \to 0$ olsun ve ayrıca şu koşul sağlansın:
$$ \frac{f'(x)}{g'(x)} \to L \quad \text{şu durumda: } x \to a^+ . $$
O zaman $x \in (a, b)$ için $g(x) \ne 0$ olur ve $x \to a^+$ iken $f(x)/g(x) \to L$ olur. Aynısı $x \to b^-$ için, bir iç noktadaki iki yönlü limitler için ve $L = \infty$ ya da $L = -\infty$ için de geçerlidir.
:::

::: proof
$f(a) = g(a) = 0$ alın. O zaman her $x \in (a, b)$ için $f$ ve $g$, $[a, x]$ üzerinde sürekli ve $(a, x)$ üzerinde türevlenebilirdir, orada $g' \ne 0$ olur. @thm:cauchy-mean-value gereğince $g(x) = g(x) - g(a) \ne 0$ olur ve öyle bir $c_x \in (a, x)$ vardır ki
$$ \frac{f(x)}{g(x)} = \frac{f(x) - f(a)}{g(x) - g(a)} = \frac{f'(c_x)}{g'(c_x)} . $$
$\varepsilon > 0$ olsun ve $a < t < a + \delta$ için $|f'(t)/g'(t) - L| < \varepsilon$ olacak biçimde bir $\delta > 0$ alın. $a < x < a + \delta$ için $c_x$ noktası $(a, a + \delta)$ içinde yer alır, bu yüzden $|f(x)/g(x) - L| < \varepsilon$ olur. $x \to b^-$ için ispat $[x, b]$ ile aynıdır ve iki yönlü bir limit, iki tek yönlü limittir (@prop:cont-two-sides). $L = \infty$ için $\varepsilon$ koşulunu $f'(t)/g'(t) > M$ ile değiştirin.
:::

::: lean thm:lhopital
:::

@fig:mvt-lhopital, kuralı 0'ın yakınında $f(x) = \sqrt{1 + x} - 1$ ve $g(x) = x$ için gösterir.

::: figure fig:mvt-lhopital {fig=n1-lhopital width=1}
(a) 0'ın yakınında $f(x) = \sqrt{1 + x} - 1$ ve $g(x) = x$ fonksiyonları. İkisi de 0'a yakınsar ve 0'ın yakınında $f$ grafiği, kesikli çizilen $\tfrac12 x$ doğrusuna yakındır. (b) 0'da değeri olmayan $f(x)/g(x)$ oranı ve renkli çizilen $f'(x)/g'(x) = 1/\big(2\sqrt{1 + x}\big)$ türevlerin oranı. İkisi de $x \to 0$ iken $\tfrac12$'ye yakınsar.
:::

::: example ex:mvt-lhopital (L'Hôpital kuralıyla limitler)
1. $\displaystyle\lim_{x \to 1} \frac{x^5 - 1}{x^3 - 1} = \lim_{x \to 1} \frac{5x^4}{3x^2} = \frac53$. Kural, 1'in yakınında 0'ı içermeyen aralıklarda uygulanır, orada $g'(x) = 3x^2 \ne 0$ olur.
2. $\displaystyle\lim_{x \to 0} \frac{\sqrt{1 + x} - 1 - x/2}{x^2}$ için kural $\dfrac{\frac12 (1 + x)^{-1/2} - \frac12}{2x}$ oranını verir, bu da yine $0/0$ biçimindedir. Kuralı ona bir kez daha uygulayın: türevlerin oranı $-\tfrac14 (1 + x)^{-3/2} / 2$ olur ve bu $-\tfrac18$'e yakınsar. Yani ikinci oran $-\tfrac18$'e yakınsar ve kurala göre birinci oran da $-\tfrac18$'e yakınsar.
3. Bölüm 16'daki $\sin' = \cos$ ve $\cos' = -\sin$ türevleriyle ve aynı bölümdeki $\sin x / x \to 1$ limitiyle, $\displaystyle\lim_{x \to 0} \frac{1 - \cos x}{x^2} = \lim_{x \to 0} \frac{\sin x}{2x} = \frac12$ bulunur.
:::

İkinci örnekte kural iki kez kullanıldı. Her adımda kuralın varsayımları sağlanmalıdır: iki fonksiyon da 0'a yakınsar ve paydanın türevi noktanın yakınında 0 değildir. Kural bu durumda geriye doğru işler: son oranın limiti, bir öncekinin limitini verir.

Kuralın başka biçimleri de vardır. $x \to \infty$ için küçük $t > 0$ değerlerinde $F(t) = f(1/t)$ ve $G(t) = g(1/t)$ alın. @thm:chain-rule gereğince $F'(t)/G'(t) = f'(1/t)/g'(1/t)$ olur, bu yüzden $F$ ve $G$ için $0^+$ noktasındaki kural, $f$ ve $g$ için $\infty$ noktasındaki kuralı verir. Kural, $f(x), g(x) \to 0$ yerine $|g(x)| \to \infty$ olduğunda da geçerlidir. İspat fikri aynıdır ama daha fazla özen ister. @exr:mvt-lhopital-infinity bu biçimi ispatlar. Bununla ve Bölüm 16'daki türevlerle, her $r > 0$ için $x \to \infty$ iken $\ln x / x^{r} \to 0$ olduğu bulunur.

::: pitfall pit:mvt-lhopital-hypotheses
Kural $0/0$ (ya da $\infty/\infty$) biçimini ister. $\lim_{x \to 1} (x^2 + 1)/(x + 1)$ için türevlerin oranı $2x/1 \to 2$ olur, ama limit süreklilikten dolayı $2/2 = 1$'dir. Ayrıca $f'/g'$ oranının limiti yoksa kural hiçbir bilgi vermez. $f(x) = x^2 \sin(1/x)$ ve $g(x) = x$ için $f(x)/g(x) = x \sin(1/x)$ oranı 0'a yakınsar, ama $f'(x)/g'(x) = 2x \sin(1/x) - \cos(1/x)$ oranının 0'da limiti yoktur (Bölüm 16).
:::

::: check chk:mvt-lhopital
1. $\lim_{x \to 0} \big((1 + x)^{1/3} - 1\big)/x$ limitini hesaplayın.
2. $\lim_{x \to 2} (x^4 - 16)/(x^3 - 8)$ limitini hesaplayın.
3. $\lim_{x \to 0} \big((1 + x)^{1/2} - 1 - x/2 + x^2/8\big)/x^3$ limitini kuralı üç kez uygulayarak hesaplayın.
:::
