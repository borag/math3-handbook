---
title: "20 modülünde bir örüntü"
source: content/T2-algebraic-number-theory/04-ramification/01-ramk-opening.md
source_hash: "64fe1a4b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki deneyle başlıyoruz. Birincisinde T1'in açıklayabildiği bir örüntü vardır. İkincisinde hiçbir denkliğin açıklamadığı bir örüntü vardır ve bu, Galois grubuna götürür.

## Birinci deney

$p$, $2$ ve $5$'ten farklı bir asal olsun. $x^2 \equiv -5 \pmod p$'nin bir çözümü, bir idealin bir ayrılışını verir. $r^2 \equiv -5 \pmod p$ ise A7, @prop:dede-quadratic-primes gereğince, $\mathbb{Z}[\sqrt{-5}]$ içinde, normu $p$ olan iki farklı asalla şu geçerlidir:
$$ (p) = (p, \sqrt{-5} - r)\,(p, \sqrt{-5} + r) $$ {#eq:ramk-opening-split}
Çözüm yoksa $(p)$, normu $p^2$ olan bir asaldır. Demek ki @fig:ramk-opening içindeki dolu noktalar, $(p)$'nin iki çarpanı olan $p$ asallarıdır. Örneğin $4^2 = 16 \equiv -5 \pmod 7$ ve $(7) = (7, \sqrt{-5} - 4)(7, \sqrt{-5} + 4)$'tür. $11$ modülündeki kareler $0, 1, 3, 4, 5, 9$'dur ve $-5 \equiv 6$ bunların arasında değildir, dolayısıyla $(11)$ bir asal idealdir.

$20$ modülündeki tablo T1'in bir sonucudur. $-1$ sayısı ancak ve ancak $p \equiv 1 \pmod 4$ ise $p$ modülünde bir karedir. $5$ sayısı ancak ve ancak $p \equiv \pm 1 \pmod 5$ ise $p$ modülünde bir karedir (T1, @prop:rcp-three-five). $-5 = (-1) \cdot 5$ çarpımı, iki çarpan da kare olduğunda ya da ikisi de kare olmadığında bir karedir. Birinci durum $p \equiv 1, 9 \pmod{20}$'yi, ikincisi $p \equiv 3, 7 \pmod{20}$'yi verir. Demek ki şu geçerlidir:
$$ x^2 \equiv -5 \pmod p \text{ denkliğinin çözümü vardır} \iff p \equiv 1, 3, 7, 9 \pmod{20} . $$ {#eq:ramk-mod-20}

Bu argüman karesel karşılıklılığı kullanır, çünkü $5$ için kural onu kullanır. Doğrudur, ama $20$ sayısının cisimle ne ilgisi olduğunu söylemez. İki ipucuna dikkat çekiyoruz. $-20$ sayısı $\mathbb{Q}(\sqrt{-5})$'in diskriminantıdır. Ve $1, 3, 7, 9$ sınıfları $(\mathbb{Z}/20\mathbb{Z})^\times$'in bir alt grubudur, çünkü $3 \cdot 7 \equiv 1$, $3^2 \equiv 7^2 \equiv 9$ ve $9^2 \equiv 1 \pmod{20}$'dir. Bir alt grup, çekirdeği bu olan bir homomorfizmayı akla getirir. Onu @sec:ramk-frobenius kısmında buluyoruz ve o zaman akıl yürütme öteki yönde ilerler: asalların parçalanması karşılıklılık yasasını ispatlar.

## İkinci deney

Şimdi $x^3 \equiv 2 \pmod p$'yi alın. $5$'ten $43$'e kadar olan asallar için çözümlerin sayısı şöyledir.

| $p$ | 5 | 7 | 11 | 13 | 17 | 19 | 23 | 29 | 31 | 37 | 41 | 43 |
| ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| çözümler | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 3 | 0 | 1 | 3 |

Şimdi üç tür asal vardır. Bir tür kolaydır. $p \equiv 2 \pmod 3$ ise $3$, $\mathbb{F}_p^\times$ grubunun $p - 1$ mertebesi ile aralarında asaldır. Demek ki küp alma $\mathbb{F}_p$'nin birebir örten bir dönüşümüdür ve yalnız bir çözüm vardır. $p \equiv 1 \pmod 3$ ise $\mathbb{F}_p$, $1$'in üç küpkökünü içerir ve ya üç çözüm vardır ya da hiç çözüm yoktur.

Ama hangisi? $7, 13, 19, 37$ asallarında hiç çözüm yoktur, $31, 43, 109, 127, 157$'de üç çözüm vardır. $9$ modülünde birinci liste $7, 4, 1, 1$, ikincisi $4, 7, 1, 1, 4$'tür. Demek ki $9$ modülündeki kalan sonucu belirlemez. $19$ ve $109$ asalları $90$ modülünde aynıdır ve türleri farklıdır. Okur başka modüller deneyebilir. @sec:ramk-shapes, her modülün neden başarısız olduğunu açıklar. Başka tipte bir kural da verir. Uzun vadede bütün asalların altıda birinde üç çözüm, yarısında tek bir çözüm vardır, üçte birinde ise hiç çözüm yoktur.

::: check chk:ramk-opening
1. $p = 101$, $103$ ve $1009$ için $x^2 \equiv -5 \pmod p$'nin çözümü olup olmadığına @eq:ramk-mod-20 ile karar verin.
2. $x^2 \equiv -5 \pmod{29}$'un bir çözümünü bulun ve $\mathbb{Z}[\sqrt{-5}]$'in $29$'un üstündeki iki asalını yazın.
3. $p = 2$ için ve $p = 3$ için $x^3 \equiv 2 \pmod p$'nin kaç çözümü vardır?
:::
