---
title: Taylor polinomları
source: content/N1-calculus/09-taylor/01-tay-polynomial.md
source_hash: "9c167899"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$t(x) = f(a) + f'(a)(x - a)$ teğet doğrusu, $a$ noktasında $f$ ile aynı değere ve aynı türeve sahip, derecesi en çok 1 olan polinomdur. Derecesi $n$ olan bir polinomun $n + 1$ katsayısı vardır, bu yüzden $a$ noktasında $f$'nin değeri ve ilk $n$ türeviyle eşleşebilir. Katsayılar, $x - a$'nın kuvvetleriyle yazılınca kısa bir biçim alır.

::: lemma lem:tay-coefficients (Türevlerden katsayılar)
$p(x) = \sum_{k=0}^{n} c_k (x - a)^k$ olsun. O zaman $0 \le k \le n$ için $p^{(k)}(a) = k!\, c_k$ olur ve $k > n$ için $p^{(k)} = 0$ olur.
:::

::: proof
@prop:power-rule ve zincir kuralı gereğince, $(x - a)^j$ ifadesinin $k$. mertebeden türevi, $k \le j$ için $j(j - 1) \cdots (j - k + 1)(x - a)^{j - k}$ olur ve $k > j$ için 0 olur. $x = a$ noktasında bu türev, $k = j$ olmadıkça 0'dır ve $k = j$ için $k!$ olur. Böylece $p^{(k)}(a)$ değerine yalnızca $j = k$ olan terim katkı verir ve bu terim $k!\, c_k$ olur.
:::

::: lean lem:tay-coefficients
:::

Demek ki $c_k = p^{(k)}(a)/k!$ olur ve derecesi en çok $n$ olan bir polinom, bir noktadaki değeri ve ilk $n$ türeviyle belirlenir. Bu, istediğimiz polinomu verir.

::: definition def:taylor-polynomial (Taylor polinomu)
$f$ fonksiyonunun $a$ noktasında $n$. mertebeye kadar türevleri olsun. $f$'nin $a$ noktasındaki $n$. dereceden **Taylor polinomu** (Taylor polynomial) şudur:
$$ T_n(x) = \sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!} (x - a)^k = f(a) + f'(a)(x - a) + \frac{f''(a)}{2} (x - a)^2 + \dots + \frac{f^{(n)}(a)}{n!} (x - a)^n . $$ {#eq:tay-polynomial}
:::

::: lean def:taylor-polynomial
:::

Fonksiyon ya da nokta bağlamdan anlaşılmadığında $T_n f$ ya da $T_{n, a} f$ yazarız. @lem:tay-coefficients gereğince $T_n$, $k = 0, 1, \dots, n$ için $p^{(k)}(a) = f^{(k)}(a)$ koşulunu sağlayan, derecesi en çok $n$ olan tek $p$ polinomudur. $T_1$ polinomu teğet doğrudur ve $T_{n+1} = T_n + \frac{f^{(n+1)}(a)}{(n+1)!}(x - a)^{n+1}$ olur: her derece bir terim ekler. $f^{(n)}(a) = 0$ olduğunda $T_n$'nin derecesi $n$'den küçüktür.

::: definition def:taylor-remainder (Taylor kalanı)
$f$'nin $a$ noktasındaki $n$. mertebeden **Taylor kalanı** (Taylor remainder), $R_n(x) = f(x) - T_n(x)$ hatasıdır.
:::

::: lean def:taylor-remainder
:::

Bölümün geri kalanı $R_n(x)$'in büyüklüğü hakkındadır. Önce birkaç Taylor polinomuna bakalım.

::: example ex:tay-polynomials (Polinomlar ve geometrik seri)
1. $f$, derecesi en çok $n$ olan bir polinom olsun. O zaman $f - T_n$, derecesi en çok $n$ olan ve $a$ noktasındaki ilk $n$ türevi 0 olan bir polinomdur, bu yüzden @lem:tay-coefficients gereğince 0'dır. Yani $T_n = f$ ve $R_n = 0$ olur. Örneğin $a = 1$ noktasında $x^3$ polinomu $1 + 3(x - 1) + 3(x - 1)^2 + (x - 1)^3$ olur, çünkü türevlerinin 1'deki değerleri $1$, $3$, $6$ ve $6$'dır.
2. $f(x) = 1/(1 - x)$ olsun, tanım aralığı $(-\infty, 1)$ ve $a = 0$ olsun. Tümevarımla $f^{(k)}(x) = k!/(1 - x)^{k+1}$ bulunur, bu yüzden $f^{(k)}(0)/k! = 1$ ve $T_n(x) = 1 + x + x^2 + \dots + x^n$ olur. Geometrik toplam kalanı kesin olarak verir: $R_n(x) = x^{n+1}/(1 - x)$. $|x| < 1$ için $n \to \infty$ iken bu kalan 0'a yakınsar ve $x$, 1'e yakın olduğunda kalan büyüktür.
3. $f(x) = \sqrt{1 + x}$ olsun, tanım aralığı $(-1, \infty)$ ve $a = 0$ olsun. O zaman $f'(x) = \tfrac12 (1 + x)^{-1/2}$, $f''(x) = -\tfrac14 (1 + x)^{-3/2}$ ve $f'''(x) = \tfrac38 (1 + x)^{-5/2}$ olur. Böylece şunu buluruz:
$$ T_3(x) = 1 + \frac x2 - \frac{x^2}{8} + \frac{x^3}{16} . $$
:::

Bu bölümün örnekleri $\exp$, $\sin$ ve $\cos$ fonksiyonlarını da kullanır. Bölüm 16 bu fonksiyonları tanımlar ve ihtiyacımız olan olguları ispatlar: $\exp' = \exp$, $\exp(0) = 1$, her $x$ için $\exp(x) > 0$ ve $\exp(1) = e$; $\sin' = \cos$, $\cos' = -\sin$, $\sin 0 = 0$, $\cos 0 = 1$ ve $|\sin x| \le 1$, $|\cos x| \le 1$. Bu bölümdeki hiçbir teorem bu olgulara dayanmaz.

::: example ex:tay-exp-sin (Üstel fonksiyon, sinüs ve kosinüs)
1. $\exp$'in bütün türevleri $\exp$'tir ve 0'daki değerleri 1'dir. Böylece $\exp$'in 0 noktasındaki Taylor polinomu şudur:
$$ T_n(x) = 1 + x + \frac{x^2}{2!} + \dots + \frac{x^n}{n!} , $$
@fig:tay-polys-exp içindeki gibi.
2. $\sin$'in türevleri sırasıyla $\cos$, $-\sin$, $-\cos$, $\sin$ olur, sonra döngü yinelenir. 0'da bu türevler $1, 0, -1, 0$ değerlerini alır. Böylece çift terimler kaybolur ve şunu buluruz:
$$ T_{2m+1}(x) = T_{2m+2}(x) = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \dots + (-1)^m \frac{x^{2m+1}}{(2m+1)!} . $$
@fig:tay-polys-sin bu polinomları gösteriyor.
3. Aynı şekilde, $\cos$'un 0 noktasındaki Taylor polinomu yalnızca çift terimler içerir: $T_{2m}(x) = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \dots + (-1)^m \frac{x^{2m}}{(2m)!}$.
:::

::: figure fig:tay-polys-sin {fig=n1-taylor-polys-sin width=0.8}
$\sin$ fonksiyonunun $[-7, 7]$ üzerindeki grafiği mürekkeple, 0 noktasındaki 1, 3, 5, 7 ve 9. dereceden Taylor polinomları renkle çizilmiştir. 9. dereceden polinom sinüsü bir periyottan daha uzun bir aralıkta izler, sonra ondan uzaklaşır.
:::

::: check chk:tay-polynomial
1. $x^3 - 2x$ ifadesinin $a = 2$ noktasındaki 3. dereceden Taylor polinomunu bulun.
2. $1/x$ fonksiyonunun $a = 1$ noktasındaki $T_2$ polinomunu bulun.
3. $\cos$ için 0 noktasındaki $T_4$ polinomunu ve $1/(1 - x)$ için 0 noktasındaki $T_4$ polinomunu bulun.
:::
