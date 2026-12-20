---
title: Çözümler
source: content/G2-classical-geometry/05-affine-geometry/solutions.md
source_hash: "e1287c92"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:afg-spaces
1. $2P - Q$ bir noktadır (ağırlıkların toplamı $1$), $P + Q - 2R = (P - R) + (Q - R)$ bir vektördür (toplam $0$), $P + Q$ ise ikisi de değildir (toplam $2$).
2. $(1 - 2 - 3, 2, 3) = (-4, 2, 3)$.
3. $AB$ doğru parçasının orta noktası.
:::

::: answer chk:afg-subspaces
1. Yön $x + y + z = 0$ düzlemidir ve boyut $2$'dir.
2. Hayır. Dört noktanın hepsi $x + y + z = 1$ düzleminde yer alır.
3. Hayır. Kesişmezler, çünkü $\ell$ üzerinde $z = 0$, $m$ üzerinde $z = 1$'dir ve yönleri farklıdır. Doğrular aykırıdır ve $\ell \vee m = \mathbb{R}^3$ uzayının boyutu $3$'tür.
:::

::: answer chk:afg-maps
1. $f(x, y) = (x + 2y, \ y)$, bire bir örten bir fonksiyondur.
2. $(M, t)(N, s) = (2I, (1, 2))$ ve $(N, s)(M, t) = (2I, (1, 1))$. Bu iki eleman değişmeli değildir.
3. $C - B = (C - A) - (B - A) = 2 (B - A)$, bu yüzden oran $2$'dir.
:::

::: answer chk:afg-fundamental
1. Hayır. $y = x$ doğrusu $x = y^3$ eğrisine gider.
2. $f(S_0) \subset \dots \subset f(S_k)$ görüntüleri afin alt uzaylardır ve her biri bir sonrakinin öz alt kümesidir, bu yüzden boyutlar $0$'dan başlayarak her adımda artar.
3. $(x, y) \mapsto (x^3, y^3)$ fonksiyonu $y = mx$ doğrusunu $y = m^3 x$ doğrusu üzerine gönderir.
:::

::: answer chk:afg-ceva-menelaus
1. $\overline{AR}/\overline{RB} = 1/2$, bu yüzden $R = \tfrac23 A + \tfrac13 B$.
2. $\overline{AR}/\overline{RB} = -1/2$, bu yüzden $R = 2A - B$.
3. Hayır: $(1 : 1 : -2)$ ağırlıklarının toplamı $0$'dır. $(1 : 1 : -1)$ noktası $A + B - C$'dir.
:::

::: answer chk:afg-convexity
1. Evet, $1/x$ grafiğinin üstünde yer alır. Hayır, $(1, 1)$ ve $(-1, -1)$ noktalarını içerir ama $(0, 0)$ noktasını içermez.
2. $\{ (0, 0), (2, 2) \}$ ve $\{ (2, 0), (0, 2) \}$; bunlar $(1, 1)$ noktasında kesişir.
3. Evet, @thm:afg-helly gereğince. Uzayda hayır: bir dörtyüzlünün yüzlerini alın.
:::

::: answer chk:afg-compute
1. $2 \cdot 3 - 1 \cdot 1 = 5 > 0$, bu yüzden saat yönünün tersine döner.
2. $(2/5, 2/5, 1/5)$.
3. $(0, 0)$, $(2, 0)$, $(1, 1)$. $\le 0$ ile yapılan test, bir kenar üzerinde yer alan $(1, 0)$ noktasını eler.
:::

## Alıştırmalar

::: solution exr:afg-centroid-incentre
Ağırlık merkezi $(4/3, 1)$'tür. $a = 5$, $b = 3$, $c = 4$ ile iç teğet çemberin merkezi $(3B + 4C)/12 = (1, 1)$'dir ve üç kenar doğrusuna uzaklığı $1$'dir.
:::

::: solution exr:afg-triangle-map
$f(x, y) = (-2x + 2, \ 2x + 2y - 2)$ ve $f(0, 0) = (2, -2)$.
:::

::: solution exr:afg-span-three
$P = (1, 0, 0)$ noktasından farklar $(-1, 1, 1)$ ve $(1, 1, 0)$'dır ve bunlar bağımsızdır. Afin germe, $x - y + 2z = 1$ düzlemidir.
:::

::: solution exr:afg-medians
Eşkenar üçgende $G = (1, \sqrt3 / 3)$ noktası simetriden dolayı üç kenarortay üzerindedir ve $A$'dan çıkan kenarortay $M = (3/2, \sqrt3/2)$ noktasında biter; $M - G = \tfrac12 (G - A)$'dır. Başka bir üçgen üzerine giden afin bire bir örten dönüşüm, kenarortayları kenarortaylara gönderir ve @prop:afg-ratio-kept gereğince $2$ oranını korur.
:::

::: solution exr:afg-varignon-area
$ABCD$ alanının iki katı şudur:
$$ (B - A) \times (C - A) + (C - A) \times (D - A) = (C - A) \times (D - A) - (C - A) \times (B - A) = (C - A) \times (D - B) . $$
@prop:afg-varignon gereğince $L - K = \tfrac12 (C - A)$ ve $N - K = \tfrac12 (D - B)$'dir, bu yüzden paralelkenarın alanı $\tfrac14 |(C - A) \times (D - B)|$'dir ve bu, $ABCD$ alanının yarısıdır.
:::

::: solution exr:afg-area-ratio
Bir üçgenin $u$, $v$ kenar vektörleri $Mu$, $Mv$ vektörlerine gider ve $Mu \times Mv = \det M \, (u \times v)$'dir. Yani alanlar $|\det M|$ ile çarpılır. Kenarortaylar için üçgeni eşkenar bir üçgene dönüştürün; orada altı küçük üçgen eştir.
:::

::: solution exr:afg-agl-line
$a \ne 0$ olmak üzere $x \mapsto ax + b$ biçiminde $p(p - 1)$ dönüşüm vardır. @prop:afg-semidirect gereğince $|\mathrm{AGL}_2(\mathbb{F}_q)| = q^2 (q^2 - 1)(q^2 - q)$'dur ve bu değer $q = 2$ için $24$'tür.
:::

::: solution exr:afg-helly-nonconvex
Üç ayrık daire ve bunlardan ikisinin birleşimleri olan üç kümeyi alın. Dört bağlantılı küme için $p_1, p_2, p_3, p_4$ bir karenin sırayla köşeleri olsun ve $S_i$, karenin $p_i$ noktasında bitmeyen iki kenarı boyunca giden yol olsun. O zaman $S_1 \cap S_3 = \{ p_2, p_4 \}$ ve $S_2 \cap S_4 = \{ p_1, p_3 \}$'tür. İspatta $\operatorname{conv} \{ X_i : i \in I \} \subseteq C_k$ sonucuna varmak için $C_k$'nin dışbükey olması gerekir.
:::

::: hint exr:afg-fundamental-rationals
Adım 1, 2 ve 3 yalnızca cisim işlemlerini ve $2 \ne 0$ koşulunu kullanır, bu yüzden $\mathbb{Q}$ üzerinde de geçerlidir. Adım 3, $\mathbb{Q}$'nun bir $\varphi$ otomorfizmasını verir. O zaman $\varphi(1) = 1$ ve $q \varphi(p/q) = \varphi(p) = p$'dir, bu yüzden $\varphi$ özdeşlik dönüşümüdür.
:::

::: hint exr:afg-caratheodory
$k \ge n + 2$ noktanın, bazı $c_i > 0$ olan bir bağımlılığı vardır. $t$, $c_i > 0$ olan $\lambda_i / c_i$ değerlerinin en küçüğü olsun. $\lambda_i - t c_i$ ağırlıkları $X$'i verir ve bunlardan biri $0$'dır.
:::

::: hint exr:afg-helly-infinite
(1) İkişer ikişer kesişen $[a_i, b_i]$ aralıkları için her $a_i$, her $b_j$'den küçük ya da eşittir, bu yüzden $\max_i a_i$ hepsinin içinde yer alır. (2) Ailede bir $K$ seçin. $K \cap C$ kümeleri kompakt $K$ kümesinde kapalıdır ve @thm:afg-helly gereğince bunların sonlu sayıda olanı her zaman kesişir. (3) Her $k$ için $k$'ye eşit ya da ondan büyük olan bir sayı yoktur.
:::

::: hint exr:afg-f2-bijections
(1) $4! = 24$ bire bir örten fonksiyon ve $24$ afin bire bir örten fonksiyon vardır. (2) Dönüşüm $(0, 1, 0)$, $(0, 0, 1)$, $(1, 1, 0)$, $(0, 1, 1)$ afin tabanını sabit tutar ve özdeşlik dönüşümü değildir. (3) $\mathbb{F}_2$ üzerinde her küme, herhangi iki noktasından geçen doğruyu içerir ve Adım 1 $2$'ye böler. Bir düzlemin dört noktasının toplamı $0$'dır. $x = 0$ düzleminin görüntüsünün toplamı $(1, 0, 0)$'dır.
:::

::: hint exr:afg-helly-discs
Daireler kesişiyorsa en soldaki ortak nokta, bir dairenin en sol noktasıdır ya da iki çemberin bir kesim noktasıdır. Bu noktaları küçük bir toleransla bütün dairelere karşı test edin.
:::

::: hint exr:afg-mobius-areas
(1) $X_i = A + y_i (B - A) + z_i (C - A)$ yazın ve $(X_2 - X_1) \times (X_3 - X_1)$ ifadesini açın. (2) Ceva doğruları ikişer ikişer $(4 : 1 : 2)$, $(2 : 4 : 1)$ ve $(1 : 2 : 4)$ noktalarında kesişir ve determinant $49 = 7^3 / 7$'dir.
:::

::: hint exr:afg-helly-sharp
$v_0, \dots, v_n$, $\mathbb{R}^n$'nin bir afin tabanı olsun ve $F_i$, $j \ne i$ olan bütün $v_j$ noktalarının dışbükey örtüsü, yani $v_i$'nin karşısındaki yüz olsun. Her $n$ yüz bir köşede kesişir. Bütün yüzlerde bulunan bir noktanın bütün barisentrik koordinatları $0$ olur.
:::

::: hint exr:afg-radon-sharp
Bir Radon ayrımı, $\sum_i c_i = 0$ olan bir $\sum_i c_i X_i = 0$ bağımlılığı verir. Hiçbir üçü bir doğru üzerinde olmayan dört nokta için bağımlılıklar bir doğru oluşturur ve hiçbir $c_i$ sıfır değildir, bu yüzden işaretler ayrımı belirler. Bir türden üç, öbür türden bir işaret (a) durumunu, her türden iki işaret (b) durumunu verir.
:::
