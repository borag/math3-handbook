---
title: Yöntemler
source: content/T1-elementary-number-theory/09-diophantine/01-dio-methods.md
source_hash: "dbeb2f2e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: definition def:dio-diophantine (Diofant denklemi)
Bir **Diofant denklemi** (Diophantine equation), $f(x_1, \dots, x_n) = 0$ biçiminde bir denklemdir. Burada $f$ tam sayı katsayılı bir polinomdur ve bilinmeyenlerin tam sayı olması istenir. Bazen bunun yerine bilinmeyenlerin rasyonel sayı olması istenir ve metin o zaman bunu söyler.
:::

::: lean def:dio-diophantine
:::

Sorular hep aynıdır. Çözüm var mı? Sonlu sayıda mı, sonsuz sayıda mı? Hepsini listeleyebilir miyiz? Tam sayılar üzerinde bir Diofant denklemi, iki bilinmeyenli ve 3. dereceden olsa bile zor olabilir. Genel olarak bir çözümün var olup olmadığına karar veren bir algoritma yoktur. Bu yüzden sık sık işe yarayan yöntemleri bir araya getiriyoruz.

## Doğrusal denklemler

$ax + by = c$ doğrusal denklemi F1'de çözüldü. Denklemin ancak ve ancak $g = \gcd(a, b)$ sayısı $c$'yi bölüyorsa çözümü vardır (@prop:div-linear-solvable) ve genişletilmiş Öklid algoritması bir $(x_0, y_0)$ çözümü bulur. $(x, y)$ başka bir çözümse $a(x - x_0) = -b(y - y_0)$ olur, dolayısıyla $(b/g)$ sayısı $x - x_0$'ı böler. Böylece bütün çözümler şunlardır:
$$
x = x_0 + \frac{b}{g} t, \qquad y = y_0 - \frac{a}{g} t, \qquad t \in \mathbb{Z} .
$$
$6x + 10y = 14$ için $g = 2$ ve $(x_0, y_0) = (-1, 2)$ olur, dolayısıyla çözümler $(-1 + 5t, 2 - 3t)$ ikilileridir.

## Çarpanlara ayırma

Bir yan çarpanlarına ayrılıyorsa çarpanlar öbür yanı bölmelidir ve bir sayının sonlu sayıda böleni vardır. $n > 0$ olmak üzere $x^2 - y^2 = n$ denklemini alın. O zaman $(x - y)(x + y) = n$ olur ve iki çarpan aynı paritededir. Bu yüzden $d \leq e$ ve $d \equiv e \pmod 2$ koşullarını sağlayan her $n = de$ çarpanlara ayrılışı, negatif olmayan tam sayılarda $x = (d + e)/2$, $y = (e - d)/2$ çözümünü verir. $n = 15$ için $1 \cdot 15$ ve $3 \cdot 5$ ayrılışları $(8, 7)$ ve $(4, 1)$ çözümlerini verir. $n \equiv 2 \pmod 4$ ise $d$ ve $e$ aynı paritede olamaz ve çözüm yoktur.

Çoğu zaman bir çarpım ortaya çıkarılabilir. $xy = x + y$ denklemi, iki yana 1 ekleyince $(x - 1)(y - 1) = 1$ olur. Buradan $x - 1 = y - 1 = \pm 1$ bulunur ve çözümler $(2, 2)$ ile $(0, 0)$'dır. Aynı yolla $xy = ax + by$ denklemi $(x - b)(y - a) = ab$ olur.

## Denklikler

Tam sayılardaki bir çözüm, her $m$ modülünde de bir çözümdür. Bu yüzden denklemin bir $m$ modülünde çözümü yoksa tam sayı çözümü de yoktur. 4 modülünde kareler 0 ve 1'dir, dolayısıyla iki karenin toplamı 4 modülünde 0, 1 ya da 2'dir. Bu nedenle
$$
x^2 + y^2 = 4n + 3
$$
denkleminin çözümü yoktur. 9 modülünde küpler 0, 1 ve 8'dir, çünkü $(3k \pm 1)^3 \equiv \pm 1 \pmod 9$ olur. O zaman iki küpün toplamı 9 modülünde 0, 1, 2, 7 ya da 8'dir. Dolayısıyla $x^3 + y^3 = 9n + 4$ denkleminin çözümü yoktur. Yöntemin sınırları vardır: $x^2 + y^2 = 3z^2$ denkleminin her $m$ modülünde $(0, 0, 0)$ çözümü vardır ve bir denklik başka bir fikirle birleştirilmelidir (@sec:dio-conics).

## Büyüklük

Bir eşitsizlik, bir denklemi sonlu sayıda duruma indirgeyebilir. Şu denklemi sağlayan bütün pozitif tam sayıları bulun:
$$
\frac1x + \frac1y + \frac1z = 1 .
$$
$x \leq y \leq z$ alabiliriz. O zaman $1 \leq 3/x$ olur, yani $x \leq 3$ ve $x = 1$ olamaz. $x = 2$ ise $1/y + 1/z = 1/2$ ve $y \leq 4$ olur, bu da $(2, 3, 6)$ ile $(2, 4, 4)$ çözümlerini verir. $x = 3$ ise $y = z = 3$ olur. Böylece çözümler $(2, 3, 6)$, $(2, 4, 4)$, $(3, 3, 3)$ ve bunların sıra değişiklikleridir.

Dördüncü yöntem olan iniş, @sec:dio-descent kısmının konusudur. Bu bölümdeki ispatların çoğu bu yöntemlerden ikisini ya da daha fazlasını birlikte kullanır.

::: check chk:dio-methods
1. $9x + 15y = 21$ denkleminin bütün çözümlerini bulun.
2. $x^2 - y^2 = 24$ denkleminin negatif olmayan tam sayılardaki bütün çözümlerini bulun.
3. $x^2 - 3y^2 = 2$ denkleminin tam sayı çözümü olmadığını 3 modülünde çalışarak gösterin.
:::
