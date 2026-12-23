---
title: "Elde nedir?"
source: content/T5-local-fields/09-witt-vectors/01-lwit-opening.md
source_hash: "e71e443f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$ bir ayrık değerleme için tam, karakteristiği $0$ ve kalan sınıfı cismi, karakteristiği $p$ olan [[perfect-field|mükemmel]] bir $k$ cismi olsun. Bu kısımda ayrıca $\mathbb{Q}_p$'deki gibi $p$'nin bir yerel üreteç olduğunu varsayıyoruz. @eq:lcdv-teichmuller-digits eşitliğine göre her $x \in \mathcal{O}_K$, elemanları $a_i \in k$ olan tam olarak bir diziyle bir $\sum [a_i]p^i$ serisidir. İki basamağın çarpımı bir basamaktır, çünkü $[a][b] = [ab]$'dir. İki basamağın toplamı şudur:
$$ [a] + [b] = [a + b] + p[c] + p^2[d] + \cdots $$ {#eq:lwit-first-carry}
burada $c, d, \ldots \in k$'dir. $c$ nedir?

::: proposition prop:lwit-carry (İlk elde) {lean="none: the statement uses the first carry of the opening, which this library has not stated yet"}
$\alpha, \beta \in k$, $a$ ve $b$'nin $p$-inci kökleri olsun. O zaman @eq:lwit-first-carry içindeki $c$ elemanı şudur:
$$ c = - \sum_{i = 1}^{p - 1} \frac1p\binom pi\, \alpha^i\beta^{p - i} . $$ {#eq:lwit-carry}
:::

::: proof
$1 \leq i \leq p - 1$ olmak üzere $\frac1p\binom pi$ sayıları tam sayıdır. $[\alpha + \beta]$ ve $[\alpha] + [\beta]$ elemanları $p$ modülünde denktir. @lem:lcdv-congruence gereğince $p$-inci kuvvetleri $p^2$ modülünde denktir. Buradan şu çıkar:
$$ [a + b] = [\alpha + \beta]^p \equiv ([\alpha] + [\beta])^p = [a] + [b] + p\sum_{i = 1}^{p - 1} \frac1p\binom pi\, [\alpha]^i[\beta]^{p - i} \pmod{p^2} . $$
Çıkarıyor, $p$'ye bölüyor ve $p$ modülünde indirgiyoruz.
:::

$p = 2$ için formül $c = -\alpha\beta = \alpha\beta$ der; bu, $ab$'nin kareköküdür. $p = 3$ için $\alpha$ ve $\beta$ küpkökleriyle $c = -(\alpha^2\beta + \alpha\beta^2)$ der.

::: example ex:lwit-first-carries (Üç elde)
$\mathbb{Z}_3$'te $a = b = 2$ alın. $\mathbb{F}_3$'ün her elemanı kendisinin küpköküdür, dolayısıyla $c = -(8 + 8) = -16$'dır ve bu, $\mathbb{F}_3$'te $2$'dir. Bu, @fig:lwit-opening içindeki resmin sağ yarısındaki ilk eldedir: $-2 = 1 + 3 \cdot (-1)$.

$\mathbb{Z}_5$'te $a = b = 1$ alın. @eq:lwit-carry içindeki toplam $\frac15(2^5 - 2) = 6$'dır, dolayısıyla $c = -6 = 4$'tür. Gerçekten, @ex:lcdv-digits-of-two gereğince $2 = [2] + [4]5 + \cdots$'dir.

$\omega$, $x^2 + x + 1$'in bir kökü ve $\mathcal{O} = \mathbb{Z}_2[\omega]$ olsun; kalan sınıfı cismi $\mathbb{F}_4$'tür. $\omega$'nın sınıfını da $\omega$ ile yazıyoruz. $\omega^3 = 1$ olduğundan $[\omega] = \omega$ ve $[\omega^2] = \omega^2$'dir. $a = 1$ ve $b = \omega$ alın. Karekökler $\alpha = 1$ ve $\beta = \omega^2$'dir, dolayısıyla $c = \omega^2$'dir. Bir test olarak, $\mathcal{O}$'da $1 + \omega = -\omega^2$'dir ve $-\omega^2 - [\omega^2] = -2\omega^2 = 2(1 + \omega)$ elemanının $2$'ye bölündükten sonraki sınıfı $1 + \omega = \omega^2$'dir.
:::

@fig:lwit-carry, $\mathbb{F}_5$'teki bütün ikililer için $c$'nin değerlerini içerir. $0, \dots, 4$ basamakları için alışılmış eldenin yalnızca $0$ ve $1$ değerleri olurdu.

::: figure fig:lwit-carry {fig=t5-lwit-carry width=0.7}
$\mathbb{Z}_5$'te $[a] + [b]$'nin ilk eldesi $c$; satır $a$, sütun $b$ olmak üzere $\mathbb{F}_5$'tedir. Tablo simetriktir. $a = 0$, $b = 0$ ya da $a + b = 0$ ise elde $0$'dır. $(1, 1), (1, 3)$ için $4$, $(1, 2), (2, 2)$ için $3$, $(3, 3), (3, 4)$ için $2$ ve $(2, 4), (4, 4)$ için $1$'dir.
:::

@eq:lwit-carry içindeki kökler, yanlış koordinatları kullandığımızın bir belirtisidir. $c$'nin $p$-inci kuvveti şudur:
$$ c^p = - \sum_{i = 1}^{p - 1} \frac1p\binom pi\, a^ib^{p - i} , $$ {#eq:lwit-carry-power}
çünkü $\frac1p\binom pi$ tam sayıları $k$'deki Frobenius dönüşümü altında sabit kalır. Burada kök yoktur. Öyleyse $x = \sum [a_i]p^i$'yi, $a_i$'ler yerine $x_i = a_i^{p^i}$ dizisiyle betimleyelim. O zaman şu geçerlidir:
$$ x = [x_0] + [x_1^{1/p}]p + [x_2^{1/p^2}]p^2 + \cdots $$ {#eq:lwit-coordinates}

Bir toplamın bütün koordinatları için kuralı nasıl buluruz? $n$'yi sabit tutun ve $y_i = x_i^{1/p^n} \in k$ olsun. O zaman $x_i^{1/p^i} = y_i^{p^{n - i}}$ ve şu geçerlidir:
$$ x \equiv \sum_{i = 0}^{n} p^i\,[y_i]^{p^{n - i}} \pmod{p^{n + 1}} . $$ {#eq:lwit-why-ghost}
Burada $[y_i]$ yükseltmesinin yerine $y_i$'nin başka herhangi bir yükseltmesi konabilir. Bu, @lem:lcdv-congruence lemmasından çıkar: $p^{n - i}$-inci kuvvet, $p$ modülünde bir denkliği $p^{n - i + 1}$ modülünde bir denkliğe iyileştirir, gerisini $p^i$ çarpanı yapar. Demek ki $x$'in $p^{n + 1}$ modülündeki sınıfı, sabit tutulan $\sum p^iX_i^{p^{n - i}}$ polinomunun, $y_i$'lerin herhangi yükseltmelerindeki değeridir. Bu polinomlar bir sonraki kısmın konusudur. Onların içinde $x$ elemanları sayılar gibi toplanır ve çarpılır ve bu, koordinatlar için kuralı zorunlu kılacaktır.

::: check chk:lwit-opening
1. $\mathbb{Z}_5$'te $[3] + [3]$ için $c$ eldesini @eq:lwit-carry eşitliğinden hesaplayın ve @fig:lwit-carry ile karşılaştırın.
2. $p$ tek sayıysa $b = -a$ için $c = 0$ olduğunu @eq:lwit-carry eşitliğinden gösterin. $p = 2$ için ne olur?
3. $\mathbb{Z}_3$'te basamaklar $-1, 0, 1$'dir. $7$ ve $10$'u bunlarla yazın ve toplayın.
:::
