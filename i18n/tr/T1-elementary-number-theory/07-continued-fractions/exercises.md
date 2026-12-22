---
title: Alıştırmalar
source: content/T1-elementary-number-theory/07-continued-fractions/exercises.md
source_hash: "35bebfb5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cfr-expand-rationals {level=1}
$355/113$, $89/55$ ve $-17/5$ sayılarını sürekli kesir olarak açın ve her birinin yakınsayanlarını listeleyin.
:::

::: exercise exr:cfr-sqrt-small {level=1}
$\sqrt 3$ ve $\sqrt 7$ sayılarını @prop:cfr-sqrt-algorithm içindeki indirgeme bağıntısıyla açın. $q < 50$ olan $p/q$ yakınsayanlarını listeleyin ve her biri için $p^2 - d q^2$ değerini hesaplayın.
:::

::: exercise exr:cfr-linear {level=1}
$43/19$ sayısının yakınsayanlarını kullanarak $43x - 19y = 5$ denkleminin bütün tam sayı çözümlerini bulun. Sonra $89x + 55y = 1$ denkleminin bütün tam sayı çözümlerini bulun.
:::

::: exercise exr:cfr-value {level=2}
$[1; \overline{2, 3}]$ sayısının değerini $(P + \sqrt d)/Q$ biçiminde bulun.
:::

::: exercise exr:cfr-constant {level=2}
$a \geq 1$ bir tam sayı olsun. $[a; a, a, \dots] = \bigl(a + \sqrt{a^2 + 4}\bigr)/2$ olduğunu ispatlayın. $a$'nın hangi değerleri $\varphi$ ve $1 + \sqrt 2$ sayılarını verir?
:::

::: exercise exr:cfr-sqrt-families {level=2}
$a \geq 1$ bir tam sayı olsun. $\sqrt{a^2 + 1} = [a; \overline{2a}]$ ve $\sqrt{a^2 + 2} = [a; \overline{a, 2a}]$ olduğunu ispatlayın. $a \geq 2$ için $\sqrt{a^2 - 1}$ sayısına benzer bir formül bulun.
:::

::: exercise exr:cfr-between {level=2}
$p_n/q_n$ ve $p_{n+1}/q_{n+1}$, $x$ sayısının ardışık yakınsayanları olsun. $q \geq 1$ olan bir $p/q$ kesri bu ikisinin arasında olsun ve ikisine de eşit olmasın. $q > q_{n+1}$ olduğunu ispatlayın. Aralarındaki kesirlerden hangisinin paydası en küçüktür?
:::

::: exercise exr:cfr-reverse {level=2}
$a_0 \geq 1$ olsun. $n \geq 0$ için $p_n/p_{n-1} = [a_n; a_{n-1}, \dots, a_0]$ ve $n \geq 1$ için $q_n/q_{n-1} = [a_n; a_{n-1}, \dots, a_1]$ olduğunu ispatlayın. İkisini de $67/29$ ve $n = 3$ için kontrol edin.
:::

::: exercise exr:cfr-periods {level=2 compute=true}
`Sqrt` fonksiyonunu kullanarak kare olmayan her $d \leq 10^5$ için $\sqrt d$ sayısının periyot uzunluğunu hesaplayın. Uzunlukların kaç tanesi tek sayıdır? En uzun periyot hangi $d$ için elde edilir?
:::

::: exercise exr:cfr-best-converse {level=3}
$x$ irrasyonel olsun. $x$'in her en iyi yaklaşımının $x$'in bir yakınsayanı olduğunu ispatlayın. $p_0/q_0$ her zaman bir en iyi yaklaşım mıdır?
:::

::: exercise exr:cfr-two-consecutive {level=3}
$x$ irrasyonel olsun. $p_n/q_n$ ve $p_{n+1}/q_{n+1}$ ardışık yakınsayanlarından en az birinin $|x - p/q| < 1/(2q^2)$ eşitsizliğini sağladığını ispatlayın. $x$ sayısının bu ikisinin arasında olduğunu kullanın.
:::

::: exercise exr:cfr-gauss-measure {level=3}
$x$, $(0, 1)$ aralığında rastgele bir sayı olsun ve $0 \leq t \leq 1$ için $P(x \leq t) = \log_2(1 + t)$ olsun. $1/x - \lfloor 1/x \rfloor$ sayısının dağılımının da aynı olduğunu ispatlayın. Sonra $P(\lfloor 1/x \rfloor = k) = \log_2\bigl(1 + \frac{1}{k(k + 2)}\bigr)$ olduğunu ispatlayın. Bunun @prop:cfr-gauss-kuzmin ile neden uyuştuğunu açıklayın.
:::

::: exercise exr:cfr-hurwitz-proof {level=4 source=hurwitz1891}
@prop:cfr-hurwitz önermesinin ilk iddiasını ispatlayın: $x$ sayısının ardışık üç yakınsayanından en az biri $|x - p/q| < 1/(\sqrt 5\, q^2)$ eşitsizliğini sağlar. $p_n/q_n$ ve $p_{n+1}/q_{n+1}$ kesirlerinin ikisinin de sağlamadığını varsayın. $\lambda = q_{n+1}/q_n$ için $\lambda + 1/\lambda \leq \sqrt 5$ olduğunu, dolayısıyla $\lambda < \varphi$ olduğunu gösterin. Sonra $p_{n+2}/q_{n+2}$ kesrinin de eşitsizliği sağlamamasının olanaksız olduğunu gösterin. Hurwitz'in kendi ispatı Farey kesirlerini kullanır.
:::

::: exercise exr:cfr-galois {level=4 source=galois1829}
@prop:cfr-galois önermesini dört adımda ispatlayın. Birinci adım: $x$ indirgenmişse $x_1$ de indirgenmiştir. İkinci adım: $x$ indirgenmişse $a_0 = \lfloor -1/x_1' \rfloor$ olur, yani $x_1$ sayısı $x$ sayısını belirler. Üçüncü adım: bunu @thm:cfr-lagrange-periodic ile birleştirin. Dördüncü adım: $x = [\overline{a_0; \dots, a_{k-1}}]$ için $x'$ sayısının $q_{k-1} t^2 + (q_{k-2} - p_{k-1}) t - p_{k-2}$ polinomunun $(-1, 0)$ aralığındaki bir kökü olduğunu gösterin ve ters çevrilmiş periyot için @sec:cfr-convergents içindeki matris çarpımının devriğini alın.
:::

::: exercise exr:cfr-niven {level=4 source=niven1947}
Niven'in $\pi$ sayısının irrasyonel olduğuna dair ispatı. $\pi = a/b$ olduğunu varsayın; burada $a$ ve $b$ pozitif tam sayılardır. $f(x) = x^n (a - bx)^n/n!$ ve $F = f - f'' + f^{(4)} - \cdots + (-1)^n f^{(2n)}$ olsun. $f$ fonksiyonunun ve bütün türevlerinin 0 ve $\pi$ noktalarında tam sayı değerleri aldığını ispatlayın. $\int_0^\pi f(x) \sin x \, dx = F(\pi) + F(0)$ olduğunu ispatlayın. Sonra büyük $n$ için bu integralin 0'dan büyük ve 1'den küçük olduğunu gösterin.
:::
