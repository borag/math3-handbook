---
title: En büyük ortak bölen
source: content/S17-functions-and-graphs/07-dividing-polynomials/05-pdiv-gcd.md
source_hash: "5a35687a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$$ p(x) = x^3 - 2x^2 - 5x + 6 \qquad \text{ve} \qquad s(x) = x^3 - 6x^2 + 11x - 6 $$
polinomlarının ortak bir kökü var mı? Çarpanlara ayırmayı gerektirmeyen bir yol var. Bir $a$ sayısı ikisinin de köküyse farklarının da köküdür:
$$ p(x) - s(x) = 4x^2 - 16x + 12 = 4\left(x^2 - 4x + 3\right) = 4(x - 1)(x - 3). $$
Demek ki ortak kök ancak 1 ya da 3 olabilir. Deneyince $p$ ve $s$ polinomlarının iki sayıda da 0 olduğu görülür. Bu yüzden ortak kökler 1 ve 3'tür.

Aynı fikir, doğal sayıların en büyük ortak bölenini de bulur. 91 ve 35'in bir ortak böleni, $91 - 2 \cdot 35 = 21$ sayısını da böler. Bu yüzden 91, 35 ikilisini daha küçük olan 35, 21 ikilisiyle değiştirebiliriz ve böyle sürdürürüz. Bu kısımda aynı işi polinomlarla yapacağız.

## Ortak bölenler

Bir $u$ polinomu için $p = g\,u$ oluyorsa, yani $p$ polinomu $g$ polinomuna tam bölünüyorsa, $g \ne 0$ polinomu $p$ polinomunu *böler*. $p$ ve $s$ polinomlarının bir *ortak böleni*, ikisini de bölen bir polinomdur. $c \ne 0$ olan her sayı her polinomu böler, çünkü $p = c \cdot \frac{1}{c}p$. Ayrıca $g$ polinomu $p$ polinomunu bölüyorsa $c\,g$ de böler. Bu yüzden, birbirinin sayı katı olan ortak bölenlerden baş katsayısı 1 olanı seçeriz.

::: definition def:pdiv-gcd (En büyük ortak bölen)
$p$ ve $s$ polinomlarından en az biri 0'dan farklı olsun. $p$ ve $s$ polinomlarının monik ortak bölenlerinden derecesi en büyük olana bu **iki polinomun en büyük ortak böleni** denir. Bunu $\operatorname{EBOB}(p, s)$ ile yazarız.
:::

Buradaki “en büyük”, “derecesi en büyük” demektir. @thm:pdiv-euclid, bu özelliği taşıyan tek bir polinom olduğunu gösterir.

Baştaki ikili için $x - 1$, $x - 3$ ve $x^2 - 4x + 3$ monik ortak bölenlerdir, çünkü $p = \left(x^2 - 4x + 3\right)(x + 2)$ ve $s = \left(x^2 - 4x + 3\right)(x - 2)$. Derecesi 3 olan bir ortak bölen, $p$ polinomunun bir sayı katı ve $s$ polinomunun bir sayı katı olurdu. Oysa $p$, $s$ polinomunun bir sayı katı değildir. Bu yüzden $\operatorname{EBOB}(p, s) = x^2 - 4x + 3$.

::: example ex:pdiv-not-gcd
$2x^2 - 8x + 6$ polinomu $p$ ve $s$ polinomlarını böler ve derecesi en büyük derece olan 2'dir. Ama monik olmadığı için en büyük ortak bölen değildir.
:::

## Öklid algoritması

Sıradaki lemma, algoritmanın adımıdır. $r$ kalan olmadığında bile her polinom için geçerlidir.

::: lemma lem:pdiv-same-divisors (Bölme ortak bölenleri korur)
$p$, $s$, $q$ ve $r$ polinomları için $p = s\,q + r$ olsun. O zaman $p$ ve $s$ polinomlarının ortak bölenleri, $s$ ve $r$ polinomlarının ortak bölenleriyle aynıdır.
:::

::: proof
$g$, $p$ ve $s$ polinomlarını bölsün: $p = g\,u$ ve $s = g\,v$. O zaman $r = p - s\,q = g\,u - g\,v\,q = g\,(u - v\,q)$ olur, yani $g$ polinomu $r$ polinomunu böler. Demek ki $g$, $s$ ve $r$ polinomlarının ortak bölenidir.

Şimdi $g$, $s$ ve $r$ polinomlarını bölsün: $s = g\,v$ ve $r = g\,w$. O zaman $p = s\,q + r = g\,(v\,q + w)$ olur, yani $g$ polinomu $p$ polinomunu böler. Demek ki $g$, $p$ ve $s$ polinomlarının ortak bölenidir.
:::

::: theorem thm:pdiv-euclid (Öklid algoritması)
$p$ ve $s$ polinomları için $s \ne 0$ olsun. $p$ polinomunu $s$ polinomuna bölün, kalan $r_1$ olsun. $r_1 \ne 0$ ise $s$ polinomunu $r_1$ polinomuna bölün, kalan $r_2$ olsun. $r_2 \ne 0$ ise $r_1$ polinomunu $r_2$ polinomuna bölün, kalan $r_3$ olsun ve böyle sürdürün.

1. En çok ($s$ polinomunun derecesi) $+ 1$ bölmeden sonra bir kalan 0 olur.
2. $g$, 0 olmayan son kalan olsun ($r_1 = 0$ ise $g = s$). O zaman $g$ polinomu $p$ ve $s$ polinomlarını böler ve $p$ ile $s$ polinomlarının her ortak böleni $g$ polinomunu böler.
3. $\operatorname{EBOB}(p, s)$, $g$ polinomunun baş katsayısına bölünmüş hâlidir ve derecesi en büyük olan tek monik ortak bölendir.
:::

::: proof
1. @thm:pdiv-division gereğince, kalanlar 0 olmadığı sürece $s$, $r_1$, $r_2$, ... polinomlarının dereceleri her adımda en az 1 azalır. Bir derece en az 0'dır, bu yüzden en çok ($s$ polinomunun derecesi) $+ 1$ adımdan sonra bir kalan 0 olur.

2. $r_{-1} = p$ ve $r_0 = s$ yazın. O zaman bölmeler $j = 1, 2, \ldots$ için $r_{j-2} = r_{j-1}\,q_j + r_j$ biçimindedir ve $g = r_k$ 0 olmayan son kalandır, yani $r_{k-1} = g\,q_{k+1} + 0$. Her bölme için bir kez kullanılan @lem:pdiv-same-divisors ile gösterilen lemmaya göre
$$ (p, s), \ (s, r_1), \ (r_1, r_2), \ \ldots, \ (r_{k-1}, g) $$
ikililerinin hepsinin ortak bölenleri aynıdır. $r_{k-1} = g\,q_{k+1}$ olduğundan, bir polinom $r_{k-1}$ ve $g$ polinomlarını ancak ve ancak $g$ polinomunu bölüyorsa böler. Bu yüzden $p$ ve $s$ polinomlarının ortak bölenleri, $g$ polinomunu bölen polinomlardır. $g = g \cdot 1$ olduğundan $g$ polinomu da bunlardan biridir.

3. $h$, $p$ ve $s$ polinomlarının bir ortak böleni olsun. 2. maddeye göre bir $u$ polinomu için $g = h\,u$ olur ve $g \ne 0$ olduğu için $u \ne 0$ olur. @prop:poly-degree-product gereğince $g$ polinomunun derecesi, $h$ ile $u$ polinomlarının derecelerinin toplamıdır. Böylece $h$ polinomunun derecesi $g$ polinomunun derecesinden büyük değildir ve $g$ polinomu, ortak bölenler arasında derecesi en büyük olandır. $h$'nin derecesi de bu en büyük dereceyse $u$, $c \ne 0$ olan bir sayıdır ve $h = \frac{1}{c}g$ olur. Bu $h$ yalnızca $c$, $g$ polinomunun baş katsayısı olduğunda monik olur. Bu yüzden derecesi en büyük olan ortak bölenlerden yalnızca biri moniktir.
:::

Bir sonraki bölmeden önce bir kalanı sıfırdan farklı bir sayıyla çarpabiliriz. Bu, ortak bölenleri korur ve kesirleri ortadan kaldırabilir.

::: example ex:pdiv-euclid-cubics
$p(x) = x^3 - 2x^2 - 5x + 6$ ve $s(x) = x^3 - 6x^2 + 11x - 6$ için ilk bölme şudur:
$$ p = 1 \cdot s + \left(4x^2 - 16x + 12\right). $$
İkinci bölme, $s$ polinomunun $4x^2 - 16x + 12$ polinomuna bölünmesidir:
$$ s = \left(\tfrac{1}{4}x - \tfrac{1}{2}\right)\left(4x^2 - 16x + 12\right) + 0. $$
Demek ki $g = 4x^2 - 16x + 12$ ve $\operatorname{EBOB}(p, s) = x^2 - 4x + 3$. @fig:pdiv-euclid, azalan dereceleri 91 ve 35 için yapılan aynı algoritmanın yanında gösteriyor.
:::

::: figure fig:pdiv-euclid {fig=s17-pdiv-euclid width=1}
Öklid algoritması. (a) 91 ve 35 için 21, 14, 7 ve 0 kalanları küçülür ve 0 olmayan sonuncusu $\operatorname{EBOB}(91, 35) = 7$ olur. (b) @ex:pdiv-euclid-cubics içindeki $p$ ve $s$ polinomlarının derecesi 3, ilk kalanın derecesi 2'dir; dereceler $s$'den başlayarak azalır. Sonraki kalan 0'dır.
:::

::: example ex:pdiv-euclid-coprime
$p(x) = x^3 + x + 1$ ve $s(x) = x^2 + 1$ olsun. O zaman $x^3 + x + 1 = \left(x^2 + 1\right)x + 1$ olur, yani $r_1 = 1$. Sonra $x^2 + 1 = 1 \cdot \left(x^2 + 1\right) + 0$. Demek ki $g = 1$ ve $\operatorname{EBOB}(p, s) = 1$. Bu iki polinomun derecesi 1 ya da daha büyük olan bir ortak böleni yoktur.
:::

## Ortak kökler

Şimdi kısmın başında sezdiğimiz şeyi ispatlayalım.

::: proposition prop:pdiv-common-roots (Ortak kökler)
$p$ ve $s$ polinomları için $s \ne 0$ olsun. Bir $a$ sayısı, ancak ve ancak $\operatorname{EBOB}(p, s)$ polinomunun kökü ise $p$ ve $s$ polinomlarının ikisinin de köküdür.
:::

::: proof
$g$, @thm:pdiv-euclid içindeki 0 olmayan son kalan olsun. En büyük ortak bölen, $g$ polinomunun bir sayıya bölünmüş hâlidir, bu yüzden kökleri $g$'nin kökleriyle aynıdır.

$a$, $g$ polinomunun bir kökü olsun. @thm:pdiv-euclid gereğince $g$ polinomu $p$ polinomunu böler: $p = g\,u$. @prop:poly-value-product gereğince $p(a) = g(a)\,u(a) = 0 \cdot u(a) = 0$. Aynı biçimde $s(a) = 0$.

Şimdi $a$, $p$ ve $s$ polinomlarının ortak kökü olsun. İlk bölme $r_1 = p - s\,q_1$ verir, yani $r_1(a) = p(a) - s(a)\,q_1(a) = 0$. İkinci bölme $r_2 = s - r_1\,q_2$ verir, yani $r_2(a) = 0$ olur. Bu biçimde algoritmanın her kalanı $a$ noktasında 0 değerini alır ve 0 olmayan son kalan olan $g$ de böyledir.
:::

@fig:pdiv-gcd-roots, baştaki ikilinin ve onların en büyük ortak böleninin grafiklerini gösteriyor. @ex:pdiv-euclid-coprime içinde en büyük ortak bölen 1'dir ve 1'in kökü yoktur, bu yüzden $x^3 + x + 1$ ve $x^2 + 1$ polinomlarının ortak kökü yoktur.

::: figure fig:pdiv-gcd-roots {fig=s17-pdiv-gcd-roots width=0.8}
$p(x) = x^3 - 2x^2 - 5x + 6$ ve $s(x) = x^3 - 6x^2 + 11x - 6$ polinomlarının grafikleri ve kesikli çizgiyle en büyük ortak bölenleri $x^2 - 4x + 3$ polinomunun grafiği. İşaretli ortak kökler 1 ve 3, en büyük ortak bölenin kökleridir.
:::

::: pitfall pit:pdiv-gcd-values
İki polinomun en büyük ortak böleni, değerlerinin en büyük ortak böleni değildir. $x^2 + 1$ ve $x^2 + 3$ polinomlarının en büyük ortak böleni 1'dir, çünkü $x^2 + 3 = 1 \cdot \left(x^2 + 1\right) + 2$ ve 2 sayısı $x^2 + 1$ polinomunu böler. Ama $x = 1$ için 2 ve 4 değerlerinin en büyük ortak böleni 2'dir.
:::

::: check chk:pdiv-gcd
1. Öklid algoritmasıyla $\operatorname{EBOB}\left(x^2 - 1, \ x^2 + x - 2\right)$ polinomunu bulun.
2. $x^2 - 5x + 6$ ve $x^2 - 7x + 12$ polinomlarının ortak köklerini bulun.
3. Doğru mu yanlış mı: $\operatorname{EBOB}(p, s) = 1$ ise $p$ ve $s$ polinomlarının ortak kökü yoktur.
4. $2x - 2$, $x^2 - 1$ ve $x^2 + x - 2$ polinomlarının en büyük ortak böleni midir?
:::
