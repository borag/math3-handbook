---
title: Çözümler
source: content/S23-vectors-and-complex-numbers/01-arrows-that-add/solutions.md
source_hash: "5db87b9b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:moves-and-arrows
1. Evet. İkisi de 3 adım sola ve 2 adım aşağı gider.
2. $\overrightarrow{AB} = \overrightarrow{DC}$ ve $\overrightarrow{AD} = \overrightarrow{BC}$ doğrudur. $\overrightarrow{AB} = \overrightarrow{CD}$ yanlıştır: $\overrightarrow{CD}$ ters yöne bakar.
3. $\overrightarrow{PQ} = \overrightarrow{RS}$ olur. Bunu görmek için @prop:equal-arrows-midpoint önermesini $P$, $Q$, $R$, $S$ noktalarını sırasıyla $A$, $B$, $C$, $D$ yerine koyarak uygulayın.
:::

::: answer chk:adding-arrows
1. $\overrightarrow{PP} = \mathbf{0}$.
2. @eq:difference gereğince $\overrightarrow{AB}$.
3. 10 N, çünkü $\sqrt{6^2 + 8^2} = 10$.
4. Hayır. $\lVert \mathbf{u} \rVert = 2$ ve $\lVert \mathbf{v} \rVert = 5$ olsun. $\mathbf{u}$, $\mathbf{v}$ ve $\mathbf{u} + \mathbf{v}$ okları uç uca eklenince bir üçgen (belki düz) oluşturur, bu yüzden $5 \le 2 + \lVert \mathbf{u} + \mathbf{v} \rVert$ olur ve toplamın uzunluğu en az 3'tür.
:::

::: answer chk:stretching-arrows
1. $\lVert -3\mathbf{v} \rVert = 6$ ve $\lVert \tfrac{1}{4}\mathbf{v} \rVert = \tfrac{1}{2}$.
2. Evet: $2\mathbf{u} - 6\mathbf{v} = -2(-\mathbf{u} + 3\mathbf{v})$.
3. $-\mathbf{u} + 9\mathbf{v}$.
4. $AB$ doğrusu üzerinde, $A$'nın $B$'den uzak tarafında, $A$'ya uzaklığı $B$'nin $A$'ya uzaklığının iki katı olan noktada.
:::

::: answer chk:combinations
1. $\mathbf{u} + 1.5\,\mathbf{v}$.
2. $a - 1 = 3$ ve $2 = b$ olur, yani @thm:two-directions teoremindeki teklik gereğince $a = 4$ ve $b = 2$.
3. $\tfrac{1}{2}(\mathbf{b} + \mathbf{c})$.
4. $\sqrt{5^2 - 3^2} = 4$ km/sa.
:::

## Alıştırmalar

::: solution exr:read-arrows-grid
(a) $\overrightarrow{GH} = -\overrightarrow{AB}$: 3 sola ve 2 aşağı gider, yani ters harekettir.

(b) Hayır. @prop:collinear-points gereğince, $\overrightarrow{AB}$'nin katlarının $A$'dan çizilen okları $AB$ doğrusu üzerinde biter. Bu doğrunun ızgara noktaları 3 sağa 2 yukarı, 6 sağa 4 yukarı ve böyle devam eder. $\overrightarrow{EF}$ okunun $A$'dan çizilen ucu 2 sağda ve 3 yukarıdadır, bu da bu doğru üzerinde değildir.

(c) $X$, $A$'dan 2 adım sağda ve 3 adım yukarıdadır.
:::

::: solution exr:vector-or-point
(a) Bir nokta. (b) Bir vektör: yürüyüşün bir uzunluğu ve yönü vardır ve herhangi bir yerden başlayabilir. (c) Bir sayı. (d) Bir vektör. (e) Bir nokta. (f) Bir vektör. (g) Bir nokta. (h) Bir vektör.

Kontrol eden kişi (b) ve (h) için gerekçeye bakar: bir hareket nereden başladığını söylemez.
:::

::: solution exr:simplify-sums
(a) Üçgen kuralını iki kez uygulayınca $\overrightarrow{AD}$.

(b) $A$'yı $O$ yerine koyarak @eq:difference gereğince $\overrightarrow{CB}$.

(c) Yeniden sıralayın: $\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CA} = \overrightarrow{AA} = \mathbf{0}$.

(d) $\overrightarrow{OA} - \overrightarrow{OB} = \overrightarrow{BA}$ ve $\overrightarrow{BA} + \overrightarrow{AC} = \overrightarrow{BC}$.
:::

::: solution exr:solve-for-x
İki taraftan $\mathbf{u}$ çıkarın: $2\mathbf{x} = 4\mathbf{u} - 3\mathbf{v}$. $\tfrac{1}{2}$ ile çarpın: $\mathbf{x} = 2\mathbf{u} - \tfrac{3}{2}\mathbf{v}$. Kontrol edin: $2(2\mathbf{u} - \tfrac{3}{2}\mathbf{v}) + \mathbf{u} = 4\mathbf{u} - 3\mathbf{v} + \mathbf{u} = 5\mathbf{u} - 3\mathbf{v}$.
:::

::: solution exr:hexagon-vectors
$OAB$, $OBC$, ... altı üçgeninin hepsi eşkenardır, bu yüzden $OABC$ bir eşkenar dörtgendir, dolayısıyla paralelkenardır. Paralelkenar kuralı gereği $\overrightarrow{OA} + \overrightarrow{OC} = \overrightarrow{OB}$, yani $\overrightarrow{OC} = \mathbf{v} - \mathbf{u}$. @eq:difference gereğince $\overrightarrow{AB} = \overrightarrow{OB} - \overrightarrow{OA} = \mathbf{v} - \mathbf{u}$. $D$ köşesi $A$'nın karşısındadır, bu yüzden $\overrightarrow{OD} = -\mathbf{u}$ ve $\overrightarrow{AD} = -\mathbf{u} - \mathbf{u} = -2\mathbf{u}$. $E$ köşesi $B$'nin karşısındadır, bu yüzden $\overrightarrow{OE} = -\mathbf{v}$ ve $\overrightarrow{EC} = \overrightarrow{OC} - \overrightarrow{OE} = 2\mathbf{v} - \mathbf{u}$.
:::

::: solution exr:quadrilateral-midpoints
Bir $O$ noktası seçin ve $O$'dan $A$, $B$, $C$, $D$'ye giden oklara $\mathbf{a}$, $\mathbf{b}$, $\mathbf{c}$, $\mathbf{d}$ deyin. @eq:midpoint ve @eq:difference gereğince,
$$ \overrightarrow{PQ} = \tfrac{1}{2}(\mathbf{b} + \mathbf{c}) - \tfrac{1}{2}(\mathbf{a} + \mathbf{b}) = \tfrac{1}{2}(\mathbf{c} - \mathbf{a}), \qquad \overrightarrow{SR} = \tfrac{1}{2}(\mathbf{c} + \mathbf{d}) - \tfrac{1}{2}(\mathbf{d} + \mathbf{a}) = \tfrac{1}{2}(\mathbf{c} - \mathbf{a}). $$
Demek ki $\overrightarrow{PQ} = \overrightarrow{SR}$. İkisi de $\tfrac{1}{2}\overrightarrow{AC}$'ye eşittir, bu yüzden $PQ$ ve $SR$ kenarları $AC$ köşegenine paraleldir.
:::

::: solution exr:collinear-check
$\overrightarrow{AC} = \overrightarrow{OC} - \overrightarrow{OA} = 2\mathbf{a} - 2\mathbf{b} = -2(\mathbf{b} - \mathbf{a}) = -2\overrightarrow{AB}$. @prop:collinear-points gereğince $C$, $AB$ doğrusu üzerindedir. $t = -2 < 0$ olduğu için $C$ noktası $A$'nın $B$'den uzak tarafındadır ve $AC = 2AB$.
:::

::: solution exr:ratio-point
$AP : PB = 1 : 2$ olduğundan $P$ noktası $A$'dan $B$'ye giden yolun üçte biri kadar ileridedir, yani $\overrightarrow{AP} = \tfrac{1}{3}\overrightarrow{AB}$. O zaman
$$ \overrightarrow{OP} = \overrightarrow{OA} + \tfrac{1}{3}\left(\overrightarrow{OB} - \overrightarrow{OA}\right) = \tfrac{2}{3}\overrightarrow{OA} + \tfrac{1}{3}\overrightarrow{OB}. $$
$AP : PB = m : n$ için aynı adımlar $\overrightarrow{AP} = \tfrac{m}{m + n}\overrightarrow{AB}$ ile $\overrightarrow{OP} = \tfrac{n}{m + n}\overrightarrow{OA} + \tfrac{m}{m + n}\overrightarrow{OB}$ sonucunu verir. $\overrightarrow{OA}$'nın önündeki sayının uzaktaki $n$ parçasına ait olduğuna dikkat edin.
:::

::: solution exr:four-points-identity
Sağ tarafı sola alın: $\overrightarrow{AB} + \overrightarrow{CD} - \overrightarrow{AD} - \overrightarrow{CB} = \overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} + \overrightarrow{DA}$. Bu kapalı bir yoldur ve @ex:closed-path gereğince $\mathbf{0}$'a eşittir.
:::

::: solution exr:river-time
(a) Tekne karşıya 5 km/sa hızla geçer, bu yüzden geçiş $0.6 / 5 = 0.12$ saat, yani 7.2 dakika sürer. Bu sürede su onu $3 \times 0.12 = 0.36$ km sürükler, yani tekne akıntı yönünde 360 m aşağıda karaya çıkar.

(b) @ex:river-heading örneğindeki gibi tekne, kıyıyla akıntıya karşı $\theta$ açısı yapacak biçimde yönelir ve $\cos\theta = \tfrac{3}{5}$ olur, yani $\theta \approx 53.1^\circ$. Tekne karşıya $\sqrt{5^2 - 3^2} = 4$ km/sa hızla geçer ve geçiş $0.6 / 4 = 0.15$ saat, yani 9 dakika sürer.
:::

::: solution exr:zero-multiple
@eq:length-of-multiple gereğince $\lVert t\mathbf{v} \rVert = |t| \, \lVert \mathbf{v} \rVert$. Uzunluğu $0$ olan tek vektör $\mathbf{0}$'dır. Bu yüzden ancak ve ancak $|t| \, \lVert \mathbf{v} \rVert = 0$, yani $t = 0$ ya da $\lVert \mathbf{v} \rVert = 0$ ise $t\mathbf{v} = \mathbf{0}$ olur. İkincisi $\mathbf{v} = \mathbf{0}$ demektir.
:::

::: solution exr:centroid-sum
@thm:medians-meet teoreminde $O$ noktası herhangi bir nokta olabilir. $O = G$ alın: o zaman $\overrightarrow{GG} = \tfrac{1}{3}(\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC})$ ve $\overrightarrow{GG} = \mathbf{0}$. 3 ile çarpın.
:::

::: hint exr:cevians-meet
$\mathbf{a} = \overrightarrow{OA}$ ve $\mathbf{b} = \overrightarrow{OB}$ olsun. $\overrightarrow{OP}$'yi iki yolla yazın: bir kez $\overrightarrow{BP} = s\overrightarrow{BM}$ ile, bir kez $\overrightarrow{AP} = r\overrightarrow{AN}$ ile. Sonra $\mathbf{a}$ ve $\mathbf{b}$'nin önündeki sayıları karşılaştırın.
:::

::: solution exr:cevians-meet
İpucuyla, $\overrightarrow{OP} = \mathbf{b} + s(\tfrac{1}{2}\mathbf{a} - \mathbf{b}) = \tfrac{s}{2}\mathbf{a} + (1 - s)\mathbf{b}$ ve $\overrightarrow{OP} = \mathbf{a} + r(\tfrac{2}{3}\mathbf{b} - \mathbf{a}) = (1 - r)\mathbf{a} + \tfrac{2r}{3}\mathbf{b}$ olur. $OAB$ bir üçgen olduğu için $\mathbf{a}$ ve $\mathbf{b}$ vektörleri paralel değildir, bu yüzden @thm:two-directions gereğince $\tfrac{s}{2} = 1 - r$ ve $1 - s = \tfrac{2r}{3}$ olur. O zaman $r = 1 - \tfrac{s}{2}$ ve $1 - s = \tfrac{2}{3} - \tfrac{s}{3}$, yani $s = \tfrac{1}{2}$ ve $r = \tfrac{3}{4}$. Demek ki $P$ noktası $BM$'nin orta noktasıdır, $BP : PM = 1 : 1$ ve $AP : PN = 3 : 1$.
:::

::: hint exr:trapezium-midline
$\overrightarrow{MN}$'yi iki kez yazın: bir kez $M$, $A$, $B$, $N$ boyunca, bir kez $M$, $D$, $C$, $N$ boyunca. Sonra ikisini toplayın.
:::

::: solution exr:trapezium-midline
Üçgen kuralı gereği $\overrightarrow{MN} = \overrightarrow{MA} + \overrightarrow{AB} + \overrightarrow{BN}$ ve $\overrightarrow{MN} = \overrightarrow{MD} + \overrightarrow{DC} + \overrightarrow{CN}$. $M$ ve $N$ orta nokta olduğu için $\overrightarrow{MA} + \overrightarrow{MD} = \mathbf{0}$ ve $\overrightarrow{BN} + \overrightarrow{CN} = \mathbf{0}$. Toplayınca $2\overrightarrow{MN} = \overrightarrow{AB} + \overrightarrow{DC}$ bulunur. Yamukta $AB$ ve $DC$ paraleldir ve aynı yöne bakar, bu yüzden bir $k > 0$ sayısı için $\overrightarrow{DC} = k\overrightarrow{AB}$ olur. O zaman $\overrightarrow{MN} = \tfrac{1 + k}{2}\overrightarrow{AB}$ olur. Bu vektör $AB$'ye paraleldir ve uzunluğu $\tfrac{1}{2}(AB + k \, AB) = \tfrac{1}{2}(AB + DC)$'dir.
:::

::: hint exr:three-forces
Üç kuvveti uç uca çizin.
:::

::: solution exr:three-forces
Kuvvetlere 3 N, 4 N ve 5 N olmak üzere $\mathbf{f}_1$, $\mathbf{f}_2$, $\mathbf{f}_3$ deyin. Bunları bir $A$ noktasından uç uca çizin: $\mathbf{f}_1 = \overrightarrow{AB}$, $\mathbf{f}_2 = \overrightarrow{BC}$, $\mathbf{f}_3 = \overrightarrow{CD}$. Toplam $\overrightarrow{AD} = \mathbf{0}$ olur, yani $D = A$ ve $ABC$ kenarları 3, 4 ve 5 olan bir üçgendir. $3^2 + 4^2 = 5^2$ olduğu için Pisagor bağıntısının karşıtı $B$'de bir dik açı verir. $\mathbf{f}_1$ ile $\mathbf{f}_2$ arasındaki açı, bu vektörler tek bir noktadan çizildiğinde, $180^\circ$ eksi üçgenin $ABC$ açısıdır, dolayısıyla o da $90^\circ$'dir. Kontrol eden kişi bu son adıma bakar: üçgenin $B$'deki açısı $\overrightarrow{BA} = -\mathbf{f}_1$ ile $\overrightarrow{BC} = \mathbf{f}_2$ arasındadır.
:::

::: hint exr:polygon-sum
Bütün şekli $O$ etrafında $360^\circ / n$ döndürün. Her $\overrightarrow{OA_k}$ okuna, dolayısıyla toplama ne olur?
:::

::: solution exr:polygon-sum
$\mathbf{s}$ toplam olsun ve $O$'dan çizilsin. $O$ etrafında $360^\circ / n$ açılık dönme $A_k$'yı $A_{k + 1}$'e taşır ($A_n$'yi $A_1$'e). Bir dönme paralelkenarları paralelkenarlara taşır, bu yüzden paralelkenar kuralı gereği bir toplamın $O$'dan çizilen okunu, döndürülmüş okların toplamına taşır. Döndürülmüş oklar yine $\overrightarrow{OA_k}$ oklarıdır, yalnızca başka bir sırayla, bu yüzden $\mathbf{s}$'nin $O$'dan çizilen oku kendine döner. $0^\circ$ ile $360^\circ$ arasındaki bir dönme $O$ dışındaki her noktayı oynatır, bu yüzden bu okun ucu $O$'dur ve $\mathbf{s} = \mathbf{0}$.
:::

::: hint exr:swimmer-drift
$\mathbf{c}$ akıntısını başlangıç $P$ noktasından bir $C$ noktasına çizin. $\mathbf{h} + \mathbf{c}$'nin ucu merkezi $C$, yarıçapı 2 olan çember üzerindedir. $P$'den çıkan yol olabildiğince dik olduğunda, yani bu çembere teğet olduğunda, varış noktası akıntı yönünde en az kayar.
:::

::: solution exr:swimmer-drift
İpucuyla, $P$'den çıkan en dik yol çembere bir $T$ noktasında teğet olur. $CT$ yarıçapı $\mathbf{h}$ okudur ve $\mathbf{h} + \mathbf{c}$ okunun gösterdiği $PT$ yoluna diktir. $PTC$ dik üçgeninde hipotenüs $PC = 3$ ve $CT$ kenarı 2'dir. $\mathbf{h}$ yönelimi kıyıyla, akıntıya karşı $\theta$ açısı yapar ve $\cos\theta = \tfrac{2}{3}$ olur, yani $\theta \approx 48.2^\circ$. Yüzücü o zaman akıntı yönünde nehir genişliğinin $\sqrt{5}/2 \approx 1.12$ katı kadar sürüklenir.
:::

::: hint exr:ceva-vectors
$P$, $BE$ ile $CF$'nin kesiştiği nokta olsun ve $\mathbf{b} = \overrightarrow{AB}$, $\mathbf{c} = \overrightarrow{AC}$ yazın. @exr:cevians-meet alıştırmasındaki gibi $\overrightarrow{AP}$'yi $\mathbf{b}$ ve $\mathbf{c}$ cinsinden bulun. $AP$ doğrusu $BC$'yi öyle bir $D'$ noktasında keser ki $BD' : D'C$, $\mathbf{c}$'nin önündeki sayının $\mathbf{b}$'nin önündeki sayıya bölümüne eşittir. Bu oranı $\tfrac{1}{qr}$ bulmalısınız. Üç doğru parçası ancak ve ancak $D' = D$ ise tek bir noktada kesişir.
:::
