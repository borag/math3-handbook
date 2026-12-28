---
title: "$x^2 + bx + c$ biçimindeki üç terimliler"
source: content/S15-polynomials-and-quadratic-equations/05-factoring/02-fac-trinomials.md
source_hash: "2940d195"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Girişte $x^2 + 5x + 6 = (x + 2)(x + 3)$ eşitliğini karolarla bulduk. Karolarla çalışmak yavaştır ve negatif sayılarla pek işe yaramaz. Şimdi bunların arkasındaki kuralı bulalım. $x + p$ biçimindeki iki parantezin çarpımını açın:
$$ (x + p)(x + q) = x^2 + qx + px + pq = x^2 + (p + q)x + pq. $$
$x$'in katsayısı $p + q$ toplamıdır, sabit terim ise $pq$ çarpımıdır. Girişte $2 + 3 = 5$ ve $2 \cdot 3 = 6$ idi.

::: definition def:fac-quadratic-trinomial (İkinci dereceden üç terimli)
$a \ne 0$ olmak üzere $ax^2 + bx + c$ biçimindeki ikinci dereceden bir polinoma, üç katsayısı $a$, $b$ ve $c$ olan bir ifade olarak bakıldığında **ikinci dereceden üç terimli** denir. Bu kısımda baş katsayı $a = 1$'dir.
:::

“Üç terimli” adı üç terim demektir. Bu adı $b$ ya da $c$ sıfır olduğunda da kullanırız, ama ilginç durum üç terimin bulunduğu durumdur.

## Toplam ve çarpım kuralı

::: proposition prop:fac-monic
$b$, $c$, $p$ ve $q$ birer sayı olsun. O zaman $x^2 + bx + c = (x + p)(x + q)$ eşitliği, ancak ve ancak $p + q = b$ ve $pq = c$ ise her $x$ sayısı için sağlanır.
:::

::: proof
Önce $p + q = b$ ve $pq = c$ olsun. Yukarıdaki açılım her $x$ için $(x + p)(x + q) = x^2 + (p + q)x + pq = x^2 + bx + c$ verir.

Şimdi her $x$ için $x^2 + bx + c = (x + p)(x + q)$ olsun. Açılıma göre her $x$ için $x^2 + bx + c = x^2 + (p + q)x + pq$ olur. $x = 0$ koyun: bu $c = pq$ verir. Sonra iki taraftan $x^2 + c$ çıkarın. Geriye her $x$ için $bx = (p + q)x$ kalır. $x = 1$ koyun: bu $b = p + q$ verir.
:::

Demek ki $x^2 + bx + c$ ifadesini çarpanlarına ayırmak için çarpımı $c$, toplamı $b$ olan iki sayı ararız. Tam sayılarda çarpımı verilen bir sayı olan çiftler azdır, bu yüzden hepsini sıralayabiliriz.

::: example ex:fac-list
$x^2 + 7x + 12$ ifadesini çarpanlarına ayırın.

$pq = 12$ ve $p + q = 7$ olmalı. Çarpım ve toplam pozitif olduğu için iki sayı da pozitiftir. Çarpımı 12 olan çiftleri ve toplamlarını sıralayın:

| $p$ | $q$ | $p + q$ |
|---|---|---|
| 1 | 12 | 13 |
| 2 | 6 | 8 |
| 3 | 4 | 7 |

3 ve 4 çiftinin toplamı 7'dir. Demek ki $x^2 + 7x + 12 = (x + 3)(x + 4)$. Kontrol edin: $(x + 3)(x + 4) = x^2 + 4x + 3x + 12 = x^2 + 7x + 12$.
:::

@fig:fac-pairs içinde çiftler, 12 birim kareden oluşan dikdörtgenler olarak gösteriliyor. Her dikdörtgen bir çift verir ve dikdörtgenin çevresinin yarısı toplamdır. Toplam, uzun ince dikdörtgen için en büyük, kareye en yakın dikdörtgen için en küçüktür.

::: figure fig:fac-pairs {fig=s15-fac-pairs width=0.9}
Kenarları doğal sayı olan ve alanı 12 olan üç dikdörtgen: 1 ile 12, 2 ile 6 ve 3 ile 4. Kenarların toplamları 13, 8 ve 7'dir. Yalnızca sonuncusu $x^2 + 7x + 12$ ifadesine uyar.
:::

## $p$ ve $q$'nun işaretleri

$b$ ya da $c$ negatif olduğunda işaretler nereye bakacağımızı söyler.

1. $c > 0$ ise çarpım pozitif olduğu için $p$ ve $q$ aynı işaretlidir. Ortak işaretleri $b = p + q$'nun işaretidir.
2. $c < 0$ ise $p$ ve $q$ ters işaretlidir. Mutlak değeri büyük olan sayı $b$'nin işaretini taşır.

@fig:fac-signs dört durumu bir tabloda gösteriyor.

::: figure fig:fac-signs {fig=s15-fac-signs width=0.75}
$x^2 + bx + c = (x + p)(x + q)$ içindeki $p$ ve $q$'nun işaretleri, $b$ ve $c$'nin işaretlerinden okunur. $c > 0$ iken iki sayı da $b$'nin işaretini taşır. $c < 0$ iken işaretler farklıdır ve mutlak değerce büyük olan sayı $b$'nin işaretini taşır.
:::

::: example ex:fac-signs
(a) $x^2 - 9x + 20$. Burada $c = 20 > 0$ ve $b = -9 < 0$, yani iki sayı da negatiftir. $(-1, -20)$, $(-2, -10)$, $(-4, -5)$ çiftlerinin toplamları $-21$, $-12$, $-9$'dur. Demek ki $x^2 - 9x + 20 = (x - 4)(x - 5)$.

(b) $x^2 + 2x - 15$. Burada $c < 0$, yani işaretler farklıdır ve mutlak değerce büyük olan sayı pozitiftir. $5$ ve $-3$ çiftinin toplamı 2'dir. Demek ki $x^2 + 2x - 15 = (x + 5)(x - 3)$.

(c) $x^2 - x - 12$. İşaretler farklıdır ve mutlak değerce büyük olan sayı negatiftir. $-4$ ve $3$ çiftinin toplamı $-1$'dir. Demek ki $x^2 - x - 12 = (x - 4)(x + 3)$.

(d) $a^2 - 5ab + 6b^2$. Bunu, $a$'ya göre katsayıları $-5b$ ve $6b^2$ olan bir üç terimli olarak ele alın. Çarpımı $6b^2$, toplamı $-5b$ olan çifti arıyoruz: $-2b$ ve $-3b$. Demek ki $a^2 - 5ab + 6b^2 = (a - 2b)(a - 3b)$.
:::

::: pitfall pit:fac-sum-only
Çarpımı doğru, toplamı yanlış olan bir çift yanlış cevap verir. $x^2 + x - 12$ için $4$ ve $-3$ çiftinin toplamı $1$'dir, ama $-4$ ve $3$ çiftinin toplamı $-1$'dir. İkisinin de çarpımı $-12$'dir. Demek ki $x^2 + x - 12 = (x + 4)(x - 3)$ ve $(x - 4)(x + 3)$ yanlıştır. Toplamı ve çarpımı her zaman kontrol edin.
:::

## Kılık değiştirmiş bir üç terimli

Bazı polinomlar yeni bir harfe göre üç terimlidir. $x^4 - 5x^2 + 4$ ifadesinde $x$'in yalnızca çift kuvvetleri görünür. $t = x^2$ yazın: polinom $t^2 - 5t + 4 = (t - 1)(t - 4)$ olur. $x^2$'yi yerine geri koyun:
$$ x^4 - 5x^2 + 4 = \left(x^2 - 1\right)\left(x^2 - 4\right) = (x - 1)(x + 1)(x - 2)(x + 2). $$
Son adım iki kare farkını iki kez kullanır. Aynı fikir $(x + 1)^2 + 3(x + 1) + 2$ ifadesini de çarpanlarına ayırır: $t = x + 1$ ile bu ifade $t^2 + 3t + 2 = (t + 1)(t + 2) = (x + 2)(x + 3)$ olur.

## Hiçbir çift olmadığında

Her üç terimli tam sayılarla çarpanlarına ayrılmaz. $x^2 + 3x + 5$ için çarpımı 5 olan çiftler $(1, 5)$ ve $(-1, -5)$'tir ve toplamları 6 ve $-6$'dır. İki toplam da 3 değildir, yani böyle $p$ ve $q$ tam sayıları yoktur. Liste sonlu olduğu için bu bir ispattır. Kısım 5'te aynısını $x^2 + x + 1$ için ispatlayacağız ve Bölüm 8 her üç terimli için bir test verecek.

::: check chk:fac-trinomials
1. $x^2 + 8x + 15$, $x^2 - 10x + 21$ ve $x^2 + 4x - 21$ ifadelerini çarpanlarına ayırın.
2. $y^2 - y - 30$ ve $x^2 - 7xy + 12y^2$ ifadelerini çarpanlarına ayırın.
3. $x^4 - 10x^2 + 9$ ifadesini tamamen çarpanlarına ayırın.
4. Hangi $b$ tam sayıları için $x^2 + bx + 6$ tam sayılarla çarpanlarına ayrılır?
:::
