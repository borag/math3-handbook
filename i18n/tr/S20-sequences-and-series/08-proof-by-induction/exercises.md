---
title: Alıştırmalar
source: content/S20-sequences-and-series/08-proof-by-induction/exercises.md
source_hash: "ffea05a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dmn-write {level=1}
Her önerme için $P(1)$, $P(n)$ ve $P(n + 1)$ önermelerini eksiksiz yazın. (a) $1 + 5 + 9 + \dots + (4n - 3) = n(2n - 1)$. (b) $7^n - 1$ sayısı 6'ya bölünebilir. (c) $3^n \ge 2n + 1$.
:::

::: exercise exr:dmn-three-step {level=1}
Her $n \ge 1$ doğal sayısı için $1 + 4 + 7 + \dots + (3n - 2) = \frac{n(3n - 1)}{2}$ olduğunu tümevarımla ispatlayın.
:::

::: exercise exr:dmn-product {level=1}
$\left(1 + \frac11\right)\left(1 + \frac12\right)\left(1 + \frac13\right)$ çarpımını hesaplayın, böyle $n$ çarpanın çarpımı için bir formül tahmin edin ve bunu tümevarımla ispatlayın.
:::

::: exercise exr:dmn-find-error {level=1}
Linh, $2 + 4 + \dots + 2n = n(n + 1)$ eşitliğini ispatlamak istiyor. Adımı şöyle: “$2 + 4 + \dots + 2n + 2(n + 1) = (n + 1)(n + 2)$. Her iki taraftan $2(n + 1)$ çıkaralım: $2 + 4 + \dots + 2n = (n + 1)(n + 2) - 2(n + 1) = n(n + 1)$ ve bu doğrudur.” Burada ne yanlış? Doğru bir adım yazın.
:::

::: exercise exr:dmn-neighbours {level=2}
Her $n \ge 1$ için $1 \cdot 2 + 2 \cdot 3 + \dots + n(n + 1) = \frac{n(n + 1)(n + 2)}{3}$ olduğunu ispatlayın.
:::

::: exercise exr:dmn-guess-thirds {level=2}
$S_n = \frac1{1 \cdot 4} + \frac1{4 \cdot 7} + \dots + \frac1{(3n - 2)(3n + 1)}$ toplamını $n = 1, 2, 3$ için hesaplayın. @ex:dmn-guess örneğindeki gibi bir formül tahmin edin ve bunu tümevarımla ispatlayın.
:::

::: exercise exr:dmn-six {level=2}
Her $n \ge 1$ için $n^3 + 5n$ sayısının 6'ya bölünebildiğini ispatlayın. $n(n + 1)$ sayısının çift olduğunu kullanabilirsiniz.
:::

::: exercise exr:dmn-cubes {level=2}
$2^n > n^3$ eşitsizliğinin $n = 9$ için yanlış, $n = 10$ için doğru olduğunu gösterin. Bunun her $n \ge 10$ için doğru olduğunu ispatlayın. $n \ge 10$ için $\left(\frac{n + 1}{n}\right)^3 < 2$ olduğunu kullanın.
:::

::: exercise exr:dmn-recursive {level=2}
Bir dizide $a_1 = 2$ ve $n \ge 1$ için $a_{n + 1} = 3a_n - 2$ olsun. $a_2, a_3, a_4$ terimlerini hesaplayın. $a_n = 3^{n - 1} + c$ biçiminde bir formül tahmin edin ve bunu tümevarımla ispatlayın.
:::

::: exercise exr:dmn-fib-bound {level=2}
$F_n$ Fibonacci sayıları olmak üzere, her $n \ge 1$ için $F_n < 2^n$ olduğunu ispatlayın. İki başlangıç adımı kullanın: $n = 1$ ve $n = 2$. Adımda $n$ ve $n + 1$ değerlerinden $n + 2$ değerine geçin.
:::

::: exercise exr:dmn-lines {level=2}
Düzlemde, hiçbir ikisi paralel olmayan ve hiçbir üçü aynı noktadan geçmeyen $n$ doğru çizin. Bu doğruların düzlemi $1 + \frac{n(n + 1)}{2}$ bölgeye ayırdığını gösterin. Adımda, eski doğruların yeni doğruyu kaç parçaya ayırdığını sayın.
:::

::: exercise exr:dmn-coins {level=2}
Madenî paraların değerleri 3 ve 5'tir. 8 ya da daha büyük her doğal sayı değerindeki tutarın bu paralarla ödenebileceğini gösterin. 8, 9 ve 10 olmak üzere üç başlangıç adımıyla @thm:dmn-strong teoremini kullanın ve $n - 2$ değerinden $n + 1$ değerine geçin.
:::

::: exercise exr:dmn-binary {level=3}
Her $n \ge 1$ doğal sayısının, $13 = 8 + 4 + 1$ gibi, 2'nin farklı kuvvetlerinin toplamı olduğunu ispatlayın. @thm:dmn-strong teoremini kullanın ve 2'nin $n$'yi aşmayan en büyük kuvvetinden yararlanın.
:::

::: exercise exr:dmn-fib-add {level=3}
$m \ge 1$ sabit olsun ve $F_0 = 0$ olsun. Her $n \ge 1$ için $F_{m + n} = F_{m - 1}F_n + F_m F_{n + 1}$ olduğunu ispatlayın. Önce $m = 3$ ve $n = 4$ için kontrol edin.
:::

::: exercise exr:dmn-all-equal {level=3}
Hatayı bulun. “$P(n)$ şu olsun: $a$ ve $b$, 1 ya da daha büyük doğal sayılarsa ve bunların büyüğü $n$ ise $a = b$ olur. $P(1)$ doğrudur, çünkü o zaman $a = b = 1$. $P(n)$'yi varsayalım ve $a$ ile $b$'nin büyüğü $n + 1$ olsun. O zaman $a - 1$ ile $b - 1$'in büyüğü $n$ olur, dolayısıyla $P(n)$ ile $a - 1 = b - 1$ ve $a = b$ bulunur. Demek ki bütün doğal sayılar eşittir.”
:::

::: exercise exr:dmn-squares-bound {level=3}
$1 + \frac14 + \frac19 + \dots + \frac1{n^2} < 2$ eşitsizliğini tümevarımla ispatlamayı deneyin ve adımın neden başarısız olduğunu görün. Sonra daha güçlü olan şu önermeyi ispatlayın: her $n \ge 1$ için $1 + \frac14 + \dots + \frac1{n^2} \le 2 - \frac1n$.
:::

## Konuşalım

1. Dominolar neden iki koşula da ihtiyaç duyar? Başlangıç adımı doğru olan yanlış bir önerme için ve tümevarım adımı doğru olan yanlış bir önerme için birer domino sırası kurun.
2. Tümevarım bir formülü ispatlar ama onu bulmaz. Bu bölümdeki formüller nereden geldi?
3. @exr:dmn-squares-bound alıştırmasında daha güçlü olan önermeyi ispatlamak, daha zayıf olandan daha kolaydır. Bu nasıl olabilir?
