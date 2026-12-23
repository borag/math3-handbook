---
title: Alıştırmalar
source: content/F5-computability/13-hilberts-tenth-problem/exercises.md
source_hash: "401b5be0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mrdp-odd-composites {level=1}
Bileşik tek sayılar kümesinin Diofant kümesi olduğunu gösterin. Bu küme için bir polinom denklemi verin.
:::

::: exercise exr:mrdp-order {level=1}
$x \le y$ bağıntısının bir Diofant bağıntısı olduğunu ve $z = \max(x, y)$ ile $z = \min(x, y)$ bağıntılarının da Diofant bağıntısı olduğunu gösterin.
:::

::: exercise exr:mrdp-descent {level=1}
$(97, 56)$ ikilisi $x^2 - 3 y^2 = 1$ denklemini sağlar. @thm:mrdp-pell-solutions içindeki iniş adımını $(1, 0)$ ikilisine ulaşana kadar uygulayın. $(97, 56)$ ikilisinin $n$ indisi kaçtır?
:::

::: exercise exr:mrdp-coprime {level=2}
$\{ (a, b) : \gcd(a, b) = 1 \}$ kümesinin Diofant kümesi olduğunu gösterin. $a = 0$ ya da $b = 0$ durumunu ayrı ele alın.
:::

::: exercise exr:mrdp-not-divides {level=2}
“$x$, $y$'yi bölmez” bağıntısının bir Diofant bağıntısı olduğunu gösterin. $x = 0$ durumuna dikkat edin.
:::

::: exercise exr:mrdp-double {level=2}
Toplam formüllerini kullanarak $x_{2n} = 2 x_n^2 - 1$ ve $y_{2n} = 2 x_n y_n$ eşitliklerini gösterin. $x_3(2) = 26$ ve $y_3(2) = 15$ değerlerinden $x_6(2)$ ile $y_6(2)$ değerlerini hesaplayın.
:::

::: exercise exr:mrdp-mod-a {level=2}
Her $n$ için $x_n(a) \equiv 1 \pmod{a - 1}$ ve $x_n(a) \equiv (-1)^n \pmod{a + 1}$ olduğunu gösterin.
:::

::: exercise exr:mrdp-power-two {level=2}
$2$'nin kuvveti olmayan sayılar kümesinin Diofant kümesi olduğunu gösterin. Sonra @thm:mrdp-exponential ile $2$'nin kuvvetlerinin de bir Diofant kümesi oluşturduğunu gösterin.
:::

::: exercise exr:mrdp-primes-bounded {level=2}
Asal sayıların bir Diofant kümesi oluşturduğunu, Wilson teoremini ya da @thm:mrdp-mrdp sonucunu kullanmadan, @cor:mrdp-bounded ve @exr:mrdp-not-divides ile gösterin.
:::

::: exercise exr:mrdp-register-small {level=2}
Tek satırlık $\mathrm{dec}(1, 2)$ programı normal biçimdedir. $x = 3$ girdisi için $s$ değerini, @alg:mrdp-arithmetize içindeki en küçük $K$ değerini ve $I$, $R_1$, $Z_1$, $L_1$, $L_2$, $M_1$ sayılarını yazın. @prop:mrdp-register içindeki (9) koşulunu kontrol edin.
:::

::: exercise exr:mrdp-pell-units {level=3}
@thm:mrdp-pell-solutions için ikinci bir ispat verin. $\mathbb{N}^2$ içinde $(x, y) \ne (1, 0)$ olan bir çözümün $x + y \sqrt{d} \ge a + \sqrt{d}$ eşitsizliğini sağladığını gösterin. Sonra $\varepsilon = a + \sqrt{d}$ için $x + y \sqrt{d}$ sayısının bir $[\varepsilon^n, \varepsilon^{n + 1})$ aralığında olduğunu gösterin ve $\varepsilon^n$'e bölün.
:::

::: exercise exr:mrdp-gcd-y {level=3}
Herhangi bir $a \ge 2$ için Pell dizisinde $\gcd(y_m, y_n) = y_{\gcd(m, n)}$ olduğunu gösterin.
:::

::: exercise exr:mrdp-infinitely-many {level=3}
Tam sayı katsayılı bir polinom denkleminin $\mathbb{N}$ içinde sonsuz çoklukta çözümü olup olmadığına karar veren bir algoritmanın bulunmadığını gösterin.
:::

::: exercise exr:mrdp-positive {level=3}
Tam sayı katsayılı bir polinom denkleminin pozitif tam sayılarda çözümü olup olmadığına karar veren bir algoritmanın bulunmadığını gösterin.
:::

::: exercise exr:mrdp-matiyasevich1970 {level=4 source=matiyasevich1970}
Matiyasevich, $F_0 = 0$, $F_1 = 1$, $F_{n + 2} = F_{n + 1} + F_n$ ile tanımlı Fibonacci sayılarını kullandı. $F_{n + 1}^2 - F_{n + 1} F_n - F_n^2 = (-1)^n$ olduğunu ve $y^2 - xy - x^2 = \pm 1$ denkleminin $x \le y$ koşulunu sağlayan $\mathbb{N}$ içindeki çözümlerinin $(F_n, F_{n + 1})$ ikilileri olduğunu gösterin. Sonra $n \ge 3$ için $F_n^2 \mid F_m$ ise $F_n \mid m$ olduğunu gösterin.
:::

::: exercise exr:mrdp-davis1973 {level=3 source=davis1973}
Davis, asal sayıların Diofant kümesi olduğunu $p > 1$ ve $\gcd((p - 1)!, p) = 1$ koşullarından ispatladı. Bunu @prop:mrdp-binomial ile yapın. $p$ ve $p + 2$ sayılarının ikisinin de asal olduğu $p$ kümesinin Diofant kümesi olduğunu gösterin. Bu neden ikiz asalların sonsuz çoklukta olup olmadığına karar vermez?
:::

::: exercise exr:mrdp-compute {level=2 compute=true}
`examples/F5/dioph` Go paketini kullanın.

1. $2 \le a \le 20$ için `CheckPell(a, 50)` çalıştırın. @prop:mrdp-congruences önermesinin hangi maddelerini kontrol eder?
2. `Arithmetize` fonksiyonunu `EvenNormal` üzerinde $0, 2, \dots, 10$ girdileriyle çalıştırın ve her sonucu `Check` ile kontrol edin. $s$, $x$'e nasıl bağlıdır?
3. $4$ girdisi için $R_1$ sayısının bir basamağını değiştirin ve `Check` çalıştırın. Hangi koşul sağlanmaz?
:::

::: exercise exr:mrdp-lean {level=2 lean=true}
Mathlib kullanan Lean'de `(26 : ℤ) ^ 2 - 3 * 15 ^ 2 = 1` eşitliğini `norm_num` ile ispatlayın. Sonra `Pell.pell_eq` kullanarak $a = 2$ için her `Pell.xn` ve `Pell.yn` ikilisinde $x_n^2 - 3 y_n^2 = 1$ özdeşliğini ispatlayın.
:::

::: lean exr:mrdp-lean
:::
