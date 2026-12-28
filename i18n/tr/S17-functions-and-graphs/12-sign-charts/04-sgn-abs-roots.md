---
title: Mutlak değerler ve karekökler
source: content/S17-functions-and-graphs/12-sign-charts/04-sgn-abs-roots.md
source_hash: "742851e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\lvert 2x - 3 \rvert < x$ ve $\sqrt{x + 2} > x$ eşitsizliklerini çözün. İkisi de ne bir polinom eşitsizliği ne de bir rasyonel eşitsizliktir. Onlar için iki aracımız var. Birinci araç, mutlak değerin içindeki ifadenin işaretine göre durumlara ayırmaktır. İkinci araç, iki tarafın karesini almaktır; bu, mutlak değeri ve karekökü ortadan kaldırır. Kare alma yalnızca iki taraf da negatif olmadığında güvenlidir. Bu kısımda bunun ne zaman güvenli olduğunu ispatlıyoruz.

## Denk eşitsizlikler

::: definition def:sgn-equivalent (Denk eşitsizlikler)
$D$ bir gerçek sayı kümesi olsun. $x$ cinsinden iki eşitsizlik, $D$ içinde aynı çözümlere sahipse $D$ üzerinde **denk eşitsizlikler**dir: $D$'nin, birini doğru yapan her sayısı ötekini de doğru yapar.
:::

Örneğin $x + 3 > 5$ ve $x > 2$ eşitsizlikleri, @prop:ine-moves gereği bütün sayı doğrusu üzerinde denktir. Kısım 3'te $\frac{x}{x^2 + 1} \le \frac{1}{2}$ ve $2x \le x^2 + 1$ eşitsizlikleri denkti, çünkü pozitif $2(x^2 + 1)$ sayısıyla çarptık. Ama $\frac{6}{x} > x - 1$ ve $6 > x^2 - x$ eşitsizlikleri, $x \ne 0$ olan bütün $x$ değerlerinin kümesinde denk değildir: $-1$ sayısı ikincinin çözümüdür ama birincinin değildir (@pit:sgn-multiply).

## Her iki tarafın karesini almak

::: proposition prop:sgn-square (Her iki tarafın karesini almak)
$u \ge 0$ ve $v \ge 0$ olsun. O zaman ancak ve ancak $u^2 < v^2$ ise $u < v$ olur, ancak ve ancak $u^2 \le v^2$ ise $u \le v$ olur.
:::

::: proof
$v^2 - u^2 = (v - u)(v + u)$ olur. Önce $u + v > 0$ olsun. O zaman @prop:sgn-product gereği $v^2 - u^2$, $v - u$ ile aynı işarete sahiptir. Yani ancak ve ancak $v^2 - u^2 > 0$ ise $v - u > 0$ olur, ancak ve ancak $v^2 - u^2 \ge 0$ ise $v - u \ge 0$ olur. Şimdi $u + v = 0$ olsun. $u \ge 0$ ve $v \ge 0$ olduğundan bu, $u = v = 0$ demektir. O zaman $u < v$ ve $u^2 < v^2$ ikisi de yanlış, $u \le v$ ve $u^2 \le v^2$ ikisi de doğrudur.
:::

Demek ki iki tarafın da negatif olmadığı bir $D$ kümesinde, iki tarafın karesini almak denk bir eşitsizlik verir. $\lvert a \rvert^2 = a^2$ olduğundan bu, iki mutlak değer arasındaki her eşitsizlik için geçerlidir: ancak ve ancak $a^2 < b^2$ ise $\lvert a \rvert < \lvert b \rvert$ olur.

::: example ex:sgn-abs-square (İki mutlak değer)
$\lvert x - 1 \rvert < \lvert x + 3 \rvert$ eşitsizliğini çözün.

İki taraf da negatif olmadığından, @prop:sgn-square gereği eşitsizlik bütün doğru üzerinde $(x - 1)^2 < (x + 3)^2$ ile denktir. Bu, $x^2 - 2x + 1 < x^2 + 6x + 9$ yani $-8 < 8x$ demektir, dolayısıyla $x > -1$ olur. @prop:abs-distance gereği eşitsizlik, $x$'in 1'e uzaklığının $-3$'e uzaklığından küçük olduğunu söyler. 1 ile $-3$'ün orta noktası $-1$'dir ve 1'e daha yakın olan noktalar onun sağındadır.
:::

::: example ex:sgn-square-non (Karşı örnek: negatif bir taraf)
$-3 < 2$ olur, ama $(-3)^2 = 9$ ve $2^2 = 4$ olduğundan $9 > 4$ olur. Bir taraf negatif olduğu için kare alınca eşitsizliğin yönü değişti. Yani $u < v$ ve $u^2 < v^2$ eşitsizlikleri bütün sayı doğrusu üzerinde denk değildir. @prop:sgn-square içindeki $u \ge 0$ ve $v \ge 0$ koşulu gereklidir.
:::

## Durumlara ayırarak mutlak değerler

Yalnızca bir tarafta mutlak değer varsa durumlara ayırabiliriz. @prop:abs-cases gereği, $A \ge 0$ olan yerde $\lvert A \rvert = A$, $A < 0$ olan yerde $\lvert A \rvert = -A$ olur. Her durumda mutlak değer işaretleri kalkar. Çözüm kümesi, iki durumun çözümlerinin birleşimidir.

::: example ex:sgn-abs-cases (Bir mutlak değer ve bir doğru)
$\lvert 2x - 3 \rvert < x$ eşitsizliğini çözün.

$x \ge \frac{3}{2}$ durumu. O zaman $2x - 3 \ge 0$ olur ve eşitsizlik $2x - 3 < x$, yani $x < 3$ olur. Bu durum $\frac{3}{2} \le x < 3$ verir.

$x < \frac{3}{2}$ durumu. O zaman $2x - 3 < 0$ olur ve eşitsizlik $-(2x - 3) < x$, yani $3 < 3x$ olur, dolayısıyla $x > 1$. Bu durum $1 < x < \frac{3}{2}$ verir.

Çözüm kümesi iki durumun birleşimidir: $(1, 3)$. @fig:sgn-abs, $y = \lvert 2x - 3 \rvert$ grafiğinin $y = x$ doğrusunun altında kaldığı yerin tam olarak bu aralık olduğunu gösteriyor.
:::

::: figure fig:sgn-abs {fig=s17-sgn-abs width=0.75}
$y = \lvert 2x - 3 \rvert$ grafiği ve $y = x$ doğrusu. $x = 1$ ve $x = 3$ noktalarında kesişirler. Bu noktaların arasında mutlak değer grafiği doğrunun altındadır.
:::

@ex:sgn-abs-cases örneğini @prop:abs-basic ile de çözebiliriz. $x > 0$ için $\lvert 2x - 3 \rvert < x$ eşitsizliği $-x < 2x - 3 < x$ demektir. $x \le 0$ için çözüm yoktur, çünkü $\lvert 2x - 3 \rvert$, $x \le 0$ olan bir sayıdan hiçbir zaman küçük olmaz.

## Karekökler

Bir $\sqrt{A}$ karekökünün değeri yalnızca $A \ge 0$ olan yerde vardır ve o zaman $\sqrt{A} \ge 0$ olur. Dolayısıyla $\sqrt{A}$ içeren bir eşitsizliğin en geniş tanım kümesi, $A \ge 0$ olan kümenin bir alt kümesidir (@def:dom-natural).

::: proposition prop:sgn-sqrt (Karekök içeren eşitsizlikler)
$A$ ve $B$ birer sayı olsun.

1. Ancak ve ancak $A \ge 0$, $B > 0$ ve $A < B^2$ ise $\sqrt{A} < B$ olur.
2. Ancak ve ancak $B < 0$ ve $A \ge 0$ ise ya da $B \ge 0$ ve $A > B^2$ ise $\sqrt{A} > B$ olur.
:::

::: proof
1\. madde. $\sqrt{A} < B$ olsun. O zaman $\sqrt{A}$'nın bir değeri vardır, dolayısıyla $A \ge 0$ ve $B > \sqrt{A} \ge 0$ olur. $\sqrt{A}$ ve $B$ negatif olmadığından, @prop:sgn-square gereği $A = (\sqrt{A})^2 < B^2$ olur. Şimdi $A \ge 0$, $B > 0$ ve $A < B^2$ olsun. O zaman iki sayı da negatif olmadan $(\sqrt{A})^2 < B^2$ olur ve @prop:sgn-square, $\sqrt{A} < B$ sonucunu verir.

2\. madde. $\sqrt{A} > B$ olsun. O zaman $A \ge 0$ olur. $B < 0$ ise ilk durumdayız. $B \ge 0$ ise iki taraf da negatif değildir ve @prop:sgn-square, $A > B^2$ sonucunu verir. Şimdi karşıtı. $B < 0$ ve $A \ge 0$ ise $\sqrt{A} \ge 0 > B$ olur. $B \ge 0$ ve $A > B^2$ ise $A > 0$ olur ve $B \ge 0$, $\sqrt{A} \ge 0$ iken $B^2 < (\sqrt{A})^2$ olur. @prop:sgn-square gereği $B < \sqrt{A}$ olur.
:::

::: example ex:sgn-sqrt-greater (Karekök grafiği doğrunun yukarısında)
$\sqrt{x + 2} > x$ eşitsizliğini çözün.

@prop:sgn-sqrt önermesinin 2. maddesini $A = x + 2$ ve $B = x$ ile kullanırız.

$x < 0$ durumu. $x + 2 \ge 0$ olmalıdır, dolayısıyla bu durum $-2 \le x < 0$ verir.

$x \ge 0$ durumu. $x + 2 > x^2$ olmalıdır, yani $x^2 - x - 2 < 0$, ya da $(x - 2)(x + 1) < 0$. @prop:dom-two-factors gereği bu, $-1 < x < 2$ demektir. $x \ge 0$ ile birlikte bu durum $0 \le x < 2$ verir.

Çözüm kümesi birleşimdir: $[-2, 2)$. @fig:sgn-sqrt iki grafiği gösteriyor.
:::

::: figure fig:sgn-sqrt {fig=s17-sgn-sqrt width=0.75}
$y = \sqrt{x + 2}$ grafiği $(-2, 0)$ noktasında başlar ve $[-2, 2)$ üzerinde $y = x$ doğrusunun yukarısındadır. $(2, 2)$ noktasında kesişirler. $[-2, -1]$ üzerinde doğru $x$ ekseninin altındadır ve iki tarafın karesini hemen alırsak çözümün bu parçası kaybolur.
:::

::: example ex:sgn-sqrt-less (Bir doğrunun altındaki kök)
$\sqrt{6 - x} < x$ eşitsizliğini çözün.

@prop:sgn-sqrt önermesinin 1. maddesini $A = 6 - x$ ve $B = x$ ile kullanırız. $6 - x \ge 0$ olmalıdır, yani $x \le 6$, ve $x > 0$ olmalıdır. Ayrıca $6 - x < x^2$ olmalıdır, yani $x^2 + x - 6 > 0$, ya da $(x + 3)(x - 2) > 0$. Bu, $x < -3$ ya da $x > 2$ demektir. Üç koşul birlikte $2 < x \le 6$ verir. Deneme olarak $x = 6$ için $\sqrt{0} = 0 < 6$ bulunur, bu doğrudur.
:::

::: pitfall pit:sgn-squaring (Negatif olabilen bir tarafın karesini almak)
$\sqrt{x + 2} > x$ eşitsizliğinin iki tarafının karesini hemen alırsak $x + 2 > x^2$ elde ederiz ve çözüm kümesi $(-1, 2)$ olur. Bu, $[-2, -1]$ içindeki çözümleri kaybeder; örneğin $x = -2$ için $\sqrt{0} = 0 > -2$ doğrudur. Orada kare almaya izin yoktu, çünkü sağ taraf $x$ negatifti (@ex:sgn-square-non). Aynı hata ters yönde de görülür: $x^2 > 4$ eşitsizliğinden $x > 2$ sonucuna gitmek $x = -3$'ü kaybeder. Doğru adım $\lvert x \rvert > 2$'dir, yani $x < -2$ ya da $x > 2$.
:::

::: check chk:sgn-abs-roots
1. $\lvert x - 2 \rvert \le \lvert x + 4 \rvert$ eşitsizliğini çözün.
2. $\lvert x + 1 \rvert > 2x$ eşitsizliğini çözün.
3. $\sqrt{2x + 3} < x$ eşitsizliğini çözün.
:::
