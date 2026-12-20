---
title: Alıştırmalar
source: content/A3-groups/01-symmetries/exercises.md
source_hash: "5d3979a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:grp-fill-tables {level=1}
Her grubun Cayley tablosunu yazın ve her elemanın tersini bulun.

1. Toplama altında $\mathbb{Z}/3$.
2. 10 modülünde çarpma altında $U(10) = \{1, 3, 7, 9\}$.
3. Karmaşık sayıların çarpması altında $\{1, -1, i, -i\}$.
:::

::: exercise exr:grp-test-axioms {level=1}
Bunlardan hangileri gruptur? Grup olmayan her biri için sağlanmayan bir aksiyomu söyleyin.

1. Çıkarma altında $\mathbb{Z}$.
2. Çarpma altında pozitif rasyonel sayılar.
3. Toplama altında tek tam sayılar.
4. 4 modülünde çarpma altında $\{0, 1, 2, 3\}$.
5. $-1$ dışındaki gerçek sayılar ve $a * b = a + b + ab$ işlemi.
:::

::: exercise exr:grp-orders-small {level=1}
1. $\mathbb{Z}/8$ grubunun her elemanının mertebesini bulun.
2. $U(10)$ grubunun her elemanının mertebesini bulun. Kuvvetleri $U(10)$'un tamamını veren bir eleman var mı?
:::

::: exercise exr:grp-permutation-products {level=1}
$S_4$ içinde $\sigma = (1\ 2\ 3)$ ve $\tau = (2\ 4)$ olsun. $\sigma\tau$, $\tau\sigma$, $\sigma^{-1}$ ve $(\sigma\tau)^{-1}$ elemanlarını devir gösterimiyle hesaplayın. $(\sigma\tau)^{-1} = \tau^{-1}\sigma^{-1}$ olduğunu kontrol edin.
:::

::: exercise exr:grp-roots-of-unity {level=1}
$\zeta = \cos(2\pi/6) + i \sin(2\pi/6)$ olsun.

1. $k = 0, 1, \dots, 5$ için $\zeta^k$ ifadesini $a + bi$ biçiminde yazın.
2. Her $\zeta^k$ elemanının $\mathbb{C}^\times$ içindeki mertebesini bulun.
3. $\{1, \zeta^2, \zeta^4\}$ kümesinin çarpma altında bir grup olduğunu gösterin.
:::

::: exercise exr:grp-table-d4 {level=2}
$D_4$ grubunun Cayley tablosunu, elemanlar $e, r, r^2, r^3, s, rs, r^2 s, r^3 s$ sırasında olacak şekilde yazın. @eq:grp-dihedral-products kurallarını kullanın ve kare çizmeyin. Sonra her elemanın mertebesini bulun.
:::

::: exercise exr:grp-order-of-power {level=2}
1. $g$ elemanının mertebesi 18 olsun. $g^4$, $g^6$, $g^9$ ve $g^{10}$ elemanlarının mertebelerini bulun.
2. Bir grubun her $g$ elemanı için $g$ ile $g^{-1}$ elemanlarının mertebesinin aynı olduğunu gösterin.
3. Bir grubun her $g$ ve $h$ elemanı için $g$ ile $hgh^{-1}$ elemanlarının mertebesinin aynı olduğunu gösterin.
:::

::: exercise exr:grp-exponent-two {level=2}
$G$, her $g$ için $g^2 = e$ olan bir grup olsun. $G$'nin değişmeli olduğunu gösterin. Dört elemanlı böyle bir grup örneği verin.
:::

::: exercise exr:grp-square-of-product {level=2}
Bir $G$ grubunun, ancak ve ancak $G$ içindeki her $a$ ve $b$ için $(ab)^2 = a^2 b^2$ ise değişmeli olduğunu gösterin.
:::

::: exercise exr:grp-units-isomorphic {level=2}
1. $U(10)$ grubunun $\mathbb{Z}/4$ grubuna izomorf olduğunu gösterin. İzomorfizmayı verin.
2. $U(8)$ grubunun $U(12)$ grubuna izomorf olduğunu gösterin. İzomorfizmayı verin.
3. $U(16)$ grubunun $\mathbb{Z}/8$ grubuna izomorf olmadığını gösterin.
:::

::: exercise exr:grp-dihedral-reflections {level=2}
$n \geq 3$ olsun.

1. Her $r^k s$ elemanının mertebesinin 2 olduğunu gösterin.
2. İki yansımanın çarpımının bir dönme olduğunu gösterin: $(r^a s)(r^b s) = r^{a-b}$.
3. $D_n$ grubunun her elemanının $s$ ve $rs$ yansımalarının bir çarpımı olduğunu gösterin.
:::

::: exercise exr:grp-closure-compute {level=2 compute=true}
@alg:grp-closure algoritmasının `perm` ve `cayley` paketlerini kullanın.

1. $S_4$ içinde $(1\ 2\ 3\ 4)$ ve $(1\ 2)$ elemanlarının bütün çarpımlarını bulun. Kaç tane var? Her mertebeden kaç eleman olduğunu sayın.
2. Aynısını $(1\ 2\ 3\ 4)$ ve $(1\ 3)$ için yapın. Hangi grubu buluyorsunuz?
3. $(1\ 2\ 3)$ ve $(1\ 2)(3\ 4)$ elemanlarının çarpımlarını bulun. Kaç tane var?
:::

::: exercise exr:grp-cancellation-group {level=3}
$G$, birleşme özelliği olan bir işlemle donatılmış ve iki sadeleştirme kuralını da sağlayan sonlu bir küme olsun: $ab = ac$ ise $b = c$ ve $ba = ca$ ise $b = c$.

1. $G$ boş değilse bir grup olduğunu gösterin.
2. Bunun sonsuz kümeler için geçerli olmadığını bir örnekle gösterin.
:::

::: exercise exr:grp-cube-rotations {level=3}
Bir küpün dönmesi, küpün merkezinden geçen bir eksen etrafında bir dönme olan bir simetrisidir.

1. Küpün 24 dönmesi olduğunu gösterin. Bir yüzün konumlarını, sonra o yüzün ekseni etrafındaki dönüşleri sayın.
2. Dönmeleri eksenlerine göre ayırın: karşılıklı iki yüzün merkezlerinden geçen, karşılıklı iki köşeden geçen ve karşılıklı iki ayrıtın orta noktalarından geçen eksenler. Her dönmenin mertebesini bulun.
3. Her mertebeden eleman sayılarını @exr:grp-closure-compute alıştırmasına verdiğiniz cevapla karşılaştırın.
:::

::: exercise exr:grp-bracketings {level=3}
Dört çarpanlı bir $abcd$ çarpımı, $((ab)c)d$ ve $a(b(cd))$ gibi beş biçimde parantezlenebilir. $b_n$, $n$ çarpanlı bir çarpımı parantezleme yollarının sayısı olsun ve $b_1 = b_2 = 1$ olsun.

1. $n \geq 2$ için $b_n = b_1 b_{n-1} + b_2 b_{n-2} + \dots + b_{n-1} b_1$ olduğunu gösterin. @prop:grp-general-associativity ispatındaki gibi bir parantezlemenin son çarpımını kullanın.
2. $b_5$ ve $b_6$ değerlerini bulun.
:::

::: exercise exr:grp-gl2-f2 {level=3}
$\mathbb{F}_2 = \{0, 1\}$, iki elemanlı cisim olsun.

1. $\mathrm{GL}_2(\mathbb{F}_2)$ grubunun altı elemanı olduğunu gösterin ve bunları sıralayın.
2. $\mathrm{GL}_2(\mathbb{F}_2)$ içindeki her $A$ matrisi, $\mathbb{F}_2^2$ uzayının sıfırdan farklı üç vektörünü, yani $(1, 0)$, $(0, 1)$ ve $(1, 1)$ vektörlerini permüte eder. Bunun $\mathrm{GL}_2(\mathbb{F}_2)$ grubundan $S_3$ grubuna bir izomorfizma verdiğini gösterin.
:::

::: exercise exr:grp-cayley-1854 {level=4 source=cayley1854}
Cayley'nin gruplar üzerine ilk makalesi, mertebesi 4 olan bir grubun iki tablodan birine sahip olduğunu söyler. Mertebesi 6 olan bir grup için de aynı şey geçerlidir. Her iki iddiayı da Lagrange teoremini kullanmadan ispatlayın.

1. $G$ grubunun mertebesi 4 olsun. Hiçbir elemanın mertebesinin 3 olmadığını gösterin. Sonra $G \cong \mathbb{Z}/4$ ya da $G \cong V_4$ olduğunu gösterin.
2. $G$ grubunun mertebesi 6 olsun. Hiçbir elemanın mertebesinin 4 ya da 5 olmadığını, sonra $G$ grubunun mertebesi 3 ya da 6 olan bir elemanı olduğunu gösterin. Her $g$ için $g^2 = e$ olduğu durumu elemek için @exr:grp-exponent-two alıştırmasını kullanın.
3. $a$ elemanının mertebesi 3 olsun ve $b \notin \{e, a, a^2\}$ olsun. $G = \{e, a, a^2, b, ab, a^2 b\}$ olduğunu, $b^2 = e$ olduğunu ya da $G$ grubunun devirli olduğunu ve $ba = ab$ ya da $ba = a^2 b$ olduğunu gösterin. $G \cong \mathbb{Z}/6$ ya da $G \cong S_3$ olduğu sonucuna varın.
:::
