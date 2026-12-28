---
title: Ortak çarpanlar ve gruplandırma
source: content/S15-polynomials-and-quadratic-equations/05-factoring/01-fac-common.md
source_hash: "a4a770ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dikdörtgenin alanı $6x^2 + 9x$ ve bir kenarı $3x$. Öbür kenarın uzunluğu nedir? $3x \cdot q = 6x^2 + 9x$ olacak şekilde bir $q$ polinomuna ihtiyacımız var. $3x \cdot 2x = 6x^2$ ve $3x \cdot 3 = 9x$ olduğundan, dağılma özelliği şunu verir:
$$ 6x^2 + 9x = 3x(2x + 3). $$
Demek ki öbür kenar $2x + 3$'tür (@fig:fac-common).

::: figure fig:fac-common {fig=s15-fac-common width=0.75}
Alanı $6x^2 + 9x$ olan ve bir kenarı $3x$ olan bir dikdörtgen. Dikdörtgen, $3x \cdot 2x = 6x^2$ alanlı bir parçaya ve $3x \cdot 3 = 9x$ alanlı bir parçaya ayrılır. Öbür kenar $2x + 3$'tür.
:::

Bir polinomu *çarpanlarına ayırmak*, onu iki ya da daha fazla polinomun çarpımı olarak yazmaktır. Polinomdan daha basit çarpanlar istiyoruz: sayı olmayan her çarpanın derecesi daha düşüktür. Bu sözcük önceki yıllardan gelir; orada $12 = 2 \cdot 2 \cdot 3$ ve $2a + 2b = 2(a + b)$ yazmıştık.

## En büyük ortak bölen

$6x^2 + 9x$ ifadesinde her terim $3x$'in katıdır. Bir polinomun her terimini bölen bir tek terimliye, terimlerin *ortak çarpanı* denir.

::: definition def:fac-gcf (En büyük ortak bölen)
Bir polinomun terimlerinin katsayıları tam sayı olsun. Terimlerin *en büyük ortak böleni*, katsayısı katsayıların en büyük ortak böleni olan ve her harfin kuvveti o harfin terimlerdeki en küçük üssü olan tek terimlidir.
:::

$6x^2 + 9x$ için 6 ile 9'un en büyük ortak böleni 3'tür ve $x$'in en küçük kuvveti $x^1$'dir. Bu yüzden en büyük ortak bölen $3x$'tir. Onu dışarı almak için her terimi ona bölün ve bölümleri bir parantezin içine yazın.

::: example ex:fac-gcf
(a) $10a^3 - 15a^2 = 5a^2(2a - 3)$.

(b) $4x^3y - 6x^2y^2 + 2x^2y = 2x^2y\left(2x - 3y + 1\right)$. Son terim $2x^2y$ ortak çarpanın kendisidir, bu yüzden bölümü 1'dir.

(c) $-3x^2 + 12x = -3x(x - 4)$. Baş katsayı negatif olduğunda parantez pozitif bir terimle başlasın diye çoğunlukla negatif bir çarpanı dışarı alırız.

Her cevabı açarak kontrol edin. (b) için: $2x^2y \cdot 2x - 2x^2y \cdot 3y + 2x^2y \cdot 1 = 4x^3y - 6x^2y^2 + 2x^2y$.
:::

::: pitfall pit:fac-lost-one
Bir terim ortak çarpana eşitse, onun parantezdeki yeri 0 değil, 1'dir. $2x^2y\left(2x - 3y\right) = 4x^3y - 6x^2y^2 + 2x^2y$ eşitliği yanlıştır: sol tarafın açılımında yalnızca iki terim vardır. Terimleri saymak yardımcı olur: parantezde polinomdaki kadar terim olmalıdır.
:::

Aynı fikir doğal sayılar için de işe yarar. $17 \cdot 23 + 17 \cdot 77$ işlemini hesaplamak için 17'yi dışarı alın: $17(23 + 77) = 17 \cdot 100 = 1700$.

## Parantez biçiminde bir ortak çarpan

Bir ortak çarpan, birden fazla terimi olan bir polinom olabilir.
$$ x(y + 2) - 3(y + 2) $$
ifadesinde iki terim de $y + 2$ parantezini içerir. Onu tek bir blok sayarız ve dışarı alırız:
$$ x(y + 2) - 3(y + 2) = (y + 2)(x - 3). $$
Bu, $B = y + 2$ için $xB - 3B = B(x - 3)$ dağılma özelliğidir.

Bazen parantezler yalnızca işaretleri farklıdır. $2 - x = -(x - 2)$ olduğundan onları eşit yapabiliriz:
$$ 5(x - 2) + y(2 - x) = 5(x - 2) - y(x - 2) = (x - 2)(5 - y). $$

::: pitfall pit:fac-sign-bracket
$a - b$ ve $b - a$ parantezleri eşit değildir: birbirinin ters işaretlisidir. Bir parantezi dışarı almadan önce her terimde aynı olduğunu kontrol edin ve gerektiğinde $b - a = -(a - b)$ ile bir işareti değiştirin.
:::

## Gruplandırarak çarpanlara ayırma

Dört terimli bir polinomun dört terime birden ortak bir çarpanı olmayabilir, ama terimleri, her birinde ortak bir çarpan bulunan iki grup oluşturabilir. Şu polinoma bakın:
$$ x^3 + 2x^2 + 3x + 6. $$
İlk iki terimin ortak çarpanı $x^2$, son iki terimin ortak çarpanı 3'tür:
$$ x^3 + 2x^2 + 3x + 6 = x^2(x + 2) + 3(x + 2). $$
Şimdi $x + 2$ parantezi iki grupta da ortaktır ve onu dışarı alırız:
$$ x^2(x + 2) + 3(x + 2) = (x + 2)\left(x^2 + 3\right). $$

::: definition def:fac-grouping (Gruplandırarak çarpanlara ayırma)
Bir polinomun terimlerini gruplara ayıran ve her grubun ortak çarpanını dışarı alan yönteme **gruplandırarak çarpanlara ayırma** denir. Yöntem sonra bütün gruplarda ortak olan bir parantezi dışarı alır.
:::

Yöntem işe yarar, çünkü bir çarpımın açılımını tersten okumaktır. Dört terim için
$$ (a + b)(x + y) = ax + ay + bx + by $$
açılımında $a(x + y)$ ve $b(x + y)$ olmak üzere iki grup vardır. @fig:fac-grouping iki grubu ortak bir kenarı olan iki dikdörtgen olarak gösterir.

::: figure fig:fac-grouping {fig=s15-fac-grouping width=0.85}
(a) Her biri iki parçaya ayrılmış iki dikdörtgen, $a(x + y)$ ve $b(x + y)$. (b) Ortak kenarları $x + y$'dir, bu yüzden birlikte tek bir $(a + b)(x + y)$ dikdörtgeni oluştururlar.
:::

::: example ex:fac-grouping
(a) $ax - ay + 2x - 2y = a(x - y) + 2(x - y) = (x - y)(a + 2)$.

(b) $x^3 - 3x^2 + 4x - 12 = x^2(x - 3) + 4(x - 3) = (x - 3)\left(x^2 + 4\right)$.

(c) $xy - 6 + 2x - 3y$. İlk iki terimin ortak çarpanı yoktur. Sırayı değiştirin: $xy + 2x - 3y - 6 = x(y + 2) - 3(y + 2) = (x - 3)(y + 2)$.

(d) $2ab - b - 10a + 5$. İlk iki terimi ve son iki terimi gruplayın: $b(2a - 1) - 5(2a - 1) = (2a - 1)(b - 5)$. İşarete dikkat edin: $-10a + 5 = -5(2a - 1)$.
:::

(c)'de ilk gruplama başarısız olur ve terimlerin yeni bir sırası yardımcı olur. Terimlerin hiçbir sırası ortak bir parantez vermiyorsa gruplandırma işe yaramaz.

::: example ex:fac-grouping-fail
$x^3 + x^2 + x + 2$ polinomu gruplandırarak çarpanlarına ayrılmaz. $x^2(x + 1) + (x + 2)$ gruplaması birbirinden farklı iki parantez verir. $\left(x^3 + x\right) + \left(x^2 + 2\right) = x\left(x^2 + 1\right) + \left(x^2 + 2\right)$ gruplaması da başarısızdır, $\left(x^3 + 2\right) + \left(x^2 + x\right)$ gruplaması da. Aslında bir $r$ tam sayısı için $x - r$ çarpanı da yoktur. Böyle bir çarpan, $s$ ve $t$ tam sayıları için $x^3 + x^2 + x + 2 = (x - r)\left(x^2 + sx + t\right)$ verirdi. Sabit terimler $-rt = 2$ verir, yani $r$, 2'yi böler. $x = r$ için değer 0 olurdu. Ama $1$, $-1$, $2$ ve $-2$ için değerler $5$, $1$, $16$ ve $-4$'tür.
:::

## Çarpanlara ayırmayla bir ispat

Çarpanlara ayırma, tam sayılarla ilgili sonuçları ispatlamaya da yarar.

::: proposition prop:fac-three-consecutive
Her $n$ tam sayısı için $n^3 - n$ sayısı 6'ya bölünebilir.
:::

::: proof
Ortak çarpan $n$'yi dışarı alın, sonra iki kare farkını kullanın:
$$ n^3 - n = n\left(n^2 - 1\right) = (n - 1)n(n + 1). $$
Demek ki $n^3 - n$ üç ardışık tam sayının çarpımıdır. İki ardışık sayıdan biri çifttir, bu yüzden çarpım çifttir. Üç ardışık sayıdan biri 3'ün katıdır, bu yüzden çarpım 3'ün katıdır. Hem 2'nin hem 3'ün katı olan bir sayı 6'nın katıdır.
:::

Örneğin $5^3 - 5 = 120 = 4 \cdot 5 \cdot 6$ ve $120 = 6 \cdot 20$.

::: check chk:fac-common
1. En büyük ortak böleni dışarı alın: $14x^2 - 21x$, $9a^3b^2 + 6a^2b^3 - 3a^2b^2$.
2. $3x(x - 5) + 7(x - 5)$ ve $a(b - 4) - 2(4 - b)$ ifadelerini çarpanlarına ayırın.
3. Gruplandırarak çarpanlarına ayırın: $x^3 + 5x^2 + 2x + 10$ ve $ab + 3a - 2b - 6$.
4. $37 \cdot 64 + 37 \cdot 36$ işlemini zihninizden hesaplayın.
:::
