---
title: İlk boşluklar
source: content/T8-diophantine-approximation/02-continued-fractions-revisited/03-dcfr-spectrum.md
source_hash: "1e58b3d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi sayılar $1/k(\xi)$'nin değeridir? Hurwitz teoremi gereğince bunların hiçbiri $\sqrt5$'ten küçük değildir. Değerlerin oradan başlayarak bir aralığı doldurmadığını göreceğiz.

::: definition def:dcfr-lagrange-spectrum (Lagrange spektrumu)
$\xi$, $k(\xi) > 0$ olan irrasyonel sayıları taramak üzere, $1/k(\xi)$ sayılarının kümesine **Lagrange spektrumu** (Lagrange spectrum) denir.
:::

@ex:dcfr-constants gereğince bu küme $\sqrt5$, $\sqrt8$, $\sqrt{221}/5$ ve $\sqrt{12}$ sayılarını içerir. Spektrum sözcüğü burada bir değerler kümesi anlamına gelir. Bir operatörün spektrumuyla bağlantısı yoktur.

## Kuadratik formlar

Markov aynı sayılara başka bir sorudan ulaştı. $f(x, y) = \alpha x^2 + \beta xy + \gamma y^2$ formunun katsayıları gerçek, diskriminantı $D = \beta^2 - 4\alpha\gamma > 0$ olsun. $\lvert f\rvert$, tam sayı noktalarında $\sqrt D$ ile karşılaştırıldığında ne kadar küçük olabilir?

::: definition def:dcfr-markov-spectrum (Markov spektrumu)
Yukarıdaki gibi bir $f$ formu için $m(f)$, $\lvert f(x, y)\rvert$ değerlerinin $(x, y) \neq (0, 0)$ tam sayı noktaları üzerindeki en büyük alt sınırı olsun. $D > 0$ ve $m(f) > 0$ olan bütün $f$ formları üzerinden alınan $\sqrt D/m(f)$ sayılarının kümesine **Markov spektrumu** (Markov spectrum) denir.
:::

$k(\xi)$ alt limiti yalnızca büyük $q$ değerlerine bakar, $m(f)$ ise bütün tam sayı noktalarına bakar. Tam sayı katsayılı formlar için bu bir fark yaratmaz.

::: proposition prop:dcfr-form (Karesel irrasyoneller ve formlar) {lean="none: Mathlib has no approximation constant"}
$f(x, y) = Ax^2 + Bxy + Cy^2$ formunun katsayıları tam sayı olsun ve $D = B^2 - 4AC > 0$ bir tam kare olmasın. $f(\xi, 1) = 0$ ise $k(\xi) = m(f)/\sqrt D$ olur. Dolayısıyla her karesel irrasyonel $\xi$ için $1/k(\xi)$ Markov spektrumundadır.
:::

::: proof
$\xi'$ öbür kök olsun. O zaman $A \neq 0$, $f(p, q) = A(p - q\xi)(p - q\xi')$ ve $\lvert A\rvert\,\lvert\xi - \xi'\rvert = \sqrt D$ olur. $\lvert f\rvert$'nin $0$ dışındaki tam sayı noktalarında aldığı değerler pozitif tam sayılardır, bu yüzden $m(f) \geq 1$ değerine ulaşılır.

Önce $q \geq 1$ olmak üzere $p$, $q\xi$'ye en yakın tam sayı olsun. $p - q\xi' = q(\xi - \xi') + (p - q\xi)$ olduğundan şunu elde ederiz:
$$ m(f) \leq \lvert f(p, q)\rvert \leq \lVert q\xi\rVert\,\bigl(q\sqrt D + \lvert A\rvert\bigr) . $$
$\sqrt D + \lvert A\rvert/q$ ile bölün ve $q \to \infty$ limitini alın. Bu, $k(\xi) \geq m(f)/\sqrt D$ eşitsizliğini verir.

Öbür eşitsizlik için en küçük değeri sonsuz kez tekrarlarız. $\lvert f(x_0, y_0)\rvert = m(f)$ olsun ve $T + U\sqrt D > 1$ sayısı $T^2 - DU^2 = 1$ koşulunu sağlasın (@thm:pell-existence). $\sqrt D = \pm(2A\xi + B)$ ve $A\xi^2 + B\xi + C = 0$ eşitliklerinden $\sqrt D\,\xi = \pm(-B\xi - 2C)$ elde ederiz. Dolayısıyla $x, y$ tam sayı olmak üzere $x - y\xi$ sayılarının kümesi $\sqrt D$ ile ve $\varepsilon = T - U\sqrt D$ ile çarpma altında kapalıdır. $n \geq 1$ için $x_n - y_n\xi = \varepsilon^n(x_0 - y_0\xi)$ olsun. Eşlenik denklem $x_n - y_n\xi' = \varepsilon^{-n}(x_0 - y_0\xi')$ olur. $f(x_n, y_n) = f(x_0, y_0)$ olduğunu görmek için bu ikisini ve $A$'yı çarpın.

Burada $0 < \varepsilon < 1$'dir, bu yüzden $x_n - y_n\xi \to 0$ olur, ama bu fark $0$ olmaz. Buradan $\lvert y_n\rvert \to \infty$ ve büyük $n$ için $\lvert x_n - y_n\xi\rvert = \lVert y_n\xi\rVert$ çıkar. O zaman şu eşitlik geçerlidir:
$$ m(f) = \lvert A\rvert\,\lVert y_n\xi\rVert\,\bigl\lvert y_n(\xi - \xi') + (x_n - y_n\xi)\bigr\rvert, $$
ve sağ taraf, $\lvert y_n\rvert\,\lVert y_n\xi\rVert\sqrt D$ ile $0$'a yakınsayan bir terimin toplamıdır. Dolayısıyla $k(\xi) \leq m(f)/\sqrt D$ olur.
:::

Örneğin $x^2 - xy - y^2$ için $D = 5$'tir ve bu form $1$ değerini alır, bu yüzden yine $k(\varphi) = 1/\sqrt5$ buluruz. $5x^2 - 9xy - 7y^2$ formu için $D = 221$'dir ve formun bir kökü $[\overline{2; 2, 1, 1}]$ sayısıdır. @ex:dcfr-constants gereğince $\lvert f\rvert$'nin en küçük değeri $5$'tir ve bu değer örneğin $(1, 0)$ noktasında alınır.

Karesel olmayan sayılar için de $1/k(\xi)$'nin Markov spektrumunda olduğu doğrudur [@cusickflahive1989, Bölüm 3]. Buna ihtiyacımız yok.

## En küçük iki değer

::: theorem thm:dcfr-first-two (En küçük iki değer) {lean="none: Mathlib has no approximation constant"}
$\xi$ irrasyonel olsun ve $\varphi = \frac{1+\sqrt5}{2}$ olsun.

1. $\xi$, $\varphi$'ye denkse $1/k(\xi) = \sqrt5$ olur.
2. $\xi$, $\sqrt2$'ye denkse $1/k(\xi) = \sqrt8$ olur.
3. Bütün öbür durumlarda $1/k(\xi) \geq \frac{17}{6} > \sqrt8$ olur.

Dolayısıyla $\sqrt5$ Lagrange spektrumunun en küçük elemanıdır, $\sqrt8$ bir sonrakidir ve aralarında hiçbir eleman yoktur.
:::

İspatın planı şudur: büyük kısmi bölümler ortaya çıkmıyorsa liste bir yerden sonra $1$ ve $2$'lerden oluşur. Liste ya sabittir ve değeri biliriz, ya da listede sonsuz kez bir $1$'in yanında bir $2$ bulunur. O zaman @prop:dcfr-constant içindeki toplamı orada kestiririz.

::: proof
İlk iki iddia @cor:dcfr-same-constant ve @ex:dcfr-constants ile elde edilir. Şimdi $\xi$ ne $\varphi$'ye ne de $\sqrt2$'ye denk olsun. $S_n = x_{n+1} + q_{n-1}/q_n$ yazarız, böylece $1/k(\xi) = \limsup S_n$ olur.

Sonsuz sayıda $n$ için $a_{n+1} \geq 3$ ise bu $n$'ler için $S_n > x_{n+1} > 3$ ve $1/k(\xi) \geq 3$ olur.

Aksi hâlde bir yerden sonra $a_n \leq 2$'dir. Büyük $n$ için bütün $a_n$'ler $1$ ise $\xi$'nin bir tam bölümü $[1; 1, 1, \dots] = \varphi$ olur ve $\xi$, $\varphi$'ye denktir. Büyük $n$ için bütün $a_n$'ler $2$ ise bir tam bölüm $[2; 2, 2, \dots] = 1 + \sqrt2$ olur ve $\xi$, $\sqrt2$'ye denktir. Her iki durum da dışlanmıştır. Dolayısıyla $1$ ve $2$'nin her ikisi de sonsuz kez ortaya çıkar ve $a_{n+1} = 2$ ve $a_{n+2} = 1$ olan sonsuz sayıda $n$ vardır.

Böyle büyük bir $n$ için $x_{n+2} < 2$'dir, bu yüzden $x_{n+1} = 2 + 1/x_{n+2} > \frac52$ olur. Ayrıca $q_n/q_{n-1} = [a_n; a_{n-1}, \dots, a_1] < a_n + 1 \leq 3$'tür, bu yüzden $q_{n-1}/q_n > \frac13$ olur. Dolayısıyla sonsuz kez $S_n > \frac52 + \frac13 = \frac{17}{6}$ ve buradan $1/k(\xi) \geq \frac{17}{6}$ olur. Son olarak $\bigl(\frac{17}{6}\bigr)^2 = \frac{289}{36} > 8$'dir.
:::

Üçüncü değer $\sqrt{221}/5$'tir (@exr:dcfr-third). Markov $3$'ün altındaki bütün değerleri buldu ve sonraki kısım bunları betimler (@fig:dcfr-spectrum).

::: figure fig:dcfr-spectrum {fig=t8-dcfr-spectrum width=1.0}
Üstte: sonraki kısımdaki $3$'ün altındaki değerler, $m = 1, 2, 5, 13, 29, \dots$ için. Bunlar $3$'te yığılır. Altta: doğrunun daha uzun bir parçası. $6$'dan başlayarak her sayı $1/k(\xi)$'nin bir değeridir (@rem:dcfr-hall-ray). $3$ ile $6$ arasında resim yalnızca $\sqrt{12}$ ve $\sqrt{13}$ sayılarını gösterir.
:::

::: check chk:dcfr-spectrum
1. $\xi = \frac{1}{7 + \varphi}$ için ve $\xi = \sqrt2 + \frac12$ için $1/k(\xi)$'yi bulun. İkinci sayı için @prop:dcfr-form sonucunu kullanın.
2. Lagrange spektrumunda $3$'ten büyük ve $4$'ten küçük olan her sayının, bütün büyük $n$ için $a_n \leq 3$ olan bir $\xi$'den geldiğini gösterin.
3. @thm:dcfr-first-two ispatı $n$'nin büyük olduğunu nerede kullanır?
:::
