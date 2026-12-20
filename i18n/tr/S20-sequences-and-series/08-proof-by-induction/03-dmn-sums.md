---
title: "Tümevarımla toplamlar"
source: content/S20-sequences-and-series/08-proof-by-induction/03-dmn-sums.md
source_hash: "24317f49"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Toplam formülleri tümevarımın ilk uygulama alanıdır. $n + 1$'e kadar olan toplam, $n$'ye kadar olan toplama bir terim daha eklenerek bulunur. Bu yüzden tümevarım hipotezi her zaman hedefin içine yerleşir. Bu kısımda eski formülleri yeni bir yolla ispatlayacağız, sonra da önce tahmin ettiğimiz yeni formülleri ispatlayacağız.

## Tek sayılar ve kareler

::: proposition prop:dmn-odd (Tek sayılar ve tümevarım)
Her $n \ge 1$ doğal sayısı için $1 + 3 + 5 + \dots + (2n - 1) = n^2$.
:::

::: proof
$P(n)$ bu ifade olsun.

Başlangıç adımı. $n = 1$ için iki taraf da 1'dir.

Tümevarım adımı. Bir $n \ge 1$ için $1 + 3 + \dots + (2n - 1) = n^2$ olduğunu varsayalım. $1 + 3 + \dots + (2n - 1) + (2n + 1) = (n + 1)^2$ olduğunu göstermeliyiz. $n + 1$ için son terim $2(n + 1) - 1 = 2n + 1$'dir. Tümevarım hipotezine göre sol taraf $n^2 + (2n + 1) = (n + 1)^2$ olur.

Tümevarımla $P(n)$, her $n \ge 1$ için doğrudur.
:::

Adımda $2n + 1$ tek sayısı, @fig:dmn-odd-step içindeki gibi, kenarı $n$ olan bir kareyi kenarı $n + 1$ olan bir kareye çeviren L biçimli şerittir. Bölüm 3 bütün şeritleri bir arada çizmişti (@prop:gau-odd). Tümevarımla ispat tek bir şerit çizer, ama bunu her $n$ için yapar.

::: figure fig:dmn-odd-step {fig=s20-dmn-odd-step width=0.32}
$n = 4$ için tek sayıların tümevarım adımı. $4^2 = 16$ olan açık renkli kare tümevarım hipotezidir. Koyu renkli L biçimli şerit $2 \cdot 4 + 1 = 9$ kare içerir ve $5^2 = 25$ olan kareyi oluşturur.
:::

## Tümevarımla geometrik serinin toplamı

Bölüm 5, [[geometric-sum|geometrik seri]]nin toplamını $r$ ile çarpıp çıkararak bulmuştu (@thm:gsm-sum). Tümevarım ikinci bir ispat verir.

::: proposition prop:dmn-geometric (Tümevarımla geometrik serinin toplamı)
$r \ne 1$ olsun. Her $n \ge 1$ doğal sayısı için şu eşitlik vardır:
$$ 1 + r + r^2 + \dots + r^{n - 1} = \frac{r^n - 1}{r - 1}. $$
:::

::: proof
Başlangıç adımı. $n = 1$ için sol taraf 1'dir, sağ taraf da $\frac{r - 1}{r - 1} = 1$'dir.

Tümevarım adımı. Formülün bir $n \ge 1$ için doğru olduğunu varsayalım. $1 + r + \dots + r^{n - 1} + r^n = \frac{r^{n + 1} - 1}{r - 1}$ olduğunu göstermeliyiz. Tümevarım hipotezine göre sol taraf şudur:
$$ \frac{r^n - 1}{r - 1} + r^n = \frac{r^n - 1 + r^n(r - 1)}{r - 1} = \frac{r^{n + 1} - 1}{r - 1}. $$
Tümevarımla formül her $n \ge 1$ için doğrudur.
:::

$r = 2$ için formül $1 + 2 + 4 + \dots + 2^{n - 1} = 2^n - 1$ verir. Bu, S18'deki satranç tahtasının buğday tanelerinin toplamıdır (@prop:dbl-sum).

## Bir şeridin yarıları

Uzunluğu 1 olan bir şeridi ortadan kesin, sonra kalanı yine ortadan kesin ve böyle sürdürün. @fig:dmn-halves, $\frac12, \frac14, \frac18, \dots$ parçalarını yan yana gösteriyor. Toplamlar şunlardır:
$$ \frac12,\quad \frac34,\quad \frac78,\quad \frac{15}{16},\quad \frac{31}{32}. $$
Her seferinde eksik kalan kısım son parçadır. Bu yüzden $n$ parçanın toplamının $1 - \frac{1}{2^n}$ olduğunu tahmin ederiz.

::: figure fig:dmn-halves {fig=s20-dmn-halves width=1}
Yarılara kesilmiş, uzunluğu 1 olan bir şerit. $\frac12, \frac14, \frac18, \frac1{16}$ parçaları şeridin tamamını doldurur, yalnızca $\frac1{16}$ uzunluğunda bir boşluk kalır. Bu boşluk son parçayla aynı uzunluktadır.
:::

::: proposition prop:dmn-halves (Yarılar)
Her $n \ge 1$ doğal sayısı için $\frac12 + \frac14 + \dots + \frac1{2^n} = 1 - \frac1{2^n}$.
:::

::: proof
Başlangıç adımı. $n = 1$ için iki taraf da $\frac12$'dir.

Tümevarım adımı. Formülün bir $n \ge 1$ için doğru olduğunu varsayalım. $\frac12 + \dots + \frac1{2^n} + \frac1{2^{n + 1}} = 1 - \frac1{2^{n + 1}}$ olduğunu göstermeliyiz. Tümevarım hipotezine göre sol taraf şudur:
$$ 1 - \frac1{2^n} + \frac1{2^{n + 1}} = 1 - \frac2{2^{n + 1}} + \frac1{2^{n + 1}} = 1 - \frac1{2^{n + 1}}. $$
Tümevarımla formül her $n \ge 1$ için doğrudur.
:::

## Önce tahmin edin, sonra ispatlayın

Tümevarım bir formülü ispatlar. Formülü bulmaz. Genellikle izlenen plan şudur: ilk değerleri hesaplayın, bir formül tahmin edin, sonra tahmini tümevarımla ispatlayın.

::: example ex:dmn-guess (Kesirlerin bir toplamını tahmin edin ve ispatlayın)
$S_n = \frac1{1 \cdot 3} + \frac1{3 \cdot 5} + \frac1{5 \cdot 7} + \dots + \frac1{(2n - 1)(2n + 1)}$ için bir formül bulun.

İlk değerler $S_1 = \frac13$, $S_2 = \frac13 + \frac1{15} = \frac25$, $S_3 = \frac25 + \frac1{35} = \frac37$ ve $S_4 = \frac49$'tür. Pay $n$'dir, payda ise $2n + 1$ tek sayısıdır. Tahmin: $S_n = \frac{n}{2n + 1}$.

Başlangıç adımı. $S_1 = \frac13 = \frac{1}{2 \cdot 1 + 1}$.

Tümevarım adımı. Bir $n \ge 1$ için $S_n = \frac{n}{2n + 1}$ olduğunu varsayalım. $S_{n + 1} = \frac{n + 1}{2n + 3}$ olduğunu göstermeliyiz. $S_{n + 1}$'in son terimi $\frac1{(2n + 1)(2n + 3)}$'tür. Tümevarım hipotezine göre şu eşitlik vardır:
$$ S_{n + 1} = \frac{n}{2n + 1} + \frac1{(2n + 1)(2n + 3)} = \frac{n(2n + 3) + 1}{(2n + 1)(2n + 3)} = \frac{2n^2 + 3n + 1}{(2n + 1)(2n + 3)}. $$
Pay $(2n + 1)(n + 1)$ olarak çarpanlarına ayrılır, bu yüzden $S_{n + 1} = \frac{n + 1}{2n + 3}$ olur. Tümevarımla her $n \ge 1$ için $S_n = \frac{n}{2n + 1}$'dir.
:::

Aynı toplam teleskopik olarak da hesaplanır, çünkü her terim $\frac12\left(\frac1{2k - 1} - \frac1{2k + 1}\right)$'dir (@thm:sig-telescope). @prop:sig-guess önermesindeki tahmin edilen formülün kontrolü, kılık değiştirmiş bir tümevarımdır: bir başlangıç değerini ve $k - 1$'den $k$'ye bir adımı kontrol eder.

## Kule bulmacası

Bölüm 7, kule bulmacasındaki en az hamle sayısı için $M_1 = 1$ ve $M_{n + 1} = 2M_n + 1$ kuralını bulmuştu (@fig:rcs-hanoi). [[explicit-formula|Açık formül]] $M_n = 2^n - 1$'i de @ex:rcs-hanoi-proof örneğinde ispatlamıştı. Bu bölümün diliyle, o ispat bir tümevarımdır.

- Başlangıç adımı: $M_1 = 1 = 2^1 - 1$.
- Tümevarım adımı: $M_n = 2^n - 1$ ise $M_{n + 1} = 2(2^n - 1) + 1 = 2^{n + 1} - 1$.

@prop:rcs-same-start önermesindeki olgunun, yani eşit terimlerin her indisten bir sonrakine geçtiği olgusunun arkasında @thm:dmn-principle ilkesi vardır.

20 diskli bir kule için $2^{20} - 1 = 1\,048\,575$ hamle gerekir. Saniyede bir hamle ile bu, ara vermeden 12 günden fazla sürer.

::: pitfall pit:dmn-last-term (Yanlış son terim)
Mai, $1 + 3 + \dots + (2n - 1) = n^2$ eşitliğini ispatlıyor. Adımda $n$ terimli toplama $2n - 1$ ekliyor ve $n^2 + 2n - 1$ buluyor. Bu, $(n + 1)^2$ değildir. Yeni terim, terim formülünde $n$ yerine $n + 1$ yazılarak bulunur, yani $2(n + 1) - 1 = 2n + 1$'dir. Toplamadan önce $n + 1$ terimli toplamın son iki terimini yazın.
:::

::: check chk:dmn-sums
1. Her $n \ge 1$ için $2 + 4 + 8 + \dots + 2^n = 2^{n + 1} - 2$ olduğunu tümevarımla ispatlayın.
2. $1 \cdot 2 + 2 \cdot 3 + \dots + n(n + 1)$ toplamında $n$ yerine $n + 1$ yazılınca son terim nedir?
3. $\frac1{1 \cdot 2} + \frac1{2 \cdot 3} + \frac1{3 \cdot 4}$ toplamını hesaplayın ve $n = 3$ için $\frac{n}{n + 1}$ ile karşılaştırın.
4. Kule bulmacası için $M_5$'i iki yolla hesaplayın: adım kuralıyla ve formülle.
:::
