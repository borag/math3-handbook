---
title: Izgara üzerinde şekiller
source: content/S14-linear-functions/05-parallel-perpendicular/04-ppl-shapes.md
source_hash: "c7f69936"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bao, kareli kâğıda bir dörtgen çiziyor. Şekil bir dikdörtgene benziyor ama kenarları ızgaranın çizgilerini izlemiyor, bu yüzden açıları kontrol etmek için kareleri sayamıyor. Açıölçer ise açıları yalnızca yaklaşık olarak verir. Şekil bir dikdörtgen mi, değil mi? Eğimlere bakarak, ölçmeden, hesapla karar verebiliriz. Bu kısımda bir ızgara üzerinde paralelkenarları, dikdörtgenleri ve dik üçgenleri sınayacağız.

## Bir üçgende dik açılar

Izgara üzerindeki bir üçgenin her köşesi, iki kenarın kesiştiği noktadır. @thm:ppl-perp gereğince, oradaki açının dik açı olup olmadığını iki kenarın eğimleriyle sınayabiliriz.

::: proposition prop:ppl-right-angle (Bir köşede dik açı)
$A$, $B$ ve $C$ aynı doğru üzerinde olmayan üç nokta olsun. $BA$ ve $BC$ doğruları düşey olmasın ve eğimleri $m_1$ ve $m_2$ olsun. O zaman $ABC$ açısı, ancak ve ancak $m_1 \times m_2 = -1$ ise dik açıdır. İki doğrudan biri düşeyse, açı ancak ve ancak diğeri yatay ise dik açıdır.
:::

::: proof
$ABC$ açısı, ancak ve ancak $BA$ ve $BC$ doğruları dik ise dik açıdır. İki doğrunun da eğimi varsa bu, @thm:ppl-perp gereğince ancak ve ancak $m_1 \times m_2 = -1$ olduğunda olur. $BA$ düşeyse, $B$'den geçen ve ona dik olan tek doğru, S12 gereğince $B$'den geçen yatay doğrudur. Yani açı ancak ve ancak $BC$ yatay ise dik açıdır. $A$ ve $C$ adları yer değiştirdiğinde de aynısı geçerlidir.
:::

::: example ex:ppl-right-triangle (Bir dik üçgen)
Köşeleri $P = (0, 0)$, $Q = (4, 1)$ ve $R = (-1, 4)$ olan üçgenin bir dik açısı olduğunu gösterin.

Adım 1. $PQ$'nun eğimi $\tfrac{1}{4}$, $PR$'nin eğimi $\frac{4}{-1} = -4$'tür.

Adım 2. Çarpım $\tfrac{1}{4} \times (-4) = -1$'dir.

Adım 3. @prop:ppl-right-angle gereğince $P$ köşesindeki açı dik açıdır.
:::

::: example ex:ppl-almost (Örnek olmayan bir durum)
Bir köşeyi biraz değiştirin: $P = (0, 0)$, $Q = (5, 1)$ ve $R = (-1, 4)$. $PQ$ ve $PR$'nin eğimleri $\tfrac{1}{5}$ ve $-4$'tür, çarpımları $-\tfrac{4}{5}$'tür. Yani $P$ köşesindeki açı dik açı değildir. $QR$'nin eğimi $\frac{4 - 1}{-1 - 5} = -\tfrac{1}{2}$'dir. Bu eğimin $\tfrac{1}{5}$ ve $-4$ ile çarpımları $-\tfrac{1}{10}$ ve 2'dir, yani $Q$ ve $R$ köşelerindeki açılar da dik açı değildir. Çizimde $P$ köşesindeki açı dik açıya benzer: yaklaşık 93 derecedir. Gerçeği yalnızca sayılar gösterir.
:::

## Paralelkenarlar ve dikdörtgenler

S12'den hatırlayın: paralelkenar, karşılıklı kenarları paralel olan dörtgendir. Dikdörtgen ise bir dik açısı olan paralelkenardır. O zaman dört açısının hepsi dik açıdır. Kare, dört kenarı eşit olan bir dikdörtgendir.

::: example ex:ppl-rectangle (Bao'nun şekli)
Bao'nun şeklinin köşeleri bu sırayla $A = (0, 0)$, $B = (4, 2)$, $C = (3, 4)$ ve $D = (-1, 2)$'dir. Bu bir dikdörtgen mi? @fig:ppl-shapes şekli gösteriyor.

Adım 1. Dört kenarın eğimlerini bulun. $AB$: $\frac{2}{4} = \tfrac{1}{2}$. $BC$: $\frac{4 - 2}{3 - 4} = -2$. $CD$: $\frac{2 - 4}{-1 - 3} = \tfrac{1}{2}$. $DA$: $\frac{0 - 2}{0 - (-1)} = -2$.

Adım 2. Karşılıklı kenarları karşılaştırın. $AB$ ve $CD$'nin ikisinin de eğimi $\tfrac{1}{2}$'dir. Bunlar farklı doğrulardır, çünkü $D$, $AB$ doğrusu üzerinde değildir: $\tfrac{1}{2} \times (-1) = -\tfrac{1}{2} \neq 2$. Yani paraleldirler. Aynı biçimde $BC$ ve $DA$ da paraleldir. Yani $ABCD$ bir paralelkenardır.

Adım 3. Bir açıyı kontrol edin. $A$ köşesinde kenarların eğimleri $\tfrac{1}{2}$ ve $-2$'dir, çarpımları $-1$'dir. Yani $A$ köşesindeki açı dik açıdır.

Adım 4. Demek ki $ABCD$ bir dikdörtgendir. Kare değildir: $AB^{2} = 4^{2} + 2^{2} = 20$ ama $AD^{2} = 1^{2} + 2^{2} = 5$'tir.
:::

::: figure fig:ppl-shapes {fig=s14-ppl-shapes width=0.55}
Köşeleri $A = (0, 0)$, $B = (4, 2)$, $C = (3, 4)$ ve $D = (-1, 2)$ olan Bao'nun şekli. Uzun kenarların eğimi $\tfrac{1}{2}$, kısa kenarların eğimi $-2$'dir. Çarpım $-1$'dir, bu yüzden her köşe bir dik açıdır.
:::

Adım 2'deki sınama, köşelerin sırasına dikkat etmeyi gerektirir. $ABCD$'nin kenarları $AB$, $BC$, $CD$ ve $DA$'dır. $AC$ ve $BD$ doğru parçaları köşegenlerdir, kenar değildir.

## Tek bir ötelemeyle paralelkenar sınaması

Paralelkenar için daha kısa bir sınama vardır. Bao'nun şeklinde $A$'dan $B$'ye 4 birim sağa ve 2 birim yukarı gidilir. $D$'den $C$'ye de 4 birim sağa ve 2 birim yukarı gidilir.

::: proposition prop:ppl-same-walk (Aynı ötelemeden paralelkenar oluşur)
$A$, $B$, $C$ ve $D$ dört nokta olsun ve $D$, $AB$ doğrusu üzerinde olmasın. $A$'yı $B$'ye taşıyan öteleme, $D$'yi $C$'ye taşıyan ötelemeyle aynı olsun: aynı sayıda birim sağa ve aynı sayıda birim yukarı. O zaman $ABCD$ bir paralelkenardır.
:::

::: proof
$A$'yı $B$'ye ve $D$'yi $C$'ye taşıyan öteleme $u$ birim sağa ve $v$ birim yukarı olsun. O zaman $A$'yı $D$'ye taşıyan öteleme ile $B$'yi $C$'ye taşıyan öteleme de aynıdır. Gerçekten, $A = (a_1, a_2)$ ve $D = (d_1, d_2)$ ise $B = (a_1 + u, a_2 + v)$ ve $C = (d_1 + u, d_2 + v)$'dir. Yani $B$'yi $C$'ye taşıyan öteleme $d_1 - a_1$ birim sağa ve $d_2 - a_2$ birim yukarıdır, bu da $A$'yı $D$'ye taşıyan ötelemedir.

Aynı öteleme, aynı doğrultulu doğrular verir. $u \neq 0$ ise $AB$ ve $DC$ doğrularının ikisinin de eğimi $\frac{v}{u}$'dur. $u = 0$ ise iki doğru da düşeydir. Doğrular farklıdır, çünkü $D$, $AB$ doğrusu üzerinde değildir. Yani Kısım 1 gereğince $AB$ ve $DC$ paraleldir.

$AD$ ve $BC$ doğruları da farklıdır. $D$, $AB$ doğrusu üzerinde olmadığı için $A$, $B$ ve $D$ aynı doğru üzerinde değildir, dolayısıyla $B$, $AD$ doğrusu üzerinde değildir. $A$'yı $D$'ye ve $B$'yi $C$'ye taşıyan ötelemeler aynıdır, bu yüzden $AD$ ve $BC$ aynı biçimde paraleldir. Yani $ABCD$ bir paralelkenardır.
:::

Bu sınama, bir paralelkenarın dördüncü köşesini hemen verir. $A = (1, 1)$, $B = (5, 2)$ ve $D = (2, 4)$ ise $C$ noktası, $D$'nin $A$'dan $B$'ye gidildiği kadar, yani 4 birim sağa ve 1 birim yukarı ötelenmiş hâlidir: $C = (6, 5)$.

::: pitfall pit:ppl-wrong-pairs (Yanlış çiftlerdeki kenarlar)
Nam, $ABCD$'nin paralelkenar olup olmadığını $AB$ ve $BC$'nin eğimlerini karşılaştırarak sınıyor. Bu kenarlar $B$'de kesişir, bu yüzden hiçbir zaman paralel olmazlar. Paralelkenar için karşılıklı kenarları karşılaştırın: $AB$ ile $CD$'yi ve $BC$ ile $DA$'yı. Dik açı için bir köşede kesişen iki kenarı karşılaştırın. Başlamadan önce dört kenarı sırayla yazın.
:::

::: check chk:ppl-shapes
1. Köşeleri $(1, 1)$, $(3, 5)$ ve $(7, 3)$ olan üçgenin bir dik açısı var mı? Hangi köşede?
2. Köşeleri bu sırayla $(0, 0)$, $(3, 1)$, $(4, 4)$ ve $(1, 3)$ olan şekil bir paralelkenar mı? Bir dikdörtgen mi?
3. $ABCD$ paralelkenarının üç köşesi $A = (-2, 1)$, $B = (3, 2)$ ve $D = (0, 5)$'tir. $C$'yi bulun.
4. Köşeleri $(0, 0)$, $(2, 0)$, $(2, 2)$ ve $(0, 2)$ olan karenin köşegenlerinin eğimleri kaçtır? Birbirine dik midirler?
:::
