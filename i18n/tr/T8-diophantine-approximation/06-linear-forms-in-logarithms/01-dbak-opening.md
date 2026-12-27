---
title: 2'nin 3'ün kuvvetlerine yakın kuvvetleri
source: content/T8-diophantine-approximation/06-linear-forms-in-logarithms/01-dbak-opening.md
source_hash: "580e60f2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2^{19} = 524288$ kuvveti $3^{12} = 531441$ sayısına yakındır. Bölümleri $0.98654\ldots$ olur. $2^{84}/3^{53} = 0.99791\ldots$ bölümü $1$'e daha yakındır, $2^{1054}/3^{665} = 0.999956\ldots$ ise daha da yakındır. Bu türden bir bölüm hiçbir zaman $1$ olmaz, çünkü $2$'nin pozitif üslü hiçbir kuvveti $3$'ün bir kuvveti değildir. Böyle bir bölüm $1$'e ne kadar yaklaşabilir?

Logaritma alalım. Pozitif $a$ ve $b$ tam sayıları için $\Lambda = a\log2 - b\log3$ ne kadar küçük olabilir? $0$ yakınında $2^a/3^b - 1 = e^\Lambda - 1$ ve $\Lambda$ sayıları neredeyse eşittir.

::: example ex:dbak-five-pairs (Beş ikili)
Şu ikililer için $\Lambda$ küçüktür.

| $(a, b)$ | $\Lambda = a\log2 - b\log3$ | $b\,\lvert\Lambda\rvert$ |
| --- | --- | --- |
| $(8, 5)$ | $0.05211\ldots$ | $0.26$ |
| $(19, 12)$ | $-0.01355\ldots$ | $0.16$ |
| $(84, 53)$ | $-0.002088\ldots$ | $0.11$ |
| $(485, 306)$ | $0.001022\ldots$ | $0.31$ |
| $(1054, 665)$ | $-0.00004365\ldots$ | $0.029$ |

$a/b$ kesirleri $\log3/\log2 = 1.58496\ldots$ sayısının yakınsayanlarıdır. Her yakınsayan için $\lvert b\frac{\log3}{\log2} - a\rvert < \frac1b$ olur (@thm:cfr-error), dolayısıyla $\lvert\Lambda\rvert < \frac{\log2}{b}$ elde edilir. Sonsuz sayıda yakınsayan vardır, çünkü $\log3/\log2$ irrasyoneldir.
:::

## İki alt sınır

İlk alt sınır yalnızca $2^a - 3^b$ sayısının $0$ olmayan bir tam sayı olmasını kullanır. $\lvert2^a - 3^b\rvert \geq 1$ eşitsizliğinden $\lvert e^\Lambda - 1\rvert \geq 3^{-b}$, buradan da $\lvert\Lambda\rvert > \frac12 3^{-b}$ elde ederiz (@exr:dbak-trivial). Bu zayıf bir sınırdır: @fig:dbak-small-values içinde sınır, noktalardan hemen aşağıya doğru uzaklaşır. $b^{-C}$ biçimindeki bir sınır ise orada düz bir doğrudur ve noktaları izler.

::: figure fig:dbak-small-values {fig=t8-dbak-small-values width=0.9}
$\lvert a\log2 - b\log3\rvert$ değerleri, $1 \leq b \leq 1000$ için, her $b$ için en iyi $a$ ile, logaritmik eksenlerde. Eğri $\frac12 3^{-b}$, doğru ise $b^{-2}$'dir. Daha büyük noktalar, $(1054, 665)$ gibi en iyi ikililerdir. Bu aralıkta $b \geq 3$ olan bütün noktalar doğrunun üstündedir. Bu bölümün teoremi, bir $b^{-C}$ doğrusunun bunu bütün $b \geq 2$ için yaptığını söyler.
:::

::: definition def:dbak-linear-form (Logaritmalarda doğrusal form)
$\alpha_1, \dots, \alpha_n$ sıfırdan farklı cebirsel sayılar olsun. Her $i$ için $e^{\log\alpha_i} = \alpha_i$ olan bir $\log\alpha_i$ karmaşık sayısı seçelim ve onu sabit tutalım. $\beta_0, \dots, \beta_n$ cebirsel sayılar olmak üzere şu biçimdeki bir sayıya **logaritmalarda doğrusal form** (linear form in logarithms) denir:
$$ \Lambda = \beta_0 + \beta_1\log\alpha_1 + \dots + \beta_n\log\alpha_n $$ {#eq:dbak-linear-form}
:::

Bu bölümde $\Lambda$ harfi her zaman böyle bir sayı demektir. Başka bölümlerde bir kafestir. $\log\alpha_i$ değerleri verilerin bir parçasıdır, çünkü $\log1$ aynı zamanda $2\pi i$ de olabilir. $\beta_0 = 0$ ve $\beta_i = b_i$ tam sayıları için $e^\Lambda = \alpha_1^{b_1}\cdots\alpha_n^{b_n}$ olur.

## İki teorem

$\Lambda$ ne zaman sıfıra eşittir? $\log4 - 2\log2 = 0$ gibi, rasyonel katsayılı bağıntılar vardır. Cebirsel katsayılar yeni bir şey vermez.

::: theorem thm:dbak-homogeneous (Baker) {lean="none: not in the pinned Mathlib"}
$\alpha_1, \dots, \alpha_n$, logaritmaları sabitlenmiş, sıfırdan farklı cebirsel sayılar olsun. $\log\alpha_1, \dots, \log\alpha_n$ sayılarının $\mathbb{Q}$ üzerinde doğrusal bağımsız olduğunu varsayalım. O zaman $1, \log\alpha_1, \dots, \log\alpha_n$ ile verilen $n + 1$ sayı, cebirsel sayıların $\overline{\mathbb{Q}}$ cismi üzerinde doğrusal bağımsızdır.
:::

Bu teoreme **Baker teoremi** (Baker's theorem) denir. Baker onu 1966 ve 1967 tarihli bir dizi makalede ispatladı [@baker1966; @baker1967; @baker1967b]. Özel olarak, hepsi birden sıfır olmayan cebirsel $\beta_i$ sayıları için $\beta_1\log\alpha_1 + \dots + \beta_n\log\alpha_n \neq 0$ olur. $n = 2$ için bu, Gelfond ve Schneider'in teoreminin @cor:dgsc-quotient ile verilen biçimidir. $n = 1$ için teorem, $\log\alpha$ sayısının $0$ değilse aşkın olduğunu söyler ve bu, Lindemann'ın sonucudur (@cor:dlwt-functions). İspat Kısım 6.3-6.5'i kaplar.

::: example ex:dbak-three-logs (Üç logaritma ve 1 sayısı)
$\log2$, $\log3$ ve $\log5$ sayıları $\mathbb{Q}$ üzerinde doğrusal bağımsızdır. Rasyonel katsayılı bir bağıntı, bir ortak payda ile çarpıldıktan sonra tam sayılarla $2^a3^b5^c = 1$ hâline gelir ve çarpanlara ayrılışın biricikliği $a = b = c = 0$ verir. @thm:dbak-homogeneous gereğince şu sayı cebirsel değildir:
$$ \sqrt2\log2 + \sqrt3\log3 + \sqrt[3]{5}\log5 = 5.63521\ldots $$
Bölüm 5'in yöntemi bu sayıyı ele alamaz, çünkü sayıda üç logaritma vardır.
:::

İkinci teorem, tam sayı katsayılı ve sıfırdan farklı bir formun $0$'dan ne kadar uzak olduğunu söyler. Teorem burada ifade edilir, sabitini ise Kısım 6.6 verir.

::: theorem thm:dbak-quantitative (Nicel biçim, ispatsız) {lean="none: not in the pinned Mathlib"}
$\alpha_1, \dots, \alpha_n$, logaritmaları sabitlenmiş, sıfırdan farklı cebirsel sayılar olsun. Yalnızca $\alpha_i$ sayılarına ve bu logaritmalara bağlı olan, hesaplanabilir öyle bir $C > 0$ sayısı vardır ki şu özellik sağlanır. $b_1, \dots, b_n$, $B \geq 2$ olmak üzere $\lvert b_i\rvert \leq B$ koşulunu sağlayan tam sayılar olsun ve $\Lambda = b_1\log\alpha_1 + \dots + b_n\log\alpha_n$ olsun. $\Lambda \neq 0$ ise şu eşitsizlik doğrudur:
$$ \lvert\Lambda\rvert > B^{-C} . $$ {#eq:dbak-quantitative}
:::

Bu sınır $B$'nin bir kuvvetidir, yukarıdaki ilk sınır ise $B$'ye göre üsteldi. @ex:dbak-five-pairs içindeki yakınsayanların gösterdiği gibi, $C$'nin değeri dışında bu, olabilecek en iyi biçimdir. İspat için bkz. [@bakerwustholz1993]. @rem:dbak-first-bound daha zayıf bir sınır içerir.

::: pitfall pit:dbak-branch (Bağımsız sayılar, bağımlı logaritmalar)
Koşul $\alpha_i$ sayıları üzerine değil, logaritmalar üzerinedir. $\alpha_1 = 2$ ve $\alpha_2 = -2$ olsun, $\log\alpha_1 = \log2$ ve $\log\alpha_2 = \log2 + i\pi$ alalım. Burada $\alpha_1^2 = \alpha_2^2$ olur, ama iki logaritma $\mathbb{Q}$ üzerinde doğrusal bağımsızdır: bir bağıntının sanal kısmı, $\log\alpha_2$ için $0$ katsayısını verir.
:::

::: check chk:dbak-opening
1. $(a, b) = (3, 2)$ için $\Lambda$ değerini hesaplayın. $2^3/3^2$, $1$'in solunda mı, sağında mıdır?
2. $\log2 + \sqrt2\log3$ cebirsel midir? Hangi $\beta_i$ sayılarını kullanırsınız?
3. Sıfırdan farklı bir $\alpha$ cebirsel sayısı ve $\log\alpha$ için $\mathbb{Q}$ üzerinde doğrusal bağımsız olan iki değer verin.
:::
