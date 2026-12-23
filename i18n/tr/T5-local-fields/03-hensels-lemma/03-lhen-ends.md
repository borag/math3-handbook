---
title: "İki uçtaki katsayılar"
source: content/T5-local-fields/03-hensels-lemma/03-lhen-ends.md
source_hash: "d1ef59ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tam bir cisim üzerinde, ortası büyük olan bir polinom çarpanlara ayrılmak zorundadır. Bu, @thm:lhen-factorization teoreminin doğrudan bir sonucudur ve Bölüm 5 mutlak değerlerin genişlemesini bunun üzerine kurar.

::: corollary cor:lhen-ends (En büyük katsayı bir uçtadır) {lean="none: the proof needs Hensel's lemma for factorizations, which Mathlib does not have"}
$K$ tam olsun ve $f(x) = a_nx^n + \dots + a_1x + a_0 \in K[x]$ indirgenemez ve derecesi $n \geq 1$ olsun.

1. $\lVert f \rVert = \max(\lvert a_0 \rvert, \lvert a_n \rvert)$.
2. $a_n = 1$ ve $a_0 \in \mathcal{O}$ ise $f(x) \in \mathcal{O}[x]$'tir.
:::

::: proof
1. $f(x)$'i mutlak değeri en büyük olan bir katsayıya bölüyor ve $\lVert f \rVert = 1$ olduğunu varsayıyoruz. $\lvert a_0 \rvert < 1$ ve $\lvert a_n \rvert < 1$ olduğunu varsayalım. $r$, $\lvert a_r \rvert = 1$ olan en küçük indis olsun. O zaman $0 < r < n$ ve
$$ \bar f = x^r \cdot (\bar a_nx^{n - r} + \dots + \bar a_{r + 1}x + \bar a_r) , \qquad \bar a_r \neq 0 . $$ {#eq:lhen-ends}
olur. İki çarpan aralarında asaldır, çünkü $0$ ikincinin bir kökü değildir. @thm:lhen-factorization gereğince $f(x)$'in $K[x]$'te derecesi $r$ olan bir çarpanı vardır. Bu, indirgenemezlikle çelişir.
2. Madde 1 gereğince bütün katsayılar $\lvert a_i \rvert \leq \max(\lvert a_0 \rvert, 1) = 1$ koşulunu sağlar.
:::

@fig:lhen-ends iki durumda katsayıların büyüklüklerini karşılaştırır.

::: figure fig:lhen-ends {fig=t5-lhen-ends width=0.95}
$\mathbb{Q}_3$ üzerindeki iki polinomun katsayılarının mertebeleri; küçük mertebe yukarıya çizilmiştir. Solda: $x^4 + 3x^3 + 9x^2 + 3x + 3$ indirgenemezdir ve hiçbir katsayı iki ucun büyük olanından daha yukarıda değildir. Sağda: $3x^4 + 9x^3 + x^2 + 3x + 9$ ortada daha yukarıdadır, dolayısıyla çarpanlara ayrılır.
:::

Soldaki polinom Eisenstein'ın akıl yürütmesiyle indirgenemezdir. İndirgemesi $x^4$'tür. Derecesi daha küçük iki monik çarpanın çarpımı olsaydı, Gauss normu çarpımsal olduğundan ikisi de $\mathbb{Z}_3[x]$'te olurdu. İkisinin de indirgemesi $x$'in bir kuvveti olurdu ve sabit terim $9$'a bölünürdü. Oysa sabit terim $3$'tür. Sonucun karşıtı yanlıştır: $x^2 - 1$'in en büyük katsayıları uçlardadır ve bu polinom çarpanlara ayrılır.

::: example ex:lhen-middle (Ortası büyük olan ikinci dereceden bir polinom)
$f(x) = 5x^2 + x + 5$ olsun. $\mathbb{Q}$ üzerinde indirgenemezdir, çünkü $-99$ diskriminantı negatiftir. $\mathbb{Q}_5$ üzerinde ortadaki katsayı en büyüktür, dolayısıyla $f(x)$'in bir $\xi \in \mathbb{Q}_5$ kökü vardır. İki kökün çarpımı $1$, toplamı $-\frac15$'tir. Demek ki bir kökün mutlak değeri $5$, ötekininki $\frac15$'tir. Gerçekten, $-99 \equiv 1 \pmod 5$, $\mathbb{Z}_5$'te bir karedir. @cor:lhen-ends sonucunun 1. maddesi, $5$-adik mutlak değerle $\mathbb{Q}$ için geçersizdir, dolayısıyla sonuç tamlık gibi bir varsayım gerektirir.
:::

Genel olarak $\lvert b \rvert > \max(\lvert a \rvert, \lvert c \rvert)$ ve $ac \neq 0$ olmak üzere $f(x) = ax^2 + bx + c$ olsun. Sonuç, $f(x)$'in $K$ üzerinde çarpanlara ayrıldığını söyler. İki kökün mutlak değerleri $\lvert c/b \rvert$ ve $\lvert b/a \rvert$'dır ve bunlar farklıdır. Bu, karakteristiği $2$ olan bir kalan sınıfı cismi için de geçerlidir; orada $b^2 - 4ac$'nin bir karekökü bunu görmek için iyi bir yol değildir. Bölüm 5'teki Newton çokgeni bu kuralı her dereceye genişletir.

::: pitfall pit:lhen-ends-monic (Katsayıların tam olması, sabit terimin tam olmasından fazlasıdır)
Madde 2 indirgenemez bir polinom gerektirir. $(x - \frac15)(x - 5) = x^2 - \frac{26}{5}x + 1$ polinomu moniktir, sabit terimi $1$'dir ve $\mathbb{Z}_5[x]$'te değildir.
:::

::: check chk:lhen-ends
1. $7x^2 + 3x + 14$'ün $\mathbb{Q}_7$'de iki farklı kökü olduğunu diskriminant kullanmadan gösterin. Köklerin mutlak değerleri nedir?
2. $f(x)$, tam bir $K$ cismi üzerinde monik ve indirgenemez olsun ve bir katsayısının mutlak değeri $1$'den büyük olsun. $f(0)$ hakkında ne biliyorsunuz?
3. $x^3 + \frac13x + 3$, $\mathbb{Q}_3$ üzerinde indirgenemez midir?
:::
