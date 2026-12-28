---
title: "Görüntü kümesini bulmak"
source: content/S17-functions-and-graphs/01-function-machine/05-dom-range.md
source_hash: "cc0e83e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tanım kümesi, bir fonksiyonun hangi girdileri kabul ettiğini sorar. Görüntü kümesi ise hangi çıktıları verdiğini sorar. Tanım kümesi genellikle formülden hemen çıkar. Görüntü kümesi daha çok iş ister, çünkü her $y$ sayısı için bir girdinin onu verip vermediğine karar vermemiz gerekir. Bu kısımda görüntü kümelerini cebirle bulacağız ve cevaplarımızın eksiksiz olduğunu ispatlayacağız.

## Görüntü kümesi ve çözülebilen denklemler

@def:dom-range gereğince, tanım kümesinde $f(x) = y$ olacak şekilde en az bir $x$ varsa $y$ sayısı $f$'nin görüntü kümesindedir. Yani görüntü kümesi, $f(x) = y$ denkleminin tanım kümesinde bir çözümü olan $y$ sayılarının kümesidir.

Bu, iki adımlı bir yöntem verir.

1. Her $f(x)$ değerinin bir $R$ kümesinde bulunduğunu gösterin. Bu, bütün girdiler hakkında bir ifadedir.
2. $R$ içindeki her $y$'nin bir değer olduğunu gösterin: $f(x) = y$ denklemini çözün ve çözümün tanım kümesinde olduğunu kontrol edin.

O zaman görüntü kümesi tam olarak $R$'dir. 1. adım tek başına yalnızca “görüntü kümesi $R$'nin bir alt kümesidir” sonucunu verir. 2. adım tek başına yalnızca “$R$, görüntü kümesinin bir alt kümesidir” sonucunu verir. Eksiksiz bir cevap için ikisi de gerekir.

::: example ex:dom-range-interval
$f(x) = 2x + 3$ fonksiyonunun tanım kümesi $[0, 4]$ iken görüntü kümesini bulun.

1\. adım. $0 \le x \le 4$ olsun. O zaman $0 \le 2x \le 8$ ve $3 \le 2x + 3 \le 11$ olur. Yani her değer $[3, 11]$ içindedir.

2\. adım. $3 \le y \le 11$ olsun. $2x + 3 = y$ denkleminin çözümü $x = \frac{y - 3}{2}$'dir. $0 \le y - 3 \le 8$ olduğundan $0 \le x \le 4$ bulunur, yani $x$ tanım kümesindedir.

Görüntü kümesi $[3, 11]$'dir.
:::

::: example ex:dom-range-square
$f(x) = x^2$ fonksiyonunun $\mathbb{R}$ üzerindeki görüntü kümesini bulun.

1\. adım. Bir kare hiçbir zaman negatif değildir, bu yüzden her değer $[0, \infty)$ içindedir. 2. adım. $y \ge 0$ olsun. O zaman $x = \sqrt{y}$ bir gerçek sayıdır ve $f(\sqrt{y}) = y$ olur. Yani görüntü kümesi $[0, \infty)$'dur.
:::

## İkinci dereceden fonksiyonların görüntü kümeleri

İkinci dereceden bir fonksiyon için, S15, Bölüm 9'daki tepe noktası biçimi görüntü kümesini verir (@def:par-vertex-form).

::: proposition prop:dom-quadratic-range (İkinci dereceden bir fonksiyonun görüntü kümesi)
$a \ne 0$ olmak üzere $f(x) = a(x - p)^2 + q$ fonksiyonunu tanım kümesi $\mathbb{R}$ iken ele alın. $a > 0$ ise $f$'nin görüntü kümesi $[q, \infty)$'dur. $a < 0$ ise görüntü kümesi $(-\infty, q]$'dür.
:::

::: proof
$a > 0$ olsun. 1. adım: $(x - p)^2 \ge 0$ olduğundan $a(x - p)^2 \ge 0$ ve $f(x) \ge q$ bulunur. 2. adım: $y \ge q$ olsun. O zaman $\frac{y - q}{a} \ge 0$ olur ve $x = p + \sqrt{\frac{y - q}{a}}$ bir gerçek sayıdır ve
$$ f(x) = a \cdot \frac{y - q}{a} + q = y. $$
Yani görüntü kümesi $[q, \infty)$'dur. $a < 0$ için aynı adımlar eşitsizlikler tersine çevrilerek geçerlidir: $a(x - p)^2 \le 0$ olduğundan $f(x) \le q$ olur ve $y \le q$ için $\frac{y - q}{a}$ sayısı yine en az 0'dır.
:::

::: example ex:dom-range-vertex
$\mathbb{R}$ üzerinde $f(x) = x^2 - 4x + 5$ fonksiyonunun tepe noktası biçimi $(x - 2)^2 + 1$'dir. @prop:dom-quadratic-range gereğince görüntü kümesi $[1, \infty)$'dur. En küçük değer olan 1, $x = 2$ için elde edilir.
:::

Tanım kümesi küçülünce görüntü kümesi de küçülebilir, ama aynı da kalabilir; tepe noktası yine önem kazanır.

::: example ex:dom-range-on-interval
$f(x) = (x - 2)^2 + 1$ fonksiyonunun tanım kümesi $[0, 5]$ iken görüntü kümesini bulun (@fig:dom-range, (a) resmi).

1\. adım. $0 \le x \le 5$ için $-2 \le x - 2 \le 3$ olur, bu yüzden $0 \le (x - 2)^2 \le 9$ bulunur. Üst sınır için: $x - 2 \ge 0$ ise $(x - 2)^2 \le 3^2$, $x - 2 < 0$ ise $(x - 2)^2 = (2 - x)^2 \le 2^2$ olur. Yani $1 \le f(x) \le 10$.

2\. adım. $1 \le y \le 10$ olsun. O zaman $x = 2 + \sqrt{y - 1}$ için $f(x) = y$ olur ve $2 \le x \le 2 + 3 = 5$ bulunur. Yani $x$ tanım kümesindedir. Görüntü kümesi $[1, 10]$'dur.
:::

::: figure fig:dom-range {fig=s17-dom-range width=1}
Görüntü kümesi, grafiğin $y$ eksenindeki gölgesi olarak. (a) $[0, 5]$ üzerinde $f(x) = (x - 2)^2 + 1$: uçlardaki değerler 5 ve 10'dur ama $(2, 1)$ tepe noktası yüzünden görüntü kümesi $[1, 10]$'dur. (b) $\mathbb{R}$ üzerinde $f(x) = \frac{x}{x^2 + 1}$: grafik kesikli $y = -\frac12$ ve $y = \frac12$ doğruları arasında kalır ve bunlara $x = -1$ ve $x = 1$ noktalarında değer.
:::

::: pitfall pit:dom-range-ends (Uçlar yetmez)
Tanım kümesi $[a, b]$ iken görüntü kümesi her zaman $f(a)$ ile $f(b)$ arasındaki aralık değildir. @ex:dom-range-on-interval içinde $f(0) = 5$ ve $f(5) = 10$'dur ama $[1, 10]$ görüntü kümesi 1 ile 5 arasındaki değerleri de içerir. Aralığın içine de bakın: bir parabol için tepe noktasına bakın.
:::

## Denklemi girdi için çözmek

Birçok kural için asıl iş 2. adımdadır. $f(x) = y$ denklemini $x$ için çözeriz ve hangi $y$ değerleri için çözüm bulunduğuna bakarız.

::: example ex:dom-range-fraction
$f(x) = \frac{x + 1}{x - 2}$ fonksiyonunun en geniş tanım kümesi olan $x \ne 2$ gerçek sayıları üzerindeki görüntü kümesini bulun.

$y$ bir sayı olsun ve $\frac{x + 1}{x - 2} = y$ denklemini $x \ne 2$ için $x$'e göre çözün. $x - 2$ ile çarpın:
$$ x + 1 = yx - 2y, \qquad x - yx = -2y - 1, \qquad x(1 - y) = -(2y + 1). $$
$y = 1$ ise son denklem $0 = -3$ olur. Çözümü yoktur, bu yüzden 1 görüntü kümesinde değildir. $y \ne 1$ ise $x = \frac{2y + 1}{y - 1}$ olur. Bu $x$ tanım kümesinde midir? $\frac{2y + 1}{y - 1} = 2$ olduğunu varsayalım. O zaman $2y + 1 = 2y - 2$ olur, yani $1 = -2$ bulunur ve bu yanlıştır. Demek ki $x \ne 2$ ve $f(x) = y$. Görüntü kümesi 1 dışındaki bütün gerçek sayıların kümesidir, yani $(-\infty, 1) \cup (1, \infty)$.
:::

Eksik olan 1 değerinin grafikte bir anlamı vardır. Büyük $x$ için $\frac{x + 1}{x - 2}$ kesri 1'e yaklaşır ama hiçbir zaman 1'e eşit olmaz. Bölüm 11, $y = 1$ doğrusuna yatay asimptot der.

Sonraki örnek, denklemin ne zaman çözümü olduğuna karar vermek için S15, Bölüm 8'deki diskriminantı kullanır (@thm:qf-discriminant).

::: proposition prop:dom-range-discriminant (Diskriminanttan bir görüntü kümesi)
$\mathbb{R}$ üzerinde $f(x) = \frac{x}{x^2 + 1}$ fonksiyonunun görüntü kümesi $\left[-\frac12, \frac12\right]$'dir. $\frac12$ değeri yalnızca $x = 1$ için, $-\frac12$ değeri yalnızca $x = -1$ için elde edilir.
:::

::: proof
Payda hiçbir zaman 0 olmaz, bu yüzden tanım kümesi $\mathbb{R}$'dir. $y$ bir sayı olsun. $\frac{x}{x^2 + 1} = y$ denklemi $x = y(x^2 + 1)$ ile aynıdır, yani
$$ yx^2 - x + y = 0. $$
$y = 0$ ise $x = 0$ bulunur, bu yüzden 0 görüntü kümesindedir. $y \ne 0$ ise bu, diskriminantı $D = 1 - 4y^2$ olan ikinci dereceden bir denklemdir. Bu denklemin ancak ve ancak $D \ge 0$, yani $4y^2 - 1 \le 0$ ise gerçek bir çözümü vardır. Şimdi $4y^2 - 1 = 4\left(y + \frac12\right)\left(y - \frac12\right)$ olur ve @prop:dom-two-factors bunun ancak ve ancak $-\frac12 \le y \le \frac12$ ise en fazla 0 olduğunu gösterir. Yani görüntü kümesi $\left[-\frac12, \frac12\right]$'dir.

$y = \frac12$ için $D = 0$ olur ve $\frac12 x^2 - x + \frac12 = 0$ denkleminin, yani $(x - 1)^2 = 0$ denkleminin tek çözümü $x = 1$'dir. Aynı biçimde $y = -\frac12$ yalnızca $x = -1$ verir.
:::

Demek ki $\frac12$, $\frac{x}{x^2 + 1}$ ifadesinin en büyük değeri, $-\frac12$ ise en küçük değeridir. @fig:dom-range içindeki (b) resmi bunları gösteriyor. Yöntem, en büyük değeri grafik olmadan ve diferansiyel hesap olmadan ispatlar.

::: example ex:dom-range-root
$g(x) = \sqrt{3 - x}$ fonksiyonunun en geniş tanım kümesi $(-\infty, 3]$ üzerindeki görüntü kümesini bulun.

1\. adım. Bir karekök hiçbir zaman negatif değildir, bu yüzden $g(x) \ge 0$. 2. adım. $y \ge 0$ olsun. $\sqrt{3 - x} = y$ denklemini çözün: iki tarafın karesini alınca $3 - x = y^2$ olur, yani $x = 3 - y^2$ bulunur. O zaman $x \le 3$ olur ve $y \ge 0$ olduğu için $g(x) = \sqrt{y^2} = y$ olur. Görüntü kümesi $[0, \infty)$'dur.
:::

2\. adımda bir denklemin karesini aldık. Karesini almak yanlış çözümler ekleyebilir (S15, Bölüm 6), bu yüzden sonda $g(x) = y$ eşitliğini kontrol ettik. Kontrol $y \ge 0$ koşulunu kullandı.

::: check chk:dom-range
1. $f(x) = 5 - 3x$ fonksiyonunun tanım kümesi $[-1, 2]$ iken görüntü kümesini bulun.
2. $\mathbb{R}$ üzerinde $f(x) = -2(x + 1)^2 + 7$ ve $f(x) = x^2 + 6x$ fonksiyonlarının görüntü kümesini bulun.
3. $f(x) = x^2$ fonksiyonunun tanım kümesi $[-1, 3]$ iken görüntü kümesini bulun.
4. $f(x) = \frac{2x}{x + 3}$ fonksiyonunun en geniş tanım kümesi üzerindeki görüntü kümesini bulun.
:::
