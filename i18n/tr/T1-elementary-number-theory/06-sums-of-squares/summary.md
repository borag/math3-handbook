---
title: Özet
source: content/T1-elementary-number-theory/06-sums-of-squares/summary.md
source_hash: "8ea9e35c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Tek sayı olan bir asal, ancak ve ancak $\equiv 1 \pmod 4$ ise iki karenin toplamıdır (@thm:sqs-two-squares-prime). Bir ispat Thue lemmasını (@thm:sqs-thue) ve $-1$'in bir karekökünü kullanır. Zagier'in ispatı tek bir involüsyon kullanır (@prop:sqs-zagier-involution).
- Brahmagupta-Fibonacci özdeşliği (@prop:sqs-brahmagupta) ölçütü verir: $n$ sayısı, ancak ve ancak $q \equiv 3 \pmod 4$ olan her asal $q$, $n$'nin asal çarpanlara ayrılışında çift üsle yer alıyorsa iki karenin toplamıdır (@thm:sqs-two-squares). Gösterimlerin sayısı $r_2(n) = 4 \sum_{d \mid n} \chi(d)$ olur (@prop:sqs-r2).
- Gauss tam sayılarında kalanlı bölme (@prop:sqs-gaussian-division), Öklid algoritması ve tek türlü çarpanlara ayırma vardır. Asalları $1 + i$, $q \equiv 3 \pmod 4$ olan $q$ asalları ve $p \equiv 1 \pmod 4$ olan $p$ asallarının $a \pm bi$ çarpanlarıdır (@thm:sqs-gaussian-primes). $p$ ile $a + i$'nin bir en büyük ortak böleni, $p$ sayısını $x^2 + y^2$ olarak hızla yazar (@alg:sqs-two-squares).
- Her negatif olmayan tam sayı dört karenin toplamıdır (@thm:sqs-four-squares). Bunun ispatı Euler özdeşliğine (@prop:sqs-euler-identity) ve iniş yöntemine dayanır. $4^a(8b + 7)$ biçimindeki sayılar üç karenin toplamı değildir (@prop:sqs-three-squares-obstruction), diğer bütün sayılar üç karenin toplamıdır (@prop:sqs-three-squares).
- Waring probleminde $g(2) = 4$, $g(3) = 9$ ve $g(4) = 19$ olur ve her $k$ için $g(k)$ sonludur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $r_2(n)$ | $x^2 + y^2 = n$ olan $(x, y)$ tam sayı ikililerinin sayısı | @sec:sqs-two-all |
| $\chi(d)$ | çift $d$ için 0, $d \equiv 1 \pmod 4$ için 1 ve $d \equiv 3 \pmod 4$ için $-1$ | @sec:sqs-two-all |
| $\mathbb{Z}[i]$ | $a + bi$ biçimindeki Gauss tam sayılarının halkası | @sec:sqs-gaussian |
| $N(\alpha)$ | $a + bi$ Gauss tam sayısının $a^2 + b^2$ normu | @sec:sqs-gaussian |
| $r_4(n)$ | kareleri toplamı $n$ olan tam sayı dörtlülerinin sayısı | @sec:sqs-four |
| $g(k)$ | her pozitif tam sayıyı, üssü $k$ olan $s$ tane kuvvetin toplamı olarak yazmaya yeten en küçük $s$ | @sec:sqs-three-waring |
