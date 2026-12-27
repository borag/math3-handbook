---
title: Üçlüler, kökler ve en kısa yol
source: content/S12-geometry-and-transformations/09-pythagoras/05-pyth-triples.md
source_hash: "93f526ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

3, 4 ve 5 kenarlı üçgen nadir bir üçgendir: üç kenarı da doğal sayıdır. Dik kenarları doğal sayı olan çoğu dik üçgenin hipotenüsü doğal sayı değildir. Örneğin dik kenarları 2 ve 3 olan üçgende hipotenüs $\sqrt{13}$'tür. Bu kısım bu nadir türden daha fazla üçgen bulur. Sonra bağıntıyı öbür yönde kullanarak $\sqrt{n}$ uzunluklarını çizer ve dikmenin bir doğruya giden en kısa yol olduğunu gösterir.

## Pisagor üçlüleri

::: definition def:pyth-triple (Pisagor üçlüsü)
$a^2 + b^2 = c^2$ eşitliğini sağlayan ve hepsi 0'dan büyük olan üç doğal sayıdan oluşan $a$, $b$, $c$ listesine **Pisagor üçlüsü** denir.
:::

@thm:pyth-converse gereğince, bir Pisagor üçlüsünün sayıları, hipotenüsü $c$ olan bir dik üçgenin kenarlarıdır. 3, 4, 5 üçlüsü en küçüğüdür: $9 + 16 = 25$. 5, 12, 13 üçlüsü bir başkasıdır: $25 + 144 = 169$.

::: proposition prop:pyth-multiple (Bir üçlünün katları)
$a$, $b$, $c$ bir Pisagor üçlüsü ve $k$, 0'dan büyük bir doğal sayı ise $ka$, $kb$, $kc$ de bir Pisagor üçlüsüdür.
:::

::: proof
$(ka)^2 + (kb)^2 = k^2 a^2 + k^2 b^2 = k^2 (a^2 + b^2) = k^2 c^2 = (kc)^2$.
:::

Demek ki 3, 4, 5 üçlüsünden 6, 8, 10 ve 9, 12, 15 ve 30, 40, 50 çıkar. Bu üçgenlerin hepsinin şekli aynıdır. Her biri, bütün kenarları aynı sayıyla çarpılmış 3, 4, 5 üçgenidir.

## Tek sayılar için bir kural

3, 4, 5 ve 5, 12, 13 üçlülerinde bir örüntü var. Hipotenüs, uzun dik kenardan bir fazladır. Buna benzer daha fazla üçlü bulabilir miyiz?

@fig:pyth-odd-triple içindeki resme bakın. $5 \times 5$ birim karelik bir kare, $4 \times 4$ birim karelik bir karenin iki kenarına $4 + 4 + 1 = 9$ birim karelik bir şerit eklenmiş hâlidir. Şeritte 9 birim kare var ve 9 tam karedir: $3^2$. Yani $3^2 + 4^2 = 5^2$.

::: figure fig:pyth-odd-triple {fig=s12-pyth-odd-triple width=0.32}
$5 \times 5$ birim karelik bir kare. Açık renkli karede 16 birim kare, çevresindeki koyu şeritte $4 + 4 + 1 = 9$ birim kare vardır.
:::

Aynı biçimde, kenarı $b + 1$ olan bir kare, kenarı $b$ olan bir kare ile $2b + 1$ birim karelik bir şeritten oluşur:
$$
(b + 1)^2 = b^2 + 2b + 1 .
$$
Şeritteki birim karelerin sayısı olan $2b + 1$ bir $a^2$ tam karesi ise $a^2 + b^2 = (b + 1)^2$ olur ve bir üçlü bulmuş oluruz. $2b + 1$ tek sayıdır, bu yüzden $a$ tek sayı olmalıdır.

::: proposition prop:pyth-odd (Tek sayılardan üçlüler)
$a$, 3 ya da daha büyük bir tek sayı olsun. $b = \dfrac{a^2 - 1}{2}$ ve $c = b + 1$ alın. O zaman $a$, $b$, $c$ bir Pisagor üçlüsüdür.
:::

::: proof
$a^2$ tek sayıdır, bu yüzden $a^2 - 1$ çift sayıdır ve $b$ bir doğal sayıdır. Ayrıca $2b + 1 = a^2$. Böylece $c^2 = (b + 1)^2 = b^2 + 2b + 1 = b^2 + a^2$.
:::

Kural her tek sayı için yeni bir üçlü verir:

| $a$ | $b = (a^2 - 1)/2$ | $c = b + 1$ | kontrol |
| --- | --- | --- | --- |
| 3 | 4 | 5 | $9 + 16 = 25$ |
| 5 | 12 | 13 | $25 + 144 = 169$ |
| 7 | 24 | 25 | $49 + 576 = 625$ |
| 9 | 40 | 41 | $81 + 1600 = 1681$ |
| 11 | 60 | 61 | $121 + 3600 = 3721$ |

Demek ki sonsuz sayıda Pisagor üçlüsü ve kenarları doğal sayı olan sonsuz sayıda dik üçgen şekli vardır. Her üçlü bu kuraldan çıkmaz. 8, 15, 17 üçlüsünde hipotenüs, uzun dik kenardan iki fazladır. @exr:pyth-even-rule bu türden üçlüler için bir kural bulur.

## Köklerden bir sarmal

Bölüm 8, $\sqrt{2}$'nin kenarı 1 olan bir karenin köşegeni olduğunu gösterdi (@prop:irr-diagonal). Pisagor bağıntısı, her $\sqrt{n}$ kökünü aynı yolla bir uzunluk olarak çizmemizi sağlar.

Dik kenarları 1 ve 1 olan bir dik üçgenle başlayın. Hipotenüsü $\sqrt{1 + 1} = \sqrt{2}$'dir. Bu hipotenüsün üzerine yeni bir dik üçgen çizin: hipotenüs $\sqrt{2}$ bir dik kenardır, ona dik olan 1 uzunluğunda bir doğru parçası da öbür dik kenardır. Yeni hipotenüs şudur:
$$
\sqrt{(\sqrt{2})^2 + 1^2} = \sqrt{2 + 1} = \sqrt{3} .
$$
Bunu tekrar tekrar yapın. Her adım kökün altındaki sayıya 1 ekler, bu yüzden hipotenüsler $\sqrt{2}$, $\sqrt{3}$, $\sqrt{4} = 2$, $\sqrt{5}$ diye devam eder. Üçgenler ilk köşenin çevresinde döner ve @fig:pyth-spiral içindeki gibi bir sarmal oluşturur.

::: figure fig:pyth-spiral {fig=s12-pyth-spiral width=0.5}
Dik üçgenlerden bir sarmal. Her dış kenarın uzunluğu 1'dir ve hipotenüsler $\sqrt{2}$, $\sqrt{3}$ ile başlayıp $\sqrt{10}$'a kadar gider.
:::

Yalnızca bir kök çizmek için çoğu zaman daha kısa bir yol vardır. $\sqrt{13}$ için dik kenarları 2 ve 3 olan bir dik üçgen çizin, çünkü $4 + 9 = 13$. $\sqrt{8}$ için dik kenarları 2 ve 2 olan üçgeni kullanın.

## Bir doğruya giden en kısa yol

$P$ bir nokta, $l$ de $P$'den geçmeyen bir doğru olsun. @prop:apl-one-perpendicular-through gereğince, $P$'den geçen ve $l$'ye dik olan yalnızca bir doğru vardır. Bu doğru $l$'yi @fig:pyth-shortest içindeki gibi $H$ noktasında kessin. $PH$ doğru parçası, $P$'den $l$'ye inen dikmedir.

::: figure fig:pyth-shortest {fig=s12-pyth-shortest width=0.5}
Bir $P$ noktası, bir $l$ doğrusu ve $P$'den inen dikmenin ayağı $H$. $l$ üzerindeki başka her $Q$ noktası için $PHQ$ üçgeninin $H$'de bir dik açısı vardır.
:::

::: proposition prop:pyth-shortest (Dikme en kısa yoldur)
$H$, $P$'den $l$ doğrusuna inen dikmenin ayağı olsun. $l$ üzerinde $H$'den farklı her $Q$ noktası için $PQ > PH$ olur.
:::

::: proof
$PHQ$ üçgeninin $H$'de bir dik açısı vardır, bu yüzden $PQ$ onun hipotenüsüdür. @thm:pyth-theorem gereğince
$$
PQ^2 = PH^2 + HQ^2 .
$$
$Q \ne H$ olduğundan $HQ$ uzunluğu 0'dan büyüktür, bu yüzden $PQ^2 > PH^2$. İki uzunluk da pozitiftir, bu yüzden $PQ > PH$ olur (@prop:sqr-root-order).
:::

Demek ki $PH$ uzunluğu, $P$'den $l$ doğrusuna olan en kısa uzaklıktır. Buna noktanın doğruya uzaklığı deriz. Bir tarlada düz bir yola olabildiğince çabuk ulaşmak isteyen bir yürüyüşçü, dikme boyunca yürür.

::: check chk:pyth-triples
1. 20, 21, 29 bir Pisagor üçlüsü müdür?
2. $a = 13$ ile tek sayı kuralını kullanarak bir üçlü bulun.
3. Dik kenarları doğal sayı olan hangi dik üçgenin hipotenüsü $\sqrt{10}$'dur? Bu üçgen, sarmala göre kaç adım kazandırır?
4. Bir musluk düz bir çitten 6 m uzakta. 5 m'lik bir hortum musluktan çite ulaşabilir mi?
:::
