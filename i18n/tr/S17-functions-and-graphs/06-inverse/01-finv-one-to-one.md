---
title: "Bire bir fonksiyonlar"
source: content/S17-functions-and-graphs/06-inverse/01-finv-one-to-one.md
source_hash: "0c12b949"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir makine, her çıktı yalnızca tek bir girdiden geliyorsa tersine çalışabilir. O zaman çıktı bize girdiyi söyler. Bu kısımda bu özelliğe ad veriyoruz ve onu sınamanın iki yolunu öğreniyoruz: cebirle ve grafikle.

## Farklı girdiler, farklı çıktılar

::: definition def:finv-one-to-one (Bire bir)
Farklı girdiler farklı çıktılar veriyorsa $f$ fonksiyonu bire birdir: $f$'nin tanım kümesindeki her $x_1$ ve $x_2$ için $x_1 \ne x_2$ ise $f(x_1) \ne f(x_2)$.
:::

Bir **bire bir fonksiyon** aynı değeri iki kez almaz. Tanımdaki koşulun denk bir biçimi vardır ve çoğu zaman kullanması daha kolaydır: $f(x_1) = f(x_2)$ ise $x_1 = x_2$. İki biçim aynı şeyi söyler. İkinci biçim, F1'in diliyle birincinin karşıt tersidir.

$f$'nin bire bir olduğunu ispatlamak için $f(x_1) = f(x_2)$ eşitliğinden başlarız ve $x_1 = x_2$ olduğunu gösteririz. $f$'nin bire bir olmadığını ispatlamak için tek bir örnek yeter: aynı çıktıyı veren iki farklı girdi.

::: example ex:finv-test (Cebirle üç sınama)
(a) $f(x) = 2x + 3$ bire birdir. $2x_1 + 3 = 2x_2 + 3$ olsun. 3'ü çıkarın ve 2'ye bölün: $x_1 = x_2$.

(b) $g(x) = x^2$ bire bir değildir, çünkü $g(-3) = 9 = g(3)$ ve $-3 \ne 3$.

(c) $x \ne 1$ olmak üzere $h(x) = \frac{1}{x - 1}$ bire birdir. $\frac{1}{x_1 - 1} = \frac{1}{x_2 - 1}$ olsun. İki taraf da 0 değildir, bu yüzden çarpmaya göre terslerini alabiliriz: $x_1 - 1 = x_2 - 1$ ve $x_1 = x_2$.
:::

Küp fonksiyonu için bir çarpanlara ayırma gerekir.

::: proposition prop:finv-cube (Küp fonksiyonu bire birdir)
Tanım kümesi $\mathbb{R}$ olan $x \mapsto x^3$ fonksiyonu bire birdir.
:::

::: proof
$x_1^3 = x_2^3$ olsun. O zaman $0 = x_1^3 - x_2^3 = (x_1 - x_2)(x_1^2 + x_1 x_2 + x_2^2)$ olur. İkinci çarpan şudur:
$$ x_1^2 + x_1 x_2 + x_2^2 = \left(x_1 + \frac{x_2}{2}\right)^2 + \frac34 x_2^2. $$
Bu, iki karenin toplamıdır. Bu yüzden yalnızca $x_2 = 0$ ve $x_1 + \frac{x_2}{2} = 0$ olduğunda, yani $x_1 = x_2 = 0$ olduğunda 0 olur. Demek ki ya birinci çarpan 0'dır ya da $x_1 = x_2 = 0$'dır. Her iki durumda da $x_1 = x_2$ olur.
:::

## Yatay doğru testi

Grafikte bir $c$ çıktısı bir yüksekliktir. Çıktısı $c$ olan girdiler, grafiğin $y = c$ yatay doğrusuyla buluştuğu noktaların birinci koordinatlarıdır. Bundan cetvelle yapılan bir test çıkar.

::: theorem thm:finv-horizontal-line (Yatay doğru testi)
Bir $f$ fonksiyonu, ancak ve ancak her yatay doğru $f$'nin grafiğiyle en çok bir noktada buluşursa bire birdir.
:::

::: proof
$f$ bire bir olsun ve $y = c$ doğrusu grafikle $(x_1, c)$ ve $(x_2, c)$ noktalarında buluşsun. O zaman $f(x_1) = c = f(x_2)$ olur, dolayısıyla $x_1 = x_2$ ve iki nokta aynıdır.

Tersine, her yatay doğru grafikle en çok bir noktada buluşsun ve $f(x_1) = f(x_2) = c$ olsun. $(x_1, c)$ ve $(x_2, c)$ noktaları grafik üzerinde ve $y = c$ doğrusu üzerindedir. Bu yüzden aynı noktadır ve $x_1 = x_2$ olur.
:::

@thm:dom-vertical-line teoremindeki düşey doğru testi, bir eğrinin bir fonksiyonun grafiği olup olmadığına karar verir. Yatay doğru testi ise bir fonksiyonun bire bir olup olmadığına karar verir. @fig:finv-hline her iki durumu gösteriyor. Her yatay doğru $y = x^3$ grafiğiyle yalnızca bir kez buluşur. $y = 4$ doğrusu $y = x^2$ parabolüyle $x = -2$ ve $x = 2$ noktalarında iki kez buluşur.

::: figure fig:finv-hline {fig=s17-finv-hline width=1}
(a) Her yatay doğru $y = x^3$ grafiğiyle bir kez buluşur, bu yüzden küp fonksiyonu bire birdir. (b) $y = 4$ doğrusu $y = x^2$ grafiğiyle $(-2, 4)$ ve $(2, 4)$ noktalarında buluşur, bu yüzden kare fonksiyonu bire bir değildir.
:::

## Artan ve azalan fonksiyonlar

Soldan sağa doğru sürekli yükselen bir grafik yatay doğru testini geçer: bir yüksekliğe ulaştıktan sonra o yüksekliğin üstüne çıkar ve bir daha dönmez. Bunu kesin bir dille söyleyelim.

::: definition def:finv-monotone (Artan ve azalan)
$I$, $f$'nin tanım kümesinde bir sayı kümesi olsun. $I$ içindeki her $x_1$ ve $x_2$ için $x_1 < x_2$ ise $f(x_1) < f(x_2)$ oluyorsa $f$ fonksiyonu $I$ üzerinde artandır. $x_1 < x_2$ ise $f(x_1) > f(x_2)$ oluyorsa $I$ üzerinde azalandır.
:::

**Artan fonksiyon**, bütün tanım kümesi üzerinde artan olan fonksiyondur. **Azalan fonksiyon** da bütün tanım kümesi üzerinde azalan olan fonksiyondur. Örneğin $2x + 3$ artandır, $-x + 5$ azalandır. $mx + b$ doğrusal fonksiyonu $m > 0$ iken artan, $m < 0$ iken azalandır, $m = 0$ iken ikisi de değildir.

::: proposition prop:finv-square-increasing (0'ın her iki yanında kare fonksiyonu)
$x \mapsto x^2$ fonksiyonu $[0, \infty)$ üzerinde artan, $(-\infty, 0]$ üzerinde azalandır.
:::

::: proof
$0 \le x_1 < x_2$ olsun. O zaman $x_2^2 - x_1^2 = (x_2 - x_1)(x_2 + x_1)$ olur. Birinci çarpan pozitiftir. İkinci çarpan da $x_2 > 0$ olduğu için pozitiftir. Bu yüzden $x_1^2 < x_2^2$ olur.

$x_1 < x_2 \le 0$ olsun. O zaman $-x_1 > -x_2 \ge 0$ olur ve birinci kısım $(-x_2)^2 < (-x_1)^2$ verir, yani $x_2^2 < x_1^2$.
:::

::: proposition prop:finv-monotone (Artan fonksiyonlar bire birdir)
Tanım kümesi üzerinde artan bir fonksiyon bire birdir. Tanım kümesi üzerinde azalan bir fonksiyon da bire birdir.
:::

::: proof
$f$ artan olsun ve $x_1 \ne x_2$ tanım kümesinde olsun. Bunlardan biri daha küçüktür. $x_1 < x_2$ ise $f(x_1) < f(x_2)$ olur. $x_2 < x_1$ ise $f(x_2) < f(x_1)$ olur. Her iki durumda da $f(x_1) \ne f(x_2)$ olur. Azalan fonksiyonlar için ispat, değerler arasındaki eşitsizliklerin yönü ters çevrilerek aynıdır.
:::

::: example ex:finv-sum-increasing (Artan fonksiyonların toplamı)
$f(x) = x^3 + x$ fonksiyonunun bire bir olduğunu gösterin.

$x_1 < x_2$ olsun. @prop:finv-cube ispatındaki gibi $x_2^3 - x_1^3 = (x_2 - x_1)(x_1^2 + x_1 x_2 + x_2^2)$ olur. Birinci çarpan pozitiftir. İkinci çarpan da pozitiftir, çünkü yalnızca $x_1 = x_2 = 0$ iken 0 olur. Bu yüzden $x_1^3 < x_2^3$ olur ve küp fonksiyonu artandır. Ayrıca $x_1 < x_2$'dir. İki eşitsizliği toplayın: $x_1^3 + x_1 < x_2^3 + x_2$. Demek ki $f$ artandır ve @prop:finv-monotone gereğince bire birdir.
:::

::: pitfall pit:finv-monotone-converse (Bire bir ama artan değil)
@prop:finv-monotone önermesinin karşıtı yanlıştır. $x \ne 0$ olmak üzere $h(x) = \frac1x$ fonksiyonu, @ex:finv-test içindeki aynı gerekçeyle bire birdir. $(-\infty, 0)$ üzerinde ve $(0, \infty)$ üzerinde azalandır. Ama bütün tanım kümesi üzerinde azalan değildir: $-1 < 1$ ve $h(-1) = -1 < 1 = h(1)$. Artan da değildir, çünkü $1 < 2$ ve $h(1) > h(2)$.
:::

::: check chk:finv-one-to-one
1. Bu fonksiyonlardan hangileri bire birdir? Bir ispat ya da aynı çıktıyı veren iki girdi verin: $5 - 3x$, $x^2 - 2x$, $\frac{2}{x + 4}$ ve $|x - 1|$.
2. $a \ne 0$ olmak üzere $y = ax^2 + bx + c$ parabolünün $\mathbb{R}$ üzerinde neden hiçbir zaman bire bir olmadığını yatay doğru testiyle açıklayın.
3. $f(x) = (x - 2)^2$ fonksiyonunun $[2, \infty)$ üzerinde artan olduğunu gösterin.
:::
