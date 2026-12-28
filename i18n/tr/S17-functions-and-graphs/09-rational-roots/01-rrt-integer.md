---
title: Tam sayı kökler
source: content/S17-functions-and-graphs/09-rational-roots/01-rrt-integer.md
source_hash: "06a785a0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f(x) = x^3 - 7x - 6$ polinomunun tam sayı köklerini arayın. $r$ tam sayısının bir kök olduğunu varsayın. O zaman $r^3 - 7r - 6 = 0$ olur, yani
$$ r\left(r^2 - 7\right) = 6. $$
$r^2 - 7$ bir tam sayıdır, bu yüzden $r$, 6'nın bir böleni olur. 6'nın bölenleri $\pm 1$, $\pm 2$, $\pm 3$ ve $\pm 6$'dır. Kök olabilecek tam sayılar yalnızca bu sekiz sayıdır ve onları deneriz:
$$ f(-1) = -1 + 7 - 6 = 0, \qquad f(-2) = -8 + 14 - 6 = 0, \qquad f(3) = 27 - 21 - 6 = 0. $$
Demek ki $-1$, $-2$ ve 3 köktür. Derece 3 olduğu için @thm:rft-at-most-n gereğince başka kök yoktur ve $f(x) = (x + 1)(x + 2)(x - 3)$ olur. @fig:rrt-integer grafiği gösteriyor. Bu kısımda bu düşünceyi, katsayıları tam sayı olan her polinom için işler hâle getiriyoruz.

::: figure fig:rrt-integer {fig=s17-rrt-integer width=0.8}
$f(x) = x^3 - 7x - 6$ fonksiyonunun grafiği. $x$ ekseni üzerinde 6'nın $-3$'ten 3'e kadar olan bölenleri ($-3$ ve 3 dâhil) işaretlenmiştir. Grafik ekseni $-2$, $-1$ ve 3'te keser. 2 böleninde değer $f(2) = -12$'dir, bu yüzden 2 kök değildir.
:::

## Tam sayı katsayılı polinomlar

Bu bölümde polinom için $f$ harfini kullanırız. $p$ ve $q$ harfleri bir kesrin payı ve paydası içindir.

::: definition def:rrt-integer-poly (Tam sayı katsayılı polinom)
Bütün $a_n, a_{n-1}, \ldots, a_1, a_0$ katsayıları tam sayı olan şu biçimdeki polinoma **tam sayı katsayılı polinom** denir:
$$ f(x) = a_nx^n + a_{n-1}x^{n-1} + \cdots + a_1x + a_0 $$
:::

Örneğin $2x^3 + 3x^2 - 8x + 3$, $x^2 - 2$ ve $x^3 - 7x - 6$ polinomlarının katsayıları tam sayıdır. $x^2 - \frac{5}{2}x + 1$ ve $x^2 - \sqrt{2}\,x$ polinomlarının katsayıları tam sayı değildir.

Katsayıları rasyonel olan bir polinomu, katsayıları tam sayı olan bir polinoma çevirmek kolaydır. Onu katsayılarının ortak paydasıyla çarpın. Örneğin,
$$ 6\left(x^2 - \tfrac{5}{6}x + \tfrac{1}{6}\right) = 6x^2 - 5x + 1. $$
Bir $a$ sayısı, ancak ve ancak $6f$'nin kökü ise $f$'nin köküdür, çünkü $6f(a) = 0$ eşitliği ancak ve ancak $f(a) = 0$ ise sağlanır. Yani iki polinomun kökleri aynıdır. Bu yüzden bu bölümün her sonucu, bu ilk adımdan sonra katsayıları rasyonel olan polinomlar için de geçerlidir.

Tam sayı katsayılı bir polinomun bir tam sayıdaki değeri bir tam sayıdır, çünkü tam sayıların toplamı ve çarpımı tam sayıdır.

## Tam sayı kökler teoremi

Açılıştaki örneğin düşüncesi, tam sayı katsayılı her polinom için işler. Sabit terimi bir tarafa alın ve diğer terimlerden $r$ çarpanını dışarı çıkarın.

::: theorem thm:rrt-integer (Tam sayı kökler sabit terimi böler)
$f(x) = a_nx^n + \cdots + a_1x + a_0$, $n \ge 1$ ve $a_0 \ne 0$ olan tam sayı katsayılı bir polinom olsun. Bir $r$ tam sayısı $f$'nin kökü ise $r$, $a_0$'ı böler.
:::

::: proof
$f(r) = 0$ eşitliğinden şunu buluruz:
$$ a_0 = -\left(a_nr^n + a_{n-1}r^{n-1} + \cdots + a_1r\right) = -r\left(a_nr^{n-1} + a_{n-1}r^{n-2} + \cdots + a_1\right). $$
Son parantezdeki sayı bir tam sayıdır, çünkü tam sayılardan toplama ve çarpmayla elde edilir. Ona $m$ deyin. O zaman $a_0 = -rm = r \cdot (-m)$ olur, yani $r$, $a_0$'ı böler.
:::

Teorem $a_0 \ne 0$ ister. $a_0 = 0$ ise 0 bir köktür ve $x$ bir çarpandır: $f(x) = x\,g(x)$. Her tam sayı 0'ı böler, bu yüzden teorem bir bilgi vermez. Bu durumda $x$ çarpanını olabildiğince çok kez dışarı çıkarırız ve teoremi bölüm için kullanırız. Örneğin $x^4 - 3x^3 + 2x^2 = x^2\left(x^2 - 3x + 2\right)$ olur ve bölümün tam sayı kökleri 2'yi böler.

::: example ex:rrt-integer-examples (Tam sayı kökleri bulmak)
(a) $f(x) = x^4 - 5x^2 + 4$ olsun. Bir tam sayı kök 4'ü böler, yani $\pm 1$, $\pm 2$ ve $\pm 4$ sayılarından biridir. Yalnızca çift kuvvetler var, bu yüzden $f(-r) = f(r)$ olur. Burada $f(1) = 1 - 5 + 4 = 0$, $f(2) = 16 - 20 + 4 = 0$ ve $f(4) = 256 - 80 + 4 = 180$'dir. Demek ki tam sayı kökler $\pm 1$ ve $\pm 2$'dir. Bunlar 4. dereceden bir polinomun dört köküdür, bu yüzden
$$ x^4 - 5x^2 + 4 = (x - 1)(x + 1)(x - 2)(x + 2). $$

(b) $f(x) = x^3 + 2x^2 + 3x + 6$ olsun. Bir tam sayı kök 6'yı böler. Bütün katsayılar pozitiftir, bu yüzden her $r > 0$ için $f(r) > 0$ olur ve yalnızca negatif bölenleri deneriz. Burada $f(-1) = -1 + 2 - 3 + 6 = 4$ ve $f(-2) = -8 + 8 - 6 + 6 = 0$'dır. $x + 2$'ye Horner yöntemiyle bölme şunu verir:
$$ x^3 + 2x^2 + 3x + 6 = (x + 2)\left(x^2 + 3\right). $$
$x^2 + 3$ bölümü en az 3'tür, bu yüzden kökü yoktur. Demek ki tek kök $-2$'dir.
:::

## Listede kök olmadığında

Listede hiç kök bulunmayabilir. O zaman polinomun tam sayı kökü yoktur ama başka kökleri olabilir.

::: example ex:rrt-no-integer (Tam sayı kök yok)
$f(x) = x^2 - 2$ olsun. Bir tam sayı kök 2'yi böler, yani $\pm 1$ ve $\pm 2$ sayılarından biridir. Ama
$$ f(\pm 1) = 1 - 2 = -1, \qquad f(\pm 2) = 4 - 2 = 2. $$
Hiçbir değer 0 değildir, bu yüzden $x^2 - 2$ polinomunun tam sayı kökü yoktur. @fig:rrt-no-integer içindeki grafik yine de $x$ eksenini $\pm\sqrt{2}$'de iki kez keser. Demek ki $\sqrt{2}$ bir tam sayı değildir. Bunu zaten biliyorduk, çünkü $1 < \sqrt{2} < 2$'dir. Kısım 4'te aynı yöntem çok daha fazlasını ispatlar: $\sqrt{2}$ bir kesir de değildir.
:::

::: figure fig:rrt-no-integer {fig=s17-rrt-no-integer width=0.8}
$y = x^2 - 2$ parabolü. $\pm 1$ ve $\pm 2$ olan dört adayda değerler $-1$ ve 2'dir, bu yüzden hiçbiri kök değildir. Parabol $x$ eksenini adayların arasında, $\pm\sqrt{2}$'de keser.
:::

## Katsayılar tam sayı olmalıdır

::: example ex:rrt-not-integer-coeffs (Teorem ne zaman kullanılamaz: kesirli katsayılar)
$f(x) = x^2 - \frac{5}{2}x + 1$ olsun. O zaman $f(2) = 4 - 5 + 1 = 0$ olur, yani 2 bir köktür. Ama 2, sabit terim 1'i bölmez. Bu teoremle çelişmez, çünkü $-\frac{5}{2}$ katsayısı bir tam sayı değildir.

Teoremi kullanmak için önce 2 ile çarpın. $2x^2 - 5x + 2$ polinomunun kökleri aynıdır ve katsayıları tam sayıdır. Sabit terimi 2'dir ve 2, 2'yi böler. Gerçekten de $2x^2 - 5x + 2 = (x - 2)(2x - 1)$ olur. İkinci kök $\frac{1}{2}$ bir tam sayı değildir, bu yüzden teorem onun hakkında bir şey söylemez.
:::

::: pitfall pit:rrt-negative (Negatif bölenler)
6'nın bölenleri yalnızca 1, 2, 3 ve 6 değildir. Negatif sayılar $-1$, $-2$, $-3$ ve $-6$ da 6'yı böler ve onlar da adaydır. @ex:rrt-integer-examples (b) örneğinde tek kök $-2$'dir. Pozitif bölenlerin listesi onu kaçırır ve o zaman yanlışlıkla tam sayı kök olmadığı sonucuna varırdık.
:::

::: check chk:rrt-integer
1. $x^3 - 4x^2 + x + 6$ polinomunun kökü olabilecek tam sayıları sıralayın. Sonra bütün köklerini bulun.
2. 4, $x^3 + 5x - 10$ polinomunun kökü olabilir mi? Değeri hesaplamadan cevaplayın.
3. $x^3 - x + 3$ polinomunun tam sayı kökü olmadığını gösterin.
:::
