---
title: İntegralin kullanımları
source: content/N3-real-analysis/12-bounded-variation/06-bv-uses.md
source_hash: "f073ae84"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım Riemann-Stieltjes integralini üç biçimde kullanır. Rastgele bir niceliğin ortalamasını, dağılımı ne olursa olsun, tek bir integral olarak yazar. Toplamları kısmi integrasyonla integrallere çevirir. Ayrıca salınan integralleri sınırlayan ikinci bir ortalama değer teoremini ispatlar.

## Rastgele niceliklerin ortalamaları

Olasılıkta, rastgele bir $X$ niceliğinin dağılım fonksiyonu $F(x) = \Pr(X \le x)$ ile verilir. $F$ fonksiyonu artandır, sağdan süreklidir ve $\Pr(X = x) > 0$ olan her $x$ noktasında $\Pr(X = x)$ kadar sıçrar. $X$'in değerlerini $[a, b]$ aralığından aldığını varsayın ve $a' < a$ seçin. Böylece $F(a') = 0$ olur ve $a$ noktasındaki bir sıçrama aralığın içinde kalır. $g$ sürekli olmak üzere, $g(X)$ fonksiyonunun ortalaması şudur:
$$ \mathrm{E}\, g(X) = \int_{a'}^{b} g(x) \, dF(x) , $$ {#eq:bv-mean}
$\sum g(t_i) \Delta F_i$ toplamı, $t_i$ civarındaki bir değere, $X$'in o parçaya düşme olasılığı $\Pr(x_{i-1} < X \le x_i)$ ağırlığını verir. Bir ortalamanın anlamı da budur.

Olasılık kitaplarındaki iki durum, @sec:bv-stieltjes içindeki iki durumdur. $X$, $y_1, \dots, y_k$ değerlerini $q_1, \dots, q_k$ olasılıklarıyla alıyorsa $F$ bir basamak fonksiyonudur ve @prop:bv-step-integrator ile $\mathrm{E}\, g(X) = \sum_j g(y_j) q_j$ bulunur. $F$ fonksiyonunun sürekli bir türevi $\rho$ varsa, ki bu $X$'in yoğunluğudur, @prop:bv-smooth-integrator ile $\mathrm{E}\, g(X) = \int g(x) \rho(x) \, dx$ bulunur. Tek bir integral her iki durumu ve aralarındaki karışımları kapsar.

::: example ex:bv-mixed-distribution (Karışık bir dağılım)
Hilesiz bir madenî para atın. Tura gelirse $X = 0$ olsun. Yazı gelirse $X$, $[0, 1]$ aralığından düzgün yoğunlukla rastgele seçilen bir nokta olsun. O zaman $x < 0$ için $F(x) = 0$, $0 \le x < 1$ için $F(x) = \frac12 (1 + x)$ ve $x \ge 1$ için $F(x) = 1$ olur (@fig:bv-distribution). $[-1, 1]$ üzerinde $F$ integratörü, $\frac12 \mathbb{1}_{[0, 1]}$ basamak fonksiyonu ile $\frac12 \max(0, x)$ fonksiyonunun toplamıdır. Bu ikinci fonksiyon $0$ noktasında pürüzsüz değildir. Bu yüzden aralığı orada @prop:bv-rs-additive ile böleriz. Basamak kısmıyla birlikte şunları buluruz:
$$ \mathrm{E}\, X = \int_{-1}^{1} x \, dF = 0 \cdot \tfrac12 + \int_0^1 x \cdot \tfrac12 \, dx = \tfrac14 , \qquad \mathrm{E}\, X^2 = \int_0^1 x^2 \cdot \tfrac12 \, dx = \tfrac16 . $$
:::

::: figure fig:bv-distribution {fig=n3-bv-distribution width=0.7}
@ex:bv-mixed-distribution örneğindeki $F$ dağılım fonksiyonu. Tura olasılığı olan $\frac12$ kadar $0$ noktasında sıçrar, sonra $\frac12$ eğimiyle yükselerek $x = 1$ noktasında $1$ olur. Dolu nokta, $F$'nin sağdan sürekli olduğunu gösterir.
:::

@alg:bv-rs-sum içindeki `stieltjes` programı, $[-1, 2]$ üzerinde $30000$ eşit parçayla $\mathrm{E}\, X$ ve $\mathrm{E}\, X^2$ için toplamları hesaplar. Sol etiketlerle, orta nokta etiketleriyle ve sağ etiketlerle bulunan toplamlar $\frac14$ ve $\frac16$ değerlerine $10^{-4}$ uzaklıktan daha yakındır (@exr:bv-compute).

## Kısmi toplama

Abel'in kısmi toplama formülü, basamak integratörlü kısmi integrasyondur.

::: proposition prop:bv-abel-summation (Abel toplama formülü)
$a_1, a_2, \dots$ gerçek sayılar olsun, $A(x) = \sum_{n \le x} a_n$ olsun ve $f$ fonksiyonunun $[1, N]$ üzerinde sürekli bir türevi bulunsun. O zaman şu eşitlik geçerlidir:
$$ \sum_{n = 1}^{N} a_n f(n) = A(N) f(N) - \int_1^N A(x) f'(x) \, dx . $$ {#eq:bv-abel}
:::

::: proof
$A$ fonksiyonu $[1, N]$ üzerinde, her $n \ge 2$ tam sayısında $a_n$ kadar sıçrayan bir basamak fonksiyonudur. @prop:bv-step-integrator gereğince $\int_1^N f \, dA = \sum_{n = 2}^{N} a_n f(n)$ olur, çünkü $A(1^-) = A(1)$ kuralı $1$ noktasındaki sıçramayı dışarıda bırakır. @thm:bv-parts ve $A(1) = a_1$ eşitliği şunu verir:
$$ \sum_{n = 2}^{N} a_n f(n) = A(N) f(N) - a_1 f(1) - \int_1^N A \, df . $$
$A$ basamak fonksiyonu Riemann integrallenebilirdir, bu yüzden @prop:bv-smooth-integrator gereğince $\int_1^N A \, df = \int_1^N A f' \, dx$ olur. Her iki yana $a_1 f(1)$ ekleyin.
:::

::: lean prop:bv-abel-summation
:::

::: example ex:bv-harmonic (Harmonik sayılar)
$a_n = 1$ ve $f(x) = 1/x$ alın. O zaman $A(x) = \lfloor x \rfloor$ olur ve $\{x\} = x - \lfloor x \rfloor$ yazılırsa @eq:bv-abel formülü şunu verir:
$$ H_N = \sum_{n = 1}^{N} \frac1n = 1 + \int_1^N \frac{\lfloor x \rfloor}{x^2} \, dx = 1 + \ln N - \int_1^N \frac{\{x\}}{x^2} \, dx . $$
$0 \le \{x\}/x^2 \le 1/x^2$ olduğundan son integral $N \to \infty$ iken artarak bir limite yakınsar ve $N$'den sonraki kuyruk en çok $\int_N^\infty x^{-2} \, dx = 1/N$ olur. Böylece şu eşitsizlik elde edilir:
$$ 0 \le H_N - \ln N - \gamma \le \frac1N , \qquad \gamma = 1 - \int_1^\infty \frac{\{x\}}{x^2} \, dx . $$
Bu, @cor:euler-constant içindeki Euler sabitidir, şimdi bir formül ve bir hata sınırıyla birlikte. Sayılar $H_{10} - \ln 10 = 0.6264$ ve $\gamma = 0.5772$ verir. Aradaki $0.0492$ farkı $\frac1{10}$'un altındadır.
:::

## İkinci ortalama değer teoremi

N1, sürekli $f$ ve $g \ge 0$ için $\int_a^b f g = f(\xi) \int_a^b g$ eşitliğini ispatladı (@prop:ri-weighted-mean-value). İkinci ortalama değer teoremi $g$ üzerindeki işaret koşulunu kaldırır ve bunun yerine $f$'nin monoton olmasını ister.

::: proposition prop:bv-second-mean-value (İkinci ortalama değer teoremi)
$f$ fonksiyonu $[a, b]$ üzerinde monoton olsun ve $g$ sürekli olsun. O zaman şu eşitliği sağlayan bir $\xi \in [a, b]$ vardır:
$$ \int_a^b f g \, dx = f(a) \int_a^\xi g \, dx + f(b) \int_\xi^b g \, dx . $$ {#eq:bv-second-mean-value}
:::

::: proof
Önce $f$ artan olsun ve $G(x) = \int_a^x g$ olsun. $G$'nin sürekli türevi $g$'dir (@cor:ftc-continuous). $f$ fonksiyonu @thm:monotone-integrable gereğince integrallenebilirdir. Bu yüzden @prop:bv-smooth-integrator ve @thm:bv-parts şunu verir:
$$ \int_a^b f g \, dx = \int_a^b f \, dG = f(b) G(b) - \int_a^b G \, df . $$
@prop:bv-rs-bound içindeki 3. madde gereğince $\int_a^b G \, df = G(\xi) (f(b) - f(a))$ olacak şekilde bir $\xi$ vardır. O zaman sağ taraf $f(a) G(\xi) + f(b) (G(b) - G(\xi))$ olur ve bu @eq:bv-second-mean-value eşitliğidir. $f$ azalan ise bunu $-f$ için uygulayın ve $-1$ ile çarpın.
:::

Örneğin $1 \le a < b$ olsun. $1/x$ fonksiyonu azalandır ve $\sin$ fonksiyonunun bir aralık üzerindeki her integrali $[-2, 2]$ içinde kalır. Bu yüzden şu eşitsizlik geçerlidir:
$$ \Big| \int_a^b \frac{\sin x}{x} \, dx \Big| = \Big| \frac1a \int_a^\xi \sin x \, dx + \frac1b \int_\xi^b \sin x \, dx \Big| \le \frac{2}{a} + \frac{2}{b} \le \frac{4}{a} . $$
Bu sınır $a \to \infty$ iken $0$'a yakınsar. Bu nedenle $\int_1^\infty |\sin(x)|/x \, dx$ ıraksak olduğu hâlde, $\int_1^\infty \sin(x)/x \, dx$ has olmayan integrali Cauchy ölçütüyle yakınsar.

::: check chk:bv-uses
1. Bir zar eşit olasılıklarla $1, \dots, 6$ değerlerini gösteriyor. Dağılım fonksiyonu $F$'yi yazın ve $\int_0^6 x \, dF$ değerini hesaplayın.
2. $a_n = (-1)^{n+1}$ ile @eq:bv-abel formülünü kullanarak, $\sum_{n = 1}^{N} (-1)^{n+1}/n$ toplamının $\int_1^N A(x)/x^2 \, dx$ integralinden en çok $1/N$ kadar farklı olduğunu gösterin. Burada $A(x)$, $1$ ya da $0$'dır.
3. @eq:bv-second-mean-value eşitliğini $[0, 1]$ üzerinde $f(x) = x$ ve $g = 1$ için kontrol edin ve $\xi$'yi bulun.
:::
