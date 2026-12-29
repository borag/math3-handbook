---
title: "Para atışlarıyla kurulan bir çizge"
source: content/F8-model-theory/09-fraisse-limits/01-frai-opening.md
source_hash: "c659e0c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde *çizge*, hiçbir köşenin kendisiyle bağıntılı olmadığı simetrik bir $E$ bağıntısı taşıyan bir köşe kümesidir. Çizge, tek bir ikili $E$ yüklemi olan dil için bir yapıdır. Bir çizgenin bir alt yapısı üretilmiş bir alt çizgedir: köşeleri arasındaki bütün ayrıtları korur.

## Para atışları

Köşeler $0, 1, 2, \dots$ doğal sayıları olsun. Her $i < j$ çifti için bir para atarız ve tura gelirse $i$ ile $j$'yi bağlarız. Bunu yapan iki kişi iki farklı çizge elde eder. İki çizgenin de, pratikte kesin olarak, taşıdığı bir özellik şudur.

*Özellik (\*).* Herhangi iki ayrık ve sonlu $U$ ve $V$ köşe kümesi için, $U$'nun her köşesine bağlı olan ve $V$'nin hiçbir köşesine bağlı olmayan bir $z \notin U \cup V$ köşesi vardır.

Para atışlarıyla kurulan bir çizge neden (*) özelliğini taşısın? Şanstan söz etmek yerine sayarız. Birlikte $k$ köşesi olan $U$ ve $V$'yi sabit tutalım ve köşeleri $0, 1, \dots, n - 1$ olan çizgelere bakalım; burada $n > k$ ve $U \cup V$ bu köşelerin arasındadır. Böyle $2^{\binom{n}{2}}$ çizge vardır: her çift kümesi için bir tane. $U \cup V$ dışındaki bir $z$ köşesi, $U \cup V$ ile arasındaki ayrıtların $2^k$ seçiminden tam olarak biri için $U$ ve $V$'ye bir tanıktır. Farklı $z$ köşelerini $U \cup V$'ye bağlayan çiftler farklı çiftlerdir, dolayısıyla seçimler serbesttir ve birbirinden bağımsızdır. Demek ki $n$'den küçük hiçbir köşenin tanık olmadığı çizgelerin sayısı şudur:
$$ 2^{\binom{n}{2}} \left( 1 - 2^{-k} \right)^{n - k} . $$
Bunların bütün çizgeler içindeki oranı $(1 - 2^{-k})^{n - k}$'dir ve $n$ büyürken $0$'a gider. Demek ki büyük sonlu çizgelerin hemen hemen hepsinde, sabit tutulan bu $(U, V)$ ikilisinin bir tanığı vardır. Kısım 9.7 bütün ikilileri aynı anda sayar.

Olasılık dilinde, para atışlarıyla kurulan bir çizge 1 olasılıkla (*) özelliğini taşır; bu cilt o dili kullanmaz ve bu bölümün hiçbir ispatının ona ihtiyacı yoktur.

Sonlu bir çizge hiçbir zaman (*) özelliğini taşımaz: $U$'yu bütün köşelerin kümesi, $V$'yi de boş alın. $U$'nun dışında hiçbir köşe yoktur. Demek ki özellik sonsuz çizgelerden söz eder; sayım ise büyük sonlu çizgelerin ona yaklaştığını söyler.

## Böyle iki çizge neden izomorftur

$\mathfrak{G}$ ve $\mathfrak{G}'$, (*) özelliğini taşıyan sayılabilir çizgeler olsun. Adım adım bir izomorfizma kurarız. $p$'nin sonlu üretilmiş alt çizgeler arasında bir izomorfizma olduğunu varsayalım ve $a$, $\mathfrak{G}$'nin $p$'nin tanım kümesinde olmayan bir köşesi olsun. $U$, $a$'nın $p$'nin $D$ tanım kümesindeki komşularının kümesi ve $V = D \setminus U$ olsun. $\mathfrak{G}'$ içindeki (*) gereğince, $p(D)$'nin dışında, $p(U)$'nun bütün köşelerine bağlı olan ve $p(V)$'nin hiçbir köşesine bağlı olmayan bir $b$ köşesi vardır. O zaman $p \cup \{(a, b)\}$ yine sonlu üretilmiş alt çizgeler arasında bir izomorfizmadır. Aynısı öbür yönde de işler. İki köşe kümesini de listeleyin ve sırayla ilerleyin: çift numaralı adımlarda $\mathfrak{G}$'nin tanım kümesinde olmayan ilk köşesini, tek numaralı adımlarda $\mathfrak{G}'$'nün görüntü kümesinde olmayan ilk köşesini ekleyin. Dönüşümlerin birleşimi bir izomorfizmadır. Bu, F2'nin ileri geri yöntemidir (@lem:dfn-extension) ve Kısım 9.6 onu ayrıntılarıyla yazar.

Demek ki, izomorfizma farkıyla, (*) özelliğini taşıyan tam olarak bir sayılabilir çizge vardır. Ona *rastgele çizge* deriz ve $\mathfrak{R}$ ile gösteririz; adı Rado çizgesi olarak da geçer. Kısım 9.6 tanımı bu bölümün diliyle verir.

## İkili basamaklar

(*) özelliğini taşıyan ve para atışı gerektirmeyen bir çizge vardır. Köşeler yine doğal sayılar olsun. $i < j$ için, $j$'nin $2^i$ yerindeki ikili basamağı $1$ ise $i$ ile $j$'yi bağlayın. Buna *basamak çizgesi* deriz. Örneğin $5 = 2^2 + 2^0$'dır, dolayısıyla $5$, $0$'a ve $2$'ye bağlıdır ve $5$'ten küçük başka komşusu yoktur. @fig:frai-digits $0$ ile $7$ arasındaki köşeleri gösterir.

::: figure fig:frai-digits {fig=f8-frai-digits width=0.72}
$0, \dots, 7$ köşeleri üzerinde basamak çizgesi; her köşenin yanında ikili basamakları yazılıdır. $01$, $03$, $05$, $07$, $12$, $13$, $16$, $17$, $24$, $25$, $26$ ve $27$ olmak üzere on iki ayrıtı vardır. Resim daha büyük köşeleri göstermez; $3$ köşesinin $4, \dots, 7$ arasında başka komşusu yoktur, ama örneğin $8 + 3 = 11$'e bağlıdır.
:::

::: example ex:frai-digits-witness (Basamak çizgesinde bir tanık)
$U = \{0, 1\}$ ve $V = \{2\}$ olsun. Bir $z$ tanığının $2^0$ ve $2^1$ yerlerindeki basamakları $1$ olmalı ve, $z > 2$ ise, $2^2$ yerindeki basamağı $0$ olmalıdır. $3 = 11_2$ sayısı bunu sağlar ve en küçük tanıktır. Her zaman işleyen bir kural şudur:
$$ z = 2^m + \sum_{u \in U} 2^u , $$
burada $m$, $U \cup V$'nin her elemanından büyüktür. Bu örnekte $m = 3$, $z = 11 = 1011_2$ verir; bu da bir tanıktır. Kısım 9.6 kuralın her zaman işlediğini ispatlar; demek ki basamak çizgesi para atışlarıyla kurulan çizgelere izomorftur.
:::

Para atışlarıyla kurulan çizge ile basamak çizgesi farklı görünür ve ikincisinde hiç şans yoktur. Aralarındaki izomorfizma açık bir formülle verilmez: ileri geri yönteminden gelir. Bölümün geri kalanı, başka hangi yapıların bu yolla, sonlu parçalarından doğduğunu sorar.

::: check chk:frai-opening

1. Basamak çizgesinde $8$'den küçük hangi köşeler $6$'ya bağlıdır?
2. (*) özelliğini taşıyan bir çizgenin neden sonsuz sayıda köşesi vardır?
3. Yukarıdaki sayımda, $k = 1$ ve $n = 11$ için, tanığı olmayan çizgelerin oranı nedir?

:::
