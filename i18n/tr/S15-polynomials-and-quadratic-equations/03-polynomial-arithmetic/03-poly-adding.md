---
title: Toplama ve çıkarma
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/03-poly-adding.md
source_hash: "fbc1bdf1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tahtadan bir fotoğraf çerçevesi kesiliyor. Çerçevenin dışı, kenarları $x + 6$ cm ve $x + 4$ cm olan bir dikdörtgendir. Fotoğraf için açılan deliğin kenarları ise $x$ cm ve $x - 2$ cm'dir. Alanların $x^2 + 10x + 24$ ve $x^2 - 2x$ cm² olduğunu sonra bulacağız. Tahtanın alanı iki alanın farkıdır:
$$ \left(x^2 + 10x + 24\right) - \left(x^2 - 2x\right) = 12x + 24. $$
İki alan ikinci dereceden polinomlardır ama farkları birinci derecedendir: $x^2$ terimleri birbirini götürür. Bu kısımda polinomları toplamayı ve çıkarmayı öğreneceğiz ve derecenin ne zaman düştüğünü göreceğiz.

## İki polinomun toplamı

İki polinomu toplamak için bütün terimlerini tek bir toplamda yazarız ve benzer terimleri toplarız.

::: example ex:poly-add
$p = 2x^2 + 3x + 1$ ve $q = x^2 - 5x + 4$ olsun. O zaman
$$ p + q = 2x^2 + 3x + 1 + x^2 - 5x + 4 = (2 + 1)x^2 + (3 - 5)x + (1 + 4) = 3x^2 - 2x + 5. $$
:::

Sayıları toplarken onları alt alta yazdığımız gibi, polinomları da her $x$ kuvveti için bir sütun olacak biçimde alt alta yazmak işe yarar. Eksik bir kuvvetin katsayısı 0 olur.

$$ \begin{array}{rrrrr} & 3x^3 & +\,0x^2 & -\,4x & +\,7 \\ + & x^3 & +\,2x^2 & +\,4x & -\,1 \\ \hline & 4x^3 & +\,2x^2 & +\,0x & +\,6 \end{array} $$

Yani $\left(3x^3 - 4x + 7\right) + \left(x^3 + 2x^2 + 4x - 1\right) = 4x^3 + 2x^2 + 6$. $x$ terimleri birbirini götürür ve standart biçimde $x$ terimi yoktur.

Alt alta yazınca bir polinom bir katsayı listesi olur ve listeleri sıra sıra, aynı yerdeki katsayıları toplayarak toplarız. @fig:poly-degree-drop bunu $x^3$, $x^2$, $x$ ve 1 sütunları olan bir tabloyla gösterir.

::: figure fig:poly-degree-drop {fig=s15-poly-degree-drop width=0.9}
İki toplam için katsayı tabloları. (a) $p = 2x^3 + x - 3$ ve $q = x^2 - x + 5$ polinomlarının dereceleri 3 ve 2'dir. Toplam, $p$'nin baş katsayısı 2'yi korur, bu yüzden derecesi 3'tür. (b) $p = 2x^3 + x - 3$ ve $r = -2x^3 + 4x^2 + 1$ polinomlarının dereceleri aynıdır, 3'tür ve baş katsayılarının toplamı 0'dır. Toplamın boyalı sütunu 0'dır ve derece 2'ye düşer.
:::

## Ters işaretli polinom ve fark

Bir $q$ polinomunun *ters işaretlisi*, katsayıları $q$'nun katsayılarının ters işaretlileri olan $-q$ polinomudur. Örneğin $-\left(x^2 - 5x + 4\right) = -x^2 + 5x - 4$. Her katsayı çifti toplamda 0 verdiği için $q + (-q)$ toplamı 0'dır.

$p$'den $q$'yu çıkarmak için ters işaretlisini ekleriz: $p - q = p + (-q)$. Yani $q$'nun her teriminin işaretini değiştirir, sonra toplarız. $q$'nun etrafındaki parantez önemlidir: eksi işareti $q$'nun tamamına etki eder.

::: example ex:poly-subtract
(a) $\left(3x^2 + 2x - 1\right) - \left(x^2 - 4x + 5\right) = 3x^2 + 2x - 1 - x^2 + 4x - 5 = 2x^2 + 6x - 6$.

(b) Bu kısmın başındaki çerçevenin alanı: $\left(x^2 + 10x + 24\right) - \left(x^2 - 2x\right) = x^2 + 10x + 24 - x^2 + 2x = 12x + 24$.

(c) $\left(x^3 - 1\right) - \left(x^3 - x\right) = x - 1$.
:::

::: pitfall pit:poly-subtract
Polinomlarla en sık yapılan hata, bir çıkarmada işareti kaybetmektir. Parantezin önündeki eksi işareti, yalnızca ilk terimin değil, parantez içindeki her terimin işaretini değiştirir.

| Yanlış | Doğru |
| --- | --- |
| $(5x + 3) - (2x + 1) = 3x + 4$ | $(5x + 3) - (2x + 1) = 5x + 3 - 2x - 1 = 3x + 2$ |
| $x^2 - (x - 4) = x^2 - x - 4$ | $x^2 - (x - 4) = x^2 - x + 4$ |
:::

## Toplamın derecesi

@fig:poly-degree-drop içinde, derecesi 3 olan bir polinomla derecesi 2 olan bir polinomun toplamının derecesi 3'tür. Derecesi 3 olan iki polinomun toplamının derecesi 2 olabilir. Genel kural şudur:

::: proposition prop:poly-degree-sum (Toplamın derecesi)
$p$ ve $q$, dereceleri $m$ ve $n$ olan, 0 olmayan polinomlar olsun.

1. $p + q \ne 0$ ise $p + q$'nun derecesi en çok $m$ ile $n$'nin büyüğü kadardır.
2. $m \ne n$ ise $p + q$'nun derecesi $m$ ile $n$'nin büyüğüdür.
3. $m = n$ ise $p + q$'nun derecesi, ancak ve ancak $p$ ile $q$'nun baş katsayılarının toplamı 0 ise $n$'den küçüktür.
:::

::: proof
$m \ge n$ olsun. Öteki durum, $p$ ile $q$'nun yerleri değiştirilerek aynı biçimde gösterilir. $p$ ve $q$'yu standart biçimde yazın ve her eksik kuvvet için katsayısı 0 olan bir terim ekleyin. O zaman
$$ p = a_mx^m + \cdots + a_1x + a_0, \qquad q = b_mx^m + \cdots + b_1x + b_0, $$
burada $a_m \ne 0$. $n < m$ ise $q$'nun $k > n$ için $b_k$ katsayıları 0'dır. $n = m$ ise $b_m \ne 0$'dır. $p + q$ içinde benzer terimleri toplarız:
$$ p + q = \left(a_m + b_m\right)x^m + \cdots + \left(a_1 + b_1\right)x + \left(a_0 + b_0\right). $$
Bu toplamda $x^m$'den yüksek bir $x$ kuvveti yoktur. Bu yüzden $p + q \ne 0$ ise derecesi en çok $m$'dir. Bu, 1. maddeyi ispatlar.

$m > n$ ise $b_m = 0$ olur ve $p + q$ içinde $x^m$'nin katsayısı $a_m + 0 = a_m \ne 0$'dır. Böylece $p + q$'nun derecesi $m$'dir. Bu, 2. maddeyi ispatlar.

$m = n$ ise $p + q$ içinde $x^m$'nin katsayısı $a_m + b_m$'dir. $a_m + b_m \ne 0$ olduğunda $p + q$'nun derecesi $m$'dir. $a_m + b_m = 0$ olduğunda $x^m$'li terim yok olur ve derece $m$'den küçüktür ya da $p + q = 0$'dır. Bu, 3. maddeyi ispatlar.
:::

Aynısı fark için de geçerlidir, çünkü $p - q = p + (-q)$ ve $-q$'nun derecesi $q$'nunkiyle aynıdır. Aynı dereceden iki polinomun farkında, derece tam da baş katsayılar eşit olduğunda düşer. Bu kısmın başındaki çerçeve bir örnektir: iki alanın da baş katsayısı 1'dir, bu yüzden farkın derecesi 2'den küçüktür.

::: example ex:poly-degree-sum
(a) $\left(x^4 + 3x\right) + \left(2x^2 - 1\right)$ polinomunun derecesi, 2. maddeye göre 4'tür.

(b) $\left(3x^2 + x\right) + \left(-3x^2 + 5\right) = x + 5$ polinomunun derecesi 1'dir. Derece 1 düştü.

(c) $\left(x^2 + x\right) - \left(x^2 + x - 7\right) = 7$ polinomunun derecesi 0'dır. Derece 2 düştü.

(d) $\left(2x - 1\right) + \left(1 - 2x\right) = 0$. Burada toplamın derecesi yoktur.
:::

::: pitfall pit:poly-degree-sum-add
Bir toplam için dereceleri toplamayın. $\left(x^2 + 1\right) + \left(x^3 + 1\right) = x^3 + x^2 + 2$ toplamının derecesi 3'tür, 5 değil. Dereceler çarpımda toplanır. Bunu Kısım 4'te göreceğiz.
:::

## İşaretli karolar

Karolar çıkarmayı da gösterebilir. Pozitif terimler için açık renkli karoları, negatif terimler için koyu renkli karoları kullanırız. Aynı türden bir açık karo ile bir koyu karo bir sıfır çifti oluşturur: birlikte 0'ı gösterirler ve onları kaldırabiliriz. @fig:poly-tiles-sum, $\left(2x^2 + x - 3\right) + \left(-x^2 + 2x + 1\right)$ toplamını gösterir.

::: figure fig:poly-tiles-sum {fig=s15-poly-tiles-sum width=0.9}
$\left(2x^2 + x - 3\right) + \left(-x^2 + 2x + 1\right)$ toplamı karolarla. Açık karolar pozitif, koyu karolar negatiftir. Halkalar sıfır çiftlerini işaretler: bir çift $x^2$ karosu ve bir çift küçük kare. Kalan karolar $x^2 + 3x - 2$ ifadesini gösterir.
:::

Katsayıları topladığımız ve katsayılar sayı olduğu için polinomların toplamı sayıların toplamının kurallarına uyar: $p + q = q + p$, $(p + q) + r = p + (q + r)$, $p + 0 = p$ ve $p + (-p) = 0$.

::: check chk:poly-adding
1. $\left(4x^3 - x + 2\right) + \left(x^2 + x - 5\right)$ ve $\left(4x^3 - x + 2\right) - \left(x^2 + x - 5\right)$ işlemlerini yapın.
2. Hatayı bulun: $\left(x^2 - 3x\right) - \left(2x^2 - x + 1\right) = -x^2 - 4x + 1$.
3. $p$ ve $q$ polinomlarının derecesi 5'tir. $p + q$'nun derecesi ne olabilir?
4. $\left(3x^2 - x\right) + q = x + 4$ olacak biçimde bir $q$ polinomu bulun.
:::
