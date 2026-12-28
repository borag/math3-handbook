---
title: Süreksizlik türleri
source: content/N1-calculus/05-continuity/05-cont-discontinuities.md
source_hash: "a46a7720"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir otopark, başlanan her saat için 2 avro alıyor. $t > 0$ için $t$ saat park etmenin bedeli $f(t) = 2\lceil t \rceil$ avrodur: $t = 1$ için 2 avro, ama $t = 1.01$ için 4 avro. Grafik bir merdivendir ve her tam saatte fiyat 2 sıçrar. Fonksiyonun $t = 1$ noktasında tek yönlü limitleri vardır, soldan 2 ve sağdan 4, ve bunlar farklıdır. Sürekliliğin bozulmasının en yaygın yolu budur ve bölümün başındaki @fig:cont-failures içindeki üç durumun ilkidir.

::: definition def:jump-discontinuity (Sıçrama süreksizliği)
$f$, $a$ çevresindeki bir aralıkta tanımlı olsun. $f(a^-) = \lim_{x \to a^-} f(x)$ ve $f(a^+) = \lim_{x \to a^+} f(x)$ tek yönlü limitlerinin ikisi de varsa ve farklıysa, $f$ fonksiyonunun $a$ noktasında bir **sıçrama süreksizliği** (jump discontinuity) vardır. $f(a^+) - f(a^-)$ sayısı da $f$ fonksiyonunun $a$ noktasındaki sıçramasıdır.
:::

::: lean def:jump-discontinuity
:::

::: definition def:cont-removable (Kaldırılabilir süreksizlik)
$\lim_{x \to a} f(x) = L$ varsa ama $f(a) \ne L$ ise, $f$ fonksiyonunun $a$ noktasında bir **kaldırılabilir süreksizlik** (removable discontinuity) vardır.
:::

::: lean def:cont-removable
:::

Adı, ne yapabileceğimizi söyler: yalnızca $f(a)$ değerini $L$ ile değiştirin; yeni fonksiyon $a$ noktasında süreklidir. Aynı biçimde, $a$ noktasında tanımlı olmayan ama orada limiti olan bir fonksiyon, $a$ noktasında sürekli olan bir fonksiyona genişletilebilir. $(x^2 - 1)/(x - 1)$ fonksiyonu, 1 noktasında 2 değerini alan $x + 1$ fonksiyonuna dönüşür. Bir sıçrama bu yolla kaldırılamaz: $a$ noktasında hem $f(a^-)$ değerine hem de $f(a^+)$ değerine yakın olan bir değer yoktur.

Diğer her süreksizlikte tek yönlü limitlerden en az biri yoktur. Böyle bir süreksizliğe bazen esaslı süreksizlik denir. Bu, fonksiyon sınırsız büyüdüğünde (0'daki değeri ne olursa olsun, 0 yakınında $1/x$ gibi) ya da salındığında (@fig:cont-failures (c) içindeki $\sin(1/x)$ gibi) olur.

::: example ex:cont-classify (Süreksizlikleri sınıflandırmak)
1. Taban fonksiyonu $\lfloor x \rfloor$, yani $x$'ten büyük olmayan en büyük tam sayı (@def:reals-integer-part), tam sayı olmayan her $a$ noktasında süreklidir: $(\lfloor a \rfloor, \lfloor a \rfloor + 1)$ aralığında sabittir. $n$ tam sayısında $f(n^-) = n - 1$ ve $f(n^+) = n = f(n)$ olur, yani sıçrama 1'dir.
2. $x \ne 1$ için $f(x) = x^2$ ve $f(1) = 2$ olsun. 1 noktasındaki limit 1'dir ve süreksizlik, @fig:cont-failures (b) içindeki gibi, kaldırılabilirdir.
3. $x < 0$ için $-1$, 0 noktasında $0$ ve $x > 0$ için $1$ olan işaret fonksiyonunun 0 noktasında 2'lik bir sıçraması vardır. 0 noktasındaki değer nasıl seçilirse seçilsin fonksiyon sürekli olmaz.
4. $x \ne 0$ için $f(x) = 1/x$ ve $f(0) = 0$ olsun. O zaman $x \to 0^+$ iken $f(x) \to \infty$ olur, yani sağdan limit yoktur ve süreksizlik esaslıdır.
:::

Artan bir fonksiyonda yalnızca birinci tür olabilir. Artan bir fonksiyon salınamaz ve $a$ yakınında, $a$'nın iki yanındaki noktalarda aldığı değerlerle sınırlıdır. Bu yüzden tek yönlü limitleri vardır, tıpkı sınırlı monoton bir dizinin limitinin olması gibi (@thm:monotone-convergence).

::: proposition prop:cont-monotone-one-sided (Monoton fonksiyonların tek yönlü limitleri)
$f$, açık bir $I$ aralığında artan olsun, yani $I$ içinde $x < y$ olduğunda her zaman $f(x) \le f(y)$ olsun ve $a \in I$ olsun. O zaman iki tek yönlü limit de vardır ve şunlar sağlanır:
$$ f(a^-) = \sup\{f(x) : x \in I,\ x < a\} \le f(a) \le \inf\{f(x) : x \in I,\ x > a\} = f(a^+) . $$
Dolayısıyla $f$ ya $a$ noktasında süreklidir ya da $a$ noktasında sıçraması $f(a^+) - f(a^-) > 0$ olan bir sıçrama süreksizliğine sahiptir.
:::

::: proof
$\{f(x) : x < a\}$ kümesi boş değildir ve $f(a)$ ile üstten sınırlıdır, bu yüzden bir $s \le f(a)$ supremumu vardır (@def:reals-supremum). $\varepsilon > 0$ olsun. $s - \varepsilon$ bir üst sınır olmadığından, $I$ içinde $f(c) > s - \varepsilon$ olan bir $c < a$ vardır. $c < x < a$ olan her $x$ için fonksiyon artan olduğundan $s - \varepsilon < f(c) \le f(x) \le s$ olur. $\delta = a - c$ alınırsa bu, $\lim_{x \to a^-} f(x) = s$ olduğunu ispatlar. Sağdan limit, sıralama ters çevrilerek aynı yolla bulunan infimumdur. İki tek yönlü limit eşitse ikisi de aralarında yer alan $f(a)$'ya eşittir ve @prop:cont-two-sides, $a$ noktasında sürekliliği verir. Aksi hâlde bir sıçrama vardır.
:::

::: lean prop:cont-monotone-one-sided
:::

Azalan bir fonksiyon da aynı özelliğe sahiptir, çünkü $-f$ artandır. Artan bir fonksiyonun yine de birçok sıçraması olabilir: $\lfloor x \rfloor$ fonksiyonunun her tam sayıda bir sıçraması vardır ve @exr:cont-jumps-at-rationals, her rasyonel sayıda bir sıçraması olan bir fonksiyon kurar. Ama sayılamaz çoklukta sıçraması olamaz.

::: proposition prop:monotone-discontinuities-countable (Monoton fonksiyonların sayılabilir çoklukta süreksizliği vardır)
Açık bir $I$ aralığında monoton bir fonksiyonun en fazla sayılabilir çoklukta süreksizlik noktası vardır.
:::

::: proof
$f$ artan olsun; azalan bir $f$ için $-f$ kullanın. @prop:cont-monotone-one-sided gereğince her $a$ süreksizliği bir sıçramadır, bu yüzden $J_a = (f(a^-), f(a^+))$ açık aralığı boş değildir. @thm:reals-rationals-dense ile $J_a$ içinde bir $r(a)$ rasyonel sayısı seçebiliriz. $a < b$ olan iki süreksizlik için $a < c < b$ olan bir $c$ noktası alın; o zaman
$$ f(a^+) \le f(c) \le f(b^-) , $$
yani $J_a$ içindeki her nokta $J_b$ içindeki her noktadan küçüktür. Aralıklar ayrıktır ve bu yüzden $r(a) \ne r(b)$ olur. $a \mapsto r(a)$ fonksiyonu, süreksizlikler kümesinden $\mathbb{Q}$'ya birebirdir. Rasyonel sayılar sayılabilirdir (F1, Bölüm 10) ve bu yüzden süreksizlikler kümesi sayılabilirdir.
:::

::: lean prop:monotone-discontinuities-countable
:::

İspat süreksizliklerin bir listesini vermez, yalnızca $\mathbb{Q}$ kümesine birebir bir fonksiyon verir. @exr:cont-monotone-jumps, büyük sıçramaları sayan ikinci bir ispat verir.

::: pitfall pit:cont-jump-needs-both-limits
$a$ noktasında süreksiz olan bir fonksiyonun orada her zaman bir sıçraması yoktur. “Sıçrama” sözcüğü için iki tek yönlü limitin de var olması gerekir. 0 noktasında hangi değeri alırsa alsın $\sin(1/x)$ fonksiyonunun 0 noktasında sıçraması yoktur, $1/x$ fonksiyonunun da yoktur. Monoton fonksiyonlarla ilgili önerme tam da bu durumları dışladığı için yararlıdır.
:::

::: check chk:cont-discontinuities
1. $f(0) = 0$ olan $f(x) = x/|x|$ fonksiyonunun ve $g(0) = 1$ olan $g(x) = x^2/|x|$ fonksiyonunun 0 noktasındaki süreksizliğini sınıflandırın.
2. $f(x) = \lfloor 2x \rfloor$ için $[0, 2]$ aralığındaki süreksizlikleri ve sıçramalarını yazın.
3. $(0, 1)$ aralığında artan bir fonksiyonun kaldırılabilir bir süreksizliği olabilir mi? @prop:cont-monotone-one-sided önermesini kullanın.
:::
