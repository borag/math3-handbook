---
title: Karmaşık türevler
source: content/N5-complex-analysis/01-holomorphic/05-hol-complex-derivative.md
source_hash: "84ca8531"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, gerçek bir fonksiyonun [[derivative]] kavramını fark bölümlerinin limiti olarak tanımlar (@def:derivative). Aynı tanım karmaşık bir fonksiyon için de anlamlıdır, çünkü karmaşık bir artıma bölebiliriz. Tanım aynı görünür, ama limit artık düzlemde, $h \to 0$ iken bütün yönlerden aynı anda alınır. Bu, karmaşık türevi gerçek türevden çok daha güçlü bir koşul yapar.

## Tanım

::: definition def:hol-complex-differentiable (Karmaşık türev)
$U \subseteq \mathbb{C}$ açık, $f \colon U \to \mathbb{C}$ ve $a \in U$ olsun. Eğer
$$ f'(a) = \lim_{h \to 0} \frac{f(a + h) - f(a)}{h} $$ {#eq:hol-difference-quotient}
limiti varsa $f$ fonksiyonuna $a$ noktasında **karmaşık türevlenebilir** (complex differentiable) denir. Burada $h$, $a + h \in U$ olacak biçimde $h \neq 0$ karmaşık sayılarını dolaşır. $f'(a)$ sayısına $f$ fonksiyonunun $a$ noktasındaki **karmaşık türev**i (complex derivative) denir.
:::

::: lean def:hol-complex-differentiable
:::

N1'deki gibi, tanım bölme içermeyen bir biçimde de yazılabilir.

::: proposition prop:hol-linear-approximation (Doğrusal yaklaşımla türevlenebilirlik)
$f$ fonksiyonu, ancak ve ancak
$$ f(a + h) = f(a) + c h + r(h) h, \qquad \text{burada } r(h) \to 0 \text{ şu durumda: } h \to 0 , $$ {#eq:hol-linear-approximation}
ve $r(0) = 0$ ise $a$ noktasında karmaşık türevlenebilirdir ve $f'(a) = c$ olur. Bu durumda $f$, $a$ noktasında süreklidir.
:::

::: proof
Limit verilmişse $h \neq 0$ için $r(h) = (f(a + h) - f(a))/h - c$ alın. Tersine, @eq:hol-linear-approximation ile $(f(a + h) - f(a))/h = c + r(h) \to c$ olur. O zaman $f(a + h) - f(a) = (c + r(h)) h \to 0$ elde edilir.
:::

::: lean prop:hol-linear-approximation
:::

Yani $a$ yakınında $f$ fonksiyonu, $z \mapsto f(a) + c(z - a)$ dönüşümüne yakındır. @sec:hol-polar kısmına göre, $c \neq 0$ olduğunda bu dönüşüm $c$ sayısının bir argümanı kadar döndürür ve $|c|$ ile ölçekler. Karmaşık türev, $f$ fonksiyonunun $a$ yakınında bir dönme ve bir ölçekleme gibi görünmesini ister ve gücü buradan gelir.

## Kurallar

::: proposition prop:hol-rules (Karmaşık türev alma kuralları)
$f$ ve $g$, $a$ noktasında karmaşık türevlenebilir olsun. O zaman $f + g$, $fg$ ve $g(a) \neq 0$ iken $f/g$ fonksiyonları $a$ noktasında karmaşık türevlenebilirdir ve
$$ (f + g)' = f' + g', \qquad (fg)' = f'g + fg', \qquad \Big(\frac fg\Big)' = \frac{f'g - fg'}{g^2} . $$
$f$ fonksiyonu $a$ noktasında, $g$ fonksiyonu $f(a)$ noktasında karmaşık türevlenebilirse, $g \circ f$ fonksiyonu $a$ noktasında karmaşık türevlenebilirdir ve $(g \circ f)'(a) = g'(f(a)) f'(a)$ olur.
:::

::: proof
N1'in toplam, çarpım ve bölüm için ispatları (@thm:derivative-rules) ile zincir kuralı ispatı (@thm:chain-rule), yalnızca cisim işlemlerini, $f$ ve $g$ fonksiyonlarının $a$ noktasındaki sürekliliğini ve limit kurallarını kullanır. Bunların hepsi karmaşık sayılar için de geçerlidir, bu yüzden ispatlar kelimesi kelimesine aktarılır. Zincir kuralında @eq:hol-linear-approximation biçimi, $0$ olabilen $f(a + h) - f(a)$ ifadesine bölmeyi önler.
:::

::: lean prop:hol-rules
:::

Sabit fonksiyonların türevi $0$'dır ve $z' = 1$'dir. Bu yüzden çarpım kuralı ve tümevarım, $n \ge 1$ için $(z^n)' = n z^{n - 1}$ verir. Karmaşık katsayılı her $p(z) = \sum_{k=0}^{n} c_k z^k$ polinomu her noktada karmaşık türevlenebilirdir ve $p'(z) = \sum_{k=1}^{n} k c_k z^{k - 1}$ olur. Bir $p/q$ rasyonel fonksiyonu, $q \neq 0$ olan her noktada karmaşık türevlenebilirdir. Örneğin $z \neq 0$ için $(1/z)' = -1/z^2$ olur.

## Karmaşık türevi olmayan bir fonksiyon

$z \mapsto \bar z$ fonksiyonu, iki gerçek değişkenli bir fonksiyonun olabileceği kadar pürüzsüzdür: $(x, y) \mapsto (x, -y)$ doğrusal dönüşümüdür. Ama karmaşık türevi yoktur.

::: proposition prop:hol-conjugate-nowhere (Eşlenik almanın karmaşık türevi yoktur)
$f(z) = \bar z$ fonksiyonu hiçbir noktada karmaşık türevlenebilir değildir.
:::

::: proof
Fark bölümü $(\overline{a + h} - \bar a)/h = \bar h / h$ olur. Gerçek $h$ için bu $1$, saf sanal $h$ için $-1$ olur. Bu yüzden $h \to 0$ iken limiti yoktur.
:::

::: lean prop:hol-conjugate-nowhere
:::

Aynı test, $\operatorname{Re} z$, $\operatorname{Im} z$ ve $|z|$ fonksiyonlarının hiçbir yerde karmaşık türevi olmadığını gösterir: gerçek yönde ve sanal yönde fark bölümlerinin limitleri farklıdır. Nedeni geometriktir. @fig:hol-conjugate küçük bir kareyi ve onun $z \mapsto \bar z$ altındaki görüntüsünü gösterir. Görüntü yansıtılmış bir karedir ve köşeleri ters yönde dizilir. $z \mapsto cz$ dönüşümü döndürür ve ölçekler, ama asla yansıtmaz.

::: figure fig:hol-conjugate {fig=n5-hol-conjugate width=0.35}
Gerçek eksenin üstünde, $1$'den $4$'e kadar numaralı köşeleri saat yönünün tersine sıralanmış bir kare ve onun $z \mapsto \bar z$ altındaki görüntüsü. Görüntünün köşeleri saat yönünde dizilir. İki karenin işaretli alanları $0.36$ ve $-0.36$'dır.
:::

::: pitfall
@eq:hol-difference-quotient limiti, yalnızca doğrular boyunca değil, bütün yaklaşma yolları boyunca var olmalıdır. $z \neq 0$ için $f(z) = z^5 / |z|^4$ ve $f(0) = 0$ olan fonksiyonda, gerçek $t \neq 0$ ve $|v| = 1$ için $f(tv)/(tv) = v^4/|v|^4$ olur. $v$'den geçen doğru boyunca limit vardır, ama $v$'ye bağlıdır: $v = 1$ için $1$, $v = (1 + i)/\sqrt2$ için $-1$'dir, çünkü o zaman $v^2 = i$ olur. Bu yüzden $f$, $0$ noktasında karmaşık türevlenebilir değildir.
:::

::: check chk:hol-complex-derivative
1. $(z^2 + 1)^3$ ve $z/(z - i)$ fonksiyonlarının karmaşık türevini hesaplayın.
2. $f(z) = z \bar z$ fonksiyonunun $0$ noktasında karmaşık türevlenebilir olduğunu tanımdan gösterin.
3. $\operatorname{Re} z$ fonksiyonu hangi noktalarda karmaşık türevlenebilirdir?
:::
