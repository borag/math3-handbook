---
title: "Bir açıyı yayla ölçmek"
source: content/S19-trigonometry/06-radians/01-rad-radian.md
source_hash: "cc7a1633"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çemberin merkezindeki açı, çemberden bir yay keser. Daha büyük bir açı daha uzun bir yay keser, aynı açı daha büyük bir çemberde de daha uzun bir yay keser. Bu kısımda kesin kuralı buluyoruz ve açıları yaylarla ölçmek için kullanıyoruz.

## Yaylar ve açılar

::: proposition prop:rad-arc-degrees (Derece cinsinden bir açının yayı)
Yarıçapı $r$ olan bir çemberde, $0 < a \le 360$ olmak üzere $a$ derecelik bir merkez açının kestiği yayın uzunluğu şudur:
$$ s = \frac{a}{360} \cdot 2\pi r = \frac{\pi a}{180}\, r . $$
:::

::: proof
İspat, @prop:disc-sector önermesinin ispatıdır, yalnızca alanların yerine yaylar vardır. Açının $n$ kopyası bir tam dönüşü dolduruyorsa, yayın $n$ kopyası çemberi boşluksuz ve çakışmasız doldurur. Kopyaların uzunlukları eşittir, çünkü merkez etrafında bir dönme onlardan birini sonrakine götürür ve uzunlukları korur. Bu yüzden her yay, @prop:circum-formula içindeki $2\pi r$ çember uzunluğunun $\frac1n$ kadarıdır ve $\frac1n = \frac{a}{360}$ olur. Diğer açılar için çemberi $1^\circ$'lik 360 eşit yaya bölün ve bunlardan $a$ tanesini alın. $a$ doğal sayı değilse $0.1^\circ$'lik, $0.01^\circ$'lik yayları ve benzerlerini kullanın.
:::

Formülün şaşırtıcı bir sonucu var. Her iki tarafı $r$'ye bölünce şu eşitlik çıkar:
$$ \frac{s}{r} = \frac{\pi a}{180} . $$
Sağ taraf çembere bağlı değildir. Yani yayın yarıçapa oranı yalnızca açıya bağlıdır. Yarıçapı 1 olan bir çemberde açının yayı bu oranın kendisidir. Bu, açıları ölçmenin yeni bir yolunu verir.

## Radyan

::: definition def:rad-radian (Radyan)
Bir açı standart konumda olsun ve bir nokta $(1, 0)$ noktasından başlayıp bitiş kenarıyla birlikte $O$ etrafında dönsün. Açının radyan ölçüsü, noktanın birim çember boyunca aldığı yoldur. Saat yönünün tersine dönüş için artı işareti, saat yönünde dönüş için eksi işareti kullanılır. Radyan ölçüsü 1 olan açıya bir **radyan**lık açı denir.
:::

$0^\circ$ ile $360^\circ$ arasındaki bir açı için radyan ölçüsü, açının birim çemberden kestiği yayın uzunluğudur. @prop:rad-arc-degrees gereğince bu, köşe etrafındaki herhangi bir $r$ yarıçaplı çemberde $s$ yayı için aynı zamanda $\frac{s}{r}$ değeridir. @fig:rad-one-radian içinde görüldüğü gibi, 1 radyanlık bir açı yarıçap kadar uzun bir yay keser. Bir tam dönüş noktayı birim çemberin çevresinde bir kez dolaştırır ve aldığı yol $2\pi$ olur. Yani bir tam dönüş $2\pi$ radyandır, iki tam dönüş $4\pi$ radyandır.

::: figure fig:rad-one-radian {fig=s19-rad-one-radian width=0.42}
Merkez $O$'daki 1 radyanlık bir açı, yarıçap ile aynı $r$ uzunluğunda bir yay keser.
:::

::: proposition prop:rad-convert (Dereceler ve radyanlar)
$a$ derecelik bir açının radyan ölçüsü $\frac{\pi a}{180}$'dır. Radyan ölçüsü $x$ olan bir açı $\frac{180 x}{\pi}$ derecedir. Kısaca:
$$ 180^\circ = \pi \text{ radyan}, \qquad 1 \text{ radyan} = \frac{180^\circ}{\pi} \approx 57.30^\circ . $$
:::

::: proof
$0 < a \le 360$ için birim çemberdeki yayın uzunluğu, $r = 1$ ile @prop:rad-arc-degrees gereğince $\frac{\pi a}{180}$'dır. Her ek tam dönüş iki ölçüye de $360^\circ$ ve $2\pi$ ekler ve $2\pi = \frac{\pi \cdot 360}{180}$'dir. Saat yönündeki bir dönüş iki ölçünün de işaretini değiştirir. Böylece kural her açı için geçerlidir. İkinci kural, birincinin $a$ için çözülmüş hâlidir.
:::

Dereceleri radyana çevirmek için $\frac{\pi}{180}$ ile çarpın. Radyanları dereceye çevirmek için $\frac{180}{\pi}$ ile çarpın. Bölüm 2'deki açıların, tabloda ve @fig:rad-special içinde görüldüğü gibi, kısa radyan ölçüleri vardır.

| Derece | $0^\circ$ | $30^\circ$ | $45^\circ$ | $60^\circ$ | $90^\circ$ | $120^\circ$ | $135^\circ$ | $150^\circ$ | $180^\circ$ | $270^\circ$ | $360^\circ$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Radyan | $0$ | $\frac{\pi}{6}$ | $\frac{\pi}{4}$ | $\frac{\pi}{3}$ | $\frac{\pi}{2}$ | $\frac{2\pi}{3}$ | $\frac{3\pi}{4}$ | $\frac{5\pi}{6}$ | $\pi$ | $\frac{3\pi}{2}$ | $2\pi$ |

::: figure fig:rad-special {fig=s19-rad-special width=0.55}
Birim çemberin, $\frac{\pi}{6}$ ve $\frac{\pi}{4}$ katlarına karşılık gelen noktaları ve radyan ölçüleri.
:::

$\pi$'yi bir yarım dönüş olarak düşünmek işe yarar. O zaman $\frac{\pi}{2}$ çeyrek dönüştür, $\frac{\pi}{3}$ yarım dönüşün üçte biridir, $\frac{5\pi}{6}$ ise yarım dönüşün altıda beşidir.

::: example ex:rad-convert (Çevirmeler)
(a) $210^\circ = 210 \cdot \frac{\pi}{180} = \frac{7\pi}{6}$. (b) $-45^\circ = -\frac{\pi}{4}$. (c) $\frac{5\pi}{3} = \frac{5\pi}{3} \cdot \frac{180^\circ}{\pi} = 300^\circ$. (d) $2.5 = 2.5 \cdot \frac{180^\circ}{\pi} \approx 143.24^\circ$. (e) $1^\circ = \frac{\pi}{180} \approx 0.01745$.
:::

Bundan sonra radyan ölçüsünü birimsiz yazacağız. $\frac{\pi}{2}$ açısı, $\frac{\pi}{2}$ radyanlık açıdır ve $\sin 2$, 2 radyanlık açının sinüsüdür. Derece cinsinden bir açı her zaman $^\circ$ işaretini taşır. Yani $\sin 30^\circ = \frac12$ olur, ama $\sin 30$, 30 radyanlık açının sinüsüdür ve yaklaşık $-0.988$'dir.

İki açı, tam dönüşlerin bir tam sayı katı kadar farklıysa esas ölçüleri eşit açılardır. Radyanda bu, $2\pi$'nin bir katıdır. Örneğin $\frac{13\pi}{6} = \frac{\pi}{6} + 2\pi$ olduğundan $\frac{13\pi}{6}$ ve $\frac{\pi}{6}$ esas ölçüleri eşit açılardır.

::: example ex:rad-coterminal (10 açısı)
10 açısının bitiş kenarı nerededir? $\frac{10}{2\pi} \approx 1.59$ olduğundan açı bir tam dönüş ve ek olarak $10 - 2\pi \approx 3.717$ kadardır. Bu, $\pi \approx 3.142$'den büyük ve $\frac{3\pi}{2} \approx 4.712$'den küçüktür. Bu yüzden bitiş kenarı üçüncü bölgededir. Derece cinsinden $10 \approx 572.96^\circ$ olur ve bu açı yaklaşık $212.96^\circ$ ile esas ölçüleri eşittir.
:::

::: pitfall pit:rad-mode (Hesap makinesinin kipi)
Bir hesap makinesinin derece kipi ve radyan kipi vardır ve bunlar çoğunlukla DEG ve RAD olarak gösterilir. Yanlış kipte makine uyarı vermeden yanlış cevap verir. Kipi bildiğiniz bir değerle kontrol edin. Derece kipinde $\sin 90 = 1$ olur. Radyan kipinde $\sin 90 \approx 0.894$ ve $\sin\frac{\pi}{2} = 1$ olur.
:::

::: check chk:rad-radian
1. Radyana çevirin: $40^\circ$, $225^\circ$, $-120^\circ$, $720^\circ$.
2. Dereceye çevirin: $\frac{3\pi}{4}$, $\frac{7\pi}{6}$, $-\frac{\pi}{12}$, $3$.
3. $5$ açısı hangi bölgededir? $-2$ açısı hangi bölgededir?
:::
