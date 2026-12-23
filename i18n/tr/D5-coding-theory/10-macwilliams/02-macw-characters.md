---
title: "Toplamsal karakterler"
source: content/D5-coding-theory/10-macwilliams/02-macw-characters.md
source_hash: "e71c9962"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$C$ üzerinden bir toplam $v \in C^{\perp}$ koşulunu test edebilir. $q = 2$ için $u \in C$ olan $(-1)^{u \cdot v}$ sayılarını alın: hepsi 1 olmadıkça ikişer ikişer birbirini götürürler. Daha büyük $q$ için $-1$'in yerine başka birim kökleri koyarız.

$p$ asal olmak üzere $q = p^m$ ve $\omega = e^{2\pi i/p}$ olsun. Bundan sonra $p$ karakteristiktir ve çapraz geçiş olasılığı kullanılmaz.

::: definition def:macw-character (Toplamsal karakter)
$\mathbb{F}_q$'dan sıfırdan farklı karmaşık sayılara giden ve her $a, b \in \mathbb{F}_q$ için $\chi(a + b) = \chi(a) \chi(b)$ eşitliğini sağlayan bir $\chi$ dönüşümüne, $\mathbb{F}_q$ **sonlu cismin toplamsal karakteri** (additive character of a finite field) denir. Her $a$ için $\chi(a) = 1$ ise bu karakter aşikârdır.
:::

::: lean def:macw-character
:::

$\chi(0) = \chi(0)^2$ eşitliğinden $\chi(0) = 1$ elde ederiz. $\operatorname{Tr}$, $\mathbb{F}_q$'dan $\mathbb{F}_p$'ye iz olsun. $a, x \in \mathbb{F}_q$ için $\chi_a(x) = \omega^{\operatorname{Tr}(ax)}$ diyelim. Üs $\mathbb{F}_p$'nin bir elemanıdır; bu anlamlıdır, çünkü $\omega^p = 1$'dir.

::: proposition prop:macw-characters-all (Bütün toplamsal karakterler)
$a \in \mathbb{F}_q$ olan $\chi_a$ dönüşümleri $\mathbb{F}_q$'nun $q$ farklı toplamsal karakteridir ve başkası yoktur. Yalnızca $\chi_0$ aşikârdır.
:::

::: proof
İz toplamsaldır, dolayısıyla her $\chi_a$ bir toplamsal karakterdir. Şimdi $\chi$ herhangi bir toplamsal karakter olsun. $\mathbb{F}_q$'da $x$'in $p$ kopyasının toplamı 0'dır, dolayısıyla $\chi(x)^p = \chi(0) = 1$. Demek ki tek bir $\lambda(x) \in \mathbb{F}_p$ ile $\chi(x) = \omega^{\lambda(x)}$ olur. $\chi$'nin kuralı $\lambda(x + y) = \lambda(x) + \lambda(y)$ verir. Demek ki $\lambda$, $\mathbb{F}_p$-doğrusaldır, çünkü $\mathbb{F}_p$'nin bir elemanıyla çarpım yinelenen bir toplamdır. @thm:ffc-trace-functionals gereğince öyle tek bir $a$ vardır ki her $x$ için $\lambda(x) = \operatorname{Tr}(ax)$, yani $\chi = \chi_a$ olur. Aşikâr karakter için $\lambda = 0$ ve $a = 0$'dır.
:::

::: lean prop:macw-characters-all
:::

$q = p$ için iz birim dönüşümdür ve $\chi_a(x) = \omega^{ax}$'tir. Bunlar, üssün işareti ve bir çarpan farkıyla, ayrık Fourier dönüşümünün vektörleridir (@def:cip-dft). @fig:macw-characters onları $q = 5$ için gösterir. $q = 2$ için aşikâr olmayan bir tek karakter vardır: $\chi_1(x) = (-1)^x$. $\beta^2 = \beta + 1$ olan $\mathbb{F}_4 = \{0, 1, \beta, \beta + 1\}$ için iz $x + x^2$'dir ve $\chi_1$'in değerleri $1, 1, -1, -1$'dir.

::: figure fig:macw-characters {fig=d5-macw-characters width=1}
$\mathbb{F}_5$'in beş toplamsal karakteri. Her çember karmaşık düzlemin birim çemberidir ve $x$ etiketi $\chi_a(x)$ noktasında durur. $a \ne 0$ için noktalar düzgün bir beşgenin köşeleridir, dolayısıyla toplamları 0'dır.
:::

::: proposition prop:macw-character-sum (Bir karakterin toplamı)
$\chi$, $\mathbb{F}_q$'nun bir toplamsal karakteri olsun. O zaman $\sum_{x \in \mathbb{F}_q} \chi(x)$, $\chi$ aşikârsa $q$'dur, değilse 0'dır.
:::

::: proof
$S$ bu toplam olsun. $\chi$ aşikârsa $S = q$'dur. Değilse $\chi(b) \ne 1$ olan bir $b$ vardır. O zaman $\chi(b) S = \sum_x \chi(b + x) = S$ olur, çünkü $x$ ile birlikte $b + x$ de $\mathbb{F}_q$'yu tarar. Demek ki $S = 0$.
:::

::: lean prop:macw-character-sum
:::

::: proposition prop:macw-code-sum (Bir kod üzerinden toplam)
$C$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan bir doğrusal kod, $v \in \mathbb{F}_q^n$ ve $\chi$, $\mathbb{F}_q$'nun aşikâr olmayan bir toplamsal karakteri olsun. O zaman
$$ \sum_{u \in C} \chi(u \cdot v) = \begin{cases} |C| & \text{eğer } v \in C^{\perp} , \\ 0 & \text{eğer } v \notin C^{\perp} . \end{cases} $$ {#eq:macw-code-sum}
:::

::: proof
$v \in C^{\perp}$ ise her terim $\chi(0) = 1$'dir. $v \notin C^{\perp}$ ise $C$'den $\mathbb{F}_q$'ya giden $u \mapsto u \cdot v$ doğrusal dönüşümü 0 değildir, dolayısıyla örtendir. Her değeri eşit sayıda, $|C|/q$ kez alır. Demek ki toplam, @prop:macw-character-sum önermesindeki 0 olan toplamın $|C|/q$ katıdır.
:::

::: lean prop:macw-code-sum
:::

İspat $C$'nin doğrusal olduğunu kullanır. $C = \{00, 01, 10\}$ kümesi ve $v = 11$ için toplam $1 - 1 - 1 = -1$'dir.

## Sonlu grupların karakterleri {#sec:macw-link-a8 link=A8}

Tanım ve @prop:macw-character-sum, $(\mathbb{F}_q, +)$ yerine herhangi bir sonlu değişmeli grup için de işler. A8 bütün sonlu grupları inceler. Orada bir [[group-character|karakter]] bir temsilin izidir ve değişmeli bir grup için, tanımımızdaki gibi dönüşümlerin bir toplamıdır.

::: check chk:macw-characters
1. $q = 5$ için $\chi = \chi_2$ olsun. $\chi(4)$'ü $\omega$'nın bir kuvveti olarak hesaplayın. Hangi $x$ için $\chi(x) = \omega$ olur?
2. $\mathbb{F}_8$'in kaç toplamsal karakteri vardır ve bunlar hangi değerleri alır?
3. $C$, uzunluğu 3 olan ikili tekrar kodu olsun. @prop:macw-code-sum önermesindeki toplam $v = 110$ için ve $v = 100$ için nedir?
:::
