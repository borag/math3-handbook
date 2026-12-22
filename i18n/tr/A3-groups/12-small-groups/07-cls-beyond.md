---
title: 15'in ötesi
source: content/A3-groups/12-small-groups/07-cls-beyond.md
source_hash: "303a1fad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mertebesi 16 olan on dört grup vardır ve @fig:cls-counts, mertebesi $n$ olan grupların sayısının 2'nin kuvvetlerinde nasıl sıçradığını gösterir. Bu kısım, $p^3$ ve 16 mertebeleri ile daha büyük mertebeler hakkında bilinenleri anlatır. Ayrıca mertebe profilinin nerede yetersiz kaldığını gösterir.

::: figure fig:cls-counts {fig=a3-cls-counts width=0.95}
$n = 1, \dots, 32$ için mertebesi $n$ olan grupların sayısı. Her çubuğun mavi alt kısmı, @prop:fab-count-p-power gereğince değişmeli grupları, turuncu üst kısmı diğer grupları sayar. Uzun çubuklar $n = 16$ (14 grup), $n = 24$ (15 grup) ve $n = 32$ (51 grup) değerlerindedir.
:::

## Mertebesi p küp olan gruplar

$p = 2$ için @thm:cls-order-eight, mertebesi $p^3$ olan beş grup buldu: üç değişmeli grup, $D_4$ ve $Q_8$. Bu sayı her asal için aynıdır.

::: proposition prop:cls-p-cubed (Mertebesi p küp olan gruplar)
$p$ bir asal olsun. İzomorfizma farkıyla mertebesi $p^3$ olan tam beş grup vardır. Üçü değişmelidir: $\mathbb{Z}/p^3$, $\mathbb{Z}/p^2 \times \mathbb{Z}/p$ ve $(\mathbb{Z}/p)^3$. $p = 2$ için diğer ikisi $D_4$ ve $Q_8$'dir. $p$ tek sayıysa biri, $e$ dışındaki her elemanın mertebesi $p$ olan, birim üçgensel $3 \times 3$ matrislerin $U_3(\mathbb{F}_p)$ grubudur. Diğeri, mertebesi $p^2$ olan elemanları bulunan $\mathbb{Z}/p^2 \rtimes_\varphi \mathbb{Z}/p$ yarı direkt çarpımıdır ve burada $\varphi_1(x) = (1 + p) x$ alınır.
:::

Bunu burada ispatlamıyoruz. Değişmeli kısım, $p(3) = 3$ ile @prop:fab-count-p-power sonucudur. Matris grubu, @exr:act-heisenberg ve @def:syl-unitriangular içindeki gruptur. Hölder, 1893'te mertebesi $p^3$ olan grupları, $p^4$, $p q^2$ ve $p q r$ mertebeleriyle birlikte belirledi [@holder1893]. @exr:cls-p-cubed, $p$'nin tek sayı olduğu durum için ispatın ana hatlarını verir.

## Mertebe 16

Mertebesi 16 olan on dört grup arasında beş değişmeli grup vardır: $\mathbb{Z}/16$, $\mathbb{Z}/8 \times \mathbb{Z}/2$, $\mathbb{Z}/4 \times \mathbb{Z}/4$, $\mathbb{Z}/4 \times (\mathbb{Z}/2)^2$ ve $(\mathbb{Z}/2)^4$. Bunlar, 4'ün her bölüntüsüne karşılık bir tanedir. Diğerleri arasında $D_4 \times \mathbb{Z}/2$, $Q_8 \times \mathbb{Z}/2$ ve Bölüm 7'deki, değişmeli olmayan üç $\mathbb{Z}/8 \rtimes \mathbb{Z}/2$ çarpımı vardır. Bunlardan biri $D_8$'dir. Bir grup daha, mertebe profilinin bu mertebede başarısız olduğunu gösterir.

::: example ex:cls-sixteen (Aynı profile sahip iki grup)
$G = \mathbb{Z}/4 \rtimes_\varphi \mathbb{Z}/4$ olsun ve $\varphi_1(x) = -x$ alınsın. $x = (1, 0)$ ve $y = (0, 1)$ yazın. Böylece $y x y^{-1} = x^{-1}$ olur ve her eleman $x^i y^j$ biçimindedir.

1. $j$ tek sayıysa $(x^i y^j)^2 = x^i x^{-i} y^{2j} = y^2$ olur. Bu yüzden $j$'si tek sayı olan 8 tane $x^i y^j$ elemanının mertebesi 4'tür.
2. $y^2$ elemanı birim olarak etki eder. Bu yüzden $j$ çift olan 8 eleman $x^i y^j$, $\mathbb{Z}/4 \times \mathbb{Z}/2$ grubuna izomorf bir alt grup oluşturur. Bu alt grubun mertebesi 2 olan üç, mertebesi 4 olan dört elemanı vardır.

Demek ki $G$ grubunun profili $1{:}1 \ 2{:}3 \ 4{:}12$'dir. Değişmeli $\mathbb{Z}/4 \times \mathbb{Z}/4$ grubu da aynı profile sahiptir: bir elemanın mertebesi ancak ve ancak iki bileşeni de $\{0, 2\}$ içindeyse en çok 2'dir. Ama $\mathbb{Z}/4 \times \mathbb{Z}/4$ değişmelidir, $G$ değişmeli değildir. Bu yüzden izomorf değillerdir. $G$ grubunun merkezi $\{e, x^2, y^2, x^2 y^2\}$ kümesidir. $\mathbb{Z}/4 \times \mathbb{Z}/4$ grubunun merkezinde ise 16 elemanın hepsi vardır.
:::

Böylece @prop:cls-profiles-differ, tablonun aralığından sonraki ilk mertebe olan 16'da başarısız olur. `smallgroups` paketinin testleri bu örneği kontrol eder: aynı profili ve farklı merkezleri bulurlar. Daha büyük mertebelerde grupları birbirinden ayırmak için merkez, alt grupların sayısı ya da bölüm gruplarının profilleri gibi başka değişmezler eklersiniz. @alg:cls-isomorphic testi her tekil durumu çözer.

## Daha büyük mertebeler

Sayılar 2'nin kuvvetlerinde hızla büyür. Mertebesi 32 olan 51, 64 olan 267, 128 olan 2328, 256 olan 56 092 ve 512 olan 10 494 213 grup vardır. 1024 mertebesi için sayı yaklaşık $4.9 \cdot 10^{10}$'dur. Bu değerler, On-Line Encyclopedia of Integer Sequences içindeki A000001 dizisidir.

Besche, Eick ve O'Brien, 2000'e kadar her mertebeden grupları bilgisayarla oluşturdu [@besche2002]. Sonuçları, GAP ve Magma bilgisayar cebir sistemlerinin küçük gruplar kütüphanesidir. Bu kütüphane 1024 dışında 2000'e kadar her mertebeden grupları listeler. Bu sistemlerde mertebesi 24 olan grupları isterseniz 15 grubun hepsini alırsınız.

::: check chk:cls-beyond
1. Mertebesi 32 olan kaç değişmeli grup vardır? Mertebesi 24 olan kaç tane?
2. @ex:cls-sixteen içindeki gibi $\mathbb{Z}/4 \rtimes \mathbb{Z}/4$ grubunda $x$ ve $y$'nin değişmeli olmadığını gösterin.
3. $(1 + p)^k$ ifadesini binom teoremiyle açarak $1 + p$ elemanının $U(p^2)$ içinde mertebesinin $p$ olduğunu gösterin.
:::
