---
title: "Özet"
source: content/T4-elliptic-curves/11-congruent-numbers/summary.md
source_hash: "77a83bc2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $n$ tam sayısı, kenarları rasyonel olan bir dik üçgenin alanıysa kongrüenttir. Karesiz $n$'leri ele almak yeter. 5, 6 ve 7 sayıları kongrüenttir, 1, 2 ve 3 ise değildir (@prop:cnum-five-six-seven, @prop:cnum-one-two-three).
- Alanı $n$ olan üçgenler, işaretleriyle birlikte, iki yönde de açık formüllerle verilen dönüşümlerle, $E_n : y^2 = x^3 - n^2x$ eğrisinin $y \neq 0$ olan noktalarına karşılık gelir (@def:cnum-curve, @thm:cnum-triangles-points).
- Dolayısıyla $n$ ancak ve ancak $E_n(\mathbb{Q})$ grubunun rankı pozitifse kongrüenttir (@thm:cnum-congruent-rank).
- $E_n(\mathbb{Q})$ grubunun burulması, $p \equiv 3 \pmod 4$ asalları modülünde indirgeme gereğince, her zaman $O$, $(0, 0)$, $(\pm n, 0)$ olmak üzere dört noktadır. Bu yüzden bir üçgen sonsuz çoklukta üçgen verir ve bunların büyüklükleri, $E_6$ üzerindeki $(-3, 9)$ noktasının katlarında olduğu gibi, hızla artar; $n = 157$ için olduğu gibi, ilk üçgen bile büyük olabilir (@thm:cnum-torsion, @prop:cnum-infinitely-many).
- $E_n$ eğrisi, $E_1$ eğrisinin $n$ ile kuadratik burgusudur ve $\#E_n(\mathbb{F}_p) = p + 1 - (n/p)\,a_p(E_1)$ olur (@def:cnum-twist, @prop:cnum-twist-count).
- Karesiz $n$ için $E_n$ eğrisinin kök numarası ancak ve ancak $n \equiv 5, 6, 7 \pmod 8$ ise $-1$'dir. Ш sonluysa rank ancak ve ancak bu sınıflarda tek sayıdır (@thm:cnum-parity, ispatsız).
- Tunnell teoremi: karesiz ve kongrüent bir $n$, tek ise $A(n) = 2B(n)$, çift ise $C(n/2) = 2D(n/2)$ eşitliğini sağlar. Karşıtı, Birch ve Swinnerton-Dyer sanısı altında doğrudur. Sayılar her karesiz $n \leq 50$ için soruyu çözer (@thm:cnum-tunnell, ispatsız, @prop:cnum-tunnell-table).
- $p \equiv 5, 7 \pmod 8$ asalları ve $p \equiv 3 \pmod 4$ olmak üzere $2p$ sayıları kongrüenttir. Tian, 5, 6, 7 sınıflarının her birinde, asal çarpan sayısı istenildiği gibi seçilebilen sonsuz çoklukta kongrüent sayı buldu (@prop:cnum-heegner, @prop:cnum-tian, ikisi de ispatsız).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $E_n$ | $y^2 = x^3 - n^2 x$ kongrüent sayı eğrisi | @sec:cnum-curve |
| $\mathcal{T}_n$ | $a^2 + b^2 = c^2$ ve $ab = 2n$ olan $(a, b, c)$ rasyonel üçlüleri | @sec:cnum-curve |
| $T_1, T_2, T_3$ | $E_n$ üzerinde mertebesi 2 olan $(0, 0)$, $(n, 0)$, $(-n, 0)$ noktaları | @sec:cnum-curve |
| $E^{(d)}$ | $E$ eğrisinin $d$ ile kuadratik burgusu | @sec:cnum-twists |
| $a_p(E)$ | $p + 1 - \#E(\mathbb{F}_p)$ izi | @sec:cnum-twists |
| $w(E)$ | $E$ eğrisinin kök numarası, fonksiyonel denkleminin işareti | @sec:cnum-twists |
| $s$ | $E_n$ eğrisinin 2-Selmer rankı; 2-Selmer grubunun $2^{s + 2}$ elemanı vardır | @sec:cnum-twists |
| $A(m)$ | $x^2 + 2y^2 + 8z^2 = m$ üzerindeki tam sayı noktalarının sayısı | @sec:cnum-tunnell |
| $B(m)$ | $x^2 + 2y^2 + 32z^2 = m$ üzerindeki tam sayı noktalarının sayısı | @sec:cnum-tunnell |
| $C(m)$ | $x^2 + 4y^2 + 8z^2 = m$ üzerindeki tam sayı noktalarının sayısı | @sec:cnum-tunnell |
| $D(m)$ | $x^2 + 4y^2 + 32z^2 = m$ üzerindeki tam sayı noktalarının sayısı | @sec:cnum-tunnell |
