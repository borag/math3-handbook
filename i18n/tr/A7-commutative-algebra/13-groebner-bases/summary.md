---
title: "Özet"
source: content/A7-commutative-algebra/13-groebner-bases/summary.md
source_hash: "418b7251"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir tek terimli sıralaması, tek terimliler üzerinde, çarpımların uyduğu ve $1$'in en küçük olduğu bir tam sıralamadır. Bu bir iyi sıralamadır (@prop:grob-well-ordered). Başlıca örnekler lex, grlex ve grevlex'tir; grlex ile grevlex iki değişkende çakışır, üç değişkende çakışmaz.
- Sıfırdan farklı $f_1, \dots, f_s$'ye bölme $f = \sum_i q_i f_i + r$ verir; $r$'nin hiçbir terimi herhangi bir $\mathrm{LM}(f_i)$'ye bölünmez ve $\mathrm{LM}(q_i f_i) \le \mathrm{LM}(f)$'dir (@thm:grob-division). Genel olarak $r$ listenin sırasına bağlıdır.
- $I$'nın bir Gröbner tabanı, $I$'nın, baş tek terimlileri $\operatorname{in}(I)$'yı üreten sıfırdan farklı elemanlarının sonlu bir kümesidir. Her idealin bir Gröbner tabanı vardır ve bu taban ideali üretir (@prop:grob-exists).
- Bir Gröbner tabanına bölmede kalan biriciktir (@prop:grob-unique-remainder) ve ancak ve ancak $0$ ise $f \in I$'dır (@cor:grob-membership).
- Sıfırdan farklı üreteçler ancak ve ancak bütün S-polinomlarının kalanı $0$ ise bir Gröbner tabanı oluşturur (@thm:grob-criterion). Buchberger algoritması $0$ olmayan kalanları ekler ve durur (@thm:grob-algorithm).
- Her idealin her sıralama için yalnız bir indirgenmiş Gröbner tabanı vardır (@thm:grob-reduced). Bu, iki idealin eşit olup olmadığına karar verir.
- Lex'te bir Gröbner tabanının $x_1, \dots, x_l$ içermeyen elemanları, $I_l$ yok etme idealinin bir Gröbner tabanını oluşturur (@thm:grob-elimination). $(t^2, t^3)$ noktaları için bu, $y^3 - z^2$'yi verir.
- Standart tek terimliler $P/I$'nın bir tabanını verir. $I$ homojen ise $I$ ve $\operatorname{in}(I)$'nın Hilbert fonksiyonu, her sıralama için, aynıdır (@prop:grob-macaulay). Burulmuş kübiğinki $3d + 1$'dir.
- $f$ ancak ve ancak $I$ ve $1 - tf$'nin indirgenmiş tabanı $\{1\}$ ise $\operatorname{rad}(I)$ içindedir (@prop:grob-radical-membership). $tI$ ve $(1 - t)J$'den $t$'yi yok etmek $I \cap J$'yi verir (@prop:grob-intersection).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{LT}(f)$ | sıfırdan farklı bir $f$ polinomunun, katsayısıyla birlikte, baş terimi | @sec:grob-orders |
| $\mathrm{LM}(f)$ | sıfırdan farklı bir $f$ polinomunun, katsayısı 1 olan baş tek terimlisi | @sec:grob-orders |
| $\mathrm{LC}(f)$ | sıfırdan farklı bir $f$ polinomunun baş katsayısı | @sec:grob-orders |
| $\operatorname{in}(I)$ | bir $I$ idealinin, sıfırdan farklı elemanlarının baş tek terimlileriyle üretilen baş terim ideali | @sec:grob-orders |
| $S(f, g)$ | sıfırdan farklı $f$ ve $g$ polinomlarının S-polinomu | @sec:grob-buchberger |
| $I_l$ | $I$'nın $l$'inci yok etme ideali, yani $x_1, \dots, x_l$ içermeyen elemanları | @sec:grob-elimination |
