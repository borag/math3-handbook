---
title: "2 modülünde görülemeyen kökler"
source: content/T5-local-fields/03-hensels-lemma/01-lhen-opening.md
source_hash: "448b817e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Baştaki polinoma yeniden bakın:
$$ P(x) = x^3 + x^2 - 2x + 8 . $$ {#eq:lhen-cubic}
Bu polinom T2'deki Dedekind'in kübik cismine aittir (@prop:ramk-no-power-basis): $a$, $x^3 - x^2 - 2x - 8$'in bir köküyse $-a$, $P(x)$'in bir köküdür. $P(x)$'in $\mathbb{Z}_2$'de kaç kökü vardır?

$2$ modülünde $P(x) \equiv x^2(x + 1)$'dir. $1$ kökü basittir, dolayısıyla @thm:padl-hensel onu $\mathbb{Z}_2$'deki bir köke yükseltir. $0$ kökü çift katlıdır. Arkasında iki kök ya da çift katlı tek bir kök saklı olabilir ya da hiç kök olmayabilir.

$2$'nin daha yüksek kuvvetlerine bakalım. $\mathbb{Z}_2$'deki bir kök, her $2^m$ kuvveti modülünde $P(x) \equiv 0$'ın bir çözümünü verir. $4$ modülündeki çözümler $0$, $1$ ve $2$'dir. $8$ modülünde $0, 1, 2, 4, 6$, $16$ modülünde ise $2, 4, 9, 10, 12$'dir. Sayıları hiçbir zaman beşi aşmaz ve yalnızca üçü sonsuza dek sürer. Bir kök içeren sınıflar @fig:lhen-opening içindekilerdir. Üç kök şunlardır:
$$ 42 , \qquad 44 , \qquad 169 \pmod{256} . $$ {#eq:lhen-cubic-roots}

Demek ki $2$ modülündeki indirgeme bir kökü görür, öteki ikisi de yine de oradadır. Sonlu sayıda adımdan sonra onlardan nasıl emin olabiliriz? Bir özdeşlik cevabı ele verir:
$$ P(x) = x(x - 1)(x + 2) + 8 . $$ {#eq:lhen-cubic-split}
$8$ modülünde polinomun derecesi $1$ olan üç çarpanı vardır. Bunlar farklıdır, ama $2$ modülünde aralarında asal değildir, çünkü $x \equiv x + 2$'dir. $8$ hatası küçüktür ve $x$ ile $x + 2$ çarpanlarının farkı $2$'dir. $\lvert 8 \rvert_2 < \lvert 2 \rvert_2^2$ olduğundan hatanın yeterince küçük olduğunu ispatlayacağız.

Bu, bölümün planını verir. Önce aralarında asal olan $x^2$ ve $x + 1$ çarpanlarını yükseltiyoruz (@sec:lhen-factorization). Sonra, hata resültantlarına göre küçükse, aralarında asal olmayan çarpanları yükseltiyoruz (@sec:lhen-several).

::: pitfall pit:lhen-solutions-not-roots (Bir kuvvet modülündeki bir çözüm bir kök değildir)
$8$ modülünde $P(x) \equiv 0$ denkliğinin $x = 0$ çözümü vardır ve $16$ modülünde onun üstünde hiçbir çözüm yoktur. $8$ modülündeki $0$ sınıfı hiçbir kök içermez. $2^m$ modülündeki bir çözüm ancak bir teorem öyle diyorsa bir vaattir.
:::

::: check chk:lhen-opening
1. $8$ modülündeki $0, 1, 2, 4, 6$ çözümlerinden hangileri $\mathbb{Z}_2$'deki bir kökün indirgemesidir?
2. @eq:lhen-cubic-roots içindeki üç kökün toplamı $255$'tir. Bunu $P(x)$'in hangi katsayısı açıklar?
3. $x^2 \equiv 5$'in $2$, $4$ ve $8$ modüllerindeki çözümlerini bulun. $x^2 - 5$'in $\mathbb{Z}_2$'de bir kökü var mıdır?
:::
