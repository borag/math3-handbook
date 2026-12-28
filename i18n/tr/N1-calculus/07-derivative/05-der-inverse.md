---
title: Ters fonksiyonun türevi
source: content/N1-calculus/07-derivative/05-der-inverse.md
source_hash: "75dae06e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ters fonksiyonun grafiği, fonksiyonun grafiğinin $y = x$ doğrusuna göre yansımasıdır. Yansıma iki koordinatın yerini değiştirir, bu yüzden her kesenin düşey değişimi ile yatay değişiminin de yerini değiştirir. Eğimi $m \ne 0$ olan bir kesen, eğimi $1/m$ olan bir kesene dönüşür ve aynısı teğetler için de geçerlidir. @fig:der-inverse-derivative bunu $x^2$ ve $\sqrt x$ için gösteriyor.

::: figure fig:der-inverse-derivative {fig=n1-inverse-derivative width=0.7}
$f(x) = x^2$ fonksiyonunun $[0, 2]$ üzerindeki grafiği ve tersi $\sqrt x$ fonksiyonunun $[0, 4]$ üzerindeki grafiği; noktalı $y = x$ doğrusuna göre birbirinin yansımasıdır. $f$ fonksiyonunun $(1.5, 2.25)$ noktasındaki teğetinin eğimi 3'tür. Yansıması, $\sqrt x$ fonksiyonunun $(2.25, 1.5)$ noktasındaki teğetidir ve eğimi $\tfrac13$'tür.
:::

::: theorem thm:inverse-derivative (Ters fonksiyonun türevi)
$f$, açık bir $I$ aralığında sürekli ve kesin monoton olsun ve $g : f(I) \to I$ onun ters fonksiyonu olsun. $f$, $a \in I$ noktasında türevlenebilir olsun ve $f'(a) \ne 0$ olsun. O zaman $g$, $b = f(a)$ noktasında türevlenebilirdir ve şu eşitlik sağlanır:
$$ g'(b) = \frac{1}{f'(a)} = \frac{1}{f'(g(b))} . $$
:::

::: proof
$f$ artan olsun; azalan bir $f$ için ispat aynıdır. @thm:continuous-inverse gereğince $J = f(I)$ bir aralıktır ve $g$, $J$ üzerinde süreklidir. $J$ aralığının en büyük elemanı yoktur: $f(x)$ en büyük eleman olsaydı, açık $I$ aralığındaki bir $x' > x$ noktası $f(x') > f(x)$ verirdi. Aynı şekilde $J$ aralığının en küçük elemanı da yoktur, dolayısıyla $J$ açık bir aralıktır ve $g$, $b$ yakınında tanımlıdır.

$a + h \in I$ olacak biçimdeki $h \ne 0$ için $Q(h) = \big(f(a + h) - f(a)\big)/h$ olsun; böylece $h \to 0$ iken $Q(h) \to f'(a)$ olur. $k_n \ne 0$, $b + k_n \in J$ ve $k_n \to 0$ olan bir $(k_n)$ dizisi alın. $h_n = g(b + k_n) - a$ olsun. $g$ birebir ve $g(b) = a$ olduğu için $h_n \ne 0$ olur; $g$, $b$ noktasında sürekli olduğu için $h_n \to 0$ olur. Ayrıca $f(a + h_n) = b + k_n$ olduğundan
$$ \frac{g(b + k_n) - g(b)}{k_n} = \frac{h_n}{f(a + h_n) - f(a)} = \frac{1}{Q(h_n)} . $$
@thm:sequential-criterion gereğince $Q(h_n) \to f'(a)$ olur ve $f'(a) \ne 0$ olduğundan limit kuralları $1/Q(h_n) \to 1/f'(a)$ verir. Bu, böyle her $(k_n)$ dizisi için geçerlidir; bu yüzden @thm:sequential-criterion, $g'(b) = 1/f'(a)$ sonucunu verir.
:::

::: lean thm:inverse-derivative
:::

$f'(a) \ne 0$ koşulu gereklidir. $x^3$ fonksiyonu $\mathbb{R}$ üzerinde sürekli ve kesin artandır ve 0 noktasındaki türevi 0'dır. Tersi $\sqrt[3]{x}$ fonksiyonunun 0 noktasında düşey bir teğeti vardır ve orada türevi yoktur (@sec:der-continuity). Yansımada yatay bir teğet düşey bir teğete dönüşür.

::: example ex:der-roots (Kökler)
$n \ge 2$ olsun. $f(x) = x^n$ fonksiyonu $(0, \infty)$ açık aralığında sürekli ve kesin artandır ve tersi $(0, \infty)$ üzerinde $g(y) = \sqrt[n]{y}$ fonksiyonudur. $a > 0$ için $f'(a) = n a^{n - 1} > 0$ olur. $a = \sqrt[n]{b}$ alınırsa teorem şunu verir:
$$ \big(\sqrt[n]{b}\big)' = \frac{1}{n \big(\sqrt[n]{b}\big)^{n - 1}} = \frac1n \, b^{\frac1n - 1} \quad \text{şu değerler için: } b > 0 , $$
burada $b^{1/n - 1} = \sqrt[n]{b} / b$ olur. $n = 2$ için bu, @ex:der-from-definition içindeki gibi $1/(2\sqrt b)$ eder. $n$ tek sayı ise aynı formül $b < 0$ için de geçerlidir ve $b = 0$ noktasında türev yoktur.
:::

$x > 0$ ve $p$ ile $q \ge 1$ tam sayıları için $x^{p/q} = \big(\sqrt[q]{x}\big)^p$ olsun. Kuvvetler için kurallar, bu sayının yalnızca $p/q$ kesrine bağlı olduğunu ve kesri nasıl yazdığımıza bağlı olmadığını gösterir; böylece her rasyonel $r$ için $x^r$ tanımlı olur.

::: corollary cor:der-rational-power (Rasyonel kuvvetler)
Her rasyonel $r$ sayısı için $x^r$ fonksiyonu $(0, \infty)$ üzerinde türevlenebilirdir ve $(x^r)' = r x^{r - 1}$ olur.
:::

::: proof
$r = p/q$ yazın; $p$ ve $q \ge 1$ tam sayıdır. $p \ge 1$ için $f(u) = u^p$ ve $u = \sqrt[q]{x}$ ile zincir kuralı şunu verir:
$$ (x^{p/q})' = p \big(\sqrt[q]{x}\big)^{p - 1} \cdot \frac1q \, x^{\frac1q - 1} = \frac pq \, x^{\frac{p - 1}{q} + \frac1q - 1} = \frac pq \, x^{\frac pq - 1} . $$
$p = 0$ için iki taraf da 0'dır. $p < 0$ için $1/x^{-r}$ ifadesine bölüm kuralını uygulamak $-(-r)x^{-r - 1}/x^{-2r} = r x^{r - 1}$ verir.
:::

::: lean cor:der-rational-power
:::

Böylece $(x^r)' = r x^{r - 1}$ kuvvet kuralı, $(0, \infty)$ üzerinde her rasyonel $r$ için geçerlidir. Bölüm 16, her gerçek $r$ için $x^r$ ifadesini tanımlar ve aynı kuralı ispatlar.

::: example ex:der-inverse (Formülü olmayan tersler)
1. $f(x) = x^3 + x$ fonksiyonu $\mathbb{R}$ üzerinde kesin artandır ve tersi $g$ için basit bir formül yoktur. Yine de $f(1) = 2$ ve $f'(1) = 3 + 1 = 4$ olduğundan $g'(2) = \tfrac14$ olur.
2. $\exp' = \exp$ eşitliğini sağlayan ve Bölüm 16'dan gelen $\exp$ ile: tersi $\ln$ için $y > 0$ olduğunda $\ln'(y) = 1/\exp(\ln y) = 1/y$ olur.
3. $(-\pi/2, \pi/2)$ üzerinde $\tan' = 1 + \tan^2$ eşitliğini sağlayan ve Bölüm 16'dan gelen $\tan$ ile: tersi $\arctan$ için her $y$ değeri için $\arctan'(y) = 1/(1 + y^2)$ olur.
:::

::: pitfall pit:der-inverse-point
$g'(b) = 1/f'(g(b))$ eşitliğinde $f$ fonksiyonunun türevi $b$ noktasında değil, $a = g(b)$ noktasında alınır. @ex:der-inverse (1) içinde $g'(2) = 1/f'(1) = \tfrac14$ olur ve $1/f'(2) = \tfrac1{13}$ yanlıştır. $g$ grafiğinin $(2, 1)$ noktası, $f$ grafiğinin $(1, 2)$ noktasının yansımasıdır.
:::

::: check chk:der-inverse
1. $f(x) = x^5 + 2x - 1$ ve $g = f^{-1}$ olsun. $g'(2)$ değerini hesaplayın.
2. $(0, \infty)$ üzerinde $x^{2/3}$ fonksiyonunun ve $\mathbb{R}$ üzerinde $\sqrt[3]{x^2 + 1}$ fonksiyonunun türevini alın.
3. @thm:inverse-derivative neden $(-1, 1)$ üzerinde $f(x) = x^2$ için uygulanamaz?
:::
