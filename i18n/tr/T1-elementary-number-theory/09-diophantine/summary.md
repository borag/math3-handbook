---
title: Özet
source: content/T1-elementary-number-theory/09-diophantine/summary.md
source_hash: "da705ba4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir Diofant denkleminde tam sayı ya da rasyonel çözümler aranır (@def:dio-diophantine). İlk araçlar çarpanlara ayırma, denklikler ve büyüklük sınırlarıdır.
- $b$ çift olan ilkel Pisagor üçlüleri, $m > n > 0$ aralarında asal ve zıt pariteli olmak üzere $(m^2 - n^2, 2mn, m^2 + n^2)$ biçimindedir (@thm:dio-pythagorean). $(-1, 0)$ noktasından geçen doğrular birim çemberin bütün rasyonel noktalarını verir (@prop:dio-rational-circle) ve Berggren'in üç dönüşümü ilkel üçlüleri bir ağaç biçiminde dizer (@alg:dio-triples).
- Sonsuz iniş, her çözüm daha küçük bir çözüm verdiğinde çözüm kümesinin boş olduğunu gösterir (@prop:dio-descent). Bu yöntem $x^4 + y^4 = z^2$ denkleminin pozitif çözümü olmadığını ispatlar (@thm:dio-fermat-four). Böylece Fermat'nın son teoremi $n = 4$ için doğrudur (@prop:dio-flt4) ve hiçbir kare kongrüent sayı değildir (@thm:dio-right-triangle).
- Bir rasyonel noktası olan bir koniğin sonsuz sayıda rasyonel noktası vardır ve bunlar o noktadan geçen doğrularla elde edilir (@prop:dio-conic-line). Legendre'ın teoremi, $ax^2 + by^2 + cz^2 = 0$ denkleminin sıfırdan farklı bir çözümü olup olmadığına işaretler ve karesel kalanlar yoluyla karar verir (@thm:dio-legendre).
- $\mathbb{Z}[\sqrt{-2}]$ içinde tek türlü çarpanlara ayırma, $y^2 = x^3 - 2$ denkleminin yalnızca $(3, \pm 5)$ noktalarına sahip olduğunu gösterir (@prop:dio-mordell-minus-two). Bir karesel kalan argümanı da $y^2 = x^3 + 7$ denkleminin hiç çözümü olmadığını gösterir (@prop:dio-lebesgue).
- Fermat'nın son teoremi (@def:dio-flt) tek tek üsler için Euler, Dirichlet, Legendre ve Lamé tarafından, düzenli asallar için Kummer tarafından, tümüyle de 1995'te Wiles ve Taylor tarafından ispatlandı.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $C(\mathbb{Q})$ | $C$ eğrisinin rasyonel noktalarının kümesi | @sec:dio-conics |
| $\mathbb{Z}[\sqrt{-2}]$ | $a$ ve $b$ tam sayı olmak üzere $a + b \sqrt{-2}$ sayılarının halkası | @sec:dio-cubic |
