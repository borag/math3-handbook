---
title: Limitlerin cebiri
source: content/N1-calculus/05-continuity/03-cont-limit-algebra.md
source_hash: "33edcb37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okulda $\lim_{x \to 2} (x^2 + 3x)$ limiti, her parçanın limiti alınarak $4 + 6 = 10$ diye bulunur. Tanımdan sıfırdan yapılan bir ispat ise her yeni formül için yeni bir $\delta$ gerektirirdi. Bu kısımdaki kurallar bu işi bir kez yapar. Bunlar, Bölüm 2'deki dizi kurallarının (@thm:limit-algebra) dizisel ölçütle aktarılmış hâlidir.

::: proposition prop:cont-limit-algebra (Toplamların, çarpımların ve oranların limitleri)
$f$ ve $g$, $D$ üzerinde fonksiyonlar, $a$ @def:function-limit içindeki gibi olsun ve $\lim_{x \to a} f(x) = L$ ile $\lim_{x \to a} g(x) = M$ olsun. O zaman:

1. $\lim_{x \to a} \big(f(x) + g(x)\big) = L + M$ ve her $c$ sayısı için $\lim_{x \to a} c f(x) = cL$;
2. $\lim_{x \to a} f(x) g(x) = LM$;
3. $M \ne 0$ ise $\lim_{x \to a} f(x)/g(x) = L/M$. Burada $f/g$, $g(x) \ne 0$ olan $x \in D$ noktalarının kümesinde tanımlıdır.
:::

::: proof
$(x_n)$, $D$ içinde $x_n \ne a$ ve $x_n \to a$ olan bir dizi olsun. @thm:sequential-criterion gereğince $f(x_n) \to L$ ve $g(x_n) \to M$ olur. @thm:limit-algebra gereğince $f(x_n) + g(x_n) \to L + M$, $c f(x_n) \to cL$ ve $f(x_n) g(x_n) \to LM$ olur. Bu, böyle her dizi için geçerlidir, bu yüzden öbür yönde @thm:sequential-criterion madde 1 ve 2'yi verir.

Oranla ilgili madde 3 için önce oranın tanım kümesinin $a$ yakınında noktaları olduğunu kontrol edelim. $g$'nin limitinde $\varepsilon = |M|/2$ alalım: $0 < |x - a| < \delta_0$ olan $x \in D$ için $|g(x) - M| < |M|/2$ ve dolayısıyla $|g(x)| > |M|/2 > 0$ olacak şekilde bir $\delta_0 > 0$ vardır. Yani $D$'nin $a$ yakınındaki bütün noktalarında $g(x) \ne 0$ olur ve $a$, $f/g$ fonksiyonunun tanım kümesi için @def:function-limit koşulunu sağlar. Şimdi $(x_n)$ bu tanım kümesinde $x_n \ne a$ ve $x_n \to a$ olan bir dizi olsun. O zaman $g(x_n) \to M \ne 0$ olur ve @thm:limit-algebra, $f(x_n)/g(x_n) \to L/M$ sonucunu verir.
:::

::: lean prop:cont-limit-algebra
:::

Kurallar, @rem:cont-sequential-variants gereğince aynı ispatla tek yönlü limitlere ve sonsuzda limitlere de uygulanır. Sıkıştırma teoremi de aynı biçimde taşınır.

::: proposition prop:cont-squeeze (Fonksiyonlar için sıkıştırma teoremi)
$f$, $g$ ve $h$, $D$ üzerinde fonksiyonlar olsun ve $a$ yakınındaki, $x \ne a$ olan her $x \in D$ için $f(x) \le g(x) \le h(x)$ olsun. $\lim_{x \to a} f(x) = \lim_{x \to a} h(x) = L$ ise $\lim_{x \to a} g(x) = L$ olur.
:::

::: proof
$D$ içinde $x_n \ne a$ olan ve $a$'ya yakınsayan bir $(x_n)$ dizisi için büyük $n$ değerlerinde $x_n$ terimleri $a$ yakınındadır. Bu yüzden büyük $n$ için $f(x_n) \le g(x_n) \le h(x_n)$ olur. Dıştaki iki dizi de $L$'ye yakınsar ve @thm:squeeze, $g(x_n) \to L$ sonucunu verir. Sonra @thm:sequential-criterion, $g$'nin limitini verir.
:::

::: lean prop:cont-squeeze
:::

Aynı biçimde @prop:limit-preserves-le şunu verir: $a$ yakınındaki $x$ için $f(x) \le g(x)$ ise ve iki limit de varsa $\lim_{x \to a} f(x) \le \lim_{x \to a} g(x)$ olur.

::: example ex:cont-limit-algebra (Kurallarla limitler)
1. Bir polinom. $\lim_{x \to a} x = a$ (bunun için $\delta = \varepsilon$ alın) ve $\lim_{x \to a} c = c$ eşitliklerinden çarpım kuralı $\lim_{x \to a} x^2 = a^2$ sonucunu, ardından tümevarımla her $k$ için $\lim_{x \to a} x^k = a^k$ sonucunu verir. Sonra toplam kuralı her $p$ polinomu için $\lim_{x \to a} p(x) = p(a)$ sonucunu verir. Örneğin $\lim_{x \to 2} (x^2 + 3x) = 10$.
2. $0/0$ belirsizliği olan bir oran. $\lim_{x \to 2} \dfrac{x^3 - 8}{x - 2}$ için bölüm kuralı uygulanamaz, çünkü payda 0'a yakınsar. $x \ne 2$ için sadeleştirebiliriz: $\dfrac{x^3 - 8}{x - 2} = x^2 + 2x + 4$ ve bu polinomun limiti $4 + 4 + 4 = 12$'dir. Sadeleştirilmiş biçim, $x \ne 2$ olan bütün noktalarda aynı değerleri alır, bu yüzden limiti de aynıdır.
3. $0/0$ belirsizliği olan bir kök. $x > -1$, $x \ne 0$ için pay ve paydayı $\sqrt{1 + x} + 1$ ile çarpın:
$$ \frac{\sqrt{1 + x} - 1}{x} = \frac{(1 + x) - 1}{x\left(\sqrt{1 + x} + 1\right)} = \frac{1}{\sqrt{1 + x} + 1} . $$
$x \to 0$ iken $\sqrt{1 + x} \to 1$ olduğunu bildiğimizde (aşağıdaki @ex:cont-sqrt) son biçim $\tfrac12$'e yakınsar.
4. Sonsuzda bir limit. $x \ne 0$ için
$$ \frac{3x^2 + x}{x^2 + 5} = \frac{3 + 1/x}{1 + 5/x^2} , $$
ve $x \to \infty$ iken $1/x \to 0$ olur. Kurallar $3/1 = 3$ limitini verir.
5. Bir sıkıştırma. @ex:cont-sequential-no-limit içindeki $D$ Dirichlet fonksiyonu alınırsa $x D(x)$ fonksiyonunun değeri rasyonel $x$'te $x$, irrasyonel $x$'te 0'dır. $-|x| \le x D(x) \le |x|$ olduğundan ve $x \to 0$ iken $|x| \to 0$ olduğundan @prop:cont-squeeze, $\lim_{x \to 0} x D(x) = 0$ sonucunu verir. Oysa $D$'nin kendisinin 0'da limiti yoktur.
:::

Bilgisayar 3. örneğe başka bir açıdan bakar. `float64` aritmetiğinde $(\sqrt{1 + x} - 1)/x$ formülü $x = 10^{-6}$ için $0.49999987\dots$ verir, ama $x = 10^{-12}$ için $0.50004\dots$ ve $x = 10^{-16}$ için 0 verir. Nedeni sadeleşmedir: $\sqrt{1 + x}$ ve 1 sayıları hemen hemen bütün basamaklarında aynıdır ve çıkarma işlemi geriye yalnızca yuvarlama hatalarını bırakır. $1/(\sqrt{1 + x} + 1)$ biçiminde çıkarma yoktur ve tam duyarlıkla $0.5$ verir. Limit kesin sayılar hakkında bir önermedir; @exr:cont-cancellation bunu daha ayrıntılı inceler.

::: pitfall pit:cont-limit-rules-need-limits
Kurallar parçaların limitlerinin var olmasını gerektirir, bölüm kuralı ayrıca $M \ne 0$ gerektirir. Parçaların limiti yokken toplamın limiti var olabilir: @ex:cont-no-limit içindeki $H$ ile, ne $H(x)$'in ne de $1 - H(x)$'in 0'da limiti vardır, ama toplamları 1'dir. Bu yüzden “$f + g$'nin limiti var” önermesinden $f$ ve $g$ hakkında hiçbir sonuç çıkaramayız. Payı ve paydası birlikte 0'a yakınsayan bir oranın limiti herhangi bir sayı olabilir ya da hiç olmayabilir: 0'da $x/x$, $x^2/x$ ve $x/x^2$ ifadelerini karşılaştırın.
:::

::: check chk:cont-limit-algebra
1. $\lim_{x \to -1} \dfrac{x^2 + 3x + 2}{x + 1}$ ve $\lim_{x \to 3} \dfrac{x^2 + 1}{x - 1}$ limitlerini bulun.
2. $\lim_{x \to \infty} \dfrac{2x^3 - x}{5x^3 + 4x^2}$ ve $\lim_{x \to -\infty} \dfrac{x + 1}{x^2 + 1}$ limitlerini bulun.
3. 0'da limiti olmayan ama $f(x) g(x)$ çarpımının 0'da limiti olan $f$ ve $g$ fonksiyonları verin.
:::
