---
title: Çarpma
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/04-poly-multiplying.md
source_hash: "f2667267"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün başındaki kutunun hacmi $x(30 - 2x)(20 - 2x)$ ifadesidir. Bunun $4x^3 - 100x^2 + 600x$ ifadesine eşit olduğunu söylemiştik. Bunu ispatlamak için polinomları çarpmamız gerekir. Bu kısımda herhangi iki polinom için işleyen bir yöntemi öğreneceğiz ve bir çarpımın derecesiyle ilgili temel kuralı ispatlayacağız.

## Bir tek terimli ile bir polinomun çarpımı

Dağılma özelliğine göre, bir tek terimli ile bir toplamın çarpımı, tek terimlinin toplamın her terimiyle çarpımlarının toplamıdır:
$$ 3x^2\left(2x^2 - 5x + 1\right) = 6x^4 - 15x^3 + 3x^2. $$
İki tek terimlinin her çarpımı @prop:poly-mono-product önermesine uyar: katsayıları çarpın, üsleri toplayın. İşaretler terimlerle birlikte gelir: $3x^2 \cdot (-5x) = -15x^3$.

::: example ex:poly-monomial-times
(a) $-2x\left(x^2 - 4x + 3\right) = -2x^3 + 8x^2 - 6x$.

(b) $\frac{1}{2}x^3\left(4x - 6\right) = 2x^4 - 3x^3$.

(c) $x(30 - 2x) = 30x - 2x^2 = -2x^2 + 30x$.
:::

## İki terimlilerin çarpımı ve alan modeli

İki terimli bir polinoma *iki terimli* denir. İki iki terimliyi çarpmak için birincinin her terimini ikincinin her terimiyle çarpar ve dört çarpımı toplarız. @fig:poly-area bunun nedenini gösterir. Kenarları $2x + 3$ ve $x + 4$ olan bir dikdörtgen dört parçaya ayrılır. Bütünün alanı, dört alanın toplamıdır.

::: figure fig:poly-area {fig=s15-poly-area width=0.8}
$(2x + 3)(x + 4)$ için alan modeli. $2x + 3$ kenarı $2x$ ve 3'e, $x + 4$ kenarı $x$ ve 4'e ayrılır. Dört parçanın alanları $2x^2$, $8x$, $3x$ ve 12'dir. $x$ terimli iki parça benzer terimler olduğu için boyalıdır: $8x + 3x = 11x$.
:::

$$ (2x + 3)(x + 4) = 2x \cdot x + 2x \cdot 4 + 3 \cdot x + 3 \cdot 4 = 2x^2 + 8x + 3x + 12 = 2x^2 + 11x + 12. $$
Resim, uzunlukların pozitif olmasını ister. Cebir bunu istemez: dağılma özelliği bütün sayılar için geçerlidir. Aşağıda kuralın herhangi $a$, $b$, $c$ ve $d$ sayıları için ispatı, iki sütunlu bir ispat olarak verilmiştir.

| Adım | Gerekçe |
| --- | --- |
| $(a + b)(c + d) = a(c + d) + b(c + d)$ | dağılma özelliği, $c + d$ tek bir sayı olarak alınır |
| $a(c + d) = ac + ad$ | dağılma özelliği |
| $b(c + d) = bc + bd$ | dağılma özelliği |
| $(a + b)(c + d) = ac + ad + bc + bd$ | son iki satırı ilk satırda yerine yazın |

Demek ki iki iki terimlinin çarpımında, benzer terimleri toplamadan önce dört çarpım vardır. Bir iki terimlide eksi işareti varsa, eksiyi terimin bir parçası sayarız.

::: example ex:poly-binomials
(a) $(3x - 2)(2x + 5) = 6x^2 + 15x - 4x - 10 = 6x^2 + 11x - 10$.

(b) $(30 - 2x)(20 - 2x) = 600 - 60x - 40x + 4x^2 = 4x^2 - 100x + 600$.

(c) $(x^2 + 1)(x - 2) = x^3 - 2x^2 + x - 2$. Burada benzer terim yoktur, bu yüzden dört çarpımın dördü de kalır.
:::

## Izgara yöntemi

Daha uzun polinomlar için çarpımları bir ızgaraya yazarız. Bir polinomun terimlerini üst satıra, ötekinin terimlerini sol sütuna koyun. Her hücreye, sütununun başındaki terimle satırının başındaki terimin çarpımı yazılır. @fig:poly-grid, $\left(x^2 + 2x - 1\right)(x - 3)$ çarpımını gösterir.

::: figure fig:poly-grid {fig=s15-poly-grid width=0.75}
$\left(x^2 + 2x - 1\right)(x - 3)$ için ızgara. Üstte üç terim ve solda iki terim $3 \cdot 2 = 6$ hücre verir. Benzer terimler, sağ üstten sol alta giden aynı eğik doğru üzerinde durur. Boyalı iki hücrede $x^2$ terimleri, yani $-3x^2$ ve $2x^2$ vardır.
:::

Altı hücreyi toplarız. Benzer terimler sola doğru inen doğrular üzerinde durur, çünkü sağa atılan bir adım kuvveti 1 artırır, aşağı atılan bir adım 1 azaltır.
$$ \left(x^2 + 2x - 1\right)(x - 3) = x^3 + (-3x^2 + 2x^2) + (-6x - x) + 3 = x^3 - x^2 - 7x + 3. $$

Artık bölümün başındaki iddiayı ispatlayabiliriz. Önce @ex:poly-binomials sonucuna göre $(30 - 2x)(20 - 2x) = 4x^2 - 100x + 600$. Sonra
$$ V = x\left(4x^2 - 100x + 600\right) = 4x^3 - 100x^2 + 600x. $$

::: example ex:poly-grid
$\left(x^2 + 3x - 1\right)\left(2x^2 - x + 4\right)$ çarpımını hesaplayın. Izgarada $3 \cdot 3 = 9$ hücre vardır.

| $\times$ | $2x^2$ | $-x$ | $4$ |
| --- | --- | --- | --- |
| $x^2$ | $2x^4$ | $-x^3$ | $4x^2$ |
| $3x$ | $6x^3$ | $-3x^2$ | $12x$ |
| $-1$ | $-2x^2$ | $x$ | $-4$ |

Kuvvetlere göre toplarız: $x^4$: $2$; $x^3$: $-1 + 6 = 5$; $x^2$: $4 - 3 - 2 = -1$; $x$: $12 + 1 = 13$; sabit: $-4$. Demek ki çarpım $2x^4 + 5x^3 - x^2 + 13x - 4$ olur.
:::

::: pitfall pit:poly-missing-term
$k$ terimli bir polinomla $l$ terimli bir polinomun çarpımında, benzer terimleri toplamadan önce $kl$ çarpım vardır. Daha az yazdıysanız bir çarpım eksiktir. En sık görülen hata $(x + 3)(x - 2) = x^2 - 6$ yazmaktır: ortadaki iki çarpım $-2x$ ve $3x$ kaybolur. Doğru çarpım $x^2 + x - 6$'dır. Toplamadan önce ızgaranın hücrelerini ya da yazdığınız satırdaki çarpımları sayın.
:::

## Bir çarpımın derecesi

Şimdiye kadarki her çarpımda çarpımın derecesi, derecelerin toplamıdır: $\left(x^2 + 2x - 1\right)(x - 3)$ için $2 + 1 = 3$, @ex:poly-grid için $2 + 2 = 4$. Çarpımın baş terimi, baş terimlerin çarpımıdır: $x^2 \cdot x = x^3$ ve $x^2 \cdot 2x^2 = 2x^4$. Bu her zaman geçerlidir.

::: proposition prop:poly-degree-product (Bir çarpımın derecesi)
$p$ ve $q$, 0 olmayan polinomlar olsun; dereceleri $m$ ve $n$, baş katsayıları $a$ ve $b$ olsun. O zaman $pq$ sıfır değildir, derecesi $m + n$'dir ve baş katsayısı $ab$'dir.
:::

::: proof
$p = ax^m + (\text{derecesi } m\text{'den küçük terimler})$ ve $q = bx^n + (\text{derecesi } n\text{'den küçük terimler})$ yazın; $a \ne 0$ ve $b \ne 0$ olsun. $pq$ için olan ızgarada her hücre, $p$'nin bir terimi ile $q$'nun bir teriminin çarpımını içerir. @prop:poly-mono-product önermesine göre hücrenin üssü, iki üssün toplamıdır.

İki baş terimin hücresi $ax^m \cdot bx^n = abx^{m+n}$ içerir. Öteki her hücrede, $p$'nin üssü $m$'den küçük bir terimi ya da $q$'nun üssü $n$'den küçük bir terimi ya da ikisi birden vardır. Bu hücrenin üssü en çok $m + n - 1$'dir. Demek ki $x^{m+n}$ kuvvetini taşıyan tek hücre baş terimlerin hücresidir ve hiçbir hücre daha yüksek bir kuvvet taşımaz.

Bu yüzden benzer terimleri topladıktan sonra $pq$ içinde $x^{m+n}$'nin katsayısı $ab$'dir ve $pq$ içinde daha yüksek kuvvet yoktur. $a \ne 0$ ve $b \ne 0$ olduğundan $ab \ne 0$ olur. Demek ki $pq$ sıfır değildir, derecesi $m + n$'dir ve baş katsayısı $ab$'dir.
:::

İspat, sıfır olmayan iki sayının çarpımının sıfır olmamasını kullanır. Bu yüzden bir çarpımın derecesi düşemez, oysa bir toplamın derecesi düşebilir (@prop:poly-degree-sum).

::: corollary cor:poly-product-nonzero (Sıfır bölen yoktur)
$p$ ve $q$ polinom ve $pq = 0$ ise, $p = 0$ ya da $q = 0$ olur.
:::

::: proof
$p \ne 0$ ve $q \ne 0$ ise @prop:poly-degree-product önermesine göre $pq \ne 0$ olur. Demek ki $pq = 0$ ise $p$ ve $q$'dan biri 0 olmalıdır.
:::

::: example ex:poly-degree-product
(a) $\left(x^2 + 1\right)^3$ ifadesinin derecesi $2 + 2 + 2 = 6$ ve baş katsayısı $1$'dir. Tam çarpım $x^6 + 3x^4 + 3x^2 + 1$'dir.

(b) $x(30 - 2x)(20 - 2x)$ hacminin derecesi $1 + 1 + 1 = 3$ ve baş katsayısı $1 \cdot (-2) \cdot (-2) = 4$'tür; $4x^3 - 100x^2 + 600x$ ifadesinde de böyledir.

(c) Bir çarpımın sabit terimi, sabit terimlerin çarpımıdır, çünkü iki sabit terimin hücresi $x$ içermeyen tek hücredir. $(x + 2)(x + 3)(x + 4)$ için bu $2 \cdot 3 \cdot 4 = 24$'tür. Tam çarpım $x^3 + 9x^2 + 26x + 24$'tür.
:::

Polinomların çarpımları, sayıların çarpımlarının kurallarına uyar: $pq = qp$, $(pq)r = p(qr)$ ve $p(q + r) = pq + pr$. Örneğin $qp$ için olan ızgara, $pq$ için olan ızgaranın satırları ve sütunları değiştirilmiş hâlidir, bu yüzden hücreleri aynıdır. Demek ki $(x + 2)(x + 3)(x + 4)$ ifadesinde önce çarpanlardan herhangi ikisini çarpabiliriz.

::: example ex:poly-three-factors
$(x + 2)(x + 3)(x + 4)$ çarpımını hesaplamak için önce $(x + 2)(x + 3) = x^2 + 5x + 6$ bulunur. Sonra
$$ \left(x^2 + 5x + 6\right)(x + 4) = x^3 + 4x^2 + 5x^2 + 20x + 6x + 24 = x^3 + 9x^2 + 26x + 24. $$
$x = 1$ için kontrol: sol taraf $3 \cdot 4 \cdot 5 = 60$, sağ taraf $1 + 9 + 26 + 24 = 60$.
:::

::: pitfall pit:poly-power
Bir toplamın kuvveti, kuvvetlerin toplamı değildir. $(x + 3)^2$, $(x + 3)(x + 3) = x^2 + 6x + 9$ ifadesidir, $x^2 + 9$ değil. $x = 1$ için yapılan kontrol bunu gösterir: $(1 + 3)^2 = 16$ ama $1 + 9 = 10$. Bölüm 4 bu tür kareler için formüller verir.
:::

::: check chk:poly-multiplying
1. $-4x\left(x^2 - 3x + 2\right)$ ve $(2x - 5)(x + 3)$ çarpımlarını hesaplayın.
2. $\left(x^2 - x + 2\right)(x + 1)$ çarpımını bir ızgarayla hesaplayın.
3. Tam çarpımı yazmadan $(2x^3 - 1)(3x^2 + x + 5)$ çarpımının derecesini, baş katsayısını ve sabit terimini verin.
4. $(x - 1)(x + 1) = x^2 - 1$ doğru mu? Açarak kontrol edin.
:::
