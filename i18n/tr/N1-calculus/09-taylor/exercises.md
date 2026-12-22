---
title: Alıştırmalar
source: content/N1-calculus/09-taylor/exercises.md
source_hash: "aa021394"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tay-polynomial-practice {level=1}
Her fonksiyonun verilen noktadaki Taylor polinomu $T_3$'ü bulun.

1. $a = 1$ noktasında $x^4$.
2. $a = 1$ noktasında $1/x$.
3. $a = 4$ noktasında $\sqrt x$.
4. $a = 0$ noktasında $(1 + x)^{-2}$.
:::

::: exercise exr:tay-cbrt-bound {level=1}
1. $\sqrt[3]{1 + x}$ fonksiyonunun 0 noktasındaki $T_2$'sini bulun.
2. @cor:tay-bound ile $T_2(0.1)$ değerinin $\sqrt[3]{1.1}$ için bir yaklaşım olarak hatasını sınırlayın.
3. Sınırı gerçek hatayla karşılaştırın. Hesap makinesi $\sqrt[3]{1.1} = 1.0322801\ldots$ verir.
:::

::: exercise exr:tay-second-test-practice {level=1}
Her fonksiyonun kritik noktalarını bulun ve @thm:second-derivative-test ile hangilerinin yerel maksimum, hangilerinin yerel minimum olduğuna karar verin. Testin cevap vermediği yerleri söyleyin.

1. $x^4 - 4x^3 + 4x^2$.
2. $x^3 - 3x$.
3. $x^5$.
4. $x^4$.
:::

::: exercise exr:tay-o-practice {level=1}
$x \to 0$ iken hangi ifadelerin doğru olduğuna karar verin ve bir gerekçe gösterin.

1. $x^3 + x^4 = o(x^2)$.
2. $x^2 = O(x^3)$.
3. $x^2/(1 + x) = O(x^2)$.
4. $|x|^{3/2} = o(x)$.
5. $o(x^2) + o(x^3) = o(x^3)$.
:::

::: exercise exr:tay-sin-cubic {level=2 source=spivak2008}
Bölüm 16'daki $\sin$ türevlerini kullanın.

1. $|x| \le 0.5$ için $|\sin x - (x - x^3/6)| \le 0.5^5/120 < 2.7 \times 10^{-4}$ olduğunu ispatlayın.
2. Hesap makinesi $\sin 0.5 = 0.4794255\ldots$ verir. $0.5$ noktasındaki gerçek hatayı sınırla karşılaştırın.
3. Sınır neden 4. kuvveti değil de 5. kuvveti kullanıyor?
:::

::: exercise exr:tay-limits {level=2}
Limitleri Taylor polinomlarıyla ve @thm:taylor-peano ile hesaplayın. Bölüm 16'daki $\exp$, $\sin$ ve $\cos$ türevlerini kullanın.

1. $\displaystyle\lim_{x \to 0} \frac{\sin x - x}{x^3}$.
2. $\displaystyle\lim_{x \to 0} \frac{1 - \cos x}{x^2}$.
3. $\displaystyle\lim_{x \to 0} \frac{\exp(x) - 1 - x}{x^2}$.
4. $\displaystyle\lim_{x \to 0} \frac{\sqrt[3]{1 + x} - 1 - x/3}{x^2}$.
:::

::: exercise exr:tay-derivatives-from-series {level=2}
1. $f(x) = 1/(1 + x^2)$ olsun. @ex:tay-uniqueness ile $f^{(10)}(0)$ ve $f^{(11)}(0)$ değerlerini bulun.
2. $g(x) = x^2/(1 - x^3)$ olsun. @prop:taylor-uniqueness ile $g$'nin 0 noktasındaki Taylor polinomu $T_9$'u bulun ve $g^{(8)}(0)$ değerini bulun.
:::

::: exercise exr:tay-inequalities {level=2}
Bölüm 16'daki $\exp$, $\sin$ ve $\cos$ türevlerini kullanın. Eşitsizlikleri @thm:taylor-lagrange ile ispatlayın.

1. Bütün gerçek $x$ için $\exp(x) \ge 1 + x$ ve eşitlik yalnızca 0'da sağlanır.
2. Bütün gerçek $x$ için $\cos x \ge 1 - x^2/2$.
3. Bütün $x \ge 0$ için $\sin x \ge x - x^3/6$.
:::

::: exercise exr:tay-compute-e {level=2 compute=true}
İspatlanmış bir sınırla $e$ sayısını 50 ondalık basamağa kadar hesaplayan bir program yazın.

1. $s_n = \sum_{k=0}^{n} 1/k!$ toplamını, örneğin Python'un `fractions.Fraction` sınıfıyla, kesin bir kesir olarak hesaplayın.
2. $3/(n+1)! < 10^{-51}$ koşulunu sağlayan en küçük $n$'yi bulmak için @eq:tay-e-error eşitsizliğini kullanın.
3. $s_n$ ve $s_n + 3/(n+1)!$ sayılarının ondalık basamaklarını yazdırın ve iki sayının ortak olan ilk 50 ondalık basamağını $e$ için okuyun.
4. $3/(n+1)! < 10^{-50}$ sınırının, genel olarak 50. ondalık basamaktan emin olmak için neden yetmediğini açıklayın.
:::

::: exercise exr:tay-higher-test {level=3}
$n \ge 2$ olsun. $f$, $c$ noktasını içeren bir açık aralıkta $n - 1$ kez türevlenebilir olsun ve $f^{(n)}(c)$ var olsun. $f'(c) = f''(c) = \dots = f^{(n-1)}(c) = 0$ ve $f^{(n)}(c) \ne 0$ olsun.

1. $n$ çift ve $f^{(n)}(c) > 0$ ise $f$'nin $c$ noktasında kesin bir yerel minimumu olduğunu ispatlayın.
2. $n$ çift ve $f^{(n)}(c) < 0$ ise $f$'nin $c$ noktasında kesin bir yerel maksimumu olduğunu ispatlayın.
3. $n$ tek sayı ise $f$'nin $c$ noktasında yerel ekstremumu olmadığını ispatlayın.
4. Testi 0 noktasında $x^5 - x^4$ ve $x^3 + x^5$ fonksiyonlarına uygulayın.
:::

::: exercise exr:tay-e-irrational {level=3}
Bu, Fourier'nin verdiği ve $e$ sayısının irrasyonel olduğunu gösteren ispattır.

1. $s_n = \sum_{k=0}^{n} 1/k!$ olsun. Her $n$ için $n!\, s_n$ sayısının bir tam sayı olduğunu ispatlayın.
2. $0 < n!\,(e - s_n) < 3/(n + 1)$ olduğunu ispatlamak için @eq:tay-e-error eşitsizliğini kullanın.
3. $p, q \ge 1$ tam sayıları için $e = p/q$ olduğunu varsayın. Madde 2'yi $n = \max(q, 2)$ ile uygulayın ve bir çelişki elde edin.
:::

::: exercise exr:tay-log-series {level=3}
Bölüm 16'daki $\ln$ logaritmasını kullanın: $\ln 1 = 0$ ve $x > 0$ için $\ln'(x) = 1/x$. $(-1, \infty)$ üzerinde $f(x) = \ln(1 + x)$ olsun.

1. $k \ge 1$ için $f^{(k)}(x) = (-1)^{k-1} (k - 1)!\, (1 + x)^{-k}$ olduğunu ispatlayın ve 0 noktasındaki $T_n$'yi bulun.
2. $0 \le x \le 1$ için $n \to \infty$ iken $R_n(x) \to 0$ olduğunu ispatlamak için Lagrange biçimini kullanın. Buradan $\ln 2 = 1 - \tfrac12 + \tfrac13 - \tfrac14 + \cdots$ olduğunu çıkarın.
3. Lagrange biçiminin bu yöntemle $x = -0.9$ için $R_n(x) \to 0$ vermediğini gösterin.
4. $-1 < x < 0$ için $|R_n(x)| \le |x|^{n+1}/(1 + x)$ olduğunu ispatlamak için Cauchy biçimini kullanın ve böylece $R_n(x) \to 0$ olduğunu gösterin.
:::

::: exercise exr:tay-bump {level=3}
$x > 0$ için $g(x) = \exp(-1/x)$ ve $x \le 0$ için $g(x) = 0$ olsun. Bölüm 16'daki $\exp$ ile ilgili olguları kullanın.

1. $g$'nin $\mathbb{R}$ üzerinde pürüzsüz olduğunu ve her $k$ için $g^{(k)}(0) = 0$ olduğunu ispatlayın. @ex:tay-flat içindeki yolu izleyin.
2. $h(x) = g(x)\, g(1 - x)$ fonksiyonunun pürüzsüz olduğunu, $(0, 1)$ üzerinde pozitif ve $(0, 1)$ dışında 0 olduğunu ispatlayın.
3. $H(x) = g(x)/\big(g(x) + g(1 - x)\big)$ fonksiyonunun pürüzsüz olduğunu, $(-\infty, 0]$ üzerinde $H = 0$, $[1, \infty)$ üzerinde $H = 1$ ve $(0, 1)$ üzerinde $0 < H < 1$ olduğunu ispatlayın.
:::

::: exercise exr:tay-borel {level=4 source=borel1895}
$(a_k)_{k \ge 0}$ herhangi bir gerçek sayı dizisi olsun. Her $k$ için $f^{(k)}(0) = a_k$ olacak şekilde $\mathbb{R}$ üzerinde pürüzsüz bir $f$ fonksiyonu olduğunu ispatlayın. Bu, Borel'in 1895 tarihli teoremidir. $a_k = (k!)^2$ örneğindeki gibi, $f$'nin 0 noktasındaki Taylor serisi her $x \ne 0$ için ıraksak olabilir.
:::
