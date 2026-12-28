---
title: Baş katsayı 1 olmadığında
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/03-cs-leading.md
source_hash: "cbbab51d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 2'deki teorem $x^2$ ile başlar. Pek çok polinom $2x^2$ ya da $-x^2$ ya da $\frac{1}{2}x^2$ ile başlar. $2x^2 + 12x + 5$ polinomunda tam kareye tamamlama yapabilir miyiz?

## Baş katsayıyı dışarı alın

Fikir, baş katsayıyı ilk iki terimden dışarı almaktır. O zaman parantez $x^2$ ile başlar ve Kısım 2 uygulanır:
$$ 2x^2 + 12x + 5 = 2\left(x^2 + 6x\right) + 5. $$
Parantezin içinde tam kareye tamamlama yapın: $x^2 + 6x = (x + 3)^2 - 9$. Böylece
$$ 2x^2 + 12x + 5 = 2\left[(x + 3)^2 - 9\right] + 5 = 2(x + 3)^2 - 18 + 5 = 2(x + 3)^2 - 13. $$
Parantezden çıkan sayıya dikkat edin. Parantezin içindeki $-9$, 2 ile çarpılır, bu yüzden dışarıda $-18$ olur. @fig:cs-two-squares bu adımı alanlarla gösteriyor.

::: figure fig:cs-two-squares {fig=s15-cs-two-squares width=0.85}
$2x^2 + 12x$ alanı, $x^2 + 6x$ alanının iki kopyası olarak. Her kopyada kenarı $x$ olan bir kare ve $3 \times x$ boyutlarında iki şerit vardır, kenarı $3$ olan köşe karesi boştur. Kenarı $x + 3$ olan iki tam kare için $2 \cdot 9 = 18$ daha gerekir, bu yüzden $2x^2 + 12x = 2(x + 3)^2 - 18$.
:::

Şekilde $2x^2 + 12x$ alanı, $x^2 + 6x$ alanının iki kopyasıdır. Her kopyanın, kenarı $x + 3$ olan tam kare olması için 9 alanlı bir köşesi eksiktir. Yani iki köşe eksiktir ve birlikte alanları 18'dir.

## Genel biçim

Aynı adımlar her ikinci dereceden polinom için işe yarar. $a \ne 0$ olsun. İlk iki terimden $a$'yı dışarı alın:
$$ ax^2 + bx + c = a\left(x^2 + \frac{b}{a}x\right) + c. $$
$\frac{b}{a}$'nın yarısı $\frac{b}{2a}$'dır. Parantezin içinde tam kareye tamamlama yapın ve parantezi açın. Sonuç, bir sonraki önermedir.

::: proposition prop:cs-general-form ($ax^2 + bx + c$ ifadesinin tam kareye tamamlanmış hâli)
$a$, $b$ ve $c$, $a \ne 0$ olan sayılar olsun. Şunu alın:
$$ h = -\frac{b}{2a} \quad\text{ve}\quad k = c - \frac{b^2}{4a}. $$
O zaman her $x$ sayısı için
$$ ax^2 + bx + c = a(x - h)^2 + k. $$ {#eq:cs-general}
:::

::: proof
| Adım | Gerekçe |
|---|---|
| $ax^2 + bx + c = a\left(x^2 + \frac{b}{a}x\right) + c$ | dağılma özelliği, $a \ne 0$ olduğundan $a \cdot \frac{b}{a} = b$ |
| $= a\left[\left(x + \frac{b}{2a}\right)^2 - \frac{b^2}{4a^2}\right] + c$ | @thm:cs-complete, $b$ yerine $\frac{b}{a}$ konarak |
| $= a\left(x + \frac{b}{2a}\right)^2 - \frac{b^2}{4a} + c$ | dağılma özelliği, $a \cdot \frac{b^2}{4a^2} = \frac{b^2}{4a}$ |
| $= a(x - h)^2 + k$ | $x + \frac{b}{2a} = x - h$ ve $c - \frac{b^2}{4a} = k$ |
:::

$a(x - h)^2 + k$ ifadesine $ax^2 + bx + c$ polinomunun *tam kareye tamamlanmış biçimi* diyoruz. Parantezi $x + h$ diye değil $x - h$ diye yazarız, çünkü o zaman $h$, parantezin 0 olduğu sayıdır. Bölüm 9 bu biçimi grafik çizmek için kullanır. Orada bu biçim tepe noktası biçimi adını alır.

$k$ sayısının, Bölüm 8'de önem kazanacak ikinci bir biçimi vardır:
$$ k = c - \frac{b^2}{4a} = \frac{4ac - b^2}{4a} = -\frac{b^2 - 4ac}{4a}. $$
$b^2 - 4ac$ sayısı bu cildin geri kalanında tekrar tekrar karşımıza çıkar.

::: example ex:cs-general
(a) $3x^2 - 12x + 7 = 3\left(x^2 - 4x\right) + 7 = 3\left[(x - 2)^2 - 4\right] + 7 = 3(x - 2)^2 - 5$.

(b) $-x^2 + 4x + 1 = -\left(x^2 - 4x\right) + 1 = -\left[(x - 2)^2 - 4\right] + 1 = -(x - 2)^2 + 5$.

(c) $2x^2 + 3x - 2 = 2\left(x^2 + \frac{3}{2}x\right) - 2 = 2\left[\left(x + \frac{3}{4}\right)^2 - \frac{9}{16}\right] - 2 = 2\left(x + \frac{3}{4}\right)^2 - \frac{25}{8}$.

\(c) sonucunu @prop:cs-general-form formülleriyle kontrol edin: $h = -\frac{3}{4}$ ve $k = -2 - \frac{9}{8} = -\frac{25}{8}$.
:::

\(b) örneğinde baş katsayı $-1$'dir. Parantezin önündeki eksi işareti içerideki her terimin işaretini değiştirir, bu yüzden $-\left[(x - 2)^2 - 4\right] = -(x - 2)^2 + 4$.

::: pitfall pit:cs-forget-a
$a$'yı dışarı aldıktan sonra, parantezin içinde çıkardığımız $\left(\frac{b}{2a}\right)^2$ sayısı dışarıda $a$ ile çarpılır. (a) örneğinde $3\left[(x - 2)^2 - 4\right] + 7$ ifadesi $3(x - 2)^2 - 12 + 7$ eder, $3(x - 2)^2 - 4 + 7$ değil. $x = 0$ denemesi hatayı bulur: polinom 7 verir, yanlış biçim ise $3 \cdot 4 + 3 = 15$ verir.
:::

## Biçim tektir

İki farklı öğrenci aynı polinomun iki farklı tam kareye tamamlanmış biçimini bulabilir mi, üstelik ikisi de doğru olabilir mi? Hayır. $h$ ve $k$ sayılarını polinom belirler.

::: proposition prop:cs-unique (Tam kareye tamamlanmış biçim tektir)
$a \ne 0$ olsun. Her $x$ sayısı için $a(x - h)^2 + k = a(x - h')^2 + k'$ ise $h = h'$ ve $k = k'$ olur.
:::

::: proof
Eşitlikte $x = h$ alın. Sol taraf $a \cdot 0 + k = k$ olur, yani
$$ k = a(h - h')^2 + k'. $$
$x = h'$ alın. Sağ taraf $k'$ olur, yani
$$ a(h' - h)^2 + k = k'. $$
İki eşitliği toplayın. $(h' - h)^2 = (h - h')^2$ olduğundan bu, $k + k' = 2a(h - h')^2 + k + k'$ verir, yani $2a(h - h')^2 = 0$. $a \ne 0$ olduğundan sıfır çarpım özelliği $(h - h')^2 = 0$ verir, yani $h = h'$. Sonra ilk eşitlik $k = k'$ verir.
:::

Demek ki tam kareye tamamlanmış biçim, polinomun bir özelliğidir; hesaplama yolumuzun değil. $a(x - h)^2 + k$ biçimiyle biten her yöntem, @prop:cs-general-form ile aynı $h$ ve $k$ sayılarına ulaşır.

## Bir denklemde a'ya bölmek

Bir denklemde bir seçeneğimiz daha var. $a \ne 0$ olduğundan iki tarafı da $a$'ya bölebilir ve $x^2$ ile başlayan bir denklem elde edebiliriz. Örneğin
$$ 2x^2 + 12x + 5 = 0 \quad\text{ve}\quad x^2 + 6x + \frac{5}{2} = 0 $$
denklemlerinin çözümleri aynıdır, çünkü iki taraf da 2 ile çarpılınca ya da bölününce her biri ötekinden elde edilir.

::: pitfall pit:cs-divide-expression
$a$'ya yalnızca bir denklemde bölün, bir ifadede asla bölmeyin. $2x^2 + 12x + 5$ ve $x^2 + 6x + \frac{5}{2}$ polinomları eşit değildir: $x = 0$ için birincisi 5, ikincisi $\frac{5}{2}$ olur. Sağ tarafı 0 olan denklemlerin çözümleri aynıdır ama ifadelerin değerleri farklıdır.
:::

::: check chk:cs-leading
1. $a(x - h)^2 + k$ biçiminde yazın: (a) $2x^2 + 8x + 1$ (b) $-x^2 + 6x$ (c) $3x^2 - 3x + 1$.
2. @prop:cs-general-form ile $5x^2 - 20x + 23$ için $h$ ve $k$ değerlerini bulun.
3. Bir öğrenci $2x^2 - 4x + 5 = 2(x - 1)^2 + 4$ buluyor. $x = 0$ ile deneyin ve hatayı düzeltin.
4. $c$ hangi sayı olursa $4x^2 + 12x + c$ ifadesi $4\left(x + \frac{3}{2}\right)^2$ ifadesine eşit olur?
:::
