---
title: Yuvarları saymak
source: content/G17-geometric-group-theory/03-growth/01-grow-opening.md
source_hash: "35d27b0d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tablo beş grup için $b(n)$'yi gösteriyor. $\mathfrak{G}$ grubu, mertebesi $2$ olan dört üreteciyle Grigorchuk grubudur ve @sec:grow-intermediate onu tanımlar. $\mathbb{Z}^2$, $H(\mathbb{Z})$ ve $L_2$ grupları @sec:wmet-gallery kısmında, $F_2$ ise @ex:wmet-first-balls örneğindedir; her biri her zamanki üreteçleriyle alınmıştır.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\mathbb{Z}^2$ | 5 | 13 | 25 | 41 | 61 | 85 | 113 | 145 | 181 |
| $H(\mathbb{Z})$ | 5 | 17 | 53 | 135 | 299 | 593 | 1069 | 1793 | 2845 |
| $L_2$ | 4 | 10 | 22 | 44 | 84 | 155 | 278 | 490 | 850 |
| $\mathfrak{G}$ | 5 | 11 | 23 | 40 | 68 | 108 | 176 | 271 | 427 |
| $F_2$ | 5 | 17 | 53 | 161 | 485 | 1457 | 4373 | 13121 | 39365 |

Küçük $n$ için sayılar, sonunda hangi grubun en hızlı büyüdüğünü göstermez. $n = 9$'da Heisenberg grubu lambacı grubunun önündedir. Ama $L_2$'nin yuvarları $1.618^n$ gibi büyür (@ex:grow-lamplighter), $H(\mathbb{Z})$'nin yuvarları ise yalnızca $n$'nin bir kuvveti gibi büyür.

Hangi kuvvet? $H(\mathbb{Z})$ içindeki bir matrisin üç koordinatı vardır, bu yüzden $n^3$ beklenir. Sayılar başka bir şey söylüyor. $b(n)$, $cn^d$'ye yakınsa $b(2n)/b(n)$ de $2^d$'ye yakındır. $\mathbb{Z}^2$ için $b(8)/b(4) = 3.54$ olur ve bu oran daha büyük $n$ için $2^2$'ye gider. $H(\mathbb{Z})$ için bir bilgisayar şunu bulur:
$$ b(12) = 8871 , \qquad b(24) = 141225 , \qquad \log_2 \frac{b(24)}{b(12)} = 3.993 . $$
Demek ki kuvvet $4$'tür. Bunun nedeni $z = [x, y]$ elemanıdır: @prop:wmet-heisenberg-centre gereğince $4n$ adımla $z^{n^2}$'ye ulaşırız. $z$ yönünde yuvarın büyüklüğü $n$ değil $n^2$'dir ve $1 + 1 + 2 = 4$ eder.

$yx = xyz^{-1}$ gibi kısa bir bağıntı birçok kelimeyi eşit yapar ve o zaman $b(n)$ küçük kalır. Bu bölümün sorusu şudur. *Hangi grupların yuvarları en çok $n$'nin bir kuvveti kadar hızlı büyür?* Heisenberg grubu nilpotenttir. Bunun bir rastlantı olmadığını göreceğiz.

::: check chk:grow-opening
1. Tablodan $H(\mathbb{Z})$ ve $F_2$ için $\log_2 (b(8)/b(4))$ değerini hesaplayın. Daha büyük $n$ için $b(2n)/b(n)$ oranını alırsanız bu iki sayıdan hangisi sınırsız büyür?
2. Üreteçleri $x^{\pm 1}, y^{\pm 1}$ olan her grup için $b(n)$ en çok $1 + 4 + 4 \cdot 3 + \dots + 4 \cdot 3^{n-1}$ midir? Neden?
:::
