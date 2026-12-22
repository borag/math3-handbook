---
title: Alıştırmalar
source: content/D3-graph-theory/11-strongly-regular/exercises.md
source_hash: "04777751"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:srg-check-parameters {level=1 compute=true}
Şu çizgelerden hangilerinin güçlü düzenli olduğuna karar verin ve olanların parametrelerini yazın: $C_6$ döngü çizgesi, $Q_3$ küpü, $K_{4,4}$ tam iki parçalı çizgesi ve $K_{3,3}$'ün ayrıt çizgesi. Cevaplarınızı `examples/D3/srg` içindeki `Parameters` ile kontrol edin.
:::

::: exercise exr:srg-degree-two {level=1}
Derecesi 2 olan bütün bağlantılı güçlü düzenli çizgeleri bulun.
:::

::: exercise exr:srg-squares-29 {level=1 compute=true}
29 modülünde kareleri listeleyin ve $P(29)$ çizgesinin parametrelerini ve özdeğerlerini yazın. Parametreleri bir programla kontrol edin.
:::

::: exercise exr:srg-rook-line-graph {level=2}
$m \times m$ tahtasının kale çizgesinin $K_{m,m}$'in ayrıt çizgesi olduğunu gösterin. Ayrıt çizgesi $T(m)$ olan çizge hangisidir?
:::

::: exercise exr:srg-clebsch {level=2 compute=true}
Clebsch çizgesinin köşeleri uzunluğu 4 olan 16 ikili kelimedir. İki kelime, tek bir yerde ya da dört yerin hepsinde farklı olduklarında komşudur.

1. Çizgenin $(16, 5, 0, 2)$ parametreleriyle güçlü düzenli olduğunu gösterin.
2. Bir köşenin komşularının hiç ayrıt içermeyen bir alt çizge ürettiğini ve uzaklığı 2 olan 10 köşenin Petersen çizgesini ürettiğini gösterin.
3. Bu iki olguyu bir programla kontrol edin.
:::

::: exercise exr:srg-families-spectra {level=2}
1. $m \times m$ tahtasının kale çizgesinin $2(m - 1)$, $m - 2$ ve $-2$ özdeğerlerine sahip olduğunu ve katlılıklarının $1$, $2(m - 1)$ ve $(m - 1)^2$ olduğunu gösterin.
2. $T(m)$ çizgesinin $2(m - 2)$, $m - 4$ ve $-2$ özdeğerlerine sahip olduğunu ve katlılıklarının $1$, $m - 1$ ve $m(m - 3)/2$ olduğunu gösterin.
:::

::: exercise exr:srg-disconnected {level=2}
$G$, $(n, k, a, c)$ parametreleriyle güçlü düzenli bir çizge olsun.

1. $G$'nin ancak ve ancak $c > 0$ ise bağlantılı olduğunu ve bu durumda çapının 2 olduğunu gösterin.
2. $c = 0$ ise $G$'nin $K_{k + 1}$ kopyalarının ayrık birleşimi olduğunu gösterin.
3. $G$'nin tümleyeninin ancak ve ancak $c < k$ ise bağlantılı olduğunu gösterin. $c = k$ olduğunda $G$'yi betimleyin.
:::

::: exercise exr:srg-minus-one {level=2}
$p$, $p \equiv 3 \pmod 4$ olan bir asal olsun. $-1$'in $p$ modülünde bir kare olmadığını gösterin. Fermat'nın küçük teoremini (@thm:fermat-little) kullanın.
:::

::: exercise exr:srg-converse {level=3}
$G$, tam üç farklı özdeğeri olan bağlantılı $k$-düzenli bir çizge olsun. $G$'nin güçlü düzenli olduğunu gösterin. @exr:gmx-three-eigenvalues alıştırmasının 2. maddesinden başlayın.
:::

::: exercise exr:srg-paley-tournament {level=3}
$p$, $p \equiv 3 \pmod 4$ olan bir asal olsun. $y - x$, $p$ modülünde sıfırdan farklı bir kare olduğunda $x$'ten $y$'ye bir yay çizin.

1. Bunun, her köşenin çıkış derecesinin $(p - 1)/2$ olduğu bir turnuva verdiğini gösterin.
2. Herhangi iki $x$ ve $y$ köşesi için, hem $x$'ten hem $y$'den yay gelen tam $(p - 3)/4$ tane $z$ köşesi olduğunu gösterin.
:::

::: exercise exr:srg-infinite-friendship {level=3}
$G_0 = C_5$ olsun. Her $i \ge 0$ için $G_{i + 1}$ çizgesini $G_i$'den şöyle kurun: $G_i$'nin $G_i$ içinde ortak komşusu olmayan her köşe çifti için, ikisine de komşu yeni bir köşe ekleyin. $G$, bütün $G_i$ çizgelerinin birleşimi olsun. $G$'nin yel değirmeni çizgesi olmayan sonsuz bir dostluk çizgesi olduğunu gösterin.
:::

::: exercise exr:srg-hs-girth {level=3 compute=true}
Hoffman-Singleton çizgesini @sec:srg-moore kısmındaki beşgenlerden ve beş köşeli yıldızlardan kurun. Bir programla çizgenin parametrelerinin $(50, 7, 0, 1)$, çevresinin 5 olduğunu kontrol edin. Sonra oran sınırını (@eq:gmx-ratio-bound) kullanarak çizgenin 15'ten fazla köşeli bir bağımsız kümesi olmadığını gösterin.
:::

::: exercise exr:srg-hs-paper {level=4}
A. J. Hoffman ve R. R. Singleton, çapı 3 olan Moore çizgelerini de incelediler [@hoffmansingleton1960]. Böyle bir çizge $k$-düzenlidir, çapı 3 ve çevresi 7'dir ve $1 + k + k(k - 1) + k(k - 1)^2$ köşesi vardır. Tek örneğin $C_7$ olduğuna dair ispatlarını okuyun ve özdeğerleri kullanış biçimini @thm:srg-hoffman-singleton ile karşılaştırın.
:::

::: exercise exr:srg-bose-paper {level=4}
R. C. Bose, güçlü düzenli çizge terimini ortaya attı [@bose1963]. Onun tanımını ve parametre bağıntısını (@eq:srg-relation) hangi biçimde yazdığını bulun ve bir kısmi geometrinin nasıl bir güçlü düzenli çizge verdiğini açıklayın.
:::

::: exercise exr:srg-huneke-paper {level=4}
C. Huneke, dostluk teoreminin özdeğer kullanmayan bir ispatını verdi [@huneke2002]. $G$, $k \ge 3$ olan $k$-düzenli bir dostluk çizgesi olsun; yani $A^2 = (k - 1)I + J$ ve $n = k^2 - k + 1$.

1. $p$, $k - 1$'i bölen bir asal olsun. $A^p \equiv J \pmod p$ olduğunu eleman eleman gösterin ve $\operatorname{tr} A^p \equiv 1 \pmod p$ sonucunu çıkarın.
2. Her yürüyüşü döndürerek, uzunluğu $p$ olan kapalı yürüyüşlerin sayısının $p$'nin katı olduğunu gösterin.
3. $k - 1$'in asal böleni olmadığı sonucuna varın ve ispatı bitirin.
:::

::: exercise exr:srg-ers-paper {level=4}
P. Erdős, A. Rényi ve V. T. Sós dostluk teoremini başka bir biçimde ifade ettiler [@erdos1966]. Sonlu bir çizgenin herhangi iki köşesi uzunluğu 2 olan bir yolla birleştirilmişse ve çizgede 4-döngü yoksa, çizge ortak bir köşesi olan üçgenlerden oluşur. Bu biçimin @thm:srg-friendship ile denk olduğunu gösterin. Sonra teoremi onların makalesinde bulun ve ispatlarını bizimkiyle karşılaştırın.
:::
